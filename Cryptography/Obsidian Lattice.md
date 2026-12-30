# Obsidian Lattice

## Result

**Status: solved locally, with reproducible decryption.**

```text
BYPASS_CTF{obsidian_lattice_585116ffe1087faf5185db9c00b2f23a}
```

The flag above is the exact UTF-8 plaintext of archive entry 55. It is not a
guessed wrapper around an intermediate token. Two clean end-to-end runs
computed the same 108 canonical answers and produced byte-identical archive
plaintexts. A separate standard-library verifier independently reconstructs
the opening dispatch and replays the encrypted chain from the answer transcript.

No submission was made to a live CTF platform.

## Challenge

> The Fireflies concealed the results of a failed expedition in the records of an
> isolated research facility. Years later, the archive has resurfaced.
>
> Flag format: `BYPASS_CTF{...}`

**Supplied artifact:** [Obsidian_Lattice.json](Obsidian_Lattice.json)  
**Size:** 1,704,484 bytes  
**SHA-256:** `97d7b22cb11d69231cd8966a990bca9e0dce7096f7e56183b6fedb6895bc0907`

The file is self-contained. The opening puzzle is an FC9 finite-field instrument,
and its recovered dispatch unlocks a sequence of encrypted mathematical,
forensic, signal, and constraint-solving records.

## Files and reproduction

| File | Purpose |
|---|---|
| [solve_obsidian_lattice.py](solve_obsidian_lattice.py) | Full solver: reconstructs FC9 and computes every record answer. |
| [Obsidian_Lattice_Record_Index.md](Obsidian_Lattice_Record_Index.md) | All 108 original specifications, solution methods, exact canonical answers, and observation links. |
| [verify_obsidian_lattice.py](verify_obsidian_lattice.py) | Independent FC9 reconstruction and transcript-based archive replay; standard library only. |
| [test_obsidian_lattice.py](test_obsidian_lattice.py) | Eight regression tests, including synthetic damaged encodings and rejected corruptions. |
| [recovered/answers.json](recovered/answers.json) | Exact two-answer transcript for each of folios 1-54. |
| [recovered/fc9_audit.json](recovered/fc9_audit.json) | Field, calibrations, corrected polynomials, error indices, packet and dispatch CRC. |
| [recovered/archive_audit.json](recovered/archive_audit.json) | Sizes and SHA-256 values for all 55 decrypted entries. |
| [verification_summary.json](verification_summary.json) | Machine-readable verification results. |
| [FLAG.txt](FLAG.txt) | Exact terminal plaintext. |
| `MANIFEST.sha256` | Integrity manifest for the packaged files. |

Extract the whole ZIP to preserve the Markdown files' relative links.

### Full solution

Use Python 3.10 or later. The full solver needs NumPy, SciPy, SymPy and Pillow.

```bash
python3 -m pip install -r requirements.txt
python3 solve_obsidian_lattice.py Obsidian_Lattice.json --out recovered_new
```

Expected final output:

```text
BYPASS_CTF{obsidian_lattice_585116ffe1087faf5185db9c00b2f23a}
```

The solver writes progress and mathematical diagnostics to standard error. Its
standard output is the recovered flag. `recovered_new` is created as needed.

**Do not use `python -O`:** assertions check many of the mathematical constraints,
and the main entry point deliberately refuses optimized execution.

The full solver does **not** load `answers.json`, use a stored dispatch, or import
scripts from previous challenges. Reusable algorithm implementations were adapted
from earlier solutions, but all parameters and answers are computed from this
JSON's own decrypted observations. The complete source is embedded at the end of
this writeup as well as supplied separately.

The tested environment was Python 3.13.5 with NumPy 2.3.5, SciPy 1.17.0,
SymPy 1.14.0 and Pillow 12.3.0. `requirements-tested.txt` records those versions;
they are the tested environment, not a claim that they are the only usable versions.

### Independent replay and regression tests

```bash
python3 verify_obsidian_lattice.py Obsidian_Lattice.json \
  --answers recovered/answers.json \
  --reference recovered \
  --out replay_new

python3 test_obsidian_lattice.py
```

The verifier has no third-party dependencies. It independently solves the FC9
opening but **uses the supplied answer transcript for the inner puzzles**. Do not
confuse transcript replay with a second independent solution of all 108 puzzles.
The full solver is the component that recomputes those answers.

## 1. Identify the two layers

The top-level JSON has these relevant fields:

```text
instrument: FC9
bench_format: a,b,c,(ab+c) mod p
degree: 9
calibration_format: x,tag,y,export
sample_format: tag,export(sum),export(product)
packing: u16be coefficients; u16be length, data, crc32be, padding
streams: two streams
archive:
    control
    entries
```

The archive descriptor states:

```text
count: 55
domain: OL
sequence: 1-based
stream: XOR SHAKE256(domain ASCII || sequence u32be || previous UTF-8);
        inflate zlib
initial: recovered dispatch
previous: canonical record answers in printed order, joined by LF,
          no trailing LF
terminal: UTF-8 flag
```

The complete path is therefore:

```text
Infer the FC9 prime from damaged bench measurements
    -> recover affine input/output calibrations
    -> undo calibrated exports
    -> error-correct sum/product polynomial samples
    -> reconstruct unordered polynomial pairs
    -> pack their coefficients and validate CRC32
    -> recover the initial dispatch
    -> decrypt folio 1
    -> solve its two cryptograms
    -> use their exact answer text to decrypt folio 2
    -> repeat through folio 54
    -> decrypt entry 55 as the flag
```

There is no need to attack SHAKE256. The intended key material is recoverable by
solving the preceding experiments.

## 2. Recover the field despite the false bench rows

An authentic bench row `(a,b,c,r)` implies

```text
a*b + c = r (mod p)
```

so `p` divides `a*b+c-r`.

The tempting approach is the GCD of every residual, but it returns **1** here
because three rows are false. Instead, take pairwise residual GCDs, retain
plausible primes greater than the observed field values, and score each candidate
against all bench rows.

The uniquely supported prime is:

```text
p = 65539
```

It agrees with **15 of 18** bench rows. The bad rows are **0, 6 and 12**, using
zero-based indices in the original `bench` array.

For example, authentic row 1 is:

```text
50238 * 34158 + 61213 - 17641 = 1716073176
```

and that residual is divisible by 65539.

This field is slightly larger than 2^16. The final coefficient packing must
therefore separately check that selected coefficients fit in unsigned 16-bit
words; field membership alone is not enough.

## 3. Recover both affine calibrations in each stream

The calibration pairs reveal two independent affine functions over the field:

```text
tag(x)    = tag_gain*x + tag_bias       (mod p)
export(y) = export_gain*y + export_bias (mod p)
```

Any two distinct valid inputs determine a candidate gain and bias. Score all
candidate functions over the complete calibration set and retain the unique
majority model, rather than trusting the first two rows.

| Stream | Tag gain | Tag bias | Export gain | Export bias |
|---:|---:|---:|---:|---:|
| 0 | 28084 | 15766 | 5787 | 29412 |
| 1 | 11323 | 5544 | 57495 | 18135 |

The outliers are:

| Stream | Incorrect tag calibration indices | Incorrect export calibration indices |
|---:|---|---|
| 0 | `4` | `9,12` |
| 1 | `12` | `7,8` |

Indices are zero-based within each stream's 13 calibration rows. Thus each tag
model has 12 supporters, and each export model has 11 supporters.

Undo the calibration using modular inverses:

```python
x = (tag - tag_bias) * pow(tag_gain, -1, p) % p
sum_value = (stored_sum - export_bias) * pow(export_gain, -1, p) % p
product_value = (stored_product - export_bias) * pow(export_gain, -1, p) % p
```

The same export function is applied separately to the sum and product. Subtract
its bias once from each exported quantity; do not attempt to distribute the
affine transformation over the product.

## 4. Correct the sampled polynomials

Each stream hides two degree-nine polynomials `F(x)` and `G(x)`. Their identities
are not attached to the observations, but the symmetric functions are:

```text
S(x) = F(x) + G(x)       degree <= 9
P(x) = F(x) * G(x)       degree = 18
```

After unmasking, each stream supplies 44 triples `(x,S_observed,P_observed)`.
Both sum and product readings are wrong at seven sample positions.

| Stream | Corrupt sample indices, zero-based |
|---:|---|
| 0 | `3,5,16,22,37,41,42` |
| 1 | `0,9,13,16,17,24,36` |

### Berlekamp-Welch reconstruction

For a candidate error count `e`, introduce a monic error-locator polynomial:

```text
E(x) = e0 + e1*x + ... + x^e
```

and a numerator `Q` of degree at most `d+e`. For every sample `(xi,yi)`, impose:

```text
Q(xi) = yi * E(xi)
```

Once the leading coefficient of `E` is fixed to 1, these are linear equations
over the recovered prime field. Solve the system, divide `Q` by `E`, require
zero remainder and the requested degree bound, and verify the resulting
polynomial on every sample.

The solver tries possible error counts and accepts the validated reconstruction.
For both channels of both streams, the recovered error count is **7**.

There is enough redundancy: the unique-decoding limits are 17 errors for a
degree-nine polynomial and 12 for a degree-eighteen polynomial from 44 distinct
evaluation coordinates. Seven errors is below both limits.

The separate verifier uses a different reconstruction route: interpolate the
complete received polynomial, construct the product of `(x-xi)`, and apply a
polynomial extended-Euclidean decoder. It recovers the same `S` and `P`.

## 5. Recover the unordered polynomial pairs

Once `S` and `P` are known:

```text
D(x)^2 = S(x)^2 - 4*P(x) = (F(x)-G(x))^2
```

Compute the polynomial square root `D` over the field. Its leading coefficient
has two signs; the remaining coefficients follow recursively from highest
degree to lowest. Check the **entire** square identity, not just its leading
term.

Then:

```text
F = (S + D)/2 mod p
G = (S - D)/2 mod p
```

Changing the root sign only exchanges the two whole polynomials. It is not valid
to choose unrelated roots independently at each sample: that would mix the
original streams.

Two recovered pairs leave four possible within-pair orderings. The packet
checksum identifies the correct one.

## 6. Pack coefficients and recover the dispatch

Use coefficients in **constant-first order**, serialize each as unsigned 16-bit
big-endian, preserve stream order, and try exchanging each pair. Four polynomials
with ten coefficients each produce an 80-byte packet.

The winning ordered coefficient vectors are:

```text
P0:
57,17481,21328,16724,17224,11573,16696,17975,17204,13124

P1:
17973,17985,16950,16948,16689,16949,13622,12357,17988,13623

P2:
13122,16966,17218,13377,13108,14392,12855,13872,13874,17123

P3:
52659,7553,32397,39644,9062,64886,39832,53714,26925,51489
```

Parse:

```text
u16be payload_length
payload_length bytes of data
u32be CRC32(data)
remaining bytes: padding
```

Exactly one ordering passes the length, character and CRC checks:

```text
Packet length:   80 bytes
Length prefix:   0x0039 = 57 bytes
Stored CRC32:    e3cdb31d
Computed CRC32:  e3cdb31d
Trailing padding: 17 bytes
```

The recovered dispatch is:

```text
DISPATCH-5A8F7C43DF5FAB6B4A1B5560EFD573BBFCB4A3488276062B
```

**This is not the flag.** It is the initial `previous` string for archive entry 1.
Do not surround it with `BYPASS_CTF{...}` and do not hash it before using it.

## 7. Decrypt the answer-linked archive

The 55 entries are hexadecimal ciphertext strings in chronological order.
For sequence `s` and the previous canonical text:

```python
import hashlib
import zlib

def decrypt_entry(ciphertext_hex, sequence, previous):
    ciphertext = bytes.fromhex(ciphertext_hex)
    seed = (
        b"OL"
        + sequence.to_bytes(4, "big")
        + previous.encode("utf-8")
    )
    keystream = hashlib.shake_256(seed).digest(len(ciphertext))
    compressed = bytes(a ^ b for a, b in zip(ciphertext, keystream))
    return zlib.decompress(compressed)
```

The packaged implementation also requires complete consumption of exactly one
zlib stream; truncated, concatenated or trailing data is rejected.

Entries 1-54 decode to JSON with this structure:

```json
{
  "folio": 1,
  "cryptograms": [
    {
      "record": "record type",
      "specification": "rules and canonical answer format",
      "observations": [
        {"name": "example.json", "json": {"example": "data"}},
        {"name": "example.bin", "base64": "..."}
      ]
    },
    {
      "record": "second record type",
      "specification": "its rules",
      "observations": []
    }
  ]
}
```

The two answers are joined exactly as follows:

```python
previous = "\n".join([answer_to_first_record, answer_to_second_record])
```

The sequence counter is **1-based** and encoded as four big-endian bytes.
The prefix is the two ASCII bytes `OL`. The previous answers are UTF-8 text, not
JSON, not Base64, and not a digest. There is no separator between the prefix,
counter and previous text beyond their prescribed encoding.

### First folio: a worked key transition

The first record, **Differential Stream**, stores binary frames with the
big-endian header:

```text
sequence:u16
previous_plaintext_crc32:u32
payload_length:u16
plaintext_crc32:u32
```

Within each frame:

```python
mask = (parent_crc ^ (sequence * 41)) & 255
previous_plaintext_byte = 0
for stored_byte in encoded_payload:
    plaintext_byte = stored_byte ^ previous_plaintext_byte ^ mask
    previous_plaintext_byte = plaintext_byte
```

Validate each frame's length and plaintext CRC, enforce consecutive sequence
numbers and parent CRC links, and verify the complete archive digest.
The 48-byte slice starting at offset 256 is:

```text
I744ME4VZWTA7EN5YKIH3DLVDIFOF53TQXUE7ZN2X423VEL7
```

The second record, **Residue Chronicle**, has calibrated prime-clock channels.
Recover each affine calibration despite its damaged test vectors, invert the
main captures, and combine compatible residues with the Chinese remainder
theorem. Enforce the 150-bit integer bound and the SHA-256 of its 19-byte
big-endian representation, then identify the five bad capture channels.

Its canonical answer is:

```text
323994171167660542287463838394266589203189186|C03,C05,C09,C15,C21
```

Therefore, the exact `previous` string for decrypting entry 2 is:

```text
I744ME4VZWTA7EN5YKIH3DLVDIFOF53TQXUE7ZN2X423VEL7
323994171167660542287463838394266589203189186|C03,C05,C09,C15,C21
```

There is one LF between these lines and **no LF at the end**.

## 8. Solve all 108 cryptograms

The inner chain contains 54 two-record folios, representing 94 distinct puzzle
types. The later repeated types contain fresh data: reusing an earlier instance's
answer does not work.

The complete [record index](Obsidian_Lattice_Record_Index.md) gives every original
specification, its solving method, the exact answer and the corresponding
function in the solver. All 674 observation files are unpacked into the
appropriate `recovered/archive_NN/record_NN/` directories.

The following are particularly important reconstruction patterns.

### Transposed Bitplanes - folio 5

For each exported output bit `j`, infer a source bit `perm[j]` and a polarity:

```text
exported_bit[j] = original_bit[perm[j]] XOR polarity[j]
```

Test all eight possible source bits and both polarities using the calibration
pairs. Require a unique best match per output and a bijective permutation.

For this instance, exported bits 0 through 7 correspond to:

```text
source bits: 0,1,2,4,5,3,7,6
polarity:    0,0,0,0,0,1,0,0
```

Expand each `bit:u8,count:u32le` plane, reconstruct exported bytes, invert the
mapping and verify the archive SHA-256. The answer is the specified 48-byte slice:

```text
XVGJTRJ2GLFRBVV6RRVYGYSUVY4NCDGDI5LGYKBOMWH7H5HJ
```

### Calibration Film - folio 13

The PPM's red channel encodes one nibble per pixel. The median of each three-value
calibration identifies its prototype. Undo each row's recorded **left** shift by
rotating it **right**, then select the unique closest prototype.

Read the restored raster row-major, use the first symbol as the high nibble of
each byte, and discard padding after the declared size. Verify the complete
archive digest before extracting the answer.

```text
NPU35GXI6FBMQCIXATQYIUB26JCNHWYHCEI73YMNXR2XF56P
```

### Affine Transport - folios 32 and 49

The forward stream uses an invertible byte-affine map with feedback from the
**previous encoded byte**:

```text
encoded[i] = a*(plain[i] XOR encoded[i-1]) + b mod 256
```

Use the declared initial feedback for byte zero. Enumerate odd `a` values, infer
`b` by calibration voting, and require exactly six bad calibration pairs.

Invert with:

```python
plain_byte = ((encoded_byte - b) * pow(a, -1, 256) % 256) ^ previous_encoded_byte
```

The recovered `(a,b)` pairs are `(45,164)` in folio 32 and `(137,19)` in folio 49.
The archive SHA-256 validates the reconstructed bytes. Updating feedback with
the preceding plaintext instead would be wrong.

### Extension Field Bus - folios 43 and 53

This is a seven-byte affine map over **GF(2^8)**, not ordinary integer arithmetic
modulo 256:

```text
y = M*x + b
```

Addition is XOR. Polynomial multiplication is reduced modulo:

```text
x^8 + x^4 + x^3 + x + 1 = 0x11b
```

Eight complete good input/output probes determine each affine map. Use
deterministically sampled subsets, solve over the extension field, score against
all 41 probes, and require **eleven distinct false probe rows with one altered
output cell each**. Invert the recovered 7-by-7 matrix on the targets and strip
only terminal zero padding.

The two independently reconstructed answers are:

```text
Folio 43:
HTYD4HD8Y6VABK7YYJSSK3J5BV5RG2YQ49AKKV5M92C44R7B

Folio 53:
YJK3SEJ2DNRVRPBCY2DXWXDBWYNC8JKMNNPZV3JJ8T8DL7YX
```

Each matches its source-supplied answer hash. The full calibration matrices and
bad probe coordinates are printed in the verification logs.

### Other essential solver families

The remaining records are not optional decoration. Their answers are required
to unlock the subsequent entries. The bundled implementation covers, among
other methods:

| Family | Examples | Main technique |
|---|---|---|
| Damaged storage | Differential Stream, Stripe Morgue, Broken Directory, Textile Codec | Reconstruct frames/chunks, undo codecs, validate CRCs, parent links and hashes. |
| Fields and error correction | Residue Chronicle, Split Codeword, Field of Mirrors, Sheared Codebook | Consensus calibration, CRT, polynomial recovery, binary parity and Hamming correction. |
| Reversible computation | Integer Lifts, Reversible Loom, Packed Oracle, Clockwork Oracle | Infer semantics or recurrence, reverse operations, then check forward execution. |
| Images and signals | False Plates, Missing Runs, Quiet Carrier, Resonance Kernel | Read differential sample channels, solve exact grids, recover modulation/filter parameters. |
| Optimization and structure | Reservoir Relay, Coupled Placement, Labyrinth, Hidden Dendrite | Flow, branch-and-bound, shortest path, dynamic programming and hierarchy reconstruction. |

For records with a supplied `answer_sha256`, the solver checks it explicitly.
For other records, it applies the stated checks and then uses the precise answer
to decrypt the next entry. A locally plausible answer with the wrong formatting
does not unlock the next archive.

## 9. Recover the actual flag

The final two puzzle records are:

```text
Folio 54, record 1: Mosaic of Salt: Damaged Tesserae
Folio 54, record 2: Stripe Morgue
```

Solve the anchored tile arrangement and the corrupted shard reconstruction.
Join their two canonical answers with one LF and use that text to decrypt entry
55, with the counter encoded as `00 00 00 37`.

The 69-byte ciphertext decompresses to 61 bytes:

```text
BYPASS_CTF{obsidian_lattice_585116ffe1087faf5185db9c00b2f23a}
```

**SHA-256 of these exact 61 bytes:**

```text
e40061ea361c9e1c62c3de215daf18ca647ede2234f9c210ee21a03ff6b5af58
```

`FLAG.txt` and `recovered/flag.txt` contain those bytes without a trailing newline.

## 10. Verification and scope

| Check | Result |
|---|---|
| Source input preserved | Original SHA-256 and byte count match. |
| Bench reconstruction | Unique best prime, supported by 15/18 rows. |
| Affine calibration | Unique majority input/output mappings for both streams. |
| Polynomial recovery | Seven corrupt sum/product samples in each stream corrected. |
| Dispatch packet | One valid ordering; CRC32 `e3cdb31d` matches. |
| Inner records computed | 108/108, representing 94 distinct types. |
| Explicit top-level answer hashes | 38/38 matched. |
| Decrypted archives | 55/55 valid, fully consumed zlib streams. |
| Clean full runs | Two runs, including one isolated directory with only input and solver. |
| Repeat agreement | Same FC9 audit, all 108 answers, all 55 plaintext hashes and flag. |
| Independent opening decoder | Same packet using interpolation/extended Euclid rather than Berlekamp-Welch. |
| Transcript replay | 55/55 plaintexts byte-identical to the full solver. |
| Regression suite | Eight test methods passed. |
| Negative replay tests | Changed answer, added space, reversed answers, wrong domain and damaged final ciphertext rejected. |

The eight regression tests include synthetic bit-plane, calibration-film,
affine-feedback and extension-field encodings; field arithmetic; twelve
cross-checks between polynomial decoders with different error counts; the real
FC9/archive replay; and the five negative cases.

**This is a local cryptographic/puzzle recovery, not a server-acceptance claim.**
The original data, exact canonical transcript, all recovered observations and
verification tools are included so the result can be audited.

## 11. Common mistakes

1. Taking the GCD of all bench residuals instead of rejecting false rows.
2. Treating GF(2^8) as the ring of integers modulo 256.
3. Mixing pointwise roots instead of reconstructing whole polynomial streams.
4. Reversing coefficient order or using little-endian packet words.
5. Submitting the `DISPATCH-...` token as the flag.
6. Using the wrong archive domain, counter origin, counter byte order or JSON key.
7. Sorting records or adding whitespace to their canonical answers.
8. Reusing an answer from a repeated record type with different observations.
9. Trusting a locally valid CRC while ignoring the required complete chain or digest.
10. Running with `python -O` and removing constraint assertions.

## 12. Complete Python source

The following is the exact tested standalone solver. Copy only the contents of
the code block into `solve_obsidian_lattice.py`, install the four dependencies,
and run it against the original JSON as shown above.

The verifier and regression suite are separate files in the package, so they do
not need to be installed or imported for the full solve.

