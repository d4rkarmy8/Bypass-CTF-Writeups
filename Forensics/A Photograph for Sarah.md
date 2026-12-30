# A Photograph for Sarah

**Category:** Steganography / Forensics / Misc (multi-stage chain)
**File:** `A_Photograph_for_Sarah.bmp`
**Flag:** `BYPASS_CTF{4_m3m0ry_7h3_w0rld_c4nn07_3r453}`

> Among the belongings left behind in an abandoned house, Joel finds a contact sheet with paired photographs. Several of the exposures look distorted, while others have tiny differences that seem deliberate. Someone used the surviving image record to preserve a message that could not safely be written on paper.

## TL;DR

1. The BMP header says the file is 17,838 bytes, but the file is 715,774 bytes. Everything after the pixel data is a `PHOT4` block holding one big JSON document.
2. The visible image is a "contact sheet" of 8 pairs of 19x19 panels. In each pair the second panel has its pixels moved by an affine map mod 19 and its brightness changed by an affine map mod 251. Calibration points let you solve both maps exactly. Undoing them and diffing against the reference panel at the listed points gives ±1 values that encode a 40-byte hex token.
3. The JSON also holds a `notebook` of 21 sealed pages. Each page is decrypted with a key built from the previous answer. The token unlocks page 1, page 1's answer unlocks page 2, and so on.
4. Pages 1–20 are each a separate puzzle (lattice stego, plate solving, robust regression, jigsaw, GF(2) algebra, Reed-Solomon, ILP, QAP, phase unwrapping, consensus strings…). Page 21 is the flag in plain text.

## Stage 0 — The contact sheet

### Finding the hidden data

```
Width 312, Height 19, 24 bpp, image data 17784 bytes
BMP size field: 17838   actual file: 715774
```

At offset 17838: `50 48 4F 54 34 00 46 A6 0A 00 7B 22 ...` = `PHOT4`, a version byte, a length, then JSON that runs to the end of the file.

Top-level JSON keys: `layout`, `geometry`, `exposure`, `readout`, `panels`, `notebook`.

The instructions inside it:

- **layout:** 8 paired 19x19 grayscale panels left to right: reference, 1-column gap, transformed negative (8 × 39 = 312 columns). Top-left coordinates, R=G=B.
- **geometry:** each negative applies its own invertible affine coordinate transform mod 19. Calibration `[x, y, X, Y]` entries are pixels whose brightness is unchanged.
- **exposure:** `negative = (scale*modified + offset) mod 251`, with scale nonzero.
- **readout:** restore coordinates and brightness. At each listed `(x,y)`, adjusted minus reference is `+1` → bit 1, `-1` → bit 0. Bits are MSB-first, bytes are concatenated across panels, and the result is a lowercase hex token.

### Solving each panel

For each panel:

1. **Coordinate map:** `X = a·x + b·y + c`, `Y = d·x + e·y + f (mod 19)`. These are two 3-unknown linear systems over GF(19). The 8 calibration points over-determine them, and every point checked out.
2. **Brightness map:** at the calibration points `modified == reference`, so `neg = s·ref + o (mod 251)`. That is two unknowns over GF(251). Invert with `adj = (neg − o)·s⁻¹ mod 251`.
3. **Readout:** for each listed `(x,y)`, map to `(X,Y)`, read the negative pixel, restore the brightness, and diff against the reference.

Note: positive-height BMPs are stored bottom-up, so top-left row `y` is file row `h−1−y`.

| Panel | A | t | scale | offset |
|---|---|---|---|---|
| 0 | [[14,6],[1,15]] | (13,6) | 190 | 176 |
| 1 | [[1,5],[17,0]] | (2,14) | 128 | 238 |
| 2 | [[10,15],[3,4]] | (1,18) | 78 | 81 |
| 3 | [[6,8],[4,3]] | (12,1) | 160 | 139 |
| 4 | [[0,5],[13,6]] | (2,17) | 221 | 242 |
| 5 | [[10,9],[6,6]] | (11,4) | 128 | 153 |
| 6 | [[6,1],[0,9]] | (17,4) | 209 | 129 |
| 7 | [[3,2],[18,6]] | (17,17) | 131 | 99 |

All 320 diffs came out as exactly ±1, with no other values, which is strong evidence the decode is right.

**Native token:** `77a4226f5c81947caccc5addfaefaa10e1129e02ff8910ce05c4510aca1e4a3d6e8535bc6d528efc`

## The sealed notebook

```
salt = a687968aaf6b68333a1bae8adbc975c4
For record n (1-based):
  key       = SHA256(UTF8(previous_answer) || salt)
  keystream = HMAC-SHA256(key, uint16be(n) || uint32be(counter)), counter = 0,1,2,... concatenated
  plain     = zlib.inflate(base64decode(body) XOR keystream)
  check SHA256(plain) == page.sha256
First previous_answer = native token; later = the canonical answer of the previous note (no trailing newline).
Last plaintext is the literal flag.
```

Because each page carries its own SHA-256, a wrong answer fails right away (zlib header error or hash mismatch). That made it a reliable oracle for testing answer-format variants.

