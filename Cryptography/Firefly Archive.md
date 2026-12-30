# Firefly Archive

## Result and scope

**The supplied challenge is solvable offline from `firefly-archive.zip`.**

```text
BYPASS_CTF{second_order_descent_7497eb5d25611640406119fd7a02f154}
```

This is a cryptographically authenticated recovery, not a flag guess: the derived key reproduces the supplied HMAC-SHA256 exactly. The recovered local geometry also reproduces all **702 moments** from the two archives, and all **21 points and tangent slopes** match after coordinate recovery.

No scoreboard submission was performed. “Solved” here means that the supplied artifact yields this flag and all the checks documented below pass.

The ZIP's `jet_spec.py` calls the construction **“Palimpsest: The Jet Switch.”** This write-up uses *Firefly Archive* as the delivery name corresponding to `firefly-archive.zip`.

## 1. Files, parameters, and the actual secret

The supplied ZIP contains only:

| File | Purpose |
|---|---|
| `challenge.py` | Builds the geometry, changes the coordinate chart, and encodes the two archives. |
| `jet_spec.py` | Defines exact field arithmetic and flag encryption/authentication. |
| `instance.json` | The actual `vellum`, `glass`, and `seal` data. |

Input ZIP SHA-256:

```text
ee0635b8611ddc80c011ca1e69eb2efab42229311f647c6f236d70adbdd50ecc
```

`instance.json` SHA-256:

```text
49a5573d9956ff9cd0bc08092350673b75b2b2c9b72bc52ca18986d7f479419c
```

The generator establishes these parameters:

```python
P = 2147483647
DEGREE = 25
LINES = 7
POINTS = LINES * (LINES - 1) // 2   # 21
```

Arithmetic takes place in

\[
K=\mathbb F_p[i],\qquad i^2=-1,\qquad p=2147483647.
\]

Represent `a + b*i` by the pair `(a,b)`, reducing both components modulo `p`. Conjugation is `(a,b) -> (a,-b mod p)`. These are finite-field values, not floating-point complex numbers.

The original configuration consists of seven lines: three conjugate pairs and one line defined over \(\mathbb F_p\). Their 21 distinct pairwise intersections form the support. Each point lies on exactly two lines; each line contains six support points.

At each point, an archive uses a second-order local curve:

\[
x(t)=x+t,\qquad y(t)=y+m t+c t^2\pmod {t^3}.
\]

The tuple `(x,y,m,c)` is the **jet**. The two recordings start with the same position `(x,y)` and slope `m`, but different curvature coefficients `c_A` and `c_B`.

The key records are:

```python
(x, y, c_B_in_A_coordinates - c_A)
```

for **all 21 points**.

**Source inconsistency to avoid:** `key_for()` has a stale docstring saying “15 intersections.” The executable constants and `generate()` use seven lines and therefore **21** intersections. The solver uses 21, and the authenticated result confirms that choice.

The two JSON arrays are weighted algebraic encodings of jets. They are not encrypted ZIP entries, and subtracting their coefficient arrays is not the intended attack. Only `seal` is the final flag ciphertext and MAC.

## 2. Undo the multinomial scaling

Each archive contains all 351 pairs `(a,b)` with `a+b <= 25`. The order is shuffled.

The generator stores:

\[
C_{a,b}=\binom{25}{a}\binom{25-a}{b}M_{a,b}\pmod p.
\]

Recover the actual moments by modular division:

\[
M_{a,b}=C_{a,b}
\left(\binom{25}{a}\binom{25-a}{b}\right)^{-1}\pmod p.
\]

```python
moments[a, b] = coefficient * pow(
    math.comb(25, a) * math.comb(25 - a, b), -1, P
) % P
```

Store moments by their exponent pair, never by JSON row position.

For a polynomial `g`, each jet contributes the functional

\[
\ell_j(g)=w_{j,0}[t^0]g(x_j(t),y_j(t))
+w_{j,1}[t^1]g(x_j(t),y_j(t))
+w_{j,2}[t^2]g(x_j(t),y_j(t)).
\]

The global moment is \(M_{a,b}=\sum_j\ell_j(x^a y^b)\). The generator chooses independent random weights for each archive, with every `w2` nonzero. Conjugate jets and weights make the published moments descend to \(\mathbb F_p\).

## 3. Recover the hidden 63-dimensional algebra

### 3.1 Build the moment matrix

List the 91 monomials of total degree at most 12:

\[
\mathcal M_{12}=\{x^a y^b:a+b\le12\}.
\]

Construct

\[
H_{(a,b),(c,d)}=M_{a+c,b+d}.
\]

This is a `91 x 91` matrix over \(\mathbb F_p\), using moments only through degree 24. Its rank is **63 for each archive**.

Why 63? Each of the 21 jets has local algebra \(K[t]/(t^3)\), of dimension three. The local pairing in the basis `1,t,t²` has matrix

\[
\begin{pmatrix}
w_0&w_1&w_2\\
w_1&w_2&0\\
w_2&0&0
\end{pmatrix},
\]

whose determinant is \(-w_2^3\ne0\). The observed moment rank confirms that the selected degree range captures all \(21\cdot3=63\) dimensions.

### 3.2 Recover multiplication by x and y

Select 63 independent columns of `H` by exact modular row reduction. Use their associated monomials as basis \(B\), and form the invertible principal submatrix \(H_B\).

For basis monomials \(b_r=x^{a_r}y^{b_r}\) and \(b_s=x^{a_s}y^{b_s}\), form

\[
(H_x)_{r,s}=M_{a_r+a_s+1,b_r+b_s},
\qquad
(H_y)_{r,s}=M_{a_r+a_s,b_r+b_s+1}.
\]

The highest required total degree is exactly **25**, which is available.

The multiplication matrices are

\[
X=H_B^{-1}H_x,\qquad Y=H_B^{-1}H_y.
\]

Use modular Gaussian elimination, not real-valued numerical linear algebra.

### 3.3 Convert to a univariate representation

Let `e` be the basis vector of the constant polynomial `1`. Build the Krylov matrix

\[
C=[e,Xe,X^2e,\ldots,X^{62}e].
\]

The generator makes all 21 x-coordinates distinct, while locally `x=x_j+t`, so x generates all three local coefficients. In this instance, `C` is invertible.

Solve

\[
Cq=X^{63}e,\qquad Cf=Ye.
\]

Then

\[
Q(T)=T^{63}-\sum_{k=0}^{62}q_kT^k,
\qquad
F(T)=\sum_{k=0}^{62}f_kT^k
\]

give the algebra relations `Q(x)=0` and `y=F(x)`.

For **both** archives, factoring `Q` over \(\mathbb F_p\) gives:

- Three distinct linear factors, each with multiplicity three.
- Nine distinct irreducible quadratic factors, each with multiplicity three.

