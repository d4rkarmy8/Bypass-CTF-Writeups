# Half a key

> **Standalone writeup.** This document contains the complete solution narrative, every solver
> source file, all recovered answers and verification values, and the final flag inline.
> No external workspace files are required to follow or reproduce the solution.
>
> **Recovered flag:** `BYPASS_CTF{c0ppersm1th_sees_th3_h4lf_y0u_h1d}`

**Author:** Jack Sparrow  
**Points:** 150  
**Flag:** `BYPASS_CTF{c0ppersm1th_sees_th3_h4lf_y0u_h1d}`

## Description

A courier's keybox uses RSA-1024 to wrap a radio key. During a supply raid you recovered the public modulus, the public exponent, the wrapped (encrypted) key material, and a damaged copy of the private prime p -- the top bits survived, the bottom bits did not.

You do not have the whole prime. You do not need the whole prime.

Factor the modulus, recover the key, and read what it protects.

## Attachment

the challenge handout `leak.json` (650 bytes, SHA-256 `ecd3c06f2f2ead9b78394e8f8161a94b4975f3423da534909e6d6c0a19278188`):

```json
{
  "N": 69222243016175957101543187920208475243958492932826462965740547978978324690143676716545102387905289145046843242080269259776070129671004195508303497828854944413324704343284232305479702860805172836950510856780871699912799637500765037572742788928344957978688906024347940808717853263258394520221376233257591146087,
  "e": 65537,
  "p_high_bits_known": 7212671156148854390667666473692023028287141217499783485378228203843011996401424340187910658974180568346737666824415317305525779502885529739986484802355200,
  "unknown_bits": 200,
  "flag_ciphertext": "d43f54a229109eba13cf5298069df68fb4ddd9bb4cefe4030c74068f87f98c74f28ef4c527e8ede572b276310a"
}
```

## Vulnerability

`p_high_bits_known` is the damaged prime `p` with its low `unknown_bits = 200` bits zeroed (it is divisible by exactly `2^200`). Therefore:

```text
p = p_high_bits_known + x,   0 <= x < 2^200
```

`N` is 1023 bits and `p` is a 512-bit factor, so `N^(1/4) ≈ 2^255.75`. Since the unknown part is only `2^200 < N^(1/4)`, Coppersmith's factoring-with-high-bits theorem applies with `beta = 1/2`.

## Solve

### 1. Recover the missing bits with Coppersmith

Take the monic polynomial `f(x) = x + p_high_bits_known`, which has the small root `x` modulo the unknown factor `p | N`. Using the Howgrave–Graham construction with `X = 2^200`, `m = 3`, `t = 3` (a 6-dimensional lattice):

```text
g_i(x) = N^(m-i) * f(x)^i,        i = 0 .. m-1
h_j(x) = x^j * f(x)^m,            j = 0 .. t-1
```

Substitute `x -> X*x` to build the integer lattice basis, run LLL, unscale the shortest row and find its integer roots. The valid root is:

```text
x = 614536646317710055448007604011020257642502632855452107806323  (199 bits)
```

This gives the full prime and its cofactor:

```text
p = 7212671156148854390667666473692023028287141217499783485378228203843011996401424340187910658974795104993055376879863324909536799760528032372841936910161523
q = 9597310277644294605369627293700357909280038800007026412245713021451478126083150297220683490628224582372949131288515376852952526656255410359977719912587069
```

Both are 512-bit primes and `p * q == N`.

### 2. Recover the radio key

The AES key is the first 16 bytes of big-endian `p`, i.e. the top 128 bits of the prime:

```text
key = 89b6cd5edabddfc89a675210862ad7dd
```

Those bytes are also the top 16 bytes of `p_high_bits_known`, which is why the missing bottom 200 bits are not actually needed for the key ("You do not have the whole prime. You do not need the whole prime"). Coppersmith recovers the whole prime anyway and verifies the factorization.

### 3. Decrypt the flag

`flag_ciphertext` is 45 bytes — not a 128-byte RSA block — and is encrypted with **AES-128-CTR** using the key above, a zero nonce and initial counter 0:

```python
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

key = p.to_bytes(64, "big")[:16]
dec = Cipher(algorithms.AES(key), modes.CTR(b"\x00" * 16)).decryptor()
flag = dec.update(bytes.fromhex(leak["flag_ciphertext"])) + dec.finalize()
```

