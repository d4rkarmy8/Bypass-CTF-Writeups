# The Brick Tax

**Event:** BYPASS CTF
**Category:** Steganography
**Points:** 150
**Author:** jasuskixd
**Flag:** `BYPASS_CTF{0n3_p3bbl3_07h3r_w4y_70_v1c70ry}`

---

## Overview

A grayscale meme hides a second image split across two "print passes" in the colour channels. The two passes are misaligned, and realigning them needs a modular affine map recovered from just two registration marks. What appears is a 10×10 wall of encoded stones; reassembling it by seam matching yields an encrypted receipt whose key is the answer to a constrained minimum-cost domino tiling. That receipt hides one more puzzle, a weighted MAX-2-XOR instance whose solution bits key the final envelope.

Every stage checks itself, so nothing rests on a guess: the wall has a SHA-256 check, the tiling publishes its `minimum_cost`, and both sealed payloads carry their own plaintext hashes.

| Stage | Technique | Self-check |
| --- | --- | --- |
| 1 | Channel differences carry two 4-level planes | Only 4 values per plane |
| 2 | Modular affine alignment mod 353 | χ² 89,612 vs ≈280 |
| 3 | Per-stone ink permutation, dihedral rotation, Hamming(15,11) edges | Quiet border, edge inks 0/1 |
| 4 | Seam matching into a 10×10 wall | `wall_sha256` |
| 5 | Constrained min-cost domino tiling | `minimum_cost` 340037 |
| 6 | Weighted MAX-2-XOR with cardinality and mod 17 | Plaintext SHA-256 |

---

## 1. Two print passes in the colour channels

The PNG is **2118×2118 RGB** with no extra chunks, no trailing data and nothing in the LSBs. It looks grayscale, but only about **25%** of pixels have R equal to G, so the channels are not identical.

The signal is in the differences. Both `R-G` and `B-G` take exactly four values, `{0, -2, -4, -6}`, and they are constant over 6×6 blocks. So each difference is a 2-bit plane on a **353×353** grid, and `2118 = 6 × 353` with 353 prime, which matters in the next step.

```python
a = np.array(Image.open(path)).astype(int)[::6, ::6]
r = (-(a[...,0] - a[...,1]) // 2) % 4     # pass 1
b = (-(a[...,2] - a[...,1]) // 2) % 4     # pass 2
```

Neither plane alone shows anything: each looks like uniform noise, which is the point of a two-share split. The challenge text calls them print passes, and says only two registration marks survived.

---

## 2. Realigning the transfer

The registration marks are the only values outside the usual four: single 6×6 blocks where the difference is +2 or +4. There are exactly two per plane.

| Plane | Mark +2 | Mark +4 |
| --- | --- | --- |
| R-G | (5, 68) | (347, 68) |
| B-G | (73, 301) | (279, 199) |

Two point correspondences do not pin down a 2×2 matrix, but they do fix one column of it. Writing the map as `(x,y) ↦ M(x,y) + t` over GF(353), the difference of the two marks gives `M · (342, 0)ᵀ = (206, -102)ᵀ`, so the first column is `(238, 266)ᵀ`. That leaves the second column, **353² possibilities**, which is a trivial brute force.

The scoring test is a chi-square on the joint histogram of the two planes. If the alignment is wrong the planes are independent and the 4×4 histogram is flat; if it is right the pairs correlate strongly.

```text
89612.9  m238 n19 o266 q303   <- the alignment
  280.6  m238 n165 o266 q309
  279.7  m238 n44 o266 q153
```

The winner is not close. The map is:

```text
x' = 73 + 238(x-5) + 19(y-68),   y' = 301 + 266(x-5) + 303(y-68)   (mod 353)
```

XOR the aligned planes and the hidden layer appears: a block of legend text over a **10×10 grid of 24×24 stones**. Note the combination is **XOR** of the 2-bit values, not addition; addition gives a visibly worse image because it does not cancel the shared background level.

---

## 3. Decoding a stone

The hidden layer opens with its own legend, which is the whole specification:

```text
WALL SURVEY: 10X10 STONES, 24X24 EACH
LOCAL INK PERMUTATION AND DIHEDRAL ROTATION
CORNERS CW FROM TL: 3,2,1,0 AT INSET 1
N,W,S,E EDGE DOTS 4:18 / H15,11 EVEN / LSB
UP TO 2 DAMAGE / SEAM INDEX INTO CODEBOOK
0,3,5,6,8,11,13,14,17
0 OUTSIDE / INTERNAL SEAMS EQUAL
CORE 16X16 AT 4,4 / QUADS MSB FIRST
SERIAL U16 / 4 COST U16 BE / 54 RECEIPT B
WALL ORDER / FIRST U16 BE RECEIPT LENGTH
```

Each stone is scrambled two ways independently: one of **8 dihedral orientations**, and a **permutation of the 4 ink values**. The corner dots at inset 1 read `3, 2, 1, 0` clockwise from top-left, which recovers the ink permutation for any assumed orientation, so all 8 candidates produce correct-looking corners. Two further constraints cut it to one:

1. The 2-pixel quiet border must map to ink 0.
2. The edge dots must use only inks 0 and 1, since they are binary.

That is unique for all **100 stones**. The edge dots sit on the outer ring at positions 4 to 18, read N, W, S, E, left-to-right and top-to-bottom, LSB first, as a **Hamming(15,11)** codeword with parity at positions 1, 2, 4 and 8.

The codebook has 9 entries, so each edge carries a seam index 0 to 8. Testing layouts confirms the convention, and reveals the damage:

| Layout | Min pairwise | Edges within distance 2 | Distances seen |
| --- | --- | --- | --- |
| Interleaved parity, LSB first | 4 | 400 / 400 | 1 and 2 only |
| Same, reversed | 4 | 46 / 400 | 1 to 6 |
| Systematic | 2 | 61 / 400 | 1 to 6 |

No edge is at distance 0: every one of the 400 edges carries **1 or 2 flipped bits**, which is the "up to 2 damage" the legend warns about. With a minimum pairwise distance of 4, the **113 edges at distance 2** can be ambiguous, and **27 of them are**. That ambiguity is left for the wall search to resolve.

The core is the inner 16×16 at offset (4,4), read row-major as base-4 quads packed MSB first into **64 bytes**: a `u16 serial`, four `u16` big-endian costs in top, left, bottom, right order, and **54 receipt bytes**.

---

## 4. Reassembling the wall

The stones in the image are shuffled. Seam index 0 means an outside edge, and internal seams must match, so this is an edge-matching puzzle with orientations already fixed.

The decoded seam indices confirm the shape before any search: **11 or 12 stones** can take seam 0 on each of the four sides, which is what a 10×10 wall needs.

Depth-first placement in row-major order, carrying candidate sets rather than single values for the 27 ambiguous edges, finds **8 complete walls** in about **218,000 nodes**. They differ in only 6 cells. Two filters narrow it:

- Reading the 54-byte receipt chunks in wall order, the first `u16` big-endian is the receipt length, **3435**. Four of the 8 walls give a fully printable receipt of that length.
- The receipt itself contains `wall_check`: *"SHA256 of compact ASCII JSON array of all tile serials in wall order"*. Exactly one wall hashes to the stated `840feb2a...f587`.

This is a nice piece of design: the artefact you are trying to read is also what tells you whether you read it correctly. Note that `100 × 54 = 5400` bytes but the receipt is only 3435, so the last 36 or so stones are filler, which is why most stones look like random bytes rather than text.

---

## 5. The brick tax

The receipt is JSON. It asks for a domino tiling of the wall, and seals a payload behind it:

- Cover all 100 bricks exactly once, horizontal to the right or vertical down.
- Exactly **24 vertical** dominoes.
- Pair cost is the sum of the two facing costs, using the brick costs in top, left, bottom, right order.
- Seam contribution `(seam_id*(r+1) + 3*(c+1) + (7 if down else 1)) mod 11`, summed over the tiling, must be **7 mod 11**.
- Stamp contribution `((serial1 XOR serial2) + seam_id*(c+1) + 7*r) mod 7` must sum to **3 mod 7**.
- Minimise total cost. The receipt states the answer is **340037**.

