# The Drawer Ledger

| Detail | Information |
| --- | --- |
| Category | Steganography / Cryptography / Constraint Solving |
| Challenge file | `The_Drawer_Ledger.png` |
| Archive used | `The_Drawer_Ledger.zip` |
| Flag format | `BYPASS_CTF{...}` |
| Tools | Python 3, Pillow, NumPy, SciPy and HiGHS |

## 1. Initial analysis

The image is a meme showing scavengers searching abandoned office drawers. The important clues are the duplicate-coloured filing labels, the shuffled labels, the disagreeing inventory registers, and the request to recover one worthwhile selection.

These clues point toward hidden palette indices and a subsequent reconstruction problem.

The image received directly as a chat attachment had been converted to a 2048×2048 RGBA PNG, which removed the indexed palette. The original file inside the ZIP preserves the data needed to solve the challenge.

```bash
unzip -l The_Drawer_Ledger.zip
unzip The_Drawer_Ledger.zip
file The_Drawer_Ledger.png
```

The original is a **2304×2304, 8-bit indexed-colour PNG**.

Its PNG structure contains the standard `IHDR`, `PLTE`, `IDAT`, and `IEND` chunks. There is no appended data after `IEND`.

## 2. Discovering the palette-index steganography

I inspected the PNG in palette mode using Pillow, keeping its original indices intact.

```python
from PIL import Image
from collections import defaultdict
import numpy as np

image = Image.open("The_Drawer_Ledger.png")
indices = np.array(image)
palette = image.getpalette()

groups = defaultdict(list)

for idx, rgb in enumerate(zip(
    palette[0::3], palette[1::3], palette[2::3]
)):
    groups[rgb].append(idx)

print(image.mode, image.size)
print(len(groups))
print({len(v) for v in groups.values()})
```

The output reveals an unusual palette.

```text
P (2304, 2304)
64
{4}
```

The 256 palette entries represent only 64 distinct RGB colours, with **four indices for each colour**. Switching between the four indices preserves the visible image while encoding a symbol from 0 to 3.

For example, the same RGB colour `(229, 161, 126)` is available through four distinct palette indices.

```text
0, 65, 111, 199
```

The aliases have been shuffled throughout the palette, so their numeric values cannot be interpreted directly as hidden symbols.

### Revealing the hidden instructions

The most frequently used index for each RGB colour is the usual image background alias. I marked every pixel that uses another alias of the same colour.

```python
counts = np.bincount(indices.ravel(), minlength=256)
dominant = np.zeros(256, dtype=bool)

for aliases in groups.values():
    dominant[max(aliases, key=lambda i: counts[i])] = True

hidden_mask = (~dominant[indices]).astype(np.uint8) * 255
Image.fromarray(hidden_mask).save("hidden_mask.png")
```

The resulting mask reveals a header of instructions and a large square of hidden symbols.

```text
INVENTORY REGISTER / ALIASES / ONE INK PER CELL
208 SQUARE AT 78,40 / FIRST 16 ROWS-COLS RAILS
YIJ = RI(CJ(XIJ)) / PERMUTATIONS OF FOUR INKS
ANCHOR 16X16: X=SHA256 ASCII JSON [I,J]
FIRST BYTE MOD 4 / COMPACT JSON / R0 GAUGE ID
DATA ROW COLS 0:7 X=J MOD4
DATA COL ROWS 0:7 X=I MOD4
GROUPS OF FOUR QUADS / INDICES MSB AT 8:11
CHECK SUM MOD4, XOR, 3,2 AT 12:15
INNER 192 / DRWR U16 LENGTH
```

## 3. Recovering the four logical inks

The hidden register is a 208×208 grid of 8×8 pixel cells. The grid starts at `(row=78, column=40)` in cell coordinates, or pixel position `(x=320, y=624)`.

Every cell uses one logical ink across all its visible RGB colours. Thus, all palette indices appearing within a single cell correspond to the same ink class.

I used a disjoint-set data structure (union-find) to join the palette indices that occur together in a cell.

