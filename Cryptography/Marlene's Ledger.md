# Marlene's Ledger

## Result

**Solved and locally verified.**

```text
BYPASS_CTF{m3rcy_w45_n3v3r_4_num83r}
```

The flag is the literal plaintext of notebook record 24. It is not a guessed wrapper around an intermediate token. All four opening experiments and all 23 notebook puzzles were solved from the supplied observations.

The exact 36-byte final plaintext, with **no trailing newline**, has SHA-256:

```text
0354c69f5071b4cb88e4dded8763e797643df46288837a27d97fbec54a9a8e66
```

This equals the hash stored for the final encrypted record in the original challenge.

No competition-server submission was made. “Verified” here means that the supplied file's full decryption chain and its integrity checks reproduce the flag.

## 1. Input and reproducibility

| Property | Value |
|---|---|
| Original file | `Marlenes_Ledger.json` |
| Size | 69,141 bytes |
| Input SHA-256 | `da894fd710edc3eda346aae8bf676afb3d7df63cc0f4d359be446260173199c5` |
| Opening experiments | 4 |
| Encrypted notebook records | 24 |
| Notebook puzzles | 23 |
| Final record | Literal flag |
| Runtime requirements | Python 3.10 or later; standard library only |

Place the solver and the original JSON in the same directory, then run:

```bash
python solve_marlenes_ledger.py Marlenes_Ledger.json --out recovered
```

There is **no pip installation step**. The complete source is included near the end of this document. The separate `solve_marlenes_ledger.py` file contains the same source.

The solver does not read saved answers, a recovered key, or the output files bundled for reference. It computes the opening answers and then derives each subsequent answer from the page it has just decrypted.

Output structure:

```text
recovered/
  calibration.json          # Four opening answers and the derived native token
  answers.json              # All 23 exact canonical answer strings
  details.json              # Recovered models, error locations, and other evidence
  verification.json         # Input hash and all 24 plaintext-hash checks
  flag.txt                  # Convenient newline-terminated flag text
  records/01.txt ... 24.txt # Exact decrypted bytes; these match the page hashes
  notes/01.json ... 23.json # Pretty-printed puzzle specifications
  canonical_answers/
    01.txt ... 23.txt        # Exact answer strings, without trailing newlines
```

The optional `tests/test_solver.py` included in the ZIP re-runs the entire solve and checks rejection of incorrect keys, malformed Base64 and a wrong plaintext hash.

## 2. Overall structure

```text
Four calibration puzzles
  -> compact JSON serialization of the four answers
  -> SHA-256 lowercase hexadecimal token
  -> decrypt record 1
  -> solve puzzle 1 to obtain its exact canonical answer
  -> decrypt record 2
  -> ...
  -> solve puzzle 23
  -> decrypt record 24
  -> literal flag
```

There is no need to brute-force SHA-256 or HMAC. The missing keys are derived from recoverable mathematical results. Corrupted observations are identified by redundancy and checked against the stated fault model.

## 3. Solve the four opening experiments

### 3.1 Linear register over F257

For each of the four output coordinates, recover one row of the unknown 4-by-6 matrix. A known probe gives a modular linear equation:

$$y_j = \sum_{i=0}^5 M_{j,i}x_i \pmod{257}.$$

Treat `null` as an erased observation, **not zero**. Solve each output row independently using the remaining probes. Gauss–Jordan elimination is done modulo 257, and the overdetermined system checks all retained equations.

Recovered matrix:

```json
[
  [
    97,
    131,
    32,
    256,
    22,
    196
  ],
  [
    122,
    197,
    201,
    254,
    231,
    184
  ],
  [
    20,
    11,
    114,
    253,
    60,
    250
  ],
  [
    134,
    251,
    138,
    8,
    246,
    208
  ]
]
```

All 62 non-erased scalar output observations agree.

### 3.2 Damaged polynomial over F65537

The unknown polynomial has degree at most six, and exactly five of 18 recorded values are wrong.

Use an error-locator polynomial:

$$E(X)=X^5+e_4X^4+\cdots+e_0,$$

and a polynomial $Q(X)=P(X)E(X)$ of degree at most 11. Every observation, including a bad one whose x-coordinate is a root of E, satisfies:

$$Q(x_i)-y_i\sum_{j=0}^4 e_jx_i^j=y_ix_i^5.$$

These are linear equations in the 12 Q coefficients and five free E coefficients. Solve over F65537, divide Q by E, require zero remainder, and evaluate the recovered P on every original row.

Constant-first coefficients:

```text
56577,2498,16265,103,62389,62203,61280
```

Corrupt **zero-based row indices**, sorted:

```text
4,6,8,12,13
```

Do not return the corrupt x-coordinates at this stage: the rule explicitly asks for row indices.

### 3.3 Residue seal

For pairwise coprime moduli $m_i$ and residues $r_i$, let $M=\prod m_i$. The least nonnegative solution is:

$$M_i=M/m_i,\quad u_i=M_i^{-1}\pmod{m_i},\quad N=\left(\sum_i r_iM_iu_i\right)\bmod M.$$

Here the inverse is taken modulo the corresponding $m_i$; the implementation places the operations explicitly.

Recovered integer:

```text
12888184656
```

Check all five original residues.

### 3.4 Subset moments

There are only $\binom{12}{6}=924$ candidate six-element subsets. Test each against all six power sums:

$$\sum_{i\in S} a_i^k \equiv m_k\pmod{257},\qquad k=1,\ldots,6.$$

Exactly one subset passes. Its selected zero-based indices are:

```text
0,1,2,3,10,11
```

### 3.5 Construct the native token

The JSON value is an array in this precise order:

```text
[
  matrix_rows,
  [polynomial_coefficients, sorted_corrupt_row_indices],
  residue_seal_integer,
  sorted_subset_indices
]
```

Serialize with compact separators, ASCII escaping enabled, and no added newline. Do **not** stringify each sub-answer separately.

Exact serialization:

```json
[[[97,131,32,256,22,196],[122,197,201,254,231,184],[20,11,114,253,60,250],[134,251,138,8,246,208]],[[56577,2498,16265,103,62389,62203,61280],[4,6,8,12,13]],12888184656,[0,1,2,3,10,11]]
```

Hash those ASCII bytes with SHA-256 and take lowercase hexadecimal:

```text
f7ddea4dabbab952353ab272d44057c3f9c67275041c56f4ec23fd01524f3cc2
```

## 4. Open each sealed page

Salt, decoded from hexadecimal to 16 raw bytes:

```text
346bd15ff5bc0cbaf0a497a99a4772e8
```

For record n, where n starts at **1**, use the previous answer as an exact UTF-8 string:

$$K_n=\operatorname{SHA256}(\operatorname{UTF8}(A_{n-1})\,\|\,\text{salt bytes}).$$

For the first record, $A_0$ is the 64-character lowercase hexadecimal native token, **not** its 32-byte binary digest.

Generate keystream blocks using counter c starting at **0**:

$$S_c=\operatorname{HMAC-SHA256}\bigl(K_n,\operatorname{uint16be}(n)\,\|\,\operatorname{uint32be}(c)\bigr).$$

Base64-decode the body. Concatenate enough keystream blocks, XOR against the body, zlib-decompress the result, and compare SHA-256 of the **decompressed plaintext bytes** to the record's supplied hash.

The implementation uses `struct.pack(">HI", n, counter)`. Both integer fields are big-endian. The key uses the raw salt bytes, not the printable salt string.

Each decrypted puzzle supplies its own canonical answer format. Those exact answer bytes become the next key input, with **no trailing newline**.

## 5. Notebook puzzle roadmap

The following descriptive names are labels used by this write-up; the original pages identify themselves by note number.

| Record | Puzzle | Recovery method |
|---:|---|---|
| 1 | Permuted affine encoder with feedback | Consensus permutation; robust affine fit over F31; undo chained feedback |
| 2 | Damaged recurrence experiments | Fit order-11 coefficients; replay each trace; forecast 32 values |
| 3 | Noisy 20-bit affine encoder | Robust GF(2) affine-row recovery; invert 47 captured words |
| 4 | Unknown modulus and unordered polynomial pairs | Recover p and tag map; decode sum/product polynomials; split discriminant |
| 5 | Corrupted phase-difference mesh | Two-hop phase voting; check every edge |
| 6 | Faulty modular clock bank | Correct channel calibrations; enumerate 5 discarded residues; CRT + SHA-256 |
| 7 | Minimum-cost weighted parse | Interval dynamic programming with exact lexical tie-breaking |
| 8 | Triangular quadratic bit map | Enumerate quadratic pairs; solve lower-bit parities; invert low to high |
| 9 | Weighted subset with cubic checksum | Meet-in-the-middle on count, weighted sum, and cubic sum |
| 10 | Periodic feedback cipher | Search period and multiplier; consensus key; replay the damaged observation |
| 11 | Two-round nibble network | Learn F and G directly; undo the two XOR steps |
| 12 | Corrupted linear congruence tables | Enumerate three excluded rows per table; modular elimination; CRT |
| 13 | Affine encoder with an evolving state | Linearize the hidden state; solve a, b and initial state; invert |
| 14 | Damaged polynomial and its roots | Berlekamp-Welch decoding; enumerate and verify nine roots |
| 15 | Affine map over GF(2^8) | GF256 arithmetic with polynomial 0x11b; robust fit; invert blocks |
| 16 | Reverse an authentic recurrence | Identify authentic recurrence; run it backward for 96 values |
| 17 | Recover a prefix-free inscription dictionary | Segmentation constraint propagation and search; prefix decoding |
| 18 | Sparse integer interaction model | Enumerate feature pairs; fit bounded coefficients; exact integer consensus |
| 19 | Reconstruct a binary detector image | GF(2) elimination of trusted known cells and parity constraints |
| 20 | Eight exponentiation channels | Discrete-log table; invert odd exponents modulo 65536 |
| 21 | Tagged roots and CRT | Select tagged roots; CRT; check the 105-bit bound |
| 22 | Exact polynomial factorization | Evaluate all field elements; multiply recovered linear factors |
| 23 | Permutation with a shared parity | Robust GF(2) fit; extract common parity and permutation; invert |
| 24 | Final flag | Decrypt with answer 23 and verify the final plaintext SHA-256 |

### 5.1. Record 1: Permuted affine encoder with feedback

Let `perm[j]` identify which canonical coordinate appears on exported lane j. Recover the permutation by counting the 12 label comparisons; the winning mapping agrees with nine, leaving the required three damaged comparisons.

After undoing the permutation, fit the affine model over F31:

$$y=A x+b.$$

Seven complete samples determine a candidate six-input affine model. A fixed-seed consensus search fits candidate subsets and checks all 36 calibration samples. The accepted model disagrees with exactly nine IDs, and its 6-by-6 linear part is invertible.

For the capture, let f be the previous **canonical output**, initially `initial_feedback`. Decode each exported block to canonical y, then compute:

$$m=A^{-1}(y-b)-f\pmod{31},\qquad f\leftarrow y.$$

Decode the recovered field elements with the supplied 31-character alphabet. The 78-character message passes CRC32. Reusing the exported block or previous plaintext as feedback would be incorrect.

Recovered parameters:

```json
{
  "permutation": [
    5,
    3,
    2,
    1,
    4,
    0
  ],
  "matrix": [
    [
      5,
      13,
      10,
      3,
      24,
      7
    ],
    [
      12,
      2,
      24,
      27,
      5,
      28
    ],
    [
      22,
      14,
      22,
      6,
      29,
      10
    ],
    [
      15,
      17,
      20,
      2,
      27,
      6
    ],
    [
      0,
      10,
      3,
      14,
      25,
      26
    ],
    [
      24,
      16,
      0,
      14,
      19,
      13
    ]
  ],
  "bias": [
    29,
    20,
    29,
    22,
    6,
    14
  ],
  "bad_ids": [
    "K05",
    "K10",
    "K18",
    "K23",
    "K25",
    "K26",
    "K27",
    "K30",
    "K35"
  ]
}
```

