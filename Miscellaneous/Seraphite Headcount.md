# Seraphite Headcount

**Flag:** `BYPASS_CTF{n0_0n3_15_ju57_4_num83r}`

**Challenge file:** `Seraphite_Headcount.csv`
**Format:** `BYPASS_CTF{...}`

---

## 0. Overview

The challenge is a single CSV file built as a multi-stage sealed-notebook chain:

1. A **census register** contains three self-contained puzzles. Their canonical answers, packed into one compact JSON array and SHA-256 hashed, produce the **native token**.
2. The native token is the first key in a **chain of 21 sealed notes**. Each of notes 1–20 is an independent puzzle; solving it yields an exact *canonical answer* string that decrypts the **next** note. Note 21's plaintext is the literal flag.

Every note page carries a SHA-256 of its plaintext, so every answer is validated twice: by its own internal checksum/CRC/hash (where present) and by the fact that the next page decrypts and passes its SHA-256 check.

### CSV layout

```text
control,0     token rule + notebook pointer
census,0..2   the three census puzzles
notebook,0    sealed-notebook salt + decryption rule
page,1..21    {"number": n, "sha256": "<sha256 of inflated plaintext>"}
body,n:0      base64 body ciphertext for note n
```

---

## 1. Layer 0 — the census register → native token

The `control` row says:

> *Token SHA256 of compact ASCII JSON array of answers to census records, in printed order, lowercase hex.*

All three census puzzles have unique solutions.

### Census 0 — Bunkroom table

A 5×5 Latin square (digits 1..5, each once per row and column). The clue list gives pair sums `[r, c, r2, c2, s]` for adjacent cells in rows and columns. Since each row/column constraint leaves very few permutations, a backtracking search over rows satisfying the horizontal sums and then the vertical sums gives the unique grid:

```text
[[2,4,1,5,3],
 [3,5,2,1,4],
 [1,3,5,4,2],
 [4,1,3,2,5],
 [5,2,4,3,1]]
```

### Census 1 — Procession line

Eight residents, one line, and offsets `[a, b, d]` meaning *b is exactly d positions after a*. Testing all 8! permutations leaves one:

```text
[5,1,2,3,4,0,6,7]
```

### Census 2 — Witness groups

Thirteen witnesses (bits 0..12). Each group claims an exact number of truthful statements. Brute-forcing the 2¹³ bit vectors leaves one:

```text
[1,0,1,0,1,1,0,1,0,1,0,1,0]
```

### Native token

Compact ASCII JSON of the three answers, in printed order:

```python
compact = json.dumps(answers, separators=(',', ':'))
# [[[2,4,1,5,3],[3,5,2,1,4],[1,3,5,4,2],[4,1,3,2,5],[5,2,4,3,1]],
#  [5,1,2,3,4,0,6,7],
#  [1,0,1,0,1,1,0,1,0,1,0,1,0]]

token = hashlib.sha256(compact.encode('ascii')).hexdigest()
```

**Native token:**

```text
09515f1c3c5aa28218aafb219a984771dfd48db47aefb7c889b13182fbaa50fe
```

---

## 2. The sealed-note cipher

The `notebook` row is JSON:

```json
{
  "format": "sealed field notes",
  "salt": "e77860de5111154fa2db7f6cdd0f17b4",
  "rule": "..."
}
```

Decryption rule for record `n` (1-based):

```python
key = sha256(UTF8(previous_answer) + bytes.fromhex(salt_bytes)).digest()

keystream = b""
counter = 0
while len(keystream) < len(body):
    keystream += hmac_sha256(
        key,
        n.to_bytes(2, "big") + counter.to_bytes(4, "big")
    )
    counter += 1

plaintext = zlib.decompress(base64.b64decode(body) XOR keystream)
assert sha256(plaintext).hexdigest() == page[n].sha256
```

* The salt is the **hex-decoded** value (`e77860de5111154fa2db7f6cdd0f17b4` → 16 bytes), not its ASCII bytes.
* `previous_answer` for note 1 is the **native token**.
* For note *n* > 1 it is the *exact* canonical answer string from note *n*−1, with no trailing newline.
* Note 21's plaintext is the literal flag.

All 21 page SHA-256 checks pass.

---

## 3. The 20 puzzle notes

Every answer below was verified both by its internal check (SHA-256 / CRC32 / `answer_sha256`) and by decrypting the following note.

### Note 1 — Telescope plate registration

*Evidence:* `catalog.json` (1100 stars), `plate.json` (98 detections, 5 unlabeled fiducials, 60 candidate fiducial IDs, exactly 42 genuine extra detections, scale bounds [0.8, 2.4], tolerance 4.0).

The transform is a 2D similarity with optional reflection:

```text
g = s · R · F · c + t
```

Method:

1. Take the two farthest fiducials (`fid[2]`, `fid[3]`, distance 5690.84) as an anchor pair.
2. Enumerate every ordered pair of candidate fiducial IDs and both orientations (direct/reflected), compute the similarity from the two correspondences, and score all five fiducials.
3. Exactly one hypothesis survived: candidate indices `[57, 51, 10, 4, 43]` with a **reflected** fit.
4. Refine by least squares over the five fiducial correspondences → scale `1.729799`, max residual `1.429` (within tolerance 4.0).
5. Transforming the catalog with that fit matches exactly **42** distinct detections.

**Canonical answer (281 chars):**

```text
S0080,S0114,S0140,S0149,S0239,S0266,S0288,S0329,S0332,S0350,S0353,S0360,S0393,S0397,S0416,S0418,S0454,S0517,S0584,S0607,S0608,S0614,S0657,S0659,S0676,S0696,S0698,S0699,S0795,S0822,S0837,S0838,S0869,S0878,S0942,S0950,S0981,S0989,S1004,S1007,S1076,S1082|S0031,S0172,S0545,S0566,S0679
```

### Note 2 — Damaged 24×24 nonogram

*Evidence:* 24 row clues and 24 column clues. 14 run lengths are erased (`null`) — two each in 7 rows and 7 columns. Every line still has its exact total filled count. Quadrant counts: `[81, 79, 79, 77]` (TL, TR, BL, BR). Diagonals: main = 14, anti = 10.

Method:

1. For each line, replace `null` runs by positive integer compositions summing to the residual, then distribute the remaining slack into the gaps. This gave 65,278 row candidates and 60,300 column candidates.
2. Solve as a CSP: propagate forced cells from the AND/OR of line candidates and from quadrant/diagonal count bounds, then DFS with MRV cell branching.
3. One unique solution; all quadrant counts, both diagonals, and all line totals match.

Grid (row-major; concatenating the 24 rows gives the 576-bit canonical answer):

```text
110011110011010101101110
111110101111100011111010
011110010001101010011001
000101111100110010110111
011101110001001001110001
110110110111111101011101
000101010011010110110111
100001011011110001010001
111000110111110010010011
010000111100011010010000
110011001101110001010101
000111000001110011100111
101100111100010001011111
001011110001110011010011
101110110111110001011000
110001010000101110111000
110110100000100110100110
111110110011100001010111
100110010110001110000111
101010000010000101111111
110100110011111001001101
110101000110111011111000
001111011101000101010001
101110001111101010011001
```

### Note 3 — 8×8 Killer Sudoku

*Evidence:* 27 cages (each with member cell indices and exact sum), 18 givens, 8×8 Latin square on digits 1..8.

Method: domain propagation with row/column all-different and cage-sum DP pruning, plus MRV backtracking. Exactly one solution.

**Canonical answer (64 digits):**

```text
6712845338476215562837412165438782547136458316727431256813765824
```

### Note 4 — 9×9 irregular polyform exact cover

*Evidence:* 9×9 board with 7 holes (74 cells to cover), 19 polyforms with local cell lists, and one anchor cell per piece that must lie inside that piece. Pieces may be rotated, reflected, and translated.

Method:

1. Generate all distinct dihedral orientations for each piece (up to 8).
2. Generate all translations that stay inside the board, avoid holes, and contain the piece's anchor.
3. Exact-cover search with MRV (choose the remaining piece with the fewest compatible placements). Unique tiling over all 74 cells.

*Serialization note:* the exact row/column ordering and `row.column` formatting were pinned by note 5's SHA-256; the accepted form sorts cells by column then row and formats them as `row.column`.

**Canonical answer (409 chars):**

```text
3TKZ4:3.5,4.5|64MEY:4.0|79U3W:0.5|94KLS:6.3,7.3,8.3,8.4|ALKXK:7.4,7.5,8.5,8.6|B326S:8.0,8.1,7.2,8.2|ELPBW:7.7,8.7,7.8,8.8|F2WTY:5.0,6.0,7.0,5.1,6.1,7.1|KX3ZK:2.5,2.6,3.6|QYY6M:5.3,5.4,6.4,6.5,6.6|RBY9F:4.2,5.2,3.3,4.3|X85HY:1.5,0.6,1.6,0.7,1.7|XH94E:5.5,4.6,5.6,5.7,6.7,6.8|YD2V9:3.0,3.1,4.1|YUS89:7.6|YYUSS:2.7,3.7,4.7,2.8,3.8|ZFPSA:0.1,0.2,1.2,2.2,0.3,1.3|ZSM6M:2.3,0.4,1.4,2.4,3.4,4.4|ZTDVX:0.0,1.0,2.0,1.1
```

### Note 5 — 3D survey frame network + beacon ranges

*Evidence:* 5 frames `F0..F4`, 10 frame-pairs in the overlap graph (6 edges present, 13 ties each). 10 of 13 ties per pair are exact. Transform per frame: `g = s·P·local + t` with `s ∈ {1,2,3}`, `P` a signed axis permutation (48 possibilities), `t` integer. `F0` is identity.

Method:

1. BFS over the overlap graph from `F0`. For each edge to an unknown frame, try all 48 signed permutations × 3 scales, compute the implied offset for every tie, and count equal offsets. The correct transform is the unique candidate matching exactly 10 of 13 ties.
2. Recovered transforms:

| Frame | scale | signed permutation P | translation t |
|---|---|---|---|
| F0 | 1 | identity | (0,0,0) |
| F1 | 1 | diag(-1, 1, -1) | (1044, -750, 726) |
| F2 | 3 | rows (1,0,0),(0,0,1),(0,-1,0) | (198, 222, -888) |
| F3 | 3 | rows (0,0,1),(0,-1,0),(1,0,0) | (138, -516, -1200) |
| F4 | 2 | rows (0,-1,0),(-1,0,0),(0,0,1) | (-1050, -336, -1086) |

3. Every one of the six edges then has exactly 10 matching and 3 mismatching ties → **18 corrupted control IDs**: `T02,T07,T11` in each pair `01,03,12,14,23,34`.
4. Transform the 35 range stations into global coordinates and solve `|G − B|² = squared_range` for integer `B` using four-station intersection subsets (exact integer arithmetic):
   * **True beacon:** `(-725, -99, -409)` — exactly **17** stations match (matching `genuine_ranges = 17`).
   * **Coherent false beacon:** `(-451, 37, -91)` — 15 stations match.
   * Altered readings: `S07`, `S16`, `S19`.
5. *Semantics pinned by note 6's SHA-256:* "corrupted range IDs" means **all 18 non-genuine range records** (15 false-beacon stations + 3 altered), not just the 3 altered ones.

**Canonical answer (193 chars):**

```text
-725,-99,-409|01T02,01T07,01T11,03T02,03T07,03T11,12T02,12T07,12T11,14T02,14T07,14T11,23T02,23T07,23T11,34T02,34T07,34T11|S02,S05,S07,S08,S09,S13,S15,S16,S18,S19,S20,S21,S24,S25,S27,S28,S29,S31
```

### Note 6 — Inventory subset with two measurements and class quotas

*Evidence:* 36 items, each with `mass`, `flux`, `class`; target total mass `645882931583`, total flux `592359215295`, class counts `[5, 5, 1, 3, 3]`.

Method: meet-in-the-middle over classes.

* Classes 0–1: `C(8,5) × C(7,5) = 56 × 21 = 1176` combinations.
* Classes 2–4: `C(7,1) × C(7,3) × C(7,3) = 7 × 35 × 35 = 8575` combinations.

Match `(mass, flux)` complements. Exactly one subset of 17 items satisfies everything.

**Canonical answer:**

```text
M00,M05,M09,M10,M11,M13,M15,M16,M17,M18,M19,M21,M25,M26,M28,M31,M34
```

### Note 7 — Gate schedules + constrained transit route

*Evidence:* 9 gates, 90 calibration observations per gate with exactly 3 false bits each. Gate schedule is `(p, a, s)` with `p ∈ [3,9]`, `a ∈ [0,p)`, `1 ≤ s < p`; departure `t` is legal iff `(t − a) mod p < s`.

1. Brute-force `(p,a,s)` per gate against 90 observations; unique schedule with exactly 3 faults per gate:

```text
G00:5,2,3;G01:8,5,1;G02:4,2,2;G03:9,6,5;G04:7,1,3;
G05:5,1,1;G06:3,0,2;G07:4,2,3;G08:4,3,3
```

2. Network: 36 nodes `N00..N35`, 166 edges, all forward-only (DAG), start `N00` at tick 0, visit checkpoints `N11` then `N24`, end `N35`. Budgets: energy 42, risk 31, deadline 100. Must use all four colors. `permit_color = 1`, `permit_discount = 19`, `change_fee = 6`. Visiting `N11` grants the voucher; it must be used exactly once on a later color-1 edge (effective toll `max(0, toll − 19)`).
3. Solve with DAG dynamic programming. State: `(node, color_mask, last_color, checkpoint_mask, voucher_state)` → Pareto frontier of `(cost, arrival, energy, risk, path, voucher_edge)`. Extend each outgoing edge with the next legal departure `t ≥ arrival`, wait, add duration, energy, risk, change fee and (optionally) voucher discount.
4. Optimal route:

```text
N00 > N01 > N05 > N11 > N12 > N18 > N24 > N27 > N33 > N35
edges: Q000, Q008, Q031, Q058, Q066, Q096, Q128, Q145, Q164
```

Voucher used on `Q066` (color 1, toll 19 → 0). Tolls after discount: 137; color changes: 4 × 6 = 24; **total cost 161**, arrival **32**, energy 42/42, risk 21/31, colors used {0,1,2,3}.

**Canonical answer:**

```text
G00:5,2,3;G01:8,5,1;G02:4,2,2;G03:9,6,5;G04:7,1,3;G05:5,1,1;G06:3,0,2;G07:4,2,3;G08:4,3,3|N00>N01>N05>N11>N12>N18>N24>N27>N33>N35|Q066|161|32
```

