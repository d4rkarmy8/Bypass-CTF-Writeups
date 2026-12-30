# Dead Air Hymn

**Event:** BYPASS CTF
**Category:** Forensics / Signals / Crypto / Misc (multi-stage)
**Flag:** `BYPASS_CTF{dead_air_hymn_1d946854842a069aa56e4dec90da72fb}`

> *A damaged radio in an abandoned safehouse plays a final transmission from the night the evacuation failed.*

We get a single file, `Dead_Air_Hymn_1.wav`. It plays as interference and tones, but the WAV is a container for three separate layers:

1. A DTMF-style radio broadcast hidden in the stereo difference signal. It decodes to a **dispatch key**.
2. A packed, encrypted archive of 55 records hidden in a custom RIFF chunk.
3. A **key chain**: each record is decrypted with the answers to the record before it. Records 1–54 each hold two puzzles (108 in total). Record 55 holds the flag.

So the flag only falls out if every one of the 108 puzzles is answered correctly and in the exact canonical format.

---

## 1. The RIFF container

Run `strings` or a hex dump and it's clear there's more than audio in here. Walk the RIFF chunks yourself, reading each size as a little-endian u32 and padding odd-length chunks to an even boundary:

```python
o = 12
while o + 8 <= len(d):
    tag = d[o:o+4]; n = struct.unpack('<I', d[o+4:o+8])[0]
    print(tag, o, n)
    o += 8 + n + (n & 1)
```

| Tag    | Offset  | Payload bytes | Role |
|--------|---------|---------------|------|
| `fmt ` | 12      | 16            | PCM, 2 channels, 8000 Hz, 16-bit |
| `nrly` | 36      | 256           | JSON: radio framing / coding notes |
| `data` | 300     | 1,685,396     | Stereo samples |
| `nIDX` | 1685704 | 497           | JSON: archive transport / key-chain notes |
| `nARC` | 1686210 | 4,704,852     | Nibble-packed encrypted records |

Most audio tools silently drop unknown chunks, so never convert or re-save the file. Parse it raw.

The `nrly` and `nIDX` chunks are plain JSON hints. Together they describe the radio framing, the Hamming/interleaving scheme, the archive packing and how the key chain works.

---

## 2. The radio layer

### 2.1 Cancel the interference

Both channels carry loud common-mode tones. The wanted signal is differential, so subtract the channels in a wide integer type to avoid int16 overflow:

```python
s = np.frombuffer(data, '<i2').astype(np.int64)
diff = s[0::2] - s[1::2]
```

The common-mode tones cancel completely. What's left is split by runs of exact zeros into **nine regions**: one calibration segment followed by eight packet transmissions.

### 2.2 Learn the alphabet from the calibration pilot

The calibration region is 9,840 samples, which is 16 symbols × **615 samples**. The nominal symbol length is 600, so the transmitter clock is stretched by **1.025**. That stretch also applies to the packets: their nominal alternating 480/600-sample symbols are actually **492/615**.

The pilot plays the 16 hex symbols `0`–`F` in order. FFT each 615-sample slice and take the strongest peak below and above ~1050 Hz:

* Low group: **676.4, 754.5, 832.5, 923.6 Hz**
* High group: **1183.7, 1300.8, 1443.9, 1587.0 Hz**

That gives four low and four high tones. They aren't standard DTMF frequencies, and the mapping is **not** the telephone-keypad layout, so record the pilot's (low, high) pair for each symbol and classify every later symbol by its nearest pilot pair.

### 2.3 Decode the packets

Each packet uses alternating symbol lengths, but you don't know whether it starts short or long. Try both phases and keep the one whose decoded string starts with the sync word **`DABCA1`**.

After the sync:

1. Three hex symbols give `byte_count`.
2. The remaining hex symbols are bits, MSB first.
3. Take the first `14 × byte_count` bits, reshape them as **7 rows**, then transpose. Each column is a **Hamming(7,4)** codeword. This interleave spreads a misread symbol's 4 bits across 4 different codewords, so each one only needs a single-bit fix.
4. Fix each codeword using its syndrome (parity at positions 1, 2, 4), take the data bits at positions **3, 5, 6, 7**, and pair the nibbles into bytes.

The frame layout is:

```
"NR" | index:u8 | total:u8 | stream_crc:u32be | length:u8 | payload | crc:u32be
```

Note: the per-packet CRC32 covers the **whole frame** from `NR` up to the end of the payload, not just the payload. If you CRC only the payload, every packet looks broken.

### 2.4 Throw out the retransmission decoys

Eight packets carry six indices (0–5). Indices **1 and 4** each appear twice with *different* payloads, and **both copies pass their own CRC**. Picking the first or last copy is a guess.

Use the stream CRC every packet carries (`0x1f235eaf`) instead. Try all 2 × 2 = 4 ways of joining the six payloads, and exactly one matches. That stream is zlib (`78 da`), and it inflates to:

```
DISPATCH-E02E116A84FBD5D1175F53FBC32DDDEB1A55AD55EF66B762
```

---

## 3. The archive layer

### 3.1 Unpack `nARC`

Read `nARC` as little-endian u16 words and keep only the **low nibble** of each one. Join consecutive nibbles high-first into bytes:

```python
w = np.frombuffer(arc, '<u2') & 15
stream = bytes(((w[0::2] << 4) | w[1::2]).astype(np.uint8))   # 1,176,213 bytes
```

The result is **55 records**, each prefixed with a little-endian u32 length.

### 3.2 The key chain

```python
seed  = b"DH" + i.to_bytes(4, "big") + previous.encode()
key   = hashlib.shake_256(seed).digest(len(ciphertext))
plain = zlib.decompress(bytes(a ^ b for a, b in zip(ciphertext, key)))
```

* Record 1: `previous` = the dispatch string.
* Record *i*: `previous` = record *i−1*'s two canonical answers, **joined by a single `\n`, no trailing newline**.

Records 1–54 start with `NRC4`, followed by `u32le length | JSON task` pairs. Each task has a `specification`, a `Canonical answer:` format and its `observations` (JSON, base64 images, audio, binary shards).

This chain is also the best debugging tool you have. A wrong answer, wrong ordering, wrong integer format or a stray space makes `zlib.decompress` fail on the next record straight away. So every pair of answers is checked the moment you try to open the next record.

---

## 4. The 108 puzzles

Records 48–54 reuse puzzle types from earlier records with new data, which leaves **94 distinct puzzle types**. They fall into a few families. A tested solver for every type is in `dead_air_hymn_solver/solvers/`.

### Robust fitting with planted faults
Most puzzles are "recover a model when *k* rows are corrupted". The general approach: **RANSAC** over minimal subsets, solved exactly (with `Fraction` or over GF(p)), keeping the model whose inlier count matches the stated fault count *exactly*.

* *Numbered Shares, Split Codeword, Rational Refraction*: polynomial / rational-function fits over GF(p) with altered points.
* *Interaction Ghost*: try every one of the 15 interaction pairs; only the true pair gives an integer, in-bound model with exactly the genuine number of inliers.
* *Field of Mirrors, Parity Cathedral*: each row gives an *unordered* pair {f(x), g(x)}. Fit **s = f+g** (degree d) and **q = fg** (degree 2d) instead, then take a polynomial square root of `s² − 4q` to split f and g.
* *Drifted Public Clocks, Drift Register, Frozen Recurrence, Composite Register, Circular Multiplication*: per-channel integer/modular fits followed by inversion.
* *Ghost Instrument: Coupled Sensors*: the **majority model of instrument A is the decoy** (25 of 48 rows). Keep the A-model with exactly 23 inliers that *also* explains instrument B (after its permutation and floor-quantized gain/bias) with exactly the stated number of B rejects.

### Finite fields, codes and linear algebra
* *Unwritten Parities, Triangular Function, Binary Lattice, Nonlinear Parity*: GF(2) elimination, using RANSAC for the noisy bits. *Nonlinear Parity* fits each output bit as a degree-≤2 ANF over 37 monomials.
* *Eight-Lane Stegogram, Sheared Codebook, Masked Parity Volume, Rotated Bit Bus, Lane Permutation*: recover each output position's source index and XOR mask by majority vote over the calibration probes, then undo it and Hamming/parity decode.
* *Erased Stripes, Stripe Morgue*: XOR parity and Reed–Solomon-style recovery over GF(257). In *Stripe Morgue*, keep **leading zero coefficients**: the degree is only an upper bound in zero-padded frames.
* *Residue Chronicle, Residue Mirror, Congruence Matrix*: CRT, choosing which faulty channels to drop by checking the given hash.
* *Trellis Echo*: learn each channel's convolutional generator mask and polarity from training, then **Viterbi** decode.

### Signals
* *Phantom Choir, Spectrum Card, Quadrature Watermark*: the pilot or training audio gives the clock stretch and the symbol-to-tone codebook. Scale the frequencies by 1/stretch, try both alternating-length phases, and check the CRC.
* *Chirp Alphabet*: the symbols last **97 samples** (80 nominal, stretched). Match each one with *quadrature* correlation against chirp templates, since phase resets every symbol. The 32 slope-to-symbol assignments come from the pilot.
* *Differential Phase*: data is carried in phase **increments** between 48-sample blocks (DFT bin 5), not in absolute phase.
* *Quiet Carrier*: DSSS. Chips are 3 samples with one extra sample every 19th chip. Search start offset × 10 chip codes × polarity for the sync word, despread, deinterleave column-major and Hamming decode.

