# Firefly Radio Silence

**Flag:** `BYPASS_CTF{7h3_57471c_l34rn3d_70_51n9}`

**Challenge file:** `Firefly_Radio_Silence.wav` (5,055,484 bytes, RIFF/WAVE wrapper)
**Format:** `BYPASS_CTF{...}`
**Tools:** Python 3 (`wave`, `numpy`, `scipy`, `zlib`, `hashlib`)

---

## 0. Summary

The "radio recording" is a four-layer nesting doll. Every layer is self-describing (its rules are embedded in the previous layer) and self-verifying (CRC32 / SHA-256), and each layer's key is derived from the *exact* answer of the one before it.

```
Firefly_Radio_Silence.wav
 ├─ fmt / data  → calibration tones (only 127,360 bytes of real audio)
 ├─ bCFG        → JSON: 2×2 mixing matrix, 16 burst templates, label maps
 └─ bDAT        → mixed burst stream
      ↓ unmix + demodulate → 192-hex token
      ↓ HMAC-SHA256 keystream, XOR + zlib
   inner WAV ("Firefly Radio Silence.wav", 8 kHz stereo, 52.68 s)
      ├─ nrly  → relay metadata (256 B)
      ├─ data  → DTMF in L, common-mode decoys in R
      ├─ nIDX  → packet index
      └─ nARC  → 17-record nibble archive
           ↓ differential stereo, Hamming(7,4), packet selection → DISPATCH-…
           ↓ SHAKE256 lockstep chain, record N keyed by record N−1's answers
        16 records = 32 mini-puzzles → record 17 = the flag
```

---

## 1. Outer WAV — container

A plain `wave` reader sees only 127,360 bytes of PCM, but the file is 5 MB. Walking the RIFF chunk list by hand shows three extra chunks:

| Chunk | Size | Content |
|-------|------|---------|
| `fmt ` | 16 | PCM, 16-bit, 2 channels |
| `data` | 127,360 | Calibration tones |
| `bCFG` | 3,911 | JSON configuration |
| `bDAT` | 4,924,151 | Encrypted burst archive |

`bCFG` is JSON with:

* `calibration`: 96 stereo samples of a pure tone in the source channel.
* `bursts`: 16 entries, each `{mode, param, label_map}` with `mode ∈ {FSK, QAM, WALSH, PPM, MULTI, PWM, PSK, CHIRP}`.
* `label_map`: an affine map `label = (a·k + b) mod 16` with odd `a`, applied to the 16-ary symbol index.

### 1.1 Unmixing

The source is mixed into the two channels by an integer 2×2 matrix. Least squares of the calibration tone against both channels, rounded to integers, gives

```
M = [[3, -2],        source = (4·ch0 + 2·ch1) / 14
     [1,  4]]        (M⁻¹ = (1/14)·[[4, 2], [-1, 3]])
```

The recovered source is exactly integer-valued, confirming the matrix.

### 1.2 Symbol templates

Each burst is one of 16 symbols per mode, 16 chips per symbol. Templates (amplitude 1600):

```python
PAR = [0,1,1,0,1,0,0,1,1,0,0,1,0,1,1,0]          # popcount parity of a 4-bit value
def template(mode, k, n):
    t = np.arange(n)/n; chip = (16*t).astype(int)
    if mode == 'FSK':   return np.sin(2*np.pi*(k+2)*t)
    if mode == 'QAM':   return ((2*(k//4)-3)*np.sin(10*np.pi*t) + (2*(k%4)-3)*np.cos(10*np.pi*t))/6
    if mode == 'WALSH': return 1 - 2*np.array([PAR[k & c] for c in chip])
    if mode == 'PPM':   return (chip == k).astype(float)
    if mode == 'MULTI': return sum((1 if (k>>j)&1 else -1)*np.sin(2*np.pi*(j+3)*t) for j in range(4))/4
    if mode == 'PWM':   return np.where(chip <= k, 1.0, -1.0)
    if mode == 'PSK':   return np.sin(12*np.pi*t + 2*np.pi*k/16)
    if mode == 'CHIRP': return np.sin(2*np.pi*(3*t + (k+1)*t*t/2))
```

**Trap 1 — QAM/WALSH matching.** Normalised correlation fails here: the four QAM symbols on the same axis are collinear (differ only in scale), and `k & chip` parity is *popcount* parity, not `(k & chip) % 2`. Matching by sum of squared error against `1600·template(mode, k)` with a popcount lookup table classifies all bursts cleanly.