Each decrypted page (except 21) is JSON with `description` (rules plus the "Canonical answer" format) and `evidence` (embedded BMP/PPM/binary files as base64, or JSON data).

## The 20 puzzles

### Note 1 — Rotated calibration lattices (4 BMP plate pairs)
Four 128x128 reference/exposed BMP pairs and a card with three fiducial BGR colours marking logical (0,0), (1,0), (0,1). Each reference has several decoy triads. The genuine one is axis-aligned with equal perpendicular integer basis vectors, and the whole 16x16 logical grid is in bounds. Given an axis-aligned `e1`, `e2` can only be one of 2 points, which makes the search instant. Read cells x,y = 1..15 row-major. The bit is `LSB(exp[ch] XOR ref[ch])` with `ch = (x+2y+c) mod 3`, where `c ∈ {0,1,2}` per plate is chosen by which value gives a valid frame CRC. Each 26-byte frame is `[part, len=20, 20 chars, CRC32-BE]`. There were two valid frames for part 1, and the card's `combined_crc32` picked the right one.
Gotcha: the plate BMPs are top-down (negative height). Reading the height as unsigned meant looping over about 4 billion rows. Use a signed read.
**Answer:** `VUS2QRYUDWMHVRBY5YDZ43Q8H9ESJBL4KRUP9TS4SEBHADPVSUFXHBD63QGS`

### Note 2 — Telescope plate solving
1100-star catalogue, 98 detections, 5 unlabeled fiducials, and 60 candidate fiducial IDs. The transform is a similarity (rotation, scale 0.8–?, translation, optional y-reflection). Take the fiducial pair with the largest separation. For every ordered pair of candidate IDs, solve the complex similarity `obs = c·cat' + t`, check the scale bound, require the other 3 fiducials to land within tolerance 4.0 of distinct candidates, then count detections that match catalogue stars. Exactly one fit gives 42 matches (scale 1.73018, reflected).
**Answer:** 42 sorted star IDs `|` `S0050,S0155,S0616,S0621,S0720`

### Note 3 — Two instruments, hidden permutation, quantised gain
- B's feature permutation: majority vote over 16 calibration pairs (3 faulty) → `5,4,1,2,3,7,6,0`.
- Gain/bias: brute force gain ∈ {2..5} and bias ∈ [−65,65] so that exactly 5 of the `floor((g·m+b)/11)·11` calibration readings mismatch → `(3,−46)`.
- Coefficients: RANSAC (9-row exact solves) on A finds two integer models. The genuine one is the model that rejects exactly 25 A rows and exactly 37 B rows. It is the minority model in A, as the note warns.
**Answer:** `-22,11,-20,-4,27,9,25,0,-12|5,4,1,2,3,7,6,0|3,-46|<62 rejected IDs>`

### Note 4 — 7x7 mural jigsaw
49 PPM tiles (24x24), each rotated by k·90°, with no reflections. Read the 22 non-corner pixels on each edge clockwise. Two adjoining edges match if the L1 RGB distance (second edge reversed) is ≤ 228. Dark edges (all channels ≤ 6) must be exactly the exterior edges. Row-major backtracking with the anchor tile fixed at (0,0) gives a unique solution. With `k` clockwise turns, new edge `i` = old edge `(i−k) mod 4`.

### Note 5 — GF(2) affine encoder
20-bit input, 20-bit output. For each output bit, RANSAC solves `y_j = parity(mask_j & x) ⊕ c_j` over GF(2) (21 unknowns) from 95 noisy calibration traces. Each bit agreed with ≥ 93/95 traces. Invert the 20x20 system for each of the 47 capture values and print 5-digit hex.

### Note 6 — 3-D survey frames + beacon trilateration
For each frame pair, brute force all 48 signed permutations and scale ratios from {1,2,3}, and vote on the translation (10 of 13 ties agree). Chain the transforms from F0. 18 ties fail (T02, T07 and T11 in every pair). Map the stations to global coordinates. Linearised range differences plus RANSAC give two integer beacons: (−280,374,226) with 17 stations (true) and (−50,536,623) with 15 (false).
Gotcha: "corrupted range IDs" means every station that doesn't fit the true beacon (the 15 false-beacon stations plus the 3 altered ones = 18), not just the 3 altered ones. I confirmed this with the page-7 oracle.
**Answer:** `-280,374,226|<18 tie IDs>|S00,S01,S05,...,S34`

### Note 7 — Reed-Solomon rack over GF(257)
96 shards of 51 bytes each (10-byte group tag, 1-byte x, 20 × u16 BE residues). Degree 7, so 8 coefficients. For each group, try every pair of shards to exclude, Lagrange-interpolate from 8 survivors, and check the rest agree in all 20 columns. The coefficients form 8 rows × 20 bytes, constant term first, giving a frame `[idx, len, text, CRC32-BE, padding]`. Join the chunks by index; the bad shards are the excluded pairs.

### Note 8 — Discrete tomography
6x6 grid with values 0..3, trusted row and column sums, and 60 signed-mask projections, 7 of them faulty. Solved as a MILP with `scipy.optimize.milp`: integer cells plus a binary "faulty" flag per projection with big-M, minimising the flag count. Optimum = 7.
**Answer:** `333132220233230100202232113222031111|H04,H07,H20,H21,H28,H46,H56`

