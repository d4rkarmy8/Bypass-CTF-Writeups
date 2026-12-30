# Boston Ash Archive

## 1. Result and solvability

**Status: solved from the supplied file.** No additional attachment, missing WAL, external server, password list, or guessed flag was required.

```text
BYPASS_CTF{c1nd3r5_c4nn07_8ury_7ru7h}
```

This is the exact 37-byte plaintext of evidence package **20**. It is not a guessed phrase and is not the archive token placed inside a flag wrapper. Packages 1-19 contain **38 record puzzles** whose canonical answers successively decrypt the next package.

The solution was reproduced from the original SQLite file in two empty output directories, including one run with a different Python hash seed and a path containing spaces. The intermediate databases, archive token, dispatch, all 38 answers, package audit and final flag were byte-for-byte identical. The original input hash remained unchanged. These are local recovery results; the flag was not submitted to the competition platform.

### Challenge description

> A fire destroyed a FEDRA administrative wing in Boston, leaving behind a storage archive that appeared beyond recovery. Its remaining data contains damaged fragments, competing revisions and references to records that no longer seem to exist. Someone preserved a final account of the incident before the building burned, and the surviving pieces may be enough to reconstruct that account.
>
> Flag format: `BYPASS_CTF{...}`

The story describes damage to the stored records. The uploaded **SQLite container itself passes `PRAGMA integrity_check`**. Its normal tables contain enough information to solve the challenge; recovering deleted SQLite pages is not the required route.

## 2. Reproduce the complete solution

Put `solve_boston_ash.py` beside `Boston_Ash_Archive.sqlite`. The solver uses **only the Python standard library**, requires Python 3.10 or newer, and was tested on CPython 3.13.5. There are no packages to install.

Linux/macOS:

```bash
python3 solve_boston_ash.py Boston_Ash_Archive.sqlite --out recovered
cat recovered/flag.txt
```

Windows PowerShell:

```powershell
py -3 solve_boston_ash.py .\Boston_Ash_Archive.sqlite --out .\recovered
Get-Content .\recovered\flag.txt
```

Use a new or empty output directory. Do **not** use `python -O`: assertions perform the integrity and consistency checks, and the script rejects optimized execution. The input is opened with SQLite `mode=ro`, `query_only=ON`, and `trusted_schema=OFF`.

The complete executable source is included at the end of this Markdown file and is also supplied separately as `solve_boston_ash.py`. It derives the token, dispatch, record answers and final flag from the input; none of those secret values is hardcoded in the solver.

Expected final output:

```text
FLAG: BYPASS_CTF{c1nd3r5_c4nn07_8ury_7ru7h}

COMPLETE: 38 record answers; final package 20
BYPASS_CTF{c1nd3r5_c4nn07_8ury_7ru7h}
```

The ZIP bundle includes the original input, the solver, this write-up, and the successful run's extracted evidence and audit files under `verified_output/`.

## 3. Input identification and recovery map

Original file:

```text
Filename: Boston_Ash_Archive.sqlite
Size:     675840 bytes
SHA-256:  99b9257ff91d8110ebb1dfcb8709574ee7705ffe945285e0a0bfec74f8fa2574
```

Its page size is 4096 bytes, page count is 165, and freelist count is 30. The freelist is not necessary for the successful recovery.

| Original table | Rows | Purpose |
|---|---:|---|
| `volume` | 1 | Explicit storage-format description and target digest |
| `stripe_hash` | 234 | Trusted digest for each restored stripe |
| `address_probe` | 27 | Partially false address calibration |
| `field_probe` | 96 | Partially false GF(256) station calibration |
| `bus_probe` | 45 | Partially false byte-bus calibration |
| `sectors` | 2520 | Physical sectors, alternative copies and corrupted records |
| `sealed_evidence` | 1 | Encrypted compressed evidence database |

Useful initial inspection:

```python
import json
import pathlib
import sqlite3

source = pathlib.Path('Boston_Ash_Archive.sqlite').resolve()
con = sqlite3.connect(source.as_uri() + '?mode=ro', uri=True)
print(con.execute('PRAGMA integrity_check').fetchall())
for name, sql in con.execute("SELECT name,sql FROM sqlite_master WHERE type='table'"):
    print(name, sql)
print(json.loads(con.execute("SELECT value FROM volume WHERE key='record'").fetchone()[0]))
```

The actual recovery path is:

```text
Boston_Ash_Archive.sqlite
  -> infer address map, GF(256) station points and physical byte bus
  -> recover 234 stripes using trusted stripe SHA-256 values
  -> zlib -> inner.sqlite
  -> reconstruct 116 pages through parent-linked journal deltas
  -> zlib -> linked_volume.bin [another SQLite database]
  -> follow 32 linked objects, each with a different decoder
  -> XOR 32 shares -> 64-character ASCII archive token
  -> SHA-256(token), HMAC-SHA256 keystream, XOR, zlib
  -> evidence.sqlite
  -> recover trusted dispatch journal chain
  -> solve 19 pairs of record puzzles using exact canonical answers
  -> decrypt package 20
  -> BYPASS_CTF{c1nd3r5_c4nn07_8ury_7ru7h}
```

### Checkpoint hashes

| Recovered file | Size in bytes | SHA-256 |
|---|---:|---|
| `inner.sqlite` | 286720 | `0ef2b19c50a495dd45b863302d6a4a97f9f80f790da93b818a8270242923a975` |
| `linked_volume.bin` | 131072 | `7e7ddbb796a9ebcc78a33f0e3b7dad7c8fc57df7d348b2265160042ff3a7ac27` |
| `evidence.sqlite` | 159744 | `a1dcb053cbedcb32984d2fc9af90cc937a539cf0f5b7700ae2d70379dbc31725` |
| `flag.txt` | 37 | `44846fe3c81e4cf14f9b173aef3289756f2061bddd30ddc4c89fafb30f53ae16` |

Each recovered SQLite database passes `PRAGMA integrity_check`. These hashes are independently recorded in `verification_report.json`.

## 4. Outer sector volume

### 4.1 Recover logical stripe addresses

The metadata states:

```text
tag = (a * logical_stripe + b) mod 65521
```

Six of the 27 address probes are false. For every pair of probes with different logical addresses, derive a candidate affine mapping:

```text
a = (tag_i - tag_j) * inverse(logical_i - logical_j) mod 65521
b = tag_i - a * logical_i mod 65521
```

Score each candidate against **all** probes rather than trusting a single pair. The unique best model agrees with 21 rows:

```text
a = 52780
b = 49756
logical_stripe = (tag - 49756) * inverse(52780) mod 65521
```

### 4.2 Recover the station evaluation coordinates

The bytes are encoded over **GF(256), reduction polynomial `0x11b`**. This is not integer arithmetic modulo 256 and is not the prime field F257 used later.

For each station, test all 255 nonzero field elements against its supplied powers and select the unique highest-consensus value. Ten of the 96 calibration values are false. The recovered coordinates, in station order 0-11, are:

```text
74,151,226,31,182,248,252,135,75,183,13,222
```

A column of eight logical lane bytes is interpreted as coefficients of a degree-at-most-seven polynomial, **constant coefficient first**. A station stores that polynomial evaluated at its station coordinate.

### 4.3 Undo the physical byte bus

For each exported position, enumerate the possible logical source position and XOR mask. Count agreement across the 45 probes; seven output cells in the calibration are false.

Recovered parameters:

```text
perm = [1, 2, 3, 0, 7, 5, 6, 4]
mask = [208, 167, 12, 40, 155, 51, 157, 84]
```

For an eight-byte word starting at byte offset `start`, physical position `i` is inverted by:

```python
logical[start + perm[i]] = (
    physical[start + i]
    ^ mask[i]
    ^ ((tag * 17 + station * 11 + start + i) & 255)
)
```

For the calibration rows, tag and station are zero. The residual position term is still `i`; forgetting it gives the wrong masks.

### 4.4 Recover coefficient lanes and select the right generation

Verify CRC32 on each **physical** body before undoing the bus. This rejects 180 rows, but CRC is not enough: CRC-valid alternative copies remain. There are nine surviving station coordinates per stripe; only eight independent evaluations are needed.

For each stripe, enumerate eight-station selections and the available copies. Construct the GF(256) Vandermonde matrix with rows:

```text
[1, x, x^2, ..., x^7]
```

Invert it in GF(256), apply it to every byte column, and concatenate the eight resulting 128-byte coefficient lanes. Accept a stripe **only** when its SHA-256 equals `stripe_hash.digest` for that tag. Copy labels are not used as a trust decision.

Sort all 234 restored stripes by the recovered logical index, concatenate, truncate to **238603 compressed bytes**, and decompress with zlib. Verify the `inner_sha256` supplied by `volume`.

The solver stores per-stripe selected stations, copies, attempts and digests in `outer_audit.json`.

## 5. Inner page journal

The first recovered database contains `configuration`, `page_map`, `journal`, and `calibration`. It has 116 logical pages, each 384 bytes long.

Again, infer the affine address mapping by consensus. Nineteen of 25 probes agree:

```text
physical = (12588 * logical + 26115) mod 65521
```

The journal has 580 rows. Its interpretation is explicitly specified:

```text
revision 0, zero parent: restored_page = payload
later revision:         restored_page = parent_restored_page XOR payload
result digest:          SHA256(restored_page)[:12]
```

First reject bad payload CRCs. Then resolve rows only after their parent digest has been restored. Verify every resulting page against its recorded result digest. A high revision number alone is not evidence that a branch is correct.

For each physical page, select the version whose result digest equals the trusted digest in **`page_map`**. In this instance, all committed pages happen to be revision 2, but the algorithm selects by digest, not by that coincidence.

Sort by logical page number, concatenate, truncate to **44473 bytes**, zlib-decompress, and verify `volume_sha256`. This produces the 131072-byte `linked_volume.bin`, which is another intact SQLite database.

## 6. The 32-object linked volume

The database contains one directory record, 32 catalog entries, and 1593 fragment rows. The directory gives the first object ID:

```text
143ddd400d8d4d44a65cf0b6
```

For each object, read its catalog label and JSON card, and query only that object's fragments. Fragment CRC32 is checked before decoding. The catalog card is the specification for that object's transformation.

Every recovered block is exactly 192 bytes:

| Byte range | Meaning |
|---|---|
| `0:4` | ASCII `RBL7` |
| `4:6` | Sequence number, unsigned 16-bit big-endian |
| `6:18` | Next object ID, 12 bytes |
| `18` | Share length |
| `19:19+length` | Share bytes |
| Remaining bytes before CRC | Nonsemantic padding |
| Last 4 bytes | Big-endian CRC32 of all preceding block bytes |

Require sequence numbers 0-31 in order, no repeated IDs, valid frame CRCs, and an all-zero next ID only at the end. Do not concatenate objects in catalog or SQL row order.

### Object decoding order

| Sequence | Catalog label | Recovery method |
|---:|---|---|
| 0 | Double-erasure stripes | Solve the two missing data bytes using XOR parity and weighted GF(256) parity for each stripe. |
| 1 | Escaped frames | Split at 0x7e, undo 0x7d/XOR-0x20 escaping, check length and CRC, then place payloads at their offsets. |
| 2 | Mixed compression journal | Identify zlib, bzip2 or XZ, decompress each fragment and verify its eight-byte SHA-256 prefix. |
| 3 | Rolled word bus | Infer rotation and XOR mask by consensus; undo little-endian storage and rotation. Here rotation=1 and mask=0x9480e321. |
| 4 | Scrambled sector addresses | Infer affine address parameters, invert addresses and sort logically. Here a=63, b=84. |
| 5 | Permuted parity tags | Try logical indices, undo reversal and the position-dependent mask, then use plaintext CRC and known tag constraints to identify placement. |
| 6 | Linked page allocation | Traverse candidate previous/next pointers from the supplied start, reject cycles and inconsistent links, and require a valid final frame. |
| 7 | Torn-byte checks | Model the effect of each missing bit on CRC32 as a GF(2) linear system, repair the bytes and overlay restored strips. |
| 8 | Cyclic transform pages | Invert the Burrows-Wheeler transform using the primary row; verify and remove the unique sentinel. |
| 9 | Torn mirror deltas | XOR each possible delta with its base and choose the one matching the committed page CRC. |
| 10 | Page generation manifest | Choose each page by its SHA-256 leaf digest, not its generation number. |
| 11 | Prime-field coded sectors | Interpolate degree-seven coefficient blocks over F257; recovered coefficients must fit bytes. |
| 12 | Cross-check pages | Use row and column parity equations to restore missing cells of the 8-by-8 pages. |
| 13 | Gray-coded sector bus | Invert Gray-coded addresses and the Gray coding of each byte nibble. |
| 14 | Corrected nibble wire | Infer the seven-bit permutation and polarity, correct Hamming(7,4) syndromes and combine nibbles; 105 codewords are corrected. |
| 15 | Canonical entropy page | Build canonical Huffman codes from the supplied symbol lengths and decode the specified number of bits. |
| 16 | Overlapping torn replicas | Reject six CRC-bad replicas, then overlay the six surviving strips while requiring byte agreement. |
| 17 | Local-clock journal | Infer each channel clock, invert local ticks and concatenate payloads in unique recovered time order. |
| 18 | Escaped run table | Decode literal bytes and the special 0xff escape/run syntax. |
| 19 | Checkpoint patch log | Replay save, restore and XOR commands against a byte array in journal order. |
| 20 | Anonymous overlapping fragments | Search compatible overlaps from the prescribed prefix; the full SHA-256 selects the valid assembly. |
| 21 | Back-reference log | Replay literals and distance/length references, allowing overlapping copies to read newly emitted bytes. |
| 22 | Corrupted field-coded sectors | Use Berlekamp-Welch over F257 with k=8 and five wrong evaluations per stripe; correct 24 stripes. |
| 23 | Physical bus cache | Infer the eight-byte source permutation and XOR masks, then invert each word. |
| 24 | Extension-field read controller | Solve the 4-by-4 affine transformation over GF(256), remove its bias and invert it. |
| 25 | Adaptive dictionary volume | Recover the initial dictionary from reset probes, then decode move-to-front indices. |
| 26 | Detached lanes | Interleave the nine physical lanes, infer the bus permutation/masks and reverse them. |
| 27 | Torn Merkle tree | Test leaf-generation combinations against the supplied Merkle root; the chosen generations are 1,0,0,0,2,2,0. |
| 28 | Circular offset window | Try the allowed leading offsets and keep the 192-byte candidate with the expected CRC; remove five prefix bytes. |
| 29 | Stuffed transition samples | Decode the transition levels, remove stuffed zero bits after runs of five ones, and repack MSB-first bytes. |
| 30 | Overlapped residual strips | Recover C directly, B=(B XOR C) XOR C, and A=(A XOR B) XOR B; concatenate the restored strips. |
| 31 | Periodic export bias | Infer the 13-byte additive bias by majority and subtract it modulo 256 before overlaying the fragments. |

All 32 frames are retained under `blocks/`; their IDs, next pointers, digests, shares and recovered calibration details are in `objects_audit.json`.

XOR the corresponding bytes of the 32 64-byte shares. The result is the following **literal ASCII token**, without a newline:

```text
45d7a76f213668f23547840b8f8f473bd12a51839ba4e7f2dcfa395645d51eb0
```

Although it looks hexadecimal, the next layer explicitly requires its ASCII representation. Decoding it into 32 binary bytes before hashing would be wrong. The directory loosely calls the XOR output a dispatch, but `sealed_evidence.description` clarifies that this value is the archive token. A separate dispatch is recovered inside the unsealed database.

## 7. Unseal the evidence database

Read the original database's `sealed_evidence` row. Its description supplies the nonce, encoding, expected size and expected hash.

```text
nonce = 8d243bbad05aa6d478709a39bc4bda17
key   = SHA256(token_as_ASCII)
```

Generate stream blocks as:

```text
HMAC-SHA256(key, nonce || counter_as_uint32_big_endian)
```

The counter begins at zero. Concatenate and truncate the blocks to the ciphertext length, XOR with the ciphertext, and zlib-decompress. The ciphertext and compressed plaintext have length 123240 bytes; the resulting SQLite database has length 159744 bytes.

Core implementation:

```python
key = hashlib.sha256(token).digest()  # token is the 64-byte ASCII string
nonce = bytes.fromhex(card['nonce'])
stream = b''.join(
    hmac.new(key, nonce + i.to_bytes(4, 'big'), hashlib.sha256).digest()
    for i in range((len(ciphertext) + 31) // 32)
)
compressed = bytes(a ^ b for a, b in zip(ciphertext, stream))
evidence = zlib.decompress(compressed)
assert len(evidence) == card['bytes']
assert hashlib.sha256(evidence).hexdigest() == card['sha256']
```

The expected hash matches `evidence.sqlite` in the checkpoint table. This confirms the token and the linked-object reconstruction as a whole.

## 8. Recover the actual dispatch

The evidence database contains `configuration`, a 40-row `journal`, and a 42-row `archive` table.

Journal row digests are:

```text
SHA256(seq:u16be || revision:u16be || parent_digest_bytes || payload)
```

Only the first 32 hexadecimal characters are stored, corresponding to 16 digest bytes. CRC32 covers the payload only. Validate both checks, then start at the **trusted terminal digest** from the configuration:

```text
acc466b8ade40ec73756d78abbcae21b
```

Follow parent digests backwards to the all-zero parent, reverse the resulting chain, and require consecutive sequence numbers. Forty rows pass the local checks, but only ten belong to the terminal-anchored chain. Concatenate those ten payloads to obtain:

```text
DISPATCH-7F28A63F4593D42F905D8196743FA30CE3D93266E8DAFF88
```

Neither journal state labels nor the greatest revision number establish membership in the genuine chain. The complete selected chain is saved in `dispatch_audit.json`.

## 9. Decode the sequential evidence packages

The configuration declares 20 packages and the domain string `BI`. For package `s`, gather its CRC-valid fragments from `archive`, require all part indices `0..total-1`, and concatenate in part order.

```python
key_material = b'BI' + s.to_bytes(4, 'big') + previous.encode('utf-8')
stream = hashlib.shake_256(key_material).digest(len(ciphertext))
plain = zlib.decompress(bytes(a ^ b for a, b in zip(ciphertext, stream)))
```

For package 1, `previous` is the dispatch recovered above. For every later package:

```python
previous = '\n'.join(record_answers_in_printed_order)
```

Here the Python source uses a newline escape, `"\n"`, representing **one LF byte (0x0a)** between answers. Do not use the two literal characters backslash and `n`; do not add a trailing newline, spaces, CRLF, or a JSON wrapper. The canonical formats in the record specifications are part of the key material.

Packages 1-19 begin with `PLR4`:

```text
magic: PLR4
repeat until end:
    header_length:u32be
    file_count:u32be
    JSON header [header_length bytes]
    repeat file_count times:
        name_length:u16be
        size:u32be
        UTF-8 filename [name_length bytes]
        content [size bytes]
```

The first implementation pitfall here is that different records in the same package can both contain a file named `observations.json`. Keep a separate file dictionary and extraction directory **for each record**, or one puzzle's input will overwrite another's.

The portable solver saves these files under `records/NN/record_00/`, `record_01/`, and so on. It bounds-checks lengths and rejects unsafe paths. It validates zlib end-of-stream and requires a unique successful package candidate. Across the 20 packages, 38 genuine archive fragments are used and four CRC-bad archive rows are rejected.

## 10. All 38 record puzzles, in unlock order

The following specifications are copied from the decoded package headers. The method paragraphs explain the implemented recovery. The canonical answers are the exact strings used in the successful run, not shortened previews. Long code blocks remain single lines so their byte representation is unambiguous.

### Package 01

#### 01A. Phase Mesh

**Recovered specification:**

> A fictional mesh records directed phase differences modulo the listed modulus. Every unordered pair has one difference measurement `phase[b]-phase[a] mod p`. The anchored phase is exact. Hundreds of differences were altered. Infer all node phases jointly with redundant cycle evidence and identify the false records.
> 
> Canonical answer: node phases in supplied node order, decimal comma-separated, then `|` and all altered edge IDs sorted ascending and comma-separated.

**Recovery:** Build both directed forms of each modular phase difference. Fix the supplied anchor, and for each other node vote on its phase using the direct edge and all two-edge paths through intermediate nodes. The modal values form a mutually consistent assignment. Recompute every edge, require exactly the declared 260 faulty readings, and sort their IDs. Also check each node against modal predictions from every other recovered node. The canonical answer contains the 55 phases followed by the bad reading IDs.

**Canonical answer:**

```text
196,256,44,209,172,124,213,33,151,247,39,232,246,144,168,185,173,221,141,192,107,137,193,254,72,142,83,100,92,83,106,215,34,234,193,17,44,186,194,188,132,141,173,92,79,4,121,78,12,4,88,192,112,28,227|E0000,E0005,E0013,E0017,E0018,E0032,E0042,E0045,E0046,E0049,E0053,E0062,E0064,E0078,E0079,E0091,E0103,E0108,E0115,E0122,E0140,E0142,E0147,E0150,E0155,E0165,E0168,E0186,E0197,E0199,E0200,E0202,E0213,E0222,E0224,E0228,E0229,E0231,E0245,E0252,E0254,E0287,E0295,E0298,E0306,E0307,E0309,E0312,E0320,E0328,E0344,E0347,E0348,E0352,E0356,E0361,E0362,E0363,E0365,E0372,E0378,E0379,E0390,E0406,E0417,E0420,E0425,E0426,E0430,E0435,E0436,E0437,E0448,E0451,E0452,E0455,E0467,E0470,E0478,E0481,E0482,E0483,E0485,E0488,E0497,E0498,E0504,E0507,E0509,E0514,E0519,E0521,E0529,E0531,E0532,E0537,E0538,E0544,E0545,E0548,E0549,E0556,E0559,E0566,E0578,E0579,E0581,E0583,E0587,E0589,E0590,E0592,E0597,E0602,E0604,E0611,E0616,E0618,E0655,E0658,E0662,E0664,E0668,E0674,E0685,E0689,E0691,E0705,E0708,E0715,E0729,E0742,E0754,E0755,E0777,E0782,E0783,E0794,E0796,E0800,E0806,E0831,E0840,E0841,E0845,E0854,E0855,E0856,E0863,E0866,E0871,E0874,E0876,E0889,E0894,E0895,E0897,E0900,E0906,E0913,E0916,E0917,E0919,E0949,E0954,E0956,E0960,E0970,E0981,E0983,E0988,E0991,E1001,E1009,E1017,E1018,E1035,E1039,E1040,E1052,E1058,E1064,E1076,E1082,E1083,E1084,E1088,E1091,E1092,E1096,E1100,E1109,E1112,E1118,E1123,E1126,E1129,E1139,E1142,E1145,E1155,E1156,E1167,E1171,E1172,E1176,E1181,E1186,E1196,E1200,E1201,E1205,E1211,E1214,E1217,E1218,E1226,E1234,E1249,E1257,E1260,E1279,E1284,E1294,E1300,E1309,E1310,E1315,E1320,E1324,E1325,E1335,E1348,E1349,E1354,E1362,E1364,E1367,E1369,E1375,E1389,E1391,E1392,E1398,E1401,E1404,E1412,E1415,E1417,E1419,E1443,E1447,E1456,E1462,E1464,E1470,E1473,E1474,E1482,E1484
```

#### 01B. Fragment Pool

**Recovered specification:**

> Each page is frame ID:u32le, fragment index:u8, count:u8, bytes, crc32le over prefix. Frame layout: sequence:u16le, parent digest 12, payload 8, BLAKE2s-96 digest 12 over prior fields, crc32le. Trusted terminal digest. Consecutive frames link from zero digest.
> 
> Canonical answer: ASCII concatenated payload.

