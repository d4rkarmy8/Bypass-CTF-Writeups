# Forbidden Signal

> **Standalone writeup.** This document contains the complete solution narrative, every solver
> source file, all recovered answers and verification values, and the final flag inline.
> No external workspace files are required to follow or reproduce the solution.
>
> **Recovered flag:** `BYPASS_CTF{053407e2800721e405e47803e978b8a6}`

**Author:** Jack Sparrow  
**Points:** 150  
**Flag:** `BYPASS_CTF{053407e2800721e405e47803e978b8a6}`

## Description

A checkpoint radio authenticator signs every patrol log with AES-GCM. The implementation reuses the same nonce for every transmission from the post. Two signed patrol logs (`ct1`/`tag1` and `ct2`/`tag2`) were intercepted under the same nonce, along with the AAD and ciphertext of a third unseen transmission (`target_aad`/`target_ct`). The AES key is not known and is not needed: forge a valid GCM authentication tag for the target transmission.

## Attachment

the challenge handout `transmissions.json` (432 bytes, SHA-256 `4bf8553d97272de5271848a8f319e22015bc268c94b1c38b42a3e6c43738e812`):

```json
{
  "nonce": "9b923edfaf5abc4ebfcdbe5e",
  "aad1": "",
  "ct1": "627085b9e9348f46961cdae50e158384",
  "tag1": "1108326fbadd057297973b50563d8022",
  "aad2": "",
  "ct2": "627085b9e9348f46961cdae50e158084",
  "tag2": "9c5b20f3569e9896681a71f9685f8eb7",
  "target_aad": "636865636b706f696e742d636c6561722d7369676e616c",
  "target_ct": "a5a5f1c8f55daa17399f96b8f5e349e54afc20a0ec9090631b5c33da54660601e7ad60cf7a06b16e9dfe455c9a6629fb"
}
```

## Vulnerability: AES-GCM nonce reuse

For a fixed key `K` and nonce, AES-GCM computes the authentication tag as

```text
tag = GHASH_H(AAD, CT) XOR E_K(J0)
```

where `H = E_K(0^128)` is the GHASH subkey and `S = E_K(J0)` is the same mask for every message encrypted under that nonce. Reusing the nonce makes `S` cancel between two tags:

```text
tag1 XOR tag2 = GHASH_H(A1, C1) XOR GHASH_H(A2, C2)
```

Both intercepted messages have empty AAD and one 16-byte ciphertext block, and their ciphertexts have the same length. The GHASH length block therefore also cancels, leaving

```text
tag1 XOR tag2 = (C1 XOR C2) * H^2        in GF(2^128)
```

so `H^2 = (tag1 XOR tag2) / (C1 XOR C2)`. Squaring is a bijection in `GF(2^128)`, so `H` is recovered uniquely as the 127-fold Frobenius inverse of `H^2`. With `H` known, the mask `S = tag1 XOR GHASH_H(A1, C1)` and the forged tag `S XOR GHASH_H(target_aad, target_ct)` follow without the AES key.

## Recovered values

```text
nonce                 = 9b923edfaf5abc4ebfcdbe5e
C1 XOR C2             = 00000000000000000000000000000300
tag1 XOR tag2         = 8d53129cec439de4ff8d4aa93e620e95
H^2                   = 9e583bf673d5d4185a806e244f7009ac
H                     = e2032769e3f7a4366054554d6d02e010
S = E_K(J0)           = 16c50c5ddd77686e7710f2d7c3f07bf1
GHASH_H(target)       = 13f10bbf5d70498a72f48ad42a88c357
forged tag            = 053407e2800721e405e47803e978b8a6
```

`target_aad` decodes to the ASCII string `checkpoint-clear-signal` (23 bytes) and `target_ct` is 48 bytes (three AES blocks). The target tag is `S XOR GHASH_H(target_aad, target_ct)`:

```text
16c50c5ddd77686e7710f2d7c3f07bf1
XOR 13f10bbf5d70498a72f48ad42a88c357
= 053407e2800721e405e47803e978b8a6
```

## Solve

