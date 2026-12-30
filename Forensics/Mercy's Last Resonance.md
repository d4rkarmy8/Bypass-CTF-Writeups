# Mercy's Last Resonance

**Category:** Forensics / Signal Analysis / Cryptography (Audio)
**Flag format:** `BYPASS_CTF{...}`

## Challenge

> In the ruined corridors of Saint Mary's Hospital, a Firefly recorder preserves a sequence of damaged diagnostic sweeps. Its technicians recorded an experiment in the relationships between their original signals before sealing a final message. The surviving recording is all that remains. Recover what the waves remember.

Attachment: `Mercys_Last_Resonance.wav`

## Overview

This is a four-envelope chain wrapped around one stereo WAV:

1. `MRCY` metadata chunk → 980 pages of swept sinusoids → 980 Reed–Solomon-style polynomial repairs over `F_257` → zlib → JSON archive.
2. Archive → 24 banks × 10 receiver passes → undo pass lag/wiring → calibration consensus → invert a 10×8, 3-tap complex mixing system → recover 8 integer source signals per bank.
3. Source sweeps → recover clock warp, denominator and numerator polynomials per bank → find four registered intersection pairs per bank → solve a 24-bank route → open `sealed_audit`.
4. Audit plaintext → solve a weighted cross-bank equation selection → open the polarity ledger → solve a 56-item subset-sum over 192-bit SHA-256 fingerprints → open `final_envelope`.

The final plaintext is the flag.

---

## Step 0 — Inspect the RIFF container

The file is stereo signed PCM16, 24 kHz, 5,301,360 frames, with a custom `MRCY` chunk before `data`.

```python
import wave, struct, json

path = "Mercys_Last_Resonance.wav"
w = wave.open(path, "rb")
print(w.getparams())
# _wave_params(nchannels=2, sampwidth=2, framerate=24000,
#              nframes=5301360, comptype='NONE', compname='not compressed')

b = open(path, "rb").read()
i = 12
while i + 8 <= len(b):
    cid = b[i:i+4]
    sz = struct.unpack("<I", b[i+4:i+8])[0]
    if cid == b"MRCY":
        meta = json.loads(b[i+8:i+8+sz])
    i += 8 + sz + (sz & 1)
```

Key `MRCY` register fields:

| Field | Value |
|---|---|
| `symbol_frames` | 96 |
| `symbols_per_page` | 35 |
| `page_count` | 980 |
| `page_layout` | `pilot, low page index, high page index, 32 observations` |
| `pilot` | 256 |
| `page_index_radix` | 257 |
| `field` | 257 |
| `evaluation_points` | `[1, 32]` |
| `coefficient_count` | 24 (degree ≤ 23) |
| `repair` | ≤ 4 altered evaluations per page |
| `compressed_bytes` | 23514 |
| `capture_offset_frames` | 3292800 |

The symbol waveform is

\[
z[n] = A e^{i\phi[n]}, \qquad
\phi[n+1]-\phi[n] = \frac{2\pi}{24000}\left(700 + 320a + 250b\frac{n}{96}\right),
\]

with `symbol = 17*a + b`, `a in 0..15`, `b in 0..16`, `symbol <= 256`.

---

## Step 1 — Decode the 980 swept-symbol pages

Each page is 35 symbols × 96 frames = 3360 frames. The 980 pages occupy exactly

\[
980 \times 35 \times 96 = 3{,}292{,}800
\]

frames, which is also `capture_offset_frames`. The rest of the file is the receiver capture.

The stereo pair is a complex quadrature stream: `z = L + iR`. A page may be conjugated (axis order / polarity invert), so determine orientation from the pilot symbol: the pilot must be 256, i.e. `a=15`, `b=1`, starting at 5500 Hz.

For every 96-frame symbol:

```python
inc = np.angle(Z[:, 1:] * np.conj(Z[:, :-1])) * 24000 / (2*np.pi)
orient = 1 if np.median(inc[0, :20]) > 0 else -1
inc *= orient
# fit inc[n] = c0 + c1*(n/96)
a = round((c0 - 700) / 320)
b = round(c1 / 250)
symbol = 17*a + b
```

Then decode the first three symbols of each page:

```python
pilot = syms[0]             # always 256
low   = syms[1]
high  = syms[2]
page_index = low + 257*high
```

Results:

- All 980 pages had `pilot = 256`.
- `page_index` values form an exact permutation of `0..979`; the pages are stored out of order.
- All symbol fits were exact to about 1.5 Hz, well inside a symbol slot.

