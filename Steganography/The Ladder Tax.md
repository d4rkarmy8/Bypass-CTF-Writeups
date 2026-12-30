# The Ladder Tax

## Result

**The original challenge is solvable.** The recovered, checksum-verified flag is:

```text
BYPASS_CTF{gr4v17y_h45_n0_jur15d1c710n}
```

This is the literal final plaintext, not a guessed phrase derived from the meme.
The final envelope supplies the following SHA-256, and the recovered plaintext
matches it exactly (hash excludes a trailing newline):

```text
ffed46d5df098cd3c67a12f312b05e5304870d9b7c8ff1210a6bc3e18e412444
```

**Verification scope:** offline recovery from the uploaded ZIP, two independently
implemented PNG decoding paths, two route optimizers, exact observation and anchor
checks, and both envelope hashes. No submission server was contacted.

## Challenge description

> Two exhausted survivors documented the least glamorous part of crossing a ruined
> city. A Firefly survey team kept the same image as a stack of faulty exposures,
> with a final route somewhere in the recording.
>
> Flag format: `BYPASS_CTF{...}`
>
> fyi, these images are ai generated, we ran out of memes xD

The visible picture says **END OF THE WORLD / STILL MOVING LADDERS**. The essential
clues are **stack of faulty exposures**, **survey**, and **route**. The AI-generated
scenery does not need to be geolocated. The original recording carries its own
instructions and observations.

## 1. Use the original recording, not the preview

The earlier attachment was a single-frame lossy WebP. The new ZIP contains the
actual artifact: **`The_Ladder_Tax.png`, a 129-frame animated PNG**.

| Artifact | Bytes | SHA-256 |
|---|---:|---|
| Original ZIP | 9,657,315 | `10c01158858322812c3a4903cd39e422bcef35eccffc4ae0f56c6cd3f339455e` |
| PNG inside it | 9,654,177 | `d400796f711da660f73b3187fa5ed9963dd17193204fece56702d0e1693ce8e3` |

The PNG has a 960 x 960 RGB canvas, 261 chunks, valid chunk CRCs, and no trailing
bytes after `IEND`. Its `acTL` declares 129 frames. The significant groups are:

| Frames, zero-based | Role | Updated rectangle `(x,y,width,height)` |
|---|---|---|
| 0 | Baseline image | `(0,0,960,960)` |
| 1-8 | Mixed exposures | `(64,300,576,176)` |
| 9-128 | Three copies of 40 projection records | `(64,128,72,264)` |

Read frame-control delay numerators directly from `fcTL`. They are data labels,
not merely animation playback speeds. The eight exposure labels in file order are:

```text
202, 204, 207, 201, 206, 205, 208, 203
```

Their denominator is 100. Thus label 201 is a 2.01-second delay. The later frames
use labels from 1 through 44. Never infer these labels from a player that may round
or clamp delays, and avoid floating-point truncation of values such as 2009.9999999.

The full solver verifies PNG structure and CRCs before decoding. The independent
verifier additionally inflates the PNG streams and reverses the scanline filters
without using Pillow.

## 2. Recover the eight hidden planes

Compare each exposure with frame 0. Within its rectangle:

```text
Delta G = 0
Delta B = -Delta R
Delta R is one of -8,-6,-4,-2,0,2,4,6,8
```

The differences are constant in 2 x 2 modules. Downsampling gives eight 88 x 288
measurement planes. Sort the measurements by exposure label 201 through 208.
Let `D` be the resulting array of shape `(8, 25344)`.

Two observations reveal an orthogonal mixing scheme:

1. There are exactly 256 distinct eight-component measurement vectors.
2. Every measurement vector has squared norm 64.

Do not simply apply an ordinary, fixed-order Walsh-Hadamard matrix: the exposure
basis is signed/permuted. Instead enumerate all 256 sign vectors
`v in {-1,+1}^8` and retain those for which every component of `v @ D` is either
`-8` or `+8`.

There are 16 valid vectors: eight vectors and their negatives. Choose the eight
whose first entry is positive. In lexicographic enumeration order, the basis is:

```text
[ 1,-1,-1,-1,-1,-1,-1,-1]
[ 1,-1,-1, 1, 1, 1,-1, 1]
[ 1,-1, 1,-1, 1,-1, 1, 1]
[ 1,-1, 1, 1,-1, 1, 1,-1]
[ 1, 1,-1,-1, 1, 1, 1,-1]
[ 1, 1,-1, 1,-1,-1, 1, 1]
[ 1, 1, 1,-1,-1, 1,-1, 1]
[ 1, 1, 1, 1, 1,-1,-1,-1]
```

Call this matrix `H`. It satisfies `H @ H.T = 8 I`. The recovered signed sources
are `S = H @ D / 8`, with values exactly -1 or +1. A positive source value becomes
bit 1. Reshape each source to 88 rows by 288 columns.

Seven sources look like noise. The eighth is an instruction sheet:

![Recovered instruction sheet](recovered/hidden_instructions_large.png)

Its text is:

```text
FIREFLY SURVEY / REGISTER 43
EIGHT ORTHOGONAL EXPOSURES / UNORDERED
XOR FOUR PLANES FOR EACH LDR0 AND LDR1
TAG / U16 BE LENGTH / SHARD / SHA256
JOIN LDR0 AND LDR1. BYTES MSB FIRST.
RUNG LABELS 1:44. 3 COPIES PER LABEL.
12X44 MODULES. HEADER A,B 6 BITS EACH.
BIN INDEX (A*J+B) MOD 43. 12 BIT SUMS.
LABELS 1:7 = S0:6; Y SUMS LABEL 44.
OTHER SLOPE LABELS SHUFFLED.
X+S*Y MOD 43. SIX BIT CELLS.
TOTAL CONSERVED. FIRST 3 MOMENTS FLAT.
FOUR LOST VIEWS. ANCHORS IN FILTER LOG.
```

This step explains why ordinary LSB extraction or looking at the meme alone is
insufficient. The useful signal is in signed, baseline-relative color changes
across multiple frames.

## 3. XOR four planes to recover two authenticated shards

Try all `C(8,4) = 70` four-plane subsets. XOR the selected binary planes, flatten
in row-major order, and pack bits **most-significant-bit first**. Test both overall
polarities. A valid packet has this structure:

```text
4-byte tag: LDR0 or LDR1
2-byte unsigned big-endian shard length
shard bytes
32 raw SHA-256 bytes of the shard
padding to the end of the recovered bit plane
```

The valid results are below. Plane indices refer to the exact basis enumeration
in the preceding section; they are zero-based.

| Tag | XOR plane indices | Invert output? | Shard length | Shard SHA-256 |
|---|---|---|---:|---|
| LDR0 | 1, 2, 3, 4 | No | 2,141 | `53543d3ccdd9b30f8c036493db27b59e0125c1de1f15889ee0cac27be4505d0a` |
| LDR1 | 0, 3, 5, 6 | No | 2,141 | `0bbcdca0145df0a7f14d8f0df10daf303c5a433567b5823883ad58332ee87185` |

Concatenate the **shard bodies**, not the entire packets, in `LDR0 || LDR1` order.
The result is a 4,282-byte JSON document, saved as
[`recovered/instructions.json`](recovered/instructions.json). It supplies the
projection damage model, map and route rules, and first encrypted envelope.

## 4. Recover 250 exact anchors from PNG scanline filter choices

The instruction about the **filter log** is literal. Each decompressed PNG
scanline starts with a filter-method byte in the range 0 to 4. These filter choices
are ordinarily ignored once the pixels have been reconstructed, but here they
encode an additional base-5 channel.

For frame 0, then exposure labels 201 through 208 in label order:

1. Concatenate that frame's compressed `IDAT` or `fdAT` data. An `fdAT` payload
   begins with a four-byte APNG sequence number; remove it before decompression.
2. Inflate the zlib stream.
3. With 8-bit RGB and frame width `w`, the scanline stride is `1 + 3*w`.
4. Take the leading filter byte from every scanline.

There are `960 + 8*176 = 2368` filter digits. Interpret them as follows:

```text
first 4 base-5 digits: anchor count = 250
next 8 digits per anchor: encoded integer u

position, value = divmod(u, 64)
y, x = divmod(position, 43)
```

Equivalently, `u = (y*43+x)*64 + value`. The first recovered anchor is
`M[10,21] = 43`. All anchors are recorded in
[`recovered/anchors.json`](recovered/anchors.json).

