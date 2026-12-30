# WLF Roll Call

**Category:** Misc / Crypto / Puzzle chain
**Attachment:** `WLF_Roll_Call.csv` (single file, no other attachments)
**Flag:** `BYPASS_CTF{3v3ry_m1551n9_f4c3_m4773r3d}`

> "The remains of a WLF settlement contain a fragmented roll call that was never completed. Different districts preserved their own observations about residents, assignments and living arrangements... Bringing the district records together may reveal the identities and arrangements that someone deliberately concealed."

## TL;DR

The CSV is a two-stage puzzle chain. Each solved puzzle's canonical answer becomes the key that decrypts the next puzzle.

1. **Stage 1:** 35 pages (1 plaintext + 34 sealed). Each key is `SHA256(compact JSON of previous answer)`, used as a BLAKE2b keystream. The last page reveals an ASCII token.
2. **Archive:** the token unlocks an embedded archive (HMAC-SHA256 keystream, then zlib). It holds a second CSV.
3. **Stage 2:** a sudoku plus glyph table gives a dispatch string. That opens 19 SHAKE256-sealed batches of 2 puzzles each, keyed by the previous batch's answers. Batch 19 decrypts to the flag.

In total that is about 70 puzzles. The decryption itself checks each answer: a wrong answer gives a SHA256 digest mismatch (stage 1) or a zlib inflate error (stage 2). No answer had to be guessed blind.

## 1. File layout

`WLF_Roll_Call.csv` has columns `type,number,data`:

| type | count | meaning |
|---|---|---|
| `register` | 1 | crypto spec for the sealed pages |
| `district` | 1 | page 1 — plaintext puzzle C01 |
| `sealed` | 35 | pages 2–36: `{nonce, ciphertext, digest}` |
| `archive` | 1 | spec for the embedded archive |
| `archive_data` | 7 | base64 chunks of the archive |

Register spec, in short:

```
key          = SHA256(canonical JSON of previous solved record result)
               canonical = json.dumps(x, separators=(',',':'), ensure_ascii=True)
stream_block = BLAKE2b(data = nonce || counter_u32be, key = key, digest_size = 32)
counter      = starts at 0 per page; concatenate blocks, truncate to ciphertext length
plaintext    = ciphertext XOR stream;   SHA256(plaintext) == digest
```

The "result" is the bare answer value, for example a nested list of rows. It is not wrapped in an object. I confirmed this on page 2: `SHA256('[[5,3,6,4,2,1],...]')` decrypted it and the digest matched.

```python
def dec(n, key):
    s = sealed[n]; nonce = bytes.fromhex(s['nonce']); ct = bytes.fromhex(s['ciphertext'])
    ks = b''; c = 0
    while len(ks) < len(ct):
        ks += hashlib.blake2b(nonce + c.to_bytes(4,'big'), key=key, digest_size=32).digest(); c += 1
    pt = bytes(a ^ b for a, b in zip(ct, ks))
    return pt if hashlib.sha256(pt).hexdigest() == s['digest'] else None
```

## 2. Stage 1 — 35 district puzzles

Every page is a JSON record `{id, district, specification, data}`. I solved most of them with z3 or small backtracking solvers (`solver/solvers.py`). Each one was checked for a unique solution.

| # | District | Puzzle type | Method |
|---|---|---|---|
| C01 | Watchtower census | 6×6 Skyscrapers | row-permutation backtracking |
| C02 | Ranked bunkrooms | Futoshiki (6×6 Latin + inequalities) | z3 |
| C03 | Alternating dormitory | Binairo / Takuzu 8×8 | z3 |
| C04 | Isolation rooms | Star Battle 8×8 (1 star) | z3 |
| C05 | Rectangular inspection zones | Shikaku | exact-cover backtracking |
| C06 | Minefield census | Minesweeper with mine count | z3 |
| C07 | Shelter camps | Tents & Trees (bijection) | z3 |
| C08 | Witness census | Knights/knaves, 18 people, hex-mask statements | brute force 2^18 |
| C09 | Locker sequence | Mastermind (exact hits only), permutation of 0..8 | brute force 9! |
| C10 | Ration arithmetic | Base-8 cryptarithm system | permutation brute force |
| C11 | Cross-file identifiers | 6×6 word square from row/column lists | prefix-pruned DFS |
| C12 | Flooded dock | Battleships 7×7 | placement DFS |
| C13 | Footbridge census | Hashi / bridges (edge multiplicities 0–2) | DFS + connectivity |
| C14 | Mirror survey | Mirror box with 28 ray probes | brute force 2^14 |
| C15 | Ration sums | Kakuro 6×6 | z3 |
| C16 | Quarantine boundary | Slitherlink 5×5 (single loop) | z3 + loop check |
| C17 | Watch positions | 11-Queens with blocked cells | z3 |
| C18 | Warehouse domino register | Dominosa double-five | DFS |
| C19 | Evacuation path | Hidato 5×5 (king moves) | DFS |
| C20 | Allocation cages | KenKen 5×5 | z3 |
| C21 | Paired identities | Two permutations with sum/cross clues | z3 |
| C22 | Shift-color registry | Linear equations mod 5 + colour totals | z3 |
| C23 | Diagonal register | Sudoku-X | z3 |
| C24 | Damaged shelter blueprint | Nonogram 8×8 | line-candidate DFS |
| C25 | Marked wall register | Kropki 5×5 | z3 |
| C26 | Torn adjacency totals | Latin square with pair sums | z3 |
| C27 | Interlocking identity registry | Zebra-style logic grid | brute force |
| C28 | Three-color census mosaic | 3-colour grid with row/col/2×2 counts | z3 |
| C29 | Watch order comparisons | Ranking from pairwise comparisons | brute force 8! |
| C30 | Emergency lamp placement | Akari / Light Up | brute force subsets |
| C31 | Duplicate-name quarantine | Hitori (exactly 6 shaded) | combinations + connectivity |
| C32 | Confiscated locker sums | Permutation with subset sums | brute force 8! |
| C33 | Neighborhood tally image | 3×3 neighbourhood-sum image | z3 |
| C34 | Evacuation line offsets | Ordering from relative offsets | brute force 8! |
| C35 | Parity witness census | GF(2) linear system | brute force 2^7 |

