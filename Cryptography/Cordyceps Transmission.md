# Cordyceps Transmission

**Event:** BYPASS CTF
**Points:** 150
**Author:** jasuskixd
**Flag:** `BYPASS_CTF{4_wh15p3r_5urv1v3d_7h3_5p0r35}`

---

## Overview

The `.dat` file is a set of nested locks. Each layer hides its key inside data that has been damaged on purpose, but only within limits that can be corrected.

1. **Damaged records:** eleven error-correcting-code records in the header decode to a token, which unlocks the archive.
2. **Dispatch:** Reed-Solomon blocks inside the archive decode to a `DISPATCH-…` string, which unlocks folio 1.
3. **Folio chain:** 19 folios hold two puzzles each, and the answers to one folio are the key to the next.
4. **Flag:** entry 20 decrypts to plain text.

The chain checks itself. Every page is zlib-compressed before encryption, so one wrong character in an answer makes the next page fail to inflate.

---

## Stage 1 — The damaged records

Eleven records decode to **129 bytes** in total, and the hex of those bytes is the archive token.

The file starts with `SPC9`, then a little-endian 32-bit header length (**8482**), a JSON header and **84,260 bytes** of ciphertext. Each header record uses a different code:

| Record | Decoding |
| --- | --- |
| Extended Hamming (8,4) | Nearest codeword, 1 error |
| BCH-like cyclic (15,7), generator 465 | Nearest codeword, 2 errors |
| Golay (23,12), generator 2787 | Nearest codeword, 3 errors |
| First-order Reed-Muller (32,6) | Nearest codeword, 7 errors |
| Unstructured linear (28,9) | Nearest codeword over all 512, 3 errors |
| Convolutional, rate 1/2, taps 111 and 101 | Viterbi, zero-terminated |
| Prime-field evaluation code | Berlekamp-Welch over F257 |
| Quaternary majority | Majority vote per symbol |
| Product parity tiles | Row and column parity locate the flipped bit |
| Canonical prefix stream | Rebuild the canonical Huffman code from its lengths |
| Punctured parity projection | Brute-force each byte against the surviving parities |

The archive then opens with an HMAC keystream:

```python
key = sha256(token_hex_ascii)
stream = HMAC_SHA256(key, nonce + u32be(0)) + HMAC_SHA256(key, nonce + u32be(1)) + ...
stage2 = zlib.decompress(ciphertext ^ stream)
```

The result is **109,567 bytes**, and its SHA-256 matches the header.

---

## Stage 2 — The dispatch

Stage 2 is JSON with **eight blocks**, and each block is a degree-7 polynomial over **F257** evaluated at **21 points**. **Two** points per block are erased and exactly **five** of the remaining 19 are wrong.

Eight coefficients with five errors need at least `8 + 2×5 = 18` points, so Berlekamp-Welch recovers every block. The coefficients are the message bytes. Joined and trimmed to **57 bytes**, they give a string that passes its CRC32:

```
DISPATCH-A836A0D8EB07744711BE21F4D29E8EC2E191732CFEA89A7B
```

---

## Stage 3 — The folio chain

Each folio's key stream depends on every answer in the folio before it. The dispatch is the first key.

```python
stream = SHAKE256(b"SC" + u32be(index) + previous)   # index starts at 1
folio = zlib.decompress(ciphertext ^ stream)
previous = "\n".join(answers)                          # printed order, no trailing newline
```

Most puzzles fall to one of three ideas:

- **Outvote the noise:** fit a model on small random subsets and keep the one most rows agree with (RANSAC).
- **Decode it as Reed-Solomon:** false polynomial samples are just symbol errors.
- **Run it backwards:** once the parameters are known, invert the cipher or recurrence.