**Recovery:** First validate each outer fragment CRC and group fragments by frame ID and part number. Reassemble complete candidates and check their internal CRC plus the 12-byte BLAKE2s digest. Follow the supplied terminal digest through parent links to zero, reverse the chain, and verify consecutive sequence numbers. Concatenate the eight-byte payloads and check the supplied answer SHA-256.

**Canonical answer:**

```text
MZCEAVNKB84GWPL3CHV4M22PHX9XSUCV7QHQZLFPQ4QWCJYR
```

### Package 02

#### 02A. Causal Order

**Recovered specification:**

> A fictional incident register preserves partial precedence constraints and two checksum-like linear positional moments for each of six disjoint four-record groups. Event positions are numbered zero through 23. A group slot_sum is the sum of its four event positions, while weighted is the sum of (1-based alphabetic member rank) times event position. All constraints are exact. The final CRC32 of the comma-separated ordered event IDs is trusted. Reconstruct the unique chronology consistent with all evidence.
> 
> Canonical answer: all 24 event IDs in chronological order, comma-separated.

**Recovery:** Sort the six four-event groups by their slot sums. In this instance each group sum equals the minimum available sum, forcing consecutive blocks of four slots. Enumerate the 24 orders within each block, retain those with the stated weighted moment and internal precedence, then test combinations against all precedence relations. The order CRC32 selects one final order.

**Canonical answer:**

```text
REEUX4AB,CMPZYUG4,4UC64SRG,R6KVLXRF,4R5SHMMX,P8BCY9NQ,ARR2NDL6,FGQA7Z8U,5N2MN3VA,7ESWK3HR,PGYN8URF,LJZCBBJC,KQZSZ87R,YZQ82774,2BCS3CQK,UC5Z3UBL,JB9RFJBT,PNYNU8JE,ZJGJANQB,3RY4TUMF,BNFURVVB,F5EYHMRX,YNVYK86Z,MX5BMS63
```

#### 02B. Twofold Inventory

**Recovered specification:**

> A fictional inventory records two exact integer measurements per object, together with a class label. A surviving audit provides total mass, total flux, and exact count from each of the five classes for the selected shipment. Identify the unique subset matching all constraints.
> 
> Canonical answer: selected object IDs sorted ascending and comma-separated.

**Recovery:** Split the 36 inventory items into two groups of 18. Enumerate each half's subsets while tracking mass, flux, and the five class counts, pruning counts above their targets. Match complementary tuples in a dictionary instead of searching all 2^36 subsets. Verify both large-integer totals and every class count, then sort the selected item IDs.

**Canonical answer:**

```text
M01,M02,M03,M08,M10,M11,M13,M14,M16,M17,M21,M27,M28,M30,M31,M33,M34
```

### Package 03

#### 03A. Scarred Inscription

**Recovered specification:**

> Each damaged inscription had fixed original length and nine anonymous copies. Each copy underwent one substitution and exactly one insertion or deletion. Every original character lies in the alphabet. CRC32 is for the original. Reconstruct originals, concatenate in index order, and require every copy within edit distance two.
> 
> Canonical answer: all original inscriptions concatenated, no separators.

**Recovery:** For each 23-character original, choose an observed copy with one insertion when available. Delete each possible inserted character and enumerate one remaining substitution; the trusted CRC32 sharply filters candidates. Verify the surviving candidate is within edit distance two of every copy, require uniqueness, and concatenate originals by their record indices. The fallback handles a reference copy with one deletion by enumerating the missing character.

**Canonical answer:**

```text
9HZE7K4HL4BZQCBUH8NHK29DKZTBL87CRCBQG64MAAA6K3WKT7MXASDCTX5X7H79P4WBJ9QDHKSBWGLTGNBZUNV7S7TJ3SX9VZEZ8AZ4W57F4LBAPGGJCYFR9G5EG85GSCHM6WMZ3Y8E289YD3HHHMNX7CZFDKYLN68JXCHNLWNS3WAC8LKKJNA6W6TZAEM85EMQRPMQ62U9KSDERKTYMBL3JDV9ZTT7KZDKV7RJ4WFR3MRD92SZQJ887JXDL9EVM7KBC854GSVQG7PWTV3N
```

#### 03B. Lane Permutation

**Recovered specification:**

> The archive traversed eight serial lanes. Each emitted column is a fixed position of the original eight-byte word XOR a fixed single-byte mask. Calibration vectors list original word hex and emitted word hex; four are damaged. Actual lanes were stored separately, in exported-slot order. Reconstruct the original words, discard terminal zero padding after the recorded size, and verify SHA-256.
> 
> Canonical answer: the 48 ASCII bytes at zero-based offset 256 in the reconstructed stream.

**Recovery:** Infer the fixed input permutation and XOR masks by calibration consensus. Interleave the eight detached physical lanes in row order, undo the bus, trim to the declared size and verify the archive SHA-256. Return precisely bytes 256 through 303 as ASCII.

**Canonical answer:**

```text
ISCHJBNR7P5QQCEHXHWH35AFTBAF7GFKZRQJLUDINZXJXN46
```

### Package 04

#### 04A. Perspective Survey

**Recovered specification:**

> One unknown rational homography maps survey coordinates to image coordinates. Its common denominator has constant 101. At most five observations are false. Recover the integer source coordinate in [1,11]² of the unlabelled photograph.
> 
> Canonical answer: x,y.

**Recovery:** Use exact rational arithmetic, not floating point. Enumerate four-control-point subsets, solve the resulting eight homography parameters with denominator constant 101, and retain a model supported by at least 20 of the 25 controls. Test the allowed integer source coordinates against the target photograph, require a unique match, and verify its answer hash.

**Canonical answer:**

```text
6,1
```

#### 04B. Unglossed Register

**Recovered specification:**

> A fictional inscription alphabet uses distinct variable-length strings of two through four letters for each symbol. No string is the prefix of another. No dictionary is supplied, and each training example concatenates three symbols without boundaries. Infer the full dictionary from consistency across compound inscriptions. Decode the long inscription and validate the recovered symbol count and CRC.
> 
> Canonical answer: decoded message followed by `|` and the encoded lexemes in supplied symbol order, comma-separated.

**Recovery:** For each aligned example, enumerate allowed two-to-four-character lexeme segmentations. Repeated symbols must receive the same word, and different words must be prefix-free. Propagate symbol domains across all examples, prune prefix conflicts, and backtrack only when necessary. Verify every training example, decode the long inscription with the recovered prefix-free dictionary, check its symbol count and CRC, then append the lexemes in the specified symbol order.

**Canonical answer:**

```text
K4EWFALMJG6LXMFCDTYFR5NMRH7NKC66FPG3XGFF7UBGUCWN2DWWRZXX5HPC272847J59EN5QNRS3JBNCUZP628XDSUDVQBG432BSDCMTLZ9JT6R6JRBCA7KCSQ6G9A23F2GRQDNELK6|uyn,fh,xw,qsq,uj,sfvr,kxu,fvd,eg,gvyr,kecn,kjh,fgz,wg,gxey,uxq,tgnv,ud,fce,qc,drh,bw,kjsx,uus,ahug,xr,thhw,rds,zfz,kv,fype,tzfg
```

### Package 05

#### 05A. Red Dispatch: Shared Rig

**Recovered specification:**

> Fourteen tasks must be performed by seven fictional crews, exactly two tasks per crew, in chosen order. Every task is executed exactly once. The first task begins at max(job earliest, crew ready + initial travel). Its finishing time is start plus duration. The second task begins at max(second earliest, first finish + ordered transfer time). A task must finish by its latest_finish. Fees are crew/job-specific, and null means forbidden. An equipment-marked task reserves the single shared rig at every integer time in [start,finish); rig reservations may never overlap between crews. Start times follow these earliest-start formulas, with no discretionary waiting. Total cost = both fees + the ordered transfer fee + initial travel time times travel_charge, summed across crews. Minimize cost, breaking ties by the lexicographically smallest ordered-pair vector in crew ID order.
> 
> Canonical answer: `C00:Jxx>Jyy|C01:Jxx>Jyy|...|C06:Jxx>Jyy|total-cost`, without spaces.

**Recovery:** For every crew, precompute feasible ordered pairs of jobs using the exact earliest-start, travel and deadline rules. Represent shared-equipment occupancy as a time-bitmask. Solve a minimum-cost exact cover over crews and jobs, rejecting intersecting equipment masks. Branch on the most constrained crew or uncovered job, use optimistic remaining-cost bounds, memoize dominated states, and apply the specified lexicographic tie-break. The optimum total cost is 8866.

**Canonical answer:**

```text
C00:J00>J07|C01:J03>J10|C02:J11>J12|C03:J08>J13|C04:J01>J06|C05:J02>J05|C06:J04>J09|8866
```

#### 05B. Trellis Echo

**Recovered specification:**

> A fictional convolutional encoder starts each experiment with a zero history of four bits. At each input bit b, it forms five-bit `x=(history<<1)|b`, emits three bits, and retains `x & 15` as the next history. Each emitted channel is the XOR parity of x masked by an unknown nonzero five-bit mask, then XORed with a fixed polarity bit. Known-input calibration examples contain sparse output errors. The main bit stream was encoded by the same unknown masks and polarities, with further sparse errors and four zero tail bits to terminate in state zero. After maximum-likelihood decoding, the last four payload bytes are big-endian CRC32 of the preceding ASCII message.
> 
> Canonical answer: message, `|`, three decimal masks in output channel order comma-separated, `|` three polarity bits without separators.

**Recovery:** For each output bit, enumerate its five-bit parity mask and polarity and minimize training disagreements. Decode the noisy capture using Viterbi dynamic programming over the 16 possible four-bit history states, with the required initial/final states and zero tail. Convert decoded bits to bytes and verify the final big-endian CRC32 before formatting the message and encoder parameters.

**Canonical answer:**

```text
9CZMNECDDYX7U4E3LE22FQYB4JN876K7TFTRYJ3PZMX6GGAM83TSD5KZMLP94XSBUYTCTR8LXZSYN822NY4WXU3VKN|27,17,25|001
```

### Package 06

#### 06A. Fragmented Seating

**Recovered specification:**

> Ten fictional attendees occupy distinct linear slots numbered zero through nine. Each two-person observation is exact: distance = absolute slot difference, before = a strictly earlier than b, parity = absolute difference modulo 2, gap = minimum absolute difference. Reconstruct the unique arrangement.
> 
> Canonical answer: ten attendee IDs from slot zero through nine, comma-separated.

**Recovery:** Treat each attendee's slot as an all-different variable. Backtrack using the supplied exact distance, precedence, difference parity and minimum-gap constraints, pruning impossible placements. Require one full arrangement and emit IDs in slot order.

**Canonical answer:**

```text
U3M26J,E3V776,9YVE2D,GFAANG,6Z7S2G,W8CHDC,H8HSUX,7PHWCZ,52YJ39,NQRNSK
```

#### 06B. Hidden Dendrite

**Recovered specification:**

> A fictional hierarchical branching structure produces an ultrametric dissimilarity between leaf markers: each pair reports the positive height of its most recent common ancestor. All internal merge heights are distinct. The structure is binary. Seven shuffled measurements exist for each pair, including two altered values. Reconstruct the complete hierarchy and establish all internal merge heights. A cluster is represented by the full set of descendant leaf IDs.
> 
> Canonical answer: each internal merge as `height:leaf,leaf,...` with leaf IDs sorted ascending, all merges joined by semicolons in increasing height order.

**Recovery:** Take the modal distance from the seven readings for each leaf pair; five readings are genuine. Process distances in increasing order and merge the corresponding clusters. At each merge, verify that all cross-cluster distances equal that height. The resulting binary hierarchy has 31 internal merges for 32 leaves. Emit sorted descendant sets in increasing merge-height order.

**Canonical answer:**

```text
7:L08,L24;23:L06,L26;36:L11,L29;44:L12,L22;48:L07,L11,L29;58:L03,L18;74:L07,L11,L14,L29;78:L05,L06,L26;82:L09,L21;93:L20,L30;102:L00,L09,L21;111:L00,L08,L09,L21,L24;117:L01,L10;132:L04,L25;141:L01,L10,L16;148:L04,L12,L22,L25;151:L03,L18,L28;155:L05,L06,L20,L26,L30;164:L03,L18,L23,L28;178:L13,L31;193:L02,L13,L31;206:L01,L02,L10,L13,L16,L31;210:L03,L18,L19,L23,L28;222:L00,L03,L08,L09,L18,L19,L21,L23,L24,L28;235:L04,L12,L22,L25,L27;239:L00,L03,L05,L06,L08,L09,L18,L19,L20,L21,L23,L24,L26,L28,L30;242:L04,L12,L17,L22,L25,L27;245:L00,L01,L02,L03,L05,L06,L08,L09,L10,L13,L16,L18,L19,L20,L21,L23,L24,L26,L28,L30,L31;254:L04,L07,L11,L12,L14,L17,L22,L25,L27,L29;265:L00,L01,L02,L03,L05,L06,L08,L09,L10,L13,L15,L16,L18,L19,L20,L21,L23,L24,L26,L28,L30,L31;274:L00,L01,L02,L03,L04,L05,L06,L07,L08,L09,L10,L11,L12,L13,L14,L15,L16,L17,L18,L19,L20,L21,L22,L23,L24,L25,L26,L27,L28,L29,L30,L31
```

### Package 07

#### 07A. Affine Transport

**Recovered specification:**

> Calibration vectors record `(input,output)` for an unknown invertible byte-affine arithmetic function output=(odd_multiplier*input+bias) mod 256. Six calibration records were replaced. The main stream was generated by feeding each original byte XOR the previous encoded byte (or initial feedback at byte zero) into the function. Recover multiplication and bias, invert the causal feedback, and check the archive digest.
> 
> Canonical answer: the 48 ASCII bytes at zero-based offset 256 in the reconstructed stream.

**Recovery:** Enumerate odd gains modulo 256 and choose the gain/bias pair with the required global calibration support. Invert each encoded byte, then undo the feedback XOR using the previous ENCODED byte, not the previous plaintext byte. Check the archive size and SHA-256 and extract the 48 characters at offset 256.

**Canonical answer:**

```text
QFS36G7NXFPLTUBWW5R4UFW5X5URMXPQZYVVODM7PMDPC4BT
```

#### 07B. Composite Register

**Recovered specification:**

> The same unknown invertible affine map over F257 generated all exports. Five probe exports have one erroneous cell. Terminal zero cells are padding.
> 
> Canonical answer: ASCII message.

**Recovery:** Fit the six-output affine map over F257 from candidate sets of seven calibration vectors using a deterministic seeded sample search. Score all output cells, retaining a model with at most the specified five corrupt cells. Remove the bias and solve the invertible six-by-six system for every target block. Remove the specified zero padding and verify the answer hash.

**Canonical answer:**

```text
J6UVBVZG8LSKWXQAJXYWV7P3LRYHZEVD
```

### Package 08

#### 08A. Sheared Codebook

**Recovered specification:**

> A Hamming(7,4) code places even-parity bits at positions 1,2,4 and nibble bits MSB-first at positions 3,5,6,7. A faulty serializer applies an unknown permutation and independent fixed polarity to the seven bits of every codeword. Each calibration sample is `[known_nibble,observed_seven_bits]`; zero or one additional bit may be erroneous. The main capture uses the same serializer, contains up to one further error per word, and is written plane-by-plane in the tagged plane order. Recover calibration from noisy training, restore the seven-bit words, correct and decode. Final four bytes are big-endian CRC32 of the earlier ASCII characters.
> 
> Canonical answer: message, `|` seven zero-based canonical indices in exported bit order comma-separated, `|` seven polarity bits without separators.

**Recovery:** Generate canonical even-parity Hamming(7,4) words for all 16 nibbles. For each exported bit, infer its canonical source position and fixed polarity by noisy-calibration consensus. Restore the tagged bit planes, undo the serializer, correct each codeword using its syndrome, and unpack nibbles MSB-first. Check the payload CRC32 and include the recovered permutation and polarity in the answer.

**Canonical answer:**

```text
BDHCM4LKFNEPZ9LK8YKR36JEAH96WCVHNTFTBU3P7G4Y8BESBZM9LGUFFPNP7ADW7NFK72EUFJ23XDVH4255EGNNYQ992REEEQMYXCQ3UGLD5HVEKN8U7LZ8|3,0,1,5,2,6,4|1101111
```

#### 08B. Binary Lattice

**Recovered specification:**

> A fictional binary encoder maps twenty input bits to twenty output bits using one invertible affine transformation over GF(2). Integer representations are little-endian by bit index. The calibration captures known inputs and outputs, but a sparse set of output bits was corrupted independently. The main capture is fault-free. Infer each output parity mask and constant, then invert the main blocks. Calibration errors are sparse enough for robust consensus.
> 
> Canonical answer: recovered raw input integers as five lowercase hex digits each (including leading zeros), comma-separated in capture order.

**Recovery:** Recover each output's 20-bit parity mask plus bias by solving candidate 21-equation GF(2) systems and testing all 95 traces. Only models within the nine-error bound are retained. To establish uniqueness within that bound, enumerate the nonzero affine calibration codewords using Gray-code updates and verify minimum distance greater than 18. Invert the recovered 20-by-20 map and format each captured input as exactly five lowercase hexadecimal digits.

**Canonical answer:**

```text
b267d,283f3,aa225,85f2b,b919e,05dfc,5e9d2,ac342,9442f,5e059,95ca2,f412c,52109,43715,979c7,3ca23,8a393,87105,1f38a,22499,d025c,db07a,908a6,5548a,806ba,a0712,d6a3e,6b81e,ac09f,434d4,3923b,61d6a,61580,21825,ce22a,53f40,ff76b,bb47f,b7d83,61f7f,1e324,5248c,9bf41,f002f,fbf8c,62ba7,1b86d
```

### Package 09

#### 09A. Archive of Echoes: Broken Directory

**Recovered specification:**

> The archive directory was lost, leaving anonymous binary block fragments from two format revisions. Both headers are eight bytes. Revision A layout is little-endian `parent_tag:u8, ordinal:u8, payload_length:u16, plaintext_crc32:u32`; revision B layout is big-endian `plaintext_crc32:u32, ordinal:u8, parent_tag:u8, payload_length:u16`. No header identifies the revision. The stored payload is XOR-whitened with the single byte `(parent_tag XOR (ordinal*29)) & 255`. Undo whitening, then interpret A's pairs as count,value and B's as value,count; zero counts are invalid. Expand runs, then undo bytewise XOR-delta coding (each delta XOR previous plaintext byte, initially zero). Only internally valid CRC32 blocks qualify. Ordinal is the genuine block position modulo 8. The parent tag is the low byte of the previous genuine block's CRC32; the first parent tag is zero. Some checksum-valid alternatives deliberately collide in that low byte. Use the trusted terminal CRC, block count and full archive SHA-256 on the card to identify the genuine chain.
> 
> Canonical answer: all genuine plaintext blocks concatenated in order.

**Recovery:** Try both documented binary header/run layouts for every anonymous fragment, undo whitening and differential run encoding, and keep only length- and CRC-valid plaintext blocks. Use the modulo-eight ordinal and parent CRC low byte to build possible paths. Backward reachability from the terminal CRC prunes dead ends; only 512 terminal-compatible chains remain in this instance. The full archive SHA-256 selects the unique correct 29-block reconstruction.

**Canonical answer:**

```text
UWN5FZ7BKA5UWFACZRH2XPB4X4Y9W27WASFPR7G23R9DHTEMB977WSV9QCZNZ7BCKFMN7CE2Q9VNF8DHVZB7ERHJHNG2TQKGRB6BGX97PSRUZDSL99KMGW4AKE5MXQ3YBXZJWFFJNTU2SV5NE8GJ5B7Z944AELPDK6VE5D92KEXQ86VJFNZHPAJH873JHCUS25NBTMHM25LX6NSD29EKTZRWECA6NQXKDLVABJ62NX96T7D9UH73F4792UK7K3UEUB7TS7E3XDE6GF8G98U84HC742BPN8EPSHEXZVTATM9FSUUCU9BGJFPPKTEV5FAVGJXH696S964GGQ4DMVZMPGDRQGSUHGA9VVTWAAAX7Y6AH8Z7M7GEUVYRZZKMSQ4HEGFXBVWWPT2CAW935WQ5PR5P2R3HGFDKCV6EL7TR5B6PY9YMTCVPVPBG5M6YHD32NAC97QGS6V4C922AXZWZDF5YKT2EKLFUCFK3MUDZAPMZSHBWQ39WZL9YUBL9QDR4WJZZDDQ2TEAHLFMZRUBAH76UNPYQ6BP9JTJMBVD43456E95D6BUZM6386D2ACP4ETYKVVU32PS2UQEQATV8KNWSA563AGK6Z9AV26N7NB8UQXPF8BNYEHMF2YFTECX7ABHMMUFAWF57XXCXST9XTWPQMJ2ZF4Y8WAGRD9W7L2FAXVCR7QVGB7FYJU65CHXXYHLR98C6W654RUK72KG63JJMQV7M6299XDFNA8Q7VSGCZA5LMLELLJBVWXR9UXLRABLEJ67MUTU95A2CG9AAEG4W5J2EGPDTWEP3G4FP7C567P22G87RNYFJCAY4MWJY94458K3KZBEC782898MP24ZXSDLLCRUP4HVZTXBT89JDKPPN2AKKPSGYNMZME2BFUN6K7DTUCLSCPP9MHHN5TLTW87LA8ABPM3243PEQHLQ7PESN2UB2XXAZSZN6CY6S77932W8HD84XMCPAC9Z3HCMHCYQKQK9CC
```

#### 09B. Factory Interlock

**Recovered specification:**

> Five fictional jobs have three ordered operations `[machine,duration]`. Each machine performs one at a time. Build a dispatch sequence by selecting a job's next operation, scheduling it at max(job ready,machine ready), and updating both to completion. Every operation must appear. Minimize makespan, then select lexicographically smallest full dispatch sequence of job indices.
> 
> Canonical answer: minimum makespan, `|`, fifteen zero-based job indices comma-separated.

**Recovery:** Enumerate legal next-job dispatch choices while tracking each job's next operation, job-ready times and machine-ready times. Schedule each operation at its earliest possible time. Memoize equivalent states and prune with both job and machine remaining-work lower bounds. Visit choices in lexicographic order and retain the first dispatch among equal optima. The minimum makespan is 29.

**Canonical answer:**

```text
29|0,0,1,2,3,1,3,4,2,0,2,3,4,1,4
```

### Package 10

#### 10A. Directory Rollback

**Recovered specification:**

> Replay exact ordered journal transactions on the initial synthetic directory. A checkpoint snapshots all names and data; rollback restores that snapshot; rename moves the data; xor alters seven bytes at the stated zero-based offset.
> 
> Canonical answer: target file lowercase hex.

**Recovery:** Sort the operation journal by sequence number. Replay checkpoints as immutable file-content snapshots, rollbacks as snapshot copies, renames as dictionary moves, and XOR patches at their declared offsets. Read the named target from the final state, hex-encode it in lowercase and verify the SHA-256 of that canonical text.

**Canonical answer:**

```text
b051a7519e9fff918052148df145f579c3ce6ca44813bd54aedf1279d2a88a47e8c24395675747dd156327659cee0d7e
```

#### 10B. Redundant Delta Log

**Recovered specification:**

> Rows are sequence, XOR key, starting previous byte, eight stored bytes, plaintext CRC32. Each stored byte is plaintext XOR previous plaintext byte XOR key. Five replicas exist per sequence, each may contain up to two altered stored bytes.
> 
> Canonical answer: ASCII concatenated sequence order.

