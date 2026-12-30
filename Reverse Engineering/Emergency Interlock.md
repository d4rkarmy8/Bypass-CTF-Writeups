# Emergency Interlock

**Flag:** `BYPASS_CTF{0n3_m0r3_h34r78347}`

**Challenge files:** `Emergency_Interlock.vcd` (472,529 bytes)
**Category:** Hardware / forensics / reverse engineering (multi-stage)
**Format:** `BYPASS_CTF{...}`

---

## 0. Overview

`Emergency_Interlock.vcd` is a Value Change Dump from a fictional "recorder" module. Its header carries two `$comment` blocks:

* **`CONTROL4`** — JSON that describes a 10-module differential serial link: which clock edge to sample per module, the training words, the framing, and how to turn the per-module bytes into a **token**.
* **`NOTES4`** — base64 UTF-8 JSON: a **"sealed field notes"** notebook of **21 pages**, each page encrypted with a key derived from the previous page's canonical answer.

So there are two layers:

1. **Layer 1 — the VCD**: decode the waveforms per the `CONTROL4` rules → 90-byte **native token** (180 hex chars).
2. **Layer 2 — the notebook**: decrypt page 1 with the token, then solve pages 1→20; each exact *canonical answer* string unlocks the next page. Page 21's plaintext is the literal flag.

Every notebook page is SHA-256-checked against its sealed record, so each answer is self-verifying: if the next page decrypts, the answer was byte-exact.

---

## 1. Layer 1 — decoding the VCD

### 1.1 Signals

```verilog
$scope module recorder $end
$var wire 1 ! clk    $end
$var wire 1 " valid  $end
$var wire 1 # reset  $end
$var wire 1 $ cal    $end
$var wire 4 % module $end
$var wire 1 & line   $end
$upscope $end
```

### 1.2 The `CONTROL4` rulebook (abridged)

> **sampling:** Read only specified clock edge for each module. `reset=1` opens a new word and sets the transmitted line to its start level; `valid=1` and `reset=0` captures bit. Calibration flag distinguishes three known training words from data. Ignore all other edge values.
>
> **wire:** Each word has eight data bits and one even parity bit. For each module data bits use either LSB-first or MSB-first; differential physical line toggles iff logical bit equals an unknown fixed 0 or 1. Use reset line state as the starting value. Infer order and transition convention from known training words.
>
> **modules:** 10 modules; `sampling_edge` falling for modules 0,1,6,7,9 and rising for 2,3,4,5,8; `training_bytes: [150, 59, 208]`; `data_words: 9`.
>
> **token:** Concatenate data bytes by module and word order, lowercase hex.
>
> **notebook:** NOTES4 comment is base64 UTF-8 JSON.

### 1.3 Parser

