# The Shifting Transmission

## Result

**Status: solved locally.** The video provides enough information to reconstruct
a unique eight-state cycle under the quarter-turn orientation model. Every
letter in the 25-symbol master is recovered from the selected exposures.
The recovered plaintext also re-encrypts to all 40 symbols printed in the
video.

```text
BYPASS_CTF{ashes_remember_every_footstep_through_the_snow}
```

The original message is:

```text
ASHES REMEMBER EVERY FOOTSTEP THROUGH THE SNOW
```

This result was recovered and verified locally. No CTF-server submission was
performed, so server acceptance is not being claimed.

## Challenge description

> After the outbreak, the relay operators abandoned their last communication station.
>
> Ten damaged transmission exposures remain in a recovered recording. Their order has been lost, some orientations are uncertain, and most of their symbols are missing.
>
> The archive preserves one final encrypted transmission. Reassemble the relay's changing key and recover what the survivors were trying to say.
>
> Everything you need is inside the video.
>
> Flag format: `BYPASS_CTF{...}`

**Category:** video forensics, constraint solving, changing substitution cipher.

**Core idea:** the exposures are partial observations of one 5x5 alphabet
under a known sequence of row swaps. Infer their chronological positions
and orientations while enforcing a single, non-repeating master alphabet.
Discard the two inconsistent exposures, then invert the transmission rule.

## Files and requirements

The complete ZIP contains:

- The unchanged original `The_Shifting_Transmission.avi`.
- This writeup, including the complete solver and frame-extractor source below.
- `solve_shifting_transmission.py`: reconstruction, decryption, and validation.
- `extract_shifting_frames.py`: exact extraction of the source JPEG frames.
- `verify_shifting_solution.py`: a separate direct-search verifier.
- `observations.json`: the audited visual transcription of the input clues.
- `recovered/solution.json` and `recovered/flag.txt`.
- Source frames, readable PNG viewing copies, segment indexes, and test logs.
- `SHA256SUMS.txt`: checksums for the package contents.

**Python 3.10 or later; no pip packages are required for any supplied script.**
The AVI is Motion JPEG, allowing the extractor to copy its embedded JPEG
frames directly with standard-library RIFF parsing. FFmpeg is not required.

### Important distinction: extraction versus transcription

The frame extractor reads the actual AVI and copies its image bytes without
OCR. I visually read the instruction cards and the ten sparse grids.
Those visible observations are recorded in `observations.json` and in the
standalone solver's input constants.

The solver computes the master, the ordering, the orientations, the rejected
exposures, and the flag. None of those answers is hardcoded.

The optional AVI argument to the solver verifies the original source's
SHA-256. It does **not** automatically recognize letters from pixels. To audit
the image-to-text stage, compare the supplied transcript with the exact
source-frame images.

## 1. Inspect and extract the recording

The uploaded file has these properties:

| Property | Value |
| --- | --- |
| Container | AVI / RIFF |
| Video codec | Motion JPEG (`MJPG`) |
| Dimensions | 720 x 405 pixels |
| Frame rate | 12 frames per second |
| Frame count | 780 |
| Duration | 65 seconds |
| File size | 45,707,214 bytes |
| Streams | One video stream; no audio stream |
| Distinct embedded JPEG images | 16 |

SHA-256 of the supplied AVI:

```text
b1279aa80cfa5fa84c5fad9c43d9c867434d29825e8190733337f7d43d11f1a9
```

Extract its distinct frames:

```bash
python3 extract_shifting_frames.py The_Shifting_Transmission.avi --out frames
```

Expected summary:

```text
780 frames; 16 distinct JPEGs; 65 seconds
```

The output `frames/index.json` records every segment, its zero-based frame
range, timestamps, source-image checksum, and representative image.
An optional `--all` saves all 780 frames rather than only the 16 distinct
ones.

The 16 images consist of a title, three instruction cards, ten exposures,
a repeated interruption image, and the final ciphertext card. Consequently,
there is no need to OCR hundreds of repeated frames or guess which exposure
a brief interruption conceals.

Important instruction frames:

| Card | First frame | Time | Source image |
| --- | --- | --- | --- |
| Recovery protocol | 42 | 3.5 s | [View](evidence/frames/frame_0042.jpg) |
| Row sequence | 132 | 11.0 s | [View](evidence/frames/frame_0132.jpg) |
| Transmission rule | 396 | 33.0 s | [View](evidence/frames/frame_0396.jpg) |
| Final ciphertext | 660 | 55.0 s | [View](evidence/frames/frame_0660.jpg) |

## 2. Read the protocol before solving

The recovery card states:

```text
10 EXPOSURES / 8 GENUINE STATES.
TWO EXPOSURES ARE CORRUPTED.
ONE 5X5 MASTER / I AND J SHARE I.
BLANK CELLS = ERASED LETTERS.
DO NOT ALTER ANY VISIBLE LETTER.
AMBER NOTCH = ORIGINAL TOP-LEFT.
IF NOTCH LOST, INFER ORIENTATION.
EACH MASTER SYMBOL APPEARS ONCE.

SELECT ONE CONSISTENT EIGHT-STATE CYCLE
```

![Recovery protocol](evidence/frames/frame_0042.jpg)

These instructions impose several essential constraints:

1. Select exactly eight different exposures, one for each state.
2. Use the 25-symbol alphabet `ABCDEFGHIKLMNOPQRSTUVWXYZ`.
3. Each master cell has one letter, and each master letter occurs once.
4. Treat blanks as unknowns, not literal symbols.
5. Preserve every visible letter in a selected exposure.
6. Use a surviving notch to recover its original top-left corner.
7. For missing notches, test the four quarter-turn orientations.

There are **four** marked exposures: G9, Q3, F2, and D8. A surviving notch
does not guarantee that an exposure is genuine.

## 3. Transcribe the ten exposures

All grids below are in their **printed orientation**, before correction.
A period (`.`) denotes a blank/erased cell, not a ciphertext character.

