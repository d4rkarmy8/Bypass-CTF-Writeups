# number station

> **Standalone writeup.** This document contains the complete solution narrative, every solver
> source file, all recovered answers and verification values, and the final flag inline.
> No external workspace files are required to follow or reproduce the solution.
>
> **Recovered flag:** `BYPASS_CTF{sm00th_ord3rs_sp1ll_th3_wh0le_s3cr3t}`

**Author:** Jack Sparrow  
**Points:** 200  
**Flag:** `BYPASS_CTF{sm00th_ord3rs_sp1ll_th3_wh0le_s3cr3t}`

## Description

An old transmitter broadcasts on a dead frequency. Each cycle repeats a Diffie-Hellman beacon: a modulus `p`, generator `g = 2`, and public value `A`. The modulus was never rotated, and its multiplicative order was never checked for smoothness. Recover the private exponent and use it to decode the static.

## Attachment

the challenge handout `beacon.json` (467 bytes, SHA-256 `b9dadfda50cb38d1a50ae85308a1443aff1dcbbcfd930c6867e50c42f1726eef`):

```json
{
  "p": 60318045121614546593021883313670108271157273163644184521633933675026858969899505377780765944262144602742253929362598566489320461597691684005270862278069288699,
  "g": 2,
  "A": 49789990698175047260201700301668023410387965614621160643426675111883325144751157675358586591427310260710809775781824459573802839794132244606992685191479866225,
  "flag_ciphertext": "277587599634f885b30e094967d0cf4595dc4161b0f2a7ee52583857e2722e03c6ad883f9a39bc5636bc20b25490ab90"
}
```

## Vulnerability

`p` is a 525-bit prime, but `p - 1` is completely smooth: it factors into 17 distinct primes, each at most 34 bits.

```text
p-1 = 2 * 7174665863 * 15109127641 * 8354868023 * 904898101
    * 14484115433 * 2455863073 * 8579525827 * 17070904247
    * 10288003463 * 3914599631 * 15815676271 * 3786465197
    * 8712499427 * 5689296659 * 12819100267 * 4609161301
```

`g = 2` generates the full group modulo `p`. Because every prime factor of the group order is small, `a = log_g(A)` is recoverable with Pohlig-Hellman: solve the discrete logarithm in each prime-order subgroup with baby-step giant-step, then CRT-combine the residues.

## Solve

1. Factor `p - 1` with `sympy.factorint`.
2. For each prime factor `q` of `p - 1`:
   - `gamma = g^((p-1)/q) mod p`
   - `target = A^((p-1)/q) mod p`
   - solve `gamma^x = target` via BSGS; the largest subgroup order is `17070904247`, so BSGS needs only about `sqrt(q) <= 131k` steps.
3. Combine residues with CRT to get the 523-bit private exponent `a`.
4. Verify `pow(g, a, p) == A`.
5. Derive the AES key from the minimal big-endian encoding of `a`:
   - `raw = a.to_bytes((a.bit_length() + 7) // 8, "big")` (66 bytes)
   - `key = SHA256(raw)[:16]` = `1aa3de70b844f18354efe63720e61d67`
6. Decrypt `flag_ciphertext` with **AES-128-CTR** using a zero 16-byte nonce/initial counter.
7. The 48-byte plaintext is:

```text
BYPASS_CTF{sm00th_ord3rs_sp1ll_th3_wh0le_s3cr3t}
```

## Verification

- `p` is prime; `p - 1` factors completely into 17 small primes; largest is 34 bits.
- `pow(g, a, p) == A` verified.
- AES-CTR decryption yields exactly 48 printable bytes with the expected `BYPASS_CTF{...}` format.
- Local solver: the `solve.py` source in Appendix A.

## Self-Contained Reproduction Guide

