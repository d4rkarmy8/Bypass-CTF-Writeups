# The Vaccine Courier

**Flag:** `BYPASS_CTF{50m3wh3r3_83y0nd_7h3_w4ll}`

**Category:** Forensics / Coding theory / Crypto (multi-stage)
**Provided file:** `The_Vaccine_Courier.dat` (139,188 bytes)

> *"A Firefly courier carried a coded medical dispatch toward the hospital, but the terminal was damaged before it arrived. Redundant observations survived alongside damaged symbols and torn sequences. Recovering the communication requires understanding how the sender protected the information before it was lost."*

The narrative is a direct hint: the message is protected with **forward error correction / redundant coding**. Recovery means reversing every protection scheme the sender layered on.

---

## 0. The container

The file begins with an 8-byte header:

```
56 41 43 34 | ac 1f 02 00 | 7b 22 72 65 ...
'V''A''C''4'   len=0x00021fac   {"re...
```

- Magic `VAC4`
- 4-byte little-endian length `0x21FAC = 139180`
- Remaining `139180` bytes = a JSON document

```python
import struct, json
data = open('The_Vaccine_Courier.dat','rb').read()
assert data[:4] == b'VAC4'
length = struct.unpack('<I', data[4:8])[0]
obj = json.loads(data[8:8+length])
# keys: 'records', 'rule', 'notebook'
```

The JSON has three top-level keys:

- **`records`** — 5 coded blocks, each using a *different* error-correcting scheme.
- **`rule`** — how to combine the records into a "native token".
- **`notebook`** — a 22-page encrypted chain, the real meat of the challenge.

Top-level rule:

> *For first three block formats, nearest codeword recovers message integer. Serialize exactly `message_bits` bits MSB first, concatenate and remove `padding_bits` tail. Decode remaining formats as stated. **Token lowercase hex of concatenated recovered bytes.***

So the challenge is in **two layers**:

1. Decode the 5 records → concatenate bytes → hex = the **native token**.
2. Use that token to unlock a 22-page sealed-notes chain; each page is its own puzzle, and the final page is the flag.

---

## Layer 1 — The five records (native token)

Each record yields some bytes; concatenated and hex-encoded they form the 49-byte native token.

### Record 0 — Extended Hamming(8,4)
`message_bits=4, word_bits=8, max_errors=1`, 18 words.

> *Hamming with positions 1..8 from LSB, data at 3,5,6,7 (low data bit first), even parity at 1,2,4 and total parity at 8.*

Standard SEC-DED extended Hamming. Easiest robust decode: enumerate all 16 possible 4-bit messages, encode each with the stated rule, and for every received word pick the message whose codeword is closest in Hamming distance.

### Record 1 — Affine Boolean code
`message_bits=6, word_bits=32, max_errors=7`, 12 words.

> *Word bit x is `parity((message AND 31) AND x) XOR message bit 5`, x=0..31.*

Only 64 possible messages → encode all 64, nearest-codeword decode. (This is essentially a Reed–Muller-style code; the big distance tolerates 7 errors.)

### Record 2 — Binary field basis
`message_bits=8, word_bits=24, max_errors=2`, 9 words, plus a `basis` of 8 24-bit values.

> *Word is XOR of basis rows corresponding to set bits of integer message.*

Linear code over GF(2): enumerate all 256 messages, XOR the selected basis rows, nearest-codeword decode.

The first three (block formats) each produce `n_words * message_bits` bits, serialized MSB-first, padding removed → 9 bytes each.

### Record 3 — Convolutional code (Viterbi)
196 received output bits = 98 steps of a rate-1/2, 4-state convolutional code.

> *Initial state 0, `z=(state<<1)|input`, output `parity(z AND 7), parity(z AND 5)`, next state `z AND 3`. Terminal state 0, two tail zero bits. Minimum Hamming-distance input, tie lex smallest, remove last two bits and pack MSB-first.*

Classic **Viterbi decoding**: track survivor paths per state minimizing Hamming distance to the received stream, tie-breaking by lexicographically smallest input. End forced to state 0, drop the 2 tail bits → 96 info bits = 12 bytes. (Corrected 5 bit-errors.)

### Record 4 — Reed–Solomon over F₂₅₇
`p=257, degree_bound=9, errors=4`, 22 evaluation rows `(x, value)`.

> *Polynomial values over F257; four rows wrong. Return ten ascending coefficients as bytes.*