Each burst carries a header giving its mode; after SSE classification the index is passed through the burst's affine label map and the resulting nibbles are packed to bytes.

### 1.3 Token and archive

Demodulating all bursts yields a 192-character lowercase-hex token:

```
c3b996025a570f996654a76c42b5eabc9189c2266688dada24ec8132b9a5cd6105
f5ecb20f7aabc8ca456b1112db7004d017189a5e630a87d34de2b7cb67e04c1a8
f58ce890f0cb9e174bf5f3dc151b678b974862efb69b9a2c44595e01b7c1b
```

`bDAT` is decrypted with an HMAC-SHA256 counter keystream keyed by the token bytes, then zlib-inflated:

```python
key = bytes.fromhex(token)
ks  = b''.join(hmac.new(key, struct.pack('>I', i), hashlib.sha256).digest()
               for i in range((len(ct)+31)//32))
inner = zlib.decompress(bytes(a ^ b for a, b in zip(ct, ks)))
```

The plaintext is a RIFF/WAVE whose `nIDX` chunk records SHA-256 `7e0c221a…` of the stream; it inflates to a 1.7 MB audio file.

**Bug to avoid:** `bytes.join(b'', b'')` silently produced an empty token in the first full run — use `b''.join(parts).hex()`.

---

## 2. Inner WAV — DTMF relay

### 2.1 Chunks

| Chunk | Size | Content |
|-------|------|---------|
| `nrly` | 256 | Relay metadata: clock ratio, slot sizes, packet framing |
| `data` | 1,685,720 | 8000 Hz stereo, 421,430 frames (52.68 s) |
| `nIDX` | 497 | Packet index (index, length, CRC) |
| `nARC` | 3,310,784 | 17-record nibble archive |

### 2.2 Stereo difference and clock skew

The left channel holds the genuine DTMF with **opposite polarity** in R; loud decoy tones sit with **common polarity** in both channels. `L − R` cancels the decoys exactly and doubles the signal.

The relay's sample clock ran fast: every tone frequency measures at `nominal × 40/41` and every duration is stretched by `41/40`. Rather than resample, I kept the original 8000 Hz domain and used measured frequencies `nominal×40/41`, tone duration 656 samples and gap 820 samples. The pilot run starts at sample 458 and spans `45,100 = 31×820 + 30×656`.

Detection is vectorised complex demodulation per Goertzel frequency (`scipy.ndimage.uniform_filter1d` for the windowed magnitude); a per-sample Goertzel loop was far too slow. The pilot (16 keys in order) gives the key → hex mapping:

```
0→0 7→1 A→2 4→3 3→4 9→5 C→6 5→7 1→8 8→9 #→A 2→B B→C D→D 6→E *→F
```

### 2.3 Packet framing and FEC

Silence gaps delimit packets. Each packet is `[idx:1 nibble][len:1][payload:len][crc]`, payload nibbles encoded with **Hamming(7,4)**: parity at bit positions 1, 2, 4, data MSB-first at 3, 5, 6, 7. Codewords are laid out as **columns** of a 7×k matrix and read row-major, so bit *j* of codeword *i* sits at stream position `j·k + i`. After de-interleaving, single-bit errors are corrected by the standard syndrome; corrupted packets deliberately fail their CRC.

| Packet | idx | len | status |
|--------|-----|-----|--------|
| P0 | 2 | 12 | genuine |
| P1 | 1 | 12 | genuine |
| P2 | 4 | 12 | CRC fail (decoy) |
| P3 | 1 | 12 | CRC fail (decoy) |
| P4 | 3 | 12 | genuine |
| P5 | 0 | 12 | genuine |
| P6 | 5 | 1 | genuine |
| P7 | 4 | 12 | genuine |

`nIDX` declares `total = 6` and `stream_crc = 0x85c42dda`. Keeping one CRC-valid packet per index (0–5) and concatenating in index order reproduces the stream CRC and yields:

```
DISPATCH-6BF8878E29E77858F898C3F0A5BF922B5544684FA871AB5C
```

---

## 3. nARC — the 17-record chain

`nARC` is a stream of 4-bit values (one per byte). Records are `[u32le length][ciphertext]` × 17, lengths

```
3269, 4239, 2610, 10231, 195108, 3124, 60574, 5014, 5666, 6360,
145931, 2922, 2755, 356729, 17899, 5151, 46
```

**Decryption rule** (seq is 1-based):

```
keystream = SHAKE256( b"QB" ‖ u32be(seq) ‖ previous ).digest(len(ct))
plaintext = zlib.inflate( ct XOR keystream )        # starts with b"NRC4"
```