Group value changes by timestamp (a timestamp's changes are all applied before evaluating the clock edge), then look at clock transitions:

```python
import json, collections

lines = open('Emergency_Interlock.vcd', encoding='utf-8', errors='replace').read().splitlines()
i = next(k for k, l in enumerate(lines) if l.startswith('$enddefinitions')) + 1

cur = {'!': '0', '"': '0', '#': '0', '$': '0', '%': '0000', '&': '0'}
ts = collections.OrderedDict(); t = None
for ln in lines[i:]:
    ln = ln.strip()
    if not ln or ln.startswith('$'):
        continue
    if ln[0] == '#':
        t = int(ln[1:]); continue
    ts.setdefault(t, []).append(ln)

edges = []                      # (time, edge, valid, reset, cal, module, line)
for t, changes in ts.items():
    old = cur['!']
    for c in changes:
        if c[0] in 'bB':
            val, ident = c[1:].split(); cur[ident] = val
        else:
            cur[c[1:]] = c[0]
    if cur['!'] != old:
        edges.append((t, 'rise' if cur['!'] == '1' else 'fall',
                      int(cur['"']), int(cur['#']), int(cur['$']),
                      int(cur['%'], 2), int(cur['&'])))
```

Per module (only the module's sampling edge counts) there are exactly **120 events**: 12 words × (1 reset + 9 captured bits), with `cal=1` on the three training words. Words are formed as:

* `reset=1` → start a word, remember the current `line` as the baseline;
* `valid=1, reset=0` → append the current `line` state (9 bits total).

### 1.4 Inferring each module's wire convention

The 9 captured physical states are turned into **toggle bits** relative to the previous state (starting from the reset baseline). Each module has its own pair `(invert, order)`:

* `invert` — toggle means logical 1 (`inv=0`) or toggle means logical 0 (`inv=1`);
* `order` — data bits MSB-first or LSB-first; the 9th bit is an **even parity** bit.

Testing all four conventions against the three training words `[150, 59, 208]` fixes each module uniquely:

| module | sampling edge | invert | bit order | data bytes (hex) |
|---:|:---:|:---:|:---|:---|
| 0 | falling | 0 | MSB-first | `8a86e5f0e8dbc68f67` |
| 1 | falling | 0 | LSB-first | `321a9c75e0a7d636cb` |
| 2 | rising  | 1 | MSB-first | `ba9e551f7ba983b4be` |
| 3 | rising  | 1 | LSB-first | `dbac2432f2e079937f` |
| 4 | rising  | 0 | MSB-first | `7bf5bc6a5446e27e2c` |
| 5 | rising  | 1 | LSB-first | `d2c9b243fa22a81970` |
| 6 | falling | 0 | LSB-first | `3a5b2b3ac7739504d7` |
| 7 | falling | 0 | MSB-first | `552f9927711cbebc9e` |
| 8 | rising  | 1 | MSB-first | `7acd6c032737199ee0` |
| 9 | falling | 0 | MSB-first | `82a07f9d525275b068` |

Parity checks out on all 12 words per module (including data words), which double-confirms the conventions.

### 1.5 Token

Concatenating the 9 data bytes of modules 0→9:

```
8a86e5f0e8dbc68f67321a9c75e0a7d636cbba9e551f7ba983b4bedbac2432f2e079937f7bf5bc6a5446e27e2cd2c9b243fa22a819703a5b2b3ac7739504d7552f9927711cbebc9e7acd6c032737199ee082a07f9d525275b068
```

(90 bytes → 180 lowercase hex characters — this is the **previous_answer** for page 1.)

---

## 2. Layer 2 — the NOTES4 sealed notebook

`base64.b64decode(NOTES4 comment)` gives:

```json
{"format":"sealed field notes",
 "salt":"bfcc0e709d001a029210717338ca660e",
 "rule":"For record n (1-based), key=SHA256(UTF-8 previous_answer || salt bytes). HMAC-SHA256(key, uint16be(n) || uint32be(counter)) beginning counter 0, concatenate and XOR base64-decoded body; zlib inflate, check SHA256. First previous_answer is the recovered native token; later previous_answer is exact canonical answer string from preceding note, no trailing newline. Last plaintext is literal flag.",
 "pages":[{"number":1,"body":"<base64>","sha256":"..."}, ... 21 pages ...]}
```

Decryption for page `n`:

```python
import json, base64, hashlib, hmac, zlib

nb = json.load(open('emergency_notes4.json'))
salt = bytes.fromhex(nb['salt'])

def decrypt(n, prev):
    page = nb['pages'][n - 1]
    key = hashlib.sha256(prev.encode('utf-8') + salt).digest()
    body = base64.b64decode(page['body'])
    ks = b''; ctr = 0
    while len(ks) < len(body):
        ks += hmac.new(key, n.to_bytes(2, 'big') + ctr.to_bytes(4, 'big'),
                       hashlib.sha256).digest()
        ctr += 1
    pt = zlib.decompress(bytes(a ^ b for a, b in zip(body, ks)))
    assert hashlib.sha256(pt).hexdigest() == page['sha256']
    return pt
```

`prev` starts as the 180-hex token, then becomes the exact canonical answer of the previous page (no newline). Each page's JSON is `{"note": n, "description": "...", "evidence": [...]}` and specifies its own canonical answer format.

---

## 3. The 21 puzzles

### Page 1 — Robust affine instruments (two models, one genuine)

Two instruments share an 8-feature affine model `c0 + Σ c_j x_j` (9 integer coefficients in `[-27,27]`). Instrument A has 48 exact rows, 25 of which come from a *coherent alternate* model ("never assume the majority model of A is genuine"). Instrument B (110 rows) stores an unknown permutation of the features and reports `floor((gain·model(x)+bias)/quantum)·quantum` with `quantum=11`, gain ∈ `{2,3,4,5}`, bias ∈ `[-65,65]`. Of 16 feature-calibration pairs 3 are corrupted; of 56 gain-calibration readings 5 are corrupted. A must reject 25 rows, B must reject 37 rows.

* **Permutation**: for each B slot, the canonical index equals `canonical[j]` in 13+ of 16 pairs → `[6,3,4,0,7,2,5,1]`.
* **Gain/bias**: brute force `(gain,bias)` over the options/bounds → unique `(3, -10)` with 51/56 readings consistent.
* **Two models of A**: RANSAC over 9-row subsets finds exactly two exact affine fits:
  * 23 inliers: `(16,-22,23,-24,5,13,-2,24,-7)`
  * 25 inliers: `(-25,-7,14,-4,-17,-23,-26,20,22)`
* **Which is genuine**: apply each through the B permutation + quantiser. The 23-inlier model matches **73/110** B rows, the 25-inlier alternate matches only **37/110** → the minority 23-row model is genuine. Rejected IDs = the 25 A rows + 37 B rows (62 IDs).

**Answer** (359 chars):
```
16,-22,23,-24,5,13,-2,24,-7|6,3,4,0,7,2,5,1|3,-10|A002,A004,A006,A007,A009,A011,A014,A015,A018,A019,A022,A023,A024,A026,A029,A030,A031,A034,A035,A036,A037,A038,A040,A043,A046,B001,B011,B012,B013,B017,B020,B022,B023,B028,B031,B032,B034,B036,B040,B044,B046,B051,B052,B056,B057,B059,B061,B064,B068,B069,B072,B074,B077,B082,B088,B091,B094,B099,B101,B104,B105,B106
```

### Page 2 — Labyrinth (state-space shortest path)

17×19 grid. `a,b,c` keys (single-use), doors `A,B,C` (consume matching key, stay open), switches `1..4` toggle a bit on every entry, `!` needs all four switch bits, `%` needs switches 1 & 3 set, `?` needs arrival time mod 5 ∈ {0,1}, `~` costs 3 to enter (everything else 1), `W` waits (cost 1, no tile effect). `X` needs all keys picked, all doors open and all switches set. Minimise time (limit 148); tie-break lexicographically over `D,L,R,U,W`.

Dijkstra over `(pos, picked_keys, open_doors, switch_bits, t mod 5)`, then a greedy lexicographic reconstruction using reverse distances. Minimum time **124**:

**Answer** (106 chars):
```
124|UUULLULUURRDRRDRRURRRDRDRRLLULLDLDDRDLDDDDRDDDLLLLDLLLLULLUUUULUUUDDDRDDDDRRDRRRUUUULUUUURUUULLULUURRR
```

### Page 3 — Canonical Huffman with lane-interleaved burst repair

32 symbols with 4 erased code lengths (multiset `[4,5,6,8]` for `Y,4,R,T`). Canonical assignment sorted by (length, ASCII). The MSB-first bitstream was split into 4 lanes by position mod 4 and concatenated. Two contiguous bursts of flipped bits lie inside windows `[39,57)` and `[258,276)`, each of length 2/3/4. Plaintext length 86, CRC32 given.

Brute force 24 length assignments × every legal burst (start,length) pair in both windows; deinterleave, Huffman-decode, check length + CRC. Unique hit:

* missing lengths: `4:4, R:6, T:8, Y:5`
* bursts: `54:2` and `261:4`
* plaintext: `SKH94PK2FDJHY4JW2AT4EKFRFGUBLPDUKSE68ALZSV7BFTJK8P6JCNASRRBW7KP3UGH6D7A5AKC53WVZUM3UPN`

**Answer** (113 chars):
```
SKH94PK2FDJHY4JW2AT4EKFRFGUBLPDUKSE68ALZSV7BFTJK8P6JCNASRRBW7KP3UGH6D7A5AKC53WVZUM3UPN|54:2,261:4|4:4,R:6,T:8,Y:5
```

### Page 4 — Reversible VM (20 registers, 7 opcodes, export permutation)

20 byte registers; 7 numeric opcodes are a bijection to `XOR, ADD, ROL, SWAP, MIX (r[a]+=r[b]), MUL (× (b|1)), XORMIX`. The terminal state is exported through an unknown register permutation. 120 calibration traces give canonical `before`, a few instructions, and `exported_after`.

* Brute force all 7! opcode assignments; for each, compute per-slot candidate indices (final register values equal to the exported byte, intersected over all traces). Only one assignment survives, with **20/20 singleton** slots:
  `34:ADD, 166:ROL, 171:MIX, 190:SWAP, 205:XORMIX, 221:MUL, 244:XOR`, export order `[10,3,15,2,0,1,12,5,9,17,14,18,8,13,4,7,16,19,6,11]`.
* Un-permute `exported_terminal` and run the 2600-instruction program **backwards** (each op is invertible: sub for add, rotate-right for rotate-left, multiply by `(b|1)^{-1} mod 256`, etc.) → initial state `bc1936bca06800b61bf56806115262016d750a0a` (forward replay reproduces the terminal).

**Answer** (149 chars):
```
bc1936bca06800b61bf56806115262016d750a0a|10,3,15,2,0,1,12,5,9,17,14,18,8,13,4,7,16,19,6,11|34:ADD,166:ROL,171:MIX,190:SWAP,205:XORMIX,221:MUL,244:XOR
```

### Page 5 — Mealy machine from compound traces with corrupted second outputs

11 states (`Q00..Q10`), 4 inputs (`A..D`), byte outputs. 704 traces (64 per start state; inputs of length 3–5) give `start, inputs, outputs, end`. *"Some second emitted bytes are wrong; all first emissions are trusted"*: duplicate `(start, inputs)` traces differ only at **output index 1**.

* First emissions are fully consistent → complete output table `O[state][input]`; the 11 four-output signatures are distinct.
* For each `(state, first-input)` the next state is found by scoring candidate states against the 16 second outputs: the true next state matches **12/16**, everything else 0 → 4 corrupted second outputs per transition. Full-trace simulation then confirms: 0 wrong end states, 0 wrong non-second outputs, and 176/704 second-output mismatches (= 44 × 4).
* Decoding the recording: at each state, the output byte uniquely determines the input symbol (outputs within a state are distinct) → 220-symbol input stream; final state and CRC32 both check out.

Serialise the transition table as newline-separated `state,input,output,nextstate` (state ascending, input alphabet order, no trailing newline); SHA-256 it.

**Answer** (285 chars):
```
CDAAABCCDBADCBBCADBCBCBCAADBADABBAADBCABABCABDDABDCCBDBDAABCACDBDDCCDABCAAADBDDCADCBADBAABBDDCBCCCDBACDAAADDCDAAADACACAAABBDADBDADDACBBBDDADADBCDADBCABBCAAAAADCDACBBDCBBAABBABDCBCCABCCACABBCDAABDACAABDADCBDBCBDDCABABDCBC|d429897de4ea948977f8e4e43994e14c008db966aabddcbc405ef140c0ff837c
```

### Page 6 — FIR filter calibration + rotated capture

9-tap FIR, newest-first stimuli, unknown constant bias, newest coefficient = 1, coefficients in `[-3,3]`, bias in `[-50,50]`. Of 41 calibration trials, 9 readings were replaced.

* RANSAC on 9-row subsets → coeffs (newest-first) `[1,3,3,-1,1,-1,3,-2,1]`, bias `-36`, **32/41** inliers (exactly 41−9).
* Capture: 96-output recording, circularly rotated; history (oldest first) `[36,35,50,95,116,36,74,55]` precedes the message. Inverting causally `s_t = y_t − bias − Σ_{i=1..8} c_i s_{t−i}` from the history, **rotation 25** is the only shift where all 96 decoded values are printable, and CRC32 of the 96-char message matches.
* (Watch the indexing: the history occupies list indices 0..7, so step `k` uses `s[8+k−i]`.)

**Answer** (121 chars):
```
ACR6XY2HKDUHEAMNGES7TGDNL5JPGE69XJXK7X9W3R4UHY58XCLZ5NKJZM8GAFBTXFD5Y3X3FTTM8XFLCLDU3NR42GY2PZKB|1,3,3,-1,1,-1,3,-2,1,-36
```

### Page 7 — Reversible 1D binary cellular automaton (two rows)

Width-47 circular rows `(A,B) → (B, A xor F(B))`, where `F` is the radius-one elementary rule with neighbourhood index `4·left + 2·centre + right`, bit 0 leftmost. Exported rows are cyclically rotated left by an unknown common amount. 12 calibration experiments (2–7 steps) with canonical initial pairs and exported results; main run has 3612 steps and an exported terminal pair.

* Brute force rule (256) × rotation (47) over all calibration experiments → unique: **rule 176**, **rotation 22** (integer circular left shift convention), both conventions agree on the physical rule.
* Un-rotate the exported terminal (inverse shift) and rewind 3612 steps with `(A,B) → (B xor F(A), A)`. Initial canonical rows: `A=68035687404655`, `B=8671040608436`; replay forward reproduces the exported terminal.

**Answer** (35 chars):
```
176,22,68035687404655,8671040608436
```

### Page 8 — Packed VM (16 registers, 4-byte records, per-slot XOR masks)

Physical instructions reorder logical `opcode,a,b,c` and XOR a fixed per-slot mask; 4 of 32 assembler fixtures have one false byte.

* Majority over fixture rows finds the unique serialisation order **`a, opcode, b`** with masks (in serialised byte order) **`85, 176, 82`** — 153/160 bytes match (7 faults exactly).
* Unpack: `a = p0^85`, `op = p1^176`, `b = p2^82`. Brute force 7! opcode map against 100 compound traces → `105:MUL, 146:MIX, 151:XORMIX, 197:ADD, 199:XOR, 206:SWAP, 227:ROL`; export order `[0,5,4,12,14,15,8,7,2,13,9,6,10,3,11,1]` (16/16 singleton slots).
* Invert the 3200-instruction `program.bin` (9600 bytes) from the terminal → initial `cf1c580bb5dbf97f79618a1c3d815de8`.

**Answer** (146 chars):
```
cf1c580bb5dbf97f79618a1c3d815de8|1,0,2|85,176,82|0,5,4,12,14,15,8,7,2,13,9,6,10,3,11,1|105:MUL,146:MIX,151:XORMIX,197:ADD,199:XOR,206:SWAP,227:ROL
```

### Page 9 — 6×6 detector grid from projections (7 replaced readings)

Cells are integers 0..3; row and column totals are trusted; 60 projections each give a signed row-major ±1/0 mask and its dot-product reading, 7 of which were replaced.

Modelled as a MILP: integer `x_i ∈ [0,3]`, row/col equalities, binary `z_j` with big-M `|mask·x − reading| ≤ M·z_j`, minimise `Σ z_j`. HiGHS returns optimum **7** violations:

* grid `000110221323300321231220031102202033`
* damaged IDs `H10,H24,H27,H30,H35,H41,H45`

**Answer** (64 chars):
```
000110221323300321231220031102202033|H10,H24,H27,H30,H35,H41,H45
```

### Page 10 — 13×13 binary image from parity equations

169 cells, 63 missing, 106 known; 104 parity (XOR) observations over subsets of cells, all trusted. The GF(2) system has rank 63 = number of unknowns → unique solution (Gaussian elimination with bitmask rows). CRC32 of the 169 ASCII `0/1` digits matches the given checksum `3590537904`.

**Answer** (169 chars):
```
1101000101010000000011101100100101100100011110001000101000011110111101100101101111101011000010100111010001010011100001011011000011000100101011000111110000000101010000000
```

### Page 11 — Degree-2 Boolean permutation with noisy samples

An 8-bit bijection whose 8 output bits are Boolean functions of algebraic degree ≤ 2 (constant + 8 linear + 28 cross terms = **37 ANF coefficients per output bit**). 195 input/output samples, some carrying one wrong output bit; 80-byte ciphertext + CRC32.

* Per output bit, RANSAC over 37-row subsets solves the ANF coefficients over GF(2); best inlier scores: 192, 190, 193, 188, 194, 190, 187, 192 of 195. Every mismatching sample mismatches in exactly **one** bit (34 corrupted samples, max 1 per sample).
* The recovered map is a genuine permutation (256 distinct outputs). Invert it on the ciphertext → plaintext, CRC matches.

**Answer** (593 chars = 48-char message `|` 512 hex chars of `perm[0..255]`):
```
UMVJYY6BMUTSX992EX88YJN2UM952FGXP6KKFVG6TKZXMG3MKHHTJVY3WS9A288BZM3BU45DYAZCSJPH|c4c0ccc8d4d0dcd8e4e9fdf0f4f9ede0c6c28e8ad6d29e9aa6abfff2b6bbefe284808c8894909c98b4b9ada0a4a9bdb09692deda8682cecae6ebbfb2f6fbafa2c5c1cfcbd5d1dfdba5a8beb3b5b8aea3c7c38d89d7d39d99e7eabcb1f7faaca185818f8b95919f9bf5f8eee3e5e8fef39793ddd98783cdc9a7aafcf1b7baece144684d6154785d7164417c5974516c49466a0f23567a1f3326037e5b36136e4b04280d2114381d3134112c0924013c19163a5f73062a4f6366433e1b76532e0b173b1c30072b0c2077526d4867427d5815395e7205294e6235106f4a25007f5a577b5c70476b4c6027023d1837122d0845690e2255791e3275502f0a65403f1a
```

### Page 12 — Rational function over F65537 with 12 altered outputs

`y = N(x)/D(x)`, `deg N = 5` (6 coefficients), monic `deg D = 4` (5 coefficients), 45 points, 12 outputs altered.

Each row gives a linear equation in the 10 unknown coefficients mod p:
`Σ n_i x^i − y·(Σ_{j=0..3} d_j x^j) = y·x^4`. RANSAC on 10-row subsets → **33/45** inliers (exactly 45−12):

* numerator (constant first): `19534,60311,41927,20569,6427,58425`
* denominator: `15147,48195,22523,46181,1`
* corrupted x: `3167,7004,7434,16141,17020,18201,18290,21203,22678,26277,31266,64539`

**Answer** (129 chars):
```
19534,60311,41927,20569,6427,58425|15147,48195,22523,46181,1|3167,7004,7434,16141,17020,18201,18290,21203,22678,26277,31266,64539
```

### Page 13 — Per-label cell update operations in F65537, rewound program

5 cells mod 65537. Each letter is an independent operation `cell[i] += a·cell[j] + b` (`i≠j`, `a≠0`). 120 probes (12 per letter, 10 labels) with 10 false probes in total; a 1200-letter program transforms the unknown initial cells into a given terminal.

* For each label: try all `(i,j)` and solve `(a,b)` from pairs of probes that change only cell `i`, scoring full agreement over all 12 probes. Best scores were 10–12/12 per label (10 faults total) and give unique `(i,j,a,b)`.
* Apply the inverse (`cell[i] −= a·cell[j]+b`) over the program in reverse → initial cells `[32252,46422,61849,44891,4124]`; forward replay = terminal, SHA-256 of the answer string matches.

**Answer** (28 chars):
```
32252,46422,61849,44891,4124
```

### Page 14 — Bit permutation ⊕ common linear parity ⊕ constant

Every output bit is `out_k = in_{σ(k)} XOR L(in) XOR c_k`, where `σ` is a permutation and `L` is one unknown common linear parity (`m·in`). 100 probes `(in, out)`, 17 probes contain a false bit. Target: twelve 32-bit words, little-endian ASCII.

* RANSAC on 10 probes: enumerate the 2⁹ relative parity bits for the sampled probes, adjust outputs by the all-ones mask, and match column patterns of probe differences (input vs output) to recover `σ` uniquely; validate across all probes → 83 probes consistent (100−17).
* `c` is the majority value of `y XOR perm(x)`; the alternative choice fails linear consistency for `m`. Solving the linear system over the 83 clean probes gives `m = 0x2c2e644b` (even parity).
* For each target word `y`: `u = y XOR c`, un-permute `u` to get `w`, then the plaintext is `w` or `~w` (test which maps back to `y`); bytes are little-endian → ASCII. SHA-256 of the 48-char message matches.

**Answer** (48 chars):
```
V7DJ54MELKR6CHQC5842F5XFXQH65QQRTNHD7AZ6QAE6ETT9
```

### Page 15 — 4-byte VM with masks, 4 ops, 16 registers

Physical 4-byte instructions reorder logical `opcode,a,b,c` and XOR fixed per-slot masks; 7 of 40 assembler rows have one false byte. Ops: `a ^= b^c`; `a += b−c mod 256`; `a = rol(a, cell[b]&7)`; `swap(a,b)`; numeric opcode map unknown. 60 traces of 3 instructions with canonical before/after; 1700-instruction program; terminal given.

* Majority over assembler rows → serialised order **`op, b, a, c`**, masks **`1, 79, 199, 155`** (153/160 bytes match = 7 faults).
* Brute force 4! opcode mappings against all traces → unique: `121:SWAP, 138:XOR3, 167:ADDSUB, 177:ROTVAR`.
* Invert 1700 instructions from the terminal (sub/add swap, rotate right by `reg[b]&7`, swap) → initial hex `d4b12819f9c22732506a67816db234eb`; forward replay matches; SHA-256 of the hex matches.

**Answer** (32 chars):
```
d4b12819f9c22732506a67816db234eb
```

### Page 16 — Quadratic polynomial over F257 with 18 false observations

Constant + 7 linear terms + cross products `x_i x_j` (no squares): 29 coefficients (constant, 7 linear, 21 pairwise in lexicographic `i<j` order). 100 probes, 18 false. The true polynomial has exactly 8 nonzero cross terms.

* RANSAC on 29-row subsets in F257: an exact fit with **82/100** inliers (exactly 100−18), with 8 nonzero cross coefficients.
* Coefficients (constant, 7 linear, 21 cross in lexicographic pair order):
  `85,18,242,240,213,196,55,188,0,0,0,127,0,0,0,150,0,0,0,82,132,0,0,0,39,133,187,141,0`

**Answer** (84 chars):
```
85,18,242,240,213,196,55,188,0,0,0,127,0,0,0,150,0,0,0,82,132,0,0,0,39,133,187,141,0
```

### Page 17 — 6-channel affine encoder with export permutation + block chaining

Modulus 31. Export permutation comes from 12 label comparisons (3 damaged): `exported[i] = canonical[π[i]]`, majority gives `π = (0,2,1,3,5,4)`. 36 calibration samples are `(stimulus, exported)` of one shared invertible affine map, 9 outputs corrupted. The capture has alphabet `ABCDEFGHIJKLMNOPQRSTUVWXYZ23456`, `initial_feedback = [6,5,29,12,26,0]`, 13 blocks × 6 exported symbols.

* De-permute the exports, then RANSAC over 7-sample subsets solving the 6×6 matrix `M` + bias `b` over F31 → **27/36** inlier samples (36−9). Bad IDs: `K03,K05,K10,K20,K23,K24,K26,K28,K29`.
* Capture chain: `y_block = M·(p + prev) + b`, `prev` = previous canonical output (or `initial_feedback` for block 0); plaintext symbols `p = M⁻¹(y_block − b) − prev`. Decoding all 13 blocks gives a 78-char plaintext, CRC32 matches.

**Answer** (114 chars):
```
SBYCZSDDMCUIZRHVIDPFGNY2UYISZJFVGAWKC3NXBQV2RLJHSV4PFAAUU2TNRTYNOAK32GXSUQC3TJ|K03,K05,K10,K20,K23,K24,K26,K28,K29
```

### Page 18 — Order-11 linear recurrence over F65537, one altered record per trace

70 traces: 11 exact seeds (oldest first) + 7 recorded post-seed values; exactly one of the 7 is altered per trace (does not affect evolution). New exact seed (`terminal_seed`), predict 32 values.

* The first post-seed value depends only on the 11 seeds → linear equation in the 11 recurrence coefficients (newest-first). RANSAC over 11 traces solves it; validation (simulate each trace from seeds; require exactly 6/7 recorded matches) passes on **70/70** traces.
* Coefficients (newest first):
  `42269,36405,42331,10103,19788,20976,25084,9489,50106,58771,19214`
* Forecast 32 values computed chronologically from `terminal_seed = [40680,4384,22747,17138,12777,2061,39535,11124,28553,41671,53662]`.

**Answer** (252 chars):
```
42269,36405,42331,10103,19788,20976,25084,9489,50106,58771,19214|46396,40865,38628,29373,51063,56926,17243,61604,10964,60853,38409,30112,15608,3519,52551,3868,28529,22052,7417,17863,19881,30349,53067,63766,23106,49027,31030,49929,15706,33687,20071,5031
```

### Page 19 — Dual-tone terminal (WAV DSP)

Two 8 kHz mono 16-bit WAVs (`training.wav`, `recording.wav`) and a card: 32 symbols mapped one-to-one to distinct tone pairs from nominal candidates 375..2250 Hz step 75; 32-symbol training stream with identical durations, nominal 640 samples/symbol; main recording alternates short/long durations (delta ∈ {52,65,78,91}), starts with sync `Z6XUGR`, then 64 symbols + 7 base-32 CRC digits; alphabet `ABCDEFGHJKLMNPQRSTUVWXYZ23456789`.

* **Clock calibration**: training is 19968 = 32 × **624** samples; `624/640 = 39/40`, frequencies scaled by `40/39`. With `df = 8000/624`, the measured FFT bins map to nominal via `nominal = bin × 12.5` exactly.
* **Codebook**: FFT of each 624-sample training segment gives two peak bins → (low, high) pair; 4 distinct lows (`375,450,750,900`) × 8 highs (`1200,1275,1500,1725,1800,1950,2025,2250`) = 32 distinct pairs, one per symbol. (Hann window, top-2 peaks separated by >3 bins.)
* **Main recording**: 439 leading zero samples, active length 51012 = **39×624 + 38×702** → alternates short 624 / long 702 (delta 78), 77 symbols total. FFT per segment (using the segment length for bin→Hz) + nearest-pair lookup: first six decode to `Z6XUGR` ✓, then the 64-symbol message and 7 CRC digits `B55KEFT`.
* **CRC check**: base-32 value of `B55KEFT` (alphabet-indexed, MSB first) = `2008322225 = 0x77b490b1 = crc32(message)` ✓.

**Answer** (352 chars):
```
Z6KFYGZ68GGQYZNSPKC6WFCLKCVZ5U676RWK99PRKN4GRZESKQPW76A3T298PFDE|450/2250,375/1725,375/1800,900/1200,900/1950,450/1725,450/1950,900/1725,750/2025,450/1275,900/2250,375/1200,450/1200,450/1500,900/1275,450/1800,750/1725,750/1200,750/1800,900/1500,900/1800,900/2025,375/1500,375/2025,750/1275,450/2025,750/1950,375/1275,375/1950,750/1500,375/2250,750/2250
```

### Page 20 — Affine bijections over F65537, rewind program

7 letters `A..G`, each an unknown affine bijection `x → a·x + b mod 65537`. 49 probes (7 per letter) are all consistent (no faults) and pin each `(a,b)`:

| letter | a | b |
|:---:|---:|---:|
| A | 20280 | 17743 |
| B | 22172 | 44098 |
| C | 53079 | 46882 |
| D | 14543 | 54703 |
| E | 21019 | 64651 |
| F | 19434 | 11420 |
| G | 21426 | 52404 |

The 80-letter program maps an unknown initial cell to terminal `59106`. Invert in reverse (`x ← a⁻¹(x − b)`):

**Answer** (5 chars):
```
34039
```

### Page 21 — the flag

Decrypting page 21 with `34039` yields 30 bytes:

```
BYPASS_CTF{0n3_m0r3_h34r78347}
```

---

## 4. Final verification

End-to-end check (VCD → token → page 1 → … → page 21), all SHA-256 checks against the sealed pages pass:

```python
# token: from VCD decoding (see §1)
prev = token
for n in range(1, 21):
    decrypt(n, prev)              # asserts sha256 == page.sha256
    prev = open(f'answer{n}.txt').read()   # exact canonical answer, no newline
flag = decrypt(21, prev).decode()
assert flag == 'BYPASS_CTF{0n3_m0r3_h34r78347}'
```

* final plaintext (30 bytes): `BYPASS_CTF{0n3_m0r3_h34r78347}`
* hex: `4259504153535f4354467b306e335f6d3072335f6833347237383334377d`
* sha256: `1f8e05d5afc54ec07da0da7306644b188d79a91c1574b3e1886d1228c7edad08`

**Flag:** `BYPASS_CTF{0n3_m0r3_h34r78347}`