| Folio | Puzzle | Approach |
| --- | --- | --- |
| 1 | Projective Alphabet | RANSAC a Möbius map over F257, with infinity as 257 |
| 1 | Interaction Ghost | Try all 15 product terms with an integer RANSAC fit |
| 2 | Unglossed Register | Constraint propagation on lexeme splits and the prefix-free rule |
| 2 | Eight-Lane Stegogram | Match bit lanes and polarity, then correct Hamming(7,4) |
| 3 | Binary Lattice | Each output bit is affine over GF(2); fit on random subsets, then invert |
| 3 | Affine Transport | Brute-force ax + b mod 256, then undo the feedback |
| 4 | Sheared Codebook | Match lanes to Hamming positions and polarity, then correct one error per word |
| 4 | Projection Calc | CP-SAT with one fault flag per measurement |
| 5 | Exponent Ledger | Discrete-log table base 3 mod 65537 |
| 5 | Rotated Bit Bus | Match each output bit to a source bit and polarity |
| 6 | Textile Codec | Undo RLE, move-to-front and Burrows-Wheeler; follow the CRC chain |
| 6 | Archive of Echoes: Broken Directory | Parse both header formats, then backtrack from the terminal CRC |
| 7 | Parity-Coupled Permutation | XOR output pairs to cancel the shared parity |
| 7 | Latent Channel | Viterbi with lexicographic tie-breaking |
| 8 | Feedback Alphabet | Search multiplier and key period mod 251, majority key per position |
| 8 | Column Cipher | Recover the transposition by substitution consistency |
| 9 | Prism Matrix | Vote on the channel order, RANSAC an affine map mod 31, undo feedback |
| 9 | Root Register | Evaluate at every residue mod 1000003 |
| 10 | Anonymous Erasure Rows | Map lanes to x values, then interpolate |
| 10 | Phase Mesh | Vote on each phase through two-edge paths; flag edges that disagree |
| 11 | Carry Cipher | Outputs are linear in a, b and S; RANSAC, then run backwards |
| 11 | Field of Mirrors | Find the prime and tag map, decode sum and product, take a polynomial square root |
| 12 | Broken Telegraph: Lost Codebook | Try every length assignment and burst position until the CRC matches |
| 12 | Extension Field Bus | RANSAC an affine map over GF(2⁸) |
| 13 | Residue Chronicle | Fit each channel, then CRT random subsets until 5 channels disagree |
| 13 | Circular Multiplication | Solve a circulant system for the kernel, then for the message |
| 14 | Weighted Syntax | CKY parsing on (cost, tree string) |
| 14 | Unwritten Parities | GF(2) linear system for the 63 missing cells |
| 15 | Triangular Function | Find the one quadratic term per bit, then invert bit by bit |
| 15 | Scarred Inscription | Beam search on edit distance until length and CRC match |
| 16 | Stripe Morgue | Drop the two shards that break consistency, then interpolate |
| 16 | Sequence Alignment | Edit-distance DP, then a greedy walk preferring D, I, M |
| 17 | Parity Cathedral: Twin Choirs | Decode sum and product, then split them |
| 17 | Fractional Press | Arithmetic decoding with exact fractions |
| 18 | Resonance Kernel | RANSAC the filter taps, then try all 96 rotations |
| 18 | Frozen Recurrence | RANSAC 11 coefficients mod 65537 |
| 19 | Numbered Shares | Look up the disguised x values, then Reed-Solomon |
| 19 | Mixed Radix | Match digit columns to find the permutation |

The polynomial-pair puzzles (Field of Mirrors, Twin Choirs) share a trick. The unordered pair hides which value belongs to which polynomial, but `A+B` and `AB` don't depend on order. Decode those two, then `(A−B)² = (A+B)² − 4AB` gives `A` and `B` back.

---

## Flag

Entry 20 inflates straight to plain text:

```
BYPASS_CTF{4_wh15p3r_5urv1v3d_7h3_5p0r35}
```

---

## Solver

The full solver, `solve_cordyceps.py`, goes from the challenge file to the flag in about 13 seconds. Add `-v` to see the fit counts and checksum results.

```bash
pip install numpy sympy ortools
python3 solve_cordyceps.py Cordyceps_Transmission.dat
```