### Note 8 — 13×13 parity image with missing cells

*Evidence:* 13×13 = 169 cells, 106 known, **63 missing**, 104 XOR parity observations, CRC32 target `2630393423`.

Method: linear system over GF(2) with 63 variables. Gaussian elimination gave rank 63 (no free variables, no inconsistency). Reconstruct the 169 bits; `zlib.crc32` of the ASCII bit string equals `2630393423`.

Grid (row-major):

```text
0111010001101
1101000001010
1001101010011
0010101000111
0001101011100
0100010000000
1100110110101
0100110100000
1001010010111
0110001101100
1000010001010
1011111111111
0100001001110
```

### Note 9 — Probe tomography with permuted export bus

*Evidence:* 25 vertices `V00..V24`, unknown simple undirected graph; output is `y = A·x`; exported channels permute canonical vertices. 15 label-calibration observations, two damaged; 75 probe tests; each output channel has at most 6 corrupt readings.

Method:

1. Label calibration: each observation is a pair of permutations of 25 unique labels. The mapping `slot → canonical index` occurs 13/15 times (observations 3 and 10 are the damaged ones):

```text
p = [16,23,19,17,24,4,7,12,6,13,8,10,18,1,21,11,3,22,2,15,20,9,0,5,14]
```

2. Transform measured vectors back to canonical order: `y[:, p[slot]] = measured[:, slot]`.
3. For each canonical vertex `i`, recover its 24-bit adjacency row by RANSAC: sample 24 test rows, solve `X_sub·a = y_sub`, accept only near-binary solutions with at most 6 mismatches over all 75 tests. Every vertex had exactly one solution.
4. Result: **62 undirected edges**, perfectly symmetric, no self-loops, only 0–2 mismatches per channel (well within the ≤6 allowance).

**Canonical answer (62 edges, then permutation):**

```text
V00>V01,V01>V02,V02>V03,V02>V05,V02>V07,V02>V24,V03>V04,V03>V06,V03>V08,V03>V14,V03>V22,V04>V05,V04>V11,V05>V06,V05>V10,V05>V16,V05>V18,V05>V19,V06>V07,V06>V08,V06>V16,V06>V24,V07>V08,V07>V21,V07>V22,V08>V09,V08>V10,V08>V18,V08>V22,V08>V23,V08>V24,V09>V10,V09>V12,V09>V14,V09>V18,V09>V19,V09>V24,V10>V11,V11>V12,V11>V18,V11>V23,V12>V13,V13>V14,V13>V17,V14>V15,V14>V17,V14>V19,V14>V23,V15>V16,V15>V17,V16>V17,V16>V19,V16>V21,V17>V18,V18>V19,V18>V20,V18>V24,V19>V20,V20>V21,V21>V22,V22>V23,V23>V24|16,23,19,17,24,4,7,12,6,13,8,10,18,1,21,11,3,22,2,15,20,9,0,5,14
```

### Note 10 — Quadratic 8-bit permutation (S-box)

*Evidence:* 195 byte input/output examples (some outputs have one wrong bit), 80-byte ciphertext, CRC32 `3573814797`. Each of the 8 output Boolean functions has algebraic degree ≤2 over GF(2) in 8 variables → 37 ANF monomials per output bit (1 constant + 8 linear + 28 quadratic).

Method:

1. For each output bit, run GF(2) RANSAC: sample 37 examples, solve the 37×37 linear system for ANF coefficients, then count agreements over all 195 examples.
2. Best per-bit matches: 190, 193, 191, 193, 192, 188, 193, 191 of 195.
3. Combined check: 166 examples match exactly; 29 examples differ in exactly one output bit; **no example differs in more than one bit** — exactly matching the stated corruption model.
4. The resulting map is a valid permutation of `0..255`. Invert it on the 80 ciphertext bytes → 80-byte ASCII message; CRC32 matches.

**Message:**

```text
WXV378JM69ZSDRQFHHSXPQF5Z9SU5WLZL3US7ME9WG2GFTW8ELBBMUYC5X2AUCTSF8XPPGVXUX84ANXX
```

**Canonical answer:** the message above, then `|`, then the 256 permutation outputs `F(0)..F(255)` as 512 lowercase hex characters (full string in the appendix).

### Note 11 — Constrained minimum bisection

*Evidence:* 22 vertices, left set size 11, vertex 0 forced left, 5 quota groups with exact left counts, 88 weighted undirected edges.

Method: brute-force all `C(21,10) = 352,716` subsets containing vertex 0. 1,224 satisfy all quota groups. Compute cut weight for each; minimize cut cost, then lexicographic ascending left vector.

**Minimum cut:** `1214`
**Left vertices:** `0,1,2,3,4,9,10,12,13,16,18`

**Canonical answer:**

```text
1214|0,1,2,3,4,9,10,12,13,16,18
```

### Note 12 — 3D point-cloud transforms

