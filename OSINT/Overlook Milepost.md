# Overlook Milepost

**CTF:** Bypass CTF
**Challenge:** Overlook Milepost
**Category:** Forensics / Stego → Multi-stage Crypto + Algorithms
**Flag:** `BYPASS_CTF{7h3_r04d_83nd5_70w4rd_h0m3}`

---

## TL;DR

A deceptively "noisy" PNG (`Overlook_Milepost.png`, 148×37) is a container, not an image. Its pixels are four 37×37 **survey charts**, and a giant `tEXt` chunk holds a JSON puzzle. Solving it runs in two stages:

1. **Charts → native token.** Recover a hidden affine map (mod 37) per chart, trilaterate 28 noisy range readings to target cells, read each cell's terrain, and `SHA256` the result → a 64-hex *native token*.
2. **Sealed notebook (20 chained notes).** The token keys a custom symmetric cipher. Each note is its own self-contained algorithm problem; its *canonical answer* keys the next note. Note 20's plaintext **is the flag**.

The chain is self-verifying: a wrong answer makes the next note fail to zlib-inflate, and several notes also ship an `answer_sha256`.

---

## 1. Recon — the PNG is a container

The file looks like RGB static, but the numbers don't add up:

- Dimensions: `148 × 37`, 8-bit RGB → only ~16 KB of real pixel data.
- File size: **171,506 bytes**.

Dumping the chunk structure:

```
IHDR  len 13
tEXt  len 168789      <-- keyword "Survey", a 168 KB JSON puzzle
IDAT  len 2648
IEND
```

The whole challenge lives in the `tEXt` chunk under keyword **`Survey`**. The actual image is four **37×37** charts placed side by side (148 = 37 × 4). Only **11 unique colors** appear across the image: **5 terrain colors** (`legend`) + **6 landmark colors** (`landmark_palette`).

JSON top-level keys: `chart_width, layout, reference, legend, landmark_palette, readings, token, charts, notebook`.

---

## 2. Stage 1 — the Survey charts

### 2.1 Rules (from the JSON)

> Each chart transforms logical `x,y` to physical `X,Y` by an independently unknown **invertible affine map modulo 37**. Landmark colors correspond to listed logical coordinates. Landmarks replace ordinary terrain.
>
> Each observation gives six **squared** Euclidean distances from an unknown integer cell to the landmarks in order; **exactly one reading is incorrect**. Coordinates range 0..36. A target is never a landmark. Determine target and its terrain index in legend.
>
> `token` = SHA256 of compact ASCII JSON array `[chart,x,y,terrain index]` in chart & observation order, lowercase hex.

### 2.2 Recovering each affine map

Each chart has 6 landmarks. Their **logical** coordinates are given; their **physical** location is simply where that landmark's palette color appears in the 37×37 chart (each appears exactly once). That yields 6 `(logical → physical)` correspondences, enough to solve the affine system mod 37:

```
X = a·x + b·y + c   (mod 37)
Y = d·x + e·y + f   (mod 37)
```

Solving over GF(37) (prime → Gaussian elimination with modular inverses) and verifying against all 6 points gives exact, consistent maps:

| chart | X = (a,b,c) | Y = (d,e,f) |
|------:|-------------|-------------|
| 0 | (7, 10, 31) | (10, 36, 3) |
| 1 | (27, 7, 32) | (22, 19, 22) |
| 2 | (1, 0, 25)  | (25, 9, 13) |
| 3 | (24, 4, 5)  | (11, 32, 36) |

### 2.3 Trilateration (1 bad reading each)

For every observation, brute-force all 37×37 logical cells (skipping landmarks). For a candidate `(x,y)` count how many of the six squared distances `(x−lxᵢ)²+(y−lyᵢ)²` match. With exactly one wrong reading the true cell matches **5 of 6** — and that cell is unique for all 28 observations.

Map the target through the chart's affine map, read the physical pixel color, match it to one of the 5 `legend` colors → terrain index 0..4.

Resulting `[chart, x, y, terrain]` array (28 entries):

```
[[0,12,27,3],[0,17,7,0],[0,15,23,1],[0,14,13,1],[0,0,6,2],[0,31,25,2],[0,18,28,3],
 [1,11,22,0],[1,8,23,0],[1,0,6,2],[1,12,31,4],[1,21,23,2],[1,36,11,0],[1,13,11,0],
 [2,21,12,2],[2,23,2,0],[2,27,32,2],[2,11,21,0],[2,29,32,1],[2,18,31,3],[2,30,9,2],
 [3,22,26,3],[3,28,28,1],[3,12,15,4],[3,31,13,3],[3,15,29,4],[3,30,14,3],[3,3,25,4]]
```

**Native token (SHA256, compact JSON, no spaces):**

```
011ad8c366afd515512cab0d31934918d279db7b5ce3141e04681df91cb25850
```

---

## 3. Stage 2 — the sealed notebook

### 3.1 The cipher

`notebook` holds a `salt` and 20 `pages`, each a base64 `body`. The decryption rule:

```
salt  = bytes.fromhex("dff4763ad98603df987fbee14b366fea")   # 16 bytes

For record n (1-based):
  key        = SHA256( UTF-8(previous_answer) || salt )
  keystream  = HMAC-SHA256(key, uint16be(n) || uint32be(counter))  for counter = 0,1,2,…
  plaintext  = zlib_inflate( base64_decode(body) XOR keystream )
```

- First `previous_answer` = the **native token** above.
- Thereafter `previous_answer` = the **exact canonical answer string** of the preceding note (no trailing newline).
- The **last** plaintext is the literal flag.

This gives a built-in oracle: a correct answer makes the next note inflate cleanly; a wrong one throws a zlib header error. Several notes additionally embed an `answer_sha256`.

### 3.2 The 20 notes

Each note is a standalone algorithm problem. Solutions below; see the appendix for code.

| # | Puzzle | Technique | Canonical answer (head) |
|---|--------|-----------|-------------------------|
| 1 | 7×7 edge-matching jigsaw, 49 rotatable PPM tiles, dark exterior edges, trusted anchor fixes rotation | backtracking w/ border-dark + edge-distance ≤ threshold | `U2YHRCFB:0,RCY8DCBY:0,…` |
| 2 | Discrete constant-acceleration target vs false track + clutter | brute vx,vy∈[-20,20], ax,ay∈[-3,3]; needs detection at every tick | `1061,855,4,-18,1,3|…` |
| 3 | 3-D point cloud registration (axis perm + sign + int translation, 21 inliers) | 48 (perm,sign) combos × translation voting | `R00:2,0,1,1,-1,1,1495,-1864,-449;…` |
| 4 | 2-D landmark match: signed axis perm + int scale 2–5 + translation (22 of 35) | 32 combos × translation voting; `answer_sha256` ✓ | sorted matched base labels |
| 5 | Clock calibration: local = (scale·g+off) mod 10007, scale 2–7, 10 false | per-clock scale brute + offset majority; event consensus in [1000,4000] | `UNNYAGG,C4EXGET,…` |
| 6 | Resource-constrained time-dependent routing on a DAG | label-setting DP over (energy,risk,color,checkpoint,voucher,colors) | `N00>…>N48|E106|144|40` |
| 7 | Gate schedule inference `(t−a) mod p < s` + same routing | fit each gate to exact fault count, then DAG DP | `G00:6,0,5;…|N00>…>N35|Q119|112|40` |
| 8 | 5-channel registry match: perm+sign+offset, 1 corrupted channel each, 2 bad calib | per-axis offset voting over calibration; 4-of-5 agreement | `2YER9S7:6SGPRZ2,…` |
| 9 | Quadratic Assignment (11 instruments → 11 sites) | branch & bound w/ per-node lower bound | `5,0,3,4,1,7,2,8,6,10,9|7033` |
| 10 | Bin packing + conflict graph, min containers then lex-min | feasibility search for min k, RGS partition enumeration | `7|0;1,7,8;2,12;3,5;4,10;6,9,14;11,13` |
| 11 | Balanced min-cut bipartition (22 vtx, 11 left, quotas) | numpy brute over C(21,10) masks | `1632|0,3,6,7,11,13,14,15,18,20,21` |
| 12 | Optimal convex-polygon triangulation (56-gon) | interval DP, lex-min diagonal set tie-break | `41653|0-5,0-54,1-3,…` |
| 13 | Custom-cost sequence alignment (M/D/I) | suffix DP + greedy lex-min op string (D<I<M) | `162|MIMMMDMM…` |
| 14 | 3-D 0/1 knapsack (24 items, 3 budgets) | suffix 3-D DP + greedy lex-min ID set | `1268|B00,B03,B05,B07,B08,B10,B19,B21,B23` |
| 15 | Exact-cover polyomino tiling (9×9, 7 holes, 22 anchored pieces) | Algorithm X / DLX | `4KWPW:…|4PRN5:…|…` (see §3.3) |
| 16 | Robust affine (13/19) + beacon trilateration + false-beacon/altered split | RANSAC triples + circle-pair voting; `answer_sha256` ✓ | `833,387|<false calib>|<non-true ranges>` |
| 17 | 3-D ray intersection (18 genuine forward, 14 decoy) | pairwise line intersection voting; `answer_sha256` ✓ | `310,363,37|R18,…,R41` |
| 18 | Grid walk, 4 direction symbols rotated/reflected, 7 false readings | brute start × 24 symbol→dir maps, require exactly 7 mismatches | `12,6|17,0` |
| 19 | Alias → base location at Hamming distance 11 (11 of 30 false) | per-alias nearest at distance 11 | `55VFUX,SAQAE2,VZE29G,…` |
| 20 | — | decrypt with note 19's answer | **the flag** |

### 3.3 Encoding gotchas worth noting