This accounts for all 63 dimensions and 21 geometric points: three rational points and nine conjugate pairs.

### 3.4 Recover each jet

Split quadratic factors in \(K=\mathbb F_p[i]\). For a quadratic \(aT^2+bT+c\), use the discriminant \(d=b^2-4ac\) and roots

\[
\frac{-b\pm\sqrt d}{2a}.
\]

Because \(p\equiv3\pmod4\), a square in \(\mathbb F_p\) has a square root via exponentiation by `(p+1)//4`. For a nonsquare `d`, compute a square root of `-d` and multiply by `i`.

For every root \(x_j\), evaluate

\[
y_j=F(x_j),\qquad
m_j=F'(x_j),\qquad
c_j=\tfrac12F''(x_j).
\]

**The factor one-half matters:** the source stores the coefficient of `t²`, not the full second derivative.

This recovers 21 complete jets from `vellum` and another 21 from `glass`.

## 4. Independently verify the recovered jets

Before attempting alignment, recover the random weights and reproduce every moment.

For the monomial \(x^a y^b\), the three local coefficients are

\[
v_0=x^a y^b,
\]

\[
v_1=a x^{a-1}y^b+b m x^a y^{b-1},
\]

\[
v_2=
\binom a2 x^{a-2}y^b
+abm x^{a-1}y^{b-1}
+\binom b2 m^2x^a y^{b-2}
+bc x^a y^{b-1}.
\]

Terms with an invalid exponent are omitted.

For a conjugate pair, with `w=u+v*i` and coefficient `z=r+s*i`, the combined contribution is

\[
wz+\overline{wz}=2(ur-vs).
\]

Thus the unknown weights can be solved using an ordinary linear system over \(\mathbb F_p\): three unknowns per rational point and six per conjugate pair, for **63 unknowns** total.

Solve against all 351 moment equations for each archive. The solver checks that all equations hold, that all top weights remain nonzero, and that every jet has its conjugate partner.

Result: **351/351 moments matched for `vellum`, and 351/351 for `glass`.**

## 5. Undo the quadratic coordinate switch

### 5.1 Identify the map used by the generator

The second archive is transformed by

\[
T=L\circ C\circ R,
\]

where `L` and `R` are invertible projective linear maps defined over \(\mathbb F_p\), and

\[
C[X:Y:Z]=[YZ:XZ:XY].
\]

In affine coordinates this is `(x,y) -> (1/x,1/y)` where defined.

The inverse is another quadratic map:

\[
T^{-1}=R^{-1}\circ C\circ L^{-1}.
\]

Write its homogeneous coordinate polynomials as `Q1,Q2,Q3`. An original line

\[
aX+bY+cZ=0
\]

becomes a conic

\[
aQ_1+bQ_2+cQ_3=0
\]

in the glass chart.

Therefore the seven images of the original lines are conics, each through six recovered glass points. Their coefficient vectors lie in a common **three-dimensional space of quadratic forms**.

This is the crucial geometric shortcut: recover a basis of that space rather than trying to guess the original random matrices.

### 5.2 Find the rational six-point conic

A conic uses the basis

```text
[x², x*y, y², x, y, 1].
```

The real line in the original arrangement becomes a rational conic passing through three conjugate point pairs.

There are only

\[
\binom93=84
\]

possible triples of pairs.

For each triple, use the real and imaginary parts of the conic evaluation at one point in each pair. That gives six homogeneous equations over \(\mathbb F_p\) in six coefficients.

A rank-five system gives a candidate conic. Keep it only if it vanishes at exactly six of the 21 points.

In this instance, the correct rational conic is found after **17 trials**.

### 5.3 Find a non-rational conic

Fix one of the three rational support points. It is the intersection of a conjugate pair of non-rational image conics.

Each such conic contains that fixed point and five non-rational support points, but no complete non-rational conjugate pair. Select four non-rational points without taking both members of any conjugate pair, add the fixed point, and solve the five homogeneous conic equations over \(K\).

Require a one-dimensional nullspace and exactly six incidences.

There are at most

\[
\binom94 2^4=2016
\]

such candidates. The supplied instance finds a valid conic after **1,554 trials**.

Let the recovered rational conic be `q0`, and the non-rational one be `q`. Then

```text
q0, Re(q), Im(q)
```

form a rational basis of the three-dimensional conic space; the solver checks its rank.

### 5.4 Use the conic space as an inverse map

Any basis of the recovered conic space differs from the true inverse coordinates by an invertible `3 x 3` linear combination. Evaluating that basis therefore removes the quadratic switch **up to a projective linear map**.

Do not simply use one recovered six-point conic as the denominator: it vanishes at six support points. Choose an invertible generic combination whose denominator and x-direction are nonzero at all recovered jets.

The solver tries the mixing rows

```text
[1, 2, 4]
[1, 3, 9]
[1, 1, 1]
```

and shifts the parameters if necessary. The first choice works here.

With the monomial order `[x², x*y, y², x, y, 1]`, the resulting inverse quadratic matrix is:

```text
[
  [419757442, 1918481315, 1670895758, 1210898587, 676221855, 3],
  [1777314297, 1408767472, 1798759025, 843446624, 921720443, 4],
  [674594452, 1331030019, 1729578880, 979797337, 1302614425, 2],
]
```

Each row gives a quadratic polynomial. Divide the first two row evaluations by the third to obtain affine coordinates.

### 5.5 Transform the full jets, not just their points

Carry every map through order `t²`, using truncated series arithmetic. If the output coordinates expand as

\[
X(t)=X_0+X_1t+X_2t^2,\qquad
Y(t)=Y_0+Y_1t+Y_2t^2,
\]

then the new jet is

\[
\left(
X_0,\,
Y_0,\,
\frac{Y_1}{X_1},\,
\frac{Y_2-(Y_1/X_1)X_2}{X_1^2}
\right).
\]

The last expression accounts for reparametrizing the curve by its new x-coordinate. Transforming curvature as a simple scalar, or subtracting curvatures before this step, gives the wrong key.

## 6. Recover the remaining projective alignment

Find lines through pairs of support points and retain the ones containing six points. Both `vellum` and the repaired `glass` now yield:

```text
7 lines
6 support points per line
2 lines through each support point
```

Their line arrangements each have one rational line and three conjugate pairs.

A projectivity defined over \(\mathbb F_p\) must preserve these conjugation orbits. That reduces possible line correspondences to

\[
3!\cdot2^3=48,
\]

rather than arbitrary permutations.

For each correspondence, use four lines in general position to determine a projectivity of their dual coefficient vectors. Test it against all seven lines.

If `D` maps repaired-glass line coefficients to vellum line coefficients, the corresponding point-coordinate matrix is

\[
M=D^{-T}.
\]

