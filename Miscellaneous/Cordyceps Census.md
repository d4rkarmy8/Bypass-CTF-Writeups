# Cordyceps Census

**CTF:** BYPASS CTF
**Files:** `Cordyceps_Census.csv` (1.7 MB)
**Flag format:** `BYPASS_CTF{...}`

> A handwritten quarantine register was transcribed shortly before its keeper disappeared. The final entries point to an account that was deliberately buried.

## Summary

The CSV holds a Sudoku, a set of glyphs and an encrypted archive of 55 layers. The Sudoku and glyphs give the first key. Each of the first 54 layers decrypts to two puzzles, and the answers to those two puzzles are the key to the next layer. Layer 55 is the flag.

There are 108 puzzles of 94 different types. No layer can be skipped, because its key depends on the answers before it.

## 1. Reading the CSV

The columns are `type,index,value`, with four row types:

| Type | Rows | Meaning |
|---|---|---|
| `control` | 1 | JSON describing the whole scheme |
| `grid` | 9 | Sudoku rows, `0` = blank |
| `glyph` | 57 | `[row, column, nine symbols]` |
| `archive` | 185 | Base64 fragments, indexed `sequence:part:total` |

The `control` row documents the encryption:

```text
count:    55
domain:   CC
stream:   XOR SHAKE256(domain ASCII || sequence u32be || previous UTF-8); inflate zlib
initial:  recovered dispatch
previous: canonical record answers in printed order, joined by LF, no trailing LF
terminal: UTF-8 flag
```

## 2. Recovering the first key

Solve the Sudoku, which has one solution. Then, for each glyph in numeric order, look up the solved digit `d` at its row and column and take the `d`-th of its nine symbols. The 57 symbols spell:

```text
DISPATCH-835D797EDFF39EC7FEA0C21742B17BCAF687E1686DB47A42
```

## 3. Decrypting a layer

```python
ks = hashlib.shake_256(b"CC" + struct.pack(">I", seq) + prev.encode()).digest(len(ct))
pt = zlib.decompress(bytes(a ^ b for a, b in zip(ct, ks)))
```

For layer 1, `prev` is the dispatch string. The plaintext is another CSV, `record,name,specification,observations`, with **two** rows. The specification states the puzzle and the exact answer format.

### Key for the next layer

From layer 2 onward, `prev` is the **two answers of the immediately preceding layer**, joined by a newline. It is not every answer so far.

```python
prev = answer_1 + "\n" + answer_2
```

### Built-in check

A wrong answer, or a right one in the wrong format, gives a wrong keystream, and zlib rejects the result. So each layer that opens confirms both answers before it.

## 4. Solving the puzzles

Each specification describes one self-contained puzzle, so write one solver per puzzle type and dispatch on the `name` column. The main techniques:

| Technique | Example puzzles |
|---|---|
| Linear algebra mod p or GF(2) | Unwritten Parities, Circular Multiplication, Carry Cipher |
| Random sampling to reject false rows | Composite Register, Ghost Instrument, Interaction Ghost, Perspective Survey |
| Berlekamp-Welch error correction | Stripe Morgue, Split Codeword, Numbered Shares |
| Chinese remainder theorem | Congruence Matrix, Residue Mirror, Residue Chronicle |
| Offset voting for point matching | Anonymous Scans, Anonymous Landmarks, Anisotropic Survey |
| Meet in the middle | Twofold Inventory, Subset Transcript, Threefold Budget |
| Dynamic programming | Sequence Alignment, Latent Channel, Trellis Echo, Sealed Cargo |
| Best-first or branch-and-bound search | Blackout Timetable, Clockwork Labyrinth, Coupled Placement |
| Backtracking | Polyform Foundry, Cipher Cages, Mosaic of Salt |
| Integer and linear programming | Projection Calc, Network Projection |
| Audio tone detection | Phantom Choir, Spectrum Card |
| CRC or SHA-256 guided reassembly | Differential Stream, Archive of Echoes, Reordered Alphabet |

### Details that matter

- **Relative Datum (layer 26):** the rejected range IDs must include *every* station that disagrees with the true beacon, including those that agree with a decoy beacon.
- **Spectrum Card (layers 34 and 48):** the recording starts with silence, so start decoding at the first non-zero sample instead of trying every offset.