**Recovery:** Group the five replicas of each eight-byte block. Enumerate zero, one or two potentially wrong positions in one reference replica. The effect of a stored-bit change on CRC32 of the differential-decoded plaintext is affine, so solve the corresponding at-most-16-variable GF(2) correction system. Re-encode each candidate under every replica's parameters and require at most two differing stored bytes per replica, the same plaintext CRC, and a unique answer. Finally verify the concatenated answer SHA-256.

**Canonical answer:**

```text
VKP6B5B8LP44CM924SQBFMZY3C9BLYGXVCVASMCQAUC6AP8Q
```

### Package 11

#### 11A. Circular Bloom: Repeated Islands

**Recovered specification:**

> The fictional circular molecule contains repeated islands longer than a short read. Each genuine length-17 sliding window contributes six short reads, in arbitrary strand orientations, plus one single-substitution error read. Reverse complement maps A↔T, C↔G and reverses order. The unique oriented anchor fixes rotation and strand. Short-read counts reveal multiplicity, but repeats leave multiple possible circular assemblies. Each paired record gives two oriented reads and the forward start-to-start distance along the molecule; a pair may have been reverse-complemented and its two reads swapped as a unit. Recover a circular sequence of the indicated length consistent with trusted short-read multiplicities and all paired reads. An occasional substitution error may coincide with another read sequence; use the nominal depth to infer multiplicity by nearest integer, discarding zero-copy reads.
> 
> Canonical answer: the complete uppercase circular sequence from the anchor, without repeating the anchor at the end.

**Recovery:** Canonicalize each length-17 read with its reverse complement, divide its frequency by nominal depth six and round to the nearest integer. This retains 649 distinct canonical k-mers with total multiplicity 742. Build the bidirected de Bruijn graph and select the oriented component reachable from the unique anchor. Only four vertices branch; enumerate the 5040 combinations of multiset exit orders and retain complete Eulerian circular assemblies. For every paired record, accept either its given orientation or the swapped reverse-complement orientation at the stated start distance. Exactly one anchored sequence satisfies all seven bridges; verify its complete k-mer multiplicity again.

**Canonical answer:**

```text
GTTGCCATCATCCCATGCATGGCGCTCGAACCCCTAGCTAGCAGCGCAAGACGCGAACGTACGTTTGGCTCGGTTAAAATAGTAGTTCGATCTACAGACGCAGGTGCTGAAAGTGCGTCGACAAGCTTTTCGATATTATGGTGAGTCACGCCTCCTGGGGCGAACCTGTAGGGAGATTACCTAAATAGTAGTTCGATCTACAGACGCAGGTGCACGAGGGCCGACACCATTTTGAGGGAAGAAACTGTAACTCTGTTATTTCGGAGGCCAGCACTGTGCCCTTCTCGCAAATAGTAGTTCGATCTACAGACGCAGGTGTCAAGCCAGATTCTCTCGATTAGCGGGTGTACTCAATACTCTGTAGCTTATACCACAGTCCGGAGCTATCGTACTGAAATAGTAGTTCGATCTACAGACGCAGGTGCTGGCAGTTCTGCGTTCACCTTCCTGAAGTTTGGCTTAGAGACTGTCCTGGCGTGCACCGGTATTGGATCTGATGCAAATAGTAGTTCGATCTACAGACGCAGGTGGCAAGAAGAGCCACGAAAGTGACAAACCACTCTGTGGCGGATCGAACACATGTTGGTGGGCAGATACTAATTACAAAAATAGTAGTTCGATCTACAGACGCAGGTGAATATCTCGAGATGGTACCGATTGTCCGACGTCAAGGGTGTCAGTACATGCCCGGAAGGCCGTGTGCCCGAATGCGAAATAGTAGTTCGATCTACAGACGCAGGTG
```

#### 11B. Sequence Alignment

**Recovered specification:**

> Align two fictional telemetry symbol sequences. Operation M aligns the next symbol of each (cost substitution[a][b]), D consumes only the next first symbol (cost deletion[a]), and I consumes only the next second symbol (cost insertion[b]). Consume both entire sequences in order. Minimize cost, then lexicographically minimize the operation string.
> 
> Canonical answer: optimum cost, `|`, the full operation string of D,I,M.

**Recovery:** Compute suffix dynamic programming costs for every pair of remaining sequence positions. The transitions are deletion, insertion and match/substitution with the supplied symbol-specific costs. Reconstruct an optimal path by trying operations in lexical order D, I, M and keeping only transitions that preserve the optimum. This yields cost 125 and the lexicographically smallest optimum operation string.

**Canonical answer:**

```text
125|MMMIMMMMIMMMMMMMMMIMMMMMMMMMMMMMDMIMMMDMMMMDMIMMIIMMMMMMMMMMMMIMMMMMMMMIMMMMDMMMMMMMMDIMIMMMMMMDMIMMMMMMMM
```

### Package 12

#### 12A. Drifted Public Clocks

**Recovered specification:**

> Each channel clock is an unknown integer quadratic in UTC tick, with positive leading coefficient. Some tie points are false. Each target local tick has a unique nonnegative reference tick below 100000.
> 
> Canonical answer: reference ticks in target order comma-separated.

**Recovery:** Group tie points by clock channel. Interpolate integer quadratic candidates from every three-point subset using exact fractions, require a positive leading coefficient, and select the uniquely best consensus polynomial. For each target local tick, solve the quadratic with an exact integer square root. Require a unique integral root in the allowed nonnegative range and verify the answer hash.

**Canonical answer:**

```text
35413,69040,43023,66353,64316,6271,74949,60979,71967
```

#### 12B. Residue Chronicle

**Recovered specification:**

> A fictional modular clock bank records the same nonnegative integer below 2^150. Each prime channel reports `(gain*integer+bias) mod p` with its own nonzero gain and bias. Two calibration test vectors per channel are damaged. Five main capture channels are also false. Recover all calibrations, reconstruct the integer from consistent residues within its bit bound and verify SHA-256 of its 19-byte big-endian representation.
> 
> Canonical answer: decimal recovered integer, `|`, the five corrupt capture channel IDs sorted ascending comma-separated.

**Recovery:** For each of 24 prime channels, infer its nonzero affine gain and bias by consensus across the 13 tests, allowing the two declared bad test vectors. Invert every main reading to a residue. Compute the combined CRT solution X modulo the product P of all channel primes. Enumerate the 42504 ways to omit five channels: for omitted-prime product Q, test X modulo P/Q against the 150-bit bound and the SHA-256 of its 19-byte big-endian encoding. Verify exactly five disagreements and report their sorted channel IDs.

**Canonical answer:**

```text
643622390476253383756005151695247376838947753|C00,C04,C10,C15,C22
```

### Package 13

#### 13A. Differential Stream

**Recovered specification:**

> The archival transport used independently stored binary frames. Header layout (big-endian) is sequence:u16, previous plaintext CRC32:u32, payload length:u16, plaintext CRC32:u32. The first previous CRC is zero. Each stored byte is plaintext byte XOR the previous plaintext byte (initially zero per frame), XOR `(parent_crc XOR sequence*41)&255`. Discard corrupted replicas using stated lengths and CRCs; require consecutive sequence and parent links, then verify terminal CRC and archive digest.
> 
> Canonical answer: the 48 ASCII bytes at zero-based offset 256 in the reconstructed stream.

**Recovery:** Parse candidate frame headers, reject length mismatches, undo the sequence/parent-dependent mask and previous-plaintext differential coding, and verify each plaintext CRC. Traverse consecutive sequence numbers with matching parent CRC links from parent zero. Require the terminal CRC, total size and full archive SHA-256, then extract the 48 ASCII bytes at offset 256.

**Canonical answer:**

```text
LTGCMIYGRQSAEOT6TYDKSPXAI3ZA2O6JDOEJNZ4LXP45W3XQ
```

#### 13B. Adjacent Powers

**Recovered specification:**

> The permutation is a single cycle of 43 labels. Probe columns are input,p^k(input),p^(k+1)(input) for fixed unknown k. Targets are one-step images.
> 
> Canonical answer: preimages in order comma-separated.

**Recovery:** A probe directly supplies the adjacent pair p^k(input), p^(k+1)(input), so the latter is the one-step permutation image of the former. Build all 43 images, check that they form one full cycle, and verify a common exponent shift k across the original inputs. Invert the permutation for the target images and verify the answer hash. There is no need to brute-force all permutations.

**Canonical answer:**

```text
1,25,5,16,29,10,2,11,15,1,19,27,4,28,39,40,9,38,41,18,26,12,18
```

### Package 14

#### 14A. Sable Grammar: Fractured Dialects

**Recovered specification:**

> A fictional language has three surface words per utterance. Word order can change with tense. The shared grammatical system uses distinct subject/object affixes, noun-number affixes and verb-tense affixes. Stems have variable lengths. Some plurals have irregular stems. Corpus glosses list `[subject, subject-number, verb, object, object-number, tense]`; a question mark is a missing lexical gloss. Number values are `one` or `many`. Recover the segmentation, align roles across tenses, and interpret the 32 new utterances. Every query contains at least one surface form absent from the training corpus; the necessary stem must be inferred from the other grammatical role. No outside language knowledge is needed.
> 
> Canonical answer: each six-field gloss joined by hyphens in the specified field order, with complete glosses joined by `|` in query order, lowercase.

**Recovery:** For each tense, enumerate the six possible subject/object/verb position orders and keep the one giving conflict-free known gloss mappings. Infer the shared subject/object prefixes (qu and za) and the tense suffixes (past ak, present um, future es). Merge noun forms across both grammatical roles and verb stems across tenses, ignoring missing lexical glosses. This lets a new surface form be interpreted from its counterpart in the other role, including irregular plural forms. Decode each query with exactly one grammatical interpretation and emit all 32 six-field glosses.

**Canonical answer:**

```text
moon-many-guards-seed-many-future|oak-one-follows-dawn-one-past|stone-one-carries-salt-many-past|moon-one-calls-oak-many-present|seed-one-guards-copper-one-past|stone-one-carries-ash-many-past|ember-many-follows-copper-one-past|moon-one-guards-river-many-past|oak-one-forges-wind-many-present|moss-many-follows-wolf-one-future|moon-one-sees-wolf-many-past|stone-many-trades-thorn-one-present|moss-many-guards-frost-many-present|moon-one-carries-wolf-many-past|thorn-one-guards-seed-many-future|moss-many-guards-wolf-one-present|wolf-one-marks-seed-many-future|salt-one-opens-iron-one-present|oak-one-guards-dawn-one-present|thorn-many-follows-ash-one-present|copper-one-calls-stone-many-future|dawn-many-hides-cloud-many-future|river-many-hides-ember-one-future|moon-one-guards-thorn-many-present|river-many-opens-wind-one-present|moss-many-trades-wolf-many-present|iron-one-sees-copper-one-past|frost-many-hides-wind-many-future|glass-many-forges-wind-one-past|thorn-many-calls-wind-many-future|thorn-many-forges-river-one-past|stone-one-opens-salt-one-past
```

#### 14B. Numbered Shares

**Recovered specification:**

> Position fields are x²+17x+9 and x³+3x mod p for x in [1,100]. The third is a degree-11 polynomial, with nine altered observations.
> 
> Canonical answer: constant-first coefficients comma-separated.

**Recovery:** Map each anonymous pair of position fields back to its unique x in 1..100. Correct the degree-11 polynomial over F65537 using Berlekamp-Welch with nine errors: solve Q(x_i)=y_i E(x_i), where E is monic of degree nine and deg(Q)<21. Divide Q by E, require zero remainder, verify exactly nine wrong observations and check the canonical coefficient-string hash.

**Canonical answer:**

```text
50992,27170,5897,15465,9533,12800,44708,57101,63314,62443,61313,6743
```

### Package 15

#### 15A. Carved Record Trail

**Recovered specification:**

> Scan records: marker 9d5352, sequence:u16be, nonce:4 bytes, parent:16 bytes, payload length:u8, payload, digest:16 bytes, crc32be. Digest is first 16 bytes of SHA256 of sequence through payload. CRC covers sequence through digest. Trusted terminal digest and zero initial parent.
> 
> Canonical answer: ASCII concatenated true payload.

**Recovery:** Scan the binary image for marker 9d5352, parse the stated variable-length records, and check both the truncated SHA-256 digest and CRC32 over their different covered regions. Start from the trusted terminal digest, walk parents to zero, and enforce consecutive sequence numbers after reversal. Concatenate true payloads and verify the answer SHA-256.

**Canonical answer:**

```text
URXSWD7RCA63RX245V64D67EDZ57V73AED69FZND7VLWAKLG
```

#### 15B. Anonymous Erasure Rows

**Recovered specification:**

> Each six-cell block is evaluated as a polynomial over F257 at nine distinct x values. Export lanes have an unknown permutation of those x values; calibration labels are printed. Exactly two lane values are erased per stripe.
> 
> Canonical answer: ASCII coefficient blocks in stripe order.

**Recovery:** Use lane_calibration to associate every exported lane with its F257 evaluation coordinate. Group surviving packets by stripe and solve the overdetermined degree-five polynomial system from the seven available evaluations. Verify all surviving evaluations, concatenate the six constant-first coefficient bytes per stripe, and check the answer hash.

**Canonical answer:**

```text
7TC2DS7XC7PVRYMWBLS5VVHWV5ZSNWLJ9YG2JPBN3EX6HX2P
```

### Package 16

#### 16A. Masked Parity Volume

**Recovered specification:**

> Each original row has six data bytes and bytewise XOR of those six as seventh byte. Export bus reorders the seven bytes and XORs each with a fixed mask. Five calibrations have one bad byte and exactly one exported value per target row is erased.
> 
> Canonical answer: ASCII data bytes in order.

**Recovery:** Infer the seven-byte bus permutation and masks by consensus, verifying the five false calibration cells. Restore known target positions to logical order. Since XOR of all seven logical bytes is zero, the single missing byte equals XOR of the other six. Concatenate only the six data bytes from each row and verify SHA-256.

**Canonical answer:**

```text
5HSEJKKY7EM4MXWT9TNQ5TERHXTV3PQG94AYBRAE6JHNE6J4
```

#### 16B. Drift Register

**Recovered specification:**

> Seven fictional recorder clocks implement `raw=gain*t+bias+floor(t/period)`, where t is the integer physical timestamp. The calibration includes five wrong readings per device; all event readings are genuine. Recover each clock's independent parameters and reconstruct the globally ordered event IDs. All event times are distinct.
> 
> Canonical answer: event IDs sorted by recovered physical time, comma-separated, `|`, calibrations in device order formatted `device:gain,bias,period` joined by semicolons.

**Recovery:** For each of the seven devices, enumerate allowed gains and periods. The correct bias is the modal value of raw - gain*t - floor(t/period); require support from all but five calibration rows and enforce the bias bounds. Invert each event near raw/(gain+1/period), check the exact equation, and require distinct recovered times. Sort event IDs by those times and append the seven independently recovered parameter triples.

**Canonical answer:**

```text
ZTFQMWWM8,WFRHK73L6,GSZVNQTN5,5Y6GUASSZ,43AWA98M6,MPXAFNNLT,WLHL9V2FU,SSRGHWAY9,SHHHU94SX,VCBKJ2BX5,HFNFE7BR9,564AMZXBV,SRYEUVSLX,2D32YYDNX,AYS3BLS8N,D4MUKDKLH,HTQF6KNTN,KW9UYQAAE,N4PA2STLK,KRN9R86CC,8S5AKX5NQ,FPA9HMM5K,RZLJFUGNK,H25XH28RR,TH39YQGCX,TTGE4FS58,URLT4AU4E,NTCJPQDJ6,7A7WJS8E4,A2J7SN493,N4GVZ4PWY,HG83DX8U8,7TS3BPR34,EKAXVHUR6,RNBUTEQQN,6ENSLQT5Y,LS73Z3JTQ,JYDKHXE37,G7XE2P3DY,QV9CC3GER,PUULMZWTK,C69SSG6Y8,E3NHRQQEZ,4KYP68FPU,FE6ZJHBHR,MF6NU5UTZ,9UV5K8KWN,XG7GCNQFL,E47VFV3KT,WHUD7TUVR,DHQJ829P4,LJSJ7RHDH,ESRNHHBQN,TSXA4X92S,QSRJW4SFL,4THNSNBNU,ATJQFDTXJ,YM35B8LTY,76YZY2HRH,HAMJ72C78,HGD2HREDR,PN5WTWVAG,DF8VUAEDQ,3TZ3G8FMZ,22Z88AG9A,9CJDHPX83,Y9299XQ5Y,3CRCZPSQ6,3MYKCCZYA,P8YMV8PJT,MFHZ6V2H3,QMR5FCCZQ,DT95VRLPT,8YBZL6B8D,EJXCEP87Z,8LWYXPXUM,XPRM5JX8Y,K38RAPRC6,TFFBWABYD,H92B8GXJR,X3QNT6G4Q,CCD5WVSL3,MHFXBGFDH,BNFVUTCUR,TNUNFVMWX,7A4FH3VBM,ETT64GENY,MH6TUV98U,QZTJVQHZ2,KQELEDLL7,R7KNBB4S9,7KCXH2EQ4,GA2Q9X5KN,AP6ZXV2YP,Q3KCW7V68,ZDLSXSMEP,WAL6UAT79,RWRK4Y57Y,9G7WD549R,MF7TWTYD7|D00:3,-247,7;D01:5,72,9;D02:2,-520,9;D03:2,-19,9;D04:3,-405,8;D05:5,770,9;D06:2,766,6
```

### Package 17

#### 17A. Rational Refraction

**Recovered specification:**

> A fictional optical channel emits a rational function over the indicated prime: numerator divided by a monic denominator. Degrees are exact, and none of the given evaluation points is a denominator root. Twelve outputs were altered. Recover the rational function and the altered evaluation points. Denominator leading coefficient is normalized to 1.
> 
> Canonical answer: numerator coefficients constant-first comma-separated, `|`, denominator coefficients likewise including monic 1, `|`, corrupted x values in numeric ascending comma-separated order.

**Recovery:** Use the rational analogue of Berlekamp-Welch. With 12 errors, solve for Q=A*E of degree at most 17 and monic R=B*E of degree 16, satisfying Q(x_i)=y_i R(x_i). Compute the polynomial GCD over F65537 to remove the degree-12 error locator. Divide to obtain the exact degree-five numerator and monic degree-four denominator, ensure no evaluation point is a denominator root, and identify precisely 12 bad x values.

**Canonical answer:**

```text
25479,48468,3099,51154,17108,24003|54520,19645,21412,51317,1|9077,14438,14557,21831,26277,34512,43263,45915,51765,59640,60538,61442
```

#### 17B. Sealed Cargo

**Recovered specification:**

> Pack fifteen fictional cargo items into identical containers of given capacity. Incompatible item pairs cannot share a container. Minimize container count, then sort the zero-based item indices inside each container, sort container vectors lexicographically, and select the lexicographically smallest complete vector.
> 
> Canonical answer: minimum count, `|`, comma-separated item indices in each container, containers separated by semicolons.

**Recovery:** Enumerate feasible item subsets whose weight is within capacity and which contain no incompatible pair. Use memoized set-partition dynamic programming, always putting the smallest remaining item into the next container; this orders container vectors canonically. Compare solutions first by container count and then by the full tuple of sorted item vectors. The minimum is six containers. The leading singleton container in the answer is a consequence of the lexical tie-break, not a packing error.

**Canonical answer:**

```text
6|0;1,2;3,4,7;5,13;6,9,10,12;8,11,14
```

### Package 18

#### 18A. Unwritten Parities

**Recovered specification:**

> A damaged binary detector image has sixty-three missing cells. Each parity observation lists the row-major cell indices participating in its XOR. Every listed parity and known cell is trusted. Reconstruct the unique full 13-by-13 image and validate the CRC32 of its row-major ASCII binary digits.
> 
> Canonical answer: 169 binary digits in row-major order, no separators.

**Recovery:** Move all known cell contributions to the right-hand side of each XOR equation. Solve the resulting GF(2) system for the 63 missing cells with full-rank Gaussian elimination. Reinsert them in row-major order, verify every parity observation, and check the CRC32 of the 169 ASCII digits.

**Canonical answer:**

```text
0011011111010111110000111111110010100001111100010001101101001101101100101100101111110111110010110001010110010111001110011111010100010101101011011101010110011101001100110
```

#### 18B. Textile Codec

**Recovered specification:**

> The textile codec applied a cyclic Burrows–Wheeler transform to each block but lost the primary row index. It then encoded the transformed bytes using move-to-front with an unknown initial permutation of printable ASCII, and runs as unsigned count,index bytes (zero counts invalid). Four witness observations exist per starting MTF index, at least three correct. Each anonymous file begins with big-endian plaintext CRC32:u32, uncompressed size:u16 and previous genuine block CRC low byte:u8. Remaining bytes are the run stream. Each authentic plaintext is two decimal chunk-index characters, a vertical bar, and 66 message characters. Detect damaged replicas, infer initial MTF table, recover primary rows through block CRCs and check parent tags and whole archive hash.
> 
> Canonical answer: concatenated 16 message chunks, no header prefixes or separators.

**Recovery:** Infer every starting move-to-front table entry by the three-of-four witness majority and verify it is a permutation of printable ASCII. Expand count/index runs and decode each index with the current MTF table. Reconstruct the inverse cyclic BWT table and test every possible primary row against the plaintext CRC, two-digit chunk prefix and length. Assemble candidate chunks by index and parent CRC low byte from zero. Require the terminal CRC and complete message SHA-256; concatenate the 16 66-character chunks without their headers.

**Canonical answer:**

```text
3BWG443CPP4SU36T2JR93S2VX2VQXSAGTV784RU9VAGU3ZJ6QW57H6BEWRDB4VUT4BLJ7NVA9SRXYDKTVD6TVPGTYKETYB6A3GW58FPNSWZCJFH2J8EMTMVH653FSM3XXRRRFTCQAQ4TFBP4GTTX5R7645Y8KQTSZWL6MMNZU4JZBVH5TBDNM8CX4V5G34NLLJ5ZUB9KGCMUV8ECNZHZSMVVUUJ765PGKUCREJZRVJB9CDNTLQ8W35AEKCCFBP9CXWZS489ABUF95QTJCMRR84WCQPMLNJ4Z96RULXBLRQ9BZSGGWZZHR8PGHFRWSVU2S89QXXK6JMC5UM5A57JEB2ZDGB4F8X6CMHCAZKRSX3XZD3D8DB5MAGNAQACRUH35GKC353WHKQXS6MH49DSH5S8MD9X3KZ29VU3C45LMEURD4Z444QWZ9HXQTH5FHCH6BRPR2D3CH9M8RSCHTGRTB3SCM5K3UFWLDE9KHDVSJRZSQRBKFC2EDNW8EKSYT9ZJY4CL8LT8T9LDUD2J3NCNUD6HSDXYGTDKY28UJ4ZQM9UNT7ECKC3T8FN6YJPF2Z3UCJB6WTFQQD8SGJU5C3QEV8AL5BAK8B2SS7QNRHGDS7HETU95KTCR3FR5JPGKAHQW4GAF4W6FYQK3T45BGLDB4TFHJD8F88RDLMM6CUMFHVR2BA5C8B22KT95GDJU65LSWM7BL4QTSJHXJA54V8PF4MC9BYUK8KVTMAXF6KWRYMGRU5RQ8J66RAYBHKZDKW8JKCZKGGQ5FN3HN3W4AHTV64PHKJGXEY68AZGL445UUQ4P3SFD8VK5UQTWK68662JXC2DEWRN6Q2JJKZDC5M96V7USCATA763TN66YBXAGX5DEKDKLD57A8TDBW5LNY5UZUBRGT49R7RX8GVPC3ZCZMHZZ5UXKL7MAMBZN64HFZMRTBVEL4AKBFDPWTXRQVQGSMNA8RH9VHGRM3NRWL9MWD7XQVSUL2247YJBKDC6299AEZBAHSHMXMJEZ9FRRS2SQWVSXYWYR9YAS6EBBPW3XN24QJ3MRSB37
```

