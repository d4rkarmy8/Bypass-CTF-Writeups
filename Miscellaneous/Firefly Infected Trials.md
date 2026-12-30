# Firefly Infected Trials

## Result

**The challenge is solvable as supplied.** The exact terminal plaintext is:

```text
BYPASS_CTF{7h3_1mp05518l3_m4ch1n3_dr34m3d}
```

This is a 42-byte decrypted payload with no trailing newline, not a flag guessed
from the story. No live CTF scoreboard submission was performed.

The original file is 310,588 bytes and has SHA-256:

```text
9e28aead594649b53c15b2068a3a499be12a65c5a0d64f4f00cda2de629e3ffa
```

## Structure

The uploaded notebook is a two-level puzzle chain. Its visible first experiment
is followed by 33 encrypted pages: experiments 2 through 33 and a final archive
token. That makes **33 outer puzzle records**. The restored archive then contains
20 encrypted entries: **19 batches of two cases**, followed by the terminal flag.
Thus **71 puzzle records** must be solved, in addition to decoding the dispatch
transport.

The algorithms do not attack SHA-256 or guess a password dictionary. They recover
the exact answers to the supplied experiments and use those answers as the
specified key material.

## 1. Outer notebook

For outer answer `answer_i`, serialize exactly as instructed:

```python
encoded = json.dumps(answer_i, separators=(',', ':'), ensure_ascii=True).encode()
key = hashlib.sha256(encoded).digest()
```

There is no trailing newline. Each next-page keystream is the concatenation of
32-byte blocks:

```text
SHA3-256(key || decoded_nonce || counter_as_4_big_endian_bytes)
```

The counter starts at zero. XOR the keystream with the hex-decoded ciphertext.
Every recovered plaintext must match the corresponding SHA-256 digest in the
original file before it is accepted.

The opening experiment has nine primary input wires and seventeen internal
binary gates. Its recovered gate names, in printed order, are:

```json
["OR","NOR","NOR","NOR","NAND","NAND","XNOR","NAND","OR","NOR","AND","XOR","AND","NOR","NAND","OR","OR"]
```

Forward simulation accounts for exactly thirteen trace rows containing one
false internal bit each. This answer decrypts experiment 2 and passes its hash.
The remaining outer records require circuit inference, reversible execution,
Boolean and ternary logic, exact counts, graph selection, finite-state machines,
and polynomial arithmetic.

The last outer record, Parity compatibility, has no compatible assignment.
The correct answer is `[]`; this is not a broken stage. Its canonical JSON
unlocks the following ASCII archive token:

```text
29f14f58e2172cf056fd421ac309230a2667ddba48e239d087505d3788d1dbbd
```

All **33 advertised outer-page SHA-256 checks pass**, including the token page.

## 2. Sealed archive and dispatch

Hash the token's ASCII characters directly. Do not hex-decode the token first.
The archive descriptor specifies HMAC-SHA256 blocks:

```text
key = SHA256(token_ascii)
stream_block = HMAC-SHA256(key, nonce || uint32be(counter))
```

Base64-decode the archived ciphertext, XOR with the concatenated stream, and
inflate with zlib. The recovered JSON is **245,156 bytes**, matching the original
descriptor exactly. Its SHA-256 is:

```text
36d5b0457e6809333fbfdfa32872a657e3f67f8c1e3156fd4bb3adc5d26d18df
```

The dispatch is encoded in eight blocks of parity observations. Solving each
64-variable linear system over GF(2) gives a full-rank result. Pack the integers
as little-endian eight-byte blocks and trim to the specified 57 bytes. The
resulting dispatch is:

```text
DISPATCH-5046693F11014701A87C8C3F8CB592D3EEE7A8B38E13A2AA
```

Its CRC32 is **1603412823**, matching the archive configuration.

## 3. Inner two-case batches

For inner entry 1, the previous string is the dispatch. After solving a batch,
the previous string is its two canonical answers joined by a single LF byte,
without a trailing LF. The inner keystream is:

```text
SHAKE256(ASCII("IL") || uint32be(entry_number) || UTF8(previous_string))
```

