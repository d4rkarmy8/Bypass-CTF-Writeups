# The Last Ration

> **Standalone writeup.** This document contains the complete solution narrative, every solver
> source file, all recovered answers and verification values, and the final flag inline.
> No external workspace files are required to follow or reproduce the solution.
>
> **Recovered flag:** `BYPASS{the_last_ration_off_western_avenue_8d168f7023313690cb5ae2066e48d87c}`

**Author:** jasuskixd  
**Points:** 200  
**Flag:** `BYPASS{the_last_ration_off_western_avenue_8d168f7023313690cb5ae2066e48d87c}`

## Description

Salt Lake's quarantine zone left three conflicting ration dispatchers. The challenge provides:

- the `salt_lake.py` entry in Appendix C — the generator for the receipt system and transmission seal
- the recovered `quarantine_receipts.json` value — three dispatchers' anonymous ticket sets and truncated linear receipts

The goal is to recover the 64 shared two-byte ration values, derive the SHA-256 ledger key, verify the HMAC seal, and decrypt the final dispatch flag.

## Challenge Mechanics

### Shared secrets and projective aliases

`salt_lake.py` creates:

- `SHARED = 64` core labels shared by all three dispatchers
- `LOCAL = 8` local labels per dispatcher, for 88 labels total
- a random two-byte `word = values[x]` for every label
- `RECEIPTS = 26` receipts for each of three prime fields:

  ```text
  q0 = 2305843009213693951
  q1 = 2305843009213693921
  q2 = 2305843009213693907
  ```

For each dispatcher field `i`, the labels are mapped through a random projective transformation over `TAG_FIELD = 2^31 - 1`:

```text
alias = (a*x + b) / (c*x + d) mod 2147483647
```

The ticket arrays are shuffled and only aliases are published. Because the same 64 core labels are mapped under three different Möbius transformations, there are transformations mapping 64 of the 72 field-0 aliases onto field-1 aliases, and likewise onto field-2 aliases. The 8 local aliases per field are unmatched noise.

The same two-byte value is interpreted differently in each field:

```text
field 0: word[0] + 256*word[1]          (little-endian)
field 1: 256*word[0] + word[1]          (big-endian)
field 2: word[0] + 256*(255 - word[1])  (complemented high byte)
```

All three balances are in `[0, 65535]`.

### Truncated modular receipts

For each receipt, the generator picks random coefficients `a_j mod q`, a random `salt`, and a truncation width `cut` in `[16, 20]`:

```text
reading = (salt + sum(a_j * balance_j)) mod q
published = reading >> cut
```

With 26 receipts per field, 78 noisy modular linear equations are published for the 152 independent small variables (64 core labels × 2 bytes + 24 local balances). The truncation leaves 16–20 unknown low bits per receipt, but the secret bytes/balances are much smaller than the 61-bit moduli, so the system is overdetermined and can be recovered as a bounded-distance/lattice embedding problem.

### Ledger key and transmission seal

At generation time:

1. The core labels are sorted by their field-0 aliases.
2. The corresponding 64 two-byte values are concatenated into a 128-byte ledger.
3. The key is:

   ```text
   key = SHA256(b"SALT-LAKE/QUARANTINE\x00" || ledger)
   ```

4. The transmission flag is encrypted with:

   ```text
   stream = SHAKE256(b"dispatch\x00" || key || nonce, len(flag))
   dispatch = flag XOR stream
   seal = HMAC-SHA256(key, b"receipt\x00" || dispatch || nonce)
   ```

Recovering the 64 core words is therefore sufficient to derive the key, confirm the HMAC, and decrypt the transmission.

## Solve Flow

### 1. Align the dispatchers with projective invariants

A projective transformation preserves the cross-ratio of four points. For four ordered points `(a,b,c,d)`, the cross-ratio is:

```text
r = (a-c)(b-d) / ((a-d)(b-c)) mod P
```

The anharmonic `j`-invariant is invariant under all 24 permutations of the four points:

```text
j = 256 * (r^2 - r + 1)^3 / (r^2 * (r-1)^2) mod P
```

Implementation avoids fractional cross-ratios with:

```text
N = (a-c)(b-d),  D = (a-d)(b-c)
j = 256*(N^2 - N*D + D^2)^3 / (D^2 * N^2 * (N-D)^2) mod P
```

The `solve_alignment.py` source in Appendix A samples a 4-subset from field 0, searches the 4-subsets of field 1 for the same `j`, tests the 24 point permutations, and recovers the unique Möbius map matching 64 aliases. Repeating for field 2 gives:

- 64 shared core aliases across all three dispatchers
- 8 unmatched local aliases in each field

The transformations and alias maps are saved in the `alignment.json` entry in Appendix C.

### 2. Build the small-secret integer system

After alignment, replace each core alias with its field-0 alias identity and use 152 small integer variables:

- 128 centered core bytes: `u = 128 + u'`, `v = 128 + v'`, with `u', v' in [-128,127]`
- 24 centered local balances: `balance = 32768 + b'`, with `b' in [-32768,32767]`

For each receipt, center the truncation error at `2^(cut-1)`:

```text
e = 2^(cut-1) + e'
|e'| <= 2^(cut-1)
```

This turns each receipt into:

```text
A*x' - e' - q*k = v'
```

where `e'` is small and `k` is an unconstrained integer quotient. The 78 equations are assembled into a 231-dimensional Kannan embedding lattice:

- 78 rows `-q_r * e_r`
- 152 secret rows `(A_col_j, scale_j * e_j)`
- 1 target row `(v, M)`

Scaling used to balance secret and error coordinates:

```text
scale_core  = 1024
scale_local = 8
M           = 1
```

Entries are centered modulo each field's prime to reduce bit length. The `build_lattice.py` source in Appendix A deterministically reproduces the recovered `lattice_input.lat` value and the recovered `lattice_metadata.json` value.

### 3. Lattice reduction and secret recovery

