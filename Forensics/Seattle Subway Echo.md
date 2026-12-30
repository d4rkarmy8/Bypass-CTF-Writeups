# Seattle Subway Echo

**Flag:** `BYPASS_CTF{7h3_w4ll5_wh15p3r_84ck}`

**Category:** Forensics / Signals / Crypto (multi-stage chain)
**Artifact:** `Seattle_Subway_Echo.wav` — 425,414 bytes — SHA-256 `3d9d5702e5e333a5699fb8d433784be900d3836e025ede04134d0153734c766a`
**Prompt:** "Beneath the ruined streets of Seattle, a recording device captured overlapping sounds from a deserted subway passage. The tunnel carried each sound along several paths, leaving echoes that obscure the sources of the original transmission. A few isolated sounds were recorded before the interference began. The message itself remains buried in the recording, waiting for someone to recover its original form."

Only the supplied file was used. Every layer was checked against a CRC32 or SHA-256 that the file itself carries.

---

## Overview

```
Seattle_Subway_Echo.wav (stereo, 16 kHz, 1568 frames)
 ├─ bCFG chunk: JSON spec of the echo channel + archive crypto
 ├─ data: 14 segments × 112 frames, 2 sources mixed by an unknown 2×2 FIR (≤13 taps)
 │    └─ deconvolve → 196 bytes → lowercase hex token
 └─ bDAT chunk: HMAC-SHA256(SHA256(token)) keystream XOR + zlib
      └─ inner WAV (mono, 8 kHz, 47616 samples)
           ├─ ecOR chunk: JSON spec (two-tone Base32 transport, 19-stage chain)
           ├─ data: 124 × 384-sample blocks → "DISPATCH-056C3A5B…"
           └─ ecAR chunk: 19 ciphertexts
                └─ stage n key = SHAKE256("EC" || u32be(n) || answers of stage n-1)
                     stages 1–18: two puzzles each (LNP3 JSON records)
                     stage 19: the flag
```

---

## Layer 1 — Undoing the echo

`strings` on the file shows a RIFF chunk `bCFG` holding JSON. The important parts:

- 14 segments of 112 frames each. Every segment resets, so the source history is zero at its start.
- Two sources, two microphones. The output is `y[t] = Σ_d H[d] · x[t−d]` with an unknown causal 2×2 impulse response, maximum delay 13 frames, all exact integers.
- Calibration impulses per segment: `[0,0,100]` (source 0 emits 100 at frame 0) and `[20,1,100]` (source 1 emits 100 at frame 20). Each response is complete before the next impulse.
- Unknown sources start at `readout_start = 40`. Readouts are at frames `40 + 4k` for `k = 0..13`.
- At each readout both restored source values are multiples of 70. Value `/70 + 8` gives a nibble, source 0 is the high nibble. Bytes are joined across segments, and the token is their lowercase hex.

Because each impulse is isolated and the response is at most 14 taps long, the channel can be read straight off the recording:

- `H[d][:,0] = y[d] / 100` for `d = 0..13` (response to source 0)
- `H[d][:,1] = y[20+d] / 100` (response to source 1)

From frame 40 on, the sources are recovered one frame at a time by causal inversion:

```
x[t] = H[0]^-1 · ( y[t] − Σ_{d=1..13} H[d] · x[t−d] )
```

The recovered readout values come out as exact multiples of 70 (for example `[-280, 350]`, `[280, 0]`, `[-70, 70]`), which confirms the model. Fourteen bytes per segment times 14 segments gives 196 bytes. The token is `bytes.hex()` of them, a 392-character string.

Archive decryption, as specified in `bCFG`:

- `key = SHA256(token_ascii)`
- `stream = HMAC-SHA256(key, nonce || u32be(counter))` for counter 0, 1, 2…, joined and cut to length. The nonce is `ca26c3edd276b073833012aa735cdf72`.
- XOR the `bDAT` chunk with the stream, then zlib-inflate.

The result is 427,694 bytes with SHA-256 `9df08e89…a62`, matching the card. It is another WAV file.

Gotcha: using the raw 196 bytes as the token fails. The spec says "lowercase hex token", so the key is the SHA-256 of the hex string.

---

## Layer 2 — The dispatch

The inner WAV is mono, 8 kHz, 47,616 samples = 124 blocks of 384 samples. Its `ecOR` chunk describes the transport:

- Each block carries one spectral peak in bins 12–19 and one in bins 32–39. That makes 8 × 8 tone pairs.
- The first 32 blocks are a pilot that sends `A–Z2–7` in order. This gives the mapping from tone pair to Base32 character directly.
- The remaining 92 blocks are Base32 text.

An FFT per block and an argmax in each bin range decode it to:

```
DISPATCH-056C3A5BCCB80AF4F448202B60023B0B7C2BD61C4EA6D1E6
```

