# Pittsburgh Checkpoint

**Category:** Reversing / Crypto / Misc (multi-stage)
**File:** `Pittsburgh_Checkpoint.cvm` (522,128 bytes)
**Flag:** `BYPASS_CTF{7h3_8r0k3n_9473_r3m3m83r5}`

> Inside a deserted Pittsburgh checkpoint, an old FEDRA controller survived long after its operators disappeared. Its memory contains unfamiliar instructions, diagnostic traces and several recorded program states. [...] Its final output may still be recoverable if the behavior of the machine can be reconstructed from the surviving records.

The challenge is a three-layer matryoshka:

1. **CVM9** — an outer 16-bit register VM with 9 modules whose opcode encodings and register wiring are unknown. Running its 27 programs yields a token that decrypts the embedded archive.
2. **CVM3** — the decrypted archive is a byte-cell VM (same family as *Hollow Automaton*) with obfuscated instruction packing and a scrambled export bus. Inverting its program from the terminal state recovers a *dispatch* string.
3. **ARCV chain** — 17 encrypted records. The dispatch unlocks record 1; each record contains two puzzles whose answers unlock the next record. Record 17 is the flag.

Solver scripts are in `scripts/` (they expect working files under a `w/` subfolder: the `.cvm` as `w/a.cvm`, decrypted stages as `w/out.bin`, `w/rN.bin`, answers as `w/ansN.txt`). The final answers for every record are included as `scripts/ansN.txt`.

---

## Layer 1 — CVM9 outer controller

### Container

```
"CVM9" | u32le json_len | JSON spec (205,630 bytes) | bytecode (15,552 bytes) | archive ciphertext (300,938 bytes)
```

The JSON spec documents everything except the per-module details:

- 16-bit machine, exactly 8 registers and 16 memory cells, all arithmetic mod 65536.
- Word layout: `opcode, physical a, physical b, physical c, imm16le` (6 bytes per word).
- 16 operations: `MOV ADD SUB XOR AND OR ROL MUL LOADI LOAD STORE SWAP JNZ CMPLT ADC NOT`.
- "Physical register codes map to logical indices by fingerprints; each module has its own opcodes."
- 9 modules, each with `logical_register_fingerprints`, a `physical_probe` list (`[physical_code, fingerprint]`), 64 single-step `calibrations` (`word`, `before`, `after`) and 3 programs (offset, 96 words, initial registers/memory).
- `token = SHA256(compact ASCII JSON array of terminal [registers, memory, pc] per program, module then program order)` (lowercase hex).
- Archive: `key = SHA256(token)`, keystream = `HMAC-SHA256(key, nonce || u32be counter)` concatenated, XOR, then zlib inflate. Expected plaintext SHA-256 is given.

### Physical → logical registers

`physical_probe` pairs a physical code with a fingerprint value; the fingerprint's position inside `logical_register_fingerprints` is the logical index:

```python
pmap = {phys: fingerprints.index(fp) for phys, fp in module['physical_probe']}
```

### Opcode recovery

For each of the 64 calibrations, map the operands through `pmap`, then apply all 16 candidate semantics to `before` and keep the names that reproduce `after` exactly (registers, memory and PC). Intersecting the candidate sets per opcode byte gives a **unique, clean bijection for every module**, e.g. module 0:

```
9:JNZ 17:STORE 65:ADC 78:LOAD 87:LOADI 110:ADD 134:MUL 154:NOT
164:SWAP 168:CMPLT 198:ROL 207:AND 234:XOR 235:MOV 248:SUB 252:OR
```

### Running the programs

Each program's words are sliced from the bytecode area at its offset and run until `pc == word_count`. The 27 terminal states are serialized with `json.dumps(terms, separators=(',',':'))`:

```
token = 2b8810c49ae0c9006777d5cf3a5b588e5004806e125e67a5b79ff304282f1de2
```

