# The Silence of Fireflies

**Category:** Forensics / Audio Steganography
**Flag:** `BYPASS_CTF{YOU_CAN_TRUST_SPECTRO}`
**Artifacts:** `Transmission_01.wav`, `Transmission_02.wav`, `Transmission_03.wav`

---

## Overview

Three WAV fragments of a single intercepted Firefly radio transmission. The story drops the hint up front — *"They knew we were listening"* — and it is literal: the layer you can hear is bait, and the real flag is drawn in the spectrogram above it.

The recording holds two layers:

1. **Audible layer (~700 Hz):** Morse code that decodes to a complete, flag-shaped string which explicitly tells you not to trust your ears.
2. **Visual layer (~2–8 kHz):** two lines of decorative glyphs painted into the spectrogram. Read them and the message answers the Morse: *you can trust spectro*.

```text
Morse decoy  :  BYPASS_CTF(D0NT_TRUST_Y0UR_34RS)
Spectrogram  :  BYPASSCTFYOUCANT / FUSTSPECTRO   (F glyph ≡ R)
Real flag    :  BYPASS_CTF{YOU_CAN_TRUST_SPECTRO}
```

---

## Handout at a glance

All three files are identical in format and length — 16-bit mono PCM at 24 kHz, exactly 233,520 samples (9.73 s) each, 467,084 bytes on disk:

| File | Channels | Rate | Depth | Frames | Duration | Bytes |
|---|---|---|---|---|---|---|
| `Transmission_01.wav` | 1 (mono) | 24,000 Hz | 16-bit | 233,520 | 9.730 s | 467,084 |
| `Transmission_02.wav` | 1 (mono) | 24,000 Hz | 16-bit | 233,520 | 9.730 s | 467,084 |
| `Transmission_03.wav` | 1 (mono) | 24,000 Hz | 16-bit | 233,520 | 9.730 s | 467,084 |

Concatenated in order `01 → 02 → 03`: **700,560 samples = 29.190 s**.

---

## Step 1 — Join the fragments before decoding anything

The three files are one 29-second recording cut into equal thirds. Symbols straddle the cuts — at the `02 → 03` boundary (19.46 s) the 700 Hz tone is still mid-mark, and the drawn glyphs flow straight across both boundaries at 9.73 s and 19.46 s. Decoding any single file in isolation therefore chops letters and Morse marks in half.

```python
import wave
import numpy as np

FS = 24000

def read_wav(path):
    with wave.open(path, "rb") as w:
        return np.frombuffer(w.readframes(w.getnframes()), dtype="<i2").astype(np.float64)

audio = np.concatenate([read_wav(f"Transmission_{n:02d}.wav") for n in (1, 2, 3)])
print(len(audio), len(audio) / FS)       # 700560 29.19
```

---

## Step 2 — The Morse decoy

The loud, cleanly keyed tone sits at **700 Hz**. Its on/off durations all quantise to multiples of **70 ms**:

- **1-unit mark** → dot
- **3-unit mark** → dash
- **3-unit gap** → letter boundary

A quick decoder: complex-demodulate at 700 Hz in 5 ms blocks, threshold the envelope, run-length encode the keying, then map the dit/dah runs through a Morse table.

```python
def decode_morse(audio, tone_hz=700.0):
    block = int(0.005 * FS)                       # 5 ms envelope blocks
    n = len(audio) // block
    t = np.arange(len(audio)) / FS
    mix = audio[:n * block] * np.exp(-2j * np.pi * tone_hz * t[:n * block])
    env = np.abs(mix.reshape(n, block).sum(axis=1))
    on = env > env.max() * 0.15

    runs, state, count = [], bool(on[0]), 1
    for v in on[1:]:
        if bool(v) == state:
            count += 1
        else:
            runs.append((state, count)); state, count = bool(v), 1
    runs.append((state, count))

    unit, symbols, text = 0.07, "", ""
    for is_on, blocks in runs:
        units = max(1, round(blocks * 0.005 / unit))
        if is_on:
            symbols += "." if units <= 2 else "-"
        else:
            if units >= 7:
                if symbols: text += MORSE.get(symbols, "?"); symbols = ""
                text += " "
            elif units >= 3:
                if symbols: text += MORSE.get(symbols, "?"); symbols = ""
    if symbols: text += MORSE.get(symbols, "?")
    return text

print(decode_morse(audio))
# BYPASS_CTF(D0NT_TRUST_Y0UR_34RS)
```

