# Echoes of the Old World

**Event:** BYPASS CTF
**Category:** OSINT
**Points:** 250
**Author:** 4N5H-007
**Flag:** `BYPASS_CTF{John_&_Mary}`

---

## Challenge

We get one image, `somewhere.png`, and a journal entry from a shopkeeper who evacuated and never came back. The task is to find the name that replaced theirs.

The photo shows the Warsaw poster from the 2012 Cicada 3301 puzzle. Its published coordinates lead to ulica Oleandrów, and Street View history shows which shop on that street changed its name.

These lines from the journal matter:

> - "the warmth of those windows": the lit shopfront in the photo.
> - "We never shared a wall, though we shared a neighbour": the shop is two doors from a reference shop.
> - "A different name now hangs where mine once stood": compare the street then and now.

The image shows a pole with a QR code, a pixelated block above it, Polish antiques flyers and a lit window reading **JUBILER** (jeweller).

---

## 1. Decode the QR code

The QR code wraps around the pole, so OpenCV and ZXing both failed on the raw crop, and ZXing still failed after upscaling and thresholding.

The finder pattern spacing gives a **33×33** grid (version 4). I fitted a cubic warp to the known fixed patterns (finders, timing lines, alignment square), sampled the centre of each module and redrew a flat code. All the fixed modules matched, and ZXing read it straight away:

```
http://845145127.com/316744223127.jpg
```

The core of the script, where `samp` reads the image through the fitted warp `M`:

```python
n = 33
r, c = np.mgrid[0:n, 0:n]
s = samp(M, r.ravel() + .5, c.ravel() + .5).reshape(n, n)
bits = (s < 110).astype(int)
flat = np.pad(np.kron(1 - bits, np.ones((8, 8))) * 255, 40, constant_values=255).astype('uint8')
print(zxingcpp.read_barcodes(flat)[0].text)
```

The pixelated block was not needed.

---

## 2. Identify the poster

`845145127` is the number in the name on Cicada 3301's PGP key. In January 2012 the group published coordinates where posters with QR codes could be found. The Polish one was **Oleandrów 6, Warsaw**:

```
52.216802, 21.018334
```

---

## 3. Confirm the jeweller

Street View has July 2011 imagery here, about six months before the photo. Across the road at **Oleandrów 5** is the same window: JUBILER lettering, the same grid of panes and a blue-green frame.

---

## 4. Solve the neighbour clue

Taking the jeweller as the reference shop, the narrator's shop must be separated from it by exactly one other. Going right from the jeweller:

| Position | July 2011 | July 2026 |
| --- | --- | --- |
| Reference shop | Jeweller | Dark wooden frame, no jeweller lettering visible |
| Shared neighbour | Hearing-test shop | Orange poster-covered frontage |
| Narrator's shop | Blue-framed shop, name unreadable | JOHN & MARY |

The name is on the glass in the July 2026 imagery. John & Mary lists its shop at **Oleandrów 5** and says the brand was founded in **2018**, so it cannot be the shop seen in 2011.

On the jeweller's other side, past the building entrance, a former physiotherapy place now reads "switcha". It doesn't fit, because no shop sits between the two.

---

## Flag

```
BYPASS_CTF{John_&_Mary}
```

---

## Takeaways

- When a QR code is on a curved surface, rebuild the grid from its fixed patterns instead of only adjusting contrast.
- Search for odd numbers in decoded URLs. Here, one number identified the whole puzzle.
- Match the old imagery to the photo first, then compare it with today.