* `previous` for record 1 = the dispatch text.
* For record N > 1 = the **immediately preceding** record's canonical answers joined by `\n` — *not* the cumulative list of all earlier answers (cumulative fails with "incorrect header check").
* Each plaintext is `NRC4` followed by `[u32le len][JSON]` sub-records, each with `record`, `specification` (which ends with the exact **Canonical answer** format) and `observations` (inline JSON or base64 files).

A wrong answer is caught immediately: the next record does not inflate.

---

## 4. The 16 puzzle records

Record numbering below is by nARC position (record 1 = first after the dispatch seed). Answers are exact strings.

### Record 1 — *Unglossed Register* + *Serpentine Film*
**Unglossed Register:** 32 symbols, each a prefix-free 2–4 letter lexeme; examples concatenate 3 symbols with no boundaries. Intersect the longest common prefix of all examples where a symbol leads with the longest common suffix where it trails, constrained to length 2–4; constraint propagation pins all 32 uniquely. Decode the 140-symbol inscription (CRC32 verified).

*Answer:*
```
XFSJ2HSRG5NZGETGBD8DAWZR849NY94LNGKN4BU55HK9EVRQREEDRJT9M87KJ7V856YA5Y9P6CUPGKM65HTEAEBUBG6HMDBPJ9MBA8KUFLRNBLU3B5PJLXS9C9AXDZR6H5H6S62PJK7U|syp,mafq,nbqd,em,mdn,ne,fdkf,pdf,wx,pvb,yzhn,qq,jtjd,xyzm,rvue,ht,vh,xte,hkj,gq,wn,xn,cxg,gdd,ppte,hxsm,ubez,qeed,qyt,nmn,yu,xwt
```

**Serpentine Film:** 12 rows × 12 pixels; each row is `[y, pixels, mask]`. The stored value is `pixel ^ (mask ^ 17)`; odd rows were scanned in reverse, so reverse them back before indexing row-major. Index with `indices` into the base-32 alphabet.

*Answer:* `JDAKO42MIRMQDI2WCPLE4AOYYAJJHYUR` (SHA-256 `6c4fe5ee…` verified)

### Record 2 — *Binary Lattice* + *Reordered Alphabet*
**Binary Lattice:** 20→20-bit invertible affine map over GF(2); calibration outputs have ≤9 corrupted bits per bit position. Per output bit, majority-vote the 20-bit parity mask and constant, invert the main capture (fault-free).

*Answer:*
```
b4cf2,5e414,d482b,3f676,ae8e4,c95c8,c9bb8,9c146,aa057,76f60,cdf01,a03d0,0c17c,240a6,22e37,63728,6e86e,37618,903c4,6e443,8d395,5eb9a,c49ac,aa431,aa91b,a7695,895bf,bb90f,85417,1d119,0f7cc,90619,f05c4,e9ce8,96980,7974f,693cf,4f363,936ca,3a0d6,0290f,b185e,8c19a,03987,cc937,fdcd0,f4a62
```

**Reordered Alphabet:** base32 with a permuted printable alphabet, padding omitted. Learn the 32-symbol alphabet from the calibration `(raw hex, rendered)` pairs, keep the CRC32-valid retransmissions, sort by `order`, restore `=` padding and verify the archive SHA-256.

*Answer (48 ASCII bytes at offset 256):* `VZENDQL6RKP2TSUDBG7DWLU7RBS88K34B6JW9PJDP6YB6EGV`

### Record 3 — *Lane Permutation* + *Latent Channel*
**Lane Permutation:** each emitted 8-byte column is `W[perm[j]] ^ mask[j]`; 4 of the calibration vectors are damaged. Consensus over calibration recovers perm/mask; invert, trim to 491 bytes, SHA-256 verified.

*Answer:* `LPPSHS3GISUS3HZ473N3V3IIISOXG57CXVZKWQ7DSWX47FKT`

*Answer (Latent Channel):*
```
871|CGAFFHGAECHGAFHGCFHHHGCCCFFFHFHHFHHGCCDCFHGAGACCHGHHGABGHGAFHGABGABGAHGBBGBGBGAAHFHGCGAFFBGAHGBDGHGACGAHGACGHGAAFFFHHGAHGAFFFBGHGHFHGABAHCECHACFHFHGCFAFHAHGAFHHAHGACFFFHGAFFFHACFFH
```

