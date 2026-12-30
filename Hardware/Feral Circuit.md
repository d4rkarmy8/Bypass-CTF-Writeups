# Feral Circuit

**Challenge:** A salvaged electronic recorder captured the final moments of an underground laboratory. Its last activity remains unexplained.
**File:** `Feral_Circuit.vcd` (14.6 MB)
**Flag format:** `BYPASS_CTF{...}`

**Flag:**

```
BYPASS_CTF{feral_circuit_73fbfc602356d5cc79253748c5511ec1}
```

---

## TL;DR

1. The VCD header contains a `CONTROL` JSON comment that spells out the whole protocol.
2. Sample every signal on rising `CLK` edges and split by `MODE`.
3. **MODE 0** (80 samples): known logical byte vs. physical byte → recover a fixed 8-bit permutation + XOR mask, tolerating 11 faulty probe bits.
4. **MODE 1** (57 samples): decode with that mapping → the initial *dispatch*, verified by CRC32.
5. **MODE 2** (49,245 × 256-bit words): concatenate → a 1,575,824-byte archive of 55 length-prefixed encrypted records.
6. Each record is encrypted with SHAKE256 keystream + zlib. Record 1 is keyed by the dispatch; every later record is keyed by the **exact answers to the two puzzles in the record before it**.
7. Solve 108 puzzles across records 1–54. Record 55 decrypts to the flag.

---

## 1. Recon: the VCD header

Only five signals are declared:

```
$var wire 1   A CLK     $end
$var wire 2   B MODE    $end
$var wire 8   C REF     $end
$var wire 8   D BUS     $end
$var wire 256 E ARCHIVE $end
```

A `$comment` block holds the rules of the challenge as JSON (formatted here for reading):

```json
{
  "edition": "second set",
  "count": 55,
  "stream": "XOR SHAKE256(domain ASCII || sequence u32be || previous UTF-8); inflate zlib",
  "sequence": "1-based",
  "initial": "recovered dispatch",
  "previous": "canonical record answers in printed order, joined by LF, no trailing LF",
  "terminal": "UTF-8 flag",
  "record_encoding": "FWR3 magic; repeated SPEC and DATA with u32be length | bytes; DATA JSON",
  "domain": "FC",
  "transport": "VCD rising CLK samples. MODE 0: REF known logical byte and BUS physical byte, fixed bit permutation/XOR, eleven faulty probe bits. MODE 1: recovered dispatch BUS bytes, CRC32 below. MODE 2: ARCHIVE 256-bit big-endian words, concatenate and truncate to archive_bytes; u32be length-prefixed ciphertext records.",
  "anchor_bytes": 57,
  "anchor_crc32": 1085955926,
  "archive_bytes": 1575824
}
```

That gives the full plan of attack.

---

## 2. Sampling on rising clock edges

Values change while `CLK=0` and are stable when `CLK` goes `0→1`. Track the current value of every signal and take a snapshot on each rising edge:

```python
cur = {"A":0,"B":0,"C":0,"D":0,"E":0}; prev_clk = None
mode0, mode1, mode2 = [], [], []
for line in vcd_body:
    if line[0] == 'b':                       # vector: b<bits> <id>
        bits, sid = line.split(); cur[sid] = int(bits[1:] or "0", 2)
    elif line[0] in '01':                    # scalar: <v><id>
        sid = line[1:]; v = int(line[0]); cur[sid] = v
        if sid == 'A':
            if prev_clk == 0 and v == 1:     # rising edge
                m = cur["B"]
                if   m == 0: mode0.append((cur["C"], cur["D"]))
                elif m == 1: mode1.append(cur["D"])
                elif m == 2: mode2.append(cur["E"])
            prev_clk = v
```

Result: **80** MODE 0 samples, **57** MODE 1 samples (equal to `anchor_bytes`), **49,245** MODE 2 words.

---

## 3. MODE 0 — recovering the bit permutation and XOR mask

Model: `physical_bit[i] = logical_bit[perm[i]] XOR mask[i]`.

For each physical bit `i`, logical bit `j` and polarity `m`, count how many samples break the model. Then brute-force all 8! = 40,320 permutations, choosing the best polarity for each bit, and keep the one with the fewest total mismatches.

```python
cost[i][j][m] = sum(((bus>>i)&1) != (((ref>>j)&1) ^ m) for ref,bus in mode0)
best = min(itertools.permutations(range(8)),
           key=lambda p: sum(min(cost[i][p[i]]) for i in range(8)))
```

Each correct (i, j, m) has 0–3 mismatches, while the next-best candidates sit at 30+, so the answer is unambiguous:

| | |
|---|---|
| `perm` (physical i ← logical perm[i]) | `(0, 3, 5, 6, 2, 1, 7, 4)` |
| `mask` | `[0, 0, 0, 0, 1, 1, 1, 0]` |
| Total mismatches | **11**, one bit in each of 11 different samples, exactly the "eleven faulty probe bits" |

Inverse mapping:

```python
def phys_to_log(b):
    out = 0
    for i in range(8):
        out |= (((b >> i) & 1) ^ mask[i]) << perm[i]
    return out
```

---

## 4. MODE 1 — the dispatch

Decode the 57 MODE 1 bytes with `phys_to_log`:

```
DISPATCH-A0E25A9E8A60280987624EA7041BD051F20C1DBC90B6F84E
```

`zlib.crc32(dispatch) == 1085955926` ✔ This is the `previous` value for record 1.

---

## 5. MODE 2 — assembling the archive

Each ARCHIVE sample is one 256-bit big-endian word (32 bytes):

```python
archive = b"".join(w.to_bytes(32, "big") for w in mode2)[:1575824]
recs, off = [], 0
while off < len(archive):
    n = int.from_bytes(archive[off:off+4], "big"); off += 4
    recs.append(archive[off:off+n]); off += n
```

49,245 × 32 = 1,575,840 bytes, truncated to 1,575,824. This splits into exactly **55 records** that use up the archive byte for byte.

---

## 6. The decryption chain

```python
def decrypt(seq, previous, ct):
    ks = hashlib.shake_256(b"FC" + seq.to_bytes(4, "big") + previous).digest(len(ct))
    return zlib.decompress(bytes(a ^ b for a, b in zip(ct, ks)))
```

* `seq` is 1-based.
* `previous` for record 1 is the dispatch.
* `previous` for record N+1 is record N's two canonical answers, in printed order, joined by `\n` with no trailing newline.

### FWR3 record format

```
"FWR3" | ( tag[4] | u32be len | body )*      tag ∈ {"SPEC","DATA"}
```

The header says "length-prefixed", but each block also starts with a 4-byte ASCII tag. A hexdump shows `46 57 52 33 53 50 45 43 00 00 01 ee …` = `FWR3` `SPEC` `0x1ee` … Each record holds two `SPEC`/`DATA` pairs:

* **SPEC**: plain text giving the task and the exact *canonical answer format*.
* **DATA**: JSON, a list of `{"name": ..., "json": ...}` input files. **It holds no answers**, so every puzzle has to be solved.

### Built-in oracle

A wrong answer, or a correct answer formatted slightly differently, makes the next record fail `zlib.decompress`. So every record checks the answers to the one before it. Some SPECs also include an `answer_sha256` field (36 of the 108 puzzles), which lets you check that answer on its own before moving on.

The whole solve is one loop:

```python
prev = dispatch
for n in range(1, 56):
    pt = decrypt(n, prev, recs[n-1])
    if n == 55:
        print(pt.decode()); break        # the flag
    tasks = parse_fwr3(pt)               # [(spec, data), (spec, data)]
    prev = "\n".join(SOLVERS[title(s)](s, d) for s, d in tasks).encode()
```

---

## 7. The 108 puzzles

Every SPEC is self-contained. Read the canonical answer format closely: separators, ordering, hex case and tie-breaking rules all matter to the keystream. The puzzles fall into a handful of families. Several titles repeat in later records with fresh data (records 48–54 are mostly reruns), so one solver often covers more than one record.

### 7.1 Constrained optimization: exact solvers (OR-Tools CP-SAT / DP)

| Puzzle | Technique |
|---|---|
| **Coupled Placement** (R1) | Quadratic assignment, n=11. Integer `pos[i]`, `AllDifferent`, forbidden cells removed, `AddElement` into the flattened site-distance table for each pair. Answer: `2,10,6,1,5,7,8,0,3,9,4|7000`. |
| **Interference Spectrum** (R4, R51) | 4-colouring of a graph with costs per vertex and channel. Minimize cost, then fix the cost and minimize the vector lexicographically, one vertex at a time. |
| **Factory Interlock** (R4, R52) | 5×3 job-shop given as a dispatch sequence. DFS/branch-and-bound over sequences: minimize makespan, then lexicographically smallest sequence. |
| **Threefold Budget** (R8, R53) | 3-dimensional knapsack. DP or CP-SAT, then the lexicographic tie-break on sorted IDs. |
| **Fragmented Seating** (R5) | Permutation of 10 people under distance/before/parity/gap facts. CP-SAT or plain backtracking finds the unique arrangement. |
| **Single-Pass Itinerary, Balanced Severance, Matching Vault, Polyform Foundry, Twofold Inventory, Copper Ledger** | Path, cut, matching, tiling and settlement versions of the same idea: model exactly, then apply the stated tie-break. |

