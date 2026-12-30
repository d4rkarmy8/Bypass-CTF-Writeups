# Jackson's Lost Patrol

**Flag:** `BYPASS_CTF{7h3_5n0w_k3p7_0ur_53cr37}`

**Category:** Steganography / Misc / Algorithms (multi-stage puzzle chain)
**Artifact:** `challenge.png` — 186×31 RGB, 301,455 bytes — SHA-256 `d32ca4e2e1639de3f8c5b362d32cbad76614b8514a33653cb8fd83d906b5aa1e`
**Prompt:** "A Jackson patrol disappeared while searching the abandoned highway, and the settlement has received no word since. Ellie recovered a folded survey map and a collection of uncertain sightings from their last shelter. The landmarks are familiar, but the observations do not align with the map as expected. Somewhere in those scattered records lies the route they actually followed."

---

## 1. Overview

The flag sits at the end of a three-layer chain:

1. **Survey layer:** a tiny noise-looking PNG whose `tEXt` chunk holds a JSON puzzle (six affine-scrambled terrain panels and 54 noisy 5×5 sightings). Solving it gives a token that decrypts a hidden `caPT` chunk into a second PNG.
2. **Atlas layer:** the second PNG ("BROKEN TRAIL — Regional Survey Atlas") is a 96×96 letter atlas plus six plates. Locating the plates (with a range table to break decoy matches) and reading the numbered waypoints yields a base32 "dispatch" string.
3. **Bulletin layer:** 17 `aSTr` chunks form a chained stream cipher. Each decrypts (keyed by the previous answers) to an HTML "survey bulletin" with two algorithmic puzzles. Their canonical answers key the next bulletin. Record 17 is the flag.

Every stage is self-verifying: either the bulletin carries an `answer_sha256`, or the next record only inflates (zlib) if the answers are exactly right.

---

## 2. Layer 1 — the survey PNG

`challenge.png` looks like pure colour noise, but the ancillary chunks give it away:

```
tEXt  "Survey"  -> JSON puzzle spec
caPT            -> 292,993-byte encrypted archive
```

Key fields of the JSON:

| Field | Value |
|---|---|
| `modulus` | 31 |
| `panel_layout` | six 31×31 panels left-to-right, one pixel per cell |
| `palette` | 7 terrain colours (indices 0–6) |
| `anchor_colors` | 5 special colours replacing terrain cells |
| `calibration` | each panel maps logical (x,y) → physical (X,Y) by its own invertible affine map mod 31 |
| `sightings` | 9 per panel; each a 5×5 logical square, arbitrarily rotated/reflected, ≤2 cells misclassified |
| `token` | SHA-256 of compact JSON `[[panel,x,y],...]` of sighting centres, lowercase hex |
| `archive` | `key=SHA256(token)`, stream = `HMAC-SHA256(key, nonce‖u32be counter)`, XOR then zlib |

### 2.1 Recovering each panel's affine map

The anchors are listed at logical points `(0,0), (1,0), (0,1), (7,13), (19,2)`, in anchor-colour order. That makes the map trivial:

- physical position of anchor 0 = translation **b**
- anchor 1 − b = first column of **A**
- anchor 2 − b = second column of **A**
- anchors 3 and 4 are used as a check: `A·(7,13)+b` and `A·(19,2)+b` (mod 31) must land on them. They do for all six panels.

With A and b known, each panel is resampled into its logical 31×31 terrain grid `L[y][x] = pixel(A·(x,y)+b)`.

### 2.2 Placing the sightings

For each sighting, try all 31×31 centres and all 8 dihedral transforms, and count mismatches against the logical grid (skipping windows that touch an anchor). Every one of the 54 sightings has **exactly one** placement with ≤2 mismatches, never wrapping around the torus.

Token input (panel order, then sighting order):

```
[[0,8,24],[0,13,11],[0,19,9],[0,9,6],[0,17,28],[0,24,9],[0,13,2],[0,13,24],[0,2,20],[1,6,2],...,[5,10,11]]
token = 84c2d823c04c88f5cbf98cb6421a44bf1d0746111117c3571cb3968be404380b
```