*Evidence:* global reference 65 points; 5 scans `R00..R04` with 38 points each; exactly 21 points per scan match the global set.

Transform format: assign each global axis a unique local axis, optionally negate, scale? (No scale here) then add integer translation:

```text
g[i] = sign[i] · local[perm[i]] + t[i]
```

For each scan, try all 6 axis permutations × 8 sign combinations. For every local/global point pair, compute candidate translation `t = g − sign·local[perm]` and count multiplicities over `38 × 65` pairs. The correct transform is the unique candidate with multiplicity exactly 21. All five scans gave one unique transform each, with 21 distinct matches.

**Canonical answer:**

```text
R00:2,0,1,1,-1,1,555,-296,-1993;R01:1,0,2,-1,1,-1,-1253,129,-1140;R02:0,2,1,1,1,1,1311,769,79;R03:2,0,1,-1,1,1,510,-491,-1953;R04:1,0,2,1,1,1,1496,-918,1715
```

### Note 13 — Stable marriage with placement costs

*Evidence:* 9 left and 9 right participants, strict complete preference orders, 9×9 cost matrix.

Method: brute-force all 9! = 362,880 bijections; test stability (no unmatched pair prefers each other to their partners). Exactly **2** stable matchings exist. Compare total placement cost; tie-break by lexicographic right-partner vector in left order.

**Optimum cost:** `2087`
**Partner vector:** `(6,8,4,7,2,5,1,3,0)`

**Canonical answer:**

```text
2087|6,8,4,7,2,5,1,3,0
```

### Note 14 — Precedence-constrained Hamiltonian path

*Evidence:* 15 nodes `0..14`, directed cost matrix with `null` forbidden edges, 13 precedence pairs `[a,b]` requiring `a` before `b`.

Method: Held-Karp DP over subsets of internal nodes `1..13`.

* State `(mask, last)` stores the best `(cost, lexicographic path prefix)`.
* Only add node `v` when all predecessors of `v` are already visited.
* At the full mask, append node 14 and choose the minimum `(total cost, full path)`.

**Minimum fee:** `555`
**Route:** `0,8,9,4,13,11,6,7,1,2,12,5,10,3,14`

**Canonical answer:**

```text
555|0,8,9,4,13,11,6,7,1,2,12,5,10,3,14
```

### Note 15 — Weighted 4-channel graph coloring

*Evidence:* 21 vertices, 4 channels, 89 interference edges, per-vertex/per-channel assignment costs.

Method:

1. Formulate as a binary MILP: `x[v,c] ∈ {0,1}`, exactly one color per vertex, and `x[u,c] + x[v,c] ≤ 1` for each edge `(u,v)` and color `c`. Minimize total assignment cost.
2. HiGHS finds the optimum **867**.
3. For the lexicographic tie-break, process vertices 0..20 in order; for each, try colors 0,1,2,3 and keep the first that permits a completion with total cost exactly 867 (sequential MILP feasibility checks).

**Channels (vertices 0..20):** `101312210002333213020`

**Canonical answer:**

```text
867|101312210002333213020
```

### Note 16 — 34-bit subset with weighted and cubic checks

*Evidence:* 34 weights, exactly 15 set bits, target weighted sum `6221532286`, target sum of cubed 1-based indices `196259`, plus `answer_sha256`.

Method: meet-in-the-middle, split into indices 0..16 and 17..33 (2¹⁷ = 131,072 subsets each). For each half record `(count, weight_sum, cube_sum)`. Match left subsets to right subsets with complementary count/sum/cube. Exactly one raw match, and its sorted comma-separated index string hashes to the supplied SHA-256.

**Canonical answer:**

```text
1,2,4,7,8,15,16,19,20,22,28,29,30,32,33
```

### Note 17 — 2D survey datums + beacon (false-cluster variant)

*Evidence:* 3 frames `A`, `B`, `C`; 14 control ties per frame (10 genuine each); scales `[1,2,3,4]`; 2D signed axis permutation + positive integer scale + integer translation. Each tie gives both local and global coordinates. 66 range stations (22/frame); exactly 19 genuine beacon ranges; limit `[-2048, 2048]^2`.

1. Fit each frame separately: try 2 axis permutations × 4 signs × 4 scales = 32 transforms, count translations `g − s·sign·local[perm]` on its 14 ties, require multiplicity 10. Unique per frame:

| Frame | perm | signs | scale | translation |
|---|---|---|---|---|
| A | (1,0) | (-1, +1) | 2 | (310, -411) |
| B | (0,1) | (+1, -1) | 3 | (-172, 733) |
| C | (1,0) | (+1, -1) | 1 | (540, 216) |

2. Corrupted control IDs (4 per frame): `AT02,AT06,AT11,AT13`, `BT02,BT06,BT11,BT13`, `CT02,CT06,CT11,CT13` — 12 total.
3. Transform all 66 stations to global and intersect circle equations `|G−B|² = square_range` using triples:
   * **True beacon:** `(-1208, 549)` — exactly **19** matches (in bounds).
   * **False beacon:** `(-997, 170)` — 18 matches (also in bounds).