Exactly **one** of the 48 correspondences works.

Normalized to make its first entry 1, the point matrix is:

```text
[
  [1, 827559352, 895855501],
  [619930958, 635223315, 944280860],
  [1642568754, 643755626, 1853910941],
]
```

Transform the repaired glass jets with this matrix. All **21 positions and all 21 slopes** now match the original vellum jets exactly.

The original random `L` and `R` need not be recovered individually. Their relevant combined inverse action has been recovered.

## 7. Recover the curvature differences and key

Pair jets by their now-identical `(x,y)` coordinates, and compute

```python
delta = glass_curvature_in_vellum_chart - vellum_curvature
```

The sign is **B minus A**.

Sort records by

```python
(row[0].pair(), row[1].pair())
```

That is lexicographic order on `((x.a,x.b),(y.a,y.b))`.

For each row, serialize `x`, then `y`, then `delta`; serialize each field element as two unsigned 32-bit big-endian integers:

```python
raw = b"".join(
    struct.pack(">II", value.a, value.b)
    for row in sorted_records
    for value in row
)
```

The canonical input contains **21 × 3 × 8 = 504 bytes**.

SHA-256 of those 504 bytes, before the key domain prefix:

```text
068c0d593b5b163430522d22645bad6d6662965d2c300018f8cc8105ea40dd9e
```

Derive the key:

```python
key = hashlib.sha256(b"jet-switch/v1/key/" + raw).digest()
```

Recovered key:

```text
0149193f1aecd519cf0e93eacdb5a986cfa1bd6d4a225a251b779dd5e7a31a7f
```

### Canonical records

Each pair below represents `a+b*i` in the specified field. These are all the records, in serialization order.

| # | x = (a,b) | y = (a,b) | delta = (a,b) |
|---:|---|---|---|
| 1 | (517268593, 444418620) | (1979115633, 652241432) | (1776793826, 93817653) |
| 2 | (517268593, 1703065027) | (1979115633, 1495242215) | (1776793826, 2053665994) |
| 3 | (568490216, 326170134) | (619748413, 1551472858) | (609587214, 1342505198) |
| 4 | (568490216, 1821313513) | (619748413, 596010789) | (609587214, 804978449) |
| 5 | (621312943, 495688253) | (1495139918, 1010751029) | (1724411295, 104276916) |
| 6 | (621312943, 1651795394) | (1495139918, 1136732618) | (1724411295, 2043206731) |
| 7 | (651203927, 0) | (1776629185, 0) | (1824851969, 0) |
| 8 | (782270767, 433518802) | (991680957, 345664833) | (1902861846, 1072232421) |
| 9 | (782270767, 1713964845) | (991680957, 1801818814) | (1902861846, 1075251226) |
| 10 | (916869722, 912060001) | (775217871, 273711110) | (95840014, 675854473) |
| 11 | (916869722, 1235423646) | (775217871, 1873772537) | (95840014, 1471629174) |
| 12 | (1178383708, 382952063) | (53121418, 1323418597) | (1833678806, 985905645) |
| 13 | (1178383708, 1764531584) | (53121418, 824065050) | (1833678806, 1161578002) |
| 14 | (1285055371, 889875690) | (595605708, 2083828564) | (608466345, 1596016246) |
| 15 | (1285055371, 1257607957) | (595605708, 63655083) | (608466345, 551467401) |
| 16 | (1297970489, 0) | (868728998, 0) | (1072259388, 0) |
| 17 | (1327297387, 287360374) | (283127752, 1527407395) | (583246627, 63039017) |
| 18 | (1327297387, 1860123273) | (283127752, 620076252) | (583246627, 2084444630) |
| 19 | (1775131817, 439251044) | (239016413, 1093884757) | (1801400402, 1688182000) |
| 20 | (1775131817, 1708232603) | (239016413, 1053598890) | (1801400402, 459301647) |
| 21 | (1819940083, 0) | (464264250, 0) | (1085537127, 0) |

## 8. Authenticate before accepting the flag

Decode the ciphertext and MAC from `seal` and compute:

```python
calculated_mac = hmac.digest(
    key,
    b"jet-switch/v1/mac/" + ciphertext,
    "sha256",
)
assert hmac.compare_digest(calculated_mac, expected_mac)
```

Expected and recovered MAC:

```text
8ed4563691494f1254840ada8053a8c1d1be89de9cdc0c4580ce944988605c98
```

Only after that check, derive the pad and decrypt:

```python
pad = hashlib.shake_256(
    b"jet-switch/v1/pad/" + key
).digest(len(ciphertext))

flag = bytes(c ^ p for c, p in zip(ciphertext, pad))
```

The 65-byte plaintext is:

```text
BYPASS_CTF{second_order_descent_7497eb5d25611640406119fd7a02f154}
```

The solver also checks exact ciphertext reproduction, rejects a one-bit ciphertext modification, and rejects using the reversed curvature difference.

## 9. Verification results

| Check | Result |
|---|---:|
| Published moments per archive | 351 |
| Moment-matrix size per archive | 91 × 91 |
| Moment-matrix rank per archive | 63 |
| Jets recovered per archive | 21 |
| Rational points per archive | 3 |
| Conjugate point pairs per archive | 9 |
| Moments independently reconstructed | 702 / 702 |
| Nonzero top weights | 42 / 42 |
| Original lines recovered | 7 |
| Image conics recovered and checked | 7 |
| Support points on each line/conic | 6 |
| Conjugation-compatible alignments tested | 48 |
| Valid alignments | 1 |
| Aligned point matches | 21 / 21 |
| Aligned tangent matches | 21 / 21 |
| Canonical records | 21 |
| Canonical serialized length | 504 bytes |
| HMAC-SHA256 verification | Passed |
| Exact ciphertext reproduction | Passed |
| Tampered ciphertext rejection | Passed |
| Reversed-difference rejection | Passed |
| Scoreboard acceptance | Not tested |

A fresh process ran the standalone script directly against the original ZIP, using no cached answers or recovered constants. The script also passed three unrelated synthetic instances generated with the provided source using seeds **7, 42, and 2026**. Their flags are explicitly self-test values, not additional challenge answers.

The measured solve phase for the original archive was approximately **1.44 seconds**, after dependency imports, under a **1,024 MiB address-space limit**. Reported peak process RSS was approximately **177.3 MiB**. These figures describe the completed solver in the analysis environment, not solver-development time or a runtime guarantee on other systems.

## 10. Reproduce from the ZIP

Use Python **3.11 or newer**. The successful run used Python 3.13.5, NumPy 2.3.5, and SymPy 1.14.0.

Save this requirements file:

```text
numpy==2.3.5
sympy==1.14.0
```

Then run:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt

python3 solve.py firefly-archive.zip \
    --output recovered \
    --memory-mib 1024