### Note 9 — Affine model with one interaction term
For each of the 15 feature pairs (i,j), add a column `x_i·x_j` and RANSAC with 8-row exact integer solves (all coefficients in [−15,15], interaction ≠ 0). Exactly one model rejects exactly 14 rows.

### Note 10 — Registry record linkage
For each right channel, vote on (left channel, sign, offset) across the calibration pairs (2 damaged). Then match each left record to the right record that agrees on ≥ 4 of 5 channels. Every record had a unique match.

### Note 11 — Quadratic assignment
11 instruments → 11 sites. Cost = placement cost (null = forbidden) + Σ interaction × Manhattan distance over unordered pairs. Exact DFS branch-and-bound (lower bound = each remaining instrument's cheapest placement), ordering instruments by total interaction. The optimum was unique.

### Note 12 — Point-cloud registration
For each scan, try all 48 signed axis permutations and vote on the translation `g − P(l)` over all global × local point pairs. The correct transform gets ≥ 21 votes. Output: source axes, signs, translation.

### Note 13 — Row-mask decode
Pixel = exported XOR (mask XOR 17). Reverse odd rows, flatten 12x12, index into a base-32 alphabet. Checked against `answer_sha256` by trying the few possible variants.

### Note 14 — Nibble film (PPM)
Red channel ≈ one of 16 prototype values (calibration triples ±1). Undo each row's left shift (rotate right), snap each pixel to the nearest prototype nibble, pack high nibble first, and truncate to 491 bytes. The SHA-256 matched. The answer is the 48 ASCII bytes at offset 256: `437QTQ5SRDMFG7JZWIQ4KIUVFZDLPBL7IXH7FUWCMKO2FY2R`.

### Note 15 — Shifted scanlines
For each triplet, find the cyclic left shift `s` of the reference with ≤ 15 mismatches against scan 2 (scan 3 is a mirrored decoy). The symbol is `alphabet[s−1]`.

### Note 16 — Fiducial parity
32x32 RGB raster. At each ordered fiducial `[x,y]`, the bit is `(R⊕G⊕B) & 1`, MSB-first. Checked against `answer_sha256`.

### Note 17 — Ultrametric tree
7 replicates per leaf pair, 2 of them altered → the mode (5 copies) is the true height. Single-linkage merging in increasing height order gives a binary tree with 31 distinct merge heights. Output each `height:sorted leaves` in increasing height order.

### Note 18 — Polyomino exact cover
9x9 board with 7 holes and 21 pieces (rotations and reflections allowed), each with an anchor cell the piece must cover. Precompute placements that respect the anchors, then backtrack starting from the most-constrained piece. The solution was unique.

### Note 19 — Modular phase mesh
55 nodes, complete graph, differences mod 257, hundreds of altered edges. Initial estimate: for each node v, take the mode over u of `anchor + d(A,u) + d(u,v)`. Then repeatedly re-vote `phase[v] = mode_u(phase[u] + d(u,v))` until it converges. Altered edges = those inconsistent with the final phases.

### Note 20 — Damaged inscriptions
Each original has length 23 and 9 copies, each with one substitution plus one insertion or deletion (so lengths are 22 or 24). From one copy, generate every single-indel-then-single-substitution string of length 23, filter by CRC32, and require all 9 copies to be within edit distance 2. Each record gives a unique original. Concatenate them by index.

### Note 21 — The flag
Unsealing page 21 with note 20's answer gives 43 raw bytes:

```
BYPASS_CTF{4_m3m0ry_7h3_w0rld_c4nn07_3r453}
```

## Lessons / gotchas

- **Check the BMP size field against the real file size.** Here the size field was the entry point to everything else.
- **Read BMP height as signed.** The embedded plates were top-down, and an unsigned read silently turns into a loop over about 4 billion rows.
- **Use the per-page SHA-256 as an oracle.** Where the answer wording was ambiguous (note 6's "corrupted" ranges), testing a few variants against the next page settled it at once.
- **Never assume the majority is genuine** (note 3). The genuine model was the minority in A and only showed up through B.
- **Use the geometry to shrink the search.** Axis-aligned perpendicular equal-length basis vectors leave only 2 candidates for `e2` (note 1). Fiducial distance ratios plus the scale bounds cut the plate-solve search to a few fits (note 2).

## Files

`scripts/` contains the full solver chain:

- `stage0_panels.py <bmp>` — contact-sheet decode → native token
- `lib.py` — PHOT4 parser, notebook unseal (HMAC keystream + zlib + SHA check), BMP reader. **Edit `BMP =` to point at your copy of the challenge file.**
- `drive.py` — `show N` / `set N answer` / `list`, stores answers in `answers.json`
- `step.sh N` — runs `nNsolve.py`, stores the answer, shows note N+1
- `n1solve.py` … `n20solve.py` — one solver per note
- `answers.json` — all 21 chained answers (key 0 = native token)

Dependencies: Python 3, numpy, scipy (note 8 MILP).
