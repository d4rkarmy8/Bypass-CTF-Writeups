# Quarantine Ward Six

**Flag:** `BYPASS_CTF{7h3_d00r5_cl053d_47_d4wn}`

**Challenge file:** `Quarantine_Ward_Six_2.sqlite` (SQLite 3, 69 pages)
**Format:** `BYPASS_CTF{...}`

---

## 0. Overview

The challenge is a single SQLite database that hides a deeply nested puzzle:

1. A tamper-evident **"medical register"** (hash/CRC revision chains) that, once reconstructed, yields a **native token**.
2. That token is the first key in a **chain of 22 "sealed notes"**. Each note is an independent data-forensics puzzle; solving it produces an exact *canonical answer* string that is the decryption key for the **next** note. The last note's plaintext is the flag.

Every stage self-verifies (CRC32 / SHA-256), and each answer is additionally proven correct by the fact that the next layer decrypts cleanly.

### Database schema

```sql
CREATE TABLE commits (id TEXT, terminal TEXT);
CREATE TABLE note (key TEXT, value TEXT);
CREATE TABLE patient (id TEXT, generation INTEGER, before TEXT, after TEXT, patch TEXT, crc INTEGER);
CREATE TABLE sealed_notes (body TEXT);
```

The `note` table is the rulebook:

> **patient:** "Each id has revision records. CRC32 over UTF-8 patch text. Start hash all zero. The base patch supplies four cells; add applies signed increment to one zero-based cell. before/after hashes are SHA256 of compact ASCII JSON cell array; follow each id backwards from committed terminal and reconstruct in chain order. Older or unused branches can have good CRC."
>
> **token:** "SHA256 compact ASCII JSON array `[id, final cell array]`, sorted by id, lowercase hex."
>
> **notebook:** "sealed_notes body is JSON."

---

## 1. Layer 0 — the medical register → native token

### Mechanics (verified)

* Each `patient` row is a revision: `before` and `after` are `SHA-256(compact-JSON(cells))` where *compact* means `json.dumps(cells, separators=(',',':'))`.
* `crc` = `zlib.crc32(patch_text)` (the **exact** patch string, including any trailing whitespace).
* Patches: `["base",[a,b,c,d]]` sets the 4-cell state; `["add", idx, delta]` adds a signed delta to cell `idx`.
* Generation 0's `before` is 64 zeros.

### The trap

Each ID has **many** conflicting revisions (branches / "rewrites during the evacuation"). The `note` warns: *"Older or unused branches can have good CRC."* So CRC alone can't pick the right revision.

### Reconstruction

For every ID, take its **committed terminal** hash from `commits`, then walk **backward**: find the row whose `after == terminal`, follow `before → after` links until reaching the all-zero base. Replay the patches forward to get the final 4-cell array. All 31 IDs reconstruct cleanly to their committed terminals.

### Token

```
arr = sorted([ [id, cells] for each id ])   # sorted by id
compact = json.dumps(arr, separators=(',',':'))
token   = sha256(compact).hexdigest()
```

**Native token:** `7e4d6f02c3485cf0468c2ec8657f4e9efd3502c51119222f13454ab3791d1fbf`

---

## 2. The sealed-note cipher

`sealed_notes.body` is JSON:

```json
{ "format":"sealed field notes",
  "salt":"0eb2071544e495c4681d05a341ad3671",
  "rule":"...",
  "pages":[ {"number":1,"body":"<base64>","sha256":"..."}, ... ] }   # 22 pages
```

**Decryption rule** for page *n* (1-based):

```
key        = SHA256( UTF-8(previous_answer) || salt_bytes )     # salt as raw hex bytes
keystream  = HMAC-SHA256(key, uint16be(n) || uint32be(counter)) for counter = 0,1,2,...
plaintext  = zlib.inflate( base64_decode(body) XOR keystream )
assert sha256(plaintext) == page.sha256
```

* `previous_answer` for page 1 = the **native token**.
* For page *n>1* = the exact canonical answer string of page *n−1* (no trailing newline).
* The last page's plaintext is the literal flag.

Pages 1–21 each contain `{"note":n, "description":"...", "evidence":[...]}`. The description states the computation and the exact **canonical answer** format.

---

## 3. The 22 puzzles

Each answer below was verified by its own CRC/SHA check (where provided) **and** by the next page decrypting.