```

The solver also accepts an extracted `instance.json`:

```bash
python3 solve.py instance.json --output recovered --memory-mib 1024
```

Dependency installation can require network access. Once dependencies are present, solving is entirely offline. The solver does **not** import or execute the supplied `challenge.py` or `jet_spec.py`; it reads only the instance data and implements the public arithmetic itself.

The address-space cap uses Unix `resource.RLIMIT_AS`. On platforms without that facility the solver warns rather than pretending to enforce the cap. `--memory-mib 0` disables the cap.

Expected terminal output:

```text
[1/6] Recovering both length-63 moment algebras
[2/6] Reconstructing independent weights; checking all 702 moments
[3/6] Recovering the inverse quadratic map from six-point conics
[4/6] Testing all 48 conjugation-compatible line alignments
[5/6] Serializing 21 curvature differences and checking the HMAC
[6/6] All checks passed
BYPASS_CTF{second_order_descent_7497eb5d25611640406119fd7a02f154}
Verification: recovered/evidence/verification.json
```

### Generated evidence

| Path | Contents |
|---|---|
| `recovered/flag.txt` | Authenticated plaintext flag. |
| `recovered/evidence/verification.json` | Input hashes, counts, key, MAC, verification outcomes, and runtime. |
| `recovered/evidence/algebra.json` | Both annihilating polynomials, univariate y-polynomials, factorizations, and monomial bases. |
| `recovered/evidence/jets.json` | Both recovered jet sets, aligned glass jets, and recovered random weights. |
| `recovered/evidence/geometry.json` | Quadratic inverse, final projectivity, lines, seven conics, and incidences. |
| `recovered/evidence/records.json` | All 21 sorted key records. |
| `recovered/evidence/records.bin` | Exact 504-byte canonical key input. |

### Extract the solver from this Markdown alone

The complete solver is embedded below. This extraction command makes the Markdown independently usable:

````bash
python3 - <<'PY'
from pathlib import Path
text = Path("Firefly_Archive_Writeup.md").read_text(encoding="utf-8")
block = text.split("<!-- BEGIN STANDALONE SOLVER -->", 1)[1]
code = block.split("```python\n", 1)[1].split("\n```", 1)[0]
Path("solve.py").write_text(code + "\n", encoding="utf-8")
Path("requirements.txt").write_text(
    "numpy==2.3.5\nsympy==1.14.0\n", encoding="utf-8"
)
print("Wrote solve.py and requirements.txt")
PY
````

## 11. Failure modes worth checking

**Do not subtract raw coefficient arrays.** Their ordering is shuffled, their weights are independent, and their charts differ.

**Do not use floating-point roots or Gaussian elimination.** All operations are exact in a large finite field; approximate numerics do not preserve the construction.

**Do not use ordinary int64 matrix multiplication without controlling overflow.** Individual modular products fit in signed 64-bit integers, but sums of many products do not. The solver uses Python integer accumulation for matrix products.

**Do not assume the two charts differ only by a homography.** The quadratic Cremona layer must be removed first.

**Do not choose a recovered six-point conic directly as an affine denominator.** It is zero at its six incidence points. Mix the conic basis first and check all transformed jets.

**Do not discard slopes and curvatures during coordinate transformations.** The second-order reparametrization is essential.

**Do not confuse `c` with `y''`.** In this source, `c=y''/2`.

**Do not use 15 records, change the sign, or serialize little-endian values.** Those contradict the executable source and fail the HMAC.

**Do not treat ciphertext re-encryption alone as independent authentication.** The decisive cryptographic check is the supplied HMAC, supported here by complete moment and geometric verification.

## 12. Complete standalone Python solver

This script computes the support, weights, coordinate maps, records, and flag from the input data. It contains no hardcoded recovered flag, key, support coordinates, or matrix solutions.

<!-- BEGIN STANDALONE SOLVER -->
```python
#!/usr/bin/env python3
"""Solve the supplied jet-switch-1 archive without importing challenge code.

Usage:
    python3 solve.py firefly-archive.zip --output recovered --memory-mib 1024
    python3 solve.py instance.json --output recovered

Requires Python >= 3.11, NumPy, and SymPy. All field computations are exact.
"""
from __future__ import annotations

import argparse
from dataclasses import dataclass
import hashlib
import hmac
import itertools
import json
import math
import os
from pathlib import Path
import struct
import sys
import time
import warnings
import zipfile

P = 2147483647
DEGREE = 25
POINTS = 21
LENGTH = 3 * POINTS

# Imported by main(), after limiting BLAS thread counts and address space.
np = None
sp = None


def require(condition, message):
    if not condition:
        raise ValueError(message)


@dataclass(frozen=True, slots=True)
class K:
    """a + b*i over F_p, with i^2 = -1 (not floating-point complex numbers)."""
    a: int = 0
    b: int = 0

    def __post_init__(self):
        object.__setattr__(self, "a", int(self.a) % P)
        object.__setattr__(self, "b", int(self.b) % P)

    @staticmethod
    def coerce(value):
        return value if isinstance(value, K) else K(value)

    def __bool__(self):
        return bool(self.a or self.b)

    def __add__(self, other):
        other = K.coerce(other)
        return K(self.a + other.a, self.b + other.b)

    __radd__ = __add__

    def __neg__(self):
        return K(-self.a, -self.b)

    def __sub__(self, other):
        return self + (-K.coerce(other))

    def __rsub__(self, other):
        return K.coerce(other) - self

    def __mul__(self, other):
        other = K.coerce(other)
        return K(self.a * other.a - self.b * other.b,
                 self.a * other.b + self.b * other.a)

    __rmul__ = __mul__

    def conjugate(self):
        return K(self.a, -self.b)

    def inverse(self):
        inv = pow((self.a * self.a + self.b * self.b) % P, -1, P)
        return K(self.a * inv, -self.b * inv)

    def __truediv__(self, other):
        return self * K.coerce(other).inverse()

    def __rtruediv__(self, other):
        return K.coerce(other) * self.inverse()

    def pair(self):
        return self.a, self.b


ZERO, ONE = K(), K(1)


def monomials(degree):
    return [(a, total - a) for total in range(degree + 1)
            for a in range(total + 1)]


def rref_p(matrix, limit=None):
    """Reduced row echelon form over F_p; optionally pivot only first limit columns."""
    a = np.array(matrix, dtype=np.int64).copy()
    require(a.ndim == 2, "Expected a matrix")
    m, n = a.shape
    limit = n if limit is None else limit
    pivots = []
    r = 0
    for c in range(limit):
        ids = np.flatnonzero(a[r:, c])
        if not len(ids):
            continue
        j = r + int(ids[0])
        if j != r:
            a[[r, j]] = a[[j, r]]
        a[r] = (a[r] * pow(int(a[r, c]), -1, P)) % P
        factors = a[:, c].copy()
        factors[r] = 0
        # Each entry has only one product, bounded by (P-1)^2 < 2^62.
        a = (a - factors[:, None] * a[r][None, :]) % P
        pivots.append(c)
        r += 1
        if r == m:
            break
    return a, pivots