Decrypting the archive with the HMAC-CTR keystream and inflating gives 304,122 bytes whose SHA-256 is `ff38d8f1…6c962aca`, matching the spec. The result starts with `CVM3HEAD`.

---

## Layer 2 — CVM3 byte-cell controller

### Container

```
"CVM3HEAD" | u32be header_len | header text | sections: tag[4] | u32be len | body
```

Header text:

```
CV3; 80 unsigned byte cells; mod 256.
ASMB: logical[3], physical[3]. TRCE: count:u8, before[80], physical[3*count], export[80].
Logical: opcode,a,b. Operations: XOR a^=b; ADD a+=b; ROL rotate a left b; SWAP cells a,b; MIX a+=cell[b]; MUL a*=2*b+1; XORMIX a^=cell[b].
PROG: physical instruction stream. TERM: exported terminal cells.
Initial frame: CV|length:u8|data|crc32be|padding.
```

Sections: `ASMB` (288 = 48 assembler pairs), `TRCE` (100 traces), `PROG` (6,500 instructions), `TERM` (80), `ARCI` (JSON archive info), `ARCV` (266,192 bytes, 17 records).

### Instruction packing (ASMB)

Comparing logical `[op,a,b]` with physical `[P0,P1,P2]` byte-wise, every pair except the first (a decoy) satisfies:

```
op = P2 ^ 0xCA      a = P0 ^ 0x84      b = P1 ^ 0xF8
```

### Opcode semantics + export bus (TRCE)

Each trace gives the initial 80 cells, a short physical instruction stream and the *exported* final cells. Unknowns: the numeric-opcode→operation bijection (7! = 5040 options) and the export bus.

For each opcode permutation, simulate the traces and test, for each exported slot `j`, whether some cell `k` satisfies `export[j] ^ after[k] = const` across all traces. The correct permutation makes all 80 slots resolve uniquely:

```
0:ROL 1:XOR 2:XORMIX 3:MUL 4:MIX 5:SWAP 6:ADD
export[j] = after[perm[j]] ^ mask[j]
```

(the bus is a permutation **plus** a per-slot XOR mask; without stripping it, single instructions look like full-state avalanche, which was the trap in *Hollow Automaton*).

### Inverting PROG

Un-export TERM (`cell[perm[j]] = TERM[j] ^ mask[j]`), then run the 6,500 instructions backwards with inverse operations (ROR, subtract, multiply by `(2b+1)^-1 mod 256`, subtract/XOR cell, swap). No `MIX`/`XORMIX` uses `a == b`, so everything is invertible. The initial frame:

```
"CV" | 0x39 (57) | DISPATCH-83A816B536DFDD9B5F1E01B16335DFB5E8C015769C961B9D | crc32be 387cffc3 | padding
```

CRC32 of the data matches.

---

## Layer 3 — ARCV record chain

`ARCI`:

```json
{"edition":"4","count":17,
 "transport":"CVM ARCV section: repeated u32be length | ciphertext in order; inflated CVM4 with SPEC and DATA u32be-length TLVs.",
 "stream":"XOR SHAKE256(domain ASCII || sequence u32be || previous UTF-8); inflate zlib",
 "domain":"SE","sequence":"1-based","initial":"recovered dispatch",
 "previous":"canonical record answers in printed order, joined by LF, no trailing LF",
 "terminal":"UTF-8 flag"}
```

```python
def decrec(seq, prev):
    ct = recs[seq-1]
    ks = shake_256(b'SE' + seq.to_bytes(4,'big') + prev.encode()).digest(len(ct))
    return zlib.decompress(bytes(a ^ b for a, b in zip(ct, ks)))
```

Two gotchas cost real time here:

1. **Each record holds multiple puzzles.** The CVM4 plaintext is `CVM4 | (SPEC, DATA)*` — two SPEC/DATA pairs per record. Parsing TLVs into a dict silently drops the first puzzle. I solved record 1's second puzzle perfectly and still couldn't open record 2 until I noticed the TLV lengths (449 + 960 + 997 + 13,967) didn't add up to one puzzle.
2. **`previous` is only the immediately preceding record's answers** (its puzzles in printed order, LF-joined) — not the cumulative list from all earlier records.

