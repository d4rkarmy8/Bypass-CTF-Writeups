# The Last Witness

- **Category:** Hardware / Reverse Engineering
- **Input:** `The_Last_Witness.zip`
- **Flag:** `BYPASS_CTF{9a549df95f703b1ba88fcc1f1137edc48697ca629dc99dc12a2ce4c726b2729f}`

## Summary

The archive holds a ROM dump taken through a miswired reader and two logic captures of an 8051 data recorder dumping its battery-backed RAM. The dump is not plain: each transmitted byte is an XOR of three rotated RAM bytes chosen by ROM tables and a diode matrix. The solution is to unscramble the ROM, reverse the firmware, decode both captures, solve the RAM contents as a linear system over GF(2), and then undo the record encoding. The SHA-256 of the 32 samples in the newest generation's complete groups is the flag.

## Files

| File | Purpose |
| --- | --- |
| `board.net` | Netlist: 8051 at 12 MHz, 27C256 ROM, battery-backed RAM, 4x16-bit ADC, two PCF8574 I2C expanders on an 8x8 diode matrix |
| `reader.bin` | 32 KiB ROM dump with address and data lines swapped |
| `continuity.csv` | Partial logical-to-reader pin map |
| `code-probe.csv` | Ten known bytes at known logical addresses |
| `scope-1.vcd`, `scope-2.vcd` | Captures of SDA, SCL and the serial line in the two dump modes |
| `submission.txt` | Serialization rules for the hash |

## 1. Unscrambling the ROM

Six address lines and six data lines are unknown, so there are 720 x 720 combinations. Checking each against the ten probe bytes leaves **6**. The data map is unique; only A12, A13 and A14 remain interchangeable, because every probe address is below `0x0300`.

All six candidates contain the same code in the first 4 KiB. They differ only in which of three 2 KiB table pages lands at `0x1000`, `0x2000` and `0x4000`. All three pages have the same structure, so they look equally plausible. The ambiguity is settled later:

- The firmware reads record markers at `0x3006 + 16*n`, so the first entry of the record layout table at `0x16A0` must be `06`. One page satisfies that, and it belongs at `0x1000`.
- The page at `0x2000` drives the dump equations. Only the right page gives a consistent system (step 4).

The third page is a decoy at `0x4000`.

## 2. What the firmware does

**Recording mode (P1.0 high).** Timer 0 interrupts every 10 ms. Each interrupt stores one 16-byte record in slot `(serial * 0x1D + 0x13) & 0x3F` of RAM at `0x3000`. The bytes are shuffled by the layout table:

| Index | Content |
| --- | --- |
| 0 | `5C` marker, cleared first and written last |
| 1-2 | Serial number, little endian |
| 3 | `serial & 7`, or `0x80` for the first sample of a group |
| 4-11 | Four encoded ADC values |
| 12-13 | Timer 1 total (spindle encoder), stored plain |
| 14 | CRC-8, polynomial `07`, initial value `A5`, over the *unencoded* sample and the generation |
| 15 | Generation |

Samples come in groups of eight. The first one is absolute and the other seven are differences from the previous sample. Each channel is then encoded with the S-box at `0x1700`, where `s` is the serial, `c` the channel, and `carry` comes from the last addition in the first line:

```text
enc_lo = S[delta_lo + (s & 0xFF) + 0x11*c]
enc_hi = S[(delta_hi ^ enc_lo ^ (s >> 8)) + 0x11*c + carry]
```

**Dump mode (P1.0 low).** The firmware reads the diode matrix over I2C and then sends 16-byte frames: `B7` with the ninth bit set, 13 data bytes, and a CRC-16/CCITT (initial value `FFFF`). The first data byte gives the type:

| Type | Content |
| --- | --- |
| `4A` | 64-bit map of slots with a valid `5C` marker |
| `D2` | Carry-mixed sums over six pairs of RAM bytes |
| `73` / `B6` | Dump frames 0-127 for P1.1 high / low |

Each of the eight payload bytes in a dump frame is the XOR of three terms. For frame `n` and a six-byte table entry `(mul, add, r0, r1, low, rot)`:

```text
slot = (((mul*n + add) ^ matrix[r0]) + swap_nibbles(matrix[r1])) & 0x7F
term = rol(RAM[0x3000 + slot*8 + low], (rot + n) & 7)
```

The read routine adds two traps:

- Three addresses per mode always read as zero.
- Six address pairs `(a, b)` are aliased. Reading either one returns `RAM[a] ^ rol(RAM[b], 1)`, so neither byte is ever visible alone.

