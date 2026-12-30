# Salt Lake Cipher

**Event:** BYPASS CTF
**Points:** 150
**Author:** jasuskixd
**Flag:** `BYPASS_CTF{7h3_7ru7h_5urv1v35_7h3_f1r3}`

---

## Overview

The JSON notebook has three nested layers, and only the first experiment is readable at the start.

1. **Experiments:** 44 maths problems, where the hash of each answer decrypts the next page. Page 45 is a token.
2. **Sealed archive:** the token unlocks a second JSON file with a damaged instrument called FC9. Repairing it gives a `DISPATCH-…` string.
3. **Inner chain:** the dispatch starts another 19 linked entries. The first 18 hold two puzzles each.
4. **Flag:** entry 19 decrypts to plain text.

Every step can be checked. The outer pages carry a SHA-256 digest, and the inner entries are zlib-compressed, so a wrong answer fails immediately.

---

## Layer 1 — The 44 experiments

Each answer, written as compact JSON, is hashed to give the key for the next page.

```python
text = json.dumps(result, separators=(",", ":"), ensure_ascii=True)
key = sha256(text)
page = ciphertext ^ (HMAC_SHA256(key, nonce + u32be(0)) + HMAC_SHA256(key, nonce + u32be(1)) + ...)
```

The exact JSON shape matters as much as the numbers: a flat list and a nested list hash differently. The stored digest settles which one is right.

Most pages are linear algebra or polynomial decoding over F257 or F65537. When rows are false, the solver fits random small subsets and keeps the fit that most rows agree with (RANSAC).

| # | Experiment | Approach |
| --- | --- | --- |
| 1 | Common conjugator | Solve BS = SA linearly from two pairs; keep the S that fits 5 of 7 |
| 2 | Common relabeling | Guess S[0], then propagate through the permutations |
| 3 | Composed polynomial | Reed-Solomon decode F, read h off the top coefficients, expand F in base h |
| 4 | Damaged Hermite tape | Drop each set of 3 rows; solve values and derivatives together |
| 5 | Spectral register | Newton's identities give the characteristic polynomial; brute-force its roots |
| 6 | Signed residue register | Square roots mod 6 primes, 64 sign choices, CRT, linear check |
| 7 | Cyclic field witness | Discrete logs mod 1000000007 |
| 8 | Noncommuting register | AX − XB = C as 16 linear equations |
| 9 | Projective iteration | RANSAC a Möbius matrix, then matrix exponentiation |
| 10 | Curve witness | Tabulate the first 16,000 multiples of G |
| 11 | Common monic factor | Euclidean GCD over F257 |
| 12 | Common subspace | Intersect through null spaces, then reduce to RREF |
| 13 | Unknown rank-one perturbation | det(M+X) is linear in X when X has rank one |
| 14 | Quadratic extension table | F257[w] arithmetic as 2×2 blocks, RANSAC on 7 rows |
| 15 | Quotient-ring parcel | Multiplication by A is a 17×17 matrix |
| 16 | Rational derivative tape | P − yQ = 0 and its derivative are linear; try sets of 4 rows |
| 17 | Projective plane calibration | Homography from cross products, RANSAC on 4 points |
| 18 | Formal inverse | Build the inverse series one coefficient at a time |
| 19 | Specified matrix root | Interpolate eigenvalue → smaller root, apply to M |
| 20 | Anonymous sum multiset | The largest remaining sum gives the next largest integer |
| 21 | Opposed matrix action | X = A⁻¹UB⁻¹, checked against V |
| 22 | Intersecting cyclic witnesses | Small discrete logs, then CRT |
| 23 | Irreducible factor register | Trial-divide by every rootless monic quadratic over F31 |
| 24 | Coupled polynomial observation | Interpolate A, decode B+kA, get k from the anchor |
| 25 | Triplet symmetric sampler | Decode the symmetric sums, then Hensel-lift the cubic's roots from x = 0 |
| 26 | Translated coefficient register | Try all 257 shifts |
| 27 | Divisor residue | Build G from the roots of F where Q = R |
| 28 | Different matrix observers | C is invertible, so X = C⁻¹D; exactly 7 entries of B disagree, as stated |
| 29 | Weighted relabeling | Match diagonals for positions, read weights from row 0 |
| 30 | Affine sampler relabeling | Interpolate F, try each a with b fixed by the first row |
| 31 | Projective equation deck | 9×9 linear system over F101 |
| 32 | Scratched evaluation strip | Reed-Solomon decode degree 7 with 6 errors |
| 33 | Subset moment seal | Try all 1,287 five-element subsets |
| 34 | Circular convolution field | Solve the circulant system |
| 35 | Sparse moment ledger | Prony's method: Hankel solve, roots, weights |
| 36 | Unknown linear dynamical matrix | Solve v[t+1] = Mv[t] from consecutive states |
| 37 | Quadratic polynomial pair | Solve A and B one coefficient at a time from A0 |
| 38 | Dilated coefficient register | Try all scales |
| 39 | Interpolation functional | Interpolate, then evaluate value, derivative and weighted sum |
| 40 | Sylvester matrix ledger | AX + XB = C as 25 linear equations |
| 41 | Symmetric transport | Solve Dv = output, then a dot product |
| 42 | Shuffled abscissa check | Anchors give a and b; interpolate and evaluate F |
| 43 | Pairwise field balance | Linear system in 7 unknowns |
| 44 | Rank-one residual fingerprint | D − AB has rank one; its first row is v |

---

## Page 45 — Archive token