### 5.2. Record 2: Damaged recurrence experiments

Each trace starts with 11 exact seed values, ordered oldest first. The recurrence uses coefficients in the opposite, newest-first order:

$$s_t=\sum_{j=0}^{10}c_j s_{t-1-j}\pmod{65537}.$$

Use the first post-seed value from a sampled set of 11 traces to solve for c. Most traces have not yet encountered their single damaged observation. For each candidate, rebuild every trace from its exact seed and require **one and only one** differing post-seed observation in each of the 70 traces.

Do not feed the corrupted recorded values back into the recurrence. They are errors in the observation log, not changes to the underlying experiment.

With the accepted coefficients, advance the new `terminal_seed` 32 times. Return the coefficient vector, `|`, and the 32 forecasts. The exact answer is in Appendix A.

### 5.3. Record 3: Noisy 20-bit affine encoder

Treat each output bit as an affine Boolean equation:

$$y_j=\operatorname{parity}(m_j\mathbin{\&}x)\oplus b_j.$$

Append a constant bit to the input integer, so the mask can include its bias. Sample 21 probes, solve the 21-unknown GF(2) system, and validate each recovered output mask on all 95 probes. Accept a row only within `max_faults_per_output_bit`; repeat until all 20 output masks are found.

The recovered calibration has nine erroneous bits in total, with at most two errors in any one output bit's observations. That is within the supplied per-bit bound of nine.

For each of 47 fault-free captured integers, solve the resulting 20-by-20 GF(2) system and re-encode to check the inverse. Return each integer as exactly **five lowercase hexadecimal digits**, including leading zeros, joined with commas. This stage does not ask for ASCII.

### 5.4. Record 4: Unknown modulus and unordered polynomial pairs

First recover the missing prime. Test primes in `[65000,66000]` against `result=(a*b+c) mod p`; only one leaves exactly five false register tests. Recover the affine tag map `tag=gain*x+bias mod p` from pairs of tag samples, requiring exactly three mismatches.

The recovered parameters are:

```text
prime = 65539
gain  = 23288
bias  = 11866
```

Undo the tag map. For each unordered pair `(u,v)`, construct its symmetric sum `u+v` and product `u*v`. These are evaluations of `S=f+g`, degree at most eight, and `P=f*g`, degree at most sixteen. Use error-locating polynomial recovery on both, allowing eight corrupt pairs, and require the same bad x-coordinates.

Now:

$$D=S^2-4P=(f-g)^2.$$

Recover the polynomial square root R from its highest coefficient downward, then verify **all** coefficients of `R^2=D`. The nonzero leading coefficient is guaranteed by the distinct leading coefficients of f and g. Finally:

$$f=(S+R)/2,\qquad g=(S-R)/2.$$

Sort the two constant-first coefficient vectors lexicographically as integer lists, not as strings. Re-evaluate both at all 38 actual x-values to identify the eight bad points. This page asks for bad **evaluation points**, unlike the opening polynomial puzzle.

### 5.5. Record 5: Corrupted phase-difference mesh

There are 55 nodes and one measurement for every unordered pair, giving 1,485 edges. The anchor is exactly `R00=214` over F257.

Store both directed versions of every edge, negating the delta for the reverse direction. Each intermediate node k supplies an independent two-hop estimate:

$$\phi_v=\phi_{\mathrm{anchor}}+
\Delta_{\mathrm{anchor},k}+\Delta_{k,v}\pmod{257}.$$

Take the modal estimate among the 53 possible intermediate nodes for each non-anchor node. In this instance the winning count is at least 30 for every node, so each winner is also a strict majority.

Check every original edge against the recovered phases. Exactly 260 disagree, as required. Return phases in the **supplied node order**, then `|`, then all 260 edge IDs sorted ascending.

The long canonical answer is preserved in full in Appendix A and `recovered/canonical_answers/05.txt`; it must not be abbreviated when deriving the next key.

### 5.6. Record 6: Faulty modular clock bank

Each of 24 prime channels has its own affine calibration. For a candidate pair of valid test vectors:

$$a=(y_2-y_1)(x_2-x_1)^{-1}\pmod p,\qquad b=y_1-a x_1.$$

Enumerate pairs and retain the unique nonzero-gain calibration with exactly two mismatches among that channel's 13 test vectors. Convert its captured value to the underlying residue `(captured-b)*a^(-1) mod p`.

Five main capture channels are false. Enumerate the `C(24,5)=42,504` possible excluded-channel sets. An efficient implementation first computes the CRT solution R over the product M of all moduli. For a retained subset, `R mod M_subset` is already the CRT solution for that subset, even when the excluded readings were wrong.

Reject values outside `[0,2^150)`, then hash the candidate's **19-byte big-endian integer encoding**. Do not hash decimal text here. Recheck all 24 residues and require exactly five false channels.

Recovered integer and corrupt channels:

```text
1233340750076291987966686893235735894481165963
C02,C11,C15,C18,C22
```

### 5.7. Record 7: Minimum-cost weighted parse

Use interval dynamic programming. For each interval `[i,j)` and nonterminal A, keep:

```text
(minimum_total_cost, lexicographically_smallest_serialized_tree)
```

Initialize one-terminal intervals from `leaf_costs`, using the required serialization such as `A(2)`. For longer intervals, enumerate every split and every rule whose parent is A. Combine optimal left and right subtrees, add the rule cost, and select the smallest `(cost, tree)` tuple.

This implements the required lexical tie-break **after** minimizing total cost. It is not enough to output an arbitrary minimum-cost parse.

For the supplied 22 terminals with root A, the optimum cost is **96**. The exact no-space tree is included in Appendix A.

### 5.8. Record 8: Triangular quadratic bit map

Bit i depends only on input bit i and lower bits:

$$y_i=x_i\oplus b_i\oplus
\operatorname{parity}(m_i\mathbin{\&}x)
\oplus x_a x_b,$$

where `a<b<i`; the final quadratic term is absent for bits zero and one.

For every possible lower-bit pair at bit i, subtract its product in GF(2), then solve for the remaining constant and lower-bit linear mask using all 360 probes. Exactly one pair-and-mask model fits for each bit.

Invert each target word from low bits to high bits. At step i, every required lower input bit is already known. Pack the 24-bit words as **three little-endian bytes**, remove terminal zero padding, and verify the message's SHA-256.

### 5.9. Record 9: Weighted subset with cubic checksum

A selected set S must satisfy all three constraints:

$$|S|=15,\qquad\sum_{i\in S}w_i=8127537494,\qquad
\sum_{i\in S}(i+1)^3=163299.$$

The cubic checksum uses **one-based indices**. The returned answer uses **zero-based indices**.

Split the 34 weights into two halves of 17. For each of the 131,072 subsets of each half, track `(count, weight_sum, cube_sum)`. Store the first half in a lookup table, then find complementary triples while enumerating the second half. Gray-code enumeration changes only one chosen element at a time.

Check the recovered index list's SHA-256. The selected indices are:

```text
0,3,4,6,8,9,11,12,16,19,22,29,30,32,33
```

### 5.10. Record 10: Periodic feedback cipher

The rule is:

$$c_i=m_i+k_{i\bmod T}+a c_{i-1}\pmod{251}.$$

Enumerate periods `T=5..10` and multipliers `a=0..250`. For each candidate, form:

$$c_i-m_i-a c_{i-1}.$$

Bucket by `i mod T`; a valid model produces one key value per bucket except where the single damaged observation affects the current or following equation. Use the modal key in each bucket and require at most two residual mismatches.

Recover the common restart IV from position zero, then **regenerate** all calibration ciphertexts from the known plaintexts. Require exactly one damaged observed cell. This separates a log error from a propagation error.

Recovered parameters:

```text
period     = 10
multiplier = 92
IV         = 233
key        = 71,196,126,88,235,76,83,72,71,183
bad cell   = probe 3, position 19 (both zero-based)
```

Decrypt the target using its preceding ciphertext value, not the preceding plaintext, and verify the ASCII message hash.

### 5.11. Record 11: Two-round nibble network

Interpret an input byte as high nibble L and low nibble R. Let the output nibbles be U and V:

$$U=L\oplus F(R),\qquad V=R\oplus G(U).$$

Each known input-output pair directly reveals:

$$F(R)=L\oplus U,\qquad G(U)=R\oplus V.$$

Fill both 16-entry tables, rejecting contradictory assignments. The supplied probes cover every required table entry.

Invert each captured byte in reverse operation order:

$$R=V\oplus G(U),\qquad L=U\oplus F(R).$$

Reassemble `(L<<4)|R`, replay the transform, and check the SHA-256 of the resulting ASCII message. F and G do not themselves have to be permutations for this two-step XOR construction to be invertible.

### 5.12. Record 12: Corrupted linear congruence tables

Each table has 18 equations in five unknown residues and exactly three false rows. For each modulus, enumerate the 816 possible three-row exclusions, solve the retained overdetermined modular system, and check every original row. Require one unique solution with exactly three mismatches.

Do this independently for the seven moduli:

```text
11,13,17,19,23,29,31
```

Then reconstruct each of the five integer coordinates by CRT. Their common allowed range is `[0,M)`, where:

```text
M = 955049953
```

The recovered integers are:

```text
362103544,486938205,796808472,531808364,346012095
```

Verify SHA-256 of that exact comma-separated decimal string. The per-table residue vectors and corrupt row indices are saved in `details.json`.

### 5.13. Record 13: Affine encoder with an evolving state

The stateful rule is:

$$y_i=a x_i+b+S_i,\qquad S_{i+1}=3S_i+5x_i+y_i\pmod{257}.$$

Although the state is hidden, known calibration values make it linear in the initial state. Write:

$$S_i=3^i S_0+q_i,\qquad q_{i+1}=3q_i+5x_i+y_i,\quad q_0=0.$$

Then every calibration pair gives a linear equation in only three unknowns:

$$y_i-q_i=a x_i+b+3^i S_0.$$

Solve the combined overdetermined system, replay every probe, and recover:

```text
a  = 91
b  = 117
S0 = 116
```

Invert target values by `(y-b-S)*a^(-1) mod 257`, updating S with each recovered x and supplied y. Restart at the same S0 for each independent calibration sequence. Verify the decoded message hash.

### 5.14. Record 14: Damaged polynomial and its roots

Decode the 27 observations with Berlekamp–Welch, allowing five errors and ten polynomial coefficients. Require a monic degree-nine result and exactly five differing observations.

Recovered constant-first coefficients:

```text
210,238,190,237,160,78,56,205,219,1
```

Evaluate the recovered polynomial at every element of F257. It has nine distinct roots:

```text
11,28,30,45,101,108,112,159,215
```

Multiply the nine factors `(X-root)` back together and require exact agreement with the recovered polynomial, then verify SHA-256 of the sorted comma-separated roots. The five damaged x-coordinates are `141,144,199,252,255`.

### 5.15. Record 15: Affine map over GF(2^8)

This arithmetic is **not integer arithmetic modulo 256**. Work in the polynomial field GF(2^8), with addition as XOR and multiplication reduced by:

```text
x^8+x^4+x^3+x+1  ->  0x11b
```

Implement multiplication and inverses, then use field-valued Gauss–Jordan elimination. Each output coordinate is an affine expression in seven input bytes, so eight sample pairs determine a candidate row including its bias.

Use fixed-seed consensus to infer all seven rows. Check the complete 41-probe calibration: exactly 11 individual cells must differ, with at most one error per probe. Invert the linear part after XORing off the bias for each target block.