## 3. Decoding the captures

The channel order differs between files, and some lines are inverted:

| Signal | `scope-1.vcd` | `scope-2.vcd` |
| --- | --- | --- |
| Serial | `ch0`, inverted | `ch1`, inverted |
| SCL | `ch1` | `ch2` |
| SDA | `ch2`, inverted | `ch0` |

The serial line uses 8051 mode 2: start, eight data bits, ninth bit, stop. The clock drifts during the capture, so a single bit time loses most frames. Fitting the bit time separately for each frame, and accepting it only when the framing and CRC-16 pass, gives **94 valid frames per capture**.

The I2C traffic gives a different matrix for each capture:

```text
scope-1: D1 B9 4B 53 23 3D D7 2C
scope-2: D8 D4 6F A2 35 93 BF 91
```

**Trap:** in each capture seven frame numbers appear twice with different contents, and both copies pass CRC-16. The CRC cannot tell which copy is genuine, so I set aside all 14 of those frames per capture. The remaining 78 + 78 are enough.

## 4. Solving the RAM

XOR and rotation are linear over GF(2), so every received bit is one equation in the 8192 RAM bits. The two modes together give 156 x 64 = 9984 equations. Each candidate table page was tested (the wrong ones were stopped early, after 50 contradictions):

| Page (cand. offset) | Rank | Contradictions |
| --- | --- | --- |
| `0x1000` | **8128** | **0 of 9984** |
| `0x2000` | 7991 | 76 of 8128 |
| `0x4000` | 7912 | 83 of 8064 |

Offsets refer to the first of the six wiring candidates. The correct page is unambiguous, and zero contradictions also confirms the matrix values and the accepted frames.

The rank is 64 short of full, which leaves 15 bytes undetermined. Twelve are the aliased pairs. The other three (`0x30B6`, `0x3261`, `0x3266`) lie in records that the final answer does not use.

## 5. Recovering the aliased bytes

The twelve aliased bytes fall in three records: serials 65535, 7 and 15. Each record has two pairs, so 16 unknown bits.

1. The record's CRC-8 cuts the 65536 options to 249, 256 and 235.
2. The `D2` frame ties the pairs of all three records together. Joining the lists against it leaves **exactly one** solution.

## 6. Choosing the samples

- The `4A` map marks slots 34 and 51 as unfinished, so they are ignored.
- The generations present are `FE`, `FF` and `00`. The counter has wrapped, so **`00` is the newest**, not `FF`.
- Generation `00` holds serials 65528-65535 and 0-26. The serial number wraps too, so 65528 comes first.
- Serials 24-26 are an incomplete group and are dropped.

That leaves four complete groups: 65528-65535, 0-7, 8-15 and 16-23. All 32 samples pass CRC-8. The first and last are:

```text
serial 65528: ADC 11766 15030 16162 20825, T1 4557
serial    23: ADC 56962 12162 20730 46904, T1 13756
```

Packing each as six little-endian 16-bit words gives 32 x 12 = 384 bytes, and the SHA-256 of that stream is the flag.

## Reproduction

The solver needs only Python 3.10 or later, with no extra packages, and takes about a minute:

```powershell
python .\The_Last_Witness_Solver.py "C:\Users\sahil\Downloads\The_Last_Witness.zip"
```

Expected output, with the sample list shortened:

```text
[1] wiring candidates: 6
[2] valid frames: 94 + 94; matrix d1b94b53233dd72c / d8d46fa23593bf91
[3] unique dump frames: [78, 78], repeated-index frames set aside: [14, 14]
    table page 0: rank 8128, contradictions 0 of 9984
    ...
[4] unfinished slots: [34, 51]
    generations: {'00': 35, 'FE': 19, 'FF': 8}
    newest generation 00, complete groups start at [65528, 0, 8, 16]
[5] CRC-8 survivors per record: [249, 256, 235], after checksum frame: 1
    ...
[6] 384 bytes, every CRC-8 and serial valid
BYPASS_CTF{9a549df95f703b1ba88fcc1f1137edc48697ca629dc99dc12a2ce4c726b2729f}
```

## Verification

The result rests on independent checks that all agree: CRC-16 on every frame used, 9984 linear equations with no contradictions, a single solution for the aliased bytes, and a valid CRC-8 and serial number on all 32 samples. The recovered T1 totals also rise by a steady 4,000-5,000 counts per sample, wrapping at 65536, as expected from a turning spindle.