Generate exactly the ciphertext length, XOR, and inflate with zlib. The entry
number is one-based. Entries 1 through 19 are JSON puzzle batches; entry 20 is
the flag plaintext.

Examples of independently checked results:

| Record | Recovered result |
|---|---|
| Coupled Placement | Unique optimum **7,675**; sites `3,8,4,5,1,0,7,2,6,9,10` |
| Residue Chronicle | Corrupt capture channels `C02,C07,C14,C17,C19`; reconstructed integer passes its SHA-256 check |
| Sheared Codebook | Bit order `1,6,0,5,3,2,4`, polarity `1101110`; 183 corrected codewords and a valid message CRC |
| Sparse Quadratic Instrument | Eight nonzero cross terms, exactly 18 false observations, matching answer SHA-256 |
| Interference Spectrum | Minimum cost **903**, vector `003322221311213121300` |
| Mutual Preference | One stable matching, total cost **2,270** |
| Projection Calc | False readings `H01,H04,H05,H13,H29,H38,H52` |
| Ghost Instrument | Genuine coefficients `-16,-22,-7,-9,-17,-1,-21,-17,1`; gain 3, bias -8 |
| Fracture Plane | 53 noncrossing diagonals, total cost **42,477** |
| Balanced Severance | Minimum cut **1,760**, left side `0,5,6,9,10,11,13,15,17,19,20` |
| Nonlinear Parity | All 256 outputs form a permutation; 25 single-bit calibration errors; recovered message CRC passes |
| Rotated Bit Bus | Exactly nine single-bit calibration errors; recovered ASCII answer hash passes |

The sensor case is an intentional trap: the most common A model is not the
requested model. The decoy rejects 23 A rows and 73 B rows. The genuine model
rejects **25 A rows and 37 B rows**, matching both supplied counts. Calibration
also determines the feature permutation `1,0,5,2,7,3,4,6`.

In the final batch, both canonical answers successfully decrypt entry 20 to the
flag shown above.

## 4. Reproducibility and limits

The packaged solver was replayed from the original upload into a new, empty
output directory. The replay was executed in three checkpointed foreground runs;
every stage recomputed its answers from that run's recovered observations. It
never read answers from the initial solve.

A byte-for-byte comparison against the initial solve covered **108 files**:
33 outer canonical answers, 33 outer plaintext pages, 19 inner canonical answer
pairs, 20 inner plaintext entries, plus the restored archive, dispatch, and flag.
Every comparison passed. Logs and the full comparison report are included.

The first nonogram implementation used SMT. The packaged implementation instead
uses exact line-domain propagation and search, establishes uniqueness in 15
search nodes, and reproduces the same 576-bit answer. This also supplies an
independent check of that larger reconstruction problem.

The standard-library-only `verify_evidence.py` independently reconstructs the
full decryption chain using the included saved answers. It checks all original
outer digests, archive size/hash, dispatch CRC, and every saved inner plaintext.
It verifies the answer chain; it does not itself re-solve all mathematical
puzzles. For that, use `run.py`.

The terminal flag's SHA-256, computed for reproducibility, is:

```text
89f79858e217dca4562cfb04edcf50b031d09f11b428f5d542a4279e5cb86b97
```

This flag hash and the inner plaintext hashes in the verification report are
computed evidence, not separately advertised terminal checksums. The conclusion
is verified against the supplied artifact, not a live scoreboard.

## Running the solution

With Python 3.10+, a C++17 compiler callable as `g++`, and the listed libraries:

```bash
python -m pip install -r requirements.txt
python run.py original/Firefly_Infected_Trials.json
```

For quick verification of the supplied evidence, without third-party Python
packages:

```bash
python verify_evidence.py
```

See `README.md` for library discovery, output directories, and checkpointing.

## Outer record index