### Package 19

#### 19A. Fractional Press

**Recovered specification:**

> A fictional compressor recursively subdivides the half-open interval [0,1) into adjacent subintervals in alphabet order, proportional to supplied positive weights. Each next symbol selects its own subinterval. The final tag is the exact rational integer represented by tag_hex divided by 2^denominator_power, strictly inside the encoded interval. Recover the specified number of characters and validate CRC32. Avoid precision loss.
> 
> Canonical answer: full decoded message.

**Recovery:** Represent the tag exactly as Fraction(int(tag_hex,16), 2^denominator_power). At every symbol, scale the fractional position by total weight, find its half-open cumulative-weight subinterval, and renormalize within that interval. Decode all 96 symbols, keep exact rational arithmetic throughout, and verify CRC32. Floating-point arithmetic loses the precision needed for this record.

**Canonical answer:**

```text
FMBUHW8M9D2XS38XUM9YYW8H2H8D44J9KQXH8TANL23R7K5QAHFBNJGKXH4MFGJPZD9BPZSU3SMKFP4FY5S99XPNAS7G975Q
```

#### 19B. Stripe Morgue

**Recovered specification:**

> A fictional rack stored independent polynomial-coded stripes over the specified prime. Shards have a ten-byte ASCII grouping tag, a one-byte evaluation coordinate, and twenty big-endian unsigned 16-bit residues. Record filenames are shard IDs. One evaluation coordinate per group is missing and two surviving shards per group contain different residues in every column. Recovered polynomial coefficients in each group are eight rows of twenty bytes, constant first; concatenate rows. Frame contains zero-based logical chunk index, one-byte length, that many ASCII characters, big-endian CRC32 of index+length+characters, then zero padding. Restore all chunks in logical order and identify corrupt surviving shard IDs.
> 
> Canonical answer: all chunk text concatenated, `|`, bad shard IDs sorted ascending and comma-separated.

**Recovery:** Group the 96 surviving shards by their ten-byte tag, yielding eight groups. For each of 20 columns, use Berlekamp-Welch over F257 with k=8 and two wrong surviving evaluations. Require the same two bad shard IDs across all columns of a group. Transpose the restored coefficient columns into eight rows, decode the chunk index and length, verify the frame CRC and zero padding, and concatenate chunks by logical index. Append all 16 corrupt surviving shard IDs in sorted order.

**Canonical answer:**

```text
YNYCR2UEHTFE3U99FD5HCXYSRLA7RYVVBCXCCSUS7K8N9FJ4W63SU48Z5JN2V8MGVVNNEV4EM5PFGGRCBHLZ23QD3YJFD56RC9H5YU6342TZUXURMHPUQQ6HA3NDY5UGR2CEJX4GGUX8BX7SWZT5QNAH59UHE8MJHN2BR3HNQFWEBM4MSKXX6RM5MQQGX27HETAX4HGQST77BN5VU74S4PPULZDA8KFJUVMCLVTF7WJE75BKWJ7MDXHMHQ4HJ5M85HRNTM9MWWHQGDZT9NLC4LYPHCLVY77ADKARQW3ME8FASW9FLW593NLLEPTD7WHXDRZ4SVT8QXZ69VWZ36LELR9RHSGSWXWFR6LF8WVLUYH8K8PE8QCDFUZQU5Z4Q9Y5CZ6PG64ZT2GQL38FWRJDEL8A2S4GRFHTWRLRTY2AC32Z4FW4HDQBK2BJRP3USGC4ZZN7W4GQNQWHZERXKZX45XERQ5F3VQ6E5JG37DKBWY4DEM3VV4LSHVZKXHZL52LK34MTVV43LCXX3XZWFXSHM8EAKPM4FP7APQBSWL3TQDXSECPDD575K5LBKFWSF4RKGAJTXSQRF7LNW5SGKFQVJQRA4TP45Z2JHB9PPFYUD8Z5V69KTDVV7SWYQHQUA7P4EHMDAVH9WWUNUNH7TJTFVWCSUBXWHW4C99PPJLDXPRD29VLBKSRYJUA9RHYPPQTBGML8Q2BB5JXKPY6ZYWGEKWDPUWUE94SZB45CPHW3CK3W9L43RHYJK7FER5LMM26MAL27HAKRX5M7GC696ASNM874B4LRBTM2UWPWKWM9RV2UEL8LWER7N2AWQZP68C5XE2P2SUU2E45W3B4E3N6BF36Y66ELEKDDCCBDH37Z5D83FHJVHK5RFFAYVYUR9FLPRHQCLFX4S3WTKBK88X92DXX682JPLXG68KT7QN399KG864GQP2WQ67LWPJ7DJP6YX89FEHBWNGX9N7DC3A5ER5577LJKGMSUHYFJA7MC9WMF94YC9HPU53RQ3G83RKZMPCW38SV27HMH69PHDTYQ87455VPEDDBA786TB3KPJ36ECEGS32NV3R7MRRXTK463V524L47PQV6JNZULLE3ZAC7XNBFUXVTX|2UUTYQNZY,3HSQY2QG5,4Y2PY6UBF,52Y6QEHPR,69G3RQCEN,6Q3ZCKYT7,8E2G3ZJ24,ATGSHZLME,BKFABYY33,CUD7KT4AE,LQK7RJ8ZE,PTNF52GLR,Q2GGDR7Q5,S9M7N2BKE,TZ997VAD7,ZLRKTDJDA
```

## 11. The reusable error-correction core

Several unrelated-looking records use the same algebra. For a polynomial P of degree less than k and e bad evaluations, choose a monic error locator E of degree e and solve:

```text
Q(x_i) = y_i * E(x_i)
degree(Q) < k + e
E(x) = e_0 + e_1*x + ... + e_(e-1)*x^(e-1) + x^e
```

Each sample becomes a linear equation in the coefficients of Q and the non-leading coefficients of E. Solve the overdetermined system in the **specified field**, divide Q by E, require zero remainder, and verify every original observation. The actual implementation also checks the number of mismatches and that recovered byte coefficients are in 0..255 when required.

This appears in the linked object's corrupted F257 sectors, the numbered F65537 shares, and the final shard rack. The rational-function puzzle uses Q=A*E and R=B*E, then removes their common error-locator factor with a polynomial GCD.

The CRC repair routines use a different linear system. For a fixed byte length, XORing a chosen input bit changes CRC32 by a predictable 32-bit delta. Compute one delta column per unknown bit; solve their XOR combination against expected_crc XOR baseline_crc. Always recheck the complete restored CRC and the other record constraints afterward.

## 12. Final package and independent verification

The two answers from package 19, joined by one LF byte and no trailing LF, have this UTF-8 SHA-256:

```text
5c8c5d50f02802043ab03ed813b46f9e572b14f1ab51001d7f8e2c864dd5c967
```

Package 20 has one genuine part and one CRC-bad alternative. The selected ciphertext is 45 bytes with SHA-256:

```text
a3d7133d839c509146fc1529844b7eb6d9c3d7dc661dd41a21fd935d66523da5
```

Apply the same SHAKE256/XOR/zlib transport with sequence **20**. The result is exactly:

```text
BYPASS_CTF{c1nd3r5_c4nn07_8ury_7ru7h}
```

This final check can be repeated independently after the complete solver has run:

```python
import hashlib
import json
import pathlib
import sqlite3
import zlib

root = pathlib.Path('recovered')
answers = json.loads((root / 'evidence_answers.json').read_text())
assert answers[-1]['sequence'] == 19
previous = '\n'.join(answers[-1]['answers'])
assert hashlib.sha256(previous.encode()).hexdigest() == (
    '5c8c5d50f02802043ab03ed813b46f9e572b14f1ab51001d7f8e2c864dd5c967'
)
con = sqlite3.connect((root / 'evidence.sqlite').resolve().as_uri() + '?mode=ro', uri=True)
rows = con.execute(
    'SELECT part,total,payload,crc FROM archive WHERE sequence=20 ORDER BY part'
).fetchall()
valid = [(part,total,body) for part,total,body,check in rows
         if zlib.crc32(body) & 0xffffffff == check]
assert len(valid) == 1 and valid[0][:2] == (0, 1)
cipher = valid[0][2]
assert hashlib.sha256(cipher).hexdigest() == (
    'a3d7133d839c509146fc1529844b7eb6d9c3d7dc661dd41a21fd935d66523da5'
)
stream = hashlib.shake_256(b'BI' + (20).to_bytes(4, 'big') + previous.encode()).digest(len(cipher))
plain = zlib.decompress(bytes(a ^ b for a, b in zip(cipher, stream)))
assert hashlib.sha256(plain).hexdigest() == (
    '44846fe3c81e4cf14f9b173aef3289756f2061bddd30ddc4c89fafb30f53ae16'
)
print(plain.decode('ascii'))
```

The code above is only a final-stage verifier. The full script below performs **all** preceding recovery steps from the original input.

## 13. Important pitfalls

| Mistake | Why it fails |
|---|---|
| Treating the story as evidence that the SQLite file itself is corrupt | The container is intact; the encoded logical records are damaged and ambiguous. |
| Trusting CRC-valid sectors or journal rows as the true revision | Deliberate decoys also have valid CRCs. Use committed digests, parent links and full-archive checks. |
| Keeping only the greatest revision/generation | Correctness is committed by `page_map`, per-page hashes, Merkle roots or trusted chain terminals. |
| Mixing GF(256), integers modulo 256, F257 and F65537 | These are different arithmetic systems and are explicitly used in different layers. |
| Forgetting the byte-offset term in the outer bus calibration | Calibration still includes the position term even when tag and station are zero. |
| Concatenating SQL rows in incidental database order | Logical indices, recovered times, part numbers or next-object links determine the order. |
| Hex-decoding the 64-character archive token | The seal hashes literal ASCII text. |
| Using the archive token as the evidence dispatch | The actual dispatch comes from a second trusted journal chain inside `evidence.sqlite`. |
| Overwriting repeated filenames across records | Many puzzle pairs both contain `observations.json`; keep separate per-record directories. |
| Adding a newline after the joined answers | It changes the SHAKE256 key material and prevents the next package from decompressing. |
| Ignoring a canonical-answer tie-break | Some puzzles require a lexical minimum in addition to an optimum cost. |
| Using floating-point approximations for the arithmetic coder or survey | Exact fractions are needed to preserve the stated constraints and tag precision. |
| Stopping after the first meaningful-looking string | The token and dispatch are intermediate values; the flag is the direct plaintext of package 20. |

## 14. Evidence and audit outputs

| Output | What it proves or records |
|---|---|
| `verification_report.json` | Input identity, SQLite integrity results, sizes/hashes, counts and final flag |
| `outer_audit.json` | Address/bus calibration and selected copies for all 234 stripes |
| `journal_audit.json` | The committed generation restored for all 116 logical pages |
| `objects_audit.json` | All 32 object IDs, links, frame CRCs, decoded shares and parameters |
| `sealed_card.json` | Original seal specification, nonce and target digest |
| `dispatch_audit.json` | The terminal-anchored ten-row journal chain |
| `package_audit.json` | Selected archive rows and ciphertext/plaintext hashes for all 20 packages |
| `evidence_answers.json` | The exact 38 canonical answers and the joined key material for each following package |
| `blocks/` | The 32 reconstructed RBL7 frames |
| `records/` | Every decoded package, its original specifications, and its per-record input files |
| `solver.log` | Fresh end-to-end execution trace |
| `flag.txt` | The exact 37-byte final plaintext, with no trailing newline |

The bundle's `MANIFEST.sha256` covers its files other than the manifest itself. The standalone solver's SHA-256 is printed below; it is identical to the source in the final code block.

```text
c4fdb92e8e55967408feb518f5f39d4b37afa98890c106cf2ade929fd09f4e04  solve_boston_ash.py
```

## 15. Complete executable Python solver

Save the following code as `solve_boston_ash.py`. No helper modules or answer cache are required.