Artifact: `mercy_syms.npy` (980 × 35 decoded symbols).

---

## Step 2 — Repair the polynomials and inflate the archive

Each page contains 32 evaluations at `x = 1..32` of a polynomial of degree ≤ 23 over `F_257`, with at most 4 altered evaluations. This is a Reed–Solomon-style error-correction problem.

Use Berlekamp–Welch with a monic error locator `E(x)` of degree 4 and `Q(x) = P(x)E(x)` of degree ≤ 27:

\[
Q(x_i) - y_i E(x_i) = 0 \pmod{257}, \quad i=1,\dots,32.
\]

This gives a 32×32 linear system over `F_257`. Divide `Q` by `E` to recover the 24 coefficients (degree ≤ 23), then verify that at least 28 of the 32 evaluations agree.

Per-page agreement statistics after repair:

| Agreements | Pages |
|---:|---:|
| 28 (4 errors) | 255 |
| 29 (3 errors) | 240 |
| 30 (2 errors) | 247 |
| 31 (1 error) | 238 |

Every page repaired consistently. Reordering pages by decoded `page_index` and concatenating the 24 coefficient values as one byte each gives a 23,520-byte stream. The first two bytes are `78 da`, a zlib header. Trimming to `compressed_bytes = 23514` and inflating gives a 39,314-byte JSON archive:

```
sha256(mercy_archive.bin) =
a4d98c1ebff22e61daf0423cd86a37fe07cad50d1ad350f16cd019ec6a5daa30
```

The top-level archive keys are:

```
station, record, archive_note, acquisition, sweep_registry,
intersection_register, route, envelope_standard, sealed_audit
```

---

## Step 3 — Rebuild the 240 receiver passes

The part of the WAV starting at frame 3,292,800 is exactly 2,008,560 frames:

\[
24\text{ banks} \times 10\text{ passes/bank} \times 8369\text{ frames/pass}
= 2{,}008{,}560.
\]

Each fixed-size pass slot contains:

| Relative frame range | Contents |
|---|---|
| `0..31` possible lag | zero/delay padding (`receiver_lag_frames = [0, 31]`) |
| `lag .. lag+10` | 11-frame `sync_iq` |
| `lag+11 .. lag+12` | 2-frame address |
| `lag+13 .. lag+132` | calibration: 8 sources × 3 replicas × 5 frames |
| `lag+133 .. lag+8324` | 8,192-frame observation |

### Find every pass

Try all 8 wiring transforms:

- swap/do-not-swap receiver axes,
- independent sign choices on I and Q,

and all 32 possible lags. Match the known 11-frame `sync_iq` pattern. Each of the 240 slots had exactly one match.

After correcting wiring, read the two address frames. For bank `b`, receiver `r`:

```text
frame 0: (1000 + 73*b, -700 - 41*r)
frame 1: (-1200 - 13*r, 400 + 31*b)
```

Every one of the 240 `(bank, receiver)` pairs appeared exactly once.

### Recover calibration and observations

For each source/receiver, calibration has 3 replicas of 5 frames. At most one replica has a damaged sample, so take the majority value per frame across the three replicas. The isolated impulse is `(2500, 0)`, and the 5-frame response is:

\[
h[0], h[1], h[2], h[3], h[4]
= 2500 M_0[r,s],\; 2500 M_1[r,s],\; 2500 M_2[r,s],\; 0,\; 0.
\]

Thus `M_t[r,s] = h[t] / 2500`.

The observation model is, with zero prehistory,

\[
Y_r[n] = \sum_{t=0}^{2}\sum_{s=0}^{7} M_t[r,s]\,S_s[n-t].
\]

The erasure marker is `(32767, 32767)` (after wiring correction it appears with signs). At least 8 of the 10 receivers are live on every frame.

For `n = 0..8191`, subtract the already-known `S[n-1]` and `S[n-2]` terms and solve the live-receiver system for the 8 unknown complex integers `S_s[n]`:

```python
rhs = Y[:, n].copy()
if n >= 1: rhs -= S[n-1] @ M[1].T
if n >= 2: rhs -= S[n-2] @ M[2].T
rows = np.flatnonzero(~erased[:, n])

sol = np.linalg.lstsq(M[0][rows], rhs[rows], rcond=None)[0]
S[n] = np.rint(sol.real) + 1j*np.rint(sol.imag)
```

Across all 24 banks:

- minimum live receivers per frame: 8
- maximum live receivers per frame: 10
- maximum continuous residual before rounding: ~2.2e-11
- maximum verification difference after rounding: 0

