# The Colours We Lost

**Category:** Steganography / Forensics
**Flag:** `BYPASS_CTF{18.607,73.875}`

## Challenge

> Twenty years after the outbreak, a photograph was recovered from an abandoned survivor hideout. Something about it feels wrong. The world may have lost its colours, but not everything has faded.
>
> On the back of the photograph, someone had written: *"Three words. Three colours. One destination. Remember the order: RGB."*
>
> Recover the words and discover the location they point to. Submit the latitude and longitude, rounded to exactly three decimal places.

Provided file: `The_Colours_We_Lost.png` — a grayscale *The Last of Us* (Joel & Ellie) wallpaper, 1920×1080.

## Key insight

- "Lost its colours" = the image looks grayscale.
- "Not everything has faded" = a tiny amount of real colour remains, hidden in the pixels.
- "Three words. Three colours. RGB." = one hidden word per colour channel, read in Red → Green → Blue order.
- "One destination" + three words = a [what3words](https://what3words.com) address, which maps to a single location.

## Gotcha: use the ORIGINAL file

The image must be analysed in its **lossless PNG** form. A lossy copy (e.g. a re-encoded WebP) destroys the payload: the per-channel colour bias is only ±1, and lossy compression wipes it, leaving pure grayscale with chroma noise. Download the original PNG before doing anything.

## Extraction

Each of the three words is painted over the same region (left of frame) as near-black text. A word's pixels carry a **+1 offset on its own colour channel** over the dark background. The three words are overlaid in the same box, so a naive "which channel is the max" split leaves holes wherever words cross.

Clean trick: a word in channel X is present where `X > min(other two channels)`. This recovers each word fully except at triple-overlap pixels.

```python
from PIL import Image
import numpy as np

a = np.array(Image.open('The_Colours_We_Lost.png').convert('RGB')).astype(int)
r, g, b = a[:, :, 0], a[:, :, 1], a[:, :, 2]

masks = {
    'R': r > np.minimum(g, b),
    'G': g > np.minimum(r, b),
    'B': b > np.minimum(r, g),
}

# text sits around y=480..575, x=320..730
y0, y1, x0, x1 = 480, 575, 320, 730
for n, M in masks.items():
    c = (M[y0:y1, x0:x1].astype('uint8')) * 255
    Image.fromarray(c).resize(((x1 - x0) * 3, (y1 - y0) * 3), Image.NEAREST).save(f'word_{n}.png')
```

Reading the three rendered masks:

| Channel | Word |
|---------|------|
| R | `IRONIC` |
| G | `PARTIES` |
| B | `SOGGY` |

## Resolving the location

what3words address (RGB order): `///ironic.parties.soggy`

what3words blocks plain `curl`/fetch (HTTP 403), so open it in a real browser and pull the coordinates from the embedded Next.js state (`__NEXT_DATA__ → props.pageProps.location.coordinates`):

```json
{
  "coordinates": { "lat": 18.606929, "lng": 73.8751 },
  "country": "IN",
  "threeWordAddress": "ironic.parties.soggy",
  "nearestPlace": "Pune, Maharashtra"
}
```

Rounded to three decimals: `18.607, 73.875`.

## Flag

```
BYPASS_CTF{18.607,73.875}
```