**Berlekamp–Welch** decoding: solve for an error-locator `E(x)` (deg 4) and `Q(x) = E·P` (deg ≤ 13) from `Q(xᵢ) = yᵢ·E(xᵢ)`, then `P = Q / E`. The 10 coefficients of the degree-9 polynomial are the bytes.

### Assembling the token

| record | scheme | bytes |
|--------|--------|-------|
| 0 | ext. Hamming | `d8bfe0cff663d0af05` |
| 1 | affine boolean | `5fb88a36b354ba9c31` |
| 2 | field basis | `2dc13520e652d1a712` |
| 3 | convolutional | `acb57fe86bd8794e209d0f1d` |
| 4 | RS(F257) | `47ea5cb37f4e5263419e` |

**Native token (98 hex chars):**
```
d8bfe0cff663d0af055fb88a36b354ba9c312dc13520e652d1a712acb57fe86bd8794e209d0f1d47ea5cb37f4e5263419e
```

---

## Layer 2 — The 22-page "sealed field notes" chain

The `notebook` object:

```json
{
  "format": "sealed field notes",
  "salt": "a0cdf73e2ee4402b048e002faa357013",
  "rule": "For record n (1-based), key=SHA256(UTF-8 previous_answer || salt bytes).
           HMAC-SHA256(key, uint16be(n) || uint32be(counter)) beginning counter 0,
           concatenate and XOR base64-decoded body; zlib inflate, check SHA256.
           First previous_answer is the recovered native token; later previous_answer
           is exact canonical answer string from preceding note, no trailing newline.
           Last plaintext is the literal flag.",
  "pages": [ ... 22 pages ... ]
}
```

### Decryption primitive

For page `n` (1-based), given `previous_answer`:

```python
salt = bytes.fromhex("a0cdf73e2ee4402b048e002faa357013")
key  = sha256(previous_answer.encode() + salt).digest()
# keystream = HMAC-SHA256(key, uint16be(n) || uint32be(counter)) for counter = 0,1,2,...
keystream = b''.join(hmac_sha256(key, pack('>H',n)+pack('>I',c)) for c in count())[:len(body)]
plaintext = zlib.decompress(xor(b64decode(body), keystream))
assert sha256(plaintext).hexdigest() == page['sha256']
```

- `previous_answer` for page 1 = the **native token**.
- `previous_answer` for page n>1 = the **canonical answer** of note n−1 (no trailing newline).
- Page 22's plaintext is the flag.

**Every page is itself a self-contained puzzle.** Each one's *canonical answer* string is the key that unlocks the next page. SHA-256 at every step confirms correctness, so the whole chain is self-verifying. Below is each note and its technique.

---

### Note 1 — Two-polynomial Reed–Solomon shares (F₆₅₅₃₇)
40 rows, each an **unordered pair** `{f(x), g(x)}` for two degree-7 polynomials; 4 rows erased, 9 pairs corrupted (both symmetric sum and product wrong).

- The pair's **sum** `f(x)+g(x)` is a degree-7 polynomial; the **product** `f(x)·g(x)` is degree-14. Both are symmetric so the unordered pair is enough.
- RS-decode the sum sequence (deg ≤ 7, 9 errors) and the product sequence (deg ≤ 14, 9 errors) over 36 points — Berlekamp–Welch. Both recover the same 9 error positions.
- Recover `f, g` from `s = f+g`, `p = f·g` via `D = s² − 4p = (f−g)²`, a **polynomial square root** gives `f−g`, then `f,g = (s ± (f−g))/2`.

**Answer:** smaller coeff vector `|` larger coeff vector `|` corrupted x's.

### Note 2 — RAID-ish framed block chain
158 anonymous base64 fragments; genuine chain has 29 blocks.

Each fragment has an 8-byte header in one of **two revisions** (A: little-endian `parent_tag,ordinal,len,crc32`; B: big-endian `crc32,ordinal,parent_tag,len`) — revision not labelled. Payload is XOR-whitened with `(parent_tag XOR (ordinal*29)) & 255`, then RLE-coded (A: count,value; B: value,count), then XOR-delta coded. Validate by internal CRC32. Then build the chain: `parent_tag` = low byte of previous block's CRC32 (0 for block 0), `ordinal = position mod 8`, length 29, terminal CRC and full SHA-256 on the card disambiguate collisions.

