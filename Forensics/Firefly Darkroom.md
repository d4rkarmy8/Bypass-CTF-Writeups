# Firefly Darkroom

## Result

**The supplied challenge is solvable.** The final flag recovered from the terminal packet is:

```text
BYPASS_CTF{wh47_7h3_l19h7_l3f7_83h1nd}
```

This is not a guessed flag or a string taken from an unrelated image. It is the UTF-8 plaintext produced by decoding packet 19 after solving all 36 records in packets 1–18. The complete solver starts from the original uploaded BMP; it does not load the answer transcript, saved plaintext packets, or a hardcoded flag.

The challenge has three major parts:

1. Align twelve pairs of photographic exposures and recover a 60-byte token from signed, one-unit channel changes.
2. Use the token to recover another BMP, then extract its 57-byte dispatch.
3. Solve eighteen pairs of mathematical/image-reconstruction records, using each pair's canonical answers to unlock the next packet.

The code is included in full at the end of this document and supplied separately as `solve_firefly_darkroom.py`.

## Reproduction

Use Python 3.11 or later with NumPy, Pillow, SciPy, and Beautiful Soup:

```bash
python -m pip install -r requirements.txt
python solve_firefly_darkroom.py Firefly_Darkroom.bmp --output-dir recovered
```

The solution ZIP includes the original input, so those commands work from its extracted directory. Paths containing spaces must be quoted.

The complete run was tested locally under Python 3.13.5. `requirements-tested.txt` records the exact installed dependency versions; `requirements.txt` permits the resolver to choose versions compatible with the user's Python installation. The solver uses no network requests, GUI automation, external executable, browser, or external sky catalogue. Embedded HTML/JSON is parsed as data, not executed.

Successful output ends with:

```text
VERIFIED FLAG: BYPASS_CTF{wh47_7h3_l19h7_l3f7_83h1nd}
All 36 records solved, 19 packets decoded; six negative tests passed.
```

Do not invoke Python with `-O`: assertions are intentionally used to check recovered values against the puzzle's constraints.

The output directory contains the recovered BMP, exposure calibration parameters, dispatch, decrypted HTML packets, complete canonical answer transcript, final flag, and machine-readable verification report.

---

## 1. Inspect the original BMP rather than trusting its displayed image

The file's visible image is only a small fraction of its contents.

| Property | Observed value |
|---|---|
| Actual file length | 641,826 bytes |
| File-header `bfSize` | 39,798 bytes |
| Raster dimensions | 576 × 23 |
| Pixel format | Uncompressed, 24-bit |
| Pixel-data offset | 54 |
| Stored row stride | 1,728 bytes |
| End of ordinary pixel data | 39,798 |
| Trailer magic at that offset | `SNTRAIL1` |
| Trailer JSON length | 6,529 bytes, little-endian length field |
| Encrypted archive offset | 46,339 |
| Encrypted archive length | 595,487 bytes |

Original SHA-256:

```text
8d12f9ce99763ae8c740de29db78fe94400696fda92526ce1fb7ca87179cbf6b
```

For a 24-bit uncompressed BMP, calculate the padded row stride and raster end:

```python
stride = ((width * 24 + 31) // 32) * 4
pixel_end = pixel_offset + abs(height) * stride
```

Here the raster end happens to equal the outer file header's declared size. Do not discard everything after that size: the trailer is the principal evidence.

Its structure is:

```text
"SNTRAIL1"                8 bytes
JSON length              uint32 little-endian
JSON                     exactly that many bytes
encrypted archive        all remaining bytes
```

The JSON specifies the exposure layout, unchanged calibration anchors, readout positions, and archive derivation. No password brute force is needed.

### Coordinate convention

The outer BMP stores positive height, so its raw raster is bottom-up. Pillow presents the decoded image top-left-first, which matches the metadata's coordinates. Its decoded array is RGB, not the BMP file's raw BGR byte order.

Confusing row/column order, storage orientation, or channel order makes the one-unit differences meaningless.

## 2. Recover the twelve exposure fragments

Each panel occupies 48 columns:

```text
reference: 23 columns | gap: 2 columns | negative: 23 columns
```

For panel `i`:

```python
reference = rgb[:, 48*i : 48*i+23]
negative  = rgb[:, 48*i+25 : 48*i+48]
```

The second exposure has undergone two transformations.

### 2.1 Spatial calibration

Let `u = (row, column)` in the reference. Test whether to swap its coordinates, independently choose signs ±1, and apply a cyclic translation modulo 23:

```text
negative_coordinate = (signed_permutation(u) + shift) mod 23
```

There are only eight signed axis arrangements. For each one, the first anchor determines the shift. Check that every remaining anchor maps exactly. Each panel has one valid spatial calibration.

### 2.2 Channel calibration

Test the six RGB permutations. For each negative output channel `j`, use the first unchanged anchor to calculate:

```text
offset[j] = negative[j] - reference[permutation[j]] mod 256
```

Verify that the same permutation and offsets explain every anchor. Again, each panel has one valid calibration.

### 2.3 Read the signed changes

For each listed reference position `(r,c)`, the intended original channel is:

```python
channel = (r + c) % 3
```

Map the position through the recovered spatial transform. Locate the negative channel carrying that reference channel using `permutation.index(channel)`. Undo the additive offset:

```python
difference = (
    negative[mapped_row, mapped_col, negative_channel]
    - channel_offset[negative_channel]
    - reference[r, c, channel]
) % 256
```

Interpret only:

```text
difference 1   -> bit 1
difference 255 -> bit 0  (that is, -1 modulo 256)
```

Every listed position satisfies one of those two cases. Pack bits MSB-first. Each panel yields 40 bits, or five bytes.

| Panel | Recovered five bytes |
|---:|---|
| 0 | `bf180f4a12` |
| 1 | `49a7a685af` |
| 2 | `5b9ebcc25c` |
| 3 | `d2c89f4cfb` |
| 4 | `bda65e0f74` |
| 5 | `3574b00d89` |
| 6 | `00e1d3a843` |
| 7 | `2a8d19a944` |
| 8 | `11a3ed0a15` |
| 9 | `2ac4cdf39b` |
| 10 | `9192b00c1c` |
| 11 | `f343e7bc1e` |

Concatenate in panel order and convert to lowercase hexadecimal. The resulting **120-character ASCII token** is:

```text
bf180f4a1249a7a685af5b9ebcc25cd2c89f4cfbbda65e0f743574b00d8900e1d3a8432a8d19a94411a3ed0a152ac4cdf39b9192b00c1cf343e7bc1e
```

This ASCII representation, not the underlying 60 bytes, is the input to SHA-256.

## 3. Decrypt the embedded archive

The metadata defines:

```text
key   = SHA256(ASCII token)
nonce = hex-decode("5da0aa137d8d3a808932133c761a12ff")
block(counter) = HMAC-SHA256(key, nonce || uint32be(counter))
```

Start the counter at zero, concatenate enough 32-byte blocks, and truncate to the ciphertext length. XOR with the archive ciphertext, then inflate the result with zlib.

```python
key = hashlib.sha256(token.encode("ascii")).digest()
stream = b"".join(
    hmac.new(key, nonce + struct.pack(">I", i), hashlib.sha256).digest()
    for i in range((len(ciphertext) + 31) // 32)
)
compressed = bytes(a ^ b for a, b in zip(ciphertext, stream))
stage2 = zlib.decompress(compressed)
```

The result is another BMP, 653,271 bytes long. Its SHA-256 exactly matches the hash supplied in the outer metadata:

```text
e5f1e4e75a46006e495716901732bbf0ca65494344f7a3351361b707fb0d8ed0
```

**Terminology:** HMAC is used here to generate a keystream. The format does not supply a separate HMAC authentication tag. Verification comes from the successful decompression, expected length, and embedded SHA-256 comparison.

## 4. Extract the second carrier's dispatch

The recovered BMP has width 256 and signed height −128, meaning its raw rows are already top-down. The two 128 × 128 exposures occupy the left and right halves.

Its raster ends at:

```text
54 + 256 × 128 × 3 = 98,358 = 0x18036
```

Unlike the outer BMP, its `bfSize` includes the appended data. Locate the trailer from the calculated raster end, not from `bfSize`.

The trailer starts with:

```text
"BMF3"                   4 bytes
control JSON length      uint32 big-endian, value 742
control JSON             742 bytes
19 length-prefixed encrypted packets
```

Each packet has a four-byte big-endian length followed by exactly that many ciphertext bytes. The parser ends exactly at the file's actual end.

The dispatch is encoded using blue-channel changes between the two exposures. There are 24 sample positions per row:

```python
y = 4 + 6 * row
x = 3 + 5 * column
```

A blue-channel change at `x=1` on the same row is a calibration bit. For every sample:

```python
bit = int(exposed[y, x, 2] != reference[y, x, 2]) ^ calibration
```

Read exactly the control record's `bits = 456`, pack MSB-first, and obtain 57 bytes:

```text
DISPATCH-90D59F51732F85855AFB79EC7795D639ABC293BECE11DE3D
```

Its CRC32 is **753699916**, matching the control JSON. Reading additional raster rows introduces padding; that padding is not part of the dispatch key.

## 5. Decode the chained packets

The control record gives domain `SN`, one-based packet numbers, and this stream definition:

```text
seed = ASCII("SN") || uint32be(sequence) || UTF8(previous)
stream = SHAKE256(seed, ciphertext_length)
plaintext = zlib_decompress(ciphertext XOR stream)
```

For packet 1, `previous` is the exact dispatch above.

Each of packets 1–18 contains two HTML `<article>` records. The article text gives the puzzle and canonical serialization. Its `application/json` block contains observations and, where needed, base64-encoded images or binary files.

After solving a packet:

```python
previous = answer_1 + "\n" + answer_2
```

There is **one LF between answers and no trailing LF**. Printed article order matters. Do not join with CRLF, append a terminal newline, add spaces, or JSON-encode this string.

Packet 19 contains the final UTF-8 flag instead of another record pair.

Ciphertext sizes, in sequence order:

```text
2149, 3326, 5465, 3164, 7804, 4233, 100369, 2037, 3055,
355124, 1749, 5999, 11099, 17999, 12119, 7044, 3187, 8119, 46
```

The next packet is also a useful consistency check: a wrong answer changes the SHAKE256 stream and fails to yield the next valid compressed record. It does not replace the checks within each puzzle; the solver performs both.

---

## 6. Solve all eighteen record pairs

Each subsection names the exact record and the corresponding implementation. Appendix A preserves every full canonical answer; Appendix B contains the complete program. The following explains how those answers are derived rather than merely replaying them.

### Packet 01 — constraints and damaged projections

**Fragmented Seating — `solve_seating`.** Give each of ten attendees a domain of slots 0–9. All attendee pairs must occupy distinct slots. Translate the exact `before`, `distance`, `parity`, and minimum `gap` observations into binary compatibility matrices. Enforce arc consistency, then branch on the smallest remaining domain. Search for a second solution as a uniqueness check. The unique slot order is:

```text
AKUQ7X,FVPHXS,SPG4RM,2M8PEL,9DMWHQ,M22J9H,YJZ96B,T6MSEG,CN6HKY,WXFT86
```

**Projection Calc — `projection_L1`.** There are 36 unknown integer cells in 0–3. Preserve all row and column totals as exact constraints. Introduce positive and negative residual variables for the 60 signed projections and minimize their total absolute residual with `scipy.optimize.linprog`. On this instance the recovered cells are integral to numerical precision. Round them, then re-evaluate the original equations and require exactly seven false readings:

```text
323111023131023233100303023022223012|H01,H28,H31,H40,H43,H49,H58
```

The LP is a candidate-recovery technique, not a general proof that every corrupted projection problem has an integral relaxation. Exact post-validation and successful next-packet decoding confirm this instance.

### Packet 02 — calibrated film and finite-field affine recovery

**Calibration Film — `solve_calibration`.** Recover each red-channel nibble prototype from its noisy calibration triple. Undo each film row's recorded left rotation by rolling right. Classify red values by nearest prototype; green/blue are references. Pack high nibble first, trim to the declared 491 bytes, verify the archive digest, and return its 48 ASCII bytes at offset 256.

**Composite Register — `solve_composite`.** Model the six-dimensional export over F257 using an augmented constant column. Sample seven probe rows and solve the modular linear system. Score each candidate against all probe cells until the model accounts for exactly the five altered cells. Invert its affine map on all target blocks, remove terminal zero padding, and verify the answer's SHA-256.

The modular solver performs Gaussian elimination with inverses modulo the prime. It rejects rank-deficient or inconsistent systems.

### Packet 03 — binary parity and a transformed walk

**Unwritten Parities — `solve_parities`.** Treat the 13 × 13 image as 169 unknown bits. Add equations for known cells and supplied parity observations, then solve over GF(2). The reconstructed row-major ASCII digits have CRC32 **216834984**, matching the record.

**Walking Survey — `solve_walking`.** Enumerate the eight rotated/reflected direction mappings and every possible start on the finite map. Simulate the complete walk; reject out-of-bounds steps and require exactly seven false terrain observations. Check the supplied answer hash. The endpoints are:

```text
8,18|7,18
```

### Packet 04 — anonymous point-cloud registration and circular fragments

**Anonymous Scans — `solve_scans`.** For each scan, enumerate all 48 signed 3-D axis permutations. Build a histogram of translations `global_point - transformed_local_point`. The correct orientation and translation produce exactly 21 matching points. Require a unique candidate and serialize source-axis indices, signs, and translation exactly as specified.

**Overlapping Export — `solve_overlapping`.** Undo each 16-cell fragment's left rotation and place it into the circular 101-cell source using its recorded start. Check every overlap rather than overwriting contradictory data. Read the requested indices and verify the digest.

### Packet 05 — false survey clusters and network reconstruction

**Meridian Ash: Broken Datum — `solve_meridian`.** For each of three 2-D frames, enumerate signed coordinate permutations and allowed integer scales. A translation histogram identifies the model supported by ten genuine control ties. Mark all other controls corrupt.

Transform every range station into the global frame. Subtract squared-distance equations to eliminate the beacon's quadratic term. Solve station triples for integer candidates within the stated bounds. The correct beacon has exactly 19 supporting ranges:

```text
68,1260
```

The answer also includes every bad control and range ID. A substantial false-beacon cluster is deliberately present; selecting the most visually convincing group is not sufficient.

**Network Projection — `solve_network`.** Recover the exported vertex permutation by consensus among the label calibrations, discarding two damaged observations. For each of 25 output channels, fit a binary adjacency row with an L1 residual model. Enforce no self-loop, round and verify the stated error budget, then require the complete adjacency matrix to be symmetric. Serialize the edge list and exported-slot permutation.

### Packet 06 — relative 3-D datums and a noisy bit bus

**Relative Datum — `solve_relative`.** Begin with F0 as the identity. Traverse the frame-overlap network and fit each unknown signed permutation, scale, and translation using ten of thirteen exact ties per frame pair. Verify the full overlap graph.

Transform the stations globally. For each nondegenerate set of four stations, solve the differenced squared-range equations using integer determinants. Require an in-bounds integer point supported by exactly 17 ranges. The genuine beacon is:

```text
-258,1059,-948
```

The coherent 15-range false beacon must not be accepted. The answer lists all damaged ties and ranges.

**Rotated Bit Bus — `solve_bitbus`.** For each exported bit, compare every source bit under both possible fixed polarities across the known probes. Recover the unique minimum-error mapping, require a full permutation and nine total bad bits, then undo it on the targets. Decode each 32-bit word little-endian and verify the message hash.