The `solve.py` source in Appendix A implements GF(2^128) multiplication with the GCM reduction polynomial `x^128 + x^7 + x^2 + x + 1` (`REDUCTION = 0xE1...00`), inversion by exponentiation to `2^128 - 2`, square root by 127 repeated squarings, and GHASH with 16-byte padding plus the 64+64-bit AAD/ciphertext bit-length block.

```bash
python3 solve.py
```

Output (also recorded in the `solver_output.txt` entry in Appendix C):

```text
[*] nonce: 9b923edfaf5abc4ebfcdbe5e (reused for both transcripts)
[*] ct1=16 bytes, ct2=16 bytes, target_ct=48 bytes
[+] H_squared_matches: True
[+] tag_delta_matches: True
[+] tag1_mask_matches: True
[+] tag2_mask_matches: True
[+] recovered GHASH subkey H = e2032769e3f7a4366054554d6d02e010
[+] recovered mask S = 16c50c5ddd77686e7710f2d7c3f07bf1
[+] forged tag = 053407e2800721e405e47803e978b8a6
BYPASS_CTF{053407e2800721e405e47803e978b8a6}
```

## Verification

- `H^2` equals both `(tag1 XOR tag2) / (C1 XOR C2)` and `H * H`.
- `GHASH_H(A1, C1) XOR GHASH_H(A2, C2) == tag1 XOR tag2`.
- `S = tag1 XOR GHASH_H(A1, C1)` reproduces `tag2` under the second transcript.
- The GF(2^128) GHASH implementation was cross-checked against NIST AES-GCM test case 2 (`H = 66e94bd4ef8a2c3b884cfa59ca342b2e`, `GHASH_H(C) = f38cbb1ad69223dcc3457ae5b6b0f885`).
- The recovered forged tag is `053407e2800721e405e47803e978b8a6`, giving the accepted flag above.

## Self-Contained Reproduction Guide

- **Final flag:** `BYPASS_CTF{053407e2800721e405e47803e978b8a6}`
- **Solver/verification code:** included in Appendix A (`solve.py`).
- **Recovered answers and flags:** reproduced verbatim in Appendix B.
- **Extracted inputs/working values:** reproduced in Appendix C where textual and compact; large original challenge media/archives remain the original challenge handouts and are fully parsed by the included solver code.

The appendices are part of this writeup; nothing below depends on files outside this document.

## Appendix A — Complete Solver and Verification Source Code

The following source listings are complete. Paths such as `data/...`, `answers/...`, or `/tmp/...` inside the code are working-directory locations used during the original run; every algorithm, constant, table, and parsing step is included here.

### `scripts/solve.py`

````python
#!/usr/bin/env python3
"""Solve Forbidden Signal: AES-GCM nonce reuse authentication-tag forgery.

Two AES-GCM ciphertexts/tags were produced under the same nonce.  For the same
key and nonce the GCM authentication mask E_K(J0) cancels in the tag XOR:

    tag1 ^ tag2 = GHASH_H(A1, C1) ^ GHASH_H(A2, C2)

With equal (here empty) AAD and equal ciphertext lengths, the length block also
cancels, leaving tag1 ^ tag2 = (C1 ^ C2) * H^2 in GF(2^128).  This recovers the
GHASH subkey H without the AES key.  The mask S = tag1 ^ GHASH_H(A1, C1) and a
forged tag S ^ GHASH_H(target_aad, target_ct) then follow directly.
"""
import json
import sys
from pathlib import Path

# GCM field: GF(2^128) with polynomial x^128 + x^7 + x^2 + x + 1.
# Blocks are big-endian integers; the right-shift algorithm below uses
# bit 127 as the polynomial constant term, so the multiplicative identity is
# 1 << 127 rather than integer 1.
REDUCTION = 0xE1000000000000000000000000000000
IDENTITY = 1 << 127
BLOCK = 16


def gf_mul(x: int, y: int) -> int:
    z = 0
    for i in range(127, -1, -1):
        if (y >> i) & 1:
            z ^= x
        if x & 1:
            x = (x >> 1) ^ REDUCTION
        else:
            x >>= 1
    return z


def gf_square(x: int) -> int:
    return gf_mul(x, x)


def gf_inv(x: int) -> int:
    if x == 0:
        raise ZeroDivisionError("0 has no inverse in GF(2^128)")
    # x^(2^128 - 2), exponentiation by squaring in GF(2^128)
    result = IDENTITY
    base = x
    exponent = (1 << 128) - 2
    while exponent:
        if exponent & 1:
            result = gf_mul(result, base)
        base = gf_square(base)
        exponent >>= 1
    return result