93 candidates validate CRC; a DFS on the (parent_tag, ordinal) links finds the unique 29-block chain matching the archive SHA-256. **Answer:** concatenated plaintext.

### Note 3 — DSSS (spread-spectrum) capture
Two overlapping direct-sequence spread-spectrum frames, int16 samples.

- A **pilot** (alternating signs) exposes timing: each chip is repeated `base` samples with one extra on every `p`-th chip.
- Each frame: 16 sync bits + payload. Payload = 36 bytes → 72 nibbles → **Hamming(7,4)** codewords, **column-major interleaved**, some single-bit-corrupted.
- Search base∈{2,3,4}, period∈{13,17,19,23}, start∈[0,512], 10 candidate 31-chip codes, ±polarity; lock onto the known sync, then fully despread → deinterleave → Hamming-correct.
- The **genuine** frame's last 4 bytes are a big-endian CRC32 of the preceding 32 ASCII chars.

**Answer:** the 32-char message `TXDMUXZFHWYU6C4HWYZHJYDGG4NFJTBU`.

### Note 4 — Canonical Huffman + lane interleave + burst repair
Canonical Huffman code; 4 symbol code-lengths unknown but their multiset `{4,5,6,7}` survives. Encoded bits were split into 4 lanes by `position mod 4` (concatenated), then two contiguous bursts (length 2–4, within given windows) were flipped.

Brute force the 24 length permutations × candidate (start,length) bursts per window; repair, deinterleave, decode, and check `plaintext_length=86` + CRC32. Unique solution.

**Answer:** plaintext `|` burst `start:length`s `|` missing `char:length`s.

### Note 5 — Affine map over F₃₁ with permuted bus
A 6-channel invertible affine map `y = Mx + b` over F₃₁; an export bus **permutes** the 6 outputs. 12 "label" pairs reveal the permutation (majority vote; 3 faulty). 36 stimulus/output samples fit `M,b` (RANSAC; 9 corrupted). The capture chains blocks with CBC-like feedback (add previous canonical output mod 31, apply map, permute). Invert to recover the message; CRC32 confirms.

**Answer:** plaintext `|` 9 damaged sample IDs.

### Note 6 — GF(2) affine, robust bit consensus
20→20-bit invertible affine map over GF(2); sparse output-bit corruption (≤9 per bit). Solve each output bit's parity mask + constant by RANSAC consensus over 95 traces, invert the 20×20 matrix, decode 47 capture words. **Answer:** 5-hex-digit inputs.

### Note 7 — Recover prime + affine relabel + degree-8 RS
Three stages: (1) find the unknown prime in [65000,66000] where `result=(a·b+c) mod p` holds for ≥16/21 register tests → **65543**; (2) recover the affine tag relabeling `tag=(gain·x+bias)` (majority, 3 faults); (3) a degree-8 two-polynomial RS recovery like Note 1 (38 rows, 8 corrupted). **Answer:** `prime,gain,bias|` coeff vectors `|` bad points.