This is a broken-profile DP. Process cells in row-major order with state `(mask, verticals, mod 11, mod 7)`, where `mask` is 10 bits of lookahead coverage. That is `1024 × 25 × 11 × 7 ≈ 2M` states per cell and **197M transitions**, which runs in under half a second in C.

For reconstruction, storing the full cost table across all 100 cells would need around 800 MB. Storing just the action taken to reach each state, 1 byte per state per cell, costs **197 MB** and is enough to walk the solution back from the terminal state.

The DP returns **340037**, matching the receipt. The tiling, serialised as `[row,column,"R"|"D",first_serial,second_serial,seam_id]` in row-major order of top-left endpoints, is the key material: `SHA256(material)` keys an HMAC-SHA256 keystream over a big-endian counter from zero, XORed against the ciphertext. The plaintext hash matches on the first try, so the optimal tiling is unique enough.

---

## 6. The supports

The decrypted payload is not the flag but a second problem. Each of the 50 dominoes is a "support" with one binary facing bit, and:

- Exactly **25 bits set**.
- `sum((i+1) * bit_i) mod 17 == 7`.
- **128 observations** `[i, j, p, w]`, each disagreeing when `bit_i XOR bit_j != p`, costing `w`.
- Minimise total disagreement. A valid construction gives at most **131**.

This is weighted MAX-2-XOR, equivalent to a weighted max-cut, plus a cardinality and a modular constraint. 2⁵⁰ is far too large to enumerate, and the observation graph has long-range edges such as `[1,49]` and `[3,40]`, so a path-decomposition DP is no good either. CP-SAT handles it directly and proves optimality in seconds:

```python
m.AddBoolXOr([b[i], b[j], x.Not()])        # x = b_i XOR b_j
m.Add(d == (x if p == 0 else 1 - x))       # d = disagreement
m.Add(sum(b) == 25)
m.Add(sum((i+1)*b[i] for i in range(50)) == 17*k + 7)
m.Minimize(sum(w*d for ...))
```

The optimum is **125**, comfortably under the stated bound of 131. Those 50 bits as a compact JSON array go through the same envelope, the plaintext hash matches, and out comes the flag:

```
BYPASS_CTF{0n3_p3bbl3_07h3r_w4y_70_v1c70ry}
```

One detail worth noting. Flipping every bit preserves both the XOR objective and the 25-ones count, so without a third constraint there would be two equally optimal answers and no way to choose. The weights `i+1` sum to **1275**, and `1275 = 17 × 75`, so a global flip maps residue 7 to `−7 ≡ 10 mod 17`. The modular constraint exists precisely to break that symmetry. The final payload is also not zlib-compressed despite the receipt describing it as such, which is harmless but worth expecting.

---

## Solver output

The full solver runs end to end from the PNG. It needs NumPy, Pillow and OR-Tools, plus a C compiler for the tiling DP.

```text
$ python3 solve_brick_tax.py The_Brick_Tax.png
[+] planes 353x353, marks R=[(5,68),(347,68)] B=[(73,301),(279,199)]
[+] alignment m=238 n=19 o=266 q=303  chi2=89612.9
[+] legend recovered, 100 stones
[+] stone decode unique for 100/100, edge damage 287x1bit 113x2bit
[+] walls found 8 -> printable 4 -> wall_sha256 match 1
[+] receipt 3435 bytes, sha ok
[+] tiling cost 340037 (receipt says 340037), 24 vertical
[+] sealed payload sha ok
[+] MAX-2-XOR optimal 125 (bound 131), ones=25, residue=7
[+] sealed payload sha ok
BYPASS_CTF{0n3_p3bbl3_07h3r_w4y_70_v1c70ry}
```

---

## Flag

```
BYPASS_CTF{0n3_p3bbl3_07h3r_w4y_70_v1c70ry}
```
