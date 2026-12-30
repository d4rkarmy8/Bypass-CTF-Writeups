# Last Light Dispatch

**Flag:** `BYPASS_CTF{last_light_dispatch_bc8fe783552f2afacf5b184c5fdb749d}`

**Category:** Forensics / Network + Crypto + Algorithms (multi-stage)
**Artifact:** `Last_Light_Dispatch.pcap` — 1,619,500 bytes — SHA-256 `e4885fa6486adee783b0f04558a2e29ce30a90f42c6a3810ade74b4d15dcaadf`
**Prompt:** "The final exchange between two quarantine-zone relay stations was recovered from a damaged field recorder. Neither station answered again. Flag format: BYPASS_CTF{...}"

---

## 1. Overview

The capture holds 4,104 IPv4 packets between `192.0.2.11` and `198.51.100.31`. Every UDP datagram is IPv4-fragmented. Once reassembled, the datagrams carry four record types:

| Magic | Count | Role |
|---|---|---|
| `LDC3` | 1 | JSON control record: the full spec of the format |
| `LDP3` | 8 (6 parts, 2 duplicated) | the compressed "dispatch" string: the seed of the chain |
| `LDA3` | 2,009 (1,901 CRC-valid) | fragments of 55 encrypted archives |
| `FILL` | 35 | junk / padding |

The flag is the plaintext of archive 55. Archive *n* is encrypted with a keystream derived from the **answers to the puzzles inside archive n−1**. So the whole thing is a 55-stage chain of about 108 algorithmic puzzles, and there is no shortcut to the end.

---

## 2. Transport: reassembling the fragments

Scapy's `defragment()` emits bogus "overlap" warnings and drops data, so I reassembled by hand. I grouped packets by `(src, dst, ip.id)`, sorted them by `frag*8`, checked that the fragments are contiguous, and concatenated them:

```python
g = defaultdict(list); order = {}
for i, p in enumerate(rdpcap(pcap)):
    ip = p[IP]; k = (ip.src, ip.dst, ip.id)
    g[k].append((ip.frag * 8, bytes(ip.payload))); order.setdefault(k, i)
for k in sorted(g, key=lambda k: order[k]):
    buf = bytearray()
    for off, b in sorted(g[k]):
        assert off == len(buf); buf += b
    sp, dp, ln, ck = struct.unpack('>HHHH', buf[:8]); payload = bytes(buf[8:ln])
```

Every non-control record has the following layout:

```
magic:4 | seq:u16be | part:u16be | total:u16be | len:u16be | payload[len] | crc32be(over all preceding bytes)
```

108 `LDA3` records fail their CRC. These are the "damaged recorder" noise and get dropped.

---

## 3. The control record (LDC3)

The single `LDC3` datagram is plain JSON and documents everything:

```json
{"edition":"second set","count":55,
 "stream":"XOR SHAKE256(domain ASCII || sequence u32be || previous UTF-8); inflate zlib",
 "sequence":"1-based","initial":"recovered dispatch",
 "previous":"canonical record answers in printed order, joined by LF, no trailing LF",
 "terminal":"UTF-8 flag",
 "record_encoding":"LNP3 magic; repeated u32le length | UTF-8 JSON records",
 "domain":"LL",
 "transport":"IPv4 fragments; UDP: LDC3 JSON control; LDP3 and LDA3 records [...] LDP3 sequence=0; compressed dispatch digest below. LDA3 sequence=archive index.",
 "anchor_sha256":"2b7ae6560ffc85c20fcb011739b0d505223f375cd631d15499638ba57b250cb4"}
```

---

## 4. Recovering the dispatch (LDP3)

The dispatch has 6 parts. Parts 1 and 3 each appear twice, **and both copies have valid CRCs**. That is the trap: a CRC check alone cannot tell which copy is real. That leaves 2×2 = 4 combinations. Only one of them, once concatenated, matches `anchor_sha256` and inflates cleanly:

```python
for combo in itertools.product(*[sorted(P[i]) for i in range(6)]):
    c = b''.join(combo)
    if hashlib.sha256(c).hexdigest() == anchor: print(zlib.decompress(c))
```

Result:

```
DISPATCH-D8CB3FBE116CBED3C87543FE3C9C0D44580C54298F89AC54
```

---

## 5. The archive chain (LDA3)

For each `seq` from 1 to 55, concatenate the CRC-valid parts in order (1,289,154 ciphertext bytes in total). Then:

```python
def dec(s, prev):
    c  = b''.join(A[s][p][0] for p in range(len(A[s])))
    ks = hashlib.shake_256(b'LL' + struct.pack('>I', s) + prev.encode()).digest(len(c))
    d  = zlib.decompress(bytes(a ^ b for a, b in zip(c, ks)))
    if d[:4] != b'LNP3': return d          # terminal record = flag
    i, recs = 4, []
    while i < len(d):
        l = struct.unpack('<I', d[i:i+4])[0]
        recs.append(json.loads(d[i+4:i+4+l])); i += 4 + l
    return recs
```

- `prev` for archive 1 is the dispatch string.
- `prev` for archive *n* is the canonical answers of archive *n−1*'s records, **in printed order, joined by `\n`**.
- Each plaintext is `LNP3` + about two JSON records: `{"record": <name>, "specification": <text>, "observations": [...]}`.

**Built-in oracle.** A single wrong answer turns the next keystream into garbage, and `zlib.decompress` throws. So every successful decrypt proves that all previous answers are correct. This also settles ambiguous puzzle conventions: try each reading and keep the one that decrypts.

---

## 6. Solve framework

There are 108 puzzle records drawn from about 90 distinct types, so I built a small harness rather than solving puzzles one by one:

- `solvers.py`: a registry `S = {}` with a `@reg("<record name>")` decorator. Each solver takes the record JSON and returns the canonical answer string, **or a list of candidates** when the spec is ambiguous.
- `drive.py`: walks archives 1→55.
  - It caches answers per `"<seq>:<record>"` in `answers.json` and checkpoints `[seq, prev]` in `progress.json`, so a crash resumes where it stopped.
  - It dumps any unknown record type to `pending_<seq>.json` and stops, so I could read the spec and write that solver.
  - If a solver returns several candidates, it tries the Cartesian product and keeps the combo that decrypts archive *n+1*.
- `qap.c` / `qap.exe`: a C brute-force for the quadratic-assignment puzzle, where CP-SAT was too slow.

Run with `python -I drive.py`. stdout is reconfigured to UTF-8, because `-I` ignores `PYTHONIOENCODING` and some answers are non-ASCII.

---

## 7. Puzzle catalogue

Every spec is self-contained, and most hide **deliberately corrupted observations**: "N readings were replaced", "one bad bit", "three rows are false". So nearly every solver is *robust* recovery rather than plain solving. Grouped by technique:

### Optimisation / combinatorial search (OR-tools CP-SAT, DP, exact cover)
| Archive | Record | Method |
|---|---|---|
| 1 | Latent Channel | Viterbi min-cost HMM path, lexicographic tie-break |
| 2 | Interference Spectrum | min-cost 4-colouring (CP-SAT, then lexicographic) |
| 2 | Fragmented Seating | constraint search over 10! slot permutations |
| 6 | Sealed Cargo | bin packing with conflict pairs |
| 7 | Blackout Timetable | periodic gate (p, a, s) recovery |
| 9 | Coupled Placement | quadratic assignment, C brute force |
| 10 | Violet Transit: Curfew Network | time-window shortest path through ordered checkpoints |
| 11 | Polyform Foundry | exact cover (Algorithm X) with rotations/reflections |
| 13 | Mutual Preference | enumerate stable matchings, pick optimum |
| 20 | Red Dispatch: Shared Rig | crew/task scheduling (CP-SAT) |
| 25 | Factory Interlock | job-shop dispatch sequence search |
| 26 | Sequence Alignment | weighted edit-distance DP with traceback |
| 26 | Single-Pass Itinerary | Held–Karp TSP with precedence |
| 27 | Causal Order | CP-SAT with positional moment constraints |
| 33 | Balanced Severance | quota-constrained max-cut bipartition |
| 37 | Subset Transcript | meet-in-the-middle subset sum (Σi, Σi³) |
| 41 | Ivory Mosaic: Missing Runs | nonogram with erased run lengths (CP-SAT) |
| 44 | Weighted Syntax | weighted CKY parse |
| 46 | Twofold Inventory | multi-constraint subset selection |
| 47 | Threefold Budget | 3-D knapsack |