## 5. Flag

The answers from layer 54 open layer 55, which is plain text:

```text
BYPASS_CTF{cordyceps_census_d2cb6be32e9057854b43abc5ade69799}
```

## Running the solver

`Cordyceps_Census_Solver.py` runs the whole chain from the original CSV. It takes about 42 seconds.

```bash
pip install numpy scipy sympy pillow
python Cordyceps_Census_Solver.py Cordyceps_Census.csv
```

Don't use Python's `-O` option, since the assertions are used as checks.

## Appendix: puzzles by layer

| Layer | Puzzle 1 | Puzzle 2 |
|---|---|---|
| 1 | Glass Orchard: False Plates | Overlapping Export |
| 2 | Feedback Alphabet | Ivory Mosaic: Missing Runs |
| 3 | Blackout Timetable | Trajectory Forge |
| 4 | Unglossed Register | Root Register |
| 5 | Twofold Inventory | Quiet Carrier: Overlapping Frames |
| 6 | Reservoir Relay | Circular Multiplication |
| 7 | Shifted Scanlines | Erased Stripes |
| 8 | Adjacent Powers | Sequence Alignment |
| 9 | Stripe Morgue | Fracture Plane |
| 10 | Causal Order | Cold Constellation: Twin Plates |
| 11 | Column Cipher | Anonymous Scans |
| 12 | Drifted Public Clocks | Locked Circuit: Clockwork Labyrinth |
| 13 | Last Logbook: Anonymous Media | Latent Channel |
| 14 | Congruence Matrix | Resonance Kernel |
| 15 | Prism Matrix | Feedback Cell |
| 16 | Line of Sight | Factory Interlock |
| 17 | Weighted Syntax | Mutual Preference |
| 18 | Anonymous Landmarks | Unwritten Parities |
| 19 | Fractional Press | Circular Bloom: Repeated Islands |
| 20 | Exponent Ledger | Subset Transcript |
| 21 | Alias Notebooks | Differential Stream |
| 22 | Residue Mirror | Polyform Foundry |
| 23 | Projection Calc | Single-Pass Itinerary |
| 24 | Mixed Radix | Walking Survey |
| 25 | Trellis Echo | Black Pendulum: Phantom Clock |
| 26 | Relative Datum | Phase Mesh |
| 27 | Matching Vault | Scarred Inscription |
| 28 | Phantom Choir: Detuned Pilot | Rotated Bit Bus |
| 29 | Composite Register | Residue Chronicle |
| 30 | Meridian Ash: Broken Datum | Serial Operators |
| 31 | Fragmented Seating | Archive of Echoes: Broken Directory |
| 32 | Split Codeword | Coupled Placement |
| 33 | Threefold Budget | Violet Transit: Curfew Network |
| 34 | Spectrum Card | Drift Register |
| 35 | Lane Permutation | Cipher Cages |
| 36 | Mosaic of Salt: Damaged Tesserae | Sable Grammar: Fractured Dialects |
| 37 | Interference Spectrum | Numbered Shares |
| 38 | Signed Road Register | Two Half-Rounds |
| 39 | Hidden Dendrite | Carry Cipher |
| 40 | Projective Alphabet | Red Dispatch: Shared Rig |
| 41 | Balanced Severance | Triangular Function |
| 42 | Directory Rollback | State Bus |
| 43 | Copper Ledger: Split Settlement | Reordered Alphabet |
| 44 | Ghost Instrument: Coupled Sensors | State Echo |
| 45 | Interaction Ghost | Sealed Cargo |
| 46 | Serpentine Film | Network Projection |
| 47 | Anisotropic Survey | Perspective Survey |
| 48 | Spectrum Card | Phase Mesh |
| 49 | Factory Interlock | Mixed Radix |
| 50 | Latent Channel | Prism Matrix |
| 51 | Directory Rollback | Erased Stripes |
| 52 | Composite Register | Cold Constellation: Twin Plates |
| 53 | Fragmented Seating | Carry Cipher |
| 54 | Twofold Inventory | Drift Register |
| 55 | Flag | |