### Record 4 — *Projection Calc* + *Archive of Echoes*
**Projection Calc:** 6×6 grid, cells 0–3, trusted row/column totals, 25 signed-mask projections of which 7 are replaced. Solve with `scipy.optimize.milp` (integrality on cells, fault slack ≤7), then list the projection IDs the solution violates.

*Answer:* `110301203330101121210200301313002230|H09,H13,H21,H24,H50,H56,H58`

**Archive of Echoes: Broken Directory:** 158 anonymous fragments in two header revisions (A little-endian, B big-endian), payload XOR-whitened with `(parent_tag ^ (ordinal·29)) & 255`; A runs are `(count,value)`, B are `(value,count)`; then XOR-delta coding. Only CRC-valid blocks qualify; chain via `parent_tag = low byte of previous block CRC`.

*Answer (940-byte plaintext):*
```
CDJCDT4AHHMQEW3TTLY6D3ETXWNWA7MRC23YCVWV29VCTPUMZG2U8YA95ZWLQ6EF3XWUVSSVR95X8NA2U2UJTB8PSE28TY9GMJUE5A8QJWTU93GQBB4VNRDZA3JZR3G7QDFRNKP5EYTQR8T7TMENA62GP6XZJYQEGB7LQF2Y98T3W63VC5KV6LATSDKX5ABFE8DPR363AWTDBZTGNLJMQYLA2YU3XAZKE3UBAG7V7Q836S95TLWGPU55G7Z6BCQS3TJBP2CBRMK6VVQ684PTDSRACCB9BD9AF8L272VHABG5R6G24GL6AV77CCYH8UAFGHF3WLPSN9HLMZ5GXK8LLRLSRNYG5Q3F7D78NFVGFHR3LRPS2QEY24G2EM2ZNFXAGLC5T8DDCAZLWZRFQ8FG3RSJYRA6L35PKNVQ9WGGFWLZF2H9XXTHUQEG7EJCCVVPVR8ZWS4R96DE6NSGYG3VZVSASSRW4BQ8J97QPWXJX4QKMUWJBMPNX6FZJXJFZ4VEUEBS69ETU5CJFTNXYAB5EPS5GJWQNCDXSBGBERHPE27MQUPFETRCXZ9RZHVHM3FKQ7QMNFKY4VC452F6J8P82UJ6ANH4WF3V8CGMUHNJ4MARBAQXQWA9EN94MDC4MYJXAGWKXTVM7ESVZCM98XJ7WN9TULSJTQ3ERMWAVXM4U9C3GMHRQLWAYHEN9RDA655XBNLL7KJRNXA9ESP5A6V27W6329NSXBRW7U9RGDD68TGB6YQZDLTGMVANDSWTHWF2E3QB9RV857L6J952WNR8XMUENXXZL7PNLC2XSXZ63ARCZMVW93RZQM2G95PEVRE766WGU7ZJ4VM3DWFTSNN5KZWVNJE6UA7ZNR9KHJ5N8V9UA43GSF7LFUXE7YC6CXFKR4FAGL5MHHW4UGHG9C3ZB3N85HMPFLE8YM8HUNCV6VYJ
```

### Record 5 — *Phantom Choir: Detuned Pilot* + *Resonance Kernel*
**Phantom Choir:** differential stereo; a stretched-clock pilot calibrates the two symbol durations; each symbol is a (low, high) tone pair indexing a 4×8 alphabet; 6-symbol sync, 48 symbols, 7 base-32 CRC digits.

*Answer:* `AXMG4V3ZUFTU7NG4ULX4QWFTBJP8KEAFA9WVNN5EDNUK2REK`

**Resonance Kernel:** 9-tap FIR plus constant bias (newest coefficient = 1), 9 replaced calibration readings; the capture is a circular rotation of the causal outputs with 8 history samples. Robust-fit the kernel, find the rotation, invert the filter, CRC-verify.

*Answer:* `KCSLEK58UK9AWU7EN6WHDL7N2RTAJ3RDS7QFVJMWAYKAPVG487YYVRBX4ZX9CHMYV2678WC2WLTDKA7UGBARXVWJARDXXGBT|1,2,1,1,3,3,-2,1,3,41`

### Record 6 — *Feedback Alphabet* + *Broken Telegraph*
**Feedback Alphabet:** `c[i] = m[i] + k[i mod P] + a·c[i−1] (mod 251)`, period 5–10, common IV; one calibration cell is wrong. Search `(a, P)` against the probes, then invert.

*Answer:* `UA4V9NRLLVXSQGBQUZLK4NBCAM4V23V7`