### Packet 07 — global mosaic constraints and a mirror decoy

**Mosaic of Salt: Damaged Tesserae — `build_mosaic`, `solve_mosaic_model`.** Generate four clockwise orientations for each of 49 PPM tiles. Do not allow reflections. Read the 22 non-corner pixels on each side clockwise around the tile.

Two interior edges are compatible when the total absolute RGB difference, reversing the second edge sequence, is at most 228. Dark edges, with every channel at most 6, must face the exterior and cannot face another tile. Use the fixed top-left tile `WSYCY3GA`.

Represent candidate tile-orientations with bitsets. Propagate adjacency compatibility, one-use-per-tile constraints, and tiles that have only one possible location. On this instance propagation solves the arrangement at the root; searching for a second solution confirms uniqueness. Greedy nearest-edge matching is unsafe because motifs repeat.

**Shifted Scanlines — `solve_scanlines`.** The genuine second scan is left-shifted by `symbol_index + 1`. Test each alphabet symbol, undo that shift, and require exactly 15 mismatches. The third scan is a mirror decoy and must not replace the genuine second scan.

### Packet 08 — weighted coloring and edit-corrupted strings

**Interference Spectrum — `solve_spectrum`.** Solve a 21-vertex weighted four-coloring problem using propagation and branch-and-bound. Adjacent vertices must have different channels. Lower-bound the remaining cost by the minimum legal channel cost per vertex. Compare complete solutions by cost, then full vector lexicographically:

```text
981|302332130012120201123
```

**Scarred Inscription — `solve_inscriptions`.** Each original has length 23. Start from an insertion-damaged, 24-character copy. Delete each possible character, then enumerate one substitution over the allowed alphabet. A CRC32 match identifies a candidate original. Require all nine damaged copies to have Levenshtein distance at most two. Reconstruct all twelve originals and concatenate in index order.

### Packet 09 — anonymous registries and landmark consensus

**Matching Vault — `solve_matching`.** Infer the five-channel signed permutation and offsets by calibration consensus, tolerating the two damaged calibration vectors. Transform each left record and uniquely match it to the right record agreeing in four of five channels. Verify a bijection across all 23 objects; serialize sorted `leftID:rightID` pairs.

**Anonymous Landmarks — `solve_landmarks`.** Enumerate signed 2-D coordinate permutations and integer scales 2–5. A translation-vote histogram separates 22 exact landmark matches from 13 unrelated detections. Return the sorted matching base IDs and verify their hash.

### Packet 10 — serpentine transport and individually valid false plates

**Serpentine Film — `solve_serpentine`.** Restore rows by `y`, reverse odd rows, decode each row mask by XOR with 17, and unmask the pixels. Read the requested alphabet indices and check the resulting message digest.

**Glass Orchard: False Plates — `solve_plates`.** Work explicitly in BGR channel order. Enumerate all occurrences of each of the three exact fiducial colors. Candidate triads must define equal-length, perpendicular, axis-aligned integer basis vectors with the logical grid in bounds.

Read logical cells `(x,y)` with `x,y = 1..15` in row-major order. Test each channel phase `c`:

```text
channel = (x + 2*y + c) mod 3
bit = (exposed_Bgr[channel] XOR reference_Bgr[channel]) AND 1
```

Pack MSB-first and validate the 26-byte frame: part index, length 20, twenty ASCII bytes, then big-endian CRC32 of the first 22 bytes.

All four plates yield individually valid frames:

| Plate | Part | Text |
|---:|---:|---|
| 0 | 2 | `EDAP2HKQ3RE8TL6ZNZRC` |
| 1 | 0 | `NXNPVM9EQQQ6GN87BLYL` |
| 2 | 1 | `882XVCCUGFBZD9PQN5PG` |
| 3 | 1 | `YD4P2PMPZTBKDC25SPFT` |

The last row is a deliberately CRC-valid alternate part. The **combined** CRC32, **844275313**, selects the genuine three-part message:

```text
NXNPVM9EQQQ6GN87BLYL882XVCCUGFBZD9PQN5PGEDAP2HKQ3RE8TL6ZNZRC
```

An individual frame checksum alone does not establish that a fragment belongs to the final message.

### Packet 11 — a hidden interaction and optimal sequence alignment

**Interaction Ghost — `solve_interaction`.** Test all 15 feature pairs. For each, augment the six affine features and constant with their product, fit bounded coefficients using L1 residual minimization, and re-evaluate the exact integer model. Require exactly 14 false samples and a nonzero interaction.

The correct interaction is between zero-based features 3 and 4. The intercept, six coefficients, and interaction coefficient are:

```text
2,-8,3,12,-7,-13,-14,6
```

**Sequence Alignment — `solve_alignment`.** Compute a suffix dynamic program over the two full sequences using the supplied substitution, deletion, and insertion costs. Reconstruct an optimal operation string greedily among optimal continuations in lexicographic order `D < I < M`. The minimum cost is **166**. Both input sequences must be consumed completely.

### Packet 12 — an anchored trajectory and circular convolution

**Trajectory Forge — `solve_trajectory`.** Use the anchored position and candidate detections at the first two positive ticks. Solve the two equations per axis:

```text
position(t) - origin = velocity*t + acceleration*t*(t-1)/2
```

Reject nonintegral parameters or parameters outside the bounds. Require the resulting trajectory to appear in every frame, not merely a large subset. The six parameters are:

```text
-1385,-758,-17,-5,1,0
```

Serialize all predicted coordinates chronologically after those parameters.

**Circular Multiplication — `solve_circular`.** Turn each 17-cell probe into a circulant matrix over F257 and solve the stacked linear system for the common convolution kernel. Build the kernel's circulant operator and solve for every target block. Strip terminal zero padding and verify the ASCII answer hash.

### Packet 13 — noisy constellations and binary affine calibration

**Cold Constellation: Twin Plates — `solve_constellation`.** Use only the supplied simulated catalogue. Represent 2-D coordinates as complex numbers, so a similarity transform is `a*z + t`; conjugating `z` accounts for the allowed reflection.

Choose the farthest pair of the five observed fiducials. Enumerate ordered pairs from the 60 candidate catalogue IDs and both reflection states. Fit the two-point transform, enforce scale bounds, and use the other three fiducials to reject false fits. Refine by least squares.

Apply surviving transforms to the catalogue and match detections using a KD-tree. Require exactly 42 genuine nonfiducial matches, distinct detections, and the stated Euclidean tolerance; jointly refine all genuine correspondences. The five actual fiducial IDs are:

```text
S0054,S0624,S0649,S0688,S0737
```

**Binary Lattice — `solve_binary_lattice`.** Augment each 20-bit input with a constant bit. Use deterministic sampling and bit-packed Gaussian elimination to propose all output parity masks simultaneously. Score each output bit against all 95 traces and retain models within its fault budget. The accepted calibration has nine total false bits. Invert the 20 × 20 binary linear part for all 47 captured values, preserving five lowercase hexadecimal digits per result.

### Packet 14 — redundant phase cycles and three-channel parity

**Phase Mesh — `solve_phase`.** With the anchored phase fixed, estimate each other phase from all two-hop paths through a third node. Take the supported modular consensus, then check every one of the 1,485 measured edge differences against the resulting 55 phases. Exactly **260** readings disagree, as specified. Output phases in supplied node order and corrupted edge IDs in sorted order.

**Three-Plane Watermark — `solve_watermark`.** Decode the raw RGB raster. At each ordered fiducial, XOR the three least-significant channel bits to obtain one message bit. Pack MSB-first, decode ASCII, and check the supplied digest.

### Packet 15 — exact rational perspective and a hidden hierarchy

**Perspective Survey — `solve_perspective`.** Linearize the eight unknown homography parameters using the fixed denominator constant 101. Fit candidate models from four observations, identify the consensus, then redo the accepted fit using exact rational arithmetic. Require no more than five false correspondences.

Test every integer source coordinate in `[1,11]^2` against the unlabelled photograph using exact fractions. The unique recovered coordinate is:

```text
7,11
```

**Hidden Dendrite — `solve_dendrite`.** Each leaf pair has seven measurements, five genuine. Recover its true dissimilarity by the repeated value. Process distinct heights in ascending order with union-find; each height joins exactly two existing clusters. Verify every cross-cluster leaf distance at each merge. Serialize all 31 internal clusters, not just the root or adjacent-leaf relationships.

### Packet 16 — scrambled Hamming words and corrupted polynomial shards

**Sheared Codebook — `hamming74`, `solve_sheared`.** Generate canonical Hamming(7,4) words with parity positions 1, 2, 4 and data positions 3, 5, 6, 7. Infer each exported bit's original index and polarity from noisy training samples. Require the inferred mapping to be a permutation and each training sample to have at most one extra error.

Restore tagged plane order, undo permutation and polarity, then compute each word's syndrome by XORing the indices of its one bits. Flip the indicated bit when the syndrome is nonzero. Decode nibbles high-first and verify the final big-endian CRC32.

The solver corrects **184 of 248 words**. The exported-to-canonical permutation and polarity are:

```text
1,4,2,6,0,3,5
0011001
```

**Stripe Morgue — `solve_stripes`.** Group the 96 surviving shards by their ten-byte tags. Each group has degree-seven polynomial columns over F257, one missing evaluation coordinate, and two corrupt surviving shards.

Use Berlekamp–Welch on the first column. With a monic degree-two error locator `E` and degree-nine `Q`, solve:

```text
Q(x_i) = y_i * E(x_i) mod 257
```

The twelve surviving evaluations determine the twelve unknown coefficients. Roots of `E` identify the two bad shard coordinates. Use the ten remaining evaluations to recover all eight coefficient rows for all twenty columns. Verify every good shard and every corrupted column.

Flatten coefficients constant-first, check each frame's chunk index, length, CRC32, and zero padding, then join chunks by logical index. Report all 16 damaged shard IDs. Canonical IDs are filename stems, without the `shards/` prefix or `.bin` suffix.

### Packet 17 — a coupled assignment and transposed bitplanes

**Coupled Placement — `solve_placement`.** Use branch-and-bound over the bijection between 11 instruments and 11 sites. Account for fixed placement cost plus each unordered pair's interaction coefficient times Manhattan distance. Skip forbidden placements.

A lower bound combines each remaining instrument's minimum incremental placement cost and a minimum possible distance cost for every remaining pair. Track the best full assignment and check uniqueness. The exhaustive search visits 6,625 nodes and finds:

```text
3,10,4,5,1,9,6,7,8,0,2|8357
```

**Transposed Bitplanes — `solve_transposed`.** Infer the eight-bit permutation and fixed XOR polarity by calibration consensus. Decode each exported plane's RLE records as `bit:u8, count:u32le`. Undo the permutation and polarity while recombining source bytes, check the complete archive SHA-256, and return 48 ASCII bytes at offset 256.

Recovered archive SHA-256:

```text
98bf1871ee7136787c3160b77743e263104b62043b15e68b862092b35434b247
```

### Packet 18 — exact-cover polyforms and minimum-cost triangulation

**Polyform Foundry — `solve_polyform`.** Enumerate every distinct rotation/reflection of each piece. For each orientation, enumerate translations that put its required anchor inside. Reject holes, off-board cells, and another piece's anchor.

Construct exact-cover columns for all 74 non-hole board cells and all 22 piece IDs. Each valid placement covers its cells and its piece-ID column. Search by the uncovered column with the fewest currently compatible placements. The instance has 83 candidate placements; a 23-node search finds exactly one complete cover.

For canonical output, sort piece IDs, and sort each piece's global cells by row then column. Coordinate text remains `x.y`, not `y.x`.

**Fracture Plane — `solve_fracture`.** Use interval dynamic programming on the convex 56-gon. Let `DP[i,j]` exclude the closing edge `(i,j)` of its subpolygon. Splitting at `k` gives:

```text
DP[i,j] = min over i<k<j of
    DP[i,k] + DP[k,j]
    + cost(i,k) if k>i+1
    + cost(k,j) if j>k+1
```

The two conditional terms add newly introduced internal diagonals; adjacent boundary edges remain free. Store each candidate's sorted endpoint-pair tuple alongside its cost, and compare `(cost, tuple)` to implement the specified lexicographic tie-break.

The optimum is **50,732**, with exactly **53** distinct, noncrossing internal diagonals. Recompute their cost and explicitly check that no two cross.

Join the two packet-18 canonical answers with exactly one LF and decode packet 19.

---

## 7. Terminal flag and verification

The final 46-byte encrypted packet decompresses to the following **38-byte** UTF-8 string, with no newline in the plaintext:

```text
BYPASS_CTF{wh47_7h3_l19h7_l3f7_83h1nd}
```

SHA-256 of those 38 bytes:

```text
d15fa60aa13b84375d242e47e9faa6a756458d1032528c0db24a0cddad322eaa
```

This final hash is a digest computed for the audit report, not an independently supplied challenge hash. In contrast, the recovered second BMP's SHA-256 and the various record CRCs/digests were explicitly compared with values embedded in the challenge.

### End-to-end checks

The release solver was run in a fresh Python process against the original input. It did not read the manually recovered work directory or `answers.json`.

The run checked the outer image's calibration uniqueness, all ±1 readouts, the recovered archive's expected length and SHA-256, the dispatch CRC32, all nineteen packet decompressions, and the record-specific constraints/checksums. Each of the eighteen answer pairs unlocked the following packet. All 36 computed answers matched the separate exploratory recovery transcript.

The program also requires rejection of these six deliberately wrong cases:

| Negative test | Required and observed result |
|---|---|
| Alter the outer token | Rejected |
| Flip a bit in the outer ciphertext | Rejected |
| Change the dispatch | Rejected |
| Append a trailing LF to the first answer pair | Rejected |
| Alter the first answer pair's text | Rejected |
| Use the wrong packet sequence number with packet 1's ciphertext | Rejected |

Successful decompression and CRC/digest comparisons are meaningful consistency evidence. They are not a claim that this whole custom format is authenticated encryption or tamper-proof against deliberate redesign.

**Verification scope:** all recovery and checks were performed locally on the supplied file. The flag was not submitted to an external CTF scoreboard.

## 8. Common failure points

- Treating the displayed image as the entire file and missing the appended archive.
- Using `bfSize` as the trailer locator for both BMPs: only the outer header ends at its raster.
- Reading BMP storage rows directly without accounting for signed height.
- Mixing Pillow RGB with the explicit BGR convention in Glass Orchard.
- Hashing the raw 60 recovered bytes instead of their 120-character lowercase hex encoding.
- Forgetting to invert the channel permutation before measuring signed pixel differences.
- Omitting the second carrier's per-row calibration bit or reading padding as dispatch data.
- Using a little-endian sequence counter, a zero-based sequence number, CRLF, or a trailing LF in packet keys.
- Greedily matching mosaic edges or accepting a coherent false survey cluster.
- Accepting a CRC-valid fragment without checking the combined message CRC.
- Removing leading zeroes from binary-lattice hexadecimal answers, or reporting shard paths instead of IDs.
- Accepting floating-point fit output without checking the original exact constraints.

## Package contents