| ID | Video frames (inclusive, 0-based) | Start time | Visible symbols | Amber notch | Exact source frame |
| --- | --- | --- | --- | --- | --- |
| G9 | 218-248 | 18.167 s | 6 | bottom_left | [View](evidence/frames/frame_0218.jpg) |
| M1 | 251-293 | 20.917 s | 5 | lost | [View](evidence/frames/frame_0251.jpg) |
| W2 | 296-321 | 24.667 s | 5 | lost | [View](evidence/frames/frame_0296.jpg) |
| Q3 | 324-360 | 27.000 s | 6 | bottom_left | [View](evidence/frames/frame_0324.jpg) |
| H5 | 363-395 | 30.250 s | 7 | lost | [View](evidence/frames/frame_0363.jpg) |
| K6 | 482-508 | 40.167 s | 5 | lost | [View](evidence/frames/frame_0482.jpg) |
| F2 | 511-555 | 42.583 s | 5 | bottom_left | [View](evidence/frames/frame_0511.jpg) |
| B7 | 558-589 | 46.500 s | 5 | lost | [View](evidence/frames/frame_0558.jpg) |
| C3 | 592-615 | 49.333 s | 6 | lost | [View](evidence/frames/frame_0592.jpg) |
| D8 | 618-656 | 51.500 s | 5 | top_left | [View](evidence/frames/frame_0618.jpg) |


The letter on F2 at printed row 4, column 4 is **D**, not O. Conversely,
Q3's top-row letter and C3's top-left letter are **O**. The supplied exact
JPEGs allow those shapes to be checked at larger magnification.

### G9

```text
Z..W.
.E...
G...C
.....
.B...
```

### M1

```text
..B..
.R...
C....
I...H
.....
```

### W2

```text
.....
....N
.....
....L
..XVK
```

### Q3

```text
...O.
...T.
.X.V.
.P...
L....
```

### H5

```text
..B..
...A.
C..G.
.T..M
...Z.
```

### K6

```text
...N.
.....
...C.
.E...
..ZF.
```

### F2

```text
.Z...
.....
...QP
...D.
...B.
```

### B7

```text
.....
M..I.
.....
S....
..B.V
```

### C3

```text
O....
.E...
Z....
...V.
...YN
```

### D8

```text
....Z
....U
.V...
S....
....F
```


### Orientations fixed by the notch

The amber notch marks where the original top-left corner has moved.

| Printed notch location | Rotation to put it back at top-left |
| --- | --- |
| Top-left | 0 degrees |
| Top-right | 270 degrees clockwise |
| Bottom-right | 180 degrees |
| Bottom-left | 90 degrees clockwise |

Therefore, G9, Q3, and F2 each require **90 degrees clockwise**.
D8 requires **0 degrees**. The remaining six exposures allow 0, 90, 180,
or 270 degrees until the other constraints determine their orientations.

Only cell coordinates are transformed. The displayed letter glyphs are
read normally; their upright typography is not an orientation clue.

## 4. Derive the eight-state row sequence

The operator's row log reads:

```text
BEGIN WITH A KEYED 5X5 ALPHABET.
FIRST ROW WALKS DOWN FOUR TIMES.
SWAP IT WITH THE ROW DIRECTLY BELOW.
THEN THE NEW TOP ROW WALKS DOWN
THREE TIMES / SAME ADJACENT SWAPS.
START + SEVEN MOVES = EIGHT STATES.
COLUMNS NEVER MOVE.
```

![Row sequence](evidence/frames/frame_0132.jpg)

Number the master's original rows 0 through 4. Move the first row down
by four adjacent swaps, then move the new top row down by three.
The zero-based swap positions are:

```python
swap_left_indices = [0, 1, 2, 3, 0, 1, 2]
```

Each value `i` means swap the current state rows `i` and `i+1`.

| State | Master-row order (0-based) | Move from prior state |
| --- | --- | --- |
| 1 | 0 1 2 3 4 | Start |
| 2 | 1 0 2 3 4 | Swap state rows 1 and 2 (1-based) |
| 3 | 1 2 0 3 4 | Swap state rows 2 and 3 (1-based) |
| 4 | 1 2 3 0 4 | Swap state rows 3 and 4 (1-based) |
| 5 | 1 2 3 4 0 | Swap state rows 4 and 5 (1-based) |
| 6 | 2 1 3 4 0 | Swap state rows 1 and 2 (1-based) |
| 7 | 2 3 1 4 0 | Swap state rows 2 and 3 (1-based) |
| 8 | 2 3 4 1 0 | Swap state rows 3 and 4 (1-based) |


A permutation `p` is defined so that `p[r]` tells us which original master
row appears at row `r` in that state. This direction matters: using the
inverse permutation when mapping observations back into the master
misplaces letters.

The serial identifiers such as M1 and F2 are not state numbers. The footer
explicitly says:

```text
ARCHIVE SERIAL / NOT A STATE NUMBER
```

Neither playback order nor alphabetical/numeric sorting of the identifiers
gives the cipher's key order.

## 5. Convert each possible exposure placement into constraints

For a 5x5 grid, a clockwise quarter-turn sends a cell to:

```python
(r, c) -> (c, 4-r)
```

Suppose a letter is at printed coordinate `(r, c)`. Rotate that coordinate
to the proposed upright position `(rr, cc)`. In candidate state `s`, its
master position is then:

```python
master_row = row_permutation[s][rr]
master_column = cc
master_position = 5 * master_row + master_column
```

That produces a constraint of the form:

```text
master[position] = visible_letter
```

Two candidates in different states are incompatible when any of the
following holds:

- They reuse the same exposure.
- They assign different letters to the same master position.
- They assign the same letter to different master positions.

There are 28 initial candidates per state: four marked exposures with one
orientation each, plus six unmarked exposures with four orientations each.
This gives **224 state/exposure/orientation candidates** before pruning.