- **Final flag:** `BYPASS_CTF{sm00th_ord3rs_sp1ll_th3_wh0le_s3cr3t}`
- **Solver/verification code:** included in Appendix A (`solve.py`).
- **Recovered answers and flags:** reproduced verbatim in Appendix B.
- **Extracted inputs/working values:** reproduced in Appendix C where textual and compact; large original challenge media/archives remain the original challenge handouts and are fully parsed by the included solver code.

The appendices are part of this writeup; nothing below depends on files outside this document.

## Appendix A — Complete Solver and Verification Source Code

The following source listings are complete. Paths such as `data/...`, `answers/...`, or `/tmp/...` inside the code are working-directory locations used during the original run; every algorithm, constant, table, and parsing step is included here.

### `scripts/solve.py`

````python
#!/usr/bin/env python3
"""Solve Number Station: Pohlig-Hellman DLP over a smooth-prime-order group + AES-CTR."""
import hashlib
import json
import math
import sys
from pathlib import Path

import sympy
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes


def bsgs(gamma, target, order, p):
    """Baby-step giant-step for an element of prime order `order`."""
    m = math.isqrt(order) + 1
    table = {}
    value = 1
    for j in range(m):
        if value not in table:
            table[value] = j
        value = value * gamma % p

    factor = pow(gamma, -m, p)
    cur = target
    for i in range(m + 1):
        if cur in table:
            x = i * m + table[cur]
            if x < order and pow(gamma, x, p) == target:
                return x
        cur = cur * factor % p
    raise ValueError("BSGS failed")


def crt(residues, moduli):
    x, mod = 0, 1
    for r, q in zip(residues, moduli):
        t = ((r - x) % q) * pow(mod, -1, q) % q
        x += mod * t
        mod *= q
    return x % mod


