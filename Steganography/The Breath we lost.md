# The Breath we lost

**Category:** Steganography / Forensics
**Flag:** `BYPASS_CTF{endure_and_survive}`

---

## Challenge

Archive: `The_Breath_We_Lost.zip`

```
Patient_01.png
Patient_02.png
Patient_03.png
Patient_04.png
SHA256SUMS.txt
```

Prompt:

> The quarantine ward was abandoned before its final patients could be evacuated. Four radiographs remained in the archive, alongside an unfamiliar transmission.
>
> The last researcher left behind a note:
>
> "The vocabulary is not on any single plate. Ignore what the eye can see. Even the smallest traces can cancel one another out."
>
> The surviving transmission reads:
>
> `bat yak pin ape sun sun rut cup tin fin den elm net dew urn rag elm rut ash net dew rut sap urn rag vet ivy vet elm lid`
>
> Recover the missing vocabulary and decipher the transmission.
>
> Flag format: `BYPASS_CTF{...}`

Two halves: a hidden key (the "vocabulary"), and a substitution ciphertext made of 30 three-letter tokens.

---

## Reading the hint

The note is a precise technical spec disguised as flavour text:

| Phrase | Meaning |
| --- | --- |
| "The vocabulary is not on any single plate" | The payload is split across all four PNGs — no single image carries it |
| "Ignore what the eye can see" | The visible X-ray render is a decoy; look at the low bits |
| "Even the smallest traces can cancel one another out" | "Smallest traces" = **least significant bits**; "cancel out" = **XOR** |

So: XOR all four images together, then look at bit 0.

---

## Step 1 — Inspect the files

```python
from PIL import Image
for i in range(1, 5):
    im = Image.open('Patient_0%d.png' % i)
    print(i, im.mode, im.size, im.info)
```

```
1 RGB (1024, 1024) {'srgb': 0, 'gamma': 0.45455, 'dpi': (95.9866, 95.9866)}
2 RGB (1024, 1024) {'srgb': 0, 'gamma': 0.45455, 'dpi': (95.9866, 95.9866)}
3 RGB (1024, 1024) {'srgb': 0, 'gamma': 0.45455, 'dpi': (95.9866, 95.9866)}
4 RGB (1024, 1024) {'srgb': 0, 'gamma': 0.45455, 'dpi': (95.9866, 95.9866)}
```

Four identically-sized 1024×1024 RGB plates. No text chunks, no appended data, nothing after IEND. The hiding is purely in pixel data.

Note also that `SHA256SUMS.txt` references a `README.md` that is not in the archive — a red herring / leftover, not needed.

---

## Step 2 — XOR the four plates, survey every bitplane

The key insight is to check *which* bitplane the XOR is sparse in. Noise bitplanes will be ~50% set (≈1.57M of 3.14M subpixels). A plane carrying a deliberate payload stands out.

```python
from PIL import Image
import numpy as np

a = [np.array(Image.open('Patient_0%d.png' % i)) for i in range(1, 5)]
x = a[0] ^ a[1] ^ a[2] ^ a[3]
print('set bits per bitplane:', [int(((x >> b) & 1).sum()) for b in range(8)])
```

```
set bits per bitplane: [109539, 1573500, 1575930, 1568847, 1577058, 1512699, 1167273, 612627]
```

Bitplanes 1–7 are noise (~1.5M each, i.e. ~50%). **Bitplane 0 has only 109,539 set bits (~3.5%)** — massively sparse. That is the payload.

> Why XOR works here: the four plates share the same carrier structure in their low bit, with the secret stencilled in as a differential. XOR-ing all four cancels the shared carrier and leaves only the stencil. Any single plate's LSB plane on its own looks like noise.

---

## Step 3 — Confirm it is an image, not a bitstream

First instinct is to pack the bits into bytes and look for ASCII:

```python
b = (x & 1).reshape(-1)
print(np.packbits(b).tobytes()[:200])
```

```
b'\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00 ... \x00'
```

All zeros at the head — no byte stream. That's the tell: it's **spatial**, not sequential. Check the channels and the bounding box:

```python
x = (a[0] ^ a[1] ^ a[2] ^ a[3]) & 1
for c in range(3):
    print(c, x[:, :, c].sum())

rows = np.where(x.any(axis=(1, 2)))[0]
cols = np.where(x.any(axis=(0, 2)))[0]
print('rows', rows.min(), rows.max(), len(rows))
print('cols', cols.min(), cols.max(), len(cols))
```

```
0 36513
1 36513
2 36513
rows 60 990 499
cols 48 974 927
```

All three channels carry an **identical** mask (36,513 each — exactly 109,539 / 3), and the set pixels occupy a neat inset rectangle with internal gaps. That is the signature of rendered text with margins and line spacing, not of an embedded file.

---

## Step 4 — Render the XOR LSB plane

```python
lsb = (a[0] ^ a[1] ^ a[2] ^ a[3])[:, :, 0] & 1
Image.fromarray((lsb * 255).astype('uint8')).save('xor_lsb.png')
```

The output is a legible plate:

```
QUARANTINE FIELD LEXICON
CASE 04  |  TOKEN = SYMBOL  |  CASE SENSITIVE

 ash = a      net = n      ape = A
 bog = b      oak = o      bat = B
 cap = c      pod = p      cup = C
 dew = d      qat = q      fin = F
 elm = e      rag = r      pin = P
 fog = f      sap = s      sun = S
 gap = g      tar = t      tin = T
 hex = h      urn = u      yak = Y
 ivy = i      vet = v      rut = _
 jar = j      web = w      den = {
 kit = k      axe = x      lid = }
 log = l      yam = y
 mud = m      zip = z

READ LEFT TO RIGHT. ONE TOKEN, ONE CHARACTER.
PRESERVE LETTER CASE AND PUNCTUATION.
```