```python
cells = (
    indices[624:624 + 208 * 8, 320:320 + 208 * 8]
    .reshape(208, 8, 208, 8)
    .transpose(0, 2, 1, 3)
    .reshape(208, 208, 64)
)

parent = list(range(256))

def find(i):
    while parent[i] != i:
        parent[i] = parent[parent[i]]
        i = parent[i]
    return i

def union(i, j):
    parent[find(i)] = find(j)

for row in cells:
    for cell in row:
        for idx in np.unique(cell):
            union(int(idx), int(cell[0]))

components = defaultdict(list)

for idx in range(256):
    components[find(idx)].append(idx)

assert len(components) == 4
assert all(len(v) == 64 for v in components.values())

ink = {
    idx: label
    for label, component in enumerate(components.values())
    for idx in component
}

Y = np.array([
    ink[int(idx)] for idx in cells[:, :, 0].ravel()
]).reshape(208, 208)
```

The algorithm recovered four connected components, each containing 64 palette indices. Each original RGB colour contributes exactly one index to each component.

This gives the observed symbol grid `Y`, where every cell contains a value from 0 to 3.

## 4. Undoing the row and column ink permutations

The hidden instructions describe the relationship between the original and observed symbols.

```text
Y[i,j] = R_i(C_j(X[i,j]))
```

Each row and column has its own permutation of the four symbols. There are 24 possible permutations for each row or column.

### Solving the 16×16 anchor

The original values of the top-left 16×16 anchor are known. They are generated by hashing the compact JSON representation of each pair of zero-based coordinates.

```python
import hashlib
import json
import itertools

perms = list(itertools.permutations(range(4)))

anchor = np.array([
    [
        hashlib.sha256(
            json.dumps([i, j], separators=(",", ":")).encode("ascii")
        ).digest()[0] % 4
        for j in range(16)
    ]
    for i in range(16)
])
```

The first row permutation `R_0` is fixed to the identity as a gauge choice. For the remaining anchor rows and columns, I initially assigned all 24 permutations as candidates.

I used constraint propagation. For each known anchor cell, remove every row permutation with no compatible column permutation, then remove every column permutation with no compatible row permutation.

```python
row_domains = [set(perms) for _ in range(16)]
col_domains = [set(perms) for _ in range(16)]
row_domains[0] = {(0, 1, 2, 3)}

while True:
    before = sum(map(len, row_domains + col_domains))

    for i in range(16):
        for j in range(16):
            x, y = anchor[i, j], Y[i, j]
            rows = row_domains[i]
            cols = col_domains[j]

            row_domains[i] = {
                r for r in rows
                if any(r[c[x]] == y for c in cols)
            }

            col_domains[j] = {
                c for c in cols
                if any(r[c[x]] == y for r in row_domains[i])
            }

    after = sum(map(len, row_domains + col_domains))

    if before == after:
        break

assert all(len(d) == 1 for d in row_domains + col_domains)
```

Each of the 32 anchor permutation domains converged to exactly one candidate.

### Restoring the remaining permutations

The first eight columns of every data row contain the known symbols `j % 4`. Likewise, the first eight rows of every data column contain `i % 4`.

With the anchor permutations already solved, these rails determine all the remaining row and column permutations.

```python
R = [next(iter(d)) for d in row_domains]
C = [next(iter(d)) for d in col_domains]

for i in range(16, 208):
    candidates = [
        r for r in perms
        if all(r[C[j][j % 4]] == Y[i, j] for j in range(8))
    ]
    assert len(candidates) == 1
    R.append(candidates[0])

for j in range(16, 208):
    candidates = [
        c for c in perms
        if all(R[i][c[i % 4]] == Y[i, j] for i in range(8))
    ]
    assert len(candidates) == 1
    C.append(candidates[0])
```

The original grid is recovered using the inverse permutations in reverse order.

```python
row_inverse = np.argsort(R, axis=1)
col_inverse = np.argsort(C, axis=1)

X = np.array([
    [col_inverse[j, row_inverse[i, Y[i, j]]] for j in range(208)]
    for i in range(208)
])

assert np.array_equal(X[:16, :16], anchor)
```

## 5. Restoring the shuffled data rows and columns

The first 16 rows and columns are calibration rails. The hidden data occupies the remaining 192×192 cells.

Rail indices are encoded in four base-4 digits, most significant digit first, at positions 8 through 11.