| Record | Name | Method |
|---|---|---|
| L01 | Anonymous gate bench | Infer the six possible binary gate operations from traces; forward-simulate the recovered circuit and verify exactly 13 single-bit corruptions. |
| L02 | Unlabeled circuit inputs | Enumerate pairs of primary input wires for each named gate; verify nine corrupted output cells. |
| L03 | Opaque combinational module | Enumerate unknown AND/OR/XOR/XNOR labels subject to the fixed gates and all tapped-output observations. |
| L04 | Unordered reversible gates | Bit-pack the calibration experiments, search reversible gate orderings, and reverse the terminal state. |
| L05 | Faulted controller | Enumerate the two changed gate labels and compare the resulting controller traces. |
| L06 | Decision register | Build the ordered decision structure, merge identical subfunctions, and eliminate redundant nodes. |
| L07 | Signal reliability | Enumerate primary-input assignments with exact rational probabilities, preserving reconvergent dependencies. |
| L08 | Minimal sum of products | Enumerate valid implicants, reduce to prime implicants, and solve the requested lexicographic covering objective. |
| L09 | Safety interlock | Solve the Boolean interlocks with Z3; block the recovered assignment to verify uniqueness. |
| L10 | Three-valued gate bank | Infer each ternary gate operation and validate the specified ten false observations. |
| L11 | Unlabeled multiplexers | Identify multiplexer selectors and data-wire assignments from the observations. |
| L12 | Comparator memory | Reverse the comparator sequence using its recorded swap decisions; validate by forward replay. |
| L13 | Carryless cell bus | Invert carryless multiplication using binary-polynomial arithmetic. |
| L14 | Stable interlock states | Compute the extremal fixed points of the monotone interlock equations. |
| L15 | Weighted interlock count | Enumerate satisfying switch assignments and accumulate the requested exact weighted count. |
| L16 | Transport-delay waveform | Use a transport-delay event queue, preserving simultaneous-event and insertion-order semantics. |
| L17 | Threshold cell calibration | Fit integer affine calibration coefficients and verify the twelve unit-sized erroneous measurements. |
| L18 | Corrupted parity cell | Enumerate the parity mask and constant under the stated corruption criterion. |
| L19 | Emergency contacts | Enumerate the minimum-weight contact set satisfying the coverage requirements. |
| L20 | Mutually exclusive switches | Enumerate compatible switch subsets and apply the stated objective and tie-break. |
| L21 | Signed Boolean spectrum | Invert the signed Boolean spectrum to recover the truth vector. |
| L22 | Unknown shift recurrence | Recover the shift-register state, feedback rule, and requested continuation. |
| L23 | Single-fault propagation | Simulate the circuit under each single fault and record its propagated effects. |
| L24 | Switch permutation cycles | Compose the switch permutations and enumerate their cycles. |
| L25 | Distinguishing sequences | Run product-automaton breadth-first searches; preserve null for indistinguishable state pairs. |
| L26 | Toggle sensitivity | Enumerate input-toggle sensitivities from the Boolean circuit. |
| L27 | Probe column assignment | Match complete gate trace columns; choose the smallest matching index, including allowed duplicates. |
| L28 | Hamming interconnect | Compute the requested pairwise Hamming-weight results. |
| L29 | Affine latch orbit | Iterate the affine latch transformation and identify its orbit structure. |
| L30 | Backbone interlocks | Enumerate satisfying assignments and intersect their true/false bits to obtain the backbone. |
| L31 | Automaton word counts | Count accepted automaton words by dynamic programming. |
| L32 | Noisy majority calibration | Enumerate the assignment minimizing weighted disagreement with majority observations. |
| L33 | Parity compatibility | Enumerate parity-compatible assignments; the correct result is the empty list, which unlocks the archive token. |

## Inner record index