### Finite-field / linear algebra (robust)
| Archive | Record | Method |
|---|---|---|
| 1 | Masked Parity Volume | XOR-parity rows + export permutation/mask recovery |
| 6 | Unwritten Parities | GF(2) system solve, 13×13 image |
| 10 | Circular Multiplication | circulant kernel inverse over F257 |
| 11 | Numbered Shares | Berlekamp–Welch-style robust polynomial interpolation mod p |
| 12 | Frozen Recurrence | linear recurrence coefficients mod p |
| 12 | Parity Cathedral: Twin Choirs | unlabelled two-stream RS decoding |
| 13 | Rational Refraction | robust rational-function interpolation |
| 16 | Congruence Matrix | linear congruences with 3 false rows (subset trial + CRT) |
| 16 | Prism Matrix | 6-channel linear encoder + output permutation |
| 18 | Field of Mirrors | recover unknown prime modulus from `(a*b+c) mod p` |
| 33 | Anonymous Erasure Rows | RS over F257 with lane permutation and erasures |
| 34 | Composite Register | affine map over F257 with erroneous probes |
| 38 | Stripe Morgue | polynomial-coded stripe reconstruction |
| 39 | Projective Alphabet | Möbius map over F257 ∪ {∞}, 9 false entries |
| 39 | Binary Lattice | affine GF(2)²⁰ map from noisy calibration |
| 41 | Feedback Cell | S←aS+b·in over F65537, back out the initial state |
| 43 | Phase Mesh | robust phase recovery mod p from pairwise differences |

### Number theory
| Archive | Record | Method |
|---|---|---|
| 7 | Residue Chronicle | CRT with affine-masked channels, damaged vectors dropped |
| 8 | Drift Register | clock `gain*t+bias+floor(t/period)` fit, outliers rejected |
| 14 | Exponent Ledger | brute-force discrete log per channel (order 2¹⁶), then match printable chars |
| 17 | Feedback Alphabet | periodic key + feedback mod 251 |
| 32 | Adjacent Powers | single 43-cycle permutation from p^k / p^(k+1) probes |
| 35 | Residue Mirror | quadratic root recovery + CRT below 2¹⁰⁵ |
| 37 | Mixed Radix | mixed-radix digits under unknown permutation |
| 45 | Drifted Public Clocks | integer quadratic clock fit, invert per target |

### Coding theory / compression
| Archive | Record | Method |
|---|---|---|
| 3 | Broken Telegraph: Lost Codebook | canonical Huffman code reconstruction |
| 15 | Scarred Inscription | consensus from 9 copies with 1 sub + 1 indel each, CRC check |
| 19 | Trellis Echo | rate-1/3 convolutional code, Viterbi decode |
| 20 | Sheared Codebook | Hamming(7,4) under unknown bit permutation + polarity |
| 25 | Redundant Delta Log | 5-replica majority over delta-XOR coding, CRC check |
| 28 | Textile Codec | inverse BWT (lost primary index) + MTF with unknown alphabet |
| 44 | Eight-Lane Stegogram | bit-permutation/mask + Hamming(7,4) |
| 45 | Fractional Press | exact arithmetic-coding decoder |

### Reversing small machines
| Archive | Record | Method |
|---|---|---|
| 5 | Clockwork Oracle: Scrambled Register Bus | opcode bijection + register-bus permutation from traces |
| 14 | Packed Oracle | instruction field order + XOR masks from damaged fixtures |
| 17 | State Echo | infer FSM from compound traces |
| 18 | Postfix Scriptorium | operator-tag bijection for a postfix calculator |
| 29 | Nonlinear Parity | degree-2 Boolean S-box recovery, then invert |
| 30 | State Bus | FSM walk from state 0 |
| 31 | Triangular Function | triangular quadratic bit map, invert bit by bit |
| 31 | Reversible Loom | reversible 2nd-order cellular automaton, run backwards |
| 47 | Two Half-Rounds | 2-round nibble Feistel with unlabelled F, G |
| 22 | Serpentine Film | boustrophedon rows + mask |
| 27 | Rotated Bit Bus | 32-bit permutation + mask with noisy probes |
| 28 | Column Cipher | block substitution + transposition |

