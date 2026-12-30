# Ashen Testament

## Result

**The supplied challenge is solvable.** The final archive decrypts to:

```text
BYPASS_CTF{ashen_testament_f2bb92ca22d2d6683f745cf3da6b7e86}
```

This is the exact 60-byte UTF-8 plaintext of archive 55, not a proposed wrapper
around an intermediate token. It was recovered directly from `Ashen_Testament.img`.

The full solver computed all 108 puzzle answers, and an isolated rerun reproduced
the answers and every decrypted archive byte-for-byte. A separate standard-library
transport/replay verifier also recovered the same final flag. No CTF server
submission was performed.

## Challenge

> The last surviving storage volume from a burned FEDRA records office has been
> pulled from the rubble. Its final account was never filed.
>
> Flag format: `BYPASS_CTF{...}`

**Category:** offline storage forensics, chained cryptographic puzzles, and
error-correcting reconstruction.

## Package contents

| File or directory | Purpose |
|---|---|
| `Ashen_Testament.img` | Unmodified original challenge image |
| `solve_ashen_testament.py` | Complete data-driven solver; computes all puzzle answers |
| `verify_ashen_testament.py` | Independently implemented transport parser and transcript replay verifier |
| `reproduce_final_archive.py` | Small final-stage demonstration using the recovered archive-54 answers |
| `requirements.txt` | Full solver's four external packages |
| `Ashen_Testament_Record_Index.md` | All 108 original specifications, methods, exact answers, and observation-file links |
| `recovered/` | All 54 decoded folios, 772 embedded input files, answer transcript, and final flag |
| `recovered/disk_audit.json` | Sector counts, rejected records, clock offsets, dispatch, and archive sizes |
| `recovered/sector_chain.json` | All 24 authentic outer records, including physical source sectors |
| `recovered/record_index.json` | Exact specifications, implementation functions, answers, and observation hashes |
| `recovered/archive_audit.json` | Sizes and locally computed SHA-256 hashes of all 55 plaintext archives |
| `replay_checked/verification.json` | Separate replay verifier's report |
| `verification_summary.json` | Clean-run and byte-comparison results |
| `solver_run.log`, `isolated_run.log` | Complete successful solve logs |
| `SHA256SUMS.txt` | Integrity manifest for the package |

The complete sources of the two main scripts are embedded at the end of this
Markdown file as well as supplied separately. The [record appendix](Ashen_Testament_Record_Index.md)
provides the exact per-puzzle data references rather than replacing the recovered
specifications with a summary.

## 1. Preserve and identify the image

The solver reads the image as bytes. It never mounts it, modifies it, or executes
any recovered content.

| Property | Observed value |
|---|---|
| Input filename | `Ashen_Testament.img` |
| Length | 2,319,360 bytes |
| Sector size | 512 bytes |
| Sector count | 4,530 |
| Initial magic | `ASHN2\0` |
| SHA-256 | `230a93418c5a1c12889c1f7135a2688a4831a8ea935a435fc5baded7737be306` |

On a Unix-like system, these initial checks are sufficient:

```bash
sha256sum Ashen_Testament.img
xxd -l 256 Ashen_Testament.img
```

The extension does not mean a conventional filesystem must be mounted. The
beginning of this image advertises its own sector-record format:

```text
512-byte sectors; big endian; trailing CRC32
CLK2 medium:u8 reference:u32 local:u32
HIX2 seq:u16 tick:u32 id:8 prev:32 sha256:32
PLF2 medium:u8 local:u32 fragment:16
digest=SHA256(seq|tick|id|prev|payload); payload=(A|B) XOR prev
D,index:u8,size:u8,data; N=notation; stream=zlib
```

Bytes 6 through 37 contain a **binary, trusted terminal hash**:

```text
d476099a08e7d7b90ee997a85f99508132c27156ca891c4192d253d6b1c50f88
```

This anchor is essential. Many other records are internally well-formed.

## 2. Parse sector records and validate the correct CRC range

All outer numeric fields are big-endian. The record's CRC follows its meaningful
fields; it is **not necessarily the last four bytes of the 512-byte sector**.

| Magic | Fields after the four-byte magic | CRC offset within sector |
|---|---|---:|
| `CLK2` | medium:1, reference:4, local:4 | 13 |
| `HIX2` | sequence:2, tick:4, ID:8, previous hash:32, current hash:32 | 82 |
| `PLF2` | medium:1, local tick:4, fragment:16 | 25 |
| `PLX4` | sequence:2, part:2, total parts:2, payload size:2, payload | 12 + payload size |

For each of these records:

```python
def valid_crc(sector: bytes, meaningful_size: int) -> bool:
    import zlib
    expected = int.from_bytes(
        sector[meaningful_size:meaningful_size + 4], "big"
    )
    return zlib.crc32(sector[:meaningful_size]) == expected
```

The supplied image yields:

| Type | Observed records | Valid CRC | Rejected CRC |
|---|---:|---:|---:|
| `CLK2` | 30 | 30 | 0 |
| `HIX2` | 120 | 120 | 0 |
| `PLF2` | 288 | 240 | 48 |
| `PLX4` | 2,889 | 2,664 | 225 |

All rejected physical sector indexes are preserved in
[`recovered/disk_audit.json`](recovered/disk_audit.json).

**CRC validity establishes only internal consistency.** It does not establish that
a clock observation is truthful or a journal branch is the authentic one.

## 3. Reconstruct the two medium clocks

For a `CLK2` observation, calculate:

```text
offset = local - reference
```

Choose the unique most frequent offset separately for each medium:

| Medium | Recovered offset | Agreement | CRC-valid but false observations |
|---|---:|---:|---:|
| 0 | 4,311 | 12 / 15 | 3 |
| 1 | 6,340 | 12 / 15 | 3 |

A fragment's corrected time is:

```python
corrected_tick = local_tick - offset[medium]
```

The six false synchronization records have valid CRCs, so selecting the first
observation or averaging every observation is not reliable.

Corrected fragment times are also not exact copies of header times. The recovered
genuine fragments have jitter of up to **three ticks**. The actual header times
are widely separated, so associate each fragment with its uniquely nearest
header tick and let the cryptographic hash test select its partner.

## 4. Pair payload halves and follow the trusted journal branch

At a given header tick, try a fragment from medium 0 as `A` and medium 1 as `B`.
Each is 16 bytes.

In this notation, `A|B` means **concatenation**, not bitwise OR and not an ASCII pipe:

```python
payload = bytes(a ^ b for a, b in zip(A + B, previous_hash))
```

The SHA-256 input is the binary serialization of the numeric fields, followed by
the raw ID, raw previous hash, and recovered payload:

```python
import hashlib
import struct

material = (
    struct.pack(">HI", sequence, tick)
    + record_id
    + previous_hash
    + payload
)
assert hashlib.sha256(material).digest() == current_hash
```

Do not hash the printed decimal numbers or the hexadecimal text of the hashes.

This verifies payloads for **all 120 header candidates**. The real selection
happens afterward: start at the terminal hash stored in the image header and
follow each record's `previous_hash` backward until reaching 32 zero bytes.
Reverse the resulting list and require consecutive sequence numbers.

The authentic branch contains **24 records, sequence 0 through 23**.
The other 96 locally valid candidates are not on this anchored branch.

### Extract only `D` records

Most of the authentic journal entries begin with `N` and contain notation.
They are not bytes of the compressed dispatch.

A data entry has:

```text
'D' | index:u8 | size:u8 | data[size] | unused payload remainder
```

Exactly three authenticated records contribute dispatch bytes:

| Journal sequence | Dispatch part index | Data size | Header sector | Medium-0 sector | Medium-1 sector |
|---:|---:|---:|---:|---:|---:|
| 3 | 0 | 25 | 7 | 983 | 825 |
| 9 | 1 | 25 | 829 | 858 | 766 |
| 17 | 2 | 11 | 1,225 | 582 | 466 |

All sector indexes in this writeup are zero-based.

Concatenating data in **dispatch-part order**, respecting each declared size,
produces this 61-byte zlib stream:

```text
78da0dc3c10d80400804c08a7cac22074fd8839c3f13edbf169d64e6f5dcf1726d269d4ed61f3623b507e1852a983aa5014456e8d80ff2940f9c030db7
```

Inflating it gives:

```text
DISPATCH-84FB9CCE9CC18DAB6F7C19E1EE1869C4F111ABEA6723CC54
```

**This dispatch is a decryption seed, not the flag.** Wrapping it in
`BYPASS_CTF{...}` would skip the actual archive.

## 5. Recover the archive descriptor and encrypted parts

A `PLV4` descriptor starts at byte **685,568 (`0xA7600`)**, sector **1,339**.

Its layout is:

```text
'PLV4' | JSON_length:u16be | JSON bytes
```

The JSON length is **553**, so the descriptor crosses the boundary into sector
1,340. Read it from the image byte stream, not from an assumed single-sector
buffer.

Its important instructions are:

```json
{
  "edition": "4",
  "count": 55,
  "domain": "AT",
  "sequence": "1-based",
  "initial": "recovered dispatch",
  "previous": "canonical record answers in printed order, joined by LF, no trailing LF",
  "terminal": "UTF-8 flag"
}
```

The complete original descriptor is preserved in
[`recovered/archive_descriptor.json`](recovered/archive_descriptor.json).

Each `PLX4` sector contains:

```text
'PLX4'
sequence:u16be
part:u16be
parts:u16be
size:u16be
payload[size]
CRC32:u32be over all preceding record bytes
sector padding
```

Ignore sectors with invalid CRCs. For every sequence, require a consistent total
part count, reject conflicting copies, verify that all indexes `0..parts-1`
exist, and concatenate payloads by part number. Physical sector order is
irrelevant.

After rejecting 225 corrupt PLX4 sectors, all **55 encrypted archives** are
complete.

## 6. Derive each archive's stream key exactly

For one-based archive sequence `s`:

```python
import hashlib
import zlib

def decode_archive(ciphertext: bytes, s: int, previous: str) -> bytes:
    seed = b"AT" + s.to_bytes(4, "big") + previous.encode("utf-8")
    stream = hashlib.shake_256(seed).digest(len(ciphertext))
    compressed = bytes(a ^ b for a, b in zip(ciphertext, stream))
    return zlib.decompress(compressed)
```

For archive 1, `previous` is the dispatch above.

For later archives, solve the preceding folio's records in their printed order
and construct:

```python
previous = "\n".join(canonical_answers)
```

There must be **exactly one LF between the two answers and no trailing LF**.
Do not JSON-encode the answer array, sort answers by puzzle name, trim internal
spaces, replace delimiters, or change hexadecimal case.

The delivered solver uses a strict zlib inflater that additionally rejects
unfinished streams and trailing compressed data.

Archive 1 provides an early checkpoint:

| Property | Value |
|---|---|
| Ciphertext bytes | 188,635 |
| Inflated bytes | 212,061 |
| Inflated magic | `PLR4` |
| Locally computed SHA-256 | `3a879fb23537740c76276b2526aa358fc0793606e3a2f9601b5a7a8350625c83` |

## 7. Parse each PLR4 folio

The first four bytes are `PLR4`. The remainder repeats this structure until EOF:

```text
header_length:u32be
file_count:u32be
header JSON[header_length]

repeat file_count times:
    filename_length:u16be
    file_size:u32be
    filename UTF-8[filename_length]
    file bytes[file_size]
```

The JSON header gives the **puzzle name and its original specification**, including
its canonical answer format. Observation files may be JSON, audio, images, raw
program bytes, or anonymous encoded fragments.

The parser checks all lengths and prevents embedded paths from escaping the
output directory. It only writes recovered bytes; it never executes any program
found in a folio. The fictional VM puzzles are simulated by explicitly implemented
instruction semantics.

The actual chain is:

```text
ASHN2 sectors
  -> clock consensus + CRC filtering
  -> hash-anchored journal branch
  -> zlib dispatch
  -> PLX4 archive reassembly
  -> archive 1: two puzzle records
  -> canonical answer pair unlocks archive 2
  -> ...
  -> archive 54: two puzzle records
  -> canonical answer pair unlocks archive 55
  -> UTF-8 flag
```

There are **54 puzzle folios, 108 record instances, and 94 distinct puzzle
types**. Several puzzle types recur with different data; the solver handles
those records from their observations rather than reusing earlier answers.