```python
#!/usr/bin/env python3
"""Boston Ash Archive: complete, offline, standard-library-only CTF solver.

Usage:
    python3 solve_boston_ash.py Boston_Ash_Archive.sqlite --out recovered

Requires Python 3.10 or newer (tested on CPython 3.13.5).
Input databases are opened read-only. Use an empty output directory.
Do not run with -O: assertions are part of the integrity verification.
No flag, archive token, dispatch, or record answer is hardcoded.
All transformations are inferred from the supplied challenge records.
"""
import argparse
import base64
import bz2
import collections
import contextlib
import csv
import functools
import hashlib
import hmac
import io
import itertools
import json
import lzma
import math
import os
import pathlib
import re
import sqlite3
import struct
import sys
import time
import zlib


def read_only(source):
    """Open a SQLite path without creating or modifying its backing file."""
    source = pathlib.Path(source).resolve()
    con = sqlite3.connect(source.as_uri() + '?mode=ro', uri=True)
    con.execute('PRAGMA query_only=ON')
    con.execute('PRAGMA trusted_schema=OFF')
    return con


def inspect_database(path):
    with contextlib.closing(read_only(path)) as con:
        integrity = con.execute('PRAGMA integrity_check').fetchall()
        assert integrity == [('ok',)], (str(path), integrity)
        tables = {}
        for (name,) in con.execute("SELECT name FROM sqlite_master WHERE type='table'"):
            quoted = '"' + name.replace('"', '""') + '"'
            tables[name] = con.execute('SELECT COUNT(*) FROM ' + quoted).fetchone()[0]
        page_size = con.execute('PRAGMA page_size').fetchone()[0]
        page_count = con.execute('PRAGMA page_count').fetchone()[0]
        freelist = con.execute('PRAGMA freelist_count').fetchone()[0]
    data = pathlib.Path(path).read_bytes()
    return {'bytes': len(data), 'sha256': hashlib.sha256(data).hexdigest(),
            'integrity_check': 'ok', 'page_size': page_size,
            'page_count': page_count, 'freelist_count': freelist, 'tables': tables}


# ---------------------------------------------------------------------------
# Shared arithmetic, integrity checks, and 32 linked-object decoders.
# GF(256) here uses polynomial 0x11b; it is NOT arithmetic modulo 256.
# ---------------------------------------------------------------------------
def crc(data):
    return zlib.crc32(data) & 0xffffffff


def sha(data):
    return hashlib.sha256(data).digest()


def xor(a, b):
    assert len(a) == len(b)
    return bytes(x ^ y for x, y in zip(a, b))


def gf_mul(a, b):
    out = 0
    while b:
        if b & 1:
            out ^= a
        a <<= 1
        if a & 256:
            a ^= 0x11b
        b >>= 1
    return out


MUL = [bytes(gf_mul(a, b) for b in range(256)) for a in range(256)]


def gf_pow(a, n):
    out = 1
    while n:
        if n & 1:
            out = MUL[out][a]
        a = MUL[a][a]
        n >>= 1
    return out


def solve_gf(A, y):
    """Solve a full-column-rank, possibly overdetermined GF(256) system."""
    n = len(A[0])
    rows = [list(a) + [b] for a, b in zip(A, y)]
    rank = 0
    pivots = []
    for col in range(n):
        pivot = next((r for r in range(rank, len(rows)) if rows[r][col]), None)
        if pivot is None:
            continue
        rows[rank], rows[pivot] = rows[pivot], rows[rank]
        tab = MUL[gf_pow(rows[rank][col], 254)]
        rows[rank] = [tab[v] for v in rows[rank]]
        for r in range(len(rows)):
            if r != rank and rows[r][col]:
                tab = MUL[rows[r][col]]
                rows[r] = [u ^ tab[v] for u, v in zip(rows[r], rows[rank])]
        pivots.append(col)
        rank += 1
    assert rank == n, 'underdetermined GF(256) system'
    assert all(any(r[:n]) or not r[n] for r in rows), 'inconsistent GF(256) system'
    out = [0] * n
    for r, col in enumerate(pivots):
        out[col] = rows[r][-1]
    return out


def solve_prime(A, y, p=257):
    n = len(A[0])
    rows = [[v % p for v in a] + [b % p] for a, b in zip(A, y)]
    rank = 0
    pivots = []
    for col in range(n):
        pivot = next((r for r in range(rank, len(rows)) if rows[r][col]), None)
        if pivot is None:
            continue
        rows[rank], rows[pivot] = rows[pivot], rows[rank]
        inv = pow(rows[rank][col], -1, p)
        rows[rank] = [v * inv % p for v in rows[rank]]
        for r in range(len(rows)):
            if r != rank and rows[r][col]:
                scale = rows[r][col]
                rows[r] = [(u - scale * v) % p for u, v in zip(rows[r], rows[rank])]
        pivots.append(col)
        rank += 1
    assert rank == n, 'underdetermined prime-field system'
    assert all(any(r[:n]) or not r[n] for r in rows), 'inconsistent prime-field system'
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
    ranked = sorted((sum((a * x + b) % p == v for x, v in probes), a, b)
                    for a, b in models)
    assert len(ranked) == 1 or ranked[-1][0] > ranked[-2][0]
    score, a, b = ranked[-1]
    return a, b, score


def infer_byte_bus(probes):
    probes = [(bytes.fromhex(a), bytes.fromhex(b)) for a, b in probes]
    width = len(probes[0][0])
    perm, mask = [], []
    for i in range(width):
        candidates = []
        for j in range(width):
            candidates.extend((n, j, m) for m, n in
                              collections.Counter(b[i] ^ a[j] for a, b in probes).items())
        candidates.sort()
        assert candidates[-1][0] > candidates[-2][0]
        _, j, m = candidates[-1]
        perm.append(j)
        mask.append(m)
    assert sorted(perm) == list(range(width))
    return perm, mask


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


def concat(rows):
    return b''.join(r[2] for r in sorted(rows))


def overlay(parts, length):
    out = [None] * length
    for offset, data in parts:
        assert 0 <= offset and offset + len(data) <= length
        for i, value in enumerate(data, offset):
            assert out[i] in (None, value), 'overlapping bytes disagree'
            out[i] = value
    assert None not in out, 'missing output bytes'
    return bytes(out)


def frame_ok(data):
    return len(data) == 192 and data[:4] == b'RBL7' and crc(data[:-4]) == int.from_bytes(data[-4:], 'big')


def repair_crc_gaps(damaged, gaps, expected):
    """CRC32 is affine for fixed-length inputs; solve the missing bits over GF(2)."""
    base = bytearray(damaged)
    for offset in gaps:
        base[offset] = 0
    base_crc = crc(base)
    basis = {}
    variables = [(offset, bit) for offset in gaps for bit in range(8)]
    for index, (offset, bit) in enumerate(variables):
        test = bytearray(base)
        test[offset] ^= 1 << bit
        value = crc(test) ^ base_crc
        selection = 1 << index
        while value:
            pivot = value.bit_length() - 1
            if pivot in basis:
                old, old_selection = basis[pivot]
                value ^= old
                selection ^= old_selection
            else:
                basis[pivot] = (value, selection)
                break
        assert value, 'CRC gaps are not uniquely determined'
    target = expected ^ base_crc
    solution = 0
    while target:
        pivot = target.bit_length() - 1
        assert pivot in basis, 'unrecoverable CRC gaps'
        value, selection = basis[pivot]
        target ^= value
        solution ^= selection
    for index, (offset, bit) in enumerate(variables):
        if solution >> index & 1:
            base[offset] ^= 1 << bit
    assert crc(base) == expected
    return bytes(base)


def merkle_root(leaves):
    layer = list(leaves)
    while len(layer) > 1:
        if len(layer) % 2:
            layer.append(layer[-1])
        layer = [sha(layer[i] + layer[i + 1]) for i in range(0, len(layer), 2)]
    return layer[0]


def gray_inverse(value):
    out = 0
    while value:
        out ^= value
        value >>= 1
    return out


def bw_decode(samples, k=8, errors=5, p=257):
    """Berlekamp-Welch: Q(x_i)=y_i E(x_i), with monic degree-errors E."""
    A, rhs = [], []
    for x, y in samples:
        A.append([pow(x, j, p) for j in range(k + errors)] +
                 [(-y * pow(x, j, p)) % p for j in range(errors)])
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
    mismatches = sum(sum(c * pow(x, j, p) for j, c in enumerate(quotient)) % p != y
                     for x, y in samples)
    assert mismatches == errors
    assert all(0 <= x <= 255 for x in quotient)
    return bytes(quotient)


def decode_object(label, card, rows, details):
    length = card.get('length', 192)
    by_slot = groups(rows)

    if label == 'Double-erasure stripes':
        width = card['width']
        out = bytearray()
        for slot, rr in by_slot.items():
            parts = {r[1]: r[2][0] for r in rr}
            missing = [j for j in range(width) if j not in parts]
            assert len(missing) == 2
            u, v = missing
            P, Q = parts[width], parts[width + 1]
            for j in range(width):
                if j in parts:
                    P ^= parts[j]
                    Q ^= MUL[j + 1][parts[j]]
            # A+B=P; (u+1)A+(v+1)B=Q in characteristic two.
            A = MUL[Q ^ MUL[v + 1][P]][gf_pow((u + 1) ^ (v + 1), 254)]
            parts[u], parts[v] = A, P ^ A
            out.extend(parts[j] for j in range(width))
        return bytes(out[:length])

    if label == 'Mixed compression journal':
        out = bytearray()
        for _, _, body, _, _ in rows:
            expected, data = body[:8], body[8:]
            if data.startswith(b'\xfd7zXZ\x00'):
                plain = lzma.decompress(data)
            elif data.startswith(b'BZh'):
                plain = bz2.decompress(data)
            else:
                plain = zlib.decompress(data)
            assert sha(plain)[:8] == expected
            out.extend(plain)
        return bytes(out)

    if label == 'Circular offset window':
        raw = concat(rows)
        candidates = [raw[n:] for n in range(5, 21)
                      if len(raw[n:]) == length and crc(raw[n:]) == card['expected_crc']]
        assert len(candidates) == 1
        details['removed_prefix_bytes'] = len(raw) - length
        return candidates[0]

    if label == 'Torn-byte checks':
        parts = []
        for offset, _, body, _, _ in rows:
            count = body[0]
            gaps = list(body[1:1 + count])
            expected = int.from_bytes(body[1 + count:5 + count], 'big')
            parts.append((offset, repair_crc_gaps(body[5 + count:], gaps, expected)))
        return overlay(parts, length)

    if label == 'Rolled word bus':
        def rol(value, r):
            return ((value << r) | (value >> ((32 - r) % 32))) & 0xffffffff
        ranked = []
        for r in range(32):
            ranked.extend((n, r, mask) for mask, n in
                          collections.Counter(rol(a, r) ^ b for a, b in card['probes']).items())
        ranked.sort()
        assert ranked[-1][0] > ranked[-2][0]
        score, r, mask = ranked[-1]
        details.update(rotate_left=r, xor_mask=hex(mask), calibration_matches=score)
        return b''.join(rol(int.from_bytes(body, 'little') ^ mask, (32 - r) % 32).to_bytes(4, 'big')
                        for _, _, body, _, _ in rows)

    if label == 'Extension-field read controller':
        probes = [(bytes.fromhex(a), bytes.fromhex(b)) for a, b in card['probes']]
        coeff = [solve_gf([list(a) + [1] for a, b in probes], [b[i] for a, b in probes])
                 for i in range(4)]
        A = [r[:4] for r in coeff]
        bias = [r[4] for r in coeff]
        details.update(matrix=A, bias=bias)
        return b''.join(bytes(solve_gf(A, [v ^ m for v, m in zip(body, bias)]))
                        for _, _, body, _, _ in rows)

    if label == 'Cyclic transform pages':
        out = bytearray()
        for _, _, body, _, _ in rows:
            sentinel, primary, last = body[0], body[1], body[2:]
            table = [b''] * len(last)
            for _ in last:
                table = sorted(bytes([last[i]]) + table[i] for i in range(len(last)))
            text = table[primary]
            assert text[-1] == sentinel and text.count(bytes([sentinel])) == 1
            out.extend(text[:-1])
        return bytes(out)

    if label == 'Detached lanes':
        perm, mask = infer_byte_bus(card['samples'])
        lanes = {r[0]: r[2] for r in rows}
        interleaved = bytes(lanes[i][j] for j in range(len(lanes[0])) for i in range(len(lanes)))
        details.update(perm=perm, mask=mask)
        return undo_byte_bus(interleaved, perm, mask)[:length]

    if label == 'Page generation manifest':
        out = bytearray()
        selected = []
        for index, expected in enumerate(card['leaf_sha256']):
            matches = [r for r in by_slot[index] if sha(r[2]).hex() == expected]
            assert len(matches) == 1
            out.extend(matches[0][2])
            selected.append(matches[0][1])
        details['selected_generations'] = selected
        return bytes(out)

    if label == 'Escaped run table':
        raw, out, i = concat(rows), bytearray(), 0
        while i < len(raw):
            value = raw[i]
            i += 1
            if value != 255:
                out.append(value)
                continue
            count = raw[i]
            i += 1
            if not count:
                out.append(255)
            else:
                out.extend(bytes([raw[i]]) * count)
                i += 1
        return bytes(out)

    if label == 'Anonymous overlapping fragments':
        overlap = card['overlap']
        windows = [r[2] for r in rows]
        target = card['full_sha256']
        prefix = bytes.fromhex(card['first_prefix'])
        def dfs(data, used):
            if len(data) == length:
                return data if sha(data).hex() == target else None
            for i, window in enumerate(windows):
                if i in used or len(window) <= overlap:
                    continue
                if data[-overlap:] != window[:overlap]:
                    continue
                extended = data + window[overlap:]
                if len(extended) <= length:
                    found = dfs(extended, used | {i})
                    if found is not None:
                        return found
            return None
        for i, window in enumerate(windows):
            if window.startswith(prefix):
                found = dfs(window, {i})
                if found is not None:
                    return found
        raise ValueError('no valid overlapping-window path')

    if label == 'Corrected nibble wire':
        perm, masks = [], []
        for i in range(7):
            possible = [(j, m) for j in range(7) for m in range(2)
                        if all(((b >> i) & 1) == (((a >> j) & 1) ^ m)
                               for a, b in card['calibration'])]
            assert len(possible) == 1
            j, m = possible[0]
            perm.append(j)
            masks.append(m)
        assert sorted(perm) == list(range(7))
        nibbles, repaired = [], 0
        for physical in concat(rows):
            logical = 0
            for i in range(7):
                logical |= (((physical >> i) & 1) ^ masks[i]) << perm[i]
            syndrome = 0
            for pos in range(1, 8):
                if logical >> (pos - 1) & 1:
                    syndrome ^= pos
            if syndrome:
                logical ^= 1 << (syndrome - 1)
                repaired += 1
            value = 0
            for pos in (3, 5, 6, 7):
                value = (value << 1) | ((logical >> (pos - 1)) & 1)
            nibbles.append(value)
        details.update(bit_perm=perm, bit_mask=masks, corrected_words=repaired)
        return bytes((nibbles[i] << 4) | nibbles[i + 1] for i in range(0, len(nibbles), 2))

    if label == 'Overlapped residual strips':
        out = bytearray()
        for slot, rr in by_slot.items():
            parts = {r[1]: r[2] for r in rr}
            C = parts[2]
            B = xor(parts[1], C)
            A = xor(parts[0], B)
            out.extend(A + B + C)
        return bytes(out[:length])

    if label == 'Scrambled sector addresses':
        p = card['modulus']
        a, b, score = infer_affine(card['probes'], p)
        details.update(a=a, b=b, matches=score)
        logical = sorted((((slot - b) * pow(a, -1, p)) % p, body)
                         for slot, _, body, _, _ in rows)
        assert [x for x, _ in logical] == list(range(len(logical)))
        return b''.join(body for _, body in logical)

    if label == 'Prime-field coded sectors':
        out = bytearray()
        for slot, rr in by_slot.items():
            samples = [(r[1], int.from_bytes(r[2], 'big')) for r in rr]
            co = solve_prime([[pow(x, j, 257) for j in range(8)] for x, y in samples],
                             [y for x, y in samples])
            out.extend(bytes(co))
        return bytes(out)

    if label == 'Escaped frames':
        parts, rejected = [], 0
        for candidate in concat(rows).split(b'\x7e'):
            decoded, i = bytearray(), 0
            while i < len(candidate):
                value = candidate[i]
                i += 1
                if value == 0x7d:
                    if i == len(candidate):
                        decoded = bytearray()
                        break
                    value = candidate[i] ^ 0x20
                    i += 1
                decoded.append(value)
            if len(decoded) < 7 or len(decoded) != decoded[2] + 7 or crc(decoded[:-4]) != int.from_bytes(decoded[-4:], 'big'):
                if candidate:
                    rejected += 1
                continue
            parts.append((int.from_bytes(decoded[:2], 'big'), bytes(decoded[3:-4])))
        details.update(valid_frames=len(parts), rejected_frames_or_junk=rejected)
        return overlay(parts, length)

    if label == 'Linked page allocation':
        def dfs(current, previous, visited, data):
            if current == 0:
                return data if frame_ok(data) else None
            if current in visited or len(data) > length:
                return None
            for row in by_slot.get(current, []):
                body = row[2]
                prev, nxt, size = struct.unpack('>IIH', body[:10])
                if prev != previous or len(body[10:]) != size:
                    continue
                found = dfs(nxt, current, visited | {current}, data + body[10:])
                if found is not None:
                    return found
            return None
        result = dfs(card['start'], 0, set(), b'')
        assert result is not None
        return result

    if label == 'Torn Merkle tree':
        options = [[(r[1], r[2], sha(r[2])) for r in rr] for rr in by_slot.values()]
        for choice in itertools.product(*options):
            if merkle_root([r[2] for r in choice]).hex() == card['root']:
                details['selected_generations'] = [r[0] for r in choice]
                return b''.join(r[1] for r in choice)
        raise ValueError('no combination matches Merkle root')

    if label == 'Local-clock journal':
        p = card['p']
        models = {}
        for channel in by_slot:
            probes = [(u, v) for ch, u, v in card['probes'] if ch == channel]
            models[channel] = infer_affine(probes, p, range(2, 30))
        ordered = []
        for channel, tick, body, _, _ in rows:
            a, b, _ = models[channel]
            utc = (tick - b) * pow(a, -1, p) % p
            assert 10000 <= utc < 20000
            ordered.append((utc, body))
        assert len({t for t, _ in ordered}) == len(ordered)
        details['clock_models'] = models
        return b''.join(body for _, body in sorted(ordered))

    if label == 'Stuffed transition samples':
        last, ones, bits, removed = card['initial'], 0, [], 0
        for level in concat(rows):
            assert level in (0, 1)
            bit = int(level == last)
            last = level
            if ones == 5:
                assert bit == 0
                ones = 0
                removed += 1
                continue
            bits.append(bit)
            ones = ones + 1 if bit else 0
        assert len(bits) % 8 == 0
        details['stuffed_bits_removed'] = removed
        return bytes(sum(bits[i + j] << (7 - j) for j in range(8))
                     for i in range(0, len(bits), 8))

    if label == 'Gray-coded sector bus':
        ordered = sorted((gray_inverse(slot), body) for slot, _, body, _, _ in rows)
        assert [slot for slot, _ in ordered] == list(range(len(ordered)))
        return bytes((gray_inverse(v >> 4) << 4) | gray_inverse(v & 15)
                     for _, body in ordered for v in body)

    if label == 'Physical bus cache':
        perm, mask = infer_byte_bus(card['calibration'])
        details.update(perm=perm, mask=mask)
        return undo_byte_bus(concat(rows), perm, mask)

    if label == 'Back-reference log':
        raw, out, i = concat(rows), bytearray(), 0
        while i < len(raw):
            tag = raw[i]
            i += 1
            if tag == 0:
                out.append(raw[i])
                i += 1
            elif tag == 1:
                distance, size = raw[i:i + 2]
                i += 2
                assert 0 < distance <= len(out)
                for _ in range(size):
                    out.append(out[-distance])
            else:
                raise ValueError('invalid back-reference token')
        return bytes(out)

    if label == 'Checkpoint patch log':
        state, saved = bytearray.fromhex(card['initial']), {}
        for _, _, body, _, _ in rows:
            command = json.loads(body)
            if command[0] == 'save':
                saved[command[1]] = bytes(state)
            elif command[0] == 'restore':
                state = bytearray(saved[command[1]])
            elif command[0] == 'xor':
                offset, delta = command[1], bytes.fromhex(command[2])
                assert 0 <= offset and offset + len(delta) <= len(state)
                for j, value in enumerate(delta, offset):
                    state[j] ^= value
            else:
                raise ValueError('unknown journal command')
        return bytes(state)

    if label == 'Overlapping torn replicas':
        return overlay([(slot, body) for slot, _, body, _, _ in rows], length)

    if label == 'Periodic export bias':
        probes = [(bytes.fromhex(a), bytes.fromhex(b)) for a, b in card['probes']]
        bias = []
        for j in range(13):
            counts = collections.Counter((b[i] - a[i]) % 256 for a, b in probes
                                         for i in range(j, len(a), 13))
            ranked = counts.most_common()
            assert len(ranked) == 1 or ranked[0][1] > ranked[1][1]
            bias.append(ranked[0][0])
        details['bias'] = bias
        return overlay([(slot, bytes((v - bias[i % 13]) % 256 for i, v in enumerate(body)))
                        for slot, _, body, _, _ in rows], length)

    if label == 'Canonical entropy page':
        table, value, previous = {}, 0, 0
        for symbol, width in sorted(card['lengths'], key=lambda v: (v[1], v[0])):
            value <<= width - previous
            table[(width, value)] = symbol
            value += 1
            previous = width
        raw, out, value, width = concat(rows), bytearray(), 0, 0
        for i in range(card['bits']):
            value = (value << 1) | ((raw[i // 8] >> (7 - i % 8)) & 1)
            width += 1
            if (width, value) in table:
                out.append(table[(width, value)])
                value, width = 0, 0
        assert width == 0
        return bytes(out)

    if label == 'Corrupted field-coded sectors':
        details.update(stripes=len(by_slot), corrected_evaluations=5 * len(by_slot))
        return b''.join(bw_decode([(r[1], int.from_bytes(r[2], 'big')) for r in rr])
                        for rr in by_slot.values())

    if label == 'Torn mirror deltas':
        out = bytearray()
        selected = []
        for slot, expected in enumerate(card['page_crc']):
            parts = {r[1]: r[2] for r in by_slot[slot]}
            candidates = [(part, xor(parts[0], patch)) for part, patch in parts.items() if part != 0]
            matches = [(part, body) for part, body in candidates if crc(body) == expected]
            assert len(matches) == 1
            selected.append(matches[0][0])
            out.extend(matches[0][1])
        details['selected_patches'] = selected
        return bytes(out)

    if label == 'Adaptive dictionary volume':
        dictionary = [None] * 256
        for symbol, index in card['reset_probes']:
            dictionary[index] = symbol
        assert sorted(dictionary) == list(range(256))
        out = bytearray()
        for index in concat(rows):
            symbol = dictionary.pop(index)
            out.append(symbol)
            dictionary.insert(0, symbol)
        return bytes(out)

    if label == 'Cross-check pages':
        out = bytearray()
        for slot, rr in by_slot.items():
            parts = {r[1]: r[2] for r in rr}
            for y in range(8):
                missing = [x for x in range(8) if y * 8 + x not in parts]
                assert len(missing) == 1
                value = parts[64][y]
                for x in range(8):
                    if y * 8 + x in parts:
                        value ^= parts[y * 8 + x][0]
                parts[y * 8 + missing[0]] = bytes([value])
            for x in range(8):
                value = 0
                for y in range(8):
                    value ^= parts[y * 8 + x][0]
                assert value == parts[65][x]
            out.extend(parts[j][0] for j in range(64))
        return bytes(out)

    if label == 'Permuted parity tags':
        known = dict(card['partial_index'])
        out = bytearray()
        used, mapping = set(), {}
        for logical in range((length + card['width'] - 1) // card['width']):
            matches = []
            for physical, _, body, _, original_crc in rows:
                if physical in used or logical in known and physical != known[logical]:
                    continue
                plain = bytes(v ^ ((logical * 17 + j * 3) & 255)
                              for j, v in enumerate(body[::-1]))
                if crc(plain) == original_crc:
                    matches.append((physical, plain))
            assert len(matches) == 1
            physical, plain = matches[0]
            used.add(physical)
            mapping[logical] = physical
            out.extend(plain)
        details['mapping'] = mapping
        return bytes(out)

    raise ValueError('Unknown object decoder: ' + label)


def recover_objects(source, outdir):
    con = read_only(source)
    directory = json.loads(con.execute("SELECT value FROM directory WHERE key='volume'").fetchone()[0])
    oid = directory['entry']
    seen, shares, audit = set(), [], []
    blocks = outdir / 'blocks'
    blocks.mkdir(exist_ok=True)
    for sequence in range(directory['objects']):
        assert oid not in seen and oid != '0' * 24
        seen.add(oid)
        label, card_text = con.execute('SELECT label,card FROM catalog WHERE oid=?', (oid,)).fetchone()
        card = json.loads(card_text)
        rows = list(con.execute('SELECT slot,part,body,crc,aux FROM fragments WHERE oid=? ORDER BY slot,part', (oid,)))
        valid_rows = [r for r in rows if crc(r[2]) == r[3]]
        details = {'sequence': sequence, 'oid': oid, 'label': label, 'rows': len(rows),
                   'valid_rows': len(valid_rows)}
        block = decode_object(label, card, valid_rows, details)
        assert frame_ok(block), ('invalid restored frame', sequence, oid, label, len(block), block[:24].hex())
        assert int.from_bytes(block[4:6], 'big') == sequence
        next_oid = block[6:18].hex()
        share_length = block[18]
        assert 19 + share_length <= len(block) - 4
        share = block[19:19 + share_length]
        shares.append(share)
        details.update(next_oid=next_oid, sha256=sha(block).hex(), share_hex=share.hex(),
                       share_length=share_length, frame_crc32=f'{crc(block[:-4]):08x}')
        audit.append(details)
        (blocks / f'{sequence:02d}_{oid}.bin').write_bytes(block)
        print(f'{sequence:02d} {oid} {label}: VALID -> {next_oid}', flush=True)
        oid = next_oid
    assert oid == '0' * 24 and len(seen) == directory['objects']
    assert len({len(s) for s in shares}) == 1
    token = bytes([0] * len(shares[0]))
    for share in shares:
        token = xor(token, share)
    token.decode('ascii')
    (outdir / 'archive_token.txt').write_bytes(token)
    (outdir / 'objects_audit.json').write_text(json.dumps({'directory': directory, 'objects': audit,
                                                        'token': token.decode('ascii')}, indent=2))
    print('ARCHIVE TOKEN:', repr(token), flush=True)
    con.close()
    return token



# Outer storage layers.

def recover_outer(source, outdir):
    """Repair 234 scrambled, erasure-coded stripes; verify every stripe digest."""
    SRC, OUT = source, outdir
    c=read_only(SRC)
    meta=json.loads(c.execute("SELECT value FROM volume WHERE key='record'").fetchone()[0])

    # GF(256), reduction polynomial x^8+x^4+x^3+x+1.
    def mul(a,b):
        r=0
        while b:
            if b&1:r^=a
            a<<=1
            if a&256:a^=0x11b
            b>>=1
        return r
    MUL=[bytes(mul(a,b) for b in range(256)) for a in range(256)]
    def power(a,n):
        v=1
        while n:
            if n&1:v=MUL[v][a]
            a=MUL[a][a];n>>=1
        return v

    def inverse(mat):
        n=len(mat)
        a=[row[:]+[int(i==j) for j in range(n)] for i,row in enumerate(mat)]
        for j in range(n):
            p=next(k for k in range(j,n) if a[k][j])
            a[j],a[p]=a[p],a[j]
            tab=MUL[power(a[j][j],254)]
            a[j]=[tab[x] for x in a[j]]
            for k in range(n):
                if k!=j and a[k][j]:
                    tab=MUL[a[k][j]]
                    a[k]=[x^tab[y] for x,y in zip(a[k],a[j])]
        return [row[n:] for row in a]

    # Any two truthful probes give the affine mapping. Maximize global consensus.
    probes=c.execute('SELECT logical,tag FROM address_probe').fetchall()
    p=meta['address_modulus'];models=set()
    for (i,u),(j,v) in itertools.combinations(probes,2):
        if (i-j)%p:
            a=((u-v)*pow((i-j)%p,-1,p))%p
            if a:models.add((a,(u-a*i)%p))
    ranked=sorted((sum((a*i+b)%p==t for i,t in probes),a,b) for a,b in models)
    score,a,b=ranked[-1]
    assert ranked[-2][0]<score
    print('ADDRESS:',a,b,'matches',score,'/',len(probes),flush=True)

    # Infer each evaluation point despite false calibration powers.
    points={};field=[]
    for sta in range(meta['physical_stations']):
        rows=c.execute('SELECT power,value FROM field_probe WHERE station=?',(sta,)).fetchall()
        ranked=sorted((sum(power(x,j)==v for j,v in rows),x) for x in range(1,256))
        assert ranked[-1][0]>ranked[-2][0]
        score,x=ranked[-1];points[sta]=x;field.append((sta,x,score,len(rows)))
    assert len(set(points.values()))==len(points)
    print('FIELD:',field,flush=True)

    # Physical output byte i uses logical input perm[i] and XOR mask[i].
    probes=c.execute('SELECT logical,physical FROM bus_probe').fetchall()
    perm=[];mask=[];bus_scores=[]
    for i in range(8):
        ranked=[]
        for j in range(8):
            for m,score in collections.Counter(phy[i]^logical[j]^i for logical,phy in probes).items():
                ranked.append((score,j,m))
        ranked.sort();assert ranked[-1][0]>ranked[-2][0]
        score,j,m=ranked[-1];perm.append(j);mask.append(m);bus_scores.append(score)
    assert sorted(perm)==list(range(8))
    print('BUS perm:',perm,'mask:',mask,'matches:',bus_scores,flush=True)

    def debus(body,tag,sta):
        out=bytearray(len(body))
        for start in range(0,len(body),8):
            for i in range(8):
                out[start+perm[i]]=body[start+i]^mask[i]^((tag*17+sta*11+start+i)&255)
        return bytes(out)

    sectors=collections.defaultdict(lambda:collections.defaultdict(list));bad=0
    for tag,sta,copy,body,crc in c.execute('SELECT * FROM sectors'):
        if zlib.crc32(body)&0xffffffff!=crc:
            bad+=1;continue
        sectors[tag][sta].append((copy,debus(body,tag,sta)))
    print('CRC rejected:',bad,flush=True)

    cache={};recovered={};audit=[];t0=time.monotonic()
    k=meta['stripe_data_lanes'];size=meta['lane_bytes']
    for stripe_idx,(tag,digest) in enumerate(c.execute('SELECT tag,digest FROM stripe_hash')):
        found=None;attempts=0
        choices=sectors[tag]
        for stations in itertools.combinations(sorted(choices),k):
            if stations not in cache:
                cache[stations]=inverse([[power(points[s],j) for j in range(k)] for s in stations])
            inv=cache[stations]
            for selected in itertools.product(*(choices[s] for s in stations)):
                attempts+=1
                vals=[item[1] for item in selected]
                lanes=[]
                for row in inv:
                    v=0
                    for coef,body in zip(row,vals):
                        if coef:v^=int.from_bytes(body.translate(MUL[coef]),'little')
                    lanes.append(v.to_bytes(size,'little'))
                data=b''.join(lanes)
                if hashlib.sha256(data).digest()==digest:
                    found=data
                    used=[(s,cp) for s,(cp,_) in zip(stations,selected)]
                    break
            if found is not None:break
        if found is None:raise RuntimeError(f'No valid generation for tag {tag}')
        logical=((tag-b)*pow(a,-1,p))%p
        assert logical not in recovered
        recovered[logical]=found
        audit.append({'logical':logical,'tag':tag,'attempts':attempts,'selected':used,'sha256':digest.hex()})
        if (stripe_idx+1)%40==0:print('Recovered',stripe_idx+1,'stripes; seconds',round(time.monotonic()-t0,2),flush=True)
    assert sorted(recovered)==list(range(len(recovered)))
    compressed=b''.join(recovered[i] for i in range(len(recovered)))[:meta['compressed_bytes']]
    inner=zlib.decompress(compressed)
    sha=hashlib.sha256(inner).hexdigest()
    assert sha==meta['inner_sha256'],(sha,meta['inner_sha256'])
    (OUT/'inner.sqlite').write_bytes(inner)
    (OUT/'inner.zlib').write_bytes(compressed)
    (OUT/'outer_audit.json').write_text(json.dumps({'source_sha256':hashlib.sha256(SRC.read_bytes()).hexdigest(),'meta':meta,'address':{'a':a,'b':b},'field':field,'perm':perm,'mask':mask,'stripes':sorted(audit,key=lambda x:x['logical']),'inner_sha256':sha},indent=2))
    print('INNER:',len(inner),'bytes SHA256',sha,flush=True)
    c.close()
    return OUT / "inner.sqlite"

def recover_journal(outdir):
    """Follow page parent digests and the committed page_map generation."""
    ROOT = outdir
    c=read_only(ROOT/'inner.sqlite')
    meta=json.loads(c.execute("SELECT value FROM configuration WHERE key='volume'").fetchone()[0])
    print('CONFIG:',json.dumps(meta,indent=2))
    cal=c.execute('SELECT logical,physical FROM calibration').fetchall();p=meta['modulus'];models=set()
    for (x,u),(y,v) in itertools.combinations(cal,2):
     if (x-y)%p:
      a=((u-v)*pow((x-y)%p,-1,p))%p
      if a:models.add((a,(u-a*x)%p))
    ranked=sorted((sum((a*x+b)%p==v for x,v in cal),a,b) for a,b in models)
    score,a,b=ranked[-1];assert score>ranked[-2][0]
    print('ADDRESS:',a,b,'matches',score,'/',len(cal))
    rows=list(c.execute('SELECT rowid,* FROM journal'))
    print('CRC:',collections.Counter((r[2],(zlib.crc32(r[5])&0xffffffff)==r[6]) for r in rows))
    by_page=collections.defaultdict(list)
    for rowid,phy,rev,parent,res,payload,crc in rows:
     if zlib.crc32(payload)&0xffffffff==crc:
      by_page[phy].append((rowid,rev,parent,res,payload))
    recovered={};audit=[]
    for phy,expected in c.execute('SELECT * FROM page_map'):
     known={};history={}
     pending=by_page[phy][:];invalid=[]
     while pending:
      progress=False;unresolved=[]
      for rowid,rev,parent,res,payload in pending:
       if rev==0 and parent==bytes(12):
        data=payload
       elif parent in known:
        data=bytes(a^b for a,b in zip(known[parent],payload))
       else:
        unresolved.append((rowid,rev,parent,res,payload));continue
       if hashlib.sha256(data).digest()[:12]!=res:
        invalid.append(rowid);continue
       assert res not in known or known[res]==data
       known[res]=data;history[res]=(rowid,rev,parent.hex());progress=True
      if not progress:break
      pending=unresolved
     assert expected in known,('unresolved page',phy,expected.hex())
     logical=((phy-b)*pow(a,-1,p))%p
     recovered[logical]=known[expected]
     audit.append({'logical':logical,'physical':phy,'expected':expected.hex(),'selected':history[expected],'restored_versions':len(known),'bad_digest_rows':invalid})
    assert sorted(recovered)==list(range(len(recovered)))
    compressed=b''.join(recovered[i] for i in range(len(recovered)))[:meta['length']]
    volume=zlib.decompress(compressed)
    sha=hashlib.sha256(volume).hexdigest();assert sha==meta['volume_sha256'],sha
    (ROOT/'linked_volume.bin').write_bytes(volume)
    (ROOT/'journal.zlib').write_bytes(compressed)
    (ROOT/'journal_audit.json').write_text(json.dumps({'config':meta,'address':{'a':a,'b':b,'matches':score},'volume_size':len(volume),'volume_sha256':sha,'pages':sorted(audit,key=lambda x:x['logical'])},indent=2))
    print('RECOVERED VOLUME:',len(volume),'bytes SHA256:',sha,'header:',repr(volume[:160]))
    print('Selected revisions:',collections.Counter(x['selected'][1] for x in audit))
    c.close()
    return ROOT / "linked_volume.bin"


def unseal_evidence(source, outdir):
    with contextlib.closing(read_only(source)) as con:
        description, data = con.execute('SELECT description,data FROM sealed_evidence').fetchone()
    card = json.loads(description)
    token = (outdir / 'archive_token.txt').read_bytes()
    key = hashlib.sha256(token).digest()  # Literal ASCII, NOT bytes.fromhex(token).
    nonce = bytes.fromhex(card['nonce'])
    stream = b''.join(hmac.new(key, nonce + i.to_bytes(4, 'big'), hashlib.sha256).digest()
                      for i in range((len(data) + 31) // 32))
    compressed = bytes(a ^ b for a, b in zip(data, stream))
    plain = zlib.decompress(compressed)
    assert len(plain) == card['bytes']
    assert hashlib.sha256(plain).hexdigest() == card['sha256']
    path = outdir / 'evidence.sqlite'
    path.write_bytes(plain)
    (outdir / 'unsealed.zlib').write_bytes(compressed)
    (outdir / 'sealed_card.json').write_text(json.dumps(card, indent=2), encoding='utf-8')
    print('EVIDENCE:', len(plain), 'bytes; SHA256', card['sha256'], flush=True)
    return path


# ---------------------------------------------------------------------------
# Thirty-eight record solvers, selected by the decoded PLR4 record names.
# The 20th evidence package is the final flag, not another puzzle pair.
# ---------------------------------------------------------------------------
HANDLERS = {}
def handler(name):
    def register(fn):
        HANDLERS[name] = fn
        return fn
    return register

def only_json(files):
    return json.loads(next(iter(files.values())))

def edit_distance(a, b):
    row = list(range(len(b) + 1))
    for i, ca in enumerate(a, 1):
        out = [i]
        for j, cb in enumerate(b, 1):
            out.append(min(out[-1] + 1, row[j] + 1, row[j-1] + (ca != cb)))
        row = out
    return row[-1]

@handler('Scarred Inscription')
def scarred_inscription(files):
    d = only_json(files)
    alphabet, n = d['alphabet'].encode(), d['original_length']
    originals = []
    for record in sorted(d['records'], key=lambda r: r['index']):
        copies = [c.encode() for c in record['copies']]
        reference = max(copies, key=len)
        if len(reference) == n + 1:
            bases = {reference[:i] + reference[i+1:] for i in range(len(reference))}
        else:
            assert len(reference) == n - 1
            bases = {reference[:i] + bytes([c]) + reference[i:]
                     for i in range(n) for c in alphabet}
        candidates = set()
        for base in bases:
            if crc(base) == record['crc32']:
                candidates.add(base)
            for i in range(n):
                for c in alphabet:
                    if c == base[i]:
                        continue
                    candidate = base[:i] + bytes([c]) + base[i+1:]
                    if crc(candidate) == record['crc32']:
                        candidates.add(candidate)
        candidates = [c for c in candidates if all(edit_distance(c, copy) <= 2 for copy in copies)]
        assert len(candidates) == 1
        originals.append(candidates[0])
    return b''.join(originals).decode('ascii')

@handler('Lane Permutation')
def lane_permutation(files):
    card = json.loads(files['card.json'])
    perm, mask = infer_byte_bus(card['calibration'])
    lanes = [files[f'lanes/{i}.bin'] for i in range(card['width'])]
    physical = bytes(lane[row] for row in range(len(lanes[0])) for lane in lanes)
    logical = undo_byte_bus(physical, perm, mask)[:card['size']]
    assert hashlib.sha256(logical).hexdigest() == card['archive_sha256']
    return logical[256:304].decode('ascii')

@handler('Perspective Survey')
def perspective_survey(files):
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
            rows[col], rows[piv] = rows[piv], rows[col]
            value = rows[col][col]
            rows[col] = [v / value for v in rows[col]]
            for r in range(n):
                if r != col and rows[r][col]:
                    value = rows[r][col]
                    rows[r] = [a - value * b for a, b in zip(rows[r], rows[col])]
        return [row[-1] for row in rows]
    model = None
    for subset in itertools.combinations(controls, 4):
        A, b = [], []
        for x, y, u, v in subset:
            A.append([x,y,1,0,0,0,-u*x,-u*y]); b.append(101*u)
            A.append([0,0,0,x,y,1,-v*x,-v*y]); b.append(101*v)
        co = solve(A, b)
        if co is None:
            continue
        a,b,c,e,f,g,h,i = co
        support = sum(a*x+b*y+c == u*(h*x+i*y+101) and e*x+f*y+g == v*(h*x+i*y+101)
                      for x,y,u,v in controls)
        if support >= len(controls) - 5:
            model = co
            break
    assert model is not None
    a,b,c,e,f,g,h,i = model
    U,V = map(F, d['photograph'])
    matches = [(x,y) for x in range(1,12) for y in range(1,12)
               if h*x+i*y+101 != 0 and a*x+b*y+c == U*(h*x+i*y+101)
               and e*x+f*y+g == V*(h*x+i*y+101)]
    assert len(matches) == 1
    answer = ','.join(map(str,matches[0]))
    assert hashlib.sha256(answer.encode()).hexdigest() == d['answer_sha256']
    return answer

@handler('Unglossed Register')
def unglossed_register(files):
    d = json.loads(files['compound-lexicon.json'])
    target = json.loads(files['long-inscription.json'])
    symbols = d['symbols']
    examples = []
    for ex in d['examples']:
        gloss, encoded = ex['gloss'], ex['encoded']
        options = []
        for widths in itertools.product(range(d['minimum_lexeme_length'], d['maximum_lexeme_length']+1), repeat=len(gloss)):
            if sum(widths) != len(encoded):
                continue
            mapping, pos, valid = {}, 0, True
            for symbol, width in zip(gloss, widths):
                word = encoded[pos:pos+width]; pos += width
                if symbol in mapping and mapping[symbol] != word:
                    valid = False; break
                mapping[symbol] = word
            if valid and all(not x.startswith(y) and not y.startswith(x)
                             for (s,x),(t,y) in itertools.combinations(mapping.items(),2)):
                options.append(mapping)
        assert options
        examples.append(options)
    domains = {symbol: set() for symbol in symbols}
    for options in examples:
        for option in options:
            for s,word in option.items():
                domains[s].add(word)
    def propagate(dom):
        while True:
            before = sum(map(len,dom.values()))
            for options in examples:
                valid = [op for op in options if all(word in dom[s] for s,word in op.items())]
                if not valid:
                    return None
                for s in valid[0]:
                    dom[s] &= {op[s] for op in valid}
                    if not dom[s]:
                        return None
            singletons = [(s,next(iter(vals))) for s,vals in dom.items() if len(vals)==1]
            for s,word in singletons:
                for t in symbols:
                    if t != s:
                        dom[t] = {v for v in dom[t] if not v.startswith(word) and not word.startswith(v)}
                        if not dom[t]:
                            return None
            if sum(map(len,dom.values())) == before:
                return dom
    def search(dom):
        dom = propagate(dom)
        if dom is None:
            return None
        if all(len(vals)==1 for vals in dom.values()):
            return {s:next(iter(vals)) for s,vals in dom.items()}
        s = min((s for s in symbols if len(dom[s])>1), key=lambda s:len(dom[s]))
        for value in sorted(dom[s]):
            candidate = {t:set(vals) for t,vals in dom.items()}; candidate[s] = {value}
            result = search(candidate)
            if result is not None:
                return result
        return None
    mapping = search(domains)
    assert mapping is not None
    assert all(''.join(mapping[s] for s in ex['gloss']) == ex['encoded'] for ex in d['examples'])
    position, decoded = 0, []
    while position < len(target['encoded']):
        matches = [(s,w) for s,w in mapping.items() if target['encoded'].startswith(w,position)]
        assert len(matches)==1
        s,w = matches[0];decoded.append(s);position+=len(w)
    answer = ''.join(decoded)
    assert len(answer)==target['symbol_count'] and crc(answer.encode())==target['crc32']
    return answer+'|'+','.join(mapping[s] for s in symbols)

@handler('Red Dispatch: Shared Rig')
def shared_rig(files):
    d = only_json(files)
    jobs, crews = d['jobs'], d['crews']
    n, m = len(jobs), len(crews)
    options = []
    for c, crew in enumerate(crews):
        current = []
        for a in range(n):
            for b in range(n):
                if a == b or d['fees'][c][a] is None or d['fees'][c][b] is None:
                    continue
                ja, jb = jobs[a], jobs[b]
                sa = max(ja['earliest'], crew['ready'] + d['initial_travel'][c][a])
                fa = sa + ja['duration']
                sb = max(jb['earliest'], fa + d['transfer_time'][a][b])
                fb = sb + jb['duration']
                if fa > ja['latest_finish'] or fb > jb['latest_finish']:
                    continue
                rig = 0
                for job, start, finish in [(ja,sa,fa),(jb,sb,fb)]:
                    if job['equipment']:
                        rig |= ((1 << (finish-start)) - 1) << start
                cost = d['fees'][c][a] + d['fees'][c][b] + d['transfer_fee'][a][b] + d['initial_travel'][c][a]*d['travel_charge']
                current.append((cost,a,b,(1<<a)|(1<<b),rig))
        options.append(sorted(current))
    best = [math.inf, None]
    memo = {}
    all_jobs = (1<<n)-1
    def dfs(remaining, used, rig, cost, choices):
        if not remaining:
            assert used == all_jobs
            vector = tuple((jobs[choices[c][0]]['id'],jobs[choices[c][1]]['id']) for c in range(m))
            if best[1] is None or (cost,vector) < (best[0],best[1]):
                best[:] = [cost,vector]
            return
        key = (remaining,used,rig)
        if memo.get(key,math.inf) < cost:
            return
        memo[key] = cost
        legal, lower, cover = {}, 0, 0
        for c in range(m):
            if not remaining >> c & 1:
                continue
            poss = [op for op in options[c] if not (op[3]&used or op[4]&rig)]
            if not poss:
                return
            legal[c] = poss
            lower += poss[0][0]
            for op in poss:
                cover |= op[3]
        if cost + lower > best[0] or (cover|used) != all_jobs:
            return
        c = min(legal,key=lambda c:len(legal[c]))
        branches = [(c,op) for op in legal[c]]
        # Exact-cover branching may also use a particularly constrained unassigned job.
        for job in range(n):
            if used >> job & 1:
                continue
            matches = [(c,op) for c,poss in legal.items() for op in poss if op[3] >> job & 1]
            if len(matches) < len(branches):
                branches = matches
        for c,op in sorted(branches,key=lambda pair:(pair[1][0],pair[0],pair[1][1:3])):
            value,a,b,mask,reserved = op
            if cost+value > best[0]:
                continue
            choices[c] = (a,b)
            dfs(remaining ^ (1<<c),used|mask,rig|reserved,cost+value,choices)
            del choices[c]
    dfs((1<<m)-1,0,0,0,{})
    assert best[1] is not None
    return '|'.join(f'{crews[c]["id"]}:{pair[0]}>{pair[1]}' for c,pair in enumerate(best[1]))+'|'+str(best[0])

@handler('Trellis Echo')
def trellis_echo(files):
    train = json.loads(files['known-experiments.json'])
    capture = json.loads(files['capture.json'])
    examples = []
    for ex in train['training']:
        state = 0
        assert len(ex['output']) == 3*len(ex['input'])
        for i, ch in enumerate(ex['input']):
            x = state*2 + int(ch)
            examples.append((x,tuple(map(int,ex['output'][3*i:3*i+3]))))
            state = x & 15
    masks, polarities = [], []
    for channel in range(3):
        scored = sorted((sum((((x&mask).bit_count()&1)^polarity)!=out[channel] for x,out in examples),mask,polarity)
                        for mask in range(1,32) for polarity in range(2))
        assert scored[0][0] < scored[1][0]
        _,mask,polarity = scored[0]
        masks.append(mask);polarities.append(polarity)
    encoded = capture['encoded']
    transitions = {}
    for state in range(16):
        for bit in range(2):
            x = state*2+bit
            transitions[state,bit] = (x&15,tuple(((x&mask).bit_count()&1)^pol for mask,pol in zip(masks,polarities)))
    scores = [math.inf]*16;scores[0] = 0
    history = []
    for t in range(0,len(encoded),3):
        seen = tuple(map(int,encoded[t:t+3]))
        updated, parents = [math.inf]*16, [None]*16
        for state,cost in enumerate(scores):
            if cost==math.inf:
                continue
            for bit in range(2):
                nxt,predicted = transitions[state,bit]
                newcost = cost+sum(x!=y for x,y in zip(predicted,seen))
                if newcost < updated[nxt]:
                    updated[nxt] = newcost;parents[nxt] = (state,bit)
        scores = updated;history.append(parents)
    state,bits = 0,[]
    for parents in reversed(history):
        state,bit = parents[state];bits.append(bit)
    assert state==0
    bits.reverse()
    tail = capture['tail_bits']
    assert bits[-tail:] == [0]*tail
    bits = bits[:-tail]
    assert len(bits) == 8*capture['payload_bytes']
    payload = bytes(sum(bits[i+j]<<(7-j) for j in range(8)) for i in range(0,len(bits),8))
    assert crc(payload[:-4]) == int.from_bytes(payload[-4:],'big')
    return payload[:-4].decode('ascii')+'|'+','.join(map(str,masks))+'|'+''.join(map(str,polarities))

@handler('Fragmented Seating')
def fragmented_seating(files):
    d = only_json(files)
    names, constraints = d['names'], d['constraints']
    adjacency = collections.defaultdict(list)
    for r in constraints:
        adjacency[r['a']].append(r);adjacency[r['b']].append(r)
    def check(r,a,b):
        kind,value = r['kind'],r['value']
        if kind=='distance':return abs(a-b)==value
        if kind=='before':return a<b
        if kind=='parity':return abs(a-b)%2==value
        if kind=='gap':return abs(a-b)>=value
        raise ValueError(kind)
    answers = []
    def dfs(assign,free):
        if len(assign)==len(names):
            answers.append(','.join(sorted(names,key=lambda x:assign[x])))
            return
        options = {}
        for name in names:
            if name in assign:continue
            options[name] = [v for v in free if all(
                check(r,v,assign[r['b']]) if r['a']==name else check(r,assign[r['a']],v)
                for r in adjacency[name] if (r['b'] if r['a']==name else r['a']) in assign)]
            if not options[name]:return
        name = min(options,key=lambda x:(len(options[x]),-len(adjacency[x])))
        for value in options[name]:
            assign[name]=value;dfs(assign,free-{value});del assign[name]
    dfs({},set(range(len(names))))
    assert len(answers)==1
    return answers[0]

@handler('Hidden Dendrite')
def hidden_dendrite(files):
    d = only_json(files)
    votes = collections.defaultdict(list)
    for a,b,h in d['replicates']:
        votes[tuple(sorted((a,b)))].append(h)
    distances = {}
    for pair,heights in votes.items():
        counts=collections.Counter(heights).most_common()
        assert counts[0][1]>=5
        distances[pair]=counts[0][0]
    clusters={leaf:frozenset([leaf]) for leaf in d['leaves']}
    merges=[]
    for (a,b),height in sorted(distances.items(),key=lambda kv:(kv[1],kv[0])):
        A,B=clusters[a],clusters[b]
        if A==B:continue
        assert all(distances[tuple(sorted((x,y)))]==height for x in A for y in B)
        merged=A|B
        for leaf in merged:clusters[leaf]=merged
        merges.append((height,sorted(merged)))
    assert len(merges)==len(d['leaves'])-1 and len({h for h,_ in merges})==len(merges)
    return ';'.join(str(h)+':'+','.join(leaves) for h,leaves in merges)

@handler('Affine Transport')
def affine_transport(files):
    d = json.loads(files['card.json'])
    ranked=[]
    for a in range(1,256,2):
        ranked.extend((count,a,b) for b,count in collections.Counter((y-a*x)%256 for x,y in d['calibration']).items())
    ranked.sort();assert ranked[-1][0]>ranked[-2][0]
    score,a,b=ranked[-1]
    assert score==len(d['calibration'])-d['faults']
    inverse=pow(a,-1,256);previous=d['initial_feedback'];out=bytearray()
    for encoded in files['capture.bin']:
        out.append(((encoded-b)*inverse%256)^previous);previous=encoded
    assert len(out)==d['size'] and hashlib.sha256(out).hexdigest()==d['archive_sha256']
    return out[256:304].decode('ascii')

@handler('Composite Register')
def composite_register(files):
    import random
    d=only_json(files);p=d['p'];probes=d['probes'];width=len(probes[0][0])
    rng=random.Random(0);matrix=None
    for _ in range(2000):
        selected=rng.sample(probes,width+1)
        A=[x+[1] for x,y in selected]
        try:
            rows=[solve_prime(A,[y[j] for x,y in selected],p) for j in range(width)]
        except AssertionError:continue
        errors=sum((sum(row[i]*x[i] for i in range(width))+row[-1])%p != y[j]
                   for x,y in probes for j,row in enumerate(rows))
        if errors<=5:
            matrix=rows;break
    assert matrix is not None
    A=[row[:-1] for row in matrix];bias=[row[-1] for row in matrix]
    out=bytearray()
    for physical in d['target']:
        out.extend(solve_prime(A,[(v-b)%p for v,b in zip(physical,bias)],p))
    answer=bytes(out).rstrip(b'\0').decode('ascii')
    assert hashlib.sha256(answer.encode()).hexdigest()==d['answer_sha256']
    return answer

def solve_binary(rows, values, width):
    aug=[r | (v<<width) for r,v in zip(rows,values)]
    rank=0;pivots=[]
    for col in range(width):
        pivot=next((i for i in range(rank,len(aug)) if aug[i]>>col&1),None)
        if pivot is None:continue
        aug[rank],aug[pivot]=aug[pivot],aug[rank]
        for i in range(len(aug)):
            if i!=rank and aug[i]>>col&1:aug[i]^=aug[rank]
        pivots.append(col);rank+=1
    assert rank==width
    mask=(1<<width)-1
    assert all(row&mask or not(row>>width&1) for row in aug)
    return sum(((aug[i]>>width)&1)<<col for i,col in enumerate(pivots))

@handler('Sheared Codebook')
def sheared_codebook(files):
    d=json.loads(files['codebook-calibration.json']);capture=json.loads(files['capture.json'])
    words=[]
    for value in range(16):
        bits=[0]*7
        for j,pos in enumerate([3,5,6,7]):bits[pos-1]=(value>>(3-j))&1
        for parity in [1,2,4]:bits[parity-1]=sum(bits[pos-1] for pos in range(1,8) if pos&parity)%2
        words.append(bits)
    perm,polarity=[],[]
    for out in range(7):
        ranked=sorted((sum((words[n][j]^flip)!=observed[out] for n,observed in d['training']),j,flip)
                      for j in range(7) for flip in range(2))
        assert ranked[0][0]<ranked[1][0]
        _,j,flip=ranked[0];perm.append(j);polarity.append(flip)
    assert sorted(perm)==list(range(7))
    tags={row['tag']:row['actual_plane'] for row in d['plane_tags']}
    count=capture['word_count'];planes={}
    for i,tag in enumerate(capture['planes']):
        planes[tags[tag]]=capture['bits'][i*count:(i+1)*count]
    nibbles=[]
    for t in range(count):
        logical=[0]*7
        for physical in range(7):logical[perm[physical]]=int(planes[physical][t])^polarity[physical]
        syndrome=0
        for pos,bit in enumerate(logical,1):
            if bit:syndrome^=pos
        if syndrome:logical[syndrome-1]^=1
        nibble=0
        for pos in [3,5,6,7]:nibble=(nibble<<1)|logical[pos-1]
        nibbles.append(nibble)
    payload=bytes((nibbles[i]<<4)|nibbles[i+1] for i in range(0,count,2))
    assert crc(payload[:-4])==int.from_bytes(payload[-4:],'big')
    return payload[:-4].decode('ascii')+'|'+','.join(map(str,perm))+'|'+''.join(map(str,polarity))

@handler('Binary Lattice')
def binary_lattice(files):
    import random
    d=only_json(files);width=d['width'];traces=d['traces'];faults=d['max_faults_per_output_bit']
    rng=random.Random(0);models=[]
    for out in range(width):
        solution=None
        for trial in range(10000):
            sample=rng.sample(traces,width+1)
            try:
                candidate=solve_binary([x|(1<<width) for x,y in sample],[(y>>out)&1 for x,y in sample],width+1)
            except AssertionError:continue
            bad=sum((((x|(1<<width))&candidate).bit_count()&1)!=((y>>out)&1) for x,y in traces)
            if bad<=faults:solution=candidate;break
        assert solution is not None
        models.append(solution)
    # Establish uniqueness within the error bound by measuring the calibration
    # affine code's minimum nonzero distance (all 2**width input masks).
    columns=[sum(((x>>j)&1)<<i for i,(x,y) in enumerate(traces)) for j in range(width)]
    parity=0;distance=len(traces)
    for i in range(1,1<<width):
        parity^=columns[(i&-i).bit_length()-1]
        weight=parity.bit_count()
        distance=min(distance,weight,len(traces)-weight)
    assert distance>2*faults
    masks=[row&((1<<width)-1) for row in models]
    biases=[row>>width for row in models]
    values=[solve_binary(masks,[((encoded>>i)&1)^biases[i] for i in range(width)],width)
            for encoded in d['capture']]
    return ','.join(f'{value:05x}' for value in values)

@handler('Archive of Echoes: Broken Directory')
def broken_directory(files):
    d=json.loads(files['directory-card.json']);valid=set()
    for name,raw in files.items():
        if not name.startswith('fragments/') or len(raw)<8:continue
        for revision in ['A','B']:
            if revision=='A':parent,ordinal,size,expected=struct.unpack('<BBHI',raw[:8])
            else:expected,ordinal,parent,size=struct.unpack('>IBBH',raw[:8])
            if ordinal>=8 or size!=len(raw)-8 or size%2:continue
            white=bytes(v^((parent^(ordinal*29))&255) for v in raw[8:])
            out=bytearray();previous=0;okay=True
            for a,b in zip(white[::2],white[1::2]):
                count,value=(a,b) if revision=='A' else (b,a)
                if count==0:okay=False;break
                for _ in range(count):previous^=value;out.append(previous)
            if okay and crc(out)==expected:valid.add((parent,ordinal,expected,bytes(out)))
    blocks=sorted(valid);by=collections.defaultdict(list)
    for i,row in enumerate(blocks):by[row[0],row[1]].append(i)
    @functools.lru_cache(None)
    def feasible(step,parent):
        if step==d['blocks']-1:
            return any(blocks[i][2]==d['terminal_crc32'] for i in by[parent,step%8])
        return any(feasible(step+1,blocks[i][2]&255) for i in by[parent,step%8])
    answers=[]
    def dfs(step,parent,used,out):
        for i in by[parent,step%8]:
            if i in used:continue
            _,_,expected,body=blocks[i]
            if step==d['blocks']-1:
                if expected==d['terminal_crc32'] and hashlib.sha256(out+body).hexdigest()==d['archive_sha256']:
                    answers.append(out+body)
            elif feasible(step+1,expected&255):
                dfs(step+1,expected&255,used|{i},out+body)
    dfs(0,0,set(),b'')
    assert len(answers)==1
    return answers[0].decode('ascii')

@handler('Factory Interlock')
def factory_interlock(files):
    d=only_json(files);jobs=d['jobs'];n=len(jobs);machines=d['machines'];total=sum(map(len,jobs))
    # Suffix work bounds on each job and each machine.
    job_left=[[sum(duration for _,duration in job[pos:]) for pos in range(len(job)+1)] for job in jobs]
    machine_left=[[[sum(duration for machine,duration in job[pos:] if machine==m) for m in range(machines)]
                   for pos in range(len(job)+1)] for job in jobs]
    best=[math.inf,None];visited=set()
    def dfs(counts,jready,mready,path):
        state=(counts,jready,mready)
        if state in visited:return
        visited.add(state)
        lower=max(max(jready[j]+job_left[j][counts[j]] for j in range(n)),
                  max(mready[m]+sum(machine_left[j][counts[j]][m] for j in range(n)) for m in range(machines)))
        if lower>=best[0]:return
        if len(path)==total:
            best[:]=[max(mready),path];return
        for j in range(n):
            if counts[j]==len(jobs[j]):continue
            m,duration=jobs[j][counts[j]]
            finish=max(jready[j],mready[m])+duration
            next_counts=list(counts);next_counts[j]+=1
            next_jobs=list(jready);next_jobs[j]=finish
            next_machines=list(mready);next_machines[m]=finish
            dfs(tuple(next_counts),tuple(next_jobs),tuple(next_machines),path+(j,))
    dfs((0,)*n,(0,)*n,(0,)*machines,())
    assert best[1] is not None
    return str(best[0])+'|'+','.join(map(str,best[1]))

@handler('Directory Rollback')
def directory_rollback(files):
    d=only_json(files);state={name:bytes.fromhex(value) for name,value in d['initial'].items()};saved={}
    for row in sorted(d['journal']):
        _,op,*args=row
        if op=='checkpoint':saved[args[0]]=state.copy()
        elif op=='rollback':state=saved[args[0]].copy()
        elif op=='rename':state[args[1]]=state.pop(args[0])
        elif op=='xor':
            name,offset,delta=args;delta=bytes.fromhex(delta);data=bytearray(state[name])
            assert 0<=offset and offset+len(delta)<=len(data)
            for j,value in enumerate(delta,offset):data[j]^=value
            state[name]=bytes(data)
        else:raise ValueError(op)
    answer=state[d['target']].hex()
    assert hashlib.sha256(answer.encode()).hexdigest()==d['answer_sha256']
    return answer


def crc_repair_transformed(data,positions,expected,transform):
    base=bytearray(data);baseline=crc(transform(base));basis={};variables=[(pos,bit) for pos in positions for bit in range(8)]
    for index,(pos,bit) in enumerate(variables):
        changed=base.copy();changed[pos]^=1<<bit
        value=crc(transform(changed))^baseline;selection=1<<index
        while value:
            pivot=value.bit_length()-1
            if pivot in basis:
                old,oldselect=basis[pivot];value^=old;selection^=oldselect
            else:basis[pivot]=(value,selection);break
        if not value:return None
    target=expected^baseline;solution=0
    while target:
        pivot=target.bit_length()-1
        if pivot not in basis:return None
        value,select=basis[pivot];target^=value;solution^=select
    for index,(pos,bit) in enumerate(variables):
        if solution>>index&1:base[pos]^=1<<bit
    return bytes(base)

@handler('Redundant Delta Log')
def redundant_delta_log(files):
    d=only_json(files);grouped=collections.defaultdict(list)
    for row in d['rows']:grouped[row[0]].append(row)
    result=[]
    for seq,rows in sorted(grouped.items()):
        _,key,previous,stored,expected=rows[0]
        def decode(raw):
            prior=previous;out=bytearray()
            for v in raw:prior=v^prior^key;out.append(prior)
            return bytes(out)
        matches=set()
        for missing in range(3):
            for positions in itertools.combinations(range(8),missing):
                candidate=crc_repair_transformed(stored,positions,expected,decode)
                if candidate is None:continue
                plain=decode(candidate);valid=True
                for _,k,initial,observed,targetcrc in rows:
                    encoded=[];prior=initial
                    for v in plain:encoded.append(v^prior^k);prior=v
                    if crc(plain)!=targetcrc or sum(a!=b for a,b in zip(encoded,observed))>2:
                        valid=False;break
                if valid:matches.add(plain)
        assert len(matches)==1
        result.append(matches.pop())
    answer=b''.join(result).decode('ascii')
    assert hashlib.sha256(answer.encode()).hexdigest()==d['answer_sha256']
    return answer

@handler('Circular Bloom: Repeated Islands')
def circular_bloom(files):
    d=json.loads(files['short-reads.json']);paired=json.loads(files['paired-reads.json'])
    translate=str.maketrans('ACGT','TGCA')
    def rc(word):return word.translate(translate)[::-1]
    counts=collections.Counter(min(w,rc(w)) for w in d['reads'])
    multiplicity={w:(n+d['nominal_depth']//2)//d['nominal_depth'] for w,n in counts.items() if (n+d['nominal_depth']//2)//d['nominal_depth']}
    assert sum(multiplicity.values())==d['length']
    adjacency=collections.defaultdict(list)
    for w,n in multiplicity.items():
        for oriented in (w,rc(w)):adjacency[oriented[:-1]].append((oriented,n))
    start=d['anchor'][:-1];reachable={start};todo=[start]
    while todo:
        for w,n in adjacency[todo.pop()]:
            target=w[1:]
            if target not in reachable:reachable.add(target);todo.append(target)
    assert len(reachable)*2==len(adjacency)
    branches={v:adjacency[v] for v in sorted(reachable) if len(adjacency[v])>1}
    def multiset_permutations(items):
        counts={w:n for w,n in items};total=sum(counts.values());path=[]
        def visit():
            if len(path)==total:yield tuple(path);return
            for w,n in list(counts.items()):
                if n:
                    counts[w]-=1;path.append(w);yield from visit();path.pop();counts[w]+=1
        yield from visit()
    branch_names=list(branches);options=[list(multiset_permutations(branches[v])) for v in branch_names]
    base={w:n for v in reachable for w,n in adjacency[v]}
    assert sum(base.values())==d['length']
    solutions=set()
    bridges=paired['pairs'] if isinstance(paired,dict) and 'pairs' in paired else paired
    if isinstance(bridges,dict):bridges=bridges['bridges']
    for selection in itertools.product(*options):
        exits=dict(zip(branch_names,selection));indices={v:0 for v in branch_names}
        remaining=base.copy();v=start;chars=[]
        for step in range(d['length']):
            if v in exits:
                idx=indices[v]
                if idx==len(exits[v]):break
                w=exits[v][idx];indices[v]+=1
            else:w=adjacency[v][0][0]
            if not remaining[w]:break
            remaining[w]-=1;chars.append(w[-1]);v=w[1:]
        else:
            if v!=start:continue
            seq=(start+''.join(chars))[:d['length']]
            if not seq.startswith(d['anchor']):continue
            extended=seq+seq[:d['k']-1]
            positions=collections.defaultdict(list)
            for pos in range(len(seq)):positions[extended[pos:pos+d['k']]].append(pos)
            valid=True
            for pair in bridges:
                left,right,distance=pair['left'],pair['right'],pair['start_distance']
                if not any((pos+distance)%len(seq) in positions.get(r,[]) for l,r in ((left,right),(rc(right),rc(left))) for pos in positions.get(l,[])):
                    valid=False;break
            if valid:solutions.add(seq)
    assert len(solutions)==1, ('Circular assemblies',len(solutions))
    answer=solutions.pop()
    observed=collections.Counter(min((answer*2)[i:i+d['k']],rc((answer*2)[i:i+d['k']])) for i in range(len(answer)))
    assert observed==multiplicity
    return answer

@handler('Sequence Alignment')
def sequence_alignment(files):
    d=only_json(files);a,b=d['first'],d['second'];n,m=len(a),len(b)
    dp=[[0]*(m+1) for _ in range(n+1)]
    for i in range(n,-1,-1):
        for j in range(m,-1,-1):
            if i==n and j==m:continue
            choices=[]
            if i<n:choices.append(d['deletion'][a[i]]+dp[i+1][j])
            if j<m:choices.append(d['insertion'][b[j]]+dp[i][j+1])
            if i<n and j<m:choices.append(d['substitution'][a[i]][b[j]]+dp[i+1][j+1])
            dp[i][j]=min(choices)
    i=j=0;ops=[]
    while i<n or j<m:
        if i<n and dp[i][j]==d['deletion'][a[i]]+dp[i+1][j]:ops.append('D');i+=1
        elif j<m and dp[i][j]==d['insertion'][b[j]]+dp[i][j+1]:ops.append('I');j+=1
        else:
            assert i<n and j<m and dp[i][j]==d['substitution'][a[i]][b[j]]+dp[i+1][j+1]
            ops.append('M');i+=1;j+=1
    return str(dp[0][0])+'|'+''.join(ops)

@handler('Drifted Public Clocks')
def drifted_public_clocks(files):
    from fractions import Fraction
    d=only_json(files);grouped=collections.defaultdict(list)
    for channel,x,y in d['tie_points']:grouped[channel].append((x,y))
    equations={}
    for channel,points in grouped.items():
        possibilities={}
        for triple in itertools.combinations(points,3):
            (x0,y0),(x1,y1),(x2,y2)=sorted(triple)
            if len({x0,x1,x2})<3:continue
            slope01=Fraction(y1-y0,x1-x0);slope12=Fraction(y2-y1,x2-x1)
            a=(slope12-slope01)/(x2-x0);b=slope01-a*(x0+x1);c=y0-a*x0*x0-b*x0
            if a<=0 or any(v.denominator!=1 for v in (a,b,c)):continue
            coeff=tuple(map(int,(a,b,c)))
            possibilities[coeff]=sum(a*x*x+b*x+c==y for x,y in points)
        ranked=sorted(possibilities,key=possibilities.get,reverse=True)
        assert ranked and possibilities[ranked[0]]>len(points)//2
        assert len(ranked)==1 or possibilities[ranked[0]]>possibilities[ranked[1]]
        equations[channel]=ranked[0]
    answer=[]
    for channel,local in d['targets']:
        a,b,c=equations[channel];discriminant=b*b-4*a*(c-local);root=math.isqrt(discriminant)
        assert root*root==discriminant
        matches={(-b+signed)//(2*a) for signed in (-root,root) if (-b+signed)%(2*a)==0 and 0<=(-b+signed)//(2*a)<100000}
        assert len(matches)==1;answer.append(matches.pop())
    result=','.join(map(str,answer));assert hashlib.sha256(result.encode()).hexdigest()==d['answer_sha256']
    return result

@handler('Residue Chronicle')
def residue_chronicle(files):
    calibration=json.loads(files['channel-calibration.json']);d=json.loads(files['captures.json']);channels={}
    for channel in calibration['channels']:
        p=channel['modulus'];points=channel['test_vectors'];candidates={}
        for (x,y),(xx,yy) in itertools.combinations(points,2):
            if (xx-x)%p==0:continue
            a=(yy-y)*pow((xx-x)%p,-1,p)%p;b=(y-a*x)%p
            if a:candidates[a,b]=sum((a*t+b)%p!=v for t,v in points)
        matches=[c for c,errors in candidates.items() if errors<=calibration['faults_per_channel']]
        assert len(matches)==1
        a,b=matches[0];channels[channel['channel']]=(p,a,b)
    residues=[]
    for row in d['records']:
        name=row['channel'];p,a,b=channels[name];residues.append((name,p,(row['captured']-b)*pow(a,-1,p)%p))
    modulus=math.prod(p for _,p,_ in residues)
    combined=sum(r*(modulus//p)*pow(modulus//p,-1,p) for _,p,r in residues)%modulus
    answers=set()
    for excluded in itertools.combinations(range(len(residues)),d['faults']):
        product=math.prod(residues[i][1] for i in excluded);candidate=combined%(modulus//product)
        if candidate>=1<<d['bit_limit']:continue
        bad=sorted(name for name,p,r in residues if candidate%p!=r)
        if len(bad)!=d['faults']:continue
        if hashlib.sha256(candidate.to_bytes((d['bit_limit']+7)//8,'big')).hexdigest()==d['sha256']:
            answers.add(str(candidate)+'|'+','.join(bad))
    assert len(answers)==1
    return answers.pop()

@handler('Differential Stream')
def differential_stream(files):
    d=json.loads(files['card.json']);valid=collections.defaultdict(set)
    for name,data in files.items():
        if not name.endswith('.dat') or len(data)<12:continue
        seq,parent,length,expected=struct.unpack('>HIHI',data[:12])
        if len(data)!=12+length:continue
        previous=0;key=(parent^(seq*41))&255;plain=bytearray()
        for byte in data[12:]:previous=byte^previous^key;plain.append(previous)
        if crc(plain)==expected:valid[seq,parent].add((bytes(plain),expected))
    solutions=[]
    def visit(seq,parent,plain):
        if len(plain)==d['size']:
            if parent==d['terminal_crc'] and hashlib.sha256(plain).hexdigest()==d['archive_sha256']:solutions.append(plain)
            return
        if len(plain)>d['size']:return
        for block,nextcrc in valid[seq,parent]:visit(seq+1,nextcrc,plain+block)
    visit(0,0,b'');assert len(solutions)==1
    return solutions[0][256:304].decode('ascii')

@handler('Adjacent Powers')
def adjacent_powers(files):
    d=only_json(files);permutation={pk:pk1 for original,pk,pk1 in d['probes']}
    assert len(permutation)==43 and len(set(permutation.values()))==43
    cycle=[];v=0
    while v not in cycle:cycle.append(v);v=permutation[v]
    assert len(cycle)==43 and v==0
    shift={(cycle.index(pk)-cycle.index(original))%43 for original,pk,pk1 in d['probes']}
    assert len(shift)==1
    inverse={v:k for k,v in permutation.items()};answer=','.join(str(inverse[v]) for v in d['target'])
    assert hashlib.sha256(answer.encode()).hexdigest()==d['answer_sha256']
    return answer

@handler('Sable Grammar: Fractured Dialects')
def sable_grammar(files):
    import os
    d=only_json(files);examples=d['examples'];tenses=sorted({r['gloss'][5] for r in examples});orders={}
    # Discover each tense's permutation of subject, object and verb positions.
    for tense in tenses:
        rows=[r for r in examples if r['gloss'][5]==tense];matches=[]
        for order in itertools.permutations(range(3)):
            maps=[collections.defaultdict(set) for _ in range(3)]
            for row in rows:
                words=row['utterance'].split();g=row['gloss'];values=[(g[0],g[1]),(g[3],g[4]),(g[2],)]
                for role,pos in enumerate(order):
                    if values[role][0]!='?':maps[role][words[pos]].add(values[role])
            if all(len(v)==1 for table in maps for v in table.values()):matches.append(order)
        assert len(matches)==1;orders[tense]=matches[0]
    role_words=[set(),set()];verb_words={t:set() for t in tenses}
    for row in examples:
        words=row['utterance'].split();tense=row['gloss'][5];order=orders[tense]
        for role in range(2):role_words[role].add(words[order[role]])
        verb_words[tense].add(words[order[2]])
    prefixes=[os.path.commonprefix(sorted(words)) for words in role_words]
    suffixes={t:os.path.commonprefix([w[::-1] for w in words])[::-1] for t,words in verb_words.items()}
    assert all(prefixes) and len(set(prefixes))==2 and all(suffixes.values())
    nouns={};verbs={}
    for row in examples:
        g=row['gloss'];words=row['utterance'].split();order=orders[g[5]]
        for role,fields in enumerate(((0,1),(3,4))):
            word=words[order[role]];assert word.startswith(prefixes[role]);form=word[len(prefixes[role]):]
            value=tuple(g[i] for i in fields)
            if value[0]!='?':assert form not in nouns or nouns[form]==value;nouns[form]=value
        word=words[order[2]];suffix=suffixes[g[5]];assert word.endswith(suffix);stem=word[:-len(suffix)]
        if g[2]!='?':assert stem not in verbs or verbs[stem]==g[2];verbs[stem]=g[2]
    answers=[]
    for query in d['queries']:
        words=query.split();matches=[]
        for tense,order in orders.items():
            subject,object_,verb=[words[i] for i in order]
            if not(subject.startswith(prefixes[0]) and object_.startswith(prefixes[1]) and verb.endswith(suffixes[tense])):continue
            s=nouns.get(subject[len(prefixes[0]):]);o=nouns.get(object_[len(prefixes[1]):]);v=verbs.get(verb[:-len(suffixes[tense])])
            if s and o and v:matches.append((s[0],s[1],v,o[0],o[1],tense))
        assert len(matches)==1,(query,matches)
        answers.append('-'.join(matches[0]))
    return '|'.join(answers)

@handler('Numbered Shares')
def numbered_shares(files):
    d=only_json(files);p=d['p'];positions={((x*x+17*x+9)%p,(x*x*x+3*x)%p):x for x in range(1,101)}
    pairs=[(positions[a,b],y) for a,b,y in d['shares']];k=12;e=9
    # Berlekamp-Welch: Q(x)=y E(x), E monic degree e, Q degree < k+e.
    matrix=[];target=[]
    for x,y in pairs:
        powers=[pow(x,j,p) for j in range(k+e)]
        matrix.append(powers+[(-y*powers[j])%p for j in range(e)]);target.append(y*pow(x,e,p)%p)
    solution=solve_prime(matrix,target,p);q=solution[:k+e];locator=solution[k+e:]+[1]
    quotient=[0]*k;remainder=q[:]
    for degree in range(len(remainder)-1,e-1,-1):
        coefficient=remainder[degree];quotient[degree-e]=coefficient
        for j,c in enumerate(locator):remainder[degree-e+j]=(remainder[degree-e+j]-coefficient*c)%p
    assert not any(remainder)
    assert sum(sum(c*pow(x,j,p) for j,c in enumerate(quotient))%p!=y for x,y in pairs)==e
    answer=','.join(map(str,quotient));assert hashlib.sha256(answer.encode()).hexdigest()==d['answer_sha256']
    return answer

@handler('Carved Record Trail')
def carved_record_trail(files):
    d=only_json(files);raw=base64.b64decode(d['image']);marker=bytes.fromhex('9d5352');known={};offset=0
    while True:
        index=raw.find(marker,offset)
        if index<0:break
        offset=index+1;start=index+3
        if start+23>len(raw):continue
        length=raw[start+22];end=start+23+length
        if end+20>len(raw):continue
        digest=raw[end:end+16]
        if hashlib.sha256(raw[start:end]).digest()[:16]!=digest:continue
        if crc(raw[start:end+16])!=int.from_bytes(raw[end+16:end+20],'big'):continue
        known[digest.hex()]=(int.from_bytes(raw[start:start+2],'big'),raw[start+6:start+22].hex(),raw[start+23:end])
    chain=[];current=d['terminal'];seen=set()
    while current!='0'*32:
        assert current not in seen;seen.add(current);row=known[current];chain.append(row);current=row[1]
    chain.reverse();assert [row[0] for row in chain]==list(range(len(chain)))
    answer=b''.join(row[2] for row in chain).decode('ascii')
    assert hashlib.sha256(answer.encode()).hexdigest()==d['answer_sha256']
    return answer

@handler('Anonymous Erasure Rows')
def anonymous_erasure_rows(files):
    d=only_json(files);p=d['p'];xs=dict(d['lane_calibration']);stripes=collections.defaultdict(list)
    for stripe,lane,value in d['packets']:stripes[stripe].append((xs[lane],value))
    out=bytearray()
    for index,rows in sorted(stripes.items()):
        coefficients=solve_prime([[pow(x,j,p) for j in range(6)] for x,y in rows],[y for x,y in rows],p)
        assert all(sum(c*pow(x,j,p) for j,c in enumerate(coefficients))%p==y for x,y in rows)
        out.extend(coefficients)
    answer=out.decode('ascii');assert hashlib.sha256(out).hexdigest()==d['answer_sha256']
    return answer

@handler('Masked Parity Volume')
def masked_parity_volume(files):
    d=only_json(files);perm,mask=infer_byte_bus([(bytes(a).hex(),bytes(b).hex()) for a,b in d['probes']]);out=bytearray()
    assert sum(sum(b[i]!=(a[perm[i]]^mask[i]) for i in range(7)) for a,b in d['probes'])==5
    for row in d['target']:
        plain=[None]*7
        for i,value in enumerate(row):
            if value is not None:plain[perm[i]]=value^mask[i]
        missing=[i for i,v in enumerate(plain) if v is None];assert len(missing)==1
        value=0
        for byte in plain:
            if byte is not None:value^=byte
        plain[missing[0]]=value;assert functools.reduce(int.__xor__,plain)==0
        out.extend(plain[:6])
    assert hashlib.sha256(out).hexdigest()==d['answer_sha256']
    return out.decode('ascii')

@handler('Drift Register')
def drift_register(files):
    d=only_json(files);groups=collections.defaultdict(list)
    for r in d['calibration']:groups[r['device']].append(r)
    parameters={}
    for device,rows in sorted(groups.items()):
        matches=[]
        for gain in d['gain_options']:
            for period in range(d['step_period_bounds'][0],d['step_period_bounds'][1]+1):
                biases=collections.Counter(r['raw']-gain*r['reference']-r['reference']//period for r in rows)
                for bias,count in biases.items():
                    if d['bias_bounds'][0]<=bias<=d['bias_bounds'][1] and count>=len(rows)-d['bad_per_device']:
                        matches.append((gain,bias,period))
        assert len(matches)==1;parameters[device]=matches[0]
    events=[]
    for row in d['events']:
        gain,bias,period=parameters[row['device']];target=row['raw']-bias
        # Removing the floor changes t*(gain+1/period) by less than one.
        estimate=target*period//(gain*period+1)
        candidates=[t for t in range(max(0,estimate-2),estimate+3) if gain*t+bias+t//period==row['raw']]
        assert len(candidates)==1;events.append((candidates[0],row['id']))
    assert len({t for t,_ in events})==len(events)
    return ','.join(name for t,name in sorted(events))+'|'+';'.join(device+':'+','.join(map(str,params)) for device,params in sorted(parameters.items()))

@handler('Rational Refraction')
def rational_refraction(files):
    d=only_json(files);p=d['prime'];na=d['numerator_degree'];nb=d['denominator_degree'];e=d['faults'];nq=na+e+1;nr=nb+e
    matrix=[];targets=[]
    for x,y in d['rows']:
        matrix.append([pow(x,j,p) for j in range(nq)]+[(-y*pow(x,j,p))%p for j in range(nr)])
        targets.append(y*pow(x,nr,p)%p)
    solution=solve_prime(matrix,targets,p);q=solution[:nq];r=solution[nq:]+[1]
    def trim(poly):
        while poly and not poly[-1]:poly.pop()
        return poly
    def divmod_poly(a,b):
        a=trim(a[:]);b=trim(b[:]);assert b;quotient=[0]*max(0,len(a)-len(b)+1)
        while len(a)>=len(b):
            shift=len(a)-len(b);coef=a[-1]*pow(b[-1],-1,p)%p;quotient[shift]=coef
            for j,v in enumerate(b):a[shift+j]=(a[shift+j]-coef*v)%p
            trim(a)
        return trim(quotient),a
    u,v=q[:],r[:]
    while v:u,v=v,divmod_poly(u,v)[1]
    factor=pow(u[-1],-1,p);gcd=[x*factor%p for x in u]
    assert len(gcd)==e+1
    numerator,rem1=divmod_poly(q,gcd);denominator,rem2=divmod_poly(r,gcd)
    assert not rem1 and not rem2 and len(numerator)==na+1 and len(denominator)==nb+1 and denominator[-1]==1
    bad=[]
    for x,y in d['rows']:
        a=sum(c*pow(x,j,p) for j,c in enumerate(numerator))%p;b=sum(c*pow(x,j,p) for j,c in enumerate(denominator))%p
        assert b
        if a*pow(b,-1,p)%p!=y:bad.append(x)
    assert len(bad)==e
    return '|'.join(','.join(map(str,part)) for part in (numerator,denominator,sorted(bad)))

@handler('Sealed Cargo')
def sealed_cargo(files):
    d=only_json(files);weights=d['weights'];n=len(weights);capacity=d['capacity'];bad=[0]*n
    for a,b in d['incompatibilities']:bad[a]|=1<<b;bad[b]|=1<<a
    sums=[0]*(1<<n);valid=[False]*(1<<n);valid[0]=True;options=collections.defaultdict(list)
    for mask in range(1,1<<n):
        bit=mask&-mask;i=bit.bit_length()-1;rest=mask^bit;sums[mask]=sums[rest]+weights[i]
        valid[mask]=valid[rest] and sums[mask]<=capacity and not (bad[i]&rest)
        if valid[mask]:options[i].append((tuple(j for j in range(n) if mask>>j&1),mask))
    for choices in options.values():choices.sort()
    @functools.lru_cache(None)
    def solve(remaining):
        if not remaining:return ()
        first=(remaining&-remaining).bit_length()-1;best=None
        for items,mask in options[first]:
            if mask&remaining!=mask:continue
            other=remaining^mask
            if best is not None and 1+(sums[other]+capacity-1)//capacity>len(best):continue
            candidate=(items,)+solve(other)
            if best is None or (len(candidate),candidate)<(len(best),best):best=candidate
        assert best is not None
        return best
    answer=solve((1<<n)-1)
    return str(len(answer))+'|'+';'.join(','.join(map(str,items)) for items in answer)

@handler('Unwritten Parities')
def unwritten_parities(files):
    d=only_json(files);n=d['width']**2;known={int(k):v for k,v in d['known'].items()};missing=[i for i in range(n) if i not in known];index={v:i for i,v in enumerate(missing)}
    rows=[];rhs=[]
    for equation in d['parities']:
        row=0;value=equation['parity']
        for cell in equation['cells']:
            if cell in known:value^=known[cell]
            else:row^=1<<index[cell]
        rows.append(row);rhs.append(value)
    solution=solve_binary(rows,rhs,len(missing));assert solution is not None
    for cell,j in index.items():known[cell]=(solution>>j)&1
    answer=''.join(str(known[i]) for i in range(n));assert crc(answer.encode())==d['checksum']
    assert all(functools.reduce(int.__xor__,(known[i] for i in r['cells']),0)==r['parity'] for r in d['parities'])
    return answer

@handler('Textile Codec')
def textile_codec(files):
    calibration=json.loads(files['codec-calibration.json']);d=json.loads(files['archive-card.json']);initial=[None]*len(calibration['possible_characters'])
    for row in calibration['witnesses']:
        value,count=collections.Counter(row['observations']).most_common(1)[0];assert count>=3;initial[row['index']]=value
    assert sorted(initial)==calibration['possible_characters']
    blocks=collections.defaultdict(set)
    for name,raw in files.items():
        if not name.endswith('.dat') or len(raw)<7:continue
        expected,length,parent=struct.unpack('>IHB',raw[:7]);runs=raw[7:]
        if len(runs)%2:continue
        table=initial[:];last=bytearray();valid=True
        for count,index in zip(runs[::2],runs[1::2]):
            if count==0 or index>=len(table) or len(last)+count>length:valid=False;break
            for _ in range(count):
                value=table.pop(index);last.append(value);table.insert(0,value)
        if not valid or len(last)!=length:continue
        # Every row of the inverse BWT table is a candidate primary row.
        rotations=[b'']*length
        for _ in range(length):rotations=sorted(bytes([last[i]])+rotations[i] for i in range(length))
        for plain in set(rotations):
            if crc(plain)!=expected or len(plain)!=69 or plain[2:3]!=b'|' or not plain[:2].isdigit():continue
            sequence=int(plain[:2]);blocks[sequence].add((parent,expected,plain[3:]))
    matches=[]
    def visit(sequence,previous,parts):
        if sequence==d['parts']:
            result=b''.join(parts)
            if previous==d['terminal_crc32'] and hashlib.sha256(result).hexdigest()==d['archive_sha256']:matches.append(result)
            return
        for parent,expected,payload in blocks[sequence]:
            if parent==(previous&255):visit(sequence+1,expected,parts+[payload])
    visit(0,0,[]);assert len(matches)==1
    return matches[0].decode('ascii')

@handler('Fractional Press')
def fractional_press(files):
    from fractions import Fraction
    d=only_json(files);value=Fraction(int(d['tag_hex'],16),1<<d['denominator_power']);weights=d['weights'];total=sum(weights);cuts=[0]
    for weight in weights:cuts.append(cuts[-1]+weight)
    answer=[]
    for _ in range(d['length']):
        scaled=value*total
        index=next(j for j in range(len(weights)) if cuts[j]<=scaled<cuts[j+1])
        answer.append(d['alphabet'][index]);value=(scaled-cuts[index])/weights[index]
    result=''.join(answer);assert 0<value<1 and crc(result.encode())==d['crc32']
    return result

@handler('Stripe Morgue')
def stripe_morgue(files):
    d=json.loads(files['rack-card.json']);groups=collections.defaultdict(list);p=d['field'];k=d['degree']+1
    for name,raw in files.items():
        if not name.endswith('.bin'):continue
        tag=raw[:d['classification_tag_bytes']];x=raw[d['classification_tag_bytes']]
        values=struct.unpack('>'+('H'*d['value_columns']),raw[d['classification_tag_bytes']+1:])
        groups[tag].append((pathlib.PurePosixPath(name).stem,x,values))
    chunks={};bad=set()
    for tag,rows in groups.items():
        columns=[];local_bad=set()
        for col in range(d['value_columns']):
            coefficients=bw_decode([(x,values[col]) for name,x,values in rows],k=k,errors=2,p=p);columns.append(coefficients)
            current_bad={name for name,x,values in rows if sum(c*pow(x,j,p) for j,c in enumerate(coefficients))%p!=values[col]}
            assert len(current_bad)==2
            if col:assert current_bad==local_bad
            else:local_bad=current_bad
        bad.update(local_bad);frame=bytes(columns[col][row] for row in range(k) for col in range(d['value_columns']))
        index,length=frame[:2];end=2+length
        assert crc(frame[:end])==int.from_bytes(frame[end:end+4],'big') and not any(frame[end+4:])
        assert index not in chunks;chunks[index]=frame[2:end].decode('ascii')
    assert sorted(chunks)==list(range(len(chunks)))
    return ''.join(chunks[i] for i in range(len(chunks)))+'|'+','.join(sorted(bad))

def phase_mesh(files):
    d = only_json(files)
    p, nodes = d['modulus'], d['nodes']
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
        votes += [(anchored + edges[anchor, mid] + edges[mid, node]) % p
                  for mid in nodes if mid not in (anchor, node)]
        ranked = collections.Counter(votes).most_common()
        assert ranked[0][1] > ranked[1][1]
        phases[node] = ranked[0][0]
    false = sorted(r['id'] for r in d['readings']
                   if (phases[r['b']] - phases[r['a']]) % p != r['delta'])
    assert len(false) == d['faults']
    # Every node must also be supported by the modal prediction from all other nodes.
    for node in nodes:
        votes = collections.Counter((phases[other] + edges[other, node]) % p for other in nodes if other != node)
        assert votes.most_common(1)[0][0] == phases[node]
    return ','.join(str(phases[n]) for n in nodes) + '|' + ','.join(false)


def fragment_pool(files):
    d = only_json(files)
    frames = collections.defaultdict(lambda: collections.defaultdict(list))
    totals = {}
    for text in d['pages']:
        b = bytes.fromhex(text)
        if crc(b[:-4]) != int.from_bytes(b[-4:], 'little'):
            continue
        frame, part, total = struct.unpack_from('<IBB', b)
        totals[frame] = total
        frames[frame][part].append(b[6:-4])
    known = {}
    for fid, parts in frames.items():
        total = totals[fid]
        if sorted(parts) != list(range(total)):
            continue
        for choice in itertools.product(*(parts[i] for i in range(total))):
            frame = b''.join(choice)
            if len(frame) != 38 or crc(frame[:-4]) != int.from_bytes(frame[-4:], 'little'):
                continue
            if hashlib.blake2s(frame[:22], digest_size=12).digest() != frame[22:34]:
                continue
            seq = int.from_bytes(frame[:2], 'little')
            known[frame[22:34].hex()] = (seq, frame[2:14].hex(), frame[14:22])
    current, chain, seen = d['terminal'], [], set()
    while current != '0' * 24:
        assert current not in seen
        seen.add(current)
        row = known[current]
        chain.append(row)
        current = row[1]
    chain.reverse()
    assert [row[0] for row in chain] == list(range(len(chain)))
    result = b''.join(row[2] for row in chain).decode('ascii')
    assert hashlib.sha256(result.encode()).hexdigest() == d['answer_sha256']
    return result



def causal_order(files):
    d = only_json(files)
    grouped = sorted(d['groups'], key=lambda g: g['slot_sum'])
    candidates = []
    occupied = 0
    for group in grouped:
        size = len(group['members'])
        positions = list(range(occupied, occupied + size))
        # The sum is the minimum possible among the still-unoccupied positions.
        # Therefore this entire group must occupy exactly this contiguous block.
        assert sum(positions) == group['slot_sum']
        ranks = {name: i + 1 for i, name in enumerate(sorted(group['members']))}
        options = []
        for order in itertools.permutations(group['members']):
            pos = dict(zip(order, positions))
            if sum(ranks[name] * pos[name] for name in order) != group['weighted']:
                continue
            if any(a in pos and b in pos and pos[a] >= pos[b] for a, b in d['precedence']):
                continue
            options.append(order)
        assert options
        candidates.append(options)
        occupied += size
    solutions = []
    for choice in itertools.product(*candidates):
        order = sum((list(g) for g in choice), [])
        pos = {name: i for i, name in enumerate(order)}
        if any(pos[a] >= pos[b] for a, b in d['precedence']):
            continue
        answer = ','.join(order)
        if crc(answer.encode()) == d['order_crc32']:
            solutions.append(answer)
    assert len(solutions) == 1
    return solutions[0]


def twofold_inventory(files):
    d = only_json(files)
    items = d['items']
    split = len(items) // 2
    limits = d['class_counts']
    target_counts = sum(n << (4 * i) for i, n in enumerate(limits))
    def subsets(part):
        states = [(0, 0, 0, 0)]
        for i, item in enumerate(part):
            cls = item['class']
            extra = []
            for mass, flux, counts, mask in states:
                if (counts >> (4 * cls)) & 15 >= limits[cls]:
                    continue
                extra.append((mass + item['mass'], flux + item['flux'],
                              counts + (1 << (4 * cls)), mask | (1 << i)))
            states.extend(extra)
        return states
    left = {(mass, flux, counts): mask for mass, flux, counts, mask in subsets(items[:split])}
    found = []
    for mass, flux, counts, mask in subsets(items[split:]):
        key = (d['total_mass'] - mass, d['total_flux'] - flux, target_counts - counts)
        if key in left:
            full = left[key] | (mask << split)
            selection = [item for i, item in enumerate(items) if full >> i & 1]
            assert sum(x['mass'] for x in selection) == d['total_mass']
            assert sum(x['flux'] for x in selection) == d['total_flux']
            assert [sum(x['class'] == i for x in selection) for i in range(5)] == limits
            found.append(','.join(sorted(x['id'] for x in selection)))
    assert len(found) == 1
    return found[0]


HANDLERS.update({"Phase Mesh": phase_mesh, "Fragment Pool": fragment_pool,
                 "Causal Order": causal_order, "Twofold Inventory": twofold_inventory})


# ---------------------------------------------------------------------------
# Evidence transport: trusted dispatch chain, SHAKE256, and bounded PLR4 parser.
# ---------------------------------------------------------------------------
class EvidenceReader:
    def __init__(self, source, outdir):
        self.outdir = outdir
        self.con = read_only(source)
        self.meta = json.loads(self.con.execute('SELECT value FROM configuration').fetchone()[0])
        known = {}
        for seq, rev, parent, digest, body, checksum, state in self.con.execute('SELECT * FROM journal'):
            if crc(body) != checksum:
                continue
            calculated = hashlib.sha256(struct.pack('>HH', seq, rev) + bytes.fromhex(parent) + body).hexdigest()[:32]
            if calculated != digest:
                continue
            row = (seq, rev, parent, body)
            assert digest not in known or known[digest] == row
            known[digest] = row
        chain, seen, current = [], set(), self.meta['terminal']
        while current != '0' * 32:
            assert current not in seen, 'cycle in dispatch journal'
            seen.add(current)
            row = known[current]
            chain.append((current, row))
            current = row[2]
        chain.reverse()
        assert [row[0] for digest, row in chain] == list(range(len(chain)))
        self.dispatch = b''.join(row[3] for digest, row in chain).decode('utf-8')
        (outdir / 'dispatch.txt').write_text(self.dispatch, encoding='utf-8')
        audit = {'terminal': self.meta['terminal'], 'valid_journal_rows': len(known),
                 'dispatch': self.dispatch,
                 'chain': [{'digest': digest, 'sequence': row[0], 'revision': row[1],
                            'parent': row[2], 'payload_hex': row[3].hex()} for digest, row in chain]}
        (outdir / 'dispatch_audit.json').write_text(json.dumps(audit, indent=2), encoding='utf-8')
        self.package_audit = []
        print('DISPATCH:', self.dispatch, flush=True)

    def get_sequence(self, sequence, previous):
        by_part = collections.defaultdict(list)
        totals, rejected = set(), 0
        rows = self.con.execute('SELECT rowid,part,total,payload,crc FROM archive WHERE sequence=?', (sequence,))
        for rowid, part, total, body, checksum in rows:
            if crc(body) != checksum:
                rejected += 1
                continue
            totals.add(total)
            by_part[part].append((rowid, body))
        assert len(totals) == 1
        total = totals.pop()
        assert sorted(by_part) == list(range(total))
        matches = {}
        for choice in itertools.product(*(by_part[i] for i in range(total))):
            cipher = b''.join(body for rowid, body in choice)
            key_material = self.meta['domain'].encode('ascii') + struct.pack('>I', sequence) + previous.encode('utf-8')
            stream = hashlib.shake_256(key_material).digest(len(cipher))
            compressed = xor(cipher, stream)
            decoder = zlib.decompressobj()
            try:
                plain = decoder.decompress(compressed) + decoder.flush()
            except zlib.error:
                continue
            if not decoder.eof or decoder.unused_data or decoder.unconsumed_tail:
                continue
            if not (plain.startswith(b'PLR4') or re.fullmatch(rb'BYPASS_CTF\{[^{}\r\n]+\}', plain)):
                continue
            matches[plain] = {'sequence': sequence, 'parts': total, 'crc_rejected_rows': rejected,
                              'selected_rowids': [rowid for rowid, body in choice],
                              'ciphertext_bytes': len(cipher), 'plaintext_bytes': len(plain),
                              'ciphertext_sha256': hashlib.sha256(cipher).hexdigest(),
                              'plaintext_sha256': hashlib.sha256(plain).hexdigest(),
                              'previous_utf8_sha256': hashlib.sha256(previous.encode('utf-8')).hexdigest()}
        assert len(matches) == 1, ('non-unique or failed package recovery', sequence, len(matches))
        plain, audit = next(iter(matches.items()))
        self.package_audit.append(audit)
        (self.outdir / 'package_audit.json').write_text(json.dumps(self.package_audit, indent=2), encoding='utf-8')
        directory = self.outdir / 'records' / f'{sequence:02d}'
        directory.mkdir(parents=True, exist_ok=True)
        (directory / ('package.plr' if plain.startswith(b'PLR4') else 'flag.txt')).write_bytes(plain)
        return plain

    def unpack(self, sequence, plain):
        assert plain[:4] == b'PLR4'
        offset, entries = 4, []
        directory = self.outdir / 'records' / f'{sequence:02d}'
        def take(size):
            nonlocal offset
            assert 0 <= size <= len(plain) - offset, 'truncated PLR4'
            value = plain[offset:offset + size]
            offset += size
            return value
        while offset < len(plain):
            header_length, file_count = struct.unpack('>II', take(8))
            header = json.loads(take(header_length))
            record_index = len(entries)
            (directory / f'header_{record_index}.json').write_text(json.dumps(header, indent=2), encoding='utf-8')
            files = {}
            for _ in range(file_count):
                name_length, size = struct.unpack('>HI', take(6))
                name = take(name_length).decode('utf-8')
                body = take(size)
                relative = pathlib.PurePosixPath(name)
                assert name and not relative.is_absolute() and '..' not in relative.parts
                assert '\\' not in name and ':' not in name and name not in files
                destination = directory / f'record_{record_index:02d}' / name
                assert destination.resolve().is_relative_to(directory.resolve())
                destination.parent.mkdir(parents=True, exist_ok=True)
                destination.write_bytes(body)
                files[name] = body
            entries.append((header, files))
        assert offset == len(plain)
        return entries

    def solve(self):
        previous, answers = self.dispatch, []
        for sequence in range(1, self.meta['count'] + 1):
            plain = self.get_sequence(sequence, previous)
            if re.fullmatch(rb'BYPASS_CTF\{[^{}\r\n]+\}', plain):
                assert sequence == self.meta['count'], 'flag occurred before the declared final package'
                flag = plain.decode('ascii')
                (self.outdir / 'flag.txt').write_bytes(plain)
                print('FLAG:', flag, flush=True)
                return flag, answers
            entries = self.unpack(sequence, plain)
            current = []
            for header, files in entries:
                record = header['record']
                if record not in HANDLERS:
                    raise ValueError('Unsupported record: ' + record)
                started = time.monotonic()
                answer = HANDLERS[record](files)
                assert isinstance(answer, str)
                current.append(answer)
                print(f'PACKAGE {sequence:02d}: {record}: solved ({len(answer)} answer characters, '
                      f'{time.monotonic() - started:.3f}s)', flush=True)
            previous = '\n'.join(current)  # Exactly LF, without a trailing LF.
            answers.append({'sequence': sequence, 'records': [h['record'] for h, files in entries],
                            'answers': current, 'previous_for_next': previous})
            (self.outdir / 'evidence_answers.json').write_text(json.dumps(answers, indent=2), encoding='utf-8')
        raise ValueError('All packages decoded without a final flag')


class Tee:
    def __init__(self, *streams):
        self.streams = streams

    def write(self, text):
        for stream in self.streams:
            stream.write(text)
        return len(text)

    def flush(self):
        for stream in self.streams:
            stream.flush()


def main(argv=None):
    parser = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    parser.add_argument('archive', type=pathlib.Path, help='original Boston_Ash_Archive.sqlite')
    parser.add_argument('--out', type=pathlib.Path, default=pathlib.Path('boston_ash_recovered'),
                        help='empty output directory (default: boston_ash_recovered)')
    args = parser.parse_args(argv)
    if not __debug__:
        parser.error('Do not use -O: this solver requires its integrity assertions.')
    if sys.version_info < (3, 10):
        parser.error('Python 3.10 or newer is required.')
    source, outdir = args.archive.resolve(), args.out.resolve()
    if not source.is_file():
        parser.error('Input file does not exist: ' + str(source))
    if outdir.exists() and (not outdir.is_dir() or any(outdir.iterdir())):
        parser.error('Output directory must be empty: ' + str(outdir))
    outdir.mkdir(parents=True, exist_ok=True)
    started = time.monotonic()
    with (outdir / 'solver.log').open('w', encoding='utf-8') as log:
        with contextlib.redirect_stdout(Tee(sys.stdout, log)), contextlib.redirect_stderr(Tee(sys.stderr, log)):
            print('SOURCE:', source, flush=True)
            source_info = inspect_database(source)
            print('SOURCE SHA256:', source_info['sha256'], flush=True)
            stages = []
            def stage(name, function, *arguments):
                begin = time.monotonic()
                print('\n=== ' + name + ' ===', flush=True)
                result = function(*arguments)
                stages.append({'name': name, 'seconds': round(time.monotonic() - begin, 6)})
                return result
            inner = stage('Outer sectors', recover_outer, source, outdir)
            inner_info = inspect_database(inner)
            linked = stage('Journal pages', recover_journal, outdir)
            linked_info = inspect_database(linked)
            token = stage('32 linked objects', recover_objects, linked, outdir)
            evidence = stage('Sealed evidence', unseal_evidence, source, outdir)
            evidence_info = inspect_database(evidence)
            reader = EvidenceReader(evidence, outdir)
            try:
                flag, answers = stage('Sequential evidence packages', reader.solve)
            finally:
                reader.con.close()
            report = {'source': source_info, 'python': sys.version,
                      'databases': {'inner.sqlite': inner_info, 'linked_volume.bin': linked_info,
                                    'evidence.sqlite': evidence_info},
                      'stages': stages, 'outer_stripes': source_info['tables']['stripe_hash'],
                      'journal_pages': inner_info['tables']['page_map'],
                      'linked_objects': linked_info['tables']['catalog'],
                      'evidence_packages': len(reader.package_audit),
                      'solved_records': sum(len(r['records']) for r in answers),
                      'archive_token': token.decode('ascii'), 'dispatch': reader.dispatch,
                      'final_sequence': reader.package_audit[-1]['sequence'],
                      'flag': flag, 'flag_sha256': hashlib.sha256(flag.encode('ascii')).hexdigest(),
                      'seconds': round(time.monotonic() - started, 6)}
            # Derive counts from the source rather than relying on explanatory constants.
            report['outer_stripes'] = source_info['tables']['stripe_hash']
            (outdir / 'verification_report.json').write_text(json.dumps(report, indent=2), encoding='utf-8')
            print('\nCOMPLETE:', report['solved_records'], 'record answers; final package', report['final_sequence'], flush=True)
            print(flag, flush=True)
            print('Results and checks:', outdir, flush=True)
    return 0


if __name__ == '__main__':
    try:
        raise SystemExit(main())
    except (AssertionError, ValueError, KeyError, OSError, sqlite3.Error) as error:
        print('RECOVERY FAILED:', type(error).__name__ + ':', str(error), file=sys.stderr)
        raise SystemExit(1) from error
```