The supplied solver builds pairwise compatibility sets, applies AC-3
constraint propagation, and performs exhaustive backtracking if necessary.
It retains every consistent cycle, rather than stopping at the first
English-looking decryption.

For this input, propagation alone reduces all eight domains to a single
candidate. The separate verifier uses direct global assignments instead
of AC-3 and also finds exactly one cycle.

## 6. Recover the genuine order and full master

The unique order is:

```text
C3 -> K6 -> F2 -> W2 -> H5 -> M1 -> D8 -> G9
```

The recovered master alphabet is:

```text
N Y C I F
K V X M W
L A G H Z
B D Q E U
S R P T O
```

Compact row-major form:

```text
NYCIFKVXMWLAGHZBDQEUSRPTO
```

All 25 master cells are determined by the selected clues. No keyword guess,
dictionary search, or arbitrary blank filling is required.

| State | Exposure | Rotate printed grid clockwise | Ciphertext | Plaintext |
| --- | --- | --- | --- | --- |
| 1 | C3 | 180 degrees | `QYUOY` | `ASHES` |
| 2 | K6 | 270 degrees | `XOFOF` | `REMEM` |
| 3 | F2 | 90 degrees | `ROXOG` | `BEREV` |
| 4 | W2 | 180 degrees | `FXPSK` | `ERYFO` |
| 5 | H5 | 270 degrees | `NFYFO` | `OTSTE` |
| 6 | M1 | 270 degrees | `IFWCN` | `PTHRO` |
| 7 | D8 | 0 degrees | `KEUFU` | `UGHTH` |
| 8 | G9 | 90 degrees | `OVAKN` | `ESNOW` |


Every rotation in this table means **rotate the printed exposure clockwise
by this amount to restore its upright cell coordinates**. A 270-degree
clockwise rotation is equivalent to 90 degrees counterclockwise.

### Why Q3 and B7 are rejected

Q3's best alignment is state 6, rotated 90 degrees clockwise. Four of its
six visible letters agree, but two do not:

| Exposure | Printed cell (1-based) | Visible letter | Required letter |
| --- | --- | --- | --- |
| Q3 | Row 3, column 4 | V | P |
| Q3 | Row 4, column 2 | P | V |

B7's best alignment is state 4, also rotated 90 degrees clockwise. Three
of its five letters agree, but:

| Exposure | Printed cell (1-based) | Visible letter | Required letter |
| --- | --- | --- | --- |
| B7 | Row 4, column 1 | S | V |
| B7 | Row 5, column 5 | V | S |

Neither exposure matches any permitted state/orientation in full.
The swapped symbols make them plausible decoys, but changing them would
violate the instruction to preserve visible letters. Reject the exposures
rather than silently correcting their letters.

The eight selected exposures contain **44 visible observations**. All 44
match the completed master and the corresponding state.

## 7. Invert the transmission cipher

The transmission log says:

```text
FIVE LETTERS PER STATE / IN ORDER.
TO ENCIPHER MOVE ONE ROW DOWN
AND ONE COLUMN RIGHT.
WRAP AROUND AT EVERY EDGE.
AFTER STATE EIGHT RETURN TO FIRST.
RECOVER THE ORIGINAL MESSAGE.
```

![Transmission rule](evidence/frames/frame_0396.jpg)

For a plaintext letter located at `(r, c)` in the active state's square,
encryption substitutes the letter at:

```python
((r + 1) % 5, (c + 1) % 5)
```

Decryption must therefore locate the ciphertext letter in that **same
state's square**, then read one row up and one column left:

```python
((r - 1) % 5, (c - 1) % 5)
```

The state changes after **five characters**, not after each character.

This is not Playfair. The shared I/J alphabet and 5x5 grid may suggest
Playfair, but the video explicitly defines a single-character diagonal
substitution, with no digraph preprocessing or filler insertion.

The final ciphertext is:

```text
QYUOY XOFOF ROXOG FXPSK
NFYFO IFWCN KEUFU OVAKN
```

![Final ciphertext](evidence/frames/frame_0660.jpg)

For example, in the master state, Q is at zero-based `(3,2)`. Moving up-left
reaches `(2,1)`, which contains A. The complete first block decodes:

```text
Q -> A
Y -> S
U -> H
O -> E
Y -> S
```

Hence `QYUOY -> ASHES`.

The eight block results are:

```text
ASHES REMEM BEREV ERYFO OTSTE PTHRO UGHTH ESNOW
```

Concatenate them **before** restoring word boundaries:

```text
ASHESREMEMBEREVERYFOOTSTEPTHROUGHTHESNOW
```

## 8. Restore the message and format the flag

The final card supplies:

```text
WORD LENGTHS: 5-8-5-8-7-3-4
LOWERCASE / JOIN WORDS WITH _
SUBMIT BYPASS_CTF{...}
```

Apply those lengths to the concatenated 40-character plaintext:

| Length | Word |
| --- | --- |
| 5 | ASHES |
| 8 | REMEMBER |
| 5 | EVERY |
| 8 | FOOTSTEP |
| 7 | THROUGH |
| 3 | THE |
| 4 | SNOW |

The resulting flag is:

```text
BYPASS_CTF{ashes_remember_every_footstep_through_the_snow}
```

The word is **FOOTSTEP**, singular: the printed length is 8.
The prefix stays uppercase exactly as specified; only the joined message
inside the braces is lowercased.

## 9. Reproduce the recovery

From the extracted solution directory:

```bash
# Extract exact source images to inspect the visual clues.
python3 extract_shifting_frames.py The_Shifting_Transmission.avi --out frames

# Compute the solution from the transcript, while verifying the AVI hash.
python3 solve_shifting_transmission.py The_Shifting_Transmission.avi --out recovered --details

# Alternatively, explicitly use the readable JSON transcript.
python3 solve_shifting_transmission.py The_Shifting_Transmission.avi --observations observations.json --out recovered --details

# Verify the result with a separate direct-search implementation.
python3 verify_shifting_solution.py observations.json recovered/solution.json
```