def main():
    path = Path(sys.argv[1]) if len(sys.argv) > 1 else Path(__file__).resolve().parent.parent / "attachments" / "beacon.json"
    beacon = json.loads(path.read_text())
    p, g, A = beacon["p"], beacon["g"], beacon["A"]
    ct = bytes.fromhex(beacon["flag_ciphertext"])

    if not sympy.isprime(p):
        raise SystemExit("p is not prime")

    factors = sympy.factorint(p - 1)
    print(f"[*] p is {p.bit_length()} bits; p-1 has {len(factors)} distinct prime factors", file=sys.stderr)
    print(f"[*] largest factor is {max(factors).bit_length()} bits", file=sys.stderr)
    if any(e != 1 for e in factors.values()):
        raise SystemExit("this solver expects square-free p-1")

    residues, moduli = [], []
    for q in sorted(factors):
        gamma = pow(g, (p - 1) // q, p)
        target = pow(A, (p - 1) // q, p)
        xq = 0 if q == 2 and target == 1 else (1 if q == 2 else bsgs(gamma, target, q, p))
        residues.append(xq)
        moduli.append(q)
        print(f"[*] log mod {q} = {xq}", file=sys.stderr)

    a = crt(residues, moduli)
    if pow(g, a, p) != A:
        raise SystemExit("DLP verification failed")
    print(f"[+] private exponent a = {a}", file=sys.stderr)

    raw = a.to_bytes((a.bit_length() + 7) // 8, "big")
    key = hashlib.sha256(raw).digest()[:16]
    print(f"[+] AES key = {key.hex()}", file=sys.stderr)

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
BYPASS_CTF{sm00th_ord3rs_sp1ll_th3_wh0le_s3cr3t}
````


## Appendix C — Extracted Inputs, Metadata, and Working Values

The following textual input files, extracted metadata, solution structures, and notes are included verbatim so the writeup is self-contained. Byte-identical copies are shown once per path; large binary challenge handouts are not expanded into the text, but their complete parsing and recovery logic is in Appendix A.

### `attachments/beacon.json`

````json
{
  "p": 60318045121614546593021883313670108271157273163644184521633933675026858969899505377780765944262144602742253929362598566489320461597691684005270862278069288699,
  "g": 2,
  "A": 49789990698175047260201700301668023410387965614621160643426675111883325144751157675358586591427310260710809775781824459573802839794132244606992685191479866225,
  "flag_ciphertext": "277587599634f885b30e094967d0cf4595dc4161b0f2a7ee52583857e2722e03c6ad883f9a39bc5636bc20b25490ab90"
}
````

### `data/beacon.json`

````json
{
  "p": 60318045121614546593021883313670108271157273163644184521633933675026858969899505377780765944262144602742253929362598566489320461597691684005270862278069288699,
  "g": 2,
  "A": 49789990698175047260201700301668023410387965614621160643426675111883325144751157675358586591427310260710809775781824459573802839794132244606992685191479866225,
  "flag_ciphertext": "277587599634f885b30e094967d0cf4595dc4161b0f2a7ee52583857e2722e03c6ad883f9a39bc5636bc20b25490ab90"
}
````

### `data/solution.json`

````json
{
  "challenge": "Number Station",
  "p": 60318045121614546593021883313670108271157273163644184521633933675026858969899505377780765944262144602742253929362598566489320461597691684005270862278069288699,
  "g": 2,
  "A": 49789990698175047260201700301668023410387965614621160643426675111883325144751157675358586591427310260710809775781824459573802839794132244606992685191479866225,
  "p_minus_1_factors": {
    "2": 1,
    "7174665863": 1,
    "15109127641": 1,
    "8354868023": 1,
    "904898101": 1,
    "14484115433": 1,
    "2455863073": 1,
    "8579525827": 1,
    "17070904247": 1,
    "10288003463": 1,
    "3914599631": 1,
    "15815676271": 1,
    "3786465197": 1,
    "8712499427": 1,
    "5689296659": 1,
    "12819100267": 1,
    "4609161301": 1
  },
  "private_exponent_a": 21780433637965628836084848596627405323855816698082972782865722890555319278921894231822207972962053786162564535038237524613241337666954674896953392010511879556,
  "a_bits": 523,
  "shared_check": true,
  "a_big_endian_bytes": "0658757df9348959084ebf804b91d26e8ea066c3ab20b9bd23e2ffc42abd8c7fe7fdf458777ce7d68f0f6bc8013408357561c98391bc79d9c2b203930dcf3f818d84",
  "aes_key_sha256_first16": "1aa3de70b844f18354efe63720e61d67",
  "cipher_mode": "AES-CTR, zero nonce/initial counter",
  "flag_ciphertext": "277587599634f885b30e094967d0cf4595dc4161b0f2a7ee52583857e2722e03c6ad883f9a39bc5636bc20b25490ab90",
  "plaintext_hex": "4259504153535f4354467b736d303074685f6f72643372735f7370316c6c5f7468335f7768306c655f7333637233747d",
  "flag": "BYPASS_CTF{sm00th_ord3rs_sp1ll_th3_wh0le_s3cr3t}",
  "plaintext_ascii": "BYPASS_CTF{sm00th_ord3rs_sp1ll_th3_wh0le_s3cr3t}"
}
````

### `notes/flag_verification.txt`

````text
challenge=Number Station
points=200
author=Jack Sparrow
attachment=beacon.json
attachment_size=467
attachment_sha256=b9dadfda50cb38d1a50ae85308a1443aff1dcbbcfd930c6867e50c42f1726eef
p_bits=525
p_is_prime=true
p_minus_1_smooth=true
largest_factor_bits=34
dlp_method=Pohlig-Hellman + BSGS per prime factor + CRT
private_exponent_bits=523
verify_g_pow_a_eq_A=true
aes_key_sha256_first_16=1aa3de70b844f18354efe63720e61d67
aes_mode=AES-CTR
aes_nonce=zero
plaintext_len=48
flag=BYPASS_CTF{sm00th_ord3rs_sp1ll_th3_wh0le_s3cr3t}
````