The 45-byte plaintext is:

```text
BYPASS_CTF{c0ppersm1th_sees_th3_h4lf_y0u_h1d}
```

## Verification

- `p` and `q` are 512-bit primes; `p * q == N`.
- `p - p_high_bits_known = x` is 199 bits and `< 2^200`.
- The AES key equals the first 16 bytes of `p` and the first 16 bytes of `p_high_bits_known`.
- Re-encrypting the 45-byte flag with the same AES-CTR key reproduces the exact `flag_ciphertext`.
- Local solver: the `solve.py` source in Appendix A (about 12 s for the exact LLL).

## Self-Contained Reproduction Guide

- **Final flag:** `BYPASS_CTF{c0ppersm1th_sees_th3_h4lf_y0u_h1d}`
- **Solver/verification code:** included in Appendix A (`solve.py`).
- **Recovered answers and flags:** reproduced verbatim in Appendix B.
- **Extracted inputs/working values:** reproduced in Appendix C where textual and compact; large original challenge media/archives remain the original challenge handouts and are fully parsed by the included solver code.

The appendices are part of this writeup; nothing below depends on files outside this document.

## Appendix A — Complete Solver and Verification Source Code

The following source listings are complete. Paths such as `data/...`, `answers/...`, or `/tmp/...` inside the code are working-directory locations used during the original run; every algorithm, constant, table, and parsing step is included here.

### `scripts/solve.py`

````python
#!/usr/bin/env python3
"""Solve Half a key: Coppersmith partial-prime RSA + AES-128-CTR.

Input JSON gives N, e, p_high_bits_known (p with the low unknown_bits cleared)
and flag_ciphertext.  Since N is ~1024 bits and the unknown part of p is only
200 bits (< N^(1/4) ~ 2^256), Coppersmith/Howgrave-Graham small-root recovery
finds the missing bits x in p = p_high + x.

The 45-byte flag_ciphertext is AES-128-CTR encrypted with the first 16 bytes
of big-endian p as the key (zero nonce / zero initial counter).
"""
import json
import sys
from fractions import Fraction
from math import comb
from pathlib import Path

from sympy import Poly, ZZ, symbols, isprime
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes


def lll_reduce(basis, delta=Fraction(3, 4)):
    """Exact rational LLL for small, very-large-integer lattices."""
    B = [list(map(int, row)) for row in basis]
    n = len(B)

    def dot(u, v):
        return sum(a * b for a, b in zip(u, v))

    def nearest_int(q):
        if q >= 0:
            return (2 * q.numerator + q.denominator) // (2 * q.denominator)
        return -((2 * (-q.numerator) + q.denominator) // (2 * q.denominator))

    def gram_schmidt():
        bstar = []
        mu = [[Fraction(0)] * n for _ in range(n)]
        norms = []
        for i in range(n):
            v = [Fraction(x) for x in B[i]]
            for j in range(i):
                denom = dot(bstar[j], bstar[j])
                mu[i][j] = dot(B[i], bstar[j]) / denom
                v = [v[k] - mu[i][j] * bstar[j][k] for k in range(len(v))]
            bstar.append(v)
            norms.append(dot(v, v))
        return mu, norms

    mu, norms = gram_schmidt()
    k = 1
    while k < n:
        for j in range(k - 1, -1, -1):
            if abs(mu[k][j]) > Fraction(1, 2):
                q = nearest_int(mu[k][j])
                B[k] = [B[k][i] - q * B[j][i] for i in range(len(B[k]))]
                for l in range(j):
                    mu[k][l] -= q * mu[j][l]
                mu[k][j] -= q
        if norms[k] >= (delta - mu[k][k - 1] ** 2) * norms[k - 1]:
            k += 1
        else:
            B[k], B[k - 1] = B[k - 1], B[k]
            mu, norms = gram_schmidt()
            k = max(k - 1, 1)
    return B


def build_lattice(N, p0, X, m, t):
    """Basis for g_i(x)=N^(m-i) f(x)^i, h_j(x)=x^j f(x)^m with x -> X*x."""
    n = m + t
    rows = []
    for i in range(m):
        coeff = [0] * n
        for k in range(i + 1):
            coeff[k] = comb(i, k) * X**k * p0 ** (i - k) * N ** (m - i)
        rows.append(coeff)
    base = [comb(m, k) * X**k * p0 ** (m - k) for k in range(m + 1)]
    for j in range(t):
        coeff = [0] * n
        for k, val in enumerate(base):
            coeff[k + j] = val * X**j
        rows.append(coeff)
    return rows


def coppersmith_high_bits(N, p0, X, m=3, t=3):
    n = m + t
    reduced = lll_reduce(build_lattice(N, p0, X, m, t))
    x = symbols("x")
    for row in reduced:
        # undo the x -> X*x scaling with common denominator X^(n-1)
        coeffs = [row[k] * X ** (n - 1 - k) for k in range(n)]
        while len(coeffs) > 1 and coeffs[-1] == 0:
            coeffs.pop()
        if len(coeffs) <= 1:
            continue
        poly = Poly(list(reversed(coeffs)), x, domain=ZZ)
        for r in poly.ground_roots():
            if getattr(r, "is_Integer", False):
                cand = int(r)
                if 0 <= cand < X and N % (p0 + cand) == 0:
                    return cand
    raise RuntimeError("Coppersmith root not found")


def main():
    path = (Path(sys.argv[1]) if len(sys.argv) > 1
            else Path(__file__).resolve().parent.parent / "attachments" / "leak.json")
    leak = json.loads(path.read_text())
    N, e = leak["N"], leak["e"]
    p0, unknown = leak["p_high_bits_known"], leak["unknown_bits"]
    ct = bytes.fromhex(leak["flag_ciphertext"])
    X = 1 << unknown

    print(f"[*] N is {N.bit_length()} bits; unknown low bits = {unknown}; X = 2^{unknown}", file=sys.stderr)
    print(f"[*] N^(1/4) = 2^{N.bit_length() / 4:.2f}; Coppersmith bound satisfied: {unknown < N.bit_length() / 4}", file=sys.stderr)

    x = coppersmith_high_bits(N, p0, X, m=3, t=3)
    p = p0 + x
    q = N // p
    if not (isprime(p) and isprime(q) and p * q == N):
        raise SystemExit("factorization verification failed")

    print(f"[+] x = {x} ({x.bit_length()} bits)", file=sys.stderr)
    print(f"[+] p = {p}", file=sys.stderr)
    print(f"[+] q = {q}", file=sys.stderr)

    key = p.to_bytes((p.bit_length() + 7) // 8, "big")[:16]
    print(f"[+] radio key (top 16 bytes of p) = {key.hex()}", file=sys.stderr)

    decryptor = Cipher(algorithms.AES(key), modes.CTR(b"\x00" * 16)).decryptor()
    pt = decryptor.update(ct) + decryptor.finalize()
    print(pt.decode())


if __name__ == "__main__":
    main()
````


## Appendix B — Complete Recovered Answers, Flags, and Canonical Values

Every recovered answer/flag file used by this challenge is reproduced below verbatim (except the human-readable answer index, which is represented by the actual answer files and the narrative above).

### `answers/flag.txt`

````text
BYPASS_CTF{c0ppersm1th_sees_th3_h4lf_y0u_h1d}
````


## Appendix C — Extracted Inputs, Metadata, and Working Values

The following textual input files, extracted metadata, solution structures, and notes are included verbatim so the writeup is self-contained. Byte-identical copies are shown once per path; large binary challenge handouts are not expanded into the text, but their complete parsing and recovery logic is in Appendix A.

### `attachments/leak.json`

````json
{
  "N": 69222243016175957101543187920208475243958492932826462965740547978978324690143676716545102387905289145046843242080269259776070129671004195508303497828854944413324704343284232305479702860805172836950510856780871699912799637500765037572742788928344957978688906024347940808717853263258394520221376233257591146087,
  "e": 65537,
  "p_high_bits_known": 7212671156148854390667666473692023028287141217499783485378228203843011996401424340187910658974180568346737666824415317305525779502885529739986484802355200,
  "unknown_bits": 200,
  "flag_ciphertext": "d43f54a229109eba13cf5298069df68fb4ddd9bb4cefe4030c74068f87f98c74f28ef4c527e8ede572b276310a"
}
````

### `data/leak.json`

````json
{
  "N": 69222243016175957101543187920208475243958492932826462965740547978978324690143676716545102387905289145046843242080269259776070129671004195508303497828854944413324704343284232305479702860805172836950510856780871699912799637500765037572742788928344957978688906024347940808717853263258394520221376233257591146087,
  "e": 65537,
  "p_high_bits_known": 7212671156148854390667666473692023028287141217499783485378228203843011996401424340187910658974180568346737666824415317305525779502885529739986484802355200,
  "unknown_bits": 200,
  "flag_ciphertext": "d43f54a229109eba13cf5298069df68fb4ddd9bb4cefe4030c74068f87f98c74f28ef4c527e8ede572b276310a"
}
````

### `data/solution.json`

````json
{
  "challenge": "Half a key",
  "N": 69222243016175957101543187920208475243958492932826462965740547978978324690143676716545102387905289145046843242080269259776070129671004195508303497828854944413324704343284232305479702860805172836950510856780871699912799637500765037572742788928344957978688906024347940808717853263258394520221376233257591146087,
  "e": 65537,
  "p_high_bits_known": 7212671156148854390667666473692023028287141217499783485378228203843011996401424340187910658974180568346737666824415317305525779502885529739986484802355200,
  "unknown_bits": 200,
  "N_bits": 1023,
  "p_high_known_bits": 312,
  "coppersmith": {
    "method": "Howgrave-Graham / Coppersmith univariate small root",
    "polynomial": "f(x) = x + p_high_bits_known, root modulo p dividing N",
    "beta": "1/2",
    "m": 3,
    "t": 3,
    "lattice_dimension": 6,
    "degree": 1,
    "X": "2^200",
    "N_fourth_root_bits": 255.75
  },
  "recovered_low_bits_x": 614536646317710055448007604011020257642502632855452107806323,
  "x_bits": 199,
  "p": 7212671156148854390667666473692023028287141217499783485378228203843011996401424340187910658974795104993055376879863324909536799760528032372841936910161523,
  "q": 9597310277644294605369627293700357909280038800007026412245713021451478126083150297220683490628224582372949131288515376852952526656255410359977719912587069,
  "p_bits": 512,
  "q_bits": 512,
  "p_is_prime": true,
  "q_is_prime": true,
  "p_times_q_eq_N": true,
  "radio_key_hex": "89b6cd5edabddfc89a675210862ad7dd",
  "radio_key_source": "first 16 bytes of big-endian p (top 128 bits); identical to top 16 bytes of p_high_bits_known",
  "cipher_mode": "AES-128-CTR, zero nonce / zero initial counter",
  "flag_ciphertext": "d43f54a229109eba13cf5298069df68fb4ddd9bb4cefe4030c74068f87f98c74f28ef4c527e8ede572b276310a",
  "plaintext_hex": "4259504153535f4354467b633070706572736d3174685f736565735f7468335f68346c665f7930755f6831647d",
  "plaintext_len": 45,
  "flag": "BYPASS_CTF{c0ppersm1th_sees_th3_h4lf_y0u_h1d}",
  "plaintext_ascii": "BYPASS_CTF{c0ppersm1th_sees_th3_h4lf_y0u_h1d}"
}
````

### `notes/flag_verification.txt`

````text
challenge=Half a key
points=150
author=Jack Sparrow
attachment=leak.json
attachment_size=650
attachment_sha256=ecd3c06f2f2ead9b78394e8f8161a94b4975f3423da534909e6d6c0a19278188
N_bits=1023
e=65537
p_high_bits=512
p_high_v2=200
unknown_bits=200
x_bits=199
coppersmith_method=Howgrave-Graham univariate small root; m=3,t=3,dim=6,degree=1,X=2^200
recovered_x=614536646317710055448007604011020257642502632855452107806323
p_bits=512
q_bits=512
p_is_prime=true
q_is_prime=true
p_times_q_eq_N=true
radio_key_hex=89b6cd5edabddfc89a675210862ad7dd
radio_key_equals_top16_of_p_high=true
aes_mode=AES-128-CTR
aes_nonce=zero
aes_initial_counter=0
ciphertext_len=45
plaintext_len=45
reencrypt_matches=true
flag=BYPASS_CTF{c0ppersm1th_sees_th3_h4lf_y0u_h1d}
````