def solve_p(a, b):
    """Solve A X = B exactly, including overdetermined consistency checks."""
    a = np.array(a, dtype=np.int64)
    b = np.array(b, dtype=np.int64)
    if b.ndim == 1:
        b = b[:, None]
    r, pivots = rref_p(np.concatenate([a, b], axis=1), a.shape[1])
    require(pivots == list(range(a.shape[1])), "Singular linear system")
    require(not r[a.shape[1]:, a.shape[1]:].any(),
            "Inconsistent overdetermined linear system")
    return r[:a.shape[1], a.shape[1]:]


def mul_p(a, b):
    # Dot products sum many products. Python integers prevent int64 overflow.
    result = np.asarray(a, dtype=object) @ np.asarray(b, dtype=object)
    return np.asarray(result % P, dtype=np.int64)


def rref_k(matrix, limit=None):
    a = [[K.coerce(v) for v in row] for row in matrix]
    m, n = len(a), len(a[0])
    limit = n if limit is None else limit
    pivots = []
    r = 0
    for c in range(limit):
        j = next((j for j in range(r, m) if a[j][c]), None)
        if j is None:
            continue
        a[r], a[j] = a[j], a[r]
        inv = a[r][c].inverse()
        a[r] = [v * inv for v in a[r]]
        for j in range(m):
            if j != r and a[j][c]:
                factor = a[j][c]
                a[j] = [v - factor * w for v, w in zip(a[j], a[r])]
        pivots.append(c)
        r += 1
        if r == m:
            break
    return a, pivots


def null_k(matrix):
    r, pivots = rref_k(matrix)
    n = len(r[0])
    result = []
    for free in range(n):
        if free not in pivots:
            v = [ZERO] * n
            v[free] = ONE
            for i, col in enumerate(pivots):
                v[col] = -r[i][free]
            result.append(v)
    return result


def dot(a, b):
    return sum((x * y for x, y in zip(a, b)), ZERO)


def transpose(matrix):
    return [list(col) for col in zip(*matrix)]


def multiply(a, b):
    return [[dot(row, col) for col in zip(*b)] for row in a]


def matvec(matrix, vector):
    return [dot(row, vector) for row in matrix]


def inverse(matrix):
    n = len(matrix)
    augmented = [list(row) + [K(int(i == j)) for j in range(n)]
                 for i, row in enumerate(matrix)]
    r, pivots = rref_k(augmented, n)
    require(len(pivots) == n, "Singular extension-field matrix")
    return [row[n:] for row in r]


def normalize(vector):
    first = next((v for v in vector if v), None)
    require(first is not None, "Zero homogeneous vector")
    scale = first.inverse()
    return tuple(v * scale for v in vector)


def cross(a, b):
    return (a[1] * b[2] - a[2] * b[1],
            a[2] * b[0] - a[0] * b[2],
            a[0] * b[1] - a[1] * b[0])


def series_product(a, b):
    return (a[0] * b[0],
            a[0] * b[1] + a[1] * b[0],
            a[0] * b[2] + a[1] * b[1] + a[2] * b[0])


def series_divide(n, d):
    a = n[0] / d[0]
    b = (n[1] - a * d[1]) / d[0]
    c = (n[2] - a * d[2] - b * d[1]) / d[0]
    return a, b, c


def transform_jet(jet, matrix):
    x, y, slope, curve = jet
    vectors = ((x, y, ONE), (ONE, slope, ZERO), (ZERO, curve, ZERO))
    u, v, w = transpose([matvec(matrix, direction) for direction in vectors])
    x0, x1, x2 = series_divide(u, w)
    y0, y1, y2 = series_divide(v, w)
    slope2 = y1 / x1
    return x0, y0, slope2, (y2 - slope2 * x2) / (x1 * x1)


def transform_quadratic_jet(jet, matrix):
    x, y, slope, curve = jet
    u, v = (x, ONE, ZERO), (y, slope, curve)
    terms = (series_product(u, u), series_product(u, v), series_product(v, v),
             u, v, (ONE, ZERO, ZERO))
    nx, ny, den = [
        tuple(sum((a * term[d] for a, term in zip(row, terms)), ZERO)
              for d in range(3))
        for row in matrix
    ]
    x0, x1, x2 = series_divide(nx, den)
    y0, y1, y2 = series_divide(ny, den)
    slope2 = y1 / x1
    return x0, y0, slope2, (y2 - slope2 * x2) / (x1 * x1)


def moments(archive):
    require(len(archive) == 351, "Expected all 351 degree-at-most-25 moments")
    result = {}
    for a, b, value in archive:
        require(isinstance(a, int) and isinstance(b, int) and
                a >= 0 and b >= 0 and a + b <= DEGREE, "Invalid exponent")
        require((a, b) not in result, "Duplicate moment")
        require(isinstance(value, int) and 0 <= value < P, "Invalid coefficient")
        multinomial = math.comb(DEGREE, a) * math.comb(DEGREE - a, b)
        result[a, b] = value * pow(multinomial, -1, P) % P
    require(set(result) == set(monomials(DEGREE)), "Missing moments")
    return result


def polynomial_value(coefficients, x):
    result = ZERO
    for coefficient in reversed(coefficients):
        result = result * x + int(coefficient)
    return result