- `Firefly_Darkroom.bmp`: original challenge input.
- `solve_firefly_darkroom.py`: complete automatic solver.
- `requirements.txt`: runtime dependencies.
- `requirements-tested.txt`: exact dependency versions used for the verified run.
- `Firefly_Darkroom_Writeup.md`: this document, including every canonical answer and the complete Python source.
- `verification.json`: hashes, per-packet titles/answers, diagnostics, and negative tests.
- `answers.json`: the complete 18-pair canonical answer transcript.
- `flag.txt`: recovered flag, with a convenience newline in the text file.
- `evidence/`: recovered stage-two BMP, control records, and all eighteen plaintext HTML packets.
- `run.log`: successful solver stdout.
- `SHA256SUMS.txt`: package file-integrity manifest.

The answer transcript and recovered evidence are for inspection. They are not prerequisites or inputs to the solver.

---

# Appendix A — Exact canonical answers

Each numbered subsection contains two independent answer strings in printed record order. To derive the next key, concatenate only the contents of the two blocks with one LF. The Markdown fences and their formatting newlines are not part of either answer.

## Packet 01

### A — Fragmented Seating

```text
AKUQ7X,FVPHXS,SPG4RM,2M8PEL,9DMWHQ,M22J9H,YJZ96B,T6MSEG,CN6HKY,WXFT86
```

### B — Projection Calc

```text
323111023131023233100303023022223012|H01,H28,H31,H40,H43,H49,H58
```

## Packet 02

### A — Calibration Film

```text
H45GVUN52KCUFRANPEVGDMW3YKDGI4FO2QZTWYAEAYJ5ZZUO
```

### B — Composite Register

```text
Y2RRDWMHN993G3ZZ3MHMRXDPGP8AR3A8
```

## Packet 03

### A — Unwritten Parities

```text
0011010000110100110110110010000101001100100100011101001100011010101001010001110000111000000011001000111000011111100111000011110010011011001001010100101001110011110100010
```

### B — Walking Survey

```text
8,18|7,18
```

## Packet 04

### A — Anonymous Scans

```text
R00:0,1,2,-1,-1,1,1350,686,-1704;R01:0,1,2,1,-1,-1,427,773,-1053;R02:2,0,1,-1,1,-1,1143,-1717,-693;R03:1,0,2,-1,1,1,1203,743,1445;R04:1,0,2,1,-1,1,691,-1936,481
```

### B — Overlapping Export

```text
3,105,44,175,188,159,42,135,62,198,132,181,116,170,231,64,2,135,253,75,138,176
```

## Packet 05

### A — Meridian Ash: Broken Datum

```text
68,1260|AT02,AT06,AT11,AT13,BT02,BT06,BT11,BT13,CT02,CT06,CT11,CT13|R00,R02,R06,R07,R08,R10,R11,R12,R15,R16,R17,R18,R19,R20,R21,R22,R23,R24,R25,R27,R29,R30,R31,R34,R36,R38,R40,R42,R43,R44,R45,R47,R49,R50,R51,R52,R53,R54,R55,R56,R57,R58,R60,R61,R63,R64,R65
```

### B — Network Projection

```text
V00>V01,V00>V06,V00>V08,V00>V09,V00>V19,V00>V20,V00>V21,V00>V24,V01>V02,V01>V06,V01>V10,V01>V21,V02>V03,V02>V18,V03>V04,V03>V11,V03>V14,V03>V20,V04>V05,V04>V23,V05>V06,V05>V09,V05>V13,V05>V14,V05>V16,V06>V07,V06>V21,V07>V08,V08>V09,V08>V13,V08>V22,V09>V10,V09>V14,V09>V15,V10>V11,V11>V12,V11>V18,V12>V13,V12>V21,V13>V14,V14>V15,V15>V16,V15>V17,V16>V17,V16>V23,V17>V18,V18>V19,V18>V22,V19>V20,V19>V24,V20>V21,V21>V22,V21>V23,V22>V23,V23>V24|20,9,6,24,5,2,22,12,19,18,23,4,7,21,0,17,10,14,3,13,8,11,15,1,16
```

## Packet 06

### A — Relative Datum

```text
-258,1059,-948|01T02,01T07,01T11,03T02,03T07,03T11,12T02,12T07,12T11,14T02,14T07,14T11,23T02,23T07,23T11,34T02,34T07,34T11|S00,S03,S06,S09,S10,S12,S14,S16,S18,S22,S23,S24,S26,S27,S28,S31,S32,S34
```

### B — Rotated Bit Bus

```text
2AR2BRHFUP4T3GS7Q6N7S3HJR3XNNJQ8
```

## Packet 07

### A — Mosaic of Salt: Damaged Tesserae

```text
WSYCY3GA:3,29SG2HQV:0,U3VBYSD4:1,3AJY7QT3:0,2WT8H8E4:3,88ERAXUV:3,3PPH5YXU:2,7S6B7H3R:0,EMGGK6ZE:2,THHQ9NEZ:2,SSJLCST4:0,XPCGYDJR:2,6X5SJJLL:3,BPDJTRUX:1,Z8PF3C5W:3,27DVWK9B:1,YKEXT9GQ:0,ST42GF29:0,MLPVH7EY:1,ZL98T2KW:0,2KQMV84C:1,5RSDXG33:3,AQHBVMNW:2,R45R45CZ:0,7UWSGV3J:3,P7HHALD5:1,HCR8AYST:1,B24VF8MZ:3,6QH5H4F7:1,6CBE7TZB:2,PFMAJPSR:0,Y2HLYRJE:0,94S7ZXTG:2,G94CDT99:0,HPTT4A2U:0,KSS6RBB4:0,QV86NY2H:1,2TY2HB7B:3,LH7QZ6BG:0,KVF2XS7B:2,WP2SKM9G:3,76PMAKV6:0,HFAUPCCU:0,FH7DTG3S:2,2DFYCTJ9:3,24WEYNZH:1,FLT95PC9:3,YM4TZ7TY:2,ZHK83UFJ:2
```

### B — Shifted Scanlines

```text
MHD6S424CH5APRXKPZAJ94UMFC6G8HD7DVZ7AXPKY692XHM6
```

## Packet 08

### A — Interference Spectrum

```text
981|302332130012120201123
```

### B — Scarred Inscription

```text
2RGG5J5L3ZXAWCJVTUYRJHL9TY5Y68XKKSC49PAZ6JUJVH7SENY5QQLXSHFZ3JP9U6J2WBGJHF4WMWMWJ4GUAVLVNUUP64NUL7SNFJR8G8J63Z7ZCYFQJB2PJXVBHTLGEPGRL8MZZ75CYGTUK47SMR8S4ZQBF8XPY6TECWKUK76D9NURVWA8ZJFPBCWB23P6RRMRW82ACMPVWEN597CJTLPDKKZ8WPMNN63Q96Q93NRT5SWJE24AYA2QV5JQRCBP33TZHYFEHC8VKNDRDETT
```

## Packet 09

### A — Matching Vault

```text
2XLWWN7:CE6Z267,36N62WN:UW4NQHE,5VNS26Y:DQKVZVQ,6EBHKWB:RMFC4YG,7XB7VHX:NJ6QZ7E,8HCTHNQ:MKT97JC,A9MZYPT:E2KBMJQ,B892AP2:L659CWG,B8ZQ2GQ:X3ANNFQ,DR34DE6:GBY6GU4,E49VUGM:33DLW8A,GSV2TYJ:7232RRZ,GXSP3BR:VGPKKBP,J6LHKN5:A64N598,JCX9MQD:YGWB5XA,LWWTN7S:DFG5RL2,PJG7DVP:KW6G7WG,QCRKRVP:ZL4GGP5,SSCLWME:8788TPM,SSUX3V6:NP5HBDS,VA2HK58:HLE35J4,XSURDMK:3ZFMS77,YDQCWND:4UESWFN
```

### B — Anonymous Landmarks

```text
2MTXFE4,37MF8WL,5H9PULR,5JX5R59,6ZVFK62,759RA5B,9S8R2U6,DBGEK87,F5BAUW9,F7VSVX7,FWKUEH7,FXLFNV9,J48JY52,MHBX7XV,P2NTFKV,S6MDCNP,S9A8CZ5,UAUHSMZ,XMF3TEV,YFGP7TJ,YM2XW7E,YRP8BQ5
```

## Packet 10

### A — Serpentine Film

```text
ILT3TSAJC2LU2CUQR2PEFRP2GW5VXZR2
```

### B — Glass Orchard: False Plates

```text
NXNPVM9EQQQ6GN87BLYL882XVCCUGFBZD9PQN5PGEDAP2HKQ3RE8TL6ZNZRC
```

## Packet 11

### A — Interaction Ghost

```text
3,4|2,-8,3,12,-7,-13,-14,6|I04,I07,I10,I11,I13,I16,I18,I21,I22,I27,I35,I37,I38,I40
```

### B — Sequence Alignment

```text
166|MMMMMMMMIMMMDMMDDMMMMMMMMMMMMMMMMMIIIMMMMMMMMIMIMMMIMMMMMMMDMMMMMMMMIMMDMMMIMMMMMMMMMMMDMMMMMMMMMMMMMDM
```

## Packet 12

### A — Trajectory Forge

```text
-1385,-758,-17,-5,1,0|-1385,-758;-1433,-773;-1483,-793;-1523,-818;-1537,-853;-1493,-893;-1262,-963;-872,-1028;2,-1123;1163,-1213;2740,-1308
```

### B — Circular Multiplication

```text
S8Y2Y2NDEUS2UJXHXPSGNSKVB2TXA99X
```

## Packet 13

### A — Cold Constellation: Twin Plates

```text
S0002,S0055,S0076,S0106,S0130,S0212,S0216,S0238,S0295,S0300,S0317,S0324,S0374,S0445,S0479,S0558,S0576,S0583,S0589,S0644,S0676,S0719,S0746,S0754,S0766,S0808,S0819,S0820,S0834,S0855,S0870,S0873,S0880,S0916,S0945,S0951,S1008,S1045,S1059,S1079,S1097,S1099|S0054,S0624,S0649,S0688,S0737
```

### B — Binary Lattice

```text
f49dd,38cdd,03ca0,38c26,adad2,f0e4a,cbb92,adae7,8dedc,b8166,d7867,3e616,2a863,2dcd7,450de,0a056,760a1,8864b,704a1,e9e05,d8744,f2cc5,42359,0cc7c,cb57f,4ae98,c6b6f,c2252,12f43,1c72d,191b6,32ca9,55c81,ab813,ecb77,85142,c147f,151f7,848cb,377e2,5f052,45293,e87e8,1e862,9e9ef,fb190,0ca1c
```

## Packet 14

### A — Phase Mesh

```text
116,154,151,30,116,34,112,130,198,239,219,236,101,154,122,49,70,28,120,22,176,22,233,153,8,193,12,208,57,16,175,85,59,53,210,52,62,188,99,103,112,91,193,12,166,254,245,46,105,255,27,196,206,198,206|E0016,E0021,E0035,E0038,E0040,E0043,E0047,E0055,E0056,E0082,E0085,E0088,E0103,E0110,E0115,E0116,E0127,E0129,E0130,E0137,E0140,E0142,E0146,E0147,E0148,E0153,E0161,E0162,E0168,E0171,E0177,E0181,E0182,E0185,E0201,E0208,E0209,E0211,E0215,E0227,E0240,E0246,E0262,E0265,E0279,E0293,E0301,E0310,E0313,E0314,E0319,E0340,E0341,E0342,E0347,E0349,E0354,E0360,E0366,E0374,E0381,E0384,E0385,E0387,E0410,E0421,E0424,E0431,E0446,E0448,E0449,E0462,E0470,E0473,E0477,E0484,E0496,E0503,E0505,E0507,E0509,E0511,E0513,E0514,E0520,E0521,E0522,E0526,E0527,E0529,E0531,E0542,E0543,E0550,E0556,E0560,E0565,E0570,E0572,E0573,E0586,E0592,E0594,E0606,E0609,E0618,E0620,E0621,E0623,E0628,E0629,E0632,E0634,E0642,E0644,E0653,E0663,E0678,E0681,E0682,E0683,E0687,E0688,E0703,E0708,E0714,E0720,E0748,E0766,E0772,E0781,E0784,E0786,E0793,E0795,E0800,E0806,E0807,E0810,E0828,E0829,E0834,E0858,E0861,E0862,E0864,E0871,E0890,E0893,E0896,E0905,E0906,E0907,E0909,E0910,E0922,E0941,E0943,E0949,E0951,E0957,E0963,E0969,E0976,E0977,E0979,E0984,E0998,E0999,E1002,E1004,E1017,E1019,E1023,E1028,E1034,E1047,E1048,E1059,E1063,E1072,E1073,E1085,E1095,E1102,E1114,E1115,E1116,E1121,E1126,E1130,E1132,E1141,E1144,E1148,E1149,E1153,E1162,E1173,E1174,E1186,E1196,E1203,E1205,E1206,E1215,E1218,E1223,E1230,E1237,E1243,E1244,E1250,E1262,E1266,E1267,E1283,E1286,E1306,E1307,E1309,E1311,E1315,E1317,E1328,E1338,E1340,E1342,E1344,E1346,E1347,E1351,E1355,E1362,E1365,E1367,E1374,E1386,E1402,E1409,E1411,E1413,E1414,E1424,E1427,E1431,E1432,E1438,E1442,E1446,E1447,E1453,E1456,E1459,E1462,E1472,E1473,E1474,E1480,E1482
```

### B — Three-Plane Watermark

```text
2Z4XXJRPBGNH6WF7SCS332TN8BP7AZPQ36KQMTYYUDFWQFMJ
```

## Packet 15

### A — Perspective Survey

```text
7,11
```

### B — Hidden Dendrite

```text
16:L30,L31;22:L02,L19;34:L00,L12;43:L01,L05;52:L02,L15,L19;64:L00,L12,L18;67:L03,L10;83:L09,L24;94:L04,L29;107:L08,L23;112:L09,L24,L30,L31;125:L02,L15,L19,L22;131:L03,L10,L26;141:L20,L21;157:L07,L28;160:L01,L05,L13;168:L00,L04,L12,L18,L29;171:L01,L05,L11,L13;186:L03,L06,L10,L26;193:L01,L05,L11,L13,L25;199:L02,L03,L06,L10,L15,L19,L22,L26;214:L02,L03,L06,L10,L14,L15,L19,L22,L26;222:L08,L16,L23;233:L00,L04,L12,L18,L27,L29;249:L00,L04,L12,L17,L18,L27,L29;257:L01,L05,L11,L13,L20,L21,L25;264:L00,L04,L08,L12,L16,L17,L18,L23,L27,L29;270:L00,L02,L03,L04,L06,L08,L10,L12,L14,L15,L16,L17,L18,L19,L22,L23,L26,L27,L29;276:L00,L01,L02,L03,L04,L05,L06,L08,L10,L11,L12,L13,L14,L15,L16,L17,L18,L19,L20,L21,L22,L23,L25,L26,L27,L29;280:L00,L01,L02,L03,L04,L05,L06,L07,L08,L10,L11,L12,L13,L14,L15,L16,L17,L18,L19,L20,L21,L22,L23,L25,L26,L27,L28,L29;287:L00,L01,L02,L03,L04,L05,L06,L07,L08,L09,L10,L11,L12,L13,L14,L15,L16,L17,L18,L19,L20,L21,L22,L23,L24,L25,L26,L27,L28,L29,L30,L31
```

## Packet 16

### A — Sheared Codebook

