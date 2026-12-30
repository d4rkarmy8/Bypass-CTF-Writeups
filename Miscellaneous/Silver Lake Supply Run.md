# Silver Lake Supply Run

## Result

```text
BYPASS_CTF{0n3_m0r3_m1l3_83f0r3_d4wn}
```

**Status: solved from the supplied file alone.** The final plaintext is inner archive record 19.
A fresh run recomputed every answer from the original input, verified all 43 outer-page
SHA-256 digests and the recovered archive's length/SHA-256, and recovered the same flag.
The terminal plaintext also recompresses and re-encrypts to the original terminal ciphertext.
**External scoreboard acceptance was not tested.**

This document includes the container layout, encryption details, every puzzle method,
every exact intermediate answer, reproduction instructions, and the complete standalone
Python solver. The JSON and puzzle specifications quoted below come from the supplied
file and its decrypted contents, not from external lore or guessed story clues.

## 1. Input identification

| Property | Value |
|---|---|
| Input | `Silver_Lake_Supply_Run.txt` |
| Size | `204080` bytes |
| SHA-256 | `c5d76660a2cb54c273fd9658636b261fc29daf1aa9f6badf6df1cb0f00f8f15f` |
| Actual format | One UTF-8 JSON document, despite the `.txt` extension |
| Flag format | `BYPASS_CTF{...}` |

The story is framing. The practical entry point is `first_docket`, a fully specified
optimization problem. The file supplies the cryptographic transport needed to turn its
answer into the next docket.

## 2. Structure and recovery order

```text
Original JSON register
  first_docket = W01 (plaintext)
  remaining_dockets = encrypted pages 2..44
      solve W01 -> page 2 / W02
      ...
      solve W42 -> page 43 / W43
      solve W43 -> page 44 / 64-character archive token
  sealed_archive = Base64 ciphertext
      token -> XOR HMAC-SHA256 stream -> zlib -> inner archive text
          first line: dispatch-routing graph and archive header
          19 following lines: sequence|Base85(ciphertext)
          solve 57-layer dispatch route -> initial dispatch string
          inner records 1..18: two puzzles per record
          inner record 19: flag
```

There are **43 outer puzzles**, **one dispatch-routing problem**, and **36 inner puzzle
cases**, for 80 algorithmic tasks including the routing problem. The outer chain has
43 encrypted pages because W01 is already plaintext and the last encrypted page is
the token. The inner archive has 19 encrypted records, the last containing no puzzle.

## 3. Reproduction

### 3.1 Environment and dependencies

The implementation uses Python 3.10 or newer, NumPy, SciPy, and a Z3 shared library.
The successful test environment used Python `3.13.5`,
NumPy `2.3.5`, SciPy `1.17.0`,
and the system library `libz3.so.4`.

From the extracted solution directory:

```bash
python3 -m pip install -r requirements-with-z3.txt

python3 solve.py Silver_Lake_Supply_Run.txt \
  --output recovered \
  --memory-mib 1024
```

`requirements.txt` contains NumPy and SciPy. `requirements-with-z3.txt` additionally
installs `z3-solver` as an alternative provider of the Z3 shared library. The script
first looks for a system library and then checks the installed Python package's
library directory. Z3 is used for the two bounded grid/seating constraint systems.

The entry point sets a Linux address-space limit **before importing NumPy** and limits
numerical-library thread counts. Do not use `python -O`: assertion checks form part of
verification. Windows users can use a Linux/WSL environment because this entry point
uses the standard `resource` module.

The solver does not read any saved answers. It parses the original input, solves each
puzzle, verifies the next layer, and writes its own evidence. No challenge server or
external data is needed after installing dependencies.

### 3.2 Outputs

```text
recovered/
  flag.txt
  verification.json
  archive_token.txt
  inner_archive.txt
  dispatch.json
  outer_answers.json
  inner_answers.json
  outer/
    W01.json ... W43.json
    page_02.raw ... page_44.raw
  inner/
    01.json ... 18.json
    page_01.raw ... page_19.raw
```

The `.raw` files preserve exact decrypted bytes. Pretty-printing JSON is useful for
reading, but a pretty-printed replacement is not the original hashed plaintext.

The full bundle also includes `verify_replay.py`. Run it after solving to check
the saved recovery and negative tests:

```bash
python3 verify_replay.py Silver_Lake_Supply_Run.txt recovered
```

### 3.3 Use this Markdown independently

The full solver is embedded in Section 12. Extract it without copying it manually:

```bash
python3 - <<'PY'
from pathlib import Path
text = Path("Silver_Lake_Supply_Run_Writeup.md").read_text(encoding="utf-8")
start = "<!-- BEGIN EMBEDDED SOLVER -->\n```python\n"
code = text.split(start, 1)[1].split("\n```\n<!-- END EMBEDDED SOLVER -->", 1)[0]
Path("solve.py").write_text(code + "\n", encoding="utf-8")
PY