General rule: for "unique optimum" puzzles, assert `OPTIMAL`, then re-solve with the objective fixed to confirm the solution is unique or to apply the stated lexicographic order.

### 7.2 Algebra over finite fields with corrupted samples

These all follow one pattern: an exact algebraic object, some observations deliberately falsified. Fit the object using a subset of the data (RANSAC / random minimal subsets), then **check it against all the data, allowing exactly the stated number of errors**.

| Puzzle | Approach |
|---|---|
| **Frozen Recurrence** (R1) | Order-11 linear recurrence mod 65537. The first post-seed value depends only on the exact seeds, so each trace gives one linear equation. Solve random 11-trace systems by Gaussian elimination mod p and accept the coefficients that leave **exactly one** mismatched logged value per trace. Then forecast 32 terms. |
| **Rational Refraction** (R6) | N(x)/D(x) over F_p with 12 corrupted outputs. Linearize as `N(x) − y·D(x) = 0` (D monic), solve on random subsets and keep the solution that agrees with all but 12 points. |
| **Split Codeword** (R7) | Monic degree-9 polynomial over F257 with 5 false samples. Robust interpolation, then find roots by testing all 257 values. |
| **Projective Alphabet** (R7) | Möbius map `(ax+b)/(cx+d)` over F257 with ∞ = 257. Fit from 3 point pairs, discard the 9 false calibrations by consensus, invert on the message. |
| **Serial Operators, Noncommuting Operations, Congruence Matrix, Residue Chronicle, Integer Lifts, Exponent Ledger, Adjacent Powers, Root Register, Numbered Shares, Extension Field Bus, Circular Multiplication, Triangular Function** | Affine maps, CRT, Hensel lifting, discrete logs, Shamir shares, GF(2^k) arithmetic. Compose or invert the stated maps and use consensus to throw out the falsified probes. |

### 7.3 Virtual machines and instruction buses

Typical setup: an unknown opcode→operation bijection, an unknown field order, a per-byte XOR mask, sometimes a register export permutation, plus "calibration" traces of which a few are damaged. Then run a main program **backwards** to recover the initial state.

Method:
1. Brute-force the small unknowns (field order: 3! or 4!; masks: often pinned by known fixed fields; opcode map: up to 7! = 5040).
2. Score each candidate by how many calibration traces it reproduces. The true model reproduces all but the stated number of damaged ones.
3. Every operation (XOR-imm, ADD-imm, ROL, SWAP, MIX, MUL by an odd constant, XORMIX…) is invertible, so undo the main program from its final state.

Puzzles: **Packed Oracle** (R2), **Halfword Machine** (R2, R50, arithmetic mod 2¹⁶, MUL by `2b+1`), **Predicate Machine** (R3), **Physical Instruction Bus** (R10), **Postfix Scriptorium** (R6: recover operator tags, then evaluate the RPN), **Rotated Bit Bus**, **Clockwork Oracle: Scrambled Register Bus**, **Composite Register**, **Drift Register**.

### 7.4 State machines and cellular automata

* **State Bus** (R13): the Mealy table is given; replay the outputs from state 0. Each state's input→output map is a bijection, so the input is unique.
* **State Echo** (R11): recover the Mealy table from compound experiments. First emissions are trusted, while repeated second emissions are sometimes wrong, so use majority vote. Decode the input, then SHA-256 the serialized table.
* **Reversible Loom** (R13): second-order reversible CA `(A,B) → (B, A ⊕ F(B))`. Brute-force the 256 rules × all rotations against the calibrations. Invert with `(A,B) ← (B ⊕ F(A), A)`.
* **Feedback Cell, Feedback Alphabet, Trellis Echo, Locked Circuit: Clockwork Labyrinth, Causal Order** (R20, R54): LFSR / convolutional / Viterbi decoding, or topological ordering, with the stated tie-breaks.

### 7.5 Error-correcting codes and bit-level transports

* **Eight-Lane Stegogram** (R5): the same permutation + XOR + 11-bad-probes problem as MODE 0, then Hamming(7,4) decoding (parity at positions 1, 2, 4; data at 3, 5, 6, 7, MSB first).
* **Sheared Codebook** (R12): unknown 7-bit permutation + polarity on Hamming codewords, learned from noisy `[nibble, word]` training pairs. The data is stored plane by plane in tagged order. Check the message against its trailing CRC32.
* **Masked Parity Volume** (R11): 6 data bytes + XOR parity, export reorder + mask, one erased value per row that the parity rebuilds.
* **Unwritten Parities, Nonlinear Parity, Parity-Coupled Permutation, Parity Cathedral: Twin Choirs** (R43, R54), **Binary Lattice**: syndrome decoding and linear algebra over GF(2).