**Important:** re-encoding the image may preserve its visible pixels but replace
its filter choices. Preserve the original PNG bytes throughout this step.

## 5. Decode the three-copy projection records

Each remaining frame updates a 72 x 264 rectangle. Its logical arrangement is
**12 columns x 44 rows**, using 6 x 6 pixel modules.

Subtract the baseline image at the same coordinates. Red displacement is exactly
+3 or -3, with the opposite blue displacement and unchanged green. Read +3 as 1
and -3 as 0.

The first logical row contains two six-bit, unsigned, MSB-first values `a` and `b`.
Each of the other 43 rows is an unsigned 12-bit value. Row index `j`, starting at
zero after the header, is assigned to bin:

```text
v = (a*j + b) mod 43
```

Use the raw frame delay numerator as the record label. There are three copies of
each of 40 surviving labels. Labels absent from the recording are:

```text
17, 21, 32, 37
```

These absent *labels* are not necessarily their true mathematical slopes.

### Correct disagreement using conservation of the exact total

Labels 1 through 7 correspond to known slopes 0 through 6. Label 44 is the
horizontal, per-row projection. They have only strict-majority damage, so voting
across their three copies reconstructs them directly.

All eight known projections have exact integer total:

```text
T = 58,551
```

For every other surviving label, exactly two bins have three different observed
values. The correct value of each such bin occurs once. For all other bins, use
the strict majority.

There are only `3*3 = 9` assignments for the two ambiguous bins. Test their exact
integer total against 58,551. For this artifact, precisely one assignment per
label satisfies conservation. The recovered choices are saved in
[`recovered/repairs.json`](recovered/repairs.json).

**Do not select an arbitrary "majority" at a three-way tie.** A generic voting
routine may return the first copy's value even though no majority exists.

## 6. Recover shuffled slope labels with higher moments

For a finite slope `s`, the projection is:

```text
P_s[v] = sum of M[y,x] over all cells with x+s*y = v (mod 43)
```

Its modular kth moment is:

```text
mu_k(s) = sum_v v^k * P_s[v] (mod 43)
        = sum_(y,x) (x+s*y)^k * M[y,x] (mod 43)
```

Expanding the second expression shows that `mu_k(s)` is a polynomial in `s` of
degree at most `k`, over the field modulo 43. This is the mathematical reason
that the seven known slopes are sufficient to learn moments of orders 4, 5, and 6.

The first three moments were deliberately made unhelpful. For every finite slope:

```text
mu_1 = 0
mu_2 = 18
mu_3 = 15
```

"Flat" here means constant across slopes, **not necessarily zero**.

Interpolate the order-4, order-5 and order-6 moment polynomials using the known
slopes. The anchor signatures are:

| Slope | mu_4 | mu_5 | mu_6 |
|---:|---:|---:|---:|
| 0 | 10 | 17 | 4 |
| 1 | 9 | 15 | 15 |
| 2 | 39 | 2 | 31 |
| 3 | 33 | 10 | 38 |
| 4 | 30 | 25 | 11 |
| 5 | 3 | 39 | 22 |
| 6 | 31 | 16 | 17 |

Evaluate the three polynomials at candidate slopes 7 through 42. Match each
corrected, shuffled record by its triple `(mu_4,mu_5,mu_6)`. Each surviving record
has one matching slope. The recovered label mapping is:

| Recorded label | Recovered slope |
|---:|---:|
| 1 | 0 |
| 2 | 1 |
| 3 | 2 |
| 4 | 3 |
| 5 | 4 |
| 6 | 5 |
| 7 | 6 |
| 8 | 31 |
| 9 | 20 |
| 10 | 19 |
| 11 | 18 |
| 12 | 7 |
| 13 | 16 |
| 14 | 21 |
| 15 | 22 |
| 16 | 42 |
| 18 | 24 |
| 19 | 34 |
| 20 | 15 |
| 22 | 23 |
| 23 | 33 |
| 24 | 10 |
| 25 | 40 |
| 26 | 41 |
| 27 | 38 |
| 28 | 29 |
| 29 | 35 |
| 30 | 37 |
| 31 | 27 |
| 33 | 28 |
| 34 | 30 |
| 35 | 8 |
| 36 | 39 |
| 38 | 14 |
| 39 | 32 |
| 40 | 13 |
| 41 | 11 |
| 42 | 12 |
| 43 | 26 |
| 44 | horizontal |

Here `horizontal` denotes the separate per-row projection, not a finite slope.
The four missing **slopes** are:

```text
9, 17, 25, 36
```

## 7. Complete the missing projections and invert the survey

For the complete set of 43 finite-slope views plus the horizontal view:

```text
sum_(s=0..42) P_s[x+s*y] + P_horizontal[y] = 43*M[y,x] + T
```

Why? Every other grid point lies with `(y,x)` on exactly one line direction, while
`(y,x)` itself is counted in all 44 directions. Thus the sum is
`T - M[y,x] + 44*M[y,x]`.

Let `K[y,x]` be the sum of the 40 known views at a cell, and let the four missing
views be unknown arrays of 43 bins each: 172 unknown integers. For each exact
anchor `(y,x,value)` from the filter log, write:

```text
sum_(s in missing) P_s[x+s*y] = 43*value + T - K[y,x]
```

Add four equations specifying that each missing view sums to `T`.
The resulting system has:

```text
254 equations = 250 anchors + 4 conserved totals
172 unknowns = 4 missing slopes * 43 bins
rank = 172
```

The solver obtains a numerical solution, rounds to integers, and then verifies
**every equation with exact integer arithmetic**. Its integer residual is zero;
no approximate or merely plausible map is accepted.

With all views restored, compute:

```text
M[y,x] = (sum of all 44 views through (y,x) - T) / 43
```

Verification establishes:

- Every division is exact.
- All 1,849 cells are integers in the allowed range 0 through 63.
- The grid sums to 58,551.
- All 250 anchor cells agree exactly.
- All 44 reconstructed projections agree exactly with the grid.

The complete map is [`recovered/map.csv`](recovered/map.csv).

## 8. Find the constrained, lexicographically optimal route

The JSON instructions specify a monotone route from `(0,0)` to `(42,42)`, with
right/down moves. A normal move advances one cell. A ladder advances three cells,
and is allowed only when the **departure cell** has the corresponding bit set:

```text
bit 4 (value & 16): rightward ladder
bit 5 (value & 32): downward ladder
```

The global requirements are exact:

```text
10 ladder moves total: 4 rightward and 6 downward
22 direction changes; the initial direction is not a change
sum of landing stamps modulo 11 = 5
```

At each landing cell `(r,c)` with map value `value`, excluding the origin:

```text
primary cost   = (value mod 16) + 4*ladder
secondary cost = ((131*r + 197*c + 53*value) XOR ((r+1)*(c+1))) mod 997
stamp          = (((r+1)*(c+1)) XOR value) mod 11
```

Minimize total primary cost, then total secondary cost. For a ladder jump, do not
charge or stamp the two skipped cells. The permission bit belongs to the source
cell, but the costs and stamp belong to the destination.

### Exact dynamic programming

Use the state:

```text
(row, column, right_ladders_used, down_ladders_used,
 direction_changes, last_direction, stamp_sum_mod_11)
```

All moves increase a coordinate, so the state graph is acyclic. The route has
exactly 64 moves: 84 total coordinate increments, with each of 10 ladders saving
two moves compared with unit steps. A factor of 100,000 safely combines the
objectives as `primary*100000 + secondary`, since the total secondary cost is
strictly less than 100,000.

The full array has 32,745,790 potential states. A predecessor byte recovers the
path; a second byte counts optimal paths up to a cap of two. The solver establishes
that the optimum is **unique**, considering both possible final directions.

Result:

```text
primary cost:       237
secondary cost:     31603
moves:             64
points incl. start:65
right ladders:     4
down ladders:      6
direction changes:22
stamp modulo 11:   5
```

The exact key material is compact ASCII JSON of `[row,column,ladder]` triples.
The origin **must be included as `[0,0,0]`**, and `ladder` is an integer 0 or 1,
not a JSON boolean. The exact route is:

```json
[[0,0,0],[1,0,0],[1,1,0],[2,1,0],[3,1,0],[3,2,0],[3,3,0],[3,4,0],[3,5,0],[3,6,0],[4,6,0],[5,6,0],[5,7,0],[5,8,0],[6,8,0],[9,8,1],[12,8,1],[13,8,0],[13,9,0],[13,10,0],[13,11,0],[14,11,0],[14,12,0],[15,12,0],[15,13,0],[15,16,1],[16,16,0],[19,16,1],[20,16,0],[23,16,1],[24,16,0],[25,16,0],[26,16,0],[27,16,0],[28,16,0],[31,16,1],[31,17,0],[31,18,0],[31,19,0],[31,22,1],[31,23,0],[31,26,1],[31,27,0],[32,27,0],[33,27,0],[36,27,1],[37,27,0],[37,28,0],[38,28,0],[38,29,0],[38,30,0],[38,31,0],[38,32,0],[38,33,0],[39,33,0],[40,33,0],[40,34,0],[40,35,0],[40,36,0],[41,36,0],[41,37,0],[41,38,0],[41,41,1],[41,42,0],[42,42,0]]
```

Its SHA-256 is:

```text
036fb3fc43267a7f084b51cf116a6f7d75a5cb94d03ba8202e0ac724b4060d87
```

## 9. Open the first envelope

Both envelopes use the same construction:

```python
key = SHA256(material).digest()
stream = HMAC_SHA256(key, BE32(0)) || HMAC_SHA256(key, BE32(1)) || ...
plaintext = ciphertext XOR stream[:len(ciphertext)]
```

The counter is an unsigned four-byte **big-endian** integer, starting at zero.
The SHA-256 key is its raw 32-byte digest, not a 64-character hex string.

With the route JSON as material, the first plaintext is another JSON record,
whose SHA-256 is:

```text
2e6107010c8ce672c6bc6baca7f7a9cb38b5652e05b77fac1ce1205d9c2fa122
```

It is saved as [`recovered/register.json`](recovered/register.json). This is an
intermediate stage, not the flag.

## 10. Recover six integers from rounded, partly false measurements

The second record defines six unknown integers `z[0..5]`, each in `[0,p)`, with:

```text
p = 2^61 - 1 = 2305843009213693951
B = 2^37     = 137438953472
```

For `i = 1..36`, use the first 36 route entries **after** the origin. Here `cell`
is the complete `[row,column,ladder]` triple. For `j = 0..5`:

```text
t_ij = 1 + (unsigned big-endian first 8 SHA256 bytes
            of compact ASCII JSON [i,cell,j]) mod (p-1)
```

For genuine observations:

```text
residue_i = sum_j t_ij*z_j mod p
q_i = floor(residue_i / B)
```

The low 37 bits of each genuine residue were discarded. Exactly two of the 36
recorded `q_i` values were replaced with outliers.

### Lattice recovery with deterministic subset sampling

Choose 20 observations at a time. For an outlier-free sample, every residue is
within `B/2` of the midpoint `q_i*B+B/2` of its recorded interval.

Let `A` be the selected 20 x 6 coefficient matrix and `A0` its first six rows.
Invert `A0` modulo `p`. The first six residues can be used as free coordinates:

```text
u = A0*z mod p
remaining residues = A_rest * inverse(A0) * u mod p
```

Construct a row lattice of dimension 20 with basis:

```text
[ I_6      (A_rest * inverse(A0)).T ]
[  0                p*I_14          ]
```

Entries of the top-right block are reduced modulo `p`. Its vectors are exactly
integer lifts of compatible residue vectors. The target is the vector of interval
midpoints. Reduce the basis with exact-arithmetic LLL, then use nearest-plane
rounding to propose a nearby lattice vector. Convert its first six coordinates
back to `z` by multiplying by `inverse(A0)` modulo `p`.

A candidate is accepted only if **34 of all 36 original observations** match and
the final envelope SHA-256 validates. Floating arithmetic in nearest-plane is only
a candidate-generation step; the accepted modular checks and hash are exact.

The script uses `random.Random(0)`, tests the first 20 observations first, and then
samples 20-element subsets. The fifth sample succeeds. Its one-based indices are:

```text
3,4,7,10,11,13,15,16,17,18,21,23,24,25,26,29,31,32,33,34
```

Recovered material:

```json
[35900510938410147,1710646391533624967,737954183725865737,1497640478797869895,938270050401056517,2177549792023700243]
```

The two outliers are unambiguously identified by testing all 36 observations:

| Observation, one-based | Recorded q | Correct q from recovered z |
|---:|---:|---:|
| 20 | 13629539 | 16743499 |
| 27 | 8532507 | 9091544 |

The other 34 measurements match exactly.

Serialize the six integers as compact JSON, with no whitespace or trailing
newline, derive the SHA-256 key, and apply the same HMAC stream construction.
The final plaintext is the flag given at the start of this write-up, and its hash
matches the second envelope exactly.

## 11. Reproduce the complete solve

Keep the original ZIP unchanged. From this solution directory:

```bash
python -m pip install -r requirements.txt
python solve_ladder_tax.py The_Ladder_Tax.zip --out fresh_recovery
python verify_ladder_tax.py The_Ladder_Tax.zip fresh_recovery
```

The solver also accepts an original extracted PNG:

```bash
python solve_ladder_tax.py The_Ladder_Tax.png --out fresh_recovery
```

The solver reconstructs all values from the input; it does not read the bundled
map, route, register, or flag as answers. Dependencies are NumPy, Pillow, SymPy,
and Numba. The DP's three main arrays occupy about 312.3 MiB; Python, image decoding,
and JIT compilation require additional memory.

Tested versions were Python 3.13.5, NumPy 2.3.5, Pillow 12.3.0, SymPy 1.14.0 and
Numba 0.65.1. The first Numba call compiles the optimized numeric routines.

A separate C++ implementation of the route optimizer is included for cross-checking:

```bash
g++ -O3 -std=c++17 route_reference.cpp -o route_reference
./route_reference recovered/map.txt reference_route.json
```

It independently produces the same `(237,31603)` optimum and byte-identical route
JSON. The standalone Python solver is sufficient; C++ is optional.

## 12. Verification and important pitfalls

The delivered evidence includes the original challenge ZIP, both checked shards,
the instruction image and JSON, the filter log and anchors, all observations,
corrected label mapping, completed views, full map, exact route, decrypted register,
recovered integers, flag, execution logs, and two verification reports.

Checks performed:

| Check | Result |
|---|---|
| PNG CRCs | All 261 valid |
| Animation frames | All 129 decoded |
| Shards | Both embedded SHA-256 values valid |
| Projection records | 40 labels, 3 copies each |
| Exact anchors | All 250 match |
| Missing-view linear system | Rank 172; zero integer residual |
| Grid verification | All 44 projections match |
| Route constraints | All satisfied |
| Python route optimizer | Unique optimum `(237,31603)` |
| Independent C++ optimizer | Same optimum and route |
| First envelope | Embedded SHA-256 matches |
| Register observations | 34 match; exactly two outliers |
| Final envelope | Embedded SHA-256 matches |
| Independent raw PNG verifier | All checks passed |

Common failure modes are using the WebP preview; reading only frame 0; rounding
playback delays into wrong labels; applying a fixed Hadamard order; discarding PNG
filter bytes; voting through three-way ties; assuming a label equals a slope;
using the intentionally flat first three moments; charging intermediate ladder
cells; testing ladder bits at the landing instead of the departure; omitting the
origin or ladder marker from key material; using JSON booleans; hashing JSON with
spaces; using hex digests as HMAC keys; starting the counter at one; or trusting a
lattice candidate without the exact global checks.

The independent verifier verifies extraction and recovered witnesses. Its role is
not to repeat the route optimality search; that is established by the full Python
DP and cross-checked with the separately implemented C++ DP.

A final clean run executed the packaged Python solver against the original ZIP
in a new output directory, then ran the independent raw-PNG verifier. All
**25 recovered output files matched the delivered evidence byte-for-byte**.
The machine-readable result is `clean_run_verification.json`.

## Appendix A. Complete Python solver

Save the following as `solve_ladder_tax.py`. It accepts either the original ZIP or
PNG and writes every recovered artifact plus a machine-readable verification report.