4. Corrupted range IDs = all non-genuine ranges = `66 − 19 = 47` station IDs.

**Canonical answer:**

```text
-1208,549|AT02,AT06,AT11,AT13,BT02,BT06,BT11,BT13,CT02,CT06,CT11,CT13|R00,R02,R03,R04,R05,R06,R07,R10,R11,R12,R13,R14,R15,R17,R19,R20,R21,R22,R24,R25,R27,R28,R29,R30,R32,R33,R34,R35,R36,R37,R38,R39,R42,R44,R47,R48,R49,R51,R52,R56,R57,R58,R59,R62,R63,R64,R65
```

### Note 18 — Ultrametric dendrogram reconstruction

*Evidence:* 32 leaves (`L00..L31`); 3,472 replicates = `C(32,2) × 7`; seven shuffled measurements per pair, two altered values; binary hierarchy; all internal merge heights distinct.

Method:

1. Group the 7 measurements by unordered leaf pair. For all 496 pairs the true height is the strict majority value (5/7), so the per-pair mode gives the exact ultrametric distance matrix.
2. Sort all 496 pairs by height ascending. Use union-find: whenever a pair joins two different components, record a merge at that height with the union of descendant leaves.
3. Exactly **31 merges** occur, heights strictly increasing from 3 to 334; root at height 334 contains all 32 leaves.

Merge heights (ascending):

```text
3, 18, 34, 46, 59, 75, 82, 97, 101, 108, 120, 130, 138, 153, 159,
175, 178, 185, 196, 204, 217, 224, 238, 252, 262, 272, 286, 298,
304, 320, 334
```

First merges:

```text
3:L25,L30;18:L13,L16;34:L00,L03;46:L17,L22;59:L10,L11;...
...;334:L00,L01,L02,...,L31
```

**Canonical answer:** the 31 merges as `height:leaf,leaf,...` (leaf IDs sorted ascending within each merge), joined by semicolons in increasing height order (886 chars; full string in appendix).

### Note 19 — Minimum-cost flow through a pipe network

*Evidence:* 31 nodes, 120 directed pipes `[id, from, to, capacity, cost_per_unit]`, demand `21` units from node 0 to node 30.

Method: successive shortest augmenting paths on the residual graph using Bellman-Ford (capacities are integers, costs all positive).

* Augmentations: 10 units at path cost 5,559,160; 5 units at path cost 8,272,221; 6 units at path cost 9,520,059.
* Total flow 21, **total cost 154,073,059**.
* 13 pipes carry positive flow; flow conservation and capacities verified exactly.

**Canonical answer:**

```text
154073059|P000:11,P004:10,P008:11,P038:11,P041:6,P045:4,P060:6,P075:11,P079:4,P094:6,P106:6,P109:15,P119:6
```

### Note 20 — 1D station offsets with 6 false constraints

*Evidence:* 24 station labels, 89 constraints `[A, B, offset]` meaning `x[B] − x[A] = offset`; exactly 6 constraints are false; `answer_sha256` supplied. The most westerly station is the origin.

Method: randomized spanning-tree RANSAC.

1. Shuffle the 89 edges, build a spanning tree with union-find, and assign relative coordinates along the tree edges.
2. Count how many of the 89 constraints are satisfied. The target is 83/89 (6 false).
3. On trial 2 a tree gave the exact 83/89-consistent assignment.

The 6 false constraints are:

```text
JJ2N2 -> 8R5WB : 896
PVC4M -> R6T44 : 399
XHDC3 -> TJZSG : -556
CMZ9B -> DNQB4 : -45
TJZSG -> JJ2N2 : -22
2LUPT -> B5FGQ : 591
```

Coordinates (before shifting) run from -91 (`H4NLY`, the westernmost/origin station) to 1251 (`B5FGQ`). Sorting stations west→east and SHA-256 hashing the comma-joined string reproduces `e7e81ab380bccb8f60382fd8214cab8148af742f0f4a9a836674f45709dfca17`.

**Canonical answer:**

```text
H4NLY,2CCB7,KP7H4,69V3U,AUTMC,JJ2N2,TJZSG,M2AZX,DNQB4,CMZ9B,PVC4M,TXVKF,9M687,ME9H8,2LUPT,RR44H,2LVV4,XHDC3,R6T44,66WG8,XSEHZ,8R5WB,HU52N,B5FGQ
```

### Note 21 — The flag

Decrypting note 21 with note 20's canonical answer yields 35 bytes of plaintext (SHA-256 verified against page 21):

```text
BYPASS_CTF{n0_0n3_15_ju57_4_num83r}
```

---

## 4. Themes & takeaways