Format notes I confirmed through decryption: grids are nested integer rows, coordinate lists are sorted `[r,c]` pairs, and single vectors are flat lists. The runner (`solver/run.py`) decrypts page *n+1* from the answer to page *n*. It stores each plaintext in `state.json`.

Decrypting page 36 with C35's answer gives the ASCII token:

```
f100ed2f81cdd4ee66b0ff44fa386ae2e4d5b94ae5de6074bc848ed94c0e2ba3
```

## 3. The embedded archive

Archive spec:

```
key    = SHA256(token)
stream = HMAC-SHA256(key, nonce || u32be counter from 0), concatenated, truncated
data   = base64-decode(concat archive_data rows in order)
plain  = zlib.inflate(data XOR stream)       # sha256 matches, 315421 bytes
```

The output is a second CSV, `WLF Roll Call.csv`, with rows `type,index,value`:

- `control` describes stage 2. Stream = `SHAKE256("WC" || seq_u32be || previous)`, then zlib inflate. The initial `previous` is the recovered dispatch. After that, `previous` is the canonical answers of the prior batch in printed order, joined by `\n`, with no trailing LF.
- `grid` holds a 9×9 sudoku.
- `glyph` rows are `[row, col, "9 symbols"]`. For each glyph, the solved digit *d* at that cell selects symbol *d−1*. Reading the glyphs in index order spells the dispatch:

```
DISPATCH-401A2A1E84018525306FDEF2CA79570BDF68DC09BB695500
```

- `archive` rows are `seq:part:total` base64 fragments for 19 sealed batches.

## 4. Stage 2 — 19 sealed batches

Each batch decrypts to a small CSV `record,name,specification,observations`. Every batch holds two puzzles. Some records include an `answer_sha256`, which allowed a direct check. Every batch except the last decrypts the next one, so a wrong answer showed up straight away as a zlib error.