```python
#!/usr/bin/env python3
"""Recover The Ladder Tax from its original ZIP or animated PNG.

Dependencies: numpy, Pillow, sympy, numba.
No saved answers or flag constants are used. All recovered envelopes are hashed.
"""
from __future__ import annotations
import argparse
import collections
import hashlib
import hmac
import io
import itertools
import json
import os
from pathlib import Path
import random
import struct
import sys
import zipfile
import zlib

os.environ.setdefault('OPENBLAS_NUM_THREADS', '1')
import numpy as np
from PIL import Image
from numba import njit
from sympy import Matrix, Rational

PNG = b'\x89PNG\r\n\x1a\n'
PRIME = 43


def require(ok: bool, message: str) -> None:
    if not ok:
        raise ValueError(message)


def compact(value) -> bytes:
    return json.dumps(value, separators=(',', ':'), ensure_ascii=True).encode('ascii')


def save_json(path: Path, value) -> None:
    path.write_text(json.dumps(value, indent=2) + '\n', encoding='utf-8')


def load_input(path: Path) -> tuple[bytes, dict]:
    raw = path.read_bytes()
    info = {'input_name': path.name, 'input_sha256': hashlib.sha256(raw).hexdigest(),
            'input_size': len(raw)}
    if zipfile.is_zipfile(io.BytesIO(raw)):
        with zipfile.ZipFile(io.BytesIO(raw)) as archive:
            candidates = [f for f in archive.infolist()
                          if not f.is_dir() and f.filename.lower().endswith('.png')]
            require(len(candidates) == 1, 'ZIP must contain exactly one PNG recording.')
            member = candidates[0]
            require(member.file_size <= 128 * 1024 * 1024, 'PNG exceeds size limit.')
            data = archive.read(member)  # Read bytes, never extract arbitrary ZIP paths.
            info['zip_member'] = member.filename
    else:
        data = raw
    require(data.startswith(PNG), 'Need the original animated PNG, not a WebP preview.')
    info.update(png_sha256=hashlib.sha256(data).hexdigest(), png_size=len(data))
    return data, info


def parse_apng(data: bytes) -> tuple[list[dict], dict]:
    frames, pos, chunk_count, next_sequence = [], 8, 0, 0
    declared = None
    canvas = None
    while pos < len(data):
        require(pos + 12 <= len(data), 'Truncated PNG chunk.')
        length = int.from_bytes(data[pos:pos + 4], 'big')
        tag = data[pos + 4:pos + 8]
        end = pos + 12 + length
        require(end <= len(data), 'Chunk extends beyond file.')
        body = data[pos + 8:pos + 8 + length]
        stored_crc = int.from_bytes(data[pos + 8 + length:end], 'big')
        require(zlib.crc32(tag + body) & 0xffffffff == stored_crc, 'PNG CRC mismatch.')
        chunk_count += 1
        if tag == b'IHDR':
            w, h, depth, color, comp, filt, interlace = struct.unpack('>IIBBBBB', body)
            require((depth, color, comp, filt, interlace) == (8, 2, 0, 0, 0),
                    'Expected non-interlaced 8-bit RGB PNG.')
            canvas = (w, h)
        elif tag == b'acTL':
            declared, _ = struct.unpack('>II', body)
        elif tag == b'fcTL':
            seq, w, h, x, y, dn, dd, disposal, blend = struct.unpack('>IIIIIHHBB', body)
            require(seq == next_sequence, 'APNG sequence mismatch.')
            next_sequence += 1
            require(disposal == 0 and blend == 0, 'Unexpected APNG composition mode.')
            frames.append({'index': len(frames), 'width': w, 'height': h,
                           'x': x, 'y': y, 'label': dn, 'denominator': dd,
                           'compressed': bytearray()})
        elif tag in (b'IDAT', b'fdAT'):
            require(bool(frames), 'Image data has no frame control.')
            if tag == b'fdAT':
                require(int.from_bytes(body[:4], 'big') == next_sequence,
                        'APNG data sequence mismatch.')
                next_sequence += 1
                body = body[4:]
            frames[-1]['compressed'].extend(body)
        elif tag == b'IEND':
            require(end == len(data), 'Unexpected trailing bytes.')
            pos = end
            break
        pos = end
    require(canvas == (960, 960), 'Unexpected canvas.')
    require(declared == len(frames) == 129, 'Expected the complete 129-frame recording.')
    return frames, {'frames': len(frames), 'png_chunks': chunk_count,
                    'all_chunk_crcs_valid': True, 'canvas': list(canvas)}


def reveal_instructions(data: bytes, frames: list[dict], out: Path) -> tuple[dict, dict]:
    exposures = [f for f in frames if 201 <= f['label'] <= 208]
    require(sorted(f['label'] for f in exposures) == list(range(201, 209)), 'Missing exposures.')
    im = Image.open(io.BytesIO(data))
    box = (64, 300, 640, 476)
    baseline = np.asarray(im.crop(box)).astype(np.int16)
    differences = []
    for f in exposures:
        im.seek(f['index'])
        delta = np.asarray(im.crop(box)).astype(np.int16) - baseline
        require(np.all(delta[:, :, 1] == 0) and
                np.array_equal(delta[:, :, 0], -delta[:, :, 2]), 'Bad color displacement.')
        small = delta[::2, ::2, 0]
        require(np.array_equal(delta[:, :, 0], small.repeat(2, 0).repeat(2, 1)),
                'Exposure modules are not constant 2x2 blocks.')
        differences.append((f['label'], small.copy()))
    # Decode in file order; only reorder the extracted arrays, not APNG seeks.
    D = np.stack([plane for _, plane in sorted(differences)]).reshape(8, -1)
    unique = np.unique(D.T, axis=0)
    require(len(unique) == 256 and np.all(np.sum(D * D, axis=0) == 64),
            'Unexpected exposure codebook.')
    signs = np.array(list(itertools.product((-1, 1), repeat=8)), dtype=np.int16)
    valid = signs[np.all(np.abs(unique @ signs.T) == 8, axis=0)]
    basis = valid[valid[:, 0] == 1]
    require(basis.shape == (8, 8) and np.array_equal(basis @ basis.T, 8*np.eye(8)),
            'Could not identify an orthogonal signed basis.')
    source = (basis @ D) // 8
    require(np.all(np.abs(source) == 1), 'Non-binary recovered plane.')
    bits = (source > 0).reshape(8, 88, 288)
    text_plane = int(np.argmax(np.abs(source.mean(axis=1))))
    image = Image.fromarray(bits[text_plane].astype(np.uint8) * 255)
    image.save(out / 'hidden_instructions.png')
    image.resize((1440, 440), Image.Resampling.NEAREST).save(out / 'hidden_instructions_large.png')
    np.savez_compressed(out / 'unmixed_planes.npz', planes=bits, basis=basis)
    packets, meta = {}, {}
    for combination in itertools.combinations(range(8), 4):
        mixed = np.bitwise_xor.reduce(bits[list(combination)], axis=0)
        for invert in (0, 1):
            packet = np.packbits(mixed ^ invert, bitorder='big').tobytes()
            if packet[:4] not in (b'LDR0', b'LDR1'):
                continue
            size = int.from_bytes(packet[4:6], 'big')
            if 6 + size + 32 > len(packet):
                continue
            shard = packet[6:6+size]
            digest = packet[6+size:6+size+32]
            if hashlib.sha256(shard).digest() != digest:
                continue
            name = packet[:4].decode('ascii')
            require(name not in packets, 'Duplicate valid shard.')
            packets[name] = shard
            meta[name] = {'planes': list(combination), 'invert': invert,
                          'length': size, 'sha256': digest.hex()}
            (out / (name + '_packet.bin')).write_bytes(packet)
            (out / (name + '_shard.bin')).write_bytes(shard)
    require(set(packets) == {'LDR0', 'LDR1'}, 'Could not recover both checked shards.')
    joined = packets['LDR0'] + packets['LDR1']
    (out / 'instructions_compact.json').write_bytes(joined)
    spec = json.loads(joined)
    save_json(out / 'instructions.json', spec)
    return spec, {'exposure_labels_in_file_order': [f['label'] for f in frames[1:9]],
                  'basis': basis.tolist(), 'instruction_plane': text_plane, 'shards': meta}


def extract_anchors(frames: list[dict], out: Path) -> list[list[int]]:
    ordered = [frames[0]] + sorted(frames[1:9], key=lambda f: f['label'])
    digits = []
    for f in ordered:
        raw = zlib.decompress(f['compressed'])
        stride = 1 + 3*f['width']
        require(len(raw) == stride*f['height'], 'Wrong decompressed scanline length.')
        filters = raw[::stride]
        require(all(0 <= x <= 4 for x in filters), 'Invalid PNG filter digit.')
        digits.extend(filters)
    text = ''.join(map(str, digits))
    count = int(text[:4], 5)
    require(4 + count*8 <= len(text), 'Truncated anchor log.')
    anchors = []
    for i in range(count):
        value = int(text[4+8*i:12+8*i], 5)
        position, cell = divmod(value, 64)
        y, x = divmod(position, PRIME)
        require(y < PRIME, 'Anchor outside grid.')
        anchors.append([y, x, cell])
    (out / 'filter_digits.txt').write_text(text + '\n', encoding='ascii')
    save_json(out / 'anchors.json', anchors)
    return anchors


def read_observations(data: bytes, frames: list[dict], out: Path) -> dict[int, np.ndarray]:
    im = Image.open(io.BytesIO(data))
    box = (64, 128, 136, 392)
    baseline = np.asarray(im.crop(box)).astype(np.int16)
    groups = collections.defaultdict(list)
    powers = 2**np.arange(11, -1, -1, dtype=np.int64)
    for f in frames[9:]:
        im.seek(f['index'])
        delta = np.asarray(im.crop(box)).astype(np.int16) - baseline
        small = delta[::6, ::6, 0]
        require(np.all(np.abs(small) == 3) and
                np.array_equal(delta[:, :, 0], small.repeat(6, 0).repeat(6, 1)) and
                np.all(delta[:, :, 1] == 0) and
                np.array_equal(delta[:, :, 0], -delta[:, :, 2]), 'Bad projection modules.')
        words = (small > 0).astype(np.int64) @ powers
        a, b = int(words[0] >> 6), int(words[0] & 63)
        require(0 < a < PRIME and b < PRIME, 'Invalid affine bin permutation.')
        view = np.empty(PRIME, dtype=np.int64)
        for j in range(PRIME):
            view[(a*j+b) % PRIME] = words[j+1]
        groups[f['label']].append(view)
    require(len(groups) == 40 and all(len(v) == 3 for v in groups.values()),
            'Expected three copies of forty surviving views.')
    result = {k: np.array(v) for k, v in groups.items()}
    save_json(out / 'observations.json', {k: v.tolist() for k, v in result.items()})
    return result


def restore_map(obs: dict[int, np.ndarray], anchors: list, out: Path) -> tuple[np.ndarray, dict]:
    p = PRIME
    weights = np.array([[pow(j, k, p) for j in range(p)] for k in range(7)], dtype=np.int64)
    def moments(v):
        return (weights @ v) % p
    def interpolate(x, xs, ys):
        result = 0
        for i, xi in enumerate(xs):
            numerator = denominator = 1
            for j, xj in enumerate(xs):
                if i != j:
                    numerator = numerator * (x-xj) % p
                    denominator = denominator * (xi-xj) % p
            result += int(ys[i])*numerator*pow(denominator, -1, p)
        return result % p
    majority = {label: np.array([collections.Counter(a[:, j]).most_common(1)[0][0]
                                for j in range(p)], dtype=np.int64)
                for label, a in obs.items()}
    total = int(majority[1].sum())
    views = {i: majority[i+1] for i in range(7)}
    views[43] = majority[44]
    require(all(int(v.sum()) == total for v in views.values()), 'Anchor totals disagree.')
    polynomials = {}
    for k in (4, 5, 6):
        ys = [int(moments(views[i])[k]) for i in range(7)]
        expected = [interpolate(x, list(range(k+1)), ys[:k+1]) for x in range(p)]
        require(expected[:7] == ys, 'Known moment polynomial does not fit.')
        polynomials[k] = expected
    mapping = {i+1: i for i in range(7)}
    mapping[44] = 43
    repairs = {}
    for label, a in sorted(obs.items()):
        if label in mapping:
            continue
        base = majority[label]
        ambiguous = [j for j in range(p) if len(set(map(int, a[:, j]))) == 3]
        require(len(ambiguous) == 2, 'Unexpected damage pattern.')
        candidates, matches = 0, []
        for replacements in itertools.product(*(a[:, j] for j in ambiguous)):
            v = base.copy()
            v[ambiguous] = replacements
            if int(v.sum()) != total:
                continue
            candidates += 1
            mu = moments(v)
            if not np.array_equal(mu[1:4], moments(views[0])[1:4]):
                continue
            for slope in range(7, p):
                if all(mu[k] == polynomials[k][slope] for k in (4, 5, 6)):
                    matches.append((slope, v, replacements))
        require(len(matches) == 1, f'Label {label} is not uniquely recoverable.')
        slope, v, replacements = matches[0]
        require(slope not in views, 'Two labels map to one slope.')
        views[slope] = v
        mapping[label] = slope
        repairs[label] = {'bins': ambiguous, 'true_values': list(map(int, replacements)),
                          'total_candidates': candidates}
    missing = sorted(set(range(p)) - set(views))
    require(len(missing) == 4, 'Expected four absent slopes.')
    yy, xx = np.indices((p, p))
    known_sum = np.zeros((p, p), dtype=np.int64)
    for slope, view in views.items():
        known_sum += view[yy] if slope == p else view[(xx+slope*yy) % p]
    rows, rhs = [], []
    for y, x, value in anchors:
        row = np.zeros(len(missing)*p, dtype=np.int64)
        for j, slope in enumerate(missing):
            row[j*p+(x+slope*y) % p] = 1
        rows.append(row)
        rhs.append(p*value + total - int(known_sum[y, x]))
    for j in range(len(missing)):
        row = np.zeros(len(missing)*p, dtype=np.int64)
        row[j*p:(j+1)*p] = 1
        rows.append(row)
        rhs.append(total)
    A, b = np.array(rows), np.array(rhs)
    approximate, _, rank, _ = np.linalg.lstsq(A, b, rcond=None)
    exact = np.rint(approximate).astype(np.int64)
    require(rank == A.shape[1] and np.array_equal(A @ exact, b),
            'Missing views failed exact integer verification.')
    accumulated = known_sum.copy()
    for j, slope in enumerate(missing):
        view = exact[j*p:(j+1)*p]
        views[slope] = view
        accumulated += view[(xx+slope*yy) % p]
    require(np.all((accumulated-total) % p == 0), 'Non-integral reconstructed cells.')
    grid = (accumulated-total) // p
    require(grid.min() >= 0 and grid.max() < 64 and int(grid.sum()) == total,
            'Grid violates value bounds or mass.')
    require(all(int(grid[y, x]) == v for y, x, v in anchors), 'Anchor check failed.')
    for slope, view in views.items():
        actual = grid.sum(axis=1) if slope == p else np.bincount(
            ((xx+slope*yy) % p).ravel(), weights=grid.ravel(), minlength=p).astype(np.int64)
        require(np.array_equal(actual, view), 'Projection check failed.')
    np.save(out / 'map.npy', grid)
    np.savetxt(out / 'map.csv', grid, delimiter=',', fmt='%d')
    np.savetxt(out / 'map.txt', grid, fmt='%d')
    np.savez_compressed(out / 'all_views.npz', **{str(k): v for k, v in views.items()})
    save_json(out / 'label_mapping.json', mapping)
    save_json(out / 'repairs.json', repairs)
    details = {'total': total, 'anchors': len(anchors), 'missing_slopes': missing,
               'absent_labels': sorted(set(range(1, 45))-set(obs)),
               'linear_system_shape': list(A.shape), 'linear_system_rank': int(rank),
               'exact_integer_residual': int(np.max(np.abs(A@exact-b))),
               'maximum_rounding_error': float(np.max(np.abs(approximate-exact))),
               'all_44_projections_verified': True, 'all_anchors_verified': True,
               'map_sha256': hashlib.sha256(compact(grid.tolist())).hexdigest()}
    return grid, details


@njit(inline='always')
def state_index(r, c, h, v, turns, direction, stamp):
    return ((((((r*43+c)*5+h)*7+v)*23+turns)*2+direction)*11+stamp)


@njit(inline='always')
def landing_cost(grid, r, c, ladder):
    value = grid[r, c]
    secondary = ((131*r+197*c+53*value) ^ ((r+1)*(c+1))) % 997
    return (value % 16+4*ladder)*100000+secondary


@njit(inline='always')
def landing_stamp(grid, r, c):
    return (((r+1)*(c+1)) ^ grid[r, c]) % 11


@njit(cache=True)
def optimal_route(grid):
    """Exact DAG dynamic programming; count optimal paths, capped at two."""
    size = 43*43*5*7*23*2*11
    inf = np.int64(1 << 60)
    cost = np.full(size, inf, dtype=np.int64)
    parent = np.full(size, 255, dtype=np.uint8)
    ways = np.zeros(size, dtype=np.uint8)
    for direction in range(2):
        for ladder in range(2):
            if ladder and not (grid[0, 0] & (16 << direction)):
                continue
            distance = 1+2*ladder
            r, c = (distance, 0) if direction else (0, distance)
            h, v = (0, ladder) if direction else (ladder, 0)
            index = state_index(r, c, h, v, 0, direction, landing_stamp(grid, r, c))
            cost[index] = landing_cost(grid, r, c, ladder)
            parent[index] = 4+2*ladder  # Sentinel for a first move.
            ways[index] = 1
    for r in range(43):
        for c in range(43):
            if r == 0 and c == 0:
                continue
            for h in range(5):
                for v in range(7):
                    if 3*h > c or 3*v > r:
                        continue
                    for turns in range(23):
                        for direction in range(2):
                            for stamp in range(11):
                                source = state_index(r, c, h, v, turns, direction, stamp)
                                if cost[source] == inf:
                                    continue
                                for new_direction in range(2):
                                    for ladder in range(2):
                                        if ladder and not (grid[r, c] & (16 << new_direction)):
                                            continue
                                        distance = 1+2*ladder
                                        rr = r+(distance if new_direction else 0)
                                        cc = c+(0 if new_direction else distance)
                                        hh = h+(ladder if new_direction == 0 else 0)
                                        vv = v+(ladder if new_direction else 0)
                                        tt = turns+int(new_direction != direction)
                                        if rr >= 43 or cc >= 43 or hh >= 5 or vv >= 7 or tt >= 23:
                                            continue
                                        if 3*(4-hh) > 42-cc or 3*(6-vv) > 42-rr:
                                            continue
                                        qq = (stamp+landing_stamp(grid, rr, cc)) % 11
                                        destination = state_index(rr, cc, hh, vv, tt, new_direction, qq)
                                        candidate = cost[source]+landing_cost(grid, rr, cc, ladder)
                                        if candidate < cost[destination]:
                                            cost[destination] = candidate
                                            parent[destination] = direction+2*ladder
                                            ways[destination] = ways[source]
                                        elif candidate == cost[destination]:
                                            ways[destination] = min(2, int(ways[destination])+int(ways[source]))
    i0 = state_index(42, 42, 4, 6, 22, 0, 5)
    i1 = state_index(42, 42, 4, 6, 22, 1, 5)
    best = min(cost[i0], cost[i1])
    if best == inf:
        raise ValueError('No legal route exists.')
    count = (int(ways[i0]) if cost[i0] == best else 0)+(int(ways[i1]) if cost[i1] == best else 0)
    direction = 0 if cost[i0] == best else 1
    r, c, h, v, turns, stamp = 42, 42, 4, 6, 22, 5
    backward = np.zeros((85, 3), dtype=np.int64)
    length = 0
    while r or c:
        index = state_index(r, c, h, v, turns, direction, stamp)
        code = int(parent[index])
        ladder = (code >> 1) & 1
        backward[length, 0], backward[length, 1], backward[length, 2] = r, c, ladder
        length += 1
        stamp = (stamp-landing_stamp(grid, r, c)) % 11
        if direction:
            r -= 1+2*ladder
            v -= ladder
        else:
            c -= 1+2*ladder
            h -= ladder
        if code >= 4:
            if r or c:
                raise ValueError('Invalid first-move parent.')
            break
        previous_direction = code & 1
        turns -= int(previous_direction != direction)
        direction = previous_direction
    length += 1  # The pre-zeroed final entry is the origin.
    return backward[:length][::-1].copy(), best//100000, best % 100000, min(2, count)


def check_route(grid: np.ndarray, route: list) -> dict:
    require(route[0] == [0, 0, 0] and route[-1][:2] == [42, 42], 'Bad route endpoints.')
    primary = secondary = stamps = right_ladders = down_ladders = turns = 0
    previous_direction = None
    for previous, current in zip(route, route[1:]):
        r0, c0, _ = previous
        r, c, ladder = current
        require(ladder in (0, 1), 'Bad ladder marker.')
        length = 1+2*ladder
        direction = 0 if (r-r0, c-c0) == (0, length) else 1
        require((r-r0, c-c0) in ((0, length), (length, 0)), 'Illegal route step.')
        if ladder:
            require(int(grid[r0, c0]) & (16 << direction), 'Ladder unavailable at source.')
            right_ladders += direction == 0
            down_ladders += direction == 1
        turns += previous_direction is not None and direction != previous_direction
        previous_direction = direction
        value = int(grid[r, c])
        primary += value % 16+4*ladder
        secondary += ((131*r+197*c+53*value) ^ ((r+1)*(c+1))) % 997
        stamps += (((r+1)*(c+1)) ^ value) % 11
    require((right_ladders, down_ladders, turns, stamps % 11) == (4, 6, 22, 5),
            'Route does not satisfy global constraints.')
    return {'points_including_origin': len(route), 'moves': len(route)-1,
            'right_ladders': right_ladders, 'down_ladders': down_ladders,
            'turns': turns, 'stamp_modulo_11': stamps % 11,
            'primary': primary, 'secondary': secondary}


def open_envelope(sealed: dict, material: bytes) -> bytes:
    key = hashlib.sha256(material).digest()
    ciphertext = bytes.fromhex(sealed['ciphertext'])
    stream = b''.join(hmac.digest(key, i.to_bytes(4, 'big'), 'sha256')
                      for i in range((len(ciphertext)+31)//32))
    plaintext = bytes(a ^ b for a, b in zip(ciphertext, stream))
    require(hashlib.sha256(plaintext).hexdigest() == sealed['sha256'], 'Envelope hash mismatch.')
    return plaintext


def inverse_mod(matrix: list, prime: int) -> list:
    n = len(matrix)
    a = [[int(x) % prime for x in row]+[int(i == j) for j in range(n)]
         for i, row in enumerate(matrix)]
    for j in range(n):
        pivot = next((k for k in range(j, n) if a[k][j]), None)
        require(pivot is not None, 'Singular modular matrix.')
        a[j], a[pivot] = a[pivot], a[j]
        inverse = pow(a[j][j], -1, prime)
        a[j] = [x*inverse % prime for x in a[j]]
        for i in range(n):
            if i != j:
                factor = a[i][j]
                a[i] = [(x-factor*y) % prime for x, y in zip(a[i], a[j])]
    return [row[n:] for row in a]


def nearest_plane(basis: list, target: list) -> list:
    # LLL itself uses exact arithmetic. Floating Gram-Schmidt only proposes a
    # candidate; all measurement checks and the final SHA256 are exact.
    rows = np.array(basis, dtype=np.longdouble)
    orthogonal = rows.copy()
    for i in range(len(rows)):
        for j in range(i):
            orthogonal[i] -= np.dot(rows[i], orthogonal[j])/np.dot(orthogonal[j], orthogonal[j])*orthogonal[j]
    residual, answer = list(map(int, target)), [0]*len(target)
    for i in range(len(rows)-1, -1, -1):
        coefficient = int(np.rint(np.dot(np.array(residual, dtype=np.longdouble), orthogonal[i]) /
                                  np.dot(orthogonal[i], orthogonal[i])))
        for j in range(len(target)):
            change = coefficient*basis[i][j]
            residual[j] -= change
            answer[j] += change
    return answer


def recover_register(route: list, record: dict, out: Path) -> tuple[bytes, dict]:
    p, step, dimensions = 2**61-1, 2**37, 6
    observed = record['observed']
    require(len(observed) == 36, 'Expected 36 register observations.')
    coefficients = [[1+int.from_bytes(hashlib.sha256(compact([i, route[i], j])).digest()[:8], 'big') % (p-1)
                     for j in range(dimensions)] for i in range(1, 37)]
    rng = random.Random(0)
    for attempt in range(80):
        chosen = list(range(20)) if attempt == 0 else sorted(rng.sample(range(36), 20))
        a = [coefficients[i] for i in chosen]
        try:
            inverse = inverse_mod(a[:dimensions], p)
        except ValueError:
            continue
        m = len(chosen)
        basis = [[0]*m for _ in range(m)]
        for k in range(dimensions):
            basis[k][k] = 1
            for j in range(dimensions, m):
                basis[k][j] = sum(a[j][l]*inverse[l][k] for l in range(dimensions)) % p
        for k in range(dimensions, m):
            basis[k][k] = p
        reduced = [[int(x) for x in row] for row in Matrix(basis).lll(delta=Rational(3, 4)).tolist()]
        target = [observed[i]*step+step//2 for i in chosen]
        vector = nearest_plane(reduced, target)
        z = [sum(inverse[j][k]*vector[k] for k in range(dimensions)) % p for j in range(dimensions)]
        predicted = [sum(t*x for t, x in zip(row, z)) % p // step for row in coefficients]
        bad = [i+1 for i, (x, y) in enumerate(zip(predicted, observed)) if x != y]
        print(f'  Lattice sample {attempt+1}: {36-len(bad)}/36 matching observations', flush=True)
        if len(bad) != 2:
            continue
        try:
            plaintext = open_envelope(record['sealed'], compact(z))
        except ValueError:
            continue
        details = {'z': z, 'outliers_1_based': bad, 'matching_observations': 34,
                   'predicted': predicted, 'observed': observed,
                   'sample_1_based': [i+1 for i in chosen], 'attempts': attempt+1,
                   'material_sha256': hashlib.sha256(compact(z)).hexdigest(),
                   'plaintext_sha256': hashlib.sha256(plaintext).hexdigest()}
        save_json(out / 'register_solution.json', details)
        return plaintext, details
    raise ValueError('Lattice sampling did not recover a verified register.')


def main() -> None:
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument('input', type=Path, help='Original The_Ladder_Tax.zip or The_Ladder_Tax.png')
    parser.add_argument('--out', type=Path, default=Path('ladder_recovered'))
    args = parser.parse_args()
    args.out.mkdir(parents=True, exist_ok=True)
    data, report = load_input(args.input)
    frames, structure = parse_apng(data)
    report['structure'] = structure
    print('[1/6] Unmixing eight exposure planes and recovering checked shards.', flush=True)
    spec, extraction = reveal_instructions(data, frames, args.out)
    report['extraction'] = extraction
    print('[2/6] Reading filter-log anchors and three-copy projections.', flush=True)
    anchors = extract_anchors(frames, args.out)
    observations = read_observations(data, frames, args.out)
    print('[3/6] Correcting, relabeling, and completing the survey grid.', flush=True)
    grid, tomography = restore_map(observations, anchors, args.out)
    report['tomography'] = tomography
    print('[4/6] Finding the exact lexicographically optimal constrained route.', flush=True)
    path, primary, secondary, ways = optimal_route(grid)
    route = path.tolist()
    stats = check_route(grid, route)
    require((stats['primary'], stats['secondary']) == (int(primary), int(secondary)), 'DP cost mismatch.')
    require(int(ways) == 1, 'Optimal route is not unique; additional tie handling is needed.')
    material = compact(route)
    (args.out / 'route.json').write_bytes(material)
    stats.update(optimal_route_count=int(ways), material_sha256=hashlib.sha256(material).hexdigest())
    report['route'] = stats
    print(f'  Route cost: ({primary}, {secondary}); unique optimum.', flush=True)
    print('[5/6] Opening the route envelope.', flush=True)
    register_bytes = open_envelope(spec['sealed'], material)
    (args.out / 'register_compact.json').write_bytes(register_bytes)
    register = json.loads(register_bytes)
    save_json(args.out / 'register.json', register)
    report['route_envelope_sha256'] = hashlib.sha256(register_bytes).hexdigest()
    print('[6/6] Recovering six integers despite two outliers.', flush=True)
    plaintext, result = recover_register(route, register, args.out)
    report['register'] = result
    flag = plaintext.decode('ascii')
    require(flag.startswith('BYPASS_CTF{') and flag.endswith('}'), 'Unexpected final plaintext.')
    (args.out / 'flag.txt').write_text(flag+'\n', encoding='ascii')
    report.update(flag=flag, flag_sha256=hashlib.sha256(plaintext).hexdigest(),
                  verified_offline=True, submission_server_contacted=False)
    save_json(args.out / 'verification.json', report)
    print('\n'+flag)
    print('Flag SHA256 (no newline): '+report['flag_sha256'])
    print('Evidence: '+str(args.out.resolve()))


if __name__ == '__main__':
    try:
        main()
    except (ValueError, OSError, zipfile.BadZipFile, json.JSONDecodeError) as exc:
        print('ERROR: '+str(exc), file=sys.stderr)
        raise SystemExit(1)
```