Its CRC32 is `2144538797`, which equals `dispatch_crc` in the spec.

---

## Layer 3 — The 19-stage chain

The `ecAR` chunk holds 19 ciphertexts, each with a u32 big-endian length prefix. Per the spec:

- `keystream_n = SHAKE256( b"EC" || u32be(n) || previous )`
- For stage 1, `previous` is the dispatch string. For stage n > 1 it is the canonical answers of stage n−1 only, in printed order, joined by `\n`, with no trailing newline. It is not a running total of all earlier answers.
- XOR, then zlib-inflate. The result starts with `LNP3` and holds repeated `u32le length | JSON record` entries. Each stage has two records, and each record states its puzzle and the exact canonical answer format.
- Stage 19 is a 42-byte ciphertext that inflates straight to the flag, with no LNP3 wrapper.

A wrong answer shows up at once as a zlib header error on the next stage. Many records also carry an `answer_sha256` or a CRC to check against.

### Stage summary

| # | Puzzle | Approach |
|---|---|---|
| 1a | Rational Refraction — rational function N/D (deg 5/4, monic D) mod 65537, 45 points, 12 faulty | RANSAC: solve `N(x) − y·D(x) = 0` on 10 random points, keep the fit with exactly 12 misses |
| 1b | Rotated Bit Bus — 32-bit permutation + XOR mask, 9 probes with one bad bit | Per output bit, find the input bit whose XOR with it is constant on ≥55/64 probes; invert on target |
| 2a | Prism Matrix — affine map over GF(31), permuted outputs, CBC-style chaining | Majority vote on the label permutation, RANSAC the affine map (7 samples), CRC picks the permutation direction |
| 2b | Lost Codebook — canonical Huffman with 4 unknown lengths, 4-lane interleave, 2 bit bursts | Brute force: 24 length assignments × burst positions, deinterleave, decode, check CRC |
| 3a | Resonance Kernel — 9-tap integer FIR + bias, rotated capture | RANSAC integer least squares (9 trials), then invert the filter for each rotation, CRC check |
| 3b | Fractional Press — arithmetic coding | Exact decoding with `fractions.Fraction` |
| 4a | Differential Phase — DQPSK with unknown increment mapping | Phase of DFT bin 5 per 48-sample block, learn the mapping from the pilot (offset 1) |
| 4b | Unwritten Parities — 13×13 binary image, 63 unknowns, 104 parity checks | Gaussian elimination over GF(2) |
| 5a | Numbered Shares — degree-11 polynomial, x hidden in two position fields, 9 bad shares | Recover x by brute force over 1..100, then RANSAC interpolation |
| 5b | State Echo — Mealy machine from compound traces, second outputs unreliable | Outputs from trusted first emissions; transitions solved with z3 (unique); decode the recording |
| 6a | Chirp Alphabet — 32 chirp slopes, 79-sample symbols | Match against synthetic complex chirps (f = 14 + k·n/80) and map slopes from the pilot |
| 6b | Reordered Alphabet — permuted Base32 | Learn the alphabet from examples, keep CRC-valid records, decode |
| 7a | Lane Permutation — 8 byte lanes, permutation + masks | Majority over calibration vectors, rebuild the words, SHA check |
| 7b | Phantom Clock — fixed-point pendulum with clock shift, gain and bias | Vectorized numpy brute force over (x0, v0, d), then k, gain and bias by voting |
| 8a | Binary Lattice — 20-bit GF(2) affine map, noisy calibration | RANSAC GF(2) solve per output bit, invert on capture |
| 8b | Textile Codec — BWT + MTF + RLE, lost primary index, replicas | Initial MTF table from witness majority, try every primary row, check CRC and parent links |
| 9a | Eight-Lane Stegogram — bit permutation + Hamming(7,4) | Learn the permutation by voting, correct single errors, check SHA |
| 9b | Circular Multiplication — circular convolution over F257 | Solve the kernel from a probe, invert the circulant on the target |
| 10a | Residue Chronicle — affine-masked CRT residues, 5 false channels | Fit gain and bias per channel, RANSAC CRT subsets below 2^150, SHA check |
| 10b | Field of Mirrors — unknown prime, affine x relabel, unordered polynomial pairs | Prime by test voting; S = f+g and Q = f·g by RANSAC; D = sqrt(S² − 4Q) as a polynomial; f, g = (S ± D)/2 |
| 11a | Differential Stream — XOR-delta frames | Decode, keep CRC-valid replicas, chain parents |
| 11b | Quadrature Watermark — 1 or 2 of 8 bins per block | Energy in the 8 bins per 64-sample block, map signatures from the pilot |
| 12a | Frozen Recurrence — order-11 LFSR mod 65537, one bad value per trace | RANSAC on first post-seed values, check full traces, forecast 32 |
| 12b | Phase Mesh — 55 nodes, 1485 pairwise differences, 260 false | Two-hop majority vote from the anchor, flag inconsistent edges |
| 13a | Column Cipher — substitution + column permutation | Consistency test for each (cipher col, plain col) pair, then invert |
| 13b | Quiet Carrier — two overlapping DSSS frames | Pilot gives base 3 with an extra sample every 19th chip; search start × code on the sync word; despread, deinterleave, Hamming; CRC picks the real frame |
| 14a | Unglossed Register — prefix-free lexicon from 3-symbol compounds | Constraint propagation over candidate strings |
| 14b | Trellis Echo — rate-1/3 K=5 convolutional code, unknown masks and polarity | Fit masks on training data, Viterbi decode, CRC check |
| 15a | Carry Cipher — y = a·x + b + S, S ← 3S + 5x + y over F257 | Brute force a and S0, derive b, verify on probes |
| 15b | Sheared Codebook — permuted, polarity-flipped Hamming(7,4) written plane by plane | Learn the permutation from training, reorder planes by tag, correct, CRC check |
| 16a | Nonlinear Parity — 8-bit S-box with quadratic ANF | RANSAC GF(2) over 37 monomials per bit; result is a bijection; invert |
| 16b | Interaction Ghost — integer linear model + one interaction term | Try each of the 15 feature pairs, RANSAC numpy solve, keep integer bounded fits |
| 17a | Broken Directory — two header revisions, RLE + XOR delta | Parse both ways, keep CRC-valid blocks, DFS the chain by ordinal and parent tag; terminal CRC + SHA pick the unique chain |
| 17b | Twin Choirs — two degree-7 polynomials as unordered pairs | Same S/Q/sqrt method as 10b |
| 18a | Scarred Inscription — 9 copies, each with one substitution + one indel | Undo-indel candidates × single substitutions, CRC + edit distance ≤ 2 to every copy |
| 18b | Spectrum Card — dual-tone symbols with clock scaling, alternating durations | Codebook from training (scale 640/624); sliding-window tone tracking to segment; decode; Base32 CRC digits check |
| 19 | — | Inflates to the flag |