**Broken Telegraph:** canonical Huffman with four unknown code lengths (multiset known); bits split into 4 lanes by position mod 4 and concatenated; one 2–4 bit burst flipped inside each of two windows. Solve: enumerate length multisets, brute-force burst repairs in transmitted coordinates, deinterleave, decode exactly `plaintext_length` symbols and match CRC32.

*Answer:* `5DD77W5DHK76E2BPAHTGARC6MC56W82PASFCQ88XX4XXHUM4KPZFED34H8ZRSZLPVHL9AS2SK4VCXEB3C7KKMM|52:3,261:4|G:6,N:5,P:4,X:7`

### Record 7 — *Quiet Carrier* + *Sequence Alignment*
**Quiet Carrier:** two overlapping direct-sequence spread-spectrum frames; pilot exposes the chip timing (base repetitions + one extra sample every p-th chip); unknown 31-chip spreading code and polarity from a candidate list, start in a given interval. Despread, deinterleave the column-major Hamming(7,4) codewords, correct; only the genuine frame ends in a valid big-endian CRC32.

*Answer:* `VPL7E6KYNNZZQQ8L2B4QDJFKM8KTMCDD`

**Sequence Alignment:** Needleman–Wunsch with cost, then lexicographically minimal operation string — Viterbi DP with tie-break on `D < I < M`.

*Answer:* `136|MMIMMMDMMMMMMIMMMMMMMMDMMMIMMMMDMMMMMMMMDMIMMMMDIMMMMMIIMMMMMMMMMMMMMMMMIMIMMMDMMMMMMMMMMMMMMMMMMMMMMMIM`

### Record 8 — *Unwritten Parities* + *Fractional Press*
**Unwritten Parities:** 13×13 binary image, 63 unknown cells, each parity row is an XOR over listed indices. Gaussian elimination over GF(2); CRC32 of the digit string verified.

*Answer (169 bits):*
```
0111010000010011101110101010001011000011001101111100101100010010000001110010000110010010111000000011101111101000110110000110000001110100001111011110111110001001011010010
```

**Fractional Press:** arithmetic/range decoder with interval subdivision by positive weights; tag = `tag_hex / 2^denominator_power`. Implemented with `fractions.Fraction` for exact arithmetic.

*Answer:* `4TCBKW9FARGU2H2YNCCAPUMJFY9EDKUFG8SXF5TKK23F7T44KM7TMGD4TUK3N9VVMG8R8AC9R8N93JWHFJ68UUYJE8JLNK9B`

### Record 9 — *Sheared Codebook* + *Triangular Function*
**Sheared Codebook:** Hamming(7,4) codewords passed through an unknown bit permutation + per-bit polarity; training samples may each have one extra error. Recover the serializer by consensus, restore, correct, decode.

*Answer:* `4YT7LYAD62R2G57AP5KHPYWFGG9TQ476F9YFXSRQG4Y47GJT3PQ9DV4NHN2B4JA5ZQS7BFXFH3G74WLHZRDPW7SXMVMA6KNDGDEBCMCWXM9JF2RBBG9VNVFT|1,0,3,4,6,5,2|0000101`

**Triangular Function:** output bit *i* = input bit *i* ⊕ constant ⊕ linear(lower bits) ⊕ (for *i* ≥ 2) one product of two distinct lower bits. Fit each ANF term by consensus over probes, invert bit by bit from LSB.

*Answer:* `JJTH9P38YXF6SBRJZFTPU57SH4U9BQVJ`

### Record 10 — *Erased Stripes* + *Stripe Morgue*
**Erased Stripes:** RAID-6-style: lanes 0–5 data, lane 6 XOR parity, one shard lost per stripe — the lost ones were all parity shards, so concatenating data lanes suffices. Trim to 491, SHA verified.

*Answer:* `65ZZBYWBLIP5CAA7DYVLWGLS3NDUEJMVA3IYQD3ZXJL4T4PF`

**Stripe Morgue:** per group, a degree-7 polynomial over a prime field evaluated at shard coordinates; one coordinate missing and two surviving shards corrupted in every column. Interpolate with RANSAC (drop each pair of points, test the rest), rebuild 8×20-byte coefficient rows, parse 160-byte frames `[idx][len=140][chars][CRC32][zero pad]`.