### Page 1 — Payment / clearing reconciliation
Two payment exports with different clocks. Per-terminal clock offset = the value agreeing in 5 of 6 calibration records (`trusted = raw − offset`). Deduplicate identical records. Match each merchant payment to a clearing credit on `(terminal, auth, rate, converted_amount)` where `settled_minor == round(n·minor/d)` (ties up) and corrected credit time ∈ {payment time, +1}; within a group, match by payment order vs corrected-credit order. Payment debits source by `minor`, credits destination by converted amount; each refund reverses `minor` to source and debits destination by the separately-rounded converted refund. Compare computed closings to reported → **exactly 11** mismatches.
*Answer:* `AC000:-7703,AC021:851,AC029:40812,AC042:-10571,AC043:-65927,AC046:-84328,AC058:-62566,AC062:52714,AC088:83666,AC089:93396,AC107:76676`

### Page 2 — Dual-media journal blockchain
Payloads split across "amber" (chars 0–17) and "obsidian" (chars 18–35). Per-medium constant clock offset (12 of 15 calibration agree). Pair fragments to a header when each corrected timestamp is within ±2 of the header time and `SHA256("id|seq|time|payload|parent") == header.digest`. Walk the parent chain from the trusted terminal digest back to genesis → 42 records, sequences 0–41.
*Answer:* 42 IDs + `|` + SHA-256 of the 42 concatenated payloads.

### Page 3 — Textile codec (BWT + MTF + RLE)
56 damaged replicas of 16 blocks. Build the initial MTF table (95 printable ASCII) from witness majority votes. File = `CRC32(u32) ‖ size(u16) ‖ prevCRClow(u8) ‖ runstream`. Runstream = `(count, index)` byte pairs (count≠0). Inverse-MTF → BWT output; brute-force the lost primary index and keep the decode whose CRC32 matches. Each genuine plaintext = `NN|` + 66 chars; chain checked via per-block previous-CRC low byte and terminal CRC.
*Answer:* the 16 × 66-char messages concatenated.

### Page 4 — Prefix-free lexicon inference
32 symbols, each a 2–4 letter prefix-free codeword; examples concatenate 3 symbols with no boundaries. Each codeword = (longest common prefix of all examples where the symbol is first) ∩ (longest common suffix where it is last), trimmed to a valid length — pins every symbol uniquely. Decode the long inscription (140 symbols, CRC verified).
*Answer:* decoded message `|` codewords in symbol order.

### Page 5 — Precedence + positional-moment scheduling
24 events, positions 0–23. Constraints: 52 precedence pairs; 6 disjoint groups of 4 with exact `slot_sum` and `weighted = Σ (alphabetic rank)·position`. Backtrack placing positions ascending (precedence-respecting) with group-sum pruning → unique order (CRC verified).

### Page 6 — Multi-copy edit-distance consensus
12 originals (length 23, alphabet 32), 9 copies each (1 substitution + 1 indel). The original is the unique length-23 string at edit distance ≤2 from every copy with matching CRC32 — enumerate the indel+sub neighborhood of one copy and filter by CRC.

### Page 7 — Job-shop scheduling
5 jobs × 3 ops over 3 machines. Memoized DFS over `(ops_done, job_ready, machine_ready)` gives optimal **makespan = 33**; then greedily pick the smallest job index at each step that still achieves 33 → lexicographically smallest dispatch.
*Answer:* `33|0,1,1,3,0,2,1,3,0,4,2,3,4,2,4`

### Page 8 — Seating constraint CSP
10 attendees, slots 0–9. Constraint kinds: `distance` (=), `before` (<), `parity` (|Δ| mod 2), `gap` (|Δ| ≥ value). Backtracking → unique arrangement.

### Page 9 — Exact arithmetic decoding
Recursively subdivide [0,1) by symbol weights; tag = `tag_hex / 2^denominator_power`. Decode 96 symbols using Python `Fraction` (no precision loss); CRC verified.

### Page 10 — RANSAC rational homography
`X=(ax+by+c)/(gx+hy+101)`, `Y=(dx+ey+f)/(gx+hy+101)`, 8 unknowns, ≤5 outliers. Each control → 2 linear equations (exact `Fraction`); RANSAC over 4-control minimal sets → model with ≥20 inliers. Invert over the integer grid [1,11]².
*Answer:* `7,11` (SHA-256 verified)

### Page 11 — Integer-quadratic channel clocks
`local = A·ref² + B·ref + C` per channel (A>0), some false tie points. RANSAC per channel over 3-point fits (integer coeffs), then invert each target with `isqrt`. 9 reference ticks (SHA verified).

### Page 12 — 1-D offset localization
`pos[b] − pos[a] = offset`, 6 false. Weighted union-find → exactly 6 conflicting edges; positions consistent for the other 83. Order stations west→east (SHA verified).