So the recovered integer IQ source samples are exact.

---

## Step 4 — Fit the sweep registry

Each bank has 8 sources. `S_s[n] ≈ A[n] * exp(i*phi[n])`, with three exactly-zero interruption intervals per source. Inside each live segment,

\[
x = \frac{n}{8192}, \qquad
u = x + c\frac{x(1-x)}{16}, \qquad c \in \{-3,-2,-1,0,1,2,3\},
\]

\[
f(u) = \frac{P(u)}{1 + (\rho/4)u}, \qquad
P(u) = \sum_{k=0}^{d} c_k u^k.
\]

Modes:

| Banks | Mode | Degree | Allowed rho |
|---|---|---|---|
| 0..7 | Q | 2 | 0 |
| 8..15 | C | 3 | 0 |
| 16..23 | R | 3 | 1, 2, 3 |

For a contiguous live segment, recover phase increments:

```python
dphi = np.angle(z[n+1] * np.conj(z[n]))
f = dphi * 24000 / (2*np.pi)
```

For each candidate `(clock, rho)`, fit

\[
f(n)\,(1 + \rho u(n)/4) = \sum_k c_k u(n)^k
\]

per source, then round `c_k` to the lattice `[1, 16, 256, 4096]` (i.e. `c_k` is a multiple of `16^k`).

The true `(clock, rho)` gave an RMS error around 2.6 Hz per bank; wrong candidates were >14 Hz for bank 0 and >90 Hz elsewhere.

Recovered bank parameters:

| Bank | Mode | Clock | rho |
|---:|:---:|---:|---:|
| 0 | Q | 0 | 0 |
| 1 | Q | +2 | 0 |
| 2 | Q | -1 | 0 |
| 3 | Q | -3 | 0 |
| 4 | Q | +1 | 0 |
| 5 | Q | -3 | 0 |
| 6 | Q | 0 | 0 |
| 7 | Q | -1 | 0 |
| 8 | C | -2 | 0 |
| 9 | C | +2 | 0 |
| 10 | C | +3 | 0 |
| 11 | C | +2 | 0 |
| 12 | C | -1 | 0 |
| 13 | C | +2 | 0 |
| 14 | C | -2 | 0 |
| 15 | C | +3 | 0 |
| 16 | R | +3 | 2 |
| 17 | R | -3 | 2 |
| 18 | R | +1 | 2 |
| 19 | R | -1 | 2 |
| 20 | R | +3 | 3 |
| 21 | R | -1 | 2 |
| 22 | R | -3 | 2 |
| 23 | R | +1 | 1 |

All 192 recovered numerator vectors are listed in Appendix A.

---

## Step 5 — Find registered edges and solve the route

For two distinct numerators in the same bank, subtract them. Up to sign, a registered pair has

\[
\Delta P(u) = g \prod_i (16u - r_i).
\]

For Q (quadratic): two roots, `r1 in 1..4`, `r2 in 12..15`, `g in 3..9`.
For C/R (cubic): three roots, `r1 in 1..4`, `r2 in 5..11`, `r3 in 12..15`, `g in 1..3`.

For every matching pair:

- `source = first root - 1`
- `destination = last root - 12`
- Q: `tag = g - 3`
- C/R: `tag = middle root - 5`
- `D(x) = g * product(x - r)`
- `area_ticks = 12 * sum of |definite integrals of D(x)| between consecutive roots|`
- edge record:
  `[bank, mode, rho_quarters, lexicographically smaller coefficient vector, larger vector, source, destination, tag, g, area_ticks]`

Each of the 24 banks had exactly four matching pairs.

### Route constraints

Choose one edge per bank, in increasing bank order, such that:

- bank 0 edge source = `start = 2`
- destination of bank `b` = source of bank `b+1`
- bank 23 edge destination = `finish = 1`
- `sum(area_ticks) mod 65521 = 18769`
- `sum((b+1)*(area_ticks + 19*tag + 7*g + 11*source + 13*destination)) mod 65519 = 31463`

A meet-in-the-middle split after bank 11 found exactly one solution.

Node chain:

```text
2 -> 1 -> 1 -> 2 -> 1 -> 2 -> 2 -> 3 -> 1 -> 2 -> 3 -> 1 -> 0
  -> 0 -> 2 -> 1 -> 3 -> 0 -> 0 -> 2 -> 3 -> 3 -> 3 -> 2 -> 1
```