def extract_jets(archive):
    """Hankel algebra -> multiplication operators -> length-three local jets."""
    mom = moments(archive)
    mons = monomials(12)
    h = np.array([[mom[a + c, b + d] for c, d in mons]
                  for a, b in mons], dtype=np.int64)
    _, pivots = rref_p(h)
    require(len(pivots) == LENGTH, "Unexpected moment-matrix rank")
    basis = [mons[i] for i in pivots]
    h0 = h[np.ix_(pivots, pivots)]
    hx = [[mom[a + c + 1, b + d] for c, d in basis] for a, b in basis]
    hy = [[mom[a + c, b + d + 1] for c, d in basis] for a, b in basis]
    operators = solve_p(h0, np.column_stack([hx, hy]))
    mx, my = operators[:, :LENGTH], operators[:, LENGTH:]
    e = np.zeros(LENGTH, dtype=np.int64)
    e[basis.index((0, 0))] = 1
    columns, u = [], e
    for _ in range(LENGTH):
        columns.append(u)
        u = mul_p(mx, u)
    krylov = np.column_stack(columns)
    result = solve_p(krylov, np.column_stack([u, mul_p(my, e)]))
    q = [int(-v % P) for v in result[:, 0]] + [1]
    f = [int(v) for v in result[:, 1]]

    t = sp.Symbol("t")
    polynomial = sp.Poly.from_list(list(reversed(q)), t, modulus=P)
    factors = sp.factor_list(polynomial)[1]
    roots = []
    factor_info = []
    for factor, multiplicity in factors:
        degree = factor.degree()
        require(multiplicity == 3 and degree in (1, 2),
                "Unexpected support factor or multiplicity")
        cs = [int(v) % P for v in factor.all_coeffs()]
        factor_info.append({"degree": degree, "multiplicity": multiplicity,
                            "coefficients_descending": cs})
        if degree == 1:
            roots.append(K(-cs[1] * pow(cs[0], -1, P)))
        else:
            a, b, c = cs
            discriminant = (b * b - 4 * a * c) % P
            if pow(discriminant, (P - 1) // 2, P) == 1:
                root = K(pow(discriminant, (P + 1) // 4, P))
            else:
                root = K(0, pow(-discriminant % P, (P + 1) // 4, P))
            require(root * root == K(discriminant), "Bad quadratic square root")
            roots.extend([(K(-b) + root) / (2 * a),
                          (K(-b) - root) / (2 * a)])
    require(len(roots) == POINTS and len(set(roots)) == POINTS,
            "Incorrect number of distinct support points")
    f1 = [i * f[i] % P for i in range(1, len(f))]
    f2 = [i * (i - 1) // 2 * f[i] % P for i in range(2, len(f))]
    jets = sorted([(x, polynomial_value(f, x), polynomial_value(f1, x),
                    polynomial_value(f2, x)) for x in roots],
                  key=lambda jet: jet[0].pair())
    data = {"hankel_dimension": len(mons), "rank": len(pivots),
            "basis_monomials": basis, "annihilator_coefficients_ascending": q,
            "y_polynomial_coefficients_ascending": f, "factors": factor_info}
    return jets, data


def conjugation_points(jets):
    pts = [j[:2] for j in jets]
    partners = {i: pts.index(tuple(v.conjugate() for v in point))
                for i, point in enumerate(pts)}
    for i, j in partners.items():
        require(tuple(v.conjugate() for v in jets[i]) == jets[j],
                "Jets are not closed under conjugation")
    fixed = [i for i, j in partners.items() if i == j]
    pairs = [(i, j) for i, j in partners.items() if i < j]
    require(len(fixed) == 3 and len(pairs) == 9, "Unexpected Galois orbit sizes")
    return partners, fixed, pairs


def verify_moments(archive, jets):
    """Recover the independent random weights and check every supplied moment."""
    mom = moments(archive)
    mons = monomials(DEGREE)
    _, fixed, pairs = conjugation_points(jets)
    coefficients = {}
    for i in fixed + [i for i, _ in pairs]:
        x, y, m, c = jets[i]
        xp, yp = [ONE], [ONE]
        for _ in range(DEGREE):
            xp.append(xp[-1] * x)
            yp.append(yp[-1] * y)
        vals = []
        for a, b in mons:
            v0, v1, v2 = xp[a] * yp[b], ZERO, ZERO
            if a:
                v1 += a * xp[a - 1] * yp[b]
            if b:
                v1 += b * m * xp[a] * yp[b - 1]
                v2 += b * c * xp[a] * yp[b - 1]
            if a >= 2:
                v2 += math.comb(a, 2) * xp[a - 2] * yp[b]
            if a and b:
                v2 += a * b * m * xp[a - 1] * yp[b - 1]
            if b >= 2:
                v2 += math.comb(b, 2) * (m * m) * xp[a] * yp[b - 2]
            vals.append((v0, v1, v2))
        coefficients[i] = vals

    design = []
    for k in range(len(mons)):
        row = []
        for i in fixed:
            require(not any(v.b for v in coefficients[i][k]),
                    "Non-rational fixed-point evaluation")
            row.extend(v.a for v in coefficients[i][k])
        for i, _ in pairs:
            for value in coefficients[i][k]:
                # w*v + conjugate(w*v) = 2*(Re(w)*Re(v)-Im(w)*Im(v)).
                row.extend([2 * value.a % P, -2 * value.b % P])
        design.append(row)
    target = np.array([mom[ab] for ab in mons], dtype=np.int64)
    answer = solve_p(design, target).ravel()
    require(np.array_equal(mul_p(design, answer), target),
            "Full moment reconstruction failed")
    weights, n = {}, 0
    for i in fixed:
        weights[i] = [K(v) for v in answer[n:n + 3]]
        n += 3
    for i, j in pairs:
        weights[i] = [K(answer[n + 2 * k], answer[n + 2 * k + 1])
                      for k in range(3)]
        weights[j] = [v.conjugate() for v in weights[i]]
        n += 6
    require(all(weights[i][2] for i in range(POINTS)), "Zero highest jet weight")
    return [weights[i] for i in range(POINTS)]


def quadratic_values(jet):
    x, y = jet[:2]
    return [x * x, x * y, y * y, x, y, ONE]


def find_conic_net(jets):
    """Find three independent conics from the images of the seven original lines."""
    table = [quadratic_values(jet) for jet in jets]
    partners, fixed, pairs = conjugation_points(jets)
    real = None
    real_trials = 0
    for trio in itertools.combinations(pairs, 3):
        rows = []
        for i, _ in trio:
            rows.extend([[v.a for v in table[i]], [v.b for v in table[i]]])
        r, pivots = rref_p(rows)
        real_trials += 1
        if len(pivots) != 5:
            continue
        free = next(j for j in range(6) if j not in pivots)
        q = [ZERO] * 6
        q[free] = ONE
        for n, col in enumerate(pivots):
            q[col] = K(-int(r[n, free]))
        if sum(not dot(q, row) for row in table) == 6:
            real = q
            break
    require(real is not None, "No six-point rational conic found")

    other = None
    complex_trials = 0
    complex_ids = [i for pair in pairs for i in pair]
    for pick in itertools.combinations(complex_ids, 4):
        if any(partners[i] in pick for i in pick):
            continue
        selected = [fixed[0]] + list(pick)
        nullspace = null_k([table[i] for i in selected])
        complex_trials += 1
        if len(nullspace) != 1:
            continue
        q = nullspace[0]
        if sum(not dot(q, row) for row in table) == 6:
            other = q
            break
    require(other is not None, "No six-point non-rational conic found")
    rational_basis = [real, [K(v.a) for v in other], [K(v.b) for v in other]]
    require(len(rref_k(rational_basis)[1]) == 3, "Conic net is not three-dimensional")

    # A raw conic vanishes at six support points, so it is a bad denominator.
    # Use a generic invertible combination of the net instead.
    for shift in range(32):
        mixing = [[K(1), K(k), K(k * k)]
                  for k in (2 + shift, 3 + shift, 1 + shift)]
        net = multiply(mixing, rational_basis)
        try:
            repaired = [transform_quadratic_jet(jet, net) for jet in jets]
        except ValueError:
            continue
        if len({j[:2] for j in repaired}) == POINTS:
            return net, repaired, {
                "real_conic_trials": real_trials,
                "complex_conic_trials": complex_trials,
                "affine_chart_trials": shift + 1,
                "net_dimension": 3}
    raise ValueError("Could not choose a nonsingular affine chart")


def recover_lines(points):
    by_line = {}
    for i, j in itertools.combinations(range(len(points)), 2):
        line = normalize(cross((*points[i], ONE), (*points[j], ONE)))
        by_line.setdefault(line, set()).update([i, j])
    lines = [(line, sorted(ids)) for line, ids in by_line.items() if len(ids) >= 6]
    require(len(lines) == 7 and all(len(ids) == 6 for _, ids in lines),
            "Expected seven lines with six support points each")
    require(all(sum(i in ids for _, ids in lines) == 2 for i in range(POINTS)),
            "A support point is not incident with exactly two lines")
    return lines


def conjugation_lines(lines):
    ls = [line for line, _ in lines]
    partners = {i: ls.index(tuple(v.conjugate() for v in line))
                for i, line in enumerate(ls)}
    fixed = [i for i, j in partners.items() if i == j]
    pairs = [(i, j) for i, j in partners.items() if i < j]
    require(len(fixed) == 1 and len(pairs) == 3, "Unexpected line Galois orbits")
    return fixed, pairs


def projectivity(src, dst):
    """3x3 projectivity determined by four projective points in general position."""
    s, t = transpose(src[:3]), transpose(dst[:3])
    si = inverse(s)
    a = matvec(si, src[3])
    b = matvec(inverse(t), dst[3])
    scaled = [[value * (b[j] / a[j]) for j, value in enumerate(row)] for row in t]
    return multiply(scaled, si)


def align_charts(jets_a, jets_c):
    lines_a = recover_lines([j[:2] for j in jets_a])
    lines_c = recover_lines([j[:2] for j in jets_c])
    real_a, pairs_a = conjugation_lines(lines_a)
    real_c, pairs_c = conjugation_lines(lines_c)
    la, lc = [l for l, _ in lines_a], [l for l, _ in lines_c]
    frame = [real_c[0], pairs_c[0][0], pairs_c[0][1], pairs_c[1][0]]
    found = []
    tested = 0
    for permutation in itertools.permutations(pairs_a):
        for flips in itertools.product([0, 1], repeat=3):
            mapping = {real_c[0]: real_a[0]}
            for pc, pa, flip in zip(pairs_c, permutation, flips):
                mapping[pc[0]], mapping[pc[1]] = pa[flip], pa[1 - flip]
            dual = projectivity([lc[i] for i in frame],
                                [la[mapping[i]] for i in frame])
            tested += 1
            if all(normalize(matvec(dual, lc[i])) == la[mapping[i]] for i in range(7)):
                matrix = transpose(inverse(dual))
                flat = normalize(tuple(v for row in matrix for v in row))
                matrix = [list(flat[3 * i:3 * i + 3]) for i in range(3)]
                require(all(not v.b for row in matrix for v in row),
                        "Alignment did not descend to F_p")
                found.append((matrix, mapping))
    require(len(found) == 1, "Expected a unique projective alignment")
    matrix, mapping = found[0]
    aligned = [transform_jet(jet, matrix) for jet in jets_c]
    lookup = {jet[:2]: jet for jet in jets_a}
    require(all(j[:2] in lookup for j in aligned), "Point alignment failed")
    require(all(j[2] == lookup[j[:2]][2] for j in aligned), "Tangent alignment failed")
    records = sorted([(*j[:2], j[3] - lookup[j[:2]][3]) for j in aligned],
                     key=lambda row: (row[0].pair(), row[1].pair()))
    return records, aligned, matrix, lines_a, lines_c, mapping, tested


def key_for(records):
    ordered = sorted(records, key=lambda row: (row[0].pair(), row[1].pair()))
    raw = b"".join(struct.pack(">II", *value.pair())
                   for row in ordered for value in row)
    return hashlib.sha256(b"jet-switch/v1/key/" + raw).digest(), raw


def load_instance(path):
    blob = path.read_bytes()
    meta = {"input_name": path.name, "input_sha256": hashlib.sha256(blob).hexdigest()}
    if zipfile.is_zipfile(path):
        with zipfile.ZipFile(path) as archive:
            names = [n for n in archive.namelist() if Path(n).name == "instance.json"]
            require(len(names) == 1, "ZIP must contain exactly one instance.json")
            info = archive.getinfo(names[0])
            require(info.file_size <= 16 * 1024 * 1024, "Instance is unexpectedly large")
            raw = archive.read(names[0])
            meta["member_sha256"] = {
                n: hashlib.sha256(archive.read(n)).hexdigest()
                for n in archive.namelist()
                if not n.endswith("/") and archive.getinfo(n).file_size < 16 * 1024 * 1024}
    else:
        raw = blob
    meta["instance_sha256"] = hashlib.sha256(raw).hexdigest()
    instance = json.loads(raw)
    require(instance.get("format") == "jet-switch-1", "Unsupported archive format")
    return instance, meta


def encoded(value):
    if isinstance(value, K):
        return list(value.pair())
    if isinstance(value, dict):
        return {str(k): encoded(v) for k, v in value.items()}
    if isinstance(value, (list, tuple)):
        return [encoded(v) for v in value]
    return value


def save_json(path, value):
    path.write_text(json.dumps(encoded(value), indent=2) + "\n", encoding="utf-8")


def solve(input_path, output, memory_mib):
    started = time.perf_counter()
    instance, input_meta = load_instance(input_path)
    print("[1/6] Recovering both length-63 moment algebras", flush=True)
    ja, algebra_a = extract_jets(instance["vellum"])
    jb, algebra_b = extract_jets(instance["glass"])
    print("[2/6] Reconstructing independent weights; checking all 702 moments", flush=True)
    wa = verify_moments(instance["vellum"], ja)
    wb = verify_moments(instance["glass"], jb)
    print("[3/6] Recovering the inverse quadratic map from six-point conics", flush=True)
    net, jc, net_stats = find_conic_net(jb)
    print("[4/6] Testing all 48 conjugation-compatible line alignments", flush=True)
    records, aligned, matrix, la, lc, mapping, tested = align_charts(ja, jc)
    print("[5/6] Serializing 21 curvature differences and checking the HMAC", flush=True)
    key, raw = key_for(records)
    ciphertext = bytes.fromhex(instance["seal"]["ciphertext"])
    expected_mac = bytes.fromhex(instance["seal"]["mac"])
    actual_mac = hmac.digest(key, b"jet-switch/v1/mac/" + ciphertext, "sha256")
    require(hmac.compare_digest(actual_mac, expected_mac), "HMAC mismatch: incorrect recovery")
    pad = hashlib.shake_256(b"jet-switch/v1/pad/" + key).digest(len(ciphertext))
    plaintext = bytes(a ^ b for a, b in zip(ciphertext, pad))
    flag = plaintext.decode("utf-8")
    require(flag.startswith("BYPASS_CTF{") and flag.endswith("}"), "Unexpected flag format")
    reproduced = bytes(a ^ b for a, b in zip(plaintext, pad))
    require(reproduced == ciphertext, "Ciphertext reproduction failed")
    altered = bytes([ciphertext[0] ^ 1]) + ciphertext[1:]
    tamper_rejected = not hmac.compare_digest(
        hmac.digest(key, b"jet-switch/v1/mac/" + altered, "sha256"), expected_mac)
    reverse_key, _ = key_for([(x, y, -delta) for x, y, delta in records])
    reverse_rejected = not hmac.compare_digest(
        hmac.digest(reverse_key, b"jet-switch/v1/mac/" + ciphertext, "sha256"), expected_mac)
    require(tamper_rejected and reverse_rejected, "Negative verification test failed")

    # Recover all seven image conics from the repaired-chart lines as an extra check.
    conics = [normalize(tuple(dot(line, col) for col in zip(*net))) for line, _ in lc]
    incidence = [[i for i, jet in enumerate(jb) if not dot(q, quadratic_values(jet))]
                 for q in conics]
    require(all(len(ids) == 6 for ids in incidence), "Conic incidence check failed")
    evidence = output / "evidence"
    evidence.mkdir(parents=True, exist_ok=True)
    (output / "flag.txt").write_text(flag + "\n", encoding="utf-8")
    (evidence / "records.bin").write_bytes(raw)
    save_json(evidence / "records.json", records)
    save_json(evidence / "jets.json", {"vellum": ja, "glass": jb, "glass_in_vellum": aligned,
                                     "vellum_weights": wa, "glass_weights": wb})
    save_json(evidence / "algebra.json", {"vellum": algebra_a, "glass": algebra_b})
    save_json(evidence / "geometry.json", {
        "inverse_quadratic_matrix": net, "final_projectivity": matrix,
        "vellum_lines": la, "repaired_glass_lines": lc, "line_mapping": mapping,
        "glass_conics": conics, "glass_conic_incidences": incidence, **net_stats})

    peak_rss = None
    try:
        import resource
        rss = resource.getrusage(resource.RUSAGE_SELF).ru_maxrss
        peak_rss = rss / (1024 * 1024 if sys.platform == "darwin" else 1024)
    except ImportError:
        pass
    report = {
        **input_meta, "format": "jet-switch-1", "field_prime": P, "degree": DEGREE,
        "python": sys.version.split()[0], "numpy": np.__version__, "sympy": sp.__version__,
        "memory_limit_mib": memory_mib, "peak_rss_mib": peak_rss,
        "hankel_dimensions": [91, 91], "hankel_ranks": [63, 63],
        "recovered_jets": [21, 21], "rational_points_per_archive": 3,
        "conjugate_point_pairs_per_archive": 9, "moments_matched": [351, 351],
        "nonzero_highest_weights": [21, 21], "original_lines": len(la),
        "repaired_lines": len(lc), "points_per_line": 6, "points_per_conic": 6,
        "conics_recovered": len(conics), "alignment_candidates_tested": tested,
        "valid_alignments": 1, "point_matches": 21, "tangent_matches": 21,
        "records_count": len(records), "records_bytes": len(raw),
        "records_sha256": hashlib.sha256(raw).hexdigest(), "key_hex": key.hex(),
        "ciphertext_hex": ciphertext.hex(), "flag_bytes": len(plaintext),
        "expected_hmac": expected_mac.hex(), "calculated_hmac": actual_mac.hex(),
        "hmac_verified": True, "ciphertext_reproduced": reproduced == ciphertext,
        "tampered_ciphertext_rejected": tamper_rejected,
        "reversed_curvature_difference_rejected": reverse_rejected,
        "flag": flag, "scoreboard_acceptance_tested": False,
        "solve_seconds": time.perf_counter() - started, **net_stats}
    save_json(evidence / "verification.json", report)
    print("[6/6] All checks passed", flush=True)
    print(flag, flush=True)
    print("Verification: " + str(evidence / "verification.json"), flush=True)


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("input", type=Path, help="firefly-archive.zip or instance.json")
    parser.add_argument("--output", type=Path, default=Path("firefly-recovered"))
    parser.add_argument("--memory-mib", type=int, default=1024,
                        help="Address-space limit on Unix; 0 disables it (default: 1024)")
    args = parser.parse_args()
    require(sys.version_info >= (3, 11), "Python 3.11 or newer is required")
    require(args.memory_mib >= 0, "Memory limit must be nonnegative")
    for variable in ("OPENBLAS_NUM_THREADS", "OMP_NUM_THREADS", "MKL_NUM_THREADS",
                     "NUMEXPR_NUM_THREADS"):
        os.environ[variable] = "1"
    if args.memory_mib:
        try:
            import resource
            _, hard = resource.getrlimit(resource.RLIMIT_AS)
            limit = args.memory_mib * 1024 * 1024
            if hard != resource.RLIM_INFINITY:
                limit = min(limit, hard)
            resource.setrlimit(resource.RLIMIT_AS, (limit, hard))
        except (ImportError, AttributeError):
            print("Warning: address-space limits are not supported on this platform",
                  file=sys.stderr)
    global np, sp
    try:
        import numpy as np
        import sympy as sp
    except ImportError as exc:
        raise SystemExit("Install requirements first: python3 -m pip install -r requirements.txt") from exc
    from sympy.utilities.exceptions import SymPyDeprecationWarning
    warnings.filterwarnings("ignore", category=SymPyDeprecationWarning)
    solve(args.input, args.output, args.memory_mib)


if __name__ == "__main__":
    try:
        main()
    except (ValueError, OSError, KeyError, zipfile.BadZipFile) as exc:
        raise SystemExit("ERROR: " + str(exc))
```
<!-- END STANDALONE SOLVER -->

## 13. Provenance

The specific format, field, chart switch, moment functional, and sealing rules in this write-up come from the three supplied challenge files. All recovered values and counts come from running the included solver on the original instance. The `reproduction.log`, `self-tests.json`, and generated evidence accompany the solution bundle.

The moment-algebra recovery and conic-space inversion above are the solving method; the intermediate matrices and records are included to make the result independently auditable.