### Page 13 — Rotated-fragment wrap reassembly
15 records `[start, rotation, 16 cells]` over a 101-cell cyclic source. Undo the cyclic left rotation (`window[j] = frag[(j−rot) mod 16]`), place at `(start+j) mod 101`. Zero overlap conflicts; emit requested cells (SHA verified).

### Page 14 — RAID XOR-parity stripe
Shards `stripe(u16) ‖ lane(u8) ‖ block(192) ‖ CRC32`. Lanes 0–5 data, lane 6 = XOR parity; one shard lost per stripe (here the parity lane). All data lanes present; concatenate, trim to size 491, SHA verified. *Answer = 48 bytes @ offset 256.*

### Page 15 — Transactional filesystem replay
Replay 125 journal ops in sequence order: `checkpoint` (snapshot), `rollback` (restore a labeled snapshot), `rename` (move data), `xor` (XOR 7 bytes at an offset). Output target file `5TLUJ` as hex (SHA verified).

### Page 16 — Byte-permute + XOR-mask lanes
8-byte words; emitted column `j`: `E[j] = W[perm[j]] ⊕ mask[j]`. Recover `perm`/`mask` from calibration by consensus (4 faults) → `perm=[7,6,5,3,1,4,0,2]`. Invert the 8 lanes, trim to 491, SHA verified. *Answer = 48 bytes @ offset 256.*

### Page 17 — Chained-CRC XOR frames
Header `seq(u16) ‖ prevCRC(u32) ‖ len(u16) ‖ CRC(u32)`; stored byte = `plain ⊕ prev_plain ⊕ ((parent_crc ⊕ seq·41) & 255)`. Decode, verify length + CRC, require consecutive seq + parent-CRC links + terminal CRC. SHA verified. *Answer = 48 bytes @ offset 256.*

### Page 18 — Affine cipher with CFB feedback
`out = (a·in + b) mod 256`, `a` odd; recover `(a,b)` from calibration by consensus (6 faults) → `a=229, b=149`. Stream: `enc[i] = f(orig[i] ⊕ fb)`, `fb₀ = 92`, `fbᵢ = enc[i−1]`. Invert, trim to 491, SHA verified. *Answer = 48 bytes @ offset 256.*

### Page 19 — Marker-scanned record chain
Scan blob for marker `9d5352`; parse `seq(u16) ‖ nonce(4) ‖ parent(16) ‖ len(u8) ‖ payload ‖ digest(16) ‖ CRC32`, where `digest = SHA256(seq..payload)[:16]` and CRC covers `seq..digest`. Decoy forks exist; walk **backward** from the trusted terminal digest to the zero parent → 8 payloads. SHA verified.

### Page 20 — F257 polynomial erasure recovery
Each 6-cell block = degree-5 polynomial over F257, evaluated at 9 permuted x-values (`lane_calibration`), 2 erased per stripe → 7 points. 8 stripes; interpolate 6 coefficients (ASCII) per stripe. SHA verified.

### Page 21 — Feedback-XOR with replicas
Rows `[seq, key, start, 8 stored, CRC32]`; `stored[i] = plain[i] ⊕ prev_plain ⊕ key`, `prev₀ = start`. 5 replicas/sequence, ≤2 altered bytes each. Pick the CRC-matching replica; for the one sequence with no clean replica, recover true stored bytes by per-position majority (then CRC-verify). SHA verified.

### Page 22 — The flag
Plaintext (36 bytes):

```
BYPASS_CTF{7h3_d00r5_cl053d_47_d4wn}
```

---

## 4. Themes & takeaways

* **Narrative ↔ mechanics.** The "contradictory / rewritten records" framing maps exactly onto branch revisions that must be resolved by following the committed hash chain — not by trusting CRCs.
* **Outlier-robust fitting** recurs: consensus/majority (pages 1,2,3,6,16,18,21), RANSAC (10,11), union-find conflict detection (12).
* **Classic DSP/coding reversals:** BWT+MTF+RLE (3), arithmetic coding (9), Reed-Solomon-style erasure over F257 (20), RAID parity (14).
* **Exact arithmetic** (`Fraction`, modular inverse, `isqrt`) was essential to avoid precision loss in pages 9, 10, 11, 20.
* **Self-validating chain:** every layer's answer is confirmed both by an internal digest and by the next layer decrypting — so the final flag is certain.

**Flag:** `BYPASS_CTF{7h3_d00r5_cl053d_47_d4wn}`  ("the doors closed at dawn")