*Answer (1280 chars + bad shard list):*
```
8R7G57AKSYCJ9RANR3EVLDT933CY6FCAA5NG7VH47SW5TRMWF6WKJPHFK7HJKAVNYTD3BESTB6JUTV3BG9LQL67XHCCBDUFKGH6TVWQFGDYS96H65SP8XCQD7CLEWQRXAN9H2QJQXEBXUWDN393C52AVM4YD3Q7PDUXRX4Y7Q55JR2XLWFD3VGBQ7YMQ9R846X96E572XEC4F7QTC997H7DDTX92WNUDVY575Y2NRV2MSUR7METX4RVDL3N6JWBE9LCM3U5H5AKEV7J6HPLCKCD2JAZFF9SS54ERSWDYHRZCQKL2U49V2YGVRCZPHLRR9EXMR5WMGUC3PNZAPWVXTYHM5QJZ3UXFPHNBN56DSBKW6WSGG4QJAGEC9YH5SWY3SBFUMRMX54T7GUTPJNV3YPM8ZVQDPHJLDSWXN66LLAWRBNYLVXP535A89Q8PMAJC5A6MPXGQJHCTVL6D72E9FWVPDENRQ5T2JEC599CKA35ZAFMF5KVD5UYB58J592XU45DM5GZHVTN7QGNY78648BM4CLHPHVGRQSTLUQCBVGPU292J6B9QYKYJQS3P4TULF7XBT6S82WCVMCY4QVEKE88J29ZNEJ63Z9NNF82NQWW8XLR88KS6XKYKEU3V8D9MHZYBWJDXP6SFBMDSZVJVZ7QCKQCH9Y6GZ3Q3ECZB8RHGBHXLZW2JN2KGK6GKANMVZF7CKQ2Y55SZ3WX4JVEN86SJMY36P2AYWZEFTXV2LVTL8G2R9ZYAHXSU35FG32F6X5QAJ7WSTVHQYS4VPS9H3LDW6CRHCKRXS62YE4M6U99Q89PU8TBJTDLXKGBDUP4S7T6DXCBY4AVGM4WKHGHSK225ENGZE5JMJNUZYWE85JK9RGNNZ2D452DADX85S2HS3WGS2ULNKNFP47HUHHWWKBG8V2PLQ2RKVQFKQFTTMS6Y8Z5MQS8UTWM6QPB2XK7QNDZJAJLDQH89N4H5KHLJ4QFY43NXVYB428HF4V6Q3H66UQD7FMT34HRM8UCL5329CL5TRRRHRLZTB7U44UDMTCZP5TTRTH5LR4WUZUMAAQ2EZSBVG2H89S6M54K6WXJSLENVYCYY7QXW27HR749LGED47G4QEUSQ|3LJU7VSFZ,6UNQBEZ73,9NUF3G9C2,A4TWZSKRJ,AHZBUPXS9,AQJSU52C5,C85HQA2JR,DAPHHWYY2,GKMLV7Z53,KG7KJEUKY,R3YMRTT2Y,RER5US2AH,SH2JXPWU8,UK8TD5C5P,VCE6AY2FP,VGQ9GP5BX
```

### Record 11 — *Circular Multiplication* + *Spectrum Card*
**Circular Multiplication:** unknown invertible 17-point circular convolution kernel over F257 applied to every observation. Deconvolve: FFT-free, invert the circulant via polynomial extension mod `x^17 − 1`.

*Answer:* `ETQPL58UAXFMVVCQL8BLK2LDQ6ZCWKA8`

**Spectrum Card:** dual-tone terminal; training recording gives the 32 symbol → (low, high) codebook; a common clock factor scales all nominal frequencies and stretches durations; main recording alternates short/long symbols. Decode 64 symbols + CRC, then report the codebook in nominal Hz.

*Answer:*
```
US5SCZAJN5YGB7CAVMHRTW9KCYWXDML6FQEFZGL6YT2M39MMUDJFJTY836DDF2N6|675/1950,525/2025,375/1950,900/1350,675/1350,900/1875,900/2025,375/1275,525/1800,525/1350,375/1875,525/1950,675/2025,900/2100,900/1575,675/1275,675/1800,525/2100,375/1800,675/1575,675/1875,375/2025,900/1950,375/2100,525/1875,525/1275,900/1275,375/1350,375/1575,675/2100,900/1800,525/1575
```

### Record 12 — *Calibration Film* + *Numbered Shares*
**Calibration Film:** a PPM film where the red channel encodes 4-bit symbols as one of 16 prototype values (learned from calibration triples with ±1 noise); each row cyclically shifted left. Undo shifts, read high-nibble-first, trim to 491, SHA verified.

*Answer:* `2VGK7RHXL4UC4PPSWXZ6OP3EAXZBFYWXN3AFK4YE6HXT5N77`