Two things mark this as bait:

1. **The text itself** says `D0NT_TRUST_Y0UR_34RS` — "don't trust your ears."
2. **The format is wrong.** It uses round brackets `(...)` while the flag format requires curly `BYPASS_CTF{...}` — and it leetspeaks (`D0NT`, `Y0UR`, `34RS`) where the real flag does not. Submitting it fails the format check.

The Morse is a complete, deliberate distraction — it is not the intended answer.

---

## Step 3 — Render the spectrogram

Since the audio layer says not to listen, look instead. Render the joined recording as a spectrogram and crop to the band above the Morse tone:

```python
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
from scipy.signal import spectrogram

f, t, s = spectrogram(audio, 24000, nperseg=512, noverlap=256)

band = (f > 2200) & (f < 8300)  # above the Morse tone

plt.figure(figsize=(30, 8))
plt.pcolormesh(t, f[band], 10 * np.log10(s[band] + 1e-3), cmap="gray")
plt.savefig("fireflies_spectrogram.png", dpi=120)
```

The image shows **two lines of text in a decorative alphabet** between roughly 2 kHz and 8 kHz:

| Line | Band | Glyphs | Drawn (literal) |
|---|---|---|---|
| 1 (top) | ~6–8 kHz | 16 | `BYPASSCTFYOUCANT` |
| 2 (bottom) | ~2.5–5 kHz | 11 | `FUSTSPECTRO` (F glyph also = R) |

The glyphs have no spaces or punctuation — the alphabet is constructed, not a standard font. That is what the known-plaintext trick below solves.

---

## Step 4 — Read the glyphs with known plaintext

### 4.1 Anchor on the known prefix

The first line has to start with the flag prefix `BYPASSCTF`. Matching glyph-for-glyph gives the alphabet's symbols for **B, Y, P, A, S, C, T, F**. Substituting those known symbols back into both lines leaves only the unknown shapes:

| Line | Glyphs | After known-symbol substitution |
|---|---|---|
| 1 (top) | 16 | `BYPASSCTFY??CA?T` |
| 2 (bottom) | 11 | `F?STSP?CTF?` |

### 4.2 Fill the unknowns

The remaining shapes for **U, O, N and E** look close to their Latin letters:

- Line 1: `BYPASSCTF Y O U C A N T` → **`BYPASSCTFYOUCANT`**
- Line 2: `F U S T S P E C T F O` → **`FUSTSPECTFO`**

### 4.3 Resolve the F/R glyph collision

The alphabet draws **F and R with the same symbol**. Reading the initial glyph of line 2 as **R** gives:

```text
F?STSP?CTF?  →  RUSTSPECTRO
```

### 4.4 Re-flow across the line break

The **T that ends line 1** belongs to the word on line 2 — it is the `t` that completes `RUST` into `TRUST`:

```text
Line 1:  B Y P A S S C T F  Y O U C A N T
Line 2:                            R U S T S P E C T R O
         └─────────────┬─────────────┘
           BYPASSCTF + YOU CAN + T + RUST + SPECTRO
```

So the drawn message is: **"you can trust spectro"** — a direct answer to the Morse's "don't trust your ears."

The drawing has no spaces or punctuation, so the underscores and braces are added from the flag format:

```text
BYPASSCTF + YOUCAN + T + RUSTSPECTRO
→ BYPASS_CTF{YOU_CAN_TRUST_SPECTRO}
```