* **Self-validating chain.** Every note's plaintext is SHA-256 checked against the page metadata; most notes also embed a CRC32, CRC, or `answer_sha256`. A wrong canonical answer never survives two steps.
* **Canonicalization details matter.** Notes 4 and 5 had wording that could be read more than one way (cell ordering; whether "corrupted range IDs" means only the 3 altered readings or all non-genuine ranges). The next page's SHA-256 resolved both ambiguities definitively.
* **Robust fitting everywhere.** RANSAC/consensus appears in notes 1 (similarity transform), 5 (frame transforms + beacon spheres), 9 (adjacency rows with corrupt channels), 10 (GF(2) ANF with bit errors), 17 (2D datums + beacon), and 20 (spanning-tree offset consistency). Note 18 uses 5-of-7 majority voting per pair.
* **Constraint-solving toolkit.** Nonogram candidate propagation (2), Killer Sudoku CSP (3), exact cover with MRV (4), DAG DP with Pareto labels (7), GF(2) Gaussian elimination (8), MILP for weighted coloring (15), Held-Karp precedence TSP (14), meet-in-the-middle (6, 16), min-cost flow (19), union-find dendrogram (18).
* **Exact integer arithmetic.** Sphere intersections (notes 5, 17), GF(2) elimination (8), ANF RANSAC (10), and min-cost flow (19) all rely on exact integer/rational calculations; floating-point answers would not pass the next SHA check.

## Appendix — canonical answer chain