To run only the mathematical solver without the original AVI hash check:

```bash
python3 solve_shifting_transmission.py --out recovered --details
```

That command uses the same embedded visual transcript. It does not claim
to read a video when no video is supplied.

Expected output:

```text
Consistent cycles: 1
Rejected exposures: Q3, B7
Master:
NYCIF
KVXMW
LAGHZ
BDQEU
SRPTO
1: C3 180 deg CW; QYUOY -> ASHES
2: K6 270 deg CW; XOFOF -> REMEM
3: F2 90 deg CW; ROXOG -> BEREV
4: W2 180 deg CW; FXPSK -> ERYFO
5: H5 270 deg CW; NFYFO -> OTSTE
6: M1 270 deg CW; IFWCN -> PTHRO
7: D8 0 deg CW; KEUFU -> UGHTH
8: G9 90 deg CW; OVAKN -> ESNOW
Visible letters verified: 44
Re-encryption matches: True
Message: ASHES REMEMBER EVERY FOOTSTEP THROUGH THE SNOW
BYPASS_CTF{ashes_remember_every_footstep_through_the_snow}
```

## 10. Validation and solvability

| Check | Result |
| --- | --- |
| Original AVI identity | SHA-256 matched |
| Video coverage | All 780 frames indexed; all 16 distinct images inspected |
| Consistent quarter-turn reconstruction cycles | Exactly 1 |
| Independent direct-search cycles | Exactly 1 |
| Master alphabet | All 25 symbols, each exactly once |
| Selected exposure letters | 44/44 agree without alteration |
| Discarded exposures | Exactly Q3 and B7 |
| Word lengths | Total 40, exactly matching the plaintext |
| Re-encryption | All 40 original ciphertext letters reproduced |
| Built-in and external-JSON transcript runs | Identical solution objects |
| CTF server submission | Not performed |

**Conclusion:** the supplied artifact is sufficient. It is solvable without
outside information, brute-forcing a passphrase, guessing a master keyword,
or inventing the missing letters.

Re-encryption alone would only check the cipher arithmetic. The stronger
evidence here is the independently reproduced unique reconstruction,
preservation of all selected visible observations, complete master alphabet,
and agreement with the video's word-length and formatting instructions.

## 11. Common mistakes

- Assuming the ten exposure IDs or their playback order are chronological.
- Using all ten exposures, or editing the corrupted exposures to force a fit.
- Ignoring a notch because its exposure is mostly blank.
- Treating a surviving notch as proof that its exposure is authentic.
- Rotating only the reading order instead of the grid coordinates.
- Continuing to swap row 0 for all seven moves; the walking row moves one
  position down after each adjacent swap.
- Using the initial master square for every ciphertext block.
- Shifting down-right to decrypt; that is the encryption direction.
- Advancing the state after every letter rather than every five letters.
- Treating five-character ciphertext groups as word boundaries.
- Confusing D with O, changing I into J, or making FOOTSTEP plural.

## Appendix A - All eight completed key squares

These are derived outputs, not additional assumptions.

### State 1 - C3

```text
NYCIF
KVXMW
LAGHZ
BDQEU
SRPTO
```

### State 2 - K6

```text
KVXMW
NYCIF
LAGHZ
BDQEU
SRPTO
```

### State 3 - F2

```text
KVXMW
LAGHZ
NYCIF
BDQEU
SRPTO
```

### State 4 - W2

```text
KVXMW
LAGHZ
BDQEU
NYCIF
SRPTO
```

### State 5 - H5

```text
KVXMW
LAGHZ
BDQEU
SRPTO
NYCIF
```

### State 6 - M1

```text
LAGHZ
KVXMW
BDQEU
SRPTO
NYCIF
```

### State 7 - D8

```text
LAGHZ
BDQEU
KVXMW
SRPTO
NYCIF
```

### State 8 - G9

```text
LAGHZ
BDQEU
SRPTO
KVXMW
NYCIF
```


## Appendix B - Complete standalone solver

Save this block as `solve_shifting_transmission.py`.