```text
EM8A5DNHDU92JPLCMBEXTFVZRWYUWWBRLJR5CNGRWXMA6ZF6AXTSQLNLU69ZJ4T496XCKLRDTC5K6ZCD5DR35GFGUSZQHQ7SJVX9YFALRG5L2NMHJ54EDBCZ|1,4,2,6,0,3,5|0011001
```

### B — Stripe Morgue

```text
2AGFR72FEP6MAKUVQ8D4AFEFUFTMGFFRVWN4MQVSK6VD3BTN2VF38V3L6UUB5VGS5YEUU8V5CMC4AREWUYP67CDN8SFUFYJTDY6BJP3XGRVQAYEWRM6K799YD5WTEC49BX268R2A7KLE7YAW4KZ86G7ULCJSYCC9WEEA6JW88KL6T3WRF5C72Z3EXX8MKMHHNNFHA94AKGE4FLZP7SPHJMKBLDV5DPZWESTZ3YUU3GW56L6EHQBRXSCKER4AH4U4TTRR72PCEH7EG22HA5LVFZAFF2AY2EJ57HYYLVQPJ3TYC763C8DU373DZGKUVBJJ7VSZZW46YNQ8WELKP52CZVLBAZ5APGVG7Q6U7YJSHXZMQAGFH5TATGDWC3SAKD8MQKZEBE4849TR6YWCU5B8VTD6TASXBZ7LD7XME2N5DZ7PKWDEU7LXC73Q69EFEH4KH9AFPUKDXYZGM5RK944YPWGYDJC9AVREHYXVE9H9VBDUGFSBM9PHR7UTHLRAZHUC883DJXFRTRLRNKFNU97B3Q73GLZB78LSUVKBACTDYSQWJ2KMY2XBWLH3HV5M8TKSZ8UDUTNSNE92K3GG5N98AFDQTDCLSAQ3K9AGJTBQZ2B4GGF23KVNX29ZFVETMKBHJ3HERYARD2Z3R8C3DF3KPYY6S6JJL9TW292A6VJS55M6C5BDS8SVQTMPT7NZCCPERSYZYTQN8JNLNQA4D646ULUJ588CZS4H3GUXVLZHNUZKMLG6VSWAFNJGEHDER43XP54XRTBPZ4YL5BZDZSJRFJUX848U944AQ745SYY8WDPXRZ5HQYEYPY8VJQPRT7BKX6DY2UQTVKAFAKN2ZDZQVM7B4J37MUTQA8BCXZTJUL6C8XH7H3AWAHNAFD79JWDA477L2ULGP3668V8FATWWJADUWW2JN5NMACBPHTLS7ZS4EQBPGU44R85YPNXJWZNECK7TMZGU5QEX9QC875ANCYZHU8SY93T7YX5C4X7HF6PRDBE64SW85DYX895Z6GF55AZTWJZFHKKKJPATQ9BX2CJCPT7ESPWQ5KARFVY7NCLKM6MJGYHWZN3SDVJBYMVJUNMLS7CGVJYQHASVXMDDW8H4ARUPAKNY|3CSB8EGRR,4BPRHZ2V9,54KZV2CF9,5R2G4JZKX,5UJX6GN7A,7P2NW9GX2,AA4P94UKW,BCDSP3G2H,K3C86DMZN,MSG6ELPAK,N4TBPNLCL,RNMRU9D6Q,UJNTT37W3,WY7CMCKZN,XNU6UM5WF,YVJFDA3JQ
```

## Packet 17

### A — Coupled Placement

```text
3,10,4,5,1,9,6,7,8,0,2|8357
```

### B — Transposed Bitplanes

```text
LYU43AZSRNOE34WTCNYVPZWZFPJK4RNWZYWETYOC42BFRG5D
```

## Packet 18

### A — Polyform Foundry

```text
26J36:1.0,2.0,2.1,1.2,2.2|2SYRY:6.2,7.2,6.3,7.3|4W2ZL:7.0,8.0,6.1,7.1,8.1,8.2|5VYPP:4.1|62RL8:4.2,4.3,4.4,4.5|6MZRX:3.2,3.3,2.4,3.4,3.5|6XJSH:2.5,2.6,3.6,2.7|9LPCS:0.1,0.2,0.3,1.3,1.4|BCBX6:0.7,1.7,0.8,1.8,2.8|CCDVZ:7.4|F9A39:8.3,8.4,8.5,8.6|GL6RP:7.5,7.6,6.7,7.7,8.7,8.8|JDETM:5.8,6.8,7.8|JT8A6:5.0,6.0|KPX9N:1.5|LSZ4H:3.0|M9RC3:0.0|UFUH8:5.2|VRCBC:6.5|W3P78:5.3,5.4,6.4,5.5,5.6|ZNDDV:3.7,4.7,5.7,3.8,4.8|ZS3UP:0.4,0.5,0.6,1.6
```

### B — Fracture Plane

```text
50732|0-15,0-16,0-17,1-5,1-6,1-9,1-12,1-14,1-15,2-5,3-5,6-9,7-9,9-11,9-12,12-14,17-55,18-45,18-46,18-47,18-48,18-51,18-55,19-45,20-45,21-42,21-43,21-44,21-45,22-42,23-25,23-26,23-27,23-42,27-29,27-41,27-42,29-32,29-40,29-41,30-32,32-34,32-40,34-36,34-37,34-39,34-40,37-39,48-50,48-51,51-55,52-54,52-55
```

---

# Appendix B — Complete Python solver

Save the following as `solve_firefly_darkroom.py`. It is identical to the separately supplied script. All recovery, mathematical solvers, canonical serialization, and negative tests are included; there are no omitted helper functions.