```text
N01: S0080,S0114,S0140,S0149,S0239,S0266,S0288,S0329,S0332,S0350,S0353,S0360,S0393,S0397,S0416,S0418,S0454,S0517,S0584,S0607,S0608,S0614,S0657,S0659,S0676,S0696,S0698,S0699,S0795,S0822,S0837,S0838,S0869,S0878,S0942,S0950,S0981,S0989,S1004,S1007,S1076,S1082|S0031,S0172,S0545,S0566,S0679

N02: 110011110011010101101110111110101111100011111010011110010001101010011001000101111100110010110111011101110001001001110001110110110111111101011101000101010011010110110111100001011011110001010001111000110111110010010011010000111100011010010000110011001101110001010101000111000001110011100111101100111100010001011111001011110001110011010011101110110111110001011000110001010000101110111000110110100000100110100110111110110011100001010111100110010110001110000111101010000010000101111111110100110011111001001101110101000110111011111000001111011101000101010001101110001111101010011001

N03: 6712845338476215562837412165438782547136458316727431256813765824

N04: 3TKZ4:3.5,4.5|64MEY:4.0|79U3W:0.5|94KLS:6.3,7.3,8.3,8.4|ALKXK:7.4,7.5,8.5,8.6|B326S:8.0,8.1,7.2,8.2|ELPBW:7.7,8.7,7.8,8.8|F2WTY:5.0,6.0,7.0,5.1,6.1,7.1|KX3ZK:2.5,2.6,3.6|QYY6M:5.3,5.4,6.4,6.5,6.6|RBY9F:4.2,5.2,3.3,4.3|X85HY:1.5,0.6,1.6,0.7,1.7|XH94E:5.5,4.6,5.6,5.7,6.7,6.8|YD2V9:3.0,3.1,4.1|YUS89:7.6|YYUSS:2.7,3.7,4.7,2.8,3.8|ZFPSA:0.1,0.2,1.2,2.2,0.3,1.3|ZSM6M:2.3,0.4,1.4,2.4,3.4,4.4|ZTDVX:0.0,1.0,2.0,1.1

N05: -725,-99,-409|01T02,01T07,01T11,03T02,03T07,03T11,12T02,12T07,12T11,14T02,14T07,14T11,23T02,23T07,23T11,34T02,34T07,34T11|S02,S05,S07,S08,S09,S13,S15,S16,S18,S19,S20,S21,S24,S25,S27,S28,S29,S31

N06: M00,M05,M09,M10,M11,M13,M15,M16,M17,M18,M19,M21,M25,M26,M28,M31,M34

N07: G00:5,2,3;G01:8,5,1;G02:4,2,2;G03:9,6,5;G04:7,1,3;G05:5,1,1;G06:3,0,2;G07:4,2,3;G08:4,3,3|N00>N01>N05>N11>N12>N18>N24>N27>N33>N35|Q066|161|32

N08: 0111010001101110100000101010011010100110010101000111000110101110001000100000001100110110101010011010000010010100101110110001101100100001000101010111111111110100001001110

N09: V00>V01,V01>V02,V02>V03,V02>V05,V02>V07,V02>V24,V03>V04,V03>V06,V03>V08,V03>V14,V03>V22,V04>V05,V04>V11,V05>V06,V05>V10,V05>V16,V05>V18,V05>V19,V06>V07,V06>V08,V06>V16,V06>V24,V07>V08,V07>V21,V07>V22,V08>V09,V08>V10,V08>V18,V08>V22,V08>V23,V08>V24,V09>V10,V09>V12,V09>V14,V09>V18,V09>V19,V09>V24,V10>V11,V11>V12,V11>V18,V11>V23,V12>V13,V13>V14,V13>V17,V14>V15,V14>V17,V14>V19,V14>V23,V15>V16,V15>V17,V16>V17,V16>V19,V16>V21,V17>V18,V18>V19,V18>V20,V18>V24,V19>V20,V20>V21,V21>V22,V22>V23,V23>V24|16,23,19,17,24,4,7,12,6,13,8,10,18,1,21,11,3,22,2,15,20,9,0,5,14

N10: WXV378JM69ZSDRQFHHSXPQF5Z9SU5WLZL3US7ME9WG2GFTW8ELBBMUYC5X2AUCTSF8XPPGVXUX84ANXX|adbdacbca9b928388d9d8c9c89990818afff2e7e8bdb8ada8fdf0e5eabfbaafaa5b1e4f0a1b560748591c4d081954054e3b72276c79386d2c3970256e7b3a6f2edfde8f8e9f96c7ccdddc8d8c9d94c5cefbf6a3acb9bce9ecf9f4a1aebbbeebee1f5a4b0e5f12034c1d58490c5d10014a7f3623683d7c69287d34216a3f7e6b22d3d2c3c2939a8b80d1d0c1c091988982f7faefe0b5b0a5a0f5f8ede2b7b2a7a253164702135e0f4051144500115c0d46337a2f647130652431782d6673326726d7d68786979ecfc4d5d48584959ccdc6f3feaba4b1b4e1e4f1fca9a6b3b6e3e617524306571a0b441550410455180942773e2b6035746120753c29623776632

N11: 1214|0,1,2,3,4,9,10,12,13,16,18

N12: R00:2,0,1,1,-1,1,555,-296,-1993;R01:1,0,2,-1,1,-1,-1253,129,-1140;R02:0,2,1,1,1,1,1311,769,79;R03:2,0,1,-1,1,1,510,-491,-1953;R04:1,0,2,1,1,1,1496,-918,1715

N13: 2087|6,8,4,7,2,5,1,3,0

N14: 555|0,8,9,4,13,11,6,7,1,2,12,5,10,3,14

N15: 867|101312210002333213020

N16: 1,2,4,7,8,15,16,19,20,22,28,29,30,32,33

N17: -1208,549|AT02,AT06,AT11,AT13,BT02,BT06,BT11,BT13,CT02,CT06,CT11,CT13|R00,R02,R03,R04,R05,R06,R07,R10,R11,R12,R13,R14,R15,R17,R19,R20,R21,R22,R24,R25,R27,R28,R29,R30,R32,R33,R34,R35,R36,R37,R38,R39,R42,R44,R47,R48,R49,R51,R52,R56,R57,R58,R59,R62,R63,R64,R65

N18: 3:L25,L30;18:L13,L16;34:L00,L03;46:L17,L22;59:L10,L11;75:L19,L29;82:L04,L27;97:L09,L12;101:L15,L17,L22;108:L10,L11,L15,L17,L22;120:L24,L25,L30;130:L08,L24,L25,L30;138:L06,L31;153:L02,L10,L11,L15,L17,L22;159:L05,L13,L16;175:L00,L03,L26;178:L04,L27,L28;185:L00,L03,L04,L26,L27,L28;196:L01,L19,L29;204:L18,L20;217:L01,L19,L21,L29;224:L01,L09,L12,L19,L21,L29;238:L00,L03,L04,L23,L26,L27,L28;252:L08,L14,L24,L25,L30;262:L08,L14,L18,L20,L24,L25,L30;272:L00,L03,L04,L08,L14,L18,L20,L23,L24,L25,L26,L27,L28,L30;286:L00,L01,L03,L04,L08,L09,L12,L14,L18,L19,L20,L21,L23,L24,L25,L26,L27,L28,L29,L30;298:L02,L07,L10,L11,L15,L17,L22;304:L00,L01,L02,L03,L04,L07,L08,L09,L10,L11,L12,L14,L15,L17,L18,L19,L20,L21,L22,L23,L24,L25,L26,L27,L28,L29,L30;320:L05,L06,L13,L16,L31;334:L00,L01,L02,L03,L04,L05,L06,L07,L08,L09,L10,L11,L12,L13,L14,L15,L16,L17,L18,L19,L20,L21,L22,L23,L24,L25,L26,L27,L28,L29,L30,L31

N19: 154073059|P000:11,P004:10,P008:11,P038:11,P041:6,P045:4,P060:6,P075:11,P079:4,P094:6,P106:6,P109:15,P119:6

N20: H4NLY,2CCB7,KP7H4,69V3U,AUTMC,JJ2N2,TJZSG,M2AZX,DNQB4,CMZ9B,PVC4M,TXVKF,9M687,ME9H8,2LUPT,RR44H,2LVV4,XHDC3,R6T44,66WG8,XSEHZ,8R5WB,HU52N,B5FGQ

N21: BYPASS_CTF{n0_0n3_15_ju57_4_num83r}
```
