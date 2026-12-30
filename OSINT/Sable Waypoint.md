# Sable Waypoint

## Result

**Solvable.** The final record decrypts to:

```text
BYPASS_CTF{sable_waypoint_8b7d50e9025cd3bed12be7d41c92d9e6}
```

This is the exact 59-byte terminal plaintext, not an intermediate dispatch, a guessed location, or a hash substituted into the flag format. Two fresh runs of the final standalone solver reconstructed the survey, recomputed all 108 record answers and decrypted all 55 stages. The recovered data agreed byte-for-byte, excluding runtime-bearing reports. The flag has not been submitted to the competition platform.

## Original challenge

> A Firefly lookout vanished while mapping the ruins beyond Jackson. A salvaged survey is the only record of the route she took.
>
> Flag format: `BYPASS_CTF{...}`

The uploaded evidence is `Sable_Waypoint.zip`. Everything below is derived from that archive and locally executed recovery; no real-world geolocation is required.

## Reproduce the complete recovery

Download the complete solution ZIP, extract it, and run:

```bash
python -m pip install -r requirements.txt
python solve_sable_waypoint.py Sable_Waypoint.zip --out recovered_new
```

The output directory must be new or empty. Do not use `python -O`, because assertions are part of the verification. Recovery itself is offline; installation of missing packages may require network access. The original input is not modified. The solver also accepts the extracted `Sable_Waypoint.png` directly.

The flag is written to `recovered_new/flag.txt`. Intermediate data are retained rather than discarded: the survey and metadata, all HTML stages, extracted attachments, every exact answer, stage keys, and audit hashes.

Tested with CPython 3.13.5, NumPy 2.3.5, SciPy 1.17.0, Pillow 12.3.0, NetworkX 3.6.1 and native Z3 4.13.3.0. The solver includes a Python `z3-solver` backend and a native-library fallback; these verification runs used the latter. Minimum dependency versions in `requirements.txt` are not a claim that every version combination was tested.

The full Python source is embedded in Appendix A as well as supplied separately. It computes the answers from the attachments; it does not contain the flag, dispatch, recovered plate locations, or an answer lookup table. Its bitmap glyph templates are character-recognition data, not secret answers.

## 1. Identify the container and hidden records

| Item | Verified value |
|---|---|
| Original ZIP size | 1,319,662 bytes |
| ZIP member | `Sable_Waypoint.png` |
| PNG size | 1,335,404 bytes |
| Image dimensions | 1910 x 1280 pixels |
| PNG chunks | 60, all CRCs valid |
| Custom encrypted chunks | 55 `aSTr` chunks |
| Puzzle stages | 54, each containing two records |
| Total records / distinct types | 108 / 94 |
| Extracted record attachments | 458 |

SHA-256 of the untouched ZIP:

```text
3bce25962279cd98f61c322b6720a06af39789a9667b81d38eeae4283d2ea421
```

SHA-256 of the PNG:

```text
d17d88c6272a1f9e4b23a4f56000b9afc782bc604d3ee38a95d9933f14b427d4
```

The PNG is not damaged at the container level. It ends normally at `IEND`, with no appended payload. The important data are legitimate PNG chunks: two `tEXt` metadata records named `field-record` and `archive-record`, and the 55 private ancillary `aSTr` chunks. Looking only at EXIF, appended bytes or the rendered picture would miss the record chain.

A PNG chunk is `length:u32be | type:4 bytes | payload | CRC32(type || payload):u32be`. The script validates every chunk's bounds and CRC, rejects duplicate stage numbers, and requires the complete sequence 1..55.

### Embedded field metadata

```json
{
  "atlas": [
    35,
    90,
    10,
    96
  ],
  "plates": [
    [
      1020,
      112,
      25,
      11
    ],
    [
      1308,
      112,
      25,
      11
    ],
    [
      1596,
      112,
      25,
      11
    ],
    [
      1020,
      438,
      25,
      11
    ],
    [
      1308,
      438,
      25,
      11
    ],
    [
      1596,
      438,
      25,
      11
    ]
  ],
  "range2": [
    [
      0,
      5,
      5233
    ],
    [
      2,
      4,
      1764
    ],
    [
      1,
      5,
      980
    ],
    [
      1,
      4,
      196
    ],
    [
      3,
      4,
      3332
    ],
    [
      0,
      4,
      6664
    ],
    [
      1,
      3,
      1960
    ],
    [
      2,
      5,
      196
    ],
    [
      0,
      1,
      4900
    ],
    [
      1,
      2,
      1960
    ],
    [
      4,
      5,
      784
    ],
    [
      2,
      3,
      6272
    ],
    [
      3,
      5,
      4900
    ],
    [
      0,
      2,
      4900
    ],
    [
      0,
      3,
      3332
    ]
  ],
  "faults": 1,
  "dispatch": "B32"
}
```

### Embedded archive metadata

```json
{
  "edition": "4",
  "count": 55,
  "transport": "PNG ancillary aSTr payload: sequence:u32be | ciphertext; inflated UTF-8 HTML. Observations in application/json blocks.",
  "stream": "XOR SHAKE256(domain ASCII || sequence u32be || previous UTF-8); inflate zlib",
  "domain": "SW",
  "sequence": "1-based",
  "initial": "recovered dispatch",
  "previous": "canonical record answers in printed order, joined by LF, no trailing LF",
  "terminal": "UTF-8 flag"
}
```

## 2. Reconstruct the survey

The rendered image provides a 96-by-96 atlas of colored letter cells, six 11-by-11 plates marked A through F, numbered cells on each plate, fifteen squared-distance observations, the warning `SURVEY R2 - 1 BAD`, and the instruction `DISPATCH B32 / A-F`.

### 2.1 Recover plate placements without reading every letter by eye

Use the pixel coordinates in `field-record` to sample each cell's background away from its glyph. For each plate, compare its color grid with every 11-by-11 atlas window under all eight dihedral transforms: optionally mirror left-to-right, then rotate counterclockwise by 0, 90, 180 or 270 degrees.

The best score is **118/121 matching cells for every plate**. Requiring an exact color match therefore fails: each plate has three corrupted background cells. Moreover, each plate has **three equally good atlas candidates**, so choosing the first match also fails.

Enumerate the `3^6 = 729` combinations of candidate placements. For each squared-range record `(i, j, recorded)`, calculate:

```text
actual = (row_i - row_j)^2 + (column_i - column_j)^2
```

Permit at most the single bad range recorded in the metadata. Exactly one placement combination survives.

### 2.2 Unique placement

Coordinates below are zero-based atlas `(row, column)` of the transformed plate's top-left corner. Transform order is mirror first, then the stated number of counterclockwise quarter-turns.

| Plate | Row | Column | Mirror left-right | CCW quarter-turns | Matching cells |
|---|---:|---:|---|---:|---:|
| A | 72 | 58 | no | 0 | 118/121 |
| B | 16 | 16 | yes | 1 | 118/121 |
| C | 2 | 58 | no | 0 | 118/121 |
| D | 58 | 2 | yes | 3 | 118/121 |
| E | 2 | 16 | yes | 0 | 118/121 |
| F | 2 | 44 | yes | 0 | 118/121 |


The bad observation is A-F. Its recorded squared range is **5233**, but the recovered positions give:

```text
(72 - 2)^2 + (58 - 44)^2 = 4900 + 196 = 5096
```

All other fourteen readings agree exactly. The full candidate lists and every numbered marker's cell mapping are saved in `recovered/survey_recovery.json`.

### 2.3 Read the numbered atlas letters

Recognize the clean 5-by-7 glyph bitmaps rather than applying approximate OCR to the entire image. Atlas letter glyphs begin at cell offset `(x+2, y+1)`. A plate label contains two glyphs at `(x+6, y+7)` and `(x+12, y+7)`. Ink has RGB `(22,35,40)`.

Transform a cell-index grid by the same mirror/rotation used for its plate. This yields the correct atlas cell for each original plate marker; rotating the colors but not the marker coordinates would produce the wrong dispatch.

Read marker 01, then 02, and so on within each plate; concatenate plates A through F. The marker counts are **16, 16, 15, 15, 15, 15**, not sixteen on every plate.

| Plate | Number of markers | Recovered Base32 segment |
|---|---:|---|
| A | 16 | `IREVGUCBKRBUQLJV` |
| B | 16 | `IYZTCMBQGY4TCQKE` |
| C | 15 | `GIYUENRZIQ4UGOJ` |
| D | 15 | `QGM2UMOCCIIYDKQ` |
| E | 15 | `JSHE2TGOBUHBBTE` |
| F | 15 | `MZQHA4ECOKDGQZQ` |


The concatenation is 92 characters:

```text
IREVGUCBKRBUQLJVIYZTCMBQGY4TCQKEGIYUENRZIQ4UGOJQGM2UMOCCIIYDKQJSHE2TGOBUHBBTEMZQHA4ECOKDGQZQ
```

Add the four required Base32 padding characters, decode, and obtain the first-stage key:

```text
DISPATCH-5F3100691AD21B69D9C9035F8BB05A2953848C23088A9C43
```

A minimal final decode is:

```python
import base64
encoded = "IREVGUCBKRBUQLJVIYZTCMBQGY4TCQKEGIYUENRZIQ4UGOJQGM2UMOCCIIYDKQJSHE2TGOBUHBBTEMZQHA4ECOKDGQZQ"
dispatch = base64.b32decode(encoded + "=" * (-len(encoded) % 8)).decode("ascii")
```

This dispatch is **not the flag**. It unlocks the first of 55 encrypted records.

## 3. Decrypt the chained archive

Each `aSTr` payload starts with a four-byte big-endian sequence number; the remaining bytes are ciphertext. For sequence `s`, construct:

```text
key_material = ASCII("SW") || u32be(s) || UTF8(previous)
keystream    = SHAKE256(key_material, ciphertext_length)
compressed   = ciphertext XOR keystream
plaintext    = zlib_decompress(compressed)
```

The `previous` string is the dispatch for stage 1. For all later stages, it is the preceding stage's two canonical answers **in printed record order**, joined by exactly one LF byte (`0a`) with **no trailing newline**.

The essential transport is:

```python
import hashlib
import zlib

def decrypt_stage(sequence: int, ciphertext: bytes, previous: str) -> bytes:
    key = b"SW" + sequence.to_bytes(4, "big") + previous.encode("utf-8")
    stream = hashlib.shake_256(key).digest(len(ciphertext))
    compressed = bytes(a ^ b for a, b in zip(ciphertext, stream))
    decoder = zlib.decompressobj()
    plaintext = decoder.decompress(compressed) + decoder.flush()
    assert decoder.eof and not decoder.unused_data and not decoder.unconsumed_tail
    return plaintext

# After solving a nonterminal stage:
# previous = answer_in_first_article + "\n" + answer_in_second_article
```

Stages 1..54 contain UTF-8 HTML. Each has two `<article>` blocks, a title, a `<pre>` description defining the canonical answer, and an `application/json` script containing attachments as JSON, text or Base64. The solver decodes attachments but does not execute the HTML. It dispatches each record to its named handler.

Stage 55 is the UTF-8 flag itself, not another HTML puzzle. The decoder checks the full zlib stream, not just a plausible plaintext prefix. CRCs and supplied hashes are checked where provided; exact constraints, corruption counts and canonical tie-breaks are also essential.

### Stage index

| Stage | First record | Second record |
|---:|---|---|
| 1 | Cipher Cages | Split Codeword |
| 2 | Drift Register | Interference Spectrum |
| 3 | Residue Mirror | Lane Permutation |
| 4 | Spectrum Card | Threefold Budget |
| 5 | Unglossed Register | Stripe Morgue |
| 6 | Phantom Choir: Detuned Pilot | Resonance Kernel |
| 7 | Twofold Inventory | Single-Pass Itinerary |
| 8 | Projective Alphabet | Trellis Echo |
| 9 | State Echo | Anonymous Landmarks |
| 10 | Sable Grammar: Fractured Dialects | Triangular Function |
| 11 | Reservoir Relay | Trajectory Forge |
| 12 | Column Cipher | Anonymous Scans |
| 13 | Interaction Ghost | Projection Calc |
| 14 | Ivory Mosaic: Missing Runs | Violet Transit: Curfew Network |
| 15 | Fracture Plane | Anisotropic Survey |
| 16 | Circular Bloom: Repeated Islands | Perspective Survey |
| 17 | Road Time Audit | Fragmented Seating |
| 18 | Sequence Alignment | Scarred Inscription |
| 19 | Serial Operators | Oblique Datum |
| 20 | Copper Ledger: Split Settlement | Erased Stripes |
| 21 | Cold Constellation: Twin Plates | Feedback Alphabet |
| 22 | Glass Orchard: False Plates | Coupled Placement |
| 23 | Drifted Public Clocks | Latent Channel |
| 24 | Black Pendulum: Phantom Clock | Serpentine Film |
| 25 | Red Dispatch: Shared Rig | Line of Sight |
| 26 | Numbered Shares | Carry Cipher |
| 27 | Signed Road Register | Phase Mesh |
| 28 | Mutual Preference | Quiet Carrier: Overlapping Frames |
| 29 | Root Register | Circular Multiplication |
| 30 | Two Half-Rounds | Polyform Foundry |
| 31 | Factory Interlock | Last Logbook: Anonymous Media |
| 32 | Rotated Bit Bus | Residue Chronicle |
| 33 | Fractional Press | Walking Survey |
| 34 | Unwritten Parities | Mosaic of Salt: Damaged Tesserae |
| 35 | Balanced Severance | Meridian Ash: Broken Datum |
| 36 | State Bus | Matching Vault |
| 37 | Composite Register | Network Projection |
| 38 | Prism Matrix | Feedback Cell |
| 39 | Sealed Cargo | Ghost Instrument: Coupled Sensors |
| 40 | Adjacent Powers | Reordered Alphabet |
| 41 | Overlapping Export | Exponent Ledger |
| 42 | Causal Order | Subset Transcript |
| 43 | Congruence Matrix | Alias Notebooks |
| 44 | Archive of Echoes: Broken Directory | Blackout Timetable |
| 45 | Hidden Dendrite | Locked Circuit: Clockwork Labyrinth |
| 46 | Mixed Radix | Relative Datum |
| 47 | The Twelve Notices | Weighted Syntax |
| 48 | Drifted Public Clocks | Sequence Alignment |
| 49 | Polyform Foundry | Composite Register |
| 50 | Threefold Budget | Road Time Audit |
| 51 | Weighted Syntax | Red Dispatch: Shared Rig |
| 52 | Ivory Mosaic: Missing Runs | Serial Operators |
| 53 | Anonymous Scans | Hidden Dendrite |
| 54 | Serpentine Film | Scarred Inscription |


## 4. All puzzle stages, exact answers and verification checkpoints

The following sections retain the record instructions verbatim, explain the implemented recovery, and give the exact canonical answer used to unlock the next stage. Answers in code blocks are **one logical line** even when your viewer visually wraps a long line. Do not insert line breaks, extra spaces or a trailing newline into either answer.

Every attachment is included under `recovered/stages/NN/00/` or `01/` in the complete solution ZIP. Per-attachment SHA-256 values are in `recovered/stage_audit.json` and `recovered_manifest.json`. Function names below refer to the standalone script and its embedded copy in Appendix A.

### Stage 01

Decrypted HTML SHA-256: `cab906b9421b2e34b35832befb93ba21cb21494f0bb56082322fda9f9391d4d3`.

#### Record 1: Cipher Cages

**Source instructions**

```text
An 8-by-8 grid uses every digit 1 through 8 exactly once per row and column. Cells are numbered row-major from zero. Each cage lists its member cells and their exact sum; repeats inside a cage are permitted when they do not violate row/column uniqueness. The sparse givens list cell indices and digits. Establish the unique complete grid.

Canonical answer: 64 digits, row-major, no separators.
```

**Recovery method (`cages`):** Model one integer per grid cell. Constrain each value to 1..8, every row and column to be distinct, each cage sum to its recorded value, and every given to its fixed digit. Do not add cage-level uniqueness: repeats are explicitly permitted. Solve with Z3, then block the complete model and require unsatisfiability to establish uniqueness. Serialize the 64 digits row-major.

**Attachments:** 1 file(s) in `recovered/stages/01/00/`. Names: `cages.json`.

**Exact canonical answer:**

```text
2765431853786421752318643854217616423785621785434186523784317652
```

Answer bytes: 64. Answer SHA-256: `1336e1178330d7f54e9af99014f2f6b69f0ad0589ebb796c73606a76fee6ceb5`.

#### Record 2: Split Codeword

**Source instructions**

```text
A monic degree-nine polynomial over F257 splits into distinct linear factors. Five sample residues are false.

Canonical answer: roots sorted and comma-separated.
```

**Recovery method (`split_codeword`):** Use Berlekamp-Welch decoding over F257 with a monic degree-five error locator E and Q=P*E of degree at most fourteen. Solve Q(x_i)=y_i*E(x_i) as a modular linear system, divide Q by E exactly, and verify the recovered polynomial is monic of degree nine and disagrees at exactly five samples. Enumerate its nine distinct field roots, sort them numerically, and check the supplied answer hash.

**Attachments:** 1 file(s) in `recovered/stages/01/01/`. Names: `observations.json`.

**Exact canonical answer:**

```text
22,37,83,96,104,144,154,158,188
```

Answer bytes: 31. Answer SHA-256: `130ea94ab840f0183f99fad0a7cde771959068a7cf8fded693dfefc0d95e836a`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `de1c1ecf8a28419db1502340c5484473ebcfa8d5687777416472385376b71fec`. This key successfully decrypted stage 02.

### Stage 02

Decrypted HTML SHA-256: `00739b29e528608a2b39cee1b35ee442fe9867afc53089c26d71d495ffb4cb2a`.

#### Record 1: Drift Register

**Source instructions**

```text
Seven fictional recorder clocks implement `raw=gain*t+bias+floor(t/period)`, where t is the integer physical timestamp. The calibration includes five wrong readings per device; all event readings are genuine. Recover each clock's independent parameters and reconstruct the globally ordered event IDs. All event times are distinct.

Canonical answer: event IDs sorted by recovered physical time, comma-separated, `|`, calibrations in device order formatted `device:gain,bias,period` joined by semicolons.
```

**Recovery method (`drift_register`):** Search the allowed gain, bias and period parameters of raw=gain*t+bias+floor(t/period). Accept only calibrations with the prescribed number of mismatches. Invert every genuine event reading, sort events by their distinct physical times, then append the recovered device parameters in the requested order.

**Attachments:** 1 file(s) in `recovered/stages/02/00/`. Names: `clock-register.json`.

**Exact canonical answer:**

```text
JYS88NBR6,LBQ874U3D,SJS4TUFV9,B24DHMZZ6,G3APL4ULY,PAVX4JVZT,4RKFBTL25,KYET3ZYV6,5CLK2RTXD,ZU7EHW6KP,8DPZ6SG4N,KPHJLGZWX,9AU5T3RSC,MRTLTSU8C,D7PKU5NCD,PQDXZ3PJS,2FKZ6E85T,UWHJAN45Y,B3V692CWS,27NBLKFJX,89T958CQU,U8QXGR9MK,6KCWX4RMN,92F883JQG,EE3VSHBLM,M7AJM36MD,RCZCMZA9S,WP2735P6M,JHV4TYUE8,8AAJ2U3YF,ULG5WTYL6,DSVMSGTZR,2Y6NWTYCE,Z8XLAF4QV,W5TXKUF6T,UGVQ7A47Y,DTMUPJD6N,83JE66YWD,WPW8BTSCC,P62SJF282,WNJEYEVTU,EZH7KBQ2L,CGMYFD7K6,MC6C9Z89D,B62GNCD9U,3UF2ZPSR6,9SD8RTB8A,8CVQP44WZ,25KDYJJWE,B7HPG8TFD,TENJB4BWK,XLRSVHB3S,NALVZNLYA,B2DJ8EEZ2,LAT8FYJ93,VB789ZWHQ,72EC492DZ,ZGZTPZJBA,NY2CCP724,UGTMEPT5X,UJ8C7SBKS,49XG9FR68,642JH4WTT,SZD9KZKSP,J2QBUZRVE,PV3YD2SF9,5ZLGH8JAE,8W94T53FA,YHXMP6V5R,F7R8DU9T5,XJU6R2ZLW,MQRHMRAWP,4QE6BXXED,NEW5UL9EL,TUU5QCMFN,6NAZ9YP6X,Q2U9SYJQF,9656FQE49,RLTRK2P5A,F3SPY2FJH,5J9L7HK5V,5J82F9GVR,ZFXD9JVHR,WAGCM3Q6A,MWQ47VPVJ,AULNKPA78,DWKQ2ZLWU,4ZD7QQV3W,MPE3YCUL8,VGPX7RNXE,NPQH7DJMU,USZATXGTW,47F4RV5BV,AACYBCTT9,7S3KPEC3C,2QGXZKABH,67XFHQVCK,KMMB8Z7KH,6KSKDXW3W,J2EAVBVAX|D00:2,-323,7;D01:5,-733,9;D02:4,673,10;D03:2,-359,6;D04:2,451,6;D05:3,495,8;D06:5,-716,10
```

Answer bytes: 1089. Answer SHA-256: `dfd7e0816587737106a8226d4bc104b82ab3af40b621a43323e8404824c51652`.

#### Record 2: Interference Spectrum

**Source instructions**

```text
Assign every fictional transmitter a channel 0 through 3. Transmitters joined by an interference edge must use different channels. Assignment costs are given per vertex and channel. Minimize total cost and then lexicographically smallest full channel vector in vertex order.

Canonical answer: optimum cost, `|`, the 21 assigned channel digits without separators.
```

**Recovery method (`spectrum`):** Solve the four-channel weighted graph-coloring problem by exact backtracking. Use assigned neighbors to remove unavailable channels, choose a constrained unassigned vertex, and prune by the sum of minimum remaining costs. Compare complete solutions by (total cost, full channel vector), not by the order in which vertices were visited.

**Attachments:** 1 file(s) in `recovered/stages/02/01/`. Names: `spectrum-graph.json`.

**Exact canonical answer:**

```text
780|030021112011032031232
```

Answer bytes: 25. Answer SHA-256: `4940082d59114ec82b28a472ed072c78c241d829a34ee7ad3b81682c8e17963d`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `8d018a4338231b80f36836d4fc42012c300c740d8ce82e6390a079a293fc37f1`. This key successfully decrypted stage 03.

### Stage 03

Decrypted HTML SHA-256: `8153a100726007d5669b47ceeea94a4f3df329da7a0e4d1dfcd2fb225d25c5f2`.

#### Record 1: Residue Mirror

**Source instructions**

```text
Rows are p, unordered root sum, root product, a,b, quadratic tag a*v²+b*v and cubic tag v³+3*v+5 modulo p. The true integer is below 2^105.

Canonical answer: decimal integer.
```

**Recovery method (`residue_mirror`):** For each prime, enumerate the roots of the supplied quadratic and retain the one satisfying both the quadratic and cubic tags. Combine the selected residues by the Chinese remainder theorem, require the stated size bound, and verify the decimal answer hash.

**Attachments:** 1 file(s) in `recovered/stages/03/00/`. Names: `observations.json`.

**Exact canonical answer:**

```text
22004376304406220423723475403048
```

Answer bytes: 32. Answer SHA-256: `8f040e7233f6ae56e76e3545f91b74640599e56c83d6e7e29db17ac5b216ce0d`.

#### Record 2: Lane Permutation

**Source instructions**

```text
The archive traversed eight serial lanes. Each emitted column is a fixed position of the original eight-byte word XOR a fixed single-byte mask. Calibration vectors list original word hex and emitted word hex; four are damaged. Actual lanes were stored separately, in exported-slot order. Reconstruct the original words, discard terminal zero padding after the recorded size, and verify SHA-256.

Canonical answer: the 48 ASCII bytes at zero-based offset 256 in the reconstructed stream.
```

**Recovery method (`lane_permutation`):** Infer each exported byte lane as one original byte position XOR one fixed byte mask, allowing the damaged calibration examples. Require a bijective lane assignment, invert each eight-byte word, concatenate the reconstructed stream, trim only to its recorded size, and verify its SHA-256. Extract exactly 48 ASCII bytes at zero-based offset 256.

**Attachments:** 9 file(s) in `recovered/stages/03/01/`. Names: `card.json`, `lanes/0.bin`, `lanes/1.bin`, `lanes/2.bin`, `lanes/3.bin`, `lanes/4.bin`, `lanes/5.bin`, `lanes/6.bin`, `lanes/7.bin`.

**Exact canonical answer:**

```text
LVVAXLULSJ2ZOGWPPOZSPB7FRSPCTEIAUVLDLZM6ZXMMYVDC
```

Answer bytes: 48. Answer SHA-256: `ed7f61a80f7da3958aa5c70ca5800ccbc68c9739120623f8ef87ecdde91d8a57`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `6873904b694af1cd63447dc1bc34d99a3ddaf8a48d8ba1a2edeee6a49d808f03`. This key successfully decrypted stage 04.

### Stage 04

Decrypted HTML SHA-256: `77571404dd3f3390d572e1ba2e70e8710229db7248d39d4c318ae62510933a91`.

#### Record 1: Spectrum Card

**Source instructions**

```text
A fictional dual-tone terminal uses an unknown one-to-one mapping between its 32 symbols and distinct pairs drawn from the stated nominal frequency candidates. All nominal frequencies are divided by a common sample-clock factor, which also stretches the nominal symbol duration. The training recording sends the known symbol order with identical durations and starts immediately. The main recording uses alternating calibrated short and long durations, with the difference chosen from the listed candidates. It begins with the stated sync, then 64 symbols and seven alphabet-indexed base-32 CRC digits (most significant first). Infer the empirically measured tone codebook and time calibration before decoding.

Canonical answer: the 64-symbol message, `|`, all 32 tone pairs in supplied alphabet order as `low/high`, comma-separated, frequencies in nominal Hz.
```

**Recovery method (`spectrum_card`):** Measure the common clock scale from the known training symbols, then estimate the energy at the calibrated candidate frequencies to learn the complete 32-symbol tone-pair dictionary. Test the listed alternating duration differences against the sync and CRC. The training uses 624 samples instead of the nominal 640, giving a 0.975 scale. Return both the decoded message and nominal-frequency dictionary in alphabet order.

**Attachments:** 3 file(s) in `recovered/stages/04/00/`. Names: `recording.wav`, `terminal-card.json`, `training.wav`.

**Exact canonical answer:**

```text
T4RM5HLV44GPKUV2XJSQ6HG8QMSN5AJGZP5ZEMEN739H3TTCU9K8E2D3WQSCHEWE|750/1200,750/1875,825/1275,750/1350,375/1875,750/2100,450/1350,825/1350,375/1350,450/2100,825/2175,450/1875,375/1425,450/1200,450/2175,375/1200,450/1275,450/1725,750/1725,375/2175,750/1425,375/2100,450/1425,375/1275,375/1725,825/1875,825/1725,750/1275,825/2100,750/2175,825/1200,825/1425
```

Answer bytes: 352. Answer SHA-256: `63dd1399e9bbf018968d73328cfca98c3d4ace799932c056ec952d2642c9e10a`.

#### Record 2: Threefold Budget

**Source instructions**

```text
Select a subset of fictional items. Each has three nonnegative costs and positive benefit. The sum in each cost dimension may not exceed its corresponding budget. Maximize total benefit, breaking ties by the lexicographically smallest sorted selected-ID list.

Canonical answer: optimum benefit, `|`, selected item IDs in ascending comma-separated order.
```

**Recovery method (`threefold`):** Use binary integer optimization for the three-budget subset problem. First maximize benefit. Then fix that optimum and determine the lexicographically smallest sorted selected-ID list by feasibility tests. All item benefits are positive, so adding an item cannot preserve the same benefit merely to create a longer prefix tie. Recheck every budget before emitting the optimum and IDs.

**Attachments:** 1 file(s) in `recovered/stages/04/01/`. Names: `budgets.json`.

**Exact canonical answer:**

```text
1249|B01,B07,B08,B09,B12,B14,B17,B19,B20
```

Answer bytes: 40. Answer SHA-256: `536c15cad8274d91c5e0cbfc774874e4a456432a7aa007949af2390d414c6f0c`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `506a2447b6d2539dd0500a0ab5e376aa3fd653ec77cd7ea90f97666c5732d9e7`. This key successfully decrypted stage 05.

### Stage 05

Decrypted HTML SHA-256: `11ad9ee8781d71d8200e9808cb6afec0d609d6ecc9578867a46518e56d71562a`.

#### Record 1: Unglossed Register

**Source instructions**

```text
A fictional inscription alphabet uses distinct variable-length strings of two through four letters for each symbol. No string is the prefix of another. No dictionary is supplied, and each training example concatenates three symbols without boundaries. Infer the full dictionary from consistency across compound inscriptions. Decode the long inscription and validate the recovered symbol count and CRC.

Canonical answer: decoded message followed by `|` and the encoded lexemes in supplied symbol order, comma-separated.
```

**Recovery method (`unglossed_register`):** Infer variable-length lexemes from the compound training strings rather than assuming boundaries. Backtrack over consistent symbol assignments of the permitted lengths, enforce a prefix-free dictionary, and decode the target inscription. Require the recorded symbol count and CRC, then append lexemes in the supplied symbol order.

**Attachments:** 2 file(s) in `recovered/stages/05/00/`. Names: `compound-lexicon.json`, `long-inscription.json`.

**Exact canonical answer:**

```text
SPHCKSP7NZQFS4JAKARCCZLTEPMNTE2R7KLCBG2UTU3RJJY789KZM8Q52Y52J3D87YXH59DXWJXG6B2A2R8CK58EHRV4CS6C8WWTPD52PMDEVXRN2VMS2NARMA6G23BEUEVBWQVYUZAN|tye,buvx,ggn,qgja,ac,wge,hab,bchm,pp,uy,mwr,jv,xyn,zy,dwx,bvz,zzz,hdwy,yb,kmz,ss,uwzs,dukq,ujt,cn,bfnk,md,mpj,rk,uzr,wp,rz
```

Answer bytes: 263. Answer SHA-256: `0d3e227151e77040c407dae6153045223de8705c01dc35593f963e43d5ab07bc`.

#### Record 2: Stripe Morgue

**Source instructions**

```text
A fictional rack stored independent polynomial-coded stripes over the specified prime. Shards have a ten-byte ASCII grouping tag, a one-byte evaluation coordinate, and twenty big-endian unsigned 16-bit residues. Record filenames are shard IDs. One evaluation coordinate per group is missing and two surviving shards per group contain different residues in every column. Recovered polynomial coefficients in each group are eight rows of twenty bytes, constant first; concatenate rows. Frame contains zero-based logical chunk index, one-byte length, that many ASCII characters, big-endian CRC32 of index+length+characters, then zero padding. Restore all chunks in logical order and identify corrupt surviving shard IDs.

Canonical answer: all chunk text concatenated, `|`, bad shard IDs sorted ascending and comma-separated.
```

**Recovery method (`stripe_morgue`):** Group the binary shards by their ten-byte tag and evaluation coordinate. Decode each column as a degree-seven polynomial over the stated prime with two corrupt surviving evaluations; the missing evaluation is an erasure. Reconstruct the eight coefficient rows, parse their logical chunk index and length, and validate their CRC and zero padding. Concatenate text by logical index and list corrupt shard IDs.

**Attachments:** 97 file(s) in `recovered/stages/05/01/`. Names: `rack-card.json`, `shards/2PUFKHG6V.bin`, `shards/349QLZ7T7.bin`, `shards/3NB6S3T7B.bin`, `shards/3YSHY3T36.bin`, `shards/48PKG9CFW.bin`, `shards/5F3ANQ74L.bin`, `shards/5S2MQS4KF.bin`, `shards/5ZMMCVDHZ.bin`, `shards/6EAL978FE.bin`, `shards/6LMTPV98G.bin`, `shards/6U73FVSTT.bin`, `shards/7AFYL4GNL.bin`, `shards/87FMKM32Q.bin`, `shards/94PTH6YTB.bin`, `shards/9VG637JAP.bin`, `shards/AKAV524C6.bin`, `shards/AMQAPP2YQ.bin`, `shards/AY9ZNPRJU.bin`, `shards/B3PE364TM.bin`, `shards/C8DL73WE9.bin`, `shards/C8ZWY56ZV.bin`, `shards/CAFZ5JG3J.bin`, `shards/DB5VCJCGT.bin`, `shards/DH9MWESTA.bin`, `shards/DQP3QAAW9.bin`, `shards/DXTJ8KLX6.bin`, `shards/DY8NC32N9.bin`, `shards/E795UWNAS.bin`, `shards/ETEZZJ8G4.bin`, `shards/EVNQCEBLU.bin`, `shards/F7VWU8KSP.bin`, `shards/FT5UGYE5K.bin`, `shards/FXMJ9YR4V.bin`, `shards/GFMP3SMKS.bin`, `shards/H73PPUUK9.bin`, `shards/H9ND4FZDG.bin`, `shards/HH6XJF95E.bin`, `shards/HLBZG9NRQ.bin`, `shards/HMAKH3VRT.bin`, `shards/J3X7T46HU.bin`, `shards/J8JLMS7WN.bin`, `shards/JK26TA7H9.bin`, `shards/JMRGJRVZY.bin`, `shards/K89Y3CK8F.bin`, `shards/K9FXTUE7A.bin`, `shards/KBRG8Q73L.bin`, `shards/KDBG4FRR8.bin`, `shards/KG7MTD9V7.bin`, `shards/KKU7EELAY.bin`, `shards/KMRNMZSFJ.bin`, `shards/KTDGY325Q.bin`, `shards/L35V35L4S.bin`, `shards/L8B2D2VQ3.bin`, `shards/LJRPXJ2TP.bin`, `shards/LN8Z3UGEA.bin`, `shards/LSEABQBT7.bin`, `shards/M58MJR2YD.bin`, `shards/NA6WEEVXT.bin`, `shards/NL3W8MMKX.bin`, `shards/NNM8V2N9F.bin`, `shards/P55F629UD.bin`, `shards/P8UJ9RYVJ.bin`, `shards/PK7RFHWKH.bin`, `shards/QEWCCJUQM.bin`, `shards/QT6SSJN24.bin`, `shards/RJ7PR69VF.bin`, `shards/RKYDU39ZR.bin`, `shards/RPCB55ALK.bin`, `shards/S6WZR5RCZ.bin`, `shards/SA6DVZR9P.bin`, `shards/SLUMNHRGE.bin`, `shards/T7EVA49BS.bin`, `shards/TCNYYW36L.bin`, `shards/TMAVH8MPB.bin`, `shards/TSC8JQZYV.bin`, `shards/TXGD35VCH.bin`, `shards/TZ2JZL3FS.bin`, `shards/U7PK7RT7A.bin`, `shards/V2MEL739H.bin`, `shards/VBLURRHKV.bin`, `shards/VDPLNWGRX.bin`, `shards/W954HEU76.bin`, `shards/WGQQUG7DL.bin`, `shards/WKPCZALBG.bin`, `shards/WQQWYTJ2P.bin`, `shards/X6ZDQCPZU.bin`, `shards/XC42WG973.bin`, `shards/XCBD8XNF8.bin`, `shards/XCV45Q24J.bin`, `shards/XD339W9SD.bin`, `shards/XLJPGPKZB.bin`, `shards/YCQPXU69V.bin`, `shards/YMNWKCLKJ.bin`, `shards/YZHZ3JMLD.bin`, `shards/Z7ZN8K8H6.bin`, `shards/ZDXTUHNX6.bin`.

**Exact canonical answer:**

```text
92JETCAN95MEWTCYS66DZ5KH83QUJELVGYD8X8L5BGTAGXKY2BEF4FJ9EQ3ZX77ZBSW39L4STHMQ3REYQ42EVSXUMPXF9TUPEZ4D4DR33AENX8T9ND49HSMSV5MUPXSZKYKSPFKWVW2EQLVGTV8724MXVRNVYRJSGCJ5XS537NF92J3JWQXQL3LC68Y7K7QUPR7Z6BGH6BUZMDTJR4K3L4QWUKN3QHJASHY6PGJ2795XV95JYE4J939FRC2WWTDGV39PBEQTHJHU58A9KBP5974BD4L4353JUCXQ3XQRXXFLMCJM6ESH8DCE7H7TEE4SASMJV2J2JEDZ62BBHWRL3TV2T6MWQHKSLGXH3K5CMD6YZTR99TMN66TM2VYFRN8VMTSZ2CR3T2RM6JHNB5SR99EAHE69UC4GC4FHMMQA8CTNGLNJNBSS89DDHKH8FWULZPDB6PNFZ5M6A8SE25384HAADNZWYC5LHC7YDBAXCT8MNSUHN2ZD2ARTN3X2EA9V8AZ7LZRM9LWGL4Y9U6N864LEJA8CEFVKS8HB6X8MUFZFEP4N3PHV2C3C2SHA7EPJ7GG375PW67NUAYUSE3XQVNFHZZYRKSQ6Q4Q3JYZ4EWABANFXNZB3H3VLDGEZEPWECCW8BAFTDPHW26ZQTQS2XLB4RSDLGGUGVJL88N5TGFX6MAL3QVQL335UJFH89PZHJFP65R8M9RNKXTZ3CRPXZ2686UTEDBNJM86CLP8F9GHP25PSDARETMEJEV436LKN8BUW9Y8QNS3BUCWQ9ABYJXVU3DYAPUS6MH33EYEE28URAV3QFYEFMYVCX4VWCVPE27V3W9R59VEZK3C6VP2YCYYQDPGTWPEKS6CY92M6HJMSGRM8WN2AWFPHK8GNEL9M3T56SXUYCVJVPQL2R8W6NS4RXWD7MSNFKNHKFRX5LKMRHRDD7VMHYZMY56KLWTVSFNTM73JTKEWTDBB2WEJRMJ9MEP83F6WGAC5K67V88HB3YTTSDX8RWZF3E95PM28X232J5SJG65U7HH8MN3BGKFZGCV78QDBXW8VJEJ8A4EMTFPNQ8RJQESTFDX873SLAEWTGRGNGSAYUMXX4LVATPP6KW3VWSVL9|349QLZ7T7,3NB6S3T7B,3YSHY3T36,5F3ANQ74L,94PTH6YTB,E795UWNAS,F7VWU8KSP,GFMP3SMKS,JMRGJRVZY,K9FXTUE7A,LSEABQBT7,QEWCCJUQM,RKYDU39ZR,T7EVA49BS,TZ2JZL3FS,YMNWKCLKJ
```

Answer bytes: 1280. Answer SHA-256: `f29cb2f9eadea56a19545d81fbf04135323a70511b9b6e722627d4f1865f52f5`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `c728c116cd2652097f14f45e51913a2ed3ae79c7333d7b8eafbfa430de3d6d83`. This key successfully decrypted stage 06.

### Stage 06

Decrypted HTML SHA-256: `94cc112c8bd5f02b4cba4ef0a06e2a81de13c983b4bd1a908056524e612dea12`.

#### Record 1: Phantom Choir: Detuned Pilot

**Source instructions**

```text
A differential stereo receiver captured a reference pilot and a message. In the pilot, the two nonzero differential bursts correspond, in order, to the two nominal durations on the card. Its sample clock stretches every nominal symbol duration by the same rational factor (and scales measured frequencies by the reciprocal). The actual message alternates these two calibrated symbol durations; the first duration is unknown. Its start lies in the specified interval. Desired audio occurs with opposite polarity in the stereo channels; strong decoy tones occur with common polarity. Each symbol uses one low and one high nominal frequency, selecting the row and column of the supplied alphabet (row-major, 4 by 8). A six-symbol sync precedes 48 message symbols, then seven base-32 digits representing CRC32, most significant first.

Canonical answer: the 48-symbol message.
```

**Recovery method (`phantom_pilot`):** Subtract the stereo channels to suppress common-polarity decoy tones. Measure the two pilot bursts to recover the common 1.025 sample-clock scale, giving 656- and 820-sample symbol durations. Test both alternating phases and allowed start positions, decode the low/high tone grid, and require the six-symbol sync and CRC. Deduplicate identical valid messages reached through equivalent timing hypotheses.

**Attachments:** 3 file(s) in `recovered/stages/06/00/`. Names: `pilot.wav`, `receiver-card.json`, `receiver.wav`.

**Exact canonical answer:**

```text
ZAKZDY77Y4HKGYNYUTM5L3KQVFTVGFBN4LLNAMNKJSB7MCA5
```

Answer bytes: 48. Answer SHA-256: `a6c09bca257a4223d6fbbfd074042401571e4c3341fcfa75994124d18d26d489`.

#### Record 2: Resonance Kernel

**Source instructions**

```text
A fictional discrete filter adds an unknown constant bias to a nine-tap weighted sum. Calibration stimuli are listed from newest sample to oldest sample. Nine of the calibration readings were replaced. The newest coefficient equals one, and all coefficients and bias are bounded as specified. The capture is a circularly rotated recording of the successive causal outputs for ASCII message samples; the eight history samples precede the start of the message. Recover the kernel, bias and chronological rotation, then invert the filter and validate the ASCII message by its CRC.

Canonical answer: the complete message, `|`, the nine newest-first coefficients plus bias, comma-separated.
```

**Recovery method (`resonance_kernel`):** Fit the bounded integer nine-tap filter and bias using deterministic, seeded sample-and-consensus trials; fix the newest coefficient to one and verify exactly nine bad calibration readings. Test chronological rotations of the capture, invert the causal filter using the provided history, and retain an ASCII result with the correct CRC. The history is oldest-first while the recovered kernel is newest-first.

**Attachments:** 2 file(s) in `recovered/stages/06/01/`. Names: `impulse-calibration.json`, `shuffled-ring.json`.

**Exact canonical answer:**

```text
8B2QDVRHK4WV7462759BMDF34K5WGJT8SENFNQMADWBM8NWVXX4S5B9CPJDZKAHR39NB5ATK4WJ943ZBF4U8NZ7LPH5MCAUF|1,-2,3,3,-2,2,-1,3,-2,-19
```

Answer bytes: 122. Answer SHA-256: `1bcaa735ffa74e34aa6a23e1977b57363d680791faa4737a496e863a714440b4`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `d281e7f37d3e3537704e4bc24d4e72b0e75c3ea2836183b8eb0cdd57a1a15a8e`. This key successfully decrypted stage 07.

### Stage 07

Decrypted HTML SHA-256: `dfa315915b0681de72128e449315528fec5551c1e9df691980c41d38fa8cc002`.

#### Record 1: Twofold Inventory

**Source instructions**

```text
A fictional inventory records two exact integer measurements per object, together with a class label. A surviving audit provides total mass, total flux, and exact count from each of the five classes for the selected shipment. Identify the unique subset matching all constraints.

Canonical answer: selected object IDs sorted ascending and comma-separated.
```

**Recovery method (`twofold_inventory`):** Split the item list in half and enumerate subsets, recording total mass, total flux and packed per-class counts. Meet in the middle by looking up the exact complementary totals and counts. Verify the full selected shipment against both measurements and every class quota, require one resulting solution, and sort its object IDs.

**Attachments:** 1 file(s) in `recovered/stages/07/00/`. Names: `inventory.json`.

**Exact canonical answer:**

```text
M00,M01,M03,M05,M06,M09,M10,M11,M13,M15,M16,M17,M22,M25,M27,M30,M34
```

Answer bytes: 67. Answer SHA-256: `a369febe0ef13b559a06317b6323862a709b8ffc9115ede2ce3781b8bbeebb4c`.

#### Record 2: Single-Pass Itinerary

**Source instructions**

```text
Visit fifteen fictional inspection points exactly once, from node 0 to node 14. Directed transit fees are listed; null means forbidden. Every precedence pair [a,b] requires visiting a before b. Minimize total route fee, then lexicographically smallest complete numeric node sequence among equal optima.

Canonical answer: minimum fee, `|`, complete node indices comma-separated.
```

**Recovery method (`itinerary`):** Use subset dynamic programming keyed by (visited mask, last node). A transition is allowed only when its edge exists and all predecessors of the next node have been visited. Reserve the final node for the last step. Keep the minimum (cost, numeric path tuple) for each state to implement the global tie-break correctly.

**Attachments:** 1 file(s) in `recovered/stages/07/01/`. Names: `itinerary.json`.

**Exact canonical answer:**

```text
510|0,9,3,7,11,1,4,12,2,5,8,6,13,10,14
```

Answer bytes: 38. Answer SHA-256: `28c216dd83153f107fa18d55ad120a81df1d6d5297b3f79e93e9eb1d0f8df0ab`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `91332ad11e469035240ed4915ec4f264f2bed76d5e710eadc0350fdf20de2caa`. This key successfully decrypted stage 08.

### Stage 08

Decrypted HTML SHA-256: `608256d9a8e22d5d8f3602e53166621e4a0f119dc0ce68da60bbc4cba484ed0e`.

#### Record 1: Projective Alphabet

**Source instructions**

```text
One invertible fractional-linear map over F257 acts on all cells; value 257 means infinity. Nine calibration entries are false.

Canonical answer: ASCII message.
```

**Recovery method (`projective_alphabet`):** Fit an invertible fractional-linear map over F257 from candidate calibration triples, handling the special infinity value separately. Count exact agreements across all probes and accept the model with the specified nine false entries. Invert the target map, reconstruct the ASCII message, and check the supplied digest.

**Attachments:** 1 file(s) in `recovered/stages/08/00/`. Names: `observations.json`.

**Exact canonical answer:**

```text
4BHA8DRMQXNFMQDMJ2YFERCG2AXLXSZ9
```

Answer bytes: 32. Answer SHA-256: `4a48c7420b5a92546c97da6a1fed2fff157d3327568ef203cc73598b83b6181a`.

#### Record 2: Trellis Echo

**Source instructions**

```text
A fictional convolutional encoder starts each experiment with a zero history of four bits. At each input bit b, it forms five-bit `x=(history<<1)|b`, emits three bits, and retains `x & 15` as the next history. Each emitted channel is the XOR parity of x masked by an unknown nonzero five-bit mask, then XORed with a fixed polarity bit. Known-input calibration examples contain sparse output errors. The main bit stream was encoded by the same unknown masks and polarities, with further sparse errors and four zero tail bits to terminate in state zero. After maximum-likelihood decoding, the last four payload bytes are big-endian CRC32 of the preceding ASCII message.

Canonical answer: message, `|`, three decimal masks in output channel order comma-separated, `|` three polarity bits without separators.
```

**Recovery method (`trellis_echo`):** Infer each output channel's five-bit parity mask and polarity by minimum calibration disagreement. Run Viterbi decoding on the 16 history states using Hamming distance between observed and expected three-bit emissions. Require the four zero tail bits, terminal zero state, and big-endian CRC32 of the recovered ASCII payload. Append masks and polarities in channel order.

**Attachments:** 2 file(s) in `recovered/stages/08/01/`. Names: `capture.json`, `known-experiments.json`.

**Exact canonical answer:**

```text
KSLR9MYTQK6ETB2QXLCXVJLU2LMVP8MD9C5DUYAL8PKDMYSZNWWMN49QVCPH8992SRHFUTE2YZ8BM26M5PPBN6QJCJ|19,25,23|110
```

Answer bytes: 103. Answer SHA-256: `e3796d79dcc798c1337875b6fcf966e5b5d50992de9aedee61d75d708808ec77`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `80f50b703cffe023854f4ec6a53ef271ee1235c581f0a6d4641a04e6a44cab60`. This key successfully decrypted stage 09.

### Stage 09

Decrypted HTML SHA-256: `da5774111a8353355c1f2db2a47c18471fd0f1fa17720276d231d0bf381184ab`.

#### Record 1: State Echo

**Source instructions**

```text
An offline finite-state encoder emits one byte per input symbol and updates its hidden state. Its behavior is deterministic for each (state,input). There are no individual transition traces. The compound calibration includes repetitions where some second emitted bytes are wrong; all first emissions are trusted. Outputs for the four inputs are distinct within each state, and each state has a different output signature. Infer the complete Mealy transition table by comparing compound experiments and reconstruct the recorded input string. The final state and CRC are trusted.

Canonical answer: the complete input stream, followed by `|` and lowercase SHA-256 of the transition table serialized as newline-separated `state,input,output,nextstate` records (state ascending, input alphabet order, decimal output, no final newline).
```

**Recovery method (`state_echo`):** Use trusted first emissions to establish every state's four-input output signature. Vote across repeated second emissions to identify transition destinations despite corrupted observations. Validate the inferred complete Mealy table, then invert the target output stream one state at a time. Check its final state and CRC, and hash the table using the exact newline-separated serialization without a final newline.

**Attachments:** 2 file(s) in `recovered/stages/09/00/`. Names: `compound-traces.json`, `recording.json`.

**Exact canonical answer:**

```text
BADBCACBACBBDACAACAABABBBADDACCCCADBDCBCDDDABCCACDCCDACDCCABDCDCCBABCCAABCCABABADDABCAACBDBACDABAADCBCDAABCDBBDBBACCBCBCCABCBCADCCCBBDCDCBDDBDACBBDCDABAACDBBCDDBCDBCDDBACADCADACCADDCDCADCCAABADCBADBCADABBCDCDAAACDBBDABAA|0f84c09d0da287feb567e5facba20bb17e9653ac7111acd75041211d305a4106
```

Answer bytes: 285. Answer SHA-256: `50f00c1cb08691ddbb6d38506d49e8c3074770204fbed72c7fdb1210d6ee0ebb`.

#### Record 2: Anonymous Landmarks

**Source instructions**

```text
A plate contains twenty-two exact landmark locations under one signed coordinate permutation, uniform integer scale 2–5 and translation. Thirteen unrelated points are also visible. Survey labels are printed only on the base register.

Canonical answer: matching base labels sorted comma-separated.
```

**Recovery method (`anonymous_landmarks`):** Enumerate signed coordinate permutations and allowed uniform scales. For each orientation and scale, vote on translations formed by pairing base landmarks with anonymous detections. Count exact transformed matches, retain the uniquely supported model, and output its matching base labels sorted as required.

**Attachments:** 1 file(s) in `recovered/stages/09/01/`. Names: `observations.json`.

**Exact canonical answer:**

```text
385UDWF,3PUTG24,3RGY5CH,49NYBX4,4FVXNLP,4TJSACB,4WHTXNY,53G9HMT,7RYFV5D,7YCCBGP,DWQK2J3,MDXQH26,MEDFP6P,MEK8NYK,NHXDAQ2,NYASPH6,TCCQSEH,U3AXJYG,UGT723H,WKBNUC9,Z3DEFGV,ZZQH9Q4
```

Answer bytes: 175. Answer SHA-256: `0205f64ca88d95abeda444a0e4b96aa497704e158370cf42a8efe553f2f797d6`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `29baec4049f0c32cb3ffa9b7274a2e640d7404270f80cbc6b7d9cfccf2476450`. This key successfully decrypted stage 10.

### Stage 10

Decrypted HTML SHA-256: `1fb7ab3e4d347a6b4b81347ac3d8768feab3b6125c738fd46f4684c3acd2a4ba`.

#### Record 1: Sable Grammar: Fractured Dialects

**Source instructions**

```text
A fictional language has three surface words per utterance. Word order can change with tense. The shared grammatical system uses distinct subject/object affixes, noun-number affixes and verb-tense affixes. Stems have variable lengths. Some plurals have irregular stems. Corpus glosses list `[subject, subject-number, verb, object, object-number, tense]`; a question mark is a missing lexical gloss. Number values are `one` or `many`. Recover the segmentation, align roles across tenses, and interpret the 32 new utterances. Every query contains at least one surface form absent from the training corpus; the necessary stem must be inferred from the other grammatical role. No outside language knowledge is needed.

Canonical answer: each six-field gloss joined by hyphens in the specified field order, with complete glosses joined by `|` in query order, lowercase.
```

**Recovery method (`sable_grammar`):** Infer reusable stems and grammatical affixes by consistency across the partially glossed training examples and their role/tense distinctions. Enumerate compatible assignments rather than filling missing glosses by guesswork. Apply the recovered grammar to the requested queries and serialize answers in the supplied order.

**Attachments:** 1 file(s) in `recovered/stages/10/00/`. Names: `parallel-corpus.json`.

**Exact canonical answer:**

```text
ash-one-hides-glass-one-past|iron-many-forges-wind-many-past|ember-one-sees-glass-one-future|moon-many-trades-dawn-one-present|ember-one-forges-stone-one-past|stone-one-carries-thorn-many-future|seed-many-guards-glass-one-present|stone-one-trades-moss-many-past|glass-one-guards-cloud-many-present|wolf-many-guards-thorn-one-present|river-many-follows-copper-many-future|moon-one-sees-ash-many-past|thorn-one-calls-dawn-one-present|ember-many-opens-copper-one-future|wind-many-calls-seed-many-present|iron-one-calls-dawn-one-past|thorn-many-carries-ash-many-past|river-many-carries-glass-many-future|thorn-many-forges-wind-many-future|seed-many-carries-copper-one-present|copper-many-guards-stone-many-future|copper-many-sees-dawn-one-future|ash-many-marks-copper-one-past|frost-one-carries-ash-one-future|ash-one-calls-copper-one-past|glass-many-guards-moon-one-past|stone-many-calls-oak-many-future|moss-one-follows-stone-many-future|glass-many-trades-frost-many-past|thorn-many-carries-ash-many-future|river-many-follows-dawn-many-future|ash-one-sees-wind-many-past
```

Answer bytes: 1068. Answer SHA-256: `8f0008bbc2aa9f2993a5b762a15716bbdae7ab946e00394a0df94ee250f28263`.

#### Record 2: Triangular Function

**Source instructions**

```text
Output bit i is input bit i XOR a constant XOR a linear function of lower bits XOR, for i≥2, the product of exactly two distinct lower bits.

Canonical answer: ASCII message.
```

**Recovery method (`triangular_function`):** For each output bit, solve its algebraic normal form over GF2 using a constant, lower input bits and lower-bit quadratic products as features. Verify the required single quadratic interaction. Invert the target from low bits to high bits because each equation depends only on already recovered input bits and its own bit. Pack the recovered 24-bit values little-endian and check the payload hash.

**Attachments:** 1 file(s) in `recovered/stages/10/01/`. Names: `observations.json`.

**Exact canonical answer:**

```text
6N96MC8MZQA6XAJT65R2ES7WNUN8GT9X
```

Answer bytes: 32. Answer SHA-256: `986d9cc7a28fdf8dec44608985e1832b6ea29157efac4766797b4af3d7237339`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `32ce57ed62760a8565ebce8b5bd8147debc415260ed45346575174a3df856a4f`. This key successfully decrypted stage 11.

### Stage 11

Decrypted HTML SHA-256: `abf9f9cf0669509cc5b93bedda624f2457fd912a50cef3cefc2a1af6781440ad`.

#### Record 1: Reservoir Relay

**Source instructions**

```text
Move exactly the specified number of integral units through a fictional directed pipe network, from node zero to the last node. Each pipe record is `[id,from,to,capacity,cost_per_unit]`. Flow conservation applies to every intermediate node. Minimize total cost without exceeding capacities. The costs include fixed per-edge precision suffixes, chosen so the intended optimum is unique.

Canonical answer: total cost, `|`, every positive-flow pipe as `id:amount` sorted by ID and joined by commas. Omit zero-flow pipes.
```

**Recovery method (`reservoir`):** Build the directed capacitated network with the prescribed source/sink demand and edge costs. Solve the exact minimum-cost flow using network simplex. Recheck conservation, capacity bounds and total cost, then serialize only positive edge flows in the required order.

**Attachments:** 1 file(s) in `recovered/stages/11/00/`. Names: `reservoir.json`.

**Exact canonical answer:**

```text
125927608|P001:18,P002:3,P012:18,P019:11,P022:10,P025:11,P037:11,P052:10,P057:11,P072:7,P073:14,P092:7,P099:14,P107:7,P110:14,P116:7
```

Answer bytes: 132. Answer SHA-256: `8c8c2db1eb7d9dbc175b4b3e6063c8c5565d1f6bfc90e3375bfcc0d9f0cbff59`.

#### Record 2: Trajectory Forge

**Source instructions**

```text
Anonymous exact two-dimensional detections contain fictional objects executing discrete constant acceleration, background clutter, and missing samples. The target and a false track share the known position at tick zero. Each axis obeys `position(t)=x0+v*t+a*t*(t-1)/2`. Initial velocity and acceleration lie within the listed bounds. Only the genuine anchored trajectory has a detection at every recorded tick. Recover its six parameters and all of its coordinates at the listed ticks.

Canonical answer: `x0,y0,vx,vy,ax,ay|` then all target coordinates as `x,y` pairs joined by semicolons in chronological frame order.
```

**Recovery method (`trajectory_forge`):** Use the anchored initial position and candidate detections at selected times to solve bounded integer velocity and acceleration parameters. Generate the complete quadratic trajectory and identify its matching detection in every frame. Require all recorded frame conditions, then output the coefficients and selected detection IDs.

**Attachments:** 1 file(s) in `recovered/stages/11/01/`. Names: `tracks.json`.

**Exact canonical answer:**

```text
-232,-495,2,-3,2,1|-232,-495;-220,-501;-176,-495;-76,-465;148,-381;524,-225;1490,202;2738,774;5170,1914;8140,3327;11978,5170
```

Answer bytes: 124. Answer SHA-256: `2d9a3ea69c36eb5f182a59c7a51edaf609d569fb658777518760f9d15faf09bc`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `d3bbdb8d92be71f52c7a308f705cf71a0e7cadeb3a9f239d8e8d2051e5c0049e`. This key successfully decrypted stage 12.

### Stage 12

Decrypted HTML SHA-256: `6ff5438e946ffaac98cfa02ae3af27fd49570393cc2433f6f90a720e075525b0`.

#### Record 1: Column Cipher

**Source instructions**

```text
Every seven-symbol block is substituted via the same unknown bijection, then reordered by a fixed unknown positional permutation.

Canonical answer: ASCII message.
```

**Recovery method (`column_cipher`):** Infer which plaintext positions can correspond to each ciphertext column while maintaining a consistent, injective global substitution. Solve the resulting position permutation and alphabet bijection together, invert all target blocks, truncate to the explicit payload length, and require its SHA-256. Do not retain padding merely because a block is complete.

**Attachments:** 1 file(s) in `recovered/stages/12/00/`. Names: `observations.json`.

**Exact canonical answer:**

```text
PHWTBRWYT2U5CESFYCJ7QELGWFJKAWLM
```

Answer bytes: 32. Answer SHA-256: `c42d0afcaf44c68955b9e5937bba3c257f838b231e8eb80a970f24ad8fcba4d4`.

#### Record 2: Anonymous Scans

**Source instructions**

```text
A fictional scanner records anonymous 3-D point clouds. The global reference contains 65 points. Each secondary scan contains exactly 21 matching points and unrelated extras, with no correspondence labels. A transform maps local to global coordinates by assigning each global axis a unique local axis, optionally negating it, then adding integer translation. Determine each unique transform.

Canonical answer: each `ID:` followed by nine decimal integers comma-separated: source-axis indices in global-axis order (0,1,2), their signs (positive sign as 1), then global translation x,y,z. Join scans sorted by ID with semicolons.
```

**Recovery method (`anonymous_scans`):** For each anonymous 3-D cloud, enumerate all 48 signed axis permutations and vote on translations from local/global point pairs. Verify exactly the required reference overlap, not just a high translation vote. Serialize each unique local-to-global transform as source axes, signs and translation, with scans sorted by ID.

**Attachments:** 1 file(s) in `recovered/stages/12/01/`. Names: `clouds.json`.

**Exact canonical answer:**

```text
R00:0,1,2,1,1,1,101,-71,-689;R01:0,1,2,-1,1,1,72,-551,1194;R02:0,2,1,1,1,1,-817,-1877,517;R03:0,1,2,1,-1,1,1404,1882,-951;R04:1,2,0,1,-1,1,-1853,-1268,-407
```

Answer bytes: 155. Answer SHA-256: `632ba64264eb9e8b49d2d24baeb233784c7623afc0f4214c4f76b4e6b621f3d4`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `8d49f45ab9b944ca199f3aea5cfeccca1decb630fae3ec749190adcd008495ce`. This key successfully decrypted stage 13.

### Stage 13

Decrypted HTML SHA-256: `be45a097321c599b2061fcdf0b8f3c012df26a6f53d9ac006e2aab8e8c9e10a5`.

#### Record 1: Interaction Ghost

**Source instructions**

```text
A fictional instrument has an integer intercept, six integer affine coefficients and exactly one nonzero pairwise interaction between two distinct input features. All eight coefficients lie within the indicated symmetric bound. Fourteen output samples are false. Neither the feature pair nor the coefficients are known. Find the unique model and all false row IDs.

Canonical answer: two zero-based feature indices ascending comma-separated, `|` the intercept, six linear coefficients in feature order and final interaction coefficient comma-separated, `|` bad IDs sorted and comma-separated.
```

**Recovery method (`interaction_ghost`):** For each possible feature pair, fit the affine model augmented by that quadratic interaction. Use seeded sample-and-consensus trials, round only to candidate bounded integer coefficients, then count exact full-data agreements. Accept the prescribed corruption count and serialize the model and all inconsistent observation IDs.

**Attachments:** 1 file(s) in `recovered/stages/13/00/`. Names: `samples.json`.

**Exact canonical answer:**

```text
0,5|11,6,-8,-11,-3,8,2,-9|I00,I05,I07,I13,I14,I19,I21,I23,I24,I26,I30,I33,I35,I40
```

Answer bytes: 81. Answer SHA-256: `ae12296b54334b0759ef7eb106d9bb1c823feff8ef47c2db005136f67a3ffbe4`.

#### Record 2: Projection Calc

**Source instructions**

```text
A fictional detector grid uses integer cell values zero through three. Row and column totals are trusted. Each projection supplies a signed row-major mask and its dot-product reading. Seven readings were replaced. Reconstruct a grid satisfying the trusted totals and all but the specified number of projection equations. Identify the damaged projection IDs.

Canonical answer: 36 row-major digits, `|`, damaged IDs ascending comma-separated.
```

**Recovery method (`projection_calc`):** Solve the bounded integer-grid recovery through a linear-programming relaxation minimizing absolute projection residuals while enforcing the trusted row and column totals. Round the candidate to the allowed cell values, then verify all exact totals and the prescribed number of bad projections. The rounded fit is not accepted without these discrete checks.

**Attachments:** 1 file(s) in `recovered/stages/13/01/`. Names: `projection.json`.

**Exact canonical answer:**

```text
000202132201023221011213230331003120|H00,H11,H13,H24,H40,H45,H56
```

Answer bytes: 64. Answer SHA-256: `bbf3dc1d6e6cba28025c3f554537065252e6e0b2ece2bdac2a06453b54b3261c`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `e8a86662648de05e2a65b11ebd24251a496b448918ccb7064a6a9b984511b262`. This key successfully decrypted stage 14.

### Stage 14

Decrypted HTML SHA-256: `9fb83ced389dc2dd933f46f4a65d3746319ee5cf29edaab2aac71994cda0b76d`.

#### Record 1: Ivory Mosaic: Missing Runs

**Source instructions**

```text
Reconstruct a 24-by-24 nonogram. Runs describe positive lengths of consecutive filled cells, in order, separated by at least one empty cell. A null is an erased positive run length. Every line retains its total filled-cell count. Seven rows and seven columns have two missing run lengths each. The four quadrant counts are in top-left, top-right, bottom-left, bottom-right order. Two additional counts are the main and anti-diagonals. All remaining clues and counts are exact. The combined constraints establish a unique board.

Canonical answer: 576 binary digits, row-major, 1 for filled and 0 for empty.
```

**Recovery method (`ivory_mosaic`):** Enumerate positive completions of the erased run lengths consistent with each line's filled-cell total, then enumerate all legal line bitmasks. Propagate forced cells between row and column domains and apply quadrant/diagonal count bounds. Branch on the smallest unresolved domain and search for a second solution; require exactly one board. Serialize all 576 cells row-major.

**Attachments:** 1 file(s) in `recovered/stages/14/00/`. Names: `damaged-clues.json`.

**Exact canonical answer:**

```text
101111101001111111110110100101001000010110110101110111011001101010010001110101100001000101011111010101011000010101110101010101110100110110000001111011001001100100110001001111100000111001010000111011000100100100000101100001110100101000011110111100100111111010010101110011001100111111001100111111100011100101001101000111010111100001001011101011000001110011111100000111011000110100011110110100100101001011000010110110011101101011111001111011010010000110010111111010011111110010100100100110111010010111000000110010110111000000101000101111001011111011100011011101001110101101110011
```

Answer bytes: 576. Answer SHA-256: `540c4f94b6d087011ad00d4c911e52be18e52b6f87e63e0617570807fbeb8496`.

#### Record 2: Violet Transit: Curfew Network

**Source instructions**

```text
A directed route begins at the first node at time zero, ends at the last node, and must visit both checkpoints in order. Edge records are `[id,origin,destination,toll,duration,energy,risk,color,period,phase,open_span]`. Departure time t is permitted iff `(t-phase) mod period < open_span`. Take the earliest legal departure after arrival at a node; waiting has no toll or resource cost. Changing edge color incurs the stated change fee (no charge on the first edge). The first checkpoint grants a voucher, which must be used exactly once on a later edge of the designated color, reducing that edge's toll by the discount, floored at zero. Respect the energy budget, risk budget and final deadline, and use every color. Minimize total toll including transfer fees, then final arrival time, then lexicographic node sequence, then voucher edge ID.

Canonical answer: nodes joined by `>`, `|voucher-edge-ID|total-cost|arrival-time`.
```

**Recovery method (`violet_transit`):** Search the timed, resource-constrained network with state tracking for checkpoints, previously used channel, all used colors, and the once-only voucher. Use optimistic remaining-cost bounds and safe Pareto dominance for arrival time and resources. Enforce permit and checkpoint restrictions before spending the voucher. Compare complete routes using the full stated cost, time and lexical tie-break.

**Attachments:** 1 file(s) in `recovered/stages/14/01/`. Names: `network.json`.

**Exact canonical answer:**

```text
N00>N07>N12>N14>N15>N21>N28>N31>N32>N39>N45>N48|E133|216|48
```

Answer bytes: 59. Answer SHA-256: `d495459b6d4a660569934ef9e0670bf50e746beeb07de4a55359df1db1bcb1af`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `e6736c37ed1ebd9e8f77ec33f736547236cd52271fd750237ce494694b058e2b`. This key successfully decrypted stage 15.

### Stage 15

Decrypted HTML SHA-256: `fc2f5a10b44fe7a22d5d0d3c542a9f64efb078935f8ee578b5f7beef4e15f8e1`.

#### Record 1: Fracture Plane

**Source instructions**

```text
A fictional convex 56-sided plate must be partitioned into triangles using noncrossing diagonals. Boundary segments are free; diagonal weights are supplied. Use exactly n-3 internal diagonals and minimize their sum. Resolve ties by lexicographic order of the sorted endpoint pairs.

Canonical answer: optimum cost, `|`, all internal diagonals as `i-j`, sorted numerically by first then second endpoint, comma-separated.
```

**Recovery method (`fracture_plane`):** Use interval dynamic programming for polygon triangulation. Split each interval at a candidate third vertex and add each internal diagonal exactly once, excluding polygon boundary edges. Minimize total weight, then compare sorted diagonal lists to implement the lexical tie-break.

**Attachments:** 1 file(s) in `recovered/stages/15/00/`. Names: `polygon.json`.

**Exact canonical answer:**

```text
51969|0-11,1-11,2-6,2-9,2-11,3-6,4-6,6-9,7-9,9-11,11-55,12-52,12-54,12-55,13-48,13-50,13-52,14-40,14-47,14-48,15-40,16-19,16-40,17-19,19-40,20-33,20-34,20-40,21-33,22-31,22-33,23-31,24-30,24-31,25-27,25-30,27-29,27-30,31-33,34-36,34-37,34-38,34-39,34-40,40-47,41-47,42-47,43-47,44-47,45-47,48-50,50-52,52-54
```

Answer bytes: 307. Answer SHA-256: `d9f05031ee2a984b851d71534fda9723381de00a5779fdf7933b71bec548a0bf`.

#### Record 2: Anisotropic Survey

**Source instructions**

```text
A plate contains 23 exact landmarks under an optional axis exchange, independent integer scales 2–6 and integer offsets; eight positions are unrelated. Base coordinates carry labels.

Canonical answer: matched base labels sorted and comma-separated.
```

**Recovery method (`anisotropic_survey`):** Enumerate the allowed axis exchange and independent positive axis scales. Vote on translations and validate the resulting exact overlaps against the complete anonymous point set. Return the matching base labels in canonical sorted order, with the supplied hash serving as a final check.

**Attachments:** 1 file(s) in `recovered/stages/15/01/`. Names: `observations.json`.

**Exact canonical answer:**

```text
3VAD6,BQ6XE,BT5V2,C4QLK,CEUPQ,DQ3M6,ENY3F,HX96Q,JCW3U,LFCB2,M6663,MSFEA,PDPTF,PLT48,Q6A6Q,R3B5K,RHWJ6,RM2TJ,RMRB5,SB42Y,XGGED,Y7PWL,YZGFD
```

Answer bytes: 137. Answer SHA-256: `0f7b976c4a3f13a98ddfaa773e45f1c293aa02e729cdb50d938ec1256cf92102`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `3ab93add7e55aa435341342527a06cb41e012ef14acb500486789ac965577c56`. This key successfully decrypted stage 16.

### Stage 16

Decrypted HTML SHA-256: `7ac81f7cb09bd33379d4cad860b8d22ff19098171a5c63bd143812975805252d`.

#### Record 1: Circular Bloom: Repeated Islands

**Source instructions**

```text
The fictional circular molecule contains repeated islands longer than a short read. Each genuine length-17 sliding window contributes six short reads, in arbitrary strand orientations, plus one single-substitution error read. Reverse complement maps A↔T, C↔G and reverses order. The unique oriented anchor fixes rotation and strand. Short-read counts reveal multiplicity, but repeats leave multiple possible circular assemblies. Each paired record gives two oriented reads and the forward start-to-start distance along the molecule; a pair may have been reverse-complemented and its two reads swapped as a unit. Recover a circular sequence of the indicated length consistent with trusted short-read multiplicities and all paired reads. An occasional substitution error may coincide with another read sequence; use the nominal depth to infer multiplicity by nearest integer, discarding zero-copy reads.

Canonical answer: the complete uppercase circular sequence from the anchor, without repeating the anchor at the end.
```

**Recovery method (`circular_bloom`):** Repair corrupted k-mer observations using the stated repeated coverage, then assemble the circular sequence with the long-range paired links as additional constraints. Repeated islands make a simple greedy overlap traversal insufficient. Use the required anchor to fix rotation and orientation, and verify the reconstructed sequence against all trusted checks.

**Attachments:** 2 file(s) in `recovered/stages/16/00/`. Names: `paired-reads.json`, `short-reads.json`.

**Exact canonical answer:**

```text
GTCCGGCGAGGTCACGTTCCCTTAAACGTTTTCTGCGTACTCAGAATTTGAGCGGAATTTTGCCGCGTTCGGGCAGGCTGGTGAACGACACTTTGCTTTTTAGCGGAATCCGGAGGTCGGTGGTAGCGCCGGCGTATCGGACTAATGACCTTTATACCGACTGTAACTATTGAGCCCGCGTGGCTGGTGAACGACACTTTGCTTTTTAGCGGATGCCTGCAAGCAGCATAACGAAAAGCACTATTATTACGTTCGATTGGTGCTCTTATTACAGATCCAAATGGGCCCGCTGGTGAACGACACTTTGCTTTTTAGCGGCTTTTTAACCTTAGGCTTCTGCAAAATGGGCCCAAAAAACGCCCTAGCACTAATTGTAGGTGTTGTCCGACCAGCAGCTGGTGAACGACACTTTGCTTTTTAGCGGCGACCAACACTGAGACTAAGCGAAGATCATATGCTTTTAATTGTCCACCATAAGCCAGGACAACGGGGAATTGTCTGCTGGTGAACGACACTTTGCTTTTTAGCGGTGCAAATGCTGTTAGGGCAATCATATCGCCAGCCCGAGGGGTCGGTCGTGGAGGACAGCACCTCAGTGTGCAGCTGGCTGGTGAACGACACTTTGCTTTTTAGCGGTGGAGGTCTTCGTAAGACCTCCCTCAGGGACTATGAGTTTAAGACGGAGAGTACGGGAGCGTTCACCTCGCCTGCGGCTGGTGAACGACACTTTGCTTTTTAGCGG
```

Answer bytes: 742. Answer SHA-256: `5b45c6dacbd0f03b9dd281e1aa17a7ff889cb9517befe1334eddea9b7d9f0eb6`.

#### Record 2: Perspective Survey

**Source instructions**

```text
One unknown rational homography maps survey coordinates to image coordinates. Its common denominator has constant 101. At most five observations are false. Recover the integer source coordinate in [1,11]² of the unlabelled photograph.

Canonical answer: x,y.
```

**Recovery method (`perspective_survey`):** Fit the projective transformation while rejecting false control pairs, then reconstruct its exact rational/integer representation under the specified denominator convention. Apply and invert the homography as required, check genuine controls and target coordinates exactly, and serialize the recovered survey values in the prescribed order.

**Attachments:** 1 file(s) in `recovered/stages/16/01/`. Names: `observations.json`.

**Exact canonical answer:**

```text
5,8
```

Answer bytes: 3. Answer SHA-256: `22d20804f5c43286bd9001ff2b37f1c5f2fbc7046a8ccea1b87eb03820e61020`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `574b58d50273d0f7c4db16f497bc2f7397595983e8b4bd62a9edc9772e22db26`. This key successfully decrypted stage 17.

### Stage 17

Decrypted HTML SHA-256: `a00f3e36e4923586de82504585c442f6f4adf6d1087be88ae1178a655cd740ba`.

#### Record 1: Road Time Audit

**Source instructions**

```text
Road travel times are fixed positive integers in [2,41], independent of direction. An itinerary total is the sum of each traversed edge, including revisits. Twenty-two totals are false.

Canonical answer: times in printed edge order comma-separated.
```

**Recovery method (`road_time_audit`):** Build an itinerary-by-edge incidence matrix, counting an edge every time it is traversed, including revisits. Fit bounded edge times with an L1 residual linear program, round to candidate integers in [2,41], and verify exactly 22 inconsistent itinerary totals. Emit times in the original printed edge order.

**Attachments:** 1 file(s) in `recovered/stages/17/00/`. Names: `observations.json`.

**Exact canonical answer:**

```text
31,33,9,28,24,12,9,33,5,5,36,40,30,32,28,23,13,4,5,39,12,37,36,24,20
```

Answer bytes: 68. Answer SHA-256: `2fd115aaaaf1ab4bfe1cb361e405e185ebc4454274a37ce2fcd2b1f50b1799d3`.

#### Record 2: Fragmented Seating

**Source instructions**

```text
Ten fictional attendees occupy distinct linear slots numbered zero through nine. Each two-person observation is exact: distance = absolute slot difference, before = a strictly earlier than b, parity = absolute difference modulo 2, gap = minimum absolute difference. Reconstruct the unique arrangement.

Canonical answer: ten attendee IDs from slot zero through nine, comma-separated.
```

**Recovery method (`fragmented_seating`):** Model each person's slot as a bijection and enforce the given before/after, distance, parity and gap relations. Propagate allowable slots and backtrack on the most constrained remaining choice. Validate the completed ordering against every clue and preserve the record's requested serialization.

**Attachments:** 1 file(s) in `recovered/stages/17/01/`. Names: `seating.json`.

**Exact canonical answer:**

```text
2C47SU,JYWZRZ,YU6GG7,GLXWUZ,4KNL8K,33N8CX,6SJMLX,Q5EAHH,4MF5PZ,DA58ZR
```

Answer bytes: 69. Answer SHA-256: `0a8bf6a55127efa8601d089a05ebf258b48ce12cf53d53dfedc8352238db4414`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `4c9d10a3167531767937d5d243715c67c6fd949d1b4deb28d996827b62a5ddb4`. This key successfully decrypted stage 18.

### Stage 18

Decrypted HTML SHA-256: `d0fcae4cb39b9ace167c348e08044f79106607aaabb2f1c3a30fe27497d8ca4f`.

#### Record 1: Sequence Alignment

**Source instructions**

```text
Align two fictional telemetry symbol sequences. Operation M aligns the next symbol of each (cost substitution[a][b]), D consumes only the next first symbol (cost deletion[a]), and I consumes only the next second symbol (cost insertion[b]). Consume both entire sequences in order. Minimize cost, then lexicographically minimize the operation string.

Canonical answer: optimum cost, `|`, the full operation string of D,I,M.
```

**Recovery method (`sequence_alignment`):** Use dynamic programming over consumed-prefix lengths of both sequences, with deletion, insertion and match/substitution transitions carrying their stated costs. Retain (cost, operation string) so equal-cost alignments are broken by the full lexical operation sequence. Require that both input sequences are consumed completely.

**Attachments:** 1 file(s) in `recovered/stages/18/00/`. Names: `alignment.json`.

**Exact canonical answer:**

```text
128|MMMMMMMMMMMMMMMDIMMIMMMDDMMMIMIMMMMMDIMMMMMDMMMMDMMMMMMMIMMMMMMMMDMDMMMMMMMMMMMMMMMDMMMMIMDMMIMMDMMMDIM
```

Answer bytes: 107. Answer SHA-256: `786e2eef8b5400d1805fc86a3429b5bdbe3b2056fbafc5ba48bfa0bf5efd5148`.

#### Record 2: Scarred Inscription

**Source instructions**

```text
Each damaged inscription had fixed original length and nine anonymous copies. Each copy underwent one substitution and exactly one insertion or deletion. Every original character lies in the alphabet. CRC32 is for the original. Reconstruct originals, concatenate in index order, and require every copy within edit distance two.

Canonical answer: all original inscriptions concatenated, no separators.
```

**Recovery method (`scarred_inscription`):** Reconstruct fixed-length candidates compatible with the anonymous copies' insertion/deletion and substitution damage. Use the allowed alphabet and CRC to select originals, but also require every supplied copy to be within edit distance two of the candidate. Concatenate verified originals in index order without separators.

**Attachments:** 1 file(s) in `recovered/stages/18/01/`. Names: `inscriptions.json`.

**Exact canonical answer:**

```text
Z8ANME597K3FGDU7PA2ZDDUZXQMG2SEZHDN762EB4R5SREHEYMS2YQ5GLPPF7XRNVYVP5ZB88M3F8ZHGATGABPJXB4P5FVXFF9H98RVTBEFUQ79YLSV6XA3Y2FVBBXAFYC94PKL6H7MX8YVS6M7NLULCABZYJM4QAPS4TPFACHBFF5ZAZVPGDFB49FSE2T286498XXCSDU24JJR24P8ZJE4QBQUUQLQYTQHKXEURXL5HENYS2PJGSYAL92TRPU22UAJFRP95MCEDZFC5GZ68
```

Answer bytes: 276. Answer SHA-256: `cadcc2f8212697faa9e065af9b98f78a4cb762a987da1a458ae059c0247a65f0`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `dcf6db9c8b0ff02b58d252c7a84e961549751eec07a71d8319549693849d9c78`. This key successfully decrypted stage 19.

### Stage 19

Decrypted HTML SHA-256: `0c2d72b73e9b5ce1350541a32855ddf4a25f003ab9d00e637583880c64081f66`.

#### Record 1: Serial Operators

**Source instructions**

```text
Every letter denotes an unknown affine bijection over F65537. The ordered operation sequence acted on an unknown initial cell.

Canonical answer: decimal initial cell.
```

**Recovery method (`serial_operators`):** Recover each operator's affine coefficients modulo 65537 from calibration probes and verify all remaining probes. Traverse the operation sequence in reverse, applying the modular inverse affine map at each step. Check the recovered initial cell against the supplied answer hash.

**Attachments:** 1 file(s) in `recovered/stages/19/00/`. Names: `observations.json`.

**Exact canonical answer:**

```text
65306
```

Answer bytes: 5. Answer SHA-256: `0330370180bc940df86579ee3099cd0ca10e4a6beebb62faed789d9c1117d792`.

#### Record 2: Oblique Datum

**Source instructions**

```text
Four local survey frames use independent integral invertible affine maps. Thirteen of nineteen calibration correspondences per frame are genuine. Twenty-four ranges give one true integer beacon; twenty ranges describe a coherent false beacon; all other readings are altered. Ranges are global squared Euclidean distances.

Canonical answer: target x,y then | followed by sorted false calibration IDs then | sorted non-true range IDs, comma-separated.
```

**Recovery method (`oblique_datum`):** Recover each local-to-global affine frame from exact consensus among control ties, rather than trusting all controls. Transform station coordinates, derive candidate integer beacon positions by subtracting circle equations, and count exact range support. Reject the coherent false beacon because its support differs from the stipulated genuine count. List every inconsistent tie and range.

**Attachments:** 1 file(s) in `recovered/stages/19/01/`. Names: `observations.json`.

**Exact canonical answer:**

```text
110,494|T001,T003,T004,T012,T016,T018,T103,T106,T109,T113,T115,T116,T200,T211,T213,T214,T215,T218,T306,T307,T308,T312,T315,T318|S006,S007,S008,S009,S010,S011,S012,S013,S014,S015,S016,S017,S106,S107,S108,S109,S110,S111,S112,S113,S114,S115,S116,S117,S206,S207,S208,S209,S210,S211,S212,S213,S214,S215,S216,S217,S306,S307,S308,S309,S310,S311,S312,S313,S314,S315,S316,S317
```

Answer bytes: 367. Answer SHA-256: `2de85f854c1eb73154b1d51f633be144beeb597978252d2842b6084096a146ff`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `47d93ed86807705f523e03f71aad686fa3bb413ad94b8dfd57b21ec805f3b8c8`. This key successfully decrypted stage 20.

### Stage 20

Decrypted HTML SHA-256: `77321dcb0768b248ac6945f75d8a131b4d3e483a62a68c9e2e3e467f23b7b9e3`.

#### Record 1: Copper Ledger: Split Settlement

**Source instructions**

```text
Two fictional payment exports use different transaction identifiers and terminal clocks. The trusted synchronization records give five consistent raw-minus-trusted clock offsets per terminal and one damaged record. Deduplicate identical records by event ID within each collection. A payment matches a clearing credit with the same terminal, short authorization code and rate ID, with `settled_minor` equal to the converted payment amount; the corrected credit timestamp is either the payment timestamp or one tick later. When colliding identifiers occur, the matching respects payment order and corrected credit order within the same terminal/auth/rate/amount group. Every payment has exactly one credit. A rate [n,d] converts a nonnegative minor-unit amount by rounding n*amount/d to the nearest integer, ties upward. Payment debits its source and credits the matched destination. Each refund independently reverses its stated payment amount back to the same source and debits that destination by the separately rounded converted refund amount. Eleven reported closing balances are false.

Canonical answer: the eleven `account:reported-minus-computed` pairs sorted by account and joined by commas. Use signed decimal integers without plus signs.
```

**Recovery method (`copper_ledger`):** Deduplicate transaction IDs, infer each terminal's majority-supported clock offset, and match payment/credit records using their attributes and corrected chronological windows. Convert amounts with the specified integer half-up rounding. Apply refunds individually with their own required rounding, not by rounding an aggregated total. Compute and serialize each requested settlement difference.

**Attachments:** 3 file(s) in `recovered/stages/20/00/`. Names: `balances.json`, `clearing.json`, `merchant.json`.

**Exact canonical answer:**

```text
AC014:92766,AC022:80631,AC027:-77932,AC031:34001,AC033:89967,AC036:-27529,AC043:-47119,AC052:75253,AC053:-36288,AC107:-165,AC112:98760
```

Answer bytes: 134. Answer SHA-256: `1207057b31ae1aa1485d632c9dc33da9fb8820712274da1e6a55f241dbc05cb7`.

#### Record 2: Erased Stripes

**Source instructions**

```text
The archive was written in independent stripes. Each anonymous shard contains a big-endian two-byte stripe number, a lane number, the specified fixed-size block, and big-endian CRC32 of header plus block. Lanes zero through five are data; lane six is their bytewise XOR. Exactly one shard per stripe is lost. Reconstruct data lanes, concatenate in stripe order, remove zero padding and verify the archive digest.

Canonical answer: the 48 ASCII bytes at zero-based offset 256 in the reconstructed stream.
```

**Recovery method (`erased_stripes`):** Validate the CRC-framed data/parity blocks and recover a missing block by XORing the parity with the surviving data blocks. Reassemble blocks in logical order, truncate to the recorded length rather than stripping arbitrary bytes, and verify the complete stream SHA-256. Extract the requested 48-byte ASCII slice.

**Attachments:** 7 file(s) in `recovered/stages/20/01/`. Names: `card.json`, `shards/5ada19366287a89b.bin`, `shards/7ade9652efe41c5b.bin`, `shards/9c1f8776b2ba8838.bin`, `shards/ba14e1f7ff6987d1.bin`, `shards/cdb8e4a619d7d4ee.bin`, `shards/e213468002a5273b.bin`.

**Exact canonical answer:**

```text
FOQ4ZFMDSDP7XFQGCRCC2OS5B7KZIKXHKXEHLUN2JRYKLGWQ
```

Answer bytes: 48. Answer SHA-256: `c60a1ea714e628ddac5ae81f76f349b839656ed5b88071c29a7007128d1bedd4`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `8844447c9aaeae13d0daa3f2078a0a494d2fafeab1e312e62e138d594901620f`. This key successfully decrypted stage 21.

### Stage 21

Decrypted HTML SHA-256: `9d90003dfcd83b2a5b7260502fd81c4ace9d3d9da1e470719844b077a79d38a2`.

#### Record 1: Cold Constellation: Twin Plates

**Source instructions**

```text
A simulated telescope combines two plates, both transformed by arbitrary rotation, positive real scale, translation and possible reflection across the catalog y coordinate. Genuine observations have integer rounding and up to one additional unit of error per measured axis. The five unlabeled fiducial detections belong to the genuine plate and correspond to five distinct stars within the candidate ID list. The genuine plate contains exactly 42 additional catalog-star detections; other observations belong to another plate or background noise. A physically consistent fit has scale within the given range and all genuine matches within the stated Euclidean tolerance. Identify the genuine stars and the actual five fiducial IDs. No external sky catalog is needed.

Canonical answer: the 42 star IDs sorted ascending and comma-separated, then `|`, then the five actual fiducial IDs sorted ascending and comma-separated.
```

**Recovery method (`cold_constellation`):** Enumerate candidate fiducial correspondences and similarity/reflection transforms. Use the farthest fiducial pair to constrain hypotheses, refine with all trusted fiducials, then use nearest-neighbor searches to validate the required catalog/detection match count within tolerance. Require unique catalog matches and serialize the requested star IDs.

**Attachments:** 2 file(s) in `recovered/stages/21/00/`. Names: `catalog.json`, `plate.json`.

**Exact canonical answer:**

```text
S0013,S0014,S0123,S0127,S0144,S0150,S0231,S0259,S0261,S0328,S0347,S0366,S0368,S0378,S0445,S0450,S0462,S0468,S0498,S0499,S0523,S0528,S0569,S0600,S0630,S0699,S0726,S0758,S0814,S0828,S0835,S0851,S0863,S0883,S0885,S0909,S0918,S0950,S0980,S0997,S1069,S1073|S0159,S0258,S0580,S0622,S0781
```

Answer bytes: 281. Answer SHA-256: `8df3dfac40cc932957ac243707bd00dad2147ba0975335fbf275b8109dcc977d`.

#### Record 2: Feedback Alphabet

**Source instructions**

```text
All sequences restart with the same unknown IV. c[i]=m[i]+k[i mod period]+a*c[i-1] mod 251, period 5–10. One calibration cell is wrong.

Canonical answer: ASCII message.
```

**Recovery method (`feedback_alphabet`):** Enumerate the allowed key period and feedback coefficient modulo 251. Use modal key residues across training probes to tolerate the damaged ciphertext samples, infer the shared initial feedback value, and re-encode every probe to verify the actual corruption count. Invert the target recurrence and retain the payload passing its hash.

**Attachments:** 1 file(s) in `recovered/stages/21/01/`. Names: `observations.json`.

**Exact canonical answer:**

```text
S83GMLLV2XPU5LF2P8A8TB7LC9G3VNWE
```

Answer bytes: 32. Answer SHA-256: `233f351083847fab47690c84c60392bf2b6bf0085b0f89c5696c91b253a2d146`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `702908fbd362c800cf26703a7a2e8251cc7a613f2b82e95039fba8e77fa3cce6`. This key successfully decrypted stage 22.

### Stage 22

Decrypted HTML SHA-256: `f8860fc2c53ce24248b2c3de5b0e9805617b8f553874c2a01af5f52a4d6b629e`.

#### Record 1: Glass Orchard: False Plates

**Source instructions**

```text
Four shuffled plate pairs contain differential marks on individually rotated or reflected calibration lattices. In each reference BMP, the three exact BGR fiducial colors on the supplied card mark logical (0,0), (1,0), (0,1), respectively. Several plausible decoy triads use the same colors and geometric pattern. The genuine lattice is a square axis-aligned grid with equal perpendicular integer-pixel basis vectors and all logical cells in bounds. Read logical cells x=1..15,y=1..15 in row-major order. At each center, the hidden bit is the LSB of the XOR of the exposed and reference image's BGR channel `(x+2*y+c) mod 3`, where c is an unknown per-plate offset in {0,1,2}. Bits are MSB-first. The 26-byte frame contains part index (0..2), length (20), twenty ASCII message bytes, then big-endian CRC32 of those first 22 bytes. A fourth frame is a checksum-valid alternate part. Find the three ordered fragments whose concatenation matches the combined CRC on the card.

Canonical answer: the 60-character uppercase message.
```

**Recovery method (`glass_orchard`):** Locate the colored fiducials in each exposed/reference BMP pair and enumerate geometrically valid grid bases. At each grid center, take the least significant bit of the XOR of the selected color channel, with the channel cycling by grid coordinates. Parse the framed ASCII fragment and validate its CRC. A decoy fragment also has a valid local CRC, so choose ordered fragments using the combined-message CRC.

**Attachments:** 9 file(s) in `recovered/stages/22/00/`. Names: `plate-0-exposed.bmp`, `plate-0-reference.bmp`, `plate-1-exposed.bmp`, `plate-1-reference.bmp`, `plate-2-exposed.bmp`, `plate-2-reference.bmp`, `plate-3-exposed.bmp`, `plate-3-reference.bmp`, `plate-card.json`.

**Exact canonical answer:**

```text
ZYZH2EE9W4URLK8HTLW29TMYHPCFXLLCJDNYB6CHC6KXPZ4FCPSKUZBTXJ3H
```

Answer bytes: 60. Answer SHA-256: `e8ada4d4ea6784a6cbdbce85c68d824254bbd5dfffcbd16028dd41b389ef02a2`.

#### Record 2: Coupled Placement

**Source instructions**

```text
Place eleven fictional instruments bijectively at eleven sites. The placement matrix records fixed instrument-site cost (null means forbidden). Pairwise interactions incur additional cost equal to the symmetric interaction coefficient multiplied by Manhattan distance between assigned sites; count each unordered pair once. Establish the unique optimum.

Canonical answer: eleven zero-based assigned site indices in instrument order, comma-separated, `|` minimum decimal cost.
```

**Recovery method (`coupled_placement`):** Search the constrained instrument-to-position assignment exactly. Add fixed costs and already determined pairwise interaction costs incrementally. Use a Hungarian assignment lower bound, augmented with safe remaining pair bounds, to prune branches. Enforce forbidden placements and compare complete assignments by optimum cost and canonical assignment vector.

**Attachments:** 1 file(s) in `recovered/stages/22/01/`. Names: `placement.json`.

**Exact canonical answer:**

```text
4,8,6,0,10,9,7,1,2,3,5|6126
```

Answer bytes: 27. Answer SHA-256: `91f21a8eb414ea365cc1f198d58ae91c792700494586fe8f87aa41eef3f910dd`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `3a4587864f8c8bd4f66adbfd01d65b8bc9289d92c661ac387de93a402d89112a`. This key successfully decrypted stage 23.

### Stage 23

Decrypted HTML SHA-256: `09b36699e99480a337605458d638c4f6a5610b27a7a2ac29c0db3a4f02eb784d`.

#### Record 1: Drifted Public Clocks

**Source instructions**

```text
Each channel clock is an unknown integer quadratic in UTC tick, with positive leading coefficient. Some tie points are false. Each target local tick has a unique nonnegative reference tick below 100000.

Canonical answer: reference ticks in target order comma-separated.
```

**Recovery method (`drifted_public_clocks`):** Fit each clock as an integer quadratic using consistent calibration subsets, then verify it against the full collection of ties and reject the false ones. For every target local tick, solve for its unique nonnegative reference tick below the stated limit. Emit answers in target order, not clock order.

**Attachments:** 1 file(s) in `recovered/stages/23/00/`. Names: `observations.json`.

**Exact canonical answer:**

```text
41553,10246,74002,23264,28241,69873,63874,17889,43875
```

Answer bytes: 53. Answer SHA-256: `2747f11223f7ab50a28393fdb4597e946379086d48e921a0360744fe2434b7a9`.

#### Record 2: Latent Channel

**Source instructions**

```text
A monitoring decoder assigns one hidden state per observation. Transition i to j costs transition_cost[i][j]; assigning observed symbol o to state j costs emission_cost[j][o]. The predecessor before observation zero is start and the final hidden state must equal terminal. Minimize total cost, resolving ties by the lexicographically smallest full state path.

Canonical answer: optimum decimal cost, `|`, full hidden-state label sequence using the supplied state alphabet.
```

**Recovery method (`latent_channel`):** Use Viterbi-style dynamic programming over hidden states, accumulating both transition and emission costs. Enforce the required start and terminal states. Store (cost, complete state path) for each state so equal-cost paths obey the full lexical tie-break.

**Attachments:** 1 file(s) in `recovered/stages/23/01/`. Names: `automaton.json`.

**Exact canonical answer:**

```text
1072|EEBGGEFBCCHCCCCFHCCFEDCCCCFEDHABDBDEGGEEEFBDGEBEEBDEBDCFEGGGEEEEBEFEEDHCFBDCCHCFEFABDBDHADCCFBDCCHHCCCCCCCFEBABGGGGGGEFEFBDCCCCFEEBDEBEEDHCHCCCFEBCFEEBCFBDCABDCFBCHABDCCCCCHABCCCCH
```

Answer bytes: 185. Answer SHA-256: `7b127c1d88dff7e15632e9542fd62dccf80095592aa331a46c2c14c17bb29edb`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `7c254b80b9ba60499c1bc130eb46b629649c037d74acd35faeb569f51300a41f`. This key successfully decrypted stage 24.

### Stage 24

Decrypted HTML SHA-256: `a98181f12c3bb923aa15e11510e08a99bf08930c70532ae6b7e09ac5a11ba953`.

#### Record 1: Black Pendulum: Phantom Clock

**Source instructions**

```text
The instrument follows exact fixed-point mechanics: on tick t, update `v=v+impulse[t]-floor(x/d)` then `x=x+v`. Its secondary sensor samples positions after updates, but the recorded tick has an unknown constant shift k: a record labeled t measures physical tick t+k. A sensor reading is `gain*x+bias`; six readings were replaced by arbitrary different values. The terminal physical position is trusted. All unknown integer bounds and admissible gains appear in the file. Recover the initial state, divisor, terminal velocity, clock shift, sensor gain and bias, and the false readings.

Canonical answer: `initial_x,initial_v,d,final_v,k,gain,bias|` followed by the six corrupted recorded ticks sorted numerically, comma-separated.
```

**Recovery method (`black_pendulum`):** Enumerate allowed divisor and terminal velocity, reverse the exact floor-damped recurrence to recover the candidate position/velocity history, and test gain, bias and clock-shift hypotheses against the sensor observations. Check the stated mismatch count and parameter bounds. The recorded tick zero is after update zero; when history includes the initial state, read index tick+shift+1. This off-by-one changes the canonical answer and next-stage key.

**Attachments:** 1 file(s) in `recovered/stages/24/00/`. Names: `sensor.json`.

**Exact canonical answer:**

```text
97,-5,39,-243,0,5,519|36,68,76,88,104,116
```

Answer bytes: 41. Answer SHA-256: `59afda030d82363d8565ba5733b016ea0e64d6082d044cbcf3228f9ecd778b43`.

#### Record 2: Serpentine Film

**Source instructions**

```text
Row records contain y, exported pixels, and the row mask XOR 17. Odd-numbered rows were scanned in reverse.

Canonical answer: ASCII message.
```

**Recovery method (`serpentine_film`):** Sort row records by y, recover each mask by XORing the stored mask value with 17, unmask the exported pixels, and reverse odd rows. Flatten the restored image in normal row order, map values through the provided alphabet, and verify the ASCII message hash.

**Attachments:** 1 file(s) in `recovered/stages/24/01/`. Names: `observations.json`.

**Exact canonical answer:**

```text
D5OVKUGLMROUSSJK3GUAHYR5BCUAQM4Q
```

Answer bytes: 32. Answer SHA-256: `fa256f08d783e27db2ec172735dd58f5a1949a242ec9ce08c5e9a69a715bf34b`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `b856b89229c3bbbab5e1f23dc92b29bdd46c9144f64aaff2cddbe34f0e4b05ea`. This key successfully decrypted stage 25.

### Stage 25

Decrypted HTML SHA-256: `ba203d97598443764f5e2e6d7efe0ea27fe261582868630ee52ff0e2085aeb6e`.

#### Record 1: Red Dispatch: Shared Rig

**Source instructions**

```text
Fourteen tasks must be performed by seven fictional crews, exactly two tasks per crew, in chosen order. Every task is executed exactly once. The first task begins at max(job earliest, crew ready + initial travel). Its finishing time is start plus duration. The second task begins at max(second earliest, first finish + ordered transfer time). A task must finish by its latest_finish. Fees are crew/job-specific, and null means forbidden. An equipment-marked task reserves the single shared rig at every integer time in [start,finish); rig reservations may never overlap between crews. Start times follow these earliest-start formulas, with no discretionary waiting. Total cost = both fees + the ordered transfer fee + initial travel time times travel_charge, summed across crews. Minimize cost, breaking ties by the lexicographically smallest ordered-pair vector in crew ID order.

Canonical answer: `C00:Jxx>Jyy|C01:Jxx>Jyy|...|C06:Jxx>Jyy|total-cost`, without spaces.
```

**Recovery method (`shared_rig`):** Enumerate every feasible ordered pair of tasks for each crew using the exact earliest-start formulas, forbidden assignments, deadlines, fees and travel charges. Record the half-open integer time slots occupied by rig-requiring tasks. Search one pair per crew as an exact cover of the fourteen tasks while rejecting overlapping rig reservations. Minimize total cost, then compare the ordered-pair vector in crew ID order.

**Attachments:** 1 file(s) in `recovered/stages/25/00/`. Names: `schedule.json`.

**Exact canonical answer:**

```text
C00:J03>J01|C01:J13>J09|C02:J10>J11|C03:J05>J12|C04:J06>J00|C05:J02>J08|C06:J04>J07|10496
```

Answer bytes: 89. Answer SHA-256: `babb4f5e860d92dc3031066736a20268dd812a50d58d09c8e3478f8d80182c3b`.

#### Record 2: Line of Sight

**Source instructions**

```text
Each reading gives a three-dimensional ray start and direction, in one integer coordinate system. Eighteen rays have a common genuine forward intersection, fourteen a coherent decoy, and the remainder unrelated.

Canonical answer: true x,y,z then pipe then all non-true ray IDs sorted comma-separated.
```

**Recovery method (`line_of_sight`):** Generate candidate 3-D intersections from ray pairs using exact rational arithmetic. Check all three coordinates and require nonnegative ray parameters. Count exact forward-ray support to separate the genuine intersection from the coherent decoy, require the prescribed integer solution, and identify every inconsistent ray.

**Attachments:** 1 file(s) in `recovered/stages/25/01/`. Names: `observations.json`.

**Exact canonical answer:**

```text
259,311,312|R18,R19,R20,R21,R22,R23,R24,R25,R26,R27,R28,R29,R30,R31,R32,R33,R34,R35,R36,R37,R38,R39,R40,R41
```

Answer bytes: 107. Answer SHA-256: `caaec653d683156e34fc9c763e87e65ba00a52d288787cfbdf63703ae5e98578`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `fe5de986e9431330d3f00da80768fdaa401398ca6640ab1a2631aa94f53d7950`. This key successfully decrypted stage 26.

### Stage 26

Decrypted HTML SHA-256: `38747f281dd5d36d060a6bbccbd475ad37adf86a5ba2d9b9a24c978386475a9e`.

#### Record 1: Numbered Shares

**Source instructions**

```text
Position fields are x²+17x+9 and x³+3x mod p for x in [1,100]. The third is a degree-11 polynomial, with nine altered observations.

Canonical answer: constant-first coefficients comma-separated.
```

**Recovery method (`numbered_shares`):** Recover evaluation coordinates from the quadratic/cubic position tags, then decode the polynomial shares with Berlekamp-Welch despite the specified corrupt evaluations. Divide the recovered numerator by the error locator exactly, verify all expected agreements, and serialize polynomial coefficients constant-first.

**Attachments:** 1 file(s) in `recovered/stages/26/00/`. Names: `observations.json`.

**Exact canonical answer:**

```text
47090,18221,31557,23156,14094,6367,63465,62071,10376,793,6359,11412
```

Answer bytes: 67. Answer SHA-256: `e9401b01faab10d5f4ac2fdc1a468b3c66c708b2c87ce8f3da8f5fbc0bf04375`.

#### Record 2: Carry Cipher

**Source instructions**

```text
Fixed unknown nonzero a, b and restart S over F257. Each x produces y=a*x+b+S, then S←3*S+5*x+y.

Canonical answer: ASCII message.
```

**Recovery method (`carry_cipher`):** Recover the affine parameters and initial carry state modulo 257 from the known probes, using the stated feedback update rather than treating bytes independently. Re-encode all training data to validate the model. For each target symbol, invert its affine equation using the current state, then update that state before processing the next symbol.

**Attachments:** 1 file(s) in `recovered/stages/26/01/`. Names: `observations.json`.

**Exact canonical answer:**

```text
3VSX7BD7FJPWRRXKHVSPFZH2W8ZGTAC8
```

Answer bytes: 32. Answer SHA-256: `3f176503f0d72ff09102e618f974274ee99be61bb100e642e9c38de74b3bd9ae`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `f0fe779565abcc3527672e34581b3b369eeb1f2fc4c64d1f9737f83569a683bc`. This key successfully decrypted stage 27.

### Stage 27

Decrypted HTML SHA-256: `b3662413b8fe1cc6b5f0d9c59431f41b45b89542232689db5897020583c84a27`.

#### Record 1: Signed Road Register

**Source instructions**

```text
The signed street offsets map identical station labels to one common line. Exactly six extra constraints are false. The stationary origin is the most westerly station.

Canonical answer: station labels from west to east comma-separated.
```

**Recovery method (`signed_road_register`):** Represent every signed difference reading as a row of a graph-incidence matrix, fixing one station to zero to remove the global translation ambiguity. Recover a candidate with minimum L1 residual, verify the required exact bad-reading count, then sort stations by their recovered positions and check the canonical answer digest.

**Attachments:** 1 file(s) in `recovered/stages/27/00/`. Names: `observations.json`.

**Exact canonical answer:**

```text
G533N,UJ7TW,9JPHH,LA9CW,9M4DA,3KRU9,W3CE9,3JZWR,DYZZ8,FBEN3,76RJQ,L6XZH,5J86D,DC9SH,7LGMC,6GRN9,FZ24F,PL94Q,LDNQH,CLRX8,PSWTC,BT529,L55YJ,7KWDB
```

Answer bytes: 143. Answer SHA-256: `2e3bc6ad6254b4b058fbd095a6c198cc448d214a15db64e3e97558b844a89a97`.

#### Record 2: Phase Mesh

**Source instructions**

```text
A fictional mesh records directed phase differences modulo the listed modulus. Every unordered pair has one difference measurement `phase[b]-phase[a] mod p`. The anchored phase is exact. Hundreds of differences were altered. Infer all node phases jointly with redundant cycle evidence and identify the false records.

Canonical answer: node phases in supplied node order, decimal comma-separated, then `|` and all altered edge IDs sorted ascending and comma-separated.
```

**Recovery method (`phase_mesh`):** Use modular edge differences and cycle consistency to recover vertex phases relative to the fixed anchor. Vote over independent paths to resist corrupted edges, then verify the complete graph against the recovered phase vector. Return phases and every inconsistent edge ID in their stated orders.

**Attachments:** 1 file(s) in `recovered/stages/27/01/`. Names: `phase-mesh.json`.

**Exact canonical answer:**

```text
37,85,71,16,64,195,170,248,123,173,127,4,206,100,6,182,87,247,39,223,243,107,205,88,173,235,31,182,31,32,181,76,121,104,105,215,208,56,224,52,94,154,160,245,219,94,34,80,73,179,8,125,92,187,80|E0002,E0007,E0012,E0014,E0015,E0018,E0020,E0022,E0033,E0034,E0035,E0039,E0043,E0044,E0045,E0048,E0050,E0052,E0057,E0061,E0066,E0075,E0084,E0088,E0091,E0094,E0095,E0110,E0112,E0114,E0115,E0116,E0117,E0119,E0125,E0126,E0131,E0145,E0148,E0154,E0156,E0160,E0170,E0179,E0181,E0182,E0183,E0187,E0190,E0199,E0201,E0204,E0216,E0236,E0238,E0242,E0262,E0267,E0270,E0276,E0277,E0281,E0296,E0297,E0299,E0302,E0309,E0312,E0314,E0319,E0325,E0332,E0347,E0356,E0361,E0372,E0377,E0378,E0388,E0392,E0395,E0397,E0402,E0405,E0406,E0421,E0424,E0439,E0443,E0451,E0460,E0461,E0463,E0468,E0470,E0495,E0496,E0500,E0502,E0504,E0508,E0510,E0514,E0515,E0516,E0530,E0533,E0534,E0538,E0546,E0547,E0552,E0561,E0569,E0571,E0582,E0598,E0609,E0610,E0615,E0617,E0624,E0626,E0629,E0632,E0638,E0640,E0645,E0655,E0661,E0665,E0678,E0679,E0682,E0684,E0690,E0694,E0698,E0706,E0712,E0718,E0725,E0734,E0736,E0749,E0754,E0764,E0767,E0773,E0781,E0786,E0791,E0801,E0808,E0816,E0818,E0820,E0831,E0832,E0843,E0846,E0857,E0859,E0860,E0866,E0867,E0869,E0872,E0874,E0881,E0884,E0887,E0899,E0923,E0925,E0942,E0944,E0953,E0954,E0958,E0959,E0960,E0961,E0963,E0970,E0971,E0972,E1005,E1006,E1007,E1038,E1060,E1065,E1067,E1072,E1075,E1079,E1085,E1086,E1087,E1094,E1095,E1096,E1107,E1112,E1122,E1124,E1129,E1130,E1134,E1155,E1163,E1169,E1172,E1173,E1176,E1189,E1193,E1195,E1197,E1201,E1218,E1222,E1227,E1248,E1252,E1255,E1260,E1262,E1265,E1267,E1269,E1290,E1292,E1298,E1302,E1305,E1317,E1324,E1325,E1340,E1341,E1343,E1357,E1373,E1374,E1383,E1386,E1403,E1406,E1411,E1413,E1417,E1429,E1435,E1444,E1451,E1453,E1456,E1464
```

Answer bytes: 1752. Answer SHA-256: `ed17c4e0112b291c212773ed78b14f17e1d77b3ed009219bb824c19a79355226`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `43d989b7ed5945c2ed647f0f9caa1427742bfd425b946921717d00be2a88ed59`. This key successfully decrypted stage 28.

### Stage 28

Decrypted HTML SHA-256: `ba61c2ba5a57fc45a0c5f9fccd991fc9c5c34ab270e7f6a459b8f0c17fc9c0ae`.

#### Record 1: Mutual Preference

**Source instructions**

```text
Two sets have nine fictional participants. Preferences list opposite participants in strict best-to-worst order, indexed from zero. A bijection is stable if no unmatched pair both prefer one another to their current partners. Among stable bijections minimize placement costs, then lexicographically minimize right-partner vector in left order.

Canonical answer: optimum cost, `|`, nine right indices comma-separated.
```

**Recovery method (`mutual_preference`):** Enumerate feasible one-to-one matchings while pruning any blocking pair already implied by assigned partners. Check stability globally for each complete candidate, then minimize the placement cost and use the requested partner-index vector for equal-cost tie-breaking.

**Attachments:** 1 file(s) in `recovered/stages/28/00/`. Names: `preferences.json`.

**Exact canonical answer:**

```text
1968|1,4,3,7,5,6,0,2,8
```

Answer bytes: 22. Answer SHA-256: `fe018c641d17776a88fe98bce53d63c4da1b0db911479c5744ff2a4151efde1c`.

#### Record 2: Quiet Carrier: Overlapping Frames

**Source instructions**

```text
Two overlapping fictional spread-spectrum frames were recorded. Signed little-endian 16-bit samples represent each chip repeated an unknown base number of times, with one extra sample on every p-th chip (counted from one, reset at each frame). The unmodulated pilot alternates signs chip by chip and exposes the timing pattern. The frames use unknown 31-chip candidate codes and polarity, and start in the stated interval. Each begins with the uncoded supplied sync bits. The payload is encoded nibble by nibble using Hamming(7,4) with parity at positions 1,2,4 and data bits MSB-first at positions 3,5,6,7; the codewords are interleaved column-major (all first bits, then all second bits, etc.). Some codewords were deliberately corrupted by one bit. Despread, deinterleave and correct. Only the genuine frame's decoded final four bytes are a big-endian CRC32 of its preceding 32 ASCII characters.

Canonical answer: the 32-character message.
```

**Recovery method (`quiet_carrier`):** Infer chip timing and periodic extra samples from the alternating pilot. Search allowed starts, spreading codes and polarities by correlation with the sync. Despread the frame, undo the seven-way bit interleave, and correct each Hamming(7,4) codeword using its syndrome. Reassemble bytes in the specified bit order; a valid CRC selects the genuine message among overlapping frames.

**Attachments:** 3 file(s) in `recovered/stages/28/01/`. Names: `capture.i16`, `pilot.i16`, `receiver.json`.

**Exact canonical answer:**

```text
CLMSPLP4PCDHLHHTF9STM7VBGPL87RD8
```

Answer bytes: 32. Answer SHA-256: `5f3d52e1614fc5c3f661c5924fd3368d5e06a0dbeaabc57489c2313e23cda466`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `867452ba13df598e2ad3129ead5f095eddc25e3339fb4388022ab11f5b35c869`. This key successfully decrypted stage 29.

### Stage 29

Decrypted HTML SHA-256: `7cf5ae1457982e3a6337ad9e924fad5e25b170e86a1e109ca37ea67306d7d03d`.

#### Record 1: Root Register

**Source instructions**

```text
An exact monic degree-nine polynomial splits into nine distinct linear factors over the given prime field.

Canonical answer: roots sorted and comma-separated.
```

**Recovery method (`root_register`):** Evaluate the supplied monic polynomial at every residue of the stated prime field using vectorized Horner evaluation with exact modular arithmetic. Collect all required distinct roots, sort them numerically and verify the serialized answer hash.

**Attachments:** 1 file(s) in `recovered/stages/29/00/`. Names: `observations.json`.

**Exact canonical answer:**

```text
32382,71854,83339,175899,284708,425686,438193,531085,822180
```

Answer bytes: 59. Answer SHA-256: `42b30b03767f8e6fcccecd4e9d170721da28afc4cddc1da05dc4fa4a13126cd7`.

#### Record 2: Circular Multiplication

**Source instructions**

```text
One unknown invertible circular-convolution kernel over F257 acts on every 17-cell observation. Terminal zero bytes are padding.

Canonical answer: ASCII message.
```

**Recovery method (`circular_multiplication`):** Construct modular linear equations for the unknown circular-convolution kernel from the probes. Solve over F257, validate every training convolution, then build and invert the circulant map for each target block. Remove only the permitted terminal zero padding and check the recovered ASCII payload digest.

**Attachments:** 1 file(s) in `recovered/stages/29/01/`. Names: `observations.json`.

**Exact canonical answer:**

```text
F3DHH8Q4S4BNUZ7SUZYRTAA3858HKX5Y
```

Answer bytes: 32. Answer SHA-256: `1a91e0e6ef27f418a4fa09b1202217091d9f3257ecb706f2a5721411bdf6a06e`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `d5a592a211ee7ae37c221acc8b1ab2a9edb44994f4a5ed93f559c38687ea734b`. This key successfully decrypted stage 30.

### Stage 30

Decrypted HTML SHA-256: `410d07dfdccd942ab4ab6d7ea1f252462023ce6f9166f1aee680c049738c5922`.

#### Record 1: Two Half-Rounds

**Source instructions**

```text
An eight-bit word is split into nibbles L,R. Two unlabeled 16-entry functions F,G implement L←L XOR F(R), then R←R XOR G(L).

Canonical answer: ASCII message.
```

**Recovery method (`two_half_rounds`):** Use known plaintext/ciphertext nibble pairs to recover the two complete lookup tables of the alternating XOR half-rounds. Verify table consistency and all probes. Invert the second half-round before the first when decoding the target bytes, then check the message hash.

**Attachments:** 1 file(s) in `recovered/stages/30/00/`. Names: `observations.json`.

**Exact canonical answer:**

```text
9DUB384Q6SD58N8T69MJ6RJBEV8DZ9A7
```

Answer bytes: 32. Answer SHA-256: `e2710f5e76f3f23d2223105cccc77725bcbdf387aa532e4269e1d46617269900`.

#### Record 2: Polyform Foundry

**Source instructions**

```text
A rectangular plate with missing cells was assembled from the supplied irregular polyforms. Each shape is defined by local cells and may be rotated, reflected and translated. All pieces must be used once, must not overlap, and must cover every non-hole board cell. An anchor point lies inside its indicated piece. Recover the unique exact cover.

Canonical answer: for each piece, `id:x.y,x.y,...` with its covered global cells sorted by row then column. Join pieces in ID order by `|`. Coordinates are zero-based.
```

**Recovery method (`polyform_foundry`):** Enumerate each piece's distinct rotations and reflections, then every legal translation containing its anchor and avoiding holes or other pieces' anchors. Convert board cells and piece usage into an exact-cover problem. Backtrack on the least-supported uncovered constraint and require a unique full cover. Sort each piece's global cells by row, then column.

**Attachments:** 1 file(s) in `recovered/stages/30/01/`. Names: `foundry.json`.

**Exact canonical answer:**

```text
2X6Y7:4.2,5.2,4.3|4F5D2:4.6,3.7,4.7,4.8|5R536:8.4,8.5,7.6,8.6,7.7,8.7|69YXS:2.2,3.2,2.3,3.3|7VXMW:0.5,1.5|89VRQ:2.8|92J22:8.2,8.3|92WYS:1.2,0.3,1.3|D7AZS:0.4,1.4,2.4,3.4,3.5,3.6|FCFUL:0.0,1.0,2.0,0.1,1.1,2.1|FP843:2.5,2.6,2.7|GPGGH:6.6,6.7,5.8,6.8,7.8|H7389:0.6,1.6,0.7,1.7,1.8|H9KLJ:3.1|HUU9G:4.4,4.5,5.5,5.6|MFMQS:5.3,6.3,5.4,6.4,7.4|N8UZH:8.0|NURHG:6.0,6.1|RWJWN:5.7|S7S6R:7.0,7.1,8.1,6.2,7.2,7.3|YQUJA:4.0,5.0,4.1,5.1
```

Answer bytes: 421. Answer SHA-256: `329d401d8b83634888d2a189ced6c5f05c1a7d06a60730bd2f650e7eb04a9195`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `36812712b14f5ad1523fd6b9f74c511c0550d711d32f9d2d3f8e319f3fa9efab`. This key successfully decrypted stage 31.

### Stage 31

Decrypted HTML SHA-256: `354cfaa2526fe006a17b082f7e933eff9f101bbe73c05085b74484680f78a98f`.

#### Record 1: Factory Interlock

**Source instructions**

```text
Five fictional jobs have three ordered operations `[machine,duration]`. Each machine performs one at a time. Build a dispatch sequence by selecting a job's next operation, scheduling it at max(job ready,machine ready), and updating both to completion. Every operation must appear. Minimize makespan, then select lexicographically smallest full dispatch sequence of job indices.

Canonical answer: minimum makespan, `|`, fifteen zero-based job indices comma-separated.
```

**Recovery method (`factory_interlock`):** Enumerate legal operation dispatches respecting each job's internal order and machine availability. Place dispatched operations at their earliest allowed starts, maintain the current makespan and prune dominated schedules. Select the minimum makespan and then the required lexical dispatch vector.

**Attachments:** 1 file(s) in `recovered/stages/31/00/`. Names: `job-shop.json`.

**Exact canonical answer:**

```text
38|0,2,0,2,0,3,1,3,4,1,1,2,3,4,4
```

Answer bytes: 32. Answer SHA-256: `cb435991fe0f3d6c8ba500530425069f5c60e383c22371eb8b4cc933d7c0c868`.

#### Record 2: Last Logbook: Anonymous Media

**Source instructions**

```text
Two fictional storage media surrendered anonymous halves of expedition journal payloads. Amber holds the first 18 characters and obsidian the next 18; neither half retains its record ID. Each medium has an unknown constant clock offset determined by its synchronization records (twelve correct, three incorrect per medium). A genuine fragment's corrected timestamp differs by at most two ticks from its header's time. Some fragments and headers are damaged or false, and alternate valid journal forks exist. A header digest is lowercase SHA-256 of UTF-8 `id|sequence|time|payload|parent`, with sequence and time decimal and literal vertical bars. Establish valid header/payload combinations, then recover the chain with consecutive sequences from zero through 41, ending at the trusted terminal digest and beginning at genesis.

Canonical answer: the 42 genuine record IDs in chronological order, comma-separated, followed by `|` and lowercase SHA-256 of the concatenation of the 42 full payloads in chronological order (no separators).
```

**Recovery method (`last_logbook`):** Recover majority clock offsets for the anonymous media streams. Pair compatible payload halves near each header's corrected timestamp and validate the full record digest, which includes identity, sequence, time, payload and parent. Follow the trusted terminal digest back to genesis, verify the sequential chain and timestamps, and hash the concatenated genuine payload.

**Attachments:** 3 file(s) in `recovered/stages/31/01/`. Names: `amber.json`, `headers.json`, `obsidian.json`.

**Exact canonical answer:**

```text
X3RPUHKCXQGQ,79MSBW8ZAE6K,RVUL8K3CXAYB,B33PKCFAJ6ZT,MD8VDJJWY6V5,PJZQ75YY6H4L,8T5JYDP3JYET,NFM2F9G6SF2V,Z9V7RCCP34BD,ZL754VQF839Y,QC5QHJ48PYBL,RZK4Q4N78MKP,TZZN94TNLQJF,PV7L2U6CS9F9,QPZGTMFD83UF,DVPNMXLPAVJ9,5Y3YYRH5ZVWC,8F7QKAS72TJN,YYMKJGULDJBZ,E769KQG7LQRD,RFPG4GTDU79F,E67J39JFHCGP,ABRW8GGCSMB8,TJVY97FKBU5Z,ESHBN3DC4PZP,V4UQNWC87SF4,MP9A65QQUK3C,HBJN6V6QA4TX,MZ97UALN64HG,4KZZQUKV5N4L,8VAZUL6RX2GA,C759GWANNN5J,QTAARXGA499G,8BFGUTGWM5FU,AQUR6BV89SJY,KWAY2GW9NBNF,5MSYJMN6C5H4,HXF7FHYXUZRN,D7FRZ5FCXJZG,8225DG5FPAQR,3PGU9MQCUVRH,JAGMDMYG499J|cb83beecfae7064f71d24f5c8441e3ade4833ce8664e1e26b52d787e6df5a731
```

Answer bytes: 610. Answer SHA-256: `a53d14c9a24995b85c63d3ead338be82446497422be5b53553a0a862141a22e7`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `79042163a02182fa96c759bf274cc9777e0875ca59e91b0ec6fe265fe51dfe72`. This key successfully decrypted stage 32.

### Stage 32

Decrypted HTML SHA-256: `b134387c8b4ecaf575b5edd44654cefa76654fea3c90336929cfa01cd36d6adc`.

#### Record 1: Rotated Bit Bus

**Source instructions**

```text
A fixed bit permutation and XOR mask act on each 32-bit cell. Nine probe outputs contain one incorrect bit. Target cells hold little-endian ASCII.

Canonical answer: ASCII message.
```

**Recovery method (`rotated_bit_bus`):** Infer every output bit as one permuted input bit XOR one polarity by minimizing Hamming disagreement across the known probes. Require a bijective bit mapping and verify that the specified damaged probes each contain only one flipped bit. Invert target words, serialize little-endian bytes and validate the ASCII payload hash.

**Attachments:** 1 file(s) in `recovered/stages/32/00/`. Names: `observations.json`.

**Exact canonical answer:**

```text
C9GK4NQMTUA2R97KED9AUUE5HXAS3F3Y
```

Answer bytes: 32. Answer SHA-256: `f55ea754e45bd663cb1b42ea9ec82b1bc97ec9d8020b34d1c3016297a28988e3`.

#### Record 2: Residue Chronicle

**Source instructions**

```text
A fictional modular clock bank records the same nonnegative integer below 2^150. Each prime channel reports `(gain*integer+bias) mod p` with its own nonzero gain and bias. Two calibration test vectors per channel are damaged. Five main capture channels are also false. Recover all calibrations, reconstruct the integer from consistent residues within its bit bound and verify SHA-256 of its 19-byte big-endian representation.

Canonical answer: decimal recovered integer, `|`, the five corrupt capture channel IDs sorted ascending comma-separated.
```

**Recovery method (`residue_chronicle`):** Recover each modular channel's affine calibration while rejecting its damaged probes. Convert target readings to residues, then reconstruct the bounded integer from consistent channel subsets with the Chinese remainder theorem. Use the prescribed byte representation and hash to select the genuine integer and report false channel IDs.

**Attachments:** 2 file(s) in `recovered/stages/32/01/`. Names: `captures.json`, `channel-calibration.json`.

**Exact canonical answer:**

```text
1424853402060826337081387636061939508562035509|C04,C05,C10,C12,C14
```

Answer bytes: 66. Answer SHA-256: `8e41ffe729614b892cd7470a26afd0c36fd8034044a86f2de47594d17ff886cd`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `0badbb4a778f49cbef2ca1cdbfb93651251abf4f0720876b738ba0f6ac668a4d`. This key successfully decrypted stage 33.

### Stage 33

Decrypted HTML SHA-256: `8195fc6386d50082f9051a04a3e280bd6dfd8fd02354d9fb0fa6afe574bb9349`.

#### Record 1: Fractional Press

**Source instructions**

```text
A fictional compressor recursively subdivides the half-open interval [0,1) into adjacent subintervals in alphabet order, proportional to supplied positive weights. Each next symbol selects its own subinterval. The final tag is the exact rational integer represented by tag_hex divided by 2^denominator_power, strictly inside the encoded interval. Recover the specified number of characters and validate CRC32. Avoid precision loss.

Canonical answer: full decoded message.
```

**Recovery method (`fractional_press`):** Decode the arithmetic-coded message using exact rational intervals, not floating-point approximations. Refine the current interval according to the supplied symbol weights and binary rational tag for the known message length. Check the final decoded message with its CRC.

**Attachments:** 1 file(s) in `recovered/stages/33/00/`. Names: `press.json`.

**Exact canonical answer:**

```text
BKMVW6G8RCHPJW56LZ87QTB28LQZZB79YHU95BSZR596PLHMEXLXBV7M4CXJ97MLBPSTPC49EQX6C4LX7YAPKYNFBCWMRMMM
```

Answer bytes: 96. Answer SHA-256: `80983bb5a4c52a15f7219511fa5918af2ca7f3efca16a0db7d75685210ebb18c`.

#### Record 2: Walking Survey

**Source instructions**

```text
The traveller's four direction symbols are rotated and possibly reflected relative to the base map. Exactly seven terrain readings are false. All steps remain on the map.

Canonical answer: start x,y then pipe then end x,y.
```

**Recovery method (`walking_survey`):** Enumerate all dihedral interpretations of the direction commands and all feasible starting cells. Follow each candidate path, compare its terrain sequence including the initial cell with the readings, and retain the model with the prescribed number of false observations. Serialize the required start/end result and check its digest.

**Attachments:** 1 file(s) in `recovered/stages/33/01/`. Names: `observations.json`.

**Exact canonical answer:**

```text
10,17|9,19
```

Answer bytes: 10. Answer SHA-256: `cd1640b0d8b6befe3ec04dfcf95838924af506a6ebbd3cbab9dc156bd9cae9ed`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `a8d4611674e992c563c79501ea5767939c9693f79a62f3469065489e49838885`. This key successfully decrypted stage 34.

### Stage 34

Decrypted HTML SHA-256: `4fe2abb3cd1a4a357fbab832b0e7e2505207b32cbf7acf88051f0a50d5518c29`.

#### Record 1: Unwritten Parities

**Source instructions**

```text
A damaged binary detector image has sixty-three missing cells. Each parity observation lists the row-major cell indices participating in its XOR. Every listed parity and known cell is trusted. Reconstruct the unique full 13-by-13 image and validate the CRC32 of its row-major ASCII binary digits.

Canonical answer: 169 binary digits in row-major order, no separators.
```

**Recovery method (`unwritten_parities`):** Substitute all known image cells into the trusted XOR parity equations, then solve the remaining binary variables by Gaussian elimination over GF2. Require enough independent constraints for a unique assignment, rebuild the complete row-major binary image and validate its CRC.

**Attachments:** 1 file(s) in `recovered/stages/34/00/`. Names: `parity-card.json`.

**Exact canonical answer:**

```text
1101011000010100001110011001100110000010101001010101100111101001111001000101011010100111011001010111010100001001111100011011110010010001011110000111101110101111111110010
```

Answer bytes: 169. Answer SHA-256: `bf144c497e903b778d011cb144183ba7e54545db0658c925dc7cfb38c703f095`.

#### Record 2: Mosaic of Salt: Damaged Tesserae

**Source instructions**

```text
Forty-nine original raster tesserae form a 7-by-7 mural. Each PPM image may have been rotated by a multiple of 90 degrees. Reflections are forbidden. Read the 22 non-corner pixels on each edge clockwise around a tile. The distance between two adjoining edges is the sum of absolute RGB channel differences after reversing the second edge sequence, and must be at most the card's threshold. Dark exterior edges (all edge channels <=6) must face out and may never face another tile. The exterior has no other edge types. Edge motifs repeat and carry independent small damage; one plausible match does not identify a unique neighbor. The trusted upper-left tile ID fixes global rotation. Reconstruct the unique valid placement and orientation of every tile.

Canonical answer: 49 `tile-ID:k` entries in row-major order, comma-separated. k is the number of clockwise quarter turns needed to rotate the supplied image into its final orientation (0 through 3).
```

**Recovery method (`mosaic_salt`):** Extract each tile's clockwise edge samples excluding corners and enumerate its four rotations. Neighboring edges must be compared in opposite traversal directions using the allowed L1 damage tolerance; dark outer borders constrain perimeter domains. Apply adjacency arc consistency, tile all-different propagation and the anchor, then branch on the smallest domain and require a unique arrangement. Serialize tile ID and clockwise rotation count.

**Attachments:** 50 file(s) in `recovered/stages/34/01/`. Names: `mural-card.json`, `tiles/28QA8GA6.ppm`, `tiles/2NANJUT8.ppm`, `tiles/3MTQ6JJK.ppm`, `tiles/52934N3T.ppm`, `tiles/5AGPY45K.ppm`, `tiles/5KN2NBB6.ppm`, `tiles/5LCZFBFY.ppm`, `tiles/6WDUWUTX.ppm`, `tiles/799V94B3.ppm`, `tiles/93M45NEY.ppm`, `tiles/9H5W7DYG.ppm`, `tiles/AR8PENU4.ppm`, `tiles/B5SNM3CT.ppm`, `tiles/BH4MXC9M.ppm`, `tiles/BVDKYLVQ.ppm`, `tiles/C5GPWQKA.ppm`, `tiles/CY62R9K4.ppm`, `tiles/DFHYCJER.ppm`, `tiles/E7KZ6ZXS.ppm`, `tiles/EW9WHEVF.ppm`, `tiles/F3SZ38YB.ppm`, `tiles/FHJFZETR.ppm`, `tiles/FTV35SDK.ppm`, `tiles/HEK5HFJ8.ppm`, `tiles/J2FYSX64.ppm`, `tiles/JZ9Z7YM9.ppm`, `tiles/K7G3ZX9K.ppm`, `tiles/KA4XTA4C.ppm`, `tiles/KLVJZZ8P.ppm`, `tiles/MNU82Z89.ppm`, `tiles/N3GCBC92.ppm`, `tiles/N8B53UWU.ppm`, `tiles/NVXESCA5.ppm`, `tiles/PHTHQAPD.ppm`, `tiles/Q42TLVML.ppm`, `tiles/QACW9NK3.ppm`, `tiles/T9L8P2V3.ppm`, `tiles/TKGZCU5Y.ppm`, `tiles/TYW6E4XQ.ppm`, `tiles/ULZDD29F.ppm`, `tiles/VR6PFGHC.ppm`, `tiles/VU3T8J4A.ppm`, `tiles/VYNLNLY7.ppm`, `tiles/W3M6KRTE.ppm`, `tiles/WS5BHL94.ppm`, `tiles/XAK9GHFL.ppm`, `tiles/Y3ZE5YKW.ppm`, `tiles/YK5FV4NL.ppm`, `tiles/YW5JBRNW.ppm`.

**Exact canonical answer:**

```text
JZ9Z7YM9:1,VU3T8J4A:0,VYNLNLY7:3,W3M6KRTE:2,799V94B3:3,93M45NEY:0,BH4MXC9M:0,3MTQ6JJK:0,5KN2NBB6:2,28QA8GA6:1,J2FYSX64:0,BVDKYLVQ:2,WS5BHL94:0,KLVJZZ8P:2,52934N3T:2,YW5JBRNW:1,MNU82Z89:2,XAK9GHFL:0,ULZDD29F:2,9H5W7DYG:1,FTV35SDK:3,TKGZCU5Y:2,YK5FV4NL:3,T9L8P2V3:1,6WDUWUTX:2,5AGPY45K:3,B5SNM3CT:2,KA4XTA4C:3,CY62R9K4:2,N8B53UWU:0,Q42TLVML:2,FHJFZETR:1,AR8PENU4:0,Y3ZE5YKW:2,F3SZ38YB:0,QACW9NK3:1,TYW6E4XQ:2,EW9WHEVF:1,VR6PFGHC:3,C5GPWQKA:2,E7KZ6ZXS:2,K7G3ZX9K:0,NVXESCA5:0,2NANJUT8:0,DFHYCJER:0,N3GCBC92:2,HEK5HFJ8:0,PHTHQAPD:1,5LCZFBFY:3
```

Answer bytes: 538. Answer SHA-256: `7d9fc611efb4d0daf0062d49681e5190f4e57ccd6bc58b1ea7bb23e8f7918656`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `20c83b3a810fc980df6814bcd51acc59f335855a56552397f8f64586dc70d6c7`. This key successfully decrypted stage 35.

### Stage 35

Decrypted HTML SHA-256: `54ee356ede89bbdf77d36a34b815a3b42f2d5b86d89142fd1ff8ec37523f8c5b`.

#### Record 1: Balanced Severance

**Source instructions**

```text
Partition the fictional graph's vertices into two sets of eleven. Vertex zero lies on the left. Every quota group imposes its exact count of left vertices. Each weighted edge contributes its weight iff its endpoints are on opposite sides. Minimize the total cut weight, then choose the lexicographically smallest ascending left vertex vector among ties.

Canonical answer: minimum cut cost, `|`, left vertex indices in ascending decimal comma-separated order.
```

**Recovery method (`balanced_severance`):** Enumerate fixed-size left partitions containing the required anchor vertex, using bitmasks and class-quota population counts to prune. Compute the weight of every crossing edge exactly once. Choose the minimum cut and then the lexicographically smallest sorted left-vertex list.

**Attachments:** 1 file(s) in `recovered/stages/35/00/`. Names: `partition.json`.

**Exact canonical answer:**

```text
1335|0,2,4,7,8,10,11,12,15,16,20
```

Answer bytes: 32. Answer SHA-256: `b48133a3ff1436fc83312f477d1c2fbf19f324035b0c207b608566cde1b7c287`.

#### Record 2: Meridian Ash: Broken Datum

**Source instructions**

```text
Three survey crews use different local coordinate datums. Each local-to-global transformation is a signed axis permutation, a positive integer scale from the control-point card, and an integer translation. Ten control-point correspondences per frame are genuine. The remaining correspondences may be internally misleading. The range surveys refer to squared Euclidean distances in the global datum. Exactly nineteen readings describe the same genuine beacon at integer coordinates within [-2048,2048]^2; another substantial cluster describes a false beacon. Establish the true datums and recover the genuine beacon.

Canonical answer: `x,y|` followed by all corrupted control-point IDs sorted and comma-separated, then `|` followed by all corrupted range IDs sorted and comma-separated.
```

**Recovery method (`meridian_ash`):** Enumerate the permitted signed 2-D axis maps and scales for each frame, using translation consensus to reject damaged ties. Transform the range stations to global coordinates. Generate exact integer intersections from circle differences and count support to distinguish the genuine beacon from a coherent false one, then report all bad control and range IDs.

**Attachments:** 2 file(s) in `recovered/stages/35/01/`. Names: `control-points.json`, `surveys.json`.

**Exact canonical answer:**

```text
-10,-742|AT02,AT06,AT11,AT13,BT02,BT06,BT11,BT13,CT02,CT06,CT11,CT13|R01,R02,R03,R04,R07,R08,R09,R10,R11,R12,R13,R14,R15,R16,R21,R22,R24,R25,R26,R28,R30,R32,R33,R36,R38,R40,R41,R42,R43,R44,R46,R47,R48,R49,R50,R51,R53,R55,R56,R57,R58,R59,R60,R61,R63,R64,R65
```

Answer bytes: 256. Answer SHA-256: `5788b1ec9f5fd1b15488c749f1ce6946ff42fbca7ae708f9fc7ccd4889bec278`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `8c22f4441f6dc8657e13ced2694ad75dfd3ae6d8eca2ab612a06dd31edbb11e2`. This key successfully decrypted stage 36.

### Stage 36

Decrypted HTML SHA-256: `c44b1b0b6962341a8f566419fe2683e52d1ec466bcb8f137669f783575705735`.

#### Record 1: State Bus

**Source instructions**

```text
Each row lists state,input,output,next-state. Every state has a distinct input-to-output bijection. Target input began at state zero.

Canonical answer: input symbols with no separators.
```

**Recovery method (`state_bus`):** Starting from the specified initial state, invert each observed output through the state's bijective output table, emit the corresponding input symbol, and advance to its next state. Validate the full recovered input stream against its hash.

**Attachments:** 1 file(s) in `recovered/stages/36/00/`. Names: `observations.json`.

**Exact canonical answer:**

```text
0021113231220211120012030000022000012223221321120120123322232030011132320213013222300
```

Answer bytes: 85. Answer SHA-256: `9c5337378ecdcc8ae4eb74e39a852262369d2dcdec0f7d40261d9c7338747ec5`.

#### Record 2: Matching Vault

**Source instructions**

```text
Two anonymous fictional registries describe the same 23 objects. Each left record has five canonical integer channels. The right registry applies an unknown axis permutation, independent signs and fixed offsets, then corrupts one arbitrary channel of each record. Two calibration vectors are additionally damaged. Infer the axis transform and uniquely match records by agreement on the other four channels.

Canonical answer: sorted left records as `leftID:rightID`, comma-separated.
```

**Recovery method (`matching_vault`):** Recover the channel permutation, signs and offsets by robust calibration consensus. Compare corrected records with the rule that exactly one channel is corrupted in each true pair. Solve the resulting unique one-to-one pairing and serialize the required matched IDs.

**Attachments:** 2 file(s) in `recovered/stages/36/01/`. Names: `left-register.json`, `right-register.json`.

**Exact canonical answer:**

```text
4E5M3MX:PS2GW9Q,72Q9QY4:BN5N5JE,765EEUM:5CTNAFD,8SLN5YF:QM43NQV,APU5EL4:YXCNYSK,BV4AAXG:JQ2TRW5,DL2GEAA:WA25HSU,EVKK65V:7V2ELEJ,G6K9QES:VKXNS3F,JTN2FHD:9YPL3RW,KDE5889:HT5FY2Q,MBK4GQ7:XN4M2XF,N26WFF4:R765T2T,NDCPP25:58XHVZM,P5FXMV3:WBPVJR2,PMVB8UN:X75JTBP,PR64FTD:9URVT4R,QCSDZ6H:3NPH35Q,QNZFEC2:WYGTLG9,W5TDZZM:EDX6BT5,XC697PF:7F4Y293,XSVRVSJ:MJ259U2,XTLH3GS:SWZH7LP
```

Answer bytes: 367. Answer SHA-256: `00571ae981e657ca3f85f0375e199c21f2335988fd1d11647841d82fa2179d94`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `e0c858f5654d03ae12cb07f74089193e2921ee754a46a4eecdfcc0532f05a3d8`. This key successfully decrypted stage 37.

### Stage 37

Decrypted HTML SHA-256: `2a029a93bd8d66da0fe361c09f1659981353e09ad49fe64d68f73e5f5e72e0ee`.

#### Record 1: Composite Register

**Source instructions**

```text
The same unknown invertible affine map over F257 generated all exports. Five probe exports have one erroneous cell. Terminal zero cells are padding.

Canonical answer: ASCII message.
```

**Recovery method (`composite_register`):** Infer the shared affine transformation over F257 while rejecting probe exports with one bad cell. Validate the full matrix and offset against the prescribed errors, invert the transformation for the target blocks, remove permitted zero padding and check the ASCII payload hash.

**Attachments:** 1 file(s) in `recovered/stages/37/00/`. Names: `observations.json`.

**Exact canonical answer:**

```text
G93HA9GUB6KWRNHB5EYDATRGC6KCWSYC
```

Answer bytes: 32. Answer SHA-256: `5ef93136f286633297e0a726957a551320c47aad8e6b879009bf3f6d5cd0225d`.

#### Record 2: Network Projection

**Source instructions**

```text
An unknown unweighted undirected network with no self-loops transmits the sum of input probe values at each vertex's adjacent vertices. The exported measurement bus permutes canonical vertex positions. Two complete label-calibration observations are damaged, and each output channel has sparse false probe measurements. Recover the entire edge list and export permutation.

Canonical answer: edges as `Vxx>Vyy` with smaller ID first, sorted and comma-separated, `|` canonical zero-based indices in exported slot order, comma-separated.
```

**Recovery method (`network_projection`):** Recover the output-label permutation from noisy calibrations, then solve for each node's bounded binary adjacency row using robust L1 fitting across the probes. Round only to candidate 0/1 values and verify the exact observation errors. Require a zero diagonal and symmetric adjacency matrix before serializing the edges and export permutation.

**Attachments:** 1 file(s) in `recovered/stages/37/01/`. Names: `network.json`.

**Exact canonical answer:**

```text
V00>V01,V00>V19,V00>V21,V01>V02,V01>V06,V02>V03,V02>V12,V02>V13,V02>V21,V03>V04,V03>V21,V03>V23,V04>V05,V04>V18,V04>V19,V04>V20,V04>V22,V05>V06,V05>V14,V05>V15,V06>V07,V06>V19,V06>V24,V07>V08,V07>V11,V07>V12,V07>V13,V07>V17,V07>V22,V08>V09,V08>V16,V08>V19,V08>V24,V09>V10,V09>V22,V10>V11,V11>V12,V11>V13,V11>V19,V11>V20,V12>V13,V12>V15,V12>V18,V13>V14,V13>V17,V14>V15,V14>V18,V15>V16,V16>V17,V16>V19,V16>V21,V17>V18,V17>V19,V18>V19,V18>V23,V19>V20,V20>V21,V20>V24,V21>V22,V22>V23,V23>V24|1,4,9,14,17,3,21,18,20,13,11,6,5,8,0,12,10,7,22,15,24,2,23,16,19
```

Answer bytes: 552. Answer SHA-256: `daaadb291854b2fed8a419dca924468ce952303c045843f18d73004ecb48af76`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `7519eb6064c2ca8eec267566e1bb2dd077e73018dbfafd666eb0ad487f31100b`. This key successfully decrypted stage 38.

### Stage 38

Decrypted HTML SHA-256: `260d3139808d73420a0609cab5222aba6ec6b90618526df43bcd626465b11c6c`.

#### Record 1: Prism Matrix

**Source instructions**

```text
A fictional six-channel encoder works over the field on the calibration card. The export bus permutes the six physical outputs. The label card contains three damaged label comparisons. Each other calibration pair is an input stimulus and exported output of one shared invertible affine map, with nine corrupted outputs. The capture chains blocks: add the previous canonical output (or initial_feedback for block zero) to the six plaintext symbols modulo the field, then apply that affine map. The exported block is permuted. Recover the capture message and identify the nine damaged calibration IDs. The supplied alphabet indexes the field elements from zero.

Canonical answer: the plaintext, `|`, damaged calibration IDs sorted ascending and comma-separated.
```

**Recovery method (`prism_matrix`):** First resolve the noisy channel-label permutation. Fit the six-channel affine transformation over F31 by seeded sample-and-consensus trials, then verify the precise set of corrupt calibrations. Invert each capture block while subtracting the previous canonical output required by feedback, decode through the provided alphabet and check the CRC. Include bad calibration IDs.

**Attachments:** 2 file(s) in `recovered/stages/38/00/`. Names: `calibration.json`, `capture.json`.

**Exact canonical answer:**

```text
CXQTOB3XJT6BIX6AVYQHXBYJFELN52NJSSYGXW22XFLKO2Q6Q2TWP3KAN66VSZVTALKBXIAZQVHKFL|K01,K07,K16,K21,K22,K24,K25,K29,K34
```

Answer bytes: 114. Answer SHA-256: `8cbd2635f7f4994297fc78cb781e39e2decc8582596839c15902c4cfb03e6033`.

#### Record 2: Feedback Cell

**Source instructions**

```text
One unknown modular linear state update S←a*S+b*input over F65537 applies at every step. Nine or more probe states are available.

Canonical answer: decimal initial state.
```

**Recovery method (`feedback_cell`):** Solve for the recurrence coefficients modulo 65537 from exact transition probes and validate them all. Starting with the final state, process the supplied inputs backward using the modular inverse multiplier. Verify the recovered initial state's decimal hash.

**Attachments:** 1 file(s) in `recovered/stages/38/01/`. Names: `observations.json`.

**Exact canonical answer:**

```text
40972
```

Answer bytes: 5. Answer SHA-256: `6394f6f8c21e782a2499a5f252fda290a05e0a22c940167f6f7955b039da7fd2`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `d93f53b5d7d62d5a265ba17779e23dd0e88634e78841c448b68e85c394cca988`. This key successfully decrypted stage 39.

### Stage 39

Decrypted HTML SHA-256: `479317f4061f8f4690fe67c3b05164cbeb8d37dd8e75199ca59499f2d0284d0a`.

#### Record 1: Sealed Cargo

**Source instructions**

```text
Pack fifteen fictional cargo items into identical containers of given capacity. Incompatible item pairs cannot share a container. Minimize container count, then sort the zero-based item indices inside each container, sort container vectors lexicographically, and select the lexicographically smallest complete vector.

Canonical answer: minimum count, `|`, comma-separated item indices in each container, containers separated by semicolons.
```

**Recovery method (`sealed_cargo`):** Solve the minimum-bin packing problem with both capacity and incompatibility constraints. Enumerate feasible groups and search exact covers of all items, pruning by capacity and remaining-bin lower bounds. Compare equal-bin solutions using the canonical sorted container groups rather than discovery order.

**Attachments:** 1 file(s) in `recovered/stages/39/00/`. Names: `cargo.json`.

**Exact canonical answer:**

```text
7|0;1,2,5;3,4;6,7;8,9,13;10,11;12,14
```

Answer bytes: 36. Answer SHA-256: `3c6d4b2f9083fe0768845ec4c5ca18577eeaca04408b2bd11926846ffe819081`.

#### Record 2: Ghost Instrument: Coupled Sensors

**Source instructions**

```text
Two fictional instruments share an affine integer model with eight input features and nine coefficients (intercept first, each in [-27,27]). A exports exact readings in canonical feature order, but more than half its rows come from a coherent alternate model. B stores an unknown permutation of the same feature order, and reports `floor((gain*model(x)+bias)/quantum)*quantum`. B also contains alternate-model rows. Three feature-calibration pairs and five gain-calibration readings are corrupted. The reported bad counts specify how many rows each genuine model must reject. Find the B permutation (at each B index, which zero-based canonical index it stores), the gain and bias, the genuine coefficients and all rejected A/B IDs. Never assume the majority model of A is genuine.

Canonical answer: nine coefficients comma-separated, `|` the eight permutation indices comma-separated, `|gain,bias|` then all rejected IDs in ASCII ascending comma-separated order.
```

**Recovery method (`ghost_instrument`):** Infer the second sensor's export permutation and quantized gain/bias calibration first. Generate bounded integer affine-model hypotheses from the first sensor, then test them against both datasets. The first sensor has a coherent false majority, so do not choose a model solely by maximum support there: require the exact stipulated agreement counts in both instruments. Serialize parameters and all bad IDs.

**Attachments:** 3 file(s) in `recovered/stages/39/01/`. Names: `calibration.json`, `instrument-a.json`, `instrument-b.json`.

**Exact canonical answer:**

```text
-10,3,18,20,9,-25,-10,-18,-20|3,5,2,4,6,0,1,7|3,-52|A004,A005,A006,A009,A012,A017,A018,A023,A025,A026,A027,A028,A029,A030,A034,A035,A038,A039,A041,A042,A043,A044,A045,A046,A047,B000,B001,B004,B007,B009,B012,B013,B016,B017,B023,B025,B030,B032,B033,B035,B038,B041,B051,B053,B054,B057,B074,B077,B078,B079,B082,B086,B087,B093,B097,B098,B101,B105,B106,B107,B108,B109
```

Answer bytes: 361. Answer SHA-256: `2a50c624800c176efe64d25a537cbf703b07f9f69c33f63882677a1bf9e03d12`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `519c93acfaf23bbad176139a49f673719f0364e1ea41c82261d730ae822f8496`. This key successfully decrypted stage 40.

### Stage 40

Decrypted HTML SHA-256: `6ac88b9f6dcca2394a293b9adee99b80faaf236ac1f0e4cdbbe2cf7a31044122`.

#### Record 1: Adjacent Powers

**Source instructions**

```text
The permutation is a single cycle of 43 labels. Probe columns are input,p^k(input),p^(k+1)(input) for fixed unknown k. Targets are one-step images.

Canonical answer: preimages in order comma-separated.
```

**Recovery method (`adjacent_powers`):** Learn the permutation's successor mapping directly from adjacent powers in each probe. Verify that the recovered map forms the required full cycle and reproduces all calibrations. Use that cycle to invert target powers and serialize the recovered inputs.

**Attachments:** 1 file(s) in `recovered/stages/40/00/`. Names: `observations.json`.

**Exact canonical answer:**

```text
5,36,5,37,31,33,24,11,35,23,36,33,13,16,30,22,39,21,37,29,10,42,4
```

Answer bytes: 65. Answer SHA-256: `47c3f6a56ca47c5cafe7c9f02699d9c77dd426a18f58625cbc32ba9166aab452`.

#### Record 2: Reordered Alphabet

**Source instructions**

```text
An export used base32 with a permuted printable alphabet and omitted padding. Calibration examples show original bytes as hex and rendered strings. Shuffled numbered text records include damaged retransmissions, with CRC32 of the rendered content. Infer the alphabet, keep the CRC-valid records, join in number order, restore standard base32 padding and verify the archive digest.

Canonical answer: the 48 ASCII bytes at zero-based offset 256 in the reconstructed stream.
```

**Recovery method (`reordered_alphabet`):** Infer the permuted Base32 alphabet from the known raw/rendered examples. Filter transmission chunks by CRC, order and deduplicate them, translate the full rendered payload to the standard alphabet, and add Base32 padding only afterward. An equals sign may be a real symbol in the permuted alphabet, not padding. Decode, check size/hash and extract the requested ASCII slice.

**Attachments:** 2 file(s) in `recovered/stages/40/01/`. Names: `card.json`, `records.json`.

**Exact canonical answer:**

```text
KSIXVCZJKRYQUMXW24TM3L7LXF6RQJFOOCDKTGYW45IHOTO2
```

Answer bytes: 48. Answer SHA-256: `4c4f98d1ae061637107f49ab3f6f2517d0069a29e627ef2f8e598741edd08803`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `fe124272cffa0f424f2a69f16c96e907f2f9a5133753c7f5030cbec958201fa0`. This key successfully decrypted stage 41.

### Stage 41

Decrypted HTML SHA-256: `cbf407132a0b07ee229f87916fd4c26c01946ed728d7de90e480936c47bd5979`.

#### Record 1: Overlapping Export

**Source instructions**

```text
Each record gives its global starting index and cyclic left rotation. The 16-cell fragment wraps around a 101-cell source. Overlap is exact.

Canonical answer: requested cells comma-separated.
```

**Recovery method (`overlapping_export`):** Undo each fragment's circular rotation, place its values at the specified positions in the circular source, and require every overlap to agree. Ensure complete coverage before reading the requested positions and checking the answer hash.

**Attachments:** 1 file(s) in `recovered/stages/41/00/`. Names: `observations.json`.

**Exact canonical answer:**

```text
35,149,233,132,89,68,143,229,135,248,206,193,53,191,12,41,33,145,67,68,247,206
```

Answer bytes: 78. Answer SHA-256: `a001ed24b9811ca67289a5775553b3a3541df4bc4f460e703bb51956e146413a`.

#### Record 2: Exponent Ledger

**Source instructions**

```text
Each channel has an unknown odd exponent in [1,65535]. The calibration base has order 65536. Target symbol j uses channel j mod 8; symbols are ASCII.

Canonical answer: ASCII message.
```

**Recovery method (`exponent_ledger`):** Build a discrete-log table for the stated primitive base modulo 65537. Use the known calibration pairs to recover the odd exponent maps, invert each exponent modulo the group order 65536, and decode the target values. Check the resulting ASCII message digest.

**Attachments:** 1 file(s) in `recovered/stages/41/01/`. Names: `observations.json`.

**Exact canonical answer:**

```text
W4N5BK8NX444EFN3DEFZJ3HKS8VV75NX
```

Answer bytes: 32. Answer SHA-256: `d623a7255b06eebb635d0d1ebf8b33ad3f4f92297274ac8fa052d798fe992c33`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `6a0036bf579a81aeff81d7c54c68538b172efd5fb50f8c214156bcdc5058c5f0`. This key successfully decrypted stage 42.

### Stage 42

Decrypted HTML SHA-256: `57a37ea3e133ced1ce4d62e74b1d7f012322773324d43c3671716e028bef619a`.

#### Record 1: Causal Order

**Source instructions**

```text
A fictional incident register preserves partial precedence constraints and two checksum-like linear positional moments for each of six disjoint four-record groups. Event positions are numbered zero through 23. A group slot_sum is the sum of its four event positions, while weighted is the sum of (1-based alphabetic member rank) times event position. All constraints are exact. The final CRC32 of the comma-separated ordered event IDs is trusted. Reconstruct the unique chronology consistent with all evidence.

Canonical answer: all 24 event IDs in chronological order, comma-separated.
```

**Recovery method (`causal_order`):** Sort groups by their slot sums and use the minimum-sum property to prove each group occupies its next contiguous block. Enumerate within-group permutations consistent with the weighted moment and local precedence constraints. Combine them, enforce every cross-group precedence relation, and use the trusted order CRC to identify the unique chronology.

**Attachments:** 1 file(s) in `recovered/stages/42/00/`. Names: `chronology.json`.

**Exact canonical answer:**

```text
XYB47472,9SK4KQCR,D2VWDP7H,D5K4A4X5,YV3TLKS7,XCHX3B7V,A5DA9GGS,H9RYRDZU,DKKSMX99,58J92UC4,LHC67LU4,84THUVFK,2SBZHKB7,LHNWRVYY,HV5YWASU,9ZMAX4KQ,YV3R95XF,STLC3792,7CC5YUFG,RKWCE4GL,LS3VU8BH,Z7HJWUE8,4UW8RCRR,5W3RUMWZ
```

Answer bytes: 215. Answer SHA-256: `2df08b8a46db1a5586c06784e0b2b6cc1f7aa7c4fe15559368951dd05e22cb96`.

#### Record 2: Subset Transcript

**Source instructions**

```text
A 34-bit vector with exactly 15 set bits generates the weighted sum and sum of cubed one-based indices.

Canonical answer: selected zero-based indices sorted and comma-separated.
```

**Recovery method (`subset_transcript`):** Split the candidate indices into halves and enumerate subset count, weighted sum and sum of cubed one-based indices. Meet in the middle on the exact complementary triple, rebuild the selected index list, and check its serialized SHA-256. The index cubes are one-based even when array storage is zero-based.

**Attachments:** 1 file(s) in `recovered/stages/42/01/`. Names: `observations.json`.

**Exact canonical answer:**

```text
3,4,7,9,12,15,16,18,20,22,24,27,29,31,33
```

Answer bytes: 40. Answer SHA-256: `cf11bf8eaab293308b62db5f67fe544fca48a8eb65c068d1391a129a7b7aed9e`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `819fdfacecc5ec8a69b589e7717b4866300963b0a868445e9500d69f3af72875`. This key successfully decrypted stage 43.

### Stage 43

Decrypted HTML SHA-256: `a7fa0f9d4f3a516feb66857432ad854677c0c82a65f84e23cbb7d0fba9c1ab64`.

#### Record 1: Congruence Matrix

**Source instructions**

```text
Every row supplies a linear congruence in the same five integers in [0, product of all moduli). Exactly three rows per table are false.

Canonical answer: five decimal integers comma-separated.
```

**Recovery method (`congruence_matrix`):** For each prime-field table, fit the unknown vector from candidate independent equation subsets and accept only the stipulated full-table consensus. Combine each coordinate's residues across primes by the Chinese remainder theorem, then verify the required canonical answer hash.

**Attachments:** 1 file(s) in `recovered/stages/43/00/`. Names: `observations.json`.

**Exact canonical answer:**

```text
729190190,289510446,912297378,7448794,325980412
```

Answer bytes: 47. Answer SHA-256: `b48f8086d0621188a7362b55eb94084c2efc50fb5b6ddc0a0c6ee707548c28ba`.

#### Record 2: Alias Notebooks

**Source instructions**

```text
Each alias denotes a different base location. Exactly eleven of thirty attributed observations are false in every alias record; base signatures are authentic.

Canonical answer: base location labels in printed alias order comma-separated.
```

**Recovery method (`alias_notebooks`):** Build candidate alias/location pairs from the exact required Hamming distance between their attribute vectors. Solve the resulting bipartite perfect matching by minimum-domain backtracking and require uniqueness. Emit location labels in the original alias order rather than sorted matching order.

**Attachments:** 1 file(s) in `recovered/stages/43/01/`. Names: `observations.json`.

**Exact canonical answer:**

```text
8FN4SA,XHDK8E,E54QRW,3Q8HE4,2932SJ,2FAHJT,HRA882,74QQ8H,QDUMJ8,YNPKLM,YK2FEM,H8BUXR,YX3PPU,5G9X9K,2F5D23,J4ZM8S,NSMFBM,4MLZXQ,GN84FL,YGUW46,JQDUHS,6FXQFW
```

Answer bytes: 153. Answer SHA-256: `3e254b282a109721a57a7e39a182a0a33ac22096b4760aa6aec3ff2eaa18d3b8`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `b9c7f0978e97682aaf83d9e7d5b08e82283c89e2d5a7a13cffccd3586850e80d`. This key successfully decrypted stage 44.

### Stage 44

Decrypted HTML SHA-256: `252438d2c18601dff53a3cb88906c38f8e81a6afff3d66a114af466a19e4bb28`.

#### Record 1: Archive of Echoes: Broken Directory

**Source instructions**

```text
The archive directory was lost, leaving anonymous binary block fragments from two format revisions. Both headers are eight bytes. Revision A layout is little-endian `parent_tag:u8, ordinal:u8, payload_length:u16, plaintext_crc32:u32`; revision B layout is big-endian `plaintext_crc32:u32, ordinal:u8, parent_tag:u8, payload_length:u16`. No header identifies the revision. The stored payload is XOR-whitened with the single byte `(parent_tag XOR (ordinal*29)) & 255`. Undo whitening, then interpret A's pairs as count,value and B's as value,count; zero counts are invalid. Expand runs, then undo bytewise XOR-delta coding (each delta XOR previous plaintext byte, initially zero). Only internally valid CRC32 blocks qualify. Ordinal is the genuine block position modulo 8. The parent tag is the low byte of the previous genuine block's CRC32; the first parent tag is zero. Some checksum-valid alternatives deliberately collide in that low byte. Use the trusted terminal CRC, block count and full archive SHA-256 on the card to identify the genuine chain.

Canonical answer: all genuine plaintext blocks concatenated in order.
```

**Recovery method (`broken_directory`):** Decode both supported binary fragment revisions, including endian conventions, whitening, run-length representation and delta coding, and validate their local CRCs. Local ordinal and truncated-parent fields collide, so reconstruct candidate parent chains under the trusted block count and terminal value, and accept only the complete archive with the trusted SHA-256.

**Attachments:** 159 file(s) in `recovered/stages/44/00/`. Names: `directory-card.json`, `fragments/000.bin`, `fragments/001.bin`, `fragments/002.bin`, `fragments/003.bin`, `fragments/004.bin`, `fragments/005.bin`, `fragments/006.bin`, `fragments/007.bin`, `fragments/008.bin`, `fragments/009.bin`, `fragments/010.bin`, `fragments/011.bin`, `fragments/012.bin`, `fragments/013.bin`, `fragments/014.bin`, `fragments/015.bin`, `fragments/016.bin`, `fragments/017.bin`, `fragments/018.bin`, `fragments/019.bin`, `fragments/020.bin`, `fragments/021.bin`, `fragments/022.bin`, `fragments/023.bin`, `fragments/024.bin`, `fragments/025.bin`, `fragments/026.bin`, `fragments/027.bin`, `fragments/028.bin`, `fragments/029.bin`, `fragments/030.bin`, `fragments/031.bin`, `fragments/032.bin`, `fragments/033.bin`, `fragments/034.bin`, `fragments/035.bin`, `fragments/036.bin`, `fragments/037.bin`, `fragments/038.bin`, `fragments/039.bin`, `fragments/040.bin`, `fragments/041.bin`, `fragments/042.bin`, `fragments/043.bin`, `fragments/044.bin`, `fragments/045.bin`, `fragments/046.bin`, `fragments/047.bin`, `fragments/048.bin`, `fragments/049.bin`, `fragments/050.bin`, `fragments/051.bin`, `fragments/052.bin`, `fragments/053.bin`, `fragments/054.bin`, `fragments/055.bin`, `fragments/056.bin`, `fragments/057.bin`, `fragments/058.bin`, `fragments/059.bin`, `fragments/060.bin`, `fragments/061.bin`, `fragments/062.bin`, `fragments/063.bin`, `fragments/064.bin`, `fragments/065.bin`, `fragments/066.bin`, `fragments/067.bin`, `fragments/068.bin`, `fragments/069.bin`, `fragments/070.bin`, `fragments/071.bin`, `fragments/072.bin`, `fragments/073.bin`, `fragments/074.bin`, `fragments/075.bin`, `fragments/076.bin`, `fragments/077.bin`, `fragments/078.bin`, `fragments/079.bin`, `fragments/080.bin`, `fragments/081.bin`, `fragments/082.bin`, `fragments/083.bin`, `fragments/084.bin`, `fragments/085.bin`, `fragments/086.bin`, `fragments/087.bin`, `fragments/088.bin`, `fragments/089.bin`, `fragments/090.bin`, `fragments/091.bin`, `fragments/092.bin`, `fragments/093.bin`, `fragments/094.bin`, `fragments/095.bin`, `fragments/096.bin`, `fragments/097.bin`, `fragments/098.bin`, `fragments/099.bin`, `fragments/100.bin`, `fragments/101.bin`, `fragments/102.bin`, `fragments/103.bin`, `fragments/104.bin`, `fragments/105.bin`, `fragments/106.bin`, `fragments/107.bin`, `fragments/108.bin`, `fragments/109.bin`, `fragments/110.bin`, `fragments/111.bin`, `fragments/112.bin`, `fragments/113.bin`, `fragments/114.bin`, `fragments/115.bin`, `fragments/116.bin`, `fragments/117.bin`, `fragments/118.bin`, `fragments/119.bin`, `fragments/120.bin`, `fragments/121.bin`, `fragments/122.bin`, `fragments/123.bin`, `fragments/124.bin`, `fragments/125.bin`, `fragments/126.bin`, `fragments/127.bin`, `fragments/128.bin`, `fragments/129.bin`, `fragments/130.bin`, `fragments/131.bin`, `fragments/132.bin`, `fragments/133.bin`, `fragments/134.bin`, `fragments/135.bin`, `fragments/136.bin`, `fragments/137.bin`, `fragments/138.bin`, `fragments/139.bin`, `fragments/140.bin`, `fragments/141.bin`, `fragments/142.bin`, `fragments/143.bin`, `fragments/144.bin`, `fragments/145.bin`, `fragments/146.bin`, `fragments/147.bin`, `fragments/148.bin`, `fragments/149.bin`, `fragments/150.bin`, `fragments/151.bin`, `fragments/152.bin`, `fragments/153.bin`, `fragments/154.bin`, `fragments/155.bin`, `fragments/156.bin`, `fragments/157.bin`.

**Exact canonical answer:**

```text
TCFTD3AAF7JLCV3DEYG2Q9H5WSCZWANT47YZF9XGUT8T8UURNUPCRMA8T2GJ8FEPJTR9GMTGMVR2FSGBZR94W2T57G7NE4E3E9TM5KMWYYK7PDT3L4Q9B3GYHXNDNQAAZ89KGPGSWU29UR99H3Z5S584VCQY484UPR4HKMEJ6WRG9UJHSW3DKA7REUDUTC22Z7SFQDWS287UPDX5XA7DXHBS7XXB72XY73G6QGH2AXMNE27TSY2WC3NX9YQ4LMFEGHR8RCHW82KKD5JQVLEHDT4P96SF5BKXBW762P3VBVG5UUEW8WMHC5QSB7SJDZ52JELP4UHKUT6LX539DMY32P6PDUBMKPXPAV5WRE9DUFQDBEHWPWG342ENMMBWV29RSWMC6H3TYBFBTA76Q7QUBMJDNDYFYW7XDKAHBFUWFDFXKF77WSMHFN329LUTAVXUHSA4ESDDA5UL8G24NNJQ8YNC9LWEQGVZMSWDJS9GTLXSKU4G27VF9X8NYX44WFTV8GQEBJFCJCSA5UAM3UXCQHXL2FUP9VETE4EYLVHBJVFWCVUGB3ZP8F63FXXKT2CFXHMVY5D4EA8D2RKR6YM6L5DP6ESSCNECVAZ3CAAY8FW2PYYHQBK2FS7L936D5YGRT9XL8YQHKNYZAXZVMD3N2BUG38WQ3QPXKFUG7KE3VE6XBPH6VX7UG7SFD98F7MX6MB6EELGYVAJEUW6PMET28F9LNM4Y78TMDFE45QPCXERNHS28TAM8E5L9BKSLMH5A7QN5ULAWNWUFYPWR6FWZQPUTNDDFV4RAPTJHNXQ3SX6VSDTLBFAPT4TRTU72X7YHWFKT5XQZPCJK4YRJR7NCDSUT5LRH26G3NS5PBJQJEW9GBXG4W59Y7TUJLMYNUTA4K2AKJTQUAFV6WEUAP5F7F3WKVCWUBBMDH23SBUZZP9P4HZP238K2RWNTA3V9CPDV
```

Answer bytes: 960. Answer SHA-256: `ceb95869e2a1987e12b2a2cd0b9ec9c3132895e72648ade33232618c114f5df7`.

#### Record 2: Blackout Timetable

**Source instructions**

```text
A fictional transit network's gate schedule file was lost. For a gate with unknown period p, phase a and open span s, departure t is legal exactly when `(t-a) mod p < s`. Phase is canonical in [0,p); span is a positive integer less than p. Calibration tests contain the stated number of false binary observations per gate. Infer each schedule. Route starts at the first node at tick zero, visits both listed checkpoints, ends at the last node and must use all four colors within the resource and deadline budgets. Edge records are `[id,origin,destination,toll,duration,energy,risk,color,gate]`. Wait until the earliest legal departure. Changing edge color incurs change_fee, first color incurs no fee. The first checkpoint grants a voucher used exactly once on a later edge of permit_color, reducing that toll by permit_discount, floored at zero. Minimize toll, then arrival, then lexicographic node sequence, then voucher edge ID.

Canonical answer: gate schedules `tag:period,phase,span` in tag order joined by semicolons, `|`, route nodes joined by `>`, `|voucher-edge-ID|cost|arrival`.
```

**Recovery method (`blackout_timetable`):** Enumerate every allowed period, phase and open span for each gate, retaining its unique schedule with the specified observation-error count. Expand the gate labels on the route network into these recovered timing parameters, then solve the constrained transit problem using the Violet Transit search and tie-breaks. Include both schedules and route in the canonical answer.

**Attachments:** 2 file(s) in `recovered/stages/44/01/`. Names: `gate-experiments.json`, `network.json`.

**Exact canonical answer:**

```text
G00:6,2,4;G01:6,3,5;G02:7,0,6;G03:4,1,1;G04:7,6,1;G05:6,0,3;G06:6,5,2;G07:8,4,7;G08:8,1,1|N00>N01>N05>N11>N15>N20>N24>N26>N27>N31>N35|Q083|169|70
```

Answer bytes: 145. Answer SHA-256: `574b82345052404aeb92d97d503f5bd11dbc9940a6f7e7149d07885badfcf4c1`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `f1964e5b0b0cc5c93d2600dca868f0d791aaf88199811128e5562a25c2325f1b`. This key successfully decrypted stage 45.

### Stage 45

Decrypted HTML SHA-256: `215dbfdd8efe9f43f816e14cbf5bcbb054b8ab52811aa9edcb526d2cd7da0e8a`.

#### Record 1: Hidden Dendrite

**Source instructions**

```text
A fictional hierarchical branching structure produces an ultrametric dissimilarity between leaf markers: each pair reports the positive height of its most recent common ancestor. All internal merge heights are distinct. The structure is binary. Seven shuffled measurements exist for each pair, including two altered values. Reconstruct the complete hierarchy and establish all internal merge heights. A cluster is represented by the full set of descendant leaf IDs.

Canonical answer: each internal merge as `height:leaf,leaf,...` with leaf IDs sorted ascending, all merges joined by semicolons in increasing height order.
```

**Recovery method (`hidden_dendrite`):** Take the modal value among repeated measurements for each leaf pair, removing the two altered observations. Reconstruct the ultrametric hierarchy by processing merge heights, verify the distinct binary merges against all true pair distances, and serialize each internal cluster by its full sorted descendant set in increasing height order.

**Attachments:** 1 file(s) in `recovered/stages/45/00/`. Names: `echo-ranges.json`.

**Exact canonical answer:**

```text
9:L26,L31;19:L23,L29;28:L03,L05;34:L21,L22;40:L13,L27;51:L18,L25;64:L06,L16;71:L02,L11;81:L03,L05,L09;88:L15,L21,L22;94:L04,L26,L31;101:L06,L16,L30;107:L12,L17;123:L18,L19,L25;136:L02,L11,L15,L21,L22;147:L03,L05,L09,L10;160:L07,L24;176:L03,L05,L09,L10,L18,L19,L25;189:L02,L11,L15,L21,L22,L28;197:L12,L13,L17,L27;200:L03,L05,L09,L10,L18,L19,L23,L25,L29;212:L00,L20;226:L03,L05,L09,L10,L12,L13,L17,L18,L19,L23,L25,L27,L29;240:L03,L05,L09,L10,L12,L13,L14,L17,L18,L19,L23,L25,L27,L29;245:L00,L06,L16,L20,L30;259:L07,L08,L24;267:L03,L05,L07,L08,L09,L10,L12,L13,L14,L17,L18,L19,L23,L24,L25,L27,L29;271:L01,L04,L26,L31;281:L02,L03,L05,L07,L08,L09,L10,L11,L12,L13,L14,L15,L17,L18,L19,L21,L22,L23,L24,L25,L27,L28,L29;297:L00,L02,L03,L05,L06,L07,L08,L09,L10,L11,L12,L13,L14,L15,L16,L17,L18,L19,L20,L21,L22,L23,L24,L25,L27,L28,L29,L30;304:L00,L01,L02,L03,L04,L05,L06,L07,L08,L09,L10,L11,L12,L13,L14,L15,L16,L17,L18,L19,L20,L21,L22,L23,L24,L25,L26,L27,L28,L29,L30,L31
```

Answer bytes: 955. Answer SHA-256: `78598898c802703e8e2db90ed0113f24dcf381b7687ae4f064ed90872599d093`.

#### Record 2: Locked Circuit: Clockwork Labyrinth

**Source instructions**

```text
Navigate from S to X, starting at time zero. # is impassable. The first entry into each a,b,c tile picks up its one consumable key; revisiting does not replenish it. The first entry into door A,B,C consumes the corresponding key and permanently opens that door. Switches 1,2,3,4 toggle their own bit on every entry. ! requires all four bits set, % requires bits 1 and 3 set, and ? may be entered only if arrival time modulo 5 is 0 or 1. Entering ~ terrain costs three time units; any other orthogonal move costs one. Wait W on the current tile costs one, does not toggle or collect anything, and is allowed even on a gate. X can be entered only with all keys picked up, all doors permanently open and all switch bits set. Start with no keys, no open doors and all bits off. Find the minimum-time valid route within the time limit. Break ties by lexicographic move string over D,L,R,U,W.

Canonical answer: `time|movement-string`, using only D,L,R,U,W for movement.
```

**Recovery method (`locked_circuit`):** Run A* on position, picked-up key mask, permanently opened-door mask, switch mask and time modulo five. Model waits separately: they consume time without triggering tile effects. Enforce key consumption, gate conditions at arrival, terrain costs and the complete exit condition. Use an admissible relaxed landmark-tour bound and compare equal-cost move strings lexicographically. The recovered optimum has time 83.

**Attachments:** 1 file(s) in `recovered/stages/45/01/`. Names: `labyrinth.json`.

**Exact canonical answer:**

```text
83|RRRRRUUDDRRRRRRURRDRRLLUULUUUURLLLULLLLDLLLLDLLLDURRRURRRRURUUUULUUDLLDDDLLLL
```

Answer bytes: 80. Answer SHA-256: `8aba039b0da7da1476e6d968a368eaf46911cc20a9c09029b169d4facf8dffe5`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `d27de9d5cded5c30cbf5b09a7453954e5486ed230d2b0c7149f12194f5171820`. This key successfully decrypted stage 46.

### Stage 46

Decrypted HTML SHA-256: `3109b3ffe6f429f3a6fc82ed3981f5d9a6030bbfbb33e6d75d599b350e179ed7`.

#### Record 1: Mixed Radix

**Source instructions**

```text
The bases supply least-significant-first mixed-radix digits. A fixed unknown export permutation acts on all digit vectors.

Canonical answer: decimal integer.
```

**Recovery method (`mixed_radix`):** Expand each known calibration integer into least-significant-first digits using the supplied bases. Identify the fixed export permutation from all calibration vectors, unpermute the target digits and reconstruct the integer with cumulative radix weights. Check the decimal answer hash.

**Attachments:** 1 file(s) in `recovered/stages/46/00/`. Names: `observations.json`.

**Exact canonical answer:**

```text
2737318623669
```

Answer bytes: 13. Answer SHA-256: `70699e4a747f4d5abcdc04a9a6dfb1c608c59a322b15d4f9815a477b77719d40`.

#### Record 2: Relative Datum

**Source instructions**

```text
Five local 3-D survey frames have signed axis permutations, positive integer scales and integer offsets into global frame F0, whose transformation is identity. All ties are local-to-local. Each frame-pair has thirteen correspondences and ten exact ties. Recover frame transforms from the overlap network. Range records describe squared Euclidean distances in the global frame. Seventeen stations describe the true integer beacon, fifteen describe a coherent false beacon, and three readings were altered. Establish the unique in-bounds true beacon and all damaged tie/range records.

Canonical answer: `x,y,z|` corrupted control IDs ascending comma-separated, `|` corrupted range IDs ascending comma-separated.
```

**Recovery method (`relative_datum`):** Anchor F0 at the identity and propagate local-to-global transforms through the overlap graph. Enumerate signed axis permutations and allowed scales, using exact translation consensus for the ten genuine ties per frame pair. Transform range stations, solve candidate 3-D sphere intersections with exact determinant arithmetic, and select the beacon with 17 genuine ranges rather than the coherent 15-range decoy. List all inconsistent controls and ranges.

**Attachments:** 2 file(s) in `recovered/stages/46/01/`. Names: `beacon-ranges.json`, `relative-control.json`.

**Exact canonical answer:**

```text
570,385,-1112|01T02,01T07,01T11,03T02,03T07,03T11,12T02,12T07,12T11,14T02,14T07,14T11,23T02,23T07,23T11,34T02,34T07,34T11|S01,S03,S04,S05,S06,S10,S13,S14,S15,S16,S17,S22,S23,S25,S26,S30,S31,S32
```

Answer bytes: 193. Answer SHA-256: `0711db36ebd520178b0fdfd05481282771e0f9a63bcd107ad389060d88102fbd`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `5fe9e88fe83b57f4773dfd1bac2861c50909bdb6261f9ad8b667919bf72a4d7a`. This key successfully decrypted stage 47.

### Stage 47

Decrypted HTML SHA-256: `3ee86019ea5a57e3f4d548b0418882eefb14b28ebb99143b6a9defc3c14c360c`.

#### Record 1: The Twelve Notices

**Source instructions**

```text
Each local clock is an unknown affine function of global tick modulo 10007. Its integer scale is 2–7. Calibration has ten false readings overall; real events occurred at global ticks between 1000 and 4000, and every true event appears on several clocks.

Canonical answer: event identifiers in increasing global time comma-separated.
```

**Recovery method (`twelve_notices`):** Fit each modular affine clock with a permitted multiplier and majority-supported offset. Invert the genuine events modulo 10007, require their stated tick interval and agreement across multiple clocks, then order identifiers by distinct global time. Trust the actual event data rather than inferring an event count from the title.

**Attachments:** 1 file(s) in `recovered/stages/47/00/`. Names: `observations.json`.

**Exact canonical answer:**

```text
H6YD7MG,FDEGT74,ZMG97JH,MQ5XQ8V,36S7B4M,5B2KV59,A3ME4Q6,YXE4KCE,AEKPUJ2,2YH7A53,9UW9DHH,YAYEV39,SLTFUJJ,YCB2EK4,6QZ7QTZ,VPCKKHQ,GWZWDHJ,RSDPELD,YNG3QTU,FXFELK4,VGC4TNQ,7LR2GHT
```

Answer bytes: 175. Answer SHA-256: `f7152f50471ae6fcde05bf179005630019e90d69c7e0d4da00f4dd75334f9ed8`.

#### Record 2: Weighted Syntax

**Source instructions**

```text
A fictional parser uses weighted binary rules `[parent,left,right,cost]` and leaf costs indexed `[nonterminal][observed terminal]`. Build a full binary parse spanning the terminal sequence in order, with specified root. A leaf is `A(0)` or equivalent, a branch `A(left,right)`. Minimize total rule and leaf cost, then choose lexicographically smallest serialized tree.

Canonical answer: optimum cost, `|`, parse tree with no spaces.
```

**Recovery method (`weighted_syntax`):** Use interval dynamic programming for every nonterminal and contiguous span. Combine all allowed binary productions and split points, adding rule and leaf costs. Store the minimum (cost, serialized tree) to enforce the global lexical tie-break. Leaf text contains the observed terminal value, not its sequence position.

**Attachments:** 1 file(s) in `recovered/stages/47/01/`. Names: `parse.json`.

**Exact canonical answer:**

```text
89|A(D(C(0),C(0)),B(B(B(B(B(D(3),C(D(3),C(D(2),C(D(2),C(D(3),C(D(1),C(D(1),C(D(2),C(D(2),C(D(3),C(0))))))))))),C(0)),C(0)),C(D(2),C(0))),C(D(2),C(D(3),C(D(2),C(D(2),C(1)))))))
```

Answer bytes: 175. Answer SHA-256: `b82fdc1238b15a1c292709838a70318aae2290b6e82025d21326c8d270d1679d`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `d2d0abf49ca23aae81b1f12dd20dcc78d71130167a18d2f210d2b7b59148b2e1`. This key successfully decrypted stage 48.

### Stage 48

Decrypted HTML SHA-256: `ec9aa5d2085e1b234099d240c22741bde36df2c368798609a9247fc263308946`.

#### Record 1: Drifted Public Clocks

**Source instructions**

```text
Each channel clock is an unknown integer quadratic in UTC tick, with positive leading coefficient. Some tie points are false. Each target local tick has a unique nonnegative reference tick below 100000.

Canonical answer: reference ticks in target order comma-separated.
```

**Recovery method (`drifted_public_clocks`):** Fit each clock as an integer quadratic using consistent calibration subsets, then verify it against the full collection of ties and reject the false ones. For every target local tick, solve for its unique nonnegative reference tick below the stated limit. Emit answers in target order, not clock order.

**Attachments:** 1 file(s) in `recovered/stages/48/00/`. Names: `observations.json`.

**Exact canonical answer:**

```text
61808,21003,79253,53673,13253,17264,32524,32474,41933
```

Answer bytes: 53. Answer SHA-256: `994778f0f5f97477f1cc4e50b74522b3be5b9edade7a7f3ad614f06050fdb99d`.

#### Record 2: Sequence Alignment

**Source instructions**

```text
Align two fictional telemetry symbol sequences. Operation M aligns the next symbol of each (cost substitution[a][b]), D consumes only the next first symbol (cost deletion[a]), and I consumes only the next second symbol (cost insertion[b]). Consume both entire sequences in order. Minimize cost, then lexicographically minimize the operation string.

Canonical answer: optimum cost, `|`, the full operation string of D,I,M.
```

**Recovery method (`sequence_alignment`):** Use dynamic programming over consumed-prefix lengths of both sequences, with deletion, insertion and match/substitution transitions carrying their stated costs. Retain (cost, operation string) so equal-cost alignments are broken by the full lexical operation sequence. Require that both input sequences are consumed completely.

**Attachments:** 1 file(s) in `recovered/stages/48/01/`. Names: `alignment.json`.

**Exact canonical answer:**

```text
133|DMIMMMMMMMIMMMMMMMMMMMMMMMMMMMMMMMMMIMDMMDIMMMMDMMMMMMMMMMMIIIMDMMMMMMMMMMMMIIMMMMMDMDMMMMMMMMMMMMMMMMM
```

Answer bytes: 107. Answer SHA-256: `08f02d4157d0a6f1b727e92c6c30406392e83621b617c5ee18ab1cd609d9101b`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `178122bb9f5a3ba1b2aa03b5712715f4bd3af6d67c15d5eb833ad84d65b6bca5`. This key successfully decrypted stage 49.

### Stage 49

Decrypted HTML SHA-256: `ba9126c1467d40d244b779ce2aa7181271f201c5b0044b00940ee357cad7836a`.

#### Record 1: Polyform Foundry

**Source instructions**

```text
A rectangular plate with missing cells was assembled from the supplied irregular polyforms. Each shape is defined by local cells and may be rotated, reflected and translated. All pieces must be used once, must not overlap, and must cover every non-hole board cell. An anchor point lies inside its indicated piece. Recover the unique exact cover.

Canonical answer: for each piece, `id:x.y,x.y,...` with its covered global cells sorted by row then column. Join pieces in ID order by `|`. Coordinates are zero-based.
```

**Recovery method (`polyform_foundry`):** Enumerate each piece's distinct rotations and reflections, then every legal translation containing its anchor and avoiding holes or other pieces' anchors. Convert board cells and piece usage into an exact-cover problem. Backtrack on the least-supported uncovered constraint and require a unique full cover. Sort each piece's global cells by row, then column.

**Attachments:** 1 file(s) in `recovered/stages/49/00/`. Names: `foundry.json`.

**Exact canonical answer:**

```text
59476:8.6,8.7,8.8|5XX6H:3.3,2.4,3.4|8FJWP:2.5|8RLNR:6.2|AHUBR:7.2,7.3,8.3,7.4,8.4|E54E2:0.0,1.0,0.1,1.1,0.2|ELA9E:2.0,2.1,3.1,2.2,3.2,4.2|FTSQU:2.8,3.8,4.8,5.8|J2B38:0.8|JZGAU:0.7,1.7,1.8|K6LB8:0.5,1.5,1.6|MZDCQ:3.5,2.6,3.6,2.7,3.7,4.7|NAV6V:5.4,6.4,6.5,6.6|Q9SMW:6.0,7.0,8.0,8.1,8.2|QHC8D:7.6,7.7,6.8,7.8|RPFFQ:0.6|SW29R:0.3,1.3,2.3,0.4,1.4|UJBXV:7.5,8.5|WQP8P:4.6,5.6|Y9HX5:4.3,4.4,4.5,5.5|YJMFF:5.1,5.2,5.3|ZUX6G:3.0,4.0,5.0
```

Answer bytes: 427. Answer SHA-256: `93d69573866d0fad00142220dc1c959ced4fc6de7afbf7af0dd8523f8453daa3`.

#### Record 2: Composite Register

**Source instructions**

```text
The same unknown invertible affine map over F257 generated all exports. Five probe exports have one erroneous cell. Terminal zero cells are padding.

Canonical answer: ASCII message.
```

**Recovery method (`composite_register`):** Infer the shared affine transformation over F257 while rejecting probe exports with one bad cell. Validate the full matrix and offset against the prescribed errors, invert the transformation for the target blocks, remove permitted zero padding and check the ASCII payload hash.

**Attachments:** 1 file(s) in `recovered/stages/49/01/`. Names: `observations.json`.

**Exact canonical answer:**

```text
NA2RW4PJRTRMNLCAHECET6SMG7VWLGVB
```

Answer bytes: 32. Answer SHA-256: `54ab94bb1b42232a26f2fcaa78dacfca0619002d888cde4cbc5f1cf0399d8ca1`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `7cf4848eea07cc0d855faf94096d8aaf17a94fe163c9c54a5a745ab67c7634b6`. This key successfully decrypted stage 50.

### Stage 50

Decrypted HTML SHA-256: `6be8a553bff6202dc918f7ca904b226aefee5a5cc4d6f9276c5ae589cdc5e541`.

#### Record 1: Threefold Budget

**Source instructions**

```text
Select a subset of fictional items. Each has three nonnegative costs and positive benefit. The sum in each cost dimension may not exceed its corresponding budget. Maximize total benefit, breaking ties by the lexicographically smallest sorted selected-ID list.

Canonical answer: optimum benefit, `|`, selected item IDs in ascending comma-separated order.
```

**Recovery method (`threefold`):** Use binary integer optimization for the three-budget subset problem. First maximize benefit. Then fix that optimum and determine the lexicographically smallest sorted selected-ID list by feasibility tests. All item benefits are positive, so adding an item cannot preserve the same benefit merely to create a longer prefix tie. Recheck every budget before emitting the optimum and IDs.

**Attachments:** 1 file(s) in `recovered/stages/50/00/`. Names: `budgets.json`.

**Exact canonical answer:**

```text
1305|B01,B04,B09,B13,B14,B15,B17,B20,B22
```

Answer bytes: 40. Answer SHA-256: `ba1a3582af64371e04ae7780718749dc5c55c4eb443972ca42fccf7a50a5adad`.

#### Record 2: Road Time Audit

**Source instructions**

```text
Road travel times are fixed positive integers in [2,41], independent of direction. An itinerary total is the sum of each traversed edge, including revisits. Twenty-two totals are false.

Canonical answer: times in printed edge order comma-separated.
```

**Recovery method (`road_time_audit`):** Build an itinerary-by-edge incidence matrix, counting an edge every time it is traversed, including revisits. Fit bounded edge times with an L1 residual linear program, round to candidate integers in [2,41], and verify exactly 22 inconsistent itinerary totals. Emit times in the original printed edge order.

**Attachments:** 1 file(s) in `recovered/stages/50/01/`. Names: `observations.json`.

**Exact canonical answer:**

```text
33,32,2,41,12,7,29,2,3,14,34,2,22,3,30,22,20,12,23,32,22
```

Answer bytes: 56. Answer SHA-256: `a400ae1905521018e162590a03d297bea522987276c9b548f05de2fa84b766d0`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `a426245d0148630bbd26c2159971c6aa68208a575d97e6b1d1538866e1922296`. This key successfully decrypted stage 51.

### Stage 51

Decrypted HTML SHA-256: `6afcbbbf0bd6608fca764ca9a225d5a86f7649b85d9326186330488361341277`.

#### Record 1: Weighted Syntax

**Source instructions**

```text
A fictional parser uses weighted binary rules `[parent,left,right,cost]` and leaf costs indexed `[nonterminal][observed terminal]`. Build a full binary parse spanning the terminal sequence in order, with specified root. A leaf is `A(0)` or equivalent, a branch `A(left,right)`. Minimize total rule and leaf cost, then choose lexicographically smallest serialized tree.

Canonical answer: optimum cost, `|`, parse tree with no spaces.
```

**Recovery method (`weighted_syntax`):** Use interval dynamic programming for every nonterminal and contiguous span. Combine all allowed binary productions and split points, adding rule and leaf costs. Store the minimum (cost, serialized tree) to enforce the global lexical tie-break. Leaf text contains the observed terminal value, not its sequence position.

**Attachments:** 1 file(s) in `recovered/stages/51/00/`. Names: `parse.json`.

**Exact canonical answer:**

```text
137|A(B(A(0),D(A(2),D(A(2),D(A(B(3),B(3)),D(A(1),D(A(2),D(A(0),D(A(2),D(1))))))))),A(B(B(B(3),D(A(1),D(A(1),D(A(0),D(A(2),D(A(B(3),A(2)),D(A(B(3),B(3)),D(1)))))))),A(2)),B(3)))
```

Answer bytes: 176. Answer SHA-256: `bde3646238a820075d08a0ca77146ed5599d4eac8d42433c5c27a616c5dc1106`.

#### Record 2: Red Dispatch: Shared Rig

**Source instructions**

```text
Fourteen tasks must be performed by seven fictional crews, exactly two tasks per crew, in chosen order. Every task is executed exactly once. The first task begins at max(job earliest, crew ready + initial travel). Its finishing time is start plus duration. The second task begins at max(second earliest, first finish + ordered transfer time). A task must finish by its latest_finish. Fees are crew/job-specific, and null means forbidden. An equipment-marked task reserves the single shared rig at every integer time in [start,finish); rig reservations may never overlap between crews. Start times follow these earliest-start formulas, with no discretionary waiting. Total cost = both fees + the ordered transfer fee + initial travel time times travel_charge, summed across crews. Minimize cost, breaking ties by the lexicographically smallest ordered-pair vector in crew ID order.

Canonical answer: `C00:Jxx>Jyy|C01:Jxx>Jyy|...|C06:Jxx>Jyy|total-cost`, without spaces.
```

**Recovery method (`shared_rig`):** Enumerate every feasible ordered pair of tasks for each crew using the exact earliest-start formulas, forbidden assignments, deadlines, fees and travel charges. Record the half-open integer time slots occupied by rig-requiring tasks. Search one pair per crew as an exact cover of the fourteen tasks while rejecting overlapping rig reservations. Minimize total cost, then compare the ordered-pair vector in crew ID order.

**Attachments:** 1 file(s) in `recovered/stages/51/01/`. Names: `schedule.json`.

**Exact canonical answer:**

```text
C00:J06>J03|C01:J09>J10|C02:J05>J00|C03:J01>J04|C04:J08>J07|C05:J02>J12|C06:J11>J13|8775
```

Answer bytes: 88. Answer SHA-256: `40da6d5a3fe3705a2b38768a65f7cfa477c5825731c600ed2fb922314242445c`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `8c01979070375ab607d58501269b32e0ed72281c108d9199d68f61354d232fd7`. This key successfully decrypted stage 52.

### Stage 52

Decrypted HTML SHA-256: `0239f2b1525fdbd766f3694fe5058b6510b642cfc8a5722a015bef5e9fdf9851`.

#### Record 1: Ivory Mosaic: Missing Runs

**Source instructions**

```text
Reconstruct a 24-by-24 nonogram. Runs describe positive lengths of consecutive filled cells, in order, separated by at least one empty cell. A null is an erased positive run length. Every line retains its total filled-cell count. Seven rows and seven columns have two missing run lengths each. The four quadrant counts are in top-left, top-right, bottom-left, bottom-right order. Two additional counts are the main and anti-diagonals. All remaining clues and counts are exact. The combined constraints establish a unique board.

Canonical answer: 576 binary digits, row-major, 1 for filled and 0 for empty.
```

**Recovery method (`ivory_mosaic`):** Enumerate positive completions of the erased run lengths consistent with each line's filled-cell total, then enumerate all legal line bitmasks. Propagate forced cells between row and column domains and apply quadrant/diagonal count bounds. Branch on the smallest unresolved domain and search for a second solution; require exactly one board. Serialize all 576 cells row-major.

**Attachments:** 1 file(s) in `recovered/stages/52/00/`. Names: `damaged-clues.json`.

**Exact canonical answer:**

```text
101010111000000100010010111011010101110111111101101101100001001011001011001011000110001011111110010100010011000100101001111100000011110010100001111001001111000000110101100101101011101100000101010110110100110001111000001111000101101011111110101010000111010100010100100100100110110011010110110110111010010000000111111111101001100000100001000111101111010000101111011101101000100111100010111000111001001110101011101010101101010110110101101001000100001010110110101000110111000111000010111101110000111011000111101110101011001101000011010100011011100010001011010011001111100011000111
```

Answer bytes: 576. Answer SHA-256: `4c9be0828d28ccd4e623907069b2b787a44cbb3c49b764fd34698b5b7f21ccb7`.

#### Record 2: Serial Operators

**Source instructions**

```text
Every letter denotes an unknown affine bijection over F65537. The ordered operation sequence acted on an unknown initial cell.

Canonical answer: decimal initial cell.
```

**Recovery method (`serial_operators`):** Recover each operator's affine coefficients modulo 65537 from calibration probes and verify all remaining probes. Traverse the operation sequence in reverse, applying the modular inverse affine map at each step. Check the recovered initial cell against the supplied answer hash.

**Attachments:** 1 file(s) in `recovered/stages/52/01/`. Names: `observations.json`.

**Exact canonical answer:**

```text
20106
```

Answer bytes: 5. Answer SHA-256: `56ae331cef94dc85fdf3fead7d45b8ef0d9f423402ee10a2981dcec9d86d7238`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `47578d3637d6afed336569dff57c0ae4424c85ad40f4fc619d21e952375b1555`. This key successfully decrypted stage 53.

### Stage 53

Decrypted HTML SHA-256: `92ae56fd783bb474d64447520c744eef48243c396cd733da7736319640b13e85`.

#### Record 1: Anonymous Scans

**Source instructions**

```text
A fictional scanner records anonymous 3-D point clouds. The global reference contains 65 points. Each secondary scan contains exactly 21 matching points and unrelated extras, with no correspondence labels. A transform maps local to global coordinates by assigning each global axis a unique local axis, optionally negating it, then adding integer translation. Determine each unique transform.

Canonical answer: each `ID:` followed by nine decimal integers comma-separated: source-axis indices in global-axis order (0,1,2), their signs (positive sign as 1), then global translation x,y,z. Join scans sorted by ID with semicolons.
```

**Recovery method (`anonymous_scans`):** For each anonymous 3-D cloud, enumerate all 48 signed axis permutations and vote on translations from local/global point pairs. Verify exactly the required reference overlap, not just a high translation vote. Serialize each unique local-to-global transform as source axes, signs and translation, with scans sorted by ID.

**Attachments:** 1 file(s) in `recovered/stages/53/00/`. Names: `clouds.json`.

**Exact canonical answer:**

```text
R00:0,2,1,1,-1,1,-439,1587,906;R01:1,0,2,1,-1,-1,1366,-152,-572;R02:1,0,2,-1,-1,-1,617,-204,686;R03:1,2,0,-1,-1,1,-1611,-746,1794;R04:0,2,1,1,1,1,871,-139,-1944
```

Answer bytes: 160. Answer SHA-256: `9020d5338febd2204c449a59846f29e32e69c54e3ef4ca601e914b66823cb709`.

#### Record 2: Hidden Dendrite

**Source instructions**

```text
A fictional hierarchical branching structure produces an ultrametric dissimilarity between leaf markers: each pair reports the positive height of its most recent common ancestor. All internal merge heights are distinct. The structure is binary. Seven shuffled measurements exist for each pair, including two altered values. Reconstruct the complete hierarchy and establish all internal merge heights. A cluster is represented by the full set of descendant leaf IDs.

Canonical answer: each internal merge as `height:leaf,leaf,...` with leaf IDs sorted ascending, all merges joined by semicolons in increasing height order.
```

**Recovery method (`hidden_dendrite`):** Take the modal value among repeated measurements for each leaf pair, removing the two altered observations. Reconstruct the ultrametric hierarchy by processing merge heights, verify the distinct binary merges against all true pair distances, and serialize each internal cluster by its full sorted descendant set in increasing height order.

**Attachments:** 1 file(s) in `recovered/stages/53/01/`. Names: `echo-ranges.json`.

**Exact canonical answer:**

```text
16:L01,L19;27:L04,L28;33:L03,L10;43:L04,L13,L28;57:L02,L31;60:L08,L20;74:L18,L24;86:L06,L12;93:L01,L19,L21;109:L06,L12,L14;113:L04,L06,L12,L13,L14,L28;120:L03,L10,L18,L24;134:L01,L19,L21,L26;145:L00,L04,L06,L12,L13,L14,L28;152:L27,L30;158:L15,L27,L30;169:L01,L16,L19,L21,L26;184:L17,L25;195:L09,L23;205:L08,L15,L20,L27,L30;221:L01,L16,L19,L21,L22,L26;224:L01,L03,L10,L16,L18,L19,L21,L22,L24,L26;233:L02,L08,L15,L20,L27,L30,L31;249:L05,L11;252:L02,L08,L15,L20,L27,L29,L30,L31;267:L01,L03,L05,L10,L11,L16,L18,L19,L21,L22,L24,L26;277:L01,L03,L05,L10,L11,L16,L17,L18,L19,L21,L22,L24,L25,L26;281:L00,L04,L06,L07,L12,L13,L14,L28;293:L01,L02,L03,L05,L08,L10,L11,L15,L16,L17,L18,L19,L20,L21,L22,L24,L25,L26,L27,L29,L30,L31;307:L00,L01,L02,L03,L04,L05,L06,L07,L08,L10,L11,L12,L13,L14,L15,L16,L17,L18,L19,L20,L21,L22,L24,L25,L26,L27,L28,L29,L30,L31;315:L00,L01,L02,L03,L04,L05,L06,L07,L08,L09,L10,L11,L12,L13,L14,L15,L16,L17,L18,L19,L20,L21,L22,L23,L24,L25,L26,L27,L28,L29,L30,L31
```

Answer bytes: 970. Answer SHA-256: `636cf0ae330061a7f8397150d574fbb34bad89350cb7f35def28e73546018ab0`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `f3bf6c14a6b203e31a4132c4e894ae55341bbc38a6c55aff886768f95b6332b2`. This key successfully decrypted stage 54.

### Stage 54

Decrypted HTML SHA-256: `49648ac39e12f922f762231a675f870a1c6826cc5007633786b795ec767beff8`.

#### Record 1: Serpentine Film

**Source instructions**

```text
Row records contain y, exported pixels, and the row mask XOR 17. Odd-numbered rows were scanned in reverse.

Canonical answer: ASCII message.
```

**Recovery method (`serpentine_film`):** Sort row records by y, recover each mask by XORing the stored mask value with 17, unmask the exported pixels, and reverse odd rows. Flatten the restored image in normal row order, map values through the provided alphabet, and verify the ASCII message hash.

**Attachments:** 1 file(s) in `recovered/stages/54/00/`. Names: `observations.json`.

**Exact canonical answer:**

```text
WKLDMO3U2D2B3Y65LGYWW7YUURFJ622R
```

Answer bytes: 32. Answer SHA-256: `d2eb4c2e4d0efacf899b74fbe45fef528afa670e6bb344e467824dad8ec87a76`.

#### Record 2: Scarred Inscription

**Source instructions**

```text
Each damaged inscription had fixed original length and nine anonymous copies. Each copy underwent one substitution and exactly one insertion or deletion. Every original character lies in the alphabet. CRC32 is for the original. Reconstruct originals, concatenate in index order, and require every copy within edit distance two.

Canonical answer: all original inscriptions concatenated, no separators.
```

**Recovery method (`scarred_inscription`):** Reconstruct fixed-length candidates compatible with the anonymous copies' insertion/deletion and substitution damage. Use the allowed alphabet and CRC to select originals, but also require every supplied copy to be within edit distance two of the candidate. Concatenate verified originals in index order without separators.

**Attachments:** 1 file(s) in `recovered/stages/54/01/`. Names: `inscriptions.json`.

**Exact canonical answer:**

```text
RDS3U3NM3GL76NB9ZN6DD6MMR5DTQFAM6GHEMZEESEDFCDCYSPLUE2SA3BY8EXVDGSPAD7FEFSE6W9LCSHEL7RD2VJ4VBN7Y5Z9VEJBRADRGHUQ6G27HHNMG5WRH5VB42JMFRH6URZ8LAD2S8CXJYY3ACHPSJDVBDGUGBVVSN8655AAG8ZEY4RKJKCL2LW8SDHDDHJA8BCGGXZQT9ZBAAD898ADBTNV74VQYCG3BRMCTW4X8UFKG9CCT9RP8V3UGKBNTYNYB6ZARX4Z89UKP
```

Answer bytes: 276. Answer SHA-256: `3a8fb30a21f7057f2fc166bb2df1928dfa6f9070ac7277f61f31503014f53a54`.

**Next-stage key:** first answer + one LF + second answer, with no final LF. SHA-256: `1456bde4b397841ec80a13e6abb2d49379b217313f7362a72419b61836caa123`. This key successfully decrypted stage 55.

## 5. Terminal stage 55 and final flag

After solving stage 54 (`Serpentine Film` and `Scarred Inscription`), the next-stage key has SHA-256:

```text
1456bde4b397841ec80a13e6abb2d49379b217313f7362a72419b61836caa123
```

Its SHAKE256 stream decrypts the 67 ciphertext bytes of `aSTr` sequence 55 into a complete valid zlib stream. Decompression returns exactly 59 bytes:

```text
BYPASS_CTF{sable_waypoint_8b7d50e9025cd3bed12be7d41c92d9e6}
```

SHA-256 of those flag bytes, without a newline:

```text
5f3c716cecd34d762dbc2c0f71187f129bc144c4700cc3e99e250ae78e6cd3c1
```

The plaintext matches the required flag format in full. No wrapper, path, key, checksum or additional interpretation must be submitted with it.

## 6. Important traps and why shortcuts fail

**The survey is deliberately ambiguous before applying its range constraints.** Each plate has three best matches and three damaged color cells. The single faulty distance is part of the puzzle, not a reason to abandon the placement search. Coordinates are row/column and transforms are applied in a fixed order.

**Read only the numbered marker sequence, with each plate's actual marker count.** C through F have fifteen markers each. Assuming sixteen loses the correct Base32 length and key. Mirror/rotation must also transform marker coordinates.

**An intermediate dispatch is not a flag.** The meaningful-looking dispatch only opens stage 1. There are 54 further key transitions to complete.

**Canonical formatting is cryptographic key material.** Numeric order is not always string order; tie-breaks may compare full vectors, paths, trees or sorted IDs. Some answers include model parameters or corrupt-record IDs in addition to the recovered message. Follow each record's exact delimiters and ordering. Join the two answers in printed order with one LF, never a trailing LF.

**Local checks do not always identify the genuine record.** Glass Orchard contains a locally CRC-valid decoy; the combined CRC resolves it. Several geometric records contain coherent false locations. Last Logbook contains plausible alternative revisions, requiring the trusted terminal chain. Broken Directory has local identifier collisions and needs the full-archive hash.

**A majority fit can be deliberately wrong.** Ghost Instrument includes a coherent false majority in one sensor. The model must satisfy both instruments and their stipulated fault counts rather than selecting the largest single-dataset consensus.

**Timing conventions matter.** Recover audio clock stretch from the pilots before decoding; separate differential from common-mode signals; undo interleaving before Hamming correction. In Black Pendulum, observation tick zero follows the first update, so a history including the initial state needs the extra index offset. In the labyrinth, waits do not trigger switches, gates test arrival time, keys do not replenish, and doors remain open after their first unlock.

**Use exact arithmetic where the model is exact.** Modular systems require finite-field elimination, inverses and CRT, not floating-point division. Circle/sphere/ray verification uses exact integer or rational relations. L1 fits are only candidate generators: round and recheck all discrete bounds and exact corruption counts before accepting them.

**Do not treat every equals sign as padding.** In Reordered Alphabet, `=` may represent a real permuted-alphabet symbol. Translate first, then add the standard Base32 padding.

**Do not infer quantities from titles.** For example, The Twelve Notices has more event identifiers than its title suggests. The supplied observations and canonical specification are authoritative.

## 7. Verification and output inventory

Two completed fresh executions of the final solver used separate new output directories and the untouched ZIP. Neither read existing answer files. Each recovered all 108 canonical answers, all 55 decrypted stage plaintexts and the same terminal flag. We compared the complete survey report, dispatch, answers, decrypted-stage hashes and attachment hashes, as well as 791 recovered files byte-for-byte. Runtime fields are intentionally excluded from equality checks.

The final solver SHA-256 is:

```text
e17c030dc95b0febafd2b8288e7e0aeb7b58f7730adbb18dda00ebdd06a7a55b
```

The two runs' canonical-answer collection SHA-256, using `json.dumps(answers, sort_keys=True).encode()` exactly, is:

```text
38f355024bd9d1a53d614d8a29cd534bbf147f72b95904d9bc82ae7d84ae24ed
```

The verification environment reports and execution logs are preserved under `logs/`. The top-level `verification_report.json` records successful-run checks, input/solver/flag hashes, per-stage plaintext/key checkpoints and an additional execution attempt that was interrupted by the host timeout. That interrupted attempt is not counted as a successful verification and produced no alternate flag. This is local verification, not a competition-platform acceptance claim.

Relevant output paths:

```text
recovered/
  Sable_Waypoint.png
  field-record.json
  archive-record.json
  png_chunks.json
  survey_recovery.json
  dispatch.txt
  answers.json
  stage_audit.json
  verification_report.json
  flag.txt
  stages/
    01/ ... 54/
      stage.html
      next_key.txt
      00/
        description.txt
        answer.txt
        [decoded attachments]
      01/
        description.txt
        answer.txt
        [decoded attachments]
    55/
      terminal.txt
```

`next_key.txt` and `answer.txt` are written without a trailing newline. Do not rely on a text editor that silently adds one when using them for manual decryption.

## Appendix A - complete standalone Python solver

Save the following as `solve_sable_waypoint.py`. It is the exact source used for the completed final verification runs, with all record handlers included. No other challenge solver, private development file or external service is required.

```python
#!/usr/bin/env python3
"""Sable Waypoint: complete offline recovery from the original ZIP or PNG.

Usage: python solve_sable_waypoint.py Sable_Waypoint.zip --out recovered
Requires Python >=3.10, NumPy, SciPy, Pillow, NetworkX and Z3.
Z3 may be provided by z3-solver or an installed native libz3.
Every answer is recomputed. No flag, dispatch, locations, or puzzle answer is
hardcoded. Input files are never modified. Output must be new or empty.
Do not run with python -O: assertions are part of integrity verification.
"""
import argparse
import base64
import bz2
import collections
import contextlib
import csv
import ctypes
import ctypes.util
import functools
import hashlib
import hmac
import html
import io
import itertools
import json
import lzma
import math
import os
import pathlib
from pathlib import Path
import re
import struct
import sys
import time
import zipfile
import zlib

HANDLERS = {}

def handler(name):
    """Register a solver under the exact title printed in its HTML record."""
    def register(function):
        HANDLERS[name] = function
        return function
    return register

def only_json(files):
    assert len(files) == 1, 'expected exactly one JSON attachment'
    return json.loads(next(iter(files.values())))

def smt_native(script):
    """Fallback for systems with native Z3 but no Python z3 package."""
    library = ctypes.util.find_library('z3') or 'libz3.so.4'
    try:
        lib = ctypes.CDLL(library)
    except OSError as exc:
        raise RuntimeError('Install the z3-solver Python package.') from exc
    lib.Z3_mk_config.restype = ctypes.c_void_p
    lib.Z3_mk_context.argtypes = [ctypes.c_void_p]
    lib.Z3_mk_context.restype = ctypes.c_void_p
    lib.Z3_del_config.argtypes = [ctypes.c_void_p]
    lib.Z3_del_context.argtypes = [ctypes.c_void_p]
    lib.Z3_eval_smtlib2_string.argtypes = [ctypes.c_void_p, ctypes.c_char_p]
    lib.Z3_eval_smtlib2_string.restype = ctypes.c_char_p
    cfg = lib.Z3_mk_config()
    ctx = lib.Z3_mk_context(cfg)
    lib.Z3_del_config(cfg)
    try:
        return lib.Z3_eval_smtlib2_string(ctx, script.encode()).decode()
    finally:
        lib.Z3_del_context(ctx)

def smt_ints(decls, assertions, names, unique=False):
    """Solve an integer SMT system and optionally prove its model unique."""
    script = decls + '\n' + '\n'.join('(assert ' + x + ')' for x in assertions)
    try:
        import z3
    except ImportError:
        script = '(set-option :timeout 120000)\n' + script
        result = smt_native(script + '\n(check-sat)\n(get-value (' + ' '.join(names) + '))')
        assert result.startswith('sat\n'), result[:1000]
        vals = {k: int(v.replace(' ', '').replace('(-', '-').replace(')', ''))
                for k, v in re.findall(r'\((\w+)\s+(-?\d+|\(-\s+\d+\))\)', result)}
        answer = [vals[n] for n in names]
        if unique:
            block = '(or ' + ' '.join('(not (= ' + n + ' ' + str(v) + '))'
                                      for n, v in zip(names, answer)) + ')'
            assert smt_native(script + '\n(assert ' + block + ')\n(check-sat)').strip() == 'unsat'
        return answer
    solver = z3.Solver()
    solver.set(timeout=120000)
    solver.add(z3.parse_smt2_string(script))
    assert solver.check() == z3.sat
    model = solver.model()
    answer = [model.eval(z3.Int(n)).as_long() for n in names]
    if unique:
        solver.add(z3.Or([z3.Int(n) != v for n, v in zip(names, answer)]))
        assert solver.check() == z3.unsat, 'SMT solution is not unique'
    return answer



# Lossless bitmap character recognition; each string is one 5-pixel row.
FONT_5X7 = {'0': ['01110', '10001', '10011', '10101', '11001', '10001', '01110'],
 '1': ['00100', '01100', '00100', '00100', '00100', '00100', '01110'],
 '2': ['01110', '10001', '00001', '00010', '00100', '01000', '11111'],
 '3': ['11110', '00001', '00001', '01110', '00001', '00001', '11110'],
 '4': ['00010', '00110', '01010', '10010', '11111', '00010', '00010'],
 '5': ['11111', '10000', '10000', '11110', '00001', '00001', '11110'],
 '6': ['01110', '10000', '10000', '11110', '10001', '10001', '01110'],
 '7': ['11111', '00001', '00010', '00100', '01000', '01000', '01000'],
 '8': ['01110', '10001', '10001', '01110', '10001', '10001', '01110'],
 '9': ['01110', '10001', '10001', '01111', '00001', '00001', '01110'],
 'A': ['01110', '10001', '10001', '11111', '10001', '10001', '10001'],
 'B': ['11110', '10001', '10001', '11110', '10001', '10001', '11110'],
 'C': ['01110', '10001', '10000', '10000', '10000', '10001', '01110'],
 'D': ['11110', '10001', '10001', '10001', '10001', '10001', '11110'],
 'E': ['11111', '10000', '10000', '11110', '10000', '10000', '11111'],
 'F': ['11111', '10000', '10000', '11110', '10000', '10000', '10000'],
 'G': ['01110', '10001', '10000', '10111', '10001', '10001', '01111'],
 'H': ['10001', '10001', '10001', '11111', '10001', '10001', '10001'],
 'I': ['11111', '00100', '00100', '00100', '00100', '00100', '11111'],
 'J': ['00001', '00001', '00001', '00001', '10001', '10001', '01110'],
 'K': ['10001', '10010', '10100', '11000', '10100', '10010', '10001'],
 'L': ['10000', '10000', '10000', '10000', '10000', '10000', '11111'],
 'M': ['10001', '11011', '10101', '10101', '10001', '10001', '10001'],
 'N': ['10001', '11001', '10101', '10011', '10001', '10001', '10001'],
 'O': ['01110', '10001', '10001', '10001', '10001', '10001', '01110'],
 'P': ['11110', '10001', '10001', '11110', '10000', '10000', '10000'],
 'Q': ['01110', '10001', '10001', '10001', '10101', '10010', '01101'],
 'R': ['11110', '10001', '10001', '11110', '10100', '10010', '10001'],
 'S': ['01111', '10000', '10000', '01110', '00001', '00001', '11110'],
 'T': ['11111', '00100', '00100', '00100', '00100', '00100', '00100'],
 'U': ['10001', '10001', '10001', '10001', '10001', '10001', '01110'],
 'V': ['10001', '10001', '10001', '10001', '10001', '01010', '00100'],
 'W': ['10001', '10001', '10001', '10101', '10101', '10101', '01010'],
 'X': ['10001', '10001', '01010', '00100', '01010', '10001', '10001'],
 'Y': ['10001', '10001', '01010', '00100', '00100', '00100', '00100'],
 'Z': ['11111', '00001', '00010', '00100', '01000', '10000', '11111']}



# Shared arithmetic and archive/constraint solvers.


def crc(data):
    return zlib.crc32(data) & 4294967295


def solve_prime(A, y, p=257):
    n = len(A[0])
    rows = [[v % p for v in a] + [b % p] for a, b in zip(A, y)]
    rank = 0
    pivots = []
    for col in range(n):
        pivot = next((r for r in range(rank, len(rows)) if rows[r][col]), None)
        if pivot is None:
            continue
        rows[rank], rows[pivot] = (rows[pivot], rows[rank])
        inv = pow(rows[rank][col], -1, p)
        rows[rank] = [v * inv % p for v in rows[rank]]
        for r in range(len(rows)):
            if r != rank and rows[r][col]:
                scale = rows[r][col]
                rows[r] = [(u - scale * v) % p for u, v in zip(rows[r], rows[rank])]
        pivots.append(col)
        rank += 1
    assert rank == n, 'underdetermined prime-field system'
    assert all((any(r[:n]) or not r[n] for r in rows)), 'inconsistent prime-field system'
    out = [0] * n
    for r, col in enumerate(pivots):
        out[col] = rows[r][-1]
    return out


def infer_affine(probes, p, allowed_a=None):
    if allowed_a is None:
        models = set()
        for (x, u), (y, v) in itertools.combinations(probes, 2):
            if (x - y) % p:
                a = (u - v) * pow((x - y) % p, -1, p) % p
                if a:
                    models.add((a, (u - a * x) % p))
    else:
        models = {(a, (v - a * x) % p) for a in allowed_a for x, v in probes}
    ranked = sorted(((sum(((a * x + b) % p == v for x, v in probes)), a, b) for a, b in models))
    assert len(ranked) == 1 or ranked[-1][0] > ranked[-2][0]
    score, a, b = ranked[-1]
    return (a, b, score)


def infer_byte_bus(probes):
    probes = [(bytes.fromhex(a), bytes.fromhex(b)) for a, b in probes]
    width = len(probes[0][0])
    perm, mask = ([], [])
    for i in range(width):
        candidates = []
        for j in range(width):
            candidates.extend(((n, j, m) for m, n in collections.Counter((b[i] ^ a[j] for a, b in probes)).items()))
        candidates.sort()
        assert candidates[-1][0] > candidates[-2][0]
        _, j, m = candidates[-1]
        perm.append(j)
        mask.append(m)
    assert sorted(perm) == list(range(width))
    return (perm, mask)


def undo_byte_bus(data, perm, mask):
    width = len(perm)
    assert len(data) % width == 0
    out = bytearray(len(data))
    for start in range(0, len(data), width):
        for i in range(width):
            out[start + perm[i]] = data[start + i] ^ mask[i]
    return bytes(out)


def groups(rows):
    result = collections.defaultdict(list)
    for row in rows:
        result[row[0]].append(row)
    return dict(sorted(result.items()))


def bw_decode(samples, k=8, errors=5, p=257):
    """Berlekamp-Welch: Q(x_i)=y_i E(x_i), with monic degree-errors E."""
    A, rhs = ([], [])
    for x, y in samples:
        A.append([pow(x, j, p) for j in range(k + errors)] + [-y * pow(x, j, p) % p for j in range(errors)])
        rhs.append(y * pow(x, errors, p) % p)
    solution = solve_prime(A, rhs, p)
    Q = solution[:k + errors]
    E = solution[k + errors:] + [1]
    quotient = [0] * k
    for degree in range(len(Q) - 1, errors - 1, -1):
        coef = Q[degree]
        quotient[degree - errors] = coef
        for j, value in enumerate(E):
            Q[degree - errors + j] = (Q[degree - errors + j] - coef * value) % p
    assert not any(Q), 'Q is not divisible by E'
    mismatches = sum((sum((c * pow(x, j, p) for j, c in enumerate(quotient))) % p != y for x, y in samples))
    assert mismatches == errors
    assert all((0 <= x <= 255 for x in quotient))
    return bytes(quotient)


def edit_distance(a, b):
    row = list(range(len(b) + 1))
    for i, ca in enumerate(a, 1):
        out = [i]
        for j, cb in enumerate(b, 1):
            out.append(min(out[-1] + 1, row[j] + 1, row[j - 1] + (ca != cb)))
        row = out
    return row[-1]


@handler('Scarred Inscription')
def scarred_inscription(files):
    """
    Reconstruct fixed-length candidates compatible with the anonymous copies' insertion/deletion
    and substitution damage. Use the allowed alphabet and CRC to select originals, but also
    require every supplied copy to be within edit distance two of the candidate. Concatenate
    verified originals in index order without separators.
    """
    d = only_json(files)
    alphabet, n = (d['alphabet'].encode(), d['original_length'])
    originals = []
    for record in sorted(d['records'], key=lambda r: r['index']):
        copies = [c.encode() for c in record['copies']]
        reference = max(copies, key=len)
        if len(reference) == n + 1:
            bases = {reference[:i] + reference[i + 1:] for i in range(len(reference))}
        else:
            assert len(reference) == n - 1
            bases = {reference[:i] + bytes([c]) + reference[i:] for i in range(n) for c in alphabet}
        candidates = set()
        for base in bases:
            if crc(base) == record['crc32']:
                candidates.add(base)
            for i in range(n):
                for c in alphabet:
                    if c == base[i]:
                        continue
                    candidate = base[:i] + bytes([c]) + base[i + 1:]
                    if crc(candidate) == record['crc32']:
                        candidates.add(candidate)
        candidates = [c for c in candidates if all((edit_distance(c, copy) <= 2 for copy in copies))]
        assert len(candidates) == 1
        originals.append(candidates[0])
    return b''.join(originals).decode('ascii')


@handler('Lane Permutation')
def lane_permutation(files):
    """
    Infer each exported byte lane as one original byte position XOR one fixed byte mask,
    allowing the damaged calibration examples. Require a bijective lane assignment, invert each
    eight-byte word, concatenate the reconstructed stream, trim only to its recorded size, and
    verify its SHA-256. Extract exactly 48 ASCII bytes at zero-based offset 256.
    """
    card = json.loads(files['card.json'])
    perm, mask = infer_byte_bus(card['calibration'])
    lanes = [files[f'lanes/{i}.bin'] for i in range(card['width'])]
    physical = bytes((lane[row] for row in range(len(lanes[0])) for lane in lanes))
    logical = undo_byte_bus(physical, perm, mask)[:card['size']]
    assert hashlib.sha256(logical).hexdigest() == card['archive_sha256']
    return logical[256:304].decode('ascii')


@handler('Perspective Survey')
def perspective_survey(files):
    """
    Fit the projective transformation while rejecting false control pairs, then reconstruct its
    exact rational/integer representation under the specified denominator convention. Apply and
    invert the homography as required, check genuine controls and target coordinates exactly,
    and serialize the recovered survey values in the prescribed order.
    """
    from fractions import Fraction as F
    d = only_json(files)
    controls = [(x, y, F(u), F(v)) for x, y, u, v in d['control']]

    def solve(A, b):
        rows = [[F(v) for v in row] + [F(val)] for row, val in zip(A, b)]
        n = len(A[0])
        for col in range(n):
            piv = next((r for r in range(col, n) if rows[r][col]), None)
            if piv is None:
                return None
            rows[col], rows[piv] = (rows[piv], rows[col])
            value = rows[col][col]
            rows[col] = [v / value for v in rows[col]]
            for r in range(n):
                if r != col and rows[r][col]:
                    value = rows[r][col]
                    rows[r] = [a - value * b for a, b in zip(rows[r], rows[col])]
        return [row[-1] for row in rows]
    model = None
    for subset in itertools.combinations(controls, 4):
        A, b = ([], [])
        for x, y, u, v in subset:
            A.append([x, y, 1, 0, 0, 0, -u * x, -u * y])
            b.append(101 * u)
            A.append([0, 0, 0, x, y, 1, -v * x, -v * y])
            b.append(101 * v)
        co = solve(A, b)
        if co is None:
            continue
        a, b, c, e, f, g, h, i = co
        support = sum((a * x + b * y + c == u * (h * x + i * y + 101) and e * x + f * y + g == v * (h * x + i * y + 101) for x, y, u, v in controls))
        if support >= len(controls) - 5:
            model = co
            break
    assert model is not None
    a, b, c, e, f, g, h, i = model
    U, V = map(F, d['photograph'])
    matches = [(x, y) for x in range(1, 12) for y in range(1, 12) if h * x + i * y + 101 != 0 and a * x + b * y + c == U * (h * x + i * y + 101) and (e * x + f * y + g == V * (h * x + i * y + 101))]
    assert len(matches) == 1
    answer = ','.join(map(str, matches[0]))
    assert hashlib.sha256(answer.encode()).hexdigest() == d['answer_sha256']
    return answer


@handler('Unglossed Register')
def unglossed_register(files):
    """
    Infer variable-length lexemes from the compound training strings rather than assuming
    boundaries. Backtrack over consistent symbol assignments of the permitted lengths, enforce a
    prefix-free dictionary, and decode the target inscription. Require the recorded symbol count
    and CRC, then append lexemes in the supplied symbol order.
    """
    d = json.loads(files['compound-lexicon.json'])
    target = json.loads(files['long-inscription.json'])
    symbols = d['symbols']
    examples = []
    for ex in d['examples']:
        gloss, encoded = (ex['gloss'], ex['encoded'])
        options = []
        for widths in itertools.product(range(d['minimum_lexeme_length'], d['maximum_lexeme_length'] + 1), repeat=len(gloss)):
            if sum(widths) != len(encoded):
                continue
            mapping, pos, valid = ({}, 0, True)
            for symbol, width in zip(gloss, widths):
                word = encoded[pos:pos + width]
                pos += width
                if symbol in mapping and mapping[symbol] != word:
                    valid = False
                    break
                mapping[symbol] = word
            if valid and all((not x.startswith(y) and (not y.startswith(x)) for (s, x), (t, y) in itertools.combinations(mapping.items(), 2))):
                options.append(mapping)
        assert options
        examples.append(options)
    domains = {symbol: set() for symbol in symbols}
    for options in examples:
        for option in options:
            for s, word in option.items():
                domains[s].add(word)

    def propagate(dom):
        while True:
            before = sum(map(len, dom.values()))
            for options in examples:
                valid = [op for op in options if all((word in dom[s] for s, word in op.items()))]
                if not valid:
                    return None
                for s in valid[0]:
                    dom[s] &= {op[s] for op in valid}
                    if not dom[s]:
                        return None
            singletons = [(s, next(iter(vals))) for s, vals in dom.items() if len(vals) == 1]
            for s, word in singletons:
                for t in symbols:
                    if t != s:
                        dom[t] = {v for v in dom[t] if not v.startswith(word) and (not word.startswith(v))}
                        if not dom[t]:
                            return None
            if sum(map(len, dom.values())) == before:
                return dom

    def search(dom):
        dom = propagate(dom)
        if dom is None:
            return None
        if all((len(vals) == 1 for vals in dom.values())):
            return {s: next(iter(vals)) for s, vals in dom.items()}
        s = min((s for s in symbols if len(dom[s]) > 1), key=lambda s: len(dom[s]))
        for value in sorted(dom[s]):
            candidate = {t: set(vals) for t, vals in dom.items()}
            candidate[s] = {value}
            result = search(candidate)
            if result is not None:
                return result
        return None
    mapping = search(domains)
    assert mapping is not None
    assert all((''.join((mapping[s] for s in ex['gloss'])) == ex['encoded'] for ex in d['examples']))
    position, decoded = (0, [])
    while position < len(target['encoded']):
        matches = [(s, w) for s, w in mapping.items() if target['encoded'].startswith(w, position)]
        assert len(matches) == 1
        s, w = matches[0]
        decoded.append(s)
        position += len(w)
    answer = ''.join(decoded)
    assert len(answer) == target['symbol_count'] and crc(answer.encode()) == target['crc32']
    return answer + '|' + ','.join((mapping[s] for s in symbols))


@handler('Red Dispatch: Shared Rig')
def shared_rig(files):
    """
    Enumerate every feasible ordered pair of tasks for each crew using the exact earliest-start
    formulas, forbidden assignments, deadlines, fees and travel charges. Record the half-open
    integer time slots occupied by rig-requiring tasks. Search one pair per crew as an exact
    cover of the fourteen tasks while rejecting overlapping rig reservations. Minimize total
    cost, then compare the ordered-pair vector in crew ID order.
    """
    d = only_json(files)
    jobs, crews = (d['jobs'], d['crews'])
    n, m = (len(jobs), len(crews))
    options = []
    for c, crew in enumerate(crews):
        current = []
        for a in range(n):
            for b in range(n):
                if a == b or d['fees'][c][a] is None or d['fees'][c][b] is None:
                    continue
                ja, jb = (jobs[a], jobs[b])
                sa = max(ja['earliest'], crew['ready'] + d['initial_travel'][c][a])
                fa = sa + ja['duration']
                sb = max(jb['earliest'], fa + d['transfer_time'][a][b])
                fb = sb + jb['duration']
                if fa > ja['latest_finish'] or fb > jb['latest_finish']:
                    continue
                rig = 0
                for job, start, finish in [(ja, sa, fa), (jb, sb, fb)]:
                    if job['equipment']:
                        rig |= (1 << finish - start) - 1 << start
                cost = d['fees'][c][a] + d['fees'][c][b] + d['transfer_fee'][a][b] + d['initial_travel'][c][a] * d['travel_charge']
                current.append((cost, a, b, 1 << a | 1 << b, rig))
        options.append(sorted(current))
    best = [math.inf, None]
    memo = {}
    all_jobs = (1 << n) - 1

    def dfs(remaining, used, rig, cost, choices):
        if not remaining:
            assert used == all_jobs
            vector = tuple(((jobs[choices[c][0]]['id'], jobs[choices[c][1]]['id']) for c in range(m)))
            if best[1] is None or (cost, vector) < (best[0], best[1]):
                best[:] = [cost, vector]
            return
        key = (remaining, used, rig)
        if memo.get(key, math.inf) < cost:
            return
        memo[key] = cost
        legal, lower, cover = ({}, 0, 0)
        for c in range(m):
            if not remaining >> c & 1:
                continue
            poss = [op for op in options[c] if not (op[3] & used or op[4] & rig)]
            if not poss:
                return
            legal[c] = poss
            lower += poss[0][0]
            for op in poss:
                cover |= op[3]
        if cost + lower > best[0] or cover | used != all_jobs:
            return
        c = min(legal, key=lambda c: len(legal[c]))
        branches = [(c, op) for op in legal[c]]
        for job in range(n):
            if used >> job & 1:
                continue
            matches = [(c, op) for c, poss in legal.items() for op in poss if op[3] >> job & 1]
            if len(matches) < len(branches):
                branches = matches
        for c, op in sorted(branches, key=lambda pair: (pair[1][0], pair[0], pair[1][1:3])):
            value, a, b, mask, reserved = op
            if cost + value > best[0]:
                continue
            choices[c] = (a, b)
            dfs(remaining ^ 1 << c, used | mask, rig | reserved, cost + value, choices)
            del choices[c]
    dfs((1 << m) - 1, 0, 0, 0, {})
    assert best[1] is not None
    return '|'.join((f"{crews[c]['id']}:{pair[0]}>{pair[1]}" for c, pair in enumerate(best[1]))) + '|' + str(best[0])


@handler('Trellis Echo')
def trellis_echo(files):
    """
    Infer each output channel's five-bit parity mask and polarity by minimum calibration
    disagreement. Run Viterbi decoding on the 16 history states using Hamming distance between
    observed and expected three-bit emissions. Require the four zero tail bits, terminal zero
    state, and big-endian CRC32 of the recovered ASCII payload. Append masks and polarities in
    channel order.
    """
    train = json.loads(files['known-experiments.json'])
    capture = json.loads(files['capture.json'])
    examples = []
    for ex in train['training']:
        state = 0
        assert len(ex['output']) == 3 * len(ex['input'])
        for i, ch in enumerate(ex['input']):
            x = state * 2 + int(ch)
            examples.append((x, tuple(map(int, ex['output'][3 * i:3 * i + 3]))))
            state = x & 15
    masks, polarities = ([], [])
    for channel in range(3):
        scored = sorted(((sum(((x & mask).bit_count() & 1 ^ polarity != out[channel] for x, out in examples)), mask, polarity) for mask in range(1, 32) for polarity in range(2)))
        assert scored[0][0] < scored[1][0]
        _, mask, polarity = scored[0]
        masks.append(mask)
        polarities.append(polarity)
    encoded = capture['encoded']
    transitions = {}
    for state in range(16):
        for bit in range(2):
            x = state * 2 + bit
            transitions[state, bit] = (x & 15, tuple(((x & mask).bit_count() & 1 ^ pol for mask, pol in zip(masks, polarities))))
    scores = [math.inf] * 16
    scores[0] = 0
    history = []
    for t in range(0, len(encoded), 3):
        seen = tuple(map(int, encoded[t:t + 3]))
        updated, parents = ([math.inf] * 16, [None] * 16)
        for state, cost in enumerate(scores):
            if cost == math.inf:
                continue
            for bit in range(2):
                nxt, predicted = transitions[state, bit]
                newcost = cost + sum((x != y for x, y in zip(predicted, seen)))
                if newcost < updated[nxt]:
                    updated[nxt] = newcost
                    parents[nxt] = (state, bit)
        scores = updated
        history.append(parents)
    state, bits = (0, [])
    for parents in reversed(history):
        state, bit = parents[state]
        bits.append(bit)
    assert state == 0
    bits.reverse()
    tail = capture['tail_bits']
    assert bits[-tail:] == [0] * tail
    bits = bits[:-tail]
    assert len(bits) == 8 * capture['payload_bytes']
    payload = bytes((sum((bits[i + j] << 7 - j for j in range(8))) for i in range(0, len(bits), 8)))
    assert crc(payload[:-4]) == int.from_bytes(payload[-4:], 'big')
    return payload[:-4].decode('ascii') + '|' + ','.join(map(str, masks)) + '|' + ''.join(map(str, polarities))


@handler('Fragmented Seating')
def fragmented_seating(files):
    """
    Model each person's slot as a bijection and enforce the given before/after, distance, parity
    and gap relations. Propagate allowable slots and backtrack on the most constrained remaining
    choice. Validate the completed ordering against every clue and preserve the record's
    requested serialization.
    """
    d = only_json(files)
    names, constraints = (d['names'], d['constraints'])
    adjacency = collections.defaultdict(list)
    for r in constraints:
        adjacency[r['a']].append(r)
        adjacency[r['b']].append(r)

    def check(r, a, b):
        kind, value = (r['kind'], r['value'])
        if kind == 'distance':
            return abs(a - b) == value
        if kind == 'before':
            return a < b
        if kind == 'parity':
            return abs(a - b) % 2 == value
        if kind == 'gap':
            return abs(a - b) >= value
        raise ValueError(kind)
    answers = []

    def dfs(assign, free):
        if len(assign) == len(names):
            answers.append(','.join(sorted(names, key=lambda x: assign[x])))
            return
        options = {}
        for name in names:
            if name in assign:
                continue
            options[name] = [v for v in free if all((check(r, v, assign[r['b']]) if r['a'] == name else check(r, assign[r['a']], v) for r in adjacency[name] if (r['b'] if r['a'] == name else r['a']) in assign))]
            if not options[name]:
                return
        name = min(options, key=lambda x: (len(options[x]), -len(adjacency[x])))
        for value in options[name]:
            assign[name] = value
            dfs(assign, free - {value})
            del assign[name]
    dfs({}, set(range(len(names))))
    assert len(answers) == 1
    return answers[0]


@handler('Hidden Dendrite')
def hidden_dendrite(files):
    """
    Take the modal value among repeated measurements for each leaf pair, removing the two
    altered observations. Reconstruct the ultrametric hierarchy by processing merge heights,
    verify the distinct binary merges against all true pair distances, and serialize each
    internal cluster by its full sorted descendant set in increasing height order.
    """
    d = only_json(files)
    votes = collections.defaultdict(list)
    for a, b, h in d['replicates']:
        votes[tuple(sorted((a, b)))].append(h)
    distances = {}
    for pair, heights in votes.items():
        counts = collections.Counter(heights).most_common()
        assert counts[0][1] >= 5
        distances[pair] = counts[0][0]
    clusters = {leaf: frozenset([leaf]) for leaf in d['leaves']}
    merges = []
    for (a, b), height in sorted(distances.items(), key=lambda kv: (kv[1], kv[0])):
        A, B = (clusters[a], clusters[b])
        if A == B:
            continue
        assert all((distances[tuple(sorted((x, y)))] == height for x in A for y in B))
        merged = A | B
        for leaf in merged:
            clusters[leaf] = merged
        merges.append((height, sorted(merged)))
    assert len(merges) == len(d['leaves']) - 1 and len({h for h, _ in merges}) == len(merges)
    return ';'.join((str(h) + ':' + ','.join(leaves) for h, leaves in merges))


@handler('Composite Register')
def composite_register(files):
    """
    Infer the shared affine transformation over F257 while rejecting probe exports with one bad
    cell. Validate the full matrix and offset against the prescribed errors, invert the
    transformation for the target blocks, remove permitted zero padding and check the ASCII
    payload hash.
    """
    import random
    d = only_json(files)
    p = d['p']
    probes = d['probes']
    width = len(probes[0][0])
    rng = random.Random(0)
    matrix = None
    for _ in range(2000):
        selected = rng.sample(probes, width + 1)
        A = [x + [1] for x, y in selected]
        try:
            rows = [solve_prime(A, [y[j] for x, y in selected], p) for j in range(width)]
        except AssertionError:
            continue
        errors = sum(((sum((row[i] * x[i] for i in range(width))) + row[-1]) % p != y[j] for x, y in probes for j, row in enumerate(rows)))
        if errors <= 5:
            matrix = rows
            break
    assert matrix is not None
    A = [row[:-1] for row in matrix]
    bias = [row[-1] for row in matrix]
    out = bytearray()
    for physical in d['target']:
        out.extend(solve_prime(A, [(v - b) % p for v, b in zip(physical, bias)], p))
    answer = bytes(out).rstrip(b'\x00').decode('ascii')
    assert hashlib.sha256(answer.encode()).hexdigest() == d['answer_sha256']
    return answer


def solve_binary(rows, values, width):
    aug = [r | v << width for r, v in zip(rows, values)]
    rank = 0
    pivots = []
    for col in range(width):
        pivot = next((i for i in range(rank, len(aug)) if aug[i] >> col & 1), None)
        if pivot is None:
            continue
        aug[rank], aug[pivot] = (aug[pivot], aug[rank])
        for i in range(len(aug)):
            if i != rank and aug[i] >> col & 1:
                aug[i] ^= aug[rank]
        pivots.append(col)
        rank += 1
    assert rank == width
    mask = (1 << width) - 1
    assert all((row & mask or not row >> width & 1 for row in aug))
    return sum(((aug[i] >> width & 1) << col for i, col in enumerate(pivots)))


@handler('Archive of Echoes: Broken Directory')
def broken_directory(files):
    """
    Decode both supported binary fragment revisions, including endian conventions, whitening,
    run-length representation and delta coding, and validate their local CRCs. Local ordinal and
    truncated-parent fields collide, so reconstruct candidate parent chains under the trusted
    block count and terminal value, and accept only the complete archive with the trusted
    SHA-256.
    """
    d = json.loads(files['directory-card.json'])
    valid = set()
    for name, raw in files.items():
        if not name.startswith('fragments/') or len(raw) < 8:
            continue
        for revision in ['A', 'B']:
            if revision == 'A':
                parent, ordinal, size, expected = struct.unpack('<BBHI', raw[:8])
            else:
                expected, ordinal, parent, size = struct.unpack('>IBBH', raw[:8])
            if ordinal >= 8 or size != len(raw) - 8 or size % 2:
                continue
            white = bytes((v ^ (parent ^ ordinal * 29) & 255 for v in raw[8:]))
            out = bytearray()
            previous = 0
            okay = True
            for a, b in zip(white[::2], white[1::2]):
                count, value = (a, b) if revision == 'A' else (b, a)
                if count == 0:
                    okay = False
                    break
                for _ in range(count):
                    previous ^= value
                    out.append(previous)
            if okay and crc(out) == expected:
                valid.add((parent, ordinal, expected, bytes(out)))
    blocks = sorted(valid)
    by = collections.defaultdict(list)
    for i, row in enumerate(blocks):
        by[row[0], row[1]].append(i)

    @functools.lru_cache(None)
    def feasible(step, parent):
        if step == d['blocks'] - 1:
            return any((blocks[i][2] == d['terminal_crc32'] for i in by[parent, step % 8]))
        return any((feasible(step + 1, blocks[i][2] & 255) for i in by[parent, step % 8]))
    answers = []

    def dfs(step, parent, used, out):
        for i in by[parent, step % 8]:
            if i in used:
                continue
            _, _, expected, body = blocks[i]
            if step == d['blocks'] - 1:
                if expected == d['terminal_crc32'] and hashlib.sha256(out + body).hexdigest() == d['archive_sha256']:
                    answers.append(out + body)
            elif feasible(step + 1, expected & 255):
                dfs(step + 1, expected & 255, used | {i}, out + body)
    dfs(0, 0, set(), b'')
    assert len(answers) == 1
    return answers[0].decode('ascii')


@handler('Factory Interlock')
def factory_interlock(files):
    """
    Enumerate legal operation dispatches respecting each job's internal order and machine
    availability. Place dispatched operations at their earliest allowed starts, maintain the
    current makespan and prune dominated schedules. Select the minimum makespan and then the
    required lexical dispatch vector.
    """
    d = only_json(files)
    jobs = d['jobs']
    n = len(jobs)
    machines = d['machines']
    total = sum(map(len, jobs))
    job_left = [[sum((duration for _, duration in job[pos:])) for pos in range(len(job) + 1)] for job in jobs]
    machine_left = [[[sum((duration for machine, duration in job[pos:] if machine == m)) for m in range(machines)] for pos in range(len(job) + 1)] for job in jobs]
    best = [math.inf, None]
    visited = set()

    def dfs(counts, jready, mready, path):
        state = (counts, jready, mready)
        if state in visited:
            return
        visited.add(state)
        lower = max(max((jready[j] + job_left[j][counts[j]] for j in range(n))), max((mready[m] + sum((machine_left[j][counts[j]][m] for j in range(n))) for m in range(machines))))
        if lower >= best[0]:
            return
        if len(path) == total:
            best[:] = [max(mready), path]
            return
        for j in range(n):
            if counts[j] == len(jobs[j]):
                continue
            m, duration = jobs[j][counts[j]]
            finish = max(jready[j], mready[m]) + duration
            next_counts = list(counts)
            next_counts[j] += 1
            next_jobs = list(jready)
            next_jobs[j] = finish
            next_machines = list(mready)
            next_machines[m] = finish
            dfs(tuple(next_counts), tuple(next_jobs), tuple(next_machines), path + (j,))
    dfs((0,) * n, (0,) * n, (0,) * machines, ())
    assert best[1] is not None
    return str(best[0]) + '|' + ','.join(map(str, best[1]))


@handler('Circular Bloom: Repeated Islands')
def circular_bloom(files):
    """
    Repair corrupted k-mer observations using the stated repeated coverage, then assemble the
    circular sequence with the long-range paired links as additional constraints. Repeated
    islands make a simple greedy overlap traversal insufficient. Use the required anchor to fix
    rotation and orientation, and verify the reconstructed sequence against all trusted checks.
    """
    d = json.loads(files['short-reads.json'])
    paired = json.loads(files['paired-reads.json'])
    translate = str.maketrans('ACGT', 'TGCA')

    def rc(word):
        return word.translate(translate)[::-1]
    counts = collections.Counter((min(w, rc(w)) for w in d['reads']))
    multiplicity = {w: (n + d['nominal_depth'] // 2) // d['nominal_depth'] for w, n in counts.items() if (n + d['nominal_depth'] // 2) // d['nominal_depth']}
    assert sum(multiplicity.values()) == d['length']
    adjacency = collections.defaultdict(list)
    for w, n in multiplicity.items():
        for oriented in (w, rc(w)):
            adjacency[oriented[:-1]].append((oriented, n))
    start = d['anchor'][:-1]
    reachable = {start}
    todo = [start]
    while todo:
        for w, n in adjacency[todo.pop()]:
            target = w[1:]
            if target not in reachable:
                reachable.add(target)
                todo.append(target)
    assert len(reachable) * 2 == len(adjacency)
    branches = {v: adjacency[v] for v in sorted(reachable) if len(adjacency[v]) > 1}

    def multiset_permutations(items):
        counts = {w: n for w, n in items}
        total = sum(counts.values())
        path = []

        def visit():
            if len(path) == total:
                yield tuple(path)
                return
            for w, n in list(counts.items()):
                if n:
                    counts[w] -= 1
                    path.append(w)
                    yield from visit()
                    path.pop()
                    counts[w] += 1
        yield from visit()
    branch_names = list(branches)
    options = [list(multiset_permutations(branches[v])) for v in branch_names]
    base = {w: n for v in reachable for w, n in adjacency[v]}
    assert sum(base.values()) == d['length']
    solutions = set()
    bridges = paired['pairs'] if isinstance(paired, dict) and 'pairs' in paired else paired
    if isinstance(bridges, dict):
        bridges = bridges['bridges']
    for selection in itertools.product(*options):
        exits = dict(zip(branch_names, selection))
        indices = {v: 0 for v in branch_names}
        remaining = base.copy()
        v = start
        chars = []
        for step in range(d['length']):
            if v in exits:
                idx = indices[v]
                if idx == len(exits[v]):
                    break
                w = exits[v][idx]
                indices[v] += 1
            else:
                w = adjacency[v][0][0]
            if not remaining[w]:
                break
            remaining[w] -= 1
            chars.append(w[-1])
            v = w[1:]
        else:
            if v != start:
                continue
            seq = (start + ''.join(chars))[:d['length']]
            if not seq.startswith(d['anchor']):
                continue
            extended = seq + seq[:d['k'] - 1]
            positions = collections.defaultdict(list)
            for pos in range(len(seq)):
                positions[extended[pos:pos + d['k']]].append(pos)
            valid = True
            for pair in bridges:
                left, right, distance = (pair['left'], pair['right'], pair['start_distance'])
                if not any(((pos + distance) % len(seq) in positions.get(r, []) for l, r in ((left, right), (rc(right), rc(left))) for pos in positions.get(l, []))):
                    valid = False
                    break
            if valid:
                solutions.add(seq)
    assert len(solutions) == 1, ('Circular assemblies', len(solutions))
    answer = solutions.pop()
    observed = collections.Counter((min((answer * 2)[i:i + d['k']], rc((answer * 2)[i:i + d['k']])) for i in range(len(answer))))
    assert observed == multiplicity
    return answer


@handler('Sequence Alignment')
def sequence_alignment(files):
    """
    Use dynamic programming over consumed-prefix lengths of both sequences, with deletion,
    insertion and match/substitution transitions carrying their stated costs. Retain (cost,
    operation string) so equal-cost alignments are broken by the full lexical operation
    sequence. Require that both input sequences are consumed completely.
    """
    d = only_json(files)
    a, b = (d['first'], d['second'])
    n, m = (len(a), len(b))
    dp = [[0] * (m + 1) for _ in range(n + 1)]
    for i in range(n, -1, -1):
        for j in range(m, -1, -1):
            if i == n and j == m:
                continue
            choices = []
            if i < n:
                choices.append(d['deletion'][a[i]] + dp[i + 1][j])
            if j < m:
                choices.append(d['insertion'][b[j]] + dp[i][j + 1])
            if i < n and j < m:
                choices.append(d['substitution'][a[i]][b[j]] + dp[i + 1][j + 1])
            dp[i][j] = min(choices)
    i = j = 0
    ops = []
    while i < n or j < m:
        if i < n and dp[i][j] == d['deletion'][a[i]] + dp[i + 1][j]:
            ops.append('D')
            i += 1
        elif j < m and dp[i][j] == d['insertion'][b[j]] + dp[i][j + 1]:
            ops.append('I')
            j += 1
        else:
            assert i < n and j < m and (dp[i][j] == d['substitution'][a[i]][b[j]] + dp[i + 1][j + 1])
            ops.append('M')
            i += 1
            j += 1
    return str(dp[0][0]) + '|' + ''.join(ops)


@handler('Drifted Public Clocks')
def drifted_public_clocks(files):
    """
    Fit each clock as an integer quadratic using consistent calibration subsets, then verify it
    against the full collection of ties and reject the false ones. For every target local tick,
    solve for its unique nonnegative reference tick below the stated limit. Emit answers in
    target order, not clock order.
    """
    from fractions import Fraction
    d = only_json(files)
    grouped = collections.defaultdict(list)
    for channel, x, y in d['tie_points']:
        grouped[channel].append((x, y))
    equations = {}
    for channel, points in grouped.items():
        possibilities = {}
        for triple in itertools.combinations(points, 3):
            (x0, y0), (x1, y1), (x2, y2) = sorted(triple)
            if len({x0, x1, x2}) < 3:
                continue
            slope01 = Fraction(y1 - y0, x1 - x0)
            slope12 = Fraction(y2 - y1, x2 - x1)
            a = (slope12 - slope01) / (x2 - x0)
            b = slope01 - a * (x0 + x1)
            c = y0 - a * x0 * x0 - b * x0
            if a <= 0 or any((v.denominator != 1 for v in (a, b, c))):
                continue
            coeff = tuple(map(int, (a, b, c)))
            possibilities[coeff] = sum((a * x * x + b * x + c == y for x, y in points))
        ranked = sorted(possibilities, key=possibilities.get, reverse=True)
        assert ranked and possibilities[ranked[0]] > len(points) // 2
        assert len(ranked) == 1 or possibilities[ranked[0]] > possibilities[ranked[1]]
        equations[channel] = ranked[0]
    answer = []
    for channel, local in d['targets']:
        a, b, c = equations[channel]
        discriminant = b * b - 4 * a * (c - local)
        root = math.isqrt(discriminant)
        assert root * root == discriminant
        matches = {(-b + signed) // (2 * a) for signed in (-root, root) if (-b + signed) % (2 * a) == 0 and 0 <= (-b + signed) // (2 * a) < 100000}
        assert len(matches) == 1
        answer.append(matches.pop())
    result = ','.join(map(str, answer))
    assert hashlib.sha256(result.encode()).hexdigest() == d['answer_sha256']
    return result


@handler('Residue Chronicle')
def residue_chronicle(files):
    """
    Recover each modular channel's affine calibration while rejecting its damaged probes.
    Convert target readings to residues, then reconstruct the bounded integer from consistent
    channel subsets with the Chinese remainder theorem. Use the prescribed byte representation
    and hash to select the genuine integer and report false channel IDs.
    """
    calibration = json.loads(files['channel-calibration.json'])
    d = json.loads(files['captures.json'])
    channels = {}
    for channel in calibration['channels']:
        p = channel['modulus']
        points = channel['test_vectors']
        candidates = {}
        for (x, y), (xx, yy) in itertools.combinations(points, 2):
            if (xx - x) % p == 0:
                continue
            a = (yy - y) * pow((xx - x) % p, -1, p) % p
            b = (y - a * x) % p
            if a:
                candidates[a, b] = sum(((a * t + b) % p != v for t, v in points))
        matches = [c for c, errors in candidates.items() if errors <= calibration['faults_per_channel']]
        assert len(matches) == 1
        a, b = matches[0]
        channels[channel['channel']] = (p, a, b)
    residues = []
    for row in d['records']:
        name = row['channel']
        p, a, b = channels[name]
        residues.append((name, p, (row['captured'] - b) * pow(a, -1, p) % p))
    modulus = math.prod((p for _, p, _ in residues))
    combined = sum((r * (modulus // p) * pow(modulus // p, -1, p) for _, p, r in residues)) % modulus
    answers = set()
    for excluded in itertools.combinations(range(len(residues)), d['faults']):
        product = math.prod((residues[i][1] for i in excluded))
        candidate = combined % (modulus // product)
        if candidate >= 1 << d['bit_limit']:
            continue
        bad = sorted((name for name, p, r in residues if candidate % p != r))
        if len(bad) != d['faults']:
            continue
        if hashlib.sha256(candidate.to_bytes((d['bit_limit'] + 7) // 8, 'big')).hexdigest() == d['sha256']:
            answers.add(str(candidate) + '|' + ','.join(bad))
    assert len(answers) == 1
    return answers.pop()


@handler('Adjacent Powers')
def adjacent_powers(files):
    """
    Learn the permutation's successor mapping directly from adjacent powers in each probe.
    Verify that the recovered map forms the required full cycle and reproduces all calibrations.
    Use that cycle to invert target powers and serialize the recovered inputs.
    """
    d = only_json(files)
    permutation = {pk: pk1 for original, pk, pk1 in d['probes']}
    assert len(permutation) == 43 and len(set(permutation.values())) == 43
    cycle = []
    v = 0
    while v not in cycle:
        cycle.append(v)
        v = permutation[v]
    assert len(cycle) == 43 and v == 0
    shift = {(cycle.index(pk) - cycle.index(original)) % 43 for original, pk, pk1 in d['probes']}
    assert len(shift) == 1
    inverse = {v: k for k, v in permutation.items()}
    answer = ','.join((str(inverse[v]) for v in d['target']))
    assert hashlib.sha256(answer.encode()).hexdigest() == d['answer_sha256']
    return answer


@handler('Sable Grammar: Fractured Dialects')
def sable_grammar(files):
    """
    Infer reusable stems and grammatical affixes by consistency across the partially glossed
    training examples and their role/tense distinctions. Enumerate compatible assignments rather
    than filling missing glosses by guesswork. Apply the recovered grammar to the requested
    queries and serialize answers in the supplied order.
    """
    import os
    d = only_json(files)
    examples = d['examples']
    tenses = sorted({r['gloss'][5] for r in examples})
    orders = {}
    for tense in tenses:
        rows = [r for r in examples if r['gloss'][5] == tense]
        matches = []
        for order in itertools.permutations(range(3)):
            maps = [collections.defaultdict(set) for _ in range(3)]
            for row in rows:
                words = row['utterance'].split()
                g = row['gloss']
                values = [(g[0], g[1]), (g[3], g[4]), (g[2],)]
                for role, pos in enumerate(order):
                    if values[role][0] != '?':
                        maps[role][words[pos]].add(values[role])
            if all((len(v) == 1 for table in maps for v in table.values())):
                matches.append(order)
        assert len(matches) == 1
        orders[tense] = matches[0]
    role_words = [set(), set()]
    verb_words = {t: set() for t in tenses}
    for row in examples:
        words = row['utterance'].split()
        tense = row['gloss'][5]
        order = orders[tense]
        for role in range(2):
            role_words[role].add(words[order[role]])
        verb_words[tense].add(words[order[2]])
    prefixes = [os.path.commonprefix(sorted(words)) for words in role_words]
    suffixes = {t: os.path.commonprefix([w[::-1] for w in words])[::-1] for t, words in verb_words.items()}
    assert all(prefixes) and len(set(prefixes)) == 2 and all(suffixes.values())
    nouns = {}
    verbs = {}
    for row in examples:
        g = row['gloss']
        words = row['utterance'].split()
        order = orders[g[5]]
        for role, fields in enumerate(((0, 1), (3, 4))):
            word = words[order[role]]
            assert word.startswith(prefixes[role])
            form = word[len(prefixes[role]):]
            value = tuple((g[i] for i in fields))
            if value[0] != '?':
                assert form not in nouns or nouns[form] == value
                nouns[form] = value
        word = words[order[2]]
        suffix = suffixes[g[5]]
        assert word.endswith(suffix)
        stem = word[:-len(suffix)]
        if g[2] != '?':
            assert stem not in verbs or verbs[stem] == g[2]
            verbs[stem] = g[2]
    answers = []
    for query in d['queries']:
        words = query.split()
        matches = []
        for tense, order in orders.items():
            subject, object_, verb = [words[i] for i in order]
            if not (subject.startswith(prefixes[0]) and object_.startswith(prefixes[1]) and verb.endswith(suffixes[tense])):
                continue
            s = nouns.get(subject[len(prefixes[0]):])
            o = nouns.get(object_[len(prefixes[1]):])
            v = verbs.get(verb[:-len(suffixes[tense])])
            if s and o and v:
                matches.append((s[0], s[1], v, o[0], o[1], tense))
        assert len(matches) == 1, (query, matches)
        answers.append('-'.join(matches[0]))
    return '|'.join(answers)


@handler('Numbered Shares')
def numbered_shares(files):
    """
    Recover evaluation coordinates from the quadratic/cubic position tags, then decode the
    polynomial shares with Berlekamp-Welch despite the specified corrupt evaluations. Divide the
    recovered numerator by the error locator exactly, verify all expected agreements, and
    serialize polynomial coefficients constant-first.
    """
    d = only_json(files)
    p = d['p']
    positions = {((x * x + 17 * x + 9) % p, (x * x * x + 3 * x) % p): x for x in range(1, 101)}
    pairs = [(positions[a, b], y) for a, b, y in d['shares']]
    k = 12
    e = 9
    matrix = []
    target = []
    for x, y in pairs:
        powers = [pow(x, j, p) for j in range(k + e)]
        matrix.append(powers + [-y * powers[j] % p for j in range(e)])
        target.append(y * pow(x, e, p) % p)
    solution = solve_prime(matrix, target, p)
    q = solution[:k + e]
    locator = solution[k + e:] + [1]
    quotient = [0] * k
    remainder = q[:]
    for degree in range(len(remainder) - 1, e - 1, -1):
        coefficient = remainder[degree]
        quotient[degree - e] = coefficient
        for j, c in enumerate(locator):
            remainder[degree - e + j] = (remainder[degree - e + j] - coefficient * c) % p
    assert not any(remainder)
    assert sum((sum((c * pow(x, j, p) for j, c in enumerate(quotient))) % p != y for x, y in pairs)) == e
    answer = ','.join(map(str, quotient))
    assert hashlib.sha256(answer.encode()).hexdigest() == d['answer_sha256']
    return answer


@handler('Drift Register')
def drift_register(files):
    """
    Search the allowed gain, bias and period parameters of raw=gain*t+bias+floor(t/period).
    Accept only calibrations with the prescribed number of mismatches. Invert every genuine
    event reading, sort events by their distinct physical times, then append the recovered
    device parameters in the requested order.
    """
    d = only_json(files)
    groups = collections.defaultdict(list)
    for r in d['calibration']:
        groups[r['device']].append(r)
    parameters = {}
    for device, rows in sorted(groups.items()):
        matches = []
        for gain in d['gain_options']:
            for period in range(d['step_period_bounds'][0], d['step_period_bounds'][1] + 1):
                biases = collections.Counter((r['raw'] - gain * r['reference'] - r['reference'] // period for r in rows))
                for bias, count in biases.items():
                    if d['bias_bounds'][0] <= bias <= d['bias_bounds'][1] and count >= len(rows) - d['bad_per_device']:
                        matches.append((gain, bias, period))
        assert len(matches) == 1
        parameters[device] = matches[0]
    events = []
    for row in d['events']:
        gain, bias, period = parameters[row['device']]
        target = row['raw'] - bias
        estimate = target * period // (gain * period + 1)
        candidates = [t for t in range(max(0, estimate - 2), estimate + 3) if gain * t + bias + t // period == row['raw']]
        assert len(candidates) == 1
        events.append((candidates[0], row['id']))
    assert len({t for t, _ in events}) == len(events)
    return ','.join((name for t, name in sorted(events))) + '|' + ';'.join((device + ':' + ','.join(map(str, params)) for device, params in sorted(parameters.items())))


@handler('Sealed Cargo')
def sealed_cargo(files):
    """
    Solve the minimum-bin packing problem with both capacity and incompatibility constraints.
    Enumerate feasible groups and search exact covers of all items, pruning by capacity and
    remaining-bin lower bounds. Compare equal-bin solutions using the canonical sorted container
    groups rather than discovery order.
    """
    d = only_json(files)
    weights = d['weights']
    n = len(weights)
    capacity = d['capacity']
    bad = [0] * n
    for a, b in d['incompatibilities']:
        bad[a] |= 1 << b
        bad[b] |= 1 << a
    sums = [0] * (1 << n)
    valid = [False] * (1 << n)
    valid[0] = True
    options = collections.defaultdict(list)
    for mask in range(1, 1 << n):
        bit = mask & -mask
        i = bit.bit_length() - 1
        rest = mask ^ bit
        sums[mask] = sums[rest] + weights[i]
        valid[mask] = valid[rest] and sums[mask] <= capacity and (not bad[i] & rest)
        if valid[mask]:
            options[i].append((tuple((j for j in range(n) if mask >> j & 1)), mask))
    for choices in options.values():
        choices.sort()

    @functools.lru_cache(None)
    def solve(remaining):
        if not remaining:
            return ()
        first = (remaining & -remaining).bit_length() - 1
        best = None
        for items, mask in options[first]:
            if mask & remaining != mask:
                continue
            other = remaining ^ mask
            if best is not None and 1 + (sums[other] + capacity - 1) // capacity > len(best):
                continue
            candidate = (items,) + solve(other)
            if best is None or (len(candidate), candidate) < (len(best), best):
                best = candidate
        assert best is not None
        return best
    answer = solve((1 << n) - 1)
    return str(len(answer)) + '|' + ';'.join((','.join(map(str, items)) for items in answer))


@handler('Unwritten Parities')
def unwritten_parities(files):
    """
    Substitute all known image cells into the trusted XOR parity equations, then solve the
    remaining binary variables by Gaussian elimination over GF2. Require enough independent
    constraints for a unique assignment, rebuild the complete row-major binary image and
    validate its CRC.
    """
    d = only_json(files)
    n = d['width'] ** 2
    known = {int(k): v for k, v in d['known'].items()}
    missing = [i for i in range(n) if i not in known]
    index = {v: i for i, v in enumerate(missing)}
    rows = []
    rhs = []
    for equation in d['parities']:
        row = 0
        value = equation['parity']
        for cell in equation['cells']:
            if cell in known:
                value ^= known[cell]
            else:
                row ^= 1 << index[cell]
        rows.append(row)
        rhs.append(value)
    solution = solve_binary(rows, rhs, len(missing))
    assert solution is not None
    for cell, j in index.items():
        known[cell] = solution >> j & 1
    answer = ''.join((str(known[i]) for i in range(n)))
    assert crc(answer.encode()) == d['checksum']
    assert all((functools.reduce(int.__xor__, (known[i] for i in r['cells']), 0) == r['parity'] for r in d['parities']))
    return answer


@handler('Fractional Press')
def fractional_press(files):
    """
    Decode the arithmetic-coded message using exact rational intervals, not floating-point
    approximations. Refine the current interval according to the supplied symbol weights and
    binary rational tag for the known message length. Check the final decoded message with its
    CRC.
    """
    from fractions import Fraction
    d = only_json(files)
    value = Fraction(int(d['tag_hex'], 16), 1 << d['denominator_power'])
    weights = d['weights']
    total = sum(weights)
    cuts = [0]
    for weight in weights:
        cuts.append(cuts[-1] + weight)
    answer = []
    for _ in range(d['length']):
        scaled = value * total
        index = next((j for j in range(len(weights)) if cuts[j] <= scaled < cuts[j + 1]))
        answer.append(d['alphabet'][index])
        value = (scaled - cuts[index]) / weights[index]
    result = ''.join(answer)
    assert 0 < value < 1 and crc(result.encode()) == d['crc32']
    return result


@handler('Stripe Morgue')
def stripe_morgue(files):
    """
    Group the binary shards by their ten-byte tag and evaluation coordinate. Decode each column
    as a degree-seven polynomial over the stated prime with two corrupt surviving evaluations;
    the missing evaluation is an erasure. Reconstruct the eight coefficient rows, parse their
    logical chunk index and length, and validate their CRC and zero padding. Concatenate text by
    logical index and list corrupt shard IDs.
    """
    d = json.loads(files['rack-card.json'])
    groups = collections.defaultdict(list)
    p = d['field']
    k = d['degree'] + 1
    for name, raw in files.items():
        if not name.endswith('.bin'):
            continue
        tag = raw[:d['classification_tag_bytes']]
        x = raw[d['classification_tag_bytes']]
        values = struct.unpack('>' + 'H' * d['value_columns'], raw[d['classification_tag_bytes'] + 1:])
        groups[tag].append((pathlib.PurePosixPath(name).stem, x, values))
    chunks = {}
    bad = set()
    for tag, rows in groups.items():
        columns = []
        local_bad = set()
        for col in range(d['value_columns']):
            coefficients = bw_decode([(x, values[col]) for name, x, values in rows], k=k, errors=2, p=p)
            columns.append(coefficients)
            current_bad = {name for name, x, values in rows if sum((c * pow(x, j, p) for j, c in enumerate(coefficients))) % p != values[col]}
            assert len(current_bad) == 2
            if col:
                assert current_bad == local_bad
            else:
                local_bad = current_bad
        bad.update(local_bad)
        frame = bytes((columns[col][row] for row in range(k) for col in range(d['value_columns'])))
        index, length = frame[:2]
        end = 2 + length
        assert crc(frame[:end]) == int.from_bytes(frame[end:end + 4], 'big') and (not any(frame[end + 4:]))
        assert index not in chunks
        chunks[index] = frame[2:end].decode('ascii')
    assert sorted(chunks) == list(range(len(chunks)))
    return ''.join((chunks[i] for i in range(len(chunks)))) + '|' + ','.join(sorted(bad))


def phase_mesh(files):
    """
    Use modular edge differences and cycle consistency to recover vertex phases relative to the
    fixed anchor. Vote over independent paths to resist corrupted edges, then verify the
    complete graph against the recovered phase vector. Return phases and every inconsistent edge
    ID in their stated orders.
    """
    d = only_json(files)
    p, nodes = (d['modulus'], d['nodes'])
    anchor, anchored = d['anchor']
    edges = {}
    for r in d['readings']:
        edges[r['a'], r['b']] = r['delta']
        edges[r['b'], r['a']] = -r['delta'] % p
    phases = {anchor: anchored}
    for node in nodes:
        if node == anchor:
            continue
        votes = [(anchored + edges[anchor, node]) % p]
        votes += [(anchored + edges[anchor, mid] + edges[mid, node]) % p for mid in nodes if mid not in (anchor, node)]
        ranked = collections.Counter(votes).most_common()
        assert ranked[0][1] > ranked[1][1]
        phases[node] = ranked[0][0]
    false = sorted((r['id'] for r in d['readings'] if (phases[r['b']] - phases[r['a']]) % p != r['delta']))
    assert len(false) == d['faults']
    for node in nodes:
        votes = collections.Counter(((phases[other] + edges[other, node]) % p for other in nodes if other != node))
        assert votes.most_common(1)[0][0] == phases[node]
    return ','.join((str(phases[n]) for n in nodes)) + '|' + ','.join(false)


def causal_order(files):
    """
    Sort groups by their slot sums and use the minimum-sum property to prove each group occupies
    its next contiguous block. Enumerate within-group permutations consistent with the weighted
    moment and local precedence constraints. Combine them, enforce every cross-group precedence
    relation, and use the trusted order CRC to identify the unique chronology.
    """
    d = only_json(files)
    grouped = sorted(d['groups'], key=lambda g: g['slot_sum'])
    candidates = []
    occupied = 0
    for group in grouped:
        size = len(group['members'])
        positions = list(range(occupied, occupied + size))
        assert sum(positions) == group['slot_sum']
        ranks = {name: i + 1 for i, name in enumerate(sorted(group['members']))}
        options = []
        for order in itertools.permutations(group['members']):
            pos = dict(zip(order, positions))
            if sum((ranks[name] * pos[name] for name in order)) != group['weighted']:
                continue
            if any((a in pos and b in pos and (pos[a] >= pos[b]) for a, b in d['precedence'])):
                continue
            options.append(order)
        assert options
        candidates.append(options)
        occupied += size
    solutions = []
    for choice in itertools.product(*candidates):
        order = sum((list(g) for g in choice), [])
        pos = {name: i for i, name in enumerate(order)}
        if any((pos[a] >= pos[b] for a, b in d['precedence'])):
            continue
        answer = ','.join(order)
        if crc(answer.encode()) == d['order_crc32']:
            solutions.append(answer)
    assert len(solutions) == 1
    return solutions[0]


def twofold_inventory(files):
    """
    Split the item list in half and enumerate subsets, recording total mass, total flux and
    packed per-class counts. Meet in the middle by looking up the exact complementary totals and
    counts. Verify the full selected shipment against both measurements and every class quota,
    require one resulting solution, and sort its object IDs.
    """
    d = only_json(files)
    items = d['items']
    split = len(items) // 2
    limits = d['class_counts']
    target_counts = sum((n << 4 * i for i, n in enumerate(limits)))

    def subsets(part):
        states = [(0, 0, 0, 0)]
        for i, item in enumerate(part):
            cls = item['class']
            extra = []
            for mass, flux, counts, mask in states:
                if counts >> 4 * cls & 15 >= limits[cls]:
                    continue
                extra.append((mass + item['mass'], flux + item['flux'], counts + (1 << 4 * cls), mask | 1 << i))
            states.extend(extra)
        return states
    left = {(mass, flux, counts): mask for mass, flux, counts, mask in subsets(items[:split])}
    found = []
    for mass, flux, counts, mask in subsets(items[split:]):
        key = (d['total_mass'] - mass, d['total_flux'] - flux, target_counts - counts)
        if key in left:
            full = left[key] | mask << split
            selection = [item for i, item in enumerate(items) if full >> i & 1]
            assert sum((x['mass'] for x in selection)) == d['total_mass']
            assert sum((x['flux'] for x in selection)) == d['total_flux']
            assert [sum((x['class'] == i for x in selection)) for i in range(5)] == limits
            found.append(','.join(sorted((x['id'] for x in selection))))
    assert len(found) == 1
    return found[0]


HANDLERS.update({'Phase Mesh': phase_mesh, 'Causal Order': causal_order, 'Twofold Inventory': twofold_inventory})



# Survey-stage record solvers.


@handler('Cipher Cages')
def cages(files):
    """
    Model one integer per grid cell. Constrain each value to 1..8, every row and column to be
    distinct, each cage sum to its recorded value, and every given to its fixed digit. Do not
    add cage-level uniqueness: repeats are explicitly permitted. Solve with Z3, then block the
    complete model and require unsatisfiability to establish uniqueness. Serialize the 64 digits
    row-major.
    """
    d = only_json(files)
    n = d['size']
    names = ['c' + str(i) for i in range(n * n)]
    decls = '\n'.join(('(declare-const ' + x + ' Int)' for x in names))
    cons = ['(and (<= 1 ' + x + ') (<= ' + x + ' ' + str(n) + '))' for x in names]
    for r in range(n):
        cons.append('(distinct ' + ' '.join(names[r * n:(r + 1) * n]) + ')')
    for c in range(n):
        cons.append('(distinct ' + ' '.join(names[c::n]) + ')')
    for cage in d['cages']:
        cons.append('(= (+ ' + ' '.join((names[i] for i in cage['cells'])) + ') ' + str(cage['sum']) + ')')
    for c, v in d['givens']:
        cons.append('(= ' + names[c] + ' ' + str(v) + ')')
    return ''.join(map(str, smt_ints(decls, cons, names, unique=True)))


@handler('Split Codeword')
def split_codeword(files):
    """
    Use Berlekamp-Welch decoding over F257 with a monic degree-five error locator E and Q=P*E of
    degree at most fourteen. Solve Q(x_i)=y_i*E(x_i) as a modular linear system, divide Q by E
    exactly, and verify the recovered polynomial is monic of degree nine and disagrees at
    exactly five samples. Enumerate its nine distinct field roots, sort them numerically, and
    check the supplied answer hash.
    """
    d = only_json(files)
    p = d['p']
    samples = d['observations']
    errors = 5
    k = 10
    A = []
    rhs = []
    for x, y in samples:
        A.append([pow(x, j, p) for j in range(k + errors)] + [-y * pow(x, j, p) % p for j in range(errors)])
        rhs.append(y * pow(x, errors, p) % p)
    sol = solve_prime(A, rhs, p)
    Q = sol[:k + errors]
    E = sol[k + errors:] + [1]
    coef = [0] * k
    for j in range(len(Q) - 1, errors - 1, -1):
        c = Q[j]
        coef[j - errors] = c
        for t, v in enumerate(E):
            Q[j - errors + t] = (Q[j - errors + t] - c * v) % p
    assert not any(Q) and coef[-1] == 1
    assert sum((sum((c * pow(x, j, p) for j, c in enumerate(coef))) % p != y for x, y in samples)) == errors
    roots = [x for x in range(p) if sum((c * pow(x, j, p) for j, c in enumerate(coef))) % p == 0]
    assert len(roots) == 9
    ans = ','.join(map(str, roots))
    assert hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256']
    return ans


def parse_html(pt):
    entries = []
    for a in re.findall('<article>(.*?)</article>', pt.decode(), flags=re.S):
        name = html.unescape(re.search('<h2>(.*?)</h2>', a, flags=re.S)[1])
        desc = html.unescape(re.search('<pre>(.*?)</pre>', a, flags=re.S)[1])
        data = json.loads(re.search('<script type="application/json">(.*?)</script>', a, flags=re.S)[1])
        files = {}
        for f in data:
            if 'json' in f:
                files[f['name']] = json.dumps(f['json']).encode()
            elif 'base64' in f:
                files[f['name']] = base64.b64decode(f['base64'])
            elif 'text' in f:
                files[f['name']] = f['text'].encode()
            elif 'b64' in f:
                files[f['name']] = base64.b64decode(f['b64'])
            else:
                raise ValueError(f.keys())
        entries.append((name, desc, files))
    assert entries
    return entries


@handler('Interference Spectrum')
def spectrum(files):
    """
    Solve the four-channel weighted graph-coloring problem by exact backtracking. Use assigned
    neighbors to remove unavailable channels, choose a constrained unassigned vertex, and prune
    by the sum of minimum remaining costs. Compare complete solutions by (total cost, full
    channel vector), not by the order in which vertices were visited.
    """
    d = only_json(files)
    n = len(d['costs'])
    cost = d['costs']
    adj = [set() for _ in range(n)]
    for a, b in d['edges']:
        adj[a].add(b)
        adj[b].add(a)
    best = (10 ** 9, ())
    vec = [-1] * n

    def search(total):
        nonlocal best
        avail = {i: [c for c in range(4) if all((vec[j] != c for j in adj[i]))] for i in range(n) if vec[i] < 0}
        if not avail:
            best = min(best, (total, tuple(vec)))
            return
        if any((not v for v in avail.values())):
            return
        if total + sum((min((cost[i][c] for c in choices)) for i, choices in avail.items())) > best[0]:
            return
        i = min(avail, key=lambda i: (len(avail[i]), -len(adj[i]), i))
        for c in sorted(avail[i], key=lambda c: (cost[i][c], c)):
            vec[i] = c
            search(total + cost[i][c])
            vec[i] = -1
    search(0)
    assert best[1]
    return str(best[0]) + '|' + ''.join(map(str, best[1]))


@handler('Residue Mirror')
def residue_mirror(files):
    """
    For each prime, enumerate the roots of the supplied quadratic and retain the one satisfying
    both the quadratic and cubic tags. Combine the selected residues by the Chinese remainder
    theorem, require the stated size bound, and verify the decimal answer hash.
    """
    d = only_json(files)
    v = 0
    M = 1
    for p, s, t, a, b, q, c in d['rows']:
        roots = [x for x in range(p) if (x * x - s * x + t) % p == 0 and (a * x * x + b * x) % p == q and ((x * x * x + 3 * x + 5) % p == c)]
        assert len(roots) == 1
        v += (roots[0] - v) * pow(M, -1, p) % p * M
        M *= p
    assert v < 2 ** 105
    ans = str(v)
    assert hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256']
    return ans


@handler('Spectrum Card')
def spectrum_card(files):
    """
    Measure the common clock scale from the known training symbols, then estimate the energy at
    the calibrated candidate frequencies to learn the complete 32-symbol tone-pair dictionary.
    Test the listed alternating duration differences against the sync and CRC. The training uses
    624 samples instead of the nominal 640, giving a 0.975 scale. Return both the decoded
    message and nominal-frequency dictionary in alphabet order.
    """
    import io, wave, numpy as np
    card = json.loads(files['terminal-card.json'])

    def wav(data):
        with wave.open(io.BytesIO(data)) as f:
            assert f.getnchannels() == 1 and f.getsampwidth() == 2
            return (np.frombuffer(f.readframes(f.getnframes()), dtype='<i2').astype(float), f.getframerate())
    train, sr = wav(files['training.wav'])
    signal, sr2 = wav(files['recording.wav'])
    assert sr == sr2
    n = len(train) // len(card['training_symbols'])
    assert len(train) == n * 32
    factor = n / card['nominal_training_samples']
    freq = np.array(card['nominal_frequency_candidates'])
    osc = {}

    def pair(segment):
        segment = segment[32:-32]
        L = len(segment)
        if L not in osc:
            osc[L] = np.exp(-2j * np.pi * freq[:, None] / factor * np.arange(L)[None, :] / sr)
        energy = np.abs(osc[L] @ segment)
        ix = np.argsort(energy)[-2:]
        return tuple(sorted(map(int, freq[ix])))
    code = {ch: pair(train[i * n:(i + 1) * n]) for i, ch in enumerate(card['training_symbols'])}
    rev = {v: k for k, v in code.items()}
    assert len(rev) == 32
    start = int(np.flatnonzero(signal)[0])
    assert card['start_interval'][0] <= start <= card['start_interval'][1]
    matches = []
    count = len(card['sync']) + card['payload_symbols'] + 7
    for delta in card['actual_duration_delta_candidates']:
        for phase in range(2):
            pos = start
            out = ''
            for i in range(count):
                length = n + delta * ((i + phase) % 2)
                if pos + length > len(signal):
                    break
                p = pair(signal[pos:pos + length])
                pos += length
                if p not in rev:
                    break
                out += rev[p]
            if len(out) != count or not out.startswith(card['sync']):
                continue
            msg = out[len(card['sync']):-7]
            crcval = 0
            for ch in out[-7:]:
                crcval = crcval * 32 + card['alphabet'].index(ch)
            if zlib.crc32(msg.encode()) & 4294967295 == crcval:
                matches.append(msg)
    assert len(set(matches)) == 1
    return matches[0] + '|' + ','.join((str(code[ch][0]) + '/' + str(code[ch][1]) for ch in card['alphabet']))


@handler('Threefold Budget')
def threefold(files):
    """
    Use binary integer optimization for the three-budget subset problem. First maximize benefit.
    Then fix that optimum and determine the lexicographically smallest sorted selected-ID list
    by feasibility tests. All item benefits are positive, so adding an item cannot preserve the
    same benefit merely to create a longer prefix tie. Recheck every budget before emitting the
    optimum and IDs.
    """
    import numpy as np
    from scipy.optimize import milp, Bounds, LinearConstraint
    d = only_json(files)
    items = sorted(d['items'], key=lambda x: x['id'])
    n = len(items)
    values = np.array([x['value'] for x in items])
    costs = np.array([x['costs'] for x in items]).T
    con = LinearConstraint(costs, -np.inf, np.array(d['budgets']))
    r = milp(-values.astype(float), integrality=np.ones(n), bounds=Bounds(0, 1), constraints=con, options={'mip_rel_gap': 0})
    assert r.success
    rnd = np.rint(r.x).astype(int)
    opt = int(values @ rnd)
    r2 = milp(-np.array([2.0 ** (n - i - 1) for i in range(n)]), integrality=np.ones(n), bounds=Bounds(0, 1), constraints=[con, LinearConstraint(values, opt, opt)], options={'mip_rel_gap': 0})
    assert r2.success
    sel = np.rint(r2.x).astype(int)
    assert int(values @ sel) == opt and all(costs @ sel <= d['budgets'])
    return str(opt) + '|' + ','.join((x['id'] for x, b in zip(items, sel) if b))


@handler('Phantom Choir: Detuned Pilot')
def phantom_pilot(files):
    """
    Subtract the stereo channels to suppress common-polarity decoy tones. Measure the two pilot
    bursts to recover the common 1.025 sample-clock scale, giving 656- and 820-sample symbol
    durations. Test both alternating phases and allowed start positions, decode the low/high
    tone grid, and require the six-symbol sync and CRC. Deduplicate identical valid messages
    reached through equivalent timing hypotheses.
    """
    import io, wave, numpy as np
    d = json.loads(files['receiver-card.json'])

    def load(data):
        with wave.open(io.BytesIO(data)) as f:
            assert f.getnchannels() == 2 and f.getsampwidth() == 2
            a = np.frombuffer(f.readframes(f.getnframes()), dtype='<i2').astype(float).reshape(-1, 2)
            return (a[:, 0] - a[:, 1], f.getframerate())
    pilot, sr = load(files['pilot.wav'])
    signal, sr2 = load(files['receiver.wav'])
    assert sr == sr2
    nz = np.flatnonzero(pilot)
    groups = np.split(nz, np.flatnonzero(np.diff(nz) > 20) + 1)
    assert len(groups) == 2
    lens = [int(g[-1] - g[0] + 1) for g in groups]
    factor = lens[0] / d['nominal_pilot_samples'][0]
    assert lens[1] / d['nominal_pilot_samples'][1] == factor
    start = int(np.flatnonzero(signal)[0])
    assert d['start_interval'][0] <= start <= d['start_interval'][1]
    freqs = np.array(d['low_nominal_hz'] + d['high_nominal_hz'])
    osc = {}

    def decode(seg):
        seg = seg[32:-32]
        L = len(seg)
        if L not in osc:
            osc[L] = np.exp(-2j * np.pi * freqs[:, None] / factor * np.arange(L)[None, :] / sr)
        energy = np.abs(osc[L] @ seg)
        r = int(np.argmax(energy[:4]))
        c = int(np.argmax(energy[4:]))
        return d['alphabet'][r * 8 + c]
    matches = []
    count = len(d['sync']) + d['payload_symbols'] + 7
    for phase in range(2):
        pos = start
        out = ''
        for i in range(count):
            n = lens[(i + phase) % 2]
            out += decode(signal[pos:pos + n])
            pos += n
        if not out.startswith(d['sync']):
            continue
        msg = out[len(d['sync']):-7]
        check = 0
        for ch in out[-7:]:
            check = check * 32 + d['alphabet'].index(ch)
        if zlib.crc32(msg.encode()) & 4294967295 == check:
            matches.append(msg)
    assert len(set(matches)) == 1
    return matches[0]


@handler('Resonance Kernel')
def resonance_kernel(files):
    """
    Fit the bounded integer nine-tap filter and bias using deterministic, seeded sample-and-
    consensus trials; fix the newest coefficient to one and verify exactly nine bad calibration
    readings. Test chronological rotations of the capture, invert the causal filter using the
    provided history, and retain an ASCII result with the correct CRC. The history is oldest-
    first while the recovered kernel is newest-first.
    """
    import numpy as np, random
    d = json.loads(files['impulse-calibration.json'])
    cap = json.loads(files['shuffled-ring.json'])
    k = d['kernel_length']
    tr = d['trials']
    rng = random.Random(0)
    A = np.array([x[1:] + [1] for x, y in tr], dtype=float)
    Y = np.array([y - x[0] for x, y in tr], dtype=float)
    found = None
    for _ in range(10000):
        ix = rng.sample(range(len(tr)), k)
        try:
            x = np.linalg.solve(A[ix], Y[ix])
        except np.linalg.LinAlgError:
            continue
        v = np.rint(x).astype(int)
        if not all((d['coefficient_range'][0] <= c <= d['coefficient_range'][1] for c in v[:-1])) or not d['bias_range'][0] <= v[-1] <= d['bias_range'][1]:
            continue
        if np.count_nonzero(A @ v != Y) == d['faults']:
            found = v
            break
    assert found is not None
    co = [1] + list(map(int, found[:-1]))
    bias = int(found[-1])
    samples = cap['samples']
    matches = []
    for r in range(len(samples)):
        hist = cap['history_oldest_first'][:]
        msg = []
        for y in samples[r:] + samples[:r]:
            val = y - bias - sum((co[i] * hist[-i] for i in range(1, k)))
            if not 32 <= val <= 126:
                break
            msg.append(val)
            hist.append(val)
        if len(msg) == len(samples) and zlib.crc32(bytes(msg)) & 4294967295 == cap['message_crc32']:
            matches.append(bytes(msg).decode())
    assert len(matches) == 1
    return matches[0] + '|' + ','.join(map(str, co + [bias]))


@handler('Single-Pass Itinerary')
def itinerary(files):
    """
    Use subset dynamic programming keyed by (visited mask, last node). A transition is allowed
    only when its edge exists and all predecessors of the next node have been visited. Reserve
    the final node for the last step. Keep the minimum (cost, numeric path tuple) for each state
    to implement the global tie-break correctly.
    """
    from functools import lru_cache
    d = only_json(files)
    cost = d['costs']
    n = len(cost)
    pre = [0] * n
    full = (1 << n) - 1
    for a, b in d['precedence']:
        pre[b] |= 1 << a

    @lru_cache(None)
    def dp(mask, last):
        if mask == full:
            return (0, ()) if last == n - 1 else (10 ** 12, ())
        best = (10 ** 12, ())
        for j in range(1, n):
            if mask >> j & 1 or pre[j] & mask != pre[j] or cost[last][j] is None:
                continue
            if j == n - 1 and mask | 1 << j != full:
                continue
            v, path = dp(mask | 1 << j, j)
            best = min(best, (cost[last][j] + v, (j,) + path))
        return best
    v, p = dp(1, 0)
    assert v < 10 ** 12
    return str(v) + '|' + ','.join(map(str, (0,) + p))


@handler('Projective Alphabet')
def projective_alphabet(files):
    """
    Fit an invertible fractional-linear map over F257 from candidate calibration triples,
    handling the special infinity value separately. Count exact agreements across all probes and
    accept the model with the specified nine false entries. Invert the target map, reconstruct
    the ASCII message, and check the supplied digest.
    """
    d = only_json(files)
    p = d['p']
    probes = d['probes']
    found = None
    finite = [(x, y) for x, y in probes if x < p and y < p]
    for group in itertools.combinations(finite, 3):
        try:
            a, b, c = solve_prime([[x, 1, -x * y] for x, y in group], [y for x, y in group], p)
        except AssertionError:
            continue
        if (a - b * c) % p == 0:
            continue

        def apply(x):
            num = (a * x + b) % p
            den = (c * x + 1) % p
            return p if den == 0 else num * pow(den, -1, p) % p
        if sum((apply(x) != y for x, y in probes)) == 9:
            found = (a, b, c)
            break
    assert found
    vals = [-pow(c, -1, p) % p if y == p else (b - y) * pow((c * y - a) % p, -1, p) % p for y in d['target']]
    ans = bytes(vals).decode()
    assert hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256']
    return ans


@handler('State Echo')
def state_echo(files):
    """
    Use trusted first emissions to establish every state's four-input output signature. Vote
    across repeated second emissions to identify transition destinations despite corrupted
    observations. Validate the inferred complete Mealy table, then invert the target output
    stream one state at a time. Check its final state and CRC, and hash the table using the
    exact newline-separated serialization without a final newline.
    """
    d = json.loads(files['compound-traces.json'])
    cap = json.loads(files['recording.json'])
    states = d['states']
    alphabet = d['input_symbols']
    out = {}
    for tr in d['traces']:
        key = (tr['start'], tr['inputs'][0])
        value = tr['outputs'][0]
        assert key not in out or out[key] == value
        out[key] = value
    assert len(out) == len(states) * len(alphabet)
    nxt = {}
    for s in states:
        for a in alphabet:
            probes = [(tr['inputs'][1], tr['outputs'][1]) for tr in d['traces'] if tr['start'] == s and tr['inputs'][0] == a]
            scores = sorted(((sum((out[t, b] == v for b, v in probes)), t) for t in states))
            assert scores[-1][0] > scores[-2][0]
            nxt[s, a] = scores[-1][1]
    for tr in d['traces']:
        s = tr['start']
        for i, (ch, value) in enumerate(zip(tr['inputs'], tr['outputs'])):
            if i != 1:
                assert out[s, ch] == value
            s = nxt[s, ch]
        assert s == tr['end']
    s = cap['initial']
    msg = ''
    for v in cap['encoded']:
        cs = [c for c in alphabet if out[s, c] == v]
        assert len(cs) == 1
        c = cs[0]
        msg += c
        s = nxt[s, c]
    assert s == cap['terminal'] and zlib.crc32(msg.encode()) & 4294967295 == cap['crc32']
    serial = '\n'.join((f'{s},{c},{out[s, c]},{nxt[s, c]}' for s in sorted(states) for c in alphabet))
    return msg + '|' + hashlib.sha256(serial.encode()).hexdigest()


@handler('Anonymous Landmarks')
def anonymous_landmarks(files):
    """
    Enumerate signed coordinate permutations and allowed uniform scales. For each orientation
    and scale, vote on translations formed by pairing base landmarks with anonymous detections.
    Count exact transformed matches, retain the uniquely supported model, and output its
    matching base labels sorted as required.
    """
    d = only_json(files)
    base = d['base']
    plate = set(map(tuple, d['plate']))
    matches = []
    for swap in range(2):
        for sx, sy in itertools.product((-1, 1), repeat=2):
            for scale in range(2, 6):
                transformed = [(label, scale * sx * (y if swap else x), scale * sy * (x if swap else y)) for label, x, y in base]
                counts = collections.Counter(((px - x, py - y) for label, x, y in transformed for px, py in plate))
                for (tx, ty), count in counts.items():
                    if count == 22:
                        ids = sorted((label for label, x, y in transformed if (x + tx, y + ty) in plate))
                        ans = ','.join(ids)
                        if hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256']:
                            matches.append(ans)
    assert len(set(matches)) == 1
    return matches[0]


@handler('Triangular Function')
def triangular_function(files):
    """
    For each output bit, solve its algebraic normal form over GF2 using a constant, lower input
    bits and lower-bit quadratic products as features. Verify the required single quadratic
    interaction. Invert the target from low bits to high bits because each equation depends only
    on already recovered input bits and its own bit. Pack the recovered 24-bit values little-
    endian and check the payload hash.
    """
    d = only_json(files)
    models = []
    for i in range(d['width']):
        pairs = list(itertools.combinations(range(i), 2))
        width = 1 + i + len(pairs)

        def feats(x):
            v = 1 | (x & (1 << i) - 1) << 1
            for j, (a, b) in enumerate(pairs):
                v |= (x >> a & x >> b & 1) << 1 + i + j
            return v
        mask = solve_binary([feats(x) for x, y in d['probes']], [(x ^ y) >> i & 1 for x, y in d['probes']], width)
        assert (mask >> 1 + i).bit_count() == int(i >= 2)
        models.append((mask, pairs))
    out = bytearray()
    for y in d['target']:
        x = 0
        for i, (mask, pairs) in enumerate(models):
            v = 1 | x << 1
            for j, (a, b) in enumerate(pairs):
                v |= (x >> a & x >> b & 1) << 1 + i + j
            bit = y >> i & 1 ^ (v & mask).bit_count() & 1
            x |= bit << i
        out.extend(x.to_bytes(3, 'little'))
    ans = out.rstrip(b'\x00').decode()
    assert hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256']
    return ans


@handler('Reservoir Relay')
def reservoir(files):
    """
    Build the directed capacitated network with the prescribed source/sink demand and edge
    costs. Solve the exact minimum-cost flow using network simplex. Recheck conservation,
    capacity bounds and total cost, then serialize only positive edge flows in the required
    order.
    """
    import networkx as nx
    d = only_json(files)
    n = d['nodes']
    amount = next((v for k, v in d.items() if k not in ['nodes', 'edges']))
    G = nx.DiGraph()
    for i in range(n):
        G.add_node(i, demand=-amount if i == 0 else amount if i == n - 1 else 0)
    for name, a, b, cap, cost in d['edges']:
        assert not G.has_edge(a, b)
        G.add_edge(a, b, capacity=cap, weight=cost)
    total, flow = nx.network_simplex(G)
    return str(total) + '|' + ','.join((f'{name}:{flow[a][b]}' for name, a, b, cap, cost in sorted(d['edges']) if flow[a][b]))


@handler('Trajectory Forge')
def trajectory_forge(files):
    """
    Use the anchored initial position and candidate detections at selected times to solve
    bounded integer velocity and acceleration parameters. Generate the complete quadratic
    trajectory and identify its matching detection in every frame. Require all recorded frame
    conditions, then output the coefficients and selected detection IDs.
    """
    d = only_json(files)
    frames = sorted(d['frames'], key=lambda f: f['tick'])
    anchor = d['anchored_position']
    sets = [set(map(tuple, f['points'])) for f in frames]
    t1, t2 = (frames[1]['tick'], frames[2]['tick'])
    u1, u2 = (t1 * (t1 - 1) // 2, t2 * (t2 - 1) // 2)
    det = t1 * u2 - t2 * u1
    matches = []
    for p1, p2 in itertools.product(sets[1], sets[2]):
        pars = []
        for axis in range(2):
            d1, d2 = (p1[axis] - anchor[axis], p2[axis] - anchor[axis])
            vn = d1 * u2 - d2 * u1
            an = t1 * d2 - t2 * d1
            if vn % det or an % det:
                break
            v, a = (vn // det, an // det)
            if not d['velocity_bounds'][0] <= v <= d['velocity_bounds'][1] or not d['acceleration_bounds'][0] <= a <= d['acceleration_bounds'][1]:
                break
            pars.append((v, a))
        if len(pars) != 2:
            continue
        coords = [tuple((anchor[j] + pars[j][0] * f['tick'] + pars[j][1] * f['tick'] * (f['tick'] - 1) // 2 for j in range(2))) for f in frames]
        if all((p in points for p, points in zip(coords, sets))):
            matches.append((pars, coords))
    assert len(matches) == 1
    pars, coords = matches[0]
    vals = list(anchor) + [pars[0][0], pars[1][0], pars[0][1], pars[1][1]]
    return ','.join(map(str, vals)) + '|' + ';'.join((','.join(map(str, p)) for p in coords))


@handler('Column Cipher')
def column_cipher(files):
    """
    Infer which plaintext positions can correspond to each ciphertext column while maintaining a
    consistent, injective global substitution. Solve the resulting position permutation and
    alphabet bijection together, invert all target blocks, truncate to the explicit payload
    length, and require its SHA-256. Do not retain padding merely because a block is complete.
    """
    d = only_json(files)
    width = 7
    blocks = []
    for plain, ct in d['probes']:
        assert len(plain) == len(ct) and len(plain) % width == 0
        blocks.extend(((plain[i:i + width], ct[i:i + width]) for i in range(0, len(plain), width)))
    perm = []
    sub = {}
    for j in range(width):
        options = []
        for k in range(width):
            pairs = {(x[k], y[j]) for x, y in blocks}
            mp = dict(pairs)
            if len(mp) == len(pairs) and len(set(mp.values())) == len(mp):
                options.append((k, mp))
        assert len(options) == 1
        k, mp = options[0]
        perm.append(k)
        for x, y in mp.items():
            assert x not in sub or sub[x] == y
            sub[x] = y
    assert sorted(perm) == list(range(width))
    inv = {y: x for x, y in sub.items()}
    out = ''
    for i in range(0, len(d['target']), width):
        p = [''] * width
        for j, k in enumerate(perm):
            p[k] = inv[d['target'][i + j]]
        out += ''.join(p)
    ans = out[:d['length']]
    assert hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256']
    return ans


@handler('Anonymous Scans')
def anonymous_scans(files):
    """
    For each anonymous 3-D cloud, enumerate all 48 signed axis permutations and vote on
    translations from local/global point pairs. Verify exactly the required reference overlap,
    not just a high translation vote. Serialize each unique local-to-global transform as source
    axes, signs and translation, with scans sorted by ID.
    """
    d = only_json(files)
    glob = set(map(tuple, d['global']))
    answers = []
    for scan in sorted(d['scans'], key=lambda s: s['id']):
        matches = []
        for perm in itertools.permutations(range(3)):
            for signs in itertools.product((-1, 1), repeat=3):
                rotated = [tuple((signs[j] * p[perm[j]] for j in range(3))) for p in scan['points']]
                counts = collections.Counter((tuple((g[j] - p[j] for j in range(3))) for g in glob for p in rotated))
                for trans, count in counts.items():
                    if count == 21:
                        assert sum((tuple((p[j] + trans[j] for j in range(3))) in glob for p in rotated)) == 21
                        matches.append(perm + signs + trans)
        assert len(matches) == 1
        answers.append(scan['id'] + ':' + ','.join(map(str, matches[0])))
    return ';'.join(answers)


@handler('Interaction Ghost')
def interaction_ghost(files):
    """
    For each possible feature pair, fit the affine model augmented by that quadratic
    interaction. Use seeded sample-and-consensus trials, round only to candidate bounded integer
    coefficients, then count exact full-data agreements. Accept the prescribed corruption count
    and serialize the model and all inconsistent observation IDs.
    """
    import numpy as np, random
    d = only_json(files)
    rows = d['rows']
    n = d['features']
    pairs = list(itertools.combinations(range(n), 2))
    rng = random.Random(0)
    mats = {p: np.array([[1] + r['features'] + [r['features'][p[0]] * r['features'][p[1]]] for r in rows], dtype=float) for p in pairs}
    y = np.array([r['output'] for r in rows], dtype=float)
    for _ in range(10000):
        ix = rng.sample(range(len(rows)), n + 2)
        for pair, A in mats.items():
            try:
                raw = np.linalg.solve(A[ix], y[ix])
            except np.linalg.LinAlgError:
                continue
            v = np.rint(raw).astype(int)
            if np.max(np.abs(raw - v)) > 1e-05 or not v[-1] or max(abs(v)) > d['bound']:
                continue
            bad = np.flatnonzero(A @ v != y)
            if len(bad) == d['corrupt_rows']:
                return ','.join(map(str, pair)) + '|' + ','.join(map(str, v)) + '|' + ','.join(sorted((rows[int(i)]['id'] for i in bad)))
    raise ValueError('No model found')


@handler('Projection Calc')
def projection_calc(files):
    """
    Solve the bounded integer-grid recovery through a linear-programming relaxation minimizing
    absolute projection residuals while enforcing the trusted row and column totals. Round the
    candidate to the allowed cell values, then verify all exact totals and the prescribed number
    of bad projections. The rounded fit is not accepted without these discrete checks.
    """
    import numpy as np
    from scipy.optimize import linprog
    d = only_json(files)
    w = d['width']
    h = d['height']
    n = w * h
    measurements = d['measurements']
    m = len(measurements)
    A = []
    b = []
    for r, total in enumerate(d['row_totals']):
        A.append([int(i // w == r) for i in range(n)] + [0] * (2 * m))
        b.append(total)
    for c, total in enumerate(d['column_totals']):
        A.append([int(i % w == c) for i in range(n)] + [0] * (2 * m))
        b.append(total)
    for k, rec in enumerate(measurements):
        row = rec['mask'] + [0] * (2 * m)
        row[n + k] = 1
        row[n + m + k] = -1
        A.append(row)
        b.append(rec['reading'])
    result = linprog([0] * n + [1] * (2 * m), A_eq=np.array(A), b_eq=np.array(b), bounds=[(0, d['max_cell'])] * n + [(0, None)] * (2 * m), method='highs')
    assert result.success
    vals = np.rint(result.x[:n]).astype(int).tolist()
    assert all((sum(vals[r * w:(r + 1) * w]) == v for r, v in enumerate(d['row_totals'])))
    assert all((sum(vals[c::w]) == v for c, v in enumerate(d['column_totals'])))
    bad = sorted((rec['id'] for rec in measurements if sum((a * b for a, b in zip(rec['mask'], vals))) != rec['reading']))
    assert len(bad) == 7
    return ''.join(map(str, vals)) + '|' + ','.join(bad)


@handler('Ivory Mosaic: Missing Runs')
def ivory_mosaic(files):
    """
    Enumerate positive completions of the erased run lengths consistent with each line's filled-
    cell total, then enumerate all legal line bitmasks. Propagate forced cells between row and
    column domains and apply quadrant/diagonal count bounds. Branch on the smallest unresolved
    domain and search for a second solution; require exactly one board. Serialize all 576 cells
    row-major.
    """
    d = only_json(files)
    n = d['size']
    full = (1 << n) - 1

    def choices(clue):
        runs = clue['runs']
        missing = [i for i, x in enumerate(runs) if x is None]
        remaining = clue['total'] - sum((x or 0 for x in runs))
        lengthsets = []

        def assign(k, remain, ls):
            if k == len(missing):
                if remain == 0:
                    lengthsets.append(ls)
                return
            for v in range(1, remain - (len(missing) - k - 1) + 1):
                nl = ls[:]
                nl[missing[k]] = v
                assign(k + 1, remain - v, nl)
        assign(0, remaining, runs[:])
        res = []
        for ls in lengthsets:
            suffix = [sum(ls[i:]) + len(ls) - 1 - i for i in range(len(ls))]

            def place(i, start, mask):
                if i == len(ls):
                    res.append(mask)
                    return
                for pos in range(start, n - suffix[i] + 1):
                    place(i + 1, pos + ls[i] + 1, mask | (1 << ls[i]) - 1 << pos)
            place(0, 0, 0)
        return res
    rows = [choices(c) for c in d['rows']]
    cols = [choices(c) for c in d['columns']]
    print('NONOGRAM domain sizes', [len(x) for x in rows], [len(x) for x in cols], flush=True)
    groups = []
    half = n // 2
    qvals = d.get('quadrants', d.get('quadrant_counts'))
    dvals = d.get('diagonals', d.get('diagonal_counts'))
    assert qvals is not None and dvals is not None
    for q, target in enumerate(qvals):
        groups.append(([(r, c) for r in range(n) for c in range(n) if r // half * 2 + c // half == q], target))
    groups.append(([(i, i) for i in range(n)], dvals[0]))
    groups.append(([(i, n - 1 - i) for i in range(n)], dvals[1]))

    def summaries(domains):
        vals = []
        for options in domains:
            if not options:
                return None
            lo = full
            hi = 0
            for v in options:
                lo &= v
                hi |= v
            vals.append((lo, hi))
        return vals
    solutions = []
    nodes = 0

    def dfs(rr, cc):
        nonlocal nodes
        nodes += 1
        while True:
            rs = summaries(rr)
            cs = summaries(cc)
            if rs is None or cs is None:
                return
            known1 = [lo for lo, hi in rs]
            known0 = [full ^ hi for lo, hi in rs]
            for c, (lo, hi) in enumerate(cs):
                for r in range(n):
                    if lo >> r & 1:
                        known1[r] |= 1 << c
                    if not hi >> r & 1:
                        known0[r] |= 1 << c
            if any((a & b for a, b in zip(known1, known0))):
                return
            for cells, total in groups:
                low = sum((bool(known1[r] >> c & 1) for r, c in cells))
                unknown = [(r, c) for r, c in cells if not (known1[r] | known0[r]) >> c & 1]
                if low > total or low + len(unknown) < total:
                    return
                if low == total:
                    for r, c in unknown:
                        known0[r] |= 1 << c
                elif low + len(unknown) == total:
                    for r, c in unknown:
                        known1[r] |= 1 << c
            nr = [[v for v in options if v & known1[r] == known1[r] and (not v & known0[r])] for r, options in enumerate(rr)]
            nc = []
            for c, options in enumerate(cc):
                one = sum(((known1[r] >> c & 1) << r for r in range(n)))
                zero = sum(((known0[r] >> c & 1) << r for r in range(n)))
                nc.append([v for v in options if v & one == one and (not v & zero)])
            if any((not x for x in nr + nc)):
                return
            stable = all((len(a) == len(b) for a, b in zip(rr + cc, nr + nc)))
            rr, cc = (nr, nc)
            if stable:
                break
        candidates = [(len(x), 0, i) for i, x in enumerate(rr) if len(x) > 1] + [(len(x), 1, i) for i, x in enumerate(cc) if len(x) > 1]
        if not candidates:
            sol = [x[0] for x in rr]
            solutions.append(sol)
            return
        _, axis, i = min(candidates)
        options = (rr if axis == 0 else cc)[i]
        for v in options:
            nr = rr[:]
            nc = cc[:]
            if axis == 0:
                nr[i] = [v]
            else:
                nc[i] = [v]
            dfs(nr, nc)
            if len(solutions) > 1:
                return
    dfs(rows, cols)
    print('NONOGRAM search nodes', nodes, 'solutions', len(solutions), flush=True)
    assert len(solutions) == 1
    return ''.join((str(row >> c & 1) for row in solutions[0] for c in range(n)))


@handler('Violet Transit: Curfew Network')
def violet_transit(files):
    """
    Search the timed, resource-constrained network with state tracking for checkpoints,
    previously used channel, all used colors, and the once-only voucher. Use optimistic
    remaining-cost bounds and safe Pareto dominance for arrival time and resources. Enforce
    permit and checkpoint restrictions before spending the voucher. Compare complete routes
    using the full stated cost, time and lexical tie-break.
    """
    import heapq
    from functools import lru_cache
    d = only_json(files)
    nodes = d['nodes']
    index = {x: i for i, x in enumerate(nodes)}
    n = len(nodes)
    cps = [index[x] for x in d['checkpoints']]
    edges = [[] for _ in nodes]
    for name, a, b, toll, dur, en, risk, color, period, phase, span in d['edges']:
        i, j = (index[a], index[b])
        assert i < j
        if any((i < cp < j for cp in cps)):
            continue
        edges[i].append((name, j, toll, dur, en, risk, color, period, phase, span))
    allcolors = sum((1 << c for c in {e[7] for e in d['edges']}))
    INF = 10 ** 12

    def choices(i, last, used, e):
        name, j, toll, dur, en, risk, color, period, phase, span = e
        fee = d['change_fee'] if last >= 0 and last != color else 0
        yield (used, toll + fee, '')
        if not used and i >= cps[0] and (color == d['permit_color']):
            yield (True, max(0, toll - d['permit_discount']) + fee, name)

    @lru_cache(None)
    def lower(i, last, mask, used):
        if i == n - 1:
            return 0 if used and mask == allcolors else INF
        best = INF
        for e in edges[i]:
            for nu, fee, vid in choices(i, last, used, e):
                best = min(best, fee + lower(e[1], e[6], mask | 1 << e[6], nu))
        return best
    fronts = collections.defaultdict(list)
    serial = itertools.count()
    heap = []
    start = (0, 0, 0, 0, (nodes[0],), '')
    key = (0, -1, 0, False)
    fronts[key].append(start)
    heapq.heappush(heap, (lower(*key), next(serial), key, start))
    best = (INF, INF, (), '')
    popped = 0

    def dominates(a, b):
        ca, ta, ea, ra, pa, va = a
        cb, tb, eb, rb, pb, vb = b
        return ca <= cb and ta <= tb and (ea <= eb) and (ra <= rb) and (ca < cb or (pa, va) <= (pb, vb))
    while heap:
        estimate, _, key, label = heapq.heappop(heap)
        if estimate > best[0]:
            break
        if label not in fronts[key]:
            continue
        popped += 1
        i, last, mask, used = key
        cost, t, en, risk, path, voucher = label
        if i == n - 1:
            if used and mask == allcolors:
                best = min(best, (cost, t, path, voucher))
            continue
        for e in edges[i]:
            name, j, toll, dur, ee, rr, color, period, phase, span = e
            ne = en + ee
            nr = risk + rr
            if ne > d['energy'] or nr > d['risk']:
                continue
            rem = (t - phase) % period
            depart = t if rem < span else t + period - rem
            nt = depart + dur
            if nt > d['deadline']:
                continue
            for nu, fee, vid in choices(i, last, used, e):
                nk = (j, color, mask | 1 << color, nu)
                nc = cost + fee
                estimate = nc + lower(*nk)
                if estimate > best[0]:
                    continue
                nl = (nc, nt, ne, nr, path + (nodes[j],), vid or voucher)
                front = fronts[nk]
                if any((dominates(old, nl) for old in front)):
                    continue
                fronts[nk] = [old for old in front if not dominates(nl, old)] + [nl]
                heapq.heappush(heap, (estimate, next(serial), nk, nl))
    assert best[0] < INF
    print('TRANSIT labels expanded', popped, 'lower states', lower.cache_info(), flush=True)
    cost, t, path, voucher = best
    return '>'.join(path) + '|' + voucher + '|' + str(cost) + '|' + str(t)


@handler('Fracture Plane')
def fracture_plane(files):
    """
    Use interval dynamic programming for polygon triangulation. Split each interval at a
    candidate third vertex and add each internal diagonal exactly once, excluding polygon
    boundary edges. Minimize total weight, then compare sorted diagonal lists to implement the
    lexical tie-break.
    """
    from functools import lru_cache
    d = only_json(files)
    n = d['vertices']
    cost = d['diagonal_cost']

    @lru_cache(None)
    def dp(i, j):
        if j <= i + 1:
            return (0, ())
        edge = () if i == 0 and j == n - 1 else ((i, j),)
        fee = 0 if not edge else cost[i][j]
        options = []
        for k in range(i + 1, j):
            ca, ea = dp(i, k)
            cb, eb = dp(k, j)
            options.append((ca + cb + fee, tuple(sorted(ea + eb + edge))))
        return min(options)
    val, edges = dp(0, n - 1)
    assert len(edges) == n - 3
    return str(val) + '|' + ','.join((f'{a}-{b}' for a, b in edges))


@handler('Anisotropic Survey')
def anisotropic_survey(files):
    """
    Enumerate the allowed axis exchange and independent positive axis scales. Vote on
    translations and validate the resulting exact overlaps against the complete anonymous point
    set. Return the matching base labels in canonical sorted order, with the supplied hash
    serving as a final check.
    """
    d = only_json(files)
    plate = set(map(tuple, d['unlabelled']))
    matches = []
    for swap in range(2):
        for sx, sy in itertools.product(range(2, 7), repeat=2):
            trans = [(name, sx * (y if swap else x), sy * (x if swap else y)) for name, x, y in d['base']]
            counts = collections.Counter(((px - x, py - y) for name, x, y in trans for px, py in plate))
            for (tx, ty), count in counts.items():
                if count == 23:
                    ans = ','.join(sorted((name for name, x, y in trans if (x + tx, y + ty) in plate)))
                    if hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256']:
                        matches.append(ans)
    assert len(set(matches)) == 1
    return matches[0]


def robust_l1(A, y, bounds):
    import numpy as np
    from scipy.optimize import linprog
    A = np.array(A, dtype=float)
    y = np.array(y, dtype=float)
    m, n = A.shape
    result = linprog(np.r_[np.zeros(n), np.ones(2 * m)], A_eq=np.c_[A, np.eye(m), -np.eye(m)], b_eq=y, bounds=bounds + [(0, None)] * (2 * m), method='highs')
    assert result.success
    return np.rint(result.x[:n]).astype(int).tolist()


@handler('Road Time Audit')
def road_time_audit(files):
    """
    Build an itinerary-by-edge incidence matrix, counting an edge every time it is traversed,
    including revisits. Fit bounded edge times with an L1 residual linear program, round to
    candidate integers in [2,41], and verify exactly 22 inconsistent itinerary totals. Emit
    times in the original printed edge order.
    """
    d = only_json(files)
    n = len(d['edges'])
    edges = {tuple(sorted(e)): i for i, e in enumerate(d['edges'])}
    A = []
    y = []
    for path, t in d['itineraries']:
        row = [0] * n
        for a, b in zip(path, path[1:]):
            row[edges[tuple(sorted((a, b)))]] += 1
        A.append(row)
        y.append(t)
    v = robust_l1(A, y, [(2, 41)] * n)
    assert sum((sum((a * b for a, b in zip(row, v))) != t for row, t in zip(A, y))) == 22
    ans = ','.join(map(str, v))
    assert hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256']
    return ans


@handler('Serial Operators')
def serial_operators(files):
    """
    Recover each operator's affine coefficients modulo 65537 from calibration probes and verify
    all remaining probes. Traverse the operation sequence in reverse, applying the modular
    inverse affine map at each step. Check the recovered initial cell against the supplied
    answer hash.
    """
    d = only_json(files)
    p = d['p']
    models = {}
    for ch in sorted(set((x[0] for x in d['probes']))):
        probes = [(x, y) for c, x, y in d['probes'] if c == ch]
        x1, y1 = probes[0]
        x2, y2 = probes[1]
        a = (y2 - y1) * pow((x2 - x1) % p, -1, p) % p
        b = (y1 - a * x1) % p
        assert a and all(((a * x + b) % p == y for x, y in probes))
        models[ch] = (a, b)
    v = d['terminal']
    for ch in reversed(d['program']):
        a, b = models[ch]
        v = (v - b) * pow(a, -1, p) % p
    ans = str(v)
    assert hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256']
    return ans


@handler('Oblique Datum')
def oblique_datum(files):
    """
    Recover each local-to-global affine frame from exact consensus among control ties, rather
    than trusting all controls. Transform station coordinates, derive candidate integer beacon
    positions by subtracting circle equations, and count exact range support. Reject the
    coherent false beacon because its support differs from the stipulated genuine count. List
    every inconsistent tie and range.
    """
    import numpy as np
    d = only_json(files)
    models = {}
    badcal = []
    for frame in sorted({r[1] for r in d['calibration']}):
        rows = [r for r in d['calibration'] if r[1] == frame]
        A = np.array([[r[2], r[3], 1] for r in rows], dtype=float)
        Y = np.array([[r[4], r[5]] for r in rows], dtype=float)
        model = None
        for ix in itertools.combinations(range(len(rows)), 3):
            try:
                raw = np.linalg.solve(A[list(ix)], Y[list(ix)])
            except np.linalg.LinAlgError:
                continue
            mat = np.rint(raw).astype(int)
            if np.max(abs(raw - mat)) > 1e-05 or round(np.linalg.det(mat[:2])) == 0:
                continue
            good = np.all(A @ mat == Y, axis=1)
            if int(good.sum()) == 13:
                model = mat
                badcal.extend((rows[i][0] for i in range(len(rows)) if not good[i]))
                break
        assert model is not None
        models[frame] = model
    points = []
    for name, frame, x, y, dist in d['ranges']:
        mat = models[frame]
        gx, gy = [int(v) for v in np.array([x, y, 1]) @ mat]
        points.append((name, gx, gy, dist))
    seen = set()
    found = None
    for r1, r2, r3 in itertools.combinations(points, 3):
        _, x1, y1, z1 = r1
        _, x2, y2, z2 = r2
        _, x3, y3, z3 = r3
        a, b = (2 * (x2 - x1), 2 * (y2 - y1))
        c, e = (2 * (x3 - x1), 2 * (y3 - y1))
        u = x2 * x2 + y2 * y2 - z2 - (x1 * x1 + y1 * y1 - z1)
        v = x3 * x3 + y3 * y3 - z3 - (x1 * x1 + y1 * y1 - z1)
        det = a * e - b * c
        if not det:
            continue
        xn, yn = (u * e - b * v, a * v - u * c)
        if xn % det or yn % det:
            continue
        x, y = (xn // det, yn // det)
        if (x, y) in seen:
            continue
        seen.add((x, y))
        bad = [name for name, gx, gy, dist in points if (x - gx) ** 2 + (y - gy) ** 2 != dist]
        if len(points) - len(bad) == 24:
            found = (x, y, bad)
            break
    assert found
    x, y, bad = found
    ans = f'{x},{y}|' + ','.join(sorted(badcal)) + '|' + ','.join(sorted(bad))
    assert hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256']
    return ans


@handler('Copper Ledger: Split Settlement')
def copper_ledger(files):
    """
    Deduplicate transaction IDs, infer each terminal's majority-supported clock offset, and
    match payment/credit records using their attributes and corrected chronological windows.
    Convert amounts with the specified integer half-up rounding. Apply refunds individually with
    their own required rounding, not by rounding an aggregated total. Compute and serialize each
    requested settlement difference.
    """
    bal = json.loads(files['balances.json'])
    clear = json.loads(files['clearing.json'])
    merchant = json.loads(files['merchant.json'])

    def dedup(records):
        out = {}
        for r in records:
            assert r['id'] not in out or out[r['id']] == r
            out[r['id']] = r
        return out
    credits = dedup(clear['credits'])
    events = dedup(merchant['events'])
    refunds = dedup(merchant['refunds'])
    offsets = {}
    byterm = collections.defaultdict(list)
    for rec in clear['clock_calibration']:
        byterm[rec['terminal']].append(rec['raw'] - rec['trusted'])
    for t, vals in byterm.items():
        most = collections.Counter(vals).most_common()
        assert most[0][1] == 5
        offsets[t] = most[0][0]

    def convert(amount, rate):
        n, d = clear['rates'][rate]
        return (2 * n * amount + d) // (2 * d)
    pg = collections.defaultdict(list)
    cg = collections.defaultdict(list)
    for r in events.values():
        pg[r['terminal'], r['auth'], r['rate'], convert(r['minor'], r['rate'])].append(r)
    for r in credits.values():
        cg[r['terminal'], r['auth'], r['rate'], r['settled_minor']].append(r)
    assert pg.keys() == cg.keys()
    matched = {}
    computed = bal['opening'].copy()
    for key, payments in pg.items():
        pc = sorted(payments, key=lambda x: (x['time'], x['id']))
        cc = sorted(cg[key], key=lambda x: (x['raw_time'] - offsets[x['terminal']], x['id']))
        assert len(pc) == len(cc)
        for p, c in zip(pc, cc):
            assert c['raw_time'] - offsets[c['terminal']] - p['time'] in (0, 1)
            matched[p['id']] = c
            computed[p['source']] -= p['minor']
            computed[c['destination']] += c['settled_minor']
    for r in refunds.values():
        p = events[r['payment']]
        c = matched[p['id']]
        computed[p['source']] += r['minor']
        computed[c['destination']] -= convert(r['minor'], p['rate'])
    diffs = [(a, bal['reported_close'][a] - v) for a, v in sorted(computed.items()) if bal['reported_close'][a] != v]
    assert len(diffs) == 11
    return ','.join((f'{a}:{v}' for a, v in diffs))


@handler('Erased Stripes')
def erased_stripes(files):
    """
    Validate the CRC-framed data/parity blocks and recover a missing block by XORing the parity
    with the surviving data blocks. Reassemble blocks in logical order, truncate to the recorded
    length rather than stripping arbitrary bytes, and verify the complete stream SHA-256.
    Extract the requested 48-byte ASCII slice.
    """
    d = json.loads(files['card.json'])
    groups = collections.defaultdict(dict)
    for name, b in files.items():
        if name == 'card.json':
            continue
        assert len(b) == 3 + d['block_bytes'] + 4 and zlib.crc32(b[:-4]) & 4294967295 == int.from_bytes(b[-4:], 'big')
        stripe = int.from_bytes(b[:2], 'big')
        lane = b[2]
        assert lane not in groups[stripe]
        groups[stripe][lane] = b[3:-4]
    out = b''
    for stripe in range(d['stripes']):
        lanes = groups[stripe]
        missing = set(range(d['data_lanes'] + 1)) - lanes.keys()
        assert len(missing) == 1
        lane = missing.pop()
        value = bytearray(d['block_bytes'])
        for block in lanes.values():
            for i, v in enumerate(block):
                value[i] ^= v
        lanes[lane] = bytes(value)
        out += b''.join((lanes[i] for i in range(d['data_lanes'])))
    assert not any(out[d['size']:])
    out = out[:d['size']]
    assert hashlib.sha256(out).hexdigest() == d['archive_sha256']
    return out[256:304].decode()


@handler('Cold Constellation: Twin Plates')
def cold_constellation(files):
    """
    Enumerate candidate fiducial correspondences and similarity/reflection transforms. Use the
    farthest fiducial pair to constrain hypotheses, refine with all trusted fiducials, then use
    nearest-neighbor searches to validate the required catalog/detection match count within
    tolerance. Require unique catalog matches and serialize the requested star IDs.
    """
    import numpy as np
    from scipy.spatial import cKDTree
    cat = json.loads(files['catalog.json'])['stars']
    d = json.loads(files['plate.json'])
    ids = [p[0] for p in cat]
    z = np.array([complex(x, y) for name, x, y in cat])
    lookup = {name: i for i, name in enumerate(ids)}
    cand = np.array([lookup[name] for name in d['possible_fiducial_ids']])
    f = np.array([complex(x, y) for x, y in d['fiducials']])
    obs = np.array([complex(x, y) for x, y in d['detected_stars']])
    tol = d['matching_tolerance']
    lo, hi = d['scale_bounds']
    matches = set()
    tried = set()
    fi, fj = max(itertools.combinations(range(len(f)), 2), key=lambda ij: abs(f[ij[0]] - f[ij[1]]))
    for reflect in [False, True]:
        zz = np.conj(z) if reflect else z
        cz = zz[cand]
        for i, j in itertools.permutations(range(len(cand)), 2):
            if cz[i] == cz[j]:
                continue
            a = (f[fj] - f[fi]) / (cz[j] - cz[i])
            b = f[fi] - a * cz[i]
            if not lo <= abs(a) <= hi:
                continue
            dist = np.abs(f[:, None] - (a * cz[None, :] + b))
            ix = np.argmin(dist, axis=1)
            if len(set(ix)) != len(f) or np.max(dist[np.arange(len(f)), ix]) > tol * 2:
                continue
            correspondence = tuple(map(int, cand[ix]))
            key = (reflect, correspondence)
            if key in tried:
                continue
            tried.add(key)
            src = zz[list(correspondence)]
            a, b = np.linalg.lstsq(np.c_[src, np.ones(len(src))], f, rcond=None)[0]
            if not lo <= abs(a) <= hi or np.max(abs(a * src + b - f)) > tol:
                continue
            for _ in range(3):
                predicted = a * zz + b
                tree = cKDTree(np.c_[predicted.real, predicted.imag])
                dist, near = tree.query(np.c_[obs.real, obs.imag])
                good = dist <= tol
                if good.sum() < d['genuine_stars'] - 3:
                    break
                fitx = np.r_[src, zz[near[good]]]
                fity = np.r_[f, obs[good]]
                a, b = np.linalg.lstsq(np.c_[fitx, np.ones(len(fitx))], fity, rcond=None)[0]
            else:
                predicted = a * zz + b
                tree = cKDTree(np.c_[predicted.real, predicted.imag])
                dist, near = tree.query(np.c_[obs.real, obs.imag])
                good = dist <= tol
                if good.sum() == d['genuine_stars'] and len(set(near[good])) == d['genuine_stars'] and (np.max(abs(a * src + b - f)) <= tol):
                    answer = ','.join(sorted((ids[int(i)] for i in near[good]))) + '|' + ','.join(sorted((ids[i] for i in correspondence)))
                    matches.add(answer)
    assert len(matches) == 1
    return matches.pop()


@handler('Feedback Alphabet')
def feedback_alphabet(files):
    """
    Enumerate the allowed key period and feedback coefficient modulo 251. Use modal key residues
    across training probes to tolerate the damaged ciphertext samples, infer the shared initial
    feedback value, and re-encode every probe to verify the actual corruption count. Invert the
    target recurrence and retain the payload passing its hash.
    """
    d = only_json(files)
    matches = set()
    p = 251
    for period in range(5, 11):
        for a in range(p):
            buckets = [[] for _ in range(period)]
            for m, c in d['probes']:
                for i in range(1, len(c)):
                    buckets[i % period].append((c[i] - m[i] - a * c[i - 1]) % p)
            modes = [collections.Counter(b).most_common(1)[0] for b in buckets]
            if sum((len(b) - v[1] for b, v in zip(buckets, modes))) > 2:
                continue
            key = [v[0] for v in modes]
            initial = collections.Counter(((c[0] - m[0] - key[0]) % p for m, c in d['probes'])).most_common(1)[0][0]
            if a == 0:
                if initial:
                    continue
                iv = 0
            else:
                iv = initial * pow(a, -1, p) % p
            wrong = 0
            for m, c in d['probes']:
                prev = iv
                for i, x in enumerate(m):
                    cur = (x + key[i % period] + a * prev) % p
                    wrong += cur != c[i]
                    prev = cur
            if wrong != 1:
                continue
            c = d['target']
            raw = bytes(((v - key[i % period] - a * (iv if i == 0 else c[i - 1])) % p for i, v in enumerate(c)))
            if hashlib.sha256(raw).hexdigest() == d['answer_sha256']:
                matches.add(raw.decode('ascii'))
    assert len(matches) == 1
    return matches.pop()


@handler('Glass Orchard: False Plates')
def glass_orchard(files):
    """
    Locate the colored fiducials in each exposed/reference BMP pair and enumerate geometrically
    valid grid bases. At each grid center, take the least significant bit of the XOR of the
    selected color channel, with the channel cycling by grid coordinates. Parse the framed ASCII
    fragment and validate its CRC. A decoy fragment also has a valid local CRC, so choose
    ordered fragments using the combined-message CRC.
    """
    import numpy as np, io
    from PIL import Image
    d = json.loads(files['plate-card.json'])
    parts = collections.defaultdict(set)
    for plate in range(4):
        ref = np.array(Image.open(io.BytesIO(files[f'plate-{plate}-reference.bmp'])).convert('RGB'))[:, :, ::-1]
        exp = np.array(Image.open(io.BytesIO(files[f'plate-{plate}-exposed.bmp'])).convert('RGB'))[:, :, ::-1]
        positions = [[(int(x), int(y)) for y, x in np.argwhere(np.all(ref == col, axis=2))] for col in d['fiducial_bgr']]
        h, w = ref.shape[:2]
        for origin, px, py in itertools.product(*positions):
            vx = (px[0] - origin[0], px[1] - origin[1])
            vy = (py[0] - origin[0], py[1] - origin[1])
            if sum((v * v for v in vx)) == 0 or (vx[0] != 0 and vx[1] != 0) or (vy[0] != 0 and vy[1] != 0):
                continue
            if sum((a * b for a, b in zip(vx, vy))) != 0 or sum((v * v for v in vx)) != sum((v * v for v in vy)):
                continue
            coords = [(origin[0] + x * vx[0] + y * vy[0], origin[1] + x * vx[1] + y * vy[1]) for y in range(1, 16) for x in range(1, 16)]
            if any((not (0 <= x < w and 0 <= y < h) for x, y in coords)):
                continue
            for c in range(3):
                bits = [int((ref[py, px, (x + 2 * y + c) % 3] ^ exp[py, px, (x + 2 * y + c) % 3]) & 1) for (px, py), (y, x) in zip(coords, itertools.product(range(1, 16), repeat=2))]
                raw = bytes((sum((bits[8 * i + j] << 7 - j for j in range(8))) for i in range(d['frame_bytes'])))
                if raw[0] < 3 and raw[1] == 20 and (zlib.crc32(raw[:-4]) & 4294967295 == int.from_bytes(raw[-4:], 'big')):
                    parts[raw[0]].add(raw[2:22])
    answers = {b''.join(chunks).decode('ascii') for chunks in itertools.product(*(parts[i] for i in range(3))) if zlib.crc32(b''.join(chunks)) & 4294967295 == d['combined_crc32']}
    assert len(answers) == 1
    return answers.pop()


@handler('Coupled Placement')
def coupled_placement(files):
    """
    Search the constrained instrument-to-position assignment exactly. Add fixed costs and
    already determined pairwise interaction costs incrementally. Use a Hungarian assignment
    lower bound, augmented with safe remaining pair bounds, to prune branches. Enforce forbidden
    placements and compare complete assignments by optimum cost and canonical assignment vector.
    """
    import numpy as np
    from scipy.optimize import linear_sum_assignment
    d = only_json(files)
    P = d['placement']
    D = d['distance']
    C = d['interaction']
    n = len(P)
    assign = [-1] * n
    best = 10 ** 18
    bestassign = None
    count = 0
    allowed = [{s for s, v in enumerate(row) if v is not None} for row in P]

    def dfs(todo, sites, cost):
        nonlocal best, bestassign, count
        if not todo:
            if cost < best:
                best = cost
                bestassign = assign.copy()
                count = 1
            elif cost == best:
                count += 1
            return
        avail = {i: allowed[i] & sites for i in todo}
        if any((not v for v in avail.values())):
            return
        old = [j for j in range(n) if assign[j] >= 0]
        inc = {(i, s): P[i][s] + sum((C[i][j] * D[s][assign[j]] for j in old)) for i in todo for s in avail[i]}
        ss = sorted(sites)
        mat = np.full((len(todo), len(ss)), 1000000000000000.0)
        for ri, i in enumerate(todo):
            for cs, s in enumerate(ss):
                if s not in avail[i]:
                    continue
                extra = 0
                for j in todo:
                    if i == j or not C[i][j]:
                        continue
                    opts = avail[j] - {s}
                    if not opts:
                        extra = 10 ** 15
                        break
                    extra += C[i][j] * min((D[s][t] for t in opts))
                mat[ri, cs] = 2 * inc[i, s] + extra
        rr, cc = linear_sum_assignment(mat)
        if cost + mat[rr, cc].sum() / 2 > best:
            return
        i = min(todo, key=lambda i: (len(avail[i]), -sum((C[i][j] for j in todo))))
        remaining = [j for j in todo if j != i]
        for s in sorted(avail[i], key=lambda s: mat[todo.index(i), ss.index(s)]):
            if cost + inc[i, s] > best:
                continue
            assign[i] = s
            dfs(remaining, sites - {s}, cost + inc[i, s])
            assign[i] = -1
    dfs(list(range(n)), set(range(n)), 0)
    assert count == 1
    return ','.join(map(str, bestassign)) + '|' + str(best)


@handler('Latent Channel')
def latent_channel(files):
    """
    Use Viterbi-style dynamic programming over hidden states, accumulating both transition and
    emission costs. Enforce the required start and terminal states. Store (cost, complete state
    path) for each state so equal-cost paths obey the full lexical tie-break.
    """
    d = only_json(files)
    states = d['states']
    n = len(states)
    dp = {d['start']: (0, '')}
    for o in d['observations']:
        dp = {j: min(((cost + d['transition_cost'][i][j] + d['emission_cost'][j][o], path + states[j]) for i, (cost, path) in dp.items())) for j in range(n)}
    cost, path = dp[d['terminal']]
    return str(cost) + '|' + path


@handler('Black Pendulum: Phantom Clock')
def black_pendulum(files):
    """
    Enumerate allowed divisor and terminal velocity, reverse the exact floor-damped recurrence
    to recover the candidate position/velocity history, and test gain, bias and clock-shift
    hypotheses against the sensor observations. Check the stated mismatch count and parameter
    bounds. The recorded tick zero is after update zero; when history includes the initial
    state, read index tick+shift+1. This off-by-one changes the canonical answer and next-stage
    key.
    """
    import numpy as np
    d = only_json(files)
    imp = d['impulses']
    answers = []
    for div in range(d['divisors'][0], d['divisors'][1] + 1):
        vf = np.arange(d['final_velocity_bounds'][0], d['final_velocity_bounds'][1] + 1, dtype=np.int64)
        v = vf.copy()
        x = np.full(len(v), d['final_position'], dtype=np.int64)
        hist = [x.copy()]
        for u in reversed(imp):
            x = x - v
            v = v - u + x // div
            hist.append(x.copy())
        good = (x >= d['initial_x_bounds'][0]) & (x <= d['initial_x_bounds'][1]) & (v >= d['initial_v_bounds'][0]) & (v <= d['initial_v_bounds'][1])
        history = np.array(hist[::-1])
        for j in np.flatnonzero(good):
            for k in range(d['clock_shifts'][0], d['clock_shifts'][1] + 1):
                for gain in d['gain_options']:
                    diffs = [r['sensor'] - gain * int(history[r['tick'] + k + 1, j]) for r in d['readings']]
                    bias, cnt = collections.Counter(diffs).most_common(1)[0]
                    if cnt != len(diffs) - d['corrupt_count'] or not d['bias_bounds'][0] <= bias <= d['bias_bounds'][1]:
                        continue
                    bad = sorted((r['tick'] for r, b in zip(d['readings'], diffs) if b != bias))
                    answer = ','.join(map(str, [int(x[j]), int(v[j]), div, int(vf[j]), k, gain, bias])) + '|' + ','.join(map(str, bad))
                    answers.append(answer)
    assert len(answers) == 1, answers
    return answers[0]


@handler('Serpentine Film')
def serpentine_film(files):
    """
    Sort row records by y, recover each mask by XORing the stored mask value with 17, unmask the
    exported pixels, and reverse odd rows. Flatten the restored image in normal row order, map
    values through the provided alphabet, and verify the ASCII message hash.
    """
    d = only_json(files)
    pixels = []
    for y, row, mask in sorted(d['rows']):
        assert y == len(pixels) // d['width']
        decoded = [x ^ (mask ^ 17) for x in row]
        pixels += decoded[::-1] if y % 2 else decoded
    ans = ''.join((d['alphabet'][pixels[i]] for i in d['indices']))
    assert hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256']
    return ans


@handler('Line of Sight')
def line_of_sight(files):
    """
    Generate candidate 3-D intersections from ray pairs using exact rational arithmetic. Check
    all three coordinates and require nonnegative ray parameters. Count exact forward-ray
    support to separate the genuine intersection from the coherent decoy, require the prescribed
    integer solution, and identify every inconsistent ray.
    """
    from fractions import Fraction
    d = only_json(files)
    rays = d['rays']
    points = set()
    for (_, p, u), (_, q, v) in itertools.combinations(rays, 2):
        for i, j in itertools.combinations(range(3), 2):
            det = u[j] * v[i] - u[i] * v[j]
            if not det:
                continue
            t = Fraction(-(q[i] - p[i]) * v[j] + (q[j] - p[j]) * v[i], det)
            s = Fraction(u[i] * (q[j] - p[j]) - u[j] * (q[i] - p[i]), det)
            if t >= 0 and s >= 0 and all((p[k] + t * u[k] == q[k] + s * v[k] for k in range(3))):
                points.add(tuple((p[k] + t * u[k] for k in range(3))))
            break

    def contains(p, o, v):
        ts = {Fraction(p[i] - o[i], v[i]) for i in range(3) if v[i]}
        return len(ts) == 1 and next(iter(ts)) >= 0 and all((v[i] or p[i] == o[i] for i in range(3)))
    answers = []
    for p in points:
        bad = sorted((name for name, o, v in rays if not contains(p, o, v)))
        if len(rays) - len(bad) == 18:
            assert all((x.denominator == 1 for x in p))
            ans = ','.join((str(int(x)) for x in p)) + '|' + ','.join(bad)
            assert hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256']
            answers.append(ans)
    assert len(answers) == 1
    return answers[0]


@handler('Carry Cipher')
def carry_cipher(files):
    """
    Recover the affine parameters and initial carry state modulo 257 from the known probes,
    using the stated feedback update rather than treating bytes independently. Re-encode all
    training data to validate the model. For each target symbol, invert its affine equation
    using the current state, then update that state before processing the next symbol.
    """
    d = only_json(files)
    p = d['p']
    (x, y), (xx, yy) = d['probes'][:2]
    a = (y[0] - yy[0]) * pow((x[0] - xx[0]) % p, -1, p) % p
    B = (y[0] - a * x[0]) % p
    S = (y[1] - a * x[1] - B - 5 * x[0] - y[0]) * pow(2, -1, p) % p
    b = (B - S) % p
    assert a and b and S
    for x, y in d['probes']:
        s = S
        for u, v in zip(x, y):
            assert (a * u + b + s) % p == v
            s = (3 * s + 5 * u + v) % p
    s = S
    out = []
    for v in d['target']:
        u = (v - b - s) * pow(a, -1, p) % p
        out.append(u)
        s = (3 * s + 5 * u + v) % p
    raw = bytes(out)
    assert hashlib.sha256(raw).hexdigest() == d['answer_sha256']
    return raw.decode('ascii')


@handler('Signed Road Register')
def signed_road_register(files):
    """
    Represent every signed difference reading as a row of a graph-incidence matrix, fixing one
    station to zero to remove the global translation ambiguity. Recover a candidate with minimum
    L1 residual, verify the required exact bad-reading count, then sort stations by their
    recovered positions and check the canonical answer digest.
    """
    d = only_json(files)
    names = sorted({x for a, b, t in d['constraints'] for x in (a, b)})
    idx = {name: i for i, name in enumerate(names)}
    n = len(names)
    A = []
    y = []
    for a, b, t in d['constraints']:
        row = [0] * n
        row[idx[a]] = -1
        row[idx[b]] = 1
        A.append(row)
        y.append(t)
    v = robust_l1(A, y, [(0, 0)] + [(None, None)] * (n - 1))
    assert sum((sum((a * b for a, b in zip(row, v))) != t for row, t in zip(A, y))) == 6
    ans = ','.join((names[i] for i in sorted(range(n), key=lambda i: v[i])))
    assert hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256']
    return ans


@handler('Mutual Preference')
def mutual_preference(files):
    """
    Enumerate feasible one-to-one matchings while pruning any blocking pair already implied by
    assigned partners. Check stability globally for each complete candidate, then minimize the
    placement cost and use the requested partner-index vector for equal-cost tie-breaking.
    """
    d = only_json(files)
    L = d['left_preferences']
    R = d['right_preferences']
    C = d['costs']
    n = len(L)
    lr = [{v: i for i, v in enumerate(row)} for row in L]
    rr = [{v: i for i, v in enumerate(row)} for row in R]
    best = None

    def dfs(path, unused, cost):
        nonlocal best
        i = len(path)
        if i == n:
            cand = (cost, tuple(path))
            if best is None or cand < best:
                best = cand
            return
        for j in sorted(unused):
            if any((lr[i][v] < lr[i][j] and rr[v][i] < rr[v][u] or (lr[u][j] < lr[u][v] and rr[j][u] < rr[j][i]) for u, v in enumerate(path))):
                continue
            dfs(path + [j], unused - {j}, cost + C[i][j])
    dfs([], set(range(n)), 0)
    assert best
    return str(best[0]) + '|' + ','.join(map(str, best[1]))


@handler('Quiet Carrier: Overlapping Frames')
def quiet_carrier(files):
    """
    Infer chip timing and periodic extra samples from the alternating pilot. Search allowed
    starts, spreading codes and polarities by correlation with the sync. Despread the frame,
    undo the seven-way bit interleave, and correct each Hamming(7,4) codeword using its
    syndrome. Reassemble bytes in the specified bit order; a valid CRC selects the genuine
    message among overlapping frames.
    """
    import numpy as np
    d = json.loads(files['receiver.json'])
    pilot = np.frombuffer(files['pilot.i16'], dtype='<i2')
    runs = np.diff(np.r_[0, np.flatnonzero(np.diff(np.sign(pilot))) + 1, len(pilot)])
    timing = []
    for base, p in itertools.product(d['base_candidates'], d['extra_period_candidates']):
        if np.array_equal(runs, base + ((np.arange(len(runs)) + 1) % p == 0)):
            timing.append((base, p))
    assert len(timing) == 1
    base, p = timing[0]
    signal = np.frombuffer(files['capture.i16'], dtype='<i2').astype(float)
    acc = np.r_[0, np.cumsum(signal)]
    codes = np.array(d['chip_candidates'])
    sync = np.array(list(map(int, d['sync'])))
    nw = d['payload_bytes'] * 2
    nb = len(sync) + nw * 7
    nc = nb * codes.shape[1]
    lens = base + ((np.arange(nc) + 1) % p == 0)
    ends = np.r_[0, np.cumsum(lens)]
    answers = set()
    for start in range(d['start_interval'][0], d['start_interval'][1] + 1):
        if start + ends[-1] > len(signal):
            continue
        se = ends[:len(sync) * codes.shape[1] + 1]
        chips = (acc[start + se[1:]] - acc[start + se[:-1]]) / lens[:len(se) - 1]
        scores = chips.reshape(len(sync), -1) @ codes.T
        for ci in range(len(codes)):
            for polarity in (-1, 1):
                if not np.array_equal((scores[:, ci] * polarity > 0).astype(int), sync):
                    continue
                chips = (acc[start + ends[1:]] - acc[start + ends[:-1]]) / lens
                bits = (chips.reshape(nb, -1) @ codes[ci] * polarity > 0).astype(int)[len(sync):]
                words = bits.reshape(7, nw).T.copy()
                nibbles = []
                for word in words:
                    syndrome = 0
                    for i, b in enumerate(word):
                        if b:
                            syndrome ^= i + 1
                    if syndrome:
                        word[syndrome - 1] ^= 1
                    nibbles.append(sum((int(word[pos]) << 3 - i for i, pos in enumerate([2, 4, 5, 6]))))
                raw = bytes((nibbles[i] << 4 | nibbles[i + 1] for i in range(0, len(nibbles), 2)))
                if zlib.crc32(raw[:-4]) & 4294967295 == int.from_bytes(raw[-4:], 'big'):
                    try:
                        answers.add(raw[:-4].decode('ascii'))
                    except UnicodeDecodeError:
                        pass
    assert len(answers) == 1
    return answers.pop()


@handler('Root Register')
def root_register(files):
    """
    Evaluate the supplied monic polynomial at every residue of the stated prime field using
    vectorized Horner evaluation with exact modular arithmetic. Collect all required distinct
    roots, sort them numerically and verify the serialized answer hash.
    """
    import numpy as np
    d = only_json(files)
    p = d['p']
    x = np.arange(p, dtype=np.int64)
    y = np.zeros(p, dtype=np.int64)
    for c in reversed(d['coefficients']):
        y = (y * x + c) % p
    roots = np.flatnonzero(y == 0)
    assert len(roots) == len(d['coefficients']) - 1
    ans = ','.join(map(str, roots))
    assert hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256']
    return ans


@handler('Circular Multiplication')
def circular_multiplication(files):
    """
    Construct modular linear equations for the unknown circular-convolution kernel from the
    probes. Solve over F257, validate every training convolution, then build and invert the
    circulant map for each target block. Remove only the permitted terminal zero padding and
    check the recovered ASCII payload digest.
    """
    d = only_json(files)
    p = d['p']
    n = len(d['probes'][0][0])
    A = []
    y = []
    for x, z in d['probes']:
        A.extend([[x[(i - j) % n] for j in range(n)] for i in range(n)])
        y.extend(z)
    kernel = solve_prime(A, y, p)
    assert kernel is not None
    A = [[kernel[(i - j) % n] for j in range(n)] for i in range(n)]
    out = []
    for z in d['target']:
        out += solve_prime(A, z, p)
    raw = bytes(out).rstrip(b'\x00')
    assert hashlib.sha256(raw).hexdigest() == d['answer_sha256']
    return raw.decode('ascii')


@handler('Two Half-Rounds')
def two_half_rounds(files):
    """
    Use known plaintext/ciphertext nibble pairs to recover the two complete lookup tables of the
    alternating XOR half-rounds. Verify table consistency and all probes. Invert the second
    half-round before the first when decoding the target bytes, then check the message hash.
    """
    d = only_json(files)
    F = {}
    G = {}
    for x, y in d['probes']:
        l, r = (x >> 4, x & 15)
        ll, rr = (y >> 4, y & 15)
        assert r not in F or F[r] == l ^ ll
        assert ll not in G or G[ll] == r ^ rr
        F[r] = l ^ ll
        G[ll] = r ^ rr
    assert len(F) == len(G) == 16
    out = []
    for y in d['target']:
        ll, rr = (y >> 4, y & 15)
        r = rr ^ G[ll]
        l = ll ^ F[r]
        out.append(l << 4 | r)
    raw = bytes(out)
    assert hashlib.sha256(raw).hexdigest() == d['answer_sha256']
    return raw.decode('ascii')


@handler('Polyform Foundry')
def polyform_foundry(files):
    """
    Enumerate each piece's distinct rotations and reflections, then every legal translation
    containing its anchor and avoiding holes or other pieces' anchors. Convert board cells and
    piece usage into an exact-cover problem. Backtrack on the least-supported uncovered
    constraint and require a unique full cover. Sort each piece's global cells by row, then
    column.
    """
    d = only_json(files)
    w, h = (d['width'], d['height'])
    holes = {tuple(x) for x in d['holes']}
    board = {(x, y) for y in range(h) for x in range(w)} - holes
    names = sorted(d['pieces'])
    cells = sorted(board, key=lambda v: (v[1], v[0]))
    col = {v: i for i, v in enumerate(cells)}
    nc = len(cells) + len(names)
    options = []
    bycol = [set() for _ in range(nc)]
    anchors = {name: tuple(p) for name, p in d['anchors'].items()}
    for pi, name in enumerate(names):
        shapes = set()
        for swap in (False, True):
            for sx, sy in itertools.product((-1, 1), repeat=2):
                shape = [((y if swap else x) * sx, (x if swap else y) * sy) for x, y in d['pieces'][name]]
                mnx = min((x for x, y in shape))
                mny = min((y for x, y in shape))
                shapes.add(tuple(sorted(((x - mnx, y - mny) for x, y in shape))))
        placements = set()
        anchor = anchors[name]
        other = set(anchors.values()) - {anchor}
        for shape in shapes:
            for ox, oy in shape:
                placement = frozenset(((x + anchor[0] - ox, y + anchor[1] - oy) for x, y in shape))
                if placement <= board and (not placement & other):
                    placements.add(placement)
        for placement in placements:
            columns = {col[p] for p in placement} | {len(cells) + pi}
            mask = sum((1 << i for i in columns))
            oi = len(options)
            options.append((mask, name, placement))
            for i in columns:
                bycol[i].add(oi)
    solutions = []

    def dfs(covered, chosen):
        if len(solutions) >= 2:
            return
        if covered == (1 << nc) - 1:
            solutions.append(chosen)
            return
        best = None
        for i in range(nc):
            if covered >> i & 1:
                continue
            cand = [j for j in bycol[i] if not options[j][0] & covered]
            if not cand:
                return
            if best is None or len(cand) < len(best):
                best = cand
            if len(best) == 1:
                break
        for j in best:
            dfs(covered | options[j][0], chosen + [j])
    dfs(0, [])
    assert len(solutions) == 1
    result = {options[j][1]: options[j][2] for j in solutions[0]}
    return '|'.join((name + ':' + ','.join((f'{x}.{y}' for x, y in sorted(result[name], key=lambda v: (v[1], v[0])))) for name in names))


@handler('Last Logbook: Anonymous Media')
def last_logbook(files):
    """
    Recover majority clock offsets for the anonymous media streams. Pair compatible payload
    halves near each header's corrected timestamp and validate the full record digest, which
    includes identity, sequence, time, payload and parent. Follow the trusted terminal digest
    back to genesis, verify the sequential chain and timestamps, and hash the concatenated
    genuine payload.
    """
    d = json.loads(files['headers.json'])
    frags = {name: json.loads(files[name + '.json'])['fragments'] for name in ['amber', 'obsidian']}
    offset = {}
    for name in frags:
        vals = [r['raw'] - r['trusted'] for r in d['clock_calibration'] if r['medium'] == name]
        v, n = collections.Counter(vals).most_common(1)[0]
        assert n == 12
        offset[name] = v
    valid = {}
    for h in d['headers']:
        halves = [[r['fragment'] for r in frags[name] if abs(r['raw_time'] - offset[name] - h['time']) <= 2] for name in ['amber', 'obsidian']]
        for a, b in itertools.product(*halves):
            payload = a + b
            raw = f"{h['id']}|{h['sequence']}|{h['time']}|{payload}|{h['parent']}".encode()
            if hashlib.sha256(raw).hexdigest() == h['digest']:
                rec = (h, payload)
                assert h['digest'] not in valid or valid[h['digest']] == rec
                valid[h['digest']] = rec
    chain = []
    current = d['terminal']
    while current != d['genesis']:
        assert current in valid and len(chain) < d['records']
        h, payload = valid[current]
        chain.append((h, payload))
        current = h['parent']
    chain.reverse()
    assert len(chain) == d['records'] and [h['sequence'] for h, p in chain] == list(range(d['records']))
    assert all((a[0]['time'] < b[0]['time'] for a, b in zip(chain, chain[1:])))
    return ','.join((h['id'] for h, p in chain)) + '|' + hashlib.sha256(''.join((p for h, p in chain)).encode()).hexdigest()


@handler('Rotated Bit Bus')
def rotated_bit_bus(files):
    """
    Infer every output bit as one permuted input bit XOR one polarity by minimizing Hamming
    disagreement across the known probes. Require a bijective bit mapping and verify that the
    specified damaged probes each contain only one flipped bit. Invert target words, serialize
    little-endian bytes and validate the ASCII payload hash.
    """
    d = only_json(files)
    probes = d['probes']
    perm = []
    mask = 0
    for ob in range(32):
        opts = []
        for ib in range(32):
            errors = sum(((x >> ib ^ y >> ob) & 1 for x, y in probes))
            for flip in (0, 1):
                opts.append((len(probes) - errors if flip else errors, ib, flip))
        opts.sort()
        assert opts[0][0] < opts[1][0]
        _, ib, flip = opts[0]
        perm.append(ib)
        mask |= flip << ob
    assert len(set(perm)) == 32
    bad = []
    for x, y in probes:
        pred = sum(((x >> ib & 1) << ob for ob, ib in enumerate(perm))) ^ mask
        bad.append((pred ^ y).bit_count())
    assert sum((v != 0 for v in bad)) == 9 and max(bad) == 1
    raw = b''.join((sum((((v ^ mask) >> ob & 1) << ib for ob, ib in enumerate(perm))).to_bytes(4, 'little') for v in d['target']))
    assert hashlib.sha256(raw).hexdigest() == d['answer_sha256']
    return raw.decode('ascii')


@handler('Walking Survey')
def walking_survey(files):
    """
    Enumerate all dihedral interpretations of the direction commands and all feasible starting
    cells. Follow each candidate path, compare its terrain sequence including the initial cell
    with the readings, and retain the model with the prescribed number of false observations.
    Serialize the required start/end result and check its digest.
    """
    d = only_json(files)
    grid = d['base']
    h, w = (len(grid), len(grid[0]))
    directions = [(1, 0), (0, 1), (-1, 0), (0, -1)]
    answers = set()
    for rotation in range(4):
        for sign in (-1, 1):
            path = [(0, 0)]
            for m in d['moves']:
                dx, dy = directions[(rotation + sign * m) % 4]
                path.append((path[-1][0] + dx, path[-1][1] + dy))
            minx, maxx = (min((x for x, y in path)), max((x for x, y in path)))
            miny, maxy = (min((y for x, y in path)), max((y for x, y in path)))
            for sy in range(-miny, h - maxy):
                for sx in range(-minx, w - maxx):
                    if sum((grid[sy + y][sx + x] != o for (x, y), o in zip(path, d['observations']))) != 7:
                        continue
                    ans = f'{sx},{sy}|{sx + path[-1][0]},{sy + path[-1][1]}'
                    assert hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256']
                    answers.add(ans)
    assert len(answers) == 1
    return answers.pop()


@handler('Mosaic of Salt: Damaged Tesserae')
def mosaic_salt(files):
    """
    Extract each tile's clockwise edge samples excluding corners and enumerate its four
    rotations. Neighboring edges must be compared in opposite traversal directions using the
    allowed L1 damage tolerance; dark outer borders constrain perimeter domains. Apply adjacency
    arc consistency, tile all-different propagation and the anchor, then branch on the smallest
    domain and require a unique arrangement. Serialize tile ID and clockwise rotation count.
    """
    import numpy as np, io
    from PIL import Image
    d = json.loads(files['mural-card.json'])
    n = d['size']
    names = sorted((k[6:-4] for k in files if k.startswith('tiles/') and k.endswith('.ppm')))
    edges = []
    dark = []
    for name in names:
        im = np.array(Image.open(io.BytesIO(files['tiles/' + name + '.ppm']))).astype(np.int16)
        for k in range(4):
            a = np.rot90(im, -k)
            ed = [a[0, 1:-1], a[1:-1, -1], a[-1, 1:-1][::-1], a[1:-1, 0][::-1]]
            edges.append(ed)
            dark.append(tuple((bool(np.max(e) <= 6) for e in ed)))
    edges = np.array(edges)
    ns = len(edges)
    compatible = [[0] * ns for _ in range(4)]
    for direction in range(4):
        dist = np.abs(edges[:, direction, None, :, :] - edges[None, :, (direction + 2) % 4, ::-1, :]).sum(axis=(2, 3))
        for a in range(ns):
            if dark[a][direction]:
                continue
            compatible[direction][a] = sum((1 << int(b) for b in np.flatnonzero(dist[a] <= d['threshold']) if b // 4 != a // 4 and (not dark[b][(direction + 2) % 4])))
    domains = []
    neighbors = []
    for r in range(n):
        for c in range(n):
            boundary = (r == 0, c == n - 1, r == n - 1, c == 0)
            domain = sum((1 << s for s in range(ns) if dark[s] == boundary and (r or c or names[s // 4] == d['anchor'])))
            domains.append(domain)
            neighbors.append([(rr * n + cc, direction) for direction, (rr, cc) in enumerate([(r - 1, c), (r, c + 1), (r + 1, c), (r, c - 1)]) if 0 <= rr < n and 0 <= cc < n])

    def states(mask):
        while mask:
            bit = mask & -mask
            yield (bit.bit_length() - 1)
            mask -= bit
    tilemasks = [15 << 4 * i for i in range(len(names))]
    solutions = []

    def propagate(ds):
        queue = collections.deque(range(n * n))
        inq = set(queue)

        def change(p, value):
            if value == ds[p]:
                return True
            if not value:
                return False
            ds[p] = value
            if p not in inq:
                queue.append(p)
                inq.add(p)
            return True
        while True:
            while queue:
                p = queue.popleft()
                inq.discard(p)
                v = ds[p]
                if not v:
                    return False
                ti = (v & -v).bit_length() - 1
                ti //= 4
                if v & ~tilemasks[ti] == 0:
                    for q in range(n * n):
                        if q != p and (not change(q, ds[q] & ~tilemasks[ti])):
                            return False
                for q, direction in neighbors[p]:
                    rev = (direction + 2) % 4
                    keep = sum((1 << s for s in states(ds[q]) if compatible[rev][s] & v))
                    if not change(q, keep):
                        return False
            changed = False
            for tm in tilemasks:
                places = [p for p in range(n * n) if ds[p] & tm]
                if not places:
                    return False
                if len(places) == 1:
                    p = places[0]
                    if ds[p] & ~tm:
                        if not change(p, ds[p] & tm):
                            return False
                        changed = True
            if not changed:
                return True

    def dfs(ds):
        if len(solutions) >= 2 or not propagate(ds):
            return
        candidates = [p for p in range(n * n) if ds[p].bit_count() > 1]
        if not candidates:
            solutions.append([v.bit_length() - 1 for v in ds])
            return
        p = min(candidates, key=lambda p: ds[p].bit_count())
        for s in states(ds[p]):
            nxt = ds.copy()
            nxt[p] = 1 << s
            dfs(nxt)
    dfs(domains)
    assert len(solutions) == 1
    return ','.join((names[s // 4] + ':' + str(s % 4) for s in solutions[0]))


@handler('Balanced Severance')
def balanced_severance(files):
    """
    Enumerate fixed-size left partitions containing the required anchor vertex, using bitmasks
    and class-quota population counts to prune. Compute the weight of every crossing edge
    exactly once. Choose the minimum cut and then the lexicographically smallest sorted left-
    vertex list.
    """
    d = only_json(files)
    quotas = [(sum((1 << i for i in q['vertices'])), q['left_count']) for q in d['quotas']]
    best = None
    for rest in itertools.combinations(range(1, d['vertices']), d['left_size'] - 1):
        mask = 1 + sum((1 << i for i in rest))
        if any(((mask & m).bit_count() != cnt for m, cnt in quotas)):
            continue
        cost = sum((w for a, b, w in d['edges'] if (mask >> a ^ mask >> b) & 1))
        candidate = (cost, (0,) + rest)
        if best is None or candidate < best:
            best = candidate
    assert best
    return str(best[0]) + '|' + ','.join(map(str, best[1]))


@handler('Meridian Ash: Broken Datum')
def meridian_ash(files):
    """
    Enumerate the permitted signed 2-D axis maps and scales for each frame, using translation
    consensus to reject damaged ties. Transform the range stations to global coordinates.
    Generate exact integer intersections from circle differences and count support to
    distinguish the genuine beacon from a coherent false one, then report all bad control and
    range IDs.
    """
    d = json.loads(files['control-points.json'])
    survey = json.loads(files['surveys.json'])
    models = {}
    badcal = []
    for frame in sorted({r['frame'] for r in d['ties']}):
        rows = [r for r in d['ties'] if r['frame'] == frame]
        found = []
        for swap in (False, True):
            for sx, sy in itertools.product((-1, 1), repeat=2):
                for scale in d['scales']:

                    def lin(point):
                        x, y = point
                        return (scale * sx * (y if swap else x), scale * sy * (x if swap else y))
                    translations = [(r['global'][0] - lin(r['local'])[0], r['global'][1] - lin(r['local'])[1]) for r in rows]
                    trans, cnt = collections.Counter(translations).most_common(1)[0]
                    if cnt == d['valid_per_frame']:
                        found.append((swap, sx * scale, sy * scale, *trans))
                        bad = [r['id'] for r, t in zip(rows, translations) if t != trans]
        assert len(found) == 1
        models[frame] = found[0]
        badcal += bad
    points = []
    for r in survey['stations']:
        swap, a, b, tx, ty = models[r['frame']]
        x, y = r['local']
        gx = a * (y if swap else x) + tx
        gy = b * (x if swap else y) + ty
        points.append((r['id'], gx, gy, r['square_range']))
    seen = set()
    matches = []
    for r1, r2, r3 in itertools.combinations(points, 3):
        _, x1, y1, z1 = r1
        _, x2, y2, z2 = r2
        _, x3, y3, z3 = r3
        a, b = (2 * (x2 - x1), 2 * (y2 - y1))
        c, e = (2 * (x3 - x1), 2 * (y3 - y1))
        u = x2 * x2 + y2 * y2 - z2 - (x1 * x1 + y1 * y1 - z1)
        v = x3 * x3 + y3 * y3 - z3 - (x1 * x1 + y1 * y1 - z1)
        det = a * e - b * c
        if not det:
            continue
        xn, yn = (u * e - b * v, a * v - u * c)
        if xn % det or yn % det:
            continue
        x, y = (xn // det, yn // det)
        if (x, y) in seen or max(abs(x), abs(y)) > survey['limit']:
            continue
        seen.add((x, y))
        bad = [name for name, gx, gy, dist in points if (x - gx) ** 2 + (y - gy) ** 2 != dist]
        if len(points) - len(bad) == survey['valid_ranges']:
            matches.append(f'{x},{y}|' + ','.join(sorted(badcal)) + '|' + ','.join(sorted(bad)))
    assert len(matches) == 1
    return matches[0]


@handler('State Bus')
def state_bus(files):
    """
    Starting from the specified initial state, invert each observed output through the state's
    bijective output table, emit the corresponding input symbol, and advance to its next state.
    Validate the full recovered input stream against its hash.
    """
    d = only_json(files)
    table = {(s, o): (i, t) for s, i, o, t in d['probes']}
    assert len(table) == len(d['probes'])
    s = 0
    out = []
    for o in d['target']:
        i, s = table[s, o]
        out.append(str(i))
    ans = ''.join(out)
    assert hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256']
    return ans


@handler('Matching Vault')
def matching_vault(files):
    """
    Recover the channel permutation, signs and offsets by robust calibration consensus. Compare
    corrected records with the rule that exactly one channel is corrupted in each true pair.
    Solve the resulting unique one-to-one pairing and serialize the required matched IDs.
    """
    L = json.loads(files['left-register.json'])
    R = json.loads(files['right-register.json'])
    cal = R['calibration']
    models = []
    for out in range(5):
        opts = []
        for source in range(5):
            for sign in (-1, 1):
                offset, count = collections.Counter((y[out] - sign * x[source] for x, y in cal)).most_common(1)[0]
                opts.append((count, source, sign, offset))
        opts.sort(reverse=True)
        assert opts[0][0] > opts[1][0]
        _, source, sign, offset = opts[0]
        models.append((source, sign, offset))
    assert len({s for s, sign, off in models}) == 5
    assert sum((any((y[j] != sign * x[source] + off for j, (source, sign, off) in enumerate(models))) for x, y in cal)) == 2
    matched = {}
    for left in L['records']:
        pred = [sign * left['signature'][source] + off for source, sign, off in models]
        matches = [r['id'] for r in R['records'] if sum((a == b for a, b in zip(pred, r['signature']))) == 4]
        assert len(matches) == 1
        matched[left['id']] = matches[0]
    assert len(set(matched.values())) == len(matched)
    return ','.join((k + ':' + matched[k] for k in sorted(matched)))


@handler('Network Projection')
def network_projection(files):
    """
    Recover the output-label permutation from noisy calibrations, then solve for each node's
    bounded binary adjacency row using robust L1 fitting across the probes. Round only to
    candidate 0/1 values and verify the exact observation errors. Require a zero diagonal and
    symmetric adjacency matrix before serializing the edges and export permutation.
    """
    d = only_json(files)
    n = len(d['nodes'])
    cal = d['label_calibration']
    perm = []
    for slot in range(n):
        scores = sorted(((sum((x[i] == y[slot] for x, y in cal)), i) for i in range(n)))
        assert scores[-1][0] > scores[-2][0]
        perm.append(scores[-1][1])
    assert len(set(perm)) == n and sum((any((y[j] != x[i] for j, i in enumerate(perm))) for x, y in cal)) == 2
    A = [r['probe'] for r in d['probe_tests']]
    adj = [None] * n
    for slot, i in enumerate(perm):
        y = [r['measured'][slot] for r in d['probe_tests']]
        v = robust_l1(A, y, [(0, 0) if j == i else (0, 1) for j in range(n)])
        assert all((x in (0, 1) for x in v))
        assert sum((sum((a * b for a, b in zip(row, v))) != t for row, t in zip(A, y))) <= d['max_corrupt_per_channel']
        adj[i] = v
    assert all((adj[i][j] == adj[j][i] for i in range(n) for j in range(n)))
    edges = [d['nodes'][i] + '>' + d['nodes'][j] for i in range(n) for j in range(i + 1, n) if adj[i][j]]
    return ','.join(sorted(edges)) + '|' + ','.join(map(str, perm))


@handler('Prism Matrix')
def prism_matrix(files):
    """
    First resolve the noisy channel-label permutation. Fit the six-channel affine transformation
    over F31 by seeded sample-and-consensus trials, then verify the precise set of corrupt
    calibrations. Invert each capture block while subtracting the previous canonical output
    required by feedback, decode through the provided alphabet and check the CRC. Include bad
    calibration IDs.
    """
    import random
    d = json.loads(files['calibration.json'])
    cap = json.loads(files['capture.json'])
    p = d['modulus']
    n = len(cap['initial_feedback'])
    labels = d['channel_labels']
    perm = []
    for j in range(n):
        scores = sorted(((sum((r['canonical'][i] == r['exported'][j] for r in labels)), i) for i in range(n)))
        assert scores[-1][0] > scores[-2][0]
        perm.append(scores[-1][1])
    assert len(set(perm)) == n and sum((any((r['exported'][j] != r['canonical'][i] for j, i in enumerate(perm))) for r in labels)) == d['label_faults']

    def undo(v):
        result = [0] * n
        for j, i in enumerate(perm):
            result[i] = v[j]
        return result
    rows = d['samples']
    A = [r['stimulus'] + [1] for r in rows]
    Y = [undo(r['exported']) for r in rows]
    rng = random.Random(0)
    found = None
    for _ in range(2000):
        ix = rng.sample(range(len(rows)), n + 1)
        try:
            coefs = [solve_prime([A[i] for i in ix], [Y[i][j] for i in ix], p) for j in range(n)]
        except AssertionError:
            continue
        bad = [i for i in range(len(rows)) if any((sum((a * b for a, b in zip(A[i], coefs[j]))) % p != Y[i][j] for j in range(n)))]
        if len(bad) == d['sample_faults']:
            found = (coefs, bad)
            break
    assert found
    coefs, bad = found
    mat = [c[:-1] for c in coefs]
    bias = [c[-1] for c in coefs]
    prev = cap['initial_feedback']
    out = []
    for block in cap['blocks']:
        y = undo(block)
        x = solve_prime(mat, [(v - b) % p for v, b in zip(y, bias)], p)
        out.extend(((u - v) % p for u, v in zip(x, prev)))
        prev = y
    ans = ''.join((cap['alphabet'][v] for v in out))
    assert zlib.crc32(ans.encode()) & 4294967295 == cap['crc32']
    return ans + '|' + ','.join(sorted((rows[i]['id'] for i in bad)))


@handler('Feedback Cell')
def feedback_cell(files):
    """
    Solve for the recurrence coefficients modulo 65537 from exact transition probes and validate
    them all. Starting with the final state, process the supplied inputs backward using the
    modular inverse multiplier. Verify the recovered initial state's decimal hash.
    """
    d = only_json(files)
    p = d['p']
    a, b = solve_prime([r[:2] for r in d['probes']], [r[2] for r in d['probes']], p)
    s = d['terminal']
    ainv = pow(a, -1, p)
    for x in reversed(d['inputs']):
        s = (s - b * x) * ainv % p
    ans = str(s)
    assert hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256']
    return ans


@handler('Ghost Instrument: Coupled Sensors')
def ghost_instrument(files):
    """
    Infer the second sensor's export permutation and quantized gain/bias calibration first.
    Generate bounded integer affine-model hypotheses from the first sensor, then test them
    against both datasets. The first sensor has a coherent false majority, so do not choose a
    model solely by maximum support there: require the exact stipulated agreement counts in both
    instruments. Serialize parameters and all bad IDs.
    """
    import numpy as np, random
    cal = json.loads(files['calibration.json'])
    da = json.loads(files['instrument-a.json'])
    db = json.loads(files['instrument-b.json'])
    pairs = cal['feature_pairs']
    n = len(pairs[0]['canonical'])
    perm = []
    for j in range(n):
        ranked = sorted(((sum((r['canonical'][i] == r['sensor_b'][j] for r in pairs)), i) for i in range(n)))
        assert ranked[-1][0] > ranked[-2][0]
        perm.append(ranked[-1][1])
    assert len(set(perm)) == n and sum((any((r['canonical'][i] != r['sensor_b'][j] for j, i in enumerate(perm))) for r in pairs)) == cal['feature_pair_faults']
    q = cal['quantum']
    gb = [(gain, bias) for gain in cal['gain_options'] for bias in range(cal['bias_bounds'][0], cal['bias_bounds'][1] + 1) if sum(((gain * r['level'] + bias) // q * q != r['reading'] for r in cal['gain_calibration'])) == cal['gain_faults']]
    assert len(gb) == 1
    gain, bias = gb[0]
    A = np.array([[1] + r['features'] for r in da['rows']], dtype=np.int64)
    ya = np.array([r['reading'] for r in da['rows']])
    B = []
    for r in db['rows']:
        canonical = [0] * n
        for j, i in enumerate(perm):
            canonical[i] = r['features'][j]
        B.append([1] + canonical)
    B = np.array(B, dtype=np.int64)
    yb = np.array([r['reading'] for r in db['rows']])
    rng = random.Random(0)
    found = None
    for _ in range(50000):
        ix = rng.sample(range(len(A)), n + 1)
        try:
            raw = np.linalg.solve(A[ix].astype(float), ya[ix].astype(float))
        except np.linalg.LinAlgError:
            continue
        c = np.rint(raw).astype(np.int64)
        if np.max(abs(raw - c)) > 1e-06 or np.max(abs(c)) > 27:
            continue
        bada = A @ c != ya
        if int(bada.sum()) != da['bad_count']:
            continue
        badb = (gain * (B @ c) + bias) // q * q != yb
        if int(badb.sum()) != db['bad_count']:
            continue
        found = (c, bada, badb)
        break
    assert found is not None
    c, bada, badb = found
    bad = sorted([r['id'] for r, b in zip(da['rows'], bada) if b] + [r['id'] for r, b in zip(db['rows'], badb) if b])
    return ','.join(map(str, c)) + '|' + ','.join(map(str, perm)) + f'|{gain},{bias}|' + ','.join(bad)


@handler('Reordered Alphabet')
def reordered_alphabet(files):
    """
    Infer the permuted Base32 alphabet from the known raw/rendered examples. Filter transmission
    chunks by CRC, order and deduplicate them, translate the full rendered payload to the
    standard alphabet, and add Base32 padding only afterward. An equals sign may be a real
    symbol in the permuted alphabet, not padding. Decode, check size/hash and extract the
    requested ASCII slice.
    """
    d = json.loads(files['card.json'])
    records = json.loads(files['records.json'])
    mapping = {}
    for r in d['examples']:
        standard = base64.b32encode(bytes.fromhex(r['raw'])).decode().rstrip('=')
        assert len(standard) == len(r['encoded'])
        for old, new in zip(r['encoded'], standard):
            assert old not in mapping or mapping[old] == new
            mapping[old] = new
    assert len(mapping) == len(set(mapping.values())) == 32
    parts = {}
    for r in records:
        if zlib.crc32(r['content'].encode()) & 4294967295 != r['crc32']:
            continue
        assert r['order'] not in parts or parts[r['order']] == r['content']
        parts[r['order']] = r['content']
    assert sorted(parts) == list(range(len(parts)))
    text = ''.join((mapping[c] for i in sorted(parts) for c in parts[i]))
    raw = base64.b32decode(text + '=' * (-len(text) % 8))
    assert len(raw) == d['size'] and hashlib.sha256(raw).hexdigest() == d['archive_sha256']
    return raw[256:304].decode('ascii')


@handler('Overlapping Export')
def overlapping_export(files):
    """
    Undo each fragment's circular rotation, place its values at the specified positions in the
    circular source, and require every overlap to agree. Ensure complete coverage before reading
    the requested positions and checking the answer hash.
    """
    d = only_json(files)
    source = [None] * 101
    for start, rotation, fragment in d['records']:
        block = fragment[-rotation:] + fragment[:-rotation] if rotation else fragment
        for i, v in enumerate(block):
            pos = (start + i) % len(source)
            assert source[pos] is None or source[pos] == v
            source[pos] = v
    assert all((x is not None for x in source))
    ans = ','.join((str(source[i]) for i in d['indices']))
    assert hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256']
    return ans


@handler('Exponent Ledger')
def exponent_ledger(files):
    """
    Build a discrete-log table for the stated primitive base modulo 65537. Use the known
    calibration pairs to recover the odd exponent maps, invert each exponent modulo the group
    order 65536, and decode the target values. Check the resulting ASCII message digest.
    """
    d = only_json(files)
    p = d['p']
    tables = {}
    exponents = []
    for base, value in d['calibration']:
        if base not in tables:
            logs = {}
            v = 1
            for e in range(p - 1):
                assert v not in logs
                logs[v] = e
                v = v * base % p
            assert v == 1
            tables[base] = logs
        e = tables[base][value]
        assert e % 2
        exponents.append(e)
    raw = bytes((pow(v, pow(exponents[i % len(exponents)], -1, p - 1), p) for i, v in enumerate(d['target'])))
    assert hashlib.sha256(raw).hexdigest() == d['answer_sha256']
    return raw.decode('ascii')


@handler('Subset Transcript')
def subset_transcript(files):
    """
    Split the candidate indices into halves and enumerate subset count, weighted sum and sum of
    cubed one-based indices. Meet in the middle on the exact complementary triple, rebuild the
    selected index list, and check its serialized SHA-256. The index cubes are one-based even
    when array storage is zero-based.
    """
    d = only_json(files)
    weights = d['weights']
    half = len(weights) // 2

    def subsets(offset, values):
        out = [(0, 0, 0, 0)]
        for j, w in enumerate(values):
            cube = (offset + j + 1) ** 3
            out += [(s + w, c + cube, n + 1, m | 1 << j) for s, c, n, m in out]
        return out
    left = {(s, c, n): m for s, c, n, m in subsets(0, weights[:half])}
    solutions = []
    for s, c, n, m in subsets(half, weights[half:]):
        key = (d['sum'] - s, d['check'] - c, 15 - n)
        if key in left:
            mask = left[key] | m << half
            ans = ','.join((str(i) for i in range(len(weights)) if mask >> i & 1))
            if hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256']:
                solutions.append(ans)
    assert len(solutions) == 1
    return solutions[0]


@handler('Congruence Matrix')
def congruence_matrix(files):
    """
    For each prime-field table, fit the unknown vector from candidate independent equation
    subsets and accept only the stipulated full-table consensus. Combine each coordinate's
    residues across primes by the Chinese remainder theorem, then verify the required canonical
    answer hash.
    """
    d = only_json(files)
    values = [0] * 5
    modulus = 1
    for table in d['tables']:
        p = table['p']
        rows = table['rows']
        solution = None
        for selected in itertools.combinations(rows, 5):
            try:
                x = solve_prime([r[:5] for r in selected], [r[5] for r in selected], p)
            except AssertionError:
                continue
            if sum((sum((a * b for a, b in zip(r[:5], x))) % p != r[5] for r in rows)) == 3:
                solution = x
                break
        assert solution is not None
        for i, x in enumerate(solution):
            values[i] += (x - values[i]) * pow(modulus, -1, p) % p * modulus
        modulus *= p
    ans = ','.join(map(str, values))
    assert hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256']
    return ans


@handler('Alias Notebooks')
def alias_notebooks(files):
    """
    Build candidate alias/location pairs from the exact required Hamming distance between their
    attribute vectors. Solve the resulting bipartite perfect matching by minimum-domain
    backtracking and require uniqueness. Emit location labels in the original alias order rather
    than sorted matching order.
    """
    d = only_json(files)
    domains = [{name for name, v in d['locations'] if sum((a != b for a, b in zip(v, obs))) == 11} for alias, obs in d['aliases']]
    solutions = []

    def dfs(done, used):
        if len(solutions) >= 2:
            return
        if len(done) == len(domains):
            solutions.append([done[i] for i in range(len(domains))])
            return
        i = min((i for i in range(len(domains)) if i not in done), key=lambda i: len(domains[i] - used))
        for name in sorted(domains[i] - used):
            dfs({**done, i: name}, used | {name})
    dfs({}, set())
    assert len(solutions) == 1
    ans = ','.join(solutions[0])
    assert hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256']
    return ans


@handler('Blackout Timetable')
def blackout_timetable(files):
    """
    Enumerate every allowed period, phase and open span for each gate, retaining its unique
    schedule with the specified observation-error count. Expand the gate labels on the route
    network into these recovered timing parameters, then solve the constrained transit problem
    using the Violet Transit search and tie-breaks. Include both schedules and route in the
    canonical answer.
    """
    d = json.loads(files['gate-experiments.json'])
    network = json.loads(files['network.json'])
    gates = {}
    for r in d['gates']:
        opts = [(p, a, s) for p in range(d['period_range'][0], d['period_range'][1] + 1) for a in range(p) for s in range(1, p) if sum((int((t - a) % p < s) != v for t, v in r['observations'])) == r['faults']]
        assert len(opts) == 1
        gates[r['gate']] = opts[0]
    network['edges'] = [r[:-1] + list(gates[r[-1]]) for r in network['edges']]
    route = violet_transit({'network.json': json.dumps(network).encode()})
    return ';'.join((tag + ':' + ','.join(map(str, gates[tag])) for tag in sorted(gates))) + '|' + route


@handler('Locked Circuit: Clockwork Labyrinth')
def locked_circuit(files):
    """
    Run A* on position, picked-up key mask, permanently opened-door mask, switch mask and time
    modulo five. Model waits separately: they consume time without triggering tile effects.
    Enforce key consumption, gate conditions at arrival, terrain costs and the complete exit
    condition. Use an admissible relaxed landmark-tour bound and compare equal-cost move strings
    lexicographically. The recovered optimum has time 83.
    """
    import heapq
    from functools import lru_cache
    d = only_json(files)
    rows = d['rows']
    h, w = (len(rows), len(rows[0]))
    cells = {r * w + c: ch for r, row in enumerate(rows) for c, ch in enumerate(row) if ch != '#'}
    start = next((p for p, ch in cells.items() if ch == 'S'))
    goal = next((p for p, ch in cells.items() if ch == 'X'))
    landmarks = [next((p for p, ch in cells.items() if ch == label)) for label in 'abcABC1234']
    targets = landmarks + [goal]
    steps = [('D', w), ('L', -1), ('R', 1), ('U', -w)]
    neighbors = {p: [(move, p + delta) for move, delta in steps if p + delta in cells and (delta not in (-1, 1) or p // w == (p + delta) // w)] for p in cells}
    costs = {p: 3 if ch == '~' else 1 for p, ch in cells.items()}
    reverse_dist = []
    for target in targets:
        dist = {target: 0}
        heap = [(0, target)]
        while heap:
            value, p = heapq.heappop(heap)
            if value != dist[p]:
                continue
            for move, q in neighbors[p]:
                new = value + costs[p]
                if new < dist.get(q, 10 ** 9):
                    dist[q] = new
                    heapq.heappush(heap, (new, q))
        reverse_dist.append(dist)

    @lru_cache(None)
    def tour(i, mask):
        if not mask:
            return reverse_dist[-1][landmarks[i]]
        return min((reverse_dist[j][landmarks[i]] + tour(j, mask ^ 1 << j) for j in range(10) if mask >> j & 1))

    @lru_cache(None)
    def heuristic(pos, picked, opened, switch):
        mask = 7 ^ picked | (7 ^ opened) << 3 | (15 ^ switch) << 6
        if not mask:
            return reverse_dist[-1][pos]
        return min((reverse_dist[j][pos] + tour(j, mask ^ 1 << j) for j in range(10) if mask >> j & 1))
    initial = (start, 0, 0, 0, 0)
    best = {initial: (0, '')}
    heap = [(heuristic(start, 0, 0, 0), 0, '', initial)]
    expanded = 0
    while heap:
        estimate, t, path, state = heapq.heappop(heap)
        if best.get(state) != (t, path):
            continue
        pos, picked, opened, switch, phase = state
        expanded += 1
        if pos == goal:
            print('LABYRINTH expanded', expanded, flush=True)
            return str(t) + '|' + path
        for move, q in neighbors[pos] + [('W', pos)]:
            nt = t + (1 if move == 'W' else costs[q])
            np, no, ns = (picked, opened, switch)
            ch = cells[q]
            if nt > d['time_limit']:
                continue
            if move != 'W':
                if ch in 'abc':
                    np |= 1 << 'abc'.index(ch)
                elif ch in 'ABC':
                    bit = 1 << 'ABC'.index(ch)
                    if not no & bit:
                        if not np & bit:
                            continue
                        no |= bit
                elif ch in '1234':
                    ns ^= 1 << '1234'.index(ch)
                elif ch == '!' and ns != 15:
                    continue
                elif ch == '%' and ns & 5 != 5:
                    continue
                elif ch == '?' and nt % 5 not in (0, 1):
                    continue
                elif ch == 'X' and (np != 7 or no != 7 or ns != 15):
                    continue
            nxt = (q, np, no, ns, nt % 5)
            npath = path + move
            value = (nt, npath)
            if value >= best.get(nxt, (10 ** 9, '')):
                continue
            lower = nt + heuristic(q, np, no, ns)
            if lower > d['time_limit']:
                continue
            best[nxt] = value
            heapq.heappush(heap, (lower, nt, npath, nxt))
    raise AssertionError('no admissible labyrinth route')


@handler('Mixed Radix')
def mixed_radix(files):
    """
    Expand each known calibration integer into least-significant-first digits using the supplied
    bases. Identify the fixed export permutation from all calibration vectors, unpermute the
    target digits and reconstruct the integer with cumulative radix weights. Check the decimal
    answer hash.
    """
    d = only_json(files)
    bases = d['bases']
    probes = []
    for value, export in d['probes']:
        digits = []
        for b in bases:
            digits.append(value % b)
            value //= b
        assert value == 0
        probes.append((digits, export))
    perm = []
    for j in range(len(bases)):
        candidates = [i for i in range(len(bases)) if all((x[i] == y[j] for x, y in probes))]
        assert len(candidates) == 1
        perm.append(candidates[0])
    assert len(set(perm)) == len(bases)
    digits = [0] * len(bases)
    for j, i in enumerate(perm):
        digits[i] = d['target'][j]
    value = 0
    place = 1
    for digit, base in zip(digits, bases):
        assert 0 <= digit < base
        value += place * digit
        place *= base
    ans = str(value)
    assert hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256']
    return ans


@handler('Relative Datum')
def relative_datum(files):
    """
    Anchor F0 at the identity and propagate local-to-global transforms through the overlap
    graph. Enumerate signed axis permutations and allowed scales, using exact translation
    consensus for the ten genuine ties per frame pair. Transform range stations, solve candidate
    3-D sphere intersections with exact determinant arithmetic, and select the beacon with 17
    genuine ranges rather than the coherent 15-range decoy. List all inconsistent controls and
    ranges.
    """
    d = json.loads(files['relative-control.json'])
    r = json.loads(files['beacon-ranges.json'])
    models = {d['global_frame']: ((0, 1, 2), (1, 1, 1), (0, 0, 0))}

    def apply(frame, point):
        perm, mul, offset = models[frame]
        return tuple((mul[i] * point[perm[i]] + offset[i] for i in range(3)))
    pairs = collections.defaultdict(list)
    for rec in d['ties']:
        pairs[rec['a'], rec['b']].append(rec)
    while len(models) < len(d['frames']):
        old = len(models)
        for (a, b), ties in pairs.items():
            if (a in models) == (b in models):
                continue
            known, unknown = (a, b) if a in models else (b, a)
            key_known = 'a_local' if known == a else 'b_local'
            key_unknown = 'b_local' if known == a else 'a_local'
            XY = [(t[key_unknown], apply(known, t[key_known])) for t in ties]
            matches = []
            for perm in itertools.permutations(range(3)):
                for signs in itertools.product((-1, 1), repeat=3):
                    for scale in d['scales']:
                        mul = tuple((s * scale for s in signs))
                        offset, cnt = collections.Counter((tuple((y[i] - mul[i] * x[perm[i]] for i in range(3))) for x, y in XY)).most_common(1)[0]
                        if cnt == d['genuine_per_pair']:
                            matches.append((perm, mul, offset))
            assert len(matches) == 1
            models[unknown] = matches[0]
        assert len(models) > old
    badcal = []
    for pair, ties in pairs.items():
        bad = [t['id'] for t in ties if apply(t['a'], t['a_local']) != apply(t['b'], t['b_local'])]
        assert len(ties) - len(bad) == d['genuine_per_pair']
        badcal += bad
    stations = [(rec['id'], apply(rec['frame'], rec['local']), rec['squared_range']) for rec in r['stations']]

    def det(a):
        return a[0][0] * (a[1][1] * a[2][2] - a[1][2] * a[2][1]) - a[0][1] * (a[1][0] * a[2][2] - a[1][2] * a[2][0]) + a[0][2] * (a[1][0] * a[2][1] - a[1][1] * a[2][0])
    seen = set()
    answers = []
    for group in itertools.combinations(stations, 4):
        _, p0, r0 = group[0]
        base = sum((x * x for x in p0)) - r0
        A = [[2 * (p[i] - p0[i]) for i in range(3)] for _, p, dist in group[1:]]
        y = [sum((x * x for x in p)) - dist - base for _, p, dist in group[1:]]
        den = det(A)
        if not den:
            continue
        numer = [det([[y[row] if col == j else A[row][col] for col in range(3)] for row in range(3)]) for j in range(3)]
        if any((v % den for v in numer)):
            continue
        point = tuple((v // den for v in numer))
        if point in seen or any((not r['bounds'][0] <= v <= r['bounds'][1] for v in point)):
            continue
        seen.add(point)
        bad = [name for name, p, dist in stations if sum(((a - b) ** 2 for a, b in zip(point, p))) != dist]
        if len(stations) - len(bad) == r['genuine_ranges']:
            answers.append(','.join(map(str, point)) + '|' + ','.join(sorted(badcal)) + '|' + ','.join(sorted(bad)))
    assert len(answers) == 1
    return answers[0]


@handler('The Twelve Notices')
def twelve_notices(files):
    """
    Fit each modular affine clock with a permitted multiplier and majority-supported offset.
    Invert the genuine events modulo 10007, require their stated tick interval and agreement
    across multiple clocks, then order identifiers by distinct global time. Trust the actual
    event data rather than inferring an event count from the title.
    """
    d = only_json(files)
    p = 10007
    models = {}
    bad = 0
    for clock in sorted({r[0] for r in d['calibration']}):
        probes = [(r[1], r[2]) for r in d['calibration'] if r[0] == clock]
        a, b, score = infer_affine(probes, p, range(2, 8))
        models[clock] = (a, b)
        bad += len(probes) - score
    assert bad == 10
    events = collections.defaultdict(set)
    for clock, name, local in d['logs']:
        a, b = models[clock]
        t = (local - b) * pow(a, -1, p) % p
        assert 1000 <= t <= 4000
        events[name].add(t)
    assert all((len(v) == 1 for v in events.values()))
    ordered = sorted(((next(iter(v)), name) for name, v in events.items()))
    assert len(set((t for t, name in ordered))) == len(ordered)
    ans = ','.join((name for t, name in ordered))
    assert hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256']
    return ans


@handler('Weighted Syntax')
def weighted_syntax(files):
    """
    Use interval dynamic programming for every nonterminal and contiguous span. Combine all
    allowed binary productions and split points, adding rule and leaf costs. Store the minimum
    (cost, serialized tree) to enforce the global lexical tie-break. Leaf text contains the
    observed terminal value, not its sequence position.
    """
    from functools import lru_cache
    d = only_json(files)
    rules = collections.defaultdict(list)
    for parent, left, right, cost in d['rules']:
        rules[parent].append((left, right, cost))

    @lru_cache(None)
    def dp(a, i, j):
        if j == i + 1:
            term = d['terminals'][i]
            return (d['leaf_costs'][a][term], a + '(' + str(term) + ')')
        best = None
        for k in range(i + 1, j):
            for left, right, cost in rules[a]:
                cl, sl = dp(left, i, k)
                cr, sr = dp(right, k, j)
                candidate = (cost + cl + cr, a + '(' + sl + ',' + sr + ')')
                if best is None or candidate < best:
                    best = candidate
        assert best
        return best
    cost, tree = dp(d['root'], 0, len(d['terminals']))
    return str(cost) + '|' + tree


# ---------------------------------------------------------------------------
# Input validation, survey reconstruction, and the 55-stage archive driver.
# ---------------------------------------------------------------------------

def read_challenge(source):
    """Read the sole PNG entry without extracting untrusted ZIP paths."""
    data = source.read_bytes()
    if data.startswith(b'\x89PNG\r\n\x1a\n'):
        return data, None, data
    with zipfile.ZipFile(io.BytesIO(data)) as archive:
        entries = [entry for entry in archive.infolist() if not entry.is_dir()]
        assert len(entries) == 1 and entries[0].filename.lower().endswith('.png')
        entry = entries[0]
        assert entry.file_size <= 100_000_000, 'unexpectedly large PNG'
        return archive.read(entry), entry.filename, data


def parse_png(data):
    """Validate every chunk CRC and expose the two metadata records and stages."""
    assert data[:8] == b'\x89PNG\r\n\x1a\n'
    offset, chunks, metadata, stages = 8, [], {}, {}
    ended = False
    while offset < len(data):
        assert offset + 12 <= len(data), 'truncated PNG chunk'
        length = struct.unpack_from('>I', data, offset)[0]
        tag = data[offset + 4:offset + 8]
        end = offset + 12 + length
        assert end <= len(data), 'chunk extends past end of PNG'
        body = data[offset + 8:offset + 8 + length]
        recorded_crc = struct.unpack_from('>I', data, offset + 8 + length)[0]
        assert zlib.crc32(tag + body) & 0xffffffff == recorded_crc, 'PNG CRC mismatch'
        item = {'offset': offset, 'type': tag.decode('ascii'), 'length': length,
                'crc32': f'{recorded_crc:08x}', 'crc_valid': True}
        if tag == b'tEXt':
            name, text = body.split(b'\x00', 1)
            name = name.decode('latin1')
            assert name not in metadata
            metadata[name] = json.loads(text)
            item['keyword'] = name
        elif tag == b'aSTr':
            assert len(body) > 4
            seq = int.from_bytes(body[:4], 'big')
            assert seq not in stages
            stages[seq] = body[4:]
            item['sequence'] = seq
        elif tag == b'IEND':
            assert not body and end == len(data), 'unexpected data after IEND'
            ended = True
        chunks.append(item)
        offset = end
    assert ended and {'field-record', 'archive-record'} <= metadata.keys()
    assert sorted(stages) == list(range(1, metadata['archive-record']['count'] + 1))
    return chunks, metadata, stages


def recover_survey(png, metadata):
    """Resolve damaged plate repeats by distances, then decode bitmap glyphs."""
    import numpy as np
    from PIL import Image
    image = np.array(Image.open(io.BytesIO(png)).convert('RGB'))
    x, y, cell, size = metadata['atlas']
    atlas = image[y:y + cell * size:cell, x:x + cell * size:cell]
    candidates, best_scores, windows = [], [], {}
    for px, py, step, width in metadata['plates']:
        plate = image[py:py + step * width:step, px:px + step * width:step]
        if width not in windows:
            windows[width] = np.lib.stride_tricks.sliding_window_view(
                atlas, (width, width), axis=(0, 1)).transpose(0, 1, 3, 4, 2)
        window = windows[width]
        best, current = -1, []
        for mirror in (False, True):
            for turns in range(4):
                transformed = np.rot90(np.fliplr(plate) if mirror else plate, turns)
                scores = (window == transformed).all(axis=-1).sum(axis=(-1, -2))
                score = int(scores.max())
                if score < best:
                    continue
                if score > best:
                    best, current = score, []
                for row, col in np.argwhere(scores == score):
                    current.append((int(row), int(col), mirror, turns, score))
        candidates.append(current)
        best_scores.append(best)
    solutions = []
    for placements in itertools.product(*candidates):
        faults = []
        for i, j, recorded in metadata['range2']:
            actual = ((placements[i][0] - placements[j][0]) ** 2 +
                      (placements[i][1] - placements[j][1]) ** 2)
            if actual != recorded:
                faults.append({'plates': [i, j], 'recorded': recorded, 'actual': actual})
                if len(faults) > metadata['faults']:
                    break
        if len(faults) <= metadata['faults']:
            solutions.append((placements, faults))
    assert len(solutions) == 1, 'survey placement is not uniquely resolved'
    placements, faults = solutions[0]
    ink = np.all(image == [22, 35, 40], axis=-1)
    font = {bytes(int(bit) for row in pattern for bit in row): char
            for char, pattern in FONT_5X7.items()}
    assert len(font) == len(FONT_5X7)
    def glyph(left, top):
        pattern = ink[top:top + 7, left:left + 5].tobytes()
        assert pattern in font, f'unrecognized 5x7 glyph at {left},{top}'
        return font[pattern]
    ax, ay, astep, an = metadata['atlas']
    letters = [[glyph(ax + c * astep + 2, ay + r * astep + 1)
                for c in range(an)] for r in range(an)]
    text, plate_reports = '', []
    for index, (spec, location) in enumerate(zip(metadata['plates'], placements)):
        px, py, step, n = spec
        r0, c0, mirror, turns, score = location
        ids = np.arange(n * n).reshape(n, n)
        transformed = np.rot90(np.fliplr(ids) if mirror else ids, turns)
        coordinates = {int(transformed[r, c]): (r0 + r, c0 + c)
                       for r in range(n) for c in range(n)}
        markers = {}
        for r in range(n):
            for c in range(n):
                left, top = px + c * step, py + r * step
                if not ink[top:top + step, left:left + step].any():
                    continue
                label = glyph(left + 6, top + 7) + glyph(left + 12, top + 7)
                assert label.isdigit()
                ordinal = int(label)
                assert ordinal not in markers
                ar, ac = coordinates[r * n + c]
                markers[ordinal] = {'cell': [r, c], 'atlas': [ar, ac],
                                    'char': letters[ar][ac]}
        assert set(markers) == set(range(1, max(markers) + 1))
        word = ''.join(markers[i]['char'] for i in sorted(markers))
        text += word
        plate_reports.append({'plate': chr(65 + index), 'location': location,
                              'markers': markers, 'base32': word,
                              'candidate_count': len(candidates[index])})
    assert metadata['dispatch'] == 'B32'
    dispatch = base64.b32decode(text + '=' * ((-len(text)) % 8)).decode('ascii')
    return {'dispatch': dispatch, 'base32': text, 'plates': plate_reports,
            'plate_candidates': candidates, 'best_scores': best_scores,
            'range_faults': faults, 'unique_placement_solutions': len(solutions),
            'image_dimensions': [int(image.shape[1]), int(image.shape[0])]}


def write_json(path, value):
    path.write_text(json.dumps(value, indent=2, ensure_ascii=False) + '\n', encoding='utf-8')


def safe_attachment(root, name):
    assert isinstance(name, str) and '\\' not in name
    relative = pathlib.PurePosixPath(name)
    assert not relative.is_absolute() and all(p not in ('..', '.') for p in relative.parts)
    assert relative.parts, 'empty attachment name'
    destination = root.joinpath(*relative.parts)
    destination.parent.mkdir(parents=True, exist_ok=True)
    return destination


def run(source, output):
    """Recompute all 108 records; never read answer caches or a known flag."""
    started = time.monotonic()
    png, member, original = read_challenge(source)
    chunks, metadata, stages = parse_png(png)
    if output.exists():
        assert output.is_dir() and not any(output.iterdir()), 'output must be new or empty'
    output.mkdir(parents=True, exist_ok=True)
    (output / 'Sable_Waypoint.png').write_bytes(png)
    write_json(output / 'png_chunks.json', chunks)
    for key, value in metadata.items():
        write_json(output / (key + '.json'), value)
    survey = recover_survey(png, metadata['field-record'])
    write_json(output / 'survey_recovery.json', survey)
    previous = survey['dispatch']
    (output / 'dispatch.txt').write_text(previous, encoding='ascii')
    print('SURVEY:', previous, flush=True)
    archive = metadata['archive-record']
    assert archive['domain'] == 'SW' and archive['sequence'] == '1-based'
    answers, audit, final_flag = [], [], None
    for seq in range(1, len(stages) + 1):
        ciphertext = stages[seq]
        key_material = archive['domain'].encode('ascii') + seq.to_bytes(4, 'big') + previous.encode('utf-8')
        stream = hashlib.shake_256(key_material).digest(len(ciphertext))
        compressed = bytes(a ^ b for a, b in zip(ciphertext, stream))
        inflater = zlib.decompressobj()
        plaintext = inflater.decompress(compressed) + inflater.flush()
        assert inflater.eof and not inflater.unused_data and not inflater.unconsumed_tail
        stage_dir = output / 'stages' / f'{seq:02d}'
        stage_dir.mkdir(parents=True)
        stage_audit = {'sequence': seq, 'ciphertext_bytes': len(ciphertext),
                       'ciphertext_sha256': hashlib.sha256(ciphertext).hexdigest(),
                       'previous_answer_sha256': hashlib.sha256(previous.encode()).hexdigest(),
                       'plaintext_sha256': hashlib.sha256(plaintext).hexdigest(),
                       'plaintext_bytes': len(plaintext), 'zlib_stream_valid': True}
        if re.fullmatch(rb'BYPASS_CTF\{[^{}\r\n]+\}', plaintext):
            assert seq == len(stages), 'flag unexpectedly appears before terminal stage'
            final_flag = plaintext.decode('utf-8')
            (stage_dir / 'terminal.txt').write_bytes(plaintext)
            (output / 'flag.txt').write_bytes(plaintext)
            stage_audit['terminal'] = True
            audit.append(stage_audit)
            print(f'[{seq:02d}/{len(stages)}] FLAG {final_flag}', flush=True)
            break
        (stage_dir / 'stage.html').write_bytes(plaintext)
        entries = parse_html(plaintext)
        assert len(entries) == 2
        current, record_reports = [], []
        for index, (name, description, files) in enumerate(entries):
            assert name in HANDLERS, f'no solver for {name!r}'
            record_dir = stage_dir / f'{index:02d}'
            record_dir.mkdir()
            (record_dir / 'description.txt').write_text(name + '\n\n' + description, encoding='utf-8')
            attachment_hashes = {}
            for filename, data in files.items():
                destination = safe_attachment(record_dir, filename)
                assert not destination.exists(), f'duplicate attachment {filename!r}'
                destination.write_bytes(data)
                attachment_hashes[filename] = hashlib.sha256(data).hexdigest()
            tick = time.monotonic()
            answer = HANDLERS[name](files)
            assert isinstance(answer, str) and '\r' not in answer and '\n' not in answer
            (record_dir / 'answer.txt').write_text(answer, encoding='utf-8')
            current.append(answer)
            record_reports.append({'index': index, 'name': name,
                                   'answer_sha256': hashlib.sha256(answer.encode()).hexdigest(),
                                   'answer_bytes': len(answer.encode()),
                                   'attachment_sha256': attachment_hashes,
                                   'solver_seconds': round(time.monotonic() - tick, 6)})
            print(f'[{seq:02d}/{len(stages)}:{index + 1}] {name}: solved', flush=True)
        previous = '\n'.join(current)
        (stage_dir / 'next_key.txt').write_text(previous, encoding='utf-8')
        answers.append({'sequence': seq, 'names': [entry[0] for entry in entries], 'answers': current})
        stage_audit['records'] = record_reports
        audit.append(stage_audit)
        write_json(output / 'answers.json', answers)
        write_json(output / 'stage_audit.json', audit)
    assert final_flag is not None, 'terminal flag not found'
    write_json(output / 'stage_audit.json', audit)
    import importlib.metadata
    environment = {'python': sys.version.split()[0]}
    for package in ('numpy', 'scipy', 'Pillow', 'networkx'):
        environment[package] = importlib.metadata.version(package)
    try:
        environment['z3-solver'] = importlib.metadata.version('z3-solver')
    except importlib.metadata.PackageNotFoundError:
        environment['z3'] = 'native libz3 via ctypes'
    report = {'input_filename': source.name, 'input_bytes': len(original),
              'input_sha256': hashlib.sha256(original).hexdigest(), 'zip_member': member,
              'png_bytes': len(png), 'png_sha256': hashlib.sha256(png).hexdigest(),
              'png_chunks': len(chunks), 'all_png_chunk_crcs_valid': True,
              'aSTr_stages': len(stages), 'all_stages_decrypted': len(audit) == len(stages),
              'puzzle_stages': len(answers),
              'records_recomputed': sum(len(row['answers']) for row in answers),
              'unique_record_types': len({name for row in answers for name in row['names']}),
              'answer_caches_read': 0, 'survey_unique': True,
              'dispatch_sha256': hashlib.sha256(survey['dispatch'].encode()).hexdigest(),
              'canonical_answers_sha256': hashlib.sha256(json.dumps(answers, sort_keys=True).encode()).hexdigest(),
              'flag': final_flag, 'flag_sha256': hashlib.sha256(final_flag.encode()).hexdigest(),
              'elapsed_seconds': round(time.monotonic() - started, 6), 'environment': environment,
              'platform_submission': 'not performed'}
    write_json(output / 'verification_report.json', report)
    return report


def main():
    parser = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    parser.add_argument('source', type=Path, help='original Sable_Waypoint.zip or its PNG')
    parser.add_argument('--out', type=Path, default=Path('sable_recovered'), help='new or empty output directory')
    args = parser.parse_args()
    if not __debug__:
        parser.error('Do not run with -O: verification assertions must remain enabled.')
    if not args.source.is_file():
        parser.error('source file does not exist')
    if args.out.exists() and (not args.out.is_dir() or any(args.out.iterdir())):
        parser.error('output directory must be new or empty')
    report = run(args.source.resolve(), args.out.resolve())
    print(json.dumps({key: report[key] for key in ('flag', 'records_recomputed', 'elapsed_seconds')}, indent=2))


if __name__ == '__main__':
    main()
```

## Appendix B - dependencies

```text
# Python 3.10+ intended; verification was performed on CPython 3.13.5.
# The ZIP does not contain any external library binaries.
numpy>=1.24
scipy>=1.11
Pillow>=10
networkx>=3
z3-solver>=4.12
```

## Conclusion

The challenge is solvable entirely from its supplied archive. The atlas/plate puzzle supplies the initial key, the encrypted PNG chunks contain a complete chain of solvable record pairs, and the verified final plaintext is the flag shown at the start.