| Batch | First case and method | Second case and method |
|---|---|---|
| 01 | **Reversible Loom**: Enumerate the cellular rule and exported rotation, then rewind 3,612 reversible updates. | **Unwritten Parities**: Solve the erased-cell parity equations over GF(2) and verify the checksum. |
| 02 | **Parity Cathedral: Twin Choirs**: Use error-correcting polynomial reconstruction on unordered-pair sums; recover the product and split the two degree-seven polynomials. | **Latent Channel**: Dynamic programming over hidden states, preserving cost and lexicographic path tie-breaking. |
| 03 | **Clockwork Oracle: Scrambled Register Bus**: Enumerate byte-opcode semantics, infer the register export permutation, and reverse the compound program. | **Predicate Machine**: Infer predicate moduli from compound traces and reverse the guarded operations. |
| 04 | **Ivory Mosaic: Missing Runs**: Enumerate compatible run completions and line patterns; propagate row/column constraints, quadrant totals, and diagonal totals. Exact search establishes uniqueness. | **Adjacent Powers**: Infer the underlying permutation from adjacent powers and invert the target values. |
| 05 | **Twofold Inventory**: Meet in the middle on the two exact measurement totals and five class counts. | **Coupled Placement**: Exact branch-and-bound quadratic assignment; unique minimum cost 7,675. |
| 06 | **Sealed Cargo**: Subset dynamic programming for the minimum number of capacity- and incompatibility-respecting bins. | **Halfword Machine**: Infer seven halfword opcode meanings and reverse the 16-bit machine. |
| 07 | **Residue Chronicle**: Fit noisy channel gains/biases modulo their primes, enumerate five excluded capture channels, and reconstruct by CRT. | **Packed Oracle**: Recover instruction-field order and masks, then opcode semantics and the register export permutation. |
| 08 | **Network Projection**: Recover the exported vertex order, robustly fit adjacency rows, and check symmetry, zero diagonal, and measurement residuals. | **Fragmented Seating**: Exact integer constraint solving followed by a uniqueness check. |
| 09 | **Postfix Scriptorium**: Enumerate six postfix-operator semantics while allowing five altered calibration results; decode and check the CRC. | **Cipher Cages**: Solve the 8-by-8 Latin grid with cage sums and givens, then verify uniqueness. |
| 10 | **Physical Instruction Bus**: Recover physical instruction layout/masks and four opcode meanings; reverse the program. | **Sheared Codebook**: Recover bit permutation and polarities, deinterleave tagged planes, correct Hamming words, and check the message CRC. |
| 11 | **Sparse Quadratic Instrument**: Deterministic robust sampling and finite-field elimination recover the sparse quadratic coefficients; verify exactly 18 false probes. | **Weighted Syntax**: Weighted interval parsing dynamic programming with serialized-tree lexicographic tie-breaking. |
| 12 | **Triangular Function**: Fit the lower-triangular algebraic-normal-form equations and invert each block in bit order. | **Interference Spectrum**: Exact constrained coloring search; minimum total cost 903. |
| 13 | **Mutual Preference**: Enumerate stable bijections and minimize the placement objective. | **Projection Calc**: Robust linear reconstruction of the bounded integer grid; verify all trusted totals and identify seven false projections. |
| 14 | **State Bus**: Invert the state-specific output bijections while tracking the current state. | **Binary Lattice**: Robust GF(2) consensus for each affine output bit, then full-rank inversion of every captured block. |
| 15 | **Polyform Foundry**: Enumerate anchored dihedral placements and solve the exact-cover problem; verify its unique complete tiling. | **Ghost Instrument: Coupled Sensors**: Recover feature permutation, quantized gain and bias, and both coherent candidate models; select the one meeting both instruments' rejection counts. |
| 16 | **Serial Operators**: Recover affine operators over F65537 and reverse their ordered composition. | **Integer Lifts**: Reverse each exact integer square-addition update, then replay forward. |
| 17 | **Parity-Coupled Permutation**: Recover affine output functions, confirm the common parity/permutation structure and 17 single-bit errors, then decode ASCII. | **Subset Transcript**: Meet in the middle on exact cardinality, weighted sum, and cubed-index checksum. |
| 18 | **Fracture Plane**: Interval dynamic programming for noncrossing triangulation, including endpoint-pair tie-breaking; minimum 42,477. | **Balanced Severance**: Enumerate balanced quota-respecting partitions; minimum cut 1,760. |
| 19 | **Nonlinear Parity**: Fit degree-at-most-two Boolean functions, establish all 256 permutation outputs, invert the message, and verify CRC. | **Rotated Bit Bus**: Recover the bit permutation and XOR polarities, verify nine single-bit errors, and decode little-endian ASCII. |