def gf_sqrt(x: int) -> int:
    # Frobenius squaring is a bijection in GF(2^128): a^(2^128) = a, so
    # sqrt(x) = x^(2^127), obtained by 127 repeated squarings.
    y = x
    for _ in range(127):
        y = gf_square(y)
    return y


def block_int(data: bytes) -> int:
    if len(data) != BLOCK:
        raise ValueError(f"expected {BLOCK} bytes, got {len(data)}")
    return int.from_bytes(data, "big")


def ghash(h: int, aad: bytes, ciphertext: bytes) -> int:
    """GCM GHASH_H(A, C), including zero padding and the 64+64-bit length block."""
    aad_padded = aad + b"\x00" * (-len(aad) % BLOCK)
    ct_padded = ciphertext + b"\x00" * (-len(ciphertext) % BLOCK)
    y = 0
    for offset in range(0, len(aad_padded), BLOCK):
        y = gf_mul(y ^ block_int(aad_padded[offset:offset + BLOCK]), h)
    for offset in range(0, len(ct_padded), BLOCK):
        y = gf_mul(y ^ block_int(ct_padded[offset:offset + BLOCK]), h)
    length_block = ((len(aad) * 8) << 64) | (len(ciphertext) * 8)
    y = gf_mul(y ^ length_block, h)
    return y


def solve(transmissions: dict) -> dict:
    aad1 = bytes.fromhex(transmissions["aad1"])
    ct1 = bytes.fromhex(transmissions["ct1"])
    tag1 = block_int(bytes.fromhex(transmissions["tag1"]))
    aad2 = bytes.fromhex(transmissions["aad2"])
    ct2 = bytes.fromhex(transmissions["ct2"])
    tag2 = block_int(bytes.fromhex(transmissions["tag2"]))
    target_aad = bytes.fromhex(transmissions["target_aad"])
    target_ct = bytes.fromhex(transmissions["target_ct"])

    if len(ct1) != len(ct2) or len(aad1) != len(aad2):
        raise ValueError("ciphertext/AAD lengths must match for the simple H^2 form")

    cipher_delta = block_int(ct1) ^ block_int(ct2)
    tag_delta = tag1 ^ tag2

    # tag_delta = (C1 ^ C2) * H^2  =>  H^2 = tag_delta / (C1 ^ C2)
    h_squared = gf_mul(tag_delta, gf_inv(cipher_delta))
    h = gf_sqrt(h_squared)
    if gf_square(h) != h_squared:
        raise ValueError("GHASH subkey recovery failed")
    if (ghash(h, aad1, ct1) ^ ghash(h, aad2, ct2)) != tag_delta:
        raise ValueError("recovered H does not reproduce the tag difference")

    # The nonce-reuse mask S = E_K(J0) is identical for every tag under this nonce.
    mask = tag1 ^ ghash(h, aad1, ct1)
    if (mask ^ ghash(h, aad2, ct2)) != tag2:
        raise ValueError("recovered mask does not reproduce tag2")

    forged_tag = mask ^ ghash(h, target_aad, target_ct)
    forged_tag_hex = forged_tag.to_bytes(BLOCK, "big").hex()
    flag = f"BYPASS_CTF{{{forged_tag_hex}}}"

    return {
        "nonce": transmissions["nonce"],
        "h_hex": h.to_bytes(BLOCK, "big").hex(),
        "mask_S_hex": mask.to_bytes(BLOCK, "big").hex(),
        "forged_tag_hex": forged_tag_hex,
        "flag": flag,
        "verification": {
            "H_squared_matches": gf_square(h) == h_squared,
            "tag_delta_matches": (ghash(h, aad1, ct1) ^ ghash(h, aad2, ct2)) == tag_delta,
            "tag1_mask_matches": (mask ^ ghash(h, aad1, ct1)) == tag1,
            "tag2_mask_matches": (mask ^ ghash(h, aad2, ct2)) == tag2,
            "C1_xor_C2": f"{cipher_delta:032x}",
            "tag1_xor_tag2": f"{tag_delta:032x}",
        },
    }