Many puzzles ship a CRC32 or `answer_sha256`, so most answers verify before being used as the next key.

### Record-by-record solutions

| Rec | Puzzle | Approach | Answer (abridged) |
|---|---|---|---|
| 1a | **Weighted Syntax** — weighted binary grammar, leaf costs, min-cost parse of 22 terminals, lexicographically smallest tree | CKY DP storing `(cost, serialized string)` per (span, nonterminal); tree strings are prefix-free so lexmin composes. 4 optimal trees exist; the lexmin one is correct. Leaf format `A(t)` where `t` = observed terminal | `92\|A(D(B(D(2),…` |
| 1b | **Ghost Instrument: Coupled Sensors** — affine model, A has majority alternate model, B permuted + quantized `floor((g·m+b)/q)·q` | B permutation by per-index majority over 16 feature pairs (3 faulty); `(gain,bias)=(3,14)` unique with exactly 5 calibration faults; RANSAC on A finds alternate model (25 rows), remaining 23 rows solve exactly to the genuine model; genuine fits 73/110 B rows (37 rejected = bad_count) | `26,9,-9,-9,11,25,12,23,4\|3,1,4,2,5,0,7,6\|3,14\|A000,…` |
| 2a | **Postfix Scriptorium** — 6 operator tags ↔ ADD/SUB/MUL/XOR/ROL/MIX, 5 faulty calibrations | Brute 720 bijections, pick the one with exactly 5 mismatches; evaluate program, CRC OK | `QTZ685JR…\|ez:SUB,ko:ROL,mi:XOR,ra:MUL,su:MIX,ve:ADD` |
| 2b | **Nonlinear Parity** — 8-bit permutation, each output bit degree ≤ 2 ANF, noisy samples | Per bit, GF(2) RANSAC over 37 monomials; permutation bijective; invert ciphertext, CRC OK | `3SJUNKZT…\|<256-byte hex table>` |
| 3a | **Rational Refraction** — N(x)/D(x) mod 65537, deg 5/4 monic, 12 faults | Linearize `N(x) − y·D'(x) = y·x⁴`, RANSAC 10-row modular solves until exactly 12 mismatches | `5448,46454,…\|9807,…,1\|4344,7329,…` |
| 3b | **Textile Codec** — cyclic BWT (primary lost) + MTF with unknown initial table + RLE, 58 damaged replicas of 16 blocks | Initial MTF table from 4-witness majority; RLE pairs are `(count, MTF index)` repeated *through* the MTF (not symbol repeats); try every primary row, keep CRC32-valid plaintexts; select by `NN\|` header and parent-tag chain (prev CRC low byte); terminal CRC matches | 16×66-char message |
| 4a | **Sheared Codebook** — Hamming(7,4) with unknown bit permutation + polarity, plane-interleaved capture | Per exported bit, pick (canonical index, polarity) maximizing training agreement; de-interleave planes via tag map, syndrome-correct, decode nibbles; CRC OK | `S5U93CC5…\|2,4,1,0,6,5,3\|0011000` |
| 4b | **Feedback Alphabet** — `c[i]=m[i]+k[i mod P]+a·c[i−1] mod 251`, shared IV | Brute `a ∈ [0,251)`, `P ∈ 5..10`, majority key per residue (IV folded into position 0); sha256 OK | `X5KYVN58JCGQAS928TUT28XDREXUY5ZZ` |
| 5a | **Triangular Function** — 24-bit triangular map with one quadratic term per bit | Per bit GF(2) solve over {1, lower bits, lower pairs}; invert bit-by-bit from LSB; 24-bit LE packing; sha256 OK | `U9D79DXU3VTPGSLBDWN7WZEDUNAMKE7W` |
| 5b | **Packed Oracle** — 3-byte packed instructions (field order + masks), 7 ops, 16-reg export permutation | Field order/masks by majority over fixtures (4 faulty) → order `2,0,1`, masks `134,245,148`; brute 5040 opcode maps with export-perm consistency; invert program | `fb19b6ce…\|2,0,1\|134,245,148\|7,9,2,…\|30:MIX,…` |
| 6a | **Clockwork Oracle** — 20-register VM, compound traces only, export permutation | Same VM solver as 5b (generic `vm_solve`) | `ab63bec8…\|13,1,17,…\|50:MIX,130:XOR,…` |
| 6b | **Interaction Ghost** — intercept + 6 linear + 1 pairwise interaction, 14 false rows | For each of 15 feature pairs, exact-rational RANSAC with bound ±15; unique fit with exactly 14 bad rows | `1,5\|10,13,10,-8,-3,9,6,-7\|I00,I02,…` |
| 7a | **Spectrum Card** — dual-tone WAV, clock-stretched (factor 0.975), alternating short/long symbols | Goertzel over candidate tones / factor to build codebook from training; brute delta ∈ {52,65,78,91}, phase, start offset; accept when sync matches and base-32 CRC digits equal CRC32(message) → delta 65, start 425 | `2G33EBFF…\|825/1650,525/1350,…` |
| 7b | **Frozen Recurrence** — order-11 LFSR mod 65537, one altered post-seed value per trace | RANSAC on first-step equations (exact seeds); all 70 traces show exactly one mismatch; forecast 32 terms | `30778,35915,…\|22104,28609,…` |
| 8a | **Physical Instruction Bus** — 4-byte packing, 4 ops (3-operand XOR, add-sub, rot by cell, swap) | Packing by majority (7 faulty); 24 opcode maps; reverse program; sha256 OK | `c6079e71031270b8d23a2656566b675a` |
| 8b | **Halfword Machine** — 12×16-bit regs, 7 ops incl. ANDXOR | 5040 maps against probes; reverse 2,400 instructions; sha256 OK | `60320,64317,27845,…` |
| 9a | **Integer Lifts** — `cell[i] += c·cell[j]²` exact integers | Undo ops in reverse; sha256 OK | `25,-15,6,-17,14,-3,7,22` |
| 9b | **Adjacent Powers** — single 43-cycle, probes `(x, pᵏ(x), pᵏ⁺¹(x))` | Columns 2→3 *are* `p`; invert targets; sha256 OK | `42,37,9,39,…` |
| 10a | **State Echo** — Mealy machine, 11 states × 4 inputs, compound traces with some wrong second outputs | Output table from trusted first emissions; next-state by voting on second outputs; all 704 traces' end states agree; decode recording; terminal + CRC OK; answer includes SHA-256 of serialized table | `CBCADAAA…\|9eb8c6b9…` |
| 10b | **Trellis Echo** — rate-1/3, memory-4 convolutional code with unknown masks/polarity | Per channel brute 31 masks × 2 polarities on training → `23,29,25`, `000`; Viterbi decode; CRC OK | `4T4F5X42…\|23,29,25\|000` |
| 11a | **Noncommuting Operations** — per letter `cell[i] += a·cell[j] + b mod 65537`, 10 bad probes | Changed cell = i by majority; pairwise solve `(j,a,b)` with best consensus; reverse program; sha256 OK | `29016,17020,2662,19185,61078` |
| 11b | **Circular Multiplication** — circular convolution over F₂₅₇, length 17 | Solve kernel from probes, invert circulant per target block; sha256 OK | `5GESQDYLVPF2AX4GUPQN9X453UM4SU3A` |
| 12a | **Projection Calc** — 6×6 grid values 0–3, row/col totals, 60 signed projections, 7 replaced | RANSAC: totals + 30 random projections, least squares, integer 0–3 check, exactly 7 failing | `031130013221…\|H11,H18,H19,H22,H23,H37,H58` |
| 12b | **Serial Operators** — per-letter affine maps over F₆₅₅₃₇ | Fit each letter from its probes; invert program; sha256 OK | `18602` |
| 13a | **Two Half-Rounds** — 2-round nibble Feistel, unknown F,G | Fill F,G tables directly from probes (high nibble = L); invert targets; sha256 OK | `WFQDNF2BAK3BDUACLGJD6JUMJ9339K59` |
| 13b | **Interference Spectrum** — 21-vertex 4-colouring min-cost, lexmin vector | Branch & bound for optimum, then greedy fix vertex by vertex keeping optimum | `1022\|001231332103221003233` |
| 14a | **Network Projection** — hidden graph, Laplacian-like probe sums, export permutation, sparse noise | Permutation by majority over label calibrations (2 damaged); per channel RANSAC least squares for a 0/1 neighbour vector with ≤6 errors; result symmetric | `V00>V01,…\|13,20,3,…` |
| 14b | **Resonance Kernel** — 9-tap filter + bias, 9 bad calibrations, rotated output ring | Exact RANSAC with bounds → `[1,-2,2,-3,-3,3,-3,2,1]`, bias −17; try every rotation, invert filter from history, accept printable + CRC → rotation 57 | `V8CEGYBM…\|1,-2,2,-3,-3,3,-3,2,1,-17` |
| 15a | **Latent Channel** — Viterbi with costs, forced terminal, lexmin path | Backward cost-to-go DP, then forward greedy smallest state keeping optimum | `941\|EECGECFDGG…` |
| 15b | **State Bus** — 5-state Mealy table given directly | Walk outputs back to inputs; sha256 OK | `2212203033…` |
| 16a | **Locked Circuit: Clockwork Labyrinth** — grid with keys/doors/toggle switches/gated tiles, `?` time-mod-5 gate, `~` costs 3 | Dijkstra over `(pos, keys picked, doors open, switch bits, t mod 5)` with priority `(time, move string)` → lexmin among minimum time (same-state same-time paths are prefix-free, so this is exact) | `94\|DLLUUUDLLL…` |
| 16b | **Predicate Machine** — conditional add/xor by modulus 3/5/7/11 | 24 opcode→modulus maps vs probes; since `a,b,c` are distinct, the predicate is evaluable during reversal; sha256 OK | `80dc5354e0c7a480` |
| 17 | Terminal record | Decrypt with record 16 answers | **`BYPASS_CTF{7h3_8r0k3n_9473_r3m3m83r5}`** |

