# Joel's Tuning Fork

**Flag:** `BYPASS_CTF{qu137_57r1n95_571ll_51n9}`

**Category:** Audio forensics / signal processing / crypto chain
**Given file:** `Joels_Tuning_Fork.wav` (397,358 bytes, 16-bit mono PCM, 16 kHz)
**Prompt:** a portable recorder holds short tones and "calibration sounds"; the transmission survived "even though its timing and channels no longer sound as expected".

---

## 1. Hidden RIFF chunk

The `data` chunk is only 26,208 bytes (13,104 samples, 0.82 s), yet the file is 397 KB. Walking the RIFF chunks shows a custom chunk right after the audio:

```
fmt   16 bytes   PCM, 1 ch, 16000 Hz, 16-bit
data  26208 bytes
qCFG  371097 bytes   <- JSON
```

`qCFG` is JSON with:

- `calibration`: the first 32 frames hold one source impulse of amplitude 100 at frame 0. A causal fixed filter with delays 0..4 is applied: `y[t]=sum h[d]*x[t-d]`. Source history resets to zero at each burst.
- `bursts`: 6 bursts, each with a different modulation scheme (`two-tone`, `phase`, `chirp`, `position`, `amplitude`, `parallel`), plus frame_start/frame_count/symbol_samples and `known_prefix [1,4,10]`.
- `symbols`: each burst has its own affine label map `k=(a*x+b)%16` with odd `a`. The first three original labels are printed. The remaining nibbles go high then low. Amplitude is 1200 and `t = sample_index / symbol_samples`.
- `templates`: the exact waveform formula for each mode.
- `token`: lowercase hex of all data bytes, in burst order.
- `notebook`: 19 sealed pages, a salt, and the key-chaining rule.

## 2. Stage 1: demodulating the audio

**Filter.** Frames 0..4 are `[400, 0, -100, 0, 200]`, so `h = [4, 0, -1, 0, 2]`. Frames 5..31 are zero.

**Demodulation.** Running the inverse filter directly would amplify quantisation noise, so I worked forward instead. Inside each burst, symbol by symbol, I built all 16 candidate source blocks from the template, passed each through `h` together with the source history already decided, and kept the candidate with the smallest squared error against `y`. Each burst has 19 symbols: 3 prefix + 16 data nibbles = 8 bytes.

**Affine maps.** For each burst I solved `k=(a*x+b)%16` from the prefix `[1,4,10]`. Each burst had exactly one solution:

| burst | mode | (a,b) |
|---|---|---|
| 0 | two-tone | (3,8) |
| 1 | phase | (5,10) |
| 2 | chirp | (7,0) |
| 3 | position | (9,1) |
| 4 | amplitude | (7,14) |
| 5 | parallel | (7,6) |

Token (48 bytes):

```
320f4b276528613953d8a6f4e8dd1b69a866d29fc01c840e24f1b6bacaeefd10cf3a8e4231bdbe262bddca1a0f8779b3
```

## 3. Stage 2: the sealed notebook

For page `n`: `key = SHA256(prev_answer || salt)`. The keystream is `HMAC-SHA256(key, uint16be(n) || uint32be(counter))` for counter = 0, 1, …. XOR it with the base64 body, zlib-inflate, then check SHA-256. Page 1 uses the token. Every later page uses the previous page's canonical answer. Pages 1–18 are JSON puzzles with embedded evidence; page 19 is the flag itself.

