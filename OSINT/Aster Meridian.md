# Aster Meridian

**Event:** BYPASS CTF
**Category:** OSINT
**Flag:** `BYPASS_CTF{aster_meridian_4736c9080580fed527069271c3a36b3f}`

---

## Overview

The atlas image was only the first step. The real challenge was hidden in the PNG file itself:

1. **Atlas.** Six 11×11 plates in a 96×96 colour grid, resolved by distance constraints to give a Base32 dispatch string.
2. **Hidden archive.** Two PNG text chunks plus 61 custom `aSTr` chunks, SHAKE256-encrypted and chained from the dispatch.
3. **The chain.** Records 1–60 hold two puzzles each, whose answers unlock the next record; record 61 decompresses to the flag.

The flag decrypted cleanly at the end of the chain.

---

## 1. The atlas

Each of the six **11×11 plates** appears exactly **three times** in the **96×96 colour grid**, once you allow for rotation or reflection.

The listed distances between plates pick one location per plate, with exactly one distance (**CD**) wrong — as the **"1 BAD"** note says.

Reading the plates' numbered letters from those locations gives Base32 text, which decodes to:

```
DISPATCH-01629CC0CE001A579D554B8DF018F5B5DD0F5FD99705ACAD
```

---

## 2. The hidden archive

The PNG has **two text chunks** describing the format and **61 custom `aSTr` chunks**.

Each chunk is encrypted with **SHAKE256**, keyed on the answers from the record before it. The dispatch string unlocks record 1.

---

## 3. The chain

Records **1–60** each hold **two puzzles**, and those answers unlock the next record. The puzzles included:

- Assembling a DNA sequence from short reads
- A 49-tile jigsaw
- Reed–Solomon recovery
- A nonogram with missing clues
- An encrypted ledger
- Route search with timed gates
- Fitting models to data with deliberately wrong readings

Many came with an answer hash, so each answer could be checked before moving on. **Record 61** decompresses to the flag.

---

## Ambiguous answers

Three answers had more than one plausible reading, so each was tried and the one that decrypted the next record was kept:

- **Record 2:** the polyform coordinates are `[x,y]` as given.
- **Record 4:** in the seating puzzle, the "before" clue appears to mean "b before a" when its value is 0. Both of the other readings tried also matched, so this one isn't certain.
- **Record 20:** the "corrupted range IDs" include every station that doesn't point at the true beacon, not just the three altered readings.

---

## Flag

```
BYPASS_CTF{aster_meridian_4736c9080580fed527069271c3a36b3f}
```