Selected edge indices (within each bank's four registered edges):

```text
[3, 2, 0, 1, 2, 0, 3, 1, 0, 1, 0, 2, 3, 2, 0, 1, 1, 3, 1, 0, 3, 3, 3, 2]
```

The selected 24 edge records form compact ASCII JSON material of length 1580:

```
sha256(mercy_material.json) =
2180dd3bff9a0fe295a860ae973646733a5925c3ffa6652a489f9a842c84b768
```

Key = that SHA-256 digest. Stream = HMAC-SHA256(key, counter as unsigned 4-byte big-endian), counter from 0. XOR with `sealed_audit.ciphertext_hex` and verify `plaintext_sha256`:

```
sha256(mercy_audit_plain.bin) =
f169778fc446cb6a0afe4dca416fe79f2cbda036ba044d6dc52847eaec2d8007
```

The audit plaintext is a 17,574-byte JSON document titled `"Cross-bank phase audit"`.

---

## Step 6 — Solve the cross-bank phase audit

The audit defines a projection for a recovered numerator `P(u) = sum c_k u^k` of degree `d` at integer `x`:

\[
\operatorname{proj}(P,x,m) = \sum_{k=0}^{d} c_k x^k 16^{d-k} \pmod m.
\]

This is `16^d * P(x/16) mod m`; the denominator is not used.

For each bank, sort its eight recovered coefficient vectors lexicographically and index them `0..7`.

The audit has 113 rows. Each row selects two banks, evaluates the chosen left and right equations at printed points, applies one of:

- `sum`: `x + y`
- `difference`: `x - y`
- `product`: `x * y`
- `sum_twice`: `x + 2*y`

modulo the row modulus, compares with `observed`, and charges `weight` if it disagrees.

Choose one equation index per bank to minimize total weight; ties broken by lexicographically smallest 24-index sequence. Since rows only connect banks `b` to `b+1` or `b+2`, a DP over the last two chosen indices has only 8×8 = 64 states per bank.

Result:

- minimum weighted disagreement: **48** (matches `minimum_weighted_disagreement`)
- chosen index sequence:
  `(6, 7, 1, 5, 4, 5, 2, 4, 7, 6, 3, 6, 7, 0, 7, 3, 4, 0, 1, 0, 1, 1, 0, 7)`
- disagreeing rows: 11, weights
  `[2, 7, 3, 5, 3, 2, 6, 7, 5, 4, 4]`, sum 48.

### Terminal material

For each bank, build:

```text
[bank_index, mode, rho_quarters,
 chosen_coefficient_vector,
 its authenticated intersection partner vector,
 source, destination, tag, scale (= g), area_ticks]
```

where the partner is taken from the four registered pairs, regardless of the earlier route edge selected for that bank.

Chosen vectors:

```text
0  [5220, 32, -256]               1  [6812, -2960, 3840]
2  [2946, -624, 256]              3  [5488, 2624, -256]
4  [4812, 96, -2816]              5  [5210, -3696, 1024]
6  [4420, 112, -1536]             7  [5924, 3312, -1280]
8  [4996, 1632, -768, 0]          9  [7476, -672, -1024, -4096]
10 [4292, -6432, 14592, -8192]    11 [4964, -128, 0, 0]
12 [7311, -752, 5120, -4096]      13 [3312, 3696, -12544, 8192]
14 [7301, -1600, 7168, -8192]     15 [5380, 32, 512, -4096]
16 [6636, -11312, 23040, -16384]  17 [4516, 896, -768, 0]
18 [3636, -800, 1024, 0]          19 [2756, 4112, -11264, 8192]
20 [4580, 576, 512, -4096]        21 [3940, 1824, -1280, 0]
22 [2708, 1632, -6144, 4096]      23 [7232, -4096, 16640, -12288]
```

Compact JSON length: 1563.

```
sha256(mercy_terminal_material.json) =
9da266c7c4161c1dd1d63c8d57c1f1f14598d04a871f0b93eddc4c24e10633f0
```

Using the same SHA-256/HMAC stream derivation decrypts `sealed_polarity_ledger`:

```
sha256(mercy_polarity_ledger_plain.bin) =
4991766f21839767dc3f7f592b8e8843f1768a59778440513f51e7fd5d0aee59
```

---

## Step 7 — Solve the polarity ledger

The ledger says:

- In ascending bank order, take the **three** lexicographically smallest authenticated edge records from banks `0..7`.
- Take the **two** lexicographically smallest authenticated edge records from banks `8..23`.
- That gives `8*3 + 16*2 = 56` entries.

Edge arrays are compared lexicographically with numeric integer comparison and lexicographic nested-array comparison. (Python list/tuple comparison matches this.)

For each original edge record `e`:

```python
s = json.dumps(e, separators=(",", ":"), ensure_ascii=True)
w_e = int.from_bytes(hashlib.sha256(s.encode("ascii")).digest()[:24], "big")
```

Each `w_e` is a 192-bit unsigned big-endian integer from the first 24 SHA-256 bytes.

Choose one bit `b_e in {0,1}` per entry so that:

\[
\sum_{e=0}^{55} b_e w_e = 69752255953940420707029292134640983032037590546727247913773.
\]

### LLL subset-sum solve

This is a low-density subset sum: 56 weights of 192 bits, density ≈ 0.29. Use the standard embedding with rows:

```text
[2*I_56 | w_0 ... w_55]
[1 ... 1 | T]
```

A subset `S` produces the short lattice vector

```text
sum_{i in S} row_i - row_56 = (2*x_i - 1, sum(S) - T)
```

which is all ±1 with last coordinate 0. Sympy LLL recovered that vector immediately (norm 56).

Recovered polarity bits:

```text
[1, 1, 0, 1, 0, 1, 1, 0, 0, 0, 1, 1, 1, 1, 1, 0,
 0, 0, 1, 1, 0, 1, 0, 0, 1, 1, 0, 0, 1, 0, 1, 0,
 1, 1, 1, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 1, 0,
 1, 0, 0, 0, 1, 0, 1, 1]
```

(27 ones; exact weighted sum equals the decimal checksum.)

For each entry with bit 1, swap the two coefficient vectors in the edge record; keep every other field. The resulting 56-record compact JSON array is 3606 bytes:

```
sha256(mercy_final_material.json) =
ca3b7250e9205613e857202737a6471d1513aa766dafa064c56a62ebc806faa5
```

Use it as the last SHA-256/HMAC envelope key with `final_envelope`. Verify:

```
sha256(mercy_final_plain.bin) =
6f59be620a25ce6648410557097a06d1c402785a7826034feb74a1e996e432e5
```

Plaintext:

```text
BYPASS_CTF{7h3_r3pl4y_4w4k35_wh47_7h3_w0rld_f0r907}
```

---

## Flag

```text
BYPASS_CTF{7h3_r3pl4y_4w4k35_wh47_7h3_w0rld_f0r907}
```

Reads as: *the replay awakes what the world forgot*.

---

## Reference Solver Pipeline

The solve was split into reproducible stages. All paths below are relative to the challenge solving workspace; each stage consumes the output of the previous one.

| Stage | Script / core operation | Output |
|---|---|---|
| RIFF metadata | parse `fmt `, `MRCY`, `data` chunks | `meta` JSON |
| Symbol decoding | `decode_mercy.py` | `mercy_syms.npy` (980×35 symbols) |
| `F_257` page repair + zlib | `recover_mercy.py` (Berlekamp–Welch, 32×32 modular solve) | `mercy_coeffs.npy`, `mercy_archive.bin` |
| Pass/wiring/lag discovery | `parse_passes.py` (8 wirings × lag 0..31, 11-frame sync, address decode) | `mercy_passes.pkl` |
| Calibration consensus + demixing | `reconstruct_sources.py`; `solve_banks_all.py` | `mercy_banks.npz` (`S`, `M`) |
| Sweep fitting | `fit_sweeps.py` (clock/rho search, lattice rounding) | `mercy_sweeps.json` |
| Intersection pairs | `find_edges.py` | `mercy_edges.json`, `mercy_edge_meta.json` |
| Route + first envelope | `save_route.py` / `solve_route_mitm.py` | `mercy_route_indices.json`, `mercy_material.json`, `mercy_audit_plain.bin` |
| Audit selection + second envelope | `solve_audit.py` (64-state DP, lexicographic tie-break) | `mercy_terminal_material.json`, `mercy_polarity_ledger_plain.bin` |
| Subset-sum + final envelope | `solve_polarity.py` (LLL embedding of 56×192-bit weights) | `mercy_final_material.json`, `mercy_final_plain.bin` |

### Minimal end-to-end checks

```python
# 1. Symbol page index must be a permutation of 0..979
syms = np.load("mercy_syms.npy")
assert np.all(syms[:, 0] == 256)
idx = syms[:, 1] + 257 * syms[:, 2]
assert sorted(idx.tolist()) == list(range(980))

# 2. Recovered archive must inflate and parse
raw = np.load("mercy_coeffs.npy").astype(np.uint8).tobytes()[:23514]
archive = zlib.decompress(raw)
assert hashlib.sha256(archive).hexdigest() == \
    "a4d98c1ebff22e61daf0423cd86a37fe07cad50d1ad350f16cd019ec6a5daa30"

# 3. Every bank must reconstruct all live observations with zero integer error
#    (reconstruct_sources.solve_bank returns maxfrac == 0)
# 4. Route must be unique and satisfy both modular checks
assert sum(route_areas) % 65521 == 18769
assert sum(route_terms) % 65519 == 31463

# 5. Audit minimum must equal the archive's stated minimum
assert audit_dp_minimum == 48

# 6. Polarity subset-sum must be exact
assert sum(bit * weight for bit, weight in zip(bits, weights)) == int(checksum_decimal)

# 7. Final envelope plaintext hash must match
assert hashlib.sha256(final_plaintext).hexdigest() == \
    "6f59be620a25ce6648410557097a06d1c402785a7826034feb74a1e996e432e5"
```

## Verification Summary

| Artifact | Length | SHA-256 |
|---|---:|---|
| `mercy_archive.bin` | 39,314 | `a4d98c1ebff22e61daf0423cd86a37fe07cad50d1ad350f16cd019ec6a5daa30` |
| `mercy_material.json` (route material) | 1,580 | `2180dd3bff9a0fe295a860ae973646733a5925c3ffa6652a489f9a842c84b768` |
| `mercy_audit_plain.bin` | 17,574 | `f169778fc446cb6a0afe4dca416fe79f2cbda036ba044d6dc52847eaec2d8007` |
| `mercy_terminal_material.json` | 1,563 | `9da266c7c4161c1dd1d63c8d57c1f1f14598d04a871f0b93eddc4c24e10633f0` |
| `mercy_polarity_ledger_plain.bin` | 1,166 | `4991766f21839767dc3f7f592b8e8843f1768a59778440513f51e7fd5d0aee59` |
| `mercy_final_material.json` | 3,606 | `ca3b7250e9205613e857202737a6471d1513aa766dafa064c56a62ebc806faa5` |
| `mercy_final_plain.bin` | 51 | `6f59be620a25ce6648410557097a06d1c402785a7826034feb74a1e996e432e5` |

Other checks:

- 980/980 pages decode with pilot 256.
- Page indices form a permutation of `0..979`.
- Every bank has 8 sources, 10 receivers, and at least 8 live receivers per frame.
- All live observation equations verify with zero difference after integer rounding.
- All 24 banks yield exactly four registered edges.
- The route constraints give exactly one 24-edge path.
- The audit DP minimum is 48, matching `minimum_weighted_disagreement = 48`.
- The 56 polarity weights match the checksum exactly.

---

## Appendix A — Recovered Numerators

Format: `Bxx MODE clock=±c rho=r` followed by the 8 numerator coefficient vectors (ascending powers) in source order.

```text
B00 Q clock=+0 rho=0 [5220, 32, -256] [2884, -1472, 1280] [4188, 2848, -512] [4980, 1872, -1536] [4548, 544, 1536] [5136, 848, -512] [3079, -2752, 2560] [5584, -1872, 1536]
B01 Q clock=+2 rho=0 [4868, -1856, -1024] [5304, 1600, -3584] [4764, -896, -2048] [5716, 272, -256] [5846, -928, 1024] [6812, -2960, 3840] [6596, -944, 1536] [5556, -704, -1280]
B02 Q clock=-1 rho=0 [3764, -1504, 256] [4260, 736, 256] [6740, -3312, 1280] [2820, 192, -512] [6516, -1264, -768] [3848, -2272, 1024] [2946, -624, 256] [4335, -544, 1536]
B03 Q clock=-3 rho=0 [2964, 1904, 512] [5299, -1184, 3584] [3172, -16, 2560] [4948, 1120, 1280] [5605, -2016, 768] [5488, 2624, -256] [5332, -224, -1024] [5540, 1728, 768]
B04 Q clock=+1 rho=0 [6948, 160, -1280] [3972, 1728, 0] [6696, 2464, -3584] [4812, 96, -2816] [3804, 2816, -1024] [3092, -2560, 2048] [4980, -1440, -1280] [2980, -1536, 1024]
B05 Q clock=-3 rho=0 [4690, -96, 256] [4126, -3392, 2304] [6708, 640, -1792] [4564, 720, -512] [6996, -896, -256] [5210, -3696, 1024] [4916, -1792, -768] [3748, -944, 0]
B06 Q clock=+0 rho=0 [4420, 112, -1536] [4615, -1168, -256] [6584, -432, 2560] [4352, 432, 768] [5124, -1392, -768] [4854, 336, -2304] [6404, 720, 1536] [4196, 1456, -256]
B07 Q clock=-1 rho=0 [6036, 1392, 768] [5924, 3312, -1280] [3976, -1120, -256] [5092, -1776, 256] [4700, 240, -1536] [3716, 240, -1536] [6408, -48, -512] [6564, -864, 256]
B08 C clock=-2 rho=0 [3476, -5872, 11520, -4096] [3620, -1232, 1280, 0] [3004, 5072, -14336, 12288] [3140, -1904, 256, 4096] [3620, -1456, -512, 4096] [3360, 1584, -5120, 4096] [4744, 4384, -7168, 4096] [4996, 1632, -768, 0]
B09 C clock=+2 rho=0 [7073, 5296, -14848, 8192] [5988, 304, 512, -4096] [4796, -7088, 13056, -4096] [7268, 1312, -256, -4096] [5583, 3616, -6400, 0] [8151, -7152, 16640, -16384] [3956, -304, -768, 4096] [7476, -672, -1024, -4096]
B10 C clock=+3 rho=0 [3252, 672, 768, 0] [6992, -3696, 6656, -8192] [4276, -784, -512, 4096] [6628, -960, 512, -4096] [5596, -1840, 4864, -4096] [4292, -6432, 14592, -8192] [3156, 6768, -14848, 12288] [5316, 496, -1024, 0]
B11 C clock=+2 rho=0 [4444, 5872, -13312, 8192] [4804, 1360, 1280, -4096] [4964, -128, 0, 0] [3476, -1168, 768, 4096] [3860, -5520, 12032, -4096] [5669, -9776, 18432, -12288] [4724, -1568, -768, 0] [4262, 7600, -18432, 12288]
B12 C clock=-1 rho=0 [7311, -752, 5120, -4096] [5004, -3344, 9728, -4096] [3228, 5824, -17408, 16384] [3588, -992, 256, 4096] [7220, 1024, -256, 0] [6544, 1120, -6912, 8192] [4836, -16, -1024, 4096] [6676, -1360, -768, 4096]
B13 C clock=+2 rho=0 [5380, 608, 512, -4096] [3768, -2080, 4096, 0] [3312, 3696, -12544, 8192] [5652, 496, 1536, -4096] [3684, -416, -1280, 4096] [7272, -10592, 23040, -16384] [5476, -1248, 5888, -8192] [3508, -112, -1280, 0]
B14 C clock=-2 rho=0 [7301, -1600, 7168, -8192] [4676, -1280, -256, 4096] [4466, 1104, -6400, 8192] [5498, 6192, -12288, 4096] [2940, 2528, -7680, 8192] [6356, -688, 1536, -4096] [3060, 240, -1536, 4096] [7028, 816, 1280, -4096]
B15 C clock=+3 rho=0 [2708, 160, -1536, 4096] [3020, -5840, 15360, -8192] [5380, 32, 512, -4096] [4570, 8816, -19456, 8192] [6324, 272, 512, 0] [6520, -1968, 6400, -4096] [6436, 1712, 0, -4096] [5536, 11312, -20736, 8192]
B16 R clock=+3 rho=2 [6636, -11312, 23040, -16384] [7572, -5952, 11776, -8192] [4836, 688, 768, -4096] [6308, 1856, 256, -4096] [6980, -6656, 18688, -8192] [5692, 5920, -7168, 0] [7092, -1856, 1024, 0] [5828, 1792, 256, 4096]
B17 R clock=-3 rho=2 [4672, -2208, 9472, -8192] [4884, 752, 1280, 4096] [4516, 896, -768, 0] [6772, 752, 0, 0] [6868, 1664, 768, 4096] [6592, 4448, -13824, 12288] [5004, -1712, 10496, -4096] [7132, -3296, 13056, -4096]
B18 R clock=+1 rho=2 [4052, 0, -768, 4096] [3636, -800, 1024, 0] [3711, 1360, -6912, 8192] [3704, 2688, -7168, 8192] [3828, -864, -1024, 4096] [3412, 3488, -10752, 8192] [3844, 64, -768, 4096] [4430, -7152, 17664, -8192]
B19 R clock=-1 rho=2 [4468, -4928, 14592, -4096] [2756, 4112, -11264, 8192] [5315, -9216, 20224, -12288] [4226, 2688, -9216, 8192] [4356, 32, 512, 0] [3748, 1120, 1280, 4096] [3476, -1840, 1536, 0] [4100, 720, -512, 0]
B20 R clock=+3 rho=3 [5412, -5440, 13312, -12288] [7338, -5600, 19456, -8192] [6708, 1552, 1024, 4096] [4580, 576, 512, -4096] [4756, -672, 1536, 4096] [4276, 2720, -5376, 8192] [4840, 11360, -24576, 12288] [6820, -1552, -1536, 0]
B21 R clock=-1 rho=2 [3940, 1824, -1280, 0] [5248, -12224, 23040, -8192] [6644, -1040, 1024, 0] [5284, -2192, 8448, -8192] [4804, 1200, 1536, -4096] [5260, -6784, 14080, -8192] [3268, 688, 0, 4096] [6280, 1696, -5120, 4096]
B22 R clock=-3 rho=2 [7020, 2032, -5120, 4096] [3156, -1568, 512, 0] [3476, 7840, -13824, 8192] [2708, 1632, -6144, 4096] [7236, -368, 768, 0] [3668, -160, -768, 0] [4596, 288, 512, 0] [4508, -7168, 16896, -12288]
B23 R clock=+1 rho=1 [5996, 8032, -19968, 16384] [7232, -4096, 16640, -12288] [6692, 1232, 1280, 0] [5564, -6160, 17152, -8192] [4714, -2352, 9984, -8192] [4628, 1856, -1280, 4096] [7076, -1040, 0, 4096] [4324, 1456, -768, 0]
```

## Appendix B — Selected Route Records

```text
0  [0,"Q",0,[4980,1872,-1536],[5136,848,-512],2,1,1,4,8000]
1  [1,"Q",0,[5716,272,-256],[5846,-928,1024],1,1,2,5,13310]
2  [2,"Q",0,[3764,-1504,256],[3848,-2272,1024],1,2,0,3,10368]
3  [3,"Q",0,[4948,1120,1280],[5299,-1184,3584],2,1,6,9,18000]
4  [4,"Q",0,[4812,96,-2816],[4980,-1440,-1280],1,2,3,6,20736]
5  [5,"Q",0,[4564,720,-512],[4690,-96,256],2,2,0,3,7986]
6  [6,"Q",0,[4854,336,-2304],[5124,-1392,-768],2,3,3,6,20736]
7  [7,"Q",0,[3716,240,-1536],[3976,-1120,-256],3,1,2,5,7290]
8  [8,"C",0,[3140,-1904,256,4096],[3476,-5872,11520,-4096],1,2,1,2,18944]
9  [9,"C",0,[5583,3616,-6400,0],[5988,304,512,-4096],2,3,4,1,7776]
10 [10,"C",0,[3252,672,768,0],[4292,-6432,14592,-8192],3,1,5,2,5994]
11 [11,"C",0,[3476,-1168,768,4096],[3860,-5520,12032,-4096],1,0,3,2,8096]
12 [12,"C",0,[6544,1120,-6912,8192],[6676,-1360,-768,4096],0,0,6,1,12021]
13 [13,"C",0,[3312,3696,-12544,8192],[3508,-112,-1280,0],0,2,2,2,21674]
14 [14,"C",0,[7028,816,1280,-4096],[7301,-1600,7168,-8192],2,1,2,1,4048]
15 [15,"C",0,[4570,8816,-19456,8192],[5380,32,512,-4096],1,3,4,3,32511]
16 [16,"R",2,[7092,-1856,1024,0],[7572,-5952,11776,-8192],3,0,0,2,6204]
17 [17,"R",2,[6868,1664,768,4096],[7132,-3296,13056,-4096],0,0,6,2,24042]
18 [18,"R",2,[3412,3488,-10752,8192],[3636,-800,1024,0],0,2,3,2,21674]
19 [19,"R",2,[3748,1120,1280,4096],[4468,-4928,14592,-4096],2,3,3,2,16412]
20 [20,"R",3,[4840,11360,-24576,12288],[6820,-1552,-1536,0],3,3,6,3,18891]
21 [21,"R",2,[4804,1200,1536,-4096],[5284,-2192,8448,-8192],3,3,3,1,6297]
22 [22,"R",2,[3668,-160,-768,0],[4508,-7168,16896,-12288],3,2,0,3,24114]
23 [23,"R",1,[4628,1856,-1280,4096],[5564,-6160,17152,-8192],2,1,3,3,11250]
```