### 7.6 Compression and archive reconstruction

* **Fractional Press** (R8): arithmetic decoding with **exact** rationals (`fractions.Fraction`; floats lose the tail). Interval `[0,1)` split by the weights in alphabet order; tag = `tag_hex / 2^denominator_power`; check CRC32.
* **Textile Codec** (R10): a run stream → MTF with an unknown starting table → BWT with a lost primary index. Pick the MTF table by majority over the witness observations, then try every primary row until the block CRC32 matches. Use the parent CRC byte to drop damaged replicas and order the 16 chunks.
* **Archive of Echoes: Broken Directory** (R46, R53), **Overlapping Export, Stripe Morgue, Glass Orchard: False Plates** (R32, R51), **Ivory Mosaic: Missing Runs**: rebuild containers from damaged directory entries and overlapping fragments, using the embedded CRCs and hashes as the oracle.
* **Last Logbook: Anonymous Media** (R9): estimate each medium's clock offset from its sync records (12 good, 3 bad: take the majority offset), pair payload halves with headers within ±2 ticks, check `sha256("id|seq|time|payload|parent")`, then walk the hash chain from genesis to the trusted terminal digest (sequences 0–41), ignoring false forks.

### 7.7 Signal and audio decoding

* **Quadrature Watermark** (R3): FFT each 64-sample block, find the one or two active positive bins, and learn the 32-symbol ↔ {28 pairs + 4 singles} table from the pilot (which is exact alphabet order).
* **Spectrum Card** (R14), **Phantom Choir: Detuned Pilot**, **Black Pendulum: Phantom Clock**, **Quiet Carrier: Overlapping Frames**, **Ghost Instrument: Coupled Sensors**, **Resonance Kernel**, **Phase Mesh** (R20, R50), **Interference/Prism Matrix**: DTMF-style tone pairs, detuning and clock recovery, framing, and deconvolution. Recover timing and carrier from the pilot, then demodulate symbol by symbol.

### 7.8 Raster and spatial reconstruction

* **Mosaic of Salt: Damaged Tesserae** (R9): a 7×7 jigsaw of PPM tiles with rotation and no reflection. Read each 22-pixel edge clockwise, reverse it when comparing with the neighbour, and score with summed RGB absolute difference ≤ threshold. Dark edges must face outward. Motifs repeat, so use backtracking from the trusted upper-left tile rather than greedy matching. Output `ID:k` row by row.
* **Serpentine Film, Field of Mirrors, Trajectory Forge, Network Projection, Hidden Dendrite, Latent Channel, Projection Calc**: geometric and graph reconstruction with the same "model + consensus + check" approach.

### 7.9 Classical cipher-style puzzles

**Column Cipher, Carry Cipher, Cipher Cages, Scarred Inscription, Broken Telegraph: Lost Codebook, Sable Grammar: Fractured Dialects, Weighted Syntax, Unglossed Register, Sequence Alignment, Red Dispatch: Shared Rig, Mixed Radix, Relative Datum, Reservoir Relay, Subset Transcript, Blackout Timetable, Two Half-Rounds, Interaction Ghost** (R16, R49): transposition, carry/additive ciphers, grammar parsing, DP alignment, mixed-radix arithmetic and small Feistel inversion. Each is fully specified; the work is implementing it exactly and following the tie-break rules.

---

## 8. Tips that saved time

1. **Use the chain as an oracle.** Run the solver one record at a time and stop as soon as `zlib.decompress` fails. The bug is always in one of the two answers just produced.
2. **Use `answer_sha256` when it's there** to work out which of the two answers is wrong.
3. **Format matters as much as maths.** Lowercase hex, comma vs. no separator, ascending vs. printed order, "newest first" coefficients: any difference changes the SHAKE256 key.
4. **Corruption counts are a gift.** "Eleven bad bits", "five false samples", "twelve altered outputs": the true model reproduces *exactly* N errors, which is a far stronger test than "fewest errors".
5. **Exact arithmetic everywhere**: `Fraction` for arithmetic coding, `pow(x, p-2, p)` for inverses, no floats in field maths.
6. **Cache answers to disk** so a crash at record 40 doesn't mean recomputing 39 records.

---

## 9. Final result

All 54 puzzle records decrypt in sequence, and record 55's plaintext is UTF-8:

```
BYPASS_CTF{feral_circuit_73fbfc602356d5cc79253748c5511ec1}
```

SHA-256 (no trailing newline): `cbfd58086bd828308c9e5a6e56ce6119f0fb928ad80b34a916582956564e8d34`