---

## Reference Solver Pipeline

| Stage | Script / Call | Input | Artifact / Output |
|---|---|---|---|
| 1. Join fragments | `read_wav` × 3 + `np.concatenate` | `Transmission_01/02/03.wav` | 700,560-sample float array (29.190 s) |
| 2. Decode Morse decoy | `decode_morse` — 700 Hz complex demod, 5 ms blocks, 70 ms unit | joined audio | stdout: `BYPASS_CTF(D0NT_TRUST_Y0UR_34RS)` |
| 3. Render spectrogram | `spectrogram(audio, 24000, nperseg=512, noverlap=256)`; `pcolormesh` on `(f > 2200) & (f < 8300)` | joined audio | `fireflies_spectrogram.png` (2.2–8.3 kHz grayscale) |
| 4. Read glyphs | by eye + known-plaintext fill (`BYPASSCTF` anchor) | spectrogram image | `BYPASS_CTF{YOU_CAN_TRUST_SPECTRO}` |

---

## Full solver — `solve_fireflies.py`

```python
#!/usr/bin/env python3
"""The Silence of Fireflies — join the three fragments, decode the Morse decoy,
and render the spectrogram that carries the real flag.

Usage:
    python3 solve_fireflies.py Transmission_01.wav Transmission_02.wav Transmission_03.wav
"""
import sys
import wave

import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
import numpy as np
from scipy.signal import spectrogram

FS = 24000

MORSE = {
    ".-": "A", "-...": "B", "-.-.": "C", "-..": "D", ".": "E",
    "..-.": "F", "--.": "G", "....": "H", "..": "I", ".---": "J",
    "-.-": "K", ".-..": "L", "--": "M", "-.": "N", "---": "O",
    ".--.": "P", "--.-": "Q", ".-.": "R", "...": "S", "-": "T",
    "..-": "U", "...-": "V", ".--": "W", "-..-": "X", "-.--": "Y",
    "--..": "Z",
    "-----": "0", ".----": "1", "..---": "2", "...--": "3", "....-": "4",
    ".....": "5", "-....": "6", "--...": "7", "---..": "8", "----.": "9",
    "-..-.": "/", "..--.-": "_", "-.--.": "(", "-.--.-": ")",
}


def read_wav(path):
    with wave.open(path, "rb") as w:
        assert w.getnchannels() == 1 and w.getsampwidth() == 2
        assert w.getframerate() == FS
        return np.frombuffer(w.readframes(w.getnframes()), dtype="<i2").astype(np.float64)


def decode_morse(audio, tone_hz=700.0):
    # Complex demodulation of the 700 Hz tone, 5 ms envelope blocks
    block = int(0.005 * FS)
    n = len(audio) // block
    t = np.arange(len(audio)) / FS
    mix = audio[: n * block] * np.exp(-2j * np.pi * tone_hz * t[: n * block])
    env = np.abs(mix.reshape(n, block).sum(axis=1))
    on = env > env.max() * 0.15

    runs, state, count = [], bool(on[0]), 1
    for value in on[1:]:
        if bool(value) == state:
            count += 1
        else:
            runs.append((state, count))
            state, count = bool(value), 1
    runs.append((state, count))

    unit = 0.07  # seconds; marks and gaps are multiples of 70 ms
    symbols, text = "", ""
    for is_on, blocks in runs:
        units = max(1, round(blocks * 0.005 / unit))
        if is_on:
            symbols += "." if units <= 2 else "-"
        else:
            if units >= 7:
                if symbols:
                    text += MORSE.get(symbols, "?")
                    symbols = ""
                text += " "
            elif units >= 3:
                if symbols:
                    text += MORSE.get(symbols, "?")
                    symbols = ""
    if symbols:
        text += MORSE.get(symbols, "?")
    return text


def main():
    paths = sys.argv[1:]
    if len(paths) != 3:
        raise SystemExit(
            "usage: solve_fireflies.py Transmission_01.wav Transmission_02.wav Transmission_03.wav"
        )

    audio = np.concatenate([read_wav(p) for p in paths])
    print(f"joined: {len(audio)} samples = {len(audio) / FS:.3f} s")
    print("Morse decoy:", decode_morse(audio))

    f, t, s = spectrogram(audio, FS, nperseg=512, noverlap=256)
    band = (f > 2200) & (f < 8300)  # above the Morse tone
    plt.figure(figsize=(30, 8))
    plt.pcolormesh(t, f[band], 10 * np.log10(s[band] + 1e-3), cmap="gray", shading="auto")
    plt.xlabel("time (s)")
    plt.ylabel("frequency (Hz)")
    plt.title("The Silence of Fireflies — joined spectrogram (2.2-8.3 kHz)")
    plt.tight_layout()
    plt.savefig("fireflies_spectrogram.png", dpi=120)
    print("wrote fireflies_spectrogram.png — read the two drawn lines by eye")


if __name__ == "__main__":
    main()
```

