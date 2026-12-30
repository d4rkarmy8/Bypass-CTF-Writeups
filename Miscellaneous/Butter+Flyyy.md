# Butter+Flyyy

- **Category:** Steganography
- **Input:** `butterflyy.zip`
- **Flag:** `BYPASS_CTF{YOu_GOt_FlaG}`

## Summary

The archive contains five PNG panels named `i.png`, `am.png`, `a.png`, `good.png`, and `boy.png`. Put in the sentence order "I am a good boy," they join into one panorama. Reading the panorama's RGB least significant bits in row-major order exposes the flag.

## Clues and archive contents

The archive contains only the five PNG images; there are no text or document instructions. Each image is 756 pixels high, and the birds' wire continues across the panels when they are placed side by side. The filenames supply the intended ordering:

```text
i -> am -> a -> good -> boy
```

The phrase clue points to that sentence. The warning about order matters because the panel sequence is used to rebuild the pixel stream.

## Extraction

1. Open the five panels in the order above and stitch them horizontally. Their combined dimensions are **1344 x 756**.
2. Visit each pixel from left to right, top to bottom, taking the least significant bit from red, green, and blue in that order.
3. Pack each group of eight bits most-significant-bit first and search the resulting bytes for the flag.

The flag begins at byte offset **151302** in the packed stream. Each panorama row contributes 504 bytes, so this is row **300** (zero-based), byte **102** within that row. The closing brace is followed by a null byte.

## Reproduction

Requires Python, Pillow, and NumPy. Install the Python packages if needed:

```powershell
py -m pip install pillow numpy
```

Then run:

```python
from pathlib import Path
from zipfile import ZipFile
import re

import numpy as np
from PIL import Image

archive = Path(r"C:\Users\sahil\Downloads\butterflyy.zip")
order = ("i", "am", "a", "good", "boy")

with ZipFile(archive) as zf:
    panels = []
    for word in order:
        with zf.open(f"handout/{word}.png") as stream:
            panels.append(Image.open(stream).convert("RGB").copy())

panorama = np.concatenate(
    [np.asarray(panel, dtype=np.uint8) for panel in panels], axis=1
)
bits = (panorama & 1).reshape(-1)
packed = np.packbits(bits, bitorder="big").tobytes()
match = re.search(rb"BYPASS_CTF\{[^}]+\}", packed)
if match is None:
    raise SystemExit("Flag pattern not found")

row_bytes = panorama.shape[1] * 3 // 8
row, row_byte = divmod(match.start(), row_bytes)
print("Flag:", match.group().decode("ascii"))
print(f"Offset: byte {match.start()} (row {row}, row byte {row_byte})")
print("Byte after flag:", packed[match.end():match.end() + 1].hex())
```

Expected output:

```text
Flag: BYPASS_CTF{YOu_GOt_FlaG}
Offset: byte 151302 (row 300, row byte 102)
Byte after flag: 00
```

## Verification

The recovered bytes contain the exact requested `BYPASS_CTF{...}` form, including the mixed capitalization in `YOu_GOt_FlaG`. The match occurs directly in the ordered panorama's RGB-LSB stream and is immediately followed by `00`.
