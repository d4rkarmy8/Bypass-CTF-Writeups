# Residual Signal

**Event:** BYPASS CTF
**Category:** Miscellaneous
**Points:** 250
**Author:** devjr
**Flag:** `BYPASS_CTF{DUSK_F4LLS_TW1CE}`

---

## Finding the challenge

The challenge is hidden in the scrollbar of the CTF home page. The challenge popup has no file and no link — only the words:

> Scroll UP/DOWN

The home page uses a custom scrollbar with its own files:

```
/event-2612/rail.js
/art/rail.css
/art/streak.png
```

The CSS reveals more of the image as you scroll. `streak.png` stands out: it is **32 × 8192 pixels** and **735,859 bytes** — far too big for a thin decorative line. Its pixels have to be read straight from the PNG data. Drawing it to a browser canvas would corrupt the colour of transparent pixels, and the puzzle uses those too (the alpha channel is part of the encoding).

---

## Stage 1 — The ledger

The PNG has a `Description` text field: a riddle titled **"mortuary ledger"** that explains how to read the first 128 rows.

| Riddle clue | Meaning |
| --- | --- |
| Only the first 128 floors | Rows 0 to 127 |
| Start northwest, west to east, descend | Normal reading order from the top left |
| Even the invisible stand roll call | Include fully transparent pixels |
| The shortest wavelength speaks | Blue channel |
| The two lightest weights survive | Lowest two bits |
| Four in a file, first to last, 64 to 1 | Four pixels per byte, weights 64, 16, 4, 1 |
| The gate reads FEDRA | The output starts with `FEDRA` |

That gives **1,024 bytes** of text (128 rows × 32 px × 2 bits = 8,192 bits) starting:

```
FEDRA
QZ 26
03:17
```

Those bytes are the instructions for the rest of the image.

---

## Stage 2 — The lower floors

Rows **128 to 8191** still hide two bits per pixel and four pixels per byte, but the path changes on every row.

1. **Start:** add up the alpha values of the row. The sum mod 32 is the first column.
2. **Direction:** go right on even rows and left on odd rows, wrapping at the edges.
3. **Channel:** cycle red, green, blue, one step per pixel. The cycle never resets between rows.
4. **Delta coding:** each clear byte is the current raw byte minus the previous one, mod 256. The value before the first byte is **73**.

The text supplies two checks, and both match:

- The first raw bytes are `9b e0 2c 6d c6 e6 1f 3f`.
- The clear text begins with `RELAY`.

The delta decoding confirms it immediately — subtract the previous byte mod 256, seeded with 73 (`0x49`):

| Raw | Prev | `(raw − prev) mod 256` | Char |
| --- | --- | --- | --- |
| `9b` | `49` | `52` | `R` |
| `e0` | `9b` | `45` | `E` |
| `2c` | `e0` | `4c` | `L` |
| `6d` | `2c` | `41` | `A` |
| `c6` | `6d` | `59` | `Y` |

The result is **64,512 bytes** of clear text (8,064 rows × 32 px × 2 bits = 516,096 bits).

---

## Stage 3 — The shuffled audio

The `RELAY 9` message fills the first **340 bytes** and describes a scrambled WAV file that follows it.

1. The next **44 bytes** are an intact WAV header: **8-bit mono at 8 kHz**, with **64,128 bytes** of audio.
2. The audio is stored as **16 equal takes of 4,008 bytes** each. Their seat numbers, in stored order, are:

   ```
   7, 2, 13, 5, 0, 11, 4, 15, 8, 1, 12, 3, 14, 6, 9, 10
   ```

3. Takes with an **odd** seat number are **reversed**.
4. The original audio takes **one sample from each seat, 0 to 15**, and repeats.

Reassembling the interleaved takes and prepending the header gives a rebuilt file with **CRC32 `CCE47224`** — the value given in the message, so the reconstruction is verified.

The last line of the message is a set of spectrogram settings:

- **Hann window 256**
- **Stride 128**
- **Low notes at the bottom**
- **Time running left to right**

Drawn that way, the flag appears between two lines, next to a firefly emblem.

```
BYPASS_CTF{DUSK_F4LLS_TW1CE}
```

---

## Solver

`solve_residual.py` runs all three stages on `streak.png`. It prints the hidden messages, checks the CRC32, and writes the audio to `signal.wav` and the spectrogram to `flag.png`.

```bash
pip install numpy pillow scipy matplotlib
python3 solve_residual.py streak.png
```

### Core of stage 2

```python
for y in range(128, 8192):
    start = int(px[y, :, 3].astype(int).sum()) % 32
    step = -1 if y % 2 else 1
    for i in range(32):
        values.append(px[y, (start + step * i) % 32, lamp % 3])
        lamp += 1
```

---

## Flag

```
BYPASS_CTF{DUSK_F4LLS_TW1CE}
```