The next four positions provide their integrity checks.

| Rail position | Meaning |
| --- | --- |
| 8–11 | Logical row or column index |
| 12 | Sum of the four digits modulo four |
| 13 | XOR of the four digits |
| 14 | Constant 3 |
| 15 | Constant 2 |

```python
def decode_rail(rail):
    digits = rail[:, :4]
    assert np.all(rail[:, 4] == digits.sum(axis=1) % 4)
    assert np.all(rail[:, 5] == np.bitwise_xor.reduce(digits, axis=1))
    assert np.all(rail[:, 6:] == [3, 2])

    return digits @ np.array([64, 16, 4, 1])

row_ids = decode_rail(X[16:, 8:16])
col_ids = decode_rail(X[8:16, 16:].T)

assert sorted(row_ids) == list(range(192))
assert sorted(col_ids) == list(range(192))

inner = X[16:, 16:][np.argsort(row_ids)][:, np.argsort(col_ids)]
```

All row and column rail checks passed, and the index lists are both permutations of 0 through 191.

Every group of four quaternary symbols encodes one byte. Packing the restored grid yields 9,216 bytes.

```python
payload = bytes(
    (inner.reshape(-1, 4) @ np.array([64, 16, 4, 1]))
    .astype(np.uint8)
)

assert payload[:4] == b"DRWR"

header_length = int.from_bytes(payload[4:6], "big")
header = json.loads(payload[6:6 + header_length])
```

The recovered data begins with the expected `DRWR` magic. Its JSON header length is **4713 bytes**.

## 6. Solving the three inventory grids

The binary records following the JSON header describe three 16×16 grids, A, B and C.

There are 256 row-major records of nine bytes each.

| Field | Size |
| --- | --- |
| Packed group labels, `gA << 8 | gB << 4 | gC` | 2 bytes, big-endian |
| Candidate mask for A | 2 bytes, big-endian |
| Candidate mask for B | 2 bytes, big-endian |
| Candidate mask for C | 2 bytes, big-endian |
| Relation | 1 byte |

Each candidate mask permits eight out of the 16 symbols.

The grids must satisfy the following constraints.

- All 16 symbols are distinct within each row and column of each grid.
- Each group label in a grid also contains every symbol exactly once.
- For every pair of grids, every ordered pair of symbols occurs exactly once.
- The three cell values must satisfy the relation

```text
(3*A + 5*B + 7*C + A*B + B*C + C*A) mod 13 = relation
```

### Why a direct search is difficult

One option is to enumerate all valid triples for every cell, then formulate the constraints as an exact-cover problem. I tried this approach as well as a SAT formulation. The valid triples left **10,564 candidate assignments**, and the search was expensive.

The much faster solution used an algebraic structure suggested by mutually orthogonal Latin squares of order 16.

### Recovering the affine coordinate structure

I tested whether the grids were generated from an underlying four-dimensional binary coordinate system, with a shared row coordinate and a separate column coordinate vector for each grid.

For grid `k`, the latent value at a cell is

```text
L_k(r,c) = U[r] XOR V_k[c]
```

Each latent value is then renamed to one of the actual symbols from 0 to 15.

This structure is a hypothesis used to accelerate the puzzle. The original grid digest was used to verify that it led to the genuine solution.

Every group must contain all 16 latent values. Their XOR is zero. For each group, this gives a linear equation over GF(2) for every individual coordinate bit.

```text
XOR over (r,c) in group of (U[r] XOR V_k[c]) = 0
```

For one bit position, there are 64 unknown binary variables, consisting of 16 shared row values and 16 column values for each of the three grids. I generated the equations from all group memberships, fixed the zero-coordinate gauges, and also imposed the XOR-zero conditions for the complete row and column coordinate lists.

Gaussian elimination over GF(2) resulted in

```text
Rank:    53
Nullity: 11
```

That leaves only 2^11 possible bit assignments to test.

To represent a valid bit of a four-bit permutation, a bit assignment must have exactly eight ones within every 16-element coordinate list and within every group. The corresponding pairwise XORs of column-coordinate lists must also be balanced to meet the orthogonality constraint.