### Note 8 — Phase-mesh consensus
Complete graph of 55 nodes; each of 1485 edges gives `phase[b]−phase[a] mod 257`; 260 edges faulty; one anchor is exact. Recover all node phases by **iterative mode-voting** (each node's phase = mode of `phase[u] + delta(u→v)` over all neighbors), anchored at R00. Converges in one pass; exactly 260 edges flagged false. **Answer:** node phases `|` faulty edge IDs.

### Note 9 — Prefix-free lexicon inference
A variable-length (2–4 letter), prefix-free code with no dictionary supplied. 224 training examples, each 3 concatenated symbols. Solve the **linear system** of per-symbol lengths (`len[a]+len[b]+len[c] = len(encoded)`), then slice out each symbol's lexeme (consistent across all examples). Decode the long inscription; validate symbol count + CRC. **Answer:** message `|` lexemes.

### Note 10 — Postfix calculator, operator bijection
6 operator tags form an unknown bijection to {ADD, SUB, MUL, XOR, ROL, MIX} over 8-bit values. Brute force all 720 permutations against 35 calibration expressions (5 faulty); the one matching ≥30 wins. Evaluate the 60 program expressions → ASCII. **Answer:** message `|` tag:OP pairs.

### Note 11 — Affine over F₂₅₇, sparse cell errors
6-D affine map over F₂₅₇; 5 probes have one bad cell. RANSAC per output channel, invert the target exports, strip trailing-zero padding → ASCII. Verified by SHA-256.

### Note 12 — Discrete log / per-channel RSA over F₆₅₅₃₇
8 channels, each with an unknown odd exponent; base 3 (order 2¹⁶). Calibration `3^e` gives `e` via **baby-step giant-step** discrete log. Each target symbol is `s^(e_{j mod 8})`; recover `s = c^(e⁻¹ mod 65536)`. ASCII, SHA-verified.

### Note 13 — Quadratic roots + CRT
Each row: a prime, an unordered root sum & product (→ two candidate residues via the quadratic), and two "tags" (`a·v²+b·v`, `v³+3v+5`) that pick the correct residue. Combine 12 residues by **CRT** → a 105-bit integer. SHA-verified.

### Note 14 — Möbius (fractional-linear) map over F₂₅₇
`y=(ax+b)/(cx+d)` with projective ∞=257; 9 outliers. RANSAC on 3-point fits (nullspace over GF(257)), invert the target cells. ASCII, SHA-verified.

### Note 15 — Degree-9 polynomial roots
Monic degree-9 poly over F₁₀₀₀₀₀₃ that splits into 9 distinct linear factors. Brute-force all field elements (~10⁶) → 9 roots. **Answer:** sorted roots.

### Note 16 — Stripe/parity archive reconstruction
RAID-like shards: `stripe(2) | lane(1) | block(192) | crc32(4)`. Lanes 0–5 data, lane 6 = their XOR; exactly one shard lost per stripe. The missing data lane (lane 1) = XOR of all present lanes. Concatenate, strip zero padding, verify SHA-256. **Answer:** 48 bytes at offset 256.

### Note 17 — GF(2) 32-bit affine (perm + common parity + const)
`out_j = in_{π(j)} XOR L(in) XOR c_j`. 100 probes, 17 with a bad bit. Recover the 32×32 affine map + constant by robust per-bit RANSAC (≥83 inliers), invert, decode 12 little-endian ASCII words. SHA-verified.

### Note 18 — 8-bit perm+XOR then Hamming(7,4)
A bit permutation + XOR mask maps logical bytes to physical samples (11 bad probes). Recover the affine map, invert the 96-byte channel, Hamming(7,4)-correct each word, pack nibbles → 48 ASCII bytes. SHA-verified.

### Note 19 — Projective homography
A 2-D rational homography maps integer survey coords to rational image coords (denominator constant 101); ≤5 false controls. Solve the DLT system over **exact rationals** (RANSAC, 4 points), then scan [1,11]² for the integer source of the unlabelled photograph → `6,2`. SHA-verified.

### Note 20 — Reverse quadratic accumulator
16 operations `cell[i] += c·cell[j]²` with exact big-integer arithmetic; `i≠j` always. Run the operations **backward** (`cell[i] -= c·cell[j]²`) from the terminal state → initial cells. SHA-verified.

### Note 21 — Degree-5 polynomial interpolation, permuted lanes
Each 6-cell block is a degree-5 poly over F₂₅₇ at 9 x-values; lane→x permutation is given by calibration; 2 lanes erased per stripe (7 of 9 survive). Interpolate each of 8 stripes' 6 coefficients (7th point is a consistency check) → 48 ASCII bytes. SHA-verified.

### Note 22 — The flag

Decrypting the last page with Note 21's answer yields the literal flag:

```
BYPASS_CTF{50m3wh3r3_83y0nd_7h3_w4ll}
```

---

## Summary

The whole challenge is a "defense in depth" of coding theory. The file first exercises five classic **forward-error-correction** schemes (Hamming, Reed–Muller-ish, linear GF(2), convolutional/Viterbi, Reed–Solomon) to build a key, then chains **22 independent algebraic/coding puzzles** — each solved and SHA-256-verified — where every answer decrypts the next. Techniques spanned: Berlekamp–Welch & Lagrange interpolation, polynomial square roots, Viterbi decoding, DSSS despreading, canonical Huffman, RANSAC over finite fields, Gaussian elimination over GF(2)/GF(p), discrete logs (BSGS), CRT, Möbius & projective homographies, and RAID-style parity reconstruction.

The theme matches the story perfectly: *understanding how the sender protected the information before it was lost* is exactly what lets the damaged dispatch be rebuilt.

**Flag:** `BYPASS_CTF{50m3wh3r3_83y0nd_7h3_w4ll}`