```python
#!/usr/bin/env python3
"""Solve The Shifting Transmission from an audited visual transcription.

No master key, plaintext, exposure ordering, rejected labels, or flag is
hardcoded. The visible grids and operator instructions are the inputs.

This is a constraint solver, NOT OCR. Use extract_shifting_frames.py to
inspect the original video and independently verify observations.json.
An optional video argument checks the exact source SHA-256 before solving.

Python 3.10+. Standard library only.
"""
from __future__ import annotations

import argparse
from collections import deque
from dataclasses import dataclass
import hashlib
import json
from pathlib import Path
from typing import Any

SOURCE_SHA256 = "b1279aa80cfa5fa84c5fad9c43d9c867434d29825e8190733337f7d43d11f1a9"
ALPHABET = "ABCDEFGHIKLMNOPQRSTUVWXYZ"

# Rows are as displayed, before correcting orientation. '.' is an erasure.
# The notch is the location of the original top-left corner in the image.
EXPOSURES = [
    ("G9", ("Z..W.", ".E...", "G...C", ".....", ".B..."), "bottom_left"),
    ("M1", ("..B..", ".R...", "C....", "I...H", "....."), None),
    ("W2", (".....", "....N", ".....", "....L", "..XVK"), None),
    ("Q3", ("...O.", "...T.", ".X.V.", ".P...", "L...."), "bottom_left"),
    ("H5", ("..B..", "...A.", "C..G.", ".T..M", "...Z."), None),
    ("K6", ("...N.", ".....", "...C.", ".E...", "..ZF."), None),
    ("F2", (".Z...", ".....", "...QP", "...D.", "...B."), "bottom_left"),
    ("B7", (".....", "M..I.", ".....", "S....", "..B.V"), None),
    ("C3", ("O....", ".E...", "Z....", "...V.", "...YN"), None),
    ("D8", ("....Z", "....U", ".V...", "S....", "....F"), "top_left"),
]
SWAPS = (0, 1, 2, 3, 0, 1, 2)
CIPHERTEXT = "QYUOY XOFOF ROXOG FXPSK NFYFO IFWCN KEUFU OVAKN"
WORD_LENGTHS = (5, 8, 5, 8, 7, 3, 4)


def require(condition: bool, message: str) -> None:
    if not condition:
        raise ValueError(message)


def rotate(row: int, col: int, turns: int) -> tuple[int, int]:
    """Move a printed cell through turns clockwise quarter-turns."""
    for _ in range(turns % 4):
        row, col = col, 4 - row
    return row, col


def allowed_turns(notch: str | None) -> tuple[int, ...]:
    if notch is None:
        return (0, 1, 2, 3)
    corners = {
        "top_left": (0, 0), "top_right": (0, 4),
        "bottom_right": (4, 4), "bottom_left": (4, 0),
    }
    require(notch in corners, f"Invalid notch: {notch}")
    return tuple(k for k in range(4) if rotate(*corners[notch], k) == (0, 0))


def row_permutations(swaps: tuple[int, ...]) -> list[tuple[int, ...]]:
    """p[r] is the master-row number occupying state row r."""
    states = [tuple(range(5))]
    for row in swaps:
        require(0 <= row < 4, "Invalid adjacent row swap")
        p = list(states[-1])
        p[row], p[row + 1] = p[row + 1], p[row]
        states.append(tuple(p))
    return states


@dataclass(frozen=True)
class Candidate:
    exposure: str
    state: int
    turns: int
    constraints: tuple[tuple[int, str], ...]  # (master position, letter)


def candidates_for(
    exposures: list[tuple[str, tuple[str, ...], str | None]],
    permutations: list[tuple[int, ...]],
    alphabet: str,
) -> list[list[Candidate]]:
    require(len(set(name for name, _, _ in exposures)) == len(exposures),
            "Duplicate exposure identifier")
    for name, grid, notch in exposures:
        require(len(grid) == 5 and all(len(row) == 5 for row in grid),
                f"{name}: expected a 5x5 grid")
        letters = "".join(grid).replace(".", "")
        require(all(c in alphabet for c in letters), f"{name}: invalid symbol")
        require(len(set(letters)) == len(letters), f"{name}: duplicate symbol")
        allowed_turns(notch)

    result = []
    for state, permutation in enumerate(permutations):
        options = []
        for name, grid, notch in exposures:
            for turns in allowed_turns(notch):
                constraints = []
                for row in range(5):
                    for col in range(5):
                        letter = grid[row][col]
                        if letter == ".":
                            continue
                        r, c = rotate(row, col, turns)
                        constraints.append((5 * permutation[r] + c, letter))
                options.append(Candidate(name, state, turns,
                                         tuple(sorted(constraints))))
        result.append(options)
    return result


def compatible(a: Candidate, b: Candidate) -> bool:
    if a.exposure == b.exposure:
        return False
    positions = dict(a.constraints)
    letters = {letter: pos for pos, letter in a.constraints}
    for pos, letter in b.constraints:
        if pos in positions and positions[pos] != letter:
            return False
        if letter in letters and letters[letter] != pos:
            return False
    return True


def set_bits(mask: int):
    while mask:
        low = mask & -mask
        mask -= low
        yield low.bit_length() - 1


def enumerate_cycles(
    candidates: list[list[Candidate]],
) -> tuple[list[list[Candidate]], int]:
    """AC-3 pruning plus exhaustive backtracking; retain every solution."""
    count = len(candidates)
    supports: dict[tuple[int, int], list[int]] = {}
    for a in range(count):
        for b in range(a + 1, count):
            ab = [0] * len(candidates[a])
            ba = [0] * len(candidates[b])
            for i, ca in enumerate(candidates[a]):
                for j, cb in enumerate(candidates[b]):
                    if compatible(ca, cb):
                        ab[i] |= 1 << j
                        ba[j] |= 1 << i
            supports[a, b] = ab
            supports[b, a] = ba

    def prune(domains: list[int]) -> list[int] | None:
        queue = deque((a, b) for a in range(count)
                      for b in range(count) if a != b)
        while queue:
            a, b = queue.popleft()
            remaining = 0
            for i in set_bits(domains[a]):
                if supports[a, b][i] & domains[b]:
                    remaining |= 1 << i
            if remaining == domains[a]:
                continue
            if remaining == 0:
                return None
            domains[a] = remaining
            queue.extend((c, a) for c in range(count) if c != a and c != b)
        return domains

    solutions: list[list[Candidate]] = []
    nodes = 0

    def search(domains: list[int]) -> None:
        nonlocal nodes
        nodes += 1
        domains = prune(domains)
        if domains is None:
            return
        choices = [s for s in range(count) if domains[s].bit_count() > 1]
        if not choices:
            solutions.append([
                candidates[s][domains[s].bit_length() - 1]
                for s in range(count)
            ])
            return
        state = min(choices, key=lambda s: domains[s].bit_count())
        for option in set_bits(domains[state]):
            following = domains.copy()
            following[state] = 1 << option
            search(following)

    search([(1 << len(options)) - 1 for options in candidates])
    return solutions, nodes


def translate(text: str, square: str, delta: int) -> str:
    positions = {ch: divmod(i, 5) for i, ch in enumerate(square)}
    require(all(ch in positions for ch in text), "Unknown cipher symbol")
    return "".join(square[((positions[ch][0] + delta) % 5) * 5
                          + (positions[ch][1] + delta) % 5]
                   for ch in text)


def solve(
    exposures=EXPOSURES,
    swaps=SWAPS,
    ciphertext=CIPHERTEXT,
    word_lengths=WORD_LENGTHS,
    alphabet=ALPHABET,
) -> dict[str, Any]:
    require(len(alphabet) == 25 and len(set(alphabet)) == 25,
            "Master alphabet must contain 25 different symbols")
    permutations = row_permutations(tuple(swaps))
    require(len(permutations) == 8 and len(exposures) == 10,
            "This challenge requires eight states and ten exposures")
    choices = candidates_for(list(exposures), permutations, alphabet)
    cycles, nodes = enumerate_cycles(choices)
    require(len(cycles) == 1,
            f"Expected one consistent cycle; found {len(cycles)}")
    cycle = cycles[0]

    master = ["?"] * 25
    for candidate in cycle:
        for pos, letter in candidate.constraints:
            require(master[pos] in ("?", letter), "Conflicting master cell")
            master[pos] = letter
    require("?" not in master, "Evidence does not fill all master cells")
    require(set(master) == set(alphabet), "Invalid reconstructed alphabet")
    master_text = "".join(master)
    squares = ["".join(master_text[5*r:5*r+5] for r in perm)
               for perm in permutations]

    # Verify every original visible letter against the recovered state,
    # independently of the pairwise support table used by the search.
    checked = 0
    by_name = {name: (grid, notch) for name, grid, notch in exposures}
    for state, candidate in enumerate(cycle):
        grid, notch = by_name[candidate.exposure]
        require(candidate.turns in allowed_turns(notch), "Notch mismatch")
        for row in range(5):
            for col in range(5):
                if grid[row][col] != ".":
                    r, c = rotate(row, col, candidate.turns)
                    require(squares[state][5*r+c] == grid[row][col],
                            "A selected visible letter was changed")
                    checked += 1

    cipher = "".join(ciphertext.split())
    require(len(cipher) == 40 and all(c in alphabet for c in cipher),
            "Expected 40 ciphertext letters")
    blocks = [cipher[i:i+5] for i in range(0, len(cipher), 5)]
    plain_blocks = [translate(block, squares[i % 8], -1)
                    for i, block in enumerate(blocks)]
    plaintext = "".join(plain_blocks)
    reencrypted = "".join(translate(block, squares[i % 8], 1)
                          for i, block in enumerate(plain_blocks))
    require(reencrypted == cipher, "Re-encryption mismatch")
    require(sum(word_lengths) == len(plaintext), "Word lengths do not fit")
    words = []
    offset = 0
    for length in word_lengths:
        require(length > 0, "Word length must be positive")
        words.append(plaintext[offset:offset+length])
        offset += length
    flag = "BYPASS_CTF{" + "_".join(words).lower() + "}"

    rejected = [name for name, _, _ in exposures
                if name not in {c.exposure for c in cycle}]
    rejection_checks = {}
    for name in rejected:
        grid, notch = by_name[name]
        fits = []
        for state, square in enumerate(squares):
            for turns in allowed_turns(notch):
                matched = 0
                errors = []
                for row in range(5):
                    for col in range(5):
                        observed = grid[row][col]
                        if observed == ".":
                            continue
                        r, c = rotate(row, col, turns)
                        expected = square[5*r+c]
                        if observed == expected:
                            matched += 1
                        else:
                            errors.append({
                                "printed_cell_1based": [row+1, col+1],
                                "upright_cell_1based": [r+1, c+1],
                                "observed": observed, "expected": expected,
                            })
                fits.append({"state": state+1, "clockwise_degrees": 90*turns,
                             "matched_letters": matched, "errors": errors})
        require(all(item["errors"] for item in fits),
                f"Rejected exposure {name} actually fits a state")
        best = max(item["matched_letters"] for item in fits)
        rejection_checks[name] = [
            item for item in fits if item["matched_letters"] == best
        ]

    return {
        "consistent_cycles": len(cycles),
        "search_nodes": nodes,
        "candidate_counts": [len(options) for options in choices],
        "selected_visible_letters_checked": checked,
        "master_rows": [master_text[i:i+5] for i in range(0, 25, 5)],
        "states": [{
            "state": i+1, "exposure": c.exposure,
            "clockwise_degrees_to_upright": 90*c.turns,
            "master_row_order_0based": list(permutations[i]),
            "rows": [squares[i][j:j+5] for j in range(0, 25, 5)],
            "ciphertext": blocks[i], "plaintext": plain_blocks[i],
        } for i, c in enumerate(cycle)],
        "rejected_exposures": rejected,
        "rejection_checks": rejection_checks,
        "ciphertext": cipher,
        "plaintext": plaintext,
        "word_lengths": list(word_lengths),
        "words": words,
        "flag": flag,
        "reencryption_matches": reencrypted == cipher,
    }


def sha256_file(path: Path) -> str:
    digest = hashlib.sha256()
    with path.open("rb") as stream:
        for block in iter(lambda: stream.read(1024*1024), b""):
            digest.update(block)
    return digest.hexdigest()


def main() -> None:
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("video", nargs="?", type=Path,
                        help="optional original AVI, checked against source SHA-256")
    parser.add_argument("--observations", type=Path,
                        help="optional audited JSON transcript instead of built-in data")
    parser.add_argument("--out", type=Path, default=Path("recovered"),
                        help="output directory (default: recovered)")
    parser.add_argument("--details", action="store_true")
    args = parser.parse_args()

    try:
        source_hash = None
        if args.video:
            source_hash = sha256_file(args.video)
            require(source_hash == SOURCE_SHA256,
                    "Video SHA-256 differs from the transcribed source. "
                    "Verify the grids before using this transcript.")
        if args.observations:
            obj = json.loads(args.observations.read_text(encoding="utf-8"))
            exposures = [(e["id"], tuple(e["grid"]), e.get("notch"))
                         for e in obj["exposures"]]
            require(obj["encryption_delta"] == [1, 1],
                    "This solver implements the video's (+1,+1) cipher")
            result = solve(
                exposures=exposures,
                swaps=tuple(obj["adjacent_swap_left_indices"]),
                ciphertext="".join(obj["ciphertext_blocks"]),
                word_lengths=tuple(obj["word_lengths"]),
                alphabet=obj["alphabet"],
            )
        else:
            result = solve()
        result["input_method"] = "audited visual transcription, not OCR"
        result["video_sha256_checked"] = source_hash
        args.out.mkdir(parents=True, exist_ok=True)
        (args.out / "solution.json").write_text(
            json.dumps(result, indent=2) + "\n", encoding="utf-8")
        (args.out / "flag.txt").write_text(result["flag"] + "\n", encoding="utf-8")
        if args.details:
            print("Consistent cycles:", result["consistent_cycles"])
            print("Rejected exposures:", ", ".join(result["rejected_exposures"]))
            print("Master:\n" + "\n".join(result["master_rows"]))
            for row in result["states"]:
                print(f'{row["state"]}: {row["exposure"]} '
                      f'{row["clockwise_degrees_to_upright"]} deg CW; '
                      f'{row["ciphertext"]} -> {row["plaintext"]}')
            print("Visible letters verified:",
                  result["selected_visible_letters_checked"])
            print("Re-encryption matches:", result["reencryption_matches"])
            print("Message:", " ".join(result["words"]))
        print(result["flag"])
    except (OSError, ValueError, KeyError, TypeError) as exc:
        parser.exit(1, f"error: {exc}\n")


if __name__ == "__main__":
    main()
```