Concatenate the seven decoded seven-byte blocks, strip terminal zero padding, and verify the hash of the resulting 48-byte ASCII message. The full affine matrix with its bias column is included in `details.json`.

### 5.16. Record 16: Reverse an authentic recurrence

Fit an order-nine recurrence separately to every supplied probe stream over F257. Eleven streams share one consistent recurrence; four are false. Check every transition in all streams.

Coefficients, newest first:

```text
248,130,256,28,35,53,119,75,39
```

False stream indices, zero-based:

```text
3,5,11,13
```

The oldest-state coefficient is 39, which is nonzero and invertible. For the oldest nine currently known values `v[0]..v[8]`, the immediately preceding value is:

$$v_{-1}=\frac{v_8-\sum_{j=0}^7 c_jv_{7-j}}{c_8}\pmod{257}.$$

Prepend 96 recovered values to the 24-value terminal fragment, rebuilding the length-120 stream. Replay the full recurrence and return its first nine values:

```text
44,179,243,189,146,157,39,112,6
```

Verify the canonical answer's SHA-256.

### 5.17. Record 17: Recover a prefix-free inscription dictionary

The supplied symbol order contains 32 symbols. Every training example provides three known symbols and the concatenation of their unknown two-to-four-letter lexemes.

For each example, enumerate all valid three-way length splits. Discard splits inconsistent with repeated symbols within the same example, or with distinct prefix-free lexemes. These form small constraint tables.

Intersect symbol domains across examples and repeatedly remove inconsistent segmentations. Also remove lexemes conflicting with already fixed codewords. A backtracking branch on the smallest unresolved symbol domain handles any remaining ambiguity. Require one complete dictionary.

Re-encode all **224** examples exactly. Then decode the long inscription by prefix matching, require exactly **140** symbols, and verify CRC32 **3416122008**.

The canonical answer is not just the message: append `|` and every lexeme in the **supplied symbol order**, comma-separated. The full dictionary appears below and the full answer is in Appendix A.

| Symbol | Lexeme | Symbol | Lexeme |
|---|---|---|---|
| `A` | `qhh` | `S` | `rknt` |
| `B` | `xc` | `T` | `uv` |
| `C` | `bhqx` | `U` | `kuxg` |
| `D` | `ua` | `V` | `uuam` |
| `E` | `rgds` | `W` | `fcxd` |
| `F` | `bedf` | `X` | `yrd` |
| `G` | `bb` | `Y` | `wzte` |
| `H` | `dh` | `Z` | `zca` |
| `J` | `chk` | `2` | `kt` |
| `K` | `fhak` | `3` | `akgb` |
| `L` | `ss` | `4` | `ckdw` |
| `M` | `qed` | `5` | `cekk` |
| `N` | `ugf` | `6` | `ggs` |
| `P` | `zv` | `7` | `ywsz` |
| `Q` | `cqbz` | `8` | `hk` |
| `R` | `dn` | `9` | `wjv` |

### 5.18. Record 18: Sparse integer interaction model

Try every pair of the six input features as the interaction. For a candidate pair `(a,b)`, fit:

$$y=c_0+\sum_{i=0}^5c_{i+1}x_i+c_7x_a x_b.$$

There are eight unknown coefficients. The solver fits sampled eight-row systems over an auxiliary large prime, 1,000,003, lifts candidate coefficients to signed integers, requires every coefficient to lie in `[-15,15]`, and requires a nonzero interaction coefficient.

**The instrument itself is not modular.** Every accepted model is validated using exact ordinary integer arithmetic on all 44 samples. Exactly 14 row IDs must disagree.

Recovered model:

$$y=13+13x_1-8x_2+9x_3+x_4+6x_5-4x_0x_3.$$

The pair is `(0,3)`, and the canonical coefficient vector is:

```text
13,0,13,-8,9,1,6,-4
```

Append the sorted bad IDs. Opening record 19 and matching its plaintext hash confirms the complete canonical result.

### 5.19. Record 19: Reconstruct a binary detector image

Use one GF(2) variable for each of the 169 row-major cells. Each of the 106 known cells supplies a one-variable equation. Each of the 104 parity measurements supplies an XOR equation over its listed indices.

Solve the combined system with bit-packed Gaussian elimination. It has a unique solution, reconstructing all 63 missing cells. Replay every known-cell equation and every parity measurement.

Serialize the answer as **169 ASCII binary digits** in row-major order, without separators. Check CRC32 **1203952061** of those ASCII bytes. Do not pack the bits into bytes before computing this checksum.

The exact 169-digit answer is included in Appendix A.

### 5.20. Record 20: Eight exponentiation channels

The prime is 65537, and calibration base 3 has order 65536. Build its entire discrete-log lookup table by repeated multiplication; this involves only 65,536 group elements.

Recover one exponent for each of eight channels:

```text
42457,60141,34357,7731,12539,19103,53971,29381
```

Every exponent is odd, so each has an inverse **modulo 65536**, not modulo 65537. If channel j encrypts a symbol as `m^e_j mod 65537`, invert it using:

$$m=c^{e_j^{-1}\bmod 65536}\pmod{65537}.$$

Use channel `i mod 8` for symbol position i. Require ASCII output and verify the message SHA-256.

### 5.21. Record 21: Tagged roots and CRT

For each row, candidates are the roots of:

$$v^2-sv+t=0\pmod p,$$

where s is the supplied root sum and t is the root product. The roots are unordered. Use both tags to select the true residue:

$$a v^2+bv=\text{quadratic tag},\qquad
v^3+3v+5=\text{cubic tag}\pmod p.$$

The moduli are small, so enumerating every field element per row is sufficient. Require one root satisfying both tags in each row, then reconstruct the integer by CRT.

The result is:

```text
36233971877203104693602698051923
```

It is below `2^105`, satisfies every selected residue, and its decimal string matches the supplied SHA-256. Unlike page 6, this page hashes the **decimal answer string**, not a fixed-width binary integer.

### 5.22. Record 22: Exact polynomial factorization

The polynomial is exact; there are no damaged observations to repair here. Its coefficient vector is already supplied constant first over F1000003.

Use Horner evaluation at each of the 1,000,003 field elements. This is practical for a degree-nine polynomial and requires no factoring library. Collect all zero evaluations:

```text
3565,108459,400716,414503,537598,692667,724716,814042,943882
```

Require exactly nine distinct roots. Multiply their linear factors back together modulo the field and compare every coefficient with the original polynomial. Finally verify the hash of the sorted comma-separated root string.

### 5.23. Record 23: Permutation with a shared parity

Write the output bit equations as:

$$y_j=x_{\pi(j)}\oplus\operatorname{parity}(s\mathbin{\&}x)\oplus b_j.$$

Recover the 32 affine GF(2) row masks by fixed-seed robust consensus. The input has 32 bits plus a bias variable. Validate the recovered model against all 100 probes: the error model requires exactly 17 incorrect output bits in total and at most one per damaged probe.

Each row mask is `s XOR (1<<pi(j))`. Because the permutation uses each input bit exactly once, a bit appears in either 31 row masks or one row mask. Majority voting across the rows therefore reconstructs the common parity mask s.

XOR s out of every row. Require the results to be 32 distinct one-hot masks, establishing the permutation structure. Recover the constant XOR mask and invert each captured word by GF(2) elimination.

Pack the recovered words as **four little-endian bytes**. The resulting 48-byte ASCII answer passes its embedded SHA-256. That exact string unlocks the final record.

Recovered common parity mask: `4152907803` (`0xf788581b`). Constant XOR mask: `3323672984` (`0xc61b3998`).

Exported-output-bit to input-bit permutation:

```text
29,6,21,12,14,22,0,26,16,11,4,27,19,13,31,5,23,2,18,9,10,17,15,30,7,20,1,24,8,25,3,28
```

Final intermediate answer:

```text
KRKP5X477YEB2SWGB23BYDUQUNY4TSU5RATZ6J5AZKXCDW4M
```

### 5.24. Record 24: Final flag

Use the exact answer from page 23 as `previous_answer` and record number 24 in the same HMAC counter construction. XOR, zlib-decompress, and hash the exact resulting bytes.

The plaintext is already the flag:

```text
BYPASS_CTF{m3rcy_w45_n3v3r_4_num83r}
```

Its SHA-256 equals the supplied final-record hash:

```text
0354c69f5071b4cb88e4dded8763e797643df46288837a27d97fbec54a9a8e66
```

No extra Base32 decoding, guessed flag wrapper, case conversion, or hash substitution is needed.

## 6. Verification and limitations

The completed solver checks all **24 plaintext SHA-256 values**, including the final flag. It also checks **14 embedded SHA-256 commitments** within the puzzles and **three CRC32 checks**, in addition to the stated mathematical constraints, required error counts, rank requirements, and replay checks.

The native calibration contains four solved experiments; the notebook contains 23 solved puzzle pages plus the final flag record. These are distinct counts.

Several corrupted-data stages use fixed-seed consensus to propose models. Those searches are designed for this supplied instance, not as a universal guarantee for arbitrary corrupted datasets. Candidate acceptance requires the original field/integer constraints and fault bounds, and the next record's hash validates the exact submitted answer string. The script does not bypass the chain by replaying a saved answer list.

A fresh subprocess with Python's site initialization disabled successfully ran the entire solver, confirming that no third-party packages or prior interactive variables were required. The Python block extracted directly from this Markdown was also run independently and reproduced every answer and the final flag.

The packaged test suite passed **9 of 9 tests**: full-chain recovery, answer-byte preservation, literal flag recovery, newline-sensitive key derivation, rejection of a wrong plaintext hash, malformed Base64 rejection, altered ciphertext rejection, finite-field linear algebra, and polynomial error correction.

The competition service itself was not contacted.

## 7. Important pitfalls

- Preserve the **exact answer string**. No added spaces, quotation marks, brackets, uppercase conversion, or trailing newline unless the page explicitly calls for them.
- Keep coefficient order straight. Polynomials are **constant first**; recurrence coefficients are **newest first**; recurrence seeds are supplied **oldest first**.
- Use the right arithmetic. GF(2) uses XOR; prime fields use modular inverses; GF(2^8) uses polynomial reduction by `0x11b`.
- Distinguish corrupted observations from actual state updates. Rebuild recurrences and feedback captures from the true model instead of propagating log errors.
- Respect each hash's byte representation: page 6 uses a 19-byte big-endian integer; most message pages use ASCII; page 19's CRC covers ASCII `0`/`1` digits.
- The final flag digest covers the raw 36-byte plaintext. `recovered/records/24.txt` contains those exact bytes. `recovered/flag.txt` adds a convenient newline, so its file hash is different.

## Appendix A. Every canonical intermediate answer

The following strings are reference results. They are **not** inputs to the solver. Each code block contains a single answer line; visual wrapping in a Markdown viewer must not be treated as an embedded newline.

### Answer 01: Permuted affine encoder with feedback

```text
J52ZABIUTI4SH3SRSNDIXLZW6APPWUL45NX2LINI52TDRJ3D4V6S4SOXDSAPGZMAGDFUH3VBY4QXV4|K05,K10,K18,K23,K25,K26,K27,K30,K35
```

### Answer 02: Damaged recurrence experiments

```text
11557,57936,22014,45240,426,6567,16089,56709,43601,38229,41496|47635,55411,14634,17761,20588,8200,59106,38634,13488,20767,7879,15142,20657,11742,39286,57646,23498,33528,27773,8664,36449,3714,47042,48421,4960,39042,51516,2839,59979,61980,40492,24010
```

### Answer 03: Noisy 20-bit affine encoder