### Geometry / signal / data forensics
| Archive | Record | Method |
|---|---|---|
| 3 | Meridian Ash: Broken Datum | signed-axis-permutation + scale + translation, RANSAC |
| 23 | Relative Datum | multi-frame 3-D datum graph, chain to F0 |
| 46 | Anonymous Scans | label-free 3-D point-cloud registration |
| 15 | Perspective Survey | robust homography, invert photographed point |
| 38 | Trajectory Forge | constant-acceleration track vs. false track |
| 36 | Black Pendulum: Phantom Clock | fixed-point mechanics, unknown tick shift |
| 4 | Projection Calc | grid from row/column sums + projections, 7 replaced |
| 5 | Resonance Kernel | 9-tap filter + bias, robust least squares |
| 4 | Glass Orchard: False Plates | BMP plate differencing with fiducial orientation |
| 8 | Mosaic of Salt: Damaged Tesserae | edge-matching 7×7 jigsaw of rotated PPM tiles |
| 24 | Phantom Choir: Detuned Pilot | clock-stretch from pilot, differential burst decode |
| 32 | Quiet Carrier: Overlapping Frames | spread-spectrum chip recovery with clock slip |
| 40 | Spectrum Card / Quadrature Watermark | Goertzel tone-pair decoding with unknown symbol map |
| 9 | Overlapping Export | cyclic fragment alignment on a 101-cell ring |
| 19 / 23 | Ghost Instrument / Interaction Ghost | robust integer regression, majority outliers |
| 21 | Hidden Dendrite | ultrametric → tree reconstruction |
| 21 | Fragment Pool | frame reassembly with BLAKE2s-96 hash chain |
| 22 | Signed Road Register | difference constraints with 6 false (robust ordering) |
| 24 | Carved Record Trail | SHA-256 parent-linked record chain |
| 29 | Network Projection | adjacency recovery from probe sums + vertex permutation |
| 30 | Matching Vault | registry alignment under axis perm/sign/offset |
| 34 | Last Logbook: Anonymous Media | rejoin anonymous half-records |
| 35 | Sable Grammar: Fractured Dialects | affix/morphology induction |
| 36 | Circular Bloom: Repeated Islands | de Bruijn assembly of circular genome with errors |
| 42 | Copper Ledger: Split Settlement | clock-sync + dedupe across two payment exports |
| 42 | Archive of Echoes: Broken Directory | two-revision block-format tree rebuild |
| 43 | Unglossed Register | prefix-free code segmentation without dictionary |

Archives 48–55 only reuse earlier types (Phase Mesh, Serpentine Film, Projective Alphabet, Trellis Echo, Ghost Instrument, Last Logbook, Sealed Cargo, Unglossed Register, Fragment Pool, Interaction Ghost, Congruence Matrix, Coupled Placement, Adjacent Powers, Copper Ledger) with fresh data, so the existing solvers finished the run.

---

## 8. Pitfalls hit along the way

1. **Duplicate CRC-valid dispatch parts.** Use `anchor_sha256` to choose the combo, never "first valid copy".
2. **Scapy defragment.** It produced false overlaps; manual reassembly is reliable.
3. **Reversible Loom (archive 31).** The spec's rotation direction was ambiguous, and my first answer made archive 32 fail to inflate. Fix: the solver emits all 8 candidate conventions and the driver keeps the one that decrypts. The correct one is rotation `W−r`, answer `53,42,130913789548732,107383732839376`.
4. **Ghost Instrument (archive 50, repeat).** More than half the readings are corrupted. 4,000 random model trials found no consistent model; raising it to 60,000 found the genuine one.
5. **Coupled Placement QAP.** CP-SAT stalled, so I switched to an 11! brute force in C.
6. **Answer ordering.** `prev` must follow the records' printed order inside the archive, not alphabetical order.

---

## 9. Result

```
TERMINAL 55 b'BYPASS_CTF{last_light_dispatch_bc8fe783552f2afacf5b184c5fdb749d}'
```

**Flag:** `BYPASS_CTF{last_light_dispatch_bc8fe783552f2afacf5b184c5fdb749d}`

---

## 10. Files in this folder

- `Last_Light_Dispatch_Writeup.md`: this document
- `solve/s3.py`: fragment reassembly + record parsing → `recs.pkl`
- `solve/s4.py`: dispatch combo selection + archive part grouping → `arch.pkl`
- `solve/drive.py`: chain driver (decrypt → solve → validate → advance)
- `solve/solvers.py`: all puzzle solvers (~2,800 lines)
- `solve/qap.c`: C brute-force for the QAP puzzle
- `solve/answers.json`: all 108 canonical answers, keyed `"<archive>:<record>"`

Reproduce:

```
python -I s3.py Last_Light_Dispatch.pcap
python -I s4.py
gcc -O2 -o qap.exe qap.c
python -I drive.py
```