## 8. Important puzzle-solving techniques

Every record's complete instructions, exact answer, method, source files, and
function name appear in the [108-record appendix](Ashen_Testament_Record_Index.md).
The following examples explain the main traps and the less obvious recovery work.

### Differential audio and damaged directory reconstruction

The first folio contains `Phantom Choir: Detuned Pilot` and
`Archive of Echoes: Broken Directory`.

For the choir, the genuine tones have opposite stereo polarity while loud decoys
have common polarity. Channel subtraction isolates the useful component.
The pilot reveals the sample-clock stretch; the decoder tests the allowed timing
phases and start positions, recovers dual-tone symbols, and checks the sync and CRC.

For the directory, both header revisions must be tried. A block can have a valid
CRC but still be an alternative branch because the parent tag is only one byte.
Undo whitening, run-length encoding, and XOR-delta coding, then use the full
archive SHA-256 and terminal CRC to choose the complete block chain.

Solving only one of the folio's records is insufficient: both exact answers are
needed for the next key.

### Reversible Loom

The cellular state update is:

```text
(A, B) -> (B, A XOR F(B))
```

For a known new state `(A', B')`, inversion is:

```text
A = B' XOR F(A')
B = A'
```

Infer the eight-bit neighborhood rule and the common export rotation from the
calibration traces before reversing the main evolution. The recovered parameters
for this record are rule **76** and rotation **8**. Bit zero is the first indexed
cell; do not confuse the displayed row convention with numeric rotate direction.

Its canonical answer is:

```text
76,8,19482060092062,16692073899681
```

### Error-correcting polynomial and rational reconstruction

Several records deliberately contain coherent false observations. Recover the
specified model jointly and verify the full residual pattern rather than merely
interpolating the first available samples.

In `Rational Refraction`, write the true function as `N(x)/D(x)` with monic `D`.
Introduce an error-locator polynomial `E` of degree 12 and solve:

```text
U = N E
V = D E
U(x_i) = y_i V(x_i)
```

Here `degree(N)=5` and `degree(D)=4`, so `degree(U)=17` and `degree(V)=16`.
Normalize `V` to make the linear system determinate, cancel `gcd(U,V)`,
normalize `D` again, and require exactly the twelve compromised observations.

In `Field of Mirrors` and `Parity Cathedral`, unlabeled pairs can be handled
through their **sum and product**, which are independent of pair ordering.
Decode those symmetric polynomial streams first, then recover the original pair.

### Reversible VMs and a scrambled register bus

`Packed Oracle` includes an additional three-byte field-order/XOR-mask layer.
The authentic field order is `(0,2,1)` and its masks are `[213,16,128]`.

Both VM challenges hide opcode meanings behind numeric tags and export the
terminal registers through an unknown permutation. Individual instruction traces
are unavailable. Compare terminal-state multisets while testing the seven opcode
bijections, then require one shared export permutation across complete traces.

For `Clockwork Oracle: Scrambled Register Bus`, the 20-register bus is:

```text
6,0,18,11,14,12,16,13,2,9,1,5,15,10,4,19,17,3,7,8
```

Its opcode mapping is:

```text
18=ADD, 38=XOR, 50=XORMIX, 57=MUL, 70=ROL, 114=MIX, 127=SWAP
```

Restore the canonical terminal state and reverse all **2,600 instructions**.
XOR and SWAP are self-inverse; ADD/MIX use subtraction; ROL becomes ROR;
multiplication by an odd byte is inverted modulo 256. Forward execution from the
recovered initial state must recreate the observed exported terminal state.

### Textile Codec

Four witnesses per MTF index identify the unknown initial permutation of the
95 printable ASCII bytes; at least three witnesses agree.

For each anonymous encoded file:

1. Parse its CRC, uncompressed-size field, and previous-block low-byte tag.
2. Reject invalid zero-count runs and decode count/index pairs.
3. Invert move-to-front using the recovered initial table.
4. Reconstruct the possible original cyclic BWT rows.
5. Use the plaintext CRC and the `NN|` prefix to identify a valid chunk.
6. Resolve the sixteen-chunk chain using parent tags, terminal CRC, and whole
   message SHA-256.

Each message contains 16 chunks of 66 characters: **1,056 characters in total**.
Both occurrences of this puzzle type were solved from their own data.

### Fragment Pool

This layer switches to **little-endian** records:

```text
Page:
frame_id:u32le | part:u8 | count:u8 | fragment | CRC32:u32le

Frame:
sequence:u16le | previous_digest:12 | payload:8 |
BLAKE2s_digest:12 | CRC32:u32le
```

First validate pages, then reassemble and validate complete frames, then follow
the trusted terminal digest. A valid page alone does not prove that its eventual
frame belongs to the authentic chain.

For this format, use:

```python
hashlib.blake2s(frame_prefix, digest_size=12).digest()
```

That is **not** the same operation as taking the first twelve bytes of the
default 32-byte BLAKE2s digest.

### Nonlinear Parity

Each output bit is a Boolean polynomial of degree at most two in eight input
bits. Its algebraic normal form contains:

```text
1 constant + 8 linear terms + 28 pairwise quadratic terms = 37 coefficients
```

Build the GF(2) feature vectors, fit each output bit robustly, and test the model
against all 195 samples. The recovered per-output-bit error counts are:

```text
2,2,4,2,1,9,4,7
```

Require that each bad sample differs in at most one output bit and that evaluating
all 256 inputs produces a bijection. Build its inverse, decode the message, check
CRC32, and serialize both the message and the full substitution table as requested.

### Optimization and canonical tie-breaks

Some records ask for routes, schedules, assignments, parses, or bitmaps instead
of directly asking for text. Their optimized solution is still key material.

An equally cheap route with the wrong lexicographic tie-break produces a different
key. A correct set of objects in the wrong order also produces a different key.
Always implement the specification's complete objective and canonical formatting.

## 9. The final answer pair and terminal decryption

Archive 54 contains `Projection Calc` followed by `Blackout Timetable`.

The exact first canonical answer is:

```text
001001133110210323102001221001303311|H02,H12,H14,H42,H44,H48,H50
```

The exact second canonical answer is:

```text
G00:7,6,4;G01:3,0,2;G02:8,5,7;G03:8,0,1;G04:4,0,3;G05:8,6,7;G06:3,0,2;G07:6,5,3;G08:6,3,2|N00>N03>N06>N11>N13>N16>N18>N24>N28>N35|Q065|165|41
```

The timetable route has total fee **165**, final arrival **41**, and the complete
stateful answer includes all recovered gate parameters, the route, and `Q065`.
Using only the route would be an incomplete canonical answer.

Joining these two strings with one LF gives **206 UTF-8 bytes**.
Sequence 55's encrypted archive is **68 bytes**. Applying the documented SHAKE256
stream and zlib inflation yields the final 60-byte flag.

This small final-stage demonstration is also supplied as
`reproduce_final_archive.py`. Unlike the full solver, it intentionally uses the
already recovered final answers:

```python
import hashlib
import zlib

answers = ['001001133110210323102001221001303311|H02,H12,H14,H42,H44,H48,H50', 'G00:7,6,4;G01:3,0,2;G02:8,5,7;G03:8,0,1;G04:4,0,3;G05:8,6,7;G06:3,0,2;G07:6,5,3;G08:6,3,2|N00>N03>N06>N11>N13>N16>N18>N24>N28>N35|Q065|165|41']
previous = "\n".join(answers)  # exactly one LF, no trailing LF
ciphertext = bytes.fromhex(
    "c6be0539d86f66e80d122637ad560a12388fbf5ffc1f7183a018ee61b7d1ca59d4a5a11b38c7f11e4645bee8ebee55947983085bd64b702c5bf1f5c0ac634fb476085ee8"
)
seed = b"AT" + (55).to_bytes(4, "big") + previous.encode("utf-8")
mask = hashlib.shake_256(seed).digest(len(ciphertext))
plaintext = zlib.decompress(bytes(a ^ b for a, b in zip(ciphertext, mask)))
print(plaintext.decode("utf-8"))
```

Expected output:

```text
BYPASS_CTF{ashen_testament_f2bb92ca22d2d6683f745cf3da6b7e86}
```

Final plaintext SHA-256, computed locally:

```text
9265d9d4bb1aae81b3a92de7de0851c02b18c01c0ed3cc38be9027e94e564007
```

## 10. Run the complete solution

Use Python 3.10 or later. The packaged version was actually tested with Python
3.13.5; exact installed package versions are recorded in
`tested_environment.json`.

```bash
python3 -m pip install -r requirements.txt

python3 solve_ashen_testament.py Ashen_Testament.img --out recovered_new
```

The solver requires `numpy`, `scipy`, `sympy`, and `Pillow`. It reads all puzzle
inputs from the supplied image and computes the dispatch, intermediate answers,
and flag. It does **not** read the packaged answer transcript to solve the
challenge, and the flag is not hardcoded.

Do not use `python -O`: assertions deliberately validate mathematical constraints.

To reproduce decryption from the recorded answers without the scientific packages:

```bash
python3 verify_ashen_testament.py Ashen_Testament.img \
    recovered/answers.json \
    --out replay_new \
    --audit recovered/archive_audit.json
```

The replay verifier uses only the standard library. It independently implements
the transport parser, but **uses the supplied canonical-answer transcript** rather
than solving the mathematical puzzles again. Its purpose is to verify the complete
chain and all plaintext bytes against a clean reassembly of the original image.

To recompute every puzzle independently of the packaged transcript, run the full
solver into a new output directory.

## 11. Verification performed

| Check | Result |
|---|---|
| Original image SHA-256 unchanged after analysis | Passed |
| Authentic outer branch | 24 consecutive records anchored at the header's trusted hash |
| Medium clock offsets | Both recovered by 12-of-15 consensus |
| Encrypted archive completeness | 55 / 55 |
| Canonical puzzle answers computed | 108 |
| Distinct puzzle types handled | 94 |
| Supplied `answer_sha256` values | 34 / 34 matched |
| Complete archive decryption/inflation | 55 / 55 |
| Isolated rerun canonical answers | 108 / 108 identical |
| Isolated rerun plaintext archive bytes | 55 / 55 identical, including terminal flag |
| Separate replay verifier | Same dispatch, archive bytes, and flag |
| Deliberately altered first answer | Replay rejected; no terminal flag produced |
| CTF server submission | Not performed |

Archive SHA-256 values in `archive_audit.json` were computed from recovered bytes,
then compared across runs. They are **not** presented as 55 separately supplied
challenge commitments. The 34 supplied answer hashes are explicitly identified
in the record index.

## 12. Common mistakes

- Treating the `.img` as a standard mounted filesystem instead of reading ASHN2.
- Checking CRCs against sector padding rather than the end of each record.
- Trusting CRC-valid false clock calibration samples.
- Demanding exact equality of corrected fragment and header timestamps.
- Hashing ASCII numbers/hex text instead of the documented binary fields.
- Accepting locally valid headers without tracing the trusted terminal anchor.
- Inflating notation bytes or padding instead of the sized `D` fragments.
- Mistaking the recovered dispatch for the final flag.
- Reading only the first sector of the 553-byte PLV4 descriptor.
- Concatenating PLX4 fragments in physical rather than numbered order.
- Reusing another challenge's domain: this archive explicitly uses **`AT`**.
- Adding a trailing newline or changing any canonical-answer separator.
- Treating all nested records as big-endian despite explicit little-endian specs.
- Truncating a default BLAKE2s digest instead of setting `digest_size=12`.
- Ignoring exact optimization tie-breaks.
- Calling transcript replay an independent mathematical solve.

## 13. Evidence and complete record documentation

All observations and answers are recoverable from the supplied image; no web
lookup, external password list, external account, or challenge service is needed.

Read [Ashen_Testament_Record_Index.md](Ashen_Testament_Record_Index.md) for all
108 original specifications and exact canonical answers. Each entry links to
its extracted observation files and identifies its implementation function.

The final flag is:

```text
BYPASS_CTF{ashen_testament_f2bb92ca22d2d6683f745cf3da6b7e86}
```

---

## Appendix A — complete standalone solver

Save the following source as `solve_ashen_testament.py`. The separately supplied
file is identical to this code block.

Solver SHA-256:

```text
c5f9b78a9218378bec4543a7a7c87b0fac430eb7c8837246cfc44f24d0d4ef2b
```

```python
#!/usr/bin/env python3
"""Solve Ashen Testament from its original disk image.

The disk parser reads bytes; it never mounts the image or executes recovered files.
Recover the authenticated dispatch, solve every PLR4 record, and decrypt archive 55.
Dependencies: numpy, scipy, sympy, Pillow. Run without python -O.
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

@register("Blackout Timetable")
def solve_blackout(record):
    cfg=json_obs(record,"gate-experiments.json");net=json_obs(record,"network.json")
    schedules={}
    for g in cfg["gates"]:
        matches=[]
        for p in range(cfg["period_range"][0],cfg["period_range"][1]+1):
            for a in range(p):
                for span in range(1,p):
                    if sum(((t-a)%p<span)!=bool(v) for t,v in g["observations"])==g["faults"]:
                        matches.append((p,a,span))
        assert len(matches)==1,(g["gate"],matches)
        schedules[g["gate"]]=matches[0]
    nodes=net["nodes"];index={n:i for i,n in enumerate(nodes)}
    adj=collections.defaultdict(list)
    for eid,src,dst,toll,duration,en,risk,color,gate in net["edges"]:
        adj[index[src]].append((eid,index[dst],toll,duration,en,risk,color,gate))
    checkpoints=[index[n] for n in net["checkpoints"]]
    final=len(nodes)-1;inf=10**9
    @functools.lru_cache(None)
    def lb(node,last,mask,cp,used):
        if node==final:
            return 0 if cp==len(checkpoints) and mask==15 and used else inf
        result=inf
        for eid,dst,toll,duration,en,risk,color,gate in adj[node]:
            if cp<len(checkpoints) and dst>checkpoints[cp]:continue
            cp2=cp+int(cp<len(checkpoints) and dst==checkpoints[cp])
            fee=net["change_fee"] if last!=-1 and color!=last else 0
            result=min(result,toll+fee+lb(dst,color,mask|(1<<color),cp2,used))
            if not used and cp>=1 and color==net["permit_color"]:
                result=min(result,max(0,toll-net["permit_discount"])+fee+lb(dst,color,mask|(1<<color),cp2,True))
        return result
    # Heap entry: optimistic cost, paid cost, arrival, path, voucher id, energy, risk, last-color, mask, checkpoints, used.
    heap=[(lb(0,-1,0,0,False),0,0,(nodes[0],),"",0,0,-1,0,0,False)]
    best=None;visited={};expanded=0
    while heap:
        lower,cost,at,path,vid,en,risk,last,mask,cp,used=heapq.heappop(heap)
        if best is not None and lower>best[0]:break
        node=index[path[-1]]
        state=(node,at,en,risk,last,mask,cp,used)
        value=(cost,path,vid)
        if state in visited and visited[state]<value:continue
        expanded+=1
        if node==final:
            if cp==len(checkpoints) and mask==15 and used:
                candidate=(cost,at,path,vid)
                if best is None or candidate<best:best=candidate
            continue
        for eid,dst,toll,duration,einc,rinc,color,gate in adj[node]:
            if cp<len(checkpoints) and dst>checkpoints[cp]:continue
            en2=en+einc;risk2=risk+rinc
            if en2>net["energy"] or risk2>net["risk"]:continue
            p,a,s=schedules[gate];phase=(at-a)%p
            dep=at+(p-phase if phase>=s else 0)
            at2=dep+duration
            if at2>net["deadline"]:continue
            cp2=cp+int(cp<len(checkpoints) and dst==checkpoints[cp])
            mask2=mask|(1<<color);path2=path+(nodes[dst],)
            fee=net["change_fee"] if last!=-1 and color!=last else 0
            options=[(toll,used,vid)]
            if not used and cp>=1 and color==net["permit_color"]:
                options.append((max(0,toll-net["permit_discount"]),True,eid))
            for pay,used2,vid2 in options:
                cost2=cost+pay+fee
                lower2=cost2+lb(dst,color,mask2,cp2,used2)
                if lower2>=inf or (best is not None and lower2>best[0]):continue
                state2=(dst,at2,en2,risk2,color,mask2,cp2,used2)
                value2=(cost2,path2,vid2)
                if state2 in visited and visited[state2]<=value2:continue
                visited[state2]=value2
                heapq.heappush(heap,(lower2,cost2,at2,path2,vid2,en2,risk2,color,mask2,cp2,used2))
    assert best is not None
    cost,arrival,path,vid=best
    print("Blackout states",expanded,"best",best)
    return ";".join(f"{k}:{p},{a},{s}" for k,(p,a,s) in sorted(schedules.items()))+"|"+">".join(path)+f"|{vid}|{cost}|{arrival}"

@register("Trajectory Forge")
def solve_trajectory(record):
    ob=json_obs(record)
    x0,y0=ob["anchored_position"]
    frames=sorted(ob["frames"],key=lambda f:f["tick"])
    pts={f["tick"]:set(map(tuple,f["points"])) for f in frames}
    t=next(t for t in pts if t>0)
    valid=[]
    for ax in range(ob["acceleration_bounds"][0],ob["acceleration_bounds"][1]+1):
        for ay in range(ob["acceleration_bounds"][0],ob["acceleration_bounds"][1]+1):
            for x,y in pts[t]:
                dx=x-x0-ax*t*(t-1)//2;dy=y-y0-ay*t*(t-1)//2
                if dx%t or dy%t:continue
                vx,vy=dx//t,dy//t
                if not (ob["velocity_bounds"][0]<=vx<=ob["velocity_bounds"][1] and ob["velocity_bounds"][0]<=vy<=ob["velocity_bounds"][1]):continue
                coords=[(x0+vx*f["tick"]+ax*f["tick"]*(f["tick"]-1)//2,y0+vy*f["tick"]+ay*f["tick"]*(f["tick"]-1)//2) for f in frames]
                if all(xy in pts[f["tick"]] for f,xy in zip(frames,coords)):
                    valid.append(((x0,y0,vx,vy,ax,ay),coords))
    assert len(valid)==1
    params,coords=valid[0]
    return ",".join(map(str,params))+"|"+";".join(f"{x},{y}" for x,y in coords)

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

@register("Shifted Scanlines")
def solve_scanlines(record):
    ob=json_obs(record);out=""
    for reference,recovered,decoy in ob["scans"]:
        matches=[]
        for i,char in enumerate(ob["alphabet"]):
            shift=i+1
            expected=reference[shift:]+reference[:shift]
            count=sum(a!=b for a,b in zip(expected,recovered))
            matches.append((count,char))
        matches.sort()
        assert matches[0][0]<=15 and matches[1][0]>15
        out+=matches[0][1]
    return out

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

@register("Cold Constellation: Twin Plates")
def solve_stars(record):
    from scipy.spatial import cKDTree
    catalog=json_obs(record,"catalog.json")["stars"];ob=json_obs(record,"plate.json")
    ids=[r[0] for r in catalog];zs=np.array([complex(x,y) for _,x,y in catalog])
    inv_id={name:i for i,name in enumerate(ids)}
    cand_ids=ob["possible_fiducial_ids"];candidates=zs[[inv_id[s] for s in cand_ids]]
    detected=np.array([complex(x,y) for x,y in ob["detected_stars"]])
    fids=np.array([complex(x,y) for x,y in ob["fiducials"]])
    pairs=np.abs(fids[:,None]-fids[None,:]);fi,fj=np.unravel_index(np.argmax(pairs),pairs.shape)
    tol=ob["matching_tolerance"];found=set();fittings=set()
    def xy(z):return np.column_stack((z.real,z.imag))
    for reflect in (False,True):
        cat=zs.conj() if reflect else zs
        cand=candidates.conj() if reflect else candidates
        tree=cKDTree(xy(cand));alltree=cKDTree(xy(cat))
        for i in range(len(cand)):
            for j in range(len(cand)):
                if i==j:continue
                a=(fids[fj]-fids[fi])/(cand[j]-cand[i]);scale=abs(a)
                if not ob["scale_bounds"][0]<=scale<=ob["scale_bounds"][1]:continue
                b=fids[fi]-a*cand[i]
                distances,ix=tree.query(xy((fids-b)/a))
                if max(distances)*scale>tol*2.1 or len(set(ix))<len(fids):continue
                key=(reflect,tuple(ix))
                if key in fittings:continue
                fittings.add(key)
                design=np.column_stack((cand[ix],np.ones(len(fids))))
                af,bf=np.linalg.lstsq(design,fids,rcond=None)[0]
                if np.max(np.abs(af*cand[ix]+bf-fids))>tol:continue
                distances,stars=alltree.query(xy((detected-bf)/af))
                matched=stars[distances*abs(af)<=tol]
                if len(set(matched))!=ob["genuine_stars"]:continue
                answer=",".join(sorted(ids[k] for k in set(matched)))+"|"+",".join(sorted(cand_ids[k] for k in ix))
                found.add(answer)
    print("Star mappings",len(found),"candidate fits",len(fittings))
    assert len(found)==1,found
    return next(iter(found))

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

@register("Anonymous Scans")
def solve_clouds(record):
    ob=json_obs(record);glob=np.array(ob["global"],dtype=np.int64);results=[]
    for scan in sorted(ob["scans"],key=lambda x:x["id"]):
        points=np.array(scan["points"],dtype=np.int64);matches=[]
        for perm in itertools.permutations(range(3)):
            for signs in itertools.product((-1,1),repeat=3):
                trans=points[:,perm]*np.array(signs)
                deltas=(glob[:,None,:]-trans[None,:,:]).reshape(-1,3)
                counter=collections.Counter(map(tuple,deltas.tolist()))
                for offset,count in counter.items():
                    if count>=21:matches.append((perm,signs,offset))
        assert len(matches)==1,(scan["id"],matches)
        perm,signs,offset=matches[0]
        results.append(scan["id"]+":"+",".join(map(str,perm+signs+offset)))
    return ";".join(results)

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

@register("Last Logbook: Anonymous Media")
def solve_logbook(record):
    header=json_obs(record,"headers.json")
    offsets={}
    for medium in ("amber","obsidian"):
        counts=collections.Counter(x["raw"]-x["trusted"] for x in header["clock_calibration"] if x["medium"]==medium)
        offset,count=counts.most_common(1)[0];assert count==12
        offsets[medium]=offset
    frags={}
    for medium in offsets:
        groups=collections.defaultdict(set)
        for f in json_obs(record,medium+".json")["fragments"]:
            groups[f["raw_time"]-offsets[medium]].add(f["fragment"])
        frags[medium]=groups
    valid={}
    for h in header["headers"]:
        choices=[]
        for medium in ("amber","obsidian"):
            choices.append(set().union(*(frags[medium].get(t,set()) for t in range(h["time"]-2,h["time"]+3))))
        for a,b in itertools.product(*choices):
            payload=a+b
            raw=f'{h["id"]}|{h["sequence"]}|{h["time"]}|{payload}|{h["parent"]}'.encode()
            if hashlib.sha256(raw).hexdigest()==h["digest"]:
                value=(h,payload)
                assert h["digest"] not in valid or valid[h["digest"]]==value
                valid[h["digest"]]=value
    chain=[];cur=header["terminal"]
    for seq in range(header["records"]-1,-1,-1):
        assert cur in valid,(seq,cur)
        h,payload=valid[cur]
        assert h["sequence"]==seq
        chain.append((h,payload));cur=h["parent"]
    assert cur==header["genesis"]
    chain.reverse()
    print("Logbook offsets",offsets,"valid headers",len(valid),"chain",len(chain))
    return ",".join(h["id"] for h,p in chain)+"|"+hashlib.sha256("".join(p for h,p in chain).encode()).hexdigest()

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

@register("Line of Sight")
def solve_rays(record):
    ob=json_obs(record);rays=ob["rays"];candidates=set()
    for (id1,p1,d1),(id2,p2,d2) in itertools.combinations(rays,2):
        delta=[b-a for a,b in zip(p1,p2)]
        for i,j in itertools.combinations(range(3),2):
            den=d1[i]*d2[j]-d1[j]*d2[i]
            if not den:continue
            t=Fraction(delta[i]*d2[j]-delta[j]*d2[i],den)
            if t<0:break
            point=tuple(Fraction(p)+t*d for p,d in zip(p1,d1))
            k=next(k for k,v in enumerate(d2) if v)
            s=(point[k]-p2[k])/d2[k]
            if s>=0 and all(point[k]==p2[k]+s*d2[k] for k in range(3)):
                candidates.add(point)
            break
    matches=[]
    for point in candidates:
        good=[]
        for id,p,d in rays:
            k=next(k for k,v in enumerate(d) if v)
            t=(point[k]-p[k])/d[k]
            if t>=0 and all(point[j]==p[j]+t*d[j] for j in range(3)):good.append(id)
        if len(good)==18:matches.append((point,set(good)))
    assert len(matches)==1
    point,good=matches[0];assert all(v.denominator==1 for v in point)
    return ",".join(str(int(v)) for v in point)+"|"+",".join(sorted(id for id,p,d in rays if id not in good))

@register("Factory Interlock")
def solve_factory(record):
    ob=json_obs(record);jobs=ob["jobs"];nj=len(jobs);nm=ob["machines"]
    end=tuple(len(j) for j in jobs)
    remain_job=[[sum(d for m,d in job[k:]) for k in range(len(job)+1)] for job in jobs]
    remain_machine=[[[sum(d for m,d in job[k:] if m==machine) for machine in range(nm)] for k in range(len(job)+1)] for job in jobs]
    lower=max(max(r[0] for r in remain_job),max(sum(remain_machine[j][0][m] for j in range(nj)) for m in range(nm)))
    t0=time.monotonic();totalnodes=0
    for limit in range(lower,sum(remain_job[j][0] for j in range(nj))+1):
        failed=set()
        def dfs(counts,ready,mready):
            nonlocal totalnodes
            totalnodes+=1
            if totalnodes%10000==0 and time.monotonic()-t0>35:raise TimeoutError(("factory",limit,totalnodes,len(failed)))
            key=(counts,ready,mready)
            if key in failed:return None
            if max(ready[j]+remain_job[j][counts[j]] for j in range(nj))>limit:return None
            if max(mready[m]+sum(remain_machine[j][counts[j]][m] for j in range(nj)) for m in range(nm))>limit:return None
            if counts==end:return ()
            for j in range(nj):
                if counts[j]==end[j]:continue
                m,d=jobs[j][counts[j]]
                nt=max(ready[j],mready[m])+d
                if nt>limit:continue
                cc=list(counts);rr=list(ready);mm=list(mready)
                cc[j]+=1;rr[j]=nt;mm[m]=nt
                path=dfs(tuple(cc),tuple(rr),tuple(mm))
                if path is not None:return (j,)+path
            failed.add(key);return None
        path=dfs((0,)*nj,(0,)*nj,(0,)*nm)
        if path is not None:
            print("Factory makespan",limit,"nodes",totalnodes,"seconds",round(time.monotonic()-t0,2))
            return str(limit)+"|"+",".join(map(str,path))
    raise ValueError("no schedule")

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

@register("Anonymous Landmarks")
def solve_landmarks(record):
    ob=json_obs(record);ids=[r[0] for r in ob["base"]]
    base=np.array([r[1:] for r in ob["base"]],dtype=np.int64)
    plate=np.array(ob["plate"],dtype=np.int64);pset=set(map(tuple,plate.tolist()))
    answers_found=set()
    for perm in itertools.permutations(range(2)):
        for signs in itertools.product((-1,1),repeat=2):
            for scale in range(2,6):
                transformed=base[:,perm]*np.array(signs)*scale
                shifts=(plate[:,None,:]-transformed[None,:,:]).reshape(-1,2)
                counts=collections.Counter(map(tuple,shifts.tolist()))
                for shift,count in counts.items():
                    if count==22:
                        matching=[ids[i] for i,pt in enumerate(transformed+np.array(shift)) if tuple(pt) in pset]
                        answers_found.add(",".join(sorted(matching)))
    assert len(answers_found)==1
    return next(iter(answers_found))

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

@register("Alias Notebooks")
def solve_aliases(record):
    ob=json_obs(record)
    candidates=[[lab for lab,sig in ob["locations"] if sum(a!=b for a,b in zip(sig,vals))==11] for alias,vals in ob["aliases"]]
    sols=[]
    def dfs(cur,used):
        if len(cur)==len(candidates):sols.append(cur);return
        for lab in candidates[len(cur)]:
            if lab not in used:dfs(cur+[lab],used|{lab})
    dfs([],set());assert len(sols)==1
    return ",".join(sols[0])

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

@register("Single-Pass Itinerary")
def solve_itinerary(record):
    ob=json_obs(record);cost=ob["costs"];n=len(cost);allmask=(1<<n)-1
    pre=[0]*n
    for a,b in ob["precedence"]:pre[b]|=1<<a
    @functools.lru_cache(None)
    def dp(mask,cur):
        if mask==allmask:return (0,()) if cur==n-1 else (10**15,())
        ans=(10**15,())
        for j,c in enumerate(cost[cur]):
            if c is None or (mask>>j)&1 or (pre[j]&mask)!=pre[j] or (j==n-1 and mask!=allmask^(1<<j)):continue
            val,path=dp(mask|(1<<j),j)
            ans=min(ans,(c+val,(j,)+path))
        return ans
    val,path=dp(1,0)
    return str(val)+"|"+",".join(map(str,(0,)+path))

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

@register("Walking Survey")
def solve_walking(record):
    ob=json_obs(record);arr=np.array(ob["base"]);H,W=arr.shape;found=set()
    for dirs in itertools.permutations(((1,0),(0,1),(-1,0),(0,-1))):
        offsets=[(0,0)]
        for d in ob["moves"]:
            x,y=offsets[-1];dx,dy=dirs[d];offsets.append((x+dx,y+dy))
        minx=min(x for x,y in offsets);maxx=max(x for x,y in offsets)
        miny=min(y for x,y in offsets);maxy=max(y for x,y in offsets)
        for sy in range(-miny,H-maxy):
            for sx in range(-minx,W-maxx):
                wrong=0
                for (dx,dy),obs in zip(offsets,ob["observations"]):
                    wrong+=int(arr[sy+dy,sx+dx]!=obs)
                    if wrong>7:break
                if wrong==7:
                    ex,ey=offsets[-1];found.add(f"{sx},{sy}|{sx+ex},{sy+ey}")
    assert len(found)==1
    return found.pop()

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

@register("Relative Datum")
def solve_relative_datum(record):
    ctl=json_obs(record,"relative-control.json");rng=json_obs(record,"beacon-ranges.json")
    transforms={ctl["global_frame"]:(np.eye(3,dtype=np.int64),np.zeros(3,dtype=np.int64))}
    groups=collections.defaultdict(list)
    for t in ctl["ties"]:groups[t["a"],t["b"]].append(t)
    matrices=[]
    for perm in itertools.permutations(range(3)):
        for signs in itertools.product((-1,1),repeat=3):
            for scale in ctl["scales"]:
                mat=np.zeros((3,3),dtype=np.int64)
                for i in range(3):mat[i,perm[i]]=scale*signs[i]
                matrices.append(mat)
    while len(transforms)<len(ctl["frames"]):
        prior=len(transforms)
        for (a,b),ties in groups.items():
            if (a in transforms)==(b in transforms):continue
            if a in transforms:known,unknown,ka,kb=a,b,"a_local","b_local"
            else:known,unknown,ka,kb=b,a,"b_local","a_local"
            M,off=transforms[known]
            globalpts=np.array([t[ka] for t in ties])@M.T+off
            local=np.array([t[kb] for t in ties]);candidates=[]
            for mat in matrices:
                counts=collections.Counter(map(tuple,(globalpts-local@mat.T).tolist()))
                shift,cnt=counts.most_common(1)[0]
                if cnt==ctl["genuine_per_pair"]:candidates.append((mat,np.array(shift,dtype=np.int64)))
            assert len(candidates)==1
            transforms[unknown]=candidates[0]
        assert len(transforms)>prior
    badties=[]
    for t in ctl["ties"]:
        A,sa=transforms[t["a"]];B,sb=transforms[t["b"]]
        if not np.array_equal(A@np.array(t["a_local"])+sa,B@np.array(t["b_local"])+sb):badties.append(t["id"])
    sts=rng["stations"]
    xyz=np.array([transforms[s["frame"]][0]@np.array(s["local"])+transforms[s["frame"]][1] for s in sts])
    ranges=np.array([s["squared_range"] for s in sts],dtype=np.int64)
    A=np.c_[-2*xyz,np.ones(len(sts),dtype=np.int64)]
    rhs=ranges-np.sum(xyz*xyz,axis=1);found={}
    for chosen in itertools.combinations(range(len(sts)),4):
        try:v=np.linalg.solve(A[list(chosen)],rhs[list(chosen)])
        except np.linalg.LinAlgError:continue
        rounded=np.rint(v).astype(np.int64)
        if not np.allclose(v[:3],rounded[:3],atol=1e-5,rtol=0):continue
        point=rounded[:3]
        if any(not rng["bounds"][0]<=x<=rng["bounds"][1] for x in point):continue
        matches=np.sum((xyz-point)**2,axis=1)==ranges
        if int(np.sum(matches))==rng["genuine_ranges"]:
            found[tuple(point)]=matches
            break
    assert len(found)==1
    point,matches=next(iter(found.items()))
    badranges=[s["id"] for s,ok in zip(sts,matches) if not ok]
    return ",".join(map(str,point))+"|"+",".join(sorted(badties))+"|"+",".join(sorted(badranges))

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

@register("Phantom Choir: Detuned Pilot")
def solve_choir(record):
    import wave
    signals={}
    for item in obs_list(record):
        if "base64" not in item:continue
        with wave.open(io.BytesIO(base64.b64decode(item["base64"])),"rb") as w:
            fs=w.getframerate();assert w.getsampwidth()==2 and w.getnchannels()==2
            raw=np.frombuffer(w.readframes(w.getnframes()),dtype="<i2").reshape(-1,2).astype(np.float64)
        signals[item["name"]]=(raw[:,0]-raw[:,1],fs)
    card=json_obs(record,"receiver-card.json");pilot,_=signals["pilot.wav"]
    nz=np.flatnonzero(abs(pilot)>20);gap=np.flatnonzero(np.diff(nz)>20)
    begin=np.r_[nz[0],nz[gap+1]];end=np.r_[nz[gap],nz[-1]]
    durations=(end-begin+1).astype(int).tolist()
    ratios=[Fraction(int(n),d) for n,d in zip(durations,card["nominal_pilot_samples"])]
    assert len(durations)==2 and ratios[0]==ratios[1]
    signal,fs=signals["receiver.wav"];factor=float(ratios[0])
    freqs=np.array(card["low_nominal_hz"]+card["high_nominal_hz"])/factor
    ts=np.arange(len(signal))/fs
    cumul=np.c_[np.zeros(len(freqs),dtype=complex),np.cumsum(signal[None,:]*np.exp(-2j*np.pi*freqs[:,None]*ts),axis=1)]
    alpha=card["alphabet"];startlo,starthi=card["start_interval"];sync=card["sync"];candidates=[]
    for first in (0,1):
        for start in range(startlo,starthi+1):
            pos=start;score=0;decoded=""
            for i in range(len(sync)):
                L=durations[(first+i)%2]
                mags=abs(cumul[:,pos+L]-cumul[:,pos])/L
                low=int(np.argmax(mags[:4]));high=int(np.argmax(mags[4:]))
                decoded+=alpha[low*8+high]
                score+=mags[low]+mags[4+high]
                pos+=L
            if decoded==sync:candidates.append((float(score),start,first))
    for score,start,first in sorted(candidates,reverse=True):
        pos=start;decoded=""
        for i in range(len(sync)+card["payload_symbols"]+7):
            L=durations[(first+i)%2]
            if pos+L>len(signal):break
            mags=abs(cumul[:,pos+L]-cumul[:,pos])/L
            decoded+=alpha[int(np.argmax(mags[:4]))*8+int(np.argmax(mags[4:]))];pos+=L
        if len(decoded)!=len(sync)+card["payload_symbols"]+7:continue
        msg=decoded[len(sync):-7];crc=0
        for c in decoded[-7:]:crc=crc*32+alpha.index(c)
        if zlib.crc32(msg.encode())&0xffffffff==crc:
            print("Choir validated scale",ratios[0],"start",start,"durations",durations)
            return msg
    raise ValueError("No choir candidate passed CRC")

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

@register("Meridian Ash: Broken Datum")
def solve_meridian(record):
    ctl=json_obs(record,"control-points.json");rng=json_obs(record,"surveys.json")
    groups=collections.defaultdict(list)
    for t in ctl["ties"]:groups[t["frame"]].append(t)
    transforms={};badties=[]
    for frame,ties in groups.items():
        local=np.array([t["local"] for t in ties]);glob=np.array([t["global"] for t in ties]);candidates=[]
        for perm in itertools.permutations(range(2)):
            for signs in itertools.product((-1,1),repeat=2):
                for scale in ctl["scales"]:
                    M=np.zeros((2,2),dtype=np.int64)
                    for i in range(2):M[i,perm[i]]=signs[i]*scale
                    off,count=collections.Counter(map(tuple,(glob-local@M.T).tolist())).most_common(1)[0]
                    if count==ctl["valid_per_frame"]:candidates.append((M,np.array(off)))
        assert len(candidates)==1
        M,off=candidates[0];transforms[frame]=(M,off)
        for t in ties:
            if not np.array_equal(M@np.array(t["local"])+off,t["global"]):badties.append(t["id"])
    sts=rng["stations"]
    xy=np.array([transforms[s["frame"]][0]@np.array(s["local"])+transforms[s["frame"]][1] for s in sts])
    readings=np.array([s["square_range"] for s in sts],dtype=np.int64)
    A=np.c_[-2*xy,np.ones(len(sts),dtype=np.int64)];b=readings-np.sum(xy*xy,axis=1);found={}
    for sub in itertools.combinations(range(len(sts)),3):
        try:v=np.linalg.solve(A[list(sub)],b[list(sub)])
        except np.linalg.LinAlgError:continue
        point=np.rint(v[:2]).astype(np.int64)
        if not np.allclose(v[:2],point,atol=1e-5,rtol=0) or np.any(abs(point)>2048):continue
        matches=np.sum((xy-point)**2,axis=1)==readings
        if np.sum(matches)==19:found[tuple(point)]=matches;break
    assert len(found)==1
    point,matches=next(iter(found.items()))
    return ",".join(map(str,point))+"|"+",".join(sorted(badties))+"|"+",".join(sorted(s["id"] for s,ok in zip(sts,matches) if not ok))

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

def route_core(net,schedules):
    nodes=net["nodes"];index={n:i for i,n in enumerate(nodes)};adj=collections.defaultdict(list)
    for eid,src,dst,toll,duration,en,risk,color,gate in net["edges"]:
        adj[index[src]].append((eid,index[dst],toll,duration,en,risk,color,gate))
    checkpoints=[index[n] for n in net["checkpoints"]];final=len(nodes)-1;inf=10**9
    @functools.lru_cache(None)
    def lb(node,last,mask,cp,used):
        if node==final:return 0 if cp==len(checkpoints) and mask==15 and used else inf
        result=inf
        for eid,dst,toll,duration,en,risk,color,gate in adj[node]:
            if cp<len(checkpoints) and dst>checkpoints[cp]:continue
            cp2=cp+int(cp<len(checkpoints) and dst==checkpoints[cp])
            fee=net["change_fee"] if last!=-1 and color!=last else 0
            result=min(result,toll+fee+lb(dst,color,mask|(1<<color),cp2,used))
            if not used and cp>=1 and color==net["permit_color"]:
                result=min(result,max(0,toll-net["permit_discount"])+fee+lb(dst,color,mask|(1<<color),cp2,True))
        return result
    heap=[(lb(0,-1,0,0,False),0,0,(nodes[0],),"",0,0,-1,0,0,False)]
    best=None;visited={}
    while heap:
        lower,cost,at,path,vid,en,risk,last,mask,cp,used=heapq.heappop(heap)
        if best is not None and lower>best[0]:break
        node=index[path[-1]];state=(node,at,en,risk,last,mask,cp,used);value=(cost,path,vid)
        if state in visited and visited[state]<value:continue
        if node==final:
            if cp==len(checkpoints) and mask==15 and used:
                candidate=(cost,at,path,vid)
                if best is None or candidate<best:best=candidate
            continue
        for eid,dst,toll,duration,einc,rinc,color,gate in adj[node]:
            if cp<len(checkpoints) and dst>checkpoints[cp]:continue
            en2=en+einc;risk2=risk+rinc
            if en2>net["energy"] or risk2>net["risk"]:continue
            p,a,s=schedules[gate];phase=(at-a)%p;dep=at+(p-phase if phase>=s else 0);at2=dep+duration
            if at2>net["deadline"]:continue
            cp2=cp+int(cp<len(checkpoints) and dst==checkpoints[cp]);mask2=mask|(1<<color);path2=path+(nodes[dst],)
            fee=net["change_fee"] if last!=-1 and color!=last else 0;options=[(toll,used,vid)]
            if not used and cp>=1 and color==net["permit_color"]:options.append((max(0,toll-net["permit_discount"]),True,eid))
            for pay,used2,vid2 in options:
                cost2=cost+pay+fee;lower2=cost2+lb(dst,color,mask2,cp2,used2)
                if lower2>=inf or (best is not None and lower2>best[0]):continue
                state2=(dst,at2,en2,risk2,color,mask2,cp2,used2);value2=(cost2,path2,vid2)
                if state2 in visited and visited[state2]<=value2:continue
                visited[state2]=value2
                heapq.heappush(heap,(lower2,cost2,at2,path2,vid2,en2,risk2,color,mask2,cp2,used2))
    assert best is not None
    cost,arrival,path,vid=best
    return ">".join(path)+f"|{vid}|{cost}|{arrival}"

@register("Violet Transit: Curfew Network")
def solve_violet(record):
    ob=json_obs(record);net=dict(ob);schedules={e[0]:tuple(e[-3:]) for e in ob["edges"]}
    net["edges"]=[e[:8]+[e[0]] for e in ob["edges"]]
    return route_core(net,schedules)

@register("Spectrum Card")
def solve_spectrum(record):
    import wave
    card=json_obs(record);signals={}
    for item in obs_list(record):
        if "base64" not in item:continue
        with wave.open(io.BytesIO(base64.b64decode(item["base64"])),"rb") as w:
            assert w.getnchannels()==1 and w.getsampwidth()==2
            signals[item["name"]]=(np.frombuffer(w.readframes(w.getnframes()),dtype="<i2").astype(np.float64),w.getframerate())
    train,fs=signals["training.wav"];N=len(card["training_symbols"]);assert len(train)%N==0
    duration=len(train)//N;factor=duration/card["nominal_training_samples"]
    nominal=card["nominal_frequency_candidates"];freqs=np.array(nominal)/factor
    t=np.arange(duration)/fs;basis=np.exp(-2j*np.pi*freqs[:,None]*t);mapping={}
    for i,c in enumerate(card["training_symbols"]):
        mags=abs(basis@train[i*duration:(i+1)*duration])
        pair=tuple(sorted(np.argsort(mags)[-2:].tolist()));mapping[pair]=c
    assert len(mapping)==32
    signal,fs=signals["recording.wav"];t=np.arange(len(signal))/fs
    cumul=np.c_[np.zeros(len(freqs),dtype=complex),np.cumsum(signal[None,:]*np.exp(-2j*np.pi*freqs[:,None]*t),axis=1)]
    options=[]
    for delta in card["actual_duration_delta_candidates"]:
        # Training provides the short duration; the second is longer by delta.
        durations=(duration,duration+delta)
        for first in (0,1):
            for start in range(card["start_interval"][0],card["start_interval"][1]+1):
                pos=start;score=0;decoded=""
                for i in range(len(card["sync"])):
                    L=durations[(i+first)%2]
                    mags=abs(cumul[:,pos+L]-cumul[:,pos])/L;pair=tuple(sorted(np.argsort(mags)[-2:].tolist()))
                    c=mapping.get(pair,"?")
                    if c!=card["sync"][i]:break
                    decoded+=c;score+=sum(mags[list(pair)]);pos+=L
                if decoded==card["sync"]:options.append((float(score),start,first,durations))
    for score,start,first,durations in sorted(options,reverse=True):
        decoded="";pos=start
        for i in range(len(card["sync"])+card["payload_symbols"]+7):
            L=durations[(i+first)%2]
            if pos+L>len(signal):break
            mags=abs(cumul[:,pos+L]-cumul[:,pos])/L;pair=tuple(sorted(np.argsort(mags)[-2:].tolist()))
            decoded+=mapping.get(pair,"?");pos+=L
        if "?" in decoded or len(decoded)!=len(card["sync"])+card["payload_symbols"]+7:continue
        msg=decoded[len(card["sync"]):-7];crc=0
        for c in decoded[-7:]:crc=crc*32+card["alphabet"].index(c)
        if crc!=zlib.crc32(msg.encode())&0xffffffff:continue
        inverse={c:f"{nominal[pair[0]]}/{nominal[pair[1]]}" for pair,c in mapping.items()}
        print("Spectrum scale",factor,"start",start,"durations",durations)
        return msg+"|"+",".join(inverse[c] for c in card["alphabet"])
    raise ValueError("No spectrum CRC candidate")

@register("Drift Register")
def solve_drift_register(record):
    ob=json_obs(record);groups=collections.defaultdict(list);cal={}
    for r in ob["calibration"]:groups[r["device"]].append(r)
    for dev,probes in groups.items():
        matches=[]
        for gain in ob["gain_options"]:
            for period in range(ob["step_period_bounds"][0],ob["step_period_bounds"][1]+1):
                bias,count=collections.Counter(r["raw"]-gain*r["reference"]-r["reference"]//period for r in probes).most_common(1)[0]
                if count==len(probes)-ob["bad_per_device"] and ob["bias_bounds"][0]<=bias<=ob["bias_bounds"][1]:
                    matches.append((gain,bias,period))
        assert len(matches)==1
        cal[dev]=matches[0]
    events=[]
    for r in ob["events"]:
        gain,bias,period=cal[r["device"]];y=r["raw"]-bias
        t0=y*period//(gain*period+1);candidates=[t for t in range(max(0,t0-2),t0+3) if gain*t+t//period==y]
        assert len(candidates)==1
        events.append((candidates[0],r["id"]))
    assert len({t for t,s in events})==len(events)
    return ",".join(s for t,s in sorted(events))+"|"+";".join(f"{d}:{g},{b},{p}" for d,(g,b,p) in sorted(cal.items()))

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

@register("Red Dispatch: Shared Rig")
def solve_dispatch(record):
    from scipy.optimize import milp,Bounds,LinearConstraint
    from scipy.sparse import csc_matrix
    ob=json_obs(record);jobs=ob["jobs"];crews=ob["crews"];N=len(jobs);C=len(crews);candidates=[]
    horizon=max(j["latest_finish"] for j in jobs)
    for c,crew in enumerate(crews):
        for i,first in enumerate(jobs):
            if ob["fees"][c][i] is None:continue
            s=max(first["earliest"],crew["ready"]+ob["initial_travel"][c][i]);f=s+first["duration"]
            if f>first["latest_finish"]:continue
            for j,second in enumerate(jobs):
                if j==i or ob["fees"][c][j] is None:continue
                ss=max(second["earliest"],f+ob["transfer_time"][i][j]);ff=ss+second["duration"]
                if ff>second["latest_finish"]:continue
                rig=[]
                if first["equipment"]:rig.extend(range(s,f))
                if second["equipment"]:rig.extend(range(ss,ff))
                cost=ob["fees"][c][i]+ob["fees"][c][j]+ob["transfer_fee"][i][j]+ob["initial_travel"][c][i]*ob["travel_charge"]
                candidates.append((c,i,j,cost,rig))
    K=len(candidates);A=np.zeros((C+N+horizon,K));costs=np.array([r[3] for r in candidates],dtype=float)
    for ix,(c,i,j,cost,rig) in enumerate(candidates):
        A[c,ix]=A[C+i,ix]=A[C+j,ix]=1
        for t in rig:A[C+N+t,ix]=1
    lb=np.r_[np.ones(C+N),np.zeros(horizon)];ub=np.ones(C+N+horizon)
    constraints=[LinearConstraint(csc_matrix(A),lb,ub)]
    lower=np.zeros(K);upper=np.ones(K);integrality=np.ones(K)
    options={"time_limit":25.0,"mip_rel_gap":0.0}
    res=milp(costs,integrality=integrality,bounds=Bounds(lower,upper),constraints=constraints,options=options)
    assert res.success,res.message
    optimum=round(res.fun)
    constraints.append(LinearConstraint(csc_matrix(costs[None,:]),optimum,optimum))
    chosen=[]
    for c in range(C):
        objective=np.array([i*N+j if cc==c else 0 for cc,i,j,cost,rig in candidates],dtype=float)
        rr=milp(objective,integrality=integrality,bounds=Bounds(lower,upper),constraints=constraints,options=options)
        assert rr.success,rr.message
        picks=[i for i,r in enumerate(candidates) if r[0]==c and rr.x[i]>.5];assert len(picks)==1
        pick=picks[0];lower[pick]=upper[pick]=1;chosen.append(candidates[pick])
    assert sum(r[3] for r in chosen)==optimum
    return "|".join(f"{crews[c]['id']}:{jobs[i]['id']}>{jobs[j]['id']}" for c,i,j,co,rig in chosen)+"|"+str(optimum)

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

@register("Directory Rollback")
def solve_rollback(record):
    ob=json_obs(record);data={k:bytes.fromhex(v) for k,v in ob["initial"].items()};snapshots={}
    for entry in sorted(ob["journal"]):
        seq,op,*args=entry
        if op=="checkpoint":snapshots[args[0]]=data.copy()
        elif op=="rollback":data=snapshots[args[0]].copy()
        elif op=="rename":
            src,dst=args;data[dst]=data.pop(src)
        elif op=="xor":
            name,offset,hexx=args;raw=bytearray(data[name]);mask=bytes.fromhex(hexx)
            for i,b in enumerate(mask):raw[offset+i]^=b
            data[name]=bytes(raw)
        else:raise ValueError(op)
    return data[ob["target"]].hex()

@register("State Bus")
def solve_state_bus(record):
    ob=json_obs(record);mapping={(s,y):(x,t) for s,x,y,t in ob["probes"]};state=0;out=[]
    for y in ob["target"]:
        x,state=mapping[state,y];out.append(str(x))
    return "".join(out)

@register("Copper Ledger: Split Settlement")
def solve_copper_ledger(record):
    bal=json_obs(record,"balances.json");clear=json_obs(record,"clearing.json");merchant=json_obs(record,"merchant.json")
    def dedupe(items):
        unique={}
        for r in items:
            assert r["id"] not in unique or unique[r["id"]]==r
            unique[r["id"]]=r
        return unique
    calibration=collections.defaultdict(list)
    for c in clear["clock_calibration"]:calibration[c["terminal"]].append(c["raw"]-c["trusted"])
    offsets={}
    for term,diffs in calibration.items():
        off,count=collections.Counter(diffs).most_common(1)[0];assert count==5;offsets[term]=off
    def convert(amount,rate):
        n,d=clear["rates"][rate];return (2*n*amount+d)//(2*d)
    payments=dedupe(merchant["events"]);credits=dedupe(clear["credits"]);refunds=dedupe(merchant["refunds"])
    pg=collections.defaultdict(list);cg=collections.defaultdict(list)
    for r in payments.values():pg[r["terminal"],r["auth"],r["rate"],convert(r["minor"],r["rate"])].append(r)
    for r in credits.values():cg[r["terminal"],r["auth"],r["rate"],r["settled_minor"]].append(r)
    assert pg.keys()==cg.keys()
    destinations={};computed=bal["opening"].copy()
    for key,pr in pg.items():
        pr=sorted(pr,key=lambda r:(r["time"],r["id"]));cr=sorted(cg[key],key=lambda r:(r["raw_time"]-offsets[r["terminal"]],r["id"]))
        assert len(pr)==len(cr)
        for p,c in zip(pr,cr):
            assert c["raw_time"]-offsets[c["terminal"]]-p["time"] in (0,1)
            destinations[p["id"]]=c["destination"]
            computed[p["source"]]-=p["minor"];computed[c["destination"]]+=c["settled_minor"]
    for r in refunds.values():
        p=payments[r["payment"]];dest=destinations[p["id"]]
        computed[p["source"]]+=r["minor"];computed[dest]-=convert(r["minor"],p["rate"])
    wrong=[(a,reported-computed[a]) for a,reported in bal["reported_close"].items() if reported!=computed[a]]
    assert len(wrong)==11
    print("Ledger unique payments",len(payments),"refunds",len(refunds))
    return ",".join(f"{a}:{v}" for a,v in sorted(wrong))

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

@register("Anisotropic Survey")
def solve_anisotropic(record):
    ob=json_obs(record);base=ob["base"];pts=np.array([[x,y] for label,x,y in base]);observed=np.array(ob["unlabelled"]);found=set()
    for swap in (False,True):
        canonical=pts[:,::-1] if swap else pts
        for sx,sy in itertools.product(range(2,7),repeat=2):
            scaled=canonical*np.array([sx,sy])
            shifts=collections.Counter(tuple(p-q) for p in observed for q in scaled)
            off,count=shifts.most_common(1)[0]
            if count!=23:continue
            seen=set(map(tuple,observed.tolist()));labels=sorted(label for (label,x,y),point in zip(base,scaled) if tuple(point+off) in seen)
            if len(labels)==23:found.add(",".join(labels))
    assert len(found)==1
    return found.pop()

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


@register("Masked Parity Volume")
def solve_masked_parity_volume(record):
    ob=json_obs(record)
    probes=ob["probes"]
    n=len(probes[0][0])
    mapping=[]
    masks=[]
    for j in range(n):
        choices=[]
        for i in range(n):
            votes=collections.Counter(source[i]^exported[j] for source,exported in probes)
            mask,support=votes.most_common(1)[0]
            choices.append((support,i,mask))
        choices.sort(reverse=True)
        assert choices[0][0]>choices[1][0],("ambiguous parity bus",j)
        _,i,mask=choices[0]
        mapping.append(i);masks.append(mask)
    assert sorted(mapping)==list(range(n))
    faults=[sum((source[mapping[j]]^masks[j])!=exported[j] for j in range(n))
            for source,exported in probes]
    assert sum(faults)==5 and all(v in (0,1) for v in faults)
    result=bytearray()
    for row in ob["target"]:
        canonical=[None]*n
        for j,v in enumerate(row):
            if v is not None:canonical[mapping[j]]=v^masks[j]
        assert canonical.count(None)==1
        index=canonical.index(None)
        parity=0
        for v in canonical:
            if v is not None:parity^=v
        canonical[index]=parity
        assert functools.reduce(lambda a,b:a^b,canonical)==0
        result.extend(canonical[:-1])
    answer=result.decode("ascii")
    assert hashlib.sha256(result).hexdigest()==ob["answer_sha256"]
    return answer


@register("Redundant Delta Log")
def solve_redundant_delta_log(record):
    ob=json_obs(record)
    groups=collections.defaultdict(list)
    for sequence,key,previous,stored,checksum in ob["rows"]:
        groups[sequence].append((key,previous,stored,checksum))
    result=bytearray()
    for sequence,rows in sorted(groups.items()):
        key,previous,_,checksum=rows[0]
        assert len(rows)==5 and all((k,p,c)==(key,previous,checksum) for k,p,_,c in rows)
        votes=[collections.Counter(row[2][i] for row in rows) for i in range(8)]
        def decode(stored):
            out=bytearray();last=previous
            for value in stored:
                last=value^last^key
                out.append(last)
            return bytes(out)
        candidates=[]
        for stored in itertools.product(*(sorted(v) for v in votes)):
            if any(sum(a!=b for a,b in zip(stored,row[2]))>2 for row in rows):
                continue
            plain=decode(stored)
            if zlib.crc32(plain)==checksum:candidates.append(plain)
        assert len(candidates)==1,("delta log candidate count",sequence,len(candidates))
        result.extend(candidates[0])
    assert sorted(groups)==list(range(len(groups)))
    assert hashlib.sha256(result).hexdigest()==ob["answer_sha256"]
    return result.decode("ascii")


@register("The Twelve Notices")
def solve_twelve_notices(record):
    ob=json_obs(record);p=10007
    calibration=collections.defaultdict(list)
    for clock,global_tick,local in ob["calibration"]:
        calibration[clock].append((global_tick,local))
    models={};faults=0
    for clock,rows in calibration.items():
        candidates=[]
        for gain in range(2,8):
            votes=collections.Counter((local-gain*t)%p for t,local in rows)
            for bias,support in votes.items():candidates.append((support,gain,bias))
        candidates.sort(reverse=True)
        assert candidates[0][0]>candidates[1][0]
        support,gain,bias=candidates[0]
        models[clock]=gain,bias
        faults+=len(rows)-support
    assert faults==10
    observations=collections.defaultdict(list)
    for clock,name,local in ob["logs"]:
        gain,bias=models[clock]
        tick=(local-bias)*pow(gain,-1,p)%p
        assert 1000<=tick<=4000
        observations[name].append((clock,tick))
    events=[]
    for name,items in observations.items():
        assert len({clock for clock,tick in items})>=2
        ticks={tick for clock,tick in items}
        assert len(ticks)==1
        events.append((ticks.pop(),name))
    assert len({t for t,name in events})==len(events)
    answer=",".join(name for tick,name in sorted(events))
    assert hashlib.sha256(answer.encode()).hexdigest()==ob["answer_sha256"]
    return answer


@register("Anonymous Erasure Rows")
def solve_anonymous_erasure_rows(record):
    ob=json_obs(record);p=ob["p"]
    lanes=dict(ob["lane_calibration"])
    assert len(lanes)==9 and len(set(lanes.values()))==9
    groups=collections.defaultdict(list)
    for stripe,lane,value in ob["packets"]:
        groups[stripe].append((lanes[lane],value))
    output=bytearray()
    for stripe,rows in sorted(groups.items()):
        assert len(rows)==7 and len({x for x,y in rows})==7
        matrix=[[pow(x,k,p) for k in range(6)] for x,y in rows]
        coeff=modular_solve(matrix,[y for x,y in rows],p)
        assert all(sum(c*v for c,v in zip(coeff,row))%p==y
                   for row,(_,y) in zip(matrix,rows))
        assert all(0<=v<128 for v in coeff)
        output.extend(coeff)
    assert sorted(groups)==list(range(len(groups)))
    assert hashlib.sha256(output).hexdigest()==ob["answer_sha256"]
    return output.decode("ascii")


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


@register("Carved Record Trail")
def solve_carved_record_trail(record):
    ob=json_obs(record)
    image=base64.b64decode(ob["image"])
    marker=bytes.fromhex("9d5352")
    blocks={}
    pos=0
    while True:
        pos=image.find(marker,pos)
        if pos<0:break
        start=pos+3
        if start+23>len(image):
            pos+=1;continue
        seq=int.from_bytes(image[start:start+2],"big")
        parent=image[start+6:start+22]
        size=image[start+22]
        end=start+23+size
        if end+20<=len(image):
            digest=image[end:end+16]
            checksum=int.from_bytes(image[end+16:end+20],"big")
            if (hashlib.sha256(image[start:end]).digest()[:16]==digest and
                    zlib.crc32(image[start:end+16])==checksum):
                value=(seq,parent,image[start+23:end])
                assert digest not in blocks or blocks[digest]==value
                blocks[digest]=value
        pos+=1
    tip=bytes.fromhex(ob["terminal"]);chain=[];seen=set()
    while tip!=bytes(16):
        assert tip in blocks and tip not in seen
        seen.add(tip)
        block=blocks[tip];chain.append(block);tip=block[1]
    chain.reverse()
    assert [b[0] for b in chain]==list(range(len(chain)))
    payload=b"".join(b[2] for b in chain)
    assert hashlib.sha256(payload).hexdigest()==ob["answer_sha256"]
    return payload.decode("ascii")


@register("Fragment Pool")
def solve_fragment_pool(record):
    ob=json_obs(record)
    frames=collections.defaultdict(lambda:collections.defaultdict(set))
    for value in ob["pages"]:
        page=bytes.fromhex(value)
        if len(page)<10 or zlib.crc32(page[:-4])!=int.from_bytes(page[-4:],"little"):
            continue
        ident,part,count=struct.unpack("<IBB",page[:6])
        if not 0<=part<count:continue
        frames[ident,count][part].add(page[6:-4])
    valid={}
    for (ident,count),parts in frames.items():
        if set(parts)!=set(range(count)):continue
        for fragments in itertools.product(*(sorted(parts[i]) for i in range(count))):
            frame=b"".join(fragments)
            if len(frame)!=38:continue
            if zlib.crc32(frame[:-4])!=int.from_bytes(frame[-4:],"little"):continue
            digest=frame[22:34]
            if hashlib.blake2s(frame[:22],digest_size=12).digest()!=digest:continue
            value=(int.from_bytes(frame[:2],"little"),frame[2:14],frame[14:22])
            assert digest not in valid or valid[digest]==value
            valid[digest]=value
    tip=bytes.fromhex(ob["terminal"]);chain=[];seen=set()
    while tip!=bytes(12):
        assert tip not in seen and tip in valid
        seen.add(tip)
        value=valid[tip];chain.append(value);tip=value[1]
    chain.reverse()
    assert [v[0] for v in chain]==list(range(len(chain)))
    payload=b"".join(v[2] for v in chain)
    assert hashlib.sha256(payload).hexdigest()==ob["answer_sha256"]
    return payload.decode("ascii")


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

# --- ASHN2 / PLV4 disk transport and orchestration -----------------------------

SECTOR_SIZE = 512

def require(condition, message):
    if not condition:
        raise ValueError(message)

def strict_inflate(data):
    decoder = zlib.decompressobj()
    result = decoder.decompress(data) + decoder.flush()
    require(decoder.eof and not decoder.unused_data and not decoder.unconsumed_tail,
            "Invalid or non-exhausted zlib stream")
    return result

def valid_crc(record, length):
    return (len(record) >= length + 4 and
            zlib.crc32(record[:length]) ==
            int.from_bytes(record[length:length+4], "big"))

def hexable(value):
    if isinstance(value, bytes):
        return value.hex()
    if isinstance(value, dict):
        return {str(k): hexable(v) for k, v in value.items()}
    if isinstance(value, (list, tuple)):
        return [hexable(v) for v in value]
    return value

def write_json(path, value):
    Path(path).write_text(json.dumps(hexable(value), indent=2) + "\n",
                          encoding="utf-8")

def recover_image(path):
    raw = Path(path).read_bytes()
    require(raw[:6] == b"ASHN2\0", "Missing ASHN2 header")
    require(len(raw) % SECTOR_SIZE == 0, "Partial disk sector")
    sectors = [raw[n:n+SECTOR_SIZE] for n in range(0, len(raw), SECTOR_SIZE)]
    anchor = raw[6:38]
    clocks, headers, fragments = [], [], []
    counts = collections.Counter()
    bad = collections.defaultdict(list)
    positions = []
    pieces = collections.defaultdict(dict)
    totals = {}
    for index, s in enumerate(sectors):
        tag = s[:4]
        if tag in (b"CLK2", b"HIX2", b"PLF2"):
            counts[tag.decode() + "_seen"] += 1
            length = {b"CLK2":13, b"HIX2":82, b"PLF2":25}[tag]
            if not valid_crc(s, length):
                bad[tag.decode()].append(index)
                continue
            counts[tag.decode() + "_valid_crc"] += 1
            if tag == b"CLK2":
                medium, reference, local = struct.unpack(">BII", s[4:13])
                clocks.append({"sector":index, "medium":medium,
                               "reference":reference, "local":local})
            elif tag == b"HIX2":
                seq, tick = struct.unpack(">HI", s[4:10])
                headers.append({"sector":index, "seq":seq, "tick":tick,
                                "id":s[10:18], "prev":s[18:50],
                                "sha":s[50:82]})
            else:
                medium, local = struct.unpack(">BI", s[4:9])
                fragments.append({"sector":index, "medium":medium,
                                  "local":local, "fragment":s[9:25]})
        elif tag == b"PLV4":
            positions.append(index * SECTOR_SIZE)
        elif tag == b"PLX4":
            counts["PLX4_seen"] += 1
            seq, part, total, size = struct.unpack(">4H", s[4:12])
            if (size > SECTOR_SIZE-16 or not total or part >= total or seq < 1
                    or not valid_crc(s, 12+size)):
                bad["PLX4"].append(index)
                continue
            counts["PLX4_valid_crc"] += 1
            if seq in totals:
                require(totals[seq] == total, "Conflicting archive part counts")
            totals[seq] = total
            item = s[12:12+size]
            if part in pieces[seq]:
                require(pieces[seq][part] == item, "Conflicting valid archive part")
                counts["PLX4_duplicate"] += 1
            pieces[seq][part] = item

    require({c["medium"] for c in clocks} == {0,1}, "Expected two clocks")
    offsets, calibration = {}, {}
    for medium in (0,1):
        cc = [c for c in clocks if c["medium"] == medium]
        freq = collections.Counter(c["local"]-c["reference"] for c in cc)
        ranking = freq.most_common()
        require(len(ranking) == 1 or ranking[0][1] > ranking[1][1],
                "Ambiguous clock calibration")
        offsets[medium] = ranking[0][0]
        calibration[medium] = {"offset":ranking[0][0],
                               "support":ranking[0][1], "records":len(cc),
                               "rejected_sectors":[c["sector"] for c in cc
                                   if c["local"]-c["reference"] != ranking[0][0]]}

    ticks = sorted({h["tick"] for h in headers})
    by_tick = collections.defaultdict(lambda: collections.defaultdict(list))
    for f in fragments:
        corrected = f["local"] - offsets[f["medium"]]
        distances = sorted((abs(t-corrected),t) for t in ticks)
        require(len(distances) == 1 or distances[0][0] < distances[1][0],
                "Ambiguous nearest reference tick")
        by_tick[distances[0][1]][f["medium"]].append(f)

    verified = []
    for header in headers:
        hh = by_tick[header["tick"]]
        prefix = (struct.pack(">HI", header["seq"], header["tick"])
                  + header["id"] + header["prev"])
        for left in hh.get(0, []):
            for right in hh.get(1, []):
                payload = bytes(a ^ b for a, b in
                                zip(left["fragment"] + right["fragment"],
                                    header["prev"]))
                if hashlib.sha256(prefix + payload).digest() == header["sha"]:
                    verified.append(dict(header, payload=payload,
                        a_sector=left["sector"], b_sector=right["sector"],
                        a_skew=left["local"]-offsets[0]-header["tick"],
                        b_skew=right["local"]-offsets[1]-header["tick"]))
    lookup = collections.defaultdict(list)
    for record in verified:
        lookup[record["sha"]].append(record)
    chain = []
    tip = anchor
    visited = set()
    while tip != bytes(32):
        require(tip not in visited, "Cycle in authenticated record chain")
        visited.add(tip)
        require(len(lookup[tip]) == 1, "Missing or ambiguous chain predecessor")
        record = lookup[tip][0]
        chain.append(record)
        tip = record["prev"]
    chain.reverse()
    require([h["seq"] for h in chain] == list(range(len(chain))),
            "Sequence gap in anchored chain")
    blocks = {}
    for record in chain:
        payload = record["payload"]
        if payload[:1] == b"N":
            continue
        require(payload[:1] == b"D", "Unknown anchored payload type")
        index, size = payload[1:3]
        require(size <= len(payload)-3 and index not in blocks,
                "Invalid or duplicate dispatch part")
        blocks[index] = payload[3:3+size]
    require(set(blocks) == set(range(len(blocks))), "Dispatch fragment gap")
    compressed_dispatch = b"".join(blocks[i] for i in range(len(blocks)))
    dispatch = strict_inflate(compressed_dispatch).decode("utf-8")

    require(len(positions) == 1, "Expected one PLV4 descriptor")
    pos = positions[0]
    length = int.from_bytes(raw[pos+4:pos+6], "big")
    require(pos+6+length <= len(raw), "Truncated archive descriptor")
    control = json.loads(raw[pos+6:pos+6+length].decode("utf-8"))
    count = control["count"]
    require(set(pieces) == set(range(1,count+1)), "Missing archive sequence")
    archives = {}
    for seq in range(1,count+1):
        require(set(pieces[seq]) == set(range(totals[seq])),
                f"Missing pieces in archive {seq}")
        archives[seq] = b"".join(pieces[seq][i] for i in range(totals[seq]))

    audit = {"input_sha256":hashlib.sha256(raw).hexdigest(),
             "input_bytes":len(raw), "sectors":len(sectors),
             "counts":dict(counts), "bad_crc_sectors":dict(bad),
             "calibration":calibration, "terminal_anchor":anchor,
             "verified_headers":len(verified), "anchored_records":len(chain),
             "maximum_fragment_jitter":max(abs(v[k]) for v in verified
                                           for k in ("a_skew","b_skew")),
             "dispatch_part_sizes":[len(blocks[i]) for i in range(len(blocks))],
             "dispatch_compressed":compressed_dispatch,
             "dispatch":dispatch, "descriptor_offset":pos,
             "descriptor_length":length,
             "archive_ciphertext_sizes":{k:len(v) for k,v in archives.items()}}
    return control, archives, dispatch, audit, chain

def decode_archive(enc, sequence, domain, previous):
    seed = (domain.encode("ascii") + sequence.to_bytes(4, "big")
            + previous.encode("utf-8"))
    stream = hashlib.shake_256(seed).digest(len(enc))
    return strict_inflate(bytes(a ^ b for a, b in zip(enc, stream)))

def parse_folio(data):
    require(data[:4] == b"PLR4", "Missing PLR4 magic")
    records = []
    pos = 4
    while pos < len(data):
        require(pos+8 <= len(data), "Truncated folio record header")
        header_length, file_count = struct.unpack_from(">II", data, pos)
        pos += 8
        require(pos+header_length <= len(data), "Truncated JSON record")
        header = json.loads(data[pos:pos+header_length].decode("utf-8"))
        pos += header_length
        require("record" in header and "specification" in header,
                "Missing record description")
        files = {}
        for _ in range(file_count):
            require(pos+6 <= len(data), "Truncated file header")
            name_length, size = struct.unpack_from(">HI", data, pos)
            pos += 6
            require(pos+name_length+size <= len(data), "Truncated embedded file")
            name = data[pos:pos+name_length].decode("utf-8")
            pos += name_length
            require(name not in files, "Duplicate embedded filename")
            files[name] = data[pos:pos+size]
            pos += size
        records.append((header, files))
    require(pos == len(data) and records, "Invalid empty or overrun folio")
    return records

def engine_record(header, files, index):
    observations = []
    for name, data in files.items():
        item = {"name":name}
        if name.endswith(".json"):
            item["json"] = json.loads(data)
        else:
            item["base64"] = base64.b64encode(data).decode("ascii")
        observations.append(item)
    return {"record":str(index), "name":header["record"],
            "specification":header["specification"],
            "observations":json.dumps(observations)}

def save_record(directory, header, files):
    directory.mkdir(parents=True, exist_ok=True)
    write_json(directory / "record.json", header)
    for name, data in files.items():
        # Never allow an embedded path to leave the evidence directory.
        rel = Path(name)
        require(not rel.is_absolute() and ".." not in rel.parts
                and "\\" not in name and ":" not in name,
                "Unsafe embedded file path")
        target = directory / rel
        target.parent.mkdir(parents=True, exist_ok=True)
        target.write_bytes(data)

def solve_all(input_path, out_dir):
    if not __debug__:
        raise RuntimeError("Run without -O: assertions validate puzzle constraints")
    control, archives, previous, disk_audit, chain = recover_image(input_path)
    out = Path(out_dir)
    out.mkdir(parents=True, exist_ok=True)
    write_json(out/"disk_audit.json", disk_audit)
    write_json(out/"sector_chain.json", chain)
    write_json(out/"archive_descriptor.json", control)
    (out/"dispatch.txt").write_text(previous, encoding="utf-8")
    answers, audit, index = {}, [], []
    for sequence in range(1, control["count"]+1):
        start = time.monotonic()
        plain = decode_archive(archives[sequence], sequence, control["domain"], previous)
        entry = {"sequence":sequence, "bytes":len(plain),
                 "sha256":hashlib.sha256(plain).hexdigest()}
        if sequence == control["count"]:
            flag = plain.decode("utf-8")
            require(re.fullmatch(r"BYPASS_CTF\{[^{}\r\n]+\}", flag) is not None,
                    "Terminal archive is not a flag")
            (out/"flag.txt").write_bytes(plain)
        else:
            folder = out/f"archive_{sequence:02d}"
            folder.mkdir(exist_ok=True)
            (folder/"folio.plr4").write_bytes(plain)
            records = parse_folio(plain)
            aa = []
            for number, (header, files) in enumerate(records, 1):
                name = header["record"]
                print(f"Archive {sequence:02d}/{control['count']}: {name}",
                      file=sys.stderr, flush=True)
                save_record(folder/f"record_{number:02d}", header, files)
                record = engine_record(header, files, number)
                require(name in solver_functions, f"Unsupported puzzle: {name}")
                t = time.monotonic()
                with contextlib.redirect_stdout(sys.stderr):
                    answer = solve_record(record)
                require(isinstance(answer, str), "Canonical answer must be text")
                aa.append(answer)
                ah = []
                for ob in obs_list(record):
                    if isinstance(ob.get("json"), dict) and "answer_sha256" in ob["json"]:
                        expected = ob["json"]["answer_sha256"]
                        require(hashlib.sha256(answer.encode()).hexdigest() == expected,
                                "Canonical answer hash mismatch")
                        ah.append(expected)
                index.append({"sequence":sequence, "record":number,
                    "name":name, "specification":header["specification"],
                    "function":solver_functions[name].__name__,
                    "files":[{"name":n,"bytes":len(b),
                              "sha256":hashlib.sha256(b).hexdigest()}
                             for n,b in files.items()],
                    "answer":answer, "answer_sha256":hashlib.sha256(answer.encode()).hexdigest(),
                    "supplied_answer_hashes":ah,
                    "seconds":round(time.monotonic()-t,6)})
            answers[str(sequence)] = aa
            previous = "\n".join(aa)
            entry["puzzles"] = [h["record"] for h,_ in records]
        entry["seconds"] = round(time.monotonic()-start,6)
        audit.append(entry)
        write_json(out/"answers.json", answers)
        write_json(out/"record_index.json", index)
        write_json(out/"archive_audit.json", audit)
    return flag

def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("image", type=Path)
    parser.add_argument("--out", type=Path, default=Path("recovered"))
    args = parser.parse_args()
    try:
        print(solve_all(args.image, args.out))
    except Exception as exc:
        parser.exit(1, f"Solver failed: {type(exc).__name__}: {exc}\n")

if __name__ == "__main__":
    main()
```