Three columns: a–m, n–z, then the uppercase letters actually used by the flag plus the three structural symbols `_`, `{`, `}`.

---

## Step 5 — Decode the transmission

```python
m = {
    'ash':'a','bog':'b','cap':'c','dew':'d','elm':'e','fog':'f','gap':'g',
    'hex':'h','ivy':'i','jar':'j','kit':'k','log':'l','mud':'m','net':'n',
    'oak':'o','pod':'p','qat':'q','rag':'r','sap':'s','tar':'t','urn':'u',
    'vet':'v','web':'w','axe':'x','yam':'y','zip':'z',
    'ape':'A','bat':'B','cup':'C','fin':'F','pin':'P','sun':'S','tin':'T','yak':'Y',
    'rut':'_','den':'{','lid':'}',
}

s = ('bat yak pin ape sun sun rut cup tin fin den elm net dew urn rag elm '
     'rut ash net dew rut sap urn rag vet ivy vet elm lid')

print(''.join(m[w] for w in s.split()))
```

Token by token:

| Token | Char | | Token | Char | | Token | Char |
| --- | --- | --- | --- | --- | --- | --- | --- |
| bat | `B` | | elm | `e` | | dew | `d` |
| yak | `Y` | | net | `n` | | rut | `_` |
| pin | `P` | | dew | `d` | | sap | `s` |
| ape | `A` | | urn | `u` | | urn | `u` |
| sun | `S` | | rag | `r` | | rag | `r` |
| sun | `S` | | elm | `e` | | vet | `v` |
| rut | `_` | | rut | `_` | | ivy | `i` |
| cup | `C` | | ash | `a` | | vet | `v` |
| tin | `T` | | net | `n` | | elm | `e` |
| fin | `F` | | | | | lid | `}` |
| den | `{` | | | | | | |

Output:

```
BYPASS_CTF{endure_and_survive}
```

---

## Full solve script

```python
#!/usr/bin/env python3
"""The Breath We Lost — full solve."""
from PIL import Image
import numpy as np

# 1. XOR all four plates, keep the LSB plane
a = [np.array(Image.open('Patient_0%d.png' % i)) for i in range(1, 5)]
xor = a[0] ^ a[1] ^ a[2] ^ a[3]

# 2. Find the sparse bitplane (payload lives where the XOR is NOT ~50% noise)
counts = [int(((xor >> b) & 1).sum()) for b in range(8)]
plane = min(range(8), key=lambda b: counts[b])
print('payload bitplane:', plane, counts)

# 3. Render it — it is an image, not a bitstream
mask = ((xor[:, :, 0] >> plane) & 1) * 255
Image.fromarray(mask.astype('uint8')).save('lexicon.png')
print('wrote lexicon.png — read the key off it')

# 4. Apply the recovered lexicon
LEXICON = {
    'ash':'a','bog':'b','cap':'c','dew':'d','elm':'e','fog':'f','gap':'g',
    'hex':'h','ivy':'i','jar':'j','kit':'k','log':'l','mud':'m','net':'n',
    'oak':'o','pod':'p','qat':'q','rag':'r','sap':'s','tar':'t','urn':'u',
    'vet':'v','web':'w','axe':'x','yam':'y','zip':'z',
    'ape':'A','bat':'B','cup':'C','fin':'F','pin':'P','sun':'S','tin':'T','yak':'Y',
    'rut':'_','den':'{','lid':'}',
}

CIPHER = ('bat yak pin ape sun sun rut cup tin fin den elm net dew urn rag elm '
          'rut ash net dew rut sap urn rag vet ivy vet elm lid')

print(''.join(LEXICON[tok] for tok in CIPHER.split()))
```

Run:

```
payload bitplane: 0 [109539, 1573500, 1575930, 1568847, 1577058, 1512699, 1167273, 612627]
wrote lexicon.png — read the key off it
BYPASS_CTF{endure_and_survive}
```

---

## Dead ends worth noting

- **Single-image LSB extraction** (zsteg / stegsolve on one plate) — each plate's LSB plane alone is indistinguishable from noise. This is the whole point of "not on any single plate".
- **Packing the XOR bits into a byte stream** — produces long runs of nulls. The payload is spatial, not serial.
- **Appended data / PNG chunk tricks** — nothing after IEND, no custom chunks, no zlib blobs.
- **`SHA256SUMS.txt` listing a missing `README.md`** — not recoverable and not required.
- **Frequency analysis on the token stream** — pointless. 30 tokens, 37-symbol alphabet; without the lexicon there is no statistical foothold. The key *must* be recovered from the images.

---

## Takeaways

1. **"Cancel out" means XOR.** When a challenge supplies N identical-geometry carriers and hints at cancellation, XOR them before anything else.
2. **Survey all eight bitplanes.** A plane that is far from ~50% set bits is the signal. One `sum()` per plane picks out the payload instantly, with no guessing.
3. **Check channel equality and bounding box before assuming a bitstream.** Three identical channels in a tidy inset rectangle = rendered text. Render it; don't `packbits` it.
4. The cipher itself is trivial once the key is out — the entire difficulty is in the stego recovery. The two-stage design (hidden key, visible ciphertext) rewards reading the hint as a spec.

**Flag:** `BYPASS_CTF{endure_and_survive}`