| Batch | Puzzles | Method / key insight |
|---|---|---|
| 1 | State Bus; Scarred Inscription | Invert a Mealy machine from 20 probes. Rebuild 12 strings of length 23 from 9 noisy copies each: enumerate deletion+substitution candidates from the long copies, filter by CRC32 and edit distance ≤2. |
| 2 | Sealed Cargo; Cipher Cages | Bin packing with incompatibilities: smallest k, lexicographically smallest normalised partition. Killer-style 8×8 Latin square (z3). |
| 3 | Fragmented Seating; Single-Pass Itinerary | Seating by permutation brute force. **Gotcha:** `before` means a<b no matter what its value field says (value=0 literally gave a wrong key); `gap` means distance ≥ value. Itinerary is Held-Karp TSP with precedence plus lex-greedy reconstruction. |
| 4 | Walking Survey; Blackout Timetable | Dihedral direction map × start cell, exactly 7 wrong terrain readings (sha-verified). Fit periodic gates `(t-a) mod p < s` with exactly 3 faults, then DFS a DAG route with energy/risk/deadline limits, colour-change fees and a voucher. |
| 5 | Twofold Inventory; Alias Notebooks | Two-target subset sum per class (meet in the middle). Match aliases to locations at Hamming distance exactly 11, then a bijection. |
| 6 | Interference Spectrum; Balanced Severance | Min-cost graph 4-colouring (z3 Optimize, then lex-greedy). Balanced min-cut with quota groups, brute force over C(21,10). |
| 7 | Factory Interlock; Matching Vault | Job-shop dispatch: memoised search over (progress, job-ready, machine-ready), then lex-greedy. Registry match: vote for (axis, sign, offset) per channel, then match records agreeing on ≥4 of 5 channels. |
| 8 | Ivory Mosaic: Missing Runs; Mosaic of Salt | 24×24 nonogram with erased run lengths plus quadrant/diagonal counts (z3 run-start model, unique). 7×7 PPM jigsaw: edge RGB L1 distance ≤ threshold, dark border = exterior only, anchor fixes rotation (backtracking). |
| 9 | Copper Ledger; Threefold Budget | Ledger: per-terminal clock offset (mode), dedupe by ID, match payments to credits per (terminal, auth, rate, converted amount) in time order, apply payments and refunds with round-half-up conversion. Exactly 11 balances differ. 3-D knapsack (z3 Optimize + lex). |
| 10 | Unglossed Register; Drift Register | Infer a prefix-free code (2–4 letters per symbol) from 3-symbol compounds by constraint propagation, then decode 140 symbols (CRC ok). Clocks `raw = g·t + b + ⌊t/p⌋` fit with exactly 5 bad readings, then invert events by binary search. |
| 11 | Cold Constellation; Sable Grammar | Similarity transform (with reflection) from 5 fiducials over 60 candidates, least-squares refit, 42 stars within tolerance. Grammar: `qu`=subject, `za`=object, verb suffix `um/ak/es` = present/past/future with SOV/OVS/VSO order; build a stem lexicon and swap role prefixes for unseen forms. |
| 12 | Mutual Preference; Causal Order | Stable matching brute force over 9!, min cost, then lex. Chronology with precedence and group position moments (z3), enumerated until the CRC32 matches. |
| 13 | Locked Circuit; Red Dispatch | Grid Dijkstra over (pos, keys, doors, switches, t mod 5) with heap key (time, move string) for the lex tie-break. Crew scheduling: per-crew ordered pairs plus DFS with a shared-rig interval check and a lower-bound prune. |
| 14 | Hidden Dendrite; Meridian Ash | Ultrametric: majority of 7 replicates per pair, then merge clusters by increasing height. 2-D datums: vote over signed-perm × scale per frame (exactly 10 ties agree), then find the integer beacon hit by exactly 19 squared ranges. |
| 15 | Adjacent Powers; Anisotropic Survey | From q=p^k and r=p^(k+1): p(y) = r(q⁻¹(y)); print preimages (sha ok). Axis swap × scales ±2..6 offset vote; 23 landmarks (sha ok). |
| 16 | Reservoir Relay; Coupled Placement | Min-cost flow (networkx network_simplex). Quadratic assignment via OR-Tools CP-SAT; its best incumbent was right even though optimality was not proven in time. |
| 17 | Polyform Foundry; Weighted Syntax | Polyomino exact cover (8 orientations, anchor cell must be inside the piece). Weighted CYK keeping (cost, serialized tree) per span. |
| 18 | Relative Datum; Sequence Alignment | 3-D frames chained through the overlap network from F0 by voting, then an integer beacon from 4-station linear solves (17 vs 15 decoy). Edit-distance DP with greedy D<I<M lex reconstruction. |
| 19 | — | Decrypts to the flag |

## 5. Flag

Batch 19, decrypted with batch 18's answers joined by `\n`:

```
BYPASS_CTF{3v3ry_m1551n9_f4c3_m4773r3d}
```

## Lessons / pitfalls

- **The decryption is the answer check.** In stage 1 the SHA256 digest confirms each answer. In stage 2 a wrong answer almost always breaks zlib inflate. When a batch fails, the bug is in the previous batch's answers.
- **Canonical JSON:** the key is the bare result value with `separators=(',',':')`, not `{"result":...}`.
- **`previous` in stage 2 is only the prior batch's answers**, not a running total, in printed record order.
- **Semantics traps:** in the seating puzzle, `before` ignores its value field and `gap` means minimum distance. Read every spec closely and test other readings against the next decryption.
- Records can be large (the ledger is over 400 KB). Python's `csv` needs `csv.field_size_limit(10**9)`.
- Some names contain colons, such as "Ivory Mosaic: Missing Runs". I normalised names with `re.sub('[^A-Za-z0-9]','_',name)` to dispatch solvers.

## Files

- `solver/lib.py`: loads the CSV and decrypts stage-1 pages (BLAKE2b).
- `solver/sky.py`, `solver/solvers.py`, `solver/run.py`: stage-1 solvers and runner (`python run.py N` solves page N and decrypts N+1).
- `solver/s2.py`: decrypts the archive and solves the sudoku/glyph dispatch; SHAKE256 batch decryption.
- `solver/s2b.py`, `solver/go2.py`: stage-2 solvers and chain runner. Dependencies: z3-solver, ortools, networkx, numpy.

Note: `s2.py` reads `inner.csv` (the decrypted archive). Make it from `WLF_Roll_Call.csv` with the snippet in section 3, and `rows.json` with the first snippet in `lib.py`'s setup.