The 231×231 basis was reduced with [flatter](https://github.com/keeganryan/flatter):

```bash
flatter -delta 0.99 data/lattice_input.lat data/lattice_reduced.lat
```

The reduced first row has a norm of only 42 bits: it is the embedding target

```text
(-e', -scale_core * core_bytes', -scale_local * local_balances', M)
```

The `recover_from_reduced.py` source in Appendix A checks all rows for a valid target vector:

1. Last coordinate must be `±1`.
2. Secret coordinates must be divisible by the chosen scales and inside the centered bounds.
3. Residuals must lie inside the centered truncation-error bounds.
4. All 78 modular equations must hold exactly.

The recovered variables reproduce all 78 receipts.

### 4. Recover the ledger key and flag

The recovered core words are ordered by ascending field-0 alias, concatenated into the 128-byte ledger, and hashed:

```text
key = 927ab8b60350604f7fd9773f644bcc30d5c8165acb26560a67697540f1589095
```

This key validates the published HMAC seal exactly. Decrypting the 75-byte dispatch with SHAKE-256 gives:

```text
BYPASS{the_last_ration_off_western_avenue_8d168f7023313690cb5ae2066e48d87c}
```

## Solve Scripts

The complete solve/verification source files are reproduced in Appendix A:

- `solve_alignment.py` — searches projective `j`-invariants and recovers the 64-core alias alignment between fields (standard library only).
- `build_lattice.py` — builds the 231-dimensional embedding basis and metadata (standard library only).
- `recover_from_reduced.py` — extracts the short target vector from the recovered `lattice_reduced.lat` value, verifies all 78 receipts, computes the ledger key/seal, and decrypts the flag.
- `verify.py` — end-to-end verification of all 78 receipts, recovered core words, ledger, key, HMAC seal, and final flag.

Run verification from the challenge directory:

```bash
python3 verify.py
```

To reproduce the reduction step, run `build_lattice.py`, reduce the recovered `lattice_input.lat` value with `flatter` (or fplll/LLL), then run `recover_from_reduced.py`.

## Self-Contained Reproduction Guide

- **Final flag:** `BYPASS{the_last_ration_off_western_avenue_8d168f7023313690cb5ae2066e48d87c}`
- **Solver/verification code:** included in Appendix A (`build_lattice.py`, `recover_from_reduced.py`, `solve_alignment.py`, `verify.py`).
- **Recovered answers and flags:** reproduced verbatim in Appendix B.
- **Extracted inputs/working values:** reproduced in Appendix C where textual and compact; large original challenge media/archives remain the original challenge handouts and are fully parsed by the included solver code.

The appendices are part of this writeup; nothing below depends on files outside this document.

## Appendix A — Complete Solver and Verification Source Code

The following source listings are complete. Paths such as `data/...`, `answers/...`, or `/tmp/...` inside the code are working-directory locations used during the original run; every algorithm, constant, table, and parsing step is included here.

### `scripts/build_lattice.py`

````python
#!/usr/bin/env python3
"""Build the 231-dimensional Kannan-embedding lattice for the receipt LWE system."""

from __future__ import annotations

import json
from pathlib import Path

ROOT = Path(__file__).resolve().parents[1]
SCALE_CORE = 1024
SCALE_LOCAL = 8
M_EMBED = 1


def main() -> None:
    receipts = json.loads((ROOT / "data" / "quarantine_receipts.json").read_text())
    alignment = json.loads((ROOT / "data" / "alignment.json").read_text())
    dispatchers = receipts["dispatchers"]
    core = alignment["core"]
    f01 = {int(k): v for k, v in alignment["f0_to_f1"].items()}
    f02 = {int(k): v for k, v in alignment["f0_to_f2"].items()}
    ticket_sets = [set(d["tickets"]) for d in dispatchers]

    # Label IDs: 0..63 core, 64..71 local field 0, 72..79 local field 1, 80..87 local field 2.
    alias_to_label = [{}, {}, {}]
    for idx, alias in enumerate(core):
        alias_to_label[0][alias] = idx
        alias_to_label[1][f01[alias]] = idx
        alias_to_label[2][f02[alias]] = idx
    core_images = {0: set(core), 1: set(f01.values()), 2: set(f02.values())}
    local_ids = {}
    next_id = 64
    for fi in range(3):
        ids = []
        for alias in sorted(ticket_sets[fi] - core_images[fi]):
            alias_to_label[fi][alias] = next_id
            ids.append(next_id)
            next_id += 1
        local_ids[fi] = ids
    if next_id != 88:
        raise RuntimeError("unexpected label count")

    # Variables: 128 centered core bytes + 24 centered local balances = 152.
    n = 152
    m = 78
    var_local = {
        fi: {label_id: 128 + fi * 8 + k for k, label_id in enumerate(local_ids[fi])}
        for fi in range(3)
    }
    rows, rhs, moduli, cuts = [], [], [], []
    for fi, dispatcher in enumerate(dispatchers):
        q = dispatcher["field"]
        tickets = dispatcher["tickets"]
        core_center = 32896 if fi < 2 else 32640
        for cut, salt, coefficients, truncated in dispatcher["receipts"]:
            row = [0] * n
            center_sum = 0
            for alias, coeff in zip(tickets, coefficients):
                label_id = alias_to_label[fi][alias]
                if label_id < 64:
                    if fi == 0:
                        row[2 * label_id] += coeff
                        row[2 * label_id + 1] += 256 * coeff
                    elif fi == 1:
                        row[2 * label_id] += 256 * coeff
                        row[2 * label_id + 1] += coeff
                    else:
                        row[2 * label_id] += coeff
                        row[2 * label_id + 1] += -256 * coeff
                    center_sum += coeff * core_center
                else:
                    row[var_local[fi][label_id]] += coeff
                    center_sum += coeff * 32768
            rows.append(row)
            rhs.append(
                (truncated << cut) - salt - center_sum + (1 << (cut - 1))
            )
            moduli.append(q)
            cuts.append(cut)

    d = m + n + 1
    basis = [[0] * d for _ in range(d)]
    for r in range(m):
        basis[r][r] = -moduli[r]
    for j in range(n):
        for r in range(m):
            value = rows[r][j] % moduli[r]
            if value > moduli[r] // 2:
                value -= moduli[r]
            basis[m + j][r] = value
        basis[m + j][m + j] = SCALE_CORE if j < 128 else SCALE_LOCAL
    for r in range(m):
        value = rhs[r] % moduli[r]
        if value > moduli[r] // 2:
            value -= moduli[r]
        basis[m + n][r] = value
    basis[m + n][m + n] = M_EMBED

    (ROOT / "data" / "lattice_input.lat").write_text(
        "[\n" + "\n".join("[" + " ".join(map(str, row)) + "]" for row in basis) + "\n]\n"
    )
    metadata = {
        "m": m,
        "n": n,
        "scales": [SCALE_CORE, SCALE_LOCAL],
        "embedding": M_EMBED,
        "qs": moduli,
        "cuts": cuts,
        "A": rows,
        "v": rhs,
    }
    (ROOT / "data" / "lattice_metadata.json").write_text(
        json.dumps(metadata, separators=(",", ":"))
    )
    print(f"[+] wrote lattice basis: {d} x {d}; 78 receipts, 152 secret variables")


if __name__ == "__main__":
    main()
````

### `scripts/recover_from_reduced.py`

````python
#!/usr/bin/env python3
"""Recover the small secret from the reduced lattice and decrypt the transmission."""

from __future__ import annotations

import hashlib
import hmac
import json
import re
import sys
from pathlib import Path

ROOT = Path(__file__).resolve().parents[1]


def parse_lattice(path: Path) -> list[list[int]]:
    rows = []
    for line in path.read_text().splitlines():
        vals = [int(x) for x in re.findall(r"-?\d+", line)]
        if vals:
            rows.append(vals)
    return rows


def main() -> None:
    meta = json.loads((ROOT / "data" / "lattice_metadata.json").read_text())
    rows = parse_lattice(ROOT / "data" / "lattice_reduced.lat")
    m, n = meta["m"], meta["n"]
    scale_core, scale_local = meta["scales"]
    A, v, qs, cuts = meta["A"], meta["v"], meta["qs"], meta["cuts"]

    xp = None
    for row in rows:
        if row[-1] not in (1, -1):
            continue
        if row[-1] == -1:
            row = [-x for x in row]
        sec = row[m : m + n]
        candidate = []
        valid = True
        for j, value in enumerate(sec):
            scale = scale_core if j < 128 else scale_local
            if value % scale:
                valid = False
                break
            centered = -(value // scale)
            if j < 128:
                if not (-128 <= centered <= 127):
                    valid = False
                    break
            elif not (-32768 <= centered <= 32767):
                valid = False
                break
            candidate.append(centered)
        if not valid:
            continue
        res = [-row[r] for r in range(m)]  # centered low-bit errors e'
        if not all(
            -(1 << (cuts[r] - 1)) <= res[r] <= (1 << (cuts[r] - 1))
            for r in range(m)
        ):
            continue
        if not all(
            (sum(A[r][j] * candidate[j] for j in range(n)) - res[r] - v[r]) % qs[r]
            == 0
            for r in range(m)
        ):
            continue
        xp = candidate
        break
    if xp is None:
        raise RuntimeError("short embedding vector not found in reduced basis")

    alignment = json.loads((ROOT / "data" / "alignment.json").read_text())
    receipts = json.loads((ROOT / "data" / "quarantine_receipts.json").read_text())
    core = alignment["core"]
    core_words = {}
    for idx, alias in enumerate(core):
        u = xp[2 * idx] + 128
        v_byte = xp[2 * idx + 1] + 128
        if not (0 <= u < 256 and 0 <= v_byte < 256):
            raise RuntimeError("center recovery out of byte range")
        core_words[alias] = bytes([u, v_byte])

    original_order = sorted(core)
    ledger = b"".join(core_words[a] for a in original_order)
    key = hashlib.sha256(b"SALT-LAKE/QUARANTINE\x00" + ledger).digest()
    transmission = receipts["transmission"]
    nonce = bytes.fromhex(transmission["nonce"])
    dispatch = bytes.fromhex(transmission["dispatch"])
    seal = bytes.fromhex(transmission["seal"])
    if hmac.digest(key, b"receipt\x00" + dispatch + nonce, "sha256") != seal:
        raise RuntimeError("HMAC seal verification failed")
    stream = hashlib.shake_256(b"dispatch\x00" + key + nonce).digest(len(dispatch))
    flag = bytes(a ^ b for a, b in zip(dispatch, stream)).decode("utf-8")

    print(f"[+] key:  {key.hex()}")
    print(f"[+] flag: {flag}")
    stored = json.loads((ROOT / "data" / "solution.json").read_text())
    if stored["key_hex"] != key.hex() or stored["flag"] != flag:
        raise RuntimeError("recovered solution does not match data/solution.json")
    if (ROOT / "answers" / "flag.txt").read_text() != flag:
        raise RuntimeError("flag does not match answers/flag.txt")


if __name__ == "__main__":
    main()
````

### `scripts/solve_alignment.py`

````python
#!/usr/bin/env python3
"""Recover the three Möbius/projective alias alignments."""

from __future__ import annotations

import itertools
import json
import random
from pathlib import Path

ROOT = Path(__file__).resolve().parents[1]
P = 2147483647  # TAG_FIELD in salt_lake.py


def j_invariant(a: int, b: int, c: int, d: int):
    n = ((a - c) * (b - d)) % P
    den = ((a - d) * (b - c)) % P
    if den == 0 or n == 0 or n == den:
        return None
    t = (n * n - n * den + den * den) % P
    numerator = (256 * pow(t, 3, P)) % P
    denominator = (den * den % P) * (n * n % P) % P
    denominator = denominator * ((n - den) * (n - den) % P) % P
    if denominator == 0:
        return None
    return numerator * pow(denominator, P - 2, P) % P


def mat_mul(a, b):
    return [
        [sum(a[i][k] * b[k][j] for k in range(2)) % P for j in range(2)]
        for i in range(2)
    ]


def mat_inv(a):
    det = (a[0][0] * a[1][1] - a[0][1] * a[1][0]) % P
    inv = pow(det, P - 2, P)
    return [
        [a[1][1] * inv % P, (-a[0][1]) * inv % P],
        [(-a[1][0]) * inv % P, a[0][0] * inv % P],
    ]


def mobius_for(xs, ys):
    x1, x2, x3 = xs
    y1, y2, y3 = ys
    mx = [
        [(x2 - x3) % P, (-(x2 - x3) * x1) % P],
        [(x2 - x1) % P, (-(x2 - x1) * x3) % P],
    ]
    my = [
        [(y2 - y3) % P, (-(y2 - y3) * y1) % P],
        [(y2 - y1) % P, (-(y2 - y1) * y3) % P],
    ]
    return mat_mul(mat_inv(my), mx)


def apply_mobius(matrix, x):
    a, b = matrix[0]
    c, d = matrix[1]
    den = (c * x + d) % P
    if den == 0:
        return None
    return (a * x + b) * pow(den, P - 2, P) % P


def find_map(source, target):
    target_set = set(target)
    combos = list(itertools.combinations(range(len(target)), 4))
    rng = random.Random(12345)
    while True:
        ai = rng.sample(range(len(source)), 4)
        a_pts = [source[i] for i in ai]
        target_j = j_invariant(*a_pts)
        if target_j is None:
            continue
        found = None
        for bi in combos:
            b_pts = [target[i] for i in bi]
            if j_invariant(*b_pts) == target_j:
                found = b_pts
                break
        if found is None:
            continue
        best = None
        for perm in itertools.permutations(found):
            matrix = mobius_for(a_pts[:3], list(perm)[:3])
            count = sum(apply_mobius(matrix, x) in target_set for x in source)
            if best is None or count > best[0]:
                best = (count, matrix)
            if count >= 64:
                return matrix, count
        if best and best[0] >= 60:
            return best[1], best[0]


def main() -> None:
    receipts = json.loads((ROOT / "data" / "quarantine_receipts.json").read_text())
    tickets = [set(d["tickets"]) for d in receipts["dispatchers"]]
    m1, c1 = find_map(list(tickets[0]), list(tickets[1]))
    m2, c2 = find_map(list(tickets[0]), list(tickets[2]))
    print(f"[+] 0->1 match count {c1}, 0->2 match count {c2}")

    s0 = list(tickets[0])
    s1, s2 = tickets[1], tickets[2]
    core, f01, f02 = [], {}, {}
    for alias in s0:
        y1 = apply_mobius(m1, alias)
        y2 = apply_mobius(m2, alias)
        if y1 in s1 and y2 in s2:
            core.append(alias)
            f01[alias] = y1
            f02[alias] = y2
    print(f"[+] shared core aliases: {len(core)}")
    if len(core) != 64:
        raise RuntimeError("expected 64 shared aliases")
    out = {
        "core": core,
        "f0_to_f1": {str(k): v for k, v in f01.items()},
        "f0_to_f2": {str(k): v for k, v in f02.items()},
        "M1": m1,
        "M2": m2,
    }
    (ROOT / "data" / "alignment.json").write_text(json.dumps(out, indent=2) + "\n")
    print("[+] wrote data/alignment.json")


if __name__ == "__main__":
    main()
````

### `scripts/verify.py`

````python
#!/usr/bin/env python3
"""End-to-end verification of The Last Ration artifacts."""

from __future__ import annotations

import hashlib
import hmac
import json
from pathlib import Path

ROOT = Path(__file__).resolve().parents[1]
EXPECTED_FLAG = "BYPASS{the_last_ration_off_western_avenue_8d168f7023313690cb5ae2066e48d87c}"


def main() -> None:
    receipts = json.loads((ROOT / "data" / "quarantine_receipts.json").read_text())
    alignment = json.loads((ROOT / "data" / "alignment.json").read_text())
    solution = json.loads((ROOT / "data" / "solution.json").read_text())
    dispatchers = receipts["dispatchers"]
    core = alignment["core"]
    f01 = {int(k): v for k, v in alignment["f0_to_f1"].items()}
    f02 = {int(k): v for k, v in alignment["f0_to_f2"].items()}
    f1_to_f0 = {v: k for k, v in f01.items()}
    f2_to_f0 = {v: k for k, v in f02.items()}
    ticket_sets = [set(d["tickets"]) for d in dispatchers]

    alias_to_label = [{}, {}, {}]
    for idx, alias in enumerate(core):
        alias_to_label[0][alias] = idx
        alias_to_label[1][f01[alias]] = idx
        alias_to_label[2][f02[alias]] = idx
    core_images = {0: set(core), 1: set(f01.values()), 2: set(f02.values())}
    local_ids = {}
    next_id = 64
    for fi in range(3):
        ids = []
        for alias in sorted(ticket_sets[fi] - core_images[fi]):
            alias_to_label[fi][alias] = next_id
            ids.append(next_id)
            next_id += 1
        local_ids[fi] = ids
    assert next_id == 88

    xp = solution["centered_variables_xp"]
    core_words = {int(k): bytes.fromhex(v["word_hex"]) for k, v in solution["core_alias_words"].items()}
    # Verify all 78 receipt equations directly.
    for fi, dispatcher in enumerate(dispatchers):
        q = dispatcher["field"]
        tickets = dispatcher["tickets"]
        local_bals = {
            alias: xp[128 + fi * 8 + k] + 32768
            for k, (_, alias) in enumerate(
                [(idx, sorted(ticket_sets[fi] - core_images[fi])[idx]) for idx in range(8)]
            )
        }
        balances = []
        for alias in tickets:
            label = alias_to_label[fi][alias]
            if label < 64:
                if fi == 0:
                    core_alias = alias
                elif fi == 1:
                    core_alias = f1_to_f0[alias]
                else:
                    core_alias = f2_to_f0[alias]
                word = core_words[core_alias]
                u, v = word[0], word[1]
                if fi == 0:
                    bal = u + 256 * v
                elif fi == 1:
                    bal = 256 * u + v
                else:
                    bal = u + 256 * (255 - v)
            else:
                bal = local_bals[alias]
            assert 0 <= bal < 65536
            balances.append(bal)
        for cut, salt, coefficients, truncated in dispatcher["receipts"]:
            reading = (salt + sum(c * b for c, b in zip(coefficients, balances))) % q
            assert (reading >> cut) == truncated, f"receipt mismatch in field {fi}"

    original_order = sorted(core)
    ledger = b"".join(core_words[a] for a in original_order)
    key = hashlib.sha256(b"SALT-LAKE/QUARANTINE\x00" + ledger).digest()
    assert key.hex() == solution["key_hex"]
    assert ledger.hex() == solution["ledger_hex"]
    assert (ROOT / "answers" / "key.txt").read_text() == key.hex()
    assert (ROOT / "answers" / "ledger.bin").read_bytes() == ledger

    transmission = receipts["transmission"]
    nonce = bytes.fromhex(transmission["nonce"])
    dispatch = bytes.fromhex(transmission["dispatch"])
    seal = bytes.fromhex(transmission["seal"])
    assert hmac.digest(key, b"receipt\x00" + dispatch + nonce, "sha256") == seal
    stream = hashlib.shake_256(b"dispatch\x00" + key + nonce).digest(len(dispatch))
    flag = bytes(a ^ b for a, b in zip(dispatch, stream)).decode("utf-8")
    assert flag == solution["flag"] == (ROOT / "answers" / "flag.txt").read_text() == EXPECTED_FLAG
    print("[+] all 78 receipts, ledger, key, HMAC seal, and flag verified")
    print(f"[+] flag: {flag}")


if __name__ == "__main__":
    main()
````


## Appendix B — Complete Recovered Answers, Flags, and Canonical Values

Every recovered answer/flag file used by this challenge is reproduced below verbatim (except the human-readable answer index, which is represented by the actual answer files and the narrative above).

### `answers/flag.txt`

````text
BYPASS{the_last_ration_off_western_avenue_8d168f7023313690cb5ae2066e48d87c}
````

### `answers/key.txt`

````text
927ab8b60350604f7fd9773f644bcc30d5c8165acb26560a67697540f1589095
````

### `answers/ledger.bin`

````text
¥ô5ë¡Z·ÝGõ.Þÿ By`.fÿgÁËfBÓ×ÅJl#NïUgÖ¡aòÅÅH¶L>wÚOéT]>a$=Q)ø=ØáoK[}H\Ë&Úñ,SØ»3Gm}#*ÊÚDS<lgD"	 7ù¦Õci?
````


## Appendix C — Extracted Inputs, Metadata, and Working Values

The following textual input files, extracted metadata, solution structures, and notes are included verbatim so the writeup is self-contained. Byte-identical copies are shown once per path; large binary challenge handouts are not expanded into the text, but their complete parsing and recovery logic is in Appendix A.

### `data/alignment.json`

````json
{"core": [650520784, 349876036, 543993829, 682315078, 1707083885, 328245542, 2108016711, 1340699401, 2073425517, 335650735, 726989123, 89042381, 1896829828, 331858670, 1903556189, 866903651, 485674300, 828850617, 928687632, 1132667433, 16226946, 1701878438, 916869565, 795985338, 1682854163, 369112264, 984567358, 589300633, 289122054, 28742034, 1465277680, 1229122292, 1549612642, 466456787, 1312669635, 172583306, 573617709, 1224587518, 67580675, 1947886962, 361522648, 364677424, 1747675416, 1170973219, 994902667, 1587532946, 1266127886, 694373392, 1015085426, 921922396, 270819552, 1793378678, 1843521038, 1854141880, 1638734751, 1200319338, 1413433074, 1772407230, 1168040550, 678251292, 1052015609, 737736860, 1934490312, 1350669801], "f0_to_f1": {"650520784": 1469641471, "349876036": 381740728, "543993829": 884752756, "682315078": 970170748, "1707083885": 424584505, "328245542": 1727869012, "2108016711": 846648992, "1340699401": 414446129, "2073425517": 1692341709, "335650735": 1453504479, "726989123": 268954529, "89042381": 664392591, "1896829828": 1494241778, "331858670": 1773754642, "1903556189": 1952576860, "866903651": 1598018026, "485674300": 1479757202, "828850617": 264497490, "928687632": 64178592, "1132667433": 81377090, "16226946": 694826222, "1701878438": 495817446, "916869565": 1768452869, "795985338": 1313108978, "1682854163": 1202001028, "369112264": 539839799, "984567358": 1559092945, "589300633": 2097748768, "289122054": 583035360, "28742034": 989444633, "1465277680": 226069079, "1229122292": 1721518398, "1549612642": 943177428, "466456787": 946245111, "1312669635": 467272061, "172583306": 1297871639, "573617709": 1205278316, "1224587518": 974891636, "67580675": 74764695, "1947886962": 840316522, "361522648": 1194975341, "364677424": 1888773219, "1747675416": 2130780201, "1170973219": 1046406572, "994902667": 536936199, "1587532946": 1956516903, "1266127886": 266306199, "694373392": 822011831, "1015085426": 1467176909, "921922396": 583761566, "270819552": 307951191, "1793378678": 1479601436, "1843521038": 569485907, "1854141880": 565793638, "1638734751": 1161544877, "1200319338": 1561997834, "1413433074": 18594128, "1772407230": 1995249891, "1168040550": 1064053166, "678251292": 493869168, "1052015609": 339262177, "737736860": 1008630997, "1934490312": 579505998, "1350669801": 1590577614}, "f0_to_f2": {"650520784": 1955065552, "349876036": 1298776523, "543993829": 1220241239, "682315078": 1923332077, "1707083885": 1262007092, "328245542": 1632461980, "2108016711": 796993084, "1340699401": 1434781277, "2073425517": 1142266432, "335650735": 1305040109, "726989123": 2070404575, "89042381": 958861174, "1896829828": 873030754, "331858670": 167739824, "1903556189": 731716291, "866903651": 1936207251, "485674300": 1536461059, "828850617": 1742265621, "928687632": 1111573872, "1132667433": 1178947500, "16226946": 1491499903, "1701878438": 94265360, "916869565": 1693970922, "795985338": 185982533, "1682854163": 1681794959, "369112264": 679956147, "984567358": 1955229159, "589300633": 759992234, "289122054": 965950227, "28742034": 812563403, "1465277680": 1791982962, "1229122292": 1073482644, "1549612642": 579901408, "466456787": 377871363, "1312669635": 188645003, "172583306": 805700541, "573617709": 2065657392, "1224587518": 1117300390, "67580675": 20204268, "1947886962": 8772666, "361522648": 349390077, "364677424": 54520504, "1747675416": 511105580, "1170973219": 776445412, "994902667": 597234414, "1587532946": 1379302360, "1266127886": 1739025382, "694373392": 1284178041, "1015085426": 2060009856, "921922396": 1094123544, "270819552": 1664245534, "1793378678": 77078867, "1843521038": 805588171, "1854141880": 864882311, "1638734751": 682453189, "1200319338": 1200488976, "1413433074": 2086235099, "1772407230": 1036589456, "1168040550": 531614358, "678251292": 1369136271, "1052015609": 780186270, "737736860": 1273989437, "1934490312": 1616362212, "1350669801": 1027749221}, "M1": [[1194969571, 1004694053], [663519519, 497720395]], "M2": [[878129778, 1883918690], [1558301000, 1501418392]]}
````

### `data/salt_lake.py`

````python
import hashlib
import hmac
import json
import os
import secrets

TAG_FIELD = 2147483647
FIELDS = (2305843009213693951, 2305843009213693921, 2305843009213693907)
SHARED = 64
LOCAL = 8
RECEIPTS = 26
rng = secrets.SystemRandom()


def token():
    return rng.randrange(TAG_FIELD)


def projective(points):
    while True:
        a, b, c, d = [token() for _ in range(4)]
        if (a * d - b * c) % TAG_FIELD and all(
            (c * x + d) % TAG_FIELD for x in points
        ):
            return {
                x: (a * x + b) * pow((c * x + d) % TAG_FIELD, -1, TAG_FIELD)
                % TAG_FIELD
                for x in points
            }


def interpret(word, index):
    if index == 0:
        return int.from_bytes(word, "little")
    if index == 1:
        return int.from_bytes(word, "big")
    return word[0] + 256 * (255 - word[1])


def digest(ledger):
    return hashlib.sha256(
        b"SALT-LAKE/QUARANTINE\x00" + b"".join(ledger)
    ).digest()


def seal(flag, key):
    nonce = secrets.token_bytes(16)
    stream = hashlib.shake_256(b"dispatch\x00" + key + nonce).digest(len(flag))
    encrypted = bytes(a ^ b for a, b in zip(flag, stream))
    tag = hmac.digest(key, b"receipt\x00" + encrypted + nonce, "sha256")
    return {"nonce": nonce.hex(), "dispatch": encrypted.hex(), "seal": tag.hex()}


def generate(flag):
    labels = rng.sample(range(TAG_FIELD), SHARED + len(FIELDS) * LOCAL)
    core = labels[:SHARED]
    values = {x: secrets.token_bytes(2) for x in labels}
    decoders = []
    for i, q in enumerate(FIELDS):
        tickets = core + labels[SHARED + i * LOCAL:SHARED + (i + 1) * LOCAL]
        aliases = projective(tickets)
        rng.shuffle(tickets)
        balances = [
            interpret(values[x], i)
            for x in tickets
        ]
        receipts = []
        for _ in range(RECEIPTS):
            coefficients = [rng.randrange(q) for _ in tickets]
            salt = rng.randrange(q)
            cut = rng.randrange(16, 21)
            reading = (salt + sum(a * b for a, b in zip(coefficients, balances))) % q
            receipts.append([cut, salt, coefficients, reading >> cut])
        decoders.append({
            "field": q,
            "tickets": [aliases[x] for x in tickets],
            "receipts": receipts,
        })
        if i == 0:
            original_order = sorted(core, key=aliases.__getitem__)
    key = digest([values[x] for x in original_order])
    return {"dispatchers": decoders, "transmission": seal(flag, key)}


if __name__ == "__main__":
    print(json.dumps(generate(os.environ["FLAG"].encode()), separators=(",", ":")))

````

### `data/solution.json`

````json
{
  "centered_variables_xp": [
    -20,
    -93,
    32,
    -62,
    -26,
    -62,
    -43,
    -25,
    74,
    -1,
    93,
    -57,
    -23,
    -65,
    113,
    -122,
    -29,
    -107,
    94,
    127,
    33,
    -31,
    -100,
    107,
    -119,
    32,
    117,
    -82,
    -73,
    4,
    -52,
    -97,
    65,
    75,
    -56,
    54,
    -49,
    105,
    -87,
    120,
    5,
    37,
    -86,
    10,
    -66,
    -9,
    69,
    69,
    -93,
    10,
    127,
    26,
    -44,
    -35,
    69,
    -54,
    55,
    7,
    -117,
    -117,
    24,
    59,
    -3,
    -56,
    -77,
    -57,
    4,
    -25,
    -90,
    90,
    33,
    17,
    83,
    87,
    -53,
    -37,
    116,
    -75,
    85,
    6,
    -7,
    -32,
    -82,
    -26,
    90,
    -60,
    88,
    -121,
    -66,
    -31,
    4,
    3,
    -36,
    75,
    86,
    -115,
    -92,
    -67,
    90,
    26,
    -104,
    -38,
    -112,
    -20,
    -25,
    -60,
    -94,
    17,
    -19,
    -3,
    97,
    -17,
    -45,
    88,
    -45,
    -68,
    -100,
    -67,
    -50,
    111,
    12,
    -47,
    114,
    22,
    121,
    38,
    -84,
    7,
    7239,
    28694,
    -19156,
    24782,
    -21593,
    -23577,
    10433,
    24800,
    -221,
    14581,
    25692,
    -27043,
    -5172,
    1649,
    -9060,
    -28433,
    21365,
    31111,
    -25291,
    25601,
    23961,
    -3681,
    24684,
    -21524
  ],
  "core_order_field0_ascending": [
    16226946,
    28742034,
    67580675,
    89042381,
    172583306,
    270819552,
    289122054,
    328245542,
    331858670,
    335650735,
    349876036,
    361522648,
    364677424,
    369112264,
    466456787,
    485674300,
    543993829,
    573617709,
    589300633,
    650520784,
    678251292,
    682315078,
    694373392,
    726989123,
    737736860,
    795985338,
    828850617,
    866903651,
    916869565,
    921922396,
    928687632,
    984567358,
    994902667,
    1015085426,
    1052015609,
    1132667433,
    1168040550,
    1170973219,
    1200319338,
    1224587518,
    1229122292,
    1266127886,
    1312669635,
    1340699401,
    1350669801,
    1413433074,
    1465277680,
    1549612642,
    1587532946,
    1638734751,
    1682854163,
    1701878438,
    1707083885,
    1747675416,
    1772407230,
    1793378678,
    1843521038,
    1854141880,
    1896829828,
    1903556189,
    1934490312,
    1947886962,
    2073425517,
    2108016711
  ],
  "core_alias_words": {
    "650520784": {
      "u": 108,
      "v": 35,
      "word_hex": "6c23"
    },
    "349876036": {
      "u": 160,
      "v": 66,
      "word_hex": "a042"
    },
    "543993829": {
      "u": 102,
      "v": 66,
      "word_hex": "6642"
    },
    "682315078": {
      "u": 85,
      "v": 103,
      "word_hex": "5567"
    },
    "1707083885": {
      "u": 202,
      "v": 127,
      "word_hex": "ca7f"
    },
    "328245542": {
      "u": 221,
      "v": 71,
      "word_hex": "dd47"
    },
    "2108016711": {
      "u": 105,
      "v": 63,
      "word_hex": "693f"
    },
    "1340699401": {
      "u": 241,
      "v": 6,
      "word_hex": "f106"
    },
    "2073425517": {
      "u": 99,
      "v": 21,
      "word_hex": "6315"
    },
    "335650735": {
      "u": 222,
      "v": 255,
      "word_hex": "deff"
    },
    "726989123": {
      "u": 161,
      "v": 97,
      "word_hex": "a161"
    },
    "89042381": {
      "u": 28,
      "v": 235,
      "word_hex": "1ceb"
    },
    "1896829828": {
      "u": 9,
      "v": 160,
      "word_hex": "09a0"
    },
    "331858670": {
      "u": 245,
      "v": 46,
      "word_hex": "f52e"
    },
    "1903556189": {
      "u": 55,
      "v": 132,
      "word_hex": "3784"
    },
    "866903651": {
      "u": 76,
      "v": 31,
      "word_hex": "4c1f"
    },
    "485674300": {
      "u": 193,
      "v": 203,
      "word_hex": "c1cb"
    },
    "828850617": {
      "u": 72,
      "v": 182,
      "word_hex": "48b6"
    },
    "928687632": {
      "u": 79,
      "v": 233,
      "word_hex": "4fe9"
    },
    "1132667433": {
      "u": 41,
      "v": 248,
      "word_hex": "29f8"
    },
    "16226946": {
      "u": 133,
      "v": 165,
      "word_hex": "85a5"
    },
    "1701878438": {
      "u": 42,
      "v": 138,
      "word_hex": "2a8a"
    },
    "916869565": {
      "u": 62,
      "v": 119,
      "word_hex": "3e77"
    },
    "795985338": {
      "u": 197,
      "v": 197,
      "word_hex": "c5c5"
    },
    "1682854163": {
      "u": 35,
      "v": 138,
      "word_hex": "238a"
    },
    "369112264": {
      "u": 255,
      "v": 154,
      "word_hex": "ff9a"
    },
    "984567358": {
      "u": 84,
      "v": 93,
      "word_hex": "545d"
    },
    "589300633": {
      "u": 197,
      "v": 74,
      "word_hex": "c54a"
    },
    "289122054": {
      "u": 183,
      "v": 135,
      "word_hex": "b787"
    },
    "28742034": {
      "u": 11,
      "v": 11,
      "word_hex": "0b0b"
    },
    "1465277680": {
      "u": 152,
      "v": 187,
      "word_hex": "98bb"
    },
    "1229122292": {
      "u": 125,
      "v": 72,
      "word_hex": "7d48"
    },
    "1549612642": {
      "u": 51,
      "v": 71,
      "word_hex": "3347"
    },
    "466456787": {
      "u": 132,
      "v": 103,
      "word_hex": "8467"
    },
    "1312669635": {
      "u": 38,
      "v": 218,
      "word_hex": "26da"
    },
    "172583306": {
      "u": 161,
      "v": 145,
      "word_hex": "a191"
    },
    "573617709": {
      "u": 211,
      "v": 215,
      "word_hex": "d3d7"
    },
    "1224587518": {
      "u": 75,
      "v": 91,
      "word_hex": "4b5b"
    },
    "67580675": {
      "u": 244,
      "v": 53,
      "word_hex": "f435"
    },
    "1947886962": {
      "u": 213,
      "v": 134,
      "word_hex": "d586"
    },
    "361522648": {
      "u": 121,
      "v": 96,
      "word_hex": "7960"
    },
    "364677424": {
      "u": 46,
      "v": 102,
      "word_hex": "2e66"
    },
    "1747675416": {
      "u": 218,
      "v": 68,
      "word_hex": "da44"
    },
    "1170973219": {
      "u": 216,
      "v": 7,
      "word_hex": "d807"
    },
    "994902667": {
      "u": 62,
      "v": 97,
      "word_hex": "3e61"
    },
    "1587532946": {
      "u": 132,
      "v": 131,
      "word_hex": "8483"
    },
    "1266127886": {
      "u": 92,
      "v": 203,
      "word_hex": "5ccb"
    },
    "694373392": {
      "u": 214,
      "v": 13,
      "word_hex": "d60d"
    },
    "1015085426": {
      "u": 36,
      "v": 61,
      "word_hex": "243d"
    },
    "921922396": {
      "u": 218,
      "v": 154,
      "word_hex": "da9a"
    },
    "270819552": {
      "u": 24,
      "v": 90,
      "word_hex": "185a"
    },
    "1793378678": {
      "u": 16,
      "v": 108,
      "word_hex": "106c"
    },
    "1843521038": {
      "u": 103,
      "v": 68,
      "word_hex": "6744"
    },
    "1854141880": {
      "u": 34,
      "v": 145,
      "word_hex": "2291"
    },
    "1638734751": {
      "u": 109,
      "v": 125,
      "word_hex": "6d7d"
    },
    "1200319338": {
      "u": 225,
      "v": 111,
      "word_hex": "e16f"
    },
    "1413433074": {
      "u": 83,
      "v": 216,
      "word_hex": "53d8"
    },
    "1772407230": {
      "u": 83,
      "v": 60,
      "word_hex": "533c"
    },
    "1168040550": {
      "u": 28,
      "v": 61,
      "word_hex": "1c3d"
    },
    "678251292": {
      "u": 78,
      "v": 239,
      "word_hex": "4eef"
    },
    "1052015609": {
      "u": 140,
      "v": 81,
      "word_hex": "8c51"
    },
    "737736860": {
      "u": 242,
      "v": 150,
      "word_hex": "f296"
    },
    "1934490312": {
      "u": 249,
      "v": 166,
      "word_hex": "f9a6"
    },
    "1350669801": {
      "u": 44,
      "v": 135,
      "word_hex": "2c87"
    }
  },
  "ledger_hex": "85a50b0bf4351ceba191185ab787dd47f52edeffa04279602e66ff9a8467c1cb6642d3d7c54a6c234eef5567d60da161f296c5c548b64c1f3e77da9a4fe9545d3e61243d8c5129f81c3dd807e16f4b5b7d485ccb26daf1062c8753d898bb334784836d7d238a2a8aca7fda44533c106c6744229109a03784f9a6d5866315693f",
  "key_hex": "927ab8b60350604f7fd9773f644bcc30d5c8165acb26560a67697540f1589095",
  "nonce_hex": "c093168e6af5dfb4a42b96dd6c4a1570",
  "dispatch_hex": "7c09a61f2f48b66270dfd28f16aefbde28db8247fef74dca3a0a61a763ce896630f7af6d4c5972cb9c91b4533c90301881a8c6f1ad6d9841eab428914a49e14a5db5ea327ec89def392900",
  "seal_hex": "9d044590b511ac9b42c57e7f342e9fc35a6328c182d12939c784eab10bc5a0aa",
  "seal_valid": true,
  "flag": "BYPASS{the_last_ration_off_western_avenue_8d168f7023313690cb5ae2066e48d87c}"
}
````

### `notes/flag_verification.txt`

````text
key_hex=927ab8b60350604f7fd9773f644bcc30d5c8165acb26560a67697540f1589095
ledger_bytes=128
seal_valid=True
flag=BYPASS{the_last_ration_off_western_avenue_8d168f7023313690cb5ae2066e48d87c}
````

### `notes/recovered_values.json`

````json
{
  "original_order_field0_aliases": [
    16226946,
    28742034,
    67580675,
    89042381,
    172583306,
    270819552,
    289122054,
    328245542,
    331858670,
    335650735,
    349876036,
    361522648,
    364677424,
    369112264,
    466456787,
    485674300,
    543993829,
    573617709,
    589300633,
    650520784,
    678251292,
    682315078,
    694373392,
    726989123,
    737736860,
    795985338,
    828850617,
    866903651,
    916869565,
    921922396,
    928687632,
    984567358,
    994902667,
    1015085426,
    1052015609,
    1132667433,
    1168040550,
    1170973219,
    1200319338,
    1224587518,
    1229122292,
    1266127886,
    1312669635,
    1340699401,
    1350669801,
    1413433074,
    1465277680,
    1549612642,
    1587532946,
    1638734751,
    1682854163,
    1701878438,
    1707083885,
    1747675416,
    1772407230,
    1793378678,
    1843521038,
    1854141880,
    1896829828,
    1903556189,
    1934490312,
    1947886962,
    2073425517,
    2108016711
  ],
  "values_in_order": [
    {
      "alias": 16226946,
      "word_hex": "85a5"
    },
    {
      "alias": 28742034,
      "word_hex": "0b0b"
    },
    {
      "alias": 67580675,
      "word_hex": "f435"
    },
    {
      "alias": 89042381,
      "word_hex": "1ceb"
    },
    {
      "alias": 172583306,
      "word_hex": "a191"
    },
    {
      "alias": 270819552,
      "word_hex": "185a"
    },
    {
      "alias": 289122054,
      "word_hex": "b787"
    },
    {
      "alias": 328245542,
      "word_hex": "dd47"
    },
    {
      "alias": 331858670,
      "word_hex": "f52e"
    },
    {
      "alias": 335650735,
      "word_hex": "deff"
    },
    {
      "alias": 349876036,
      "word_hex": "a042"
    },
    {
      "alias": 361522648,
      "word_hex": "7960"
    },
    {
      "alias": 364677424,
      "word_hex": "2e66"
    },
    {
      "alias": 369112264,
      "word_hex": "ff9a"
    },
    {
      "alias": 466456787,
      "word_hex": "8467"
    },
    {
      "alias": 485674300,
      "word_hex": "c1cb"
    },
    {
      "alias": 543993829,
      "word_hex": "6642"
    },
    {
      "alias": 573617709,
      "word_hex": "d3d7"
    },
    {
      "alias": 589300633,
      "word_hex": "c54a"
    },
    {
      "alias": 650520784,
      "word_hex": "6c23"
    },
    {
      "alias": 678251292,
      "word_hex": "4eef"
    },
    {
      "alias": 682315078,
      "word_hex": "5567"
    },
    {
      "alias": 694373392,
      "word_hex": "d60d"
    },
    {
      "alias": 726989123,
      "word_hex": "a161"
    },
    {
      "alias": 737736860,
      "word_hex": "f296"
    },
    {
      "alias": 795985338,
      "word_hex": "c5c5"
    },
    {
      "alias": 828850617,
      "word_hex": "48b6"
    },
    {
      "alias": 866903651,
      "word_hex": "4c1f"
    },
    {
      "alias": 916869565,
      "word_hex": "3e77"
    },
    {
      "alias": 921922396,
      "word_hex": "da9a"
    },
    {
      "alias": 928687632,
      "word_hex": "4fe9"
    },
    {
      "alias": 984567358,
      "word_hex": "545d"
    },
    {
      "alias": 994902667,
      "word_hex": "3e61"
    },
    {
      "alias": 1015085426,
      "word_hex": "243d"
    },
    {
      "alias": 1052015609,
      "word_hex": "8c51"
    },
    {
      "alias": 1132667433,
      "word_hex": "29f8"
    },
    {
      "alias": 1168040550,
      "word_hex": "1c3d"
    },
    {
      "alias": 1170973219,
      "word_hex": "d807"
    },
    {
      "alias": 1200319338,
      "word_hex": "e16f"
    },
    {
      "alias": 1224587518,
      "word_hex": "4b5b"
    },
    {
      "alias": 1229122292,
      "word_hex": "7d48"
    },
    {
      "alias": 1266127886,
      "word_hex": "5ccb"
    },
    {
      "alias": 1312669635,
      "word_hex": "26da"
    },
    {
      "alias": 1340699401,
      "word_hex": "f106"
    },
    {
      "alias": 1350669801,
      "word_hex": "2c87"
    },
    {
      "alias": 1413433074,
      "word_hex": "53d8"
    },
    {
      "alias": 1465277680,
      "word_hex": "98bb"
    },
    {
      "alias": 1549612642,
      "word_hex": "3347"
    },
    {
      "alias": 1587532946,
      "word_hex": "8483"
    },
    {
      "alias": 1638734751,
      "word_hex": "6d7d"
    },
    {
      "alias": 1682854163,
      "word_hex": "238a"
    },
    {
      "alias": 1701878438,
      "word_hex": "2a8a"
    },
    {
      "alias": 1707083885,
      "word_hex": "ca7f"
    },
    {
      "alias": 1747675416,
      "word_hex": "da44"
    },
    {
      "alias": 1772407230,
      "word_hex": "533c"
    },
    {
      "alias": 1793378678,
      "word_hex": "106c"
    },
    {
      "alias": 1843521038,
      "word_hex": "6744"
    },
    {
      "alias": 1854141880,
      "word_hex": "2291"
    },
    {
      "alias": 1896829828,
      "word_hex": "09a0"
    },
    {
      "alias": 1903556189,
      "word_hex": "3784"
    },
    {
      "alias": 1934490312,
      "word_hex": "f9a6"
    },
    {
      "alias": 1947886962,
      "word_hex": "d586"
    },
    {
      "alias": 2073425517,
      "word_hex": "6315"
    },
    {
      "alias": 2108016711,
      "word_hex": "693f"
    }
  ],
  "locals_by_field": {
    "0": [
      {
        "label_id": 64,
        "alias": 328675724,
        "balance": 40007
      },
      {
        "label_id": 65,
        "alias": 540700050,
        "balance": 61462
      },
      {
        "label_id": 66,
        "alias": 558357840,
        "balance": 13612
      },
      {
        "label_id": 67,
        "alias": 565640092,
        "balance": 57550
      },
      {
        "label_id": 68,
        "alias": 869176159,
        "balance": 11175
      },
      {
        "label_id": 69,
        "alias": 1163729188,
        "balance": 9191
      },
      {
        "label_id": 70,
        "alias": 1419823779,
        "balance": 43201
      },
      {
        "label_id": 71,
        "alias": 1684231099,
        "balance": 57568
      }
    ],
    "1": [
      {
        "label_id": 72,
        "alias": 301277800,
        "balance": 32547
      },
      {
        "label_id": 73,
        "alias": 322080165,
        "balance": 47349
      },
      {
        "label_id": 74,
        "alias": 414140176,
        "balance": 58460
      },
      {
        "label_id": 75,
        "alias": 867478592,
        "balance": 5725
      },
      {
        "label_id": 76,
        "alias": 1425789548,
        "balance": 27596
      },
      {
        "label_id": 77,
        "alias": 1463549543,
        "balance": 34417
      },
      {
        "label_id": 78,
        "alias": 1761514094,
        "balance": 23708
      },
      {
        "label_id": 79,
        "alias": 2143639614,
        "balance": 4335
      }
    ],
    "2": [
      {
        "label_id": 80,
        "alias": 357154224,
        "balance": 54133
      },
      {
        "label_id": 81,
        "alias": 437698521,
        "balance": 63879
      },
      {
        "label_id": 82,
        "alias": 556938477,
        "balance": 7477
      },
      {
        "label_id": 83,
        "alias": 726675121,
        "balance": 58369
      },
      {
        "label_id": 84,
        "alias": 743815160,
        "balance": 56729
      },
      {
        "label_id": 85,
        "alias": 1089220046,
        "balance": 29087
      },
      {
        "label_id": 86,
        "alias": 1262267029,
        "balance": 57452
      },
      {
        "label_id": 87,
        "alias": 1830464900,
        "balance": 11244
      }
    ]
  }
}
````