**Numbered Shares:** shares from `x² + 17x + 9` and `x² + 3x (mod p)`, plus a degree-11 polynomial with 9 altered observations among x ∈ [1, 100]. RANSAC over 12-point subsets, then coefficients constant-first.

*Answer:* `19410,26370,30770,30530,40553,14075,24735,17141,13671,37879,45891,47113`

### Record 13 — *Column Cipher* + *Scarred Inscription*
**Column Cipher:** each 7-symbol block is substituted by an unknown bijection on a 32-symbol alphabet, then permuted by a fixed positional permutation. Recover both from `probes`; the `length` field (32) overrides the 35 decoded chars — the trailing `AAA` are padding.

*Answer:* `2X4BU3MS66CYS47B5MCEVC43TGAGRPDF`

*Answer (Scarred Inscription, 12 × 23 chars):*
```
QKZUEDUB9ASAHYGQ8K7MZ5CEKDTMP6656E8Y8JLMMCDTC439Y85B93JZ6DCZC8FRGLYAU4N3QXFHYFTVK5N2EX8EQWLT3P4UV5DPYVRKK6M2ZTVXZ8D3LVS6DSPE4A6KRSUXLJFBMGGGGZ8CTTQ9QRZR43SNZ3Q3P437U5MELZ9LVC935XZZNP8EJ3A2BBW6LHWHA5CMRFXL276A9ALAWDHVBQALXZLH5Y7ELHELCDR3SDYGDT8MYHRPAB7R57D3Z2BV8HCV5ZH4AKAHVELD
```

### Record 14 — *Transposed Bitplanes*
Exporter permutes the 8 bits of each byte and XORs a polarity mask; each exported bit plane is RLE-encoded (`bit:u8, count:u32le`). Consensus over noisy calibration samples gives perm + polarity; rebuild, trim to 491, SHA verified.

*Answer:* `OHUZRGTMAO366ZCOI2AGV7YKCBMC4BGWJOPWTQC4TK5L5YJJ`

### Record 15 — *Rotated Bit Bus* + *Chirp Alphabet*
**Rotated Bit Bus:** bit permutation + XOR mask on 32-bit cells; 9 probes each with one wrong bit. Solve bit-by-bit by majority, apply to target cells, read little-endian ASCII.

*Answer:* `XT2GE9LHLKDD25X5AQLSH5FLF8XQ82AD6V83WTQ3D34GMEYPUHQLRBUQLM9J`

**Chirp Alphabet:** bijection from 32 symbols to chirp slopes in [−16, 16]; each symbol has 79–97 samples with phase reset; instantaneous frequency starts at bin 14. Measure slope by least-squares on the unwrapped phase, learn the map from the pilot, then segment the recording by amplitude.

*Answer:* `Y5CNSJ2NZTNRA7XK9Q4KSWGLTEP9JHWA`

### Record 16 — *Parity Cathedral: Twin Choirs* + *Textile Codec*
**Parity Cathedral:** two degree-7 polynomials over F65537 evaluated at 40 x-values; 4 erasures, 9 replaced pairs. RANSAC over 8-point subsets, requiring both fits to have exact degree 7 and different leading coefficients.

*Answer:* `21942,2243,10547,44413,62251,55208,44664,30466|58000,11873,5460,41232,50763,11258,19008,3265|3895,4268,6393,6874,8844,20629,20772,25643,29190`

**Textile Codec:** BWT with lost primary index + MTF with unknown initial table + RLE runs. Witness majority vote gives the initial MTF table; brute-force the primary index until the block CRC32 matches. Of 56 files only 16 decode to CRC-valid `NN|` + 66-char chunks; chain validated via previous-CRC low bytes, terminal CRC and archive SHA-256.

*Answer (1056 chars):*
```
9XHWYUVSYFVAE557DZ4ZCEWBPZWYXWS6PGBN3MDDAATTMU8YWN66VRWJGWT6NELVUXERU4UQVTXJB23GUQXJT936HED2BECYPLF2C8XY2WZUEF6UUJN4WWMCPEF8VEDYBE2RTMECX3YGTE5YJYKZQDCSKUUGHR28MMVWH2DH3N5L23CE9S92RAPEEFVFYTAZBYUHGLG5MCMG5XPUZ73NU7TADG9UXD8ACLXP47BMYWBX9LJE8W4DCEW8SFKVXFF3MHVP4MABXF96UBKM8V7C7X8RW9APMR7HXPHH66C4LCQ6WT4VLDZA4LNKJGWX8RWBSUQ657UEV3MCG9SXXS2QSMTJ2XGY5Q4VHRZ532N34PYVDF2YT9PBNLS82KLWAXCCTFENNL8ZM528L6XTYF8M5WBJG9K94VELA6JUC
```
(The first 420 characters are shown; the full 1056-character string is kept in the solve workspace as `ans32.txt`.)