- **Note 1 (jigsaw):** edges are the 22 non-corner pixels read *clockwise*; adjacency distance = Σ|ΔRGB| after **reversing the second edge**; a dark edge (all channels ≤ 6) must face outward; the anchor tile's only rotation with top+left dark pins the global orientation. `k` in the answer = clockwise quarter-turns applied.
- **Note 10 (bin packing):** "lexicographically smallest complete vector" compares the **list of containers** (each sorted), not the flattened integer stream — so item `0` ends up alone rather than merged.
- **Note 15 (tiling):** the output encoding is subtle — piece IDs sorted ascending, each piece's cells sorted by **second-then-first** coordinate, printed as `first.second`. (Found by testing encodings against the next note's zlib oracle.)
- **Note 18 (grid):** output is `col,row` (x,y), not row,col.

### 3.4 The flag

Decrypting note 20 with note 19's canonical answer yields:

```
BYPASS_CTF{7h3_r04d_83nd5_70w4rd_h0m3}
```

Fitting, given the whole thing is a survey/trail-map story: *the road bends toward home.*

---

## 4. Takeaways

- **Check PNG chunk sizes.** A tiny image with a 168 KB file size screams "ancillary chunk payload." The `tEXt` keyword (`Survey`) was the whole game.
- **The decryption chain is its own test harness.** You never have to guess whether a sub-answer is right — zlib inflation (and the sprinkled `answer_sha256` fields) tell you immediately, so you can iterate on ambiguous output encodings fast.
- **Everything is exact integer math.** Affine maps are over GF(37) or ℤ, distances are exact squared integers, trilateration/registration have unique integer solutions — so brute force + exact equality (not floating-point tolerances) is the right hammer throughout.

---

## Appendix A — decryption harness

```python
import json, hashlib, hmac, base64, zlib, struct

obj  = json.loads(open('text_chunk.bin','rb').read())   # the PNG tEXt payload
NB   = obj['notebook']
SALT = bytes.fromhex(NB['salt'])
PAGES= {p['number']: p for p in NB['pages']}

def keystream(key, n, length):
    out, c = b'', 0
    while len(out) < length:
        out += hmac.new(key, struct.pack('>H', n) + struct.pack('>I', c),
                        hashlib.sha256).digest()
        c += 1
    return out[:length]

def decrypt_page(n, previous_answer):
    body = base64.b64decode(PAGES[n]['body'])
    key  = hashlib.sha256(previous_answer.encode() + SALT).digest()
    return zlib.decompress(bytes(a ^ b for a, b in zip(body, keystream(key, n, len(body)))))
```

## Appendix B — Stage 1 solver (charts → native token)

```python
import json, numpy as np, hashlib
from PIL import Image

obj = json.loads(open('text_chunk.bin','rb').read())
a   = np.array(Image.open('Overlook_Milepost.png').convert('RGB'))   # 37 x 148
palette = [tuple(c) for c in obj['landmark_palette']]
legend  = [tuple(c) for c in obj['legend']]
P = 37
inv = lambda x: pow(x % P, P-2, P)

def solve_affine(corr, which):   # corr: (x,y,X,Y); which=0->X, 1->Y
    rows = [[x % P, y % P, 1, (X if which==0 else Y) % P] for (x,y,X,Y) in corr]
    M = [r[:] for r in rows]; piv=[]; r=0
    for col in range(3):
        p = next((rr for rr in range(r,len(M)) if M[rr][col] % P), None)
        if p is None: continue
        M[r], M[p] = M[p], M[r]
        iv = inv(M[r][col]); M[r] = [(v*iv) % P for v in M[r]]
        for rr in range(len(M)):
            if rr != r and M[rr][col] % P:
                f = M[rr][col]; M[rr] = [(M[rr][k]-f*M[r][k]) % P for k in range(4)]
        piv.append(col); r += 1
    sol=[0,0,0]
    for i,col in enumerate(piv): sol[col]=M[i][3] % P
    return sol

results=[]
for ci, ch in enumerate(obj['charts']):
    sub = a[:, ci*37:(ci+1)*37, :]
    corr=[]
    for li,col in enumerate(palette):
        ys,xs = np.where(np.all(sub==np.array(col),axis=2))
        x,y   = ch['landmark_coordinates'][li]
        corr.append((x,y,int(xs[0]),int(ys[0])))
    aX = solve_affine(corr,0); aY = solve_affine(corr,1)
    lms = ch['landmark_coordinates']; lmset=set(map(tuple,lms))
    for obs in ch['range_observations']:
        best=[]
        for x in range(37):
            for y in range(37):
                if (x,y) in lmset: continue
                m=sum(1 for i,(lx,ly) in enumerate(lms) if (x-lx)**2+(y-ly)**2==obs[i])
                if m>=5: best.append((x,y))
        x,y = best[0]
        X=(aX[0]*x+aX[1]*y+aX[2])%P; Y=(aY[0]*x+aY[1]*y+aY[2])%P
        results.append([ci,x,y,legend.index(tuple(int(v) for v in sub[Y,X]))])

compact = json.dumps(results, separators=(',',':'))
print(hashlib.sha256(compact.encode()).hexdigest())
# -> 011ad8c366afd515512cab0d31934918d279db7b5ce3141e04681df91cb25850
```

*(Per-note Stage 2 solvers are straightforward implementations of the techniques in the table above; each was validated against the next note's zlib oracle.)*