## Appendix C - Complete exact-frame extractor

Save this block as `extract_shifting_frames.py`.

```python
#!/usr/bin/env python3
"""Extract exact JPEG frames from this MJPEG AVI, without OCR or FFmpeg.

By default, write each distinct JPEG once, plus a complete segment index.
Use --all to save every frame. Python 3.10+, standard library only.
"""
from __future__ import annotations

import argparse
import hashlib
import json
from pathlib import Path
import struct


def walk(data: bytes, start: int, end: int, path: tuple[bytes, ...] = ()):
    """Yield validated RIFF chunks, recursively entering LIST containers."""
    offset = start
    while offset + 8 <= end:
        tag = data[offset:offset+4]
        size = struct.unpack_from("<I", data, offset+4)[0]
        first, last = offset+8, offset+8+size
        if last > end:
            raise ValueError(f"Chunk at offset {offset} exceeds its container")
        yield path, tag, first, last
        if tag == b"LIST":
            if size < 4:
                raise ValueError("Invalid LIST chunk")
            yield from walk(data, first+4, last, path+(data[first:first+4],))
        offset = last + (size & 1)


def extract(video: Path, directory: Path, save_all: bool = False) -> dict:
    data = video.read_bytes()
    if data[:4] != b"RIFF" or data[8:12] != b"AVI ":
        raise ValueError("Not a RIFF AVI file")
    end = 8 + struct.unpack_from("<I", data, 4)[0]
    if end != len(data):
        raise ValueError("Expected one complete RIFF AVI, without trailing data")
    chunks = list(walk(data, 12, end))
    headers = [(a,b) for _,tag,a,b in chunks if tag == b"avih"]
    if len(headers) != 1:
        raise ValueError("Expected exactly one main AVI header")
    a,b = headers[0]
    if b-a < 40:
        raise ValueError("Truncated AVI header")
    total_frames = struct.unpack_from("<I", data, a+16)[0]
    stream_count = struct.unpack_from("<I", data, a+24)[0]
    width,height = struct.unpack_from("<II", data, a+32)
    streams = [(a,b) for _,tag,a,b in chunks
               if tag == b"strh" and data[a:a+4] == b"vids"]
    if stream_count != 1 or len(streams) != 1:
        raise ValueError("This extractor expects a single video stream")
    a,b = streams[0]
    if b-a < 36 or data[a+4:a+8] not in (b"MJPG", b"mjpg"):
        raise ValueError("Expected MJPEG video")
    scale,rate = struct.unpack_from("<II", data, a+20)
    if scale == 0 or rate == 0:
        raise ValueError("Invalid video timing")
    fps = rate / scale
    pictures = [(a,b) for path,tag,a,b in chunks
                if b"movi" in path and tag in (b"00dc", b"00db")]
    if len(pictures) != total_frames:
        raise ValueError("Video chunk count does not match AVI header")

    directory.mkdir(parents=True, exist_ok=True)
    seen = {}
    unique = []
    segments = []
    hashes = []
    for number,(a,b) in enumerate(pictures):
        jpeg = data[a:b]
        if not jpeg.startswith(b"\xff\xd8"):
            raise ValueError(f"Frame {number} is not a JPEG")
        digest = hashlib.sha256(jpeg).hexdigest()
        hashes.append(digest)
        if digest not in seen:
            name = f"frame_{number:04d}.jpg"
            seen[digest] = name
            unique.append({"first_frame": number,
                           "seconds": number/fps,
                           "file": name, "sha256": digest})
            (directory/name).write_bytes(jpeg)
        elif save_all:
            (directory/f"frame_{number:04d}.jpg").write_bytes(jpeg)

    begin = 0
    for number in range(1, len(hashes)+1):
        if number == len(hashes) or hashes[number] != hashes[begin]:
            digest = hashes[begin]
            segments.append({
                "start_frame": begin,
                "end_frame_inclusive": number-1,
                "start_seconds": begin/fps,
                "end_seconds_exclusive": number/fps,
                "representative_file": seen[digest],
                "sha256": digest,
            })
            begin = number
    report = {
        "input_file": video.name,
        "input_sha256": hashlib.sha256(data).hexdigest(),
        "input_bytes": len(data), "codec": "MJPEG",
        "width": width, "height": height,
        "frame_rate_numerator": rate, "frame_rate_denominator": scale,
        "frames": len(pictures), "duration_seconds": len(pictures)/fps,
        "distinct_frames": len(unique),
        "unique_frames": unique, "segments": segments,
    }
    (directory/"index.json").write_text(json.dumps(report, indent=2)+"\n",
                                       encoding="utf-8")
    return report


def main() -> None:
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("video", type=Path)
    parser.add_argument("--out", type=Path, default=Path("frames"))
    parser.add_argument("--all", action="store_true", help="save all frames")
    args = parser.parse_args()
    try:
        info = extract(args.video, args.out, args.all)
    except (OSError, ValueError, struct.error) as exc:
        parser.exit(1, f"error: {exc}\n")
    print(f'{info["frames"]} frames; {info["distinct_frames"]} distinct JPEGs; '
          f'{info["duration_seconds"]:g} seconds')
    print("SHA-256:", info["input_sha256"])
    print("Evidence:", args.out)


if __name__ == "__main__":
    main()
```