### Notes on the harder parts

- **Polynomial pairs (10b, 17b).** Each row gives an unordered pair {f(x), g(x)}. Its sum and product are symmetric, so `S = f + g` (degree ≤ 8) and `Q = f·g` (degree ≤ 16) can be interpolated with RANSAC. A corrupted pair breaks both. Then `(f − g)² = S² − 4Q`. A polynomial square root over GF(p) (Tonelli on the leading coefficient, then solving from the top coefficient down) gives `D = f − g`, and `f, g = (S ± D)/2`.
- **Spectrum Card (18b).** The first attempt assumed exact durations from `77·S + 38·δ = length − start`. Many combinations passed the sync check but none passed the CRC. What worked: track the dominant tone pair with a 128-sample window at 8-sample hops and read symbols from run lengths. The runs alternate around 600 and 680 samples, and the decoded string passes the embedded CRC.
- **Chirp Alphabet (6a).** Correlating against noisy pilot segments was not enough. Matching each segment against clean synthetic complex chirps solved it.
- **Archive hashes.** In 8b the whole-archive SHA did not match the way it was computed, but the per-block CRCs, parent links and terminal CRC all did. Stage 9 decrypted with that answer, so it was correct.

---

## Final step

The stage-18 answers (inscription string, then `message|tone pairs`) key the 42-byte stage-19 ciphertext:

```python
ks = hashlib.shake_256(b'EC' + struct.pack('>I', 19) + prev.encode()).digest(42)
zlib.decompress(bytes(a ^ b for a, b in zip(ct, ks)))
# b'BYPASS_CTF{7h3_w4ll5_wh15p3r_84ck}'
```

---

## Files

- `solve/s.py` — layer 1: MIMO deconvolution, token, decrypt `bDAT` → inner WAV (`python s.py <outer.wav> <inner.wav>`)
- `solve/d2.py` — layer 2: two-tone Base32 dispatch decode
- `solve/rec.py` — stage decryptor (`python rec.py <n> <prev_answers_file>`); expects the inner WAV at `w/inner.wav`
- `solve/dump.py` — decrypts stage n to `r<n>.json` and prints the specs
- `solve/s1.py` … `solve/s18d.py` — per-stage solvers (`c6.py` is the working chirp decoder for 6a; `s18b/c/d.py` are 18b's codebook, failed exact-duration attempt, and working tone tracker)
- `solve/answers/a1.txt` … `a18.txt` — canonical answers per stage (the `previous` input to the next stage)

Dependencies: Python 3, numpy, scipy, sympy, z3-solver.

To re-run: put the inner WAV at `solve/w/inner.wav`, copy `answers/a*.txt` into `solve/`, and run from inside `solve/`. Stage scripts read `r<n>.json` (made by `dump.py`) and the previous `a<n>.txt` from the current folder.