### Search and optimisation
* *Polyform Foundry*: exact cover with anchor constraints (Algorithm X).
* *Cipher Cages, Ivory Mosaic, Projection Calc, Signed Road Register, Causal Order, Fragmented Seating, Threefold Budget, Interference Spectrum*: CP-SAT (OR-Tools), with uniqueness checks and lexicographic tie-breaking where the spec asks for it.
* *Coupled Placement*: an 11-facility quadratic assignment problem. CP-SAT is too slow here; a small **C branch-and-bound** solves it instantly.
* *Balanced Severance, Sealed Cargo, Twofold Inventory, Subset Transcript*: brute force or meet-in-the-middle with exact tie-breaks.
* *Sequence Alignment, Latent Channel, Weighted Syntax*: DP plus a backward cost-to-go table, so the lexicographically smallest optimal path can be read off greedily.

### Machines and ciphers
* *Packed Oracle, Clockwork Oracle*: brute force the 7! opcode-to-operation mappings against the compound traces and recover the export permutation. Then run the main program **backwards** from the terminal state.
* *State Echo*: rebuild the Mealy machine with CP-SAT. The first emissions and end states are trusted; later emissions are soft constraints.
* *Reversible Loom*: a Feistel-style elementary CA (`(A,B) → (B, A ⊕ Rule(B))`). Brute force the rule × rotation, then rewind.
* *Serial Operators, Integer Lifts, Feedback Cell, Carry Cipher, Feedback Alphabet, Two Half-Rounds, Projective Alphabet, Column Cipher, Mixed Radix, Exponent Ledger, Postfix Scriptorium*: recover the parameters from the probes, then invert.

### Reconstruction from fragments
* *Mosaic of Salt*: edge-matching jigsaw with backtracking.
* *Archive of Echoes: Broken Directory*: about 1,500 locally plausible block chains. Only the whole-archive SHA-256 picks the right one.
* *Glass Orchard: False Plates*: find the fiducial triad in the BMP, sample the logical grid, and decode the LSB parity. One fragment is a **checksum-valid alternate**, so use the combined CRC to choose.
* *Cold Constellation: Twin Plates*: similarity transform (including reflection) from 5 fiducials, then nearest-neighbour matching.
* *Circular Bloom: Repeated Islands*: de Bruijn assembly of a 742-base circular genome. The repeats allow hundreds of Eulerian circuits, and the **seven paired reads** pick out the one true assembly.
* *Scarred Inscription*: for each inscription, try every single-indel correction of the copies plus one substitution, keeping the candidate that matches the CRC **and** is within edit distance 2 of every copy.
* *Textile Codec*: run-length + MTF (initial table from witness majority votes) + BWT inverse, brute-forcing the primary index against each block's CRC.
* *Sable Grammar*: morphological analysis. Prefixes `qu-`/`za-` mark subject/object, `-il`/`-or` mark singular/plural (irregular plural stems included), and `-es`/`-ak`/`-um` mark future/past/present.

### Puzzles whose wording is easy to misread
The key chain catches these, but they cost time:

| Puzzle | Trap |
|---|---|
| *Relative Datum* (rec 19) | "Damaged range records" means **every** station not on the true beacon: the 15 decoy-beacon stations **plus** the 3 altered readings (18 IDs), not just the 3. |
| *Fragmented Seating* (rec 26) | `before` with value `0` means a **is** before b. The obvious reading is the wrong one. |
| *Reversible Loom* (rec 31) | Both rotation directions (24 and 23) pass calibration. Only **23** opens the next record. |
| *Coupled Sensors* (rec 46) | The majority model is the decoy (see above). |

---

## 5. The flag

Feeding record 54's two answers into the key derivation decrypts record 55 to 58 ASCII bytes:

```
BYPASS_CTF{dead_air_hymn_1d946854842a069aa56e4dec90da72fb}
```

SHA-256: `9cfe16056f25b0f1a3f78ec9699b3f62eddb6a26918b08dbff20220794a5793c`

---

## 6. Reproducing it

```bash
pip install numpy scipy ortools
gcc -O3 -o dead_air_hymn_solver/qap dead_air_hymn_solver/qap.c   # Coupled Placement
python3 dead_air_hymn_solver/solve_all.py Dead_Air_Hymn_1.wav
```

`solve_all.py` runs everything from the raw WAV: RIFF parsing, radio decoding, decoy rejection, archive unpacking, then all 54 records in chain order. It writes every answer to `answers.json` and prints the flag. A clean run takes a few minutes on a laptop.

## Takeaways
* Never trust a converted audio file. Parse the RIFF yourself and keep the unknown chunks.
* "Every packet passes its CRC" doesn't mean every packet is real. Look for a higher-level check (here, the stream CRC).
* In robust-fitting puzzles, the stated fault count is a hard constraint. Use it, and never assume the majority model is the genuine one.
* A chained key gives you a free oracle: if the next record decrypts, the previous answers were right.