## Appendix B — independent transport/replay verifier

Save the following source as `verify_ashen_testament.py`. This verifier consumes
the recovered answers; it does not perform the mathematical solves.

```python
#!/usr/bin/env python3
"""Replay Ashen Testament independently from a disk image and answer transcript.

This verifier does not solve the 108 mathematical records. It independently
reconstructs the transport, then uses a supplied answers.json to decrypt every
archive. It validates all embedded answer_sha256 values and an optional audit.
Only Python's standard library is required. Recovered files are never executed.
"""
import argparse
import collections
import hashlib
import itertools
import json
from pathlib import Path
import re
import struct
import zlib


def check(condition, message):
    if not condition:
        raise ValueError(message)


def inflate(raw):
    obj = zlib.decompressobj()
    data = obj.decompress(raw) + obj.flush()
    check(obj.eof and not obj.unused_data and not obj.unconsumed_tail,
          "Compressed stream did not end cleanly")
    return data


def crc(record, size):
    return zlib.crc32(record[:size]) == int.from_bytes(record[size:size + 4], "big")


def transport(image):
    data = Path(image).read_bytes()
    check(data.startswith(b"ASHN2\x00") and len(data) % 512 == 0, "Not an ASHN2 image")
    anchor = data[6:38]
    clocks = collections.defaultdict(list)
    headers, fragments, desc_at = [], [], []
    parts = collections.defaultdict(dict)
    totals = {}
    bad = collections.Counter()
    for offset in range(0, len(data), 512):
        s = data[offset:offset + 512]
        magic = s[:4]
        if magic == b"CLK2":
            if crc(s, 13):
                medium, ref, local = struct.unpack(">BII", s[4:13])
                clocks[medium].append(local - ref)
            else:
                bad["CLK2"] += 1
        elif magic == b"HIX2":
            if crc(s, 82):
                seq, tick = struct.unpack(">HI", s[4:10])
                headers.append((seq, tick, s[10:18], s[18:50], s[50:82]))
            else:
                bad["HIX2"] += 1
        elif magic == b"PLF2":
            if crc(s, 25):
                medium, local = struct.unpack(">BI", s[4:9])
                fragments.append((medium, local, s[9:25]))
            else:
                bad["PLF2"] += 1
        elif magic == b"PLV4":
            desc_at.append(offset)
        elif magic == b"PLX4":
            seq, part, count, size = struct.unpack(">HHHH", s[4:12])
            if not (size <= 496 and count and part < count and seq >= 1 and crc(s, 12 + size)):
                bad["PLX4"] += 1
                continue
            check(seq not in totals or totals[seq] == count, "Conflicting part counts")
            totals[seq] = count
            chunk = s[12:12 + size]
            check(part not in parts[seq] or parts[seq][part] == chunk, "Conflicting fragments")
            parts[seq][part] = chunk
    biases = {}
    for medium, values in clocks.items():
        modes = collections.Counter(values).most_common()
        check(len(modes) == 1 or modes[0][1] > modes[1][1], "Ambiguous clock")
        biases[medium] = modes[0][0]
    check(set(biases) == {0, 1}, "Missing clock")
    ticks = sorted({h[1] for h in headers})
    timed = collections.defaultdict(lambda: collections.defaultdict(list))
    for medium, local, fragment in fragments:
        t = local - biases[medium]
        distances = sorted((abs(t - tick), tick) for tick in ticks)
        check(len(distances) == 1 or distances[0][0] < distances[1][0], "Ambiguous tick")
        timed[distances[0][1]][medium].append(fragment)
    nodes = {}
    for seq, tick, ident, previous, digest in headers:
        candidates = set()
        for a, b in itertools.product(timed[tick][0], timed[tick][1]):
            payload = bytes(x ^ y for x, y in zip(a + b, previous))
            test = struct.pack(">HI", seq, tick) + ident + previous + payload
            if hashlib.sha256(test).digest() == digest:
                candidates.add(payload)
        check(len(candidates) == 1, "Header failed unique fragment-pair verification")
        check(digest not in nodes, "Duplicate header digest")
        nodes[digest] = seq, previous, candidates.pop()
    chain, seen = [], set()
    cursor = anchor
    while cursor != bytes(32):
        check(cursor in nodes and cursor not in seen, "Broken anchored chain")
        seen.add(cursor)
        node = nodes[cursor]
        chain.append(node)
        cursor = node[1]
    chain.reverse()
    check([x[0] for x in chain] == list(range(len(chain))), "Non-contiguous sequence")
    pieces = {}
    for seq, previous, payload in chain:
        if payload[:1] == b"D":
            index, size = payload[1:3]
            check(size <= len(payload) - 3 and index not in pieces, "Invalid dispatch part")
            pieces[index] = payload[3:3 + size]
        else:
            check(payload[:1] == b"N", "Unknown record type")
    check(sorted(pieces) == list(range(len(pieces))), "Missing dispatch part")
    dispatch = inflate(b"".join(pieces[i] for i in range(len(pieces)))).decode("utf-8")
    check(len(desc_at) == 1, "Missing or duplicate descriptor")
    offset = desc_at[0]
    size = int.from_bytes(data[offset + 4:offset + 6], "big")
    control = json.loads(data[offset + 6:offset + 6 + size])
    check(sorted(parts) == list(range(1, control["count"] + 1)), "Missing archive")
    archives = {}
    for seq, fragments in parts.items():
        check(sorted(fragments) == list(range(totals[seq])), "Missing fragment")
        archives[seq] = b"".join(fragments[i] for i in range(totals[seq]))
    evidence = {
        "input_sha256": hashlib.sha256(data).hexdigest(),
        "input_bytes": len(data), "clock_biases": biases,
        "rejected_crc_records": dict(bad), "validated_headers": len(nodes),
        "anchored_records": len(chain), "dispatch": dispatch,
    }
    return control, archives, dispatch, evidence


def folio(data):
    check(data.startswith(b"PLR4"), "Not a PLR4 folio")
    offset, records = 4, []
    while offset < len(data):
        check(offset + 8 <= len(data), "Truncated record")
        header_size, file_count = struct.unpack_from(">II", data, offset)
        offset += 8
        check(offset + header_size <= len(data), "Truncated header")
        header = json.loads(data[offset:offset + header_size])
        offset += header_size
        files = {}
        for _ in range(file_count):
            check(offset + 6 <= len(data), "Truncated file header")
            name_size, file_size = struct.unpack_from(">HI", data, offset)
            offset += 6
            check(offset + name_size + file_size <= len(data), "Truncated file")
            name = data[offset:offset + name_size].decode("utf-8")
            offset += name_size
            files[name] = data[offset:offset + file_size]
            offset += file_size
        records.append((header, files))
    check(offset == len(data), "Folio overrun")
    return records


def replay(image, answers_path, out_path, audit_path=None):
    control, archives, previous, report = transport(image)
    answers = json.loads(Path(answers_path).read_text(encoding="utf-8"))
    expected = {}
    if audit_path is not None:
        expected = {x["sequence"]: x for x in json.loads(Path(audit_path).read_text())}
    check(sorted(map(int, answers)) == list(range(1, control["count"])), "Incomplete transcript")
    output = Path(out_path)
    output.mkdir(parents=True, exist_ok=True)
    digests, hashes, solved_records = [], 0, 0
    for seq in range(1, control["count"] + 1):
        encrypted = archives[seq]
        seed = control["domain"].encode("ascii") + seq.to_bytes(4, "big") + previous.encode("utf-8")
        stream = hashlib.shake_256(seed).digest(len(encrypted))
        plain = inflate(bytes(x ^ y for x, y in zip(encrypted, stream)))
        digest = hashlib.sha256(plain).hexdigest()
        if expected:
            check(expected[seq]["sha256"] == digest and expected[seq]["bytes"] == len(plain),
                  "Archive audit mismatch")
        digests.append({"sequence": seq, "bytes": len(plain), "sha256": digest})
        if seq == control["count"]:
            flag = plain.decode("utf-8")
            check(re.fullmatch(r"BYPASS_CTF\{[^{}\r\n]+\}", flag) is not None, "Invalid terminal flag")
            (output / "flag.txt").write_bytes(plain)
        else:
            rows = folio(plain)
            values = answers[str(seq)]
            check(len(values) == len(rows) and all(isinstance(v, str) for v in values),
                  "Canonical answer count or type mismatch")
            for answer, (header, files) in zip(values, rows):
                for name, content in files.items():
                    if name.endswith(".json"):
                        obj = json.loads(content)
                        if isinstance(obj, dict) and "answer_sha256" in obj:
                            check(hashlib.sha256(answer.encode("utf-8")).hexdigest() == obj["answer_sha256"],
                                  "Supplied canonical answer hash mismatch")
                            hashes += 1
            solved_records += len(values)
            previous = "\n".join(values)
            (output / f"archive_{seq:02d}.plr4").write_bytes(plain)
    report.update({
        "replayed_records": solved_records, "decoded_archives": len(digests),
        "supplied_answer_hashes_checked": hashes, "archives": digests, "flag": flag,
        "note": "Transcript replay; does not independently solve mathematical puzzles."
    })
    (output / "verification.json").write_text(json.dumps(report, indent=2) + "\n", encoding="utf-8")
    print(f"{solved_records} answers; {len(digests)} decoded archives; {hashes} answer hashes verified.")
    print(flag)
    return report


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("image", type=Path)
    parser.add_argument("answers", type=Path)
    parser.add_argument("--out", type=Path, default=Path("replay"))
    parser.add_argument("--audit", type=Path, help="Optional expected archive_audit.json")
    args = parser.parse_args()
    try:
        replay(args.image, args.answers, args.out, args.audit)
    except Exception as exc:
        parser.exit(1, f"Verification failed: {type(exc).__name__}: {exc}\n")


if __name__ == "__main__":
    main()
```