```text
030e6,b562f,f490b,4bbd6,6591c,b6696,49f38,b903f,401e6,32898,414e8,013a6,a2fe2,34849,a63b2,67038,a702f,e835f,53b75,21728,b3b40,1e8f6,18530,91c43,53530,efe13,6ccea,cd6df,0e019,0d01c,4e2df,8c72a,94958,8768b,46cc0,0c7e4,07076,8e5d1,23cfa,66995,d749e,936a3,7c7b7,fdec2,18c0e,b6278,e2ea2
```

### Answer 04: Unknown modulus and unordered polynomial pairs

```text
65539,23288,11866|1461,40302,20371,29584,41839,47409,13617,56460,52027|9073,23919,21017,52733,38655,47697,33716,53582,30500|306,16332,19800,23604,25001,56328,57858,61076
```

### Answer 05: Corrupted phase-difference mesh

```text
214,66,117,104,98,120,40,175,163,228,111,119,73,53,38,110,125,94,19,176,124,20,27,23,43,24,109,76,134,232,108,78,121,69,49,20,233,215,131,253,179,132,124,104,44,209,199,193,76,218,42,21,59,193,99|E0003,E0004,E0005,E0007,E0015,E0020,E0032,E0035,E0045,E0046,E0055,E0057,E0064,E0065,E0070,E0072,E0077,E0086,E0087,E0093,E0095,E0109,E0126,E0129,E0133,E0142,E0145,E0150,E0151,E0153,E0154,E0155,E0160,E0166,E0167,E0181,E0184,E0193,E0201,E0202,E0206,E0217,E0219,E0223,E0224,E0228,E0232,E0242,E0248,E0261,E0263,E0265,E0268,E0286,E0287,E0289,E0298,E0301,E0305,E0306,E0309,E0313,E0315,E0322,E0342,E0347,E0349,E0352,E0356,E0358,E0359,E0361,E0370,E0373,E0376,E0379,E0395,E0397,E0399,E0403,E0409,E0419,E0422,E0429,E0439,E0450,E0453,E0458,E0462,E0468,E0480,E0502,E0505,E0508,E0516,E0524,E0525,E0540,E0542,E0548,E0561,E0565,E0576,E0578,E0583,E0584,E0605,E0611,E0612,E0625,E0630,E0636,E0639,E0643,E0647,E0648,E0660,E0661,E0664,E0665,E0669,E0672,E0679,E0684,E0685,E0691,E0696,E0697,E0712,E0737,E0739,E0741,E0767,E0768,E0769,E0771,E0772,E0776,E0784,E0798,E0801,E0802,E0803,E0804,E0827,E0833,E0838,E0839,E0841,E0852,E0853,E0873,E0879,E0883,E0886,E0889,E0891,E0904,E0905,E0906,E0911,E0912,E0917,E0920,E0931,E0934,E0937,E0948,E0950,E0951,E0952,E0954,E0958,E0959,E0978,E0983,E0996,E1001,E1007,E1023,E1030,E1036,E1042,E1043,E1048,E1052,E1057,E1060,E1061,E1070,E1076,E1098,E1099,E1105,E1108,E1122,E1128,E1141,E1148,E1151,E1158,E1159,E1161,E1162,E1171,E1177,E1182,E1189,E1196,E1203,E1210,E1214,E1216,E1218,E1221,E1222,E1227,E1230,E1237,E1238,E1243,E1244,E1246,E1256,E1278,E1284,E1290,E1291,E1297,E1304,E1305,E1307,E1310,E1313,E1314,E1322,E1324,E1327,E1331,E1335,E1339,E1344,E1349,E1351,E1370,E1375,E1380,E1382,E1388,E1397,E1401,E1409,E1437,E1448,E1450,E1453,E1462,E1468,E1474,E1480
```

### Answer 06: Faulty modular clock bank

```text
1233340750076291987966686893235735894481165963|C02,C11,C15,C18,C22
```

### Answer 07: Minimum-cost weighted parse

```text
96|A(A(A(D(B(C(2),B(0)),D(B(0),D(B(1),D(B(C(2),B(D(3),D(B(1),D(B(0),D(3))))),D(B(1),D(3)))))),B(1)),D(B(0),D(B(C(2),B(1)),D(B(D(2),C(2)),D(3))))),D(B(1),D(B(0),D(B(1),D(0)))))
```

### Answer 08: Triangular quadratic bit map

```text
QYJGNS8E7GC9CBE5KPZVDLN9WBQZ6QW3
```

### Answer 09: Weighted subset with cubic checksum

```text
0,3,4,6,8,9,11,12,16,19,22,29,30,32,33
```

### Answer 10: Periodic feedback cipher

```text
4RFGTFMLU399BCDMNE6AL95AQ2SAKLAM
```

### Answer 11: Two-round nibble network

```text
9B9DUXE64WBWHG3KSMB6YK9XE75WHTRY
```

### Answer 12: Corrupted linear congruence tables

```text
362103544,486938205,796808472,531808364,346012095
```

### Answer 13: Affine encoder with an evolving state

```text
FXDV2WFPZK2VNPKBS876TW3CQZLLQWM4
```

### Answer 14: Damaged polynomial and its roots

```text
11,28,30,45,101,108,112,159,215
```

### Answer 15: Affine map over GF(2^8)

```text
RQX5CLQP22EENQZDNSAP2SWPQWWSLTAS5VJBKHY5EK7UTXJB
```

### Answer 16: Reverse an authentic recurrence

```text
44,179,243,189,146,157,39,112,6
```

### Answer 17: Recover a prefix-free inscription dictionary

```text
4DHLQBR5WTQ6KUMP8CTUGU8BVQSNDBR7B26XCV49E9FLR2C8GCZM4XCEPEZVD7YJC4W2EJRKRZ4VLLTZYBPHKYR5ZA2UU7ZHBVC8GAXVGEY423ZA5SGRT2T3WV9JMJ6KNA4JCDLXCFFA|qhh,xc,bhqx,ua,rgds,bedf,bb,dh,chk,fhak,ss,qed,ugf,zv,cqbz,dn,rknt,uv,kuxg,uuam,fcxd,yrd,wzte,zca,kt,akgb,ckdw,cekk,ggs,ywsz,hk,wjv
```

### Answer 18: Sparse integer interaction model

```text
0,3|13,0,13,-8,9,1,6,-4|I01,I02,I03,I04,I06,I07,I16,I23,I28,I32,I33,I35,I39,I41
```

### Answer 19: Reconstruct a binary detector image

```text
0110000011101000010100011100010010111101100011101000111100110010101001001110011101100101001111110010111001101101111001101110111100011110001101010010101010110001110000011
```

### Answer 20: Eight exponentiation channels

```text
RAHS2F5YBAKMM8D2P8377C4XMUZSH5BK
```

### Answer 21: Tagged roots and CRT

```text
36233971877203104693602698051923
```

### Answer 22: Exact polynomial factorization

```text
3565,108459,400716,414503,537598,692667,724716,814042,943882
```

### Answer 23: Permutation with a shared parity

```text
KRKP5X477YEB2SWGB23BYDUQUNY4TSU5RATZ6J5AZKXCDW4M
```

## Appendix B. Full-chain integrity record

These hashes are computed over the exact decompressed record bytes and matched against the original JSON.

| Record | Plaintext bytes | SHA-256 |
|---:|---:|---|
| 1 | 4779 | `83896d40d3dc7eb4afc24fd5c6eb914f69da4f698887ed57b725e3c7262a8896` |
| 2 | 8327 | `a138188410d0c6a8620c6474780274ef82f2aaaf3c5d5ad8779366545872cc68` |
| 3 | 2586 | `3e3fc0cdbe4294392ae6d43ab9ac7d50106cc0656e2cad66c705f6ff8550366b` |
| 4 | 3185 | `467b441c330d4226e2bd792993595b83390d1131dc71404e4a59e9529c888f36` |
| 5 | 70107 | `79e7ebf52ce9ded065b5baf2fe17855eed3eb78707ffb6c859bc6f558f9f80d8` |
| 6 | 6467 | `cdfbf65d6c0e10d0af2bda957eb4c9f0938da4cb1c99babc246f74ef8fa0bb64` |
| 7 | 1461 | `d372a5a12cfb2f2e66e55d807e8a8fd7f4710c17f12a5d59c5989935b3277b63` |
| 8 | 7250 | `7d6aa87177895e869f0036d0395ffa00be12de5cbf36e35ba0f3ea9adc983ea1` |
| 9 | 723 | `bfb784a7baa30e26d804ca53a7a50d6c729bf24af5f078aba89e7ac7d96aa613` |
| 10 | 4655 | `1f01447061faaf8a1d9e9f3e28c4e9ad40e572ce809f87acb76588998b4305cd` |
| 11 | 1387 | `b5c1f3a7ccd7c1dff238928f66a3dab670275ab89392bd2f767c84302b4e7bfa` |
| 12 | 2601 | `59a9d1c4f838a330ce875ac03803ed4bef56749d489d8971477ddc9622894868` |
| 13 | 1365 | `58233f27645efeb3e39429d27395460238443f9db1e96dbcfbe77961abf74795` |
| 14 | 594 | `a54c0da5a74facd89b498cdd7caa1b8d8caf7d12092f272744534b9852de81fa` |
| 15 | 2899 | `c93c1820181cc182b6c410f306b9a5f4d7e225baf93ddb1803c33ea0420318c1` |
| 16 | 2415 | `25631a6f3c5af37c5b27788b5ca59e737b6881df59ba1865f0dc0c335d2bb229` |
| 17 | 9817 | `44867e6765ce98c1b77a49fd675d048e385289f934581184107cd4b7f370ae97` |
| 18 | 3232 | `1906c52afbe30a928f214bbe8705feac8420669afdd6075c7fc1618cd18c8bc5` |
| 19 | 15500 | `efa3b04bdcd5e0bf2390247e5b6daca41db9ff234b201ed34459432a17f5fecf` |
| 20 | 647 | `aa5329855e5fcd849b720bb7b10ce0aca4639d211df0969e2c8a30285e2d32e2` |
| 21 | 721 | `5fd4b3e86cb31d54ca091d86ae5669708e7a51b8769296aa75beb6f95d0cf9cc` |
| 22 | 417 | `9fdff70deedf1c9ffbc7362a981ca1ff3ab66cc2f6c6668e99e618528961477d` |
| 23 | 2882 | `04f9f870b213df3697ab17e4aebe9640f30bee6362f6219b3e7ad07a1435161f` |
| 24 | 36 | `0354c69f5071b4cb88e4dded8763e797643df46288837a27d97fbec54a9a8e66` |

## Appendix C. Complete executable Python solver

Save the following block as `solve_marlenes_ledger.py`. It includes all four opening solvers, all 23 notebook solvers, the chained page decryption, and verification/output handling. No other Python file is imported from this package.