Decrypting `caPT` with `SHA256(token)` as the HMAC key and inflating gives 310,595 bytes. The SHA-256 is `874d903b…d97990`, matching the spec. Output: `Jackson's Lost Patrol.png`, saved here as `stage2_broken_trail.png`.

Script: `solver/solve.py`.

---

## 3. Layer 2 — "BROKEN TRAIL" atlas

The 1910×1280 image shows:

- a **96×96 atlas** of letters on 7 terrain colours (cell 10 px, origin (35,90))
- six **plates A–F** (11×11 cells of 25 px, same palette), with white numbered waypoint labels
- a table **"SURVEY R2 – 1 BAD"** of 15 squared distances between plates
- the text **"DISPATCH B32 / A-F"**

Its `tEXt field-record` gives the exact geometry:

```json
{"atlas":[35,90,10,96],
 "plates":[[1020,112,25,11],[1308,112,25,11],[1596,112,25,11],[1020,438,25,11],[1308,438,25,11],[1596,438,25,11]],
 "range2":[[0,4,921],[3,4,784],...,[0,1,196]], "faults":1, "dispatch":"B32"}
```

A second `tEXt archive-record` describes the next layer (see §4).

### 3.1 Colour grids and plate matching

Each cell's colour is the most common palette pixel inside it (glyph and label pixels are ignored). Each 11×11 plate is matched against every 11×11 window of the atlas in all 8 orientations. Every plate has **three** equally good matches (3 mismatches each, caused by the labels), all on a 14-cell grid (offsets 2, 16, 30, 44, 58, 72). Two of the three are decoys.

### 3.2 Breaking decoys with the range table

All the true squared distances are multiples of 196 = 14², except `[0,4,921]`, which is the bad reading. Trying all 3⁶ combinations and keeping those where at most one range is wrong leaves a **single** layout:

| Plate | Atlas (row, col) | Orientation |
|---|---|---|
| A | (2, 30) | rot180 |
| B | (2, 16) | rot180 |
| C | (72, 2) | flip |
| D | (30, 2) | rot270 |
| E | (30, 30) | rot90 + flip |
| F | (16, 72) | rot90 + flip |

### 3.3 OCR

- **Atlas letters:** every 10×10 cell's dark-pixel bitmap is one of exactly **32** distinct glyphs, which is the base32 alphabet A–Z, 2–7. I labelled each glyph cluster once by eye.
- **Waypoint labels:** a white box inside a plate cell, holding two 5×7 digits. There are 10 digit glyphs, labelled once.

There are 92 labels in all: plates A and B have 01–16, plates C–F have 01–15.

### 3.4 Reading the route

Each label's plate cell is mapped through the plate's orientation onto the atlas, and the letter there is read, in label order, plate A to F:

```
IREVGUCBKRBUQLKC IFBDENBSGYYUMRRU GUYEINKGGAYDQMK CGRDEIOKFIQ4DIR KFGU2DSQKCGRDDA RKEIMZDGQKEGJDA
```

Base32-decoding those 92 characters gives:

```
DISPATCH-BAB24261FF450D5F0081B4FD9ED84EE549AB4F0EDC23AD2F
```

Scripts: `solver/a.py`–`solver/e.py`.

---

## 4. Layer 3 — the 17 bulletins

`archive-record`:

```json
{"edition":"4","count":17,
 "transport":"PNG ancillary aSTr payload: sequence:u32be | ciphertext; inflated UTF-8 HTML. Observations in application/json blocks.",
 "stream":"XOR SHAKE256(domain ASCII || sequence u32be || previous UTF-8); inflate zlib",
 "domain":"BT","sequence":"1-based","initial":"recovered dispatch",
 "previous":"canonical record answers in printed order, joined by LF, no trailing LF",
 "terminal":"UTF-8 flag"}
```

So `key_n = SHAKE256(b"BT" ‖ u32be(n) ‖ prev)`, where `prev` is the dispatch string for n=1, and for n>1 the LF-joined answers of every puzzle in bulletin n−1. A wrong answer makes zlib fail at once, so every stage acts as its own oracle. Decrypt helper: `solver/f.py`. Bulletin parser: `solver/bt.py`.