python3 -m pip install numpy scipy z3-solver
python3 solve.py Silver_Lake_Supply_Run.txt --output recovered --memory-mib 1024
```

## 4. Outer docket encryption

For a solved JSON result `answer`, encode:

```python
serialized = json.dumps(
    answer, separators=(",", ":"), ensure_ascii=True
).encode("ascii")
key = hashlib.sha256(serialized).digest()
```

There is **no trailing newline**, and no spaces are inserted around array elements.
The result's type and nesting are significant: an integer, a string, an array, and
a string containing JSON are not interchangeable.

For nonce bytes `N`, ciphertext bytes `C`, and counter `i = 0,1,2,...`:

```text
S_i = BLAKE2s(key=key, data=N || uint32_be(i), digest_size=32)
P   = C XOR (S_0 || S_1 || ...)[:len(C)]
```

Decode `nonce` and `ciphertext` from hex first. Reset the counter to zero on each
page. Require `SHA256(P).hexdigest() == page["digest"]` before parsing the plaintext.

### Worked first step

W01 contains a 9x9 blocked reward grid and two distinguishable couriers. The
correct result is:

```json
[537,4]
```

The exact key material is the seven ASCII bytes `[537,4]`, producing:

```text
SHA256([537,4]) =
227e490ffa4e40a4df68c17dc558fa9db6fbac6c5695b095436d1821c317d770
```

Decrypting page 2 with this key yields W02 and matches digest:

```text
64a4b1ef94eaf1c9861dc1815abb81f96c256deb61d204c91b28daa992d08f63
```

As an independent check, exhaustive enumeration found 1,395 legal individual paths
and examined 1,946,025 ordered pairs. The best union reward is 537, attained by four
ordered pairs. Dividing by two is wrong because the couriers are distinguishable.

## 5. All 43 outer puzzles

Every section below supplies the exact challenge specification, implemented method,
solver function, and canonical result. The next page's supplied SHA-256 verifies each
result. Array values are shown in the actual compact JSON form used for key derivation.

### W01. Two couriers

**Specification.** Two distinguishable couriers start at (0,0) and finish at the lower-right, moving right or down in lockstep. Null cells are blocked. They may coincide only at the endpoints. Collect each cell reward once. Return [maximum total reward, number of optimal ordered path pairs mod 1000000007].

**Method.** Use a diagonal-by-diagonal dynamic program. At step t each courier has column t-row, so (row1,row2) determines both positions. Reject blocked cells and internal coincidences. For each state retain the maximum reward and add counts only on ties. Distinguishable couriers mean ordered path pairs: do not divide the count by two.

**Implementation:** `couriers()` in the embedded solver.

**Exact canonical answer:**

```json
[537,4]
```

This answer decrypts outer page 2; its verified plaintext SHA-256 is
`64a4b1ef94eaf1c9861dc1815abb81f96c256deb61d204c91b28daa992d08f63`.

### W02. Rooted stores

**Specification.** Each store may be used only when its parent is used. Include store zero; choose a connected rooted subset with total cost at most budget. Return [maximum value, least cost at that value].

**Method.** Run tree knapsack bottom-up. A DP entry for a selected vertex includes that vertex; merge each child either by skipping its entire subtree or taking one of its selected-root states. At root zero choose maximum value at cost at most budget, then the smallest cost. This enforces parent closure without enumerating arbitrary subsets.

**Implementation:** `rooted_stores()` in the embedded solver.

**Exact canonical answer:**

```json
[689,64]
```

This answer decrypts outer page 3; its verified plaintext SHA-256 is
`985cb9ec53081873aeb92e734363c5d90120eb53b42b4c96f42be0e1c916b04a`.

### W03. Fuel voucher

**Specification.** Directed edges are [from,to,travel minutes,fuel consumed]. Begin at node 0 with full tank; node 12 is the destination. At a listed station one unit of fuel costs its listed time. Once per trip a voucher fills the whole tank at a station in one minute. Return [earliest arrival, maximum fuel remaining among earliest arrivals].

**Method.** Run Dijkstra over (node,fuel,voucher_used). Transitions travel an edge, buy one fuel unit at a station, or spend the unused voucher for a one-minute full refill. Initialize with a full tank. Examine every destination state: minimize time and then maximize fuel remaining.

**Implementation:** `fuel_voucher()` in the embedded solver.

**Exact canonical answer:**

```json
[3,4]
```

This answer decrypts outer page 4; its verified plaintext SHA-256 is
`bc978fe00136f50b43be56b2ba587717ebd4f2fe4c82507c4990735a10d1f402`.

### W04. Departures

**Specification.** Edges [u,v,duration,phase,period] depart at nonnegative times congruent to phase mod period. Wait at any node. One emergency permit allows immediate departure on one edge. Start at node 0 at minute 31, destination 14. Return [earliest arrival minute, 0 if a permit-free equally early route exists else 1].

**Method.** Run Dijkstra over (node,permit_used), initialized at minute 31. The normal departure is t+(phase-t) mod period; the unused permit allows an immediate departure. Compare arrival at node 14 with and without using the permit, preferring the permit-free bit on an equal time.

**Implementation:** `departures()` in the embedded solver.

**Exact canonical answer:**

```json
[63,1]
```

This answer decrypts outer page 5; its verified plaintext SHA-256 is
`db0c9ffeb9964fe97b075e09d93cc0baa7677a9cb858b3e175e44f8f18787e51`.

### W05. Alternating checkpoints

**Specification.** Directed edges [u,v,cost,color]. Start 0, finish 17, visit every listed checkpoint at least once, successive edges must have alternating colors 0 and 1. Return minimum cost as JSON integer.

**Method.** Expand shortest-path states to (node,last_color,visited_checkpoint_mask). Each edge must alternate the previous color and adds the destination checkpoint bit. The first destination state with a full checkpoint mask gives the minimum cost.

**Implementation:** `checkpoints()` in the embedded solver.

**Exact canonical answer:**

```json
88
```

This answer decrypts outer page 6; its verified plaintext SHA-256 is
`97136d341a74b410578ce3871fee0abd7484cd5c01ba9ff9a62754c0cfcbd7f6`.

### W06. Packing-list corrections

**Specification.** Transform A to B by consuming prefixes. Delete/insert one symbol costs 3; delete/insert a consecutive pair costs 5; match costs 0 or replace costs 4; adjacent transposition of two distinct symbols costs 2 when they appear swapped. Return [least cost, number of optimal operation paths mod 1000000007].

**Method.** Use a two-prefix DP on A and B. Enumerate all permitted one-symbol, two-symbol, substitution/match, and distinct-symbol transposition transitions. Store (minimum_cost,number_of_optimal_operation_paths); update counts modulo 1000000007. Different operation sequences count separately even when their resulting strings agree.

**Implementation:** `packing()` in the embedded solver.

**Exact canonical answer:**

```json
[43,27]
```

This answer decrypts outer page 7; its verified plaintext SHA-256 is
`7dd5c934844777599fdd3425abcafafc2451c398176cacd32a154ca37b713f94`.

### W07. Weekly supply inventory

**Specification.** Initial and final stock zero. Order any integer quantity 0..weekly limit at start, setup fee only for nonzero order, then fulfill demand. Stock before and after demand must stay in [0,capacity]. Holding cost on ending stock. Return [minimum total cost, lexicographically smallest order vector attaining it].

**Method.** Process weeks in order with ending stock as the DP state. Try each integer order quantity, enforce capacity both before and after demand, then add purchase, nonzero setup, and holding charges. Store the minimum (cost,order_vector) lexicographically. Accept only final stock zero.

**Implementation:** `inventory()` in the embedded solver.

**Exact canonical answer:**

```json
[435,[11,1,0,6,2,16,0,0,6,0,9,0,6,0,2,2]]
```

This answer decrypts outer page 8; its verified plaintext SHA-256 is
`2b7f39e6690da3d4b38db25d9f1ea84def4780a6995c700d46e3c51a32a38812`.

### W08. Marked bridge repair

**Specification.** Undirected edges [u,v,cost,red marker 0/1], numbered by zero-based printed order. Select a spanning tree on all nine nodes with exactly red_required marked edges. Return [minimum cost, lexicographically smallest sorted edge-index vector].

**Method.** Enumerate the required marked/unmarked edge combinations totaling n-1 edges. Use disjoint-set union to reject cycles and verify connectivity. Compare (total_cost,sorted_edge_indices); edge indices refer to the original printed order, not a cost-sorted graph.

**Implementation:** `bridges()` in the embedded solver.

**Exact canonical answer:**

```json
[104,[1,5,7,8,9,12,17,18]]
```

This answer decrypts outer page 9; its verified plaintext SHA-256 is
`433bf1f757f7a348d343ef0efb3095757e3a82a54f392fc79f6437cdbaa8d12f`.

### W09. Crew assignment

**Specification.** Assign each crew a distinct job with a non-null score. Exactly quota assignments must have matching crew group and job type. Maximize total score, tie by lexicographically smallest job vector. Return [score, job indices in crew order].

**Method.** Memoize assignments by crew index, used-job mask, and count of group/type matches. Reject null scores and used jobs; enforce the exact quota at completion. Optimize negative total score and then the job-index tuple in crew order.

**Implementation:** `crew_assignment()` in the embedded solver.

**Exact canonical answer:**

```json
[693,[4,2,9,6,8,7,1,0,3,5]]
```

This answer decrypts outer page 10; its verified plaintext SHA-256 is
`7c668420e7fa0548eb3a7dc707291da79256cba0afb588c6c532225eb5b3da8e`.

### W10. Crate order

**Specification.** Only adjacent swaps are allowed; swapping positions i,i+1 costs position_cost[i]+penalty[current_left][current_right] before the swap. Sort ascending. Return [minimum total cost, lexicographically smallest sequence of swap positions].

**Method.** Treat each permutation of the cargo as a graph vertex. An adjacent swap's weight is calculated from the current left/right values before swapping. Dijkstra stores (cost,swap_position_sequence), so it also resolves lexicographic ties without substituting an unweighted sorting heuristic.

**Implementation:** `crate_order()` in the embedded solver.

**Exact canonical answer:**

```json
[66,[1,0,2,4,3,2,1,0]]
```

This answer decrypts outer page 11; its verified plaintext SHA-256 is
`4e5e818337db7bb767037ec1355c6422d2a8c69df41e4fa795f3a35ccbd1465d`.

### W11. Quarantine camps

**Specification.** Choose non-null grid cells. No two chosen cells share a horizontal or vertical edge. Return [maximum total value, number of optimal subsets modulo 1000000007].

**Method.** Enumerate row masks with no adjacent set bits and no blocked selections. Consecutive masks must be disjoint to prevent vertical adjacency. Keep maximum score and number of tied subsets for each final-row mask; aggregate ties modulo 1000000007.

**Implementation:** `quarantine()` in the embedded solver.

**Exact canonical answer:**

```json
[502,1]
```

This answer decrypts outer page 12; its verified plaintext SHA-256 is
`66a939f73bc0e0711f18eb7d9466a3fb0f01b6a39ff8aaf927e58e404a2c751f`.

### W12. Secure perimeter

**Specification.** Split sixteen stations into two groups of eight. Nodes in side_a and side_b are fixed. Pay cost for edges crossing groups. Return [least cost, lexicographically smallest sorted side A vector].

**Method.** Enumerate the remaining assignments to side A after applying fixed-side constraints, with exactly eight of sixteen stations. Sum weights whose endpoints lie on opposite sides. Compare cost followed by the sorted side-A tuple.

**Implementation:** `perimeter()` in the embedded solver.

**Exact canonical answer:**

```json
[278,[0,1,3,4,7,8,10,11]]
```

This answer decrypts outer page 13; its verified plaintext SHA-256 is
`1dc09590f55d39da73791be3e94a8ad6c68e3625d344ca06101390dbf6661fce`.

### W13. Inventory ledger

**Specification.** Sequential affine operations update every position i in half-open range [l,r): x_i←a*x_i+b mod 1000000007. Each query returns sum and sum of squares modulo the same prime. Return the nested list of query pairs in order.

**Method.** Apply the printed affine updates directly to the small array, always reducing modulo 1000000007. For each half-open query compute sum and sum of squares separately. A segment tree is unnecessary for this supplied workload; direct updates are exact and easier to audit.

**Implementation:** `ledger()` in the embedded solver.

**Exact canonical answer:**

```json
[[4675,3193939],[19883,15381625],[45748,59503030],[151872,518488476],[650322,547366698],[2278173,943932040],[2957258,802058264],[482862,537344515],[123761287,722860593],[118028443,326087429],[282575152,988234080],[904942296,504018385],[439216265,663989809],[741747034,891629329],[86049985,760387042],[248903852,477556205],[583448147,680517078],[964770914,796877149],[737119913,390593004],[5101878,428130308],[278246524,579634293],[8411124,503145686],[574552977,300185093],[783061556,956800644],[173771754,772684940],[344475,158179322],[711172308,489091106],[261405,72762100],[836683266,269729128],[463917347,227398959],[631367755,117674625],[732516948,923121591],[676521581,987688029],[886077963,42678103],[383852933,588532990],[386280,994481150],[489781249,672662020],[62786821,258483316],[233834971,956790813],[189817246,295348848],[110154557,766160758],[943096114,124896116],[357754481,722328804],[659937368,799531156],[180308,316273264],[562950126,740375243],[881845131,593025388],[153078495,750320251],[477541873,849568934],[405875425,887496043],[545760753,621194606],[734539212,645073373],[297920397,718490047],[941900306,865045645],[591350120,836761866],[765568840,186794252],[48822863,657274566],[316033873,57848615],[800223654,684723521],[689928747,612071130],[60286484,240424581],[660661460,776912750],[101164260,67213792],[405582530,738558683],[834230163,131873953],[204927211,827849936],[135377959,518361516],[358245730,731958933],[949831167,408408184],[530544116,547895128],[339299094,748970384]]
```

This answer decrypts outer page 14; its verified plaintext SHA-256 is
`8efc53c53d77a70bc83ba004243d13c752696689b20eaf48117aeff5867eeb27`.

### W14. Repair crews

**Specification.** Every job [start,end,value,crew] can be accepted or rejected. Each fixed crew needs its listed cooldown after end before the next accepted job starts. Different crews cooperate independently. Return maximum total value.

**Method.** Partition jobs by their fixed crew. For each crew use weighted interval scheduling: a predecessor is compatible only when predecessor_end+crew_cooldown <= current_start. Add the independent optimal values for the different crews.

**Implementation:** `repair_crews()` in the embedded solver.

**Exact canonical answer:**

```json
420
```

This answer decrypts outer page 15; its verified plaintext SHA-256 is
`d538f33a1d845a254c6ebed3448b4623c597451fd816ae3d1d19d4d406391b16`.

### W15. Sparse route alignment

**Specification.** Choose exactly nine ordered index pairs (i,j). Consecutive chosen indices in both lists differ by at least two. Pair score is matrix[A[i]][B[j]]. Return [maximum score, lexicographically smallest index pair vector].

**Method.** Memoize the best suffix solution at (index_in_A,index_in_B,pairs_left). Include or skip possible pair positions, advancing both chosen coordinates by at least two. Require exactly nine pairs and compare negative score followed by the complete pair tuple.

**Implementation:** `sparse_alignment()` in the embedded solver.

**Exact canonical answer:**

```json
[167,[[7,2],[11,4],[13,6],[20,13],[23,16],[26,18],[28,21],[30,27],[32,32]]]
```

This answer decrypts outer page 16; its verified plaintext SHA-256 is
`0347db5baa0cfae75c9be43f9e781f6c1f859a33a9f4ed1620eb70922b71c3db`.

### W16. Dormant emergency register

**Specification.** Every simulated hour updates all seven cells simultaneously by S←A*S+b mod p. Return the complete cell vector after steps hours.

**Method.** Augment the seven-cell vector with a constant 1 and use the block matrix [[A,b],[0,1]]. Binary exponentiation modulo p raises it to the enormous step count, preserving simultaneous-update semantics. Multiply by the initial augmented vector and drop the final 1.

**Implementation:** `dormant()` in the embedded solver.

**Exact canonical answer:**

```json
[322966,903813,876941,505248,810056,720957,771479]
```

This answer decrypts outer page 17; its verified plaintext SHA-256 is
`e4e0bed97cd9f8d515d36af584aa943895ca5ff99fe451d6071dd71cdfefc4a5`.

### W17. Alternating departures

**Specification.** Nodes are distinct jobs, precedence pair [u,v] means u before v. Consecutive jobs must have different classes. Return count of complete valid linear orders modulo 1000000007.

**Method.** Use a subset DP: each state stores completed jobs and the last job class. A next job is legal only if all its predecessors are in the subset and its class differs from the last. Sum complete orders modulo 1000000007.

**Implementation:** `alternating_departures()` in the embedded solver.

**Exact canonical answer:**

```json
70180
```

This answer decrypts outer page 18; its verified plaintext SHA-256 is
`75107e2182d02e6de845d7962c4621335daed73ac1d25242d8566fbe899997db`.

### W18. Convoy grouping

**Specification.** Partition the ordered crates into exactly six nonempty contiguous groups. Group cost = sum(weights)+4*number of distinct types+maximum weight. Minimize the maximum group cost. Return [minimum maximum, lexicographically smallest vector of exclusive group ends including final length].

**Method.** Precompute every contiguous group cost. A DP finds the minimum possible maximum cost for exactly six groups. For the secondary tie-break, reconstruct the smallest exclusive ends using feasibility under that final global threshold; a locally lexicographic subproblem optimum can be wrong for minimax ties.

**Implementation:** `convoy()` in the embedded solver.

**Exact canonical answer:**

```json
[123,[7,12,19,23,30,36]]
```

This answer decrypts outer page 19; its verified plaintext SHA-256 is
`d13b8e24fd8cfe04c3313e5cf0fbc0159ca4568ecc49ae0810d0846aea7f5db1`.

### W19. Fifteen-day watch

**Specification.** An interval [start,end,cost] covers integer days start through end-1. Select exactly five distinct intervals covering every day 0..14. Return [least cost, lexicographically smallest sorted interval-index vector].

**Method.** Represent coverage of days 0 through 14 as a 15-bit mask. Enumerate exactly five distinct intervals, OR their masks, and retain combinations covering the full mask. Compare (cost,sorted_interval_index_tuple). End dates are exclusive.

**Implementation:** `watch()` in the embedded solver.

**Exact canonical answer:**

```json
[50,[5,6,7,14,22]]
```

This answer decrypts outer page 20; its verified plaintext SHA-256 is
`f4fea475f1a948e278348454ec435c0c3bf4f467f7f06e5afa83c983aa664fbc`.

### W20. Tree message registers

**Specification.** The printed parents define a rooted tree. SET replaces one node's value. PATH returns sum and maximum of current node values along the unique path including endpoints. Return query pairs in operation order.

**Method.** Retain the parent array and mutable node values. For each PATH query find the common ancestor and collect both endpoint-to-ancestor chains with the ancestor counted once. Return the current sum and maximum; apply SET operations immediately in printed order.

**Implementation:** `tree_register()` in the embedded solver.

**Exact canonical answer:**

```json
[[25,54],[-3,33],[2,54],[-5,54],[-166,16],[-41,54],[-81,49],[48,24],[-97,-45],[-114,54],[-51,24],[41,50],[-7,53],[33,54],[-47,54],[-171,-5],[0,54],[-94,41],[-159,0],[-209,16],[-216,40],[-115,41],[-29,40],[64,40],[-8,41],[-68,41],[-126,44],[-69,41],[-132,41],[-39,41],[-86,3],[63,41],[41,41],[-84,16],[-101,42],[92,41],[-123,42],[-87,42],[-12,41],[76,41],[-156,42],[-39,41],[-108,41],[-33,40],[-91,3],[-172,-21],[-141,3],[45,41]]
```

This answer decrypts outer page 21; its verified plaintext SHA-256 is
`d3bfd8c5f76bc1f57fef96d24c5523dd6c55b7bc529fe3ecb6c3ddc67dcfcb18`.

### W21. Shelter approach

**Specification.** Start top-left, move down or right, finish bottom-right. Null cells blocked. Exactly eight changes between down and right (first move does not count). Collect each visited cell's reward. Return [maximum reward, number of optimal paths modulo 1000000007].

**Method.** Use DP over cell, previous direction, and number of direction changes. The first move does not add a change. Reject blocked cells and retain best reward plus tied-path count at exactly eight turns.

**Implementation:** `shelter()` in the embedded solver.

**Exact canonical answer:**

```json
[355,2]
```

This answer decrypts outer page 22; its verified plaintext SHA-256 is
`0155f8aaa09667a7b0b1b3d5bc83f5024718c15d0dd0d485a32553388167bdc1`.

### W22. Resource allocations

**Specification.** Choose precisely one listed choice per district, including its zero option. Each option is [material,staff,benefit]. Totals bounded by both budgets. Return [maximum benefit, lexicographically smallest vector of choice indices].

**Method.** Process districts with (material_used,staff_used) as the state. Choose exactly one option per district, including option zero, and enforce both budgets. Optimize benefit and then the full choice-index vector.

**Implementation:** `allocations()` in the embedded solver.

**Exact canonical answer:**

```json
[773,[4,2,3,1,1,1,3,2,3,4,1,4,4]]
```

This answer decrypts outer page 23; its verified plaintext SHA-256 is
`978a4f1edd4e5633eefb33a2ed03b9f8033d635084e3ab46559597588241a380`.

### W23. Supply game

**Specification.** A move on heap n removes 1, 4 or 7 units, or removes one unit then splits into two positive heaps. Ordered split sizes count separately; heap positions distinct. Normal play. Return [xor of the heap Grundy numbers, number of winning first moves] for each game.

**Method.** Compute Sprague-Grundy numbers bottom-up using legal removals and splits; the outcome of a split is the XOR of the two resulting heap Grundy numbers. XOR each game's heaps. Count winning first moves by enumerating distinct heap positions and every ordered split, without identifying (a,b) with (b,a).

**Implementation:** `supply_game()` in the embedded solver.

**Exact canonical answer:**

```json
[[2,4],[1,164],[2,3],[0,0],[1,114],[3,288],[3,184],[3,74],[1,85],[0,0],[3,167],[0,0],[1,87],[3,50],[1,71]]
```

This answer decrypts outer page 24; its verified plaintext SHA-256 is
`99a3dde30ba67f42461a827ad12fa36c90a9b456f93e1a93fd8822059dab3943`.

### W24. Circular delivery manifest

**Specification.** Choose an initial index and rotate the circular cargo list left by that index. Split into exactly five nonempty consecutive groups. Group cost=(sum-30)^2+4*(max-min). Minimize sum of group costs; ties by start then exclusive group-end vector. Return [minimum cost,start,group ends].

**Method.** For every possible left rotation, run a contiguous partition DP with exactly five nonempty blocks and the stated quadratic/range block cost. Compare total cost, then rotation index, then exclusive ends. Do not deduplicate equal-looking rotations because the starting index is part of the tie-break.

**Implementation:** `circular_manifest()` in the embedded solver.

**Exact canonical answer:**

```json
[17469,6,[4,8,12,17,24]]
```

This answer decrypts outer page 25; its verified plaintext SHA-256 is
`3fdef7aa82f851784026d19f5f247df642876cc4c991e5d585d0f65dbc8531f0`.

### W25. Marked night tour

**Specification.** Directed edges [from,to,cost,marked=0/1]. Start 0, visit every other node exactly once, return to 0 using exactly the listed number of marked edges. Return [minimum cost, lexicographically least complete route including both zeros].

**Method.** Use Held-Karp DP with visited-node mask, current node, and marked-edge count. Require every nonzero vertex exactly once and add the return edge to zero. Enforce the exact total marked count including that return; compare cost and complete route.

**Implementation:** `marked_tour()` in the embedded solver.

**Exact canonical answer:**

```json
[98,[0,1,6,8,9,3,7,5,11,10,4,2,0]]
```

This answer decrypts outer page 26; its verified plaintext SHA-256 is
`59acb47ea5d7ab64d84960562269926c1d33e3690a97a0aa910d260323bb0b6c`.

### W26. Ration distribution

**Specification.** Directed arcs [u,v,capacity,unit_cost]. Send exactly requested integer units from node 0 to node 12; intermediate nodes conserve flow. Return minimum total cost.

**Method.** Build a residual flow network with reverse arcs carrying negative costs. Repeatedly find a shortest augmenting path using Bellman-Ford and send its available bottleneck up to the outstanding requested amount. Reverse arcs allow revising earlier assignments; merely choosing original positive-cost paths is insufficient.

**Implementation:** `rations()` in the embedded solver.

**Exact canonical answer:**

```json
171
```

This answer decrypts outer page 27; its verified plaintext SHA-256 is
`93db8e83c53ed1695aafb9ef8c67e68e39ed6c8a74312cb542950f596871b6b1`.

### W27. Uncertain radio route

**Specification.** Eight transient states, plus absorbing state 8. Each step in state i incurs its listed cost, then selects a state proportionally to the positive weights in row i. Absorbing state costs zero forever. Return expected total cost from each transient state as [reduced numerator, positive denominator].

**Method.** Write one exact equation per transient state: row_sum*E_i - sum_j(weight_ij*E_j) = row_sum*cost_i, omitting absorbing E_8=0. Solve by Gaussian elimination over fractions, not floating point. Serialize every reduced numerator and positive denominator.

**Implementation:** `uncertain_radio()` in the embedded solver.

**Exact canonical answer:**

```json
[[52707217558437,928485701327],[42521355263801,928485701327],[52617305373099,928485701327],[59296950874688,928485701327],[58330306768039,928485701327],[58312510796315,928485701327],[49282296249309,928485701327],[52046639578397,928485701327]]
```

This answer decrypts outer page 28; its verified plaintext SHA-256 is
`d1a8a9a5433931045f3a7cb2f5fd783e7c82f61517818811067bbd022ecc43d2`.

### W28. Forbidden dispatch strings

**Specification.** Count length-L strings over the printed alphabet containing none of the listed forbidden contiguous substrings. Return count modulo 1000000007.

**Method.** Build a suffix automaton from proper prefixes of the forbidden strings. Disallow transitions completing a forbidden word; otherwise retain the longest useful suffix. Raise its counting transition matrix to L by repeated squaring modulo 1000000007 and sum surviving states.

**Implementation:** `forbidden_strings()` in the embedded solver.

**Exact canonical answer:**

```json
955736070
```

This answer decrypts outer page 29; its verified plaintext SHA-256 is
`3408cedc88dfddba3963a62894968b9b5ad0561eea7b37171ed5dc1f2f3cfa84`.

### W29. Emergency gate network

**Specification.** Directed links [from,to,time,fuel]. Start 0; destination n-1; total fuel at most budget. At most once, jump between distinct portal nodes for time 3 and no fuel. Return lexicographically minimum [time,fuel,portal-used bit].

**Method.** Run shortest paths on (node,fuel_used,portal_used). Original links consume fuel; a one-time jump between distinct portal nodes costs three time and zero fuel. Compare destination outcomes by (time,fuel,portal_bit), so a feasible unused portal is preferred only after time and fuel ties.

**Implementation:** `gate_network()` in the embedded solver.

**Exact canonical answer:**

```json
[47,18,0]
```

This answer decrypts outer page 30; its verified plaintext SHA-256 is
`58ab1d2f123e506e4257dd9bb669fc9bf0b07abc8bf712959b3441feb4e7c803`.

### W30. Guard posts on the drainage tree

**Specification.** Rooted tree; parent[i-1] is parent of vertex i. Select exactly k nonadjacent vertices to maximize total weights, ties smallest integer mask. Return [weight,mask].

**Method.** Enumerate subsets of the required cardinality. Reject any containing both endpoints of a tree edge. Maximize total weight and, on a tie, choose the smallest integer mask—not necessarily the lexicographically smallest vertex list.

**Implementation:** `guard_posts()` in the embedded solver.

**Exact canonical answer:**

```json
[142,170080]
```

This answer decrypts outer page 31; its verified plaintext SHA-256 is
`77f1f20fbe371a3082fa82440af69ea2c238d772206ed79cfa59aff700b7b9c2`.

### W31. Radio dispatch components

**Specification.** Directed links. Return [strongly connected components sorted by smallest member, sorted distinct directed component arcs with component indices].

**Method.** Use two-pass strongly connected component discovery. Sort vertices within each component and sort components by their smallest vertex. Reindex the components in that canonical order, remove internal edges and duplicate intercomponent edges, and sort the condensation arcs.

**Implementation:** `components()` in the embedded solver.

**Exact canonical answer:**

```json
[[[0],[1,3,4,5,7],[2,8,12,13,14,16],[6],[9],[10],[11],[15],[17]],[[0,2],[1,2],[1,4],[2,5],[2,8],[3,1],[4,2],[6,2],[7,1]]]
```

This answer decrypts outer page 32; its verified plaintext SHA-256 is
`7c3184ba5eb7ee8863871f802d7ded3bab4352e16a046e50205f0ca947257359`.

### W32. Inventory checksum windows

**Specification.** Among nonempty half-open contiguous windows whose sum is congruent to remainder modulo m, return [number of windows, shortest length, smallest start index among shortest, exclusive end].

**Method.** Enumerate nonempty half-open windows with prefix/running sums. Count all with the required modular remainder; among them choose minimum length then smallest start. Return the exclusive end and the total count, not only the best window.

**Implementation:** `checksum_windows()` in the embedded solver.

**Exact canonical answer:**

```json
[11,1,10,11]
```

This answer decrypts outer page 33; its verified plaintext SHA-256 is
`8db1f5492cf440572aa111e103ee1567813f127fe4e433ab9e2015c7a605d8df`.

### W33. Dispatch deadlines

**Specification.** Single worker, jobs may be skipped, all start available, nonpreemptive. Maximize profit with selected jobs completed by their own deadlines. Tie by earliest final completion, then smallest job mask. Return [profit,completion,mask].

**Method.** Sort jobs by deadline and use a total-processing-time 0/1 DP. Retain the best profit and smallest integer selected-job mask, allowing a job only if its completion time is within its own deadline. Choose maximum profit, minimum final completion, then minimum mask.

**Implementation:** `deadlines()` in the embedded solver.

**Exact canonical answer:**

```json
[178,34,3060]
```

This answer decrypts outer page 34; its verified plaintext SHA-256 is
`04cd0ee9ad5fcf67f95bfe8c937a37e980f30baa3f50c7d3069bb0d087ee7790`.

### W34. Crate dominos on a damaged floor

**Specification.** Place exactly seven disjoint 1×2 or 2×1 dominoes on unblocked grid cells. Maximize sum of weights covered. Return [maximum score,number of placements achieving score mod 1000000007].

**Method.** Scan cells in row-major order with a future-occupancy bitmask and number of dominoes placed. At the next free cell either skip, place a horizontal domino, or place a vertical one. This counts each geometric placement once. Maximize covered weight at exactly seven dominoes and add tied counts.

**Implementation:** `dominos()` in the embedded solver.

**Exact canonical answer:**

```json
[233,1]
```

This answer decrypts outer page 35; its verified plaintext SHA-256 is
`c67ef27eeae115f38ca68f8777d512cac8872ba2dd7a48949f842e493338b167`.

### W35. Balanced cargo partitions

**Specification.** Partition ordered values into exactly k nonempty consecutive blocks. Cost is sum of squares of each block sum. Minimize cost, tie by lexicographically smallest exclusive ends. Return [cost,list of ends].

**Method.** Precompute prefix sums and use an exact-k contiguous partition DP. A block contributes the square of its sum. Store (cost,exclusive_end_tuple) so minimum cost and the prescribed lexicographic tie-break are obtained together.

**Implementation:** `balanced_partitions()` in the embedded solver.

**Exact canonical answer:**

```json
[2169,[3,7,10,12,15,18,23,25]]
```

This answer decrypts outer page 36; its verified plaintext SHA-256 is
`9900c974a972cc9ceb57c17d69e56ff8659e844c8670cbc4ff237b3d3b1aaa7d`.

### W36. Three relief depots

**Specification.** Select exactly three tree vertices to minimize sum over all vertices of demand times distance to nearest depot. Tie by lexicographically smallest sorted depot list. Return [cost,depots].

**Method.** Compute tree distances, then enumerate each three-vertex depot set. Sum demand[v]*min_distance(v,depot). Compare (cost,sorted_depots). The demand weights must not be replaced by unweighted distance.

**Implementation:** `depots()` in the embedded solver.

**Exact canonical answer:**

```json
[319,[0,4,7]]
```

This answer decrypts outer page 37; its verified plaintext SHA-256 is
`77fa50c1613e0bb0bd15e5a7d5793441ab5602aa4366257519b65bd6ed9d0945`.

### W37. Alternating slope route

**Specification.** Start upper left; only right/down; neither move may occur three consecutive times. Maximize collected grid sum including start and end; return [score,number of optimal paths].

**Method.** Use grid DP carrying the previous move direction and its run length. Permit only runs of length at most two. Add both start/end rewards, maximize the score, and count every tied path.

**Implementation:** `slope_route()` in the embedded solver.

**Exact canonical answer:**

```json
[134,1]
```

This answer decrypts outer page 38; its verified plaintext SHA-256 is
`a29aece9c8a57bc8e1319156f58d8352c053466bc35ca887cbd882f62c885bae`.

### W38. Damaged manifest alignment

**Specification.** Prefix alignment operations: delete one source char, insert one target char, consume one each (zero if equal, replace cost otherwise), or consume two source and two target chars if reversed, at swap cost. Return minimum total cost.

**Method.** Use a prefix edit-distance DP with the source-supplied deletion, insertion, replacement, and reversed-pair costs. A swapped pair consumes two symbols from each sequence at once; it is not equivalent to arbitrary later transpositions.

**Implementation:** `damaged_alignment()` in the embedded solver.

**Exact canonical answer:**

```json
94
```

This answer decrypts outer page 39; its verified plaintext SHA-256 is
`1fa88954cf2bbf228de2e964a304c30fad1f5ff81dfedbb2aca0c044b79d7b71`.

### W39. Bridge opening schedule

**Specification.** Initially vertices disconnected. Undirected edge j appears at position in schedule, at time position+1. For each pair return earliest time they become connected or null.

**Method.** Insert the scheduled undirected edges into a disjoint-set structure one at a time. Record the first insertion time at which each requested pair becomes connected. Any pair still disconnected at the end remains JSON null.

**Implementation:** `bridge_schedule()` in the embedded solver.

**Exact canonical answer:**

```json
[17,23,16,13,23,11,8,17,8,13,null,15]
```

This answer decrypts outer page 40; its verified plaintext SHA-256 is
`31ff7b98a571f37b91be7e0f3ae69f2d55b2458d4c2fbfada28eefb7274afaa1`.

### W40. Quota-constrained courier assignment

**Specification.** Assign distinct couriers j to every mission i. Exactly quotas[k] assignments must have both i and j in group k. Minimize cost, tie by lexicographically smallest assignment vector. Return [cost,assignment].

**Method.** Memoize mission index, assigned-courier mask, and the tuple of group-specific quota counts. Each assignment updates a group's count only when mission and courier are both in that group. Enforce exact quotas and minimize (cost,assignment_vector).

**Implementation:** `quota_assignment()` in the embedded solver.

**Exact canonical answer:**

```json
[50,[0,4,1,3,6,2,8,7,5]]
```

This answer decrypts outer page 41; its verified plaintext SHA-256 is
`b8b623e05d6f5bb8e060fcbf12f4f14ce8d2a55438eff7daf67704849334ac6f`.

### W41. Multi-signature route

**Specification.** Travel directed edges [from,to,cost,stamp type]. Reach destination after collecting at least three different stamp types. Return [minimum cost,smallest resulting stamp mask among minimum paths].

**Method.** Expand shortest paths to (node,stamp_mask). Collect stamp bits on every edge, allowing repeated nodes when state differs. At the destination require at least three set bits; compare total cost then the numeric mask.

**Implementation:** `signatures()` in the embedded solver.

**Exact canonical answer:**

```json
[18,14]
```

This answer decrypts outer page 42; its verified plaintext SHA-256 is
`be5a1fd53e98fc311993a7f2c67951a99a5f9fe4dcbab6ac8f87fa9e5f072549`.

### W42. Ration-budget frontier

**Specification.** Choose subset with total cost at most budget. Maximize total value, then minimize total cost. Return [value,cost,number of subsets attaining both].

**Method.** Use 0/1 knapsack on exact cost with best value and a count of tied subsets. Select maximum value over allowed costs and then minimum cost. Return the subset count at that single optimum cost/value; do not add more expensive tied-value states.

**Implementation:** `ration_frontier()` in the embedded solver.

**Exact canonical answer:**

```json
[98,33,1]
```

This answer decrypts outer page 43; its verified plaintext SHA-256 is
`404b0486ca3fbada0a50889d1266bd8d79c3089102cbce29799522b3cdb95ecf`.

### W43. Five alternate escape paths

**Specification.** Directed multigraph links from,to,cost; routes cannot repeat vertices, but parallel edges are distinct. Return first five routes sorted by [total cost,lexicographic vertex sequence], including duplicate vertex sequences if links differ.

**Method.** Uniform-cost enumerate simple vertex paths from the start, keeping each parallel edge as a separate extension. Never merge queue entries solely because their vertex sequences agree. Extract the first five destination paths in cost/lexicographic sequence order.

**Implementation:** `escape_paths()` in the embedded solver.

**Exact canonical answer:**

```json
[[29,[0,1,8,6,12]],[29,[0,4,6,12]],[30,[0,4,10,11,12]],[33,[0,1,8,11,12]],[35,[0,4,8,6,12]]]
```

This answer decrypts outer page 44; its verified plaintext SHA-256 is
`5e11ca2739efcc49d1986c752faa37ddb8e120983898184375d18316d6777488`.

## 6. The archive token is not the flag

Solving W43 opens outer page 44:

```text
b'b89fee0bfd51fe1eb0df73eb2ec37871a3fdee450f746a3f677619a3ba21885a'
```

This is **64 ASCII characters**, not 32 decoded hex bytes. Its SHA-256 matches
page 44's printed digest:

```text
5e11ca2739efcc49d1986c752faa37ddb8e120983898184375d18316d6777488
```

The `sealed_archive` descriptor specifies a different keystream construction:

```python
key = hashlib.sha256(token.encode("ascii")).digest()
nonce = bytes.fromhex(descriptor["nonce"])
ciphertext = base64.b64decode(sealed_archive["data"], validate=True)
stream = b"".join(
    hmac.new(key, nonce + i.to_bytes(4, "big"), hashlib.sha256).digest()
    for i in range((len(ciphertext) + 31) // 32)
)
archive = zlib.decompress(bytes(a ^ b for a, b in zip(ciphertext, stream)))
```

The descriptor nonce is:

```text
1c0bb37de49280c0df156f9f029c3742
```

The reconstructed archive must satisfy both checks:

| Check | Recovered and expected value |
|---|---|
| Uncompressed bytes | `129686` |
| SHA-256 | `5c6344480ba85359536eec9c0f88eee089daf58d3b20b3dee116b6825d733d56` |

**HMAC is being used to generate the keystream here.** There is no separate HMAC
authentication tag in this transport. Do not describe this step as HMAC-tag verification.

## 7. Recover the initial dispatch

The restored archive is line-oriented text, not one JSON document. Parse only the
first line as JSON. For each following line, split at the **first** vertical bar:

```python
sequence, encoded = line.split(b"|", 1)
ciphertext = base64.b85decode(encoded)
```

A Base85 payload may itself contain `|`, so an unrestricted split corrupts records.

The header contains 57 chronological routing layers. Each edge is
`[prior_node,destination_node,cost,reward]`. Start at node zero before layer zero,
take one edge per layer, keep total cost at most 228, maximize total reward, and
break reward ties by the lexicographically smallest complete node sequence.

Use dynamic programming:

```text
DP[(node,cost)] = (negative_accumulated_reward, complete_node_tuple)
```

Process one layer at a time, retaining the smallest tuple for each `(node,cost)`.
After the last layer, compare all remaining tuple values. Read the glyph at each
chosen destination in its corresponding layer.

Recovered result:

```text
Maximum reward: 9804
Total cost:     228
```

Chosen destination nodes, one per layer:

```json
[3,2,1,3,0,0,2,1,1,0,0,0,1,3,0,1,0,0,3,3,2,3,1,0,1,2,2,2,0,3,1,3,3,0,3,2,1,2,0,3,0,2,1,0,0,3,1,0,2,1,1,2,0,0,3,1,1]
```

The resulting 57-character dispatch string is:

```text
DISPATCH-49B3DB2155283054E44965D0376B2853CB38D65D00662998
```

This string, not its JSON representation or digest, unlocks inner record 1.

## 8. Inner archive encryption and answer serialization

For inner sequence `q`, domain `WS`, and UTF-8 key material `previous`:

```python
seed = b"WS" + q.to_bytes(4, "big") + previous.encode("utf-8")
stream = hashlib.shake_256(seed).digest(len(ciphertext))
compressed = bytes(a ^ b for a, b in zip(ciphertext, stream))
plaintext = zlib.decompress(compressed)
```

For sequence 1, `previous` is the dispatch string. For every later sequence:

```python
previous = answer_to_case_A + "\n" + answer_to_case_B
```

Use the two cases **in printed order**, with one LF byte between them and none at
the end. The answers themselves are already canonical strings: **do not call
`json.dumps()` on them** and do not join the strings' individual characters.
All 18 puzzle records have two cases. Inner record 19 is the flag.

The solver checks complete zlib streams, not merely an output prefix. It rejects
truncation and trailing compressed-stream garbage. Some puzzles also provide
independent SHA-256 or CRC checks, which their respective solvers enforce.

## 9. All 36 inner cases

The sections follow the actual printed order. The exact one-line answers are essential
key material. Long lines must not acquire extra spaces, wrapping characters, or newlines
when copied. The solver computes them directly.

### Inner record 01

#### 01A. Sable Grammar: Fractured Dialects

**Specification.** A fictional language has three surface words per utterance. Word order can change with tense. The shared grammatical system uses distinct subject/object affixes, noun-number affixes and verb-tense affixes. Stems have variable lengths. Some plurals have irregular stems. Corpus glosses list `[subject, subject-number, verb, object, object-number, tense]`; a question mark is a missing lexical gloss. Number values are `one` or `many`. Recover the segmentation, align roles across tenses, and interpret the 32 new utterances. Every query contains at least one surface form absent from the training corpus; the necessary stem must be inferred from the other grammatical role. No outside language knowledge is needed.

Canonical answer: each six-field gloss joined by hyphens in the specified field order, with complete glosses joined by `|` in query order, lowercase.

**Observations:** `parallel-corpus.json`. Their complete contents are retained in
`recovered/inner/01.json`.

**Method.** Enumerate the six possible subject/object/verb positions separately for each tense. A candidate order must give consistent lexical mappings throughout the calibration glosses. Infer subject/object role prefixes while sharing noun forms across roles; retain irregular forms explicitly. Decode all queries using the resulting dictionary and tense order, then join six-field glosses with hyphens and queries with vertical bars.

**Important detail.** The recovered (subject,object,verb) position tuples are future=(1,2,0), past=(2,0,1), present=(0,1,2). Subject/object prefixes are qu/za. Do not impose one word order on all three tenses.

**Implementation:** `solve_sable()`.

**Exact canonical answer:**

```text
frost-one-opens-cloud-many-future|moss-many-calls-iron-one-past|stone-one-trades-oak-one-present|ember-one-carries-iron-one-present|moon-one-opens-salt-one-future|moon-one-hides-glass-one-past|glass-many-trades-moss-one-present|iron-one-calls-seed-many-present|moon-one-calls-wolf-one-past|moon-one-hides-wolf-one-present|seed-many-opens-stone-many-past|river-one-sees-seed-many-past|moon-one-forges-glass-one-future|oak-one-guards-seed-many-future|oak-one-opens-dawn-one-future|iron-one-opens-glass-many-past|frost-many-hides-oak-one-present|copper-many-carries-stone-many-future|thorn-many-calls-frost-many-past|salt-one-carries-wolf-many-past|moon-one-forges-ash-one-past|stone-many-opens-wolf-one-present|stone-one-sees-iron-many-present|glass-many-forges-frost-many-past|salt-one-sees-frost-many-present|river-many-sees-glass-many-future|moss-one-guards-wind-many-present|stone-one-marks-thorn-many-past|moon-one-sees-cloud-one-future|frost-one-trades-dawn-one-present|oak-one-hides-cloud-many-present|ash-many-forges-cloud-many-present
```

#### 01B. Mutual Preference

**Specification.** Two sets have nine fictional participants. Preferences list opposite participants in strict best-to-worst order, indexed from zero. A bijection is stable if no unmatched pair both prefer one another to their current partners. Among stable bijections minimize placement costs, then lexicographically minimize right-partner vector in left order.

Canonical answer: optimum cost, `|`, nine right indices comma-separated.

**Observations:** `preferences.json`. Their complete contents are retained in
`recovered/inner/01.json`.

**Method.** Enumerate all bijections of the nine participants. Convert each right participant's preference list into ranks. For each left participant, inspect every right partner preferred to the assigned one; reject the matching if that right partner also prefers this left participant to their assigned partner. Among stable matchings minimize the stated fee and then the complete left-to-right vector.

**Important detail.** The stable optimum has cost 1827. Stability is a hard constraint, not the objective; a cheaper assignment that contains a blocking pair is invalid.

**Implementation:** `mutual_preference()`.

**Exact canonical answer:**

```text
1827|8,7,3,5,6,1,4,0,2
```

The two answers above, joined with a single LF and no trailing LF, decrypt
inner record 2. Their joined key-material SHA-256 (an audit value calculated
by this write-up, **not** an extra hash step in decryption) is
`01e215c3ba56e33ef37ff6edb1049b5f8a7d16402921218a7e733438302dc5fb`.

### Inner record 02

#### 02A. Polyform Foundry

**Specification.** A rectangular plate with missing cells was assembled from the supplied irregular polyforms. Each shape is defined by local cells and may be rotated, reflected and translated. All pieces must be used once, must not overlap, and must cover every non-hole board cell. An anchor point lies inside its indicated piece. Recover the unique exact cover.

Canonical answer: for each piece, `id:x.y,x.y,...` with its covered global cells sorted by row then column. Join pieces in ID order by `|`. Coordinates are zero-based.

**Observations:** `foundry.json`. Their complete contents are retained in
`recovered/inner/02.json`.

**Method.** For each piece generate all distinct rotations/reflections, normalize coordinates, and translate within the plate. Keep placements covering the piece's own anchor, no hole, and no other piece's anchor. Build an exact-cover problem whose columns are usable board cells plus one column for each piece. Branch on the uncovered column with the fewest compatible rows. Require one complete cover and serialize every piece's sorted occupied cells in the prescribed order.

**Important detail.** The solution covers the usable cells of a 9x9 plate with 20 pieces. Duplicate geometric orientations must be removed or they create duplicate search solutions.

**Implementation:** `solve_polyform()`.

**Exact canonical answer:**

```text
5YAYF:8.8|6S8JS:1.8|8NR4P:0.2,0.3,0.4,0.5|9X232:3.5,4.5|AH8KX:8.2,7.3,8.3,6.4,7.4|BSJLV:1.5,1.6,2.6|C3LLQ:0.0,1.0,2.0,3.0,1.1|CDVF4:0.6,0.7,1.7,2.7,0.8,2.8|CM8GN:5.4,5.5,3.6,4.6,5.6|G69L8:4.0,5.0|GQUVJ:3.3,4.3,4.4|HL4J7:4.1,4.2,5.2,6.2,7.2|M3XSS:5.3,6.3|MSN88:6.0,7.0,8.0,5.1,6.1,7.1|NV2MA:1.3,1.4,2.4|S3DZV:2.1,1.2,2.2,2.3|TM2PT:3.1|VFUS6:8.4,6.5,7.5,8.5,7.6,8.6|XD967:4.7,3.8,4.8,5.8,6.8|ZA2YH:6.6,6.7,7.7,8.7,7.8
```

#### 02B. Single-Pass Itinerary

**Specification.** Visit fifteen fictional inspection points exactly once, from node 0 to node 14. Directed transit fees are listed; null means forbidden. Every precedence pair [a,b] requires visiting a before b. Minimize total route fee, then lexicographically smallest complete numeric node sequence among equal optima.

Canonical answer: minimum fee, `|`, complete node indices comma-separated.

**Observations:** `itinerary.json`. Their complete contents are retained in
`recovered/inner/02.json`.

**Method.** Use a Held-Karp-style memoized suffix DP keyed by visited mask and last point. A candidate next point must be unvisited, reachable by a non-null directed fee, and have all predecessors already visited. Reserve the terminal point for the last step. Compare cost and the complete route tuple.

**Important detail.** The optimum is 351, following 0,1,8,10,13,6,5,12,7,3,2,9,4,11,14.

**Implementation:** `single_pass()`.

**Exact canonical answer:**

```text
351|0,1,8,10,13,6,5,12,7,3,2,9,4,11,14
```

The two answers above, joined with a single LF and no trailing LF, decrypt
inner record 3. Their joined key-material SHA-256 (an audit value calculated
by this write-up, **not** an extra hash step in decryption) is
`d6b553bbf2b09be3b7c9c907ce74ee9fcd409b6f7dc0f548a1321bb62b615cdf`.

### Inner record 03

#### 03A. Sequence Alignment

**Specification.** Align two fictional telemetry symbol sequences. Operation M aligns the next symbol of each (cost substitution[a][b]), D consumes only the next first symbol (cost deletion[a]), and I consumes only the next second symbol (cost insertion[b]). Consume both entire sequences in order. Minimize cost, then lexicographically minimize the operation string.

Canonical answer: optimum cost, `|`, the full operation string of D,I,M.

**Observations:** `alignment.json`. Their complete contents are retained in
`recovered/inner/03.json`.

**Method.** Compute suffix alignment costs for the three operations D, I, and M using the supplied operation prices. Reconstruct from the start by trying operations in lexical order and retaining only transitions that preserve the optimal suffix cost. This yields the entire lexicographically smallest optimal operation string.

**Important detail.** The answer includes both the optimum cost and the exact operation stream; returning the distance alone cannot unlock the next page.

**Implementation:** `solve_alignment()`.

**Exact canonical answer:**

```text
142|MDDDMMMDMMMMMMMMIMMDMIMMMMMMIMMIIMMDMMMMMMMMMMMMMMMMMMMMMMMMIMMMMIMMMMMIMMMMMMMIIMMMMMMMDMMMMMMMMMMMMMDM
```

#### 03B. Coupled Placement

**Specification.** Place eleven fictional instruments bijectively at eleven sites. The placement matrix records fixed instrument-site cost (null means forbidden). Pairwise interactions incur additional cost equal to the symmetric interaction coefficient multiplied by Manhattan distance between assigned sites; count each unordered pair once. Establish the unique optimum.

Canonical answer: eleven zero-based assigned site indices in instrument order, comma-separated, `|` minimum decimal cost.

**Observations:** `placement.json`. Their complete contents are retained in
`recovered/inner/03.json`.

**Method.** Assign instruments recursively, prioritizing those with few legal sites and large interaction weights. Incremental cost includes the fixed placement and interactions with already placed instruments. Bound each remaining subproblem by a Hungarian assignment relaxation plus the minimum remaining intersite distance times remaining nonnegative interaction weights. Prune only when this bound is strictly above the incumbent, and establish uniqueness.

**Important detail.** The optimum is 7079 at placement vector 0,6,10,3,8,5,2,4,9,7,1. Pairwise interactions make this a quadratic assignment, not merely a Hungarian matching.

**Implementation:** `solve_coupled()`.

**Exact canonical answer:**

```text
0,6,10,3,8,5,2,4,9,7,1|7079
```

The two answers above, joined with a single LF and no trailing LF, decrypt
inner record 4. Their joined key-material SHA-256 (an audit value calculated
by this write-up, **not** an extra hash step in decryption) is
`c52c7b31bf09b318519a83c2e2f8cb630dc3e8cd830d55adfcd0786a5cd445eb`.

### Inner record 04

#### 04A. Postfix Scriptorium

**Specification.** A fictional postfix calculator uses unsigned eight-bit values and six operator tags forming an unknown bijection to ADD(a+b mod 256), SUB(a-b mod 256), MUL(a*b mod 256), XOR, ROL(a rotated left by b mod 8), and MIX((3a+5b) mod 256). Each operator pops the right operand, then the left operand, and pushes a result. Five complete calibration expression results were altered. Recover operator semantics from compound traces and evaluate each main expression as one ASCII byte.

Canonical answer: decoded message, `|` tag:OPNAME pairs sorted by tag, comma-separated.

**Observations:** `experiments.json`. Their complete contents are retained in
`recovered/inner/04.json`.

**Method.** Enumerate bijections of the six tags to the six byte operators. Evaluate complete postfix calibration expressions with explicit stack order and modulo-256 arithmetic. Retain mappings with the specified number of faulty examples, then evaluate the payload expressions and check the decoded bytes' CRC. Serialize the decoded message and sorted tag mapping.

**Important detail.** The recovered tag semantics are ez:ADD, ko:MIX, mi:SUB, ra:MUL, su:XOR, ve:ROL. Reversing operands changes SUB, MIX, and rotate results.

**Implementation:** `solve_postfix()`.

**Exact canonical answer:**

```text
PP2PMNZQEGS922ZS9RLWJ9NBDDLHLUUVSHU8TC2QNDM58RNG3WUW3GTPYCQ9|ez:ADD,ko:MIX,mi:SUB,ra:MUL,su:XOR,ve:ROL
```

#### 04B. Cipher Cages

**Specification.** An 8-by-8 grid uses every digit 1 through 8 exactly once per row and column. Cells are numbered row-major from zero. Each cage lists its member cells and their exact sum; repeats inside a cage are permitted when they do not violate row/column uniqueness. The sparse givens list cell indices and digits. Establish the unique complete grid.

Canonical answer: 64 digits, row-major, no separators.

**Observations:** `cages.json`. Their complete contents are retained in
`recovered/inner/04.json`.

**Method.** Create 64 bounded integer variables for an 8x8 Latin square. Require digits 1..8, pairwise distinction in each row and column, all givens, and every cage sum. Do not add an unrequested distinctness constraint within cages. Solve via the Z3 C interface; then exclude the entire found board and verify UNSAT to establish uniqueness.

**Important detail.** The output is the row-major 64-digit board, without spaces or separators. The standalone script uses a shared Z3 library, not a separate SMT executable.

**Implementation:** `solve_cages()`.

**Exact canonical answer:**

```text
4186352726715348372861547563428164528713123478655847163283152476
```

The two answers above, joined with a single LF and no trailing LF, decrypt
inner record 5. Their joined key-material SHA-256 (an audit value calculated
by this write-up, **not** an extra hash step in decryption) is
`cd99092d2584cce733a372ca066d38244768aba9876807c8db2524e20568ce69`.

### Inner record 05

#### 05A. Black Pendulum: Phantom Clock

**Specification.** The instrument follows exact fixed-point mechanics: on tick t, update `v=v+impulse[t]-floor(x/d)` then `x=x+v`. Its secondary sensor samples positions after updates, but the recorded tick has an unknown constant shift k: a record labeled t measures physical tick t+k. A sensor reading is `gain*x+bias`; six readings were replaced by arbitrary different values. The terminal physical position is trusted. All unknown integer bounds and admissible gains appear in the file. Recover the initial state, divisor, terminal velocity, clock shift, sensor gain and bias, and the false readings.

Canonical answer: `initial_x,initial_v,d,final_v,k,gain,bias|` followed by the six corrupted recorded ticks sorted numerically, comma-separated.

**Observations:** `sensor.json`. Their complete contents are retained in
`recovered/inner/05.json`.

**Method.** Enumerate the allowed divider and terminal velocity, then reverse mechanics exactly. From (x_new,v_new), recover x_old=x_new-v_new and v_old=v_new-impulse[t]+floor(x_old/d). Keep candidates satisfying initial bounds. Fit the shifted linear secondary sensor using repeated exact slopes and intercepts, reject candidates with the wrong fault count, and report bad observation indices.

**Important detail.** Integer floor division, including negative positions, is essential. The recovered tuple is -150,-13,26,-38,0,5,-402, with faulty indices 12,40,44,76,84,96.

**Implementation:** `solve_pendulum()`.

**Exact canonical answer:**

```text
-150,-13,26,-38,0,5,-402|12,40,44,76,84,96
```

#### 05B. Red Dispatch: Shared Rig

**Specification.** Fourteen tasks must be performed by seven fictional crews, exactly two tasks per crew, in chosen order. Every task is executed exactly once. The first task begins at max(job earliest, crew ready + initial travel). Its finishing time is start plus duration. The second task begins at max(second earliest, first finish + ordered transfer time). A task must finish by its latest_finish. Fees are crew/job-specific, and null means forbidden. An equipment-marked task reserves the single shared rig at every integer time in [start,finish); rig reservations may never overlap between crews. Start times follow these earliest-start formulas, with no discretionary waiting. Total cost = both fees + the ordered transfer fee + initial travel time times travel_charge, summed across crews. Minimize cost, breaking ties by the lexicographically smallest ordered-pair vector in crew ID order.

Canonical answer: `C00:Jxx>Jyy|C01:Jxx>Jyy|...|C06:Jxx>Jyy|total-cost`, without spaces.

**Observations:** `schedule.json`. Their complete contents are retained in
`recovered/inner/05.json`.

**Method.** Enumerate each crew's feasible ordered two-job schedules with the stated earliest-start formula, setup/travel charges, transfer times, and finish windows. Encode rig use as occupied integer-time bits for half-open intervals. A branch-and-bound exact cover chooses one pair per crew, each job once, and no rig overlap. Use the sum of cheapest still-compatible options as a lower bound, but compare full crew-order pair vectors for cost ties.

**Important detail.** The minimum cost is 10143. Equipment occupancy is shared globally; independent per-crew optima can overlap the rig and are not sufficient.

**Implementation:** `shared_rig()`.

**Exact canonical answer:**

```text
C00:J05>J09|C01:J08>J12|C02:J01>J06|C03:J04>J02|C04:J00>J03|C05:J13>J10|C06:J07>J11|10143
```

The two answers above, joined with a single LF and no trailing LF, decrypt
inner record 6. Their joined key-material SHA-256 (an audit value calculated
by this write-up, **not** an extra hash step in decryption) is
`8adfa79c048b4f0ffbcedbb5a43ef6c839b9c237fc0f362996c281e3011e9dc6`.

### Inner record 06

#### 06A. Twofold Inventory

**Specification.** A fictional inventory records two exact integer measurements per object, together with a class label. A surviving audit provides total mass, total flux, and exact count from each of the five classes for the selected shipment. Identify the unique subset matching all constraints.

Canonical answer: selected object IDs sorted ascending and comma-separated.

**Observations:** `inventory.json`. Their complete contents are retained in
`recovered/inner/06.json`.

**Method.** Split the inventory in half and enumerate each half's subsets with total mass, flux, class-count vector, and selected-ID mask. Store one half indexed by its exact totals and look up the complementary totals for the other half. Check uniqueness and output sorted selected IDs.

**Important detail.** The recovered subset contains 17 items. Exact audit totals and every class quota are required, not just one checksum.

**Implementation:** `solve_inventory()`.

**Exact canonical answer:**

```text
M00,M05,M06,M07,M12,M14,M15,M16,M18,M19,M20,M23,M25,M28,M29,M31,M33
```

#### 06B. Factory Interlock

**Specification.** Five fictional jobs have three ordered operations `[machine,duration]`. Each machine performs one at a time. Build a dispatch sequence by selecting a job's next operation, scheduling it at max(job ready,machine ready), and updating both to completion. Every operation must appear. Minimize makespan, then select lexicographically smallest full dispatch sequence of job indices.

Canonical answer: minimum makespan, `|`, fifteen zero-based job indices comma-separated.

**Observations:** `job-shop.json`. Their complete contents are retained in
`recovered/inner/06.json`.

**Method.** Search dispatch sequences of next-unfinished job operations. The state contains per-job progress, per-job ready times, and machine ready times. Each operation starts at max(job_ready,machine_ready). Use machine-load and remaining-job-work lower bounds; search makespan thresholds upward and try job numbers in increasing order, memoizing failed states. The first sequence at the first feasible bound is the required lexicographic optimum.

**Important detail.** The minimum makespan is 22, equal to the initial machine-load lower bound. No discretionary idle time is introduced.

**Implementation:** `factory_interlock()`.

**Exact canonical answer:**

```text
22|0,1,0,1,2,3,0,1,4,3,4,2,2,3,4
```

The two answers above, joined with a single LF and no trailing LF, decrypt
inner record 7. Their joined key-material SHA-256 (an audit value calculated
by this write-up, **not** an extra hash step in decryption) is
`f94984b6b3c54a4a0b8765f43a1226552e1f550b59fb97389c9eb1eb3d4bf4d7`.

### Inner record 07

#### 07A. Trajectory Forge

**Specification.** Anonymous exact two-dimensional detections contain fictional objects executing discrete constant acceleration, background clutter, and missing samples. The target and a false track share the known position at tick zero. Each axis obeys `position(t)=x0+v*t+a*t*(t-1)/2`. Initial velocity and acceleration lie within the listed bounds. Only the genuine anchored trajectory has a detection at every recorded tick. Recover its six parameters and all of its coordinates at the listed ticks.

Canonical answer: `x0,y0,vx,vy,ax,ay|` then all target coordinates as `x,y` pairs joined by semicolons in chronological frame order.

**Observations:** `tracks.json`. Their complete contents are retained in
`recovered/inner/07.json`.

**Method.** Use the exact discrete motion law p(t)=p0+v*t+a*t*(t-1)/2. For every candidate point pair in two nonzero-time frames, solve the 2x2 system for v and a by integer determinants, requiring exact divisibility and the printed bounds. Then require the predicted position in every frame; reject tracks missing even one required observation.

**Important detail.** The unique track starts at (761,498), with velocity (-4,7) and acceleration (-2,2). It is present in all eleven frames.

**Implementation:** `trajectory_forge()`.

**Exact canonical answer:**

```text
761,498,-4,7,-2,2|761,498;743,525;691,589;581,714;343,973;-49,1389;-1043,2425;-2317,3738;-4787,6265;-7793,9325;-11669,13258
```

#### 07B. Latent Channel

**Specification.** A monitoring decoder assigns one hidden state per observation. Transition i to j costs transition_cost[i][j]; assigning observed symbol o to state j costs emission_cost[j][o]. The predecessor before observation zero is start and the final hidden state must equal terminal. Minimize total cost, resolving ties by the lexicographically smallest full state path.

Canonical answer: optimum decimal cost, `|`, full hidden-state label sequence using the supplied state alphabet.

**Observations:** `automaton.json`. Their complete contents are retained in
`recovered/inner/07.json`.

**Method.** Apply Viterbi dynamic programming to the observed symbol stream. Retain (total_cost,full_label_path) for each hidden state, including the required initial transition and emission costs. Select the required terminal state and use full-string comparison for cost ties.

**Important detail.** The minimum cost is 839. A greedy minimum-emission state sequence need not minimize transition-plus-emission cost.

**Implementation:** `solve_latent()`.

**Exact canonical answer:**

```text
839|EEDADDEEHCHBCGEFGDDDDHBBCHCEHGHHEDDHBBCEGEHHCHFGHGHHEGHHHEFFEHCGFFBCGEDEEGEHFGHBCCHHHBBCEEHHADCEFGEHHFEDDAADDEGEADGHCHECGEDEHBCCADGCGCEHFGEGHHCEGHHHCCHBBBCHCHFEGCHCHFAEFFDDADDDHGEH
```

The two answers above, joined with a single LF and no trailing LF, decrypt
inner record 8. Their joined key-material SHA-256 (an audit value calculated
by this write-up, **not** an extra hash step in decryption) is
`3f0ffbe2b058653f2cd50d7483cec066086e1acc5248c8e55bc897f104e2382c`.

### Inner record 08

#### 08A. State Bus

**Specification.** Each row lists state,input,output,next-state. Every state has a distinct input-to-output bijection. Target input began at state zero.

Canonical answer: input symbols with no separators.

**Observations:** `observations.json`. Their complete contents are retained in
`recovered/inner/08.json`.

**Method.** Invert every trusted per-state table entry as (state,output)->(input,next_state). Starting at state zero, consume the target outputs and reconstruct input symbols one by one. Verify SHA-256 of the exact recovered input string.

**Important detail.** The state's current value must be updated after every symbol; one global byte substitution would be wrong.

**Implementation:** `solve_statebus()`.

**Exact canonical answer:**

```text
2021311232221020002213012120110230330001211301202122123021102123320113322221300102003
```

#### 08B. Balanced Severance

**Specification.** Partition the fictional graph's vertices into two sets of eleven. Vertex zero lies on the left. Every quota group imposes its exact count of left vertices. Each weighted edge contributes its weight iff its endpoints are on opposite sides. Minimize the total cut weight, then choose the lexicographically smallest ascending left vertex vector among ties.

Canonical answer: minimum cut cost, `|`, left vertex indices in ascending decimal comma-separated order.

**Observations:** `partition.json`. Their complete contents are retained in
`recovered/inner/08.json`.

**Method.** Enumerate the ten other vertices joining vertex zero on the eleven-vertex left side. Use bitmasks to reject every quota violation before computing the weighted cut. Compare cut cost and the sorted left-side tuple.

**Important detail.** The exact optimum is 1472 with left side 0,2,3,4,9,10,12,13,16,17,18. There are 824 quota-feasible partitions.

**Implementation:** `solve_severance()`.

**Exact canonical answer:**

```text
1472|0,2,3,4,9,10,12,13,16,17,18
```

The two answers above, joined with a single LF and no trailing LF, decrypt
inner record 9. Their joined key-material SHA-256 (an audit value calculated
by this write-up, **not** an extra hash step in decryption) is
`3368c38eada2f3415dba8a91eb6552f1ee4dbe2e4acd3f9400265cd3996aa0e8`.

### Inner record 09

#### 09A. Matching Vault

**Specification.** Two anonymous fictional registries describe the same 23 objects. Each left record has five canonical integer channels. The right registry applies an unknown axis permutation, independent signs and fixed offsets, then corrupts one arbitrary channel of each record. Two calibration vectors are additionally damaged. Infer the axis transform and uniquely match records by agreement on the other four channels.

Canonical answer: sorted left records as `leftID:rightID`, comma-separated.

**Observations:** `left-register.json`, `right-register.json`. Their complete contents are retained in
`recovered/inner/09.json`.

**Method.** For each exported axis, try each canonical axis and both signs. Vote for the fixed offset across calibration vectors; select a uniquely best mapping, then verify the exact number of damaged calibration vectors and the axis permutation. Transform each left signature and identify its unique right counterpart agreeing on exactly the four uncorrupted channels. Verify a bijection and sort by left ID.

**Important detail.** Do not demand equality in all five channels: one signature channel per right record is deliberately wrong.

**Implementation:** `solve_matching()`.

**Exact canonical answer:**

```text
4CFBEC4:B2DET6A,4FFEP4R:EQYLETG,5Q67WCA:ZF8R7RG,7MXAWBT:59V7WW7,7S7MA5Q:J7R8YVA,9T7ACGF:4L9J995,A4WLK5G:WUJB94U,ARN6F3K:RXUYJFG,CV7GDSS:25FDQVJ,D4LJY7H:LBVB5UF,F44957U:2QYM2ZS,FXNWSHU:8MC3XGY,GJKGW65:RECUCHB,KRNJM8W:ANC7SUZ,LC445LQ:64TG9ED,QKTHGXW:G3HCC4Y,QQGJGWC:VLK74QW,R34TWWA:2PGLLAC,R8TBTAD:8N4SLVF,SFNCM32:PJP2RDN,UZ7N3SW:3CL2FA2,W9D2T8D:JD83F9X,WK6LR3K:U5DZAZK
```

#### 09B. Interference Spectrum

**Specification.** Assign every fictional transmitter a channel 0 through 3. Transmitters joined by an interference edge must use different channels. Assignment costs are given per vertex and channel. Minimize total cost and then lexicographically smallest full channel vector in vertex order.

Canonical answer: optimum cost, `|`, the 21 assigned channel digits without separators.

**Observations:** `spectrum-graph.json`. Their complete contents are retained in
`recovered/inner/09.json`.

**Method.** Use exact constraint search over four-channel domains. Select an unassigned vertex with the smallest remaining domain, breaking by higher degree. Assign a channel, delete it from adjacent domains, and prune if cost plus each remaining vertex's cheapest available channel exceeds the incumbent. Keep equal-cost branches to enforce the full-vector lexicographic tie-break.

**Important detail.** The optimum cost is 714 and the channel vector is 313011210303332003213.

**Implementation:** `solve_interference()`.

**Exact canonical answer:**

```text
714|313011210303332003213
```

The two answers above, joined with a single LF and no trailing LF, decrypt
inner record 10. Their joined key-material SHA-256 (an audit value calculated
by this write-up, **not** an extra hash step in decryption) is
`8b22ae8c223e204778609b25a9edd1da1fe75b6888cd1a274f4755538b87e849`.

### Inner record 10

#### 10A. Numbered Shares

**Specification.** Position fields are x²+17x+9 and x³+3x mod p for x in [1,100]. The third is a degree-11 polynomial, with nine altered observations.

Canonical answer: constant-first coefficients comma-separated.

**Observations:** `observations.json`. Their complete contents are retained in
`recovered/inner/10.json`.

**Method.** Recover x from the pair (x^2+17x+9,x^3+3x) using a lookup for x=1..100 in F65537. Apply Berlekamp-Welch: with a monic degree-nine error locator E and numerator Q of degree at most twenty, impose Q(x)=y*E(x) on every row. Solve the linear system modulo p, divide Q by E, require zero remainder and exactly nine mismatches, and verify the answer digest.

**Important detail.** The answer contains twelve polynomial coefficients, constant term first. The two position channels are labels, not extra noisy polynomial outputs.

**Implementation:** `solve_numbered()`.

**Exact canonical answer:**

```text
59226,34299,27969,61061,65421,52972,25783,63153,35862,58017,40496,8964
```

#### 10B. Frozen Recurrence

**Specification.** Each independent experiment starts with eleven exact seed values, oldest first, then evolves according to one common linear recurrence modulo the stated prime. The recurrence multiplies prior values newest-first by eleven unknown coefficients. Exactly one of the seven post-seed recorded values per trace is altered in the observation log; it does not affect real recurrence evolution. Identify the recurrence and predict 32 subsequent samples for the new exact seed.

Canonical answer: eleven recurrence coefficients, newest first and comma-separated, `|`, then the 32 forecast residues in chronological order, comma-separated.

**Observations:** `recurrence.json`. Their complete contents are retained in
`recovered/inner/10.json`.

**Method.** Use only trusted seed values as predictors. Deterministically sample eleven traces and solve their first post-seed equations for the eleven recurrence coefficients. For each candidate regenerate all seven true post-seed samples in every trace, rather than feeding observed corrupted values back into the recurrence. Accept only if exactly one observed post-seed value disagrees per trace. Forecast 32 values from the separate exact terminal seed.

**Important detail.** The recovered model validates against all 70 traces. Coefficients are newest-first; seed values are oldest-first.

**Implementation:** `solve_frozen()`.

**Exact canonical answer:**

```text
41107,33575,21518,3631,56417,34471,21763,60392,38501,22604,5621|63257,21333,30408,13232,10471,10968,24322,38191,35150,25512,35798,16115,40589,50546,65118,32932,28607,51839,45368,58209,49910,37750,2025,36319,50965,1959,45379,54308,60601,15393,40200,48880
```

The two answers above, joined with a single LF and no trailing LF, decrypt
inner record 11. Their joined key-material SHA-256 (an audit value calculated
by this write-up, **not** an extra hash step in decryption) is
`53d0bbeb13083fb97225b357ccc75b3a8d7d30cecf046d4de784a077ca04fc27`.

### Inner record 11

#### 11A. State Echo

**Specification.** An offline finite-state encoder emits one byte per input symbol and updates its hidden state. Its behavior is deterministic for each (state,input). There are no individual transition traces. The compound calibration includes repetitions where some second emitted bytes are wrong; all first emissions are trusted. Outputs for the four inputs are distinct within each state, and each state has a different output signature. Infer the complete Mealy transition table by comparing compound experiments and reconstruct the recorded input string. The final state and CRC are trusted.

Canonical answer: the complete input stream, followed by `|` and lowercase SHA-256 of the transition table serialized as newline-separated `state,input,output,nextstate` records (state ascending, input alphabet order, decimal output, no final newline).

**Observations:** `compound-traces.json`, `recording.json`. Their complete contents are retained in
`recovered/inner/11.json`.

**Method.** Recover each (state,input) output from trusted first emissions. For each possible transition, compare repeated second emissions against the already recovered output signatures and select a unique best successor state. Replay every compound experiment, requiring any output mismatch only in position one and the exact terminal state. Decode the payload, verify its terminal state/CRC, and hash the sorted transition-table serialization.

**Important detail.** All 704 calibration traces replay; 175 second emissions are corrupted. The answer also includes the transition-table SHA-256, not only the recovered A/B/C/D stream.

**Implementation:** `solve_stateecho()`.

**Exact canonical answer:**

```text
CDADBBBABBCDADCDBADADBDBDBAADDBDBABBDACAADBCBCBCACBBCCADAADDACABBBADADADCBDBCCBBDAABBAACCACBAACABBADCCADADCCBBBDBDAAADDBCBDBBCDDCACDCDCCAADABDCBCAABACAACCDAACADBBDDDDBCBBAAACBDBCDABCCCDBADABDDCDBBCDADACBDDBBDCAABCCADDDAB|5df7b2fa52d49f406d52f81780fd5fec7f220d2b456da50ab4244efffce91624
```

#### 11B. Threefold Budget

**Specification.** Select a subset of fictional items. Each has three nonnegative costs and positive benefit. The sum in each cost dimension may not exceed its corresponding budget. Maximize total benefit, breaking ties by the lexicographically smallest sorted selected-ID list.

Canonical answer: optimum benefit, `|`, selected item IDs in ascending comma-separated order.

**Observations:** `budgets.json`. Their complete contents are retained in
`recovered/inner/11.json`.

**Method.** Form a binary optimization variable per item. Maximize total benefit subject to the three cost-budget inequalities. After proving the optimum, fix benefit to that value and maximize the binary significance of earlier IDs to obtain the lexicographically smallest sorted selected-ID list. Positive item values rule out an equal-benefit proper-prefix ambiguity. Require solver success and recheck the chosen integer totals.

**Important detail.** The optimum benefit is 1253 with B05,B08,B12,B15,B16,B18,B19,B20. SciPy's MILP solver is used with zero relative gap.

**Implementation:** `solve_budget()`.

**Exact canonical answer:**

```text
1253|B05,B08,B12,B15,B16,B18,B19,B20
```

The two answers above, joined with a single LF and no trailing LF, decrypt
inner record 12. Their joined key-material SHA-256 (an audit value calculated
by this write-up, **not** an extra hash step in decryption) is
`328a0fcc7b109af8c55bf32371b614624cebb8f5dcff08fa1c2b2094c0f557e2`.

### Inner record 12

#### 12A. Hidden Dendrite

**Specification.** A fictional hierarchical branching structure produces an ultrametric dissimilarity between leaf markers: each pair reports the positive height of its most recent common ancestor. All internal merge heights are distinct. The structure is binary. Seven shuffled measurements exist for each pair, including two altered values. Reconstruct the complete hierarchy and establish all internal merge heights. A cluster is represented by the full set of descendant leaf IDs.

Canonical answer: each internal merge as `height:leaf,leaf,...` with leaf IDs sorted ascending, all merges joined by semicolons in increasing height order.

**Observations:** `echo-ranges.json`. Their complete contents are retained in
`recovered/inner/12.json`.

**Method.** Group the seven replicates for each unordered leaf pair and recover the value appearing five times. Sort distinct merge heights, joining the two clusters separated by each height. Record the complete descendant leaf set at every merge. Independently reconstruct every pair's inferred common-ancestor height and compare it with all recovered pair distances.

**Important detail.** The 32 leaves yield 31 binary merges and 496 verified pairwise distances. The answer is sorted by numeric merge height.

**Implementation:** `solve_dendrite()`.

**Exact canonical answer:**

```text
10:L00,L20;13:L24,L31;24:L07,L15;39:L07,L15,L29;46:L02,L06;60:L01,L26;72:L07,L15,L16,L29;79:L01,L04,L26;82:L21,L22;94:L14,L17;102:L02,L06,L10;110:L12,L30;113:L13,L14,L17;121:L00,L20,L23;129:L00,L20,L23,L25;141:L02,L06,L10,L27;155:L00,L12,L20,L23,L25,L30;167:L13,L14,L17,L18;177:L07,L11,L15,L16,L29;190:L03,L19;200:L01,L04,L26,L28;211:L05,L09;217:L01,L04,L13,L14,L17,L18,L26,L28;221:L05,L09,L21,L22;231:L00,L02,L06,L10,L12,L20,L23,L25,L27,L30;243:L00,L02,L06,L07,L10,L11,L12,L15,L16,L20,L23,L25,L27,L29,L30;249:L01,L03,L04,L13,L14,L17,L18,L19,L26,L28;256:L00,L02,L06,L07,L08,L10,L11,L12,L15,L16,L20,L23,L25,L27,L29,L30;268:L00,L02,L06,L07,L08,L10,L11,L12,L15,L16,L20,L23,L24,L25,L27,L29,L30,L31;282:L01,L03,L04,L05,L09,L13,L14,L17,L18,L19,L21,L22,L26,L28;291:L00,L01,L02,L03,L04,L05,L06,L07,L08,L09,L10,L11,L12,L13,L14,L15,L16,L17,L18,L19,L20,L21,L22,L23,L24,L25,L26,L27,L28,L29,L30,L31
```

#### 12B. Fragmented Seating

**Specification.** Ten fictional attendees occupy distinct linear slots numbered zero through nine. Each two-person observation is exact: distance = absolute slot difference, before = a strictly earlier than b, parity = absolute difference modulo 2, gap = minimum absolute difference. Reconstruct the unique arrangement.

Canonical answer: ten attendee IDs from slot zero through nine, comma-separated.

**Observations:** `seating.json`. Their complete contents are retained in
`recovered/inner/12.json`.

**Method.** Assign each attendee an integer position 0..9 and require all positions distinct. Encode exact distance, strict precedence, distance parity, and minimum-gap observations. Solve once, then forbid the full position assignment and verify no second arrangement exists. Serialize attendee IDs by position, not by name.

**Important detail.** The unique order begins LRHMEV,VBU3XW,6D9486 and ends 995VAY,L6J9VU,D63KGA.

**Implementation:** `solve_seating()`.

**Exact canonical answer:**

```text
LRHMEV,VBU3XW,6D9486,HXE7KS,SXYC2S,32FSMH,X5XNLG,995VAY,L6J9VU,D63KGA
```

The two answers above, joined with a single LF and no trailing LF, decrypt
inner record 13. Their joined key-material SHA-256 (an audit value calculated
by this write-up, **not** an extra hash step in decryption) is
`002efaa3a8359f7d001372f1b3ea7f59fe0aa3138acce089a3e4d1c5f2efbef0`.

### Inner record 13

#### 13A. Weighted Syntax

**Specification.** A fictional parser uses weighted binary rules `[parent,left,right,cost]` and leaf costs indexed `[nonterminal][observed terminal]`. Build a full binary parse spanning the terminal sequence in order, with specified root. A leaf is `A(0)` or equivalent, a branch `A(left,right)`. Minimize total rule and leaf cost, then choose lexicographically smallest serialized tree.

Canonical answer: optimum cost, `|`, parse tree with no spaces.

**Observations:** `parse.json`. Their complete contents are retained in
`recovered/inner/13.json`.

**Method.** Use weighted CYK-style interval DP. Initialize every nonterminal's leaf cost at each observed terminal. For every span, rule, and split, combine the two child costs with the rule cost and serialize the candidate tree. Compare (cost,serialized_tree), and select the specified root on the full span.

**Important detail.** The minimum parse cost is 124. Lexical tree ordering must be applied to the serialization, not to a numeric split index alone.

**Implementation:** `solve_syntax()`.

**Exact canonical answer:**

```text
124|A(C(C(C(C(C(C(C(C(C(A(3),D(A(2),D(A(2),D(0)))),D(A(2),D(0))),D(A(3),D(1))),D(A(3),D(0))),D(A(2),D(A(3),D(0)))),D(0)),D(0)),D(0)),D(A(2),D(1))),B(A(3),B(A(2),B(A(3),B(0)))))
```

#### 13B. Ivory Mosaic: Missing Runs

**Specification.** Reconstruct a 24-by-24 nonogram. Runs describe positive lengths of consecutive filled cells, in order, separated by at least one empty cell. A null is an erased positive run length. Every line retains its total filled-cell count. Seven rows and seven columns have two missing run lengths each. The four quadrant counts are in top-left, top-right, bottom-left, bottom-right order. Two additional counts are the main and anti-diagonals. All remaining clues and counts are exact. The combined constraints establish a unique board.

Canonical answer: 576 binary digits, row-major, 1 for filled and 0 for empty.

**Observations:** `damaged-clues.json`. Their complete contents are retained in
`recovered/inner/13.json`.

**Method.** For each damaged row/column enumerate positive erased-run lengths whose sum matches that line's retained total. Enumerate legal placements with at least one separating empty cell. Propagate forced cells between row and column pattern domains, plus quadrant and diagonal total constraints. Branch on a constrained line/pattern or balanced cell split; search far enough to prove exactly one board.

**Important detail.** The solution is a row-major 576-bit string. The supplied case required 23 search nodes after propagation.

**Implementation:** `solve_nonogram()`.

**Exact canonical answer:**

```text
100011011001111101111100011100010110010010100110101100010000000001000110110011001010101101110101100010100111010001111110001000101010101111111100011110011100100101010001100111011010110001111100101011101011101110100001110100111001010100110100101001110001101110111000111011110000110100101101100110110010010000101110111111011111101101101100110110010100000011100001001011011111111100011101011111001100100111010101000010000011111011100110101101110111001110001001101110101010001101011100110101001111010110100001101100001101100010101001000100001000110101010101100010010000101100111011
```

The two answers above, joined with a single LF and no trailing LF, decrypt
inner record 14. Their joined key-material SHA-256 (an audit value calculated
by this write-up, **not** an extra hash step in decryption) is
`899efb5ce81c0a3448881ae89d233b34e1705858e7d0646ef9667133888c2593`.

### Inner record 14

#### 14A. Network Projection

**Specification.** An unknown unweighted undirected network with no self-loops transmits the sum of input probe values at each vertex's adjacent vertices. The exported measurement bus permutes canonical vertex positions. Two complete label-calibration observations are damaged, and each output channel has sparse false probe measurements. Recover the entire edge list and export permutation.

Canonical answer: edges as `Vxx>Vyy` with smaller ID first, sorted and comma-separated, `|` canonical zero-based indices in exported slot order, comma-separated.

**Observations:** `network.json`. Their complete contents are retained in
`recovered/inner/14.json`.

**Method.** Recover the exported vertex permutation by voting over label-calibration comparisons and verify that exactly two complete label observations are bad. Undo that bus permutation. Repeatedly solve square subsets of the probe system; round candidate coefficients only when they are near integers, require binary entries and no self-loop, and check each candidate against all probe tests within the corruption bound. Finally require a symmetric adjacency matrix.

**Important detail.** The recovered graph has 54 edges on 25 nodes. All 75 probe tests are used for the exact residual checks; the linear solve alone is not accepted as evidence.

**Implementation:** `solve_network()`.

**Exact canonical answer:**

```text
V00>V01,V00>V16,V01>V02,V01>V05,V02>V03,V02>V08,V02>V19,V03>V04,V03>V09,V03>V15,V03>V20,V03>V23,V04>V05,V04>V13,V04>V15,V05>V06,V05>V09,V06>V07,V06>V09,V06>V10,V06>V16,V06>V23,V07>V08,V07>V12,V08>V09,V08>V14,V09>V10,V09>V11,V09>V20,V09>V22,V10>V11,V11>V12,V12>V13,V12>V18,V12>V23,V13>V14,V13>V18,V13>V22,V13>V23,V14>V15,V14>V18,V14>V21,V15>V16,V15>V18,V15>V21,V15>V22,V16>V17,V17>V18,V18>V19,V19>V20,V20>V21,V21>V22,V22>V23,V23>V24|15,17,14,9,24,6,7,8,11,3,13,19,16,22,12,1,4,20,23,2,0,10,5,18,21
```

#### 14B. Blackout Timetable

**Specification.** A fictional transit network's gate schedule file was lost. For a gate with unknown period p, phase a and open span s, departure t is legal exactly when `(t-a) mod p < s`. Phase is canonical in [0,p); span is a positive integer less than p. Calibration tests contain the stated number of false binary observations per gate. Infer each schedule. Route starts at the first node at tick zero, visits both listed checkpoints, ends at the last node and must use all four colors within the resource and deadline budgets. Edge records are `[id,origin,destination,toll,duration,energy,risk,color,gate]`. Wait until the earliest legal departure. Changing edge color incurs change_fee, first color incurs no fee. The first checkpoint grants a voucher used exactly once on a later edge of permit_color, reducing that toll by permit_discount, floored at zero. Minimize toll, then arrival, then lexicographic node sequence, then voucher edge ID.

Canonical answer: gate schedules `tag:period,phase,span` in tag order joined by semicolons, `|`, route nodes joined by `>`, `|voucher-edge-ID|cost|arrival`.

**Observations:** `gate-experiments.json`, `network.json`. Their complete contents are retained in
`recovered/inner/14.json`.

**Method.** Enumerate every allowed (period,phase,span) for each gate and retain only schedules with exactly the stated false-test count. The network is forward-only; disallow edges skipping a required checkpoint. Use branch-and-bound routing with state including node, last color, used-color mask, voucher state, arrival, energy and risk. A memoized relaxed shortest-path cost provides an admissible bound. Normal departure is immediate if (t-phase) mod period<span, otherwise the start of the next open period. Allow the voucher only after the first checkpoint and only on its permitted color.

**Important detail.** The optimal route is N00>N04>N09>N11>N18>N20>N24>N31>N35. Voucher Q103 reduces its cost to 149; arrival is 40. Equal-cost paths must still be checked for arrival, node-sequence, then voucher-ID ties.

**Implementation:** `blackout_timetable()`.

**Exact canonical answer:**

```text
G00:3,0,1;G01:9,7,4;G02:8,5,1;G03:4,0,2;G04:5,4,4;G05:7,1,4;G06:7,5,1;G07:6,0,5;G08:7,3,2|N00>N04>N09>N11>N18>N20>N24>N31>N35|Q103|149|40
```

The two answers above, joined with a single LF and no trailing LF, decrypt
inner record 15. Their joined key-material SHA-256 (an audit value calculated
by this write-up, **not** an extra hash step in decryption) is
`117270c600a05de2e8a491d68fdf35941959b2f5e030aa91d58c817cbe43aa5e`.

### Inner record 15

#### 15A. Serial Operators

**Specification.** Every letter denotes an unknown affine bijection over F65537. The ordered operation sequence acted on an unknown initial cell.

Canonical answer: decimal initial cell.

**Observations:** `observations.json`. Their complete contents are retained in
`recovered/inner/15.json`.

**Method.** Fit y=a*x+b modulo 65537 separately for each operator label using all probes. In reverse program order apply x=(y-b)*inverse(a) modulo p. Verify SHA-256 of the decimal initial value.

**Important detail.** The recovered initial cell is 24833.

**Implementation:** `solve_serial()`.

**Exact canonical answer:**

```text
24833
```

#### 15B. Nonlinear Parity

**Specification.** A fictional eight-bit permutation implements eight Boolean output functions, each of algebraic degree at most two. Samples give input and output byte integers, some containing one wrong output bit. The recorded message underwent the same permutation without errors. Infer each Boolean function in algebraic normal form, establish the full inverse permutation and recover ASCII plaintext. Bit zero is least significant.

Canonical answer: message, `|`, permutation outputs for inputs 0 through 255 as concatenated lowercase hex bytes.

**Observations:** `logic-samples.json`. Their complete contents are retained in
`recovered/inner/15.json`.

**Method.** Represent each degree-at-most-two Boolean output as 37 ANF terms: constant, eight single input bits, and 28 pairwise products. Deterministically sample full-rank feature systems and solve over F2, treating all output bits as packed right-hand sides. Retain each output bit's best residual model across all examples. Build all 256 truth-table outputs, require a permutation, invert it, decrypt the byte stream, and check CRC32.

**Important detail.** Recovered per-output-bit disagreement counts are 5,4,5,4,2,6,5,0. The canonical answer includes the full 256-byte forward permutation in lowercase hex.

**Implementation:** `solve_nonlinear()`.

**Exact canonical answer:**

```text
GZY37YKRCFGCLABLAMT7SBUBHMY8R8ZVC7MEPPQ6VLGM9LR2BBQ3JWYLWUZXZMMXBQ9D6CGKNGCNLGPB|e1e0f1f061467156c1c0d1d041665176e9caf9da484d585dc9ead9fa686d787da1a0b1b0210631168180919001261136a98ab99a080d181d89aa99ba282d383de3a2f3b273146304c382d39253344324eb88fb985a1f4a0fcba8dbb87a3f6a2fb3f2a3e22344335493d283c203641374bbd8abc80a4f1a5f9bf88be82a6f3a7fe5e6f5f647625772c5c6d5d667427752edccfddc6e697e79cdecddfc4e495e59a5a6b5b6072217328586959627023712ad8cbd9c2e293e398dac9dbc0e091e19e7a4f7b455304520c784d79475106500ef8eff9e7c3b6c2bcfaedfbe5c1b4c0bb7f4a7e40560157097d487c425403550bfdeafce2c6b3c7b9ffe8fee0c4b1c5b
```

The two answers above, joined with a single LF and no trailing LF, decrypt
inner record 16. Their joined key-material SHA-256 (an audit value calculated
by this write-up, **not** an extra hash step in decryption) is
`4239e698f13041e462dcdf85a5076c50fecf49be666fed53c1156e42f92825e7`.

### Inner record 16

#### 16A. Fracture Plane

**Specification.** A fictional convex 56-sided plate must be partitioned into triangles using noncrossing diagonals. Boundary segments are free; diagonal weights are supplied. Use exactly n-3 internal diagonals and minimize their sum. Resolve ties by lexicographic order of the sorted endpoint pairs.

Canonical answer: optimum cost, `|`, all internal diagonals as `i-j`, sorted numerically by first then second endpoint, comma-separated.

**Observations:** `polygon.json`. Their complete contents are retained in
`recovered/inner/16.json`.

**Method.** Use polygon interval DP. For span (i,j), try each third vertex k of triangle (i,k,j). Add the two child subproblem costs and the edges (i,k),(k,j) only when they are internal diagonals, charging each diagonal once. Retain (cost,sorted_diagonal_tuple) for ties. Verify exactly n-3 distinct diagonals, summed weight, and absence of crossings.

**Important detail.** The optimum for the 56-sided plate is 44454, using 53 internal diagonals.

**Implementation:** `fracture_plane()`.

**Exact canonical answer:**

```text
44454|0-2,0-9,0-51,2-6,2-9,3-6,4-6,6-8,6-9,9-11,9-12,9-21,9-25,9-26,9-27,9-30,9-31,9-32,9-33,9-34,9-50,9-51,12-20,12-21,13-20,14-19,14-20,15-18,15-19,16-18,21-24,21-25,22-24,27-29,27-30,34-50,35-46,35-48,35-49,35-50,36-38,36-46,38-46,39-41,39-45,39-46,41-45,42-45,43-45,46-48,51-53,51-54,51-55
```

#### 16B. Locked Circuit: Clockwork Labyrinth

**Specification.** Navigate from S to X, starting at time zero. # is impassable. The first entry into each a,b,c tile picks up its one consumable key; revisiting does not replenish it. The first entry into door A,B,C consumes the corresponding key and permanently opens that door. Switches 1,2,3,4 toggle their own bit on every entry. ! requires all four bits set, % requires bits 1 and 3 set, and ? may be entered only if arrival time modulo 5 is 0 or 1. Entering ~ terrain costs three time units; any other orthogonal move costs one. Wait W on the current tile costs one, does not toggle or collect anything, and is allowed even on a gate. X can be entered only with all keys picked up, all doors permanently open and all switch bits set. Start with no keys, no open doors and all bits off. Find the minimum-time valid route within the time limit. Break ties by lexicographic move string over D,L,R,U,W.

Canonical answer: `time|movement-string`, using only D,L,R,U,W for movement.

**Observations:** `labyrinth.json`. Their complete contents are retained in
`recovered/inner/16.json`.

**Method.** Run Dijkstra over (position,picked_keys,opened_doors,switch_mask,time_mod_5), with (elapsed_time,full_move_string) as its queue priority. Picked/opened masks jointly track consumable keys because each door opens permanently. Toggle switches only on entry, enforce both bit gates, test the clock gate at arrival, charge three for entering water, and permit W without tile-entry effects. Accept X only after every key, door, and switch condition holds.

**Important detail.** The minimum time is 100. The move string contains a necessary W; a position-only BFS or testing the clock gate before moving would fail.

**Implementation:** `solve_labyrinth()`.

**Exact canonical answer:**

```text
100|UUULUURRLURRRRLLUUUUDLLDLLLLLUDRRDDDDDDDRRRDDRRRRRRRRRDRRUULUUUUUUURULULWLLDLLDL
```

The two answers above, joined with a single LF and no trailing LF, decrypt
inner record 17. Their joined key-material SHA-256 (an audit value calculated
by this write-up, **not** an extra hash step in decryption) is
`c66cce19649d79fffa66c4f8a1a4d903b24dbfeae3dbe813eccfd95fbdcf886c`.

### Inner record 17

#### 17A. Clockwork Oracle: Scrambled Register Bus

**Specification.** The fictional reversible VM has 20 byte registers. Its seven numeric opcodes are an unknown bijection to XOR (r[a] xor immediate b), ADD (add immediate b mod 256), ROL (rotate r[a] left by b mod 8), SWAP (exchange registers a,b), MIX (add r[b] to r[a] mod 256), MUL (multiply r[a] by odd immediate b OR 1 mod 256) and XORMIX (r[a] xor r[b]). Register-to-register operands are distinct. Instruction operands refer to canonical register indices. Every calibration trace contains a known canonical initial state, several consecutive instructions, and one terminal state exported through an unknown fixed permutation of register positions. There are no individual instruction traces. The main program's terminal state uses that same export permutation. Infer the bus mapping and numeric opcode semantics, then recover the original canonical initial state.

Canonical answer: initial register bytes as lowercase hex, `|` the twenty zero-based canonical indices in export-slot order, comma-separated, `|` seven `numeric-opcode:OPNAME` pairs sorted numerically, comma-separated.

**Observations:** `calibration.json`, `program.json`. Their complete contents are retained in
`recovered/inner/17.json`.

**Method.** Enumerate all seven-opcode bijections. A compound execution's byte multiset is invariant under export permutation, so compare multisets first to isolate opcode semantics. Use all traces to intersect canonical-register candidates for each export slot, establishing a unique bus permutation. Undo that permutation on the main terminal state and reverse all instructions. Verify every calibration mapping and replay the 2600-instruction program forward.

**Important detail.** The mapping is 16:XORMIX,30:MIX,52:ROL,62:SWAP,115:ADD,147:XOR,235:MUL. ADD/MIX invert by subtraction; rotate inverts by negative rotation; MUL uses the inverse of (b OR 1) modulo 256.

**Implementation:** `solve_vm()`.

**Exact canonical answer:**

```text
357e79f89f56b305b67340e32ddb3d25b5188190|12,11,1,10,16,0,5,4,2,15,19,18,7,9,3,17,14,13,8,6|16:XORMIX,30:MIX,52:ROL,62:SWAP,115:ADD,147:XOR,235:MUL
```

#### 17B. Integer Lifts

**Specification.** Every i,j,c updates integer cell i by adding c times the square of cell j. Arithmetic is exact.

Canonical answer: initial integer cells comma-separated.

**Observations:** `observations.json`. Their complete contents are retained in
`recovered/inner/17.json`.

**Method.** Reverse the operation list and apply r[i] -= c*r[j]^2 using arbitrary-precision integers. Distinct i and j ensure the source cell remains available when undoing an operation. Replay forward to the exact terminal vector and check the initial-vector digest.

**Important detail.** The initial cells are -10,-13,9,0,2,-29,11,-13. Do not reduce modulo a machine-word size.

**Implementation:** `solve_lifts()`.

**Exact canonical answer:**

```text
-10,-13,9,0,2,-29,11,-13
```

The two answers above, joined with a single LF and no trailing LF, decrypt
inner record 18. Their joined key-material SHA-256 (an audit value calculated
by this write-up, **not** an extra hash step in decryption) is
`1470b8177bd2783b804123fe35ffbfd969d770bce9b83e07c5a3207e588916cd`.

### Inner record 18

#### 18A. Mixed Radix

**Specification.** The bases supply least-significant-first mixed-radix digits. A fixed unknown export permutation acts on all digit vectors.

Canonical answer: decimal integer.

**Observations:** `observations.json`. Their complete contents are retained in
`recovered/inner/18.json`.

**Method.** Convert each known integer to least-significant-first mixed-radix digits by repeated remainder/division. Match each exported slot to its unique canonical digit position across all probes. Undo the permutation for the target, check digit bounds, and accumulate digit[i]*product(bases[:i]). Verify the decimal answer digest.

**Important detail.** The recovered integer is 1090981695445.

**Implementation:** `solve_mixedradix()`.

**Exact canonical answer:**

```text
1090981695445
```

#### 18B. Subset Transcript

**Specification.** A 34-bit vector with exactly 15 set bits generates the weighted sum and sum of cubed one-based indices.

Canonical answer: selected zero-based indices sorted and comma-separated.

**Observations:** `observations.json`. Their complete contents are retained in
`recovered/inner/18.json`.

**Method.** Split the 34 entries into halves of 17 and enumerate subset (weighted_sum,cubed_index_sum,popcount,mask) records. Match exact complementary triples for the target sum, checksum, and fifteen selected entries. Require a unique full mask, serialize zero-based indices, and verify the answer SHA-256.

**Important detail.** The checksum cubes one-based indices even though the answer uses zero-based indices. The selected list is 2,4,6,9,10,13,14,16,18,22,26,27,30,32,33.

**Implementation:** `solve_subset_transcript()`.

**Exact canonical answer:**

```text
2,4,6,9,10,13,14,16,18,22,26,27,30,32,33
```

The two answers above, joined with a single LF and no trailing LF, decrypt
inner record 19. Their joined key-material SHA-256 (an audit value calculated
by this write-up, **not** an extra hash step in decryption) is
`4b1f083286306dd2c4ae21a0b6f54da3c3fca35f62ce33d420a06e8e8cf5ef83`.

## 10. Terminal recovery and verification

The two answers from record 18 are:

```text
1090981695445
2,4,6,9,10,13,14,16,18,22,26,27,30,32,33
```

Their single-LF join is the `previous` value for sequence 19. Applying the inner
SHAKE256 stream and inflating the recovered bytes produces exactly these 37 ASCII bytes:

```text
BYPASS_CTF{0n3_m0r3_m1l3_83f0r3_d4wn}
```

### 10.1 Checks actually performed

| Check | Result |
|---|---|
| Outer puzzle answers recomputed | 43 / 43 |
| Outer encrypted-page SHA-256 checks | 43 / 43 |
| Sealed archive length and supplied SHA-256 | Both match |
| Dispatch route | Reward 9804, cost 228, 57 layers |
| Inner puzzle cases recomputed | 36 / 36 |
| Inner records completely inflated | 19 / 19 |
| Explicit inner canonical-answer SHA-256 checks | 6 / 6 |
| Final flag recompressed and re-encrypted | Exact original 41-byte ciphertext |
| First-puzzle exhaustive cross-check | 1,946,025 ordered path pairs; same `[537,4]` |
| Shared-rig schedule replay | Every job once, no rig overlap, cost 10143 |
| Factory schedule replay | Makespan 22 equals machine-load lower bound |
| Blackout route replay | Cost 149, arrival 40, energy 27/42, risk 24/31 |
| Nonlinear permutation check | 256 unique outputs; 31 faulty sample rows, each one bit |
| All 79 saved puzzle answers versus fresh run | Exact agreement |
| Solver extracted from this Markdown and run independently | Passed; every answer and flag match |
| Negative tests | 10 / 10 rejected |
| Scoreboard acceptance | Not tested |

The fresh computation recorded `26.974` seconds
inside the solver routine and `292.23` MiB peak RSS,
under a 1,024 MiB address-space limit, in the stated environment. These are measured
completed-solver figures, not an estimate of analysis or development time.

### 10.2 Compression is not a unique encoding

Some nonterminal plaintexts did **not** reproduce byte-for-byte when recompressed with
this environment's default zlib settings at levels 0..9. The archive does not specify
all compression parameters. This is not treated as a wrong puzzle answer: the recovered
original compressed bytes inflate completely and reproduce their own ciphertext.

These two checks are kept separate in `verification.json`:

- `compressed_stream_roundtrip`: recovered compressed bytes round-trip through the XOR.
- `plaintext_recompression_matches`: default zlib recompression also reproduces the bytes.

The second check is true for the terminal flag: levels 7, 8, and 9 all reproduce its
exact original ciphertext. Recovered-data SHA-256 values for inner pages are clearly
labeled as calculated audit values, not falsely presented as hashes supplied by the source.
XOR round-trip alone is not an independent authenticity proof.

### 10.3 Negative tests

`verify_replay.py` tests ten deliberately wrong inputs: wrong first reward, treating
courier pairs as unordered, an outer ciphertext bit flip, JSON with spaces, a wrong
archive token, a wrong supplied archive digest, a missing inner record, truncated inner
compressed data, trailing zlib garbage, and modified terminal plaintext. Each must be
rejected. Results are saved as `replay_verification.json`.

## 11. Critical pitfalls

The challenge's difficulty is exact reconstruction and optimization, not brute-forcing
SHA-256. In particular:

1. Keep all stated secondary tie-breaks. Integer-mask order, sorted-ID-list order, route
   lexicographic order, earliest arrival, and least resource use are different objectives.
2. Count objects as the specifications define them: ordered courier pairs, ordered heap
   splits, distinct operation paths, and parallel-edge routes must not be silently merged.
3. Use exact arithmetic where required: modular matrix powers, rational expectations,
   finite-field recovery, integer floors for negative mechanics, and unbounded integer lifts.
4. A locally optimal-looking answer can be wrong. Global constraints include parent closure,
   exact marked-edge totals, shared equipment, stable preferences, quotas, consumable keys,
   and permanently opened doors.
5. Distinguish the three transports: keyed BLAKE2s outer pages, HMAC-SHA256 sealed-archive
   stream, and SHAKE256 inner stream. Their key material and encodings are not interchangeable.
6. The visible register's terminal token is only an intermediate. Continue through the
   sealed archive, dispatch optimization, and all 18 two-case records to reach the flag.

The source-specified sizes and some constants appear directly in challenge-specific
solver routines; the code is not claimed to solve arbitrary variants of these formats.
No recovered answers or the flag are hardcoded into the solver.

## 12. Complete standalone Python solver

The following block is the same `solve.py` delivered separately. It includes all outer
and inner algorithms, required helpers, bounded decompression, key derivations,
memory-limit setup, evidence output, and final validation.

<!-- BEGIN EMBEDDED SOLVER -->
```python
#!/usr/bin/env python3
"""Solve Silver Lake Supply Run from the supplied text file, without saved answers.

Requires Python 3.10+, NumPy, SciPy, and a discoverable Z3 shared library.
The entry point sets a Linux address-space limit before importing NumPy.
All puzzle data is parsed as data; no source code from the input is executed.
"""
import argparse
import os
import sys

def _arguments():
    parser=argparse.ArgumentParser(description=__doc__)
    parser.add_argument("input", help="Path to Silver_Lake_Supply_Run.txt")
    parser.add_argument("--output", default="recovered", help="Evidence output directory")
    parser.add_argument("--memory-mib", type=int, default=1024,
                        help="Address-space limit in MiB (default: 1024)")
    return parser.parse_args()

_ARGS=_arguments() if __name__=="__main__" else None
if _ARGS is not None:
    if not __debug__:
        raise SystemExit("Do not use python -O: assertion checks are part of verification.")
    if _ARGS.memory_mib<256:
        raise SystemExit("Use --memory-mib 256 or greater.")
    import resource
    _requested=_ARGS.memory_mib*1024*1024
    _soft,_hard=resource.getrlimit(resource.RLIMIT_AS)
    if _hard!=resource.RLIM_INFINITY:
        _requested=min(_requested,_hard)
    resource.setrlimit(resource.RLIMIT_AS,(_requested,_hard))
    for _v in ("OPENBLAS_NUM_THREADS","OMP_NUM_THREADS","MKL_NUM_THREADS","NUMEXPR_NUM_THREADS"):
        os.environ[_v]="1"

import argparse, base64, collections, functools, hashlib, heapq, hmac, itertools, json, math, os, re, struct, sys, time, zlib
from pathlib import Path

MOD = 1000000007
SOLVERS = {}

def solver(name):
    def wrap(fn):
        SOLVERS[name] = fn
        return fn
    return wrap

def canonical(obj):
    return json.dumps(obj, separators=(',', ':'), ensure_ascii=True).encode('ascii')

def xor_bytes(a,b):
    return bytes(x^y for x,y in zip(a,b))

def open_docket(page, answer):
    key = hashlib.sha256(canonical(answer)).digest()
    nonce = bytes.fromhex(page["nonce"])
    ct = bytes.fromhex(page["ciphertext"])
    stream = b"".join(hashlib.blake2s(nonce+i.to_bytes(4,"big"), key=key).digest()
                      for i in range((len(ct)+31)//32))
    pt = xor_bytes(ct,stream)
    if hashlib.sha256(pt).hexdigest() != page["digest"]:
        raise ValueError("Docket hash mismatch at page " + str(page["number"]))
    return pt

@solver("Two couriers")
def couriers(data):
    'Use a diagonal-by-diagonal dynamic program. At step t each courier has column t-row, so (row1,row2) determines both positions. Reject blocked cells and internal coincidences. For each state retain the maximum reward and add counts only on ties. Distinguishable couriers mean ordered path pairs: do not divide the count by two.'
    g=data["grid"]; R=len(g); C=len(g[0])
    dp={(0,0):(g[0][0],1)}
    for t in range(1,R+C-1):
        nxt={}
        for (r1,r2),(score,ways) in dp.items():
            for dr1,dr2 in itertools.product((0,1),repeat=2):
                a,b=r1+dr1,r2+dr2; ca,cb=t-a,t-b
                if not (0<=a<R and 0<=b<R and 0<=ca<C and 0<=cb<C): continue
                if g[a][ca] is None or g[b][cb] is None: continue
                if a==b and t!=R+C-2: continue
                v=score+g[a][ca]+(g[b][cb] if a!=b else 0)
                old=nxt.get((a,b),(-10**30,0))
                if v>old[0]: nxt[a,b]=(v,ways)
                elif v==old[0]: nxt[a,b]=(v,(old[1]+ways)%MOD)
        dp=nxt
    return list(dp[R-1,R-1])


@solver("Rooted stores")
def rooted_stores(data):
    'Run tree knapsack bottom-up. A DP entry for a selected vertex includes that vertex; merge each child either by skipping its entire subtree or taking one of its selected-root states. At root zero choose maximum value at cost at most budget, then the smallest cost. This enforces parent closure without enumerating arbitrary subsets.'
    n=len(data["parent"]); ch=[[] for _ in range(n)]
    for i,p in enumerate(data["parent"]):
        if p is not None: ch[p].append(i)
    B=data["budget"]
    def visit(u):
        dp={data["cost"][u]:data["value"][u]}
        for v in ch[u]:
            sub=visit(v); nxt=dp.copy()
            for c,x in dp.items():
                for c2,y in sub.items():
                    if c+c2<=B: nxt[c+c2]=max(nxt.get(c+c2,-10**30),x+y)
            dp=nxt
        return dp
    dp=visit(0); val=max(dp.values())
    return [val,min(c for c,v in dp.items() if v==val)]


@solver("Fuel voucher")
def fuel_voucher(data):
    'Run Dijkstra over (node,fuel,voucher_used). Transitions travel an edge, buy one fuel unit at a station, or spend the unused voucher for a one-minute full refill. Initialize with a full tank. Examine every destination state: minimize time and then maximize fuel remaining.'
    tank=data["tank"]; adj=collections.defaultdict(list)
    for u,v,t,f in data["edges"]: adj[u].append((v,t,f))
    stations={int(k):v for k,v in data["stations"].items()}
    dest=max(max(e[:2]) for e in data["edges"])
    start=(0,tank,0); dist={start:0}; q=[(0,start)]
    while q:
        t,s=heapq.heappop(q)
        if dist[s]!=t: continue
        u,f,used=s
        moves=[((v,f-cost,used),dt) for v,dt,cost in adj[u] if f>=cost]
        if u in stations:
            if f<tank: moves.append(((u,f+1,used),stations[u]))
            if not used: moves.append(((u,tank,1),1))
        for s2,dt in moves:
            t2=t+dt
            if t2<dist.get(s2,10**30):
                dist[s2]=t2; heapq.heappush(q,(t2,s2))
    best=min(t for (u,f,z),t in dist.items() if u==dest)
    return [best,max(f for (u,f,z),t in dist.items() if u==dest and t==best)]


@solver("Departures")
def departures(data):
    'Run Dijkstra over (node,permit_used), initialized at minute 31. The normal departure is t+(phase-t) mod period; the unused permit allows an immediate departure. Compare arrival at node 14 with and without using the permit, preferring the permit-free bit on an equal time.'
    adj=collections.defaultdict(list)
    for u,v,dt,phase,period in data["edges"]: adj[u].append((v,dt,phase,period))
    dist={(0,0):31}; q=[(31,0,0)]
    while q:
        t,u,used=heapq.heappop(q)
        if dist[u,used]!=t: continue
        for v,dt,p,period in adj[u]:
            moves=[(used,t+(p-t)%period+dt)]
            if not used: moves.append((1,t+dt))
            for z,t2 in moves:
                if t2<dist.get((v,z),10**30):
                    dist[v,z]=t2; heapq.heappush(q,(t2,v,z))
    best=min(dist.get((14,z),10**30) for z in (0,1))
    return [best,0 if dist.get((14,0))==best else 1]


@solver("Alternating checkpoints")
def checkpoints(data):
    'Expand shortest-path states to (node,last_color,visited_checkpoint_mask). Each edge must alternate the previous color and adds the destination checkpoint bit. The first destination state with a full checkpoint mask gives the minimum cost.'
    adj=collections.defaultdict(list)
    for u,v,c,color in data["edges"]: adj[u].append((v,c,color))
    bits={u:1<<i for i,u in enumerate(data["required"])}
    full=(1<<len(bits))-1; dest=max(max(e[:2]) for e in data["edges"])
    start=(0,-1,bits.get(0,0)); dist={start:0}; q=[(0,start)]
    while q:
        cost,s=heapq.heappop(q)
        if dist[s]!=cost: continue
        u,prev,mask=s
        if u==dest and mask==full: return cost
        for v,c,color in adj[u]:
            if color==prev: continue
            ns=(v,color,mask|bits.get(v,0)); nc=cost+c
            if nc<dist.get(ns,10**30):
                dist[ns]=nc; heapq.heappush(q,(nc,ns))
    raise ValueError("No checkpoint route")


@solver("Packing-list corrections")
def packing(data):
    'Use a two-prefix DP on A and B. Enumerate all permitted one-symbol, two-symbol, substitution/match, and distinct-symbol transposition transitions. Store (minimum_cost,number_of_optimal_operation_paths); update counts modulo 1000000007. Different operation sequences count separately even when their resulting strings agree.'
    A,B=data["A"],data["B"]; n,m=len(A),len(B)
    dp=[[(10**30,0) for _ in range(m+1)] for _ in range(n+1)]
    dp[0][0]=(0,1)
    for i in range(n+1):
        for j in range(m+1):
            cost,count=dp[i][j]
            if not count: continue
            moves=[]
            if i<n: moves.append((i+1,j,3))
            if j<m: moves.append((i,j+1,3))
            if i+2<=n: moves.append((i+2,j,5))
            if j+2<=m: moves.append((i,j+2,5))
            if i<n and j<m: moves.append((i+1,j+1,0 if A[i]==B[j] else 4))
            if i+2<=n and j+2<=m and A[i]!=A[i+1] and A[i:i+2]==B[j:j+2][::-1]:
                moves.append((i+2,j+2,2))
            for a,b,w in moves:
                c,k=dp[a][b]; new=cost+w
                if new<c: dp[a][b]=(new,count)
                elif new==c: dp[a][b]=(c,(k+count)%MOD)
    return list(dp[n][m])


@solver("Weekly supply inventory")
def inventory(data):
    'Process weeks in order with ending stock as the DP state. Try each integer order quantity, enforce capacity both before and after demand, then add purchase, nonzero setup, and holding charges. Store the minimum (cost,order_vector) lexicographically. Accept only final stock zero.'
    dp={0:(0,())}; cap=data["capacity"]
    for need,price,setup,hold,limit in zip(data["demand"],data["unit_price"],data["setup"],data["holding"],data["limit"]):
        nd={}
        for stock,(cost,seq) in dp.items():
            for order in range(max(0,need-stock),min(limit,cap-stock)+1):
                end=stock+order-need
                val=(cost+order*price+(setup if order else 0)+end*hold,seq+(order,))
                if val<nd.get(end,(10**30,())): nd[end]=val
        dp=nd
    v,s=dp[0]
    return [v,list(s)]


@solver("Marked bridge repair")
def bridges(data):
    'Enumerate the required marked/unmarked edge combinations totaling n-1 edges. Use disjoint-set union to reject cycles and verify connectivity. Compare (total_cost,sorted_edge_indices); edge indices refer to the original printed order, not a cost-sorted graph.'
    edges=data["edges"]; n=1+max(max(e[:2]) for e in edges); k=data["red_required"]
    red=[i for i,e in enumerate(edges) if e[3]]; black=[i for i,e in enumerate(edges) if not e[3]]
    best=(10**30,())
    for rr in itertools.combinations(red,k):
        for bb in itertools.combinations(black,n-1-k):
            ids=tuple(sorted(rr+bb)); cost=sum(edges[i][2] for i in ids)
            if (cost,ids)>=best: continue
            parent=list(range(n))
            def find(u):
                while parent[u]!=u: u=parent[u]
                return u
            for i in ids:
                u,v=map(find,edges[i][:2])
                if u==v: break
                parent[u]=v
            else: best=(cost,ids)
    return [best[0],list(best[1])]


@solver("Crew assignment")
def crew_assignment(data):
    'Memoize assignments by crew index, used-job mask, and count of group/type matches. Reject null scores and used jobs; enforce the exact quota at completion. Optimize negative total score and then the job-index tuple in crew order.'
    scores=data["scores"]; n=len(scores); quota=data["quota"]
    @functools.lru_cache(None)
    def dp(mask,k):
        i=mask.bit_count()
        if k>quota: return (10**30,())
        if i==n: return (0,()) if k==quota else (10**30,())
        best=(10**30,())
        for j,s in enumerate(scores[i]):
            if s is None or mask>>j&1: continue
            c,v=dp(mask|1<<j,k+(data["crew_group"][i]==data["job_type"][j]))
            best=min(best,(c-s,(j,)+v))
        return best
    c,v=dp(0,0)
    return [-c,list(v)]


@solver("Crate order")
def crate_order(data):
    "Treat each permutation of the cargo as a graph vertex. An adjacent swap's weight is calculated from the current left/right values before swapping. Dijkstra stores (cost,swap_position_sequence), so it also resolves lexicographic ties without substituting an unweighted sorting heuristic."
    start=tuple(data["initial"]); target=tuple(sorted(start))
    dist={start:(0,())}; q=[(0,(),start)]
    while q:
        c,path,s=heapq.heappop(q)
        if dist[s]!=(c,path): continue
        if s==target: return [c,list(path)]
        for i in range(len(s)-1):
            t=list(s); t[i],t[i+1]=t[i+1],t[i]; t=tuple(t)
            v=(c+data["position_cost"][i]+data["penalty"][s[i]][s[i+1]],path+(i,))
            if v<dist.get(t,(10**30,())):
                dist[t]=v; heapq.heappush(q,(*v,t))
    raise ValueError("No sorting route")


@solver("Quarantine camps")
def quarantine(data):
    'Enumerate row masks with no adjacent set bits and no blocked selections. Consecutive masks must be disjoint to prevent vertical adjacency. Keep maximum score and number of tied subsets for each final-row mask; aggregate ties modulo 1000000007.'
    g=data["grid"]; w=len(g[0])
    masks=[m for m in range(1<<w) if not m&(m<<1)]
    dp={0:(0,1)}
    for row in g:
        nd={}
        for m in masks:
            if any(m>>i&1 and x is None for i,x in enumerate(row)): continue
            val=sum(x for i,x in enumerate(row) if m>>i&1)
            best=-10**30; ways=0
            for prev,(score,count) in dp.items():
                if prev&m: continue
                s=score+val
                if s>best: best,ways=s,count
                elif s==best: ways=(ways+count)%MOD
            nd[m]=(best,ways)
        dp=nd
    best=max(x[0] for x in dp.values())
    return [best,sum(n for s,n in dp.values() if s==best)%MOD]


@solver("Secure perimeter")
def perimeter(data):
    'Enumerate the remaining assignments to side A after applying fixed-side constraints, with exactly eight of sixteen stations. Sum weights whose endpoints lie on opposite sides. Compare cost followed by the sorted side-A tuple.'
    fixed=set(data["side_a"]); excluded=set(data["side_b"])
    free=sorted(set(range(16))-fixed-excluded)
    best=(10**30,())
    for extra in itertools.combinations(free,8-len(fixed)):
        a=fixed|set(extra)
        cost=sum(c for u,v,c in data["edges"] if (u in a)!=(v in a))
        best=min(best,(cost,tuple(sorted(a))))
    return [best[0],list(best[1])]


@solver("Inventory ledger")
def ledger(data):
    'Apply the printed affine updates directly to the small array, always reducing modulo 1000000007. For each half-open query compute sum and sum of squares separately. A segment tree is unnecessary for this supplied workload; direct updates are exact and easier to audit.'
    a=data["initial"].copy(); out=[]
    for op in data["operations"]:
        if op[0]=="affine":
            _,l,r,m,b=op
            for i in range(l,r): a[i]=(m*a[i]+b)%MOD
        else:
            _,l,r=op; part=a[l:r]
            out.append([sum(part)%MOD,sum(x*x for x in part)%MOD])
    return out


@solver("Repair crews")
def repair_crews(data):
    'Partition jobs by their fixed crew. For each crew use weighted interval scheduling: a predecessor is compatible only when predecessor_end+crew_cooldown <= current_start. Add the independent optimal values for the different crews.'
    total=0
    for crew,cooldown in enumerate(data["cooldown"]):
        jobs=sorted((s,e,v) for s,e,v,c in data["jobs"] if c==crew)
        @functools.lru_cache(None)
        def dp(i):
            if i==len(jobs): return 0
            s,e,v=jobs[i]; j=i+1
            while j<len(jobs) and jobs[j][0]<e+cooldown: j+=1
            return max(dp(i+1),v+dp(j))
        total+=dp(0)
    return total


@solver("Sparse route alignment")
def sparse_alignment(data):
    'Memoize the best suffix solution at (index_in_A,index_in_B,pairs_left). Include or skip possible pair positions, advancing both chosen coordinates by at least two. Require exactly nine pairs and compare negative score followed by the complete pair tuple.'
    A,B,M=data["A"],data["B"],data["matrix"]
    @functools.lru_cache(None)
    def dp(i,j,k):
        if k==0: return (0,())
        if i+2*k-1>len(A) or j+2*k-1>len(B): return (10**30,())
        best=min(dp(i+1,j,k),dp(i,j+1,k))
        v,seq=dp(i+2,j+2,k-1)
        return min(best,(v-M[A[i]][B[j]],((i,j),)+seq))
    v,seq=dp(0,0,9)
    return [-v,[list(x) for x in seq]]


def matmul(a,b,p):
    bt=list(zip(*b))
    return [[sum(x*y for x,y in zip(row,col))%p for col in bt] for row in a]

@solver("Dormant emergency register")
def dormant(data):
    'Augment the seven-cell vector with a constant 1 and use the block matrix [[A,b],[0,1]]. Binary exponentiation modulo p raises it to the enormous step count, preserving simultaneous-update semantics. Multiply by the initial augmented vector and drop the final 1.'
    p=data["p"]; n=len(data["initial"]); steps=data["steps"]
    a=[row+[b] for row,b in zip(data["A"],data["b"])]+[[0]*n+[1]]
    v=[[x] for x in data["initial"]]+[[1]]
    while steps:
        if steps&1: v=matmul(a,v,p)
        a=matmul(a,a,p); steps>>=1
    return [r[0] for r in v[:-1]]


@solver("Alternating departures")
def alternating_departures(data):
    'Use a subset DP: each state stores completed jobs and the last job class. A next job is legal only if all its predecessors are in the subset and its class differs from the last. Sum complete orders modulo 1000000007.'
    cls=data["classes"]; n=len(cls); pred=[0]*n
    for u,v in data["precedence"]: pred[v]|=1<<u
    full=(1<<n)-1
    @functools.lru_cache(None)
    def dp(mask,last):
        if mask==full: return 1
        return sum(dp(mask|1<<i,cls[i]) for i in range(n)
                   if not mask>>i&1 and cls[i]!=last and pred[i]&mask==pred[i])%MOD
    return dp(0,-1)


@solver("Convoy grouping")
def convoy(data):
    'Precompute every contiguous group cost. A DP finds the minimum possible maximum cost for exactly six groups. For the secondary tie-break, reconstruct the smallest exclusive ends using feasibility under that final global threshold; a locally lexicographic subproblem optimum can be wrong for minimax ties.'
    w=data["weights"]; types=data["types"]; n=len(w); groups=data["groups"]
    costs={}
    for i in range(n):
        seen=set(); total=0; mx=0
        for j in range(i+1,n+1):
            seen.add(types[j-1]); total+=w[j-1]; mx=max(mx,w[j-1])
            costs[i,j]=total+4*len(seen)+mx
    @functools.lru_cache(None)
    def dp(i,k):
        if not k: return 0 if i==n else 10**30
        if n-i<k: return 10**30
        return min(max(costs[i,j],dp(j,k-1)) for j in range(i+1,n-k+2))
    best=dp(0,groups); ends=[]; i=0
    for k in range(groups,0,-1):
        j=next(j for j in range(i+1,n-k+2) if costs[i,j]<=best and dp(j,k-1)<=best)
        ends.append(j); i=j
    return [best,ends]


@solver("Fifteen-day watch")
def watch(data):
    'Represent coverage of days 0 through 14 as a 15-bit mask. Enumerate exactly five distinct intervals, OR their masks, and retain combinations covering the full mask. Compare (cost,sorted_interval_index_tuple). End dates are exclusive.'
    ints=data["intervals"]
    masks=[((1<<(e-s))-1)<<s for s,e,c in ints]; full=(1<<15)-1
    best=(10**30,())
    for ids in itertools.combinations(range(len(ints)),5):
        cost=sum(ints[i][2] for i in ids)
        if (cost,ids)>=best: continue
        cover=0
        for i in ids: cover|=masks[i]
        if cover&full==full: best=(cost,ids)
    return [best[0],list(best[1])]


@solver("Tree message registers")
def tree_register(data):
    'Retain the parent array and mutable node values. For each PATH query find the common ancestor and collect both endpoint-to-ancestor chains with the ancestor counted once. Return the current sum and maximum; apply SET operations immediately in printed order.'
    values=data["values"].copy(); par=data["parent"]; ancestors=[]
    for u in range(len(par)):
        seq=[]
        while u!=-1: seq.append(u); u=par[u]
        ancestors.append(seq)
    out=[]
    for op,u,v in data["operations"]:
        if op=="set": values[u]=v; continue
        a,b=ancestors[u],ancestors[v]; common=next(x for x in a if x in b)
        nodes=a[:a.index(common)+1]+b[:b.index(common)]
        vals=[values[x] for x in nodes]
        out.append([sum(vals),max(vals)])
    return out


@solver("Shelter approach")
def shelter(data):
    'Use DP over cell, previous direction, and number of direction changes. The first move does not add a change. Reject blocked cells and retain best reward plus tied-path count at exactly eight turns.'
    g=data["grid"]; R,C=len(g),len(g[0]); turns=data["turns"]
    @functools.lru_cache(None)
    def dp(r,c,last,t):
        if t>turns or r>=R or c>=C or g[r][c] is None: return (-10**30,0)
        if (r,c)==(R-1,C-1): return (g[r][c],1) if t==turns else (-10**30,0)
        best=-10**30; ways=0
        for dr,dc,direction in ((1,0,0),(0,1,1)):
            v,n=dp(r+dr,c+dc,direction,t+(last!=-1 and last!=direction))
            if n:
                v+=g[r][c]
                if v>best: best,ways=v,n
                elif v==best: ways=(ways+n)%MOD
        return best,ways
    return list(dp(0,0,-1,0))


@solver("Resource allocations")
def allocations(data):
    'Process districts with (material_used,staff_used) as the state. Choose exactly one option per district, including option zero, and enforce both budgets. Optimize benefit and then the full choice-index vector.'
    M,S=data["material_budget"],data["staff_budget"]; dp={(0,0):(0,())}
    for choices in data["choices"]:
        nd={}
        for (m,s),(neg,seq) in dp.items():
            for i,(dm,ds,v) in enumerate(choices):
                if m+dm>M or s+ds>S: continue
                state=(m+dm,s+ds); cand=(neg-v,seq+(i,))
                if cand<nd.get(state,(10**30,())): nd[state]=cand
        dp=nd
    neg,seq=min(dp.values())
    return [-neg,list(seq)]


@solver("Supply game")
def supply_game(data):
    "Compute Sprague-Grundy numbers bottom-up using legal removals and splits; the outcome of a split is the XOR of the two resulting heap Grundy numbers. XOR each game's heaps. Count winning first moves by enumerating distinct heap positions and every ordered split, without identifying (a,b) with (b,a)."
    limit=max(map(max,data["games"])); g=[0]*(limit+1); moves=[[] for _ in range(limit+1)]
    for n in range(1,limit+1):
        values=[g[n-k] for k in (1,4,7) if n>=k]
        values += [g[a]^g[n-1-a] for a in range(1,n-1)]
        moves[n]=values; reachable=set(values); mex=0
        while mex in reachable: mex+=1
        g[n]=mex
    out=[]
    for game in data["games"]:
        nim=functools.reduce(int.__xor__,(g[n] for n in game),0)
        wins=sum((nim^g[n]^v)==0 for n in game for v in moves[n])
        out.append([nim,wins])
    return out


@solver("Circular delivery manifest")
def circular_manifest(data):
    'For every possible left rotation, run a contiguous partition DP with exactly five nonempty blocks and the stated quadratic/range block cost. Compare total cost, then rotation index, then exclusive ends. Do not deduplicate equal-looking rotations because the starting index is part of the tie-break.'
    w=data["weights"]; n=len(w); k=data["groups"]; best=(10**30,0,())
    for start in range(n):
        a=w[start:]+w[:start]; costs={}
        for i in range(n):
            total=0; lo=10**30; hi=0
            for j in range(i+1,n+1):
                x=a[j-1]; total+=x; lo=min(lo,x); hi=max(hi,x)
                costs[i,j]=(total-30)**2+4*(hi-lo)
        @functools.lru_cache(None)
        def dp(i,left):
            if not left: return (0,()) if i==n else (10**30,())
            if n-i<left: return (10**30,())
            out=(10**30,())
            for j in range(i+1,n-left+2):
                v,seq=dp(j,left-1)
                out=min(out,(costs[i,j]+v,(j,)+seq))
            return out
        c,ends=dp(0,k); best=min(best,(c,start,ends))
    return [best[0],best[1],list(best[2])]


@solver("Marked night tour")
def marked_tour(data):
    'Use Held-Karp DP with visited-node mask, current node, and marked-edge count. Require every nonzero vertex exactly once and add the return edge to zero. Enforce the exact total marked count including that return; compare cost and complete route.'
    n=data["nodes"]; target=data["marked"]; adj=collections.defaultdict(list)
    for u,v,c,r in data["edges"]: adj[u].append((v,c,r))
    full=(1<<n)-1
    @functools.lru_cache(None)
    def dp(mask,u,k):
        if k>target: return (10**30,())
        if mask==full:
            opts=[(c,(0,)) for v,c,r in adj[u] if v==0 and k+r==target]
            return min(opts,default=(10**30,()))
        best=(10**30,())
        for v,c,r in adj[u]:
            if mask>>v&1: continue
            cost,seq=dp(mask|1<<v,v,k+r)
            best=min(best,(cost+c,(v,)+seq))
        return best
    cost,seq=dp(1,0,0)
    return [cost,[0]+list(seq)]


@solver("Ration distribution")
def rations(data):
    'Build a residual flow network with reverse arcs carrying negative costs. Repeatedly find a shortest augmenting path using Bellman-Ford and send its available bottleneck up to the outstanding requested amount. Reverse arcs allow revising earlier assignments; merely choosing original positive-cost paths is insufficient.'
    n=data["nodes"]; adj=[[] for _ in range(n)]
    for u,v,cap,cost in data["arcs"]:
        a=[v,cap,cost,len(adj[v])]; b=[u,0,-cost,len(adj[u])]
        adj[u].append(a); adj[v].append(b)
    flow=0; total=0; requested=data["requested"]; sink=n-1
    while flow<requested:
        dist=[10**30]*n; dist[0]=0; prev=[None]*n
        for _ in range(n-1):
            changed=False
            for u in range(n):
                if dist[u]==10**30: continue
                for i,(v,cap,cost,rev) in enumerate(adj[u]):
                    if cap and dist[u]+cost<dist[v]:
                        dist[v]=dist[u]+cost; prev[v]=(u,i); changed=True
            if not changed: break
        if prev[sink] is None: raise ValueError("Insufficient flow")
        amount=requested-flow; v=sink
        while v:
            u,i=prev[v]; amount=min(amount,adj[u][i][1]); v=u
        v=sink
        while v:
            u,i=prev[v]; edge=adj[u][i]; edge[1]-=amount
            adj[v][edge[3]][1]+=amount; v=u
        flow+=amount; total+=amount*dist[sink]
    return total


from fractions import Fraction

def rational_solve(matrix,rhs):
    n=len(matrix); a=[[Fraction(x) for x in row]+[Fraction(rhs[i])] for i,row in enumerate(matrix)]
    for c in range(n):
        pivot=next(i for i in range(c,n) if a[i][c])
        a[c],a[pivot]=a[pivot],a[c]
        v=a[c][c]; a[c]=[x/v for x in a[c]]
        for r in range(n):
            if r!=c and a[r][c]:
                v=a[r][c]; a[r]=[x-v*y for x,y in zip(a[r],a[c])]
    return [row[-1] for row in a]

@solver("Uncertain radio route")
def uncertain_radio(data):
    'Write one exact equation per transient state: row_sum*E_i - sum_j(weight_ij*E_j) = row_sum*cost_i, omitting absorbing E_8=0. Solve by Gaussian elimination over fractions, not floating point. Serialize every reduced numerator and positive denominator.'
    weights=data["transition_weights"]; n=len(weights)
    matrix=[[(sum(row) if i==j else 0)-row[j] for j in range(n)] for i,row in enumerate(weights)]
    rhs=[sum(row)*c for row,c in zip(weights,data["step_cost"])]
    return [[x.numerator,x.denominator] for x in rational_solve(matrix,rhs)]


@solver("Forbidden dispatch strings")
def forbidden_strings(data):
    'Build a suffix automaton from proper prefixes of the forbidden strings. Disallow transitions completing a forbidden word; otherwise retain the longest useful suffix. Raise its counting transition matrix to L by repeated squaring modulo 1000000007 and sum surviving states.'
    bad=data["forbidden"]; alphabet=data["alphabet"]
    states=sorted({""}|{word[:i] for word in bad for i in range(1,len(word))})
    idx={s:i for i,s in enumerate(states)}; n=len(states); a=[[0]*n for _ in range(n)]
    for i,s in enumerate(states):
        for ch in alphabet:
            t=s+ch
            if any(t.endswith(w) for w in bad): continue
            ns=max((x for x in states if t.endswith(x)),key=len)
            a[idx[ns]][i]+=1
    v=[[int(s=="")] for s in states]; L=data["length"]
    while L:
        if L&1: v=matmul(a,v,MOD)
        a=matmul(a,a,MOD); L>>=1
    return sum(x[0] for x in v)%MOD


@solver("Emergency gate network")
def gate_network(data):
    'Run shortest paths on (node,fuel_used,portal_used). Original links consume fuel; a one-time jump between distinct portal nodes costs three time and zero fuel. Compare destination outcomes by (time,fuel,portal_bit), so a feasible unused portal is preferred only after time and fuel ties.'
    n=data["nodes"]; budget=data["fuel_budget"]; portals=set(data["portals"]); adj=collections.defaultdict(list)
    for u,v,t,f in data["edges"]: adj[u].append((v,t,f))
    dist={(0,0,0):0}; q=[(0,0,0,0)]
    while q:
        t,u,f,z=heapq.heappop(q)
        if dist[u,f,z]!=t: continue
        moves=[(v,t+dt,f+df,z) for v,dt,df in adj[u] if f+df<=budget]
        if not z and u in portals:
            moves += [(v,t+3,f,1) for v in portals if v!=u]
        for v,t2,f2,z2 in moves:
            if t2<dist.get((v,f2,z2),10**30):
                dist[v,f2,z2]=t2; heapq.heappush(q,(t2,v,f2,z2))
    return list(min((t,f,z) for (u,f,z),t in dist.items() if u==n-1))


@solver("Guard posts on the drainage tree")
def guard_posts(data):
    'Enumerate subsets of the required cardinality. Reject any containing both endpoints of a tree edge. Maximize total weight and, on a tie, choose the smallest integer mask—not necessarily the lexicographically smallest vertex list.'
    n=len(data["weights"]); edges=list(enumerate(data["parent"],1))
    best=(10**30,0)
    for nodes in itertools.combinations(range(n),data["k"]):
        mask=sum(1<<u for u in nodes)
        if any(mask>>u&1 and mask>>v&1 for u,v in edges): continue
        best=min(best,(-sum(data["weights"][u] for u in nodes),mask))
    return [-best[0],best[1]]


@solver("Radio dispatch components")
def components(data):
    'Use two-pass strongly connected component discovery. Sort vertices within each component and sort components by their smallest vertex. Reindex the components in that canonical order, remove internal edges and duplicate intercomponent edges, and sort the condensation arcs.'
    n=data["nodes"]; adj=[[] for _ in range(n)]; rev=[[] for _ in range(n)]
    for u,v in data["edges"]: adj[u].append(v); rev[v].append(u)
    seen=set(); order=[]
    def dfs(u):
        seen.add(u)
        for v in adj[u]:
            if v not in seen: dfs(v)
        order.append(u)
    for u in range(n):
        if u not in seen: dfs(u)
    seen=set(); comps=[]
    def collect(u,part):
        seen.add(u); part.append(u)
        for v in rev[u]:
            if v not in seen: collect(v,part)
    for u in reversed(order):
        if u not in seen:
            part=[]; collect(u,part); comps.append(sorted(part))
    comps.sort(key=lambda x:x[0]); which={u:i for i,c in enumerate(comps) for u in c}
    arcs=sorted({(which[u],which[v]) for u,v in data["edges"] if which[u]!=which[v]})
    return [comps,[list(x) for x in arcs]]


@solver("Inventory checksum windows")
def checksum_windows(data):
    'Enumerate nonempty half-open windows with prefix/running sums. Count all with the required modular remainder; among them choose minimum length then smallest start. Return the exclusive end and the total count, not only the best window.'
    a=data["values"]; m=data["m"]; rem=data["remainder"]; count=0; best=(10**30,0,0)
    for i in range(len(a)):
        total=0
        for j in range(i+1,len(a)+1):
            total+=a[j-1]
            if total%m==rem:
                count+=1; best=min(best,(j-i,i,j))
    return [count,*best]


@solver("Dispatch deadlines")
def deadlines(data):
    'Sort jobs by deadline and use a total-processing-time 0/1 DP. Retain the best profit and smallest integer selected-job mask, allowing a job only if its completion time is within its own deadline. Choose maximum profit, minimum final completion, then minimum mask.'
    n=len(data["duration"]); order=sorted(range(n),key=lambda i:(data["deadline"][i],i))
    dp={0:(0,0)}
    for i in order:
        nd=dp.copy()
        for t,(neg,mask) in dp.items():
            end=t+data["duration"][i]
            if end<=data["deadline"][i]:
                val=(neg-data["value"][i],mask|1<<i)
                if val<nd.get(end,(10**30,0)): nd[end]=val
        dp=nd
    neg,t,mask=min((neg,t,mask) for t,(neg,mask) in dp.items())
    return [-neg,t,mask]


@solver("Crate dominos on a damaged floor")
def dominos(data):
    'Scan cells in row-major order with a future-occupancy bitmask and number of dominoes placed. At the next free cell either skip, place a horizontal domino, or place a vertical one. This counts each geometric placement once. Maximize covered weight at exactly seven dominoes and add tied counts.'
    g=data["weights"]; R,C=len(g),len(g[0]); blocked=set(map(tuple,data["blocked"])); K=data["dominoes"]
    dp={(0,0):(0,1)}
    def update(nd,key,v,n):
        old=nd.get(key,(-10**30,0))
        if v>old[0]: nd[key]=(v,n)
        elif v==old[0]: nd[key]=(v,(old[1]+n)%MOD)
    for pos in range(R*C):
        r,c=divmod(pos,C); nd={}
        for (mask,k),(score,ways) in dp.items():
            update(nd,(mask>>1,k),score,ways)
            if mask&1 or (r,c) in blocked or k==K: continue
            if c+1<C and not mask&2 and (r,c+1) not in blocked:
                update(nd,((mask|2)>>1,k+1),score+g[r][c]+g[r][c+1],ways)
            if r+1<R and (r+1,c) not in blocked:
                update(nd,((mask>>1)|(1<<(C-1)),k+1),score+g[r][c]+g[r+1][c],ways)
        dp=nd
    return list(dp[0,K])


@solver("Balanced cargo partitions")
def balanced_partitions(data):
    'Precompute prefix sums and use an exact-k contiguous partition DP. A block contributes the square of its sum. Store (cost,exclusive_end_tuple) so minimum cost and the prescribed lexicographic tie-break are obtained together.'
    a=data["values"]; n=len(a); prefix=[0]+list(itertools.accumulate(a))
    @functools.lru_cache(None)
    def dp(i,k):
        if not k: return (0,()) if i==n else (10**30,())
        best=(10**30,())
        for j in range(i+1,n-k+2):
            cost,seq=dp(j,k-1)
            best=min(best,(cost+(prefix[j]-prefix[i])**2,(j,)+seq))
        return best
    cost,ends=dp(0,data["k"])
    return [cost,list(ends)]


@solver("Three relief depots")
def depots(data):
    'Compute tree distances, then enumerate each three-vertex depot set. Sum demand[v]*min_distance(v,depot). Compare (cost,sorted_depots). The demand weights must not be replaced by unweighted distance.'
    n=len(data["demand"]); dist=[[10**30]*n for _ in range(n)]
    for i in range(n): dist[i][i]=0
    for i,(p,w) in enumerate(zip(data["parent"],data["edge_lengths"]),1): dist[i][p]=dist[p][i]=w
    for k in range(n):
        for i in range(n):
            for j in range(n): dist[i][j]=min(dist[i][j],dist[i][k]+dist[k][j])
    cost,chosen=min((sum(data["demand"][i]*min(dist[i][u] for u in chosen) for i in range(n)),chosen)
                    for chosen in itertools.combinations(range(n),3))
    return [cost,list(chosen)]


@solver("Alternating slope route")
def slope_route(data):
    'Use grid DP carrying the previous move direction and its run length. Permit only runs of length at most two. Add both start/end rewards, maximize the score, and count every tied path.'
    g=data["grid"]; R,C=len(g),len(g[0])
    @functools.lru_cache(None)
    def dp(r,c,last,run):
        if r>=R or c>=C: return (-10**30,0)
        if (r,c)==(R-1,C-1): return (g[r][c],1)
        best=-10**30; ways=0
        for dr,dc,direction in ((1,0,0),(0,1,1)):
            if last==direction and run==2: continue
            v,k=dp(r+dr,c+dc,direction,run+1 if last==direction else 1)
            if k:
                v+=g[r][c]
                if v>best: best,ways=v,k
                elif v==best: ways+=k
        return best,ways
    return list(dp(0,0,-1,0))


@solver("Damaged manifest alignment")
def damaged_alignment(data):
    'Use a prefix edit-distance DP with the source-supplied deletion, insertion, replacement, and reversed-pair costs. A swapped pair consumes two symbols from each sequence at once; it is not equivalent to arbitrary later transpositions.'
    a,b=data["source"],data["target"]; costs=data["costs"]; n,m=len(a),len(b)
    dp=[[10**30]*(m+1) for _ in range(n+1)]; dp[0][0]=0
    for i in range(n+1):
        for j in range(m+1):
            v=dp[i][j]
            if i<n: dp[i+1][j]=min(dp[i+1][j],v+costs["delete"])
            if j<m: dp[i][j+1]=min(dp[i][j+1],v+costs["insert"])
            if i<n and j<m:
                dp[i+1][j+1]=min(dp[i+1][j+1],v+(0 if a[i]==b[j] else costs["replace"]))
            if i+2<=n and j+2<=m and a[i:i+2]==b[j:j+2][::-1]:
                dp[i+2][j+2]=min(dp[i+2][j+2],v+costs["swap"])
    return dp[n][m]


@solver("Bridge opening schedule")
def bridge_schedule(data):
    'Insert the scheduled undirected edges into a disjoint-set structure one at a time. Record the first insertion time at which each requested pair becomes connected. Any pair still disconnected at the end remains JSON null.'
    parent=list(range(data["nodes"]))
    def find(u):
        while parent[u]!=u:
            parent[u]=parent[parent[u]]; u=parent[u]
        return u
    ans=[0 if u==v else None for u,v in data["queries"]]
    for t,eid in enumerate(data["schedule"],1):
        u,v=data["edges"][eid]; parent[find(u)]=find(v)
        for i,(u,v) in enumerate(data["queries"]):
            if ans[i] is None and find(u)==find(v): ans[i]=t
    return ans


@solver("Quota-constrained courier assignment")
def quota_assignment(data):
    "Memoize mission index, assigned-courier mask, and the tuple of group-specific quota counts. Each assignment updates a group's count only when mission and courier are both in that group. Enforce exact quotas and minimize (cost,assignment_vector)."
    costs=data["cost"]; group=data["group"]; quotas=tuple(data["quotas"]); n=len(costs)
    @functools.lru_cache(None)
    def dp(mask,counts):
        i=mask.bit_count()
        if i==n: return (0,()) if counts==quotas else (10**30,())
        best=(10**30,())
        for j,c in enumerate(costs[i]):
            if mask>>j&1: continue
            nc=list(counts)
            if group[i]==group[j]: nc[group[i]]+=1
            if any(a>b for a,b in zip(nc,quotas)): continue
            v,seq=dp(mask|1<<j,tuple(nc))
            best=min(best,(v+c,(j,)+seq))
        return best
    v,seq=dp(0,(0,)*len(quotas))
    return [v,list(seq)]


@solver("Multi-signature route")
def signatures(data):
    'Expand shortest paths to (node,stamp_mask). Collect stamp bits on every edge, allowing repeated nodes when state differs. At the destination require at least three set bits; compare total cost then the numeric mask.'
    adj=collections.defaultdict(list)
    for u,v,c,s in data["edges"]: adj[u].append((v,c,s))
    start=(data["start"],0); dist={start:0}; q=[(0,start)]
    while q:
        cost,s=heapq.heappop(q)
        if dist[s]!=cost: continue
        u,mask=s
        for v,c,stamp in adj[u]:
            ns=(v,mask|1<<stamp); nc=cost+c
            if nc<dist.get(ns,10**30):
                dist[ns]=nc; heapq.heappush(q,(nc,ns))
    return list(min((cost,mask) for (u,mask),cost in dist.items()
                    if u==data["finish"] and mask.bit_count()>=data["required_distinct"]))


@solver("Ration-budget frontier")
def ration_frontier(data):
    'Use 0/1 knapsack on exact cost with best value and a count of tied subsets. Select maximum value over allowed costs and then minimum cost. Return the subset count at that single optimum cost/value; do not add more expensive tied-value states.'
    budget=data["budget"]; dp={0:(0,1)}
    for value,cost in zip(data["values"],data["costs"]):
        nd=dp.copy()
        for c,(v,n) in dp.items():
            if c+cost>budget: continue
            old=nd.get(c+cost,(-10**30,0)); nv=v+value
            if nv>old[0]: nd[c+cost]=(nv,n)
            elif nv==old[0]: nd[c+cost]=(nv,old[1]+n)
        dp=nd
    value=max(v for v,n in dp.values()); cost=min(c for c,(v,n) in dp.items() if v==value)
    return [value,cost,dp[cost][1]]


@solver("Five alternate escape paths")
def escape_paths(data):
    'Uniform-cost enumerate simple vertex paths from the start, keeping each parallel edge as a separate extension. Never merge queue entries solely because their vertex sequences agree. Extract the first five destination paths in cost/lexicographic sequence order.'
    adj=collections.defaultdict(list)
    for u,v,c in data["edges"]: adj[u].append((v,c))
    source=data["source"]; dest=data["destination"]; q=[(0,(source,),1<<source)]; result=[]
    while q and len(result)<5:
        cost,path,mask=heapq.heappop(q); u=path[-1]
        if u==dest:
            result.append([cost,list(path)]); continue
        for v,c in adj[u]:
            if not mask>>v&1: heapq.heappush(q,(cost+c,path+(v,),mask|1<<v))
    if len(result)!=5: raise ValueError("Fewer than five paths")
    return result


def recover_dispatch(header):
    budget=header["budget"]; dp={(0,0):(0,())}
    for layer in header["layers"]:
        adj=collections.defaultdict(list)
        for u,v,c,r in layer: adj[u].append((v,c,r))
        nd={}
        for (u,cost),(neg,path) in dp.items():
            for v,c,r in adj[u]:
                if cost+c>budget: continue
                key=(v,cost+c); val=(neg-r,path+(v,))
                if val<nd.get(key,(10**30,())): nd[key]=val
        dp=nd
    neg,path=min(dp.values())
    matching=[c for (u,c),(nr,p) in dp.items() if (nr,p)==(neg,path)]
    text="".join(g[v] for g,v in zip(header["glyphs"],path))
    return text,{"reward":-neg,"cost":min(matching),"nodes":list(path)}


def open_inner(sequence,ct,previous,domain="WS"):
    seed=domain.encode("ascii")+sequence.to_bytes(4,"big")+previous.encode("utf-8")
    packed=xor_bytes(ct,hashlib.shake_256(seed).digest(len(ct)))
    return strict_inflate(packed)

INNER_SOLVERS={}
def inner_solver(name):
    def wrap(fn):
        INNER_SOLVERS[name]=fn
        return fn
    return wrap


def solve_sable(spec,data):
    'Enumerate the six possible subject/object/verb positions separately for each tense. A candidate order must give consistent lexical mappings throughout the calibration glosses. Infer subject/object role prefixes while sharing noun forms across roles; retain irregular forms explicitly. Decode all queries using the resulting dictionary and tense order, then join six-field glosses with hyphens and queries with vertical bars.'
    d=data[0]['json'];ex=d['examples'];orders={}
    for tense in sorted(set(e['gloss'][5] for e in ex)):
        good=[]
        for perm in itertools.permutations(range(3)):
            mp={};ok=True
            for e in ex:
                g=e['gloss'];w=e['utterance'].split()
                if g[5]!=tense:continue
                labels=[tuple(g[:2]),tuple(g[3:5]),(g[2],g[5])]
                for r,idx in enumerate(perm):
                    lab=labels[r]
                    if '?' in lab:continue
                    key=r,w[idx]
                    if key in mp and mp[key]!=lab:ok=False;break
                    mp[key]=lab
                if not ok:break
            if ok:good.append(perm)
        assert len(good)==1
        orders[tense]=good[0]
    assigned=[([e['utterance'].split()[i] for i in orders[e['gloss'][5]]],e['gloss']) for e in ex]
    prefixes=[__import__('os').path.commonprefix([w[r] for w,g in assigned]) for r in (0,1)]
    assert all(prefixes) and len(set(prefixes))==2
    nouns={};verbs={}
    for w,g in assigned:
        for r,ix in ((0,0),(1,3)):
            if g[ix]!='?':
                key=w[r][len(prefixes[r]):];v=tuple(g[ix:ix+2])
                assert key not in nouns or nouns[key]==v
                nouns[key]=v
        if g[2]!='?':
            v=g[2],g[5];assert w[2] not in verbs or verbs[w[2]]==v;verbs[w[2]]=v
    ans=[]
    for q in d['queries']:
        words=q.split();vs=[verbs[x] for x in words if x in verbs];assert len(vs)==1
        v,tense=vs[0];s,o,b=[words[i] for i in orders[tense]]
        assert s.startswith(prefixes[0]) and o.startswith(prefixes[1])
        ans.append('-'.join((*nouns[s[len(prefixes[0]):]],v,*nouns[o[len(prefixes[1]):]],tense)))
    print('  learned tense orders',orders,'role prefixes',prefixes,'noun forms',len(nouns),flush=True)
    return '|'.join(ans)

INNER_SOLVERS["Sable Grammar: Fractured Dialects"] = solve_sable

@inner_solver("Mutual Preference")
def mutual_preference(spec,observations):
    "Enumerate all bijections of the nine participants. Convert each right participant's preference list into ranks. For each left participant, inspect every right partner preferred to the assigned one; reject the matching if that right partner also prefers this left participant to their assigned partner. Among stable matchings minimize the stated fee and then the complete left-to-right vector."
    d=observations[0]["json"]; lp=d["left_preferences"]; rp=d["right_preferences"]; costs=d["costs"]
    n=len(lp); rank=[{v:i for i,v in enumerate(row)} for row in rp]
    best=(10**30,())
    for match in itertools.permutations(range(n)):
        cost=sum(costs[i][j] for i,j in enumerate(match))
        if (cost,match)>=best: continue
        inv=[0]*n
        for i,j in enumerate(match): inv[j]=i
        stable=True
        for i,j in enumerate(match):
            for preferred in lp[i]:
                if preferred==j: break
                if rank[preferred][i]<rank[preferred][inv[preferred]]:
                    stable=False; break
            if not stable: break
        if stable: best=(cost,match)
    if best[0]==10**30: raise ValueError("No stable matching")
    return str(best[0])+"|"+",".join(map(str,best[1]))


def solve_polyform(spec,data):
    "For each piece generate all distinct rotations/reflections, normalize coordinates, and translate within the plate. Keep placements covering the piece's own anchor, no hole, and no other piece's anchor. Build an exact-cover problem whose columns are usable board cells plus one column for each piece. Branch on the uncovered column with the fewest compatible rows. Require one complete cover and serialize every piece's sorted occupied cells in the prescribed order."
    d=data[0]['json'];w,h=d['width'],d['height'];holes={tuple(c) for c in d['holes']};ids=sorted(d['pieces']);anchors={k:tuple(v) for k,v in d['anchors'].items()}
    cells=[(x,y) for y in range(h) for x in range(w) if (x,y) not in holes];ci={c:i for i,c in enumerate(cells)};nc=len(cells)
    rows=[];vals=[];columns=[[] for _ in range(nc+len(ids))]
    for pi,pid in enumerate(ids):
        variants=set()
        for flip in (-1,1):
            pts=[(x*flip,y) for x,y in d['pieces'][pid]]
            for rot in range(4):
                minx=min(x for x,y in pts);miny=min(y for x,y in pts)
                shape=tuple(sorted((x-minx,y-miny) for x,y in pts));variants.add(shape)
                pts=[(-y,x) for x,y in pts]
        placements=set()
        for shape in variants:
            for ax,ay in shape:
                dx=anchors[pid][0]-ax;dy=anchors[pid][1]-ay
                covered=tuple(sorted(((x+dx,y+dy) for x,y in shape),key=lambda c:(c[1],c[0])))
                if all(c in ci for c in covered) and not any(a in covered for key,a in anchors.items() if key!=pid):placements.add(covered)
        for covered in sorted(placements):
            cols=[ci[c] for c in covered]+[nc+pi];mask=sum(1<<c for c in cols);r=len(rows);rows.append(mask);vals.append((pid,covered))
            for c in cols:columns[c].append(r)
    full=(1<<(nc+len(ids)))-1;solutions=[];visits=0
    def search(used,sel):
        nonlocal visits
        visits+=1
        if len(solutions)>1:return
        if used==full:solutions.append(sel.copy());return
        opts=None
        for j,rs in enumerate(columns):
            if used>>j&1:continue
            poss=[r for r in rs if not rows[r]&used]
            if not poss:return
            if opts is None or len(poss)<len(opts):opts=poss
            if len(opts)==1:break
        for r in opts:search(used|rows[r],sel+[r])
    search(0,[]);assert len(solutions)==1,len(solutions)
    sol=dict(vals[r] for r in solutions[0]);print('Exact cover',len(rows),'placements;',visits,'search nodes; unique')
    return '|'.join(pid+':'+','.join(f'{x}.{y}' for x,y in sol[pid]) for pid in ids)

INNER_SOLVERS['Polyform Foundry'] = solve_polyform

@inner_solver("Single-Pass Itinerary")
def single_pass(spec,observations):
    'Use a Held-Karp-style memoized suffix DP keyed by visited mask and last point. A candidate next point must be unvisited, reachable by a non-null directed fee, and have all predecessors already visited. Reserve the terminal point for the last step. Compare cost and the complete route tuple.'
    d=observations[0]["json"]; costs=d["costs"]; n=len(costs); full=(1<<n)-1
    pred=[0]*n
    for u,v in d["precedence"]: pred[v]|=1<<u
    @functools.lru_cache(None)
    def dp(mask,u):
        if mask==full: return (0,()) if u==n-1 else (10**30,())
        best=(10**30,())
        for v,c in enumerate(costs[u]):
            if c is None or mask>>v&1 or pred[v]&mask!=pred[v]: continue
            if v==n-1 and mask|1<<v!=full: continue
            fee,seq=dp(mask|1<<v,v)
            best=min(best,(c+fee,(v,)+seq))
        return best
    fee,seq=dp(1,0)
    return str(fee)+"|"+",".join(map(str,(0,)+seq))


import io, random, wave
for _thread_variable in ("OPENBLAS_NUM_THREADS","OMP_NUM_THREADS","MKL_NUM_THREADS","NUMEXPR_NUM_THREADS"):
    os.environ[_thread_variable]="1"
import numpy as np


def solve_alignment(spec,data):
    'Compute suffix alignment costs for the three operations D, I, and M using the supplied operation prices. Reconstruct from the start by trying operations in lexical order and retaining only transitions that preserve the optimal suffix cost. This yields the entire lexicographically smallest optimal operation string.'
    d=data[0]['json'];a=d['first'];b=d['second'];n,m=len(a),len(b);sub=d['substitution'];de=d['deletion'];ins=d['insertion'];dp=[[0]*(m+1) for _ in range(n+1)]
    for i in range(n,-1,-1):
        for j in range(m,-1,-1):
            if i==n and j==m:continue
            opts=[]
            if i<n:opts.append(de[a[i]]+dp[i+1][j])
            if j<m:opts.append(ins[b[j]]+dp[i][j+1])
            if i<n and j<m:opts.append(sub[a[i]][b[j]]+dp[i+1][j+1])
            dp[i][j]=min(opts)
    i=j=0;out=''
    while i<n or j<m:
        if i<n and dp[i][j]==de[a[i]]+dp[i+1][j]:out+='D';i+=1
        elif j<m and dp[i][j]==ins[b[j]]+dp[i][j+1]:out+='I';j+=1
        else:assert i<n and j<m and dp[i][j]==sub[a[i]][b[j]]+dp[i+1][j+1];out+='M';i+=1;j+=1
    return str(dp[0][0])+'|'+out

INNER_SOLVERS['Sequence Alignment'] = solve_alignment

def solve_coupled(spec,data):
    'Assign instruments recursively, prioritizing those with few legal sites and large interaction weights. Incremental cost includes the fixed placement and interactions with already placed instruments. Bound each remaining subproblem by a Hungarian assignment relaxation plus the minimum remaining intersite distance times remaining nonnegative interaction weights. Prune only when this bound is strictly above the incumbent, and establish uniqueness.'
    from scipy.optimize import linear_sum_assignment
    d=data[0]['json'];n=len(d['sites']);D=np.array(d['distance'],dtype=np.int64);P=np.array([[10**12 if v is None else v for v in r] for r in d['placement']],dtype=np.int64);I=np.array(d['interaction'],dtype=np.int64)
    assert np.array_equal(D,D.T) and np.array_equal(I,I.T)
    order=sorted(range(n),key=lambda i:(sum(P[i]<10**12),-sum(I[i])))
    best=10**18;bestsol=None;count=0;visits=0
    pairsum=[sum(int(I[i,j]) for z,i in enumerate(order[k:]) for j in order[k+z+1:]) for k in range(n+1)]
    def dfs(k,used,assigned,cost):
        nonlocal best,bestsol,count,visits
        visits+=1
        if k==n:
            if cost<best:best=cost;bestsol=assigned.copy();count=1
            elif cost==best:count+=1
            return
        sites=[j for j in range(n) if not used>>j&1];rem=order[k:]
        costs=P[np.ix_(rem,sites)].copy()
        for ai,si in assigned.items():costs+=I[rem,ai,None]*D[si,sites][None,:]
        rr,cc=linear_sum_assignment(costs);lower=int(costs[rr,cc].sum())
        if len(sites)>1:
            minpair=min(int(D[a,b]) for j,a in enumerate(sites) for b in sites[j+1:]);lower+=minpair*pairsum[k]
        if cost+lower>best:return
        inst=order[k]
        for col in sorted(range(len(sites)),key=lambda z:costs[0,z]):
            site=sites[col];increment=int(costs[0,col])
            if P[inst,site]>=10**12 or cost+increment>best:continue
            assigned[inst]=site;dfs(k+1,used|1<<site,assigned,cost+increment);del assigned[inst]
    dfs(0,0,{},0);assert bestsol is not None and count==1,(best,count)
    print('Placement optimum',best,'search nodes',visits)
    return ','.join(str(bestsol[i]) for i in range(n))+'|'+str(best)

INNER_SOLVERS['Coupled Placement'] = solve_coupled

def solve_postfix(spec,data):
    "Enumerate bijections of the six tags to the six byte operators. Evaluate complete postfix calibration expressions with explicit stack order and modulo-256 arithmetic. Retain mappings with the specified number of faulty examples, then evaluate the payload expressions and check the decoded bytes' CRC. Serialize the decoded message and sorted tag mapping."
    d=data[0]['json']
    names=('ADD','SUB','MUL','XOR','ROL','MIX')
    ops=[lambda a,b:(a+b)&255,lambda a,b:(a-b)&255,lambda a,b:(a*b)&255,lambda a,b:a^b,
         lambda a,b:((a<<(b%8))|(a>>((8-b%8)%8)))&255,lambda a,b:(3*a+5*b)&255]
    def calc(expr,mp):
        stack=[]
        for x in expr:
            if isinstance(x,int): stack.append(x)
            else:
                b=stack.pop();a=stack.pop()
                stack.append(ops[mp[x]](a,b))
        assert len(stack)==1
        return stack[0]
    valid=[]
    for perm in itertools.permutations(range(6)):
        mp=dict(zip(d['operators'],perm))
        errs=sum(calc(t['expression'],mp)!=t['result'] for t in d['calibration'])
        if errs==d['faults']:valid.append(mp)
    assert len(valid)==1
    mp=valid[0]
    msg=bytes(calc(expr,mp) for expr in d['program'])
    assert zlib.crc32(msg)==d['crc32']
    return msg.decode()+'|'+','.join(k+':'+names[v] for k,v in sorted(mp.items()))

INNER_SOLVERS['Postfix Scriptorium'] = solve_postfix

def smt_eval(script,timeout=120000):
    import ctypes,ctypes.util
    library=ctypes.util.find_library('z3')
    if not library:
        import importlib.util
        package=importlib.util.find_spec("z3")
        candidates=[]
        if package and package.submodule_search_locations:
            for location in package.submodule_search_locations:
                candidates.extend(Path(location).glob("lib/libz3.so*"))
                candidates.extend(Path(location).glob("lib/libz3.dylib"))
        if not candidates:
            raise RuntimeError("Z3 library missing; install z3-solver or provide system libz3.")
        library=str(sorted(candidates)[0])
    z=ctypes.CDLL(library)
    z.Z3_mk_config.restype=ctypes.c_void_p
    z.Z3_mk_context.argtypes=[ctypes.c_void_p];z.Z3_mk_context.restype=ctypes.c_void_p
    z.Z3_del_config.argtypes=[ctypes.c_void_p];z.Z3_del_context.argtypes=[ctypes.c_void_p]
    z.Z3_eval_smtlib2_string.argtypes=[ctypes.c_void_p,ctypes.c_char_p];z.Z3_eval_smtlib2_string.restype=ctypes.c_char_p
    cfg=z.Z3_mk_config();ctx=z.Z3_mk_context(cfg);z.Z3_del_config(cfg)
    try:
        out=z.Z3_eval_smtlib2_string(ctx,(f'(set-option :timeout {timeout})\n'+script).encode()).decode()
        return out
    finally:z.Z3_del_context(ctx)

def solve_cages(spec,data):
    'Create 64 bounded integer variables for an 8x8 Latin square. Require digits 1..8, pairwise distinction in each row and column, all givens, and every cage sum. Do not add an unrequested distinctness constraint within cages. Solve via the Z3 C interface; then exclude the entire found board and verify UNSAT to establish uniqueness.'
    d=data[0]['json'];n=d['size'];vs=[f'x{i}' for i in range(n*n)]
    s='\n'.join(f'(declare-const {v} Int)\n(assert (and (>= {v} 1) (<= {v} {n})))' for v in vs)
    for i in range(n):
        s+='\n(assert (distinct '+' '.join(vs[i*n:(i+1)*n])+'))'
        s+='\n(assert (distinct '+' '.join(vs[i::n])+'))'
    for c in d['cages']:s+='\n(assert (= (+ '+' '.join(vs[i] for i in c['cells'])+f') {c["sum"]}))'
    for i,v in d['givens']:s+=f'\n(assert (= {vs[i]} {v}))'
    out=smt_eval(s+'\n(check-sat)\n(get-value ('+' '.join(vs)+'))');assert out.startswith('sat'),out
    vals={int(i):int(v) for i,v in re.findall(r'\(x(\d+) (\d+)\)',out)};assert len(vals)==n*n
    check=smt_eval(s+'\n(assert (or '+' '.join(f'(not (= x{i} {v}))' for i,v in vals.items())+'))\n(check-sat)')
    assert check.strip()=='unsat',check
    return ''.join(str(vals[i]) for i in range(n*n))

INNER_SOLVERS['Cipher Cages'] = solve_cages

def solve_pendulum(spec,data):
    'Enumerate the allowed divider and terminal velocity, then reverse mechanics exactly. From (x_new,v_new), recover x_old=x_new-v_new and v_old=v_new-impulse[t]+floor(x_old/d). Keep candidates satisfying initial bounds. Fit the shifted linear secondary sensor using repeated exact slopes and intercepts, reject candidates with the wrong fault count, and report bad observation indices.'
    d=data[0]['json'];impulses=d['impulses'];T=len(impulses)
    finals=np.arange(d['final_velocity_bounds'][0],d['final_velocity_bounds'][1]+1,dtype=np.int64)
    candidates=[]
    for div in range(d['divisors'][0],d['divisors'][1]+1):
        x=np.full(len(finals),d['final_position'],dtype=np.int64);v=finals.copy()
        positions=np.empty((T,len(finals)),dtype=np.int64)
        for t in range(T-1,-1,-1):
            positions[t]=x
            x=x-v
            v=v-impulses[t]+x//div
        good=(x>=d['initial_x_bounds'][0])&(x<=d['initial_x_bounds'][1])&(v>=d['initial_v_bounds'][0])&(v<=d['initial_v_bounds'][1])
        for j in np.flatnonzero(good):
            for shift in range(d['clock_shifts'][0],d['clock_shifts'][1]+1):
                for gain in d['gain_options']:
                    # Tick zero denotes the first post-update position.
                    residuals=[r['sensor']-gain*int(positions[r['tick']+shift,j]) for r in d['readings']]
                    bias,hits=collections.Counter(residuals).most_common(1)[0]
                    if hits==len(residuals)-d['corrupt_count'] and d['bias_bounds'][0]<=bias<=d['bias_bounds'][1]:
                        bad=[r['tick'] for r,res in zip(d['readings'],residuals) if res!=bias]
                        candidates.append(','.join(map(str,[int(x[j]),int(v[j]),div,int(finals[j]),shift,gain,bias]))+'|'+','.join(map(str,sorted(bad))))
    assert len(candidates)==1,candidates
    return candidates[0]

INNER_SOLVERS['Black Pendulum: Phantom Clock'] = solve_pendulum

@inner_solver("Red Dispatch: Shared Rig")
def shared_rig(spec,observations):
    "Enumerate each crew's feasible ordered two-job schedules with the stated earliest-start formula, setup/travel charges, transfer times, and finish windows. Encode rig use as occupied integer-time bits for half-open intervals. A branch-and-bound exact cover chooses one pair per crew, each job once, and no rig overlap. Use the sum of cheapest still-compatible options as a lower bound, but compare full crew-order pair vectors for cost ties."
    d=observations[0]["json"]; jobs=d["jobs"]; crews=d["crews"]
    n=len(jobs); m=len(crews); options=[]
    for ci,crew in enumerate(crews):
        row=[]
        for i,j in itertools.permutations(range(n),2):
            f1,f2=d["fees"][ci][i],d["fees"][ci][j]
            if f1 is None or f2 is None: continue
            a,b=jobs[i],jobs[j]; travel=d["initial_travel"][ci][i]
            s1=max(a["earliest"],crew["ready"]+travel); e1=s1+a["duration"]
            s2=max(b["earliest"],e1+d["transfer_time"][i][j]); e2=s2+b["duration"]
            if e1>a["latest_finish"] or e2>b["latest_finish"]: continue
            rig=0
            if a["equipment"]: rig|=((1<<(e1-s1))-1)<<s1
            if b["equipment"]: rig|=((1<<(e2-s2))-1)<<s2
            cost=f1+f2+d["transfer_fee"][i][j]+travel*d["travel_charge"]
            row.append((cost,i,j,(1<<i)|(1<<j),rig))
        options.append(sorted(row))
    best=(10**30,()); assignment=[None]*m; seen={}; visits=0
    def search(remaining,used,rig,cost):
        nonlocal best,visits
        visits+=1
        if not remaining:
            candidate=(cost,tuple(assignment))
            if candidate<best: best=candidate
            return
        state=(remaining,used,rig)
        if cost>seen.get(state,10**30): return
        seen[state]=cost
        feasible={}; bound=cost; cover=used
        for c in range(m):
            if not remaining>>c&1: continue
            opts=[x for x in options[c] if not x[3]&used and not x[4]&rig]
            if not opts: return
            bound+=opts[0][0]; feasible[c]=opts
            for x in opts: cover|=x[3]
        if bound>best[0] or cover!=(1<<n)-1: return
        c=min(feasible,key=lambda k:len(feasible[k]))
        for fee,i,j,jobmask,rigmask in feasible[c]:
            if bound-feasible[c][0][0]+fee>best[0]: break
            assignment[c]=(i,j)
            search(remaining^(1<<c),used|jobmask,rig|rigmask,cost+fee)
        assignment[c]=None
    search((1<<m)-1,0,0,0)
    if best[0]==10**30: raise ValueError("No shared-rig schedule")
    print("Shared-rig exact optimum",best[0],"nodes",visits,flush=True)
    return "|".join(crews[c]["id"]+":"+jobs[i]["id"]+">"+jobs[j]["id"]
                    for c,(i,j) in enumerate(best[1]))+"|"+str(best[0])


def solve_inventory(spec,data):
    "Split the inventory in half and enumerate each half's subsets with total mass, flux, class-count vector, and selected-ID mask. Store one half indexed by its exact totals and look up the complementary totals for the other half. Check uniqueness and output sorted selected IDs."
    d=data[0]['json'];items=d['items'];n=len(items);split=n//2;targetmass=d['total_mass'];targetflux=d['total_flux'];targetclass=sum(c<<(6*i) for i,c in enumerate(d['class_counts']))
    def enumerate_half(part):
        out=[(0,0,0,0)]
        for i,r in enumerate(part):
            code=1<<(6*r['class']);new=[]
            for mass,flux,classes,mask in out:
                if ((classes>>(6*r['class']))&63)>=d['class_counts'][r['class']]:continue
                if mass+r['mass']>targetmass or flux+r['flux']>targetflux:continue
                new.append((mass+r['mass'],flux+r['flux'],classes+code,mask|1<<i))
            out.extend(new)
        return out
    left=enumerate_half(items[:split]);table={}
    for m,f,c,b in left:table.setdefault((m,f,c),[]).append(b)
    del left;solutions=[]
    for m,f,c,b in enumerate_half(items[split:]):
        key=(targetmass-m,targetflux-f,targetclass-c)
        for a in table.get(key,[]):solutions.append(a|(b<<split))
    assert len(solutions)==1,len(solutions);mask=solutions[0];selected=[r for i,r in enumerate(items) if mask>>i&1]
    assert sum(r['mass'] for r in selected)==targetmass and sum(r['flux'] for r in selected)==targetflux
    assert [sum(r['class']==c for r in selected) for c in range(len(d['class_counts']))]==d['class_counts']
    print('Inventory unique selection',len(selected),'objects')
    return ','.join(sorted(r['id'] for r in selected))

INNER_SOLVERS['Twofold Inventory'] = solve_inventory

@inner_solver("Factory Interlock")
def factory_interlock(spec,observations):
    'Search dispatch sequences of next-unfinished job operations. The state contains per-job progress, per-job ready times, and machine ready times. Each operation starts at max(job_ready,machine_ready). Use machine-load and remaining-job-work lower bounds; search makespan thresholds upward and try job numbers in increasing order, memoizing failed states. The first sequence at the first feasible bound is the required lexicographic optimum.'
    d=observations[0]["json"]; jobs=d["jobs"]; n=len(jobs); m=d["machines"]
    lengths=tuple(map(len,jobs))
    suffix=[[sum(op[1] for op in job[k:]) for k in range(len(job)+1)] for job in jobs]
    # This is an exact decision search; the first feasible bound is optimal.
    initial_bound=max(max(v[0] for v in suffix),
                      max(sum(t for job in jobs for machine,t in job if machine==mch) for mch in range(m)))
    for bound in range(initial_bound,sum(v[0] for v in suffix)+1):
        @functools.lru_cache(None)
        def feasible(progress,jready,mready):
            if progress==lengths: return ()
            if any(jready[j]+suffix[j][progress[j]]>bound for j in range(n)): return None
            for machine in range(m):
                load=sum(t for j,job in enumerate(jobs) for mch,t in job[progress[j]:] if mch==machine)
                if mready[machine]+load>bound: return None
            for j in range(n):
                k=progress[j]
                if k==lengths[j]: continue
                machine,duration=jobs[j][k]
                end=max(jready[j],mready[machine])+duration
                if end>bound: continue
                pp=list(progress); pp[j]+=1
                jj=list(jready); jj[j]=end
                mm=list(mready); mm[machine]=end
                tail=feasible(tuple(pp),tuple(jj),tuple(mm))
                if tail is not None: return (j,)+tail
            return None
        seq=feasible((0,)*n,(0,)*n,(0,)*m)
        count=feasible.cache_info().currsize
        print("Factory bound",bound,"states",count,"feasible",seq is not None,flush=True)
        feasible.cache_clear()
        if seq is not None: return str(bound)+"|"+",".join(map(str,seq))
    raise ValueError("No job-shop schedule")


def solve_latent(spec,data):
    'Apply Viterbi dynamic programming to the observed symbol stream. Retain (total_cost,full_label_path) for each hidden state, including the required initial transition and emission costs. Select the required terminal state and use full-string comparison for cost ties.'
    d=data[0]['json'];alphabet=d['states']
    dp={d['start']:(0,'')}
    for o in d['observations']:
        dp={j:min((c+d['transition_cost'][i][j]+d['emission_cost'][j][o],s+alphabet[j]) for i,(c,s) in dp.items()) for j in range(len(alphabet))}
    c,s=dp[d['terminal']]
    return f'{c}|{s}'

INNER_SOLVERS['Latent Channel'] = solve_latent

@inner_solver("Trajectory Forge")
def trajectory_forge(spec,observations):
    'Use the exact discrete motion law p(t)=p0+v*t+a*t*(t-1)/2. For every candidate point pair in two nonzero-time frames, solve the 2x2 system for v and a by integer determinants, requiring exact divisibility and the printed bounds. Then require the predicted position in every frame; reject tracks missing even one required observation.'
    d=observations[0]["json"]; frames=sorted(d["frames"],key=lambda f:f["tick"])
    x0,y0=d["anchored_position"]; vb=d["velocity_bounds"]; ab=d["acceleration_bounds"]
    nonzero=[f for f in frames if f["tick"]>0]; first,second=nonzero[:2]
    t,u=first["tick"],second["tick"]; b=t*(t-1)//2; c=u*(u-1)//2; det=t*c-u*b
    pointsets=[set(map(tuple,f["points"])) for f in frames]; found=set()
    for x1,y1 in set(map(tuple,first["points"])):
        for x2,y2 in set(map(tuple,second["points"])):
            nums=((x1-x0)*c-(x2-x0)*b,(y1-y0)*c-(y2-y0)*b,
                  t*(x2-x0)-u*(x1-x0),t*(y2-y0)-u*(y1-y0))
            if any(v%det for v in nums): continue
            vx,vy,ax,ay=(v//det for v in nums)
            if not (vb[0]<=vx<=vb[1] and vb[0]<=vy<=vb[1] and ab[0]<=ax<=ab[1] and ab[0]<=ay<=ab[1]): continue
            coords=[]
            for frame,points in zip(frames,pointsets):
                k=frame["tick"]; z=k*(k-1)//2; point=(x0+vx*k+ax*z,y0+vy*k+ay*z)
                if point not in points: break
                coords.append(point)
            else: found.add((vx,vy,ax,ay,tuple(coords)))
    if len(found)!=1: raise ValueError("Trajectory not unique")
    vx,vy,ax,ay,coords=next(iter(found))
    return ",".join(map(str,(x0,y0,vx,vy,ax,ay)))+"|"+";".join(f"{x},{y}" for x,y in coords)


def solve_statebus(spec,data):
    'Invert every trusted per-state table entry as (state,output)->(input,next_state). Starting at state zero, consume the target outputs and reconstruct input symbols one by one. Verify SHA-256 of the exact recovered input string.'
    d=data[0]['json']
    inv={(s,out):(inp,nxt) for s,inp,out,nxt in d['probes']}
    state=0;ans=''
    for out in d['target']:
        inp,state=inv[state,out]
        ans+=str(inp)
    assert hashlib.sha256(ans.encode()).hexdigest()==d['answer_sha256']
    return ans

INNER_SOLVERS['State Bus'] = solve_statebus

def solve_severance(spec,data):
    'Enumerate the ten other vertices joining vertex zero on the eleven-vertex left side. Use bitmasks to reject every quota violation before computing the weighted cut. Compare cut cost and the sorted left-side tuple.'
    d=data[0]['json'];n=d['vertices'];quotas=[(sum(1<<i for i in q['vertices']),q['left_count']) for q in d['quotas']];best=10**18;bestvec=None;valid=0
    for others in itertools.combinations(range(1,n),d['left_size']-1):
        mask=1+sum(1<<i for i in others)
        if any((mask&q).bit_count()!=target for q,target in quotas):continue
        valid+=1;cost=sum(w for a,b,w in d['edges'] if ((mask>>a)^(mask>>b))&1);vec=(0,)+others
        if cost<best or (cost==best and vec<bestvec):best=cost;bestvec=vec
    assert bestvec is not None;print('Balanced cut',best,'valid partitions',valid)
    return str(best)+'|'+','.join(map(str,bestvec))

INNER_SOLVERS['Balanced Severance'] = solve_severance

def solve_matching(spec,data):
    'For each exported axis, try each canonical axis and both signs. Vote for the fixed offset across calibration vectors; select a uniquely best mapping, then verify the exact number of damaged calibration vectors and the axis permutation. Transform each left signature and identify its unique right counterpart agreeing on exactly the four uncorrupted channels. Verify a bijection and sort by left ID.'
    left=data[0]['json'];right=data[1]['json'];cal=right['calibration'];dim=len(cal[0][0]);mp=[]
    for slot in range(dim):
        opts=[]
        for j in range(dim):
            for sign in (-1,1):
                counts=collections.Counter(y[slot]-sign*x[j] for x,y in cal)
                off,hits=counts.most_common(1)[0];opts.append((hits,j,sign,off))
        opts.sort(reverse=True);assert opts[0][0]>opts[1][0];mp.append(opts[0][1:])
    assert len({j for j,s,o in mp})==dim
    def transform(x):return [s*x[j]+o for j,s,o in mp]
    assert sum(transform(x)!=y for x,y in cal)==right['calibration_faults']
    match={}
    for r in left['records']:
        sig=transform(r['signature']);poss=[q['id'] for q in right['records'] if sum(a!=b for a,b in zip(sig,q['signature']))==right['record_faults_per_signature']]
        assert len(poss)==1,poss;match[r['id']]=poss[0]
    assert len(set(match.values()))==len(match)
    return ','.join(k+':'+match[k] for k in sorted(match))

INNER_SOLVERS['Matching Vault'] = solve_matching

def solve_interference(spec,data):
    "Use exact constraint search over four-channel domains. Select an unassigned vertex with the smallest remaining domain, breaking by higher degree. Assign a channel, delete it from adjacent domains, and prune if cost plus each remaining vertex's cheapest available channel exceeds the incumbent. Keep equal-cost branches to enforce the full-vector lexicographic tie-break."
    d=data[0]['json'];C=d['costs'];n=len(C);adj=[set() for _ in range(n)]
    for a,b in d['edges']:adj[a].add(b);adj[b].add(a)
    best=10**18;bestv=None;visits=0
    def dfs(dom,values,cost):
        nonlocal best,bestv,visits
        visits+=1
        left=[i for i in range(n) if values[i]<0]
        if not left:
            if cost<best or (cost==best and (bestv is None or values<bestv)):best=cost;bestv=values.copy()
            return
        lb=cost
        for i in left:
            if not dom[i]:return
            lb+=min(C[i][c] for c in range(4) if dom[i]>>c&1)
        if lb>best:return
        i=min(left,key=lambda i:(dom[i].bit_count(),-len(adj[i]),i))
        for c in sorted((c for c in range(4) if dom[i]>>c&1),key=lambda c:(C[i][c],c)):
            nxt=dom.copy();ok=True
            for j in adj[i]:
                if values[j]<0:
                    nxt[j]&=~(1<<c)
                    if not nxt[j]:ok=False;break
            if not ok:continue
            values[i]=c;dfs(nxt,values,cost+C[i][c]);values[i]=-1
    dfs([15]*n,[-1]*n,0);assert bestv is not None
    print('Interference optimum',best,'nodes',visits)
    return str(best)+'|'+''.join(map(str,bestv))

INNER_SOLVERS['Interference Spectrum'] = solve_interference

def hash_answer(ans,expected):
    assert hashlib.sha256(ans.encode()).hexdigest()==expected
    return ans

def mod_solve(A,B,p):
    n=len(A);m=len(A[0])
    if not isinstance(B[0],list):B=[[int(x)] for x in B]
    k=len(B[0])
    M=[[int(v)%p for v in a+b] for a,b in zip(A,B)]
    row=0;pivots=[]
    for col in range(m):
        cand=next((i for i in range(row,n) if M[i][col]),None)
        if cand is None:continue
        M[row],M[cand]=M[cand],M[row]
        inv=pow(M[row][col],-1,p)
        M[row]=[(v*inv)%p for v in M[row]]
        for i in range(n):
            if i!=row and M[i][col]:
                mul=M[i][col];M[i]=[(a-mul*b)%p for a,b in zip(M[i],M[row])]
        pivots.append(col);row+=1
        if row==n:break
    if any(not any(r[:m]) and any(r[m:]) for r in M):return None
    if len(pivots)!=m:return None
    sol=[None]*m
    for i,col in enumerate(pivots):sol[col]=M[i][m:]
    return sol

def polytrim(a):
    a=list(a)
    while len(a)>1 and a[-1]==0:a.pop()
    return a

def polydiv(a,b,p):
    a=polytrim(a);b=polytrim(b);q=[0]*max(1,len(a)-len(b)+1)
    inv=pow(b[-1],-1,p)
    while a!=[0] and len(a)>=len(b):
        degree=len(a)-len(b);v=a[-1]*inv%p;q[degree]=v
        for i,c in enumerate(b):a[degree+i]=(a[degree+i]-v*c)%p
        a=polytrim(a)
    return polytrim(q),a

def polyval(coeffs,x,p):
    v=0
    for c in reversed(coeffs):v=(v*x+c)%p
    return v

def robust_poly(rows,degree,faults,p):
    nd=degree+faults;dd=faults
    A=[];B=[]
    for x,y in rows:
        powers=[pow(x,j,p) for j in range(nd+1)]
        A.append(powers[:nd+1]+[(-y*v)%p for v in powers[:dd]])
        B.append(y*powers[dd]%p)
    sol=mod_solve(A,B,p)
    assert sol is not None
    vals=[v[0] for v in sol];num=vals[:nd+1];den=vals[nd+1:]+[1]
    coeffs,rem=polydiv(num,den,p)
    assert rem==[0] and len(coeffs)==degree+1
    bad=[x for x,y in rows if polyval(coeffs,x,p)!=y]
    assert len(bad)==faults
    return coeffs,bad

def solve_numbered(spec,data):
    'Recover x from the pair (x^2+17x+9,x^3+3x) using a lookup for x=1..100 in F65537. Apply Berlekamp-Welch: with a monic degree-nine error locator E and numerator Q of degree at most twenty, impose Q(x)=y*E(x) on every row. Solve the linear system modulo p, divide Q by E, require zero remainder and exactly nine mismatches, and verify the answer digest.'
    d=data[0]['json'];p=d['p'];lookup={((x*x+17*x+9)%p,(x*x*x+3*x)%p):x for x in range(1,101)}
    rows=[(lookup[(a,b)],y) for a,b,y in d['shares']]
    co,bad=robust_poly(rows,11,9,p)
    return hash_answer(','.join(map(str,co)),d['answer_sha256'])

INNER_SOLVERS['Numbered Shares'] = solve_numbered

def solve_frozen(spec,data):
    'Use only trusted seed values as predictors. Deterministically sample eleven traces and solve their first post-seed equations for the eleven recurrence coefficients. For each candidate regenerate all seven true post-seed samples in every trace, rather than feeding observed corrupted values back into the recurrence. Accept only if exactly one observed post-seed value disagrees per trace. Forecast 32 values from the separate exact terminal seed.'
    d=data[0]['json'];p=d['modulus'];n=d['order'];traces=d['traces'];rng=random.Random(0)
    model=None
    for attempt in range(10000):
        sample=rng.sample(traces,n)
        sol=mod_solve([t[:n][::-1] for t in sample],[t[n] for t in sample],p)
        if sol is None:continue
        coef=[v[0] for v in sol]
        good=True
        for t in traces:
            values=t[:n]
            for _ in range(len(t)-n):values.append(sum(c*v for c,v in zip(coef,values[-n:][::-1]))%p)
            if sum(a!=b for a,b in zip(values,t))!=1:good=False;break
        if good:model=coef;break
    assert model is not None
    seq=d['terminal_seed'].copy()
    for _ in range(d['forecast_count']):seq.append(sum(c*v for c,v in zip(model,seq[-n:][::-1]))%p)
    print("Recurrence validated against",len(traces),"traces; attempts",attempt+1)
    return ','.join(map(str,model))+'|'+','.join(map(str,seq[n:]))

INNER_SOLVERS['Frozen Recurrence'] = solve_frozen

def solve_stateecho(spec,data):
    'Recover each (state,input) output from trusted first emissions. For each possible transition, compare repeated second emissions against the already recovered output signatures and select a unique best successor state. Replay every compound experiment, requiring any output mismatch only in position one and the exact terminal state. Decode the payload, verify its terminal state/CRC, and hash the sorted transition-table serialization.'
    d=data[0]['json'];cap=data[1]['json'];traces=d['traces'];states=d['states'];alphabet=d['input_symbols']
    output={}
    for t in traces:
        k=(t['start'],t['inputs'][0]);value=t['outputs'][0]
        assert k not in output or output[k]==value
        output[k]=value
    assert len(output)==len(states)*len(alphabet)
    transition={}
    for s in states:
        for a in alphabet:
            group=[t for t in traces if t['start']==s and t['inputs'][0]==a]
            scores=[(sum(output[q,t['inputs'][1]]!=t['outputs'][1] for t in group),q) for q in states]
            scores.sort()
            assert scores[0][0]<scores[1][0],(s,a,scores)
            transition[s,a]=scores[0][1]
    faults=0
    for t in traces:
        state=t['start']
        for i,a in enumerate(t['inputs']):
            actual=output[state,a]
            if actual!=t['outputs'][i]:
                assert i==1
                faults+=1
            state=transition[state,a]
        assert state==t['end']
    state=cap['initial'];message=''
    for encoded in cap['encoded']:
        candidates=[a for a in alphabet if output[state,a]==encoded]
        assert len(candidates)==1
        a=candidates[0];message+=a;state=transition[state,a]
    assert state==cap['terminal']
    assert zlib.crc32(message.encode())==cap['crc32']
    serialized='\n'.join(f'{s},{a},{output[s,a]},{transition[s,a]}' for s in sorted(states) for a in alphabet)
    print("State Echo:",len(traces),"compound traces verified;",faults,"damaged second emissions")
    return message+'|'+hashlib.sha256(serialized.encode()).hexdigest()

INNER_SOLVERS['State Echo'] = solve_stateecho

def solve_budget(spec,data):
    'Form a binary optimization variable per item. Maximize total benefit subject to the three cost-budget inequalities. After proving the optimum, fix benefit to that value and maximize the binary significance of earlier IDs to obtain the lexicographically smallest sorted selected-ID list. Positive item values rule out an equal-benefit proper-prefix ambiguity. Require solver success and recheck the chosen integer totals.'
    from scipy.optimize import milp,Bounds,LinearConstraint
    d=data[0]['json'];items=sorted(d['items'],key=lambda r:r['id']);n=len(items);A=np.array([r['costs'] for r in items],float).T;vals=np.array([r['value'] for r in items],float)
    constraints=LinearConstraint(A,np.zeros(3),np.array(d['budgets']))
    res=milp(-vals,integrality=np.ones(n),bounds=Bounds(np.zeros(n),np.ones(n)),constraints=constraints,options={'mip_rel_gap':0})
    assert res.success,res.message;x=np.rint(res.x).astype(int);opt=int(vals@x)
    lex=np.array([-(1<<(n-1-i)) for i in range(n)],float)
    res=milp(lex,integrality=np.ones(n),bounds=Bounds(np.zeros(n),np.ones(n)),constraints=[constraints,LinearConstraint(vals[None,:],[opt],[opt])],options={'mip_rel_gap':0})
    assert res.success,res.message;x=np.rint(res.x).astype(int);assert int(vals@x)==opt and np.all(A@x<=d['budgets'])
    return str(opt)+'|'+','.join(r['id'] for r,selected in zip(items,x) if selected)

INNER_SOLVERS['Threefold Budget'] = solve_budget

def solve_dendrite(spec,data):
    "Group the seven replicates for each unordered leaf pair and recover the value appearing five times. Sort distinct merge heights, joining the two clusters separated by each height. Record the complete descendant leaf set at every merge. Independently reconstruct every pair's inferred common-ancestor height and compare it with all recovered pair distances."
    d=data[0]['json'];leaves=d['leaves'];pairs=collections.defaultdict(list)
    for a,b,h in d['replicates']:pairs[tuple(sorted((a,b)))].append(h)
    assert len(pairs)==len(leaves)*(len(leaves)-1)//2
    heights={}
    for pair,v in pairs.items():
        h,c=collections.Counter(v).most_common(1)[0];assert len(v)==7 and c==5;heights[pair]=h
    clusters={x:{x} for x in leaves};owner={x:x for x in leaves};merges=[];actual={}
    for h in sorted(set(heights.values())):
        edges=[p for p,v in heights.items() if v==h];roots=set(owner[x] for p in edges for x in p)
        assert len(roots)==2
        a,b=sorted(roots);A,B=clusters[a],clusters[b]
        for x in A:
            for y in B:actual[tuple(sorted((x,y)))]=h
        A.update(B);del clusters[b]
        for x in A:owner[x]=a
        merges.append(str(h)+':'+','.join(sorted(A)))
    assert actual==heights and len(clusters)==1 and len(merges)==len(leaves)-1
    print('  dendrite pairwise distances',len(heights),'merges',len(merges),flush=True)
    return ';'.join(merges)

INNER_SOLVERS['Hidden Dendrite'] = solve_dendrite

def solve_seating(spec,data):
    'Assign each attendee an integer position 0..9 and require all positions distinct. Encode exact distance, strict precedence, distance parity, and minimum-gap observations. Solve once, then forbid the full position assignment and verify no second arrangement exists. Serialize attendee IDs by position, not by name.'
    d=data[0]['json'];ids=d['names'];n=len(ids);vs={v:f'x{i}' for i,v in enumerate(ids)};s='\n'.join(f'(declare-const {v} Int)\n(assert (and (>= {v} 0) (< {v} {n})))' for v in vs.values());s+='\n(assert (distinct '+' '.join(vs.values())+'))'
    for c in d['constraints']:
        a,b=vs[c['a']],vs[c['b']];diff=f'(ite (>= {a} {b}) (- {a} {b}) (- {b} {a}))';kind=c['kind'];val=c.get('value')
        if kind=='distance':expr=f'(= {diff} {val})'
        elif kind=='before':expr=f'(< {a} {b})'
        elif kind=='parity':expr=f'(= (mod {diff} 2) {val})'
        elif kind=='gap':expr=f'(>= {diff} {val})'
        else:raise ValueError(kind)
        s+='\n(assert '+expr+')'
    out=smt_eval(s+'\n(check-sat)\n(get-value ('+' '.join(vs.values())+'))');assert out.startswith('sat'),out
    vals={int(i):int(v) for i,v in re.findall(r'\(x(\d+) (\d+)\)',out)};assert len(vals)==n
    check=smt_eval(s+'\n(assert (or '+' '.join(f'(not (= x{i} {v}))' for i,v in vals.items())+'))\n(check-sat)');assert check.strip()=='unsat',check
    return ','.join(ids[i] for i in sorted(range(n),key=lambda i:vals[i]))

INNER_SOLVERS['Fragmented Seating'] = solve_seating

def solve_syntax(spec,data):
    "Use weighted CYK-style interval DP. Initialize every nonterminal's leaf cost at each observed terminal. For every span, rule, and split, combine the two child costs with the rule cost and serialize the candidate tree. Compare (cost,serialized_tree), and select the specified root on the full span."
    d=data[0]['json'];seq=d['terminals'];n=len(seq);syms=d['symbols'];dp={}
    for i,t in enumerate(seq):
        for s in syms:dp[i,i+1,s]=(d['leaf_costs'][s][t],f'{s}({t})')
    for length in range(2,n+1):
        for i in range(n-length+1):
            j=i+length
            for parent,left,right,cost in d['rules']:
                for k in range(i+1,j):
                    a=dp.get((i,k,left));b=dp.get((k,j,right))
                    if a is None or b is None:continue
                    c=a[0]+b[0]+cost;key=(i,j,parent);old=dp.get(key)
                    if old is not None and old[0]<c:continue
                    cand=(c,f'{parent}({a[1]},{b[1]})')
                    if old is None or cand<old:dp[key]=cand
    cost,tree=dp[0,n,d['root']];return str(cost)+'|'+tree

INNER_SOLVERS['Weighted Syntax'] = solve_syntax

def solve_nonogram(spec,data):
    "For each damaged row/column enumerate positive erased-run lengths whose sum matches that line's retained total. Enumerate legal placements with at least one separating empty cell. Propagate forced cells between row and column pattern domains, plus quadrant and diagonal total constraints. Branch on a constrained line/pattern or balanced cell split; search far enough to prove exactly one board."
    d=data[0]['json'];n=d['size'];full=(1<<n)-1
    def patterns(clue):
        runs=clue['runs'];missing=[i for i,v in enumerate(runs) if v is None];remainder=clue['total']-sum(v for v in runs if v is not None);allruns=[]
        if not missing:allruns=[runs]
        elif len(missing)==2:
            for a in range(1,remainder):
                rr=runs.copy();rr[missing[0]]=a;rr[missing[1]]=remainder-a;allruns.append(rr)
        else:raise ValueError('Missing-run count unsupported')
        out=[]
        for rr in allruns:
            k=len(rr);tails=[sum(rr[j:])+k-j-1 for j in range(k)]
            def build(j,start,mask):
                if j==k:out.append(mask);return
                for p in range(start,n-tails[j]+1):build(j+1,p+rr[j]+1,mask|(((1<<rr[j])-1)<<p))
            build(0,0,0)
        return np.array(sorted(set(out)),dtype=np.uint32)
    initial=[patterns(c) for c in d['rows']+d['columns']];groups=[]
    for q in range(4):groups.append(([(y,x) for y in range(n) for x in range(n) if (2*(y>=n//2)+(x>=n//2))==q],d['quadrants'][q]))
    groups.extend([([(i,i) for i in range(n)],d['diagonals'][0]), ([(i,n-1-i) for i in range(n)],d['diagonals'][1])])
    visits=0;solutions=[]
    def propagate(ds):
        while True:
            if any(len(v)==0 for v in ds):return None
            grid=np.full((n,n),-1,dtype=np.int8)
            for i,v in enumerate(ds):
                ones=int(np.bitwise_and.reduce(v));zeros=full^int(np.bitwise_or.reduce(v))
                for j in range(n):
                    val=1 if ones>>j&1 else (0 if zeros>>j&1 else -1)
                    if val<0:continue
                    y,x=(i,j) if i<n else (j,i-n)
                    if grid[y,x]>=0 and grid[y,x]!=val:return None
                    grid[y,x]=val
            for cells,target in groups:
                ones=sum(grid[y,x]==1 for y,x in cells);unknown=[(y,x) for y,x in cells if grid[y,x]<0]
                if ones>target or ones+len(unknown)<target:return None
                if ones==target or ones+len(unknown)==target:
                    for y,x in unknown:grid[y,x]=int(ones+len(unknown)==target)
            changed=False
            for i,v in enumerate(ds):
                line=grid[i,:] if i<n else grid[:,i-n];ones=sum(1<<j for j,k in enumerate(line) if k==1);zeros=sum(1<<j for j,k in enumerate(line) if k==0)
                keep=v[((v&ones)==ones)&((v&zeros)==0)]
                if len(keep)==0:return None
                if len(keep)!=len(v):ds[i]=keep;changed=True
            if not changed:return grid
    def dfs(ds):
        nonlocal visits
        visits+=1
        if len(solutions)>1:return
        grid=propagate(ds)
        if grid is None:return
        if np.all(grid>=0):solutions.append(grid.copy());return
        _,i=min((len(v),i) for i,v in enumerate(ds) if len(v)>1)
        if len(ds[i])<=5:
            for v in ds[i]:
                nxt=ds.copy();nxt[i]=np.array([v],dtype=np.uint32);dfs(nxt)
        else:
            opts=[]
            for j in range(n):
                count=int(np.sum((ds[i]>>j)&1))
                if 0<count<len(ds[i]):opts.append((abs(2*count-len(ds[i])),j))
            _,j=min(opts)
            for bit in (0,1):
                nxt=ds.copy();nxt[i]=ds[i][((ds[i]>>j)&1)==bit];dfs(nxt)
    dfs(initial);assert len(solutions)==1,len(solutions)
    print('Nonogram unique solution;',visits,'search nodes')
    return ''.join(map(str,solutions[0].ravel().tolist()))

INNER_SOLVERS['Ivory Mosaic: Missing Runs'] = solve_nonogram


@inner_solver("Blackout Timetable")
def blackout_timetable(spec, observations):
    'Enumerate every allowed (period,phase,span) for each gate and retain only schedules with exactly the stated false-test count. The network is forward-only; disallow edges skipping a required checkpoint. Use branch-and-bound routing with state including node, last color, used-color mask, voucher state, arrival, energy and risk. A memoized relaxed shortest-path cost provides an admissible bound. Normal departure is immediate if (t-phase) mod period<span, otherwise the start of the next open period. Allow the voucher only after the first checkpoint and only on its permitted color.'
    calibration=observations[0]["json"]; d=observations[1]["json"]
    schedules={}
    for g in calibration["gates"]:
        choices=[]
        for p in range(calibration["period_range"][0],calibration["period_range"][1]+1):
            for a in range(p):
                for s in range(1,p):
                    errors=sum(((t-a)%p<s)!=bool(v) for t,v in g["observations"])
                    if errors==g["faults"]: choices.append((p,a,s))
        assert len(choices)==1, (g["gate"],choices)
        schedules[g["gate"]]=choices[0]
    nodes=d["nodes"]; n=len(nodes); index={s:i for i,s in enumerate(nodes)}
    checkpoints=sorted(index[s] for s in d["checkpoints"])
    adj=[[] for _ in nodes]
    for edge in d["edges"]:
        eid,u,v,cost,duration,energy,risk,color,gate=edge
        u=index[u];v=index[v]
        assert u<v, "This solver exploits the supplied forward-only network."
        if any(u<cp<v for cp in checkpoints): continue
        adj[u].append((eid,v,cost,duration,energy,risk,color,gate))
    INF=10**15
    @functools.lru_cache(None)
    def lower(u,last,colors,used):
        if u==n-1: return 0 if colors==15 and used else INF
        best=INF
        for eid,v,toll,dt,en,risk,color,gate in adj[u]:
            fee=d["change_fee"] if last!=-1 and last!=color else 0
            for use in (False,True):
                if use and (used or u<checkpoints[0] or color!=d["permit_color"]):continue
                c=max(0,toll-d["permit_discount"]) if use else toll
                best=min(best,c+fee+lower(v,color,colors|(1<<color),used or use))
        return best
    best=None; memo={}; visits=0
    def dfs(u,last,colors,used,arrival,energy,risk,cost,path,voucher):
        nonlocal best,visits
        visits+=1
        if arrival>d["deadline"] or energy>d["energy"] or risk>d["risk"]:return
        if best is not None and cost+lower(u,last,colors,used)>best[0]:return
        key=(u,last,colors,used,arrival,energy,risk)
        prefix=(cost,path,voucher)
        if key in memo and memo[key]<=prefix:return
        memo[key]=prefix
        if u==n-1:
            if colors!=15 or not used:return
            candidate=(cost,arrival,path,voucher)
            if best is None or candidate<best:best=candidate
            return
        options=[]
        for eid,v,toll,dt,en,ri,color,gate in adj[u]:
            p,a,s=schedules[gate]
            phase=(arrival-a)%p
            dep=arrival if phase<s else arrival+p-phase
            fee=d["change_fee"] if last!=-1 and last!=color else 0
            for use in (False,True):
                if use and (used or u<checkpoints[0] or color!=d["permit_color"]):continue
                c=(max(0,toll-d["permit_discount"]) if use else toll)+fee
                lb=lower(v,color,colors|(1<<color),used or use)
                if lb==INF:continue
                options.append((cost+c+lb,eid,use,v,color,dep+dt,energy+en,risk+ri,c))
        for _,eid,use,v,color,at,en,ri,c in sorted(options):
            dfs(v,color,colors|(1<<color),used or use,at,en,ri,cost+c,path+(nodes[v],),eid if use else voucher)
    dfs(0,-1,0,False,0,0,0,0,(nodes[0],),"")
    assert best is not None
    print("Blackout gate schedules",schedules,"route nodes explored",visits)
    head=";".join(tag+":"+",".join(map(str,schedules[tag])) for tag in sorted(schedules))
    cost,arrival,path,voucher=best
    return head+"|"+">".join(path)+"|"+voucher+"|"+str(cost)+"|"+str(arrival)


def solve_network(spec,data):
    'Recover the exported vertex permutation by voting over label-calibration comparisons and verify that exactly two complete label observations are bad. Undo that bus permutation. Repeatedly solve square subsets of the probe system; round candidate coefficients only when they are near integers, require binary entries and no self-loop, and check each candidate against all probe tests within the corruption bound. Finally require a symmetric adjacency matrix.'
    d=data[0]['json'];n=len(d['nodes']);labels=d['label_calibration']
    perm=[]
    for slot in range(n):
        counts=[sum(x[j]==y[slot] for x,y in labels) for j in range(n)]
        j=max(range(n),key=counts.__getitem__)
        assert counts.count(counts[j])==1
        perm.append(j)
    assert len(set(perm))==n
    assert sum([x[j] for j in perm]!=y for x,y in labels)==2
    print("Network tests",len(d['probe_tests']),"fault bound",d['max_corrupt_per_channel'])
    tests=d['probe_tests']
    if isinstance(tests[0],dict):
        tests=[(t['probe'],t['measured']) for t in tests]
    X=np.array([x for x,y in tests],dtype=np.int64)
    Yexport=np.array([y for x,y in tests],dtype=np.int64)
    Y=np.zeros_like(Yexport)
    Y[:,perm]=Yexport
    rng=np.random.default_rng(0);models={}
    for attempt in range(5000):
        ids=rng.choice(len(X),n,replace=False)
        try:coef=np.linalg.solve(X[ids].astype(float),Y[ids].astype(float))
        except np.linalg.LinAlgError:continue
        for j in range(n):
            if j in models:continue
            vals=np.rint(coef[:,j]).astype(np.int64)
            if not np.allclose(vals,coef[:,j],atol=1e-6):continue
            if not np.all((vals==0)|(vals==1)) or vals[j]!=0:continue
            errs=int(np.sum(X@vals!=Y[:,j]))
            if errs<=d['max_corrupt_per_channel']:models[j]=vals
        if len(models)==n:break
    assert len(models)==n,len(models)
    A=np.array([models[j] for j in range(n)])
    assert np.array_equal(A,A.T) and np.all(np.diag(A)==0)
    edges=[d['nodes'][i]+'>'+d['nodes'][j] for i in range(n) for j in range(i+1,n) if A[i,j]]
    print("Network edges",len(edges),"attempts",attempt+1)
    return ','.join(sorted(edges))+'|'+','.join(map(str,perm))

INNER_SOLVERS['Network Projection'] = solve_network

def solve_serial(spec,data):
    'Fit y=a*x+b modulo 65537 separately for each operator label using all probes. In reverse program order apply x=(y-b)*inverse(a) modulo p. Verify SHA-256 of the decimal initial value.'
    d=data[0]['json'];p=d['p'];groups=collections.defaultdict(list)
    for label,x,y in d['probes']:groups[label].append((x,y))
    maps={}
    for label,probes in groups.items():
        sol=mod_solve([[x,1] for x,y in probes],[y for x,y in probes],p)
        assert sol is not None
        maps[label]=tuple(v[0] for v in sol)
    val=d['terminal']
    for label in reversed(d['program']):
        a,b=maps[label];val=(val-b)*pow(a,-1,p)%p
    return hash_answer(str(val),d['answer_sha256'])

INNER_SOLVERS['Serial Operators'] = solve_serial

def gf2_solve(xs,ys,width):
    # Supports multiple right-hand sides packed into ys.
    basis={}
    for x,y in zip(xs,ys):
        while x:
            j=x.bit_length()-1
            if j in basis:
                bx,by=basis[j];x^=bx;y^=by
            else:
                basis[j]=(x,y);break
        else:
            if y: return None
    if len(basis)!=width:return None
    sol=[]
    for j in range(width):
        x,y=basis[j]
        for i in range(j):
            if (x>>i)&1:y^=sol[i]
        sol.append(y)
    return sol

def solve_nonlinear(spec,data):
    "Represent each degree-at-most-two Boolean output as 37 ANF terms: constant, eight single input bits, and 28 pairwise products. Deterministically sample full-rank feature systems and solve over F2, treating all output bits as packed right-hand sides. Retain each output bit's best residual model across all examples. Build all 256 truth-table outputs, require a permutation, invert it, decrypt the byte stream, and check CRC32."
    d=data[0]['json'];w=d['width'];terms=[0]+[1<<i for i in range(w)]+[(1<<i)|(1<<j) for i in range(w) for j in range(i+1,w)]
    def feature(x):return sum(int((x&t)==t)<<j for j,t in enumerate(terms))
    n=len(terms);xs=[feature(x) for x,y in d['examples']];ys=[y for x,y in d['examples']]
    all_features=[feature(x) for x in range(1<<w)]
    rng=random.Random(0);best=[(len(xs)+1,0)]*w
    for attempt in range(2000):
        ids=rng.sample(range(len(xs)),n)
        sol=gf2_solve([xs[i] for i in ids],[ys[i] for i in ids],n)
        if sol is None:continue
        updated=False
        for j in range(w):
            mask=sum(((sol[i]>>j)&1)<<i for i in range(n))
            errs=sum(((x&mask).bit_count()&1)!=((y>>j)&1) for x,y in zip(xs,ys))
            if errs<best[j][0]:best[j]=(errs,mask);updated=True
        if not updated:continue
        perm=[sum(((feat&mask).bit_count()&1)<<j for j,(err,mask) in enumerate(best)) for feat in all_features]
        if len(set(perm))!=1<<w:continue
        inv={y:x for x,y in enumerate(perm)}
        target=bytes.fromhex(d['ciphertext']) if isinstance(d['ciphertext'],str) else d['ciphertext']
        msg=bytes(inv[y] for y in target)
        if zlib.crc32(msg)==d['crc32']:
            print("Nonlinear truth table recovered; per-bit faults",[e for e,m in best],"attempts",attempt+1)
            return msg.decode()+'|'+bytes(perm).hex()
    raise RuntimeError("No consistent nonlinear permutation")

INNER_SOLVERS['Nonlinear Parity'] = solve_nonlinear


@inner_solver("Fracture Plane")
def fracture_plane(spec, observations):
    'Use polygon interval DP. For span (i,j), try each third vertex k of triangle (i,k,j). Add the two child subproblem costs and the edges (i,k),(k,j) only when they are internal diagonals, charging each diagonal once. Retain (cost,sorted_diagonal_tuple) for ties. Verify exactly n-3 distinct diagonals, summed weight, and absence of crossings.'
    d=observations[0]["json"]; n=d["vertices"]; C=d["diagonal_cost"]
    dp={(i,i+1):(0,()) for i in range(n-1)}
    for size in range(2,n):
        for i in range(n-size):
            j=i+size; best=None
            for k in range(i+1,j):
                left=dp[i,k];right=dp[k,j]
                added=[]
                if k-i>1:added.append((i,k))
                if j-k>1:added.append((k,j))
                cost=left[0]+right[0]+sum(C[a][b] for a,b in added)
                if best is not None and cost>best[0]:continue
                diagonals=tuple(sorted(left[1]+right[1]+tuple(added)))
                candidate=(cost,diagonals)
                if best is None or candidate<best:best=candidate
            dp[i,j]=best
    cost,diagonals=dp[0,n-1]
    assert len(diagonals)==n-3 and len(set(diagonals))==n-3
    assert cost==sum(C[a][b] for a,b in diagonals)
    for a,b in diagonals:
        for c,e in diagonals:
            assert not (a<c<b<e)
    return str(cost)+"|"+",".join(f"{a}-{b}" for a,b in diagonals)


def solve_labyrinth(spec,data):
    'Run Dijkstra over (position,picked_keys,opened_doors,switch_mask,time_mod_5), with (elapsed_time,full_move_string) as its queue priority. Picked/opened masks jointly track consumable keys because each door opens permanently. Toggle switches only on entry, enforce both bit gates, test the clock gate at arrival, charge three for entering water, and permit W without tile-entry effects. Accept X only after every key, door, and switch condition holds.'
    d=data[0]['json'];rows=d['rows'];height=len(rows);width=len(rows[0]);flat=''.join(rows);limit=d['time_limit']
    start=flat.index('S');goal=flat.index('X')
    # State layout: position in low 9 bits, collected/open masks, switch mask, clock phase.
    def encode(pos,picked,opened,switch,phase):
        return pos|(picked<<9)|(opened<<12)|(switch<<15)|(phase<<19)
    initial=encode(start,0,0,0,0)
    heap=[(0,'',initial)];best={initial:(0,'')}
    directions=[('D',width),('L',-1),('R',1),('U',-width),('W',0)]
    visited=0
    while heap:
        tm,path,state=heapq.heappop(heap)
        if best.get(state)!=(tm,path):continue
        visited+=1
        pos=state&511;picked=(state>>9)&7;opened=(state>>12)&7;switch=(state>>15)&15
        if pos==goal:
            print("Maze states visited",visited,"stored",len(best),"minimum time",tm)
            return f'{tm}|{path}'
        for move,delta in directions:
            nxt=pos+delta;tile=flat[nxt]
            if tile=='#':continue
            dt=3 if tile=='~' and move!='W' else 1
            nt=tm+dt
            if nt>limit:continue
            npick=picked;nopen=opened;nswitch=switch
            if move!='W':
                if tile in 'abc':npick|=1<<(ord(tile)-ord('a'))
                elif tile in 'ABC':
                    bit=1<<(ord(tile)-ord('A'))
                    if not (opened&bit):
                        if not (picked&bit):continue
                        nopen|=bit
                elif tile in '1234':nswitch^=1<<(int(tile)-1)
                elif tile=='!' and switch!=15:continue
                elif tile=='%' and switch&5!=5:continue
                elif tile=='?' and nt%5 not in (0,1):continue
                elif tile=='X' and (picked!=7 or opened!=7 or switch!=15):continue
            key=encode(nxt,npick,nopen,nswitch,nt%5)
            candidate=(nt,path+move)
            if key not in best or candidate<best[key]:
                best[key]=candidate
                heapq.heappush(heap,(*candidate,key))
    raise RuntimeError("No valid route within limit")

INNER_SOLVERS['Locked Circuit: Clockwork Labyrinth'] = solve_labyrinth

def rol8(a,b):
    b%=8
    return ((a<<b)|(a>>((8-b)%8)))&255

def solve_vm(spec,data):
    "Enumerate all seven-opcode bijections. A compound execution's byte multiset is invariant under export permutation, so compare multisets first to isolate opcode semantics. Use all traces to intersect canonical-register candidates for each export slot, establishing a unique bus permutation. Undo that permutation on the main terminal state and reverse all instructions. Verify every calibration mapping and replay the 2600-instruction program forward."
    cal=data[0]['json']; prog=data[1]['json']
    traces=cal['compound_traces']
    opcodes=sorted({c for t in traces for c,a,b in t['instructions']})
    names=('XOR','ADD','ROL','SWAP','MIX','MUL','XORMIX')
    def run(before,instrs,mp,inverse=False):
        r=list(before)
        for c,a,b in (reversed(instrs) if inverse else instrs):
            op=mp[c]
            if op=='XOR':r[a]^=b
            elif op=='ADD':r[a]=(r[a]+(-b if inverse else b))&255
            elif op=='ROL':r[a]=rol8(r[a],-b if inverse else b)
            elif op=='SWAP':r[a],r[b]=r[b],r[a]
            elif op=='MIX':r[a]=(r[a]+(-r[b] if inverse else r[b]))&255
            elif op=='MUL':r[a]=(r[a]*(pow(b|1,-1,256) if inverse else b|1))&255
            elif op=='XORMIX':r[a]^=r[b]
        return r
    candidates=[]
    for perm in itertools.permutations(names):
        mp=dict(zip(opcodes,perm))
        if all(sorted(run(bytes.fromhex(t['before']),t['instructions'],mp))==sorted(bytes.fromhex(t['exported_after'])) for t in traces[:12]):
            candidates.append(mp)
    assert len(candidates)==1,len(candidates)
    mp=candidates[0]
    N=cal['registers']
    poss=[set(range(N)) for _ in range(N)]
    for t in traces:
        after=run(bytes.fromhex(t['before']),t['instructions'],mp)
        for j,v in enumerate(bytes.fromhex(t['exported_after'])):
            poss[j].intersection_update(i for i,x in enumerate(after) if x==v)
    assert all(len(s)==1 for s in poss)
    export_map=[next(iter(s)) for s in poss]
    assert len(set(export_map))==N
    terminal=[0]*N
    for j,v in enumerate(bytes.fromhex(prog['exported_terminal'])):terminal[export_map[j]]=v
    initial=run(terminal,prog['instructions'],mp,inverse=True)
    assert run(initial,prog['instructions'],mp)==terminal
    print("VM calibration traces",len(traces),"instructions",len(prog['instructions']))
    return bytes(initial).hex()+'|'+','.join(map(str,export_map))+'|'+','.join(f'{c}:{mp[c]}' for c in opcodes)

INNER_SOLVERS['Clockwork Oracle: Scrambled Register Bus'] = solve_vm

def solve_lifts(spec,data):
    'Reverse the operation list and apply r[i] -= c*r[j]^2 using arbitrary-precision integers. Distinct i and j ensure the source cell remains available when undoing an operation. Replay forward to the exact terminal vector and check the initial-vector digest.'
    d=data[0]['json'];r=list(map(int,d['terminal']))
    for i,j,c in reversed(d['operations']):
        assert i!=j
        r[i]-=c*r[j]**2
    initial=r.copy()
    for i,j,c in d['operations']:r[i]+=c*r[j]**2
    assert r==list(map(int,d['terminal']))
    return hash_answer(','.join(map(str,initial)),d['answer_sha256'])

INNER_SOLVERS['Integer Lifts'] = solve_lifts

def solve_mixedradix(spec,data):
    'Convert each known integer to least-significant-first mixed-radix digits by repeated remainder/division. Match each exported slot to its unique canonical digit position across all probes. Undo the permutation for the target, check digit bounds, and accumulate digit[i]*product(bases[:i]). Verify the decimal answer digest.'
    d=data[0]['json'];bases=d['bases'];n=len(bases);examples=[]
    for val,export in d['probes']:
        digits=[]
        for b in bases:digits.append(val%b);val//=b
        assert val==0;examples.append((digits,export))
    mp=[]
    for slot in range(n):
        poss=[j for j in range(n) if all(x[j]==y[slot] for x,y in examples)];assert len(poss)==1;mp.append(poss[0])
    assert len(set(mp))==n;digits=[0]*n
    for slot,v in enumerate(d['target']):digits[mp[slot]]=v
    value=0;mult=1
    for v,b in zip(digits,bases):assert 0<=v<b;value+=v*mult;mult*=b
    return hash_answer(str(value),d['answer_sha256'])

INNER_SOLVERS['Mixed Radix'] = solve_mixedradix

def solve_subset_transcript(spec,data):
    'Split the 34 entries into halves of 17 and enumerate subset (weighted_sum,cubed_index_sum,popcount,mask) records. Match exact complementary triples for the target sum, checksum, and fifteen selected entries. Require a unique full mask, serialize zero-based indices, and verify the answer SHA-256.'
    d=data[0]['json'];w=d['weights'];n=len(w);m=n//2
    count=int(re.search(r'exactly (\d+) set bits',spec).group(1))
    def enum(start,end):
        a=[(0,0,0,0)]
        for i in range(start,end):
            a += [(s+w[i],c+(i+1)**3,k+1,b|(1<<i)) for s,c,k,b in a]
        return a
    right=collections.defaultdict(list)
    for s,c,k,b in enum(m,n):right[s,c,k].append(b)
    sols=[]
    for s,c,k,b in enum(0,m):
        for rb in right.get((d['sum']-s,d['check']-c,count-k),[]):sols.append(b|rb)
    assert len(sols)==1
    ans=','.join(str(i) for i in range(n) if sols[0]>>i&1)
    return hash_answer(ans,d['answer_sha256'])

INNER_SOLVERS['Subset Transcript'] = solve_subset_transcript


def strict_inflate(packed, limit=16*1024*1024):
    decoder=zlib.decompressobj()
    plain=decoder.decompress(packed,limit+1)
    if len(plain)>limit or decoder.unconsumed_tail:
        raise ValueError("Inflated content exceeds limit")
    plain+=decoder.flush()
    if len(plain)>limit or not decoder.eof or decoder.unused_data:
        raise ValueError("Truncated zlib stream or trailing bytes")
    return plain

def save_json(path, value):
    path.parent.mkdir(parents=True,exist_ok=True)
    path.write_text(json.dumps(value,indent=2,ensure_ascii=True)+"\n",encoding="utf-8")

def recover_archive(container, token):
    archive=container["sealed_archive"]; descriptor=archive["descriptor"]
    key=hashlib.sha256(token.encode("ascii")).digest()
    nonce=bytes.fromhex(descriptor["nonce"])
    ct=base64.b64decode(archive["data"],validate=True)
    stream=b"".join(hmac.new(key,nonce+i.to_bytes(4,"big"),hashlib.sha256).digest()
                    for i in range((len(ct)+31)//32))
    packed=xor_bytes(ct,stream)
    plain=strict_inflate(packed)
    if len(plain)!=descriptor["bytes"] or hashlib.sha256(plain).hexdigest()!=descriptor["sha256"]:
        raise ValueError("Sealed archive length/SHA-256 mismatch")
    # Re-encryption uses the recovered compressed bytes, without normalizing text.
    if xor_bytes(packed,stream)!=ct:
        raise ValueError("Sealed archive round-trip mismatch")
    return plain

def parse_inner_archive(plain):
    lines=plain.splitlines()
    if not lines:raise ValueError("Empty inner archive")
    header=json.loads(lines[0])
    count=header["archive-record"]["count"]; ciphertexts={}
    for line in lines[1:]:
        sequence,encoded=line.split(b"|",1)  # Base85 can itself contain '|'.
        sequence=int(sequence)
        if sequence in ciphertexts:raise ValueError("Duplicate archive sequence")
        ciphertexts[sequence]=base64.b85decode(encoded)
    if set(ciphertexts)!=set(range(1,count+1)):
        raise ValueError("Missing/extra inner archive sequence")
    return header,ciphertexts

def reencrypt_inner(sequence,plain,previous,domain,original):
    seed=domain.encode("ascii")+sequence.to_bytes(4,"big")+previous.encode("utf-8")
    # Compression level is not documented; determine it by exact byte equality.
    matches=[]
    for level in range(10):
        packed=zlib.compress(plain,level)
        if len(packed)!=len(original):continue
        encrypted=xor_bytes(packed,hashlib.shake_256(seed).digest(len(packed)))
        if encrypted==original:matches.append(level)
    return matches

def solve_file(input_path, output_path, memory_mib=1024):
    import gc
    import resource
    started=time.monotonic()
    input_path=Path(input_path); out=Path(output_path)
    out.mkdir(parents=True,exist_ok=True)
    for sub in ("outer","inner"):
        (out/sub).mkdir(exist_ok=True)
    raw=input_path.read_bytes(); container=json.loads(raw)
    record=container["first_docket"]; results=[]; outer_checks=[]
    for number,page in enumerate(container["remaining_dockets"],2):
        if page["number"]!=number:raise ValueError("Unexpected docket page number")
        title=record["record"]; fn=SOLVERS.get(title)
        if fn is None:raise ValueError("Unsupported outer puzzle: "+title)
        tick=time.monotonic(); answer=fn(record["data"])
        print(f'OUTER {record["id"]} {title}: {canonical(answer).decode()}',flush=True)
        save_json(out/"outer"/f'{record["id"]}.json',record)
        plaintext=open_docket(page,answer)
        key=hashlib.sha256(canonical(answer)).digest()
        nonce=bytes.fromhex(page["nonce"]); ciphertext=bytes.fromhex(page["ciphertext"])
        stream=b"".join(hashlib.blake2s(nonce+i.to_bytes(4,"big"),key=key).digest()
                        for i in range((len(ciphertext)+31)//32))
        assert xor_bytes(plaintext,stream)==ciphertext
        (out/"outer"/f'page_{number:02d}.raw').write_bytes(plaintext)
        results.append({"id":record["id"],"record":title,"answer":answer,
                        "canonical":canonical(answer).decode(),"seconds":time.monotonic()-tick})
        outer_checks.append({"number":number,"sha256":hashlib.sha256(plaintext).hexdigest(),
                             "bytes":len(plaintext),"digest_matches":True,"reencryption_matches":True})
        if number==container["remaining_dockets"][-1]["number"]:
            token=plaintext.decode("ascii")
        else:
            record=json.loads(plaintext)
        gc.collect()
    (out/"archive_token.txt").write_text(token,encoding="ascii")
    archive_plain=recover_archive(container,token)
    (out/"inner_archive.txt").write_bytes(archive_plain)
    header,ciphertexts=parse_inner_archive(archive_plain)
    dispatch,dispatch_info=recover_dispatch(header)
    dispatch_info["text"]=dispatch
    save_json(out/"dispatch.json",dispatch_info)
    print("DISPATCH",dispatch,dispatch_info["reward"],dispatch_info["cost"],flush=True)
    previous=dispatch; inner_results=[]; inner_checks=[]; answer_hash_checks=[]
    count=header["archive-record"]["count"]; domain=header["archive-record"]["domain"]
    for sequence in range(1,count+1):
        ct=ciphertexts[sequence]; plaintext=open_inner(sequence,ct,previous,domain)
        levels=reencrypt_inner(sequence,plaintext,previous,domain,ct)
        seed=domain.encode("ascii")+sequence.to_bytes(4,"big")+previous.encode("utf-8")
        stream=hashlib.shake_256(seed).digest(len(ct))
        packed=xor_bytes(ct,stream)
        assert strict_inflate(packed)==plaintext and xor_bytes(packed,stream)==ct
        if sequence==count and not levels:
            raise ValueError("Terminal flag does not reproduce the original ciphertext")
        (out/"inner"/f"page_{sequence:02d}.raw").write_bytes(plaintext)
        inner_checks.append({"sequence":sequence,"bytes":len(plaintext),
            "sha256_recovered":hashlib.sha256(plaintext).hexdigest(),
            "complete_zlib_stream":True,"compressed_stream_roundtrip":True,
            "plaintext_recompression_matches":bool(levels),
            "matching_zlib_levels":levels})
        if sequence==count:
            flag=plaintext.decode("ascii")
            if re.fullmatch(r"BYPASS_CTF\{[ -~]+\}",flag) is None:
                raise ValueError("Terminal plaintext is not in the expected flag format")
            break
        record=json.loads(plaintext)
        save_json(out/"inner"/f"{sequence:02d}.json",record)
        answers=[]; cases=[]
        for case in record["cases"]:
            title=case["record"]; fn=INNER_SOLVERS.get(title)
            if fn is None:raise ValueError("Unsupported inner puzzle: "+title)
            tick=time.monotonic()
            answer=fn(case["specification"],case["observations"])
            if not isinstance(answer,str) or "\n" in answer:
                raise ValueError("Expected a one-line canonical answer")
            # Some puzzles publish a digest of their exact canonical answer.
            for observation in case["observations"]:
                obj=observation.get("json")
                if isinstance(obj,dict) and "answer_sha256" in obj:
                    actual=hashlib.sha256(answer.encode()).hexdigest()
                    if actual!=obj["answer_sha256"]:
                        raise ValueError("Canonical answer digest mismatch: "+title)
                    answer_hash_checks.append({"sequence":sequence,"case":title,"sha256":actual})
            answers.append(answer)
            cases.append({"record":title,"answer":answer,"seconds":time.monotonic()-tick})
            print(f"INNER {sequence:02d} {title}: {answer}",flush=True)
            gc.collect()
        previous="\n".join(answers)
        inner_results.append({"sequence":sequence,"cases":cases,"key_material":previous})
    (out/"flag.txt").write_text(flag+"\n",encoding="ascii")
    save_json(out/"outer_answers.json",results)
    save_json(out/"inner_answers.json",inner_results)
    desc=container["sealed_archive"]["descriptor"]
    report={
      "challenge":container["title"],
      "source":{"name":input_path.name,"bytes":len(raw),"sha256":hashlib.sha256(raw).hexdigest()},
      "outer":{"puzzles_solved":len(results),"encrypted_pages_verified":len(outer_checks),"pages":outer_checks},
      "sealed_archive":{"token":token,"bytes":len(archive_plain),
         "expected_bytes":desc["bytes"],"sha256":hashlib.sha256(archive_plain).hexdigest(),
         "expected_sha256":desc["sha256"],"length_and_sha256_match":True},
      "dispatch":dispatch_info,
      "inner":{"records_decrypted":len(inner_checks),"puzzle_records":len(inner_results),
         "puzzle_cases_solved":sum(len(v["cases"]) for v in inner_results),
         "compressed_stream_roundtrips":len(inner_checks),
         "terminal_plaintext_recompression_matches":bool(inner_checks[-1]["matching_zlib_levels"]),
         "records":inner_checks,
         "provided_answer_sha256_checks":answer_hash_checks},
      "flag":flag,"scoreboard_acceptance_tested":False,
      "performance":{"elapsed_seconds":time.monotonic()-started,
         "peak_rss_mib":resource.getrusage(resource.RUSAGE_SELF).ru_maxrss/1024,
         "address_space_limit_mib":memory_mib},
      "environment":{"python":sys.version.split()[0],"numpy":np.__version__,
                     "scipy":__import__("scipy").__version__},
      "verification_note":"SHA-256 checks validate supplied digests. The inner SHAKE/XOR stream is not authenticated encryption. All inner streams inflate completely and their recovered compressed bytes round-trip. Some nonterminal pages do not match recompression under default zlib settings; compression parameters are not specified by the source. The terminal plaintext does recompress and re-encrypt exactly."
    }
    save_json(out/"verification.json",report)
    print("FLAG",flag,flush=True)
    print("REPORT",out/"verification.json",flush=True)
    return report

if __name__=="__main__":
    try:
        solve_file(_ARGS.input,_ARGS.output,_ARGS.memory_mib)
    except (ValueError,AssertionError,RuntimeError,KeyError,zlib.error) as exc:
        print(f"ERROR: {type(exc).__name__}: {exc}",file=sys.stderr,flush=True)
        raise
```
<!-- END EMBEDDED SOLVER -->