```python
#!/usr/bin/env python3
"""Solve Marlene's Ledger from the original JSON, without saved answers."""
from __future__ import annotations
import argparse
import base64
from collections import Counter, defaultdict, deque
import hashlib
import hmac
import itertools
import json
import math
from pathlib import Path
import random
import re
import struct
import zlib

def check(condition, message):
    if not condition:
        raise ValueError(message)

def solve_mod(A, b, p):
    """Gauss-Jordan elimination over a prime field, requiring a unique solution."""
    n = len(A[0])
    a = [[v % p for v in row] + [rhs % p] for row, rhs in zip(A, b)]
    pivots = []
    for c in range(n):
        k = next((k for k in range(len(pivots), len(a)) if a[k][c]), None)
        if k is None:
            continue
        j = len(pivots)
        a[j], a[k] = a[k], a[j]
        inv = pow(a[j][c], -1, p)
        a[j] = [(v * inv) % p for v in a[j]]
        for k in range(len(a)):
            if k != j and a[k][c]:
                factor = a[k][c]
                a[k] = [(x - factor*y) % p for x, y in zip(a[k], a[j])]
        pivots.append(c)
    check(not any(all(x == 0 for x in row[:n]) and row[n] for row in a),
          "Inconsistent field equations")
    check(len(pivots) == n, "Non-unique field solution")
    out = [0]*n
    for j, c in enumerate(pivots):
        out[c] = a[j][n]
    return out

def poly_eval(coeff, x, p):
    y = 0
    for a in reversed(coeff):
        y = (y*x+a) % p
    return y

def poly_div(num, den, p):
    num, den = num[:], den[:]
    while len(num) > 1 and not num[-1]:
        num.pop()
    while len(den) > 1 and not den[-1]:
        den.pop()
    check(any(den), "Zero polynomial divisor")
    q = [0]*max(1, len(num)-len(den)+1)
    inv = pow(den[-1], -1, p)
    while any(num) and len(num) >= len(den):
        shift = len(num)-len(den)
        v = num[-1]*inv % p
        q[shift] = v
        for i, d in enumerate(den):
            num[shift+i] = (num[shift+i]-v*d) % p
        while len(num) > 1 and not num[-1]:
            num.pop()
    return q, num

def berlekamp_welch(rows,p,k,errors):
    nq=k+errors
    A,b=[],[]
    for x,y in rows:
        A.append([pow(x,j,p) for j in range(nq)]
                 +[(-y*pow(x,j,p))%p for j in range(errors)])
        b.append(y*pow(x,errors,p)%p)
    solution=solve_mod(A,b,p)
    E=solution[nq:]+[1]
    coeff,rem=poly_div(solution[:nq],E,p)
    check(not any(rem),"BW nonzero polynomial remainder")
    coeff += [0]*(k-len(coeff))
    check(len(coeff)==k,"BW degree mismatch")
    bad=[x for x,y in rows if poly_eval(coeff,x,p)!=y]
    check(len(bad)<=errors,"BW discrepancy bound")
    return coeff,bad

def compact(obj):
    return json.dumps(obj, separators=(",", ":"), ensure_ascii=True)

def solve_calibration(data):
    c1,c2,c3,c4=data["calibration"]
    matrix=[]
    for j in range(c1["output_width"]):
        valid=[(x,y[j]) for x,y in c1["probes"] if y[j] is not None]
        matrix.append(solve_mod([x for x,y in valid],[y for x,y in valid],c1["p"]))
    coeff,_=berlekamp_welch(c2["rows"],c2["p"],c2["degree_bound"]+1,c2["corrupt"])
    bad=[i for i,(x,y) in enumerate(c2["rows"]) if poly_eval(coeff,x,c2["p"])!=y]
    check(len(bad)==c2["corrupt"],"Wrong number of damaged polynomial rows")
    M=math.prod(c3["moduli"])
    seal=sum(r*(M//m)*pow(M//m,-1,m) for m,r in zip(c3["moduli"],c3["residues"]))%M
    check(all(seal%m==r for m,r in zip(c3["moduli"],c3["residues"])),"CRT check failed")
    subsets=[]
    for ids in itertools.combinations(range(len(c4["elements"])),6):
        if all(sum(pow(c4["elements"][i],k,c4["p"]) for i in ids)%c4["p"]==v
               for k,v in enumerate(c4["moments_1_to_6"],1)):
            subsets.append(list(ids))
    check(len(subsets)==1,"Non-unique subset")
    answers=[matrix,[coeff,bad],seal,subsets[0]]
    token=hashlib.sha256(compact(answers).encode("ascii")).hexdigest()
    return token,{"answers":answers,"token":token}

def decrypt_record(page,previous,salt):
    n=page["number"]
    key=hashlib.sha256(previous.encode("utf-8")+salt).digest()
    ct=base64.b64decode(page["body"],validate=True)
    stream=b"".join(hmac.digest(key,struct.pack(">HI",n,c),"sha256")
                    for c in range((len(ct)+31)//32))
    compressed=bytes(a^b for a,b in zip(ct,stream))
    try:
        plain=zlib.decompress(compressed)
    except zlib.error as exc:
        raise ValueError(f"Record {n}: wrong preceding answer or damaged body") from exc
    check(hashlib.sha256(plain).hexdigest()==page["sha256"],f"Record {n}: SHA-256 mismatch")
    return plain

def evidence(note):
    return {e["name"]:e["json"] if "json" in e else e for e in note["evidence"]}

def inverse_matrix(A,p):
    n=len(A)
    cols=[solve_mod(A,[int(i==j) for i in range(n)],p) for j in range(n)]
    return [list(row) for row in zip(*cols)]

def matvec(A,x,p):
    return [sum(a*b for a,b in zip(row,x))%p for row in A]

def solve_note01(note):
    obs=evidence(note)
    cal,cap=obs["calibration.json"],obs["capture.json"]
    p=cal["modulus"]
    # Exported coordinate j corresponds to canonical coordinate perm[j].
    perms=[tuple(row["canonical"].index(v) for v in row["exported"])
           for row in cal["channel_labels"]]
    perm,count=Counter(perms).most_common(1)[0]
    check(len(perms)-count==cal["label_faults"],"Label fault count")
    def canonical(y):
        out=[0]*len(perm)
        for j,i in enumerate(perm):
            out[i]=y[j]
        return out
    X=[s["stimulus"]+[1] for s in cal["samples"]]
    Y=[canonical(s["exported"]) for s in cal["samples"]]
    rng=random.Random(0)
    model=None
    for attempt in range(10000):
        ids=rng.sample(range(len(X)),7)
        try:
            rows=[solve_mod([X[i] for i in ids],[Y[i][j] for i in ids],p) for j in range(6)]
        except ValueError:
            continue
        bad=[i for i in range(len(X)) if matvec(rows,X[i],p)!=Y[i]]
        if len(bad)==cal["sample_faults"]:
            model=rows
            break
    check(model is not None,"Could not recover affine map")
    A=[r[:-1] for r in model]
    bias=[r[-1] for r in model]
    inv=inverse_matrix(A,p)
    previous=cap["initial_feedback"]
    message=[]
    for block in cap["blocks"]:
        y=canonical(block)
        mixed=matvec(inv,[(v-b)%p for v,b in zip(y,bias)],p)
        message.extend((v-f)%p for v,f in zip(mixed,previous))
        previous=y
    plaintext="".join(cap["alphabet"][v] for v in message)
    check(zlib.crc32(plaintext.encode())==cap["crc32"],"Affine capture CRC32")
    bad_ids=sorted(cal["samples"][i]["id"] for i in bad)
    return plaintext+"|"+",".join(bad_ids),{
        "permutation":list(perm),"matrix":A,"bias":bias,
        "bad_ids":bad_ids,"plaintext":plaintext,"crc32":cap["crc32"]}



def solve_note02(note):
    rec=evidence(note)["recurrence.json"]
    p,k=rec["modulus"],rec["order"]
    traces=rec["traces"]
    X=[list(reversed(t[:k])) for t in traces]
    y=[t[k] for t in traces]
    rng=random.Random(0)
    for attempt in range(10000):
        ids=rng.sample(range(len(traces)),k)
        try:
            coeff=solve_mod([X[i] for i in ids],[y[i] for i in ids],p)
        except ValueError:
            continue
        if sum(sum(a*b for a,b in zip(row,coeff))%p==v for row,v in zip(X,y)) < len(traces)//2:
            continue
        fault_positions=[]
        for t in traces:
            actual=t[:k]
            for j in range(k,len(t)):
                actual.append(sum(coeff[a]*actual[-1-a] for a in range(k))%p)
            bad=[j for j in range(k,len(t)) if actual[j]!=t[j]]
            if len(bad)!=1:
                break
            fault_positions.append(bad[0])
        else:
            seq=rec["terminal_seed"][:]
            for _ in range(rec["forecast_count"]):
                seq.append(sum(coeff[a]*seq[-1-a] for a in range(k))%p)
            forecast=seq[k:]
            return ",".join(map(str,coeff))+"|"+",".join(map(str,forecast)),{
                "coefficients":coeff,"forecast":forecast,"bad_positions":fault_positions}
    raise ValueError("No recurrence matches one damaged value per trace")



def binary_solve(rows, n):
    """Solve independent GF(2) equations; RHS may contain parallel bit lanes."""
    basis={}
    for mask,rhs in rows:
        while mask:
            p=mask.bit_length()-1
            if p in basis:
                a,b=basis[p]
                mask^=a
                rhs^=b
            else:
                basis[p]=(mask,rhs)
                break
        else:
            if rhs:
                return None
    if len(basis)!=n:
        return None
    sol=[0]*n
    for p in range(n):
        mask,rhs=basis[p]
        mask^=1<<p
        while mask:
            bit=mask&-mask
            rhs^=sol[bit.bit_length()-1]
            mask^=bit
        sol[p]=rhs
    return sol

def solve_binary_lattice(d):
    w=d["width"]
    traces=d["traces"]
    rng=random.Random(0xB1A4)
    found={}
    for trial in range(5000):
        sample=rng.sample(traces,w+1)
        sol=binary_solve([(x|(1<<w),y) for x,y in sample],w+1)
        if sol is None:
            continue
        for j in range(w):
            if j in found:
                continue
            mask=sum(((sol[k]>>j)&1)<<k for k in range(w+1))
            bad=[i for i,(x,y) in enumerate(traces)
                 if ((mask&(x|(1<<w))).bit_count()&1)!=((y>>j)&1)]
            if len(bad)<=d["max_faults_per_output_bit"]:
                found[j]=(mask,bad)
        if len(found)==w:
            break
    check(len(found)==w,"Robust binary calibration exhausted")
    masks=[found[j][0] for j in range(w)]
    results=[]
    for y in d["capture"]:
        rows=[(m&((1<<w)-1),((y>>j)&1)^((m>>w)&1)) for j,m in enumerate(masks)]
        bits=binary_solve(rows,w)
        check(bits is not None,"Recovered binary map is not invertible")
        x=sum(bit<<i for i,bit in enumerate(bits))
        check(all(((m&(x|(1<<w))).bit_count()&1)==((y>>j)&1)
                  for j,m in enumerate(masks)),"Binary inverse replay failed")
        results.append(x)
    answer=",".join(format(x,f"0{(w+3)//4}x") for x in results)
    return answer,{"masks_including_constant":masks,"faults_per_output_bit":[len(found[j][1]) for j in range(w)],
                   "consensus_trials":trial+1}


def solve_note03(note):
    return solve_binary_lattice(evidence(note)["binary-calibration.json"])



def poly_mul(a,b,p):
    out=[0]*(len(a)+len(b)-1)
    for i,x in enumerate(a):
        for j,y in enumerate(b):
            out[i+j]=(out[i+j]+x*y)%p
    return out

def solve_mirrors(obs):
    bench=obs["bench.json"]
    d=obs["mirrors.json"]
    primes=[]
    lo,hi=bench["prime_interval"]
    for p in range(lo,hi+1):
        if p<2 or any(p%v==0 for v in range(2,int(p**0.5)+1)):
            continue
        bad=sum((a*b+c)%p!=y for a,b,c,y in bench["register_tests"])
        if bad==bench["register_faults"]:
            primes.append(p)
    check(len(primes)==1,"Bench modulus is ambiguous")
    p=primes[0]
    affine=set()
    for (x1,y1),(x2,y2) in itertools.combinations(bench["tag_calibration"],2):
        if (x2-x1)%p==0:
            continue
        gain=(y2-y1)*pow((x2-x1)%p,-1,p)%p
        if not gain:
            continue
        bias=(y1-gain*x1)%p
        bad=sum((gain*x+bias)%p!=y for x,y in bench["tag_calibration"])
        if bad==bench["tag_faults"]:
            affine.add((gain,bias))
    check(len(affine)==1,"Mirror tag calibration ambiguous")
    gain,bias=next(iter(affine))
    inv=pow(gain,-1,p)
    rows=[((r["tag"]-bias)*inv%p,r["pair"]) for r in d["rows"]]
    degree=d["degree"]
    S,bads=berlekamp_welch([(x,sum(pair)%p) for x,pair in rows],
                            p,degree+1,d["corrupted_pairs"])
    P,badp=berlekamp_welch([(x,pair[0]*pair[1]%p) for x,pair in rows],
                            p,2*degree+1,d["corrupted_pairs"])
    check(set(bads)==set(badp),"Sum/product error locations disagree")
    square=poly_mul(S,S,p)
    square += [0]*(len(P)-len(square))
    D=[(a-4*b)%p for a,b in zip(square,P)]
    roots=[v for v in range(p) if v*v%p==D[-1]]
    check(roots and roots[0]!=0,"No nonzero leading square root")
    R=[0]*(degree+1)
    R[-1]=roots[0]
    inverse=pow(2*R[-1],-1,p)
    for k in range(degree-1,-1,-1):
        known=sum(R[i]*R[j] for i in range(k+1,degree+1)
                  for j in range(k+1,degree+1) if i+j==degree+k)
        R[k]=(D[degree+k]-known)*inverse%p
    check(poly_mul(R,R,p)==D,"Discriminant is not the recovered polynomial square")
    inv2=pow(2,-1,p)
    f=[(a+b)*inv2%p for a,b in zip(S,R)]
    g=[(a-b)*inv2%p for a,b in zip(S,R)]
    f,g=sorted((f,g))
    bad=sorted(x for x,pair in rows if sorted([poly_eval(f,x,p),poly_eval(g,x,p)])!=sorted(pair))
    check(len(bad)==d["corrupted_pairs"],"Mirror bad pair count")
    answer=f"{p},{gain},{bias}|"+"|".join(",".join(map(str,v)) for v in (f,g,bad))
    return answer,{"prime":p,"gain":gain,"bias":bias,"polynomials":[f,g],"bad_points":bad}


def solve_note04(note):
    return solve_mirrors(evidence(note))



def solve_phase_mesh(d):
    p=d["modulus"]
    nodes=d["nodes"]
    anchor,phase0=d["anchor"]
    delta={}
    for r in d["readings"]:
        delta[r["a"],r["b"]]=r["delta"]
        delta[r["b"],r["a"]]=-r["delta"]%p
    phases={anchor:phase0}
    margins={}
    for node in nodes:
        if node==anchor:
            continue
        votes=[(phase0+delta[anchor,k]+delta[k,node])%p for k in nodes if k not in (anchor,node)]
        ranked=Counter(votes).most_common()
        check(ranked[0][1]>ranked[1][1],"Phase vote tied")
        phases[node]=ranked[0][0]
        margins[node]=ranked[0][1]
    bad=sorted(r["id"] for r in d["readings"]
               if (phases[r["b"]]-phases[r["a"]])%p!=r["delta"])
    check(len(bad)==d["faults"],"Phase mesh discrepancy count mismatch")
    return ",".join(str(phases[n]) for n in nodes)+"|"+",".join(bad),{
        "phases":phases,"bad_ids":bad,"winning_two_hop_vote_counts":margins}


def solve_note05(note):
    return solve_phase_mesh(evidence(note)["phase-mesh.json"])



def solve_residues(obs):
    captures=obs["captures.json"]
    cal=obs["channel-calibration.json"]
    models={}
    for channel in cal["channels"]:
        p=channel["modulus"]
        vectors=channel["test_vectors"]
        candidates=set()
        for (x1,y1),(x2,y2) in itertools.combinations(vectors,2):
            if (x2-x1)%p==0:
                continue
            a=(y2-y1)*pow((x2-x1)%p,-1,p)%p
            if not a:
                continue
            b=(y1-a*x1)%p
            if sum((a*x+b)%p!=y for x,y in vectors)==cal["faults_per_channel"]:
                candidates.add((a,b))
        check(len(candidates)==1,"Residue channel calibration ambiguous")
        a,b=next(iter(candidates))
        models[channel["channel"]]=(p,a,b)
    rows=[]
    for r in captures["records"]:
        p,a,b=models[r["channel"]]
        rows.append((r["channel"],p,(r["captured"]-b)*pow(a,-1,p)%p))
    M=1
    for _,p,_ in rows:
        M*=p
    R=sum(residue*(M//p)*pow(M//p,-1,p) for _,p,residue in rows)%M
    limit=1<<captures["bit_limit"]
    width=(captures["bit_limit"]+7)//8
    solutions={}
    for erased in itertools.combinations(range(len(rows)),captures["faults"]):
        removed=1
        for i in erased:
            removed*=rows[i][1]
        x=R%(M//removed)
        if x>=limit:
            continue
        if hashlib.sha256(x.to_bytes(width,"big")).hexdigest()!=captures["sha256"]:
            continue
        bad=sorted(name for name,p,r in rows if x%p!=r)
        if len(bad)==captures["faults"]:
            solutions[x]=bad
    check(len(solutions)==1,"Residue CRT recovery is not unique")
    x,bad=next(iter(solutions.items()))
    return str(x)+"|"+",".join(bad),{"integer":x,"bad_channels":bad,
        "channel_models":{name:{"modulus":p,"gain":a,"bias":b} for name,(p,a,b) in models.items()}}


def solve_note06(note):
    return solve_residues(evidence(note))



def solve_syntax(d):
    terms=d["terminals"]
    n=len(terms)
    dp={}
    for i,t in enumerate(terms):
        for s in d["symbols"]:
            dp[i,i+1,s]=(d["leaf_costs"][s][t],f"{s}({t})")
    rules={}
    for parent,left,right,cost in d["rules"]:
        rules.setdefault(parent,[]).append((left,right,cost))
    for length in range(2,n+1):
        for i in range(n-length+1):
            j=i+length
            for s in d["symbols"]:
                choices=[]
                for split in range(i+1,j):
                    for left,right,cost in rules.get(s,[]):
                        if (i,split,left) not in dp or (split,j,right) not in dp:
                            continue
                        lc,lt=dp[i,split,left]
                        rc,rt=dp[split,j,right]
                        choices.append((cost+lc+rc,f"{s}({lt},{rt})"))
                if choices:
                    dp[i,j,s]=min(choices)
    cost,tree=dp[0,n,d["root"]]
    return f"{cost}|{tree}",{"cost":cost,"tree":tree}


def solve_note07(note):
    return solve_syntax(evidence(note)["parse.json"])



def solve_triangular(d):
    w=d["width"]
    probes=d["probes"]
    model=[]
    for i in range(w):
        lower=(1<<i)-1
        pairs=[None] if i<2 else list(itertools.combinations(range(i),2))
        candidates=[]
        for pair in pairs:
            equations=[]
            for x,y in probes:
                rhs=((x^y)>>i)&1
                if pair is not None:
                    rhs^=((x>>pair[0])&(x>>pair[1]))&1
                equations.append(((x&lower)|(1<<i),rhs))
            sol=binary_solve(equations,i+1)
            if sol is not None:
                mask=sum(v<<j for j,v in enumerate(sol))
                candidates.append((mask,pair))
        check(len(candidates)==1,"Triangular bit model ambiguous")
        model.append(candidates[0])
    out=bytearray()
    for y in d["target"]:
        x=0
        for i,(mask,pair) in enumerate(model):
            bit=((y>>i)&1)^((mask&(x|(1<<i))).bit_count()&1)
            if pair is not None:
                bit^=((x>>pair[0])&(x>>pair[1]))&1
            x|=bit<<i
        out.extend(x.to_bytes((w+7)//8,"little"))
    raw=bytes(out).rstrip(b"\0")
    check(hashlib.sha256(raw).hexdigest()==d["answer_sha256"],"Triangular answer hash")
    return raw.decode("ascii"),{"bit_models":[{"mask_with_constant":m,"quadratic_pair":pair} for m,pair in model]}


def solve_note08(note):
    return solve_triangular(evidence(note)["observations.json"])




def subset_states(weights,start):
    """Yield (cardinality, weighted sum, cube sum, local mask) in Gray order."""
    total=cubes=count=previous=0
    yield (0,0,0,0)
    for i in range(1,1<<len(weights)):
        mask=i^(i>>1)
        bit=(mask^previous).bit_length()-1
        sign=1 if (mask>>bit)&1 else -1
        total+=sign*weights[bit]
        cubes+=sign*(start+bit+1)**3
        count+=sign
        yield count,total,cubes,mask
        previous=mask

def solve_note09(note):
    data=evidence(note)["observations.json"]
    weights=data["weights"]
    cardinality=int(re.search(r"exactly (\d+) set bits",note["description"]).group(1))
    half=len(weights)//2
    left=defaultdict(list)
    for count,s,cubes,mask in subset_states(weights[:half],0):
        if count<=cardinality:
            left[count,s,cubes].append(mask)
    solutions=[]
    for count,s,cubes,mask in subset_states(weights[half:],half):
        key=(cardinality-count,data["sum"]-s,data["check"]-cubes)
        for lm in left.get(key,[]):
            full=lm|(mask<<half)
            ids=[i for i in range(len(weights)) if (full>>i)&1]
            answer=",".join(map(str,ids))
            check(sum(weights[i] for i in ids)==data["sum"],"Subset weighted sum")
            check(sum((i+1)**3 for i in ids)==data["check"],"Subset cubic sum")
            if hashlib.sha256(answer.encode()).hexdigest()==data["answer_sha256"]:
                solutions.append((answer,ids))
    check(len(solutions)==1,"No unique hash-verified weighted subset")
    answer,ids=solutions[0]
    return answer,{"indices":ids,"cardinality":cardinality,
                  "weighted_sum":data["sum"],"cube_sum":data["check"]}



def solve_feedback(d):
    p=251
    candidates=[]
    for period in range(5,11):
        for a in range(p):
            buckets=[[] for _ in range(period)]
            for msg,cipher in d["probes"]:
                for i in range(1,len(msg)):
                    buckets[i%period].append((cipher[i]-msg[i]-a*cipher[i-1])%p)
            key=[Counter(vals).most_common(1)[0][0] for vals in buckets]
            residual=sum(sum(v!=key[j] for v in vals) for j,vals in enumerate(buckets))
            if residual>2:
                continue
            if a:
                ivs=[(cipher[0]-msg[0]-key[0])*pow(a,-1,p)%p for msg,cipher in d["probes"]]
                iv=Counter(ivs).most_common(1)[0][0]
            else:
                iv=0
            bad=[]
            for n,(msg,cipher) in enumerate(d["probes"]):
                prev=iv
                for i,m in enumerate(msg):
                    prev=(m+key[i%period]+a*prev)%p
                    if prev!=cipher[i]:
                        bad.append([n,i])
            if len(bad)!=1:
                continue
            out=[]
            prev=iv
            for i,c in enumerate(d["target"]):
                out.append((c-key[i%period]-a*prev)%p)
                prev=c
            if not all(v<128 for v in out):
                continue
            raw=bytes(out)
            if hashlib.sha256(raw).hexdigest()==d["answer_sha256"]:
                candidates.append((raw.decode("ascii"),{"period":period,"multiplier":a,
                    "iv":iv,"key":key,"bad_cells":bad}))
    check(len(candidates)==1,"Feedback parameters not unique")
    return candidates[0]


def solve_note10(note):
    return solve_feedback(evidence(note)["observations.json"])




def solve_note11(note):
    data=evidence(note)["observations.json"]
    F,G={},{}
    for x,y in data["probes"]:
        L,R=x>>4,x&15
        U,V=y>>4,y&15
        f=L^U
        g=R^V
        check(R not in F or F[R]==f,"Conflicting F value")
        check(U not in G or G[U]==g,"Conflicting G value")
        F[R]=f; G[U]=g
    check(len(F)==len(G)==16,"Incomplete nibble function calibration")
    out=[]
    for y in data["target"]:
        U,V=y>>4,y&15
        R=V^G[U]
        L=U^F[R]
        x=(L<<4)|R
        check((((L^F[R])<<4)|(R^G[L^F[R]]))==y,"Nibble replay failed")
        out.append(x)
    raw=bytes(out)
    check(hashlib.sha256(raw).hexdigest()==data["answer_sha256"],"Nibble answer hash")
    return raw.decode("ascii"),{"F":[F[i] for i in range(16)],"G":[G[i] for i in range(16)]}









def solve_note12(note):
    data=evidence(note)["observations.json"]
    models=[]
    for table in data["tables"]:
        p,rows=table["p"],table["rows"]
        candidates={}
        for bad_indices in itertools.combinations(range(len(rows)),3):
            rejected=set(bad_indices)
            retained=[row for i,row in enumerate(rows) if i not in rejected]
            try:
                solution=solve_mod([row[:-1] for row in retained],[row[-1] for row in retained],p)
            except ValueError:
                continue
            bad=[i for i,row in enumerate(rows)
                 if sum(a*b for a,b in zip(row[:-1],solution))%p!=row[-1]]
            if len(bad)==3:
                candidates[tuple(solution)]=bad
        check(len(candidates)==1,"Congruence table has no unique three-error solution")
        solution,bad=next(iter(candidates.items()))
        models.append({"modulus":p,"residues":list(solution),"bad_rows":bad})
    M=math.prod(m["modulus"] for m in models)
    results=[]
    for j in range(5):
        results.append(sum(m["residues"][j]*(M//m["modulus"])*
                       pow(M//m["modulus"],-1,m["modulus"]) for m in models)%M)
    answer=",".join(map(str,results))
    check(hashlib.sha256(answer.encode()).hexdigest()==data["answer_sha256"],
          "Congruence-vector answer hash")
    return answer,{"integers":results,"modulus_product":M,"tables":models}




def solve_note13(note):
    data=evidence(note)["observations.json"]
    p=data["p"]
    A,rhs=[],[]
    for xs,ys in data["probes"]:
        scale,known=1,0
        for x,y in zip(xs,ys):
            A.append([x,1,scale])
            rhs.append((y-known)%p)
            scale=3*scale%p
            known=(3*known+5*x+y)%p
    a,b,initial=solve_mod(A,rhs,p)
    check(a!=0 and b!=0,"Zero affine parameter")
    for xs,ys in data["probes"]:
        state=initial
        for x,y in zip(xs,ys):
            check((a*x+b+state)%p==y,"Stateful calibration replay")
            state=(3*state+5*x+y)%p
    state=initial
    recovered=[]
    for y in data["target"]:
        x=(y-b-state)*pow(a,-1,p)%p
        recovered.append(x)
        state=(3*state+5*x+y)%p
    raw=bytes(recovered)
    check(hashlib.sha256(raw).hexdigest()==data["answer_sha256"],"Stateful answer hash")
    return raw.decode("ascii"),{"gain":a,"bias":b,"initial_state":initial}




def solve_note14(note):
    data=evidence(note)["observations.json"]
    p=data["p"]
    coeff,bad=berlekamp_welch(data["observations"],p,10,5)
    check(coeff[-1]==1 and len(bad)==5,"Polynomial degree/error count")
    roots=[x for x in range(p) if poly_eval(coeff,x,p)==0]
    check(len(roots)==9,"Polynomial does not have nine distinct field roots")
    replay=[1]
    for root in roots:
        replay=poly_mul(replay,[-root%p,1],p)
    check(replay==coeff,"Root factorization replay")
    answer=",".join(map(str,roots))
    check(hashlib.sha256(answer.encode()).hexdigest()==data["answer_sha256"],"Root answer hash")
    return answer,{"coefficients":coeff,"bad_evaluation_points":bad,"roots":roots}



def gf256_mul(a,b):
    result=0
    while b:
        if b&1:
            result^=a
        b>>=1
        a<<=1
        if a&256:
            a^=0x11b
    return result

def gf256_table():
    table=[[gf256_mul(a,b) for b in range(256)] for a in range(256)]
    inv=[0]*256
    for a in range(1,256):
        inv[a]=table[a].index(1)
    return table,inv

def solve_gf256(A,b,table,inv):
    a=[row[:]+[rhs] for row,rhs in zip(A,b)]
    n=len(A[0])
    pivots=[]
    for c in range(n):
        k=next((k for k in range(len(pivots),len(a)) if a[k][c]),None)
        if k is None:
            continue
        j=len(pivots)
        a[j],a[k]=a[k],a[j]
        a[j]=[table[inv[a[j][c]]][v] for v in a[j]]
        for k in range(len(a)):
            if k!=j and a[k][c]:
                mul=table[a[k][c]]
                a[k]=[x^mul[y] for x,y in zip(a[k],a[j])]
        pivots.append(c)
    check(not any(not any(row[:n]) and row[n] for row in a),"Inconsistent GF256 system")
    check(len(pivots)==n,"Nonunique GF256 system")
    result=[0]*n
    for j,c in enumerate(pivots):
        result[c]=a[j][n]
    return result

def solve_extension(d):
    table,inv=gf256_table()
    probes=d["probes"]
    width=len(probes[0][0])
    rng=random.Random(0x256)
    found={}
    def dot(a,b):
        out=0
        for x,y in zip(a,b):
            out^=table[x][y]
        return out
    for trial in range(1000):
        indices=rng.sample(range(len(probes)),width+1)
        for j in range(width):
            if j in found:
                continue
            try:
                coef=solve_gf256([probes[i][0]+[1] for i in indices],
                                 [probes[i][1][j] for i in indices],table,inv)
            except ValueError:
                continue
            bad=sum(dot(coef,x+[1])!=y[j] for x,y in probes)
            if bad<=11:
                found[j]=coef
        if len(found)==width:
            break
    check(len(found)==width,"Extension bus robust calibration exhausted")
    matrix=[found[j] for j in range(width)]
    errors=[sum(dot(row,x+[1])!=y[j] for j,row in enumerate(matrix)) for x,y in probes]
    check(sum(errors)==11 and max(errors)<=1,"Extension bus probe fault count")
    out=bytearray()
    for y in d["target"]:
        out.extend(solve_gf256([r[:width] for r in matrix],
                              [v^r[-1] for v,r in zip(y,matrix)],table,inv))
    out=bytes(out).rstrip(b"\0")
    check(hashlib.sha256(out).hexdigest()==d["answer_sha256"],"Extension bus hash mismatch")
    return out.decode("ascii"),{"affine_rows_with_bias":matrix,"corrupted_cells":sum(errors)}


def solve_note15(note):
    return solve_extension(evidence(note)["observations.json"])




def solve_note16(note):
    data=evidence(note)["observations.json"]
    p,k=data["p"],9
    models=Counter()
    for seq in data["probes"]:
        A=[seq[i-k:i][::-1] for i in range(k,len(seq))]
        y=seq[k:]
        try:
            coeff=solve_mod(A,y,p)
        except ValueError:
            continue
        models[tuple(coeff)]+=1
    coeff,count=models.most_common(1)[0]
    check(count==11 and coeff[-1]!=0,"Wrong authentic stream count")
    bad=[]
    for i,seq in enumerate(data["probes"]):
        if not all(sum(coeff[j]*seq[t-1-j] for j in range(k))%p==seq[t]
                   for t in range(k,len(seq))):
            bad.append(i)
    check(len(bad)==4,"Wrong false-stream count")
    seq=data["terminal"][:]
    while len(seq)<120:
        oldest=(seq[k-1]-sum(coeff[j]*seq[k-2-j] for j in range(k-1)))*pow(coeff[-1],-1,p)%p
        seq.insert(0,oldest)
    check(all(sum(coeff[j]*seq[t-1-j] for j in range(k))%p==seq[t]
              for t in range(k,len(seq))),"Reversed recurrence replay")
    answer=",".join(map(str,seq[:k]))
    check(hashlib.sha256(answer.encode()).hexdigest()==data["answer_sha256"],
          "Reverse recurrence answer hash")
    return answer,{"coefficients_newest_first":list(coeff),"bad_streams":bad,
                  "initial_seed":seq[:k],"reconstructed_stream":seq}




def solve_note17(note):
    obs=evidence(note)
    lex=obs["compound-lexicon.json"]
    cap=obs["long-inscription.json"]
    symbols=lex["symbols"]
    lo,hi=lex["minimum_lexeme_length"],lex["maximum_lexeme_length"]
    constraints=[]
    domains={s:set() for s in symbols}
    for row in lex["examples"]:
        gloss,encoded=row["gloss"],row["encoded"]
        allowed=[]
        for lengths in itertools.product(range(lo,hi+1),repeat=len(gloss)):
            if sum(lengths)!=len(encoded):
                continue
            mapping={}
            pos=0
            for s,length in zip(gloss,lengths):
                word=encoded[pos:pos+length]; pos+=length
                if s in mapping and mapping[s]!=word:
                    break
                mapping[s]=word
            else:
                words=list(mapping.values())
                if any(a.startswith(b) or b.startswith(a)
                       for a,b in itertools.combinations(words,2)):
                    continue
                allowed.append(mapping)
                for s,word in mapping.items():
                    domains[s].add(word)
        check(allowed,"No valid segmentation for an example")
        constraints.append(allowed)
    solutions=[]
    def search(dom):
        dom={s:set(v) for s,v in dom.items()}
        while True:
            changed=False
            for options in constraints:
                valid=[m for m in options if all(w in dom[s] for s,w in m.items())]
                if not valid:
                    return
                for s in valid[0]:
                    narrowed=dom[s]&{m[s] for m in valid}
                    if not narrowed:
                        return
                    if narrowed!=dom[s]:
                        dom[s]=narrowed; changed=True
            fixed={s:next(iter(v)) for s,v in dom.items() if len(v)==1}
            for s,words in list(dom.items()):
                narrowed={w for w in words if all(
                    s==t or not(w.startswith(v) or v.startswith(w))
                    for t,v in fixed.items())}
                if not narrowed:
                    return
                if narrowed!=words:
                    dom[s]=narrowed; changed=True
            if not changed:
                break
        uncertain=[s for s in symbols if len(dom[s])>1]
        if not uncertain:
            solutions.append({s:next(iter(dom[s])) for s in symbols})
            return
        s=min(uncertain,key=lambda s:len(dom[s]))
        for word in sorted(dom[s]):
            branch={t:set(v) for t,v in dom.items()}
            branch[s]={word}
            search(branch)
            if len(solutions)>1:
                return
    search(domains)
    check(len(solutions)==1,"Compound lexicon not unique")
    code=solutions[0]
    for row in lex["examples"]:
        check("".join(code[s] for s in row["gloss"])==row["encoded"],"Lexicon replay")
    reverse={v:k for k,v in code.items()}
    text=cap["encoded"]
    decoded=[]
    pos=0
    while pos<len(text):
        matches=[(word,s) for word,s in reverse.items() if text.startswith(word,pos)]
        check(len(matches)==1,"Long inscription has ambiguous or invalid prefix")
        word,s=matches[0]
        decoded.append(s); pos+=len(word)
    message="".join(decoded)
    check(len(message)==cap["symbol_count"],"Inscription symbol count")
    check(zlib.crc32(message.encode())==cap["crc32"],"Inscription CRC32")
    answer=message+"|"+",".join(code[s] for s in symbols)
    return answer,{"dictionary":code,"message":message,"symbol_count":len(message),
                  "crc32":cap["crc32"],"examples_replayed":len(lex["examples"])}




def solve_note18(note):
    data=evidence(note)["samples.json"]
    rows=data["rows"]
    rng=random.Random(0xC0D1CE)
    # A large auxiliary prime is only used to fit candidate integer coefficients.
    # Every accepted model is subsequently checked with exact integer arithmetic.
    p=1000003
    candidates={}
    width=data["features"]+2
    for a,b in itertools.combinations(range(data["features"]),2):
        X=[[1]+r["features"]+[r["features"][a]*r["features"][b]] for r in rows]
        y=[r["output"] for r in rows]
        for _ in range(1000):
            ids=rng.sample(range(len(rows)),width)
            try:
                fit=solve_mod([X[i] for i in ids],[y[i] for i in ids],p)
            except ValueError:
                continue
            coeff=[v if v<=p//2 else v-p for v in fit]
            if not coeff[-1] or any(abs(v)>data["bound"] for v in coeff):
                continue
            bad=sorted(r["id"] for r,x in zip(rows,X)
                       if sum(c*v for c,v in zip(coeff,x))!=r["output"])
            if len(bad)==data["corrupt_rows"]:
                answer=f"{a},{b}|" + ",".join(map(str,coeff))+"|"+",".join(bad)
                candidates[answer]={"features":[a,b],"coefficients":coeff,"bad_ids":bad}
                break
    check(len(candidates)==1,"Could not find one validated integer interaction model")
    return next(iter(candidates.items()))



def solve_unwritten(d):
    n=d["width"]**2
    rows=[(1<<int(i),bit) for i,bit in d["known"].items()]
    for r in d["parities"]:
        mask=0
        for i in r["cells"]:
            mask^=1<<i
        rows.append((mask,r["parity"]))
    bits=binary_solve(rows,n)
    check(bits is not None,"Missing image cells not uniquely recoverable")
    packed=sum(v<<j for j,v in enumerate(bits))
    check(all((packed&mask).bit_count()%2==b for mask,b in rows),"Image parity replay failed")
    answer="".join(map(str,bits))
    check(zlib.crc32(answer.encode())==d["checksum"],"Image CRC mismatch")
    return answer,{"missing_cells":n-len(d["known"]),"crc32":d["checksum"]}


def solve_note19(note):
    return solve_unwritten(evidence(note)["parity-card.json"])



def solve_exponent(d):
    p=d["p"]
    calibration=d["calibration"]
    logs={}
    bases=set(x for x,y in calibration)
    for base in bases:
        table={}
        x=1
        for e in range(p-1):
            table[x]=e
            x=x*base%p
        check(len(table)==p-1,"Calibration base not a generator")
        logs[base]=table
    exponents=[logs[base][y] for base,y in calibration]
    check(all(e&1 for e in exponents),"Even channel exponent")
    inv=[pow(e,-1,p-1) for e in exponents]
    vals=[pow(y,inv[i%len(inv)],p) for i,y in enumerate(d["target"])]
    check(all(v<128 for v in vals),"Exponent inverse not ASCII")
    raw=bytes(vals)
    check(hashlib.sha256(raw).hexdigest()==d["answer_sha256"],"Exponent answer hash")
    return raw.decode("ascii"),{"exponents":exponents}


def solve_note20(note):
    return solve_exponent(evidence(note)["observations.json"])




def solve_note21(note):
    data=evidence(note)["observations.json"]
    residues=[]
    moduli=[]
    for p,s,product,a,b,quadratic,cubic in data["rows"]:
        candidates=[v for v in range(p)
                    if (v*v-s*v+product)%p==0
                    and (a*v*v+b*v)%p==quadratic
                    and (v*v*v+3*v+5)%p==cubic]
        check(len(candidates)==1,"Tagged root not unique")
        residues.append(candidates[0]); moduli.append(p)
    M=math.prod(moduli)
    value=sum(r*(M//p)*pow(M//p,-1,p) for p,r in zip(moduli,residues))%M
    check(value<1<<105,"Tagged CRT integer outside bit bound")
    check(all(value%p==r for p,r in zip(moduli,residues)),"Tagged CRT replay")
    answer=str(value)
    check(hashlib.sha256(answer.encode()).hexdigest()==data["answer_sha256"],"Tagged CRT hash")
    return answer,{"integer":value,"moduli":moduli,"residues":residues,"modulus_product":M}




def solve_note22(note):
    data=evidence(note)["observations.json"]
    p=data["p"]
    coeff=data["coefficients"]
    roots=[x for x in range(p) if poly_eval(coeff,x,p)==0]
    check(len(roots)==len(coeff)-1,"Wrong number of distinct field roots")
    replay=[1]
    for root in roots:
        replay=poly_mul(replay,[-root%p,1],p)
    check(replay==coeff,"Exact polynomial factorization replay")
    answer=",".join(map(str,roots))
    check(hashlib.sha256(answer.encode()).hexdigest()==data["answer_sha256"],"Exact-root answer hash")
    return answer,{"roots":roots}



def solve_parity_permutation(d):
    w=32
    probes=d["probes"]
    rng=random.Random(0xC0A1E)
    found={}
    for trial in range(5000):
        sol=binary_solve([(x|(1<<w),y) for x,y in rng.sample(probes,w+1)],w+1)
        if sol is None:
            continue
        for j in range(w):
            if j in found:
                continue
            mask=sum(((sol[k]>>j)&1)<<k for k in range(w+1))
            bad=sum(((mask&(x|(1<<w))).bit_count()&1)!=((y>>j)&1) for x,y in probes)
            if bad<=17:
                found[j]=mask
        if len(found)==w:
            break
    check(len(found)==w,"Parity-coupled calibration exhausted")
    fullmask=(1<<w)-1
    rows=[found[j]&fullmask for j in range(w)]
    constants=[(found[j]>>w)&1 for j in range(w)]
    common=sum((sum((r>>k)&1 for r in rows)>w//2)<<k for k in range(w))
    single=[r^common for r in rows]
    check(all(v and v&(v-1)==0 for v in single) and len(set(single))==w,
          "Recovered map lacks shared-parity permutation structure")
    perm=[v.bit_length()-1 for v in single]
    errors=[]
    for x,y in probes:
        predicted=sum((((rows[j]&x).bit_count()&1)^constants[j])<<j for j in range(w))
        errors.append((predicted^y).bit_count())
    check(sum(errors)==17 and max(errors)<=1,"Parity-coupled probe error model")
    raw=bytearray()
    for y in d["target"]:
        sol=binary_solve([(rows[j],((y>>j)&1)^constants[j]) for j in range(w)],w)
        check(sol is not None,"Parity-coupled map is singular")
        x=sum(v<<j for j,v in enumerate(sol))
        raw.extend(x.to_bytes(4,"little"))
    check(hashlib.sha256(raw).hexdigest()==d["answer_sha256"],"Parity-coupled hash mismatch")
    return raw.decode("ascii"),{"common_parity_mask":common,"physical_to_logical":perm,
                               "xor_mask":sum(v<<j for j,v in enumerate(constants))}


def solve_note23(note):
    return solve_parity_permutation(evidence(note)["observations.json"])




SOLVERS = [
    solve_note01, solve_note02, solve_note03, solve_note04, solve_note05,
    solve_note06, solve_note07, solve_note08, solve_note09, solve_note10,
    solve_note11, solve_note12, solve_note13, solve_note14, solve_note15,
    solve_note16, solve_note17, solve_note18, solve_note19, solve_note20,
    solve_note21, solve_note22, solve_note23,
]

def write_json(path: Path, value) -> None:
    path.write_text(json.dumps(value, indent=2, ensure_ascii=True)+"\n",encoding="utf-8")

def recover(source: Path, out: Path) -> dict:
    raw=source.read_bytes()
    data=json.loads(raw)
    check(data.get("title")=="Marlene's Ledger","Unexpected challenge title")
    check(len(data["calibration"])==4,"Expected four opening experiments")
    pages=data["notebook"]["pages"]
    check(len(pages)==len(SOLVERS)+1,"Unexpected number of notebook records")
    check([p["number"] for p in pages]==list(range(1,len(pages)+1)),
          "Page numbers must be consecutive and one-based")
    out.mkdir(parents=True,exist_ok=True)
    (out/"records").mkdir(exist_ok=True)
    (out/"notes").mkdir(exist_ok=True)
    (out/"canonical_answers").mkdir(exist_ok=True)
    source_hash=hashlib.sha256(raw).hexdigest()
    print("Input SHA-256:",source_hash,flush=True)
    previous,calibration=solve_calibration(data)
    token=previous
    write_json(out/"calibration.json",calibration)
    print("Four calibration experiments solved.",flush=True)
    print("Native token:",token,flush=True)
    salt=bytes.fromhex(data["notebook"]["salt"])
    answers,details,checks={},{},[]
    for n,page in enumerate(pages,1):
        plain=decrypt_record(page,previous,salt)
        (out/"records"/f"{n:02}.txt").write_bytes(plain)
        row={"record":n,"plaintext_bytes":len(plain),
             "sha256":hashlib.sha256(plain).hexdigest(),"verified":True}
        checks.append(row)
        print(f"Record {n:02}: plaintext SHA-256 OK ({len(plain)} bytes)",flush=True)
        if n==len(pages):
            flag=plain.decode("ascii")
            check(re.fullmatch(r"BYPASS_CTF\{[^{}\r\n]+\}",flag) is not None,
                  "Final plaintext does not match the required flag format")
            (out/"flag.txt").write_text(flag+"\n",encoding="ascii")
            summary={"source_sha256":source_hash,"calibration_token":token,
                     "records_verified":len(checks),
                     "puzzle_answers_computed":len(answers),
                     "flag":flag,"flag_plaintext_sha256":row["sha256"],"checks":checks}
            write_json(out/"verification.json",summary)
            print("FLAG:",flag,flush=True)
            print(f"Verified {len(checks)} records and computed {len(answers)} puzzle answers.",flush=True)
            return summary
        note=json.loads(plain)
        check(note["note"]==n,"Plaintext note number mismatch")
        write_json(out/"notes"/f"{n:02}.json",note)
        answer,detail=SOLVERS[n-1](note)
        check(isinstance(answer,str) and "\n" not in answer and "\r" not in answer,
              "Canonical answer must be a single string without a newline")
        answers[str(n)]=answer
        details[str(n)]=detail
        (out/"canonical_answers"/f"{n:02}.txt").write_text(answer,encoding="utf-8")
        write_json(out/"answers.json",answers)
        write_json(out/"details.json",details)
        row["answer_sha256"]=hashlib.sha256(answer.encode("utf-8")).hexdigest()
        print(f"  Puzzle {n:02}: solved; canonical answer is {len(answer.encode('utf-8'))} bytes",flush=True)
        previous=answer
    raise ValueError("Missing final record")

def main() -> None:
    parser=argparse.ArgumentParser(description=__doc__)
    parser.add_argument("source",nargs="?",type=Path,default=Path("Marlenes_Ledger.json"),
                        help="Original challenge JSON")
    parser.add_argument("--out",type=Path,default=Path("recovered"),
                        help="Directory for decrypted records, answers and verification evidence")
    args=parser.parse_args()
    try:
        recover(args.source,args.out)
    except (ValueError,OSError,KeyError,IndexError,TypeError) as exc:
        parser.exit(1,f"Error: {exc}\n")

if __name__=="__main__":
    main()

```