### 4.1 Puzzle catalogue and methods

| # | Puzzle | Method | Answer (abridged) |
|---|---|---|---|
| 1a | Polyform Foundry: 9×9 board with holes, 21 pieces, anchors | Algorithm X exact cover over all orientations; coordinates as (x,y) | `32HBS:2.5,3.5,…\|XEE2B:1.6` |
| 1b | Signed Road Register: offset constraints, 6 false | random spanning trees until exactly 6 violations; pos(b)−pos(a)=d | `2GKLZ,YJ772,…,YLZ2H` ✔sha |
| 2a | Ivory Mosaic: 24×24 nonogram, erased runs, quadrant and diagonal counts | CP-SAT start/length model; uniqueness checked | 576 bits |
| 2b | Threefold Budget: 3-D knapsack, 24 items | meet-in-the-middle; lexicographic tie-break | `1419\|B00,B01,B02,B03,B12,B13,B18,B20,B21,B23` |
| 3a | Mutual Preference: 9×9 stable matching, minimum cost | brute force over 9! permutations, stability filter | `1835\|8,3,5,7,1,0,2,4,6` |
| 3b | Hidden Dendrite: ultrametric, 7 replicates per pair, 2 altered | per-pair mode, then bottom-up merging at the unique smallest common height | `7:L13,L19;13:L23,L29;…` |
| 4a | Causal Order: precedence + group slot sums + weighted moments + CRC32 | CP-SAT enumeration (4 solutions), filtered by CRC32 | 24 event IDs |
| 4b | Anonymous Landmarks: signed permutation, scale 2–5, translation, 13 decoys | translation voting per transform | 22 labels ✔sha |
| 5a | Fracture Plane: minimum-weight triangulation of a 56-gon | O(n³) DP, then greedy lexicographic forcing of diagonals | `40954\|0-2,0-36,…` |
| 5b | Sable Grammar: 3-word glossed language, 32 queries | qu-=subject, za-=object; tense suffix -ak/-um/-es sets word order (OVS/SOV/VSO); noun bodies are shared across roles | 32 glosses |
| 6a | Twofold Inventory: exact mass/flux sums + class counts | CP-SAT with int64 coefficients; unique | 17 IDs |
| 6b | Balanced Severance: 11/11 graph bisection with quotas | brute force over C(21,10) | `1580\|0,2,5,7,8,12,14,16,17,18,19` |
| 7a | Violet Transit: time-windowed route, checkpoints, voucher, colours | DFS with toll lower bound (reverse Dijkstra) | `N00>N04>…>N48\|E079\|176\|49` |
| 7b | Walking Survey: dihedral direction symbols, 7 false readings | try every start and symbol mapping | `15,8\|12,14` ✔sha |
| 8a | Single-Pass Itinerary: 15-node precedence TSP | Held-Karp, then greedy lexicographic reconstruction | `596\|0,1,10,9,2,11,5,7,6,3,4,8,12,13,14` |
| 8b | Cold Constellation: similarity fit with reflection, decoy plate | fiducial pair hypotheses, LS refit, KD-tree match | 42 stars \| 5 fiducials |
| 9a | Drifted Public Clocks: integer quadratics, false ties | exact-rational 3-point fits, max inliers, solve the quadratic | `54021,16286,…` ✔sha |
| 9b | Reservoir Relay: min-cost flow | OR-tools SimpleMinCostFlow | `124685516\|P003:9,…` |
| 10a | Perspective Survey: rational homography | the photograph equals control point (7,5) | `7,5` ✔sha |
| 10b | Fragmented Seating: 10 slots | CP-SAT (gap = min distance, parity, before) | 10 IDs |
| 11a | Relative Datum: 5 frames, signed permutation + scale + offset, beacon | per-pair voting, chain to F0, check cycle consistency; 4-sphere linear solve | see note below |
| 11b | Anonymous Scans: 5 point clouds | 48 signed permutations × translation voting (21 inliers each) | `R00:1,2,0,-1,1,-1,…` |
| 12a | Copper Ledger: dedupe, clock offsets, order-preserving matching, FX rounding | exact reconciliation, 11 mismatched accounts | `AC011:41176,…,AC107:-66416` |
| 12b | Coupled Placement: QAP with forbidden sites | CP-SAT with element-indexed distances; uniqueness proved | `5,6,3,1,0,8,4,7,2,10,9\|8273` |
| 13a | Sequence Alignment | cost-to-go DP, greedy D<I<M | `168\|DMMMDMD…` |
| 13b | Sealed Cargo: bin packing with conflicts | canonical set-partition search over all 5-bin optima | `5\|0,1,2;3,5,6;4,7,12;8,9,11,14;10,13` |
| 14a | Twelve Notices: affine clocks mod 10007 | per-clock (scale, offset) voting, invert, majority vote per event | 22 events ✔sha |
| 14b | Red Dispatch: 7 crews × 2 tasks, shared rig | precomputed (crew, ordered pair) options + CP-SAT; lexicographic per crew | `C00:J03>J02\|…\|10886` |
| 15a | Line of Sight: 3-D ray concurrence, decoy | exact pairwise intersections, vote | `-388,-184,19\|R18,…,R41` ✔sha |
| 15b | Blackout Timetable: infer gate (p,a,s) from noisy tests, then route | brute-force schedules (each unique), reuse transit solver | `G00:9,1,5;…\|N00>…>N35\|Q088\|156\|34` |
| 16a | Alias Notebooks: Hamming distance exactly 11 | each alias has a unique candidate | 22 labels |
| 16b | Anisotropic Survey: axis swap, independent scales | voting over swap/sx/sy | 23 labels ✔sha (swap, sx=5, sy=6) |