| # | Puzzle | Method | Check |
|---|---|---|---|
| 1 | Two overlapping DSSS frames, 31-chip codes, unknown chip timing | The pilot's run lengths give base=3, with an extra sample on every 19th chip. Search code × polarity × start against the 16-bit sync: code 7 @57 (pol −1) and code 2 @285. Column-major deinterleave, then Hamming(7,4) correction | CRC32 matches only for code 7 |
| 2 | 9-tap FIR + bias, 9 faulty calibration readings, rotated output | Least squares, dropping the worst residual 9 times, then rounding: `h=[1,-1,-3,3,-2,-1,2,-1,2]`, bias −23 (32/41 exact inliers). Try all 96 rotations and invert the filter from the history | CRC32 (rotation 83) |
| 3 | 32-symbol dual-tone terminal, unknown codebook, clock factor | Training gives 624 samples/symbol, so factor 0.975. Goertzel on 26 frequencies builds the codebook. Main signal starts at sample 197; span 51012 = 39×624 + 38×702 gives delta 78, short first | Sync `PAGBB2` + 7-digit base32 CRC32 |
| 4 | Hamming(7,4) with permuted/inverted bits, plane-interleaved | Majority vote over 224 training words gives perm `5,0,2,4,1,3,6` and pol `1000110`. Map plane tags to actual planes | CRC32 |
| 5 | Integer linear model + one pairwise interaction, 14 bad rows | For each of the 15 feature pairs, robust least squares with trimming. Only pair (1,4) gives exactly 30 exact rows | unique |
| 6 | Rate-1/3 convolutional code, K=5, unknown masks/polarity | Brute-force masks from training: masks 19,31,23, pol 010. Then a 16-state Viterbi decode with zero tail | CRC32 |
| 7 | Affine map over F257, 6 cells, 5 bad probes | Per-row RANSAC with exact Gaussian elimination mod 257, fitting export→plain | answer SHA-256 |
| 8 | Circular convolution over F257, 17 cells | Same robust linear fit (a convolution is just a linear map) | answer SHA-256 |
| 9 | 7-symbol block substitution + position permutation | Find the input→output column pairs that stay a consistent bijection, then read off the substitution | answer SHA-256 |
| 10 | 32-bit bit permutation + XOR mask, 9 noisy probes | Majority vote per (output bit, input bit, mask) | answer SHA-256 |
| 11 | 8 byte-lanes, each = fixed position XOR mask | Majority vote per lane over calibration: pos `5,0,6,7,1,2,3,4`. Rebuild words from `lanes/*.bin` | archive SHA-256 |
| 12 | Base32 with permuted alphabet, damaged duplicate records | Map the alphabet from examples, keep only CRC-valid records, re-pad, decode | archive SHA-256 |
| 13 | DQPSK, unknown increment→dibit permutation | DFT bin 5 per 48-sample block, phase increments, learn the map from the pilot (offset by one symbol) | answer SHA-256 |
| 14 | 32 chirp slopes in [−16,16], unknown symbol length | Pilot gives L=89. Correlate with `exp(j2π(14t/L + s t²/2L²))` and learn the slope→symbol map from the pilot | answer SHA-256 |
| 15 | Anonymous fragments, two header layouts, RLE + XOR-delta | Parse every fragment both ways and keep the CRC-valid ones (93). DFS over the ordinal=i mod 8 / parent-tag chain, 29 blocks, until terminal CRC and archive SHA match | archive SHA-256 |
| 16 | Canonical Huffman, 4 unknown lengths, 2 bit bursts, 4-lane interleave | Try all 24 length permutations (Kraft sum = 1) × burst positions/lengths in each window. Repairs `39:3,237:2`, missing lengths `3:5,B:7,G:4,K:6` | length + CRC32 |
| 17 | Polynomial-coded stripes over F257, degree 7, 2 corrupt shards per group | For each tag group, drop pairs until Lagrange interpolation on the rest is consistent. Coefficients form an 8×20-byte frame with its own CRC32. 16 bad shard IDs | per-chunk CRC32 |
| 18 | PPM film, red channel = 16 nibble prototypes, rows shifted | Prototypes come from the calibration middle values. Undo the left shifts, use nearest prototype, high nibble first | archive SHA-256 |
| 19 | — | Plaintext is the flag | page SHA-256 |

Every page's SHA-256 in the notebook also confirms the previous answer: a wrong answer fails to decrypt the next page.

## 4. Flag

```
BYPASS_CTF{qu137_57r1n95_571ll_51n9}
```

## Solvers

`solvers/`: `stage1.py` (audio → token), `nb.py` (notebook unlock helper; expects `qcfg.bin`, the raw `qCFG` chunk payload, in the same folder), and `n1.py`…`n18.py` (one per page). `lin.py` covers page 8. `answers.json` holds every canonical answer. Run each one with the `solvers` folder as the working directory.