Filtering the nullspace produced exactly **15 nonzero balanced vectors**, which span a four-dimensional subspace.

I chose any four linearly independent vectors as the bit basis, constructed the latent coordinates, and recovered the symbol mapping by intersecting all candidate masks belonging to each latent value.

```python
symbol_masks = [0xffff] * 16

for latent_value, candidate_mask in zip(latent_values, cell_masks):
    symbol_masks[latent_value] &= candidate_mask

assert all(mask.bit_count() == 1 for mask in symbol_masks)

symbol_map = [mask.bit_length() - 1 for mask in symbol_masks]
grid_values = [symbol_map[v] for v in latent_values]
```

Each intersection produced exactly one permitted symbol. This reconstructed all three grids without an exhaustive search.

Their compact JSON SHA-256 was

```text
e1282c4587bc674d1a81c1eee47fc1d9f666320669a4cc41f02704006db35009
```

It matches the trusted digest from the header, proving the recovered grids are correct for the challenge.

## 7. Finding the optimal transversal

The next task is to select exactly 16 cells so that each row, column, group label, and symbol appears exactly once.

The eight dimensions that must be covered are

```text
r, c, A, B, C, gA, gB, gC
```

The cost of selecting a cell is

```python
cost = (
    (
        mA * 131 + mB * 137 + mC * 149
        + gA * 73 + gB * 193 + gC * 211
    )
    ^ (
        r * 257 + c * 19 + A * 37 + B * 41 + C * 43
    )
) % 65521
```

I formulated the selection as a binary integer linear program with one binary variable per cell. There are 256 decision variables and 128 equality constraints, one for every value of the eight required dimensions.

```python
from scipy.optimize import milp, LinearConstraint, Bounds
from scipy.sparse import lil_matrix

matrix = lil_matrix((128, 256))

for i, record in enumerate(records):
    # record = (r, c, A, B, C, gA, gB, gC)
    for dimension, value in enumerate(record):
        matrix[dimension * 16 + value, i] = 1

result = milp(
    c=costs,
    integrality=np.ones(256),
    bounds=Bounds(0, 1),
    constraints=LinearConstraint(matrix.tocsr(), 1, 1),
    options={"mip_rel_gap": 0}
)

assert result.success
assert round(result.fun) == 467324
```

HiGHS returned an optimal solution with zero optimality gap.

```text
Optimal cost = 467324
```

The selected cells, in ascending row order, were

| Row | Column | A | B | C | gA | gB | gC |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 7 | 7 | 11 | 7 | 13 | 14 | 14 |
| 1 | 5 | 5 | 6 | 8 | 5 | 11 | 8 |
| 2 | 8 | 11 | 12 | 11 | 12 | 12 | 12 |
| 3 | 6 | 1 | 7 | 4 | 14 | 8 | 3 |
| 4 | 3 | 14 | 13 | 6 | 6 | 1 | 5 |
| 5 | 9 | 3 | 3 | 9 | 11 | 6 | 10 |
| 6 | 2 | 13 | 2 | 13 | 0 | 3 | 13 |
| 7 | 12 | 15 | 9 | 3 | 10 | 9 | 2 |
| 8 | 14 | 6 | 0 | 1 | 3 | 0 | 4 |
| 9 | 10 | 9 | 10 | 10 | 8 | 10 | 0 |
| 10 | 1 | 12 | 1 | 15 | 15 | 7 | 1 |
| 11 | 11 | 4 | 14 | 14 | 4 | 2 | 9 |
| 12 | 4 | 8 | 4 | 0 | 9 | 13 | 7 |
| 13 | 15 | 10 | 5 | 12 | 1 | 15 | 11 |
| 14 | 0 | 0 | 15 | 5 | 7 | 5 | 6 |
| 15 | 13 | 2 | 8 | 2 | 2 | 4 | 15 |

## 8. Decrypting the sealed inventory

The key material is a compact ASCII JSON array containing the three recovered grids and the chosen records.

```python
material = [grid_A, grid_B, grid_C, selected_records]
serialized = json.dumps(material, separators=(",", ":")).encode("ascii")
key = hashlib.sha256(serialized).digest()
```

The encryption envelope uses an HMAC-SHA256 counter stream. Its counter is a four-byte unsigned big-endian integer beginning at zero.