✔sha = confirmed against the bulletin's `answer_sha256`. All other answers were confirmed when the next record inflated.

### 4.2 Gotchas

- **11a damaged range records.** The beacon has 17 true readings, 15 that point at a coherent decoy beacon, and 3 altered ones. The canonical answer lists **all 18 readings that do not fit the true beacon** (decoy + altered), not just the 3 altered ones. My first attempt with only the 3 failed to inflate. It mirrors the 18 damaged ties (3 per frame pair × 6 pairs). True beacon: `158,-380,-506`.
- **1a coordinate order.** The foundry is unique under both (x,y) and (y,x) readings, because the two are transposes. Only (x,y) unlocks bulletin 2.
- **Lexicographic tie-breaks** (triangulation, itinerary, alignment, dispatch) were all handled the same way: compute the optimum, then fix choices greedily in order while re-checking that the optimum is still reachable.

### 4.3 Final record

Record 17 (48 bytes) decrypts with the LF-joined bulletin-16 answers to:

```
BYPASS_CTF{7h3_5n0w_k3p7_0ur_53cr37}
```

---

## 5. Reproducing

```powershell
pip install pillow numpy scipy ortools z3-solver
cd solver
python solve.py ..\challenge.png l2.png      # layer 1 -> stage-2 PNG
python b.py; python d.py; python e.py         # layer 2 -> dispatch
python f.py 1                                  # bulletin 1
python s1.py                                   # writes a1.txt ... then: python f.py 2 a1.txt
# repeat s<n>.py / f.py <n+1> a<n>.txt up to bulletin 17
```

`s7.py`, `s8.py` and `s10.py` print their answers but don't write `a<n>.txt`, so copy those from `answers_<n>.txt`. `solver/answers_<n>.txt` holds the exact `prev` string that unlocks bulletin n+1, and `solver/final_record.txt` holds the decrypted flag.

## 6. Files

| File | Purpose |
|---|---|
| `challenge.png` | original artifact |
| `stage2_broken_trail.png` | decrypted `caPT` payload (atlas + aSTr chain) |
| `solver/solve.py` | layer 1: affine panels, sightings, token, archive decrypt |
| `solver/a.py`–`e.py` | layer 2: colour grids, plate matching, glyph/digit OCR, route read |
| `solver/f.py`, `bt.py`, `show.py` | bulletin decrypt, parser, viewer |
| `solver/s1.py`–`s16.py` | per-bulletin solvers |
| `solver/knap.py`, `nono.py`, `poly.py`, `road.py`, `gram.py`, `transit.py` | reusable solver modules |