## Appendix D - Complete independent verifier

Save this block as `verify_shifting_solution.py`.

```python
#!/usr/bin/env python3
"""Independent direct search and re-encryption check, standard library only.

Usage:
    python3 verify_shifting_solution.py observations.json recovered/solution.json

This verifier does not import the primary solver and uses direct global
assignments rather than its pairwise compatibility / AC-3 implementation.
"""
import argparse
import json
from pathlib import Path


def main():
    ap = argparse.ArgumentParser(description=__doc__)
    ap.add_argument("observations", type=Path)
    ap.add_argument("solution", type=Path)
    args = ap.parse_args()
    obj = json.loads(args.observations.read_text(encoding="utf-8"))
    reported = json.loads(args.solution.read_text(encoding="utf-8"))
    permutations = [list(range(5))]
    for row in obj["adjacent_swap_left_indices"]:
        nxt = permutations[-1][:]
        nxt[row:row+2] = reversed(nxt[row:row+2])
        permutations.append(nxt)

    corner = {"top_left": (0,0), "top_right": (0,4),
              "bottom_right": (4,4), "bottom_left": (4,0)}
    def turned(row,col,k):
        return ((row,col), (col,4-row), (4-row,4-col), (4-col,row))[k]

    domains = []
    for state, perm in enumerate(permutations):
        options = []
        for exposure in obj["exposures"]:
            notch = exposure["notch"]
            for k in range(4):
                if notch is not None and turned(*corner[notch],k) != (0,0):
                    continue
                assignments = []
                for r,row in enumerate(exposure["grid"]):
                    for c,ch in enumerate(row):
                        if ch != ".":
                            rr,cc = turned(r,c,k)
                            assignments.append((5*perm[rr]+cc,ch))
                options.append((exposure["id"], k, assignments))
        domains.append(options)

    solutions = []
    nodes = 0
    def search(todo, selected, used, cells, letters):
        nonlocal nodes
        nodes += 1
        if not todo:
            solutions.append((selected.copy(),cells.copy()))
            return
        chosen = None
        viable = None
        for state in todo:
            options = []
            for candidate in domains[state]:
                name,k,assignments = candidate
                if name in used:
                    continue
                if any((pos in cells and cells[pos] != ch) or
                       (ch in letters and letters[ch] != pos)
                       for pos,ch in assignments):
                    continue
                options.append(candidate)
            if not options:
                return
            if viable is None or len(options) < len(viable):
                chosen,viable = state,options
        for name,k,assignments in viable:
            nc,nl = cells.copy(),letters.copy()
            for pos,ch in assignments:
                nc[pos] = ch
                nl[ch] = pos
            selected[chosen] = (name,k)
            search(todo-{chosen},selected,used|{name},nc,nl)
            del selected[chosen]
    search(set(range(8)),{},set(),{},{})

    if len(solutions) != 1:
        raise SystemExit(f"FAIL: found {len(solutions)} cycles")
    selected,cells = solutions[0]
    if len(cells) != 25 or set(cells.values()) != set(obj["alphabet"]):
        raise SystemExit("FAIL: incomplete master")
    master = "".join(cells[i] for i in range(25))
    if master != "".join(reported["master_rows"]):
        raise SystemExit("FAIL: master disagreement")

    plaintext = ""
    reencrypted = ""
    for state,perm in enumerate(permutations):
        square = "".join(master[5*r:5*r+5] for r in perm)
        forward = {
            square[5*r+c]: square[5*((r+1)%5)+(c+1)%5]
            for r in range(5) for c in range(5)
        }
        reverse = {encoded:decoded for decoded,encoded in forward.items()}
        block = obj["ciphertext_blocks"][state]
        plain = "".join(reverse[ch] for ch in block)
        plaintext += plain
        reencrypted += "".join(forward[ch] for ch in plain)
        expected = reported["states"][state]
        if selected[state] != (expected["exposure"],
                               expected["clockwise_degrees_to_upright"]//90):
            raise SystemExit("FAIL: exposure/orientation disagreement")
    if reencrypted != "".join(obj["ciphertext_blocks"]):
        raise SystemExit("FAIL: re-encryption disagreement")
    words = []
    pos = 0
    for length in obj["word_lengths"]:
        words.append(plaintext[pos:pos+length])
        pos += length
    flag = "BYPASS_CTF{" + "_".join(words).lower() + "}"
    if pos != len(plaintext) or flag != reported["flag"]:
        raise SystemExit("FAIL: final message disagreement")
    print(f"Independent direct search: 1 cycle, {nodes} search nodes")
    print("Master, eight exposure orientations, and all ciphertext verified")
    print(flag)


if __name__ == "__main__":
    main()
```

## Evidence index

All challenge-specific facts above come from the supplied AVI or computations
over its visually transcribed clues. No web source was needed.

- [Original video](The_Shifting_Transmission.avi)
- [Exact source-frame index](evidence/frames/index.json)
- [Labelled segment index](evidence/video_segments.json)
- [Audited observations](observations.json)
- [Full solved data, rotations, and rejected-letter checks](recovered/solution.json)
- [Recovered flag](recovered/flag.txt)
- [Main solver execution log](evidence/solver_run.txt)
- [Independent verifier execution log](evidence/independent_verifier_run.txt)
- [Verification summary](evidence/verification.json)
- [Source-video technical metadata](evidence/ffprobe.json)