---

## 5. Record 17 — the flag

With record 16's two answers joined by `\n` as the key, the 46-byte final record decrypts to 38 bytes of UTF-8:

```
BYPASS_CTF{7h3_57471c_l34rn3d_70_51n9}
```

"the static learned to sing".

---

## 6. Traps and takeaways

* **Trust the file size over the header.** A 5 MB "WAV" whose `data` chunk is 127 KB has everything else in custom RIFF chunks — walk the chunk list manually.
* **Correlation is not always the right metric.** QAM templates are collinear; WALSH needs popcount parity. SSE against the amplitude-scaled template resolved both.
* **Clock skew is a rational factor.** 8200 Hz captured in an 8000 Hz file means frequencies scale by 40/41 and durations by 41/40 — measure from a pilot rather than guessing.
* **Common-mode vs differential.** Subtracting the stereo channels removed decoys exactly; no notch filtering needed.
* **Interleaving orientation matters.** Hamming(7,4) codewords were matrix *columns*; reading rows-major is the only way the syndrome correction works.
* **"previous" means the immediately preceding record only.** Using the cumulative answer list fails zlib inflation — the lockstep chain is the oracle.
* **Canonical answers are byte-exact keys.** Off-by-one details (the `length` field over the decoded text in Column Cipher, the `NN|` prefix stripped in Textile Codec, padding dropped in Reordered Alphabet) only surface when the next record refuses to decrypt.
* **Robust fitting is the house style.** Consensus/majority, RANSAC (GF(2), GF(257), GF(65537)), MILP, Viterbi, exact `Fraction` arithmetic — all recurs across the 32 mini-puzzles.
* **Self-validating chain.** Every answer was confirmed by its own CRC/SHA *and* by the next record decrypting, so the final flag is certain.

---

## Appendix — core solver snippets

### Outer layer (unmix + demodulate)

```python
import json, struct, zlib, hmac, hashlib, numpy as np

data = open('Firefly_Radio_Silence.wav', 'rb').read()
# ... walk RIFF chunks: fmt, data, bCFG (JSON), bDAT (ciphertext)
cfg = json.loads(bcfg)
pcm = np.frombuffer(cal, '<i2').reshape(-1, 2).astype(float)
A = np.rint(np.linalg.lstsq(cal_tone[:, None, None], pcm, rcond=None)[0]).astype(int)
src = (4*pcm[:, 0] + 2*pcm[:, 1]) / 14            # M^-1 row for source

PAR = [0,1,1,0,1,0,0,1,1,0,0,1,0,1,1,0]
def template(mode, k, n): ...                      # as in section 1.2
for burst in bursts:                               # each with its mode + affine label_map
    seg = src[burst.start:burst.start+burst.n]
    k = min(range(16), key=lambda k: ((seg - 1600*template(burst.mode, k, burst.n))**2).sum())
    nibbles.append((burst.a*k + burst.b) % 16)
token = bytes(nibbles).hex()

key = bytes.fromhex(token)
ks = b''.join(hmac.new(key, struct.pack('>I', i), hashlib.sha256).digest()
              for i in range((len(bdat)+31)//32))
inner_wav = zlib.decompress(bytes(a ^ b for a, b in zip(bdat, ks)))
```

### nARC extract + chain decrypt

```python
nib = np.frombuffer(narc, '<u1') & 0x0F              # one nibble per byte
stream = nib.astype(np.uint8).tobytes()
recs, p = [], 0
for _ in range(17):
    n = struct.unpack_from('<I', stream, p)[0]; p += 4
    recs.append(stream[p:p+n]); p += n

prev = 'DISPATCH-6BF8878E29E77858F898C3F0A5BF922B5544684FA871AB5C'
for seq, ct in enumerate(recs, 1):
    ks = hashlib.shake_256(b'QB' + struct.pack('>I', seq) + prev.encode()).digest(len(ct))
    pt = zlib.decompress(bytes(a ^ b for a, b in zip(ct, ks)))
    assert pt[:4] == b'NRC4'
    # parse [u32le len][JSON] sub-records -> "record", "specification", "observations"
    # solve, then: prev = "\n".join(this record's canonical answers)
```

---

**Flag:** `BYPASS_CTF{7h3_57471c_l34rn3d_70_51n9}`