```python
import hmac

def open_envelope(material, sealed):
    data = json.dumps(material, separators=(",", ":")).encode("ascii")
    key = hashlib.sha256(data).digest()
    ciphertext = bytes.fromhex(sealed["ciphertext"])

    stream = b"".join(
        hmac.digest(key, i.to_bytes(4, "big"), "sha256")
        for i in range((len(ciphertext) + 31) // 32)
    )

    plaintext = bytes(a ^ b for a, b in zip(ciphertext, stream))
    assert hashlib.sha256(plaintext).hexdigest() == sealed["sha256"]
    return plaintext
```

The first envelope decrypted successfully and exposed a final error-correcting-code puzzle. Its plaintext SHA-256 was

```text
3c082ad841c44edba3484e144d9c82ace2e8a72f199328cdf62d091ac626e342
```

## 9. Recovering the damaged Boolean function

The final puzzle represents a Boolean function of ten variables as a sum of square-free monomials of degree at most four.

The function is equivalent to a Reed–Muller codeword RM(4,10).

| Parameter | Value |
| --- | ---: |
| Number of input variables | 10 |
| Truth-table length | 1024 |
| Maximum polynomial degree | 4 |
| Number of coefficients | 386 |
| Minimum distance | 64 |
| Correctable errors | 31 |

There are three shuffled truth-table views. Each view contains the same 28 inverted truth values, plus seven additional errors disjoint from those in the other views.

First, I reversed each view's affine position mapping.

```python
views = []

for view in final_puzzle["views"]:
    bits = np.unpackbits(
        np.frombuffer(bytes.fromhex(view["data"]), dtype=np.uint8)
    )

    restored = np.empty(1024, dtype=np.uint8)

    for j, bit in enumerate(bits):
        x = (view["a"] * j + view["b"]) % 1024
        restored[x] = bit

    views.append(restored)

majority = (np.sum(views, axis=0) > 1).astype(np.uint8)
```

A majority vote removes the seven view-specific errors, leaving the 28 shared errors.

### Reed–Muller majority-logic decoding

For each monomial mask `m` of maximum remaining degree, calculate the XOR of the values on every coset of the coordinate subspace represented by `m`.

For degree four, each coset contains 16 truth values, and there are 64 cosets. At most 28 of those parities can be corrupted by the 28 remaining errors. Thus, the majority vote recovers the correct coefficient.

After recovering all highest-degree coefficients, XOR their monomial contributions out of the truth table. Repeat the process for degrees three, two, one, and zero.

```python
residual = majority.copy()
all_x = np.arange(1024)
coefficients = {}

for degree in range(4, -1, -1):
    degree_coefficients = {}

    for m in range(1024):
        if m.bit_count() != degree:
            continue

        parity = np.zeros(1024, dtype=np.uint8)
        np.bitwise_xor.at(parity, all_x & ~m, residual)

        votes = parity[(all_x & m) == 0]
        assert votes.sum() * 2 != len(votes)

        degree_coefficients[m] = int(votes.sum() * 2 > len(votes))

    for m, coefficient in degree_coefficients.items():
        if coefficient:
            residual[(all_x & m) == m] ^= 1

    coefficients.update(degree_coefficients)

assert len(coefficients) == 386
assert residual.sum() == 28
```

The final residual has exactly 28 set bits, confirming that the recovered polynomial lies at the required distance from the majority truth table.

## 10. Final flag decryption

The final key material consists of all 386 monomial masks and their recovered coefficients, sorted by ascending numeric mask.

```python
material = [
    [m, coefficients[m]]
    for m in sorted(coefficients)
]

flag = open_envelope(material, final_puzzle["sealed"])
print(flag.decode())
```

The plaintext matches the expected SHA-256 digest.

```text
b1e29535b2a04f7a8b6dac9edd57eb2a7430dc38dbb1e453a44e08c40df7739b
```

## Flag

```text
BYPASS_CTF{l457_5p00n_54v3d_c1v1l1z4710n}
```

The complete solution is verified by the reconstructed grid digest, the proven minimum selection cost of 467324, the corrected Boolean function's distance of 28, and the final plaintext SHA-256.