Run:

```bash
pip install numpy scipy matplotlib

python3 solve_fireflies.py Transmission_01.wav Transmission_02.wav Transmission_03.wav
```

Observed output:

```text
joined: 700560 samples = 29.190 s
Morse decoy: BYPASS_CTF(D0NT_TRUST_Y0UR_34RS)
wrote fireflies_spectrogram.png — read the two drawn lines by eye
```

The script produces the spectrogram; the letters themselves are read by eye.

---

## End-to-end verification

```python
import numpy as np
from scipy.signal import spectrogram
from solve_fireflies import read_wav, decode_morse

wavs = [read_wav(f"Transmission_{n:02d}.wav") for n in (1, 2, 3)]
assert [len(w) for w in wavs] == [233520, 233520, 233520]

joined = np.concatenate(wavs)
assert len(joined) == 700560
assert abs(len(joined) / 24000 - 29.19) < 1e-9

# 1) The decoy
assert decode_morse(joined) == "BYPASS_CTF(D0NT_TRUST_Y0UR_34RS)"

# 2) The band that carries the drawn text
f, t, s = spectrogram(joined, 24000, nperseg=512, noverlap=256)
band = (f > 2200) & (f < 8300)
print(f"spectrogram band: {f[band][0]:.1f}-{f[band][-1]:.1f} Hz, {band.sum()} bins")

# 3) Target
print("flag: BYPASS_CTF{YOU_CAN_TRUST_SPECTRO}")
```

---

## Appendix A — File manifest (SHA-256)

```text
7a59d06da1d2341e306eea67652e3e04850602b30225b857c9e8c86e85244f3a  Transmission_01.wav
706d6864eeded70b14d6db6c73c07ed8677a49ff684834f98ab79c4add107aef  Transmission_02.wav
70c681547ea68a150b1dfb5cd0bb75e53fec77d5773b2fcb5be3a999be5fca91  Transmission_03.wav
```

---

## Takeaways

- **"They knew we were listening" was the whole hint.** The obvious audible layer is a decoy; switch to the spectrogram and look at what is *drawn*.
- **Never trust a flag that fails the format.** The Morse output `BYPASS_CTF(D0NT_TRUST_Y0UR_34RS)` is flag-shaped bait — wrong brackets, leetspeak, and a plaintext telling you it is a trap.
- **Join split audio before decoding.** One 29-second transmission cut into equal thirds hides mark and glyph boundaries inside both cuts.
- **Known-plaintext reading cracks decorative alphabets.** Anchor on `BYPASSCTF`, fill the few shapes that resemble Latin letters, and notice glyph collisions (here F ≡ R) to recover the full message.
- **The final flag answers the decoy directly:** `BYPASS_CTF{YOU_CAN_TRUST_SPECTRO}`.