### A few puzzle details worth noting

**Textile Codec (3b).** My first MTF decoder expanded each `(count, index)` as "emit the symbol at `index`, `count` times". That produced long runs of repeated letters and the inverse BWT collapsed into short cycles. The correct reading is RLE *over the MTF index stream*: apply the MTF step with the same index `count` times. After that fix every block's genuine replica passes its CRC for exactly one primary row.

**Coupled Sensors (1b).** "Never assume the majority model of A is genuine" is literal: A's majority model (25 rows) is the decoy. The bad counts (A 25, B 37) uniquely pick the minority model, which also fits 73 of B's 110 quantized rows exactly.

**Spectrum Card (7a).** Training: 19,968 samples / 32 symbols = 624 samples per symbol vs 640 nominal → clock factor 0.975, actual tone = nominal / 0.975. Just checking for the sync prefix is not enough (it matches for every delta at start 0); the base-32 CRC digits pick out the real timing.

**Labyrinth (16a).** Every interaction is "on entry": keys on first entry, doors consume a held key on first entry, switches toggle on every entry, waiting triggers nothing. The `?` gate depends on absolute arrival time, which is why `t mod 5` is part of the search state.

---

## Flag

```
BYPASS_CTF{7h3_8r0k3n_9473_r3m3m83r5}
```

("the broken gate remembers")