def main() -> None:
    here = Path(__file__).resolve().parent.parent
    path = Path(sys.argv[1]) if len(sys.argv) > 1 else here / "attachments" / "transmissions.json"
    transmissions = json.loads(path.read_text())

    print(f"[*] input: {path}", file=sys.stderr)
    print(f"[*] nonce: {transmissions['nonce']} (reused for both transcripts)", file=sys.stderr)
    print(f"[*] ct1={len(bytes.fromhex(transmissions['ct1']))} bytes, "
          f"ct2={len(bytes.fromhex(transmissions['ct2']))} bytes, "
          f"target_ct={len(bytes.fromhex(transmissions['target_ct']))} bytes", file=sys.stderr)

    result = solve(transmissions)
    for key, value in result["verification"].items():
        print(f"[+] {key}: {value}", file=sys.stderr)
    print(f"[+] recovered GHASH subkey H = {result['h_hex']}", file=sys.stderr)
    print(f"[+] recovered mask S = {result['mask_S_hex']}", file=sys.stderr)
    print(f"[+] forged tag = {result['forged_tag_hex']}", file=sys.stderr)
    print(result["flag"])


if __name__ == "__main__":
    main()
````


## Appendix B — Complete Recovered Answers, Flags, and Canonical Values

Every recovered answer/flag file used by this challenge is reproduced below verbatim (except the human-readable answer index, which is represented by the actual answer files and the narrative above).

### `answers/flag.txt`

````text
BYPASS_CTF{053407e2800721e405e47803e978b8a6}
````


## Appendix C — Extracted Inputs, Metadata, and Working Values

The following textual input files, extracted metadata, solution structures, and notes are included verbatim so the writeup is self-contained. Byte-identical copies are shown once per path; large binary challenge handouts are not expanded into the text, but their complete parsing and recovery logic is in Appendix A.

### `attachments/transmissions.json`

````json
{
  "nonce": "9b923edfaf5abc4ebfcdbe5e",
  "aad1": "",
  "ct1": "627085b9e9348f46961cdae50e158384",
  "tag1": "1108326fbadd057297973b50563d8022",
  "aad2": "",
  "ct2": "627085b9e9348f46961cdae50e158084",
  "tag2": "9c5b20f3569e9896681a71f9685f8eb7",
  "target_aad": "636865636b706f696e742d636c6561722d7369676e616c",
  "target_ct": "a5a5f1c8f55daa17399f96b8f5e349e54afc20a0ec9090631b5c33da54660601e7ad60cf7a06b16e9dfe455c9a6629fb"
}
````

### `data/solution.json`

````json
{
  "challenge": "Forbidden Signal",
  "category": "crypto",
  "author": "Jack Sparrow",
  "points": 150,
  "nonce": "9b923edfaf5abc4ebfcdbe5e",
  "nonce_reuse": true,
  "aad1": "",
  "ct1": "627085b9e9348f46961cdae50e158384",
  "tag1": "1108326fbadd057297973b50563d8022",
  "aad2": "",
  "ct2": "627085b9e9348f46961cdae50e158084",
  "tag2": "9c5b20f3569e9896681a71f9685f8eb7",
  "target_aad": "636865636b706f696e742d636c6561722d7369676e616c",
  "target_aad_ascii": "checkpoint-clear-signal",
  "target_aad_len": 23,
  "target_ct": "a5a5f1c8f55daa17399f96b8f5e349e54afc20a0ec9090631b5c33da54660601e7ad60cf7a06b16e9dfe455c9a6629fb",
  "target_ct_len": 48,
  "ct1_len": 16,
  "ct2_len": 16,
  "ct1_xor_ct2": "00000000000000000000000000000300",
  "tag1_xor_tag2": "8d53129cec439de4ff8d4aa93e620e95",
  "ghash_subkey_H": "e2032769e3f7a4366054554d6d02e010",
  "H_squared": "9e583bf673d5d4185a806e244f7009ac",
  "mask_S_EK_J0": "16c50c5ddd77686e7710f2d7c3f07bf1",
  "ghash1": "07cd3e3267aa6d1ce087c98795cdfbd3",
  "ghash2": "8a9e2cae8be9f0f81f0a832eabaff546",
  "ghash_target": "13f10bbf5d70498a72f48ad42a88c357",
  "forged_tag": "053407e2800721e405e47803e978b8a6",
  "flag": "BYPASS_CTF{053407e2800721e405e47803e978b8a6}",
  "method": "AES-GCM nonce reuse: tag1 XOR tag2 = (C1 XOR C2) * H^2; recover H by GF(2^128) square root, recover mask S = tag1 XOR GHASH_H(A1,C1), forge S XOR GHASH_H(target_aad,target_ct)",
  "field": {
    "name": "GF(2^128)",
    "reduction_polynomial": "x^128 + x^7 + x^2 + x + 1",
    "reduction_constant_right_shift": "0xe1000000000000000000000000000000",
    "identity_integer": "0x80000000000000000000000000000000"
  },
  "verification": {
    "H_squared_matches": true,
    "tag_delta_matches": true,
    "tag1_mask_matches": true,
    "tag2_mask_matches": true,
    "nist_gcm_test_case_2_ghash_match": true
  }
}
````