```
168da72a4b6efa03db08f3aa2f702b6edb52bb6542a130f52df0eb9a2c4a1c61
```

---

## Layer 2 — The FC9 instrument

The sealed archive uses the same HMAC keystream, keyed with SHA-256 of the token. It inflates to **106,681 bytes**, and the hash matches. Inside is an instrument that needs repairing before the next chain will start.

1. **Modulus:** each bench row says `r = ab + c mod p`, so `p` divides `ab + c − r`. The prime **65539** divides **15 of the 18** rows.
2. **Calibration:** the tag is an affine map of `x`, and the export is an affine map of `y`. Voting over pairs of points finds both maps despite one or two bad rows each.
3. **Samples:** each row holds the sum and the product of two hidden degree-9 polynomials `A` and `B` at one point. Each stream has **44 samples**, **7 of them bad**. Berlekamp-Welch recovers `A+B` (degree 9) and `AB` (degree 18), and both flag the same 7 rows.
4. **Splitting the pair:** `(A−B)² = (A+B)² − 4AB`. A polynomial square root, taken from the top coefficient down, gives `A−B` and then `A` and `B`.
5. **Unpacking:** the coefficients, as big-endian 16-bit words, spell out a length, the text and a CRC32. The CRC confirms the order of the polynomials.

The result is:

```
DISPATCH-7273EA76C863A0149C0EB719A07BD38D95FB37F7FB16FD30
```

---

## Layer 3 — The inner chain

The answers to one entry are the key to the next, with the dispatch as the first key.

```python
stream = SHAKE256(b"AC" + u32be(index) + previous)   # index starts at 1
entry = zlib.decompress(ciphertext ^ stream)
previous = "\n".join(answers)                          # printed order, no trailing newline
```

Many puzzle types are shared with Cordyceps Transmission, with fresh data and sometimes a different file order.

| Entry | Puzzle | Approach |
| --- | --- | --- |
| 1 | Composite Register | RANSAC an affine map per cell over F257, then invert |
| 1 | Sheared Codebook | Match lanes to Hamming positions and polarity, then correct one error per word |
| 2 | Residue Chronicle | Fit gain and bias per channel, then CRT random subsets until 5 channels disagree |
| 2 | Two Half-Rounds | Read both 16-entry tables from the probes and run the rounds backwards |
| 3 | Unwritten Parities | GF(2) linear system for the 63 missing cells |
| 3 | Cipher Cages | CP-SAT; a second solve proves the grid is unique |
| 4 | Binary Lattice | Each output bit is affine over GF(2); fit on random subsets, then invert |
| 4 | Mixed Radix | Match digit columns to find the permutation |
| 5 | Split Codeword | Reed-Solomon decode with 5 errors, then brute-force the roots |
| 5 | Adjacent Powers | The permutation maps column 2 to column 3, so read it off and invert |
| 6 | Broken Telegraph: Lost Codebook | Try every length assignment and burst position until the CRC matches |
| 6 | Root Register | Evaluate at every residue mod 1000003 |
| 7 | Orphan Recurrence | Majority recurrence across streams, run backwards |
| 7 | Weighted Syntax | CKY parsing on (cost, tree string) |
| 8 | Unglossed Register | Constraint propagation on lexeme splits and the prefix-free rule |
| 8 | Parity-Coupled Permutation | XOR output pairs to cancel the shared parity |
| 9 | Residue Mirror | Quadratic roots per prime, tags pick the right one, then CRT |
| 9 | Serial Operators | Fit an affine map per letter, then undo the program |
| 10 | Sparse Quadratic Instrument | RANSAC over 29 monomials; 82 of 100 probes agree |
| 10 | Fractional Press | Arithmetic decoding with exact fractions |
| 11 | Rotated Bit Bus | Match each output bit to a source bit and polarity |
| 11 | Parity Cathedral: Twin Choirs | Decode sum and product, then a polynomial square root |
| 12 | Prism Matrix | Vote on the channel order, RANSAC an affine map mod 31, undo feedback |
| 12 | Field of Mirrors | Recover the prime and tag map, then split the pair as in layer 2 |
| 13 | Numbered Shares | Look up the disguised x values, then Reed-Solomon |
| 13 | Exponent Ledger | Discrete-log table base 3 mod 65537 |
| 14 | Triangular Function | Find the one quadratic term per bit, then invert bit by bit |
| 14 | Projective Alphabet | RANSAC a Möbius map over F257 |
| 15 | Frozen Recurrence | RANSAC 11 coefficients mod 65537 |
| 15 | Composite-Ring Cipher | RANSAC mod 2¹⁶, pivoting only on odd values |
| 16 | Column Cipher | Recover the transposition by substitution consistency |
| 16 | Interaction Ghost | Try all 15 product terms with an integer RANSAC fit |
| 17 | Carry Cipher | Outputs are linear in a, b and S; RANSAC, then run backwards |
| 17 | Trellis Echo | Brute-force masks and polarity on known inputs, then Viterbi |
| 18 | Integer Lifts | Undo the exact updates in reverse order |
| 18 | Latent Channel | Viterbi with lexicographic tie-breaking |

---

## Flag

Entry 19 inflates to 39 bytes of plain text:

```
BYPASS_CTF{7h3_7ru7h_5urv1v35_7h3_f1r3}
```

---

## Solver

The full solver, `solve_saltlake.py`, goes from the challenge file to the flag in about 10 seconds. Add `-v` to see the fit counts and checksum results.

```bash
pip install numpy sympy ortools
python3 solve_saltlake.py Salt_Lake_Cipher.json
```