## Appendix B. Independent raw-PNG verifier

Save the following as `verify_ladder_tax.py`. It does not import the solver and
does not use Pillow. It reverses PNG filters itself, re-extracts the original
signals, and verifies the map, route constraints, register observations, and hashes.

```python
#!/usr/bin/env python3
"""Independent witness checks using a raw PNG decoder, not Pillow or the solver.

Usage: python verify_ladder_tax.py The_Ladder_Tax.zip recovered
This verifies extraction, survey witnesses, route feasibility, and both envelopes.
The complete solver (or the supplied C++ reference) proves route optimality.
"""
from __future__ import annotations
import argparse
from collections import Counter, defaultdict
import hashlib
import hmac
import io
import itertools
import json
from pathlib import Path
import struct
import zipfile
import zlib
import numpy as np
from numba import njit


def check(value, message):
    if not value:
        raise ValueError(message)


def encode(value):
    return json.dumps(value, separators=(',', ':')).encode('ascii')


@njit(cache=True)
def unfilter(scanlines, width):
    height = scanlines.shape[0]
    pixels = np.zeros((height, width*3), dtype=np.uint8)
    for y in range(height):
        method = int(scanlines[y, 0])
        for x in range(width*3):
            left = int(pixels[y, x-3]) if x >= 3 else 0
            above = int(pixels[y-1, x]) if y else 0
            upper_left = int(pixels[y-1, x-3]) if y and x >= 3 else 0
            if method == 0:
                predictor = 0
            elif method == 1:
                predictor = left
            elif method == 2:
                predictor = above
            elif method == 3:
                predictor = (left+above)//2
            else:
                p = left+above-upper_left
                dl, da, du = abs(p-left), abs(p-above), abs(p-upper_left)
                if dl <= da and dl <= du:
                    predictor = left
                elif da <= du:
                    predictor = above
                else:
                    predictor = upper_left
            pixels[y, x] = (int(scanlines[y, x+1])+predictor) & 255
    return pixels.reshape(height, width, 3)


def raw_frames(data):
    check(data[:8] == b'\x89PNG\r\n\x1a\n', 'Input is not PNG.')
    result = []
    offset, crc_checks = 8, 0
    while offset < len(data):
        length, tag = struct.unpack_from('>I4s', data, offset)
        body = data[offset+8:offset+8+length]
        crc = struct.unpack_from('>I', data, offset+8+length)[0]
        check(zlib.crc32(tag+body) & 0xffffffff == crc, 'PNG CRC failed.')
        crc_checks += 1
        offset += length+12
        if tag == b'fcTL':
            sequence, w, h, x, y, num, den, disposal, blend = struct.unpack('>IIIIIHHBB', body)
            check(disposal == blend == 0, 'Unexpected blend/disposal.')
            result.append(dict(w=w, h=h, x=x, y=y, num=num, den=den, compressed=bytearray()))
        elif tag == b'IDAT':
            result[-1]['compressed'].extend(body)
        elif tag == b'fdAT':
            result[-1]['compressed'].extend(body[4:])
        elif tag == b'IEND':
            check(offset == len(data), 'Trailing PNG bytes.')
            break
    for frame in result:
        raw = zlib.decompress(frame.pop('compressed'))
        lines = np.frombuffer(raw, np.uint8).reshape(frame['h'], frame['w']*3+1)
        check(np.all(lines[:, 0] <= 4), 'Invalid filter method.')
        frame['filters'] = lines[:, 0].copy()
        frame['pixels'] = unfilter(lines, frame['w'])
    check(len(result) == 129, 'Incomplete animation.')
    return result, crc_checks


def decrypt(envelope, material):
    key = hashlib.sha256(material).digest()
    ct = bytes.fromhex(envelope['ciphertext'])
    pt = bytearray()
    for offset in range(0, len(ct), 32):
        counter = offset//32
        block = hmac.new(key, struct.pack('>I', counter), hashlib.sha256).digest()
        pt.extend(x ^ y for x, y in zip(ct[offset:offset+32], block))
    check(hashlib.sha256(pt).hexdigest() == envelope['sha256'], 'Envelope SHA256 failed.')
    return bytes(pt)


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument('input', type=Path)
    parser.add_argument('recovered', type=Path)
    args = parser.parse_args()
    original = args.input.read_bytes()
    if zipfile.is_zipfile(io.BytesIO(original)):
        with zipfile.ZipFile(io.BytesIO(original)) as z:
            names = [i for i in z.infolist() if i.filename.lower().endswith('.png')]
            check(len(names) == 1 and names[0].file_size < 128*1024*1024, 'Invalid ZIP.')
            data = z.read(names[0])
    else:
        data = original
    out = args.recovered
    frames, crcs = raw_frames(data)
    baseline = frames[0]['pixels'].astype(np.int16)
    order = sorted(frames[1:9], key=lambda f: f['num'])
    differences = []
    for f in order:
        delta = f['pixels'].astype(np.int16)-baseline[f['y']:f['y']+f['h'], f['x']:f['x']+f['w']]
        check(np.all(delta[:, :, 1] == 0) and np.array_equal(delta[:, :, 0], -delta[:, :, 2]),
              'Exposure color displacement failed.')
        differences.append(delta[::2, ::2, 0])
    D = np.stack(differences).reshape(8, -1)
    candidate_basis = []
    unique = np.unique(D.T, axis=0)
    for tail in itertools.product((-1, 1), repeat=7):
        vector = np.array((1,)+tail, dtype=np.int16)
        if np.all(np.abs(unique @ vector) == 8):
            candidate_basis.append(vector)
    H = np.array(candidate_basis)
    check(np.array_equal(H @ H.T, 8*np.eye(8)), 'Invalid signed orthogonal basis.')
    source = H @ D
    check(np.all(np.abs(source) == 8), 'Invalid source planes.')
    planes = source > 0
    shards = {}
    for subset in itertools.combinations(range(8), 4):
        xor = planes[subset[0]].copy()
        for index in subset[1:]:
            xor ^= planes[index]
        for inverse in (False, True):
            packet = np.packbits(xor ^ inverse).tobytes()
            if packet[:4] not in (b'LDR0', b'LDR1'):
                continue
            length = int.from_bytes(packet[4:6], 'big')
            shard = packet[6:6+length]
            digest = packet[6+length:38+length]
            if hashlib.sha256(shard).digest() == digest:
                shards[packet[:4]] = shard
    check(set(shards) == {b'LDR0', b'LDR1'}, 'Shard recovery failed.')
    instructions = shards[b'LDR0']+shards[b'LDR1']
    check(instructions == (out/'instructions_compact.json').read_bytes(), 'Instructions differ.')
    spec = json.loads(instructions)
    digits = ''.join(str(int(v)) for f in [frames[0]]+order for v in f['filters'])
    count = int(digits[:4], 5)
    anchors = []
    for j in range(count):
        value = int(digits[4+8*j:12+8*j], 5)
        position, pixel = divmod(value, 64)
        y, x = divmod(position, 43)
        anchors.append([y, x, pixel])
    check(anchors == json.loads((out/'anchors.json').read_text()), 'Anchor decoding differs.')
    observed = defaultdict(list)
    for f in frames[9:]:
        delta = f['pixels'].astype(np.int16)-baseline[f['y']:f['y']+f['h'], f['x']:f['x']+f['w']]
        modules = delta[::6, ::6, 0]
        check(np.all(np.abs(modules) == 3), 'Invalid rung signal.')
        words = []
        for row in modules:
            value = 0
            for entry in row:
                value = (value << 1) | int(entry > 0)
            words.append(value)
        a, b = words[0]//64, words[0] % 64
        values = [0]*43
        for j, value in enumerate(words[1:]):
            values[(a*j+b) % 43] = value
        observed[f['num']].append(values)
    saved = json.loads((out/'observations.json').read_text())
    check({str(k): v for k, v in observed.items()} == saved, 'Raw-decoder observations differ.')
    grid = np.loadtxt(out/'map.csv', dtype=np.int64, delimiter=',')
    check(grid.shape == (43, 43) and grid.min() >= 0 and grid.max() <= 63, 'Invalid map.')
    total = int(grid.sum())
    check(all(int(grid[y, x]) == value for y, x, value in anchors), 'Map-anchor mismatch.')
    labels = {int(k): int(v) for k, v in json.loads((out/'label_mapping.json').read_text()).items()}
    completed = np.load(out/'all_views.npz')
    for slope in range(44):
        projection = [0]*43
        for y in range(43):
            for x in range(43):
                bin_number = y if slope == 43 else (x+slope*y) % 43
                projection[bin_number] += int(grid[y, x])
        check(sum(projection) == total, 'Projection total mismatch.')
        check(np.array_equal(projection, completed[str(slope)]), 'Completed-view mismatch.')
        for label, assigned_slope in labels.items():
            if slope != assigned_slope:
                continue
            arrays = observed[label]
            for j, value in enumerate(projection):
                counts = Counter(row[j] for row in arrays)
                check(value in counts, 'Map projection never appears in a surviving copy.')
                if max(counts.values()) >= 2:
                    check(counts[value] >= 2, 'Projection violates a strict majority.')
    material = (out/'route.json').read_bytes()
    route = json.loads(material)
    check(encode(route) == material, 'Route material is not canonical compact JSON.')
    check(route[0] == [0, 0, 0] and route[-1][:2] == [42, 42], 'Route endpoints failed.')
    primary = secondary = stamp = turns = 0
    ladder_counts = [0, 0]
    old_direction = None
    for (r0, c0, _), (r, c, ladder) in zip(route, route[1:]):
        dr, dc = r-r0, c-c0
        check(ladder in (0, 1) and (dr, dc) in ((0, 1+2*ladder), (1+2*ladder, 0)), 'Bad move.')
        direction = int(dr != 0)
        if ladder:
            check(int(grid[r0, c0]) & (16 << direction), 'Missing ladder at departure cell.')
            ladder_counts[direction] += 1
        turns += old_direction is not None and direction != old_direction
        old_direction = direction
        cell = int(grid[r, c])
        primary += cell % 16+4*ladder
        secondary += ((131*r+197*c+53*cell) ^ ((r+1)*(c+1))) % 997
        stamp += (((r+1)*(c+1)) ^ cell) % 11
    check(ladder_counts == [4, 6] and turns == 22 and stamp % 11 == 5, 'Route constraints failed.')
    register_bytes = decrypt(spec['sealed'], material)
    check(register_bytes == (out/'register_compact.json').read_bytes(), 'Register envelope differs.')
    register = json.loads(register_bytes)
    witness = json.loads((out/'register_solution.json').read_text())
    z = witness['z']
    p, step = 2**61-1, 2**37
    check(len(z) == 6 and all(0 <= v < p for v in z), 'Invalid register witness.')
    bad, predictions = [], []
    for i, q in enumerate(register['observed'], 1):
        residue = 0
        for j in range(6):
            digest = hashlib.sha256(encode([i, route[i], j])).digest()
            t = 1+int.from_bytes(digest[:8], 'big') % (p-1)
            residue += t*z[j]
        prediction = (residue % p)//step
        predictions.append(prediction)
        if prediction != q:
            bad.append(i)
    check(len(bad) == 2 and bad == witness['outliers_1_based'], 'Wrong register outliers.')
    flag = decrypt(register['sealed'], encode(z))
    check((out/'flag.txt').read_bytes().rstrip(b'\n') == flag, 'Saved flag differs.')
    report = {'raw_png_decoder': 'Independent PNG unfilter; no Pillow and no solver import',
              'png_sha256': hashlib.sha256(data).hexdigest(), 'frames_decoded': len(frames),
              'chunk_crcs_verified': crcs, 'shards_verified': 2,
              'projection_labels_verified': len(observed), 'all_44_completed_views_verified': True,
              'anchors_verified': count, 'map_total': total,
              'route': {'points': len(route), 'primary': primary, 'secondary': secondary,
                        'right_ladders': ladder_counts[0], 'down_ladders': ladder_counts[1],
                        'turns': turns, 'stamp_modulo_11': stamp % 11},
              'route_optimality': 'Checked separately by full solver and reference C++ DP',
              'register_matches': 36-len(bad), 'outliers_1_based': bad,
              'route_envelope_sha256': hashlib.sha256(register_bytes).hexdigest(),
              'flag': flag.decode('ascii'), 'flag_sha256': hashlib.sha256(flag).hexdigest(),
              'all_checks_passed': True, 'submission_server_contacted': False}
    (out/'independent_verification.json').write_text(json.dumps(report, indent=2)+'\n')
    print(json.dumps(report, indent=2))


if __name__ == '__main__':
    main()
```