### `data/transmissions.json`

````json
{
  "nonce": "9b923edfaf5abc4ebfcdbe5e",
  "aad1": "",
  "ct1": "627085b9e9348f46961cdae50e158384",
  "tag1": "1108326fbadd057297973b50563d8022",
  "aad2": "",
  "ct2": "627085b9e9348f46961cdae50e158084",
  "tag2": "9c5b20f3569e9896681a71f9685f8eb7",
  "target_aad": "636865636b706f696e742d636c6561722d7369676e616c",
  "target_ct": "a5a5f1c8f55daa17399f96b8f5e349e54afc20a0ec9090631b5c33da54660601e7ad60cf7a06b16e9dfe455c9a6629fb"
}
````

### `notes/flag_verification.txt`

````text
challenge=Forbidden Signal
category=crypto
points=150
author=Jack Sparrow
attachment=transmissions.json
attachment_size=432
attachment_sha256=4bf8553d97272de5271848a8f319e22015bc268c94b1c38b42a3e6c43738e812
nonce=9b923edfaf5abc4ebfcdbe5e
nonce_reused_for_all_transmissions=true
aad1_len=0
ct1_len=16
tag1=1108326fbadd057297973b50563d8022
aad2_len=0
ct2_len=16
tag2=9c5b20f3569e9896681a71f9685f8eb7
target_aad_len=23
target_aad_ascii=checkpoint-clear-signal
target_ct_len=48
ct1_xor_ct2=00000000000000000000000000000300
tag1_xor_tag2=8d53129cec439de4ff8d4aa93e620e95
ghash_subkey_H=e2032769e3f7a4366054554d6d02e010
H_squared=9e583bf673d5d4185a806e244f7009ac
mask_S_EK_J0=16c50c5ddd77686e7710f2d7c3f07bf1
ghash1=07cd3e3267aa6d1ce087c98795cdfbd3
ghash2=8a9e2cae8be9f0f81f0a832eabaff546
ghash_target=13f10bbf5d70498a72f48ad42a88c357
forged_tag=053407e2800721e405e47803e978b8a6
H_squared_matches=true
tag_delta_matches=true
tag1_mask_matches=true
tag2_mask_matches=true
nist_gcm_test_case_2_ghash_match=true
flag=BYPASS_CTF{053407e2800721e405e47803e978b8a6}
````

### `notes/solver_output.txt`

````text
[*] input: challenge/transmissions.json
[*] nonce: 9b923edfaf5abc4ebfcdbe5e (reused for both transcripts)
[*] ct1=16 bytes, ct2=16 bytes, target_ct=48 bytes
[+] H_squared_matches: True
[+] tag_delta_matches: True
[+] tag1_mask_matches: True
[+] tag2_mask_matches: True
[+] C1_xor_C2: 00000000000000000000000000000300
[+] tag1_xor_tag2: 8d53129cec439de4ff8d4aa93e620e95
[+] recovered GHASH subkey H = e2032769e3f7a4366054554d6d02e010
[+] recovered mask S = 16c50c5ddd77686e7710f2d7c3f07bf1
[+] forged tag = 053407e2800721e405e47803e978b8a6
BYPASS_CTF{053407e2800721e405e47803e978b8a6}
````