```python
#!/usr/bin/env python3
"""Recover Firefly Darkroom directly from its original BMP.

Usage:
    python solve_firefly_darkroom.py Firefly_Darkroom.bmp --output-dir recovered

Python 3.11+; dependencies: numpy, Pillow, scipy, beautifulsoup4.
No network, GUI, external executable, hardcoded flag, or precomputed answers.
The input's HTML is parsed as data, never executed.
Do not use python -O: assertions enforce the challenge's consistency checks.
"""
from __future__ import annotations

import argparse
import base64
import collections
import contextlib
import hashlib
import hmac
import importlib.metadata
import io
import itertools
import json
import math
import pathlib
import random
import re
import struct
import sys
import time
import zlib
from fractions import Fraction

import numpy as np
from PIL import Image
from bs4 import BeautifulSoup
from scipy.optimize import linprog
from scipy.spatial import cKDTree


def sha256(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def save_json(path: pathlib.Path, data: object) -> None:
    path.write_text(json.dumps(data, indent=2, ensure_ascii=True) + "\n",
                    encoding="utf-8")


def bmp_layout(data: bytes) -> dict:
    """Validate the uncompressed 24-bit BMP and locate its actual raster end."""
    if len(data) < 54 or data[:2] != b"BM":
        raise ValueError("Not a BMP with a BITMAPINFOHEADER")
    declared, = struct.unpack_from("<I", data, 2)
    offset, = struct.unpack_from("<I", data, 10)
    dib, width, height, planes, depth, compression = struct.unpack_from(
        "<IiiHHI", data, 14)
    if dib < 40 or width <= 0 or height == 0:
        raise ValueError("Unsupported BMP geometry")
    if planes != 1 or depth != 24 or compression != 0:
        raise ValueError("Expected uncompressed 24-bit BMP")
    stride = ((width * depth + 31) // 32) * 4
    end = offset + stride * abs(height)
    if end > len(data):
        raise ValueError("Truncated BMP raster")
    return dict(declared_bytes=declared, pixel_offset=offset, width=width,
                height=height, stride=stride, pixel_end=end)


def decrypt_archive(cipher: bytes, token: str, archive: dict) -> bytes:
    key = hashlib.sha256(token.encode("ascii")).digest()
    nonce = bytes.fromhex(archive["nonce"])
    stream = b"".join(
        hmac.new(key, nonce + struct.pack(">I", counter), hashlib.sha256).digest()
        for counter in range((len(cipher) + 31) // 32)
    )
    compressed = bytes(x ^ y for x, y in zip(cipher, stream))
    plain = zlib.decompress(compressed)
    if len(plain) != archive["bytes"] or sha256(plain) != archive["sha256"]:
        raise ValueError("Recovered archive length/SHA-256 mismatch")
    return plain


def recover_exposures(data: bytes):
    layout = bmp_layout(data)
    start = layout["pixel_end"]
    if data[start:start + 8] != b"SNTRAIL1":
        raise ValueError("SNTRAIL1 trailer missing at BMP raster end")
    json_len, = struct.unpack_from("<I", data, start + 8)
    cipher_offset = start + 12 + json_len
    if cipher_offset >= len(data):
        raise ValueError("Missing embedded encrypted archive")
    meta = json.loads(data[start + 12:cipher_offset])
    pixels = np.asarray(Image.open(io.BytesIO(data)).convert("RGB"),
                        dtype=np.int64)
    side = pixels.shape[0]
    assert side == 23 and pixels.shape[1] == 48 * len(meta["panels"])
    panel_records, parts = [], []
    for panel in sorted(meta["panels"], key=lambda q: q["panel"]):
        i = panel["panel"]
        ref = pixels[:, 48*i:48*i + 23]
        neg = pixels[:, 48*i + 25:48*i + 48]
        anchors = np.array(panel["anchors"])
        src, dst = anchors[:, :2], anchors[:, 2:]
        geometry = []
        for swap in (False, True):
            for s1, s2 in itertools.product((1, -1), repeat=2):
                coords = src[:, ::-1] if swap else src
                shift = (dst[0] - coords[0] * [s1, s2]) % side
                if np.all((coords * [s1, s2] + shift) % side == dst):
                    geometry.append((swap, (s1, s2), tuple(map(int, shift))))
        colors = []
        rv = ref[src[:, 0], src[:, 1]]
        nv = neg[dst[:, 0], dst[:, 1]]
        for perm in itertools.permutations(range(3)):
            offsets = (nv[0] - rv[0, list(perm)]) % 256
            if np.all((rv[:, list(perm)] + offsets) % 256 == nv):
                colors.append((perm, tuple(map(int, offsets))))
        assert len(geometry) == len(colors) == 1, (i, geometry, colors)
        swap, signs, shifts = geometry[0]
        perm, offsets = colors[0]
        bits = []
        for row, col in panel["readout_positions"]:
            nr, nc = (np.array([col, row] if swap else [row, col])
                      * signs + shifts) % side
            channel = (row + col) % 3
            j = perm.index(channel)
            difference = int(neg[nr, nc, j] - offsets[j]
                             - ref[row, col, channel]) % 256
            assert difference in (1, 255), (i, row, col, difference)
            bits.append(int(difference == 1))
        assert len(bits) % 8 == 0
        part = np.packbits(bits, bitorder="big").tobytes()
        parts.append(part)
        panel_records.append(dict(panel=i, geometry=geometry[0],
                                  color=colors[0], hex=part.hex()))
    token = b"".join(parts).hex()
    stage2 = decrypt_archive(data[cipher_offset:], token, meta["archive"])
    return stage2, token, meta, panel_records, {
        **layout, "json_bytes": json_len, "cipher_offset": cipher_offset,
        "cipher_bytes": len(data) - cipher_offset
    }


def recover_dispatch_and_packets(stage2: bytes):
    layout = bmp_layout(stage2)
    start = layout["pixel_end"]
    if stage2[start:start + 4] != b"BMF3":
        raise ValueError("BMF3 control trailer missing")
    size, = struct.unpack_from(">I", stage2, start + 4)
    end = start + 8 + size
    control = json.loads(stage2[start + 8:end])
    pixels = np.asarray(Image.open(io.BytesIO(stage2)).convert("RGB"))
    assert pixels.shape[:2] == (128, 256)
    ref, exposed = pixels[:, :128], pixels[:, 128:]
    bits = []
    for row in range((control["bits"] + 23) // 24):
        y = 4 + 6 * row
        calibration = int(exposed[y, 1, 2] != ref[y, 1, 2])
        for col in range(24):
            x = 3 + 5 * col
            bits.append(int(exposed[y, x, 2] != ref[y, x, 2]) ^ calibration)
    assert control["bits"] % 8 == 0
    raw = np.packbits(bits[:control["bits"]], bitorder="big").tobytes()
    assert zlib.crc32(raw) == control["dispatch_crc"]
    dispatch = raw.decode("ascii")
    packets = []
    ptr = end
    for _ in range(control["count"]):
        if ptr + 4 > len(stage2):
            raise ValueError("Truncated packet length")
        size, = struct.unpack_from(">I", stage2, ptr)
        ptr += 4
        if ptr + size > len(stage2):
            raise ValueError("Truncated packet")
        packets.append(stage2[ptr:ptr + size])
        ptr += size
    assert ptr == len(stage2)
    return dispatch, control, packets, layout


def decode_packet(index: int, previous: str, control: dict,
                  packets: list[bytes]) -> bytes:
    cipher = packets[index - 1]
    seed = (control["domain"].encode("ascii") + struct.pack(">I", index)
            + previous.encode("utf-8"))
    stream = hashlib.shake_256(seed).digest(len(cipher))
    return zlib.decompress(bytes(x ^ y for x, y in zip(cipher, stream)))


def parse_records(raw: bytes) -> list[dict]:
    soup = BeautifulSoup(raw, "html.parser")
    records = []
    for article in soup.find_all("article"):
        records.append({
            "title": article.h2.get_text(),
            "desc": article.pre.get_text(),
            "payload": json.loads(article.find(
                "script", type="application/json").string)
        })
    assert len(records) == 2
    return records



def solve_seating(d):
    names=d['names']; n=len(names)
    idx={x:i for i,x in enumerate(names)}
    allowed={}
    for i in range(n):
        for j in range(n):
            if i!=j:
                allowed[i,j]=np.not_equal.outer(np.arange(n),np.arange(n))
    X=np.arange(n)[:,None];Y=np.arange(n)[None,:]
    for c in d['constraints']:
        i,j=idx[c['a']],idx[c['b']]
        k,v=c['kind'],c['value']
        P={'before':X<Y,'distance':abs(X-Y)==v,'parity':abs(X-Y)%2==v,'gap':abs(X-Y)>=v}[k]
        allowed[i,j]&=P;allowed[j,i]&=P.T
    sols=[]
    def dfs(dom):
        changed=True
        while changed:
            changed=False
            for (i,j),P in allowed.items():
                nd={x for x in dom[i] if any(P[x,y] for y in dom[j])}
                if not nd:return
                if nd!=dom[i]:dom[i]=nd;changed=True
        unfilled=[i for i in range(n) if len(dom[i])>1]
        if not unfilled:
            pos=[next(iter(s)) for s in dom]
            sol=','.join(names[i] for i in sorted(range(n),key=lambda i:pos[i]))
            sols.append(sol)
            return
        pick=min(unfilled,key=lambda i:len(dom[i]))
        for x in sorted(dom[pick]):
            nd=[s.copy() for s in dom];nd[pick]={x}
            dfs(nd)
            if len(sols)>=2:return
    dfs([set(range(n)) for _ in names])
    assert len(sols)==1,sols
    return sols[0]


def projection_L1(d):
    w,h,ma=d['width'],d['height'],d['max_cell'];n=w*h
    ms=d['measurements'];m=len(ms)
    A=np.array([o['mask'] for o in ms],dtype=float)
    B=np.array([o['reading'] for o in ms],dtype=float)
    trusted=[]; readings=[]
    for r in range(h):
        t=np.zeros(n);t[r*w:(r+1)*w]=1
        trusted.append(t);readings.append(d['row_totals'][r])
    for c in range(w):
        t=np.zeros(n);t[c::w]=1
        trusted.append(t);readings.append(d['column_totals'][c])
    T=np.array(trusted)
    E=np.block([[T,np.zeros((len(T),2*m))],[A,np.eye(m),-np.eye(m)]])
    rb=np.r_[readings,B]
    cost=np.r_[np.zeros(n),np.ones(2*m)]
    result=linprog(cost,A_eq=E,b_eq=rb,bounds=[(0,ma)]*n+[(0,None)]*(2*m),method='highs')
    assert result.success,result.message
    x=np.rint(result.x[:n]).astype(int)
    bad=[s['id'] for s,e in zip(ms,A@x-B) if e!=0]
    print("LP objective",result.fun,"fractional cells",np.max(abs(x-result.x[:n])),"bad",bad)
    assert np.all(T@x==readings) and len(bad)==d['faults']
    return ''.join(map(str,x))+'|'+','.join(sorted(bad))


def payload_json(art,name=None):
    return next(x['json'] for x in art['payload'] if 'json' in x and (name is None or x['name']==name))


def payload_blob(art,name=None):
    return base64.b64decode(next(x['base64'] for x in art['payload'] if 'base64' in x and (name is None or x['name']==name)))


def solve_calibration(art):
    d=payload_json(art)
    film=np.asarray(Image.open(io.BytesIO(payload_blob(art))),dtype=int)
    assert film.shape[:2]==(d['height'],d['width'])
    red=np.array([np.roll(film[r,:,0],shift) for r,shift in enumerate(d['row_left_shifts'])])
    prototypes=np.zeros(16,dtype=int)
    for row in d['calibration']:prototypes[row['nibble']]=int(np.median(row['samples']))
    nibbles=np.abs(red[:,:,None]-prototypes).argmin(axis=2).ravel()
    raw=bytes((nibbles[::2]*16+nibbles[1::2]).tolist())[:d['size']]
    assert hashlib.sha256(raw).hexdigest()==d['archive_sha256']
    return raw[256:304].decode('ascii')


def modsolve(A,B,p):
    A=np.asarray(A,dtype=np.int64).copy()%p;B=np.asarray(B,dtype=np.int64).copy()%p
    oned=B.ndim==1
    if oned:B=B[:,None]
    M=np.concatenate([A,B],axis=1);n=A.shape[1]
    r=0;piv=[]
    for j in range(n):
        rows=np.flatnonzero(M[r:,j])
        if not len(rows):continue
        row=r+int(rows[0]);M[[r,row]]=M[[row,r]]
        M[r]=M[r]*pow(int(M[r,j]),-1,p)%p
        for k in range(len(M)):
            if k!=r and M[k,j]:M[k]=(M[k]-M[k,j]*M[r])%p
        piv.append(j);r+=1
        if r==len(M):break
    if r<n:raise ValueError('rank deficient')
    if np.any(M[r:,n:]):raise ValueError('inconsistent')
    ans=M[:n,n:]
    return ans[:,0] if oned else ans


def solve_composite(d):
    p=d['p'];X=np.array([a+[1] for a,b in d['probes']],dtype=np.int64)
    Y=np.array([b for a,b in d['probes']],dtype=np.int64)
    rng=random.Random(0);best=(10**9,None)
    for _ in range(300):
        rows=rng.sample(range(len(X)),X.shape[1])
        try:M=modsolve(X[rows],Y[rows],p)
        except ValueError:continue
        wrong=int(np.sum(X@M%p!=Y))
        if wrong<best[0]:best=(wrong,M)
        if wrong==5:break
    assert best[0]==5,best[0]
    M=best[1]
    recovered=[]
    for y in d['target']:
        recovered.extend(modsolve(M[:-1].T,(np.array(y)-M[-1])%p,p).tolist())
    ans=bytes(recovered).rstrip(b'\x00').decode('ascii')
    assert hashlib.sha256(ans.encode()).hexdigest()==d['answer_sha256']
    return ans


def solve_parities(d):
    n=d['width']**2
    A=[];B=[]
    for key,value in d['known'].items():
        row=np.zeros(n,dtype=int);row[int(key)]=1;A.append(row);B.append(value)
    for q in d['parities']:
        row=np.zeros(n,dtype=int);row[q['cells']]=1;A.append(row);B.append(q['parity'])
    x=modsolve(A,B,2)
    ans=''.join(map(str,x))
    cs=d['checksum']
    print('parity checksum',cs,'actual',zlib.crc32(ans.encode()))
    assert zlib.crc32(ans.encode())==cs
    return ans


def solve_walking(d):
    base=np.array(d['base']);h,w=base.shape
    directions=np.array([(1,0),(0,1),(-1,0),(0,-1)])
    obs=np.array(d['observations']);solutions=[]
    for flip in (1,-1):
        for rot in range(4):
            steps=directions[(np.array(d['moves'])*flip+rot)%4]
            path=np.vstack([[0,0],np.cumsum(steps,axis=0)])
            lo=path.min(axis=0);hi=path.max(axis=0)
            for y in range(-lo[1],h-hi[1]):
                for x in range(-lo[0],w-hi[0]):
                    actual=base[y+path[:,1],x+path[:,0]]
                    if np.sum(actual!=obs)==7:
                        end=np.array([x,y])+path[-1]
                        ans=f'{x},{y}|{end[0]},{end[1]}'
                        if hashlib.sha256(ans.encode()).hexdigest()==d['answer_sha256']:
                            solutions.append(ans)
    assert len(solutions)==1,solutions
    return solutions[0]


def solve_scans(d):
    g=np.array(d['global'],dtype=np.int64)
    answers=[]
    for scan in sorted(d['scans'],key=lambda s:s['id']):
        local=np.array(scan['points'],dtype=np.int64)
        candidates=[]
        for perm in itertools.permutations(range(3)):
            for signs in itertools.product((1,-1),repeat=3):
                rotated=local[:,perm]*signs
                translations=(g[:,None,:]-rotated[None,:,:]).reshape(-1,3)
                trans,counts=np.unique(translations,axis=0,return_counts=True)
                for t,count in zip(trans[counts==d['matching_points']],counts[counts==d['matching_points']]):
                    candidates.append((perm,signs,tuple(t)))
        assert len(candidates)==1,(scan['id'],candidates)
        perm,signs,t=candidates[0]
        answers.append(scan['id']+':'+','.join(map(str,perm+signs+t)))
    return ';'.join(answers)


def solve_overlapping(d):
    arr=[None]*101
    for start,shift,frag in d['records']:
        frag=np.roll(frag,shift).tolist()
        for j,value in enumerate(frag):
            k=(start+j)%101
            assert arr[k] is None or arr[k]==value
            arr[k]=value
    ans=','.join(str(arr[i]) for i in d['indices'])
    assert hashlib.sha256(ans.encode()).hexdigest()==d['answer_sha256']
    return ans


def solve_meridian(art):
    d=payload_json(art,'control-points.json');s=payload_json(art,'surveys.json')
    transforms={};badcontrols=[]
    for frame in sorted({t['frame'] for t in d['ties']}):
        ties=[t for t in d['ties'] if t['frame']==frame]
        L=np.array([t['local'] for t in ties]);G=np.array([t['global'] for t in ties])
        candidates=[]
        for perm in itertools.permutations(range(2)):
            for signs in itertools.product((1,-1),repeat=2):
                for scale in d['scales']:
                    ts=G-L[:,perm]*signs*scale
                    vals,counts=np.unique(ts,axis=0,return_counts=True)
                    for t in vals[counts==d['valid_per_frame']]:
                        candidates.append((perm,signs,scale,t))
        assert len(candidates)==1,(frame,candidates)
        perm,signs,scale,t=candidates[0];transforms[frame]=candidates[0]
        matches=np.all(L[:,perm]*signs*scale+t==G,axis=1)
        badcontrols.extend(q['id'] for q,ok in zip(ties,matches) if not ok)
    coords=[];ranges=[]
    for q in s['stations']:
        perm,signs,scale,t=transforms[q['frame']]
        coords.append(np.array(q['local'])[list(perm)]*signs*scale+t)
        ranges.append(q['square_range'])
    coords=np.array(coords,dtype=np.int64);ranges=np.array(ranges,dtype=np.int64)
    lifted=np.sum(coords*coords,axis=1)-ranges
    points=coords.tolist();v=lifted.tolist();cand=set()
    for i,j,k in itertools.combinations(range(len(points)),3):
        ax=2*(points[j][0]-points[i][0]);ay=2*(points[j][1]-points[i][1])
        bx=2*(points[k][0]-points[i][0]);by=2*(points[k][1]-points[i][1])
        u=v[j]-v[i];w=v[k]-v[i];det=ax*by-ay*bx
        if not det:continue
        xn=u*by-ay*w;yn=ax*w-u*bx
        if xn%det or yn%det:continue
        x,y=xn//det,yn//det
        if abs(x)<=s['limit'] and abs(y)<=s['limit']:cand.add((x,y))
    solutions=[]
    for x,y in cand:
        matches=np.sum((coords-[x,y])**2,axis=1)==ranges
        if int(matches.sum())==s['valid_ranges']:
            bad=[q['id'] for q,ok in zip(s['stations'],matches) if not ok]
            ans=f'{x},{y}|' + ','.join(sorted(badcontrols))+'|'+','.join(sorted(bad))
            solutions.append(ans)
    assert len(solutions)==1,solutions
    return solutions[0]


def solve_network(d):
    n=len(d['nodes']);candidate_perms=[]
    for x,y in d['label_calibration']:
        assert len(set(x))==n
        candidate_perms.append(tuple(x.index(v) for v in y))
    perm,count=collections.Counter(candidate_perms).most_common(1)[0]
    assert count==len(candidate_perms)-2
    X=np.array([q['probe'] for q in d['probe_tests']],dtype=float)
    Y=np.array([q['measured'] for q in d['probe_tests']],dtype=float)
    m=len(X);A=np.c_[X,np.eye(m),-np.eye(m)]
    objective=np.r_[np.zeros(n),np.ones(2*m)]
    adj=np.zeros((n,n),dtype=int)
    for j in range(n):
        bounds=[(0,1)]*n+[(0,None)]*(2*m);bounds[perm[j]]=(0,0)
        r=linprog(objective,A_eq=A,b_eq=Y[:,j],bounds=bounds,method='highs')
        assert r.success
        row=np.rint(r.x[:n]).astype(int)
        errs=np.sum(X@row!=Y[:,j])
        assert errs<=d['max_corrupt_per_channel'],(j,errs,r.x[:n])
        adj[perm[j]]=row
    assert np.array_equal(adj,adj.T)
    edges=[d['nodes'][i]+'>'+d['nodes'][j] for i in range(n) for j in range(i+1,n) if adj[i,j]]
    return ','.join(sorted(edges))+'|'+','.join(map(str,perm))


def fit_signed_scaled(local,global_,scales,matchcount):
    local=np.array(local,dtype=np.int64);global_=np.array(global_,dtype=np.int64)
    n=local.shape[1];candidates=[]
    for perm in itertools.permutations(range(n)):
        for signs in itertools.product((1,-1),repeat=n):
            for scale in scales:
                delta=global_-local[:,perm]*signs*scale
                vals,counts=np.unique(delta,axis=0,return_counts=True)
                for t in vals[counts==matchcount]:
                    candidates.append((perm,signs,scale,t))
    assert len(candidates)==1,[(a,b,c,t.tolist()) for a,b,c,t in candidates]
    return candidates[0]


def apply_transform(points,transform):
    perm,signs,scale,t=transform
    return np.array(points,dtype=np.int64)[...,list(perm)]*signs*scale+t


def solve_relative(art):
    d=payload_json(art,'relative-control.json');ranges=payload_json(art,'beacon-ranges.json')
    tr={d['global_frame']:((0,1,2),(1,1,1),1,np.zeros(3,dtype=np.int64))}
    while len(tr)<len(d['frames']):
        progress=False
        for f in d['frames']:
            if f in tr:continue
            for known in list(tr):
                group=[t for t in d['ties'] if {t['a'],t['b']}=={f,known}]
                if not group:continue
                L=[t['a_local'] if t['a']==f else t['b_local'] for t in group]
                G=apply_transform([t['a_local'] if t['a']==known else t['b_local'] for t in group],tr[known])
                tr[f]=fit_signed_scaled(L,G,d['scales'],d['genuine_per_pair'])
                progress=True;break
        assert progress,'disconnected frames'
    badties=[]
    for t in d['ties']:
        if not np.array_equal(apply_transform(t['a_local'],tr[t['a']]),apply_transform(t['b_local'],tr[t['b']])):
            badties.append(t['id'])
    groups=collections.defaultdict(list)
    for t in d['ties']:groups[tuple(sorted((t['a'],t['b'])))].append(t)
    for group in groups.values():
        assert sum(t['id'] not in badties for t in group)==d['genuine_per_pair']
    C=np.array([apply_transform(t['local'],tr[t['frame']]) for t in ranges['stations']])
    R=np.array([t['squared_range'] for t in ranges['stations']],dtype=np.int64)
    V=np.sum(C*C,axis=1)-R
    comb=np.array(list(itertools.combinations(range(len(C)),4)))
    D=2*(C[comb[:,1:]]-C[comb[:,0],None,:])
    B=V[comb[:,1:]]-V[comb[:,0],None]
    a,b_,c=D[:,0],D[:,1],D[:,2]
    bc=np.cross(b_,c);ca=np.cross(c,a);ab=np.cross(a,b_)
    det=np.sum(a*bc,axis=1)
    numer=B[:,0,None]*bc+B[:,1,None]*ca+B[:,2,None]*ab
    ok=det!=0;det=det[ok];numer=numer[ok]
    ok=np.all(numer%det[:,None]==0,axis=1)
    candidates=np.unique(numer[ok]//det[ok,None],axis=0)
    lower,upper=ranges['bounds']
    candidates=candidates[np.all((candidates>=lower)&(candidates<=upper),axis=1)]
    solutions=[]
    for point in candidates:
        matches=np.sum((C-point)**2,axis=1)==R
        if matches.sum()==ranges['genuine_ranges']:
            bad=[t['id'] for t,good in zip(ranges['stations'],matches) if not good]
            solutions.append(','.join(map(str,point))+'|'+','.join(sorted(badties))+'|'+','.join(sorted(bad)))
    assert len(solutions)==1,solutions
    return solutions[0]


def solve_bitbus(d):
    inputs=np.array([[(a>>i)&1 for i in range(32)] for a,b in d['probes']],dtype=int)
    outputs=np.array([[(b>>j)&1 for j in range(32)] for a,b in d['probes']],dtype=int)
    mapping=[];errors=0
    for j in range(32):
        options=[]
        for i in range(32):
            for flip in (0,1):
                mismatch=int(np.sum((inputs[:,i]^flip)!=outputs[:,j]))
                options.append((mismatch,i,flip))
        options.sort()
        assert options[0][0]<options[1][0]
        cost,i,flip=options[0];mapping.append((i,flip));errors+=cost
    assert len({i for i,flip in mapping})==32 and errors==9
    plaintext=bytearray()
    for cell in d['target']:
        value=0
        for j,(i,flip) in enumerate(mapping):
            value|=(((cell>>j)&1)^flip)<<i
        plaintext.extend(struct.pack('<I',value))
    ans=plaintext.rstrip(b'\x00').decode('ascii')
    assert hashlib.sha256(ans.encode()).hexdigest()==d['answer_sha256']
    return ans


def build_mosaic(art):
    d=payload_json(art);n=d['size']
    tiles=sorted((pathlib.PurePosixPath(q['name']).stem,np.asarray(Image.open(io.BytesIO(base64.b64decode(q['base64']))),dtype=np.int16)) for q in art['payload'] if 'base64' in q)
    states=[];edges=[]
    for i,(name,tile) in enumerate(tiles):
        for k in range(4):
            img=np.rot90(tile,-k)
            e=np.array([img[0,1:-1],img[1:-1,-1],img[-1,-2:0:-1],img[-2:0:-1,0]])
            states.append((name,k));edges.append(e)
    E=np.array(edges);dark=np.all(E<=6,axis=(2,3))
    total=len(states)
    compat=[[0]*total for _ in range(4)]
    for side in range(4):
        dist=np.sum(abs(E[:,None,side]-E[None,:,(side+2)%4,::-1]),axis=(2,3))
        ok=(dist<=d['threshold'])&(~dark[:,side,None])&(~dark[None,:,(side+2)%4])
        ok&=(np.arange(total)[:,None]//4!=np.arange(total)[None,:]//4)
        for i in range(total):
            compat[side][i]=sum(1<<int(j) for j in np.flatnonzero(ok[i]))
    dom=[]
    for r in range(n):
        for c in range(n):
            boundary=np.array([r==0,c==n-1,r==n-1,c==0])
            valid=np.all(dark==boundary,axis=1)
            if r==c==0:valid &= np.array([name==d['anchor'] for name,k in states])
            dom.append(sum(1<<int(j) for j in np.flatnonzero(valid)))
    neighbors=[[] for _ in dom]
    for r in range(n):
        for c in range(n):
            for side,(dr,dc) in enumerate([(-1,0),(0,1),(1,0),(0,-1)]):
                rr,cc=r+dr,c+dc
                if 0<=rr<n and 0<=cc<n:neighbors[r*n+c].append((rr*n+cc,side))
    return d,tiles,states,E,compat,dom,neighbors


def solve_mosaic_model(model,seconds=30):
    d,tiles,states,E,compat,initial,neighbors=model
    n=d['size'];numtiles=len(tiles);allmask=(1<<len(states))-1
    tilemasks=[15<<(4*t) for t in range(numtiles)]
    count=0;deadline=time.monotonic()+seconds;solutions=[]
    def bitindices(mask):
        while mask:
            bit=mask&-mask
            yield bit.bit_length()-1
            mask-=bit
    def propagate(dom):
        queue=collections.deque(range(len(dom)))
        while True:
            while queue:
                p=queue.popleft()
                if not dom[p]:return False
                same=dom[p].bit_length()-1
                t=same//4
                if dom[p]&~tilemasks[t]==0:
                    for q in range(len(dom)):
                        if q!=p and dom[q]&tilemasks[t]:
                            dom[q]&=~tilemasks[t]
                            if not dom[q]:return False
                            queue.append(q)
                for q,side in neighbors[p]:
                    support=0
                    for i in bitindices(dom[p]):support|=compat[side][i]
                    new=dom[q]&support
                    if not new:return False
                    if new!=dom[q]:dom[q]=new;queue.append(q)
            changed=False
            for t,mask in enumerate(tilemasks):
                positions=[i for i,domain in enumerate(dom) if domain&mask]
                if not positions:return False
                if len(positions)==1:
                    q=positions[0];new=dom[q]&mask
                    if new!=dom[q]:dom[q]=new;queue.append(q);changed=True
            if not changed:return True
    def dfs(dom):
        nonlocal count
        count+=1
        if time.monotonic()>deadline:raise TimeoutError((count,len(solutions)))
        if not propagate(dom):return
        choices=[i for i,d in enumerate(dom) if d.bit_count()>1]
        if not choices:
            solutions.append([d.bit_length()-1 for d in dom]);return
        p=min(choices,key=lambda i:(dom[i].bit_count(),-len(neighbors[i])))
        for state in bitindices(dom[p]):
            nxt=dom.copy();nxt[p]=1<<state
            dfs(nxt)
            if len(solutions)>1:return
    dfs(initial.copy())
    print("Mosaic search nodes",count,"solutions",len(solutions))
    assert len(solutions)==1
    chosen=solutions[0]
    assert len({s//4 for s in chosen})==numtiles
    return ','.join(f'{states[s][0]}:{states[s][1]}' for s in chosen)


def solve_scanlines(d):
    ans=[]
    for ref,scan,decoy in d['scans']:
        scores=[int(np.sum(np.roll(ref,-(i+1))!=scan)) for i in range(len(d['alphabet']))]
        candidates=[i for i,s in enumerate(scores) if s==15]
        assert len(candidates)==1
        ans.append(d['alphabet'][candidates[0]])
    return ''.join(ans)


def solve_spectrum(d):
    costs=d['costs'];n=len(costs);adj=[set() for _ in range(n)]
    for a,b in d['edges']:adj[a].add(b);adj[b].add(a)
    best=(10**12,None)
    def dfs(dom):
        nonlocal best
        queue=collections.deque(i for i,x in enumerate(dom) if x.bit_count()==1)
        while queue:
            i=queue.popleft();mask=dom[i]
            for j in adj[i]:
                if dom[j]&mask:
                    dom[j]&=~mask
                    if not dom[j]:return
                    if dom[j].bit_count()==1:queue.append(j)
        bound=sum(min(costs[i][k] for k in range(4) if dom[i]&(1<<k)) for i in range(n))
        if bound>best[0]:return
        todo=[i for i,x in enumerate(dom) if x.bit_count()>1]
        if not todo:
            vec=tuple(x.bit_length()-1 for x in dom)
            if best[1] is None or (bound,vec)<best:best=(bound,vec)
            return
        i=min(todo,key=lambda j:(dom[j].bit_count(),-len(adj[j]),j))
        for k in sorted((k for k in range(4) if dom[i]&(1<<k)),key=lambda k:costs[i][k]):
            nxt=dom.copy();nxt[i]=1<<k;dfs(nxt)
    dfs([15]*n)
    assert best[1] is not None
    return str(best[0])+'|'+''.join(map(str,best[1]))


def edit_distance(a,b):
    row=list(range(len(b)+1))
    for i,ca in enumerate(a,1):
        nxt=[i]
        for j,cb in enumerate(b,1):
            nxt.append(min(nxt[-1]+1,row[j]+1,row[j-1]+(ca!=cb)))
        row=nxt
    return row[-1]


def solve_inscriptions(d):
    alphabet=d['alphabet'];N=d['original_length'];originals=[]
    for record in sorted(d['records'],key=lambda q:q['index']):
        chosen=next(s for s in record['copies'] if len(s)==N+1)
        bases={chosen[:i]+chosen[i+1:] for i in range(len(chosen))}
        candidates=set()
        for base in bases:
            if zlib.crc32(base.encode())==record['crc32']:candidates.add(base)
            for i in range(N):
                for ch in alphabet:
                    if ch==base[i]:continue
                    s=base[:i]+ch+base[i+1:]
                    if zlib.crc32(s.encode())==record['crc32']:candidates.add(s)
        candidates={s for s in candidates if all(edit_distance(s,c)<=2 for c in record['copies'])}
        assert len(candidates)==1,(record['index'],candidates)
        originals.append(candidates.pop())
    return ''.join(originals)


def solve_matching(art):
    left=payload_json(art,'left-register.json')['records']
    right=payload_json(art,'right-register.json')
    X=np.array([a for a,b in right['calibration']]);Y=np.array([b for a,b in right['calibration']])
    dim=X.shape[1];params=[]
    for j in range(dim):
        options=[]
        for i in range(dim):
            for sign in (1,-1):
                counts=collections.Counter(map(int,Y[:,j]-sign*X[:,i]))
                offset,count=counts.most_common(1)[0]
                options.append((count,i,sign,offset))
        options.sort(reverse=True)
        assert options[0][0]>options[1][0]
        params.append(options[0][1:])
    perm=[i for i,s,o in params];signs=[s for i,s,o in params];offsets=[o for i,s,o in params]
    assert len(set(perm))==dim
    assert np.sum(np.any(X[:,perm]*signs+offsets!=Y,axis=1))==right['calibration_faults']
    R=np.array([q['signature'] for q in right['records']])
    result=[];used=set()
    for q in sorted(left,key=lambda q:q['id']):
        mapped=np.array(q['signature'])[perm]*signs+offsets
        matches=np.flatnonzero(np.sum(R!=mapped,axis=1)==right['record_faults_per_signature'])
        assert len(matches)==1
        idx=int(matches[0]);assert idx not in used;used.add(idx)
        result.append(q['id']+':'+right['records'][idx]['id'])
    return ','.join(result)


def solve_landmarks(d):
    base=np.array([q[1:] for q in d['base']],dtype=np.int64);plate=np.array(d['plate'])
    solutions=[]
    for perm in itertools.permutations(range(2)):
        for signs in itertools.product((1,-1),repeat=2):
            for scale in range(2,6):
                tr=base[:,perm]*signs*scale
                ts=(plate[:,None,:]-tr[None,:,:]).reshape(-1,2)
                trans,counts=np.unique(ts,axis=0,return_counts=True)
                for shift in trans[counts==22]:
                    visible={tuple(x) for x in plate}
                    ids=[q[0] for q,v in zip(d['base'],tr+shift) if tuple(v) in visible]
                    ans=','.join(sorted(ids))
                    if hashlib.sha256(ans.encode()).hexdigest()==d['answer_sha256']:
                        solutions.append(ans)
    assert len(solutions)==1
    return solutions[0]


def solve_serpentine(d):
    rows={}
    for y,values,encoded_mask in d['rows']:
        if y%2:values=values[::-1]
        mask=encoded_mask^17
        rows[y]=[v^mask for v in values]
    flat=sum([rows[y] for y in sorted(rows)],[])
    ans=''.join(d['alphabet'][flat[i]] for i in d['indices'])
    assert hashlib.sha256(ans.encode()).hexdigest()==d['answer_sha256']
    return ans


def solve_plates(art):
    d=payload_json(art)
    images={q['name']:np.asarray(Image.open(io.BytesIO(base64.b64decode(q['base64']))))[:,:,::-1].astype(np.int64) for q in art['payload'] if 'base64' in q}
    records=[]
    grid=np.array([(x,y) for y in range(1,16) for x in range(1,16)],dtype=np.int64)
    for plate in range(4):
        ref=images[f'plate-{plate}-reference.bmp'];exp=images[f'plate-{plate}-exposed.bmp']
        h,w,_=ref.shape
        marks=[np.argwhere(np.all(ref==color,axis=2))[:,::-1] for color in d['fiducial_bgr']]
        for origin,px,py in itertools.product(*marks):
            u=px-origin;v=py-origin
            if np.count_nonzero(u)!=1 or np.count_nonzero(v)!=1:continue
            if int(u@v)!=0 or int(u@u)!=int(v@v):continue
            positions=origin+grid[:,0,None]*u+grid[:,1,None]*v
            if np.any(positions<0) or np.any(positions[:,0]>=w) or np.any(positions[:,1]>=h):continue
            x,y=positions[:,0],positions[:,1]
            for c in range(3):
                channels=(grid[:,0]+2*grid[:,1]+c)%3
                bits=(ref[y,x,channels]^exp[y,x,channels])&1
                frame=np.packbits(bits,bitorder='big').tobytes()[:d['frame_bytes']]
                if frame[0] not in range(3) or frame[1]!=20:continue
                crc=struct.unpack('>I',frame[-4:])[0]
                if zlib.crc32(frame[:-4])!=crc:continue
                msg=frame[2:22].decode('ascii')
                records.append((plate,frame[0],msg))
    print("Valid plate frames:",records)
    bypart=[[r for r in records if r[1]==i] for i in range(3)]
    solutions=[]
    for choices in itertools.product(*bypart):
        if len({r[0] for r in choices})!=3:continue
        msg=''.join(r[2] for r in choices)
        if zlib.crc32(msg.encode())==d['combined_crc32']:solutions.append(msg)
    assert len(solutions)==1,solutions
    return solutions[0]


def solve_interaction(d):
    X=np.array([r['features'] for r in d['rows']],dtype=np.int64)
    y=np.array([r['output'] for r in d['rows']],dtype=np.int64);m=len(y);solutions=[]
    for i,j in itertools.combinations(range(d['features']),2):
        A=np.c_[np.ones(m,dtype=np.int64),X,X[:,i]*X[:,j]]
        n=A.shape[1]
        result=linprog(np.r_[np.zeros(n),np.ones(2*m)],A_eq=np.c_[A,np.eye(m),-np.eye(m)],b_eq=y,
                       bounds=[(-d['bound'],d['bound'])]*n+[(0,None)]*(2*m),method='highs')
        assert result.success
        coeff=np.rint(result.x[:n]).astype(np.int64)
        mismatch=A@coeff!=y
        if mismatch.sum()==d['corrupt_rows'] and coeff[-1]!=0:
            bad=[r['id'] for r,b in zip(d['rows'],mismatch) if b]
            solutions.append(f'{i},{j}|'+','.join(map(str,coeff))+'|'+','.join(sorted(bad)))
    assert len(solutions)==1,solutions
    return solutions[0]


def solve_alignment(d):
    a,b=d['first'],d['second'];n,m=len(a),len(b)
    sub,de,ins=d['substitution'],d['deletion'],d['insertion']
    dp=[[0]*(m+1) for _ in range(n+1)]
    for i in range(n,-1,-1):
        for j in range(m,-1,-1):
            choices=[]
            if i<n:choices.append(de[a[i]]+dp[i+1][j])
            if j<m:choices.append(ins[b[j]]+dp[i][j+1])
            if i<n and j<m:choices.append(sub[a[i]][b[j]]+dp[i+1][j+1])
            if choices:dp[i][j]=min(choices)
    i=j=0;ops=[]
    while i<n or j<m:
        if i<n and dp[i][j]==de[a[i]]+dp[i+1][j]:ops.append('D');i+=1
        elif j<m and dp[i][j]==ins[b[j]]+dp[i][j+1]:ops.append('I');j+=1
        else:
            assert i<n and j<m and dp[i][j]==sub[a[i]][b[j]]+dp[i+1][j+1]
            ops.append('M');i+=1;j+=1
    return str(dp[0][0])+'|'+''.join(ops)


def solve_trajectory(d):
    origin=np.array(d['anchored_position'],dtype=np.int64)
    frames=sorted(d['frames'],key=lambda q:q['tick'])
    positive=[f for f in frames if f['tick']>0]
    f1,f2=positive[:2];t1,t2=f1['tick'],f2['tick']
    h1,h2=t1*(t1-1)//2,t2*(t2-1)//2
    det=t1*h2-t2*h1
    seen=[set(map(tuple,f['points'])) for f in frames]
    vl,vu=d['velocity_bounds'];al,au=d['acceleration_bounds']
    solutions=set()
    for p1,p2 in itertools.product(f1['points'],f2['points']):
        q1=np.array(p1)-origin;q2=np.array(p2)-origin
        vn=q1*h2-q2*h1;an=t1*q2-t2*q1
        if np.any(vn%det) or np.any(an%det):continue
        v=vn//det;a=an//det
        if np.any(v<vl) or np.any(v>vu) or np.any(a<al) or np.any(a>au):continue
        positions=[origin+v*f['tick']+a*(f['tick']*(f['tick']-1)//2) for f in frames]
        if not all(tuple(p) in pts for p,pts in zip(positions,seen)):continue
        assert len(positions)==d['genuine_detections']
        ans=','.join(map(str,origin.tolist()+v.tolist()+a.tolist()))+'|'+';'.join(','.join(map(str,p)) for p in positions)
        solutions.add(ans)
    assert len(solutions)==1,solutions
    return solutions.pop()


def solve_circular(d):
    p=d['p'];n=len(d['probes'][0][0])
    def matrix(vec):return np.array([[vec[(i-j)%n] for j in range(n)] for i in range(n)],dtype=np.int64)
    A=np.vstack([matrix(x) for x,y in d['probes']])
    B=np.concatenate([y for x,y in d['probes']])
    kernel=modsolve(A,B,p)
    K=matrix(kernel)
    plaintext=[]
    for y in d['target']:plaintext.extend(modsolve(K,y,p).tolist())
    ans=bytes(plaintext).rstrip(b'\x00').decode('ascii')
    assert hashlib.sha256(ans.encode()).hexdigest()==d['answer_sha256']
    return ans


def solve_binary_lattice(d):
    width=d['width'];n=width+1
    X=[x|(1<<width) for x,y in d['traces']]
    Y=[y for x,y in d['traces']]
    rng=random.Random(0);best=[(len(X)+1,None,None) for _ in range(width)]
    for attempt in range(3000):
        indices=rng.sample(range(len(X)),n)
        rows=[X[i] for i in indices];rhs=[Y[i] for i in indices]
        valid=True
        for col in range(n):
            pivot=next((r for r in range(col,n) if rows[r]>>col&1),None)
            if pivot is None:valid=False;break
            rows[col],rows[pivot]=rows[pivot],rows[col];rhs[col],rhs[pivot]=rhs[pivot],rhs[col]
            for r in range(n):
                if r!=col and (rows[r]>>col&1):
                    rows[r]^=rows[col];rhs[r]^=rhs[col]
        if not valid:continue
        for bit in range(width):
            if best[bit][0]<=d['max_faults_per_output_bit']:continue
            parity_mask=sum(((rhs[j]>>bit)&1)<<j for j in range(n))
            errors=sum(((x&parity_mask).bit_count()&1)!=((y>>bit)&1) for x,y in zip(X,Y))
            if errors<best[bit][0]:best[bit]=(errors,parity_mask,attempt)
        if all(e<=d['max_faults_per_output_bit'] for e,mask,at in best):break
    assert all(e<=d['max_faults_per_output_bit'] for e,mask,at in best),best
    print("Binary calibration mismatches:",[e for e,_,_ in best],"RANSAC attempts",attempt+1)
    A=[[(mask>>j)&1 for j in range(width)] for e,mask,at in best]
    offset=np.array([(mask>>width)&1 for e,mask,at in best])
    decoded=[]
    for value in d['capture']:
        target=np.array([(value>>bit)&1 for bit in range(width)])^offset
        x=modsolve(A,target,2)
        decoded.append(sum(int(v)<<i for i,v in enumerate(x)))
    return ','.join(f'{v:05x}' for v in decoded)


def solve_constellation(art):
    cat=payload_json(art,'catalog.json');d=payload_json(art,'plate.json')
    starids=[row[0] for row in cat['stars']]
    C=np.array([complex(x,y) for id_,x,y in cat['stars']])
    F=np.array([complex(x,y) for x,y in d['fiducials']])
    ids=d['possible_fiducial_ids'];Z=np.array([C[starids.index(id_)] for id_ in ids])
    i,j=np.unravel_index(np.argmax(abs(F[:,None]-F[None,:])),(len(F),len(F)))
    O=np.array([complex(x,y) for x,y in d['detected_stars']])
    tree=cKDTree(np.c_[O.real,O.imag])
    low,high=d['scale_bounds'];tol=d['matching_tolerance'];answers=set()
    fidsets=set()
    for reflected in (False,True):
        Zr=Z.conjugate() if reflected else Z
        Cr=C.conjugate() if reflected else C
        for aidx,bidx in itertools.permutations(range(len(Z)),2):
            coef=(F[j]-F[i])/(Zr[bidx]-Zr[aidx])
            if not low<=abs(coef)<=high:continue
            translation=F[i]-coef*Zr[aidx]
            predicted=coef*Zr+translation
            distances=abs(F[:,None]-predicted[None,:])
            match=distances.argmin(axis=1)
            if len(set(match))!=len(F) or np.any(distances[np.arange(len(F)),match]>2*tol):continue
            # Refine the candidate with all five fiducials.
            A=np.c_[Zr[match],np.ones(len(F))]
            coef,translation=np.linalg.lstsq(A,F,rcond=None)[0]
            if not low<=abs(coef)<=high or np.any(abs(A@np.array([coef,translation])-F)>tol):continue
            fidid=tuple(sorted(ids[k] for k in match))
            fidsets.add(fidid)
            pred=coef*Cr+translation
            dist,nearest=tree.query(np.c_[pred.real,pred.imag])
            selected=[k for k in np.flatnonzero(dist<=tol) if starids[k] not in fidid]
            if len(selected)!=d['genuine_stars']:continue
            if len(set(nearest[selected]))!=len(selected):continue
            # Joint refinement and final tolerance check over genuine points.
            allin=np.r_[Zr[match],Cr[selected]]
            allout=np.r_[F,O[nearest[selected]]]
            M=np.c_[allin,np.ones(len(allin))]
            coef2,t2=np.linalg.lstsq(M,allout,rcond=None)[0]
            if np.any(abs(M@np.array([coef2,t2])-allout)>tol):continue
            ans=','.join(sorted(starids[k] for k in selected))+'|'+','.join(fidid)
            answers.add(ans)
    print("Constellation viable fiducial sets:",len(fidsets),"answers:",len(answers))
    assert len(answers)==1,answers
    return answers.pop()


def solve_phase(d):
    p=d['modulus'];nodes=d['nodes'];idx={s:i for i,s in enumerate(nodes)};n=len(nodes)
    M=np.zeros((n,n),dtype=np.int64)
    for r in d['readings']:
        a,b=idx[r['a']],idx[r['b']]
        M[a,b]=r['delta'];M[b,a]=-r['delta']%p
    anch,phase0=d['anchor'];anchor=idx[anch]
    phases=[]
    for i in range(n):
        if i==anchor:phases.append(phase0);continue
        candidates=[int((M[anchor,k]+M[k,i]+phase0)%p) for k in range(n) if k not in (anchor,i)]
        counts=collections.Counter(candidates).most_common()
        assert counts[0][1]>counts[1][1]
        phases.append(counts[0][0])
    bad=sorted(r['id'] for r in d['readings'] if (phases[idx[r['b']]]-phases[idx[r['a']]])%p!=r['delta'])
    print("Phase bad count:",len(bad),"metadata keys:",list(d))
    for key in ('faults','corrupt_edges','corrupt_readings'):
        if key in d:assert len(bad)==d[key]
    return ','.join(map(str,phases))+'|'+','.join(bad)


def solve_watermark(d):
    a=np.frombuffer(base64.b64decode(d['rgb']),dtype=np.uint8).reshape(d['height'],d['width'],3)
    bits=[int(np.bitwise_xor.reduce(a[y,x])&1) for x,y in d['fiducials']]
    ans=np.packbits(bits,bitorder='big').tobytes().decode('ascii')
    if 'answer_sha256' in d:assert hashlib.sha256(ans.encode()).hexdigest()==d['answer_sha256']
    return ans


def rational_solve(A,B):
    M=[[Fraction(v) for v in row]+[Fraction(rhs)] for row,rhs in zip(A,B)]
    n=len(A[0]);r=0
    for col in range(n):
        pivot=next((k for k in range(r,len(M)) if M[k][col]),None)
        if pivot is None:raise ValueError('rank deficient')
        M[r],M[pivot]=M[pivot],M[r]
        div=M[r][col];M[r]=[v/div for v in M[r]]
        for k in range(len(M)):
            if k!=r and M[k][col]:
                factor=M[k][col];M[k]=[x-factor*y for x,y in zip(M[k],M[r])]
        r+=1
    if any(any(row[n:]) for row in M[n:]):raise ValueError('inconsistent')
    return [M[i][-1] for i in range(n)]


def solve_perspective(d):
    rows=[];rhs=[]
    for x,y,us,vs in d['control']:
        u,v=Fraction(us),Fraction(vs)
        rows.append([x,y,1,0,0,0,-u*x,-u*y]);rhs.append(101*u)
        rows.append([0,0,0,x,y,1,-v*x,-v*y]);rhs.append(101*v)
    A=np.array(rows,dtype=float);B=np.array(rhs,dtype=float);rng=random.Random(0);models=set()
    for _ in range(250):
        chosen=rng.sample(range(len(d['control'])),4)
        subset=[i for q in chosen for i in (2*q,2*q+1)]
        try:guess=np.linalg.solve(A[subset],B[subset])
        except np.linalg.LinAlgError:continue
        fit=np.max(abs(A@guess-B).reshape(-1,2),axis=1)<1e-6
        if np.sum(fit)<len(d['control'])-5:continue
        try:model=rational_solve([rows[i] for i in subset],[rhs[i] for i in subset])
        except ValueError:continue
        bad=sum(not all(sum(c*v for c,v in zip(rows[2*q+k],model))==rhs[2*q+k] for k in (0,1)) for q in range(len(d['control'])))
        if bad<=5:models.add(tuple(model))
        if models:break
    assert len(models)==1
    a,b,c,e,f,g,h,i=next(iter(models))
    photo=list(map(Fraction,d['photograph']))
    solutions=[]
    for x,y in itertools.product(range(1,12),repeat=2):
        den=h*x+i*y+101
        if den and [(a*x+b*y+c)/den,(e*x+f*y+g)/den]==photo:
            solutions.append(f'{x},{y}')
    assert len(solutions)==1
    ans=solutions[0]
    assert hashlib.sha256(ans.encode()).hexdigest()==d['answer_sha256']
    return ans


def solve_dendrite(d):
    groups=collections.defaultdict(list)
    for a,b,value in d['replicates']:groups[tuple(sorted((a,b)))].append(value)
    pairs={}
    for key,values in groups.items():
        assert len(values)==7
        value,count=collections.Counter(values).most_common(1)[0]
        assert count==5
        pairs[key]=value
    parent={x:x for x in d['leaves']};members={x:{x} for x in d['leaves']}
    def root(x):
        while parent[x]!=x:x=parent[x]
        return x
    byheight=collections.defaultdict(list)
    for (a,b),height in pairs.items():byheight[height].append((a,b))
    answer=[]
    for height,edges in sorted(byheight.items()):
        roots={root(x) for a,b in edges for x in (a,b)}
        assert len(roots)==2,(height,roots)
        a,b=sorted(roots)
        for x in members[a]:
            for y in members[b]:assert pairs[tuple(sorted((x,y)))]==height
        parent[b]=a;members[a]|=members.pop(b)
        answer.append(str(height)+':'+','.join(sorted(members[a])))
    assert len(answer)==len(d['leaves'])-1 and len(members)==1
    return ';'.join(answer)


def hamming74(nibble):
    w=[0]*7
    for bit,pos in zip(range(3,-1,-1),(2,4,5,6)):w[pos]=(nibble>>bit)&1
    w[0]=w[2]^w[4]^w[6];w[1]=w[2]^w[5]^w[6];w[3]=w[4]^w[5]^w[6]
    return w


def solve_sheared(art):
    d=payload_json(art,'codebook-calibration.json');cap=payload_json(art,'capture.json')
    X=np.array([hamming74(n) for n,bits in d['training']],dtype=np.int64)
    Y=np.array([bits for n,bits in d['training']],dtype=np.int64)
    perm=[];polarity=[]
    for j in range(7):
        options=sorted((int(np.sum((X[:,i]^flip)!=Y[:,j])),i,flip) for i in range(7) for flip in (0,1))
        assert options[0][0]<options[1][0]
        _,i,flip=options[0];perm.append(i);polarity.append(flip)
    assert len(set(perm))==7 and np.all(np.sum((X[:,perm]^polarity)!=Y,axis=1)<=1)
    count=cap['word_count'];rawbits=np.array(list(map(int,cap['bits'])))
    assert len(rawbits)==7*count
    stored=rawbits.reshape(7,count)
    tag_plane={q['tag']:q['actual_plane'] for q in d['plane_tags']}
    exported=np.zeros((count,7),dtype=int)
    for i,tag in enumerate(cap['planes']):exported[:,tag_plane[tag]]=stored[i]
    canonical=np.zeros_like(exported)
    for j,i in enumerate(perm):canonical[:,i]=exported[:,j]^polarity[j]
    nibbles=[];corrected=0
    for word in canonical:
        syndrome=0
        for pos,bit in enumerate(word,1):
            if bit:syndrome^=pos
        if syndrome:
            word[syndrome-1]^=1;corrected+=1
        nibble=0
        for pos in (2,4,5,6):nibble=(nibble<<1)|int(word[pos])
        assert hamming74(nibble)==word.tolist()
        nibbles.append(nibble)
    raw=bytes(a*16+b for a,b in zip(nibbles[::2],nibbles[1::2]))
    assert zlib.crc32(raw[:-4])==int.from_bytes(raw[-4:],'big')
    print("Hamming corrected words",corrected,"of",count)
    return raw[:-4].decode('ascii')+'|'+','.join(map(str,perm))+'|'+''.join(map(str,polarity))


def solve_stripes(art,id_style='stem'):
    d=payload_json(art);p=d['field'];degree=d['degree'];errs=d['corrupt_per_group']
    groups=collections.defaultdict(list)
    for q in art['payload']:
        if 'base64' not in q:continue
        raw=base64.b64decode(q['base64']);ts=d['classification_tag_bytes']
        assert len(raw)==ts+1+2*d['value_columns']
        tag=raw[:ts].decode('ascii');x=raw[ts]
        values=list(struct.unpack('>'+str(d['value_columns'])+'H',raw[ts+1:]))
        name=q['name']
        if id_style=='stem':name=pathlib.PurePosixPath(name).stem
        elif id_style=='filename':name=pathlib.PurePosixPath(name).name
        groups[tag].append((name,x,values))
    chunks={};bad=[]
    for tag,rows in sorted(groups.items()):
        xs=[x for name,x,values in rows];ys=[values[0] for name,x,values in rows]
        qdeg=degree+errs
        A=[[pow(x,j,p) for j in range(qdeg+1)]+[-y*pow(x,j,p)%p for j in range(errs)] for x,y in zip(xs,ys)]
        B=[y*pow(x,errs,p)%p for x,y in zip(xs,ys)]
        sol=modsolve(A,B,p)
        locator=sol[qdeg+1:].tolist()+[1]
        damaged=[i for i,x in enumerate(xs) if sum(v*pow(x,j,p) for j,v in enumerate(locator))%p==0]
        assert len(damaged)==errs
        good=[i for i in range(len(rows)) if i not in damaged]
        V=[[pow(xs[i],j,p) for j in range(degree+1)] for i in good]
        coeff=modsolve(V,[rows[i][2] for i in good],p)
        for i,(name,x,values) in enumerate(rows):
            prediction=np.array([pow(x,j,p) for j in range(degree+1)])@coeff%p
            if i in damaged:
                assert np.all(prediction!=values);bad.append(name)
            else:assert np.array_equal(prediction,values)
        assert np.all((0<=coeff)&(coeff<=255))
        raw=bytes(coeff.ravel().tolist());index,length=raw[0],raw[1]
        end=2+length
        assert zlib.crc32(raw[:end])==int.from_bytes(raw[end:end+4],'big')
        assert not any(raw[end+4:]) and index not in chunks
        chunks[index]=raw[2:end].decode('ascii')
    assert sorted(chunks)==list(range(len(chunks)))
    return ''.join(chunks[i] for i in range(len(chunks)))+'|'+','.join(sorted(bad))


def solve_placement(d):
    P=d['placement'];D=d['distance'];W=d['interaction'];n=len(P)
    coords=np.array(d['sites'])
    assert np.array_equal(np.abs(coords[:,None]-coords[None,:]).sum(axis=2),D)
    choices=[[j for j in range(n) if P[i][j] is not None] for i in range(n)]
    assigned={};best_cost=10**18;best_vector=None;best_count=0;nodes=0
    def dfs(remaining,free,cost):
        nonlocal best_cost,best_vector,best_count,nodes
        nodes+=1
        if not remaining:
            vec=tuple(assigned[i] for i in range(n))
            if cost<best_cost:best_cost=cost;best_vector=vec;best_count=1
            elif cost==best_cost:
                best_count+=1
                if vec<best_vector:best_vector=vec
            return
        available={}
        lower=cost
        for i in remaining:
            opts=[]
            for j in choices[i]:
                if not free>>j&1:continue
                c=P[i][j]+sum(W[i][k]*D[j][s] for k,s in assigned.items())
                opts.append((c,j))
            if not opts:return
            opts.sort();available[i]=opts;lower+=opts[0][0]
        if lower>best_cost:return
        # Every unassigned pair must use distinct still-available sites.
        for ii,i in enumerate(remaining):
            for k in remaining[ii+1:]:
                if W[i][k]:
                    dist=min((D[j][s] for _,j in available[i] for _,s in available[k] if j!=s),default=None)
                    if dist is None:return
                    lower+=W[i][k]*dist
        if lower>best_cost:return
        i=min(remaining,key=lambda k:(len(available[k]),-sum(W[k][j] for j in remaining),k))
        rest=[k for k in remaining if k!=i]
        for inc,j in available[i]:
            if cost+inc>best_cost:continue
            assigned[i]=j
            dfs(rest,free^(1<<j),cost+inc)
            del assigned[i]
    dfs(list(range(n)),(1<<n)-1,0)
    print("Placement nodes",nodes,"optimum",best_cost,"optima",best_count)
    assert best_count==1 and best_vector is not None
    verify=sum(P[i][best_vector[i]] for i in range(n))+sum(W[i][j]*D[best_vector[i]][best_vector[j]] for i in range(n) for j in range(i+1,n))
    assert verify==best_cost
    return ','.join(map(str,best_vector))+'|'+str(best_cost)


def solve_transposed(art):
    d=payload_json(art)
    X=np.array([[(a>>i)&1 for i in range(8)] for a,b in d['samples']])
    Y=np.array([[(b>>i)&1 for i in range(8)] for a,b in d['samples']])
    perm=[];flip=[]
    for j in range(8):
        options=sorted((int(np.sum((X[:,i]^f)!=Y[:,j])),i,f) for i in range(8) for f in (0,1))
        assert options[0][0]<options[1][0]
        _,i,f=options[0];perm.append(i);flip.append(f)
    assert len(set(perm))==8
    original=np.zeros(d['size'],dtype=np.uint8)
    for q in art['payload']:
        if 'base64' not in q:continue
        j=int(pathlib.PurePosixPath(q['name']).stem)
        raw=base64.b64decode(q['base64']);assert len(raw)%5==0
        values=[]
        for bit,count in struct.iter_unpack('<BI',raw):
            assert bit in (0,1) and count>0
            values.extend([bit]*count)
        assert len(values)==d['size']
        original|=((np.array(values,dtype=np.uint8)^flip[j])<<perm[j])
    raw=original.tobytes()
    assert hashlib.sha256(raw).hexdigest()==d['archive_sha256']
    return raw[256:304].decode('ascii')


def solve_polyform(d):
    W,H=d['width'],d['height']
    holes={tuple(c) for c in d['holes']}
    board={(x,y) for y in range(H) for x in range(W)}-holes
    names=sorted(d['pieces'])
    cells=sorted(board,key=lambda q:(q[1],q[0]))
    ci={q:i for i,q in enumerate(cells)}
    anchors={n:tuple(q) for n,q in d['anchors'].items()}
    options=[]
    colopts=[[] for _ in range(len(cells)+len(names))]
    for ni,name in enumerate(names):
        shapes=set()
        for swap in (False, True):
            for sx,sy in itertools.product((-1,1),repeat=2):
                pts=[(sx*(y if swap else x),sy*(x if swap else y)) for x,y in d['pieces'][name]]
                mx=min(x for x,y in pts); my=min(y for x,y in pts)
                shapes.add(tuple(sorted((x-mx,y-my) for x,y in pts)))
        placements=set()
        anchor=anchors[name]
        otheranchors=set(anchors.values())-{anchor}
        for shape in shapes:
            for ax,ay in shape:
                dx,dy=anchor[0]-ax,anchor[1]-ay
                pts=frozenset((x+dx,y+dy) for x,y in shape)
                if pts <= board and not pts.intersection(otheranchors):
                    placements.add(tuple(sorted(pts,key=lambda q:(q[1],q[0]))))
        for pts in sorted(placements):
            cols=[ci[q] for q in pts]+[len(cells)+ni]
            mask=sum(1<<c for c in cols)
            k=len(options)
            options.append((name,pts,mask))
            for col in cols: colopts[col].append(k)
    goal=(1<<len(colopts))-1
    solutions=[]; nodes=0
    def search(used, selected):
        nonlocal nodes
        nodes+=1
        if used==goal:
            solutions.append(selected[:]); return
        remaining=goal ^ used
        best=None
        while remaining:
            bit=remaining & -remaining; remaining-=bit
            col=bit.bit_length()-1
            opts=[k for k in colopts[col] if not options[k][2]&used]
            if not opts: return
            if best is None or len(opts)<len(best):
                best=opts
                if len(best)==1: break
        for k in best:
            search(used|options[k][2],selected+[k])
            if len(solutions)>1:return
    search(0,[])
    assert len(solutions)==1, ("not unique",len(solutions))
    solution={options[k][0]:options[k][1] for k in solutions[0]}
    assert len(solution)==len(names)
    assert set(itertools.chain.from_iterable(solution.values()))==board
    assert sum(map(len,solution.values()))==len(board)
    result='|'.join(name+':'+','.join(f'{x}.{y}' for x,y in solution[name]) for name in names)
    print(f"Polyform: {nodes} search nodes, {len(options)} candidates, unique exact cover")
    return result


def solve_fracture(d):
    n=d['vertices']; costs=d['diagonal_cost']
    dp={(i,i+1):(0,()) for i in range(n-1)}
    for length in range(2,n):
        for i in range(n-length):
            j=i+length
            best=None
            for k in range(i+1,j):
                c1,e1=dp[i,k]; c2,e2=dp[k,j]
                extra=tuple((a,b) for a,b in ((i,k),(k,j)) if b>a+1)
                cand=(c1+c2+sum(costs[a][b] for a,b in extra),
                      tuple(sorted(e1+e2+extra)))
                if best is None or cand<best:best=cand
            dp[i,j]=best
    cost,edges=dp[0,n-1]
    assert len(edges)==len(set(edges))==n-3
    assert sum(costs[i][j] for i,j in edges)==cost
    assert not any(a<c<b<d or c<a<d<b for a,b in edges for c,d in edges)
    assert all(j>i+1 and (i,j)!=(0,n-1) for i,j in edges)
    print(f"Fracture: minimum cost {cost}, {len(edges)} noncrossing internal diagonals")
    return str(cost)+'|'+','.join(f'{i}-{j}' for i,j in edges)


# True means the solver consumes the whole record (multiple/binary payloads);
# False means it consumes that record's first JSON payload.
RECORD_SOLVERS = [
    [(solve_seating, False), (projection_L1, False)],
    [(solve_calibration, True), (solve_composite, False)],
    [(solve_parities, False), (solve_walking, False)],
    [(solve_scans, False), (solve_overlapping, False)],
    [(solve_meridian, True), (solve_network, False)],
    [(solve_relative, True), (solve_bitbus, False)],
    [(lambda art: solve_mosaic_model(build_mosaic(art)), True),
     (solve_scanlines, False)],
    [(solve_spectrum, False), (solve_inscriptions, False)],
    [(solve_matching, True), (solve_landmarks, False)],
    [(solve_serpentine, False), (solve_plates, True)],
    [(solve_interaction, False), (solve_alignment, False)],
    [(solve_trajectory, False), (solve_circular, False)],
    [(solve_constellation, True), (solve_binary_lattice, False)],
    [(solve_phase, False), (solve_watermark, False)],
    [(solve_perspective, False), (solve_dendrite, False)],
    [(solve_sheared, True), (solve_stripes, True)],
    [(solve_placement, False), (solve_transposed, True)],
    [(solve_polyform, False), (solve_fracture, False)],
]


def negative_tests(data, token, meta, layout, dispatch, control, packets,
                   answer_history):
    """Show that incorrect keys/serialization do not decode valid packets."""
    results = {}
    def must_fail(name, operation):
        try:
            operation()
        except (ValueError, AssertionError, zlib.error, UnicodeDecodeError):
            results[name] = "rejected"
        else:
            raise AssertionError("Negative test unexpectedly succeeded: " + name)

    wrong_token = ("0" if token[0] != "0" else "1") + token[1:]
    must_fail("wrong_outer_token", lambda: decrypt_archive(
        data[layout["cipher_offset"]:], wrong_token, meta["archive"]))
    altered = bytearray(data[layout["cipher_offset"]:])
    altered[len(altered) // 2] ^= 1
    must_fail("damaged_outer_ciphertext", lambda: decrypt_archive(
        bytes(altered), token, meta["archive"]))
    must_fail("wrong_dispatch", lambda: decode_packet(
        1, dispatch + "X", control, packets))
    previous = "\n".join(answer_history[1])
    must_fail("trailing_newline_in_answer_pair", lambda: decode_packet(
        2, previous + "\n", control, packets))
    must_fail("altered_canonical_answer", lambda: decode_packet(
        2, previous + "X", control, packets))
    must_fail("wrong_packet_index", lambda: decode_packet(
        2, dispatch, control, [packets[0], packets[0]]))
    return results


def solve(input_path: pathlib.Path, output_dir: pathlib.Path) -> dict:
    if not __debug__:
        raise RuntimeError("Do not use python -O; checks must remain enabled")
    data = input_path.read_bytes()
    output_dir.mkdir(parents=True, exist_ok=True)
    stage2, token, meta, panel_records, layout1 = recover_exposures(data)
    print("[+] Outer exposure token recovered; stage-two SHA-256 verified")
    dispatch, control, packets, layout2 = recover_dispatch_and_packets(stage2)
    print("[+] Dispatch CRC-32 verified; %d packets recovered" % len(packets))
    assert len(packets) == len(RECORD_SOLVERS) + 1
    (output_dir / "stage2.bmp").write_bytes(stage2)
    (output_dir / "stage1_token.txt").write_text(token + "\n", encoding="ascii")
    (output_dir / "dispatch.txt").write_text(dispatch + "\n", encoding="ascii")
    save_json(output_dir / "stage1_metadata.json", meta)
    save_json(output_dir / "stage1_panels.json", panel_records)
    save_json(output_dir / "stage2_control.json", control)

    previous = dispatch
    answer_history, records_report = {}, []
    for index, solvers in enumerate(RECORD_SOLVERS, 1):
        plain = decode_packet(index, previous, control, packets)
        (output_dir / ("packet_%02d.html" % index)).write_bytes(plain)
        records = parse_records(plain)
        answers = []
        diagnostics = io.StringIO()
        with contextlib.redirect_stdout(diagnostics):
            for record, (function, whole_record) in zip(records, solvers):
                argument = record if whole_record else payload_json(record)
                answer = function(argument)
                assert isinstance(answer, str) and "\n" not in answer
                answers.append(answer)
        answer_history[index] = answers
        previous = "\n".join(answers)  # Exactly one LF, no trailing LF.
        records_report.append({
            "packet": index, "titles": [r["title"] for r in records],
            "cipher_bytes": len(packets[index - 1]),
            "plaintext_bytes": len(plain), "plaintext_sha256": sha256(plain),
            "answers": answers,
            "joined_answers_sha256": sha256(previous.encode("utf-8")),
            "solver_diagnostics": diagnostics.getvalue().splitlines(),
            "verified_by_next_packet": True
        })
        print("[+] Packet %02d/%02d solved: %s" %
              (index, len(RECORD_SOLVERS), " / ".join(r["title"] for r in records)))
    terminal = decode_packet(len(packets), previous, control, packets)
    assert re.fullmatch(rb"BYPASS_CTF\{[^{}\r\n]+\}", terminal)
    flag = terminal.decode("utf-8")
    checks = negative_tests(data, token, meta, layout1, dispatch, control,
                            packets, answer_history)
    report = {
        "input": {"filename": input_path.name, "bytes": len(data),
                  "sha256": sha256(data), "bmp": layout1},
        "stage1_token": token, "stage1_panels": panel_records,
        "stage2": {"bytes": len(stage2), "sha256": sha256(stage2),
                   "expected_sha256": meta["archive"]["sha256"], "bmp": layout2},
        "dispatch": dispatch, "dispatch_crc32": zlib.crc32(dispatch.encode("ascii")),
        "expected_dispatch_crc32": control["dispatch_crc"],
        "packet_count": len(packets),
        "packet_cipher_lengths": [len(p) for p in packets],
        "records_solved": 2 * len(RECORD_SOLVERS),
        "records": records_report,
        "terminal": {"bytes": len(terminal), "sha256": sha256(terminal),
                     "flag": flag},
        "negative_tests": checks,
        "dependencies": {
            name: importlib.metadata.version(name)
            for name in ("numpy", "Pillow", "scipy", "beautifulsoup4")
        },
        "verification_scope": (
            "Offline reconstruction from the original BMP. Embedded hashes, "
            "CRCs and record constraints checked; all 19 packet zlib streams "
            "decoded. No external scoreboard submission. HMAC is used as a "
            "keystream generator, not an authentication tag."
        )
    }
    save_json(output_dir / "answers.json", answer_history)
    save_json(output_dir / "verification.json", report)
    (output_dir / "flag.txt").write_text(flag + "\n", encoding="ascii")
    print("\nVERIFIED FLAG: " + flag)
    print("All 36 records solved, 19 packets decoded; six negative tests passed.")
    return report


def main() -> int:
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("input", type=pathlib.Path,
                        help="Original Firefly_Darkroom.bmp")
    parser.add_argument("--output-dir", type=pathlib.Path,
                        default=pathlib.Path("firefly_darkroom_recovered"))
    args = parser.parse_args()
    try:
        solve(args.input, args.output_dir)
    except (OSError, ValueError, AssertionError, zlib.error,
            RuntimeError, TimeoutError) as exc:
        print("Recovery failed: %s: %s" % (type(exc).__name__, exc), file=sys.stderr)
        return 1
    return 0


if __name__ == "__main__":
    raise SystemExit(main())

```