```python
#!/usr/bin/env python3
"""Solve Obsidian Lattice from the original JSON.
Reconstruct the FC9 dispatch, then compute every answer to unlock 55 archives.
Dependencies: numpy, scipy, sympy, Pillow. Python 3.10+; do not use -O.
The mathematical and puzzle methods reuse prior challenge implementations;
all numerical results are recomputed from this file. No answer list is read.
"""
import argparse
import base64
import collections
import contextlib
import functools
import hashlib
import heapq
import io
import itertools
import json
import math
import re
import struct
import sys
import time
import wave
import zlib
from fractions import Fraction
from pathlib import Path
import numpy as np
from PIL import Image

sys.setrecursionlimit(20000)
solver_functions = {}

def obs_list(record):
    return json.loads(record["observations"])

def json_obs(record, name=None):
    obs=obs_list(record)
    if isinstance(obs,dict): return obs
    matches=[x["json"] for x in obs if "json" in x and (name is None or x["name"]==name)]
    if len(matches)!=1: raise ValueError(("json observation ambiguity",record["name"],matches))
    return matches[0]

def register(name):
    def deco(fn):
        solver_functions[name]=fn
        return fn
    return deco

@register("Glass Orchard: False Plates")
def solve_plates(record):
    obs=obs_list(record)
    card=next(o["json"] for o in obs if "json" in o)
    images={o["name"]:np.array(Image.open(io.BytesIO(base64.b64decode(o["base64"]))))[:,:,::-1].astype(np.uint8)
            for o in obs if "base64" in o}
    frames=[]
    YY,XX=np.indices((15,15));XX=XX.flatten()+1;YY=YY.flatten()+1
    for name,ref in images.items():
        if "reference" not in name: continue
        exposed=images[name.replace("reference","exposed")]
        points=[np.argwhere(np.all(ref==np.array(color),axis=2))[:,::-1] for color in card["fiducial_bgr"]]
        found=[]
        for origin,b,c in itertools.product(*points):
            u,v=b-origin,c-origin
            if not (np.count_nonzero(u)==1 and np.count_nonzero(v)==1 and np.dot(u,v)==0 and np.dot(u,u)==np.dot(v,v)): continue
            xy=origin+XX[:,None]*u+YY[:,None]*v
            if not ((xy>=0).all() and (xy[:,0]<ref.shape[1]).all() and (xy[:,1]<ref.shape[0]).all()):continue
            for offset in range(3):
                channels=(XX+2*YY+offset)%3
                bits=(ref[xy[:,1],xy[:,0],channels]^exposed[xy[:,1],xy[:,0],channels])&1
                data=np.packbits(bits).tobytes()[:26]
                if data[0] not in range(3) or data[1]!=20:continue
                if zlib.crc32(data[:22])!=int.from_bytes(data[22:26],"big"):continue
                found.append((data[0],data[2:22].decode("ascii")))
        print(name,"frames",found)
        frames.extend(found)
    groups=[[text for idx,text in frames if idx==i] for i in range(3)]
    candidates=["".join(v) for v in itertools.product(*groups) if zlib.crc32("".join(v).encode())==card["combined_crc32"]]
    assert len(set(candidates))==1
    return candidates[0]

@register("Overlapping Export")
def solve_overlap(record):
    ob=json_obs(record)
    cells={}
    for start,rot,data in ob["records"]:
        raw=data[-rot:]+data[:-rot] if rot else data
        for i,v in enumerate(raw):
            j=(start+i)%101
            if j in cells:assert cells[j]==v
            cells[j]=v
    return ",".join(str(cells[i]) for i in ob["indices"])

def solve_record(record):
    result=str(solver_functions[record["name"]](record))
    hashes=[x["json"]["answer_sha256"] for x in obs_list(record) if "json" in x and "answer_sha256" in x["json"]]
    for h in hashes:
        assert hashlib.sha256(result.encode()).hexdigest()==h,(record["name"],result,"HASH MISMATCH")
    return result

def line_patterns(n, runs, total):
    unknown=[i for i,v in enumerate(runs) if v is None]
    remaining=total-sum(v for v in runs if v is not None)
    def comps(t,k):
        if k==0:
            if t==0:yield []
        elif k==1:
            if t>0:yield [t]
        else:
            for i in range(1,t-k+2):
                for rest in comps(t-i,k-1):yield [i]+rest
    patterns=[]
    for parts in comps(remaining,len(unknown)):
        rr=runs[:]
        for i,v in zip(unknown,parts):rr[i]=v
        def place(j,start,bits):
            if j==len(rr):
                patterns.append(bits);return
            rem=sum(rr[j:])+len(rr)-j-1
            for pos in range(start,n-rem+1):
                place(j+1,pos+rr[j]+1,bits|(((1<<rr[j])-1)<<pos))
        place(0,0,0)
    return np.array(patterns,dtype=np.uint32)

@register("Feedback Alphabet")
def solve_feedback(record):
    ob=json_obs(record)
    probes=ob["probes"]; target=ob["target"]
    best=None
    for period in range(5,11):
        for a in range(251):
            residues=[[] for _ in range(period)]
            for m,c in probes:
                for i in range(1,len(m)):
                    residues[i%period].append((c[i]-m[i]-a*c[i-1])%251)
            modes=[collections.Counter(g).most_common(1)[0] for g in residues]
            mismatches=sum(len(g)-v[1] for g,v in zip(residues,modes))
            if best is None or mismatches<best[0]:
                best=(mismatches,period,a,[v[0] for v in modes])
    errors,period,a,key=best
    iv_effect=collections.Counter((c[0]-m[0]-key[0])%251 for m,c in probes).most_common(1)[0][0]
    decoded=[(c-key[i%period]-(iv_effect if i==0 else a*target[i-1]))%251 for i,c in enumerate(target)]
    print("Feedback",{"period":period,"a":a,"mismatch_residuals":errors})
    return bytes(decoded).decode("ascii")

@register("Ivory Mosaic: Missing Runs")
def solve_nonogram(record):
    ob=json_obs(record); n=ob["size"]
    pp=[line_patterns(n,l["runs"],l["total"]) for l in ob["rows"]+ob["columns"]]
    full=(1<<n)-1
    extra=[]
    if "quadrants" in ob:
        h=n//2
        for idx,total in enumerate(ob["quadrants"]):
            r0=0 if idx<2 else h;c0=0 if idx%2==0 else h
            extra.append(([(r,c) for r in range(r0,r0+h) for c in range(c0,c0+h)],total))
    if "diagonals" in ob:
        extra.append(([(i,i) for i in range(n)],ob["diagonals"][0]))
        extra.append(([(i,n-1-i) for i in range(n)],ob["diagonals"][1]))
    nodes=0;solutions=[]
    start=time.monotonic()
    def dfs(patterns,board):
        nonlocal nodes
        nodes+=1
        if time.monotonic()-start>35: raise TimeoutError((nodes,len(solutions)))
        queue=collections.deque(range(2*n))
        def assign(r,c,v):
            if board[r,c]!=-1:
                return board[r,c]==v
            board[r,c]=v
            queue.append(r);queue.append(n+c)
            return True
        while True:
            while queue:
                li=queue.popleft()
                line=board[li,:] if li<n else board[:,li-n]
                req1=sum(1<<int(i) for i in np.where(line==1)[0])
                req0=sum(1<<int(i) for i in np.where(line==0)[0])
                pats=patterns[li]
                pats=pats[((pats&req1)==req1)&((pats&req0)==0)]
                if len(pats)==0:return
                patterns[li]=pats
                ones=int(np.bitwise_and.reduce(pats));zeros=full^int(np.bitwise_or.reduce(pats))
                for j in range(n):
                    if (ones>>j)&1:v=1
                    elif (zeros>>j)&1:v=0
                    else:continue
                    r,c=(li,j) if li<n else (j,li-n)
                    if not assign(r,c,v):return
            for coords,total in extra:
                ones=sum(board[r,c]==1 for r,c in coords)
                unfilled=[(r,c) for r,c in coords if board[r,c]<0]
                if ones>total or ones+len(unfilled)<total:return
                if unfilled and (ones==total or ones+len(unfilled)==total):
                    v=int(ones+len(unfilled)==total)
                    for r,c in unfilled:
                        if not assign(r,c,v):return
            if not queue:break
        if np.all(board>=0):
            solutions.append(board.copy());return
        li=min((i for i in range(2*n) if len(patterns[i])>1),key=lambda i:len(patterns[i]))
        for pat in patterns[li]:
            nxt=patterns[:];nxt[li]=np.array([pat],dtype=np.uint32)
            dfs(nxt,board.copy())
            if len(solutions)>1:return
    dfs(pp,np.full((n,n),-1,dtype=np.int8))
    print("Nonogram",nodes,"nodes",len(solutions),"solutions",round(time.monotonic()-start,2),"s")
    assert len(solutions)==1
    return "".join(map(str,solutions[0].flatten()))


@register("Unglossed Register")
def solve_lexicon(record):
    ob=json_obs(record,"compound-lexicon.json")
    msg=json_obs(record,"long-inscription.json")
    candidates=[]
    for e in ob["examples"]:
        gl=e["gloss"];enc=e["encoded"]
        opts=[]
        for lens in itertools.product(range(2,5),repeat=len(gl)):
            if sum(lens)!=len(enc):continue
            d={};pos=0;valid=True
            for s,ln in zip(gl,lens):
                frag=enc[pos:pos+ln];pos+=ln
                if s in d and d[s]!=frag:valid=False;break
                if any(s!=ss and (frag.startswith(v) or v.startswith(frag)) for ss,v in d.items()):
                    valid=False;break
                d[s]=frag
            if valid:opts.append(d)
        candidates.append(opts)
    symbols=ob.get("symbols",ob.get("alphabet"))
    if symbols is None:symbols=sorted(set("".join(e["gloss"] for e in ob["examples"])))
    domains={s:None for s in symbols}
    while True:
        changed=False
        for opts in candidates:
            assert opts
            for s in opts[0]:
                vals={d[s] for d in opts}
                prev=domains[s]
                new=vals if prev is None else prev&vals
                assert new
                if prev!=new:domains[s]=new;changed=True
        singleton={s:next(iter(v)) for s,v in domains.items() if len(v)==1}
        for s,vs in domains.items():
            new={v for v in vs if not any(s!=ss and (v.startswith(w) or w.startswith(v)) for ss,w in singleton.items())}
            if new!=vs:domains[s]=new;changed=True
        for i,opts in enumerate(candidates):
            new=[d for d in opts if all(v in domains[s] for s,v in d.items())]
            assert new
            if len(new)!=len(opts):candidates[i]=new;changed=True
        if not changed:break
    assert all(len(v)==1 for v in domains.values()),domains
    lexicon={s:next(iter(v)) for s,v in domains.items()}
    inverse={v:s for s,v in lexicon.items()}
    text=msg["encoded"];decoded=""
    while text:
        matches=[w for w in inverse if text.startswith(w)]
        assert len(matches)==1
        w=matches[0];decoded+=inverse[w];text=text[len(w):]
    assert len(decoded)==msg["symbol_count"] and zlib.crc32(decoded.encode())==msg["crc32"]
    return decoded+"|"+",".join(lexicon[s] for s in symbols)

@register("Root Register")
def solve_roots(record):
    import sympy as sp
    ob=json_obs(record);p=ob["p"];x=sp.Symbol("x")
    poly=sp.Poly.from_list(list(reversed(ob["coefficients"])),x,modulus=p)
    _,factors=sp.factor_list(poly,modulus=p)
    roots=[]
    for f,m in factors:
        coeff=f.all_coeffs();assert len(coeff)==2 and m==1
        roots.append((-int(coeff[1])*pow(int(coeff[0]),-1,p))%p)
    return ",".join(map(str,sorted(roots)))

@register("Twofold Inventory")
def solve_inventory(record):
    ob=json_obs(record)
    items=ob["items"];half=len(items)//2
    class_count=ob.get("class_counts",ob.get("counts"))
    if class_count is None:raise ValueError(ob.keys())
    target_mass=ob.get("total_mass",ob.get("mass"))
    target_flux=ob.get("total_flux",ob.get("flux"))
    class_count=list(class_count)
    base=len(items)+1
    weights=[base**i for i in range(len(class_count))]
    def enum(its):
        sums=[(0,0,0,0)]
        for i,it in enumerate(its):
            mass=it["mass"];flux=it["flux"];cw=weights[it["class"]];bit=1<<i
            sums += [(a+mass,b+flux,c+cw,m|bit) for a,b,c,m in sums]
        return sums
    left={(a,b,c):mask for a,b,c,mask in enum(items[:half])}
    target_code=sum(c*w for c,w in zip(class_count,weights))
    found=[]
    for a,b,c,mask in enum(items[half:]):
        key=(target_mass-a,target_flux-b,target_code-c)
        if key in left:
            lm=left[key]
            chosen=[it["id"] for i,it in enumerate(items[:half]) if lm>>i&1]+[it["id"] for i,it in enumerate(items[half:]) if mask>>i&1]
            found.append(chosen)
    assert len(found)==1
    return ",".join(sorted(found[0]))

@register("Quiet Carrier: Overlapping Frames")
def solve_carrier(record):
    obs=obs_list(record);cfg=json_obs(record,"receiver.json")
    wav={o["name"]:np.frombuffer(base64.b64decode(o["base64"]),dtype="<i2") for o in obs if "base64" in o}
    pilot=wav["pilot.i16"];capture=wav["capture.i16"].astype(np.int64)
    boundaries=np.r_[0,np.flatnonzero(np.diff(pilot>0))+1,len(pilot)]
    runs=np.diff(boundaries)
    matches=[(b,p) for b in cfg["base_candidates"] for p in cfg["extra_period_candidates"]
             if np.array_equal(runs,b+(np.arange(len(runs))+1)%p//p)] if False else []
    for base in cfg["base_candidates"]:
        for period in cfg["extra_period_candidates"]:
            expected=base+((np.arange(len(runs))+1)%period==0).astype(int)
            if np.array_equal(runs,expected):matches.append((base,period))
    assert len(matches)==1,matches
    base,period=matches[0]
    nibbles=2*cfg["payload_bytes"];bits_count=len(cfg["sync"])+nibbles*7
    chips_count=bits_count*31
    j=np.arange(chips_count+1);bound=j*base+j//period
    widths=np.diff(bound)
    cumulative=np.r_[0,np.cumsum(capture)]
    codes=np.array(cfg["chip_candidates"])
    sync=np.array([int(x) for x in cfg["sync"]])
    answers_found=set();sync_matches=[]
    for start in range(cfg["start_interval"][0],cfg["start_interval"][1]+1):
        if start+bound[-1]>len(capture):continue
        count=len(sync)*31
        chip=(cumulative[start+bound[1:count+1]]-cumulative[start+bound[:count]])/widths[:count]
        dots=chip.reshape(len(sync),31)@codes.T
        for ci in range(len(codes)):
            for polarity in (1,-1):
                found_bits=(dots[:,ci]*polarity>0).astype(int)
                if np.sum(found_bits!=sync)>0:continue
                sync_matches.append((start,ci,polarity))
                fullchips=(cumulative[start+bound[1:]]-cumulative[start+bound[:-1]])/widths
                encoded=(fullchips.reshape(bits_count,31)@codes[ci]*polarity>0).astype(np.uint8)[len(sync):]
                codewords=encoded.reshape(7,nibbles).T.copy()
                for row in codewords:
                    syndrome=0
                    for pos in range(1,8):
                        if row[pos-1]:syndrome^=pos
                    if syndrome:row[syndrome-1]^=1
                raw=np.packbits(codewords[:,[2,4,5,6]].flatten()).tobytes()
                if zlib.crc32(raw[:-4])==int.from_bytes(raw[-4:],"big"):
                    answers_found.add(raw[:-4].decode("ascii"))
    print("Carrier timing",base,period,"sync hits",len(sync_matches),"valid",answers_found)
    assert len(answers_found)==1
    return next(iter(answers_found))

def modular_solve(A,b,p):
    A=[[int(v)%p for v in row]+[int(bb)%p] for row,bb in zip(A,b)]
    nr=len(A);nc=len(A[0])-1
    piv=[];r=0
    for c in range(nc):
        pivot=next((i for i in range(r,nr) if A[i][c]),None)
        if pivot is None:continue
        A[r],A[pivot]=A[pivot],A[r]
        inv=pow(A[r][c],-1,p)
        A[r]=[v*inv%p for v in A[r]]
        for i in range(nr):
            if i!=r and A[i][c]:
                f=A[i][c];A[i]=[(v-f*w)%p for v,w in zip(A[i],A[r])]
        piv.append(c);r+=1
        if r==nr:break
    for row in A:
        if not any(row[:nc]) and row[nc]:raise ValueError("inconsistent")
    if len(piv)!=nc:raise ValueError(("underdetermined",len(piv),nc))
    ans=[0]*nc
    for i,c in enumerate(piv):ans[c]=A[i][-1]
    return ans

@register("Reservoir Relay")
def solve_reservoir(record):
    ob=json_obs(record);n=ob["nodes"]
    demand=ob["demand"]
    if demand is None:raise ValueError(ob.keys())
    adj=[[] for _ in range(n)];forward={}
    for eid,u,v,capacity,cost in ob["edges"]:
        f=[v,len(adj[v]),capacity,cost];b=[u,len(adj[u]),0,-cost]
        adj[u].append(f);adj[v].append(b);forward[eid]=(f,capacity,u,v,cost)
    flow=0;cost=0
    while flow<demand:
        dist=[10**30]*n;dist[0]=0
        prev=[None]*n
        q=collections.deque([0]);inq={0}
        while q:
            u=q.popleft();inq.remove(u)
            for i,(v,rev,cap,c) in enumerate(adj[u]):
                if cap>0 and dist[v]>dist[u]+c:
                    dist[v]=dist[u]+c;prev[v]=(u,i)
                    if v not in inq:q.append(v);inq.add(v)
        assert prev[-1] is not None
        add=demand-flow;v=n-1
        while v!=0:
            u,i=prev[v];add=min(add,adj[u][i][2]);v=u
        v=n-1
        while v!=0:
            u,i=prev[v];edge=adj[u][i]
            edge[2]-=add;adj[v][edge[1]][2]+=add;v=u
        flow+=add;cost+=add*dist[-1]
    selected=[(eid,cap-f[2]) for eid,(f,cap,u,v,c) in sorted(forward.items()) if cap-f[2]>0]
    assert cost==sum((cap-f[2])*c for f,cap,u,v,c in forward.values())
    return str(cost)+"|"+",".join(f"{eid}:{v}" for eid,v in selected)

@register("Circular Multiplication")
def solve_convolution(record):
    ob=json_obs(record);p=ob["p"];n=len(ob["probes"][0][0])
    A=[];b=[]
    for inp,out in ob["probes"][:3]:
        A.extend([[inp[(i-j)%n] for j in range(n)] for i in range(n)]);b.extend(out)
    kernel=modular_solve(A,b,p)
    A=[[kernel[(i-j)%n] for j in range(n)] for i in range(n)]
    target=ob["target"]
    blocks=target if isinstance(target[0],list) else [target[i:i+n] for i in range(0,len(target),n)]
    raw=b"".join(bytes(modular_solve(A,block,p)) for block in blocks)
    return raw.rstrip(b"\0").decode("ascii")


@register("Erased Stripes")
def solve_stripes(record):
    ob=obs_list(record);card=json_obs(record,"card.json")
    stripes=collections.defaultdict(dict)
    for o in ob:
        if "base64" not in o:continue
        data=base64.b64decode(o["base64"])
        assert zlib.crc32(data[:-4])==int.from_bytes(data[-4:],"big")
        stripe=int.from_bytes(data[:2],"big");lane=data[2];block=data[3:-4]
        assert len(block)==card["block_bytes"]
        stripes[stripe][lane]=block
    out=bytearray()
    for stripe in range(card["stripes"]):
        lanes=stripes[stripe]
        missing=set(range(card["data_lanes"]+1))-set(lanes)
        assert len(missing)==1
        missing=missing.pop()
        if missing<card["data_lanes"]:
            lanes[missing]=np.bitwise_xor.reduce([np.frombuffer(block,dtype=np.uint8) for block in lanes.values()]).tobytes()
        out.extend(b"".join(lanes[l] for l in range(card["data_lanes"])))
    out=bytes(out[:card["size"]])
    assert hashlib.sha256(out).hexdigest()==card["archive_sha256"]
    return out[256:304].decode("ascii")

@register("Adjacent Powers")
def solve_adjacent(record):
    ob=json_obs(record)
    inv={c:b for a,b,c in ob["probes"]}
    return ",".join(str(inv[x]) for x in ob["target"])

@register("Sequence Alignment")
def solve_alignment(record):
    ob=json_obs(record);a,b=ob["first"],ob["second"];n,m=len(a),len(b)
    dp=[[None]*(m+1) for _ in range(n+1)]
    dp[n][m]=(0,"")
    for i in range(n,-1,-1):
        for j in range(m,-1,-1):
            if i==n and j==m:continue
            candidates=[]
            if i<n:
                c,s=dp[i+1][j];candidates.append((c+ob["deletion"][a[i]],"D"+s))
            if j<m:
                c,s=dp[i][j+1];candidates.append((c+ob["insertion"][b[j]],"I"+s))
            if i<n and j<m:
                c,s=dp[i+1][j+1];candidates.append((c+ob["substitution"][a[i]][b[j]],"M"+s))
            dp[i][j]=min(candidates)
    return str(dp[0][0][0])+"|"+dp[0][0][1]

@register("Stripe Morgue")
def solve_morgue(record):
    card=json_obs(record,"rack-card.json")
    p=card["field"];degree=card["degree"];ncols=card["value_columns"];taglen=card["classification_tag_bytes"]
    groups=collections.defaultdict(list)
    for o in obs_list(record):
        if "base64" not in o:continue
        raw=base64.b64decode(o["base64"])
        tag=raw[:taglen].decode("ascii");x=raw[taglen]
        vals=list(struct.unpack(">"+str(ncols)+"H",raw[taglen+1:]))
        groups[tag].append((Path(o["name"]).stem,x,vals))
    chunks={};bad=[]
    for tag,rows in groups.items():
        e=card["corrupt_per_group"];qcount=degree+e+1
        A=[];b=[]
        for name,x,vs in rows:
            y=vs[0]
            A.append([pow(x,j,p) for j in range(qcount)]+[(-y*pow(x,j,p))%p for j in range(e)])
            b.append(y*pow(x,e,p)%p)
        sol=modular_solve(A,b,p)
        errors=sol[qcount:]+[1]
        good=[]
        for name,x,vs in rows:
            err=sum(c*pow(x,j,p) for j,c in enumerate(errors))%p
            if err==0:bad.append(name)
            else:good.append((name,x,vs))
        assert len(rows)-len(good)==e
        A=[[pow(x,j,p) for j in range(degree+1)] for name,x,vs in good]
        columns=[modular_solve(A,[vs[col] for name,x,vs in good],p) for col in range(ncols)]
        data=bytes(columns[c][r] for r in range(degree+1) for c in range(ncols))
        idx,ln=data[:2];message=data[2:2+ln]
        assert zlib.crc32(data[:2+ln])==int.from_bytes(data[2+ln:6+ln],"big")
        assert not any(data[6+ln:])
        assert idx not in chunks;chunks[idx]=message.decode("ascii")
    print("Morgue restored",len(chunks),"chunks;",len(bad),"bad shards")
    assert set(chunks)==set(range(len(chunks)))
    return "".join(chunks[i] for i in range(len(chunks)))+"|"+",".join(sorted(bad))

@register("Fracture Plane")
def solve_polygon(record):
    ob=json_obs(record);n=ob["vertices"];w=ob["diagonal_cost"]
    dp={}
    for i in range(n-1):dp[i,i+1]=(0,())
    for length in range(2,n):
        for i in range(n-length):
            j=i+length;best=None
            for k in range(i+1,j):
                ca,pa=dp[i,k];cb,pb=dp[k,j]
                cost=ca+cb;pairs=pa+pb
                if k-i>1:cost+=w[i][k];pairs+=((i,k),)
                if j-k>1:cost+=w[k][j];pairs+=((k,j),)
                v=(cost,tuple(sorted(pairs)))
                if best is None or v<best:best=v
            dp[i,j]=best
    cost,pairs=dp[0,n-1];assert len(pairs)==n-3
    return str(cost)+"|"+",".join(f"{i}-{j}" for i,j in pairs)

@register("Causal Order")
def solve_causal(record):
    ob=json_obs(record);groups=sorted(ob["groups"],key=lambda g:g["slot_sum"]);offset=0;choices=[]
    for group in groups:
        size=len(group["members"])
        assert group["slot_sum"]==sum(range(offset,offset+size)),"Nonconsecutive groups require general search"
        ranks={s:i+1 for i,s in enumerate(sorted(group["members"]))}
        valid=[]
        for perm in itertools.permutations(group["members"]):
            positions={e:offset+i for i,e in enumerate(perm)}
            if sum(ranks[e]*positions[e] for e in perm)!=group["weighted"]:continue
            if any(a in positions and b in positions and positions[a]>=positions[b] for a,b in ob["precedence"]):continue
            valid.append(perm)
        choices.append(valid);offset+=size
    valid=[]
    for blocks in itertools.product(*choices):
        seq=sum(blocks,());positions={e:i for i,e in enumerate(seq)}
        if any(positions[a]>=positions[b] for a,b in ob["precedence"]):continue
        answer=",".join(seq)
        if zlib.crc32(answer.encode())==ob["order_crc32"]:valid.append(answer)
    assert len(valid)==1
    return valid[0]


@register("Column Cipher")
def solve_column_cipher(record):
    ob=json_obs(record);n=7;permutation=[];sub={}
    for outpos in range(n):
        possibilities=[]
        for inpos in range(n):
            mapping={};inverse={};valid=True
            for text,enc in ob["probes"]:
                for block in range(0,len(text),n):
                    a,b=text[block+inpos],enc[block+outpos]
                    if (a in mapping and mapping[a]!=b) or (b in inverse and inverse[b]!=a):
                        valid=False;break
                    mapping[a]=b;inverse[b]=a
                if not valid:break
            if valid:possibilities.append((inpos,mapping))
        assert len(possibilities)==1,possibilities
        inpos,mapping=possibilities[0];permutation.append(inpos)
        for a,b in mapping.items():
            assert a not in sub or sub[a]==b;sub[a]=b
    inverse={v:k for k,v in sub.items()}
    target=ob["target"];answer=""
    for offset in range(0,len(target),n):
        out=[""]*n
        for pos,char in enumerate(target[offset:offset+n]):
            out[permutation[pos]]=inverse[char]
        answer+="".join(out)
    return answer[:ob["length"]]


@register("Drifted Public Clocks")
def solve_clocks(record):
    ob=json_obs(record);groups=collections.defaultdict(list)
    for channel,x,y in ob["tie_points"]:groups[channel].append((x,y))
    models={}
    for channel,points in groups.items():
        seen=set();best=None
        for (x1,y1),(x2,y2),(x3,y3) in itertools.combinations(points,3):
            if len({x1,x2,x3})<3:continue
            a=(Fraction(y3-y1,x3-x1)-Fraction(y2-y1,x2-x1))/(x3-x2)
            if a.denominator!=1 or a<=0:continue
            b=Fraction(y2-y1,x2-x1)-a*(x1+x2);c=y1-a*x1*x1-b*x1
            if b.denominator!=1 or c.denominator!=1:continue
            params=tuple(map(int,(a,b,c)))
            if params in seen:continue
            seen.add(params);a,b,c=params
            score=sum(a*x*x+b*x+c==y for x,y in points)
            if best is None or score>best[0]:best=(score,params)
        assert best is not None and best[0]>len(points)//2
        models[channel]=best[1]
    answers=[]
    for channel,y in ob.get("target",ob.get("targets")):
        a,b,c=models[channel]
        disc=b*b-4*a*(c-y);root=math.isqrt(disc)
        assert root*root==disc
        options=[v//(2*a) for v in (-b+root,-b-root) if v%(2*a)==0 and 0<=v//(2*a)<100000]
        assert len(options)==1
        answers.append(options[0])
    return ",".join(map(str,answers))

@register("Locked Circuit: Clockwork Labyrinth")
def solve_labyrinth(record):
    ob=json_obs(record);rows=ob["rows"];nr=len(rows);nc=len(rows[0])
    tiles={r*nc+c:ch for r,row in enumerate(rows) for c,ch in enumerate(row) if ch!="#"}
    loc={ch:pos for pos,ch in tiles.items() if ch in "SXabcABC1234"}
    start,end=loc["S"],loc["X"]
    goalchars="abcABC1234";goals=[loc[c] for c in goalchars]
    dirs=[("D",nc),("L",-1),("R",1),("U",-nc)]
    adjacent={pos:[(letter,pos+delta,3 if tiles.get(pos+delta)=="~" else 1)
                  for letter,delta in dirs if pos+delta in tiles and
                  (letter not in "LR" or pos//nc==(pos+delta)//nc)]
              for pos in tiles}
    infinity=10**7
    dist={}
    for goal in goals+[end]:
        ds={goal:0};heap=[(0,goal)]
        while heap:
            d,u=heapq.heappop(heap)
            if ds[u]!=d:continue
            # Reverse edge: v -> u has entry cost of u.
            for letter,v,_ in adjacent[u]:
                nd=d+(3 if tiles[u]=="~" else 1)
                if nd<ds.get(v,infinity):ds[v]=nd;heapq.heappush(heap,(nd,v))
        dist[goal]=ds
    @functools.lru_cache(None)
    def tour(last,mask):
        if not mask:return dist[end][goals[last]]
        return min(dist[goals[j]][goals[last]]+tour(j,mask^(1<<j)) for j in range(10) if mask>>j&1)
    @functools.lru_cache(None)
    def heuristic(pos,mask):
        if not mask:return dist[end][pos]
        return min(dist[goals[j]][pos]+tour(j,mask^(1<<j)) for j in range(10) if mask>>j&1)
    def needed(picked,opened,sw):
        return (7^picked)|((7^opened)<<3)|((15^sw)<<6)
    initial=(start,0,0,0,0)
    beststate={initial:(0,"")}
    heap=[(heuristic(start,1023),0,"",initial)];expanded=0
    start_time=time.monotonic()
    while heap:
        estimate,t,path,state=heapq.heappop(heap)
        if beststate.get(state)!=(t,path):continue
        pos,picked,opened,sw,phase=state
        expanded+=1
        if pos==end and picked==7 and opened==7 and sw==15:
            print("Labyrinth expanded",expanded,"time",t,"search",round(time.monotonic()-start_time,2),"s")
            return f"{t}|{path}"
        if estimate>ob["time_limit"]:continue
        for letter,nxt,cost in adjacent[pos]+[("W",pos,1)]:
            nt=t+cost
            if nt>ob["time_limit"]:continue
            npick,nopen,nsw=picked,opened,sw
            tile=tiles[nxt]
            if letter!="W":
                if tile in "abc":npick|=1<<("abc".index(tile))
                elif tile in "ABC":
                    bit=1<<("ABC".index(tile))
                    if not nopen&bit:
                        if not npick&bit:continue
                        nopen|=bit
                elif tile in "1234":nsw^=1<<("1234".index(tile))
                elif tile=="!" and nsw!=15:continue
                elif tile=="%" and nsw&5!=5:continue
                elif tile=="?" and nt%5 not in (0,1):continue
                elif tile=="X" and (npick!=7 or nopen!=7 or nsw!=15):continue
            nstate=(nxt,npick,nopen,nsw,nt%5)
            npath=path+letter
            value=(nt,npath)
            if nstate in beststate and beststate[nstate]<=value:continue
            estimate=nt+heuristic(nxt,needed(npick,nopen,nsw))
            if estimate>ob["time_limit"]:continue
            beststate[nstate]=value
            heapq.heappush(heap,(estimate,nt,npath,nstate))
        if time.monotonic()-start_time>35:raise TimeoutError(("labyrinth",expanded,len(heap)))
    raise ValueError("No maze solution")

@register("Latent Channel")
def solve_latent(record):
    ob=json_obs(record);n=len(ob["states"])
    dp={ob["start"]:(0,"")}
    for sym in ob["observations"]:
        dp={j:min((c+ob["transition_cost"][i][j]+ob["emission_cost"][j][sym],s+ob["states"][j]) for i,(c,s) in dp.items()) for j in range(n)}
    cost,path=dp[ob["terminal"]]
    return f"{cost}|{path}"


@register("Congruence Matrix")
def solve_congruences(record):
    ob=json_obs(record);residues=[];moduli=[]
    for tab in ob["tables"]:
        p=tab["p"];rows=tab["rows"];n=len(rows[0])-1;found=None
        for subset in itertools.combinations(rows,n):
            try:x=modular_solve([r[:-1] for r in subset],[r[-1] for r in subset],p)
            except ValueError:continue
            faults=sum((sum(a*b for a,b in zip(r[:-1],x))-r[-1])%p!=0 for r in rows)
            if faults==3:found=x;break
        assert found is not None
        moduli.append(p);residues.append(found)
    total=math.prod(moduli)
    ans=[sum(residues[i][j]*(total//p)*pow(total//p,-1,p) for i,p in enumerate(moduli))%total for j in range(n)]
    return ",".join(map(str,ans))

@register("Resonance Kernel")
def solve_kernel(record):
    ob=json_obs(record,"impulse-calibration.json");ring=json_obs(record,"shuffled-ring.json")
    x=np.array([a[1:] for a,b in ob["trials"]],dtype=np.int64)
    A=np.column_stack((x,np.ones(len(x),dtype=np.int64)))
    y=np.array([b-a[0] for a,b in ob["trials"]],dtype=np.int64)
    rng=np.random.default_rng(0);n=A.shape[1];coeff=None
    for trial in range(10000):
        selected=rng.choice(len(A),n,replace=False)
        try:sol=np.linalg.solve(A[selected].astype(float),y[selected].astype(float))
        except np.linalg.LinAlgError:continue
        rounded=np.rint(sol).astype(np.int64)
        if np.max(abs(rounded-sol))>1e-6:continue
        if not (np.all(rounded[:-1]>=ob["coefficient_range"][0]) and np.all(rounded[:-1]<=ob["coefficient_range"][1]) and ob["bias_range"][0]<=rounded[-1]<=ob["bias_range"][1]):continue
        if np.sum(A@rounded!=y)==ob["faults"]:coeff=rounded.tolist();break
    assert coeff is not None
    kernel=[1]+coeff[:-1];bias=coeff[-1];samples=ring["samples"];valid=[]
    for rot in range(len(samples)):
        outs=samples[rot:]+samples[:rot]
        history=ring["history_oldest_first"][:];decoded=[]
        for out in outs:
            v=out-bias-sum(kernel[j]*history[-j] for j in range(1,len(kernel)))
            if not 0<=v<=127:break
            history.append(v);decoded.append(v)
        if len(decoded)==len(samples) and zlib.crc32(bytes(decoded))==ring["message_crc32"]:
            valid.append(bytes(decoded).decode("ascii"))
    assert len(valid)==1
    print("Kernel calibration",trial+1,"trials",kernel,bias)
    return valid[0]+"|"+",".join(map(str,kernel+[bias]))

@register("Prism Matrix")
def solve_prism(record):
    ob=json_obs(record,"calibration.json");capture=json_obs(record,"capture.json");p=ob["modulus"]
    perms=[]
    for label in ob["channel_labels"]:
        source=label["canonical"];out=label["exported"]
        perms.append(tuple(source.index(v) for v in out))
    perm,count=collections.Counter(perms).most_common(1)[0]
    assert count==len(perms)-ob["label_faults"]
    def unperm(v):
        out=[None]*len(v)
        for i,x in enumerate(v):out[perm[i]]=x
        return out
    samples=ob["samples"];n=len(samples[0]["stimulus"])
    A=[s["stimulus"]+[1] for s in samples]
    B=[unperm(s["exported"]) for s in samples]
    rng=np.random.default_rng(0);solution=None
    for attempt in range(10000):
        chosen=rng.choice(len(A),n+1,replace=False).tolist()
        try:
            coeff=[modular_solve([A[i] for i in chosen],[B[i][j] for i in chosen],p) for j in range(n)]
        except ValueError:continue
        bad=[]
        for sample,a,b in zip(samples,A,B):
            predicted=[sum(v*w for v,w in zip(a,co))%p for co in coeff]
            if predicted!=b:bad.append(sample["id"])
        if len(bad)==ob["sample_faults"]:
            solution=coeff;break
    assert solution is not None
    matrix=[r[:-1] for r in coeff];bias=[r[-1] for r in coeff]
    previous=capture["initial_feedback"][:];decoded=""
    for block in capture["blocks"]:
        out=unperm(block)
        inp=modular_solve(matrix,[(x-b)%p for x,b in zip(out,bias)],p)
        plaintext=[(x-prev)%p for x,prev in zip(inp,previous)]
        decoded+="".join(capture["alphabet"][i] for i in plaintext)
        previous=out
    assert zlib.crc32(decoded.encode())==capture["crc32"]
    return decoded+"|"+",".join(sorted(bad))

@register("Feedback Cell")
def solve_feedback_cell(record):
    ob=json_obs(record);p=ob["p"]
    a,b=modular_solve([r[:2] for r in ob["probes"]],[r[2] for r in ob["probes"]],p)
    state=ob["terminal"]
    inv=pow(a,-1,p)
    for v in reversed(ob["inputs"]):state=(state-b*v)*inv%p
    return str(state)


@register("Weighted Syntax")
def solve_parse(record):
    ob=json_obs(record);terms=ob["terminals"];n=len(terms);dp={}
    for i,t in enumerate(terms):
        for sym in ob["symbols"]:dp[i,i+1,sym]=(ob["leaf_costs"][sym][t],f"{sym}({t})")
    rules=collections.defaultdict(list)
    for parent,left,right,cost in ob["rules"]:rules[parent].append((left,right,cost))
    for length in range(2,n+1):
        for i in range(n-length+1):
            j=i+length
            for parent in ob["symbols"]:
                best=None
                for k in range(i+1,j):
                    for left,right,cost in rules[parent]:
                        ca,sa=dp[i,k,left];cb,sb=dp[k,j,right]
                        candidate=(ca+cb+cost,f"{parent}({sa},{sb})")
                        if best is None or candidate<best:best=candidate
                dp[i,j,parent]=best
    cost,tree=dp[0,n,ob["root"]]
    return f"{cost}|{tree}"

@register("Mutual Preference")
def solve_preferences(record):
    ob=json_obs(record);left=ob["left_preferences"];right=ob["right_preferences"];n=len(left)
    rr=[{person:rank for rank,person in enumerate(prefs)} for prefs in right]
    best=None;stable=0
    for partners in itertools.permutations(range(n)):
        inverse=[0]*n
        for i,j in enumerate(partners):inverse[j]=i
        isstable=True
        for i,j in enumerate(partners):
            for preferred in left[i]:
                if preferred==j:break
                if rr[preferred][i]<rr[preferred][inverse[preferred]]:
                    isstable=False;break
            if not isstable:break
        if isstable:
            stable+=1
            cand=(sum(ob["costs"][i][j] for i,j in enumerate(partners)),partners)
            if best is None or cand<best:best=cand
    assert best
    print("Stable bijections",stable)
    return str(best[0])+"|"+",".join(map(str,best[1]))


@register("Unwritten Parities")
def solve_parities(record):
    ob=json_obs(record)
    known={int(k):v for k,v in ob["known"].items()}
    n=ob["width"]**2;unknown=sorted(set(range(n))-set(known));index={i:j for j,i in enumerate(unknown)}
    A=[];b=[]
    for equation in ob["parities"]:
        row=[0]*len(unknown);parity=equation["parity"]
        for i in equation["cells"]:
            if i in known:parity^=known[i]
            else:row[index[i]]^=1
        A.append(row);b.append(parity)
    sol=modular_solve(A,b,2)
    known.update(zip(unknown,sol))
    ans="".join(str(known[i]) for i in range(n))
    crc=ob.get("crc32",ob.get("image_crc32"))
    if crc is not None:assert zlib.crc32(ans.encode())==crc
    return ans

@register("Fractional Press")
def solve_fractional(record):
    ob=json_obs(record);tag=Fraction(int(ob["tag_hex"],16),1<<ob["denominator_power"])
    weights=ob["weights"];total=sum(weights);answer=""
    for i in range(ob["length"]):
        val=tag*total;start=0
        for char,w in zip(ob["alphabet"],weights):
            if start<=val<start+w:
                answer+=char;tag=(val-start)/w;break
            start+=w
        else:raise ValueError("Arithmetic tag outside range")
    assert zlib.crc32(answer.encode())==ob["crc32"]
    return answer

def revcomp(s):return s.translate(str.maketrans("ACGT","TGCA"))[::-1]

@register("Circular Bloom: Repeated Islands")
def solve_bloom(record):
    dna=json_obs(record,"short-reads.json")
    bridges=json_obs(record,"paired-reads.json")["bridges"]
    k,L=dna["k"],dna["length"]
    depth=dna["nominal_depth"]
    canonical=collections.Counter(min(s,revcomp(s)) for s in dna["reads"])
    copies={s:(n+depth//2)//depth for s,n in canonical.items() if (n+depth//2)//depth}
    adj=collections.defaultdict(list)
    for s in copies:
        for t in (s,revcomp(s)): adj[t[:-1]].append(t)
    start=dna["anchor"][:k-1]
    reachable={start}; stack=[start]
    while stack:
        node=stack.pop()
        for e in adj[node]:
            if e[1:] not in reachable:reachable.add(e[1:]);stack.append(e[1:])
    edges={e for node in reachable for e in adj[node]}
    assert len(edges)==len(copies)
    remain={e:copies[min(e,revcomp(e))] for e in edges}
    assert sum(remain.values())==L
    partners=collections.defaultdict(list)
    for b in bridges:
        a,z=b["left"],b["right"]
        if a not in edges:a,z=revcomp(z),revcomp(a)
        assert a in edges and z in edges and remain[a]==remain[z]==1
        d=b["start_distance"]
        partners[a].append((z,d));partners[z].append((a,-d))
    path=[]; required={0:dna["anchor"]}; solutions=[]
    calls=0; begun=time.monotonic()
    def dfs(node):
        nonlocal calls
        calls+=1
        if calls%10000==0 and time.monotonic()-begun>35:raise TimeoutError(("bloom",calls))
        pos=len(path)
        if pos==L:
            if node==start:
                seq=(start+"".join(e[-1] for e in path))[:L]
                solutions.append(seq)
            return len(solutions)>=2
        candidates=[required[pos]] if pos in required else adj[node]
        for e in candidates:
            if e[:-1]!=node or not remain.get(e,0):continue
            newreq=[];valid=True
            for other,delta in partners[e]:
                j=(pos+delta)%L
                if j<pos:
                    if path[j]!=other:valid=False;break
                elif j in required:
                    if required[j]!=other:valid=False;break
                else:
                    required[j]=other;newreq.append(j)
            if valid:
                remain[e]-=1;path.append(e)
                stop=dfs(e[1:])
                path.pop();remain[e]+=1
            else:stop=False
            for j in newreq:del required[j]
            if stop:return True
        return False
    dfs(start)
    assert len(solutions)==1,("bloom solutions",len(solutions))
    seq=solutions[0]
    circ=seq+seq[:k-1]
    assert collections.Counter(min(circ[i:i+k],revcomp(circ[i:i+k])) for i in range(L))==copies
    print("Bloom assembly verified",L,"bases;",calls,"search states")
    return seq

@register("Exponent Ledger")
def solve_exponent_ledger(record):
    ob=json_obs(record);p=ob["p"]
    logs={};x=1
    for k in range(p-1):logs[x]=k;x=x*3%p
    exps=[logs[c]*pow(logs[b],-1,p-1)%(p-1) for b,c in ob["calibration"]]
    return "".join(chr(pow(c,pow(exps[j%len(exps)],-1,p-1),p)) for j,c in enumerate(ob["target"]))

@register("Subset Transcript")
def solve_subset_transcript(record):
    ob=json_obs(record);weights=ob["weights"];n=len(weights);half=n//2
    def sums(start,end):
        out=[(0,0,0,0)]
        for i in range(start,end):
            w=weights[i];q=(i+1)**3
            out += [(s+w,t+q,c+1,mask|(1<<i)) for s,t,c,mask in out]
        return out
    left={(s,t,c):mask for s,t,c,mask in sums(0,half)}
    found=[]
    for s,t,c,mask in sums(half,n):
        a=left.get((ob["sum"]-s,ob["check"]-t,15-c))
        if a is not None:found.append(a|mask)
    assert len(found)==1
    return ",".join(str(i) for i in range(n) if (found[0]>>i)&1)


@register("Differential Stream")
def solve_differential(record):
    ob=json_obs(record); valid={}
    for item in obs_list(record):
        if "base64" not in item:continue
        b=base64.b64decode(item["base64"])
        if len(b)<12:continue
        seq,prev,L,crc=struct.unpack(">HIHI",b[:12])
        if len(b)!=12+L:continue
        key=(prev ^ seq*41)&255;old=0;out=bytearray()
        for c in b[12:]:
            old=c^old^key;out.append(old)
        if zlib.crc32(out)&0xffffffff!=crc:continue
        valid[(seq,prev)]=(crc,bytes(out))
    parent=0;seq=min(s for s,p in valid if p==0);parts=[]
    while (seq,parent) in valid:
        parent,part=valid[seq,parent];parts.append(part);seq+=1
    raw=b"".join(parts)
    assert len(raw)==ob["size"] and parent==ob["terminal_crc"] and hashlib.sha256(raw).hexdigest()==ob["archive_sha256"]
    return raw[256:304].decode("ascii")

@register("Residue Mirror")
def solve_residue_mirror(record):
    ob=json_obs(record);val=0;mod=1
    for p,s,prod,a,b,q,c in ob["rows"]:
        roots=[v for v in range(p) if (v*v-s*v+prod)%p==0 and (a*v*v+b*v-q)%p==0 and (v**3+3*v+5-c)%p==0]
        assert len(roots)==1
        val+=mod*((roots[0]-val)*pow(mod,-1,p)%p);mod*=p
    assert val<2**105
    return str(val)

@register("Polyform Foundry")
def solve_polyforms(record):
    ob=json_obs(record);W,H=ob["width"],ob["height"]
    holes=set(map(tuple,ob["holes"]));board={(x,y) for y in range(H) for x in range(W)}-holes
    ids=sorted(ob["pieces"]);anchors={a:tuple(v) for a,v in ob["anchors"].items()}
    rows=[];byconstraint=collections.defaultdict(list)
    for ix,lab in enumerate(ids):
        forms=set()
        for swap in (False,True):
            for sx,sy in itertools.product((1,-1),repeat=2):
                pts=[(sx*(y if swap else x),sy*(x if swap else y)) for x,y in ob["pieces"][lab]]
                minx=min(x for x,y in pts);miny=min(y for x,y in pts)
                forms.add(tuple(sorted((x-minx,y-miny) for x,y in pts)))
        placements=set()
        for form in forms:
            ax,ay=anchors[lab]
            for fx,fy in form:
                pts=frozenset((x+ax-fx,y+ay-fy) for x,y in form)
                if pts<=board and not any(pt in pts for other,pt in anchors.items() if other!=lab):placements.add(pts)
        for pts in placements:
            mask=sum(1<<(y*W+x) for x,y in pts)|(1<<(W*H+ix))
            ind=len(rows);rows.append((lab,pts,mask))
            for x,y in pts:byconstraint[y*W+x].append(ind)
            byconstraint[W*H+ix].append(ind)
    allmask=sum(1<<(y*W+x) for x,y in board)|sum(1<<(W*H+i) for i in range(len(ids)))
    sols=[]
    def dfs(used,selected):
        if used==allmask:sols.append(selected);return len(sols)>=2
        choices=None;missing=allmask^used
        while missing:
            bit=missing&-missing;missing-=bit
            cand=[i for i in byconstraint[bit.bit_length()-1] if not rows[i][2]&used]
            if not cand:return False
            if choices is None or len(cand)<len(choices):
                choices=cand
                if len(cand)==1:break
        for i in choices:
            if dfs(used|rows[i][2],selected+[i]):return True
        return False
    dfs(0,[]);assert len(sols)==1
    chosen={rows[i][0]:rows[i][1] for i in sols[0]}
    return "|".join(lab+":"+ ",".join(f"{x}.{y}" for x,y in sorted(chosen[lab],key=lambda p:(p[1],p[0]))) for lab in ids)

@register("Projection Calc")
def solve_projection(record):
    from scipy.optimize import linprog
    ob=json_obs(record);W,H=ob["width"],ob["height"];N=W*H
    ms=ob["measurements"];A=np.array([m["mask"] for m in ms]);b=np.array([m["reading"] for m in ms]);M=len(ms)
    trusted=[];tb=[]
    for y in range(H):trusted.append([int(i//W==y) for i in range(N)]);tb.append(ob["row_totals"][y])
    for x in range(W):trusted.append([int(i%W==x) for i in range(N)]);tb.append(ob["column_totals"][x])
    result=linprog(np.r_[np.zeros(N),np.ones(M)],
                   A_ub=np.vstack((np.c_[A,-np.eye(M)],np.c_[-A,-np.eye(M)])),b_ub=np.r_[b,-b],
                   A_eq=np.c_[np.array(trusted),np.zeros((len(tb),M))],b_eq=tb,
                   bounds=[(0,ob["max_cell"])]*N+[(0,None)]*M,method="highs")
    assert result.success,result.message
    v=np.rint(result.x[:N]).astype(int)
    assert np.allclose(v,result.x[:N]) and np.all(np.array(trusted)@v==tb)
    bad=[m["id"] for m,est in zip(ms,A@v) if est!=m["reading"]]
    assert len(bad)==ob.get("damaged_count",ob.get("faults",7))
    return "".join(map(str,v))+"|"+",".join(sorted(bad))


@register("Mixed Radix")
def solve_mixed_radix(record):
    ob=json_obs(record);bases=ob["bases"]
    digits=[]
    for value,observed in ob["probes"]:
        dd=[]
        for b in bases:dd.append(value%b);value//=b
        assert value==0
        digits.append(dd)
    mapping=[]
    for j in range(len(bases)):
        matches=[i for i in range(len(bases)) if all(ds[i]==pr[1][j] for ds,pr in zip(digits,ob["probes"]))]
        assert len(matches)==1;mapping.append(matches[0])
    recovered=[0]*len(bases)
    for j,d in enumerate(ob["target"]):recovered[mapping[j]]=d
    val=0;mul=1
    for d,b in zip(recovered,bases):val+=d*mul;mul*=b
    return str(val)


@register("Trellis Echo")
def solve_trellis(record):
    experiments=json_obs(record,"known-experiments.json")
    cap=json_obs(record,"capture.json");nch=experiments["output_channels"];memory=experiments["memory"]
    xx=[];yy=[[] for _ in range(nch)]
    for tr in experiments["training"]:
        history=0
        for i,bit in enumerate(tr["input"]):
            x=(history<<1)|int(bit);history=x&((1<<memory)-1);xx.append(x)
            for j in range(nch):yy[j].append(int(tr["output"][nch*i+j]))
    masks=[];pols=[]
    for j in range(nch):
        opts=sorted((sum((((x&m).bit_count()&1)^p)!=v for x,v in zip(xx,yy[j])),m,p) 
                    for m in range(1,1<<(memory+1)) for p in (0,1))
        assert opts[0][0]<opts[1][0]
        _,m,p=opts[0];masks.append(m);pols.append(p)
    encoder={x:tuple(((x&m).bit_count()&1)^p for m,p in zip(masks,pols)) for x in range(1<<(memory+1))}
    dp={0:(0,"")}
    for i in range(0,len(cap["encoded"]),nch):
        observed=tuple(map(int,cap["encoded"][i:i+nch]));new={}
        for state,(cost,bits) in dp.items():
            for b in (0,1):
                x=(state<<1)|b;ns=x&((1<<memory)-1)
                value=(cost+sum(a!=z for a,z in zip(encoder[x],observed)),bits+str(b))
                if ns not in new or value<new[ns]:new[ns]=value
        dp=new
    cost,bits=dp[0];assert bits[-cap["tail_bits"]:]== "0"*cap["tail_bits"]
    bits=bits[:-cap["tail_bits"]]
    raw=bytes(int(bits[i:i+8],2) for i in range(0,len(bits),8))
    assert len(raw)==cap["payload_bytes"] and (zlib.crc32(raw[:-4])&0xffffffff)==int.from_bytes(raw[-4:],"big")
    return raw[:-4].decode("ascii")+"|"+",".join(map(str,masks))+"|"+"".join(map(str,pols))

@register("Black Pendulum: Phantom Clock")
def solve_phantom(record):
    ob=json_obs(record);imp=ob["impulses"];N=len(imp)
    ds=np.repeat(np.arange(ob["divisors"][0],ob["divisors"][1]+1),ob["final_velocity_bounds"][1]-ob["final_velocity_bounds"][0]+1)
    fv=np.tile(np.arange(ob["final_velocity_bounds"][0],ob["final_velocity_bounds"][1]+1),ob["divisors"][1]-ob["divisors"][0]+1)
    x=np.full(len(ds),ob["final_position"],dtype=np.int64);v=fv.copy()
    positions=np.empty((N,len(ds)),dtype=np.int64)
    for t in range(N-1,-1,-1):
        positions[t]=x
        x=x-v;v=v-imp[t]+x//ds
    sel=np.where((x>=ob["initial_x_bounds"][0])&(x<=ob["initial_x_bounds"][1])&
                 (v>=ob["initial_v_bounds"][0])&(v<=ob["initial_v_bounds"][1]))[0]
    positions=positions[:,sel];ticks=np.array([r["tick"] for r in ob["readings"]]);readings=np.array([r["sensor"] for r in ob["readings"]])
    found=[]
    for shift in range(ob["clock_shifts"][0],ob["clock_shifts"][1]+1):
        for gain in ob["gain_options"]:
            biases=readings[:,None]-gain*positions[ticks+shift]
            for j,idx in enumerate(sel):
                bias,count=collections.Counter(biases[:,j].tolist()).most_common(1)[0]
                if count!=len(ticks)-ob["corrupt_count"] or not ob["bias_bounds"][0]<=bias<=ob["bias_bounds"][1]:continue
                bad=sorted(ticks[biases[:,j]!=bias].tolist())
                found.append(",".join(map(str,[x[idx],v[idx],ds[idx],fv[idx],shift,gain,bias]))+"|"+",".join(map(str,bad)))
    assert len(found)==1,("phantom solutions",len(found))
    return found[0]


@register("Phase Mesh")
def solve_phase_mesh(record):
    ob=json_obs(record);p=ob["modulus"];nodes=ob["nodes"];idx={s:i for i,s in enumerate(nodes)};n=len(nodes)
    D=np.zeros((n,n),dtype=np.int64)
    for e in ob["readings"]:
        a,b=idx[e["a"]],idx[e["b"]];D[a,b]=e["delta"];D[b,a]=-e["delta"]%p
    anchor,av=ob["anchor"];ai=idx[anchor];phases=[]
    for j in range(n):
        if j==ai:phases.append(av);continue
        cnt=collections.Counter(int((D[ai,k]+D[k,j]+av)%p) for k in range(n) if k not in (ai,j))
        phases.append(cnt.most_common(1)[0][0])
    for _ in range(3):
        new=[collections.Counter((phases[k]+int(D[k,j]))%p for k in range(n) if k!=j).most_common(1)[0][0] for j in range(n)]
        shift=(av-new[ai])%p;new=[(v+shift)%p for v in new]
        if new==phases:break
        phases=new
    bad=[e["id"] for e in ob["readings"] if (phases[idx[e["b"]]]-phases[idx[e["a"]]])%p!=e["delta"]]
    assert len(bad)==ob["faults"]
    return ",".join(map(str,phases))+"|"+",".join(sorted(bad))

@register("Matching Vault")
def solve_matching_vault(record):
    left=json_obs(record,"left-register.json")["records"]
    right=json_obs(record,"right-register.json");probes=right["calibration"]
    mapping=[]
    for j in range(5):
        opts=[]
        for i in range(5):
            for sign in (-1,1):
                off,count=collections.Counter(y[j]-sign*x[i] for x,y in probes).most_common(1)[0]
                opts.append((count,i,sign,off))
        opts.sort(reverse=True);assert opts[0][0]>opts[1][0]
        _,i,s,o=opts[0];mapping.append((i,s,o))
    result=[]
    for l in sorted(left,key=lambda r:r["id"]):
        exp=[s*l["signature"][i]+o for i,s,o in mapping]
        cand=[r["id"] for r in right["records"] if sum(a!=b for a,b in zip(exp,r["signature"]))==1]
        assert len(cand)==1;result.append(l["id"]+":"+cand[0])
    assert len({s.split(":")[1] for s in result})==len(left)
    return ",".join(result)

def edit_distance(a,b):
    prev=list(range(len(b)+1))
    for i,ca in enumerate(a,1):
        cur=[i]
        for j,cb in enumerate(b,1):cur.append(min(prev[j]+1,cur[-1]+1,prev[j-1]+(ca!=cb)))
        prev=cur
    return prev[-1]

@register("Scarred Inscription")
def solve_inscriptions(record):
    ob=json_obs(record);alpha=ob["alphabet"];L=ob["original_length"];out=[]
    for r in sorted(ob["records"],key=lambda r:r["index"]):
        source=next((s for s in r["copies"] if len(s)==L+1),None);candidates=set()
        if source is None:
            source=r["copies"][0]
            bases={source[:i]+c+source[i:] for i in range(len(source)+1) for c in alpha}
        else:
            bases={source[:i]+source[i+1:] for i in range(len(source))}
        for base in bases:
            if zlib.crc32(base.encode())&0xffffffff==r["crc32"]:candidates.add(base)
            for i in range(L):
                for c in alpha:
                    if c==base[i]:continue
                    s=base[:i]+c+base[i+1:]
                    if zlib.crc32(s.encode())&0xffffffff==r["crc32"]:candidates.add(s)
        candidates={s for s in candidates if all(edit_distance(s,c)<=2 for c in r["copies"])}
        assert len(candidates)==1
        out.append(candidates.pop())
    return "".join(out)


@register("Rotated Bit Bus")
def solve_bitbus(record):
    ob=json_obs(record);mappings=[]
    for j in range(32):
        opts=[]
        for i in range(32):
            for x in (0,1):
                wrong=sum((((a>>i)&1)^x)!=((b>>j)&1) for a,b in ob["probes"])
                opts.append((wrong,i,x))
        opts.sort();assert opts[0][0]<opts[1][0];mappings.append(opts[0][1:])
    assert len({i for i,x in mappings})==32
    raw=b""
    for c in ob["target"]:
        val=sum((((c>>j)&1)^x)<<i for j,(i,x) in enumerate(mappings))
        raw+=val.to_bytes(4,"little")
    return raw.decode("ascii")

@register("Composite Register")
def solve_composite_register(record):
    ob=json_obs(record);p=ob["p"];probes=ob["probes"];d=len(probes[0][0]);A=[x+[1] for x,y in probes]
    rng=np.random.default_rng(0);coef=None
    for _ in range(300):
        sub=rng.choice(len(probes),d+1,replace=False).tolist()
        try:cc=[modular_solve([A[i] for i in sub],[probes[i][1][j] for i in sub],p) for j in range(d)]
        except ValueError:continue
        bad=sum(any(sum(a*b for a,b in zip(c,xx))%p!=y for c,y in zip(cc,yy)) for xx,(_,yy) in zip(A,probes))
        if bad==5:coef=cc;break
    assert coef is not None
    raw=[]
    for target in ob["target"]:
        raw.extend(modular_solve([c[:-1] for c in coef],[(y-c[-1])%p for y,c in zip(target,coef)],p))
    return bytes(raw).rstrip(b"\0").decode("ascii")

@register("Residue Chronicle")
def solve_residue_chronicle(record):
    cap=json_obs(record,"captures.json");cal=json_obs(record,"channel-calibration.json")
    captures={r["channel"]:r["captured"] for r in cap["records"]};rs=[];ps=[];ids=[]
    for ch in cal["channels"]:
        p=ch["modulus"];probes=ch["test_vectors"];models={}
        for (x1,y1),(x2,y2) in itertools.combinations(probes,2):
            if (x2-x1)%p==0:continue
            a=(y2-y1)*pow((x2-x1)%p,-1,p)%p;b=(y1-a*x1)%p
            count=sum((a*x+b)%p==y for x,y in probes)
            if a and count==len(probes)-2:models[a,b]=count
        assert len(models)==1
        a,b=next(iter(models));rs.append((captures[ch["channel"]]-b)*pow(a,-1,p)%p);ps.append(p);ids.append(ch["channel"])
    full=0;mod=1
    for r,p in zip(rs,ps):full+=mod*((r-full)*pow(mod,-1,p)%p);mod*=p
    found=[]
    for bad in itertools.combinations(range(len(ps)),cap["faults"]):
        goodmod=mod//math.prod(ps[i] for i in bad);value=full%goodmod
        if value >=1<<cap["bit_limit"]:continue
        if hashlib.sha256(value.to_bytes((cap["bit_limit"]+7)//8,"big")).hexdigest()!=cap["sha256"]:continue
        actual=[ids[i] for i,(r,p) in enumerate(zip(rs,ps)) if value%p!=r]
        assert len(actual)==cap["faults"];found.append(str(value)+"|"+",".join(sorted(actual)))
    assert len(found)==1
    return found[0]


@register("Serial Operators")
def solve_serial(record):
    ob=json_obs(record);p=ob["p"];groups=collections.defaultdict(list)
    for name,x,y in ob["probes"]:groups[name].append((x,y))
    trans={}
    for name,probes in groups.items():
        a,b=modular_solve([[x,1] for x,y in probes],[y for x,y in probes],p);assert a!=0;trans[name]=(a,b)
    x=ob["terminal"]
    for name in ob["program"][::-1]:
        a,b=trans[name];x=(x-b)*pow(a,-1,p)%p
    return str(x)

@register("Fragmented Seating")
def solve_seating(record):
    ob=json_obs(record);names=ob["names"];n=len(names);idx={s:i for i,s in enumerate(names)}
    tables={}
    for i in range(n):
        for j in range(n):
            if i!=j:tables[i,j]=[{y for y in range(n) if y!=x} for x in range(n)]
    for c in ob["constraints"]:
        i,j=idx[c["a"]],idx[c["b"]];kind=c["kind"];v=c["value"]
        for x in range(n):
            for y in range(n):
                ok=(x<y if kind=="before" else abs(x-y)==v if kind=="distance" else abs(x-y)%2==v if kind=="parity" else abs(x-y)>=v)
                if not ok:tables[i,j][x].discard(y);tables[j,i][y].discard(x)
    sols=[]
    def dfs(ds):
        ds=[set(s) for s in ds];changed=True
        while changed:
            changed=False
            for (i,j),allowed in tables.items():
                keep={x for x in ds[i] if allowed[x]&ds[j]}
                if not keep:return
                if keep!=ds[i]:ds[i]=keep;changed=True
        if all(len(s)==1 for s in ds):sols.append([next(iter(s)) for s in ds]);return
        i=min((i for i in range(n) if len(ds[i])>1),key=lambda i:len(ds[i]))
        for x in sorted(ds[i]):
            new=ds.copy();new[i]={x};dfs(new)
            if len(sols)>1:return
    dfs([set(range(n)) for _ in range(n)]);assert len(sols)==1
    return ",".join(names[i] for i in sorted(range(n),key=lambda i:sols[0][i]))

@register("Archive of Echoes: Broken Directory")
def solve_broken_directory(record):
    card=json_obs(record);valid=set()
    for item in obs_list(record):
        if "base64" not in item:continue
        b=base64.b64decode(item["base64"])
        if len(b)<8:continue
        for rev in ("A","B"):
            if rev=="A":parent,ordinal,L,crc=struct.unpack("<BBHI",b[:8])
            else:crc,ordinal,parent,L=struct.unpack(">IBBH",b[:8])
            if ordinal>=8 or L!=len(b)-8 or L%2:continue
            whiten=(parent^(ordinal*29))&255
            data=bytes(x^whiten for x in b[8:])
            out=bytearray();old=0;good=True
            for i in range(0,len(data),2):
                count,value=(data[i],data[i+1]) if rev=="A" else (data[i+1],data[i])
                if count==0:good=False;break
                for _ in range(count):old^=value;out.append(old)
            if good and (zlib.crc32(out)&0xffffffff)==crc:valid.add((ordinal,parent,crc,bytes(out)))
    adj=collections.defaultdict(list)
    for ordinal,parent,crc,out in valid:adj[ordinal,parent].append((crc,out))
    N=card["blocks"]
    @functools.lru_cache(None)
    def can_reach(i,parent):
        if i==N:return True
        return any((i!=N-1 or crc==card["terminal_crc32"]) and can_reach(i+1,crc&255)
                   for crc,data in adj[i%8,parent])
    sols=[];nodes=0
    def dfs(i,parent,parts):
        nonlocal nodes
        nodes+=1
        if i==N:
            raw=b"".join(parts)
            if hashlib.sha256(raw).hexdigest()==card["archive_sha256"]:sols.append(raw)
            return
        for crc,data in adj[i%8,parent]:
            if i==N-1 and crc!=card["terminal_crc32"]:continue
            if can_reach(i+1,crc&255):dfs(i+1,crc&255,parts+[data])
    dfs(0,0,[])
    assert len(sols)==1
    print("Directory valid blocks",len(valid),"search nodes",nodes)
    return sols[0].decode("ascii")

def berlekamp_welch(points,degree,errors,p):
    A=[];b=[]
    for x,y in points:
        A.append([pow(x,i,p) for i in range(degree+errors+1)]+[(-y*pow(x,i,p))%p for i in range(errors)])
        b.append(y*pow(x,errors,p)%p)
    v=modular_solve(A,b,p)
    q=v[:degree+errors+1];e=v[degree+errors+1:]+[1];rem=q.copy();out=[0]*(degree+1)
    for i in range(degree+errors,errors-1,-1):
        c=rem[i];out[i-errors]=c
        for j in range(errors+1):rem[i-errors+j]=(rem[i-errors+j]-c*e[j])%p
    assert not any(rem)
    return out

@register("Split Codeword")
def solve_split_codeword(record):
    ob=json_obs(record);p=ob["p"]
    c=berlekamp_welch(ob["observations"],9,5,p)
    assert c[-1]==1
    roots=[x for x in range(p) if sum(v*pow(x,i,p) for i,v in enumerate(c))%p==0]
    assert len(roots)==9
    return ",".join(map(str,roots))

@register("Coupled Placement")
def solve_coupled_placement(record):
    from scipy.optimize import linear_sum_assignment
    ob=json_obs(record);P=ob["placement"];W=ob["interaction"];D=ob["distance"];n=len(P);INF=10**12
    allowed=[[j for j,c in enumerate(row) if c is not None] for row in P]
    order=sorted(range(n),key=lambda i:(len(allowed[i]),-sum(W[i])))
    best=(INF,());assignment=[-1]*n;nodes=0;begin=time.monotonic()
    @functools.lru_cache(None)
    def residual(k,mask):
        instruments=order[k:];sites=[s for s in range(n) if (mask>>s)&1]
        lower=0
        for ix,i in enumerate(instruments):
            ci=[s for s in allowed[i] if (mask>>s)&1]
            if not ci:return None
            for j in instruments[ix+1:]:
                cj=[s for s in allowed[j] if (mask>>s)&1]
                dist=min((D[a][b] for a in ci for b in cj if a!=b),default=INF)
                if dist==INF:return None
                lower+=W[i][j]*dist
        return instruments,sites,lower
    def dfs(k,mask,cost):
        nonlocal best,nodes
        nodes+=1
        if nodes%10000==0 and time.monotonic()-begin>35:raise TimeoutError(("placement",nodes,best))
        if k==n:
            best=min(best,(cost,tuple(assignment)));return
        rr=residual(k,mask)
        if rr is None:return
        instruments,sites,pairlow=rr
        C=np.full((len(instruments),len(sites)),INF,dtype=np.int64)
        for a,i in enumerate(instruments):
            for b,s in enumerate(sites):
                if P[i][s] is not None:
                    C[a,b]=P[i][s]+sum(W[i][j]*D[s][assignment[j]] for j in order[:k])
        aa,bb=linear_sum_assignment(C);bound=cost+int(C[aa,bb].sum())+pairlow
        if bound>best[0]:return
        i=order[k]
        for inc,s in sorted((int(C[0,b]),s) for b,s in enumerate(sites) if C[0,b]<INF):
            if cost+inc>best[0]:continue
            assignment[i]=s;dfs(k+1,mask^(1<<s),cost+inc);assignment[i]=-1
    dfs(0,(1<<n)-1,0)
    print("Placement searched",nodes,"cost",best[0])
    assert best[0]<INF
    return ",".join(map(str,best[1]))+"|"+str(best[0])

@register("Threefold Budget")
def solve_threefold_budget(record):
    ob=json_obs(record);items=sorted(ob["items"],key=lambda x:x["id"]);caps=ob["budgets"]
    shape=tuple(c+1 for c in caps);dp=np.zeros(shape,dtype=np.int32);suffix=[None]*(len(items)+1);suffix[-1]=dp
    for i in range(len(items)-1,-1,-1):
        a,b,c=items[i]["costs"];new=dp.copy()
        new[a:,b:,c:]=np.maximum(new[a:,b:,c:],dp[:shape[0]-a,:shape[1]-b,:shape[2]-c]+items[i]["value"])
        dp=new;suffix[i]=dp
    optimum=int(dp[tuple(caps)]);remain=optimum;budget=caps.copy();selected=[]
    for i,item in enumerate(items):
        rem=[a-b for a,b in zip(budget,item["costs"])]
        if min(rem)>=0 and int(suffix[i+1][tuple(rem)])+item["value"]==remain:
            selected.append(item["id"]);budget=rem;remain-=item["value"]
    assert remain==0
    return str(optimum)+"|"+",".join(selected)


@register("Lane Permutation")
def solve_lanes(record):
    card=json_obs(record);width=card["width"];cal=[(bytes.fromhex(a),bytes.fromhex(b)) for a,b in card["calibration"]]
    maps=[]
    for j in range(width):
        options=[]
        for i in range(width):
            mask,cnt=collections.Counter(a[i]^b[j] for a,b in cal).most_common(1)[0]
            options.append((cnt,i,mask))
        options.sort(reverse=True);assert options[0][0]>options[1][0]
        maps.append(options[0][1:])
    assert len({i for i,m in maps})==width
    lanes={int(Path(o["name"]).stem):base64.b64decode(o["base64"]) for o in obs_list(record) if "base64" in o}
    raw=bytearray()
    for word in zip(*(lanes[i] for i in range(width))):
        decoded=bytearray(width)
        for j,(i,mask) in enumerate(maps):decoded[i]=word[j]^mask
        raw.extend(decoded)
    assert not any(raw[card["size"]:])
    raw=raw[:card["size"]]
    assert hashlib.sha256(raw).hexdigest()==card["archive_sha256"]
    return raw[256:304].decode("ascii")

@register("Cipher Cages")
def solve_cages(record):
    ob=json_obs(record);n=ob["size"];N=n*n;givens=dict(ob["givens"])
    units=[[r*n+c for c in range(n)] for r in range(n)]+[[r*n+c for r in range(n)] for c in range(n)]
    cages=[]
    for cage in ob["cages"]:
        cells=cage["cells"];choices=[]
        def generate(cur,total):
            k=len(cur)
            if k==len(cells):
                if total==cage["sum"]:choices.append(tuple(cur))
                return
            remain=len(cells)-k-1
            for v in ([givens[cells[k]]] if cells[k] in givens else range(1,n+1)):
                if total+v+remain>cage["sum"] or total+v+remain*n<cage["sum"]:continue
                if any(v==u and (cells[j]//n==cells[k]//n or cells[j]%n==cells[k]%n) for j,u in enumerate(cur)):continue
                generate(cur+[v],total+v)
        generate([],0);assert choices
        cages.append((cells,choices))
    nodes=0;solutions=[];begun=time.monotonic()
    def search(dom,choices):
        nonlocal nodes
        nodes+=1
        if nodes%500==0 and time.monotonic()-begun>35:raise TimeoutError(("cages",nodes))
        dom=[set(d) for d in dom];choices=choices.copy()
        while True:
            changed=False
            for ci,(cells,_) in enumerate(cages):
                opts=[opt for opt in choices[ci] if all(v in dom[cell] for cell,v in zip(cells,opt))]
                if not opts:return
                choices[ci]=opts
                for j,cell in enumerate(cells):
                    allowed={opt[j] for opt in opts}
                    if allowed!=dom[cell]:dom[cell]=allowed;changed=True
            for unit in units:
                fixed=[next(iter(dom[i])) for i in unit if len(dom[i])==1]
                if len(fixed)!=len(set(fixed)):return
                fixed=set(fixed)
                for i in unit:
                    if len(dom[i])>1:
                        dd=dom[i]-fixed
                        if not dd:return
                        if dd!=dom[i]:dom[i]=dd;changed=True
                for v in range(1,n+1):
                    cells=[i for i in unit if v in dom[i]]
                    if not cells:return
                    if len(cells)==1 and dom[cells[0]]!={v}:dom[cells[0]]={v};changed=True
                # Naked subsets (pairs and triples).
                unsettled=[i for i in unit if 1<len(dom[i])<=3]
                for size in (2,3):
                    for subset in itertools.combinations(unsettled,size):
                        union=set().union(*(dom[i] for i in subset))
                        if len(union)<size:return
                        if len(union)==size:
                            for i in unit:
                                if i in subset:continue
                                dd=dom[i]-union
                                if not dd:return
                                if dd!=dom[i]:dom[i]=dd;changed=True
            if not changed:break
        if all(len(d)==1 for d in dom):solutions.append("".join(str(next(iter(d))) for d in dom));return
        i=min((i for i in range(N) if len(dom[i])>1),key=lambda i:len(dom[i]))
        for v in sorted(dom[i]):
            new=dom.copy();new[i]={v};search(new,choices)
            if len(solutions)>1:return
    dom=[{givens[i]} if i in givens else set(range(1,n+1)) for i in range(N)]
    search(dom,[opts for cells,opts in cages])
    assert len(solutions)==1,("cages count",len(solutions))
    print("Cage nodes",nodes)
    return solutions[0]

@register("Mosaic of Salt: Damaged Tesserae")
def solve_mural(record):
    card=json_obs(record);n=card["size"]
    tiles=sorted((Path(o["name"]).stem,np.array(Image.open(io.BytesIO(base64.b64decode(o["base64"])))).astype(np.int16))
                 for o in obs_list(record) if "base64" in o)
    edge=[];labels=[];borders=[]
    for label,arr in tiles:
        for k in range(4):
            a=np.rot90(arr,-k)
            es=np.array([a[0,1:-1],a[1:-1,-1],a[-1,-2:0:-1],a[-2:0:-1,0]])
            edge.append(es);labels.append((label,k));borders.append(tuple(bool(np.all(e<=6)) for e in es))
    E=np.array(edge);m=len(labels);comp=[[0]*m for _ in range(4)];full=(1<<m)-1
    for side in range(4):
        dist=np.sum(np.abs(E[:,None,side]-E[None,:,(side+2)%4,::-1]),axis=(2,3))
        for i in range(m):
            if borders[i][side]:continue
            inds=np.flatnonzero(dist[i]<=card["threshold"])
            comp[side][i]=sum(1<<int(j) for j in inds if j//4!=i//4 and not borders[int(j)][(side+2)%4])
    tilemasks=[15<<(4*i) for i in range(len(tiles))]
    domains=[]
    for y in range(n):
        for x in range(n):
            ext=(y==0,x==n-1,y==n-1,x==0)
            ds=sum(1<<i for i in range(m) if borders[i]==ext and ((labels[i][0]==card["anchor"])==(x==y==0)))
            assert ds;domains.append(ds)
    neigh=[[] for _ in range(n*n)]
    for y in range(n):
        for x in range(n):
            for s,(dx,dy) in enumerate(((0,-1),(1,0),(0,1),(-1,0))):
                xx,yy=x+dx,y+dy
                if 0<=xx<n and 0<=yy<n:neigh[y*n+x].append((s,yy*n+xx))
    @functools.lru_cache(None)
    def support(side,mask):
        result=0
        while mask:
            bit=mask&-mask;mask-=bit;result|=comp[side][bit.bit_length()-1]
        return result
    nodes=0;solutions=[];begun=time.monotonic()
    def propagate(ds):
        ds=ds.copy();queue=collections.deque(range(n*n))
        while True:
            while queue:
                cell=queue.popleft();mask=ds[cell]
                if not mask:return None
                tile=(mask&-mask).bit_length()-1;tile//=4
                if mask&~tilemasks[tile]==0:
                    for j in range(n*n):
                        if j!=cell and ds[j]&tilemasks[tile]:
                            ds[j]&=~tilemasks[tile]
                            if not ds[j]:return None
                            queue.append(j)
                for side,j in neigh[cell]:
                    new=ds[j]&support(side,mask)
                    if new!=ds[j]:
                        if not new:return None
                        ds[j]=new;queue.append(j)
            for tm in tilemasks:
                cells=[i for i,mask in enumerate(ds) if mask&tm]
                if not cells:return None
                if len(cells)==1:
                    i=cells[0];new=ds[i]&tm
                    if new!=ds[i]:ds[i]=new;queue.append(i)
            if not queue:return ds
    def dfs(ds):
        nonlocal nodes
        nodes+=1
        if nodes%1000==0 and time.monotonic()-begun>35:raise TimeoutError(("mural",nodes))
        ds=propagate(ds)
        if ds is None:return
        if all(mask.bit_count()==1 for mask in ds):
            solutions.append([mask.bit_length()-1 for mask in ds]);return
        i=min((i for i,mask in enumerate(ds) if mask.bit_count()>1),key=lambda i:ds[i].bit_count())
        options=ds[i]
        while options:
            bit=options&-options;options-=bit
            nd=ds.copy();nd[i]=bit;dfs(nd)
            if len(solutions)>1:return
    dfs(domains);assert len(solutions)==1,("mural",len(solutions),nodes)
    print("Mural unique; nodes",nodes)
    return ",".join(f"{labels[i][0]}:{labels[i][1]}" for i in solutions[0])

@register("Sable Grammar: Fractured Dialects")
def solve_sable(record):
    import os
    ob=json_obs(record);examples=ob["examples"];tenses=sorted({r["gloss"][5] for r in examples})
    fieldsets=((0,1),(3,4),(2,5));orders={}
    for tense in tenses:
        subset=[r for r in examples if r["gloss"][5]==tense];opts=[]
        for perm in itertools.permutations(range(3)):
            dictionaries=[collections.defaultdict(set) for _ in range(6)]
            for row in subset:
                words=row["utterance"].split()
                for role,position in enumerate(perm):
                    for field in fieldsets[role]:
                        value=row["gloss"][field]
                        if value!="?":dictionaries[field][words[position]].add(value)
            conflicts=sum(len(values)-1 for d in dictionaries for values in d.values())
            opts.append((conflicts,perm))
        opts.sort();assert opts[0][0]==0 and opts[1][0]>0
        orders[tense]=opts[0][1]
    nounwords=[[],[]];verbs={}
    for row in examples:
        words=row["utterance"].split();g=row["gloss"];order=orders[g[5]]
        for role in (0,1):nounwords[role].append(words[order[role]])
        word=words[order[2]]
        if g[2]!="?":
            v=(g[2],g[5])
            assert word not in verbs or verbs[word]==v
            verbs[word]=v
    prefixes=[os.path.commonprefix(words) for words in nounwords];nounmap={}
    for row in examples:
        g=row["gloss"];words=row["utterance"].split();order=orders[g[5]]
        for role,(lexfield,numfield) in enumerate(fieldsets[:2]):
            word=words[order[role]];core=word[len(prefixes[role]):]
            if g[lexfield]!="?":
                value=(g[lexfield],g[numfield])
                assert core not in nounmap or nounmap[core]==value
                nounmap[core]=value
    result=[]
    for query in ob["queries"]:
        words=query.split();matches=[]
        for tense,order in orders.items():
            vw=words[order[2]]
            if vw not in verbs or verbs[vw][1]!=tense:continue
            nouns=[]
            for role in (0,1):
                word=words[order[role]]
                if not word.startswith(prefixes[role]):break
                core=word[len(prefixes[role]):]
                if core not in nounmap:break
                nouns.append(nounmap[core])
            if len(nouns)==2:matches.append([*nouns[0],verbs[vw][0],*nouns[1],tense])
        assert len(matches)==1,(query,matches,prefixes)
        result.append("-".join(matches[0]))
    print("Sable noun prefixes",prefixes,"role orders",orders)
    return "|".join(result)

@register("Interference Spectrum")
def solve_interference(record):
    ob=json_obs(record);costs=ob["costs"];n=len(costs);adj=[set() for _ in range(n)]
    for a,b in ob["edges"]:adj[a].add(b);adj[b].add(a)
    best=(10**12,());nodes=0
    def dfs(dom):
        nonlocal best,nodes
        nodes+=1;dom=dom.copy();queue=collections.deque(i for i,m in enumerate(dom) if m.bit_count()==1)
        while queue:
            i=queue.popleft()
            for j in adj[i]:
                if dom[j]&dom[i]:
                    dom[j]&=~dom[i]
                    if not dom[j]:return
                    if dom[j].bit_count()==1:queue.append(j)
        lower=sum(min(costs[i][c] for c in range(4) if (m>>c)&1) for i,m in enumerate(dom))
        if lower>best[0]:return
        if all(m.bit_count()==1 for m in dom):
            vector=tuple(m.bit_length()-1 for m in dom)
            best=min(best,(lower,vector));return
        i=min((i for i,m in enumerate(dom) if m.bit_count()>1),key=lambda i:(dom[i].bit_count(),-len(adj[i])))
        for c in sorted((c for c in range(4) if (dom[i]>>c)&1),key=lambda c:(costs[i][c],c)):
            new=dom.copy();new[i]=1<<c;dfs(new)
    dfs([15]*n);assert best[0]<10**12
    print("Color nodes",nodes)
    return str(best[0])+"|"+"".join(map(str,best[1]))

@register("Numbered Shares")
def solve_numbered_shares(record):
    ob=json_obs(record);p=ob["p"];coords={((x*x+17*x+9)%p,(x**3+3*x)%p):x for x in range(1,101)}
    points=[(coords[a,b],c) for a,b,c in ob["shares"]]
    poly=berlekamp_welch(points,11,9,p)
    assert sum(sum(v*pow(x,i,p) for i,v in enumerate(poly))%p!=y for x,y in points)==9
    return ",".join(map(str,poly))

@register("Signed Road Register")
def solve_signed_road(record):
    from scipy.optimize import linprog
    ob=json_obs(record);constraints=ob["constraints"];names=sorted({x for a,b,d in constraints for x in (a,b)})
    idx={s:i for i,s in enumerate(names)};n=len(names);m=len(constraints)
    A=np.zeros((m,n))
    for j,(a,b,d) in enumerate(constraints):A[j,idx[b]]=1;A[j,idx[a]]=-1
    rhs=np.array([d for a,b,d in constraints])
    result=linprog(np.r_[np.zeros(n),np.ones(m)],A_ub=np.vstack((np.c_[A,-np.eye(m)],np.c_[-A,-np.eye(m)])),
                   b_ub=np.r_[rhs,-rhs],bounds=[(0,0)]+[(None,None)]*(n-1)+[(0,None)]*m,method="highs")
    assert result.success
    values=np.rint(result.x[:n]).astype(np.int64)
    assert np.sum(A@values!=rhs)==6 and len(set(values.tolist()))==n
    return ",".join(names[i] for i in np.argsort(values))

@register("Two Half-Rounds")
def solve_half_rounds(record):
    ob=json_obs(record);F={};G={}
    for x,y in ob["probes"]:
        l,r=x>>4,x&15;ll,rr=y>>4,y&15
        f=l^ll;g=r^rr
        assert r not in F or F[r]==f
        assert ll not in G or G[ll]==g
        F[r]=f;G[ll]=g
    out=[]
    for y in ob["target"]:
        ll,rr=y>>4,y&15;r=rr^G[ll];l=ll^F[r];out.append((l<<4)|r)
    return bytes(out).decode("ascii")

@register("Hidden Dendrite")
def solve_dendrite(record):
    ob=json_obs(record);groups=collections.defaultdict(list)
    for a,b,h in ob["replicates"]:groups[tuple(sorted((a,b)))].append(h)
    heights={}
    for pair,vs in groups.items():
        h,count=collections.Counter(vs).most_common(1)[0];assert count==5;heights[pair]=h
    parent={a:a for a in ob["leaves"]};members={a:{a} for a in ob["leaves"]}
    def root(a):
        while parent[a]!=a:a=parent[a]
        return a
    merged=[]
    for (a,b),h in sorted(heights.items(),key=lambda v:v[1]):
        ra,rb=root(a),root(b)
        if ra==rb:continue
        assert not merged or merged[-1][0]!=h
        full=members[ra]|members[rb]
        assert all(heights[tuple(sorted((x,y)))]==h for x in members[ra] for y in members[rb])
        parent[rb]=ra;members[ra]=full;merged.append((h,sorted(full)))
    assert len(merged)==len(ob["leaves"])-1
    return ";".join(str(h)+":"+ ",".join(leaves) for h,leaves in merged)

@register("Carry Cipher")
def solve_carry(record):
    ob=json_obs(record);p=ob["p"];A=[];rhs=[]
    for xx,yy in ob["probes"]:
        mult=1;known=0
        for x,y in zip(xx,yy):
            A.append([x,1,mult]);rhs.append((y-known)%p)
            mult=mult*3%p;known=(3*known+5*x+y)%p
    a,b,S=modular_solve(A,rhs,p);inv=pow(a,-1,p);out=[]
    for y in ob["target"]:
        x=(y-b-S)*inv%p;out.append(x);S=(3*S+5*x+y)%p
    return bytes(out).decode("ascii")

@register("Projective Alphabet")
def solve_projective(record):
    ob=json_obs(record);p=ob["p"];probes=ob["probes"];model=None
    def equations(x,y):
        if x==p:return [1,0,-y,0] if y!=p else [0,0,1,0]
        if y==p:return [0,0,x,1]
        return [x,1,-y*x,-y]
    def apply(v,x):
        a,b,c,d=v
        num,den=(a,c) if x==p else ((a*x+b)%p,(c*x+d)%p)
        return p if den%p==0 else num*pow(den%p,-1,p)%p
    for sub in itertools.combinations(probes,3):
        for fix in range(4):
            other=[i for i in range(4) if i!=fix];eqs=[equations(x,y) for x,y in sub]
            try:sol=modular_solve([[q[i] for i in other] for q in eqs],[-q[fix]%p for q in eqs],p)
            except ValueError:continue
            v=[0]*4;v[fix]=1
            for i,s in zip(other,sol):v[i]=s
            a,b,c,d=v
            if (a*d-b*c)%p==0:continue
            if sum(apply(v,x)!=y for x,y in probes)==9:model=v;break
        if model is not None:break
    assert model is not None
    a,b,c,d=model
    inverse=[d,-b,-c,a]
    return bytes(apply(inverse,y) for y in ob["target"]).decode("ascii")


@register("Balanced Severance")
def solve_severance(record):
    ob=json_obs(record);n=ob["vertices"];size=ob["left_size"]
    quotas=[(sum(1<<i for i in q["vertices"]),q["left_count"]) for q in ob["quotas"]]
    edges=ob["edges"];best=(10**12,());valid=0
    for selected in itertools.combinations(range(1,n),size-1):
        mask=1|sum(1<<i for i in selected)
        if any((mask&q).bit_count()!=c for q,c in quotas):continue
        valid+=1;cost=sum(w for a,b,w in edges if ((mask>>a)^(mask>>b))&1)
        best=min(best,(cost,(0,)+selected))
    assert best[0]<10**12
    print("Partition quota-valid",valid)
    return str(best[0])+"|"+",".join(map(str,best[1]))

@register("Triangular Function")
def solve_triangular(record):
    ob=json_obs(record);probes=ob["probes"];width=ob["width"];N=len(probes)
    columns=[sum(((x>>j)&1)<<r for r,(x,y) in enumerate(probes)) for j in range(width)]
    models=[]
    for i in range(width):
        features=[(1<<N)-1]+columns[:i];basis={}
        for j,v in enumerate(features):
            coef=1<<j
            while v:
                bit=v.bit_length()-1
                if bit not in basis:basis[bit]=(v,coef);break
                b,c=basis[bit];v^=b;coef^=c
        target=sum((((x^y)>>i)&1)<<r for r,(x,y) in enumerate(probes));found=[]
        pairs=[None] if i<2 else list(itertools.combinations(range(i),2))
        for pair in pairs:
            v=target^(0 if pair is None else columns[pair[0]]&columns[pair[1]]);coef=0
            while v:
                bit=v.bit_length()-1
                if bit not in basis:break
                b,c=basis[bit];v^=b;coef^=c
            if v==0:found.append((coef,pair))
        assert len(found)==1
        models.append(found[0])
    out=bytearray()
    for y in ob["target"]:
        x=0
        for i,(coef,pair) in enumerate(models):
            v=((coef>>1)&x).bit_count()&1
            v^=coef&1
            if pair is not None:v^=((x>>pair[0])&(x>>pair[1]))&1
            x|=(((y>>i)&1)^v)<<i
        out.extend(x.to_bytes((width+7)//8,"little"))
    return out.rstrip(b"\0").decode("ascii")


@register("State Bus")
def solve_state_bus(record):
    ob=json_obs(record);mapping={(s,y):(x,t) for s,x,y,t in ob["probes"]};state=0;out=[]
    for y in ob["target"]:
        x,state=mapping[state,y];out.append(str(x))
    return "".join(out)


@register("Reordered Alphabet")
def solve_reordered_alphabet(record):
    card=json_obs(record,"card.json");records=json_obs(record,"records.json");mapping={}
    for e in card["examples"]:
        standard=base64.b32encode(bytes.fromhex(e["raw"])).decode().rstrip("=")
        assert len(standard)==len(e["encoded"])
        for a,b in zip(e["encoded"],standard):
            assert a not in mapping or mapping[a]==b
            mapping[a]=b
    assert len(mapping)==32 and len(set(mapping.values()))==32
    kept={}
    for r in records:
        if zlib.crc32(r["content"].encode())&0xffffffff!=r["crc32"]:continue
        assert r["order"] not in kept or kept[r["order"]]==r["content"]
        kept[r["order"]]=r["content"]
    assert sorted(kept)==list(range(len(kept)))
    encoded="".join(kept[i] for i in sorted(kept)).translate(str.maketrans(mapping))
    raw=base64.b32decode(encoded+"="*((-len(encoded))%8))
    assert len(raw)==card["size"] and hashlib.sha256(raw).hexdigest()==card["archive_sha256"]
    return raw[256:304].decode("ascii")

@register("Ghost Instrument: Coupled Sensors")
def solve_ghost_instrument(record):
    cal=json_obs(record,"calibration.json");aa=json_obs(record,"instrument-a.json");bb=json_obs(record,"instrument-b.json")
    pairs=cal["feature_pairs"];perm=[]
    for j in range(8):
        scores=sorted((sum(r["canonical"][i]==r["sensor_b"][j] for r in pairs),i) for i in range(8))
        assert scores[-1][0]>scores[-2][0];perm.append(scores[-1][1])
    assert len(set(perm))==8
    q=cal["quantum"];gainmodels=[]
    for gain in cal["gain_options"]:
        for bias in range(cal["bias_bounds"][0],cal["bias_bounds"][1]+1):
            wrong=sum(((gain*r["level"]+bias)//q)*q!=r["reading"] for r in cal["gain_calibration"])
            if wrong==cal["gain_faults"]:gainmodels.append((gain,bias))
    assert len(gainmodels)==1;gain,bias=gainmodels[0]
    A=np.array([[1]+r["features"] for r in aa["rows"]],dtype=np.int64);ya=np.array([r["reading"] for r in aa["rows"]])
    br=[]
    for r in bb["rows"]:
        x=[0]*8
        for j,i in enumerate(perm):x[i]=r["features"][j]
        br.append([1]+x)
    B=np.array(br,dtype=np.int64);yb=np.array([r["reading"] for r in bb["rows"]])
    rng=np.random.default_rng(0);pool=list(range(len(A)));tried=set();solution=None
    for attempt in range(100000):
        sub=rng.choice(pool,9,replace=False)
        try:v=np.linalg.solve(A[sub],ya[sub])
        except np.linalg.LinAlgError:continue
        rounded=np.rint(v).astype(np.int64)
        if np.any(abs(rounded)>27) or not np.allclose(v,rounded,atol=1e-6,rtol=0):continue
        co=tuple(rounded.tolist())
        if co in tried:continue
        tried.add(co);bada=A@rounded!=ya;badb=((gain*(B@rounded)+bias)//q)*q!=yb
        if int(np.sum(bada))==aa["bad_count"] and int(np.sum(badb))==bb["bad_count"]:
            solution=(rounded,bada,badb);break
        # A coherent wrong model is explicitly not authentic; remove its cluster from the proposal pool.
        if np.sum(~bada)>len(A)//2 and np.sum(bada)>=9:pool=np.flatnonzero(bada).tolist()
    assert solution is not None
    co,bada,badb=solution
    bad=[r["id"] for r,w in zip(aa["rows"],bada) if w]+[r["id"] for r,w in zip(bb["rows"],badb) if w]
    print("Ghost model found after",attempt+1,"trials")
    return ",".join(map(str,co))+"|"+",".join(map(str,perm))+f"|{gain},{bias}|"+",".join(sorted(bad))

@register("State Echo")
def solve_state_echo(record):
    ob=json_obs(record,"compound-traces.json");cap=json_obs(record,"recording.json");states=ob["states"];alpha=ob["input_symbols"];emit={}
    for t in ob["traces"]:
        key=t["start"],t["inputs"][0];value=t["outputs"][0]
        assert key not in emit or emit[key]==value
        emit[key]=value
    assert len(emit)==len(states)*len(alpha)
    transition={}
    grouped=collections.defaultdict(list)
    for t in ob["traces"]:grouped[t["start"],t["inputs"][0]].append(t)
    for key,traces in grouped.items():
        scores=sorted((sum(emit[s,t["inputs"][1]]==t["outputs"][1] for t in traces),s) for s in states)
        assert scores[-1][0]>scores[-2][0],(key,scores[-2:])
        transition[key]=scores[-1][1]
    for t in ob["traces"]:
        state=t["start"]
        for i,(x,y) in enumerate(zip(t["inputs"],t["outputs"])):
            if i!=1:assert emit[state,x]==y
            state=transition[state,x]
        assert state==t["end"]
    state=cap["initial"];out=[]
    for y in cap["encoded"]:
        inputs=[x for x in alpha if emit[state,x]==y];assert len(inputs)==1
        x=inputs[0];out.append(x);state=transition[state,x]
    stream="".join(out);assert state==cap["terminal"] and zlib.crc32(stream.encode())&0xffffffff==cap["crc32"]
    serialized="\n".join(f"{s},{x},{emit[s,x]},{transition[s,x]}" for s in sorted(states) for x in alpha)
    return stream+"|"+hashlib.sha256(serialized.encode()).hexdigest()

@register("Interaction Ghost")
def solve_interaction_ghost(record):
    ob=json_obs(record);rows=ob["rows"];X=np.array([r["features"] for r in rows],dtype=np.int64);y=np.array([r["output"] for r in rows]);N=len(rows)
    matrices=[(pair,np.c_[np.ones(N,dtype=np.int64),X,X[:,pair[0]]*X[:,pair[1]]]) for pair in itertools.combinations(range(ob["features"]),2)]
    rng=np.random.default_rng(0);found=None
    for attempt in range(10000):
        sub=rng.choice(N,ob["features"]+2,replace=False)
        for pair,A in matrices:
            try:co=np.linalg.solve(A[sub],y[sub])
            except np.linalg.LinAlgError:continue
            v=np.rint(co).astype(np.int64)
            if not v[-1] or np.any(abs(v)>ob["bound"]) or not np.allclose(v,co,atol=1e-6,rtol=0):continue
            bad=A@v!=y
            if np.sum(bad)==ob["corrupt_rows"]:found=(pair,v,bad);break
        if found is not None:break
    assert found is not None
    pair,v,bad=found
    return ",".join(map(str,pair))+"|"+",".join(map(str,v))+"|"+",".join(sorted(r["id"] for r,b in zip(rows,bad) if b))

@register("Sealed Cargo")
def solve_cargo(record):
    ob=json_obs(record);weights=ob["weights"];n=len(weights);forbid=[0]*n
    for a,b in ob["incompatibilities"]:forbid[a]|=1<<b;forbid[b]|=1<<a
    total=[0]*(1<<n);valid=[False]*(1<<n);valid[0]=True;byfirst=collections.defaultdict(list)
    for mask in range(1,1<<n):
        bit=mask&-mask;i=bit.bit_length()-1;rest=mask^bit
        total[mask]=total[rest]+weights[i]
        if total[mask]>ob["capacity"] or not valid[rest] or forbid[i]&rest:continue
        valid[mask]=True;byfirst[i].append((mask,tuple(j for j in range(n) if (mask>>j)&1)))
    @functools.lru_cache(None)
    def dp(mask):
        if not mask:return 0,()
        i=(mask&-mask).bit_length()-1;best=(n+1,())
        for take,items in byfirst[i]:
            if take&mask!=take:continue
            count,bins=dp(mask^take);best=min(best,(count+1,(items,)+bins))
        return best
    count,bins=dp((1<<n)-1)
    return str(count)+"|"+";".join(",".join(map(str,items)) for items in bins)

@register("Serpentine Film")
def solve_serpentine(record):
    ob=json_obs(record);pixels=[]
    for y,row,masked in sorted(ob["rows"]):
        actual=[v^(masked^17) for v in row]
        if y%2:actual.reverse()
        pixels.extend(actual)
    return "".join(ob["alphabet"][pixels[i]] for i in ob["indices"])

@register("Network Projection")
def solve_network_projection(record):
    from scipy.optimize import linprog
    ob=json_obs(record);n=len(ob["nodes"]);cal=ob["label_calibration"];perm=[]
    for j in range(n):
        scores=sorted((sum(a[i]==b[j] for a,b in cal),i) for i in range(n))
        assert scores[-1][0]>scores[-2][0];perm.append(scores[-1][1])
    assert len(set(perm))==n
    tests=ob["probe_tests"];A=np.array([r["probe"] for r in tests],dtype=float);Y=np.array([r["measured"] for r in tests])
    M=len(tests);constraints=np.vstack((np.c_[A,-np.eye(M)],np.c_[-A,-np.eye(M)]));cost=np.r_[np.zeros(n),np.ones(M)]
    adjacency=np.zeros((n,n),dtype=int)
    for j,i in enumerate(perm):
        bounds=[(0,0) if k==i else (0,1) for k in range(n)]+[(0,None)]*M
        result=linprog(cost,A_ub=constraints,b_ub=np.r_[Y[:,j],-Y[:,j]],bounds=bounds,method="highs")
        assert result.success
        v=np.rint(result.x[:n]).astype(int)
        assert np.allclose(v,result.x[:n]) and np.sum(A@v!=Y[:,j])<=ob["max_corrupt_per_channel"]
        adjacency[i]=v
    assert np.array_equal(adjacency,adjacency.T) and not np.trace(adjacency)
    edges=[f"{ob['nodes'][i]}>{ob['nodes'][j]}" for i in range(n) for j in range(i+1,n) if adjacency[i,j]]
    return ",".join(sorted(edges))+"|"+",".join(map(str,perm))


@register("Perspective Survey")
def solve_perspective(record):
    import sympy as sp
    ob=json_obs(record);points=[(x,y,sp.Rational(u),sp.Rational(v)) for x,y,u,v in ob["control"]]
    model=None
    for chosen in itertools.combinations(points,4):
        A=[];rhs=[]
        for x,y,u,v in chosen:
            A.append([x,y,1,0,0,0,-u*x,-u*y]);rhs.append(101*u)
            A.append([0,0,0,x,y,1,-v*x,-v*y]);rhs.append(101*v)
        try:co=list(sp.Matrix(A).inv()*sp.Matrix(rhs))
        except (ValueError,ZeroDivisionError):continue
        except sp.matrices.exceptions.NonInvertibleMatrixError:continue
        a,b,c,d,e,f,g,h=co;bad=0
        for x,y,u,v in points:
            den=g*x+h*y+101
            if den==0 or (a*x+b*y+c)!=u*den or (d*x+e*y+f)!=v*den:bad+=1
        if bad<=5:model=co;break
    assert model is not None
    a,b,c,d,e,f,g,h=model;u,v=map(sp.Rational,ob["photograph"]);sol=[]
    for x in range(1,12):
        for y in range(1,12):
            den=g*x+h*y+101
            if den and a*x+b*y+c==u*den and d*x+e*y+f==v*den:sol.append(f"{x},{y}")
    assert len(sol)==1
    return sol[0]


@register("Reversible Loom")
def solve_reversible_loom(record):
    ob = json_obs(record)
    width = ob["width"]
    mask = (1 << width) - 1
    def rol(x, n):
        n %= width
        return ((x << n) | (x >> (width-n))) & mask
    def ror(x, n):
        return rol(x, -n)
    def step_field(x, rule):
        left, right = rol(x,1), ror(x,1)
        result = 0
        for index in range(8):
            if (rule >> index) & 1:
                result |= ((left if index&4 else ~left)
                           & (x if index&2 else ~x)
                           & (right if index&1 else ~right))
        return result & mask
    def advance(pair, steps, rule):
        a,b = pair
        for _ in range(steps):
            a,b = b,a ^ step_field(b,rule)
        return a,b
    solutions=[]
    first=ob["calibration"][0]
    for rule in range(256):
        a,b=advance(first["initial"], first["steps"],rule)
        for rotation in range(width):
            if [rol(a,rotation),rol(b,rotation)] != first["exported"]:
                continue
            if all([rol(v,rotation) for v in
                    advance(c["initial"],c["steps"],rule)]==c["exported"]
                   for c in ob["calibration"]):
                solutions.append((rule,rotation))
    assert len(solutions)==1, ("loom model count",len(solutions))
    rule,rotation=solutions[0]
    a,b=(ror(v,rotation) for v in ob["exported_terminal"])
    for _ in range(ob["main_steps"]):
        a,b=b ^ step_field(a,rule),a
    check=advance((a,b),ob["main_steps"],rule)
    assert [rol(v,rotation) for v in check]==ob["exported_terminal"]
    return f"{rule},{rotation},{a},{b}"


@register("Frozen Recurrence")
def solve_frozen_recurrence(record):
    import random
    ob = json_obs(record)
    p, order, traces = ob["modulus"], ob["order"], ob["traces"]
    rows = [t[:order][::-1] for t in traces]
    rhs = [t[order] for t in traces]
    rng = random.Random(0)
    def evolve(seed, count, coefficients):
        data = list(seed)
        for _ in range(count):
            data.append(sum(c*v for c,v in
                            zip(coefficients, data[-order:][::-1])) % p)
        return data
    for _ in range(10000):
        chosen = rng.sample(range(len(rows)), order)
        try:
            coefficients = modular_solve([rows[i] for i in chosen],
                                         [rhs[i] for i in chosen], p)
        except ValueError:
            continue
        if all(sum(a != b for a,b in zip(
                evolve(t[:order],len(t)-order,coefficients)[order:],
                t[order:])) == 1 for t in traces):
            break
    else:
        raise ValueError("No recurrence fits one corrupted observation per trace")
    forecast = evolve(ob["terminal_seed"], ob["forecast_count"],
                      coefficients)[order:]
    return ",".join(map(str,coefficients)) + "|" + ",".join(map(str,forecast))


@register("Packed Oracle")
def solve_packed_oracle(record):
    fixtures = json_obs(record, "assembler-fixtures.json")
    traces = json_obs(record, "compound-traces.json")
    terminal = json_obs(record, "terminal.json")
    fixed = fixtures["fixtures"]
    packings = []
    for order in itertools.permutations(range(3)):
        masks = []
        for j in range(3):
            votes = collections.Counter(bytes.fromhex(f["packed"])[j]
                                        ^ f["logical"][order[j]] for f in fixed)
            masks.append(votes.most_common(1)[0][0])
        bad = sum(bytes(f["logical"][order[j]] ^ masks[j] for j in range(3))
                  != bytes.fromhex(f["packed"]) for f in fixed)
        if bad == fixtures["faults"]:
            packings.append((order, masks))
    assert len(packings) == 1, ("packing count", len(packings))
    order, masks = packings[0]
    def unpack(blob):
        assert len(blob) % 3 == 0
        result = []
        for pos in range(0, len(blob), 3):
            fields = [0,0,0]
            for j in range(3):
                fields[order[j]] = blob[pos+j] ^ masks[j]
            result.append(tuple(fields))
        return result
    tests = [(list(bytes.fromhex(t["before"])),
              unpack(bytes.fromhex(t["packed_stream"])),
              list(bytes.fromhex(t["exported_after"]))) for t in traces["traces"]]
    n = traces["registers"]
    codes = sorted({op for _,program,_ in tests for op,a,b in program})
    names = ("XOR","ADD","ROL","SWAP","MIX","MUL","XORMIX")
    assert len(codes) == len(names)
    def rotate(v, b):
        b %= 8
        return ((v << b) | (v >> (8-b))) & 255
    def execute(initial, program, semantics, reverse=False):
        regs = initial.copy()
        for code,a,b in (reversed(program) if reverse else program):
            name = semantics[code]
            if not 0 <= a < n:
                return None
            if name in ("SWAP","MIX","XORMIX") and not 0 <= b < n:
                return None
            if name == "XOR": regs[a] ^= b
            elif name == "ADD": regs[a] = (regs[a] + (-b if reverse else b)) & 255
            elif name == "ROL": regs[a] = rotate(regs[a], -b if reverse else b)
            elif name == "SWAP": regs[a],regs[b] = regs[b],regs[a]
            elif name == "MIX":
                if reverse: assert a != b
                regs[a] = (regs[a] + (-regs[b] if reverse else regs[b])) & 255
            elif name == "MUL":
                regs[a] = (regs[a] * (pow(b|1,-1,256) if reverse else (b|1))) & 255
            elif name == "XORMIX":
                if reverse: assert a != b
                regs[a] ^= regs[b]
        return regs
    solutions = []
    for permutation in itertools.permutations(names):
        semantics = dict(zip(codes,permutation))
        possible = [set(range(n)) for _ in range(n)]
        for before, program, exported in tests:
            result = execute(before,program,semantics)
            if result is None or sorted(result) != sorted(exported):
                break
            for j in range(n):
                possible[j].intersection_update(i for i in range(n)
                                                if result[i] == exported[j])
            if any(not options for options in possible):
                break
        else:
            # All observations must establish one complete export permutation.
            def assign(todo, used, bus):
                if not todo:
                    solutions.append((semantics.copy(),bus.copy()))
                    return
                j = min(todo,key=lambda j:len(possible[j]-used))
                for i in sorted(possible[j]-used):
                    bus[j]=i
                    assign(todo-{j},used|{i},bus)
            assign(set(range(n)),set(),[None]*n)
    assert len(solutions)==1, ("VM model count", len(solutions))
    semantics,bus=solutions[0]
    encoded = next(o["base64"] for o in obs_list(record) if o["name"] == "program.bin")
    program=unpack(base64.b64decode(encoded))
    final=[0]*n
    for j,v in enumerate(bytes.fromhex(terminal["exported"])):
        final[bus[j]]=v
    initial=execute(final,program,semantics,reverse=True)
    assert execute(initial,program,semantics)==final
    print("VM packing",order,"masks",masks,"bus",bus,"opcodes",semantics)
    return (bytes(initial).hex()+"|"+",".join(map(str,order))+"|"
            +",".join(map(str,masks))+"|"+",".join(map(str,bus))+"|"
            +",".join(f"{code}:{semantics[code]}" for code in codes))

import hmac


def _math_solve_mod(A, b, p, unique=True):
    M = [[int(v) % p for v in row] + [int(vv) % p] for row, vv in zip(A, b)]
    n = len(A[0])
    piv = []
    r = 0
    for c in range(n):
        k = next((k for k in range(r, len(M)) if M[k][c]), None)
        if k is None:
            continue
        M[r], M[k] = (M[k], M[r])
        inv = pow(M[r][c], -1, p)
        M[r] = [v * inv % p for v in M[r]]
        for k in range(len(M)):
            if k != r and M[k][c]:
                factor = M[k][c]
                M[k] = [(u - factor * v) % p for u, v in zip(M[k], M[r])]
        piv.append(c)
        r += 1
        if r == len(M):
            break
    if any((not any(row[:n]) and row[n] for row in M)):
        return None
    if unique and len(piv) < n:
        return None
    x = [0] * n
    for k, c in enumerate(piv):
        x[c] = M[k][-1]
    return x


def _math_trim(a):
    a = list(a)
    while len(a) > 1 and a[-1] == 0:
        a.pop()
    return a


def _math_poly_mul(a, b, p):
    c = [0] * (len(a) + len(b) - 1)
    for i, x in enumerate(a):
        for j, y in enumerate(b):
            c[i + j] = (c[i + j] + x * y) % p
    return _math_trim(c)


def _math_poly_eval(a, x, p):
    y = 0
    for c in reversed(a):
        y = (y * x + c) % p
    return y


def _math_poly_div(a, b, p):
    a = _math_trim([x % p for x in a])
    b = _math_trim([x % p for x in b])
    if b == [0]:
        raise ZeroDivisionError()
    q = [0] * max(1, len(a) - len(b) + 1)
    while a != [0] and len(a) >= len(b):
        k = len(a) - len(b)
        t = a[-1] * pow(b[-1], -1, p) % p
        q[k] = t
        for i, c in enumerate(b):
            a[k + i] = (a[k + i] - t * c) % p
        a = _math_trim(a)
    return (_math_trim(q), a)


def _math_recover_polynomial(samples, degree, errors, p):
    rows = []
    rhs = []
    for x, y in samples:
        powers = [pow(x, i, p) for i in range(degree + errors + 1)]
        rows.append(powers + [-y * pow(x, i, p) % p for i in range(errors)])
        rhs.append(y * pow(x, errors, p) % p)
    sol = _math_solve_mod(rows, rhs, p)
    if sol is None:
        raise ValueError('Polynomial recovery failed')
    F, remainder = _math_poly_div(sol[:degree + errors + 1], sol[degree + errors + 1:] + [1], p)
    assert remainder == [0] and len(F) <= degree + 1
    assert sum((_math_poly_eval(F, x, p) != y for x, y in samples)) == errors
    return F


def _math_sqrt_mod(a, p):
    a %= p
    if a == 0:
        return 0
    if pow(a, (p - 1) // 2, p) != 1:
        return None
    if p % 4 == 3:
        return pow(a, (p + 1) // 4, p)
    q = p - 1
    s = 0
    while q % 2 == 0:
        q //= 2
        s += 1
    z = 2
    while pow(z, (p - 1) // 2, p) != p - 1:
        z += 1
    c = pow(z, q, p)
    x = pow(a, (q + 1) // 2, p)
    t = pow(a, q, p)
    m = s
    while t != 1:
        i = 1
        tt = t * t % p
        while tt != 1:
            tt = tt * tt % p
            i += 1
        b = pow(c, 1 << m - i - 1, p)
        x = x * b % p
        t = t * b * b % p
        c = b * b % p
        m = i
    return x


def _math_inner_observation(rec, name=None):
    return json_obs(rec, name)


def _math_hamming74(n):
    d3, d5, d6, d7 = [n >> k & 1 for k in (3, 2, 1, 0)]
    return [d3 ^ d5 ^ d7, d3 ^ d6 ^ d7, d3, d5 ^ d6 ^ d7, d5, d6, d7]


def _math_sheared_codebook(rec):
    cap = _math_inner_observation(rec, 'capture.json')
    cal = _math_inner_observation(rec, 'codebook-calibration.json')
    training = [(_math_hamming74(n), obs) for n, obs in cal['training']]
    costs = {}
    for j in range(7):
        for k in range(7):
            diffs = sum((code[k] != obs[j] for code, obs in training))
            costs[j, k] = min((diffs, 0), (len(training) - diffs, 1))
    ranked = sorted(((sum((costs[j, k][0] for j, k in enumerate(perm))), perm) for perm in itertools.permutations(range(7))))
    candidates = []
    for _, perm in ranked:
        polarity = [costs[j, k][1] for j, k in enumerate(perm)]
        if all((sum((code[k] ^ polarity[j] != obs[j] for j, k in enumerate(perm))) <= 1 for code, obs in training)):
            candidates.append((perm, polarity))
        if len(candidates) > 1:
            break
    assert len(candidates) == 1
    perm, polarity = candidates[0]
    n = cap['word_count']
    bits = cap['bits']
    assert len(bits) == 7 * n
    planes = {tag: bits[i * n:(i + 1) * n] for i, tag in enumerate(cap['planes'])}
    order = {r['actual_plane']: r['tag'] for r in cal['plane_tags']}
    nibbles = []
    for w in range(n):
        code = [0] * 7
        for j, k in enumerate(perm):
            code[k] = int(planes[order[j]][w]) ^ polarity[j]
        syndrome = 0
        for k, v in enumerate(code, 1):
            if v:
                syndrome ^= k
        if syndrome:
            code[syndrome - 1] ^= 1
        val = sum((code[k] << 3 - i for i, k in enumerate((2, 4, 5, 6))))
        assert code == _math_hamming74(val)
        nibbles.append(val)
    assert len(nibbles) % 2 == 0
    raw = bytes((a << 4 | b for a, b in zip(nibbles[::2], nibbles[1::2])))
    assert zlib.crc32(raw[:-4]) & 4294967295 == int.from_bytes(raw[-4:], 'big')
    return raw[:-4].decode('ascii') + '|' + ','.join(map(str, perm)) + '|' + ''.join(map(str, polarity))


def _math_solve_binary(rows, rhs, n):
    """Packed Gaussian elimination over GF(2), returning a bit-packed solution."""
    mask = (1 << n) - 1
    basis = [0] * n
    for row, b in zip(rows, rhs):
        v = row & mask | (b & 1) << n
        while v & mask:
            j = (v & mask).bit_length() - 1
            if basis[j]:
                v ^= basis[j]
            else:
                basis[j] = v
                break
        else:
            if v >> n:
                return None
    if not all(basis):
        return None
    x = 0
    for j, row in enumerate(basis):
        bit = (row >> n ^ (row & x).bit_count() & 1) & 1
        x |= bit << j
    return x


def _math_binary_lattice(rec):
    import random
    o = _math_inner_observation(rec)
    n = o['width']
    traces = o['traces']
    rng = random.Random(0)
    rows = [x | 1 << n for x, y in traces]
    coeffs = []
    for bit in range(n):
        rhs = [y >> bit & 1 for x, y in traces]
        for attempt in range(10000):
            ids = rng.sample(range(len(rows)), n + 1)
            c = _math_solve_binary([rows[i] for i in ids], [rhs[i] for i in ids], n + 1)
            if c is None:
                continue
            bad = sum(((row & c).bit_count() & 1 != b for row, b in zip(rows, rhs)))
            if bad <= o['max_faults_per_output_bit']:
                coeffs.append(c)
                break
        else:
            raise ValueError('No binary consensus for output bit ' + str(bit))
    masks = [c & (1 << n) - 1 for c in coeffs]
    raw = []
    for y in o['capture']:
        rhs = [y >> bit & 1 ^ c >> n for bit, c in enumerate(coeffs)]
        x = _math_solve_binary(masks, rhs, n)
        assert x is not None
        raw.append(x)
    return ','.join((format(x, '0' + str((n + 3) // 4) + 'x') for x in raw))


def _math_broken_telegraph(rec):
    o = _math_inner_observation(rec)
    text = o['transmitted_bits']
    n = len(text)
    lanes = o['lanes']
    positions = [i for lane in range(lanes) for i in range(lane, n, lanes)]
    base = 0
    for t, i in enumerate(positions):
        if text[t] == '1':
            base |= 1 << n - 1 - i
    masks = []
    for start, end in o['burst_windows']:
        opts = []
        for length in o['burst_lengths']:
            for first in range(start, end - length + 1):
                mask = sum((1 << n - 1 - positions[t] for t in range(first, first + length)))
                opts.append((first, length, mask))
        masks.append(opts)
    missing = sorted((c for c, v in o['partial_lengths'].items() if v is None))
    solutions = []
    for lengths in sorted(set(itertools.permutations(o['erased_length_multiset']))):
        code_lengths = o['partial_lengths'].copy()
        code_lengths.update(zip(missing, lengths))
        maximum = max(code_lengths.values())
        table = [None] * (1 << maximum)
        code = 0
        prev = 0
        for c, length in sorted(code_lengths.items(), key=lambda kv: (kv[1], kv[0])):
            code <<= length - prev
            if code >= 1 << length:
                break
            for suffix in range(1 << maximum - length):
                table[code << maximum - length | suffix] = (ord(c), length)
            code += 1
            prev = length
        else:
            bitmask = (1 << maximum) - 1
            for first1, length1, mask1 in masks[0]:
                b1 = base ^ mask1
                for first2, length2, mask2 in masks[1]:
                    bits = b1 ^ mask2
                    remaining = n
                    chars = bytearray()
                    while remaining and len(chars) <= o['plaintext_length']:
                        index = (bits >> remaining - maximum if remaining >= maximum else bits << maximum - remaining) & bitmask
                        entry = table[index]
                        if entry is None:
                            break
                        char, used = entry
                        if used > remaining:
                            break
                        remaining -= used
                        chars.append(char)
                    if remaining or len(chars) != o['plaintext_length']:
                        continue
                    if zlib.crc32(chars) & 4294967295 != o['crc32']:
                        continue
                    ans = chars.decode('ascii') + f'|{first1}:{length1},{first2}:{length2}|'
                    ans += ','.join((f'{c}:{code_lengths[c]}' for c in missing))
                    solutions.append(ans)
    assert len(solutions) == 1
    return solutions[0]


def _math_orphan_recurrence(rec):
    o = _math_inner_observation(rec)
    p = o['p']
    order = 9
    models = {}
    for stream in o['probes']:
        c = _math_solve_mod([stream[i:i + order] for i in range(len(stream) - order)], stream[order:], p)
        if c is not None and c[0]:
            count = sum((all((sum((a * b for a, b in zip(c, s[i:i + order]))) % p == s[i + order] for i in range(len(s) - order))) for s in o['probes']))
            if count == 11:
                models[tuple(c)] = count
    assert len(models) == 1
    c = next(iter(models))
    data = o['terminal'][:]
    for _ in range(120 - len(data)):
        previous = (data[order - 1] - sum((c[j] * data[j - 1] for j in range(1, order)))) * pow(c[0], -1, p) % p
        data.insert(0, previous)
    assert all((sum((a * b for a, b in zip(c, data[i:i + order]))) % p == data[i + order] for i in range(120 - order)))
    return ','.join(map(str, data[:order]))


def _math_parity_coupled_permutation(rec):
    import random
    o = _math_inner_observation(rec)
    probes = o['probes']
    n = 32
    rng = random.Random(0)
    rows = [x | 1 << n for x, y in probes]
    coeffs = []
    for bit in range(n):
        rhs = [y >> bit & 1 for x, y in probes]
        for _ in range(10000):
            ids = rng.sample(range(len(rows)), n + 1)
            c = _math_solve_binary([rows[i] for i in ids], [rhs[i] for i in ids], n + 1)
            if c is not None and sum(((row & c).bit_count() & 1 != b for row, b in zip(rows, rhs))) <= 17:
                coeffs.append(c)
                break
        else:
            raise ValueError('Parity map consensus failed')
    masks = [c & (1 << n) - 1 for c in coeffs]
    common = sum(((sum((c >> i & 1 for c in masks)) > n // 2) << i for i in range(n)))
    selectors = [m ^ common for m in masks]
    assert len(set(selectors)) == n and all((v and v & v - 1 == 0 for v in selectors))
    bad = []
    for x, y in probes:
        pred = sum((((c & (x | 1 << n)).bit_count() & 1) << i for i, c in enumerate(coeffs)))
        if pred != y:
            bad.append((pred ^ y).bit_count())
    assert len(bad) == 17 and all((v == 1 for v in bad))
    raw = bytearray()
    for y in o['target']:
        x = _math_solve_binary(masks, [y >> i & 1 ^ c >> n for i, c in enumerate(coeffs)], n)
        assert x is not None
        raw.extend(x.to_bytes(4, 'little'))
    return raw.decode('ascii')


def _math_sparse_quadratic(rec):
    import random
    o = _math_inner_observation(rec)
    p = o['p']
    probes = o['probes']
    pairs = list(itertools.combinations(range(7), 2))
    rows = [[1] + x + [x[i] * x[j] % p for i, j in pairs] for x, y in probes]
    rhs = [y for x, y in probes]
    n = len(rows[0])
    rng = random.Random(0)
    for attempt in range(20000):
        ids = rng.sample(range(len(rows)), n)
        coeff = _math_solve_mod([rows[i] for i in ids], [rhs[i] for i in ids], p)
        if coeff is None or sum((c != 0 for c in coeff[8:])) != 8:
            continue
        bad = sum((sum((a * b for a, b in zip(row, coeff))) % p != y for row, y in zip(rows, rhs)))
        if bad == 18:
            return ','.join(map(str, coeff))
    raise ValueError('Sparse quadratic consensus not found')


def _math_polynomial_pair_from_sum_product(S, T, p, degree):
    delta = [0] * (2 * degree + 1)
    for i, v in enumerate(_math_poly_mul(S, S, p)):
        delta[i] = v
    for i, v in enumerate(T):
        delta[i] = (delta[i] - 4 * v) % p
    assert delta[-1] != 0
    rev = list(reversed(delta))
    r = _math_sqrt_mod(rev[0], p)
    if r is None:
        raise ValueError('Discriminant is not a square')
    g = [r] + [0] * degree
    inv = pow(2 * r, -1, p)
    for k in range(1, degree + 1):
        g[k] = (rev[k] - sum((g[i] * g[k - i] for i in range(1, k)))) * inv % p
    D = list(reversed(g))
    assert _math_poly_mul(D, D, p) == _math_trim(delta)
    S = S + [0] * (degree + 1 - len(S))
    half = pow(2, -1, p)
    A = [(s + d) * half % p for s, d in zip(S, D)]
    B = [(s - d) * half % p for s, d in zip(S, D)]
    assert _math_poly_mul(A, B, p) == _math_trim(T)
    return (A, B)


def _math_parity_cathedral(rec):
    o = _math_inner_observation(rec)
    p = o['modulus']
    degree = o['degree_each']
    bad = o['bad_pairs']
    rows = [r for r in o['rows'] if r['unordered_pair'] is not None]
    assert len(o['rows']) - len(rows) == o['erasures']
    S = _math_recover_polynomial([(r['x'], sum(r['unordered_pair']) % p) for r in rows], degree, bad, p)
    T = _math_recover_polynomial([(r['x'], math.prod(r['unordered_pair']) % p) for r in rows], 2 * degree, bad, p)
    A, B = sorted(_math_polynomial_pair_from_sum_product(S, T, p, degree))
    damaged = sorted((r['x'] for r in rows if sorted([_math_poly_eval(A, r['x'], p), _math_poly_eval(B, r['x'], p)]) != sorted(r['unordered_pair'])))
    assert len(damaged) == bad
    return ','.join(map(str, A)) + '|' + ','.join(map(str, B)) + '|' + ','.join(map(str, damaged))


def _math_is_prime(n):
    if n < 2:
        return False
    if n % 2 == 0:
        return n == 2
    return all((n % d for d in range(3, math.isqrt(n) + 1, 2)))


def _math_affine_consensus(pairs, p, faults=None):
    models = {}
    for (x, y), (u, v) in itertools.combinations(pairs, 2):
        if (u - x) % p == 0:
            continue
        a = (v - y) * pow((u - x) % p, -1, p) % p
        if not a:
            continue
        b = (y - a * x) % p
        if (a, b) in models:
            continue
        bad = [i for i, (xx, yy) in enumerate(pairs) if (a * xx + b) % p != yy]
        models[a, b] = bad
    if faults is None:
        least = min(map(len, models.values()))
        best = [(a, b, bad) for (a, b), bad in models.items() if len(bad) == least]
    else:
        best = [(a, b, bad) for (a, b), bad in models.items() if len(bad) == faults]
    if len(best) != 1:
        raise ValueError('Affine calibration not unique')
    return best[0]


def _math_field_of_mirrors(rec):
    bench = _math_inner_observation(rec, 'bench.json')
    mirror = _math_inner_observation(rec, 'mirrors.json')
    low, high = bench['prime_interval']
    tests = bench['register_tests']
    primes = [p for p in range(low, high + 1) if _math_is_prime(p) and sum(((a * b + c) % p != r for a, b, c, r in tests)) == bench['register_faults']]
    assert len(primes) == 1
    p = primes[0]
    gain, bias, _ = _math_affine_consensus(bench['tag_calibration'], p, bench['tag_faults'])
    inv = pow(gain, -1, p)
    rows = [((r['tag'] - bias) * inv % p, r['pair']) for r in mirror['rows']]
    degree = mirror['degree']
    errors = mirror['corrupted_pairs']
    S = _math_recover_polynomial([(x, sum(pair) % p) for x, pair in rows], degree, errors, p)
    T = _math_recover_polynomial([(x, math.prod(pair) % p) for x, pair in rows], 2 * degree, errors, p)
    A, B = sorted(_math_polynomial_pair_from_sum_product(S, T, p, degree))
    bad = sorted((x for x, pair in rows if sorted([_math_poly_eval(A, x, p), _math_poly_eval(B, x, p)]) != sorted(pair)))
    assert len(bad) == errors
    return f'{p},{gain},{bias}|' + ','.join(map(str, A)) + '|' + ','.join(map(str, B)) + '|' + ','.join(map(str, bad))


def _math_solve_unit_mod(A, b, mod):
    """Square Gaussian elimination using units; suitable for invertible matrices mod 2^k."""
    M = [[v % mod for v in row] + [bb % mod] for row, bb in zip(A, b)]
    n = len(A[0])
    assert len(M) == n
    for j in range(n):
        k = next((i for i in range(j, n) if math.gcd(M[i][j], mod) == 1), None)
        if k is None:
            return None
        M[j], M[k] = (M[k], M[j])
        inv = pow(M[j][j], -1, mod)
        M[j] = [v * inv % mod for v in M[j]]
        for i in range(n):
            if i != j and M[i][j]:
                f = M[i][j]
                M[i] = [(a - f * b) % mod for a, b in zip(M[i], M[j])]
    return [M[i][-1] for i in range(n)]


def _math_composite_ring(rec):
    import random
    o = _math_inner_observation(rec)
    mod = o['modulus']
    probes = o['probes']
    n = len(probes[0][0])
    rows = [x + [1] for x, y in probes]
    rng = random.Random(0)
    for _ in range(10000):
        ids = rng.sample(range(len(rows)), n + 1)
        coeffs = [_math_solve_unit_mod([rows[i] for i in ids], [probes[i][1][j] for i in ids], mod) for j in range(n)]
        if any((c is None for c in coeffs)):
            continue
        bad = sum((sum((sum((a * b for a, b in zip(c, row))) % mod != y for c, y in zip(coeffs, yy))) for row, (_, yy) in zip(rows, probes)))
        if bad == 4:
            break
    else:
        raise ValueError('Composite-ring map not recovered')
    raw = bytearray()
    for target in o['target']:
        x = _math_solve_unit_mod([c[:-1] for c in coeffs], [(y - c[-1]) % mod for y, c in zip(target, coeffs)], mod)
        assert x is not None
        for v in x:
            raw.extend(v.to_bytes(2, 'big'))
    return raw.rstrip(b'\x00').decode('ascii')


def _math_integer_lifts(rec):
    o = _math_inner_observation(rec)
    x = list(map(int, o['terminal']))
    for i, j, c in reversed(o['operations']):
        assert i != j
        x[i] -= c * x[j] * x[j]
    check = x[:]
    for i, j, c in o['operations']:
        check[i] += c * check[j] * check[j]
    assert check == list(map(int, o['terminal']))
    return ','.join(map(str, x))


solver_functions['Sheared Codebook'] = _math_sheared_codebook


solver_functions['Binary Lattice'] = _math_binary_lattice


solver_functions['Broken Telegraph: Lost Codebook'] = _math_broken_telegraph


solver_functions['Orphan Recurrence'] = _math_orphan_recurrence


solver_functions['Parity-Coupled Permutation'] = _math_parity_coupled_permutation


solver_functions['Sparse Quadratic Instrument'] = _math_sparse_quadratic


solver_functions['Parity Cathedral: Twin Choirs'] = _math_parity_cathedral


solver_functions['Field of Mirrors'] = _math_field_of_mirrors


solver_functions['Composite-Ring Cipher'] = _math_composite_ring


solver_functions['Integer Lifts'] = _math_integer_lifts


@register("Rational Refraction")
def solve_rational_refraction(record):
    ob = json_obs(record)
    p = ob["prime"]
    nd, dd, errors = ob["numerator_degree"], ob["denominator_degree"], ob["faults"]
    ud, vd = nd+errors, dd+errors
    matrix, rhs = [], []
    for x,y in ob["rows"]:
        powers = [pow(x,i,p) for i in range(max(ud,vd)+1)]
        matrix.append(powers[:ud+1] + [(-y*v)%p for v in powers[:vd]])
        rhs.append(y*powers[vd]%p)
    coeff = modular_solve(matrix,rhs,p)
    U,V = coeff[:ud+1], coeff[ud+1:]+[1]
    a,b = U[:],V[:]
    while any(b):
        _,remainder = _math_poly_div(a,b,p)
        a,b = b,remainder
    factor = [v*pow(a[-1],-1,p)%p for v in a]
    numerator,rem = _math_poly_div(U,factor,p)
    assert not any(rem)
    denominator,rem = _math_poly_div(V,factor,p)
    assert not any(rem)
    scale = pow(denominator[-1],-1,p)
    numerator = [v*scale%p for v in numerator]
    denominator = [v*scale%p for v in denominator]
    assert len(numerator)==nd+1 and len(denominator)==dd+1
    bad=[]
    for x,y in ob["rows"]:
        den = _math_poly_eval(denominator,x,p)
        assert den != 0
        if _math_poly_eval(numerator,x,p)*pow(den,-1,p)%p != y:
            bad.append(x)
    assert len(bad)==errors
    return ("|".join(",".join(map(str,values))
                     for values in (numerator,denominator,sorted(bad))))


@register("Postfix Scriptorium")
def solve_postfix_scriptorium(record):
    ob=json_obs(record)
    names=("ADD","SUB","MUL","XOR","ROL","MIX")
    def apply(name,a,b):
        if name=="ADD": return (a+b)&255
        if name=="SUB": return (a-b)&255
        if name=="MUL": return (a*b)&255
        if name=="XOR": return a^b
        if name=="MIX": return (3*a+5*b)&255
        b%=8
        return ((a<<b)|(a>>(8-b)))&255
    def evaluate(expression,semantics):
        stack=[]
        for token in expression:
            if isinstance(token,int):
                assert 0<=token<256
                stack.append(token)
            else:
                assert len(stack)>=2
                b,a=stack.pop(),stack.pop()
                stack.append(apply(semantics[token],a,b))
        assert len(stack)==1
        return stack[0]
    candidates=[]
    for permutation in itertools.permutations(names):
        semantics=dict(zip(ob["operators"],permutation))
        faults=0
        for item in ob["calibration"]:
            faults += evaluate(item["expression"],semantics)!=item["result"]
            if faults>ob["faults"]:break
        else:
            if faults==ob["faults"]:candidates.append(semantics)
    assert len(candidates)==1, ("postfix models",len(candidates))
    semantics=candidates[0]
    payload=bytes(evaluate(expression,semantics) for expression in ob["program"])
    assert zlib.crc32(payload)==ob["crc32"]
    return payload.decode("ascii")+"|"+",".join(
        f"{tag}:{semantics[tag]}" for tag in sorted(semantics))


@register("Textile Codec")
def solve_textile_codec(record):
    card=json_obs(record,"archive-card.json")
    cal=json_obs(record,"codec-calibration.json")
    alphabet=[None]*len(cal["possible_characters"])
    for witness in cal["witnesses"]:
        value,count=collections.Counter(witness["observations"]).most_common(1)[0]
        assert count>=3
        alphabet[witness["index"]]=value
    assert sorted(alphabet)==sorted(cal["possible_characters"])
    groups=collections.defaultdict(set)
    valid_files=0
    for item in obs_list(record):
        if "base64" not in item:continue
        raw=base64.b64decode(item["base64"])
        if len(raw)<7 or (len(raw)-7)%2:continue
        checksum,size,parent=struct.unpack(">IHB",raw[:7])
        if size!=69:continue
        indices=[]
        for count,index in zip(raw[7::2],raw[8::2]):
            if not count or index>=len(alphabet) or len(indices)+count>size:break
            indices.extend([index]*count)
        else:
            if len(indices)!=size:continue
            mtf=alphabet.copy();last=bytearray()
            for index in indices:
                value=mtf.pop(index);last.append(value);mtf.insert(0,value)
            # Each sorted reconstructed row corresponds to one possible primary index.
            rows=[b""]*size
            for _ in range(size):
                rows=sorted(bytes([last[i]])+rows[i] for i in range(size))
            for plain in set(rows):
                if zlib.crc32(plain)!=checksum:continue
                if len(plain)!=69 or not plain[:2].isdigit() or plain[2:3]!=b"|":continue
                chunk=int(plain[:2])
                if not 0<=chunk<card["parts"]:continue
                groups[chunk].add((checksum,parent,plain[3:]))
                valid_files+=1
    assert set(groups)==set(range(card["parts"]))
    solutions=[]
    def search(index,previous,message):
        if index==card["parts"]:
            if (previous==card["terminal_crc32"] and
                    hashlib.sha256(message).hexdigest()==card["archive_sha256"]):
                solutions.append(message)
            return
        for checksum,parent,chunk in sorted(groups[index]):
            if parent==(previous&255):
                search(index+1,checksum,message+chunk)
    search(0,0,b"")
    assert len(solutions)==1,("textile final candidates",len(solutions))
    print("Textile",valid_files,"valid replica/primary matches;",
          sum(map(len,groups.values())),"distinct blocks")
    return solutions[0].decode("ascii")


@register("Clockwork Oracle: Scrambled Register Bus")
def solve_clockwork_oracle(record):
    cal = json_obs(record, "calibration.json")
    main_program = json_obs(record, "program.json")
    tests = [(list(bytes.fromhex(t["before"])),t["instructions"],
              list(bytes.fromhex(t["exported_after"])))
             for t in cal["compound_traces"]]
    n = cal["registers"]
    codes = sorted({op for _,program,_ in tests for op,a,b in program})
    names = ("XOR","ADD","ROL","SWAP","MIX","MUL","XORMIX")
    assert len(codes) == len(names)
    def rotate(v, b):
        b %= 8
        return ((v << b) | (v >> (8-b))) & 255
    def execute(initial, program, semantics, reverse=False):
        regs = initial.copy()
        for code,a,b in (reversed(program) if reverse else program):
            name = semantics[code]
            if not 0 <= a < n:
                return None
            if name in ("SWAP","MIX","XORMIX") and not 0 <= b < n:
                return None
            if name == "XOR": regs[a] ^= b
            elif name == "ADD": regs[a] = (regs[a] + (-b if reverse else b)) & 255
            elif name == "ROL": regs[a] = rotate(regs[a], -b if reverse else b)
            elif name == "SWAP": regs[a],regs[b] = regs[b],regs[a]
            elif name == "MIX":
                if reverse: assert a != b
                regs[a] = (regs[a] + (-regs[b] if reverse else regs[b])) & 255
            elif name == "MUL":
                regs[a] = (regs[a] * (pow(b|1,-1,256) if reverse else (b|1))) & 255
            elif name == "XORMIX":
                if reverse: assert a != b
                regs[a] ^= regs[b]
        return regs
    solutions = []
    for permutation in itertools.permutations(names):
        semantics = dict(zip(codes,permutation))
        possible = [set(range(n)) for _ in range(n)]
        for before, program, exported in tests:
            result = execute(before,program,semantics)
            if result is None or sorted(result) != sorted(exported):
                break
            for j in range(n):
                possible[j].intersection_update(i for i in range(n)
                                                if result[i] == exported[j])
            if any(not options for options in possible):
                break
        else:
            # All observations must establish one complete export permutation.
            def assign(todo, used, bus):
                if not todo:
                    solutions.append((semantics.copy(),bus.copy()))
                    return
                j = min(todo,key=lambda j:len(possible[j]-used))
                for i in sorted(possible[j]-used):
                    bus[j]=i
                    assign(todo-{j},used|{i},bus)
            assign(set(range(n)),set(),[None]*n)
    assert len(solutions)==1, ("VM model count", len(solutions))
    semantics,bus=solutions[0]
    program=main_program["instructions"]
    final=[0]*n
    for j,v in enumerate(bytes.fromhex(main_program["exported_terminal"])):
        final[bus[j]]=v
    initial=execute(final,program,semantics,reverse=True)
    assert execute(initial,program,semantics)==final
    print("Clockwork bus",bus,"opcodes",semantics)
    return (bytes(initial).hex()+"|"+",".join(map(str,bus))+"|"
            +",".join(f"{code}:{semantics[code]}" for code in codes))


def solve_nonlinear_parity(record):
    """Recover quadratic Boolean ANFs by robust GF(2) fitting, then invert."""
    import random
    import zlib
    obs = json_obs(record)
    examples = obs["examples"]
    assert obs["width"] == 8 and obs["algebraic_degree_bound"] == 2
    monomials = [0] + [1 << i for i in range(8)]
    monomials += [(1 << i) | (1 << j) for i in range(8) for j in range(i + 1, 8)]
    count = len(monomials)

    def features(value):
        return sum(((value & term) == term) << i for i, term in enumerate(monomials))

    def fit(rows):
        basis = {}
        for row in rows:
            while row & ((1 << count) - 1):
                pivot = (row & -row).bit_length() - 1
                if pivot in basis:
                    row ^= basis[pivot]
                else:
                    basis[pivot] = row
                    break
            else:
                if row >> count:
                    return None
        if len(basis) != count:
            return None
        answer = 0
        for pivot in reversed(range(count)):
            row = basis[pivot]
            bit = ((row >> count) ^ ((row & answer).bit_count() & 1)) & 1
            answer |= bit << pivot
        return answer

    xrows = [features(x) for x, y in examples]
    rng = random.Random(0)
    functions = []
    error_counts = []
    for bit in range(8):
        augmented = [row | (((y >> bit) & 1) << count)
                     for row, (x, y) in zip(xrows, examples)]
        best = None
        for _ in range(1200):
            candidate = fit(rng.sample(augmented, count))
            if candidate is None:
                continue
            errors = sum(((row & candidate).bit_count() & 1) != ((y >> bit) & 1)
                         for row, (x, y) in zip(xrows, examples))
            if best is None or errors < best[0]:
                best = errors, candidate
        assert best is not None and best[0] < len(examples) // 5
        good = [row for row in augmented
                if ((row & best[1]).bit_count() & 1) == (row >> count)]
        assert fit(good) == best[1]
        error_counts.append(best[0])
        functions.append(best[1])
    permutation = [
        sum(((features(x) & f).bit_count() & 1) << bit
            for bit, f in enumerate(functions))
        for x in range(256)
    ]
    assert len(set(permutation)) == 256
    assert all((permutation[x] ^ y).bit_count() <= 1 for x, y in examples)
    inverse = {value: index for index, value in enumerate(permutation)}
    plain = bytes(inverse[y] for y in obs["ciphertext"])
    assert zlib.crc32(plain) == obs["crc32"]
    print("Nonlinear parity ANF errors per bit", error_counts, flush=True)
    return plain.decode("ascii") + "|" + bytes(permutation).hex()

solver_functions["Nonlinear Parity"] = solve_nonlinear_parity


@register("Transposed Bitplanes")
def solve_transposed_bitplanes(record):
    card = json_obs(record)
    samples = card["samples"]
    mapping = []
    for output_bit in range(8):
        candidates = []
        for source_bit in range(8):
            for polarity in range(2):
                score = sum(((a >> source_bit) & 1) ^ polarity ==
                            ((b >> output_bit) & 1) for a,b in samples)
                candidates.append((score, source_bit, polarity))
        candidates.sort(reverse=True)
        assert candidates[0][0] > candidates[1][0]
        score, source_bit, polarity = candidates[0]
        mapping.append((source_bit, polarity))
    assert len({src for src,pol in mapping}) == 8
    exported = [0] * card["size"]
    for item in obs_list(record):
        if "base64" not in item:
            continue
        bit = int(Path(item["name"]).stem)
        raw = base64.b64decode(item["base64"])
        assert len(raw) % 5 == 0 and 0 <= bit < 8
        pos = 0
        for value,count in struct.iter_unpack("<BI", raw):
            assert value in (0,1) and count > 0 and pos + count <= len(exported)
            for j in range(pos,pos+count):
                exported[j] |= value << bit
            pos += count
        assert pos == len(exported)
    restored = bytes(sum((((v >> outbit) & 1) ^ pol) << src
                         for outbit,(src,pol) in enumerate(mapping)) for v in exported)
    assert hashlib.sha256(restored).hexdigest() == card["archive_sha256"]
    print("Bitplane mapping (output -> source,polarity)",mapping)
    return restored[256:304].decode("ascii")


@register("Calibration Film")
def solve_calibration_film(record):
    card=json_obs(record)
    item=next(x for x in obs_list(record) if x["name"].endswith(".ppm"))
    image=np.asarray(Image.open(io.BytesIO(base64.b64decode(item["base64"])))).astype(int)
    assert image.shape[:2]==(card["height"],card["width"])
    prototypes=[None]*16
    for entry in card["calibration"]:
        assert len(entry["samples"])==3
        prototypes[entry["nibble"]]=sorted(entry["samples"])[1]
    assert len(set(prototypes))==16 and None not in prototypes
    nibbles=[]
    for row,shift in zip(image,card["row_left_shifts"]):
        red=np.roll(row[:,0],shift)
        distances=abs(red[:,None]-np.array(prototypes)[None,:])
        assert np.all((distances==distances.min(axis=1)[:,None]).sum(axis=1)==1)
        assert np.all(distances.min(axis=1)<=1)
        nibbles.extend(distances.argmin(axis=1).tolist())
    raw=bytes((a<<4)|b for a,b in zip(nibbles[::2],nibbles[1::2]))[:card["size"]]
    assert hashlib.sha256(raw).hexdigest()==card["archive_sha256"]
    return raw[256:304].decode("ascii")


@register("Affine Transport")
def solve_affine_transport(record):
    card=json_obs(record)
    candidates=[]
    pairs=card["calibration"]
    for gain in range(1,256,2):
        counts=collections.Counter((v-gain*u)%256 for u,v in pairs)
        for bias,score in counts.items():
            if score==len(pairs)-card["faults"]:
                candidates.append((gain,bias))
    assert len(candidates)==1
    gain,bias=candidates[0]
    inverse=pow(gain,-1,256)
    item=next(x for x in obs_list(record) if x["name"]=="capture.bin")
    cipher=base64.b64decode(item["base64"])
    assert len(cipher)==card["size"]
    previous=card["initial_feedback"];plain=bytearray()
    for value in cipher:
        plain.append(((value-bias)*inverse%256)^previous)
        previous=value
    assert hashlib.sha256(plain).hexdigest()==card["archive_sha256"]
    print("Affine byte transport gain,bias:",gain,bias)
    return plain[256:304].decode("ascii")


@functools.lru_cache(maxsize=65536)
def ol_gf256_mul(a,b):
    """Polynomial-basis multiplication modulo x^8+x^4+x^3+x+1."""
    result=0
    for _ in range(8):
        if b&1: result ^= a
        a <<= 1
        if a&256: a ^= 0x11b
        b >>= 1
    return result

@functools.lru_cache(maxsize=255)
def ol_gf256_inv(a):
    if not a: raise ValueError("Zero has no field inverse")
    result=1; value=a; exponent=254
    while exponent:
        if exponent&1:result=ol_gf256_mul(result,value)
        value=ol_gf256_mul(value,value); exponent >>= 1
    assert ol_gf256_mul(a,result)==1
    return result

def ol_gf256_solve(matrix, rhs):
    """Solve a square field system with one or several right-hand sides."""
    n=len(matrix)
    assert n and all(len(r)==n for r in matrix)
    many=isinstance(rhs[0],(tuple,list))
    values=[list(r) if many else [r] for r in rhs]
    width=n+len(values[0])
    rows=[list(a)+b for a,b in zip(matrix,values)]
    for col in range(n):
        pivot=next((r for r in range(col,n) if rows[r][col]),None)
        if pivot is None:raise ValueError("Singular GF(256) system")
        rows[col],rows[pivot]=rows[pivot],rows[col]
        inverse=ol_gf256_inv(rows[col][col])
        rows[col]=[ol_gf256_mul(x,inverse) for x in rows[col]]
        for row in range(n):
            if row==col or not rows[row][col]:continue
            scale=rows[row][col]
            rows[row]=[a ^ ol_gf256_mul(scale,b) for a,b in zip(rows[row],rows[col])]
    result=[r[n:] for r in rows]
    return result if many else [r[0] for r in result]

@register("Extension Field Bus")
def solve_extension_field_bus(record):
    import random
    ob=json_obs(record); probes=ob["probes"];dimension=len(probes[0][0])
    rng=random.Random(0)
    A=[x+[1] for x,y in probes]
    Y=[y for x,y in probes]
    fault_word=re.search(r"(\w+) probes have one false cell",record["specification"],re.I).group(1).lower()
    expected_faults={"eleven":11}[fault_word]
    coefficient=None
    for attempt in range(10000):
        indices=rng.sample(range(len(A)),dimension+1)
        try:
            candidate=ol_gf256_solve([A[i] for i in indices],[Y[i] for i in indices])
        except ValueError:continue
        bad=[]
        for k,(x,y) in enumerate(zip(A,Y)):
            for column in range(dimension):
                predicted=functools.reduce(int.__xor__,(ol_gf256_mul(a,row[column]) for a,row in zip(x,candidate)),0)
                if predicted!=y[column]:bad.append((k,column))
        if len(bad)==expected_faults and len({row for row,col in bad})==expected_faults:
            coefficient=candidate;break
    assert coefficient is not None
    matrix=[[coefficient[i][j] for i in range(dimension)] for j in range(dimension)]
    bias=coefficient[-1]
    restored=[]
    for y in ob["target"]:
        restored.extend(ol_gf256_solve(matrix,[a^b for a,b in zip(y,bias)]))
    answer=bytes(restored).rstrip(b"\0").decode("ascii")
    assert hashlib.sha256(answer.encode()).hexdigest()==ob["answer_sha256"]
    print("Extension field false probe cells (zero-based):",bad)
    print("Extension field matrix:",matrix,"bias:",bias,"attempts",attempt+1)
    return answer


# --- FC9 instrument recovery ---
def fc_solve_mod(A, b, p, unique=True):
    M = [[int(v) % p for v in row] + [int(vv) % p] for row, vv in zip(A, b)]
    n = len(A[0])
    piv = []
    r = 0
    for c in range(n):
        k = next((k for k in range(r, len(M)) if M[k][c]), None)
        if k is None:
            continue
        M[r], M[k] = (M[k], M[r])
        inv = pow(M[r][c], -1, p)
        M[r] = [v * inv % p for v in M[r]]
        for k in range(len(M)):
            if k != r and M[k][c]:
                factor = M[k][c]
                M[k] = [(u - factor * v) % p for u, v in zip(M[k], M[r])]
        piv.append(c)
        r += 1
        if r == len(M):
            break
    if any((not any(row[:n]) and row[n] for row in M)):
        return None
    if unique and len(piv) < n:
        return None
    x = [0] * n
    for k, c in enumerate(piv):
        x[c] = M[k][-1]
    return x

def fc_trim(a):
    a = list(a)
    while len(a) > 1 and a[-1] == 0:
        a.pop()
    return a

def fc_poly_mul(a, b, p):
    c = [0] * (len(a) + len(b) - 1)
    for i, x in enumerate(a):
        for j, y in enumerate(b):
            c[i + j] = (c[i + j] + x * y) % p
    return fc_trim(c)

def fc_poly_eval(a, x, p):
    y = 0
    for c in reversed(a):
        y = (y * x + c) % p
    return y

def fc_poly_div(a, b, p):
    a = fc_trim([x % p for x in a])
    b = fc_trim([x % p for x in b])
    if b == [0]:
        raise ZeroDivisionError()
    q = [0] * max(1, len(a) - len(b) + 1)
    while a != [0] and len(a) >= len(b):
        k = len(a) - len(b)
        t = a[-1] * pow(b[-1], -1, p) % p
        q[k] = t
        for i, c in enumerate(b):
            a[k + i] = (a[k + i] - t * c) % p
        a = fc_trim(a)
    return (fc_trim(q), a)

def fc_recover_polynomial(samples, degree, errors, p):
    rows = []
    rhs = []
    for x, y in samples:
        powers = [pow(x, i, p) for i in range(degree + errors + 1)]
        rows.append(powers + [-y * pow(x, i, p) % p for i in range(errors)])
        rhs.append(y * pow(x, errors, p) % p)
    sol = fc_solve_mod(rows, rhs, p)
    if sol is None:
        raise ValueError('Polynomial recovery failed')
    F, remainder = fc_poly_div(sol[:degree + errors + 1], sol[degree + errors + 1:] + [1], p)
    assert remainder == [0] and len(F) <= degree + 1
    assert sum((fc_poly_eval(F, x, p) != y for x, y in samples)) == errors
    return F

def fc_sqrt_mod(a, p):
    a %= p
    if a == 0:
        return 0
    if pow(a, (p - 1) // 2, p) != 1:
        return None
    if p % 4 == 3:
        return pow(a, (p + 1) // 4, p)
    q = p - 1
    s = 0
    while q % 2 == 0:
        q //= 2
        s += 1
    z = 2
    while pow(z, (p - 1) // 2, p) != p - 1:
        z += 1
    c = pow(z, q, p)
    x = pow(a, (q + 1) // 2, p)
    t = pow(a, q, p)
    m = s
    while t != 1:
        i = 1
        tt = t * t % p
        while tt != 1:
            tt = tt * tt % p
            i += 1
        b = pow(c, 1 << m - i - 1, p)
        x = x * b % p
        t = t * b * b % p
        c = b * b % p
        m = i
    return x

def fc_polynomial_pair_from_sum_product(S, T, p, degree):
    delta = [0] * (2 * degree + 1)
    for i, v in enumerate(fc_poly_mul(S, S, p)):
        delta[i] = v
    for i, v in enumerate(T):
        delta[i] = (delta[i] - 4 * v) % p
    assert delta[-1] != 0
    rev = list(reversed(delta))
    r = fc_sqrt_mod(rev[0], p)
    if r is None:
        raise ValueError('Discriminant is not a square')
    g = [r] + [0] * degree
    inv = pow(2 * r, -1, p)
    for k in range(1, degree + 1):
        g[k] = (rev[k] - sum((g[i] * g[k - i] for i in range(1, k)))) * inv % p
    D = list(reversed(g))
    assert fc_poly_mul(D, D, p) == fc_trim(delta)
    S = S + [0] * (degree + 1 - len(S))
    half = pow(2, -1, p)
    A = [(s + d) * half % p for s, d in zip(S, D)]
    B = [(s - d) * half % p for s, d in zip(S, D)]
    assert fc_poly_mul(A, B, p) == fc_trim(T)
    return (A, B)

def fc_is_prime(n):
    if n < 2:
        return False
    if n % 2 == 0:
        return n == 2
    return all((n % d for d in range(3, math.isqrt(n) + 1, 2)))

def fc_affine_consensus(pairs, p, faults=None):
    models = {}
    for (x, y), (u, v) in itertools.combinations(pairs, 2):
        if (u - x) % p == 0:
            continue
        a = (v - y) * pow((u - x) % p, -1, p) % p
        if not a:
            continue
        b = (y - a * x) % p
        if (a, b) in models:
            continue
        bad = [i for i, (xx, yy) in enumerate(pairs) if (a * xx + b) % p != yy]
        models[a, b] = bad
    if faults is None:
        least = min(map(len, models.values()))
        best = [(a, b, bad) for (a, b), bad in models.items() if len(bad) == least]
    else:
        best = [(a, b, bad) for (a, b), bad in models.items() if len(bad) == faults]
    if len(best) != 1:
        raise ValueError('Affine calibration not unique')
    return best[0]

def fc_recover_unknown_errors(samples, degree, p):
    for errors in range((len(samples) - degree - 1) // 2 + 1):
        try:
            F = fc_recover_polynomial(samples, degree, errors, p)
        except (ValueError, AssertionError):
            continue
        return (F, errors)
    raise ValueError('No polynomial fits within the unique-decoding bound')

def fc_recover_fc9(instrument):
    """Infer field/calibrations, correct paired polynomials, and validate packed dispatch."""
    tests = instrument['bench']
    differences = [a * b + c - r for a, b, c, r in tests]
    lower = max((max(row) for row in tests))
    candidates = {math.gcd(abs(a), abs(b)) for a, b in itertools.combinations(differences, 2)}
    scored = [(sum((v % p == 0 for v in differences)), p) for p in candidates if p > lower and fc_is_prime(p)]
    if not scored:
        raise ValueError('No plausible bench modulus')
    scored.sort(reverse=True)
    score, p = scored[0]
    if score <= len(tests) // 2 or (len(scored) > 1 and scored[1][0] == score):
        raise ValueError('Bench modulus lacks unique majority support')
    report = {'modulus': p, 'bench_agreements': score, 'bad_bench_indices': [i for i, v in enumerate(differences) if v % p], 'streams': []}
    possibilities = []
    degree = instrument['degree']
    for stream in instrument['streams']:
        cal = stream['calibration']
        gx, bx, bad_x = fc_affine_consensus([(x, tag) for x, tag, y, export in cal], p)
        gy, by, bad_y = fc_affine_consensus([(y, export) for x, tag, y, export in cal], p)
        if max(len(bad_x), len(bad_y)) >= len(cal) // 2:
            raise ValueError('Weak FC9 calibration')
        ix, iy = (pow(gx, -1, p), pow(gy, -1, p))
        rows = [((tag - bx) * ix % p, (summ - by) * iy % p, (prod - by) * iy % p) for tag, summ, prod in stream['samples']]
        S, errors_s = fc_recover_unknown_errors([(x, s) for x, s, t in rows], degree, p)
        T, errors_t = fc_recover_unknown_errors([(x, t) for x, s, t in rows], 2 * degree, p)
        A, B = fc_polynomial_pair_from_sum_product(S, T, p, degree)
        possibilities.append((A, B))
        report['streams'].append({'tag_gain': gx, 'tag_bias': bx, 'bad_tag_calibration_indices': bad_x, 'export_gain': gy, 'export_bias': by, 'bad_export_calibration_indices': bad_y, 'sum_coefficients': S, 'product_coefficients': T, 'sum_error_count': errors_s, 'product_error_count': errors_t, 'bad_sum_indices': [i for i, (x, s, t) in enumerate(rows) if fc_poly_eval(S, x, p) != s], 'bad_product_indices': [i for i, (x, s, t) in enumerate(rows) if fc_poly_eval(T, x, p) != t], 'polynomial_pair': [A, B]})
    matches = []
    for swaps in itertools.product((0, 1), repeat=len(possibilities)):
        arrays = []
        for pair, swap in zip(possibilities, swaps):
            arrays.extend(pair[::-1] if swap else pair)
        coefficients = sum(arrays, [])
        if any((not 0 <= c < 65536 for c in coefficients)):
            continue
        packet = b''.join((c.to_bytes(2, 'big') for c in coefficients))
        length = int.from_bytes(packet[:2], 'big')
        if length + 6 > len(packet):
            continue
        payload = packet[2:2 + length]
        stored = int.from_bytes(packet[2 + length:6 + length], 'big')
        if zlib.crc32(payload) & 4294967295 != stored:
            continue
        try:
            dispatch = payload.decode('ascii')
        except UnicodeDecodeError:
            continue
        matches.append((dispatch, packet, swaps, stored, arrays))
    if len(matches) != 1:
        raise ValueError('Dispatch packet did not validate uniquely')
    dispatch, packet, swaps, crc, arrays = matches[0]
    report.update({'dispatch': dispatch, 'packet_hex': packet.hex(), 'crc32': f'{crc:08x}', 'payload_bytes': len(dispatch), 'polynomial_swaps': list(swaps), 'ordered_coefficients': arrays, 'padding_hex': packet[6 + len(dispatch):].hex()})
    return (dispatch, report)

# --- Obsidian Lattice transport ---
def require(condition, message):
    if not condition:
        raise ValueError(message)

def strict_inflate(data):
    decoder = zlib.decompressobj()
    result = decoder.decompress(data) + decoder.flush()
    require(decoder.eof and not decoder.unused_data and not decoder.unconsumed_tail,
            "Invalid or non-exhausted zlib stream")
    return result

def write_json(path, value):
    Path(path).write_text(json.dumps(value, indent=2) + "\n", encoding="utf-8")

def decode_archive(enc, sequence, domain, previous):
    seed = domain.encode("ascii") + sequence.to_bytes(4,"big") + previous.encode("utf-8")
    stream = hashlib.shake_256(seed).digest(len(enc))
    return strict_inflate(bytes(a ^ b for a,b in zip(enc,stream)))

def adapt_case(case, number):
    require("record" in case and "specification" in case and
            isinstance(case.get("observations"),list), "Malformed case")
    return {"record":str(number), "name":case["record"],
            "specification":case["specification"],
            "observations":json.dumps(case["observations"])}

def save_observations(folder, case):
    folder.mkdir(parents=True, exist_ok=True)
    write_json(folder/"specification.json",
               {k:v for k,v in case.items() if k!="observations"})
    metadata = []
    for item in case["observations"]:
        name = item["name"]
        rel = Path(name)
        require(not rel.is_absolute() and ".." not in rel.parts and
                "\\" not in name and ":" not in name, "Unsafe embedded filename")
        target = folder/rel
        target.parent.mkdir(parents=True, exist_ok=True)
        if "json" in item:
            data = json.dumps(item["json"], indent=2).encode("utf-8") + b"\n"
        elif "base64" in item:
            data = base64.b64decode(item["base64"], validate=True)
        else:
            raise ValueError(f"Unknown observation encoding: {name}")
        target.write_bytes(data)
        metadata.append({"name":name, "bytes":len(data),
                         "sha256":hashlib.sha256(data).hexdigest()})
    return metadata

def solve_all(input_path, out_dir):
    if not __debug__:
        raise RuntimeError("Run without -O: assertions validate puzzle constraints")
    raw = Path(input_path).read_bytes()
    header = json.loads(raw)
    archive = header["archive"]
    archives = {i: bytes.fromhex(enc) for i,enc in enumerate(archive["entries"],1)}
    require(header.get("instrument") == "FC9", "Unexpected instrument")
    require(archive["control"]["domain"] == "OL", "Unexpected archive domain")
    require(len(archives) == archive["control"]["count"], "Archive count mismatch")
    control = archive["control"]
    previous, route = fc_recover_fc9(header)
    out = Path(out_dir)
    out.mkdir(parents=True, exist_ok=True)
    write_json(out/"fc9_audit.json", route)
    write_json(out/"archive_descriptor.json", control)
    write_json(out/"input_integrity.json",
               {"filename":Path(input_path).name, "bytes":len(raw),
                "sha256":hashlib.sha256(raw).hexdigest()})
    (out/"dispatch.txt").write_text(previous, encoding="utf-8")
    answers, audit, index = {}, [], []
    print(f"Dispatch: {previous}; field={route['modulus']}; CRC32={route['crc32']}",
          file=sys.stderr, flush=True)
    for sequence in range(1,control["count"]+1):
        started = time.monotonic()
        plain = decode_archive(archives[sequence],sequence,control["domain"],previous)
        entry = {"sequence":sequence, "ciphertext_bytes":len(archives[sequence]),
                 "plaintext_bytes":len(plain),
                 "sha256":hashlib.sha256(plain).hexdigest()}
        if sequence == control["count"]:
            flag = plain.decode("utf-8")
            require(re.fullmatch(r"BYPASS_CTF\{[^{}\r\n]+\}",flag) is not None,
                    "Terminal archive is not a flag")
            (out/"flag.txt").write_bytes(plain)
        else:
            folder = out/f"archive_{sequence:02d}"
            folder.mkdir(exist_ok=True)
            (folder/"folio.json").write_bytes(plain)
            folio=json.loads(plain)
            require(folio["folio"]==sequence, "Folio batch mismatch")
            require(isinstance(folio.get("cryptograms"),list) and len(folio["cryptograms"])==2,
                    "Expected two puzzle cases per folio")
            aa=[]
            for number,case in enumerate(folio["cryptograms"],1):
                name=case["record"]
                print(f"Archive {sequence:02d}/{control['count']}: {name}",
                      file=sys.stderr,flush=True)
                files=save_observations(folder/f"record_{number:02d}",case)
                record=adapt_case(case,number)
                require(name in solver_functions,f"Unsupported puzzle: {name}")
                t=time.monotonic()
                with contextlib.redirect_stdout(sys.stderr):
                    answer=solve_record(record)
                require(isinstance(answer,str),"Canonical answer must be text")
                aa.append(answer)
                ah=[]
                for ob in case["observations"]:
                    if isinstance(ob.get("json"),dict) and "answer_sha256" in ob["json"]:
                        expected=ob["json"]["answer_sha256"]
                        require(hashlib.sha256(answer.encode()).hexdigest()==expected,
                                "Canonical answer hash mismatch")
                        ah.append(expected)
                index.append({"sequence":sequence,"record":number,"name":name,
                              "specification":case["specification"],
                              "function":solver_functions[name].__name__,
                              "files":files,"answer":answer,
                              "answer_sha256":hashlib.sha256(answer.encode()).hexdigest(),
                              "supplied_answer_hashes":ah,
                              "seconds":round(time.monotonic()-t,6)})
                # Preserve progress even if the next record needs a new solver.
                write_json(out/"record_index.json",index)
            answers[str(sequence)]=aa
            previous="\n".join(aa)
            entry["puzzles"]=[c["record"] for c in folio["cryptograms"]]
        entry["seconds"]=round(time.monotonic()-started,6)
        audit.append(entry)
        write_json(out/"answers.json",answers)
        write_json(out/"archive_audit.json",audit)
    return flag

def main():
    parser=argparse.ArgumentParser(description=__doc__)
    parser.add_argument("challenge",type=Path)
    parser.add_argument("--out",type=Path,default=Path("recovered"))
    args=parser.parse_args()
    try:
        print(solve_all(args.challenge,args.out))
    except Exception:
        import traceback
        traceback.print_exc()
        parser.exit(1,"Solver failed; see the traceback above.\n")

if __name__=="__main__":
    main()
```
