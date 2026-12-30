# Clockwork Requiem

## 1. Result, scope, and reproducibility

**Status: solved from the supplied original binary.**

```text
BYPASS_CTF{clockwork_requiem_f38c7f1ac5e4b2e2c79f95b27d2120c6}
```

The flag above is the literal UTF-8 plaintext of archive record **61**. It is not
the outer dispatch wrapped in a flag prefix, not an inferred story answer, and
not a string hard-coded into the solver.

Challenge description:

> A salvaged FEDRA terminal bears the remnants of a final evacuation order.
> Whatever happened afterward remains buried in history.

Input: `Clockwork_Requiem.cvm`  
Size: **702,333 bytes**  
SHA-256: `a48dbf7198c211dc2ac7e5e0dde423b2548cd27104aecd218f4bb33dcd0923ff`

The result is locally verified against this exact input. No competition-server
submission was made. The complete solver in section 10 computes every intermediate
answer from the original file. It does not read saved answers, recovered model
files, or earlier challenge solutions. The answer catalog is included for
inspection and debugging, not as an input shortcut.

### Run the complete solution

Use Python **3.10 or later**, with NumPy, SciPy, and Pillow installed:

```bash
python -m pip install numpy scipy Pillow
python solve_clockwork_requiem.py Clockwork_Requiem.cvm --out recovered
python -m unittest -v test_clockwork_requiem.py
```

Place the original file, solver, and test file together when running the tests.
The tested environment used NumPy 2.3.5, SciPy 1.17.0, and Pillow 12.3.0.
The first independently launched standalone run completed in **14.076 seconds**
in the available environment; this is a measurement, not a runtime guarantee.

The solver writes `recovered/flag.txt`, all decrypted records, all canonical
answers, inferred models, error locations, a record manifest, and a verification
report. Output checkpoints are never read back as solution inputs.

### Overall path

```text
CVM3 file
  -> parse seven outer TLVs
  -> infer instruction packing from damaged assembler fixtures
  -> infer the masked/permuted 80-cell export bus
  -> infer opcode semantics from 100 compound traces
  -> reverse 6,500 instructions and replay forward
  -> validate CV frame and dispatch CRC32
  -> use dispatch as the first archive key input
  -> decrypt 60 CVM4 records and solve two puzzles in each
  -> use record 60's two exact answers to decrypt record 61
  -> literal BYPASS_CTF flag
```

The archive contains **120 puzzle instances spanning 79 distinct puzzle types**.
The complete method catalog below covers every type, and the answer catalog
contains every exact answer needed to traverse the chain.

## 2. Inspect and parse the binary container

The first four bytes are `CVM3`. Everything after the magic is a sequence of:

```text
ASCII tag (4 bytes) | payload length (u32 big-endian) | payload
```

The outer sections have these offsets. Offsets refer to the original file, not
a decompressed buffer.

| Tag | Header offset | Payload offset | Payload bytes | Purpose |
|---|---:|---:|---:|---|
| `HEAD` | `0x4` | `0xc` | 383 | VM rules and initial-frame layout |
| `ASMB` | `0x18b` | `0x193` | 288 | Logical/physical assembler fixtures |
| `TRCE` | `0x2b3` | `0x2bb` | 17,165 | Compound calibration traces |
| `PROG` | `0x45c8` | `0x45d0` | 19,500 | Packed main instruction stream |
| `TERM` | `0x91fc` | `0x9204` | 80 | Masked/permuted terminal cell export |
| `ARCI` | `0x9254` | `0x925c` | 418 | Archive transport and key-derivation rules |
| `ARCV` | `0x93fe` | `0x9406` | 664,439 | Length-prefixed encrypted record bodies |

Validate every length before slicing. Reject incomplete headers and payloads.
No execution of the uploaded file is required: the solution interprets its
explicit data structures.

### The actual HEAD instructions

```text
CV3; 80 unsigned byte cells; mod 256.
ASMB: logical[3], physical[3]. TRCE: count:u8, before[80], physical[3*count], export[80].
Logical: opcode,a,b. Operations: XOR a^=b; ADD a+=b; ROL rotate a left b; SWAP cells a,b; MIX a+=cell[b]; MUL a*=2*b+1; XORMIX a^=cell[b].
PROG: physical instruction stream. TERM: exported terminal cells.
Initial frame: CV|length:u8|data|crc32be|padding.
```

The 19,500-byte `PROG` is exactly 6,500 three-byte instructions. The machine has
80 unsigned byte cells, so arithmetic is modulo 256. The immediate field `b`
and a register-index field using the same physical position must not be confused.

## 3. Recover the outer reversible VM

### 3.1 Infer instruction serialization despite damaged fixtures

Each `ASMB` fixture occupies six bytes:

```text
logical opcode,a,b | serialized byte0,byte1,byte2
```

For each serialized position, try each logical source field. Across all fixtures,
count `logical[source] XOR serialized[position]`. A fixed XOR mask produces
a strong consensus; an unrelated source does not.

There are 48 fixtures. The recovered serialization is:

```text
physical[0] = a      XOR 0x75
physical[1] = opcode XOR 0x9e
physical[2] = b      XOR 0x03

source-field indices: 1,0,2
decimal XOR masks:   117,158,3
```

The three winning consensus counts are **48, 44, and 47**, respectively.
The damaged physical bytes are fixture/slot pairs `(0,1)`, `(22,1)`, `(33,1)`,
`(44,1)`, and `(11,2)`, using zero-based indices. Treating any one fixture as
authoritative would therefore be unsafe.

### 3.2 Infer the masked register export bus

A trace is:

```text
instruction count:u8
initial canonical cells:80 bytes
packed instructions:3*count bytes
terminal exported cells:80 bytes
```

The 100 compound traces each contain only a few operations. Most registers are
unchanged in any one trace. For exported slot `j`, vote over canonical cell `i`
and XOR value `m` using:

```text
initial[i] XOR exported[j] = m
```

The winning `(source, mask)` for each slot gives:

```text
exported[j] = canonical[source[j]] XOR mask[j]
canonical[source[j]] = exported[j] XOR mask[j]
```

Require the 80 sources to be a permutation. The winning vote counts range from
88 to 99 out of 100. These votes propose a model; the subsequent complete trace
replays validate it. The full recovered bus appears in appendix A and in
`recovered/vm_evidence.json`.

### 3.3 Infer the seven numeric opcode meanings

Undo the export bus and enumerate all `7! = 5,040` bijections from numeric opcodes
to the seven documented operations. Reject a mapping at its first failed complete
trace. Exactly one mapping reproduces all 100 traces:

| Opcode | Operation | Forward update | Inverse update |
|---:|---|---|---|
| 0 | SWAP | swap cells a,b | same swap |
| 1 | ROL | rotate cell a left by b modulo 8 | rotate right |
| 2 | ADD | cell[a] += b modulo 256 | subtract b |
| 3 | MIX | cell[a] += cell[b] modulo 256 | subtract current cell[b] |
| 4 | XORMIX | cell[a] ^= cell[b] | same XOR |
| 5 | MUL | cell[a] *= 2*b+1 modulo 256 | multiply by inverse of 2*b+1 |
| 6 | XOR | cell[a] ^= b | same XOR |

For multiplication, `2*b+1` is odd and therefore invertible modulo 256.
Reverse the order of instructions as well as each instruction's action.
For the register-to-register inverses, distinct operands matter: an aliased MIX
or XORMIX would not be invertible by these rules.

**Do not reuse the outer multiplication rule blindly inside the archive.**
The later Packed Oracle and Clockwork Oracle specifications use `b OR 1`,
which is a different odd multiplier.

### 3.4 Reverse PROG, replay, and validate the dispatch

Unexport `TERM`, run the 6,500 inverse instructions, and obtain the initial
80-byte frame. Run all 6,500 forward instructions again and require an exact
match to the canonical terminal cells.

The initial frame is:

```text
"CV" | length:u8 | dispatch bytes | CRC32:u32 big-endian | padding
```

Its data length is 57 bytes. The recovered dispatch is:

```text
DISPATCH-9927B37413FDF6BD03939E75862524944384AA9E80D74667
```

Its stored and recomputed CRC32 both equal **`9a13a7a7`**.

This dispatch is **not the flag**. It is the first archive key input.

## 4. Open the chained archive

### 4.1 Read the archive rules, not an assumed format

The actual `ARCI` payload is:

```json
{
  "edition": "4",
  "count": 61,
  "transport": "CVM ARCV section: repeated u32be length | ciphertext in order; inflated CVM4 with SPEC and DATA u32be-length TLVs.",
  "stream": "XOR SHAKE256(domain ASCII || sequence u32be || previous UTF-8); inflate zlib",
  "domain": "CR",
  "sequence": "1-based",
  "initial": "recovered dispatch",
  "previous": "canonical record answers in printed order, joined by LF, no trailing LF",
  "terminal": "UTF-8 flag"
}
```

Split `ARCV` into exactly 61 entries, each:

```text
ciphertext_length:u32 big-endian | ciphertext bytes
```

For sequence `n`, beginning at **1**, compute:

```text
seed      = ASCII("CR") || uint32be(n) || UTF8(previous)
keystream = SHAKE256(seed, output_length=len(ciphertext))
compressed = ciphertext XOR keystream
plaintext  = zlib_inflate(compressed)
```

There is no extra SHA-256 key-derivation step here, no HMAC, no hexadecimal
conversion of `previous`, and no salt. Those would describe different challenges.

The exact decryption helper used in the solver is:

```python
def decrypt_record(ciphertext, sequence, previous, domain=b"CR"):
    key_stream = hashlib.shake_256(domain + sequence.to_bytes(4, "big") + previous).digest(len(ciphertext))
    compressed = bytes(a ^ b for a, b in zip(ciphertext, key_stream))
    inflater = zlib.decompressobj()
    plain = inflater.decompress(compressed) + inflater.flush()
    require(inflater.eof and not inflater.unused_data and not inflater.unconsumed_tail,
            "Incomplete zlib stream or trailing bytes")
    return plain
```

Require a complete zlib stream with no trailing bytes. Successful inflation alone
is not a cryptographic authentication claim; it is one structural consistency
check alongside the recovered VM, canonical puzzle answers, embedded checksums,
and full-chain reproduction.

### 4.2 Preserve repeated inner TLV tags

Records 1–60 inflate to `CVM4` with this ordered structure:

```text
CVM4
  SPEC | first puzzle's title, instructions, canonical answer format
  DATA | first puzzle's observations as JSON
  SPEC | second puzzle's title, instructions, canonical answer format
  DATA | second puzzle's observations as JSON
```

**Keep an ordered list, not a dictionary keyed by tag.** Converting to a
dictionary would silently overwrite the first SPEC and DATA. Observations are
named and may contain structured JSON, text, or Base64-encoded binary data.
Decode Base64 as bytes; do not coerce binary data into text.

### 4.3 Canonical answers are the next key input

Solve both puzzles in their printed order. The next key input is:

```text
first_answer + "\n" + second_answer
```

Encode that exact string as UTF-8 with **no trailing newline**. Do not use a
JSON representation, quote the strings, hash them first, add spaces, or reverse
their order. Leading zeros, case, decimal versus hexadecimal notation, sorted
indices, and tie-breaking rules all matter.

The solver computes the answers directly from DATA, independently checks every
embedded field explicitly named `answer_sha256`, writes evidence, and only then
attempts the next record. A mistake is normally detected immediately by the next
zlib/record-structure check.

## 5. Worked examples from this exact file

These examples show how the individual methods connect to actual recovered
answers. Section 6 then covers all 79 types, including every remaining puzzle.

### 5.1 Record 1: corrupted interaction model and exponent ledger

For Interaction Ghost, enumerate every candidate feature pair `(a,b)`. Augment
the row with a constant, its six features, and the product `feature[a]*feature[b]`.
Fit candidate bounded integer coefficient vectors from independent subsets,
then score **all** observations with exact integer arithmetic. Require the
stated corrupt-row count and a nonzero interaction coefficient.

The accepted interacting features are **1 and 3**. In canonical order, the
intercept, six linear coefficients, and interaction coefficient are:

```text
6,-12,-2,7,13,7,-1,7
```

The 14 rejected row IDs are:

```text
I00,I01,I06,I08,I09,I15,I16,I20,I24,I28,I30,I38,I40,I42
```

The second puzzle, Exponent Ledger, recovers the following eight exponents:

```text
23469,31209,12079,10379,32827,39285,11729,29795
```

Its decoded answer is:

```text
K2RPS2ASBUMBL9L4PDRYYLFRNW5AYFBH
```

Join the complete Interaction Ghost serialization with that message using one
LF. This exact byte string opens record 2.

### 5.2 Record 8: another VM, with different encodings

Packed Oracle is not the outer machine reused unchanged. Its recovered parameters
are:

```text
physical source fields: 1,2,0
decimal XOR masks:      233,61,56
bad fixture indices:   3,8,14,22
export permutation:    14,11,2,15,12,4,1,0,8,13,6,9,5,3,10,7
numeric operations:    18:MIX,44:ROL,46:SWAP,68:ADD,70:XOR,91:MUL,175:XORMIX
initial register hex:  a713ecbcdafea8be4af7263a3f00cd77
```

All 100 complete traces replay, and all 3,200 main instructions reverse and replay.
The required answer contains **all five fields**, not only the recovered initial
bytes. Here `MUL` uses `b | 1`.

### 5.3 Record 9: keys, doors, switches, waits, and clock phases

A plain shortest path on grid positions is insufficient. The same position may
be useful or blocked depending on which keys were already collected, which doors
have been permanently opened, switch bits, and arrival time modulo five.

Use Dijkstra on:

```text
(position, picked_key_mask, opened_door_mask, switch_mask, time_mod_5)
```

Compare candidates by `(time, full_move_string)` for the exact tie-break.
The solution reaches time **122**. The search settles 332,337 states in this
instance. The canonical answer is:

```text
122|DLLLULLDDDDLRRRRRRRDDRRRRUUUURRLLLULUUUURUDRRRDDRRDRDDDDLDLLLLDLLLLUULLLDLLLUUUUUUDDDDDDRRRURRRDDRRDRRRDRRRRDD
```

The final masks are picked=7, opened=7, switches=15, and the clock phase is 2.
Waiting does not toggle the switch or recollect a key on the current tile.

### 5.4 Record 12: an exact dispatch schedule

Factory Interlock asks for a dispatch sequence, not an arbitrary ordering of
start times. Each selection schedules that job's next operation at the maximum
of job readiness and machine readiness.

The lower bounds used in the search are:

```text
max_j(job_ready[j] + remaining_duration_of_job_j)
max_m(machine_ready[m] + remaining_work_on_machine_m)
```

Lexicographic job-index branching preserves the specified tie-break. The optimum
makespan is **36**, with canonical answer:

```text
36|0,1,0,1,2,2,3,0,3,4,2,3,4,1,4
```

The replayed operation timeline is:

| Dispatch step | Job | Operation | Machine | Start | End |
|---:|---:|---:|---:|---:|---:|
| 1 | 0 | 0 | 1 | 0 | 8 |
| 2 | 1 | 0 | 2 | 0 | 8 |
| 3 | 0 | 1 | 2 | 8 | 12 |
| 4 | 1 | 1 | 1 | 8 | 15 |
| 5 | 2 | 0 | 0 | 0 | 6 |
| 6 | 2 | 1 | 2 | 12 | 20 |
| 7 | 3 | 0 | 0 | 6 | 11 |
| 8 | 0 | 2 | 0 | 12 | 18 |
| 9 | 3 | 1 | 2 | 20 | 28 |
| 10 | 4 | 0 | 1 | 15 | 22 |
| 11 | 2 | 2 | 1 | 22 | 29 |
| 12 | 3 | 2 | 1 | 29 | 33 |
| 13 | 4 | 1 | 0 | 22 | 26 |
| 14 | 1 | 2 | 0 | 26 | 33 |
| 15 | 4 | 2 | 2 | 28 | 36 |

### 5.5 Record 30: quadratic placement, not just a linear assignment

For instrument-site bijection pi, the objective is:

```text
sum_i fixed[i, pi(i)]
+ sum_(i<j) interaction[i,j] * Manhattan(site[pi(i)], site[pi(j)])
```

A Hungarian assignment using only the fixed costs would not solve this
quadratic objective. In the implemented branch-and-bound, a Hungarian assignment
is used only to obtain an **admissible lower bound** after including assigned
interactions and optimistic unassigned pair-distance terms.

The unique optimum is:

```text
0,10,5,8,1,9,6,3,7,4,2|7525
```

The full objective recomputes to **7,525**. The search visits 2,201 nodes for this
instance. A separate small-instance regression test compares this implementation
against every placement permutation.

### 5.6 Record 32: flow with an optimality certificate

Reservoir Relay requires exactly 21 units from node zero to node 30.
Shortest augmenting paths send **9, 8, and 4** units, at marginal costs
5,693,829; 10,448,692; and 10,515,813.

```text
9*5693829 + 8*10448692 + 4*10515813 = 176897249
```

The positive-flow answer is:

```text
176897249|P000:12,P003:9,P008:12,P025:9,P040:12,P048:9,P058:12,P069:12,P080:9,P090:8,P091:4,P106:9,P115:17,P116:4
```

After checking capacities and conservation, the solver checks residual-network
potentials. Every remaining residual edge has nonnegative reduced cost, so there
is no negative-cost residual cycle that could improve this fixed-value flow.
These integer precision costs must not be rounded.

### 5.7 Record 60 unlocks the flag

The final itinerary visits all 15 nodes once, respecting precedence, for fee 593:

```text
593|0,1,5,9,7,3,12,6,11,10,8,13,2,4,14
```

Serial Operators then fits each tag's affine map over F65537, reverses its
80-operation program, and recovers initial cell **10459**. Replaying from 10459
reaches the recorded terminal cell **9769**.

Therefore the exact previous-answer bytes for sequence 61 are:

```text
593|0,1,5,9,7,3,12,6,11,10,8,13,2,4,14
10459
```

There is one LF between these lines and **no LF at the end**.
Their computed SHA-256 is
`3a390ae02306786ee4c0ef9cf3d4423f270e63620919e3f6faa897c6b5b26bf4`.
This digest is provided as a diagnostic; the digest itself is **not** the key input.

Decrypting the 70-byte ciphertext of record 61 with domain `CR` and sequence 61
inflates to the **62-byte** flag:

```text
BYPASS_CTF{clockwork_requiem_f38c7f1ac5e4b2e2c79f95b27d2120c6}
```

Computed SHA-256 of that literal plaintext, without a newline:

```text
cc81b2a313dbba3118aa84b7413083fbae3b4491f50b7dfcd540bfdd169c9227
```

That SHA-256 is a reproducibility hash computed during recovery, not a stored
authentication tag in the challenge.

## 6. Complete puzzle-method catalog

Occurrences are `record.task`, with both numbers one-based. Specifications
quoted here are taken from the **current Clockwork Requiem file**, not from
another challenge. All repeated occurrences are independently solved from their
own observations. The implementation expressions identify the relevant function
in the complete source.

### 6.01. Adjacent Powers

**Occurrences:** 17.2.  
**Implementation:** `E_solve_adjacent`.

**Original specification for the first occurrence:**

> The permutation is a single cycle of 43 labels. Probe columns are input,p^k(input),p^(k+1)(input) for fixed unknown k. Targets are one-step images.
> 
> Canonical answer: preimages in order comma-separated.

**Recovery method.** Each calibration triple gives p^k(x) and p^(k+1)(x), so its second and third components directly reveal one edge of p, regardless of the unknown k. Recover and validate the full single-cycle permutation, derive the exponent modulo its cycle length, then invert the target powers and check the answer hash.

**Evidence:** `observations.json`.

### 6.02. Affine Transport

**Occurrences:** 06.2, 53.2.  
**Implementation:** `C_solve_affine_transport`.

**Original specification for the first occurrence:**

> Calibration vectors record `(input,output)` for an unknown invertible byte-affine arithmetic function output=(odd_multiplier*input+bias) mod 256. Six calibration records were replaced. The main stream was generated by feeding each original byte XOR the previous encoded byte (or initial feedback at byte zero) into the function. Recover multiplication and bias, invert the causal feedback, and check the archive digest.
> 
> Canonical answer: the 48 ASCII bytes at zero-based offset 256 in the reconstructed stream.

**Recovery method.** Enumerate invertible odd gains modulo 256 and infer bias by calibration consensus with the exact fault count. Undo the affine map on each capture byte, then undo feedback using the previous ciphertext byte, not the previous recovered plaintext. Validate the full recovered archive length and SHA-256 before returning its requested 48-byte slice.

**Evidence:** `capture.bin`, `card.json`.

### 6.03. Archive of Echoes: Broken Directory

**Occurrences:** 16.2.  
**Implementation:** `C_solve_echoes`.

**Original specification for the first occurrence:**

> The archive directory was lost, leaving anonymous binary block fragments from two format revisions. Both headers are eight bytes. Revision A layout is little-endian `parent_tag:u8, ordinal:u8, payload_length:u16, plaintext_crc32:u32`; revision B layout is big-endian `plaintext_crc32:u32, ordinal:u8, parent_tag:u8, payload_length:u16`. No header identifies the revision. The stored payload is XOR-whitened with the single byte `(parent_tag XOR (ordinal*29)) & 255`. Undo whitening, then interpret A's pairs as count,value and B's as value,count; zero counts are invalid. Expand runs, then undo bytewise XOR-delta coding (each delta XOR previous plaintext byte, initially zero). Only internally valid CRC32 blocks qualify. Ordinal is the genuine block position modulo 8. The parent tag is the low byte of the previous genuine block's CRC32; the first parent tag is zero. Some checksum-valid alternatives deliberately collide in that low byte. Use the trusted terminal CRC, block count and full archive SHA-256 on the card to identify the genuine chain.
> 
> Canonical answer: all genuine plaintext blocks concatenated in order.

**Recovery method.** Try both documented fragment-header revisions and byte orders. Undo the parent/ordinal whitening, decode revision-dependent run-length pairs, and undo cumulative XOR deltas. Validate each plaintext CRC and deduplicate identical valid fragments. Search ordinal/parent chains, requiring the terminal CRC and assembled archive hash; individually valid fragments alone do not establish the correct chain.

**Evidence:** `directory-card.json`, `fragments/000.bin`, `fragments/001.bin`, `fragments/002.bin`, `fragments/003.bin`, `fragments/004.bin`, `fragments/005.bin`, `fragments/006.bin`, `fragments/007.bin`, `fragments/008.bin`, `fragments/009.bin`, `fragments/010.bin`, `fragments/011.bin`, `fragments/012.bin`, `fragments/013.bin`, `fragments/014.bin`, `fragments/015.bin`, `fragments/016.bin`, `fragments/017.bin`, `fragments/018.bin`, `fragments/019.bin`, `fragments/020.bin`, `fragments/021.bin`, `fragments/022.bin`, `fragments/023.bin`, `fragments/024.bin`, `fragments/025.bin`, `fragments/026.bin`, `fragments/027.bin`, `fragments/028.bin`, `fragments/029.bin`, `fragments/030.bin`, `fragments/031.bin`, `fragments/032.bin`, `fragments/033.bin`, `fragments/034.bin`, `fragments/035.bin`, `fragments/036.bin`, `fragments/037.bin`, `fragments/038.bin`, `fragments/039.bin`, `fragments/040.bin`, `fragments/041.bin`, `fragments/042.bin`, `fragments/043.bin`, `fragments/044.bin`, `fragments/045.bin`, `fragments/046.bin`, `fragments/047.bin`, `fragments/048.bin`, `fragments/049.bin`, `fragments/050.bin`, `fragments/051.bin`, `fragments/052.bin`, `fragments/053.bin`, `fragments/054.bin`, `fragments/055.bin`, `fragments/056.bin`, `fragments/057.bin`, `fragments/058.bin`, `fragments/059.bin`, `fragments/060.bin`, `fragments/061.bin`, `fragments/062.bin`, `fragments/063.bin`, `fragments/064.bin`, `fragments/065.bin`, `fragments/066.bin`, `fragments/067.bin`, `fragments/068.bin`, `fragments/069.bin`, `fragments/070.bin`, `fragments/071.bin`, `fragments/072.bin`, `fragments/073.bin`, `fragments/074.bin`, `fragments/075.bin`, `fragments/076.bin`, `fragments/077.bin`, `fragments/078.bin`, `fragments/079.bin`, `fragments/080.bin`, `fragments/081.bin`, `fragments/082.bin`, `fragments/083.bin`, `fragments/084.bin`, `fragments/085.bin`, `fragments/086.bin`, `fragments/087.bin`, `fragments/088.bin`, `fragments/089.bin`, `fragments/090.bin`, `fragments/091.bin`, `fragments/092.bin`, `fragments/093.bin`, `fragments/094.bin`, `fragments/095.bin`, `fragments/096.bin`, `fragments/097.bin`, `fragments/098.bin`, `fragments/099.bin`, `fragments/100.bin`, `fragments/101.bin`, `fragments/102.bin`, `fragments/103.bin`, `fragments/104.bin`, `fragments/105.bin`, `fragments/106.bin`, `fragments/107.bin`, `fragments/108.bin`, `fragments/109.bin`, `fragments/110.bin`, `fragments/111.bin`, `fragments/112.bin`, `fragments/113.bin`, `fragments/114.bin`, `fragments/115.bin`, `fragments/116.bin`, `fragments/117.bin`, `fragments/118.bin`, `fragments/119.bin`, `fragments/120.bin`, `fragments/121.bin`, `fragments/122.bin`, `fragments/123.bin`, `fragments/124.bin`, `fragments/125.bin`, `fragments/126.bin`, `fragments/127.bin`, `fragments/128.bin`, `fragments/129.bin`, `fragments/130.bin`, `fragments/131.bin`, `fragments/132.bin`, `fragments/133.bin`, `fragments/134.bin`, `fragments/135.bin`, `fragments/136.bin`, `fragments/137.bin`, `fragments/138.bin`, `fragments/139.bin`, `fragments/140.bin`, `fragments/141.bin`, `fragments/142.bin`, `fragments/143.bin`, `fragments/144.bin`, `fragments/145.bin`, `fragments/146.bin`, `fragments/147.bin`, `fragments/148.bin`, `fragments/149.bin`, `fragments/150.bin`, `fragments/151.bin`, `fragments/152.bin`, `fragments/153.bin`, `fragments/154.bin`, `fragments/155.bin`, `fragments/156.bin`, `fragments/157.bin`.

### 6.04. Balanced Severance

**Occurrences:** 36.2.  
**Implementation:** `X_solve_severance`.

**Original specification for the first occurrence:**

> Partition the fictional graph's vertices into two sets of eleven. Vertex zero lies on the left. Every quota group imposes its exact count of left vertices. Each weighted edge contributes its weight iff its endpoints are on opposite sides. Minimize the total cut weight, then choose the lexicographically smallest ascending left vertex vector among ties.
> 
> Canonical answer: minimum cut cost, `|`, left vertex indices in ascending decimal comma-separated order.

**Recovery method.** Enumerate every left set of the specified size that contains vertex zero; this removes the left/right symmetry. Represent each candidate and quota group as bit masks, and reject candidates whose intersection popcounts violate any quota. Sum an edge's weight exactly when its endpoint membership bits differ. Minimize the pair (cut cost, ascending left tuple), so the required lexicographic tie-break is explicit. This instance needs at most C(21,10)=352,716 candidate left sets, not an unconstrained graph-cut approximation.

**Evidence:** `partition.json`.

### 6.05. Binary Lattice

**Occurrences:** 02.2.  
**Implementation:** `lambda obs: C_solve_binary_lattice(obs['binary-calibration.json'])`.

**Original specification for the first occurrence:**

> A fictional binary encoder maps twenty input bits to twenty output bits using one invertible affine transformation over GF(2). Integer representations are little-endian by bit index. The calibration captures known inputs and outputs, but a sparse set of output bits was corrupted independently. The main capture is fault-free. Infer each output parity mask and constant, then invert the main blocks. Calibration errors are sparse enough for robust consensus.
> 
> Canonical answer: recovered raw input integers as five lowercase hex digits each (including leading zeros), comma-separated in capture order.

**Recovery method.** Use bit-packed Gaussian elimination to infer an affine GF(2) transform from noisy calibration pairs. Build a separate consensus model for each output bit under its specified fault limit. Invert the complete binary matrix for every captured value and replay the transform to check it exactly. Render fixed-width lowercase hexadecimal values, retaining leading zeros.

**Evidence:** `binary-calibration.json`.

### 6.06. Black Pendulum: Phantom Clock

**Occurrences:** 11.2.  
**Implementation:** `E_solve_pendulum`.

**Original specification for the first occurrence:**

> The instrument follows exact fixed-point mechanics: on tick t, update `v=v+impulse[t]-floor(x/d)` then `x=x+v`. Its secondary sensor samples positions after updates, but the recorded tick has an unknown constant shift k: a record labeled t measures physical tick t+k. A sensor reading is `gain*x+bias`; six readings were replaced by arbitrary different values. The terminal physical position is trusted. All unknown integer bounds and admissible gains appear in the file. Recover the initial state, divisor, terminal velocity, clock shift, sensor gain and bias, and the false readings.
> 
> Canonical answer: `initial_x,initial_v,d,final_v,k,gain,bias|` followed by the six corrupted recorded ticks sorted numerically, comma-separated.

**Recovery method.** Enumerate the permitted terminal velocity and drag parameter, then invert the exact integer dynamics: previous_x=x−v and previous_v=v−impulse+floor(previous_x/d). Reject initial states outside bounds. Search clock shifts and permitted gains; vote for the integer bias over recorded readings and require the expected inlier count. Respect Python-style floor division for negative positions, report bad recorded tick IDs, and replay to the terminal position.

**Evidence:** `sensor.json`.

### 6.07. Blackout Timetable

**Occurrences:** 21.2, 46.1.  
**Implementation:** `X_solve_blackout`.

**Original specification for the first occurrence:**

> A fictional transit network's gate schedule file was lost. For a gate with unknown period p, phase a and open span s, departure t is legal exactly when `(t-a) mod p < s`. Phase is canonical in [0,p); span is a positive integer less than p. Calibration tests contain the stated number of false binary observations per gate. Infer each schedule. Route starts at the first node at tick zero, visits both listed checkpoints, ends at the last node and must use all four colors within the resource and deadline budgets. Edge records are `[id,origin,destination,toll,duration,energy,risk,color,gate]`. Wait until the earliest legal departure. Changing edge color incurs change_fee, first color incurs no fee. The first checkpoint grants a voucher used exactly once on a later edge of permit_color, reducing that toll by permit_discount, floored at zero. Minimize toll, then arrival, then lexicographic node sequence, then voucher edge ID.
> 
> Canonical answer: gate schedules `tag:period,phase,span` in tag order joined by semicolons, `|`, route nodes joined by `>`, `|voucher-edge-ID|cost|arrival`.

**Recovery method.** For each gate, exhaust the stated period, canonical phase, and positive span ranges. Retain the unique schedule with exactly the stated number of wrong calibration readings. Then search the provided forward-only directed network with state containing arrival time, resource totals, visited colors/checkpoints, previous edge color, and voucher availability/use. On an edge, wait to its earliest legal departure, charge color-change fees, and consider the eligible one-time voucher after the first checkpoint. Prune with resource/deadline bounds and an optimistic remaining-toll bound. Compare complete candidates by (cost, arrival, numeric node sequence, voucher edge ID), then independently replay the winning route and all gate readings. The solver checks the forward-only assumption before using it; this is not a claim that arbitrary cyclic constrained routing is equally easy.

**Evidence:** `gate-experiments.json`, `network.json`.

### 6.08. Broken Telegraph: Lost Codebook

**Occurrences:** 18.1, 46.2.  
**Implementation:** `lambda obs: C_solve_telegraph(obs['telegraph.json'])`.

**Original specification for the first occurrence:**

> The sender used canonical Huffman coding: order characters by (code length, ASCII character), assign the first code value zero, left-shift the running code on length increases, and increment after each assignment. Four symbol code lengths are unknown, but their unordered multiset survived. The raw MSB-first encoded bits were split into four lanes by position modulo four and concatenated in lane order. The transmitted stream contains one contiguous burst of flipped bits in each specified half-open window [start,end). Each burst has length 2,3 or 4 and lies wholly within its window. The receiver retains plaintext length and CRC32. Recover the missing code lengths, repair both bursts in transmitted-lane coordinates, deinterleave, and decode the whole message with no padding.
> 
> Canonical answer: plaintext `|` then two `start:length` entries in window order separated by commas, `|` then the four missing `character:length` entries in ASCII character order, comma-separated. Starts are zero-based.

**Recovery method.** Undo the lane interleave, preserving the map from transmitted bit positions to raw bit positions. Enumerate assignments of the erased code-length multiset and construct each canonical prefix code in (length, character) order. Enumerate permitted burst starts and lengths in the damaged windows, XOR their masks, and decode the complete bit stream. Require the expected plaintext length and CRC32. Report the plaintext, burst locations, and erased code lengths in exactly the requested order.

**Evidence:** `telegraph.json`.

### 6.09. Calibration Film

**Occurrences:** 21.1, 47.1.  
**Implementation:** `J_solve_calibration_film`.

**Original specification for the first occurrence:**

> A binary archive was recorded as four-bit symbols in an original PPM calibration film. The red channel is drawn near one of sixteen distinct prototype values, and the calibration triples identify the prototypes with one unit of noise. Each film row was cyclically shifted left by the recorded amount. Undo the row shifts; read symbols row-major, high nibble first, and recover the original archive bytes, discarding padding after the declared size. Green and blue are constant reference channels.
> 
> Canonical answer: the 48 ASCII bytes at zero-based offset 256 in the reconstructed stream.

**Recovery method.** Parse the binary PPM and undo each row's recorded horizontal shift. Compute red-channel prototypes for the 16 nibble values from the calibration samples. Assign each recovered red level to its nearest prototype, requiring at most one intensity unit of error. Pair nibbles high-first, check the full archive hash, and return the required byte slice.

**Evidence:** `card.json`, `film.ppm`.

### 6.10. Carry Cipher

**Occurrences:** 38.1.  
**Implementation:** `lambda obs: C_solve_carry(obs['observations.json'])`.

**Original specification for the first occurrence:**

> Fixed unknown nonzero a, b and restart S over F257. Each x produces y=a*x+b+S, then S←3*S+5*x+y.
> 
> Canonical answer: ASCII message.

**Recovery method.** Write the hidden state as a known contribution plus 3^i times its unknown initial value. Every calibration symbol then gives one linear equation in the gain, bias, and initial state over the stated prime field. Solve the combined system, invert the gain, decode the target while updating the state with the recovered plaintext and observed ciphertext, and check answer_sha256.

**Evidence:** `observations.json`.

### 6.11. Cipher Cages

**Occurrences:** 23.2, 42.2.  
**Implementation:** `E_solve_cages`.

**Original specification for the first occurrence:**

> An 8-by-8 grid uses every digit 1 through 8 exactly once per row and column. Cells are numbered row-major from zero. Each cage lists its member cells and their exact sum; repeats inside a cage are permitted when they do not violate row/column uniqueness. The sparse givens list cell indices and digits. Establish the unique complete grid.
> 
> Canonical answer: 64 digits, row-major, no separators.

**Recovery method.** Enumerate assignments satisfying each cage sum, filtering impossible within-row or within-column duplicates while not inventing a general no-repeat rule for cages. Combine cage-domain filtering with Latin-square row/column constraints, givens, singles, and small Hall-set eliminations. Branch on the smallest cell domain, require a complete valid board, and check uniqueness by the constraint search.

**Evidence:** `cages.json`.

### 6.12. Circular Multiplication

**Occurrences:** 05.2, 45.2.  
**Implementation:** `lambda obs: C_solve_circular(obs['observations.json'])`.

**Original specification for the first occurrence:**

> One unknown invertible circular-convolution kernel over F257 acts on every 17-cell observation. Terminal zero bytes are padding.
> 
> Canonical answer: ASCII message.

**Recovery method.** Build linear equations for the unknown circular-convolution kernel from all known vector pairs. Solve in the finite field, form the corresponding circulant matrix, and solve its inverse action on each target block. Append the recovered byte-valued field elements in their logical order, remove the prescribed zero padding, and validate the answer SHA-256.

**Evidence:** `observations.json`.

### 6.13. Clockwork Oracle: Scrambled Register Bus

**Occurrences:** 14.1, 56.2.  
**Implementation:** `X_solve_clockwork_oracle`.

**Original specification for the first occurrence:**

> The fictional reversible VM has 20 byte registers. Its seven numeric opcodes are an unknown bijection to XOR (r[a] xor immediate b), ADD (add immediate b mod 256), ROL (rotate r[a] left by b mod 8), SWAP (exchange registers a,b), MIX (add r[b] to r[a] mod 256), MUL (multiply r[a] by odd immediate b OR 1 mod 256) and XORMIX (r[a] xor r[b]). Register-to-register operands are distinct. Instruction operands refer to canonical register indices. Every calibration trace contains a known canonical initial state, several consecutive instructions, and one terminal state exported through an unknown fixed permutation of register positions. There are no individual instruction traces. The main program's terminal state uses that same export permutation. Infer the bus mapping and numeric opcode semantics, then recover the original canonical initial state.
> 
> Canonical answer: initial register bytes as lowercase hex, `|` the twenty zero-based canonical indices in export-slot order, comma-separated, `|` seven `numeric-opcode:OPNAME` pairs sorted numerically, comma-separated.

**Recovery method.** Infer each exported register's canonical source by voting over its equality with initial register values across short compound traces. Most registers are untouched in a trace; require the resulting source indices to form a permutation. Undo this export bus and enumerate all 7! numeric-opcode bijections, retaining only mappings that replay every complete trace. Unexport the main terminal state, reverse the instructions, and replay forward. Here MUL uses (b OR 1), unlike the outer VM's (2*b+1). Return the initial bytes, bus permutation, and numerically sorted opcode mapping.

**Evidence:** `calibration.json`, `program.json`.

### 6.14. Column Cipher

**Occurrences:** 39.2, 45.1.  
**Implementation:** `lambda obs: C_solve_column(obs['observations.json'])`.

**Original specification for the first occurrence:**

> Every seven-symbol block is substituted via the same unknown bijection, then reordered by a fixed unknown positional permutation.
> 
> Canonical answer: ASCII message.

**Recovery method.** For each of seven exported columns, test which input column yields a consistent injective character substitution across all calibration blocks. Combine the column mappings into one permutation and one complete alphabet substitution. Undo substitution and place each recovered character back into its logical column. Respect the explicit target length before checking SHA-256.

**Evidence:** `observations.json`.

### 6.15. Composite Register

**Occurrences:** 07.1.  
**Implementation:** `lambda obs: J_solve_affine_exports({'evidence': [{'name': k, 'json': v} for k, v in obs.items()]})`.

**Original specification for the first occurrence:**

> The same unknown invertible affine map over F257 generated all exports. Five probe exports have one erroneous cell. Terminal zero cells are padding.
> 
> Canonical answer: ASCII message.

**Recovery method.** Augment each input vector with a constant and robustly fit the field-affine output rows using subsets of probes. Accept only a fit with exactly five damaged output cells and at most one per damaged probe. Invert the recovered matrix, subtract the bias from target rows, validate byte ranges and the supplied SHA-256, and remove only the prescribed zero padding.

**Evidence:** `observations.json`.

### 6.16. Congruence Matrix

**Occurrences:** 40.1, 54.2.  
**Implementation:** `E_solve_congruence`.

**Original specification for the first occurrence:**

> Every row supplies a linear congruence in the same five integers in [0, product of all moduli). Exactly three rows per table are false.
> 
> Canonical answer: five decimal integers comma-separated.

**Recovery method.** Within each prime-modulus table, fit the five unknown residues from sampled full-rank row subsets and require exactly three false rows. Combine the recovered residue of each unknown independently with CRT. Because every integer is bounded by the product of all moduli, the least nonnegative CRT representative is the required value. Verify the answer hash.

**Evidence:** `observations.json`.

### 6.17. Coupled Placement

**Occurrences:** 30.1, 51.1.  
**Implementation:** `X_solve_placement`.

**Original specification for the first occurrence:**

> Place eleven fictional instruments bijectively at eleven sites. The placement matrix records fixed instrument-site cost (null means forbidden). Pairwise interactions incur additional cost equal to the symmetric interaction coefficient multiplied by Manhattan distance between assigned sites; count each unordered pair once. Establish the unique optimum.
> 
> Canonical answer: eleven zero-based assigned site indices in instrument order, comma-separated, `|` minimum decimal cost.

**Recovery method.** Search exact bijections from instruments to allowed sites, adding fixed costs and interactions with already placed instruments. For the remaining instruments form a lower-bound cost matrix: twice each fixed-plus-assigned incremental cost, plus a sum of independent minimum distances for interactions with unassigned instruments. A Hungarian assignment on this matrix gives an admissible bound on twice the remaining objective. Prune only when that bound cannot match the incumbent, branch on constrained instruments, and verify the unique minimum by recomputing every unordered interaction pair once. The supplied costs and Manhattan distances are checked; do not count pair costs twice.

**Evidence:** `placement.json`.

### 6.18. Differential Stream

**Occurrences:** 30.2, 59.2.  
**Implementation:** `E_solve_differential_stream`.

**Original specification for the first occurrence:**

> The archival transport used independently stored binary frames. Header layout (big-endian) is sequence:u16, previous plaintext CRC32:u32, payload length:u16, plaintext CRC32:u32. The first previous CRC is zero. Each stored byte is plaintext byte XOR the previous plaintext byte (initially zero per frame), XOR `(parent_crc XOR sequence*41)&255`. Discard corrupted replicas using stated lengths and CRCs; require consecutive sequence and parent links, then verify terminal CRC and archive digest.
> 
> Canonical answer: the 48 ASCII bytes at zero-based offset 256 in the reconstructed stream.

**Recovery method.** Parse each block's big-endian sequence, parent CRC, length, and current CRC. Undo the byte feedback XOR using the previously recovered plaintext byte and the mask derived from parent CRC and sequence. Check each decoded block CRC and length, follow the sequence/parent links, then verify the assembled archive hash and extract the requested bytes.

**Evidence:** `blocks/57207f859e18.dat`, `blocks/70dc2a01fd12.dat`, `blocks/a3ab68391c80.dat`, `blocks/e129e149bae1.dat`, `card.json`.

### 6.19. Erased Stripes

**Occurrences:** 15.1.  
**Implementation:** `E_solve_erased_stripes`.

**Original specification for the first occurrence:**

> The archive was written in independent stripes. Each anonymous shard contains a big-endian two-byte stripe number, a lane number, the specified fixed-size block, and big-endian CRC32 of header plus block. Lanes zero through five are data; lane six is their bytewise XOR. Exactly one shard per stripe is lost. Reconstruct data lanes, concatenate in stripe order, remove zero padding and verify the archive digest.
> 
> Canonical answer: the 48 ASCII bytes at zero-based offset 256 in the reconstructed stream.

**Recovery method.** Parse stripe/lane identifiers, blocks, and their CRCs. For each stripe, recover its missing data lane by XORing the surviving data blocks with the XOR parity block. Reassemble stripes and lanes in logical order, trim to the specified length while checking padding, and verify the full archive SHA-256 before extracting the answer.

**Evidence:** `card.json`, `shards/03a21ed0374b92f6.bin`, `shards/03eacdfeca419cac.bin`, `shards/2b926d4ccc2b3c74.bin`, `shards/3f6462c7d262cc26.bin`, `shards/75331973a20c8b89.bin`, `shards/adf8f3d94535a94c.bin`.

### 6.20. Exponent Ledger

**Occurrences:** 01.2, 41.1.  
**Implementation:** `lambda obs: C_solve_exponent(obs['observations.json'])`.

**Original specification for the first occurrence:**

> Each channel has an unknown odd exponent in [1,65535]. The calibration base has order 65536. Target symbol j uses channel j mod 8; symbols are ASCII.
> 
> Canonical answer: ASCII message.

**Recovery method.** Build discrete-log tables for the small calibration field and recover each channel exponent from its known generator/value pair. Invert those exponents modulo p−1, apply the correct periodic channel inverse to the target, and check ASCII and SHA-256. No large-integer discrete-log attack is required.

**Evidence:** `observations.json`.

### 6.21. Factory Interlock

**Occurrences:** 12.2.  
**Implementation:** `X_solve_factory`.

**Original specification for the first occurrence:**

> Five fictional jobs have three ordered operations `[machine,duration]`. Each machine performs one at a time. Build a dispatch sequence by selecting a job's next operation, scheduling it at max(job ready,machine ready), and updating both to completion. Every operation must appear. Minimize makespan, then select lexicographically smallest full dispatch sequence of job indices.
> 
> Canonical answer: minimum makespan, `|`, fifteen zero-based job indices comma-separated.

**Recovery method.** Enumerate dispatch decisions in lexicographic job-index order. Selecting job j schedules only its next operation, at max(job_ready[j], machine_ready[m]); update both completion times. Lower-bound any completion by every job's ready time plus its remaining work and every machine's ready time plus its remaining work. Memoize equivalent progress/ready-time states and prune branches that cannot improve the first lexicographically encountered best schedule. Replay the final dispatch to construct and validate the complete timeline. Do not substitute a different scheduling model that inserts operations into earlier idle gaps.

**Evidence:** `job-shop.json`.

### 6.22. Feedback Alphabet

**Occurrences:** 13.1, 50.1.  
**Implementation:** `E_solve_feedback_alias`.

**Original specification for the first occurrence:**

> All sequences restart with the same unknown IV. c[i]=m[i]+k[i mod period]+a*c[i-1] mod 251, period 5–10. One calibration cell is wrong.
> 
> Canonical answer: ASCII message.

**Recovery method.** For each allowed period and multiplier over F251, use calibration residues c[i]-m[i]-a*c[i-1] to infer the repeating key by per-position consensus. Recover the initial feedback value and verify the exact damaged-cell count. Decode and hash the target. A key may also be described by an allowed multiple of its fundamental period; deduplicate by hash-valid plaintext, not by parameter tuple, rather than incorrectly rejecting equivalent parameterizations.

**Evidence:** `observations.json`.

### 6.23. Feedback Cell

**Occurrences:** 31.1, 53.1.  
**Implementation:** `E_solve_feedback_cell`.

**Original specification for the first occurrence:**

> One unknown modular linear state update S←a*S+b*input over F65537 applies at every step. Nine or more probe states are available.
> 
> Canonical answer: decimal initial state.

**Recovery method.** Solve the calibration's modular linear system for a and b in state′=a·state+b·input. Starting from the terminal state, traverse inputs backward using state=(state′−b·input)/a modulo p. Check the initial state's decimal-string hash and forward replay.

**Evidence:** `observations.json`.

### 6.24. Field of Mirrors

**Occurrences:** 36.1, 55.2.  
**Implementation:** `C_solve_mirrors`.

**Original specification for the first occurrence:**

> The arithmetic bench lost its modulus register. Every correct register test `[a,b,c,result]` satisfies result=(a*b+c) mod an unknown prime in the stated interval; five records are false. Tag calibration gives `(x,tag)` for an unknown invertible affine relabeling of field evaluation points; three pairs are false. Each mirror row contains two unordered polynomial evaluations at the relabeled point. Both polynomials have the indicated degree and distinct leading coefficients. Every corrupted pair has both an incorrect symmetric sum and product modulo the field. Recover the bench calibration, both polynomials and the actual x values of bad rows.
> 
> Canonical answer: `prime,gain,bias|` then lexicographically smaller constant-first coefficient vector, `|`, larger vector, `|`, bad evaluation points sorted numerically, comma-separated within vectors.

**Recovery method.** Infer the prime from the damaged arithmetic tests, then infer and undo the affine encoding of evaluation tags. For each unordered pair compute its sum and product, which are unaffected by pair order. Repair these two polynomial datasets with Berlekamp–Welch, requiring matching error locations. Factor the quadratic relation by recovering the polynomial square root of S²−4P. Sort the two coefficient vectors canonically and return the calibrated field/tag parameters and corrupt points.

**Evidence:** `bench.json`, `mirrors.json`.

### 6.25. Fractional Press

**Occurrences:** 34.1, 54.1.  
**Implementation:** `lambda obs: C_solve_fractional(obs['press.json'])`.

**Original specification for the first occurrence:**

> A fictional compressor recursively subdivides the half-open interval [0,1) into adjacent subintervals in alphabet order, proportional to supplied positive weights. Each next symbol selects its own subinterval. The final tag is the exact rational integer represented by tag_hex divided by 2^denominator_power, strictly inside the encoded interval. Recover the specified number of characters and validate CRC32. Avoid precision loss.
> 
> Canonical answer: full decoded message.

**Recovery method.** Decode the arithmetic-coding tag with exact integer numerator and denominator arithmetic, never floating point. At each step locate the cumulative-weight interval, output its symbol, and renormalize the rational tag into that interval. Repeat for the exact length, check the tag remains strictly inside the final interval, and verify CRC32.

**Evidence:** `press.json`.

### 6.26. Fragmented Seating

**Occurrences:** 38.2.  
**Implementation:** `X_solve_seating`.

**Original specification for the first occurrence:**

> Ten fictional attendees occupy distinct linear slots numbered zero through nine. Each two-person observation is exact: distance = absolute slot difference, before = a strictly earlier than b, parity = absolute difference modulo 2, gap = minimum absolute difference. Reconstruct the unique arrangement.
> 
> Canonical answer: ten attendee IDs from slot zero through nine, comma-separated.

**Recovery method.** Maintain a domain of unused slots for each attendee. Apply the four exact relation types without conflating them: distance is equality, before is strict order, parity is the absolute difference modulo two, and gap is a lower bound. Choose the attendee with the fewest currently legal slots, propagate constraints after every assignment, and stop with an error if more than one complete arrangement survives. Recheck every observation, then invert attendee-to-slot assignments to the required slot-ordered list.

**Evidence:** `seating.json`.

### 6.27. Frozen Recurrence

**Occurrences:** 23.1, 56.1.  
**Implementation:** `lambda obs: C_solve_recurrence(obs['recurrence.json'])`.

**Original specification for the first occurrence:**

> Each independent experiment starts with eleven exact seed values, oldest first, then evolves according to one common linear recurrence modulo the stated prime. The recurrence multiplies prior values newest-first by eleven unknown coefficients. Exactly one of the seven post-seed recorded values per trace is altered in the observation log; it does not affect real recurrence evolution. Identify the recurrence and predict 32 subsequent samples for the new exact seed.
> 
> Canonical answer: eleven recurrence coefficients, newest first and comma-separated, `|`, then the 32 forecast residues in chronological order, comma-separated.

**Recovery method.** Fit the modular recurrence from trusted initial windows using seeded subset sampling. For validation, reconstruct each trace from its initial seed rather than feeding damaged observations back into the predictor; every trace must have exactly one discrepant later value. Forecast from the terminal seed with coefficients in newest-first order and return both coefficients and forecast.

**Evidence:** `recurrence.json`.

### 6.28. Ghost Instrument: Coupled Sensors

**Occurrences:** 27.2, 51.2.  
**Implementation:** `E_solve_ghost`.

**Original specification for the first occurrence:**

> Two fictional instruments share an affine integer model with eight input features and nine coefficients (intercept first, each in [-27,27]). A exports exact readings in canonical feature order, but more than half its rows come from a coherent alternate model. B stores an unknown permutation of the same feature order, and reports `floor((gain*model(x)+bias)/quantum)*quantum`. B also contains alternate-model rows. Three feature-calibration pairs and five gain-calibration readings are corrupted. The reported bad counts specify how many rows each genuine model must reject. Find the B permutation (at each B index, which zero-based canonical index it stores), the gain and bias, the genuine coefficients and all rejected A/B IDs. Never assume the majority model of A is genuine.
> 
> Canonical answer: nine coefficients comma-separated, `|` the eight permutation indices comma-separated, `|gain,bias|` then all rejected IDs in ASCII ascending comma-separated order.

**Recovery method.** Recover the second instrument's feature permutation from paired calibrations with three corrupt pairs. Enumerate the allowed gain and integer bias, validating the quantized floor rule and five damaged gain readings. Generate candidate bounded affine models from instrument A, then test them jointly against A and B with the exact required rejection counts. A's majority model is deliberately false; cross-instrument consistency, not maximum A consensus, selects the intended coefficients and bad IDs.

**Evidence:** `calibration.json`, `instrument-a.json`, `instrument-b.json`.

### 6.29. Integer Lifts

**Occurrences:** 19.2.  
**Implementation:** `E_solve_integer_lifts`.

**Original specification for the first occurrence:**

> Every i,j,c updates integer cell i by adding c times the square of cell j. Arithmetic is exact.
> 
> Canonical answer: initial integer cells comma-separated.

**Recovery method.** Undo operations in reverse order: replace cell[i] by cell[i]−c·cell[j]^2. Use arbitrary-precision Python integers; reducing modulo a word size would destroy information. The supplied operations have distinct source and destination cells. Hash the exact comma-separated initial vector and replay every forward operation to verify the terminal vector.

**Evidence:** `observations.json`.

### 6.30. Interaction Ghost

**Occurrences:** 01.1.  
**Implementation:** `lambda obs: C_solve_interaction(obs['samples.json'])`.

**Original specification for the first occurrence:**

> A fictional instrument has an integer intercept, six integer affine coefficients and exactly one nonzero pairwise interaction between two distinct input features. All eight coefficients lie within the indicated symmetric bound. Fourteen output samples are false. Neither the feature pair nor the coefficients are known. Find the unique model and all false row IDs.
> 
> Canonical answer: two zero-based feature indices ascending comma-separated, `|` the intercept, six linear coefficients in feature order and final interaction coefficient comma-separated, `|` bad IDs sorted and comma-separated.

**Recovery method.** For every possible interacting feature pair, augment the design matrix with that feature product. Fit bounded integer coefficients from sampled subsets, then score with exact integer arithmetic over all rows. Require a nonzero interaction coefficient and the exact corrupt-row count. Return the interacting indices, intercept/linear/interaction coefficients, and sorted bad record IDs.

**Evidence:** `samples.json`.

### 6.31. Interference Spectrum

**Occurrences:** 04.1.  
**Implementation:** `X_solve_spectrum`.

**Original specification for the first occurrence:**

> Assign every fictional transmitter a channel 0 through 3. Transmitters joined by an interference edge must use different channels. Assignment costs are given per vertex and channel. Minimize total cost and then lexicographically smallest full channel vector in vertex order.
> 
> Canonical answer: optimum cost, `|`, the 21 assigned channel digits without separators.

**Recovery method.** Use an exact weighted four-coloring search. Each unassigned vertex has a four-bit domain; assigning a channel removes it from adjacent domains. Choose a minimum-domain vertex, breaking ties by remaining degree. Bound the remaining cost by the sum of each vertex's cheapest currently legal channel. Preserve equal-cost branches, because the winner is the minimum pair (cost, complete channel tuple), not necessarily the first assignment found.

**Evidence:** `spectrum-graph.json`.

### 6.32. Lane Permutation

**Occurrences:** 16.1, 50.2.  
**Implementation:** `J_solve_serial`.

**Original specification for the first occurrence:**

> The archive traversed eight serial lanes. Each emitted column is a fixed position of the original eight-byte word XOR a fixed single-byte mask. Calibration vectors list original word hex and emitted word hex; four are damaged. Actual lanes were stored separately, in exported-slot order. Reconstruct the original words, discard terminal zero padding after the recorded size, and verify SHA-256.
> 
> Canonical answer: the 48 ASCII bytes at zero-based offset 256 in the reconstructed stream.

**Recovery method.** For each exported byte lane, vote over possible source lanes and XOR masks using the known input/output words. Require a unique best match, a full permutation, and the exact corrupted calibration count. Reassemble the independent lane files word by word, undo masks, check padding and the full archive hash, and return bytes [256:304].

**Evidence:** `card.json`, `lanes/0.bin`, `lanes/1.bin`, `lanes/2.bin`, `lanes/3.bin`, `lanes/4.bin`, `lanes/5.bin`, `lanes/6.bin`, `lanes/7.bin`.

### 6.33. Latent Channel

**Occurrences:** 39.1, 49.2.  
**Implementation:** `lambda obs: C_solve_latent(obs['automaton.json'])`.

**Original specification for the first occurrence:**

> A monitoring decoder assigns one hidden state per observation. Transition i to j costs transition_cost[i][j]; assigning observed symbol o to state j costs emission_cost[j][o]. The predecessor before observation zero is start and the final hidden state must equal terminal. Minimize total cost, resolving ties by the lexicographically smallest full state path.
> 
> Canonical answer: optimum decimal cost, `|`, full hidden-state label sequence using the supplied state alphabet.

**Recovery method.** Run a Viterbi-style minimum-cost dynamic program through the hidden states. Add transition and emission costs for each observation, retain (cost, complete_state_string) pairs for the stated tie-break, and enforce the prescribed terminal state. Return the total cost and the full state sequence.

**Evidence:** `automaton.json`.

### 6.34. Locked Circuit: Clockwork Labyrinth

**Occurrences:** 09.2.  
**Implementation:** `X_solve_labyrinth`.

**Original specification for the first occurrence:**

> Navigate from S to X, starting at time zero. # is impassable. The first entry into each a,b,c tile picks up its one consumable key; revisiting does not replenish it. The first entry into door A,B,C consumes the corresponding key and permanently opens that door. Switches 1,2,3,4 toggle their own bit on every entry. ! requires all four bits set, % requires bits 1 and 3 set, and ? may be entered only if arrival time modulo 5 is 0 or 1. Entering ~ terrain costs three time units; any other orthogonal move costs one. Wait W on the current tile costs one, does not toggle or collect anything, and is allowed even on a gate. X can be entered only with all keys picked up, all doors permanently open and all switch bits set. Start with no keys, no open doors and all bits off. Find the minimum-time valid route within the time limit. Break ties by lexicographic move string over D,L,R,U,W.
> 
> Canonical answer: `time|movement-string`, using only D,L,R,U,W for movement.

**Recovery method.** Run Dijkstra's algorithm on (position, picked_keys, opened_doors, switch_bits, time_mod_5), storing the best pair (elapsed time, move string) for each state. Separate picked keys from opened doors: keys cannot be replenished, while opened doors stay open. Entry toggles switches, but W does not. Test the timed gate at arrival, charge three units only for entering '~', and permit X only when all three key and door bits and all four switch bits are set. The heap and state comparisons implement the D,L,R,U,W lexicographic tie-break exactly. The time residue is essential; position alone is not a sufficient search state.

**Evidence:** `labyrinth.json`.

### 6.35. Matching Vault

**Occurrences:** 25.1.  
**Implementation:** `X_solve_matching`.

**Original specification for the first occurrence:**

> Two anonymous fictional registries describe the same 23 objects. Each left record has five canonical integer channels. The right registry applies an unknown axis permutation, independent signs and fixed offsets, then corrupts one arbitrary channel of each record. Two calibration vectors are additionally damaged. Infer the axis transform and uniquely match records by agreement on the other four channels.
> 
> Canonical answer: sorted left records as `leftID:rightID`, comma-separated.

**Recovery method.** For each exported channel, vote over every source channel, sign, and integer offset using the calibration pairs. Require a full axis permutation and exactly the two damaged calibration vectors. Transform all left-registry vectors. Join a left and right record when exactly four of the five channels agree, and solve the resulting bipartite matching with minimum-domain branching. Require a unique perfect matching and serialize by left ID.

**Evidence:** `left-register.json`, `right-register.json`.

### 6.36. Mixed Radix

**Occurrences:** 14.2.  
**Implementation:** `lambda obs: C_solve_mixed_radix(obs['observations.json'])`.

**Original specification for the first occurrence:**

> The bases supply least-significant-first mixed-radix digits. A fixed unknown export permutation acts on all digit vectors.
> 
> Canonical answer: decimal integer.

**Recovery method.** Expand known calibration integers into least-significant-first digits using the supplied bases. Match each exported lane to a logical digit across every calibration, require a permutation, and restore the target digit order. Reconstruct the integer as the sum of each digit times the product of all earlier bases. Hash the decimal string, not a binary integer representation.

**Evidence:** `observations.json`.

### 6.37. Network Projection

**Occurrences:** 32.1.  
**Implementation:** `E_solve_network`.

**Original specification for the first occurrence:**

> An unknown unweighted undirected network with no self-loops transmits the sum of input probe values at each vertex's adjacent vertices. The exported measurement bus permutes canonical vertex positions. Two complete label-calibration observations are damaged, and each output channel has sparse false probe measurements. Recover the entire edge list and export permutation.
> 
> Canonical answer: edges as `Vxx>Vyy` with smaller ID first, sorted and comma-separated, `|` canonical zero-based indices in exported slot order, comma-separated.

**Recovery method.** Recover the exported vertex permutation from complete label calibrations, tolerating the two damaged rows. For each canonical output vertex, robustly fit its binary adjacency row from the noisy probe sums. Require coefficients in {0,1}, zero diagonal, the stated sparse error bound, and symmetry of the assembled adjacency matrix. Emit each undirected edge once with smaller ID first, then the permutation.

**Evidence:** `network.json`.

### 6.38. Nonlinear Parity

**Occurrences:** 18.2, 58.2.  
**Implementation:** `E_solve_nonlinear`.

**Original specification for the first occurrence:**

> A fictional eight-bit permutation implements eight Boolean output functions, each of algebraic degree at most two. Samples give input and output byte integers, some containing one wrong output bit. The recorded message underwent the same permutation without errors. Infer each Boolean function in algebraic normal form, establish the full inverse permutation and recover ASCII plaintext. Bit zero is least significant.
> 
> Canonical answer: message, `|`, permutation outputs for inputs 0 through 255 as concatenated lowercase hex bytes.

**Recovery method.** Expand each input byte into the 37 Boolean features consisting of a constant, eight individual bits, and 28 pair products. Fit each output bit over GF(2) using seeded subset sampling and full-data consensus, then refit supported equations. Verify the per-row corruption restriction, evaluate all 256 inputs to obtain the byte permutation, invert it, and check the recovered message CRC. The quadratic terms are essential; a purely affine binary fit is insufficient.

**Evidence:** `logic-samples.json`.

### 6.39. Numbered Shares

**Occurrences:** 05.1, 44.1.  
**Implementation:** `lambda obs: C_solve_numbered(obs['observations.json'])`.

**Original specification for the first occurrence:**

> Position fields are x²+17x+9 and x³+3x mod p for x in [1,100]. The third is a degree-11 polynomial, with nine altered observations.
> 
> Canonical answer: constant-first coefficients comma-separated.

**Recovery method.** Recover each share's x coordinate by inverting the supplied pair of small polynomial tags on its permitted domain. Apply Berlekamp–Welch to the resulting degree-eleven observations with nine damaged evaluations. Return coefficients constant-first and check their exact comma-separated serialization against SHA-256.

**Evidence:** `observations.json`.

### 6.40. Overlapping Export

**Occurrences:** 29.1, 48.2.  
**Implementation:** `E_solve_overlapping`.

**Original specification for the first occurrence:**

> Each record gives its global starting index and cyclic left rotation. The 16-cell fragment wraps around a 101-cell source. Overlap is exact.
> 
> Canonical answer: requested cells comma-separated.

**Recovery method.** Undo each fragment's cyclic export rotation, then place its values at their recorded circular positions in the global array. Every overlap must agree and every needed location must be covered. Read the requested coordinates from the reconstructed array and check the specified hash; neither fragment order nor export order is the logical order.

**Evidence:** `observations.json`.

### 6.41. Packed Oracle

**Occurrences:** 08.2.  
**Implementation:** `X_solve_packed`.

**Original specification for the first occurrence:**

> The fictional reversible VM stores instructions as a three-byte record. Each output byte is one of the three logical fields, XORed with a fixed byte mask. Field order and masks are unknown; four assembler fixtures are damaged. The seven numeric opcodes map bijectively to XOR (r[a] xor immediate b), ADD (add immediate b mod 256), ROL (rotate left b mod 8), SWAP (exchange a,b), MIX (add r[b] to r[a] mod 256), MUL (multiply r[a] by odd immediate b OR 1 modulo 256), and XORMIX (r[a] xor r[b]). A separate export bus permutes register positions. Compound traces contain canonical initial state, raw packed instructions and exported terminal state. Infer both packings and semantics, then reverse the main packed binary program.
> 
> Canonical answer: canonical initial registers lowercase hex, `|` three source-field indices in serialized order comma-separated, `|` three decimal masks comma-separated, `|` canonical register indices in export order, comma-separated, `|` sorted numeric `opcode:OPNAME` pairs comma-separated.

**Recovery method.** Use assembler-fixture consensus to infer the three source-field indices and XOR masks, discarding the four damaged fixtures. Decode the packed compound traces. Recover the register export permutation from unchanged-register votes, then test all 7! opcode bijections against every complete trace. Reverse the 3,200-instruction packed program and replay it forward. Its MUL is (b OR 1), and its bus is a permutation without the outer VM's extra XOR masks. Preserve decimal masks, export-slot ordering, and numerical opcode sorting.

**Evidence:** `assembler-fixtures.json`, `compound-traces.json`, `program.bin`, `terminal.json`.

### 6.42. Parity Cathedral: Twin Choirs

**Occurrences:** 22.1.  
**Implementation:** `lambda obs: C_solve_twins(obs['paired-shares.json'])`.

**Original specification for the first occurrence:**

> Two unrelated degree-seven polynomials were evaluated over the same prime field at 40 distinct x coordinates. Each surviving record contains the two residues without stream labels. Four records were erased outright. Nine surviving pairs were replaced, and both their sum and product differ from the genuine pair modulo the prime. Recover both polynomials and the nine compromised x coordinates. Each polynomial has exact degree seven and their leading coefficients differ. Pair order conveys no information.
> 
> Canonical answer: comma-separated coefficients of the lexicographically smaller coefficient vector (constant first), `|`, the larger vector in the same format, `|`, the corrupted x coordinates sorted numerically and comma-separated. Exclude erasures.

**Recovery method.** Ignore declared erasures and replace each remaining unordered pair by its symmetric sum and product. Repair both datasets with finite-field Berlekamp–Welch, requiring identical bad x coordinates. Recover the two underlying polynomials from their sum/product relation, sort coefficient vectors in canonical order, and verify every original unordered pair before returning the bad-coordinate list.

**Evidence:** `paired-shares.json`.

### 6.43. Phase Mesh

**Occurrences:** 24.2.  
**Implementation:** `lambda obs: C_solve_phase_mesh(obs['phase-mesh.json'])`.

**Original specification for the first occurrence:**

> A fictional mesh records directed phase differences modulo the listed modulus. Every unordered pair has one difference measurement `phase[b]-phase[a] mod p`. The anchored phase is exact. Hundreds of differences were altered. Infer all node phases jointly with redundant cycle evidence and identify the false records.
> 
> Canonical answer: node phases in supplied node order, decimal comma-separated, then `|` and all altered edge IDs sorted ascending and comma-separated.

**Recovery method.** Anchor one node's phase. For each other node, obtain candidate phases from every two-hop path through a third node and take the uniquely winning vote modulo the phase modulus. Recheck all pairwise readings against the recovered phases and identify the exact faulty IDs. Output phases in the supplied node order, followed by sorted bad IDs.

**Evidence:** `phase-mesh.json`.

### 6.44. Polyform Foundry

**Occurrences:** 19.1, 52.2.  
**Implementation:** `E_solve_polyform`.

**Original specification for the first occurrence:**

> A rectangular plate with missing cells was assembled from the supplied irregular polyforms. Each shape is defined by local cells and may be rotated, reflected and translated. All pieces must be used once, must not overlap, and must cover every non-hole board cell. An anchor point lies inside its indicated piece. Recover the unique exact cover.
> 
> Canonical answer: for each piece, `id:x.y,x.y,...` with its covered global cells sorted by row then column. Join pieces in ID order by `|`. Coordinates are zero-based.

**Recovery method.** Generate all distinct rotations and reflections of every piece. Enumerate placements covering its own anchor without covering other pieces' anchors. Solve exact cover with one constraint per board cell and one per piece, choosing the most constrained uncovered cell or remaining piece first. Check full coverage, disjointness, anchors, and the resulting unique labeled board before serialization.

**Evidence:** `foundry.json`.

### 6.45. Postfix Scriptorium

**Occurrences:** 35.1, 43.2.  
**Implementation:** `E_solve_postfix`.

**Original specification for the first occurrence:**

> A fictional postfix calculator uses unsigned eight-bit values and six operator tags forming an unknown bijection to ADD(a+b mod 256), SUB(a-b mod 256), MUL(a*b mod 256), XOR, ROL(a rotated left by b mod 8), and MIX((3a+5b) mod 256). Each operator pops the right operand, then the left operand, and pushes a result. Five complete calibration expression results were altered. Recover operator semantics from compound traces and evaluate each main expression as one ASCII byte.
> 
> Canonical answer: decoded message, `|` tag:OPNAME pairs sorted by tag, comma-separated.

**Recovery method.** Enumerate the six-factorial mapping from unfamiliar operator tags to ADD, SUB, MUL, XOR, ROL, and MIX. Interpret the stack programs exactly under the given arithmetic width. Require exactly the stated five false calibration programs, evaluate the target programs, and validate their message CRC. Include the inferred operator mapping in the canonical answer.

**Evidence:** `experiments.json`.

### 6.46. Prism Matrix

**Occurrences:** 34.2, 48.1.  
**Implementation:** `C_solve_prism`.

**Original specification for the first occurrence:**

> A fictional six-channel encoder works over the field on the calibration card. The export bus permutes the six physical outputs. The label card contains three damaged label comparisons. Each other calibration pair is an input stimulus and exported output of one shared invertible affine map, with nine corrupted outputs. The capture chains blocks: add the previous canonical output (or initial_feedback for block zero) to the six plaintext symbols modulo the field, then apply that affine map. The exported block is permuted. Recover the capture message and identify the nine damaged calibration IDs. The supplied alphabet indexes the field elements from zero.
> 
> Canonical answer: the plaintext, `|`, damaged calibration IDs sorted ascending and comma-separated.

**Recovery method.** Recover the six-lane export permutation by complete-label calibration consensus. Fit the six-dimensional field-affine map with robust subsets and validate the exact damaged sample IDs. Undo the permutation and affine map for each captured block, then remove feedback using the previous canonical exported block. Map indices through the supplied alphabet, check CRC, and append sorted bad IDs.

**Evidence:** `calibration.json`, `capture.json`.

### 6.47. Projection Calc

**Occurrences:** 26.1, 59.1.  
**Implementation:** `lambda obs: C_solve_projection(obs['projection.json'])`.

**Original specification for the first occurrence:**

> A fictional detector grid uses integer cell values zero through three. Row and column totals are trusted. Each projection supplies a signed row-major mask and its dot-product reading. Seven readings were replaced. Reconstruct a grid satisfying the trusted totals and all but the specified number of projection equations. Identify the damaged projection IDs.
> 
> Canonical answer: 36 row-major digits, `|`, damaged IDs ascending comma-separated.

**Recovery method.** Model each grid cell as a bounded variable. Minimize the L1 residual of the projection readings using auxiliary absolute-error variables, while enforcing trusted row and column totals exactly. Round the candidate cells to integers, then check their bounds and all totals with exact arithmetic. Report only after the observed number of inconsistent projection IDs equals the stated fault count. The LP is a search tool; exact post-checks establish validity.

**Evidence:** `projection.json`.

### 6.48. Projective Alphabet

**Occurrences:** 10.2, 42.1.  
**Implementation:** `lambda obs: C_solve_projective(obs['observations.json'])`.

**Original specification for the first occurrence:**

> One invertible fractional-linear map over F257 acts on all cells; value 257 means infinity. Nine calibration entries are false.
> 
> Canonical answer: ASCII message.

**Recovery method.** Fit a projective linear map from triples of probes using homogeneous coordinates, including the special point at infinity. Reject singular matrices, and test the candidate on all probes for the exact corruption count. Invert the 2×2 matrix projectively, decode the target, and select the ASCII candidate matching the supplied SHA-256.

**Evidence:** `observations.json`.

### 6.49. Quiet Carrier: Overlapping Frames

**Occurrences:** 04.2, 58.1.  
**Implementation:** `J_solve_spread`.

**Original specification for the first occurrence:**

> Two overlapping fictional spread-spectrum frames were recorded. Signed little-endian 16-bit samples represent each chip repeated an unknown base number of times, with one extra sample on every p-th chip (counted from one, reset at each frame). The unmodulated pilot alternates signs chip by chip and exposes the timing pattern. The frames use unknown 31-chip candidate codes and polarity, and start in the stated interval. Each begins with the uncoded supplied sync bits. The payload is encoded nibble by nibble using Hamming(7,4) with parity at positions 1,2,4 and data bits MSB-first at positions 3,5,6,7; the codewords are interleaved column-major (all first bits, then all second bits, etc.). Some codewords were deliberately corrupted by one bit. Despread, deinterleave and correct. Only the genuine frame's decoded final four bytes are a big-endian CRC32 of its preceding 32 ASCII characters.
> 
> Canonical answer: the 32-character message.

**Recovery method.** Infer chip timing from the alternating-sign pilot, including the extra sample every specified period. Exhaust the supplied frame-start interval and spreading-code candidates; use sync correlation to choose polarity. Despread the chip sums, undo column interleaving, apply Hamming(7,4) correction, and require a valid CRC. Multiple nearby sample starts can decode the same message; require one distinct valid plaintext rather than one numerical decoder configuration.

**Evidence:** `capture.i16`, `pilot.i16`, `receiver.json`.

### 6.50. Rational Refraction

**Occurrences:** 06.1.  
**Implementation:** `E_solve_refraction`.

**Original specification for the first occurrence:**

> A fictional optical channel emits a rational function over the indicated prime: numerator divided by a monic denominator. Degrees are exact, and none of the given evaluation points is a denominator root. Twelve outputs were altered. Recover the rational function and the altered evaluation points. Denominator leading coefficient is normalized to 1.
> 
> Canonical answer: numerator coefficients constant-first comma-separated, `|`, denominator coefficients likewise including monic 1, `|`, corrupted x values in numeric ascending comma-separated order.

**Recovery method.** Introduce an error-locator polynomial E and solve for A=N·E and B=D·E such that A(x)=yB(x) at every observation. This converts rational reconstruction with twelve damaged rows to a finite-field linear system. Divide out gcd(A,B), normalize the denominator's leading coefficient to one, check the exact numerator/denominator degrees and nonzero denominators at observed x, and identify the twelve inconsistent evaluation points.

**Evidence:** `fractional.json`.

### 6.51. Reordered Alphabet

**Occurrences:** 03.2.  
**Implementation:** `J_solve_base32_records`.

**Original specification for the first occurrence:**

> An export used base32 with a permuted printable alphabet and omitted padding. Calibration examples show original bytes as hex and rendered strings. Shuffled numbered text records include damaged retransmissions, with CRC32 of the rendered content. Infer the alphabet, keep the CRC-valid records, join in number order, restore standard base32 padding and verify the archive digest.
> 
> Canonical answer: the 48 ASCII bytes at zero-based offset 256 in the reconstructed stream.

**Recovery method.** Base32-encode the known raw examples with the ordinary alphabet and align them to the displayed encodings to infer the complete substitution. Discard records whose content CRC fails, deduplicate consistent repeated orders, sort by order, and concatenate. Undo the alphabet substitution, restore Base32 padding, decode, and verify the archive length and hash. The answer is the stipulated archive slice [256:304].

**Evidence:** `card.json`, `records.json`.

### 6.52. Reservoir Relay

**Occurrences:** 32.2.  
**Implementation:** `X_solve_reservoir`.

**Original specification for the first occurrence:**

> Move exactly the specified number of integral units through a fictional directed pipe network, from node zero to the last node. Each pipe record is `[id,from,to,capacity,cost_per_unit]`. Flow conservation applies to every intermediate node. Minimize total cost without exceeding capacities. The costs include fixed per-edge precision suffixes, chosen so the intended optimum is unique.
> 
> Canonical answer: total cost, `|`, every positive-flow pipe as `id:amount` sorted by ID and joined by commas. Omit zero-flow pipes.

**Recovery method.** Build a residual network with forward capacities/costs and reverse edges with negated costs. Repeatedly use exact-integer Bellman-Ford shortest augmenting paths until the specified demand is sent. Recompute each original pipe's integral flow, capacities, conservation, and objective. Finally obtain Bellman-Ford potentials from an implicit super-source and verify every available residual edge has nonnegative reduced cost; this certifies absence of an improving negative cycle. Emit only positive flows sorted by pipe ID. The precision suffixes are part of the costs, not rounding noise.

**Evidence:** `reservoir.json`.

### 6.53. Residue Chronicle

**Occurrences:** 12.1, 41.2.  
**Implementation:** `C_solve_residues`.

**Original specification for the first occurrence:**

> A fictional modular clock bank records the same nonnegative integer below 2^150. Each prime channel reports `(gain*integer+bias) mod p` with its own nonzero gain and bias. Two calibration test vectors per channel are damaged. Five main capture channels are also false. Recover all calibrations, reconstruct the integer from consistent residues within its bit bound and verify SHA-256 of its 19-byte big-endian representation.
> 
> Canonical answer: decimal recovered integer, `|`, the five corrupt capture channel IDs sorted ascending comma-separated.

**Recovery method.** Infer each residue channel's affine gain and bias modulo its own prime, using the exact permitted calibration fault count. Undo the channel transforms and combine the residues by CRT. Enumerate the allowed sets of discarded channels, retain the bounded integer whose fixed-width big-endian representation matches the supplied SHA-256, then recompute all residues to identify the actual bad channel names.

**Evidence:** `captures.json`, `channel-calibration.json`.

### 6.54. Resonance Kernel

**Occurrences:** 08.1, 57.1.  
**Implementation:** `C_solve_resonance`.

**Original specification for the first occurrence:**

> A fictional discrete filter adds an unknown constant bias to a nine-tap weighted sum. Calibration stimuli are listed from newest sample to oldest sample. Nine of the calibration readings were replaced. The newest coefficient equals one, and all coefficients and bias are bounded as specified. The capture is a circularly rotated recording of the successive causal outputs for ASCII message samples; the eight history samples precede the start of the message. Recover the kernel, bias and chronological rotation, then invert the filter and validate the ASCII message by its CRC.
> 
> Canonical answer: the complete message, `|`, the nine newest-first coefficients plus bias, comma-separated.

**Recovery method.** Fit the integer filter coefficients and bias using seeded subset sampling followed by exact consensus, respecting the allowed coefficient and fault bounds. The newest coefficient is fixed to one. Enumerate chronological starts of the circular capture and invert the recurrence using the trusted initial history. Retain the complete ASCII decoding with the required CRC, then return the message plus filter coefficients and bias.

**Evidence:** `impulse-calibration.json`, `shuffled-ring.json`.

### 6.55. Reversible Loom

**Occurrences:** 37.2, 49.1.  
**Implementation:** `E_solve_loom`.

**Original specification for the first occurrence:**

> A reversible one-dimensional binary cellular process holds two circular rows A and B. For one update, compute `(A,B) -> (B, A xor F(B))`. F applies an unknown eight-bit radius-one rule: the neighborhood index is `4*left + 2*center + right`, with circular edges and bit indices increasing left-to-right (bit zero first). A rule byte's bit at that index gives the output. Exported rows are cyclically rotated left by an unknown common number of bits. Calibration experiments provide initial canonical row pairs, multiple update counts and exported results, never revealing the rule or export offset. Infer these and rewind the main process.
> 
> Canonical answer: decimal rule, decimal export rotation, and the two initial canonical row integers, all comma-separated.

**Recovery method.** Enumerate all 256 radius-one rule bytes and all permitted common export rotations, validating each against every multi-step calibration. With bit zero first, evaluate neighborhoods as 4·left+2·center+right. Undo export rotation and repeatedly apply the inverse (A′,B′)→(B′ XOR F(A′),A′). Use the integer left-rotation convention supported by the calibrations, then replay the main evolution before returning rule, rotation, and initial rows.

**Evidence:** `loom.json`.

### 6.56. Root Register

**Occurrences:** 20.2, 47.2.  
**Implementation:** `X_solve_root`.

**Original specification for the first occurrence:**

> An exact monic degree-nine polynomial splits into nine distinct linear factors over the given prime field.
> 
> Canonical answer: roots sorted and comma-separated.

**Recovery method.** Evaluate the polynomial by vectorized Horner arithmetic at every element of the given prime field; for p=1,000,003 this is a manageable finite scan. Check the int64 multiplication bound before doing so. Require nine distinct roots, multiply their linear factors to reconstruct the original monic polynomial, and verify the hash of the sorted comma-separated root string. This approach avoids unnecessary symbolic factoring.

**Evidence:** `observations.json`.

### 6.57. Rotated Bit Bus

**Occurrences:** 02.1.  
**Implementation:** `lambda obs: C_solve_bitbus(obs['observations.json'])`.

**Original specification for the first occurrence:**

> A fixed bit permutation and XOR mask act on each 32-bit cell. Nine probe outputs contain one incorrect bit. Target cells hold little-endian ASCII.
> 
> Canonical answer: ASCII message.

**Recovery method.** For each of 32 output bits, choose the unique source bit and polarity with minimum calibration disagreement. Verify the full permutation and the exact nine single-bit probe faults. Restore logical bits for every captured word and export each word as four little-endian bytes. Validate the complete byte string's SHA-256 before decoding ASCII.

**Evidence:** `observations.json`.

### 6.58. Sable Grammar: Fractured Dialects

**Occurrences:** 33.1, 57.2.  
**Implementation:** `E_solve_grammar`.

**Original specification for the first occurrence:**

> A fictional language has three surface words per utterance. Word order can change with tense. The shared grammatical system uses distinct subject/object affixes, noun-number affixes and verb-tense affixes. Stems have variable lengths. Some plurals have irregular stems. Corpus glosses list `[subject, subject-number, verb, object, object-number, tense]`; a question mark is a missing lexical gloss. Number values are `one` or `many`. Recover the segmentation, align roles across tenses, and interpret the 32 new utterances. Every query contains at least one surface form absent from the training corpus; the necessary stem must be inferred from the other grammatical role. No outside language knowledge is needed.
> 
> Canonical answer: each six-field gloss joined by hyphens in the specified field order, with complete glosses joined by `|` in query order, lowercase.

**Recovery method.** Infer a unique subject/verb/object word order independently for each tense from the training examples. Recover role prefixes and the shared inner noun forms, retaining irregular singular/plural forms exactly rather than forcing a universal suffix rule. Transfer a noun form between roles when only one role was observed, recover the tense-specific verb dictionary, validate all training sentences, and decode the query list in its original order.

**Evidence:** `parallel-corpus.json`.

### 6.59. Scarred Inscription

**Occurrences:** 22.2.  
**Implementation:** `lambda obs: C_solve_scarred(obs['inscriptions.json'])`.

**Original specification for the first occurrence:**

> Each damaged inscription had fixed original length and nine anonymous copies. Each copy underwent one substitution and exactly one insertion or deletion. Every original character lies in the alphabet. CRC32 is for the original. Reconstruct originals, concatenate in index order, and require every copy within edit distance two.
> 
> Canonical answer: all original inscriptions concatenated, no separators.

**Recovery method.** Choose an insertion-damaged witness of length original_length+1. Delete each possible extra character, then try zero or one allowed substitution. CRC-filter candidates first, and validate each against all damaged copies using edit distance at most two. Require one surviving original per index and concatenate in index order.

**Evidence:** `inscriptions.json`.

### 6.60. Sequence Alignment

**Occurrences:** 31.2.  
**Implementation:** `lambda obs: C_solve_alignment(obs['alignment.json'])`.

**Original specification for the first occurrence:**

> Align two fictional telemetry symbol sequences. Operation M aligns the next symbol of each (cost substitution[a][b]), D consumes only the next first symbol (cost deletion[a]), and I consumes only the next second symbol (cost insertion[b]). Consume both entire sequences in order. Minimize cost, then lexicographically minimize the operation string.
> 
> Canonical answer: optimum cost, `|`, the full operation string of D,I,M.

**Recovery method.** Use dynamic programming over suffix positions of the two strings. Consider deletion D, insertion I, and aligned/substituted M with the supplied character-dependent costs. Store (total_cost, operation_string) so ties are resolved lexicographically as required. The canonical answer includes both the optimum cost and complete operation string.

**Evidence:** `alignment.json`.

### 6.61. Serial Operators

**Occurrences:** 17.1, 60.2.  
**Implementation:** `E_solve_serial_operators`.

**Original specification for the first occurrence:**

> Every letter denotes an unknown affine bijection over F65537. The ordered operation sequence acted on an unknown initial cell.
> 
> Canonical answer: decimal initial cell.

**Recovery method.** Group calibration triples by operation tag and fit each tag's affine map over the stated field. Traverse the target instruction program in reverse, applying the modular inverse of each operation. Check the answer hash and replay the original program to the stored terminal state; instruction tags must not be treated as familiar operation names.

**Evidence:** `observations.json`.

### 6.62. Serpentine Film

**Occurrences:** 11.1.  
**Implementation:** `E_solve_serpentine`.

**Original specification for the first occurrence:**

> Row records contain y, exported pixels, and the row mask XOR 17. Odd-numbered rows were scanned in reverse.
> 
> Canonical answer: ASCII message.

**Recovery method.** Sort the scan rows by their recorded y coordinate. Undo each row's XOR mask, which is stored as mask XOR 17, and reverse odd rows to undo serpentine traversal. Flatten in logical row order, read the explicitly supplied indices, and map those values through the given alphabet. Validate the supplied SHA-256; neither the fragment order nor all raster cells directly form the answer.

**Evidence:** `observations.json`.

### 6.63. Sheared Codebook

**Occurrences:** 09.1.  
**Implementation:** `C_solve_sheared`.

**Original specification for the first occurrence:**

> A Hamming(7,4) code places even-parity bits at positions 1,2,4 and nibble bits MSB-first at positions 3,5,6,7. A faulty serializer applies an unknown permutation and independent fixed polarity to the seven bits of every codeword. Each calibration sample is `[known_nibble,observed_seven_bits]`; zero or one additional bit may be erroneous. The main capture uses the same serializer, contains up to one further error per word, and is written plane-by-plane in the tagged plane order. Recover calibration from noisy training, restore the seven-bit words, correct and decode. Final four bytes are big-endian CRC32 of the earlier ASCII characters.
> 
> Canonical answer: message, `|` seven zero-based canonical indices in exported bit order comma-separated, `|` seven polarity bits without separators.

**Recovery method.** Encode the calibration nibbles into ordinary Hamming(7,4) words. For each exported lane, identify its canonical bit position and polarity by minimum disagreement; validate the permutation and one-error limit. Restore plane order from the supplied tags, undo lane inversion, correct each word by syndrome, and recover the message bytes. Check CRC32 and include both lane permutation and polarity bits in the canonical answer.

**Evidence:** `capture.json`, `codebook-calibration.json`.

### 6.64. Single-Pass Itinerary

**Occurrences:** 13.2, 60.1.  
**Implementation:** `X_solve_itinerary`.

**Original specification for the first occurrence:**

> Visit fifteen fictional inspection points exactly once, from node 0 to node 14. Directed transit fees are listed; null means forbidden. Every precedence pair [a,b] requires visiting a before b. Minimize total route fee, then lexicographically smallest complete numeric node sequence among equal optima.
> 
> Canonical answer: minimum fee, `|`, complete node indices comma-separated.

**Recovery method.** Use a Held-Karp-style dynamic program indexed by current node and visited-node bit mask. A next node is eligible only if the edge exists, it is unvisited, and all of its precedence prerequisites have been visited. Reserve the final node until the last step. Each state returns the minimum (remaining fee, suffix node tuple), which also implements the numeric lexicographic tie-break. Recheck every node, precedence pair, and edge fee.

**Evidence:** `itinerary.json`.

### 6.65. Spectrum Card

**Occurrences:** 35.2, 52.1.  
**Implementation:** `J_solve_dual_tone`.

**Original specification for the first occurrence:**

> A fictional dual-tone terminal uses an unknown one-to-one mapping between its 32 symbols and distinct pairs drawn from the stated nominal frequency candidates. All nominal frequencies are divided by a common sample-clock factor, which also stretches the nominal symbol duration. The training recording sends the known symbol order with identical durations and starts immediately. The main recording uses alternating calibrated short and long durations, with the difference chosen from the listed candidates. It begins with the stated sync, then 64 symbols and seven alphabet-indexed base-32 CRC digits (most significant first). Infer the empirically measured tone codebook and time calibration before decoding.
> 
> Canonical answer: the 64-symbol message, `|`, all 32 tone pairs in supplied alphabet order as `low/high`, comma-separated, frequencies in nominal Hz.

**Recovery method.** Infer the tone-pair codebook from the labeled training audio and calibrate the clock from its symbol width. The training width is the SHORT symbol duration, not the average duration. Search the permitted added duration, initial alternating phase, and frame-start interval using complex-correlation prefix sums. Require sync and message CRC, then serialize the message and alphabet-ordered nominal tone pairs.

**Evidence:** `recording.wav`, `terminal-card.json`, `training.wav`.

### 6.66. Split Codeword

**Occurrences:** 03.1.  
**Implementation:** `E_solve_split_codeword`.

**Original specification for the first occurrence:**

> A monic degree-nine polynomial over F257 splits into distinct linear factors. Five sample residues are false.
> 
> Canonical answer: roots sorted and comma-separated.

**Recovery method.** Use Berlekamp–Welch decoding to recover the degree-nine polynomial over F257 despite five errors. Enumerate its field roots, require the stipulated number and structure, sort them, and validate the canonical answer hash. The answer is the root list, not the repaired polynomial coefficients.

**Evidence:** `observations.json`.

### 6.67. State Bus

**Occurrences:** 28.2, 43.1.  
**Implementation:** `E_solve_state_bus`.

**Original specification for the first occurrence:**

> Each row lists state,input,output,next-state. Every state has a distinct input-to-output bijection. Target input began at state zero.
> 
> Canonical answer: input symbols with no separators.

**Recovery method.** Index the calibrated finite-state transducer by (state, emitted value), obtaining the unique input and next state. Starting from the specified state, walk the target recording through that inverse table. Verify the recovered bytes against answer_sha256 before returning text.

**Evidence:** `observations.json`.

### 6.68. State Echo

**Occurrences:** 26.2.  
**Implementation:** `E_solve_state_echo`.

**Original specification for the first occurrence:**

> An offline finite-state encoder emits one byte per input symbol and updates its hidden state. Its behavior is deterministic for each (state,input). There are no individual transition traces. The compound calibration includes repetitions where some second emitted bytes are wrong; all first emissions are trusted. Outputs for the four inputs are distinct within each state, and each state has a different output signature. Infer the complete Mealy transition table by comparing compound experiments and reconstruct the recorded input string. The final state and CRC are trusted.
> 
> Canonical answer: the complete input stream, followed by `|` and lowercase SHA-256 of the transition table serialized as newline-separated `state,input,output,nextstate` records (state ascending, input alphabet order, decimal output, no final newline).

**Recovery method.** Recover the trusted first-emission table for each state/input pair. Use majority signatures of second emissions in compound traces to identify destination states, rejecting corrupted second observations rather than corrupting the trusted first stage. Verify all complete calibration traces and their end states, then invert the recording from its given initial state. Validate the message CRC and the required serialization of the recovered transition table.

**Evidence:** `compound-traces.json`, `recording.json`.

### 6.69. Stripe Morgue

**Occurrences:** 33.2.  
**Implementation:** `C_solve_stripes`.

**Original specification for the first occurrence:**

> A fictional rack stored independent polynomial-coded stripes over the specified prime. Shards have a ten-byte ASCII grouping tag, a one-byte evaluation coordinate, and twenty big-endian unsigned 16-bit residues. Record filenames are shard IDs. One evaluation coordinate per group is missing and two surviving shards per group contain different residues in every column. Recovered polynomial coefficients in each group are eight rows of twenty bytes, constant first; concatenate rows. Frame contains zero-based logical chunk index, one-byte length, that many ASCII characters, big-endian CRC32 of index+length+characters, then zero padding. Restore all chunks in logical order and identify corrupt surviving shard IDs.
> 
> Canonical answer: all chunk text concatenated, `|`, bad shard IDs sorted ascending and comma-separated.

**Recovery method.** Group shards by their classification tag, not by filename order. For each value column, use Berlekamp–Welch decoding over the stated field; all columns must agree on the corrupt shard coordinates. Interleave the recovered polynomial coefficients in the prescribed order to rebuild each frame. Check its length, CRC, and zero padding, sort by logical frame index, and append sorted bad shard IDs to the message.

**Evidence:** `rack-card.json`, `shards/2E6FNTNDW.bin`, `shards/2MYK7MHT2.bin`, `shards/35WBSCHQ5.bin`, `shards/3CPNJ99MP.bin`, `shards/4NXF9FLYJ.bin`, `shards/5NREEDCDK.bin`, `shards/5WNYVVRES.bin`, `shards/6A4FVQC53.bin`, `shards/6EP28WUEQ.bin`, `shards/6U6DF7F3C.bin`, `shards/6YWUYFA8Q.bin`, `shards/7A5MKKQJ3.bin`, `shards/7Q2VW48NE.bin`, `shards/7RK5BMRR6.bin`, `shards/7W9X2BGZU.bin`, `shards/8HRVVT7Q5.bin`, `shards/8JR5TSDXY.bin`, `shards/8KAPFRU7F.bin`, `shards/99W5CNYB3.bin`, `shards/9S25N3VQH.bin`, `shards/9U3P73X8E.bin`, `shards/A8T7HMGVG.bin`, `shards/A93GLPXBD.bin`, `shards/AUY5W3DFJ.bin`, `shards/AV3GQLK7P.bin`, `shards/B4XG86PRP.bin`, `shards/BVDN47ZSQ.bin`, `shards/C8PB8G675.bin`, `shards/CQZAJPKE9.bin`, `shards/CV7HKMRBS.bin`, `shards/DJZ2SPA83.bin`, `shards/DYFSYVFS8.bin`, `shards/E62YBXWGC.bin`, `shards/F97KE436G.bin`, `shards/FDFEC4V6T.bin`, `shards/FSPYJKCT8.bin`, `shards/FX3HXNKVJ.bin`, `shards/FYJJ5YTMN.bin`, `shards/FZGWYE4RV.bin`, `shards/H58M5MWP9.bin`, `shards/HDNFG96YZ.bin`, `shards/HFYBTVD3Q.bin`, `shards/HJAYX97AF.bin`, `shards/J5U4S2ZSL.bin`, `shards/JJKWN8MNS.bin`, `shards/JYD7WM4ES.bin`, `shards/K7GQCRW4E.bin`, `shards/KFJPJNMY3.bin`, `shards/KKNUKRQFV.bin`, `shards/KMHG95M46.bin`, `shards/L8BNYEMKA.bin`, `shards/LFYX6R7XP.bin`, `shards/LJQ5E4QE5.bin`, `shards/LK2WM9SXC.bin`, `shards/MPQHU4X8T.bin`, `shards/MTE3T767L.bin`, `shards/N372ZUQJJ.bin`, `shards/N3Z3ZD69C.bin`, `shards/NKA9P32U9.bin`, `shards/NSH7PZ7LC.bin`, `shards/NTX2ZQHTE.bin`, `shards/P7N8SLAXU.bin`, `shards/PHXZNXXUM.bin`, `shards/PK562MV97.bin`, `shards/PR4W57NRR.bin`, `shards/PWD7NAU9S.bin`, `shards/Q6X99JZXK.bin`, `shards/Q89N9JQ4K.bin`, `shards/Q8YGSWYX2.bin`, `shards/QC4AJ4S6U.bin`, `shards/RCKXJCK7J.bin`, `shards/RJE4EHXMN.bin`, `shards/RS2LT5J3N.bin`, `shards/SC2RKWZ8V.bin`, `shards/SUALEVSGS.bin`, `shards/T2YWLGGAF.bin`, `shards/TSJCLSZAQ.bin`, `shards/TW2YC39BA.bin`, `shards/UACQK5VE9.bin`, `shards/UBVFP585P.bin`, `shards/UDUNYA4PQ.bin`, `shards/UKU76UMMX.bin`, `shards/UPUMML57M.bin`, `shards/UX4HUP3WN.bin`, `shards/V5BAGZWQC.bin`, `shards/VJG3TUQK9.bin`, `shards/VQG643WW7.bin`, `shards/VSM67BV9J.bin`, `shards/W2KAFH6CU.bin`, `shards/WPW8NQKP6.bin`, `shards/Y8LFZXBJL.bin`, `shards/Y9GYPEWJ2.bin`, `shards/YERSZZWB3.bin`, `shards/Z9SMFZUQR.bin`, `shards/ZCDARK9CZ.bin`, `shards/ZG3UMAYZ4.bin`.

### 6.70. Subset Transcript

**Occurrences:** 37.1.  
**Implementation:** `X_solve_subset`.

**Original specification for the first occurrence:**

> A 34-bit vector with exactly 15 set bits generates the weighted sum and sum of cubed one-based indices.
> 
> Canonical answer: selected zero-based indices sorted and comma-separated.

**Recovery method.** Split the 34 indices into halves of 17. Enumerate each half's subset records (selected count, weighted sum, sum of cubed one-based indices), retaining the index mask. Look up complementary triples that reach the three target values, then validate the canonical sorted zero-based index string against the supplied SHA-256. Keep the one-based cube computation separate from the zero-based output convention.

**Evidence:** `observations.json`.

### 6.71. Textile Codec

**Occurrences:** 10.1.  
**Implementation:** `C_solve_textile`.

**Original specification for the first occurrence:**

> The textile codec applied a cyclic Burrows–Wheeler transform to each block but lost the primary row index. It then encoded the transformed bytes using move-to-front with an unknown initial permutation of printable ASCII, and runs as unsigned count,index bytes (zero counts invalid). Four witness observations exist per starting MTF index, at least three correct. Each anonymous file begins with big-endian plaintext CRC32:u32, uncompressed size:u16 and previous genuine block CRC low byte:u8. Remaining bytes are the run stream. Each authentic plaintext is two decimal chunk-index characters, a vertical bar, and 66 message characters. Detect damaged replicas, infer initial MTF table, recover primary rows through block CRCs and check parent tags and whole archive hash.
> 
> Canonical answer: concatenated 16 message chunks, no header prefixes or separators.

**Recovery method.** Recover the initial move-to-front table by repeated-witness consensus. Parse the run-length encoded index stream of each fragment, undo move-to-front, and invert the Burrows–Wheeler transform despite the lost primary row by considering cyclic rotations. Use per-block CRCs and headers to identify viable blocks, then traverse parent-CRC links and validate the terminal CRC and full archive SHA-256.

**Evidence:** `archive-card.json`, `codec-calibration.json`, `weaves/000.dat`, `weaves/001.dat`, `weaves/002.dat`, `weaves/003.dat`, `weaves/004.dat`, `weaves/005.dat`, `weaves/006.dat`, `weaves/007.dat`, `weaves/008.dat`, `weaves/009.dat`, `weaves/010.dat`, `weaves/011.dat`, `weaves/012.dat`, `weaves/013.dat`, `weaves/014.dat`, `weaves/015.dat`, `weaves/016.dat`, `weaves/017.dat`, `weaves/018.dat`, `weaves/019.dat`, `weaves/020.dat`, `weaves/021.dat`, `weaves/022.dat`, `weaves/023.dat`, `weaves/024.dat`, `weaves/025.dat`, `weaves/026.dat`, `weaves/027.dat`, `weaves/028.dat`, `weaves/029.dat`, `weaves/030.dat`, `weaves/031.dat`, `weaves/032.dat`, `weaves/033.dat`, `weaves/034.dat`, `weaves/035.dat`, `weaves/036.dat`, `weaves/037.dat`, `weaves/038.dat`, `weaves/039.dat`, `weaves/040.dat`, `weaves/041.dat`, `weaves/042.dat`, `weaves/043.dat`, `weaves/044.dat`, `weaves/045.dat`, `weaves/046.dat`, `weaves/047.dat`, `weaves/048.dat`, `weaves/049.dat`, `weaves/050.dat`, `weaves/051.dat`, `weaves/052.dat`, `weaves/053.dat`, `weaves/054.dat`, `weaves/055.dat`.

### 6.72. Threefold Budget

**Occurrences:** 27.1, 44.2.  
**Implementation:** `X_solve_budget`.

**Original specification for the first occurrence:**

> Select a subset of fictional items. Each has three nonnegative costs and positive benefit. The sum in each cost dimension may not exceed its corresponding budget. Maximize total benefit, breaking ties by the lexicographically smallest sorted selected-ID list.
> 
> Canonical answer: optimum benefit, `|`, selected item IDs in ascending comma-separated order.

**Recovery method.** Sort items by ID and split them into two halves. Enumerate feasible half-subsets with their three-dimensional cost vector, benefit, and bit mask. For each left subset, filter right subsets within all three remaining budgets and choose maximum total benefit. Among ties compare actual sorted selected-ID tuples rather than numerical masks. Replay the selected subset's three costs and benefit before returning its canonical answer.

**Evidence:** `budgets.json`.

### 6.73. Transposed Bitplanes

**Occurrences:** 20.1.  
**Implementation:** `E_solve_bitplanes`.

**Original specification for the first occurrence:**

> An exporter permutes the eight bits of each source byte, then XORs a fixed polarity mask. Calibration samples contain known untransformed and exported byte pairs with sparse errors. The exported bit planes were independently run-length encoded: each run is a bit:u8 then count:u32 little-endian. Recover the bit permutation and polarity by calibration consensus, reconstruct original bytes from all planes and verify the digest.
> 
> Canonical answer: the 48 ASCII bytes at zero-based offset 256 in the reconstructed stream.

**Recovery method.** Infer the source bit and polarity for each exported bit lane by calibration consensus. Decode each run-length bit plane, undo polarity and permutation, and assemble byte bits in their logical positions. Check the archive hash before reading the answer slice. Treat bit-plane order separately from byte order.

**Evidence:** `card.json`, `planes/0.rle`, `planes/1.rle`, `planes/2.rle`, `planes/3.rle`, `planes/4.rle`, `planes/5.rle`, `planes/6.rle`, `planes/7.rle`.

### 6.74. Trellis Echo

**Occurrences:** 25.2.  
**Implementation:** `J_solve_convolutional`.

**Original specification for the first occurrence:**

> A fictional convolutional encoder starts each experiment with a zero history of four bits. At each input bit b, it forms five-bit `x=(history<<1)|b`, emits three bits, and retains `x & 15` as the next history. Each emitted channel is the XOR parity of x masked by an unknown nonzero five-bit mask, then XORed with a fixed polarity bit. Known-input calibration examples contain sparse output errors. The main bit stream was encoded by the same unknown masks and polarities, with further sparse errors and four zero tail bits to terminate in state zero. After maximum-likelihood decoding, the last four payload bytes are big-endian CRC32 of the preceding ASCII message.
> 
> Canonical answer: message, `|`, three decimal masks in output channel order comma-separated, `|` three polarity bits without separators.

**Recovery method.** Reconstruct encoder state histories from the known input experiments. Enumerate each output channel's convolutional mask and polarity and choose its uniquely best calibration fit. Run Viterbi decoding over encoder states, minimizing Hamming distance to the observed channels; the terminal state is zero and the required tail bits must be zero. Remove the tail, check the payload CRC, and return the message with masks and polarities.

**Evidence:** `capture.json`, `known-experiments.json`.

### 6.75. Triangular Function

**Occurrences:** 07.2.  
**Implementation:** `lambda obs: C_solve_triangular(obs['observations.json'])`.

**Original specification for the first occurrence:**

> Output bit i is input bit i XOR a constant XOR a linear function of lower bits XOR, for i≥2, the product of exactly two distinct lower bits.
> 
> Canonical answer: ASCII message.

**Recovery method.** Recover output bit i from lower input bits, a constant, and the permitted quadratic pair. Enumerate that pair and solve the remaining GF(2) linear coefficients against the probes. The triangular structure makes inversion sequential: recover low bits first, then use those recovered bits when solving higher bits. Export little-endian values, remove only specified zero padding, and check the answer hash.

**Evidence:** `observations.json`.

### 6.76. Two Half-Rounds

**Occurrences:** 24.1, 40.2.  
**Implementation:** `E_solve_half_rounds`.

**Original specification for the first occurrence:**

> An eight-bit word is split into nibbles L,R. Two unlabeled 16-entry functions F,G implement L←L XOR F(R), then R←R XOR G(L).
> 
> Canonical answer: ASCII message.

**Recovery method.** Read the known pairs as a two-stage nibble Feistel-like mapping. Each pair supplies F(Rin)=Lin XOR Lout and G(Lout)=Rin XOR Rout. Recover the complete 16-entry tables, reverse the two stages in reverse order, and validate the target hash. Do not apply the forward update while attempting to invert a half-round.

**Evidence:** `observations.json`.

### 6.77. Unglossed Register

**Occurrences:** 28.1, 55.1.  
**Implementation:** `C_solve_register`.

**Original specification for the first occurrence:**

> A fictional inscription alphabet uses distinct variable-length strings of two through four letters for each symbol. No string is the prefix of another. No dictionary is supplied, and each training example concatenates three symbols without boundaries. Infer the full dictionary from consistency across compound inscriptions. Decode the long inscription and validate the recovered symbol count and CRC.
> 
> Canonical answer: decoded message followed by `|` and the encoded lexemes in supplied symbol order, comma-separated.

**Recovery method.** The length of each encoded training string is a linear combination of unknown lexeme lengths. Solve that length system, round to integers, and verify it exactly against every training row. Use those lengths to split the training inscriptions into a complete dictionary, checking consistency and prefix-freeness. Decode the long inscription greedily, validate its count and CRC, and append the dictionary in the specified symbol order.

**Evidence:** `compound-lexicon.json`, `long-inscription.json`.

### 6.78. Unwritten Parities

**Occurrences:** 29.2.  
**Implementation:** `lambda obs: C_solve_unwritten(obs['parity-card.json'])`.

**Original specification for the first occurrence:**

> A damaged binary detector image has sixty-three missing cells. Each parity observation lists the row-major cell indices participating in its XOR. Every listed parity and known cell is trusted. Reconstruct the unique full 13-by-13 image and validate the CRC32 of its row-major ASCII binary digits.
> 
> Canonical answer: 169 binary digits in row-major order, no separators.

**Recovery method.** Index the 13×13 image in row-major order. Substitute the trusted cells into every XOR observation, represent each remaining equation as an integer bit mask, and perform Gaussian elimination over GF(2). Recover all missing cells, concatenate the 169 ASCII bits, and verify the supplied CRC32. The answer is the full bit image, not a decimal interpretation of it.

**Evidence:** `parity-card.json`.

### 6.79. Weighted Syntax

**Occurrences:** 15.2.  
**Implementation:** `lambda obs: C_solve_syntax(obs['parse.json'])`.

**Original specification for the first occurrence:**

> A fictional parser uses weighted binary rules `[parent,left,right,cost]` and leaf costs indexed `[nonterminal][observed terminal]`. Build a full binary parse spanning the terminal sequence in order, with specified root. A leaf is `A(0)` or equivalent, a branch `A(left,right)`. Minimize total rule and leaf cost, then choose lexicographically smallest serialized tree.
> 
> Canonical answer: optimum cost, `|`, parse tree with no spaces.

**Recovery method.** Use a weighted CYK-style interval dynamic program. Initialize each terminal under each allowed nonterminal, then combine every split and compatible production. Store (cost, rendered_tree) pairs, so equal-cost parses choose the lexicographically smallest canonical tree. Return the root's total cost and exact parenthesized tree without extra whitespace.

**Evidence:** `parse.json`.

## 7. Ordered record index and exact canonical answers

The following index covers the entire chain. Each row has exactly two answers.
Record 61 has no puzzles: its plaintext is the flag.

| Record | First puzzle | Second puzzle |
|---:|---|---|
| 01 | Interaction Ghost | Exponent Ledger |
| 02 | Rotated Bit Bus | Binary Lattice |
| 03 | Split Codeword | Reordered Alphabet |
| 04 | Interference Spectrum | Quiet Carrier: Overlapping Frames |
| 05 | Numbered Shares | Circular Multiplication |
| 06 | Rational Refraction | Affine Transport |
| 07 | Composite Register | Triangular Function |
| 08 | Resonance Kernel | Packed Oracle |
| 09 | Sheared Codebook | Locked Circuit: Clockwork Labyrinth |
| 10 | Textile Codec | Projective Alphabet |
| 11 | Serpentine Film | Black Pendulum: Phantom Clock |
| 12 | Residue Chronicle | Factory Interlock |
| 13 | Feedback Alphabet | Single-Pass Itinerary |
| 14 | Clockwork Oracle: Scrambled Register Bus | Mixed Radix |
| 15 | Erased Stripes | Weighted Syntax |
| 16 | Lane Permutation | Archive of Echoes: Broken Directory |
| 17 | Serial Operators | Adjacent Powers |
| 18 | Broken Telegraph: Lost Codebook | Nonlinear Parity |
| 19 | Polyform Foundry | Integer Lifts |
| 20 | Transposed Bitplanes | Root Register |
| 21 | Calibration Film | Blackout Timetable |
| 22 | Parity Cathedral: Twin Choirs | Scarred Inscription |
| 23 | Frozen Recurrence | Cipher Cages |
| 24 | Two Half-Rounds | Phase Mesh |
| 25 | Matching Vault | Trellis Echo |
| 26 | Projection Calc | State Echo |
| 27 | Threefold Budget | Ghost Instrument: Coupled Sensors |
| 28 | Unglossed Register | State Bus |
| 29 | Overlapping Export | Unwritten Parities |
| 30 | Coupled Placement | Differential Stream |
| 31 | Feedback Cell | Sequence Alignment |
| 32 | Network Projection | Reservoir Relay |
| 33 | Sable Grammar: Fractured Dialects | Stripe Morgue |
| 34 | Fractional Press | Prism Matrix |
| 35 | Postfix Scriptorium | Spectrum Card |
| 36 | Field of Mirrors | Balanced Severance |
| 37 | Subset Transcript | Reversible Loom |
| 38 | Carry Cipher | Fragmented Seating |
| 39 | Latent Channel | Column Cipher |
| 40 | Congruence Matrix | Two Half-Rounds |
| 41 | Exponent Ledger | Residue Chronicle |
| 42 | Projective Alphabet | Cipher Cages |
| 43 | State Bus | Postfix Scriptorium |
| 44 | Numbered Shares | Threefold Budget |
| 45 | Column Cipher | Circular Multiplication |
| 46 | Blackout Timetable | Broken Telegraph: Lost Codebook |
| 47 | Calibration Film | Root Register |
| 48 | Prism Matrix | Overlapping Export |
| 49 | Reversible Loom | Latent Channel |
| 50 | Feedback Alphabet | Lane Permutation |
| 51 | Coupled Placement | Ghost Instrument: Coupled Sensors |
| 52 | Spectrum Card | Polyform Foundry |
| 53 | Feedback Cell | Affine Transport |
| 54 | Fractional Press | Congruence Matrix |
| 55 | Unglossed Register | Field of Mirrors |
| 56 | Frozen Recurrence | Clockwork Oracle: Scrambled Register Bus |
| 57 | Resonance Kernel | Sable Grammar: Fractured Dialects |
| 58 | Quiet Carrier: Overlapping Frames | Nonlinear Parity |
| 59 | Projection Calc | Differential Stream |
| 60 | Single-Pass Itinerary | Serial Operators |

### Exact answer catalog

The JSON below is a reference copy of the freshly computed answers. JSON escaping
represents strings; it is **not** the archive's canonical serialization. For key
material, parse the two strings for a record and join them with one LF, without
a trailing LF. The full solver never loads this table.

```json
{
  "1": [
    "1,3|6,-12,-2,7,13,7,-1,7|I00,I01,I06,I08,I09,I15,I16,I20,I24,I28,I30,I38,I40,I42",
    "K2RPS2ASBUMBL9L4PDRYYLFRNW5AYFBH"
  ],
  "2": [
    "EDYLSXH69QE6A5RM3RQXKUJBY6QXRCC2",
    "71bec,2eab8,a1f1b,e5389,f5825,412a8,92896,21bbb,3dbbf,ec38b,b2cbc,d41e4,0a254,fb7c9,1fabe,e7190,d445b,f74f7,a2dc7,7d8de,41a76,99685,44df3,b235a,2095a,0c738,d3414,8ad68,7c54b,e1c2d,5e95d,0fb7d,4701a,a75f3,f0965,d7d5b,e91e1,4abfe,48614,af51c,c72ac,24a34,0f72b,c79a5,7e6a0,7d693,6f4ef"
  ],
  "3": [
    "13,16,39,63,104,212,213,245,247",
    "AHA5Y4LBVTEFRAA6NZ22RIRZT3RWOHWISA7GZHLPM2Z2QNAU"
  ],
  "4": [
    "750|003211113133201111102",
    "U9ELZ34CU8DMNDFERLCP68HM892DCMJ6"
  ],
  "5": [
    "45203,62862,61095,2046,39308,6672,1423,41352,8938,17753,20297,64603",
    "95N988RMPY5SPJNHL6TSDRDJS6MU8VWS"
  ],
  "6": [
    "60023,7944,38185,54837,2027,29626|52847,50218,12778,22774,1|11086,12085,18217,24700,33037,34253,41924,44192,51371,52477,56397,59892",
    "2JIQGEWCYO5F4WZB76CRLOS3ATJ7WZJKNAWHQPK2FCAWEMOJ"
  ],
  "7": [
    "LKJNQ8GMMWNZUERWW95VBD8VNHD3U2DA",
    "JWMSXVQPCBEVS3NYW7ZMFYJDYVA7BS2D"
  ],
  "8": [
    "PLRRUZS6CKWD2DSWAP68LHZAW8WTLHH8VGTKFDVCNEFK4G9UM9WME44W5XHQXX25U55RD44MJF5PCZB7LFJREFRZUEGYLBQX|1,-3,2,-1,2,2,-2,1,3,-4",
    "a713ecbcdafea8be4af7263a3f00cd77|1,2,0|233,61,56|14,11,2,15,12,4,1,0,8,13,6,9,5,3,10,7|18:MIX,44:ROL,46:SWAP,68:ADD,70:XOR,91:MUL,175:XORMIX"
  ],
  "9": [
    "UHCC2MDK2STRSY66PHDJLJFPU9VGY3HFDGJEDQAPQG4PC482P39FK5VNYL8UQPQ6GR8RW4RZKYWPXXHL44FPNEVLYN3A5MNRZ5VXCVG76XB2U7DXEZNHC4SU|5,3,0,1,2,6,4|1101001",
    "122|DLLLULLDDDDLRRRRRRRDDRRRRUUUURRLLLULUUUURUDRRRDDRRDRDDDDLDLLLLDLLLLUULLLDLLLUUUUUUDDDDDDRRRURRRDDRRDRRRDRRRRDD"
  ],
  "10": [
    "K2J87T3NAJFHEK2RRXY4388BC753BYM75ZJJ4SN3VVVWW677PVQLLTPU3X3PJ85Q4WQADYH2WFM292KXG3C32QW8KZM7BGZUG625HATWV6AV6WANMWRR52CR6UKJB6NS67TDZJHS7NTXFDWANTWM7V9LCUL79W8CEFYXP9GQKECEBZB3PWPSH5KEZGMRE5ZPJDU67PF94SV3XJJFV4APHBJL2L82DD6KETP94RLY42F5XJ7KSZX276HANRUVFA8Y9N4ELD63L5JUDMKR76XCWKZRAEAX6UDA8KSEJNUQDB2L844TW4TAHBEYP8B4YFZQTPNG66NENY83242FYMANSLW75U8UJX7YWUVNFTLKQRFWLQS23UJJXDWW4HQGS2YG4CB9BPS2JJ2DGKLXNQENEHYK3LKXQRLY3JAEMG6TDFN7NAS923DQCMC9JE8EAJLZKU69RZ3HK6DY3BP2N74J65ULW9A35FC3GJULBHTYXAB6TQN7R5PTNY2J83LSEKUP45VWM568CSUCWJWEJRCM84APVT4KVHQG7MK6JY878AK8H3KAXSLVNDKPEY6S2DJF3XKNB3QVVND9YMD73WZH3HXNHPEJT7QVGCA5937RXTLP4M5RWHQPR2VZENEGGP7N7TKM53V4XX5ME7MYHDGH79K2FQG3YEDQZNUP5E7KHB58WMJ5TYJQD6C9LF7LVREA2TU5UWA9SM7SW6KYNBFW457RBA6N2HHWPLFRJ64YU7QJLMU9ZCUTLWKV9Z3BKE3Q52Z2ELMQACQB3C5SCDB4UAKBVUHB3VBURSXDRFJC3Z2JE64T29H8NMS7DUC7KMTYJX38CVM5PMV5YGNWMPDNFD54TFK9MP5VZKYJTR2CG8RBPG6SA6UHZW8GPHR2XLTF9KQHCWH8N397APYZFSXJXPP589AJFAZ3LG2B9Y43MTZVLRCSKV454N2GZ5ZU8DLFGNDZ84VGCMYH5HUUMMEJ9DUREQCCUW4V234HQJHRSK3QY6QXLPWNAPLT6T8NZKJ8RYZHRXBWKTRLGX9HVWZ67P6RKKV4ZVZA",
    "AXCF5PDXQ7WVWTGGWVVSP3XGGK7PGEVF"
  ],
  "11": [
    "GSYK32INJGURRITT5KYIPVXDFGHK53TY",
    "-147,24,39,-142,-3,3,180|36,44,52,68,112,124"
  ],
  "12": [
    "1029187695927353671727990228799714825990804693|C01,C03,C04,C08,C13",
    "36|0,1,0,1,2,2,3,0,3,4,2,3,4,1,4"
  ],
  "13": [
    "WBMBHK7UK38S5S9D2BJDCEU3ZVQ48EY8",
    "597|0,12,2,13,9,7,8,3,11,10,4,1,6,5,14"
  ],
  "14": [
    "56177b1de816c00ccd541bd82092e8c73b7bb83b|2,17,14,8,10,1,7,18,12,15,0,9,19,5,16,4,6,13,3,11|21:MIX,33:SWAP,59:XORMIX,74:XOR,75:ADD,238:MUL,246:ROL",
    "3406065859913"
  ],
  "15": [
    "BRHXCGQ6OCRY6NO3525I3JAOZ6DAIEH3N7BBNX7KZNWYMDCT",
    "163|A(A(C(D(B(0),C(1)),D(D(D(D(D(D(D(D(D(2),B(3)),B(3)),A(A(1),A(1))),B(0)),B(3)),B(0)),A(1)),B(0))),D(2)),A(C(D(D(D(D(D(2),B(3)),A(1)),B(0)),A(1)),D(2)),D(D(D(2),B(3)),B(0))))"
  ],
  "16": [
    "L6MYHEULPQYFXSK5DDZXA5J6NM35WIWK6HZ7NKTEXABYMJBO",
    "ZJ8VDPHJXVHRF2MYGCAMEXSUK6TJU83F6MXRLRHAQCW56HVP4YRD6XK6VWECFEWBPVVQGNUWC5DUHLYFP3XDMTQR9PJ2CD9CUZ8ZFP96HHNAX2H8F3Z9L8QHWBB86UW2HAXUHYKHTJMQYQ79B3T9DCT2AR2ZR937X3C6MQ3Z3J8UP28LBM65Y9HCF9Y35MNHG68RYHDS99T3XB9ZE8WXESGZ57PJEUPPXTABYHMHR3RLE5RD6YDUVGKUB7UA6XG2D8U8JUE6PD7J6UY4ZE387AU8FYTXB6SGKRGMFR6VQW5QWNJBMUK72KNTXTTH7F68Q5XFFDQGXL6R75G32SNRG23P5GMWKT5L75MWHZL2XBMRCBC455VVGYP3TJXS98V2ZKL3QVRH4W4CB5AVPLKTBS5SYSL8USKLELWMN6YDHTBJJFMP53LY4UQ8T8Y7KWFRGRXGV6NFNG5EDAWXTL65MCB4MH97WM4EANXBSD9XR2EKH3F7QYUSURRCXDPQA2F9WNQAZ7LYUDDWYYBWAKWBRD48HYY2N99GX7B8EMKMW392X37E2AYVCAH6LWPFTTMRK4TY59NF9XTKVDRPELGYZTDGJEADPLF9HZPEBEXEJSYRVG7HQULVAMKXPLNYHW96MB4XZXH7U5YEK5247TGYJTYQ8E29J3QYVLM6MA98LGEEBMHZB6ME6J4RVEQE5BYQZ7UM73XZFGZDGNHPBDKAYZ3CS9XFXNZQRVAT9CB47SZ6HNDDF2F55DEKKLBHGVS2QBEECHC5TQ5FX25KWDQ7HEA94LFE3AMU36AYZDMME78SBAFJF4J3DVTQRHDPYPYS9DYFEQKKLJ2ETTXD6MJBVNFTHW9YZXCAR4LCVYQURZS2DHLGLJZXGVSHTHHTYXYEPDR9DHFPE6W3M5LAZ594JDLXLAQNZX9UQUD9"
  ],
  "17": [
    "32300",
    "7,23,7,2,26,36,25,38,20,10,11,2,2,32,41,11,9,32,0,20,14,39,5"
  ],
  "18": [
    "BSXQN8ARJPEYFBDAT35DQPCDWVD9WWK3TPYEYKP88YM2SZ36MHP46REDB3U5MQYYVXWUGWCGBLP74GYKEMML9G|46:4,274:3|4:5,5:4,D:6,E:7",
    "PLKZMVLQQVB6LAZ4NHPLF7PGLEG3C9YH2EU36UWETF7XV2LRFLRE256C6K6GM54TQMCZ74F3369QVFS7|e9eba9ab696b292bc9cf898f494f090fedefadaf6d6f2d2f4d4b0d0bcdcb8d8be8ee282e686ea8aec8ca080a484a888aecea2c2a6c6aacaa4c4e8c8eccce0c0ef9fbb9bb797b393bd3d5939553551315fdffbdbf7d7f3d3f57511711d7d19791fcfa3c3a7c7abcbad6d4161456549694f8fe383e787eb8be52509290d2d01210e1e2a1a26162212243440304c3c48384e5e6a5a665662526c7c0878047400700e0e720276067a0a742418281c2c10201e4e324236463a4a3c6c5060546458685f3f0b3b0737033305b5c1b1cdbdc9b9cf7f4b7b477743734dfd89f985f581f18f6f136317671b6b15e5d9e9ddedd1e1df2f532357275b2b5dad91a195a599a99"
  ],
  "19": [
    "2FQH5:2.4,2.5,3.5,3.6|2KHEM:4.3,3.4,4.4,4.5,5.5|329Q5:1.8|3ABXH:6.7,5.8,6.8,7.8|4GRTB:3.7,4.7,5.7|5N4XE:3.2,3.3|7ZEJ8:3.8,4.8|F8AZN:4.2,5.2,5.3|GP2MG:4.6,5.6,6.6,7.6|JAQS9:7.5,8.5,8.6,8.7,8.8|JFTFC:4.0,5.0,4.1,5.1|M49JP:0.7,1.7,0.8|NBWJ7:1.4,1.5,0.6,1.6|NSGR9:8.1,8.2|P8T9Q:6.0,7.0,8.0,6.1|QSWKZ:8.4|RLZBF:0.2,0.3,1.3,0.4,0.5|TP65W:3.0,2.1,3.1,1.2,2.2|V93UP:7.1,7.2,7.3,8.3,7.4|VUZWF:0.0,1.0,0.1,1.1|WE8DL:6.2,6.3,5.4,6.4",
    "8,22,27,16,19,2,-16,28"
  ],
  "20": [
    "2RX6XEJ5SSTOBCWUUIL6GLPUUCODCSKLKLBPUHDOPXRUO7CZ",
    "198295,201486,324839,362754,433608,437866,509674,604939,606693"
  ],
  "21": [
    "BXI6R3VYEF2H3XEBIS65FQ63WOOO3AH4GCM6M76OL2QTWYNA",
    "G00:3,1,1;G01:7,1,2;G02:8,3,6;G03:8,7,4;G04:9,1,4;G05:6,4,3;G06:4,0,3;G07:3,0,2;G08:3,0,1|N00>N07>N11>N13>N18>N24>N31>N33>N35|Q164|145|40"
  ],
  "22": [
    "3660,38405,25024,24221,28318,55487,46016,4493|11118,25855,51044,48276,25303,29352,39513,49717|8907,13056,16091,16865,17078,20163,20398,25325,26380",
    "7QFD2CSD8VDDJK69KCN7XN3D4V2UP6X8SBN8SD8DRBMQEUSPGESHVPARVN789PCKEYHXHB4CLZLGQQY9KT8T9FGTUAR8S5GB3JPPZDQ8G4UPFVFET3SAQWQ2VS9K8AEKX47WPHNJW9KC699H5JE6BQLRPYTTZQXFTMQ9ZVG6NGMH5VCQFDFHKGS5HMWV2TK4JSYCUAZTPCD9B8UBAQ7L9FA3FWD3UE7J597ZQ67DD582KGSYU5FM2GGXVCQC8BWKTRMT85SB2UGD8BMYBMRM"
  ],
  "23": [
    "18583,28632,12646,19596,43039,59629,50045,53118,9189,62274,56157|18474,23582,22865,33828,56562,18132,48444,37827,45377,1179,25471,5648,18010,45872,35768,11417,28219,32004,32149,15290,63625,5421,30933,18030,43173,7838,30859,28166,8282,40298,17109,27178",
    "1374628584567321526348176138257426175438452187633785164278423156"
  ],
  "24": [
    "CU6NUPXXMNH5MQS8438AAXVZHKYGCX2T",
    "78,48,31,222,152,169,224,212,28,211,82,8,55,32,139,228,37,29,35,140,161,228,213,117,81,165,248,119,155,13,1,192,6,87,78,19,206,209,188,175,150,103,220,196,196,85,120,106,214,184,6,73,222,103,103|E0011,E0013,E0018,E0020,E0021,E0027,E0030,E0033,E0034,E0041,E0043,E0063,E0079,E0085,E0091,E0107,E0115,E0125,E0135,E0140,E0147,E0148,E0150,E0152,E0161,E0163,E0172,E0175,E0177,E0201,E0203,E0207,E0208,E0222,E0226,E0235,E0240,E0247,E0250,E0259,E0264,E0273,E0282,E0284,E0295,E0298,E0299,E0309,E0312,E0318,E0324,E0326,E0328,E0330,E0335,E0336,E0338,E0340,E0344,E0345,E0347,E0368,E0369,E0377,E0379,E0380,E0381,E0385,E0388,E0390,E0393,E0395,E0396,E0399,E0412,E0416,E0434,E0447,E0455,E0466,E0467,E0468,E0470,E0479,E0483,E0494,E0496,E0498,E0500,E0507,E0512,E0520,E0525,E0531,E0533,E0535,E0547,E0552,E0554,E0555,E0558,E0559,E0560,E0567,E0577,E0583,E0584,E0588,E0601,E0607,E0610,E0618,E0627,E0639,E0642,E0643,E0645,E0651,E0654,E0665,E0671,E0675,E0689,E0694,E0715,E0723,E0756,E0757,E0758,E0759,E0767,E0770,E0772,E0779,E0784,E0787,E0791,E0802,E0813,E0825,E0836,E0837,E0838,E0840,E0844,E0845,E0846,E0850,E0853,E0854,E0863,E0865,E0866,E0874,E0883,E0898,E0901,E0909,E0910,E0912,E0917,E0919,E0936,E0940,E0943,E0953,E0954,E0956,E0960,E0964,E0966,E0973,E0977,E0978,E0990,E1000,E1001,E1003,E1005,E1015,E1024,E1028,E1031,E1038,E1044,E1046,E1067,E1071,E1082,E1083,E1091,E1093,E1099,E1106,E1107,E1113,E1118,E1119,E1133,E1134,E1142,E1143,E1148,E1160,E1161,E1165,E1166,E1169,E1176,E1185,E1199,E1200,E1202,E1205,E1212,E1218,E1228,E1239,E1240,E1242,E1245,E1266,E1270,E1271,E1273,E1275,E1276,E1278,E1279,E1293,E1295,E1298,E1306,E1318,E1323,E1325,E1327,E1330,E1338,E1340,E1350,E1354,E1355,E1359,E1360,E1362,E1373,E1380,E1384,E1394,E1405,E1427,E1433,E1451,E1458,E1462,E1467,E1470,E1472,E1479"
  ],
  "25": [
    "5GA3XEP:RKAJRMY,97D2849:4NC7E4A,B23JTTJ:KKBXJN3,D5D62HX:FG5AECW,E4PC749:KN84RKR,FEAFZUY:WG969HM,GAZYZCH:3ASUNK4,GZFHG4J:V3PN7MW,HCJ5UVP:ZWU3SGS,HFS8RK3:ES7JQCC,JD6H7NV:X892P42,KHG7BTA:D2A78K5,L3R9YE7:26PM2N2,N45Y8R4:TNCA8PM,NB5FT27:RNNYHGM,P9HDFRL:ZZ5BXMV,PSPAQ2Y:ZQ2S4X6,R92S2PE:SGNJKJ4,RZUNALG:JTEHNKG,UAJS8VM:A7TSCZX,UJWH5RC:HPSDSQN,UNWS52G:5PJMZGM,Z34HLCM:6EJAUG6",
    "CUQKA6QGXLG6BVRC5QRFNPTHW9AK3N7WT2HMM8WJWRWD6ZYT3LL8AUBB5EH3MMGJBEC96BTA8MYCSFW9ZVENAVAW9S|21,31,27|100"
  ],
  "26": [
    "222313310133330120203122311221303033|H07,H09,H10,H27,H43,H44,H50",
    "CACCABCBDABBCDAAADBDCCCBCCBDBCBDDBBACDBCBCCABABBCDBBCADADADCABDDDDCADCADBDCDBDBBACBCBACBCACCAABCACBADAADAAAAAADCCADDACDCDCBAAACDCBAAAAABADBABCBCACCACBACBBDDCCBBBADACDBBAACADBAAABCAABADBDDBDBDBDBCBCBBADDCDBDDACAABBBCDCADD|57c7953804752f9362483ac681cfb6ad900b2cf303c4d2f6f96a335e7c18db33"
  ],
  "27": [
    "1576|B01,B04,B06,B10,B11,B12,B13,B19,B23",
    "8,-16,-12,10,-5,3,-27,-25,-26|1,7,2,3,6,5,4,0|3,21|A001,A002,A004,A009,A010,A011,A012,A014,A015,A016,A017,A022,A024,A027,A029,A030,A031,A033,A035,A036,A041,A042,A044,A045,A047,B005,B009,B011,B013,B015,B017,B019,B021,B026,B031,B032,B034,B040,B049,B053,B058,B059,B064,B068,B071,B072,B073,B074,B080,B085,B087,B090,B093,B094,B095,B100,B101,B104,B105,B106,B107,B109"
  ],
  "28": [
    "VB95FBDXKEVB5MMR6MFCA5ZLHK7MG698V9PKBPPWMW5FEGA6BU72X2HNPDU4C6AYGRMYR4T9533X85GG6N7EZDFYEJSUJBUZVGUMR6VTKK5VNWYT4YBQJBVF9XVG7JRAUQQP8B8C8QCS|xx,kz,th,pj,rbhd,ybt,ebta,zk,mz,bmy,rhu,baps,bgav,wzap,adtw,sdbz,wv,bt,gf,byaq,bab,zqh,jj,ejfd,zwn,hrdu,ey,jd,pkqe,ny,xbcz,ja",
    "3302000123220203313102221312322110131200103103033102012123300332112100203002120031311"
  ],
  "29": [
    "226,85,176,4,43,213,130,177,120,208,134,136,224,47,45,68,113,177,34,161,106,31",
    "1100001000001111010001010111010100110010010111000001010111100111111100011110111010111110101101001100101001100101101010100001101010100111111011100111001001111000101000010"
  ],
  "30": [
    "0,10,5,8,1,9,6,3,7,4,2|7525",
    "PGOU6CS2VZKWHINZSVG6YSIB4EYNECXYTT3VDX5FO6V7VTNC"
  ],
  "31": [
    "26169",
    "161|MMMDIMMMMMMMMDMMMMMMMMMMMDMMMMMMMMMMIIMDMMIMMMIMDMMMMMMIMMMMMMMMMIMMMMMMMMMMMMMIMMMMMMMMDMMMDMDMMMIIMMMM"
  ],
  "32": [
    "V00>V01,V00>V04,V00>V08,V00>V11,V00>V15,V00>V19,V01>V02,V01>V10,V01>V11,V01>V21,V02>V03,V02>V16,V03>V04,V03>V10,V03>V13,V03>V20,V04>V05,V04>V07,V04>V21,V04>V22,V05>V06,V05>V24,V06>V07,V06>V23,V07>V08,V07>V15,V08>V09,V08>V14,V08>V23,V08>V24,V09>V10,V09>V11,V09>V22,V10>V11,V10>V19,V11>V12,V11>V14,V12>V13,V13>V14,V13>V16,V13>V23,V14>V15,V15>V16,V16>V17,V16>V21,V16>V22,V16>V23,V17>V18,V17>V19,V18>V19,V19>V20,V20>V21,V21>V22,V22>V23,V22>V24,V23>V24|6,17,0,24,2,5,3,18,19,22,9,10,8,21,11,7,14,20,23,4,12,13,16,1,15",
    "176897249|P000:12,P003:9,P008:12,P025:9,P040:12,P048:9,P058:12,P069:12,P080:9,P090:8,P091:4,P106:9,P115:17,P116:4"
  ],
  "33": [
    "frost-many-marks-wind-many-present|iron-one-calls-ash-one-future|river-many-follows-cloud-one-present|oak-many-follows-thorn-one-future|stone-one-sees-seed-one-past|salt-many-guards-copper-one-present|iron-many-follows-stone-many-present|frost-one-marks-thorn-one-past|stone-many-hides-thorn-one-past|river-many-carries-iron-many-present|cloud-one-opens-thorn-one-present|thorn-many-marks-iron-one-present|dawn-one-hides-glass-one-future|ember-one-marks-dawn-one-future|oak-many-calls-glass-one-present|iron-one-sees-glass-many-past|cloud-one-calls-seed-many-present|glass-many-forges-thorn-many-past|stone-many-hides-wind-many-past|moon-one-follows-wind-many-past|wolf-one-follows-oak-many-present|moon-one-guards-oak-one-past|salt-many-follows-stone-many-future|thorn-many-opens-ash-one-future|seed-many-trades-oak-many-past|iron-one-sees-ash-one-present|salt-one-follows-wind-many-future|thorn-many-calls-cloud-many-future|moon-many-carries-ash-one-past|stone-one-hides-thorn-many-future|glass-one-forges-ash-one-past|moon-one-hides-seed-many-present",
    "YBQDZF4B5XPPC67VHYYR5WBN6D9QJX3MQ5YYHYB8JGGRVFHL9JGLLXKB755B57J278QRP7GEXAM6KW8HGJJD6F77XTYDYVN2KML5ZMPHEMAWE2M6V5QT6VNW2TNPCV57GFGRPZN9J3V29X2SP4ULASMVW6G6Q5FN7RMJUY7Y3HU8GX3A79LJMK8A3DB6YZ9WUC4F33XZEF5L9X75TANS74AAQZG4BRXW5C8ZYG64HPSAAYG2DQHMDHAAUYTUYC2TVKXLQJ6SZ5JFPSXKKHZYTCTLNC9FKPT7C5NR9C5T267EMD4YZC9BA9PQKGKAFL8HNYRU8W7NDZXPPDYN2W4MCVEAZL4GFSBFZFU5EQY8RAE92AT36ESAAR73UBK4EXEHMUXUWUYM48GX5BVGEJ8U7GTUMGSCSPWR2WSM2YPR65NJFGYH5J5ECVW3LRTEHGHT9UU394GLB4TTPMBTKR8MR82J3LM6URJWQATTVCLD9Z7WZ67J7GL2LPJ6RGDHHMZT67VS2M3JYJ2BN3A6TR2Y5VKY34Y4ES5QH7BZ2PB4LUF9KA62HRWCKXDUECHJ453ZDUKA5PUWWPDYSURWQT2MN8ULPWM4HMLNRSDK26JNL5B66ZF4CA2AA2Z6MSMHW7FWNNVMBRE2PMNHXJRDQS9PEHPSST5U3GPX2BG8MU6Q328ZQ2ZD7WQNEARYVCRXF8XB8ZYBFVHKXVQAMUCXPGMMZVK9C2W753CCUCXA45JVXHG7KZU6FRZMYM7GVDJ78ND7ZZG9HKY7TQY5XQUP3QM5PZL668SFQAXUVHCQ9M3MGB3RCRKPXFZ48GL8QD9J4P62MC2N3JYR6BR93EVHCQ34SRJXJG38VGF6WNE392H4Y7Q53WXJCQ4A3S5HTBQQVHGVBBQSTY6W8W6TAK7QFNDWSA62DQMMGQURBG5UHUKY3W8FAYPAPJ84G4MJJRYTUXHS9UQ3ZN6VCCWWRUUJC9JDCMCN88QUXN6JHBESAL6J5PPS7C5L7V4NJ3D56D9STVHUJLQE6L99DBJH276A4B7KXJSLGHB827BUCD8R82SPQ3XKGWB92E9UAJH8YKSTJVDLFADE4EERFJMKK3GUP4AB49XAKG6ZBQTJ|4NXF9FLYJ,5WNYVVRES,6YWUYFA8Q,8JR5TSDXY,CQZAJPKE9,FDFEC4V6T,FZGWYE4RV,H58M5MWP9,HJAYX97AF,N372ZUQJJ,PHXZNXXUM,RS2LT5J3N,UBVFP585P,V5BAGZWQC,VSM67BV9J,YERSZZWB3"
  ],
  "34": [
    "LBLYKB53D23E5B6FYDE36TM946YBGWQV2XKYJGT4W98TM85M4M3YVRTJ5S9EB8YQWWAFMELH3NX49Q6LL5PUYPSZ9WEULBA4",
    "4SEMHGLMNVVKVIEQIJNDQHRERAVUYBGPRUXEEJO5B5IEHMJBK262DN6Y5DNXJAUFXGWOGHKGMBTID3|K07,K08,K10,K14,K20,K24,K30,K32,K35"
  ],
  "35": [
    "BV936FFWUBCUPPGGHWGNDSC5SLHTEH9DGC7HVRNDRUJLQ9SCZAHZ74HZ8KH8|ez:XOR,ko:SUB,mi:ADD,ra:MIX,su:MUL,ve:ROL",
    "LC2TFUFF5276WKHQS7RZLANF8CWZ964BXDC859UKKXRNM8J3BL8BZ6F4FW9ZBMQU|600/1275,375/1800,600/1425,375/2100,375/1875,825/1725,900/1950,375/1725,900/2100,825/1275,900/1875,825/2100,825/1800,900/1800,600/1575,825/1425,825/1950,375/1950,825/1875,825/1575,375/1275,600/1800,900/1725,600/1950,600/1725,600/1875,900/1275,375/1425,900/1425,900/1575,375/1575,600/2100"
  ],
  "36": [
    "65543,44052,4763|9562,33783,38708,13856,49597,41959,45099,53842,52025|51937,26507,47342,61255,28365,25568,37754,16670,37090|6428,9451,14550,14657,24191,31397,44300,57402",
    "1969|0,1,2,5,10,11,12,14,15,16,17"
  ],
  "37": [
    "2,4,5,7,8,9,10,13,14,17,19,24,25,31,33",
    "212,34,79882005002145,121120615418300"
  ],
  "38": [
    "2LSFQBF35LKMDTQF9Q8KWKFHMZ9YZVWW",
    "7ZBU5N,2QLKQV,QNSH2J,JDVQHE,53872U,22CN5E,SK5WDA,NJBXCS,KG48TF,9BNR68"
  ],
  "39": [
    "771|DCAECDDDCGEBHDCGHDFEEBBGHDCDEBHDCDCBHHDCDCDCDCAEGDCGDCBGDCDDEEEBGHDEBHCGGHDCDEEGHDFCDCDCDDDEEFCDDEGDCDEBHDDCDCDDCDCDCADDCBHHCGHHHDDDHDCDFCDCGEGHCGDDEBGHHDDFCDDEBHDEHDDCBGHHHHDCDECH",
    "7R5WXJUEDT7ZRRX97V4PNDTVLVLA3VJU"
  ],
  "40": [
    "669932203,575302080,579715415,42120231,367042376",
    "CS3WTVE7DU4CV9K4SHLV7SEV2QWERETN"
  ],
  "41": [
    "HDPUYBYAGWXWK6EPBGGU5U58ZNRFNMX5",
    "1072069889514831737705367276753985213042139932|C08,C15,C16,C17,C22"
  ],
  "42": [
    "XW942FB5MYTDWTJ56HFCV6VEYM5PA299",
    "1852643742387156361725485746831225631874648157237124368583754261"
  ],
  "43": [
    "0103122111321213123021010211102011123230011311012113330223021320000200222322012202201",
    "X8ZB2DEH62BCD6QX83WEYDV8DS3NYE59R9SVP69VZSNDTVN4TUEXGNYJN3WV|ez:ROL,ko:MIX,mi:ADD,ra:MUL,su:SUB,ve:XOR"
  ],
  "44": [
    "29578,51548,36786,35447,63294,25975,7421,11722,11539,460,32712,393",
    "1506|B00,B01,B03,B04,B06,B08,B20,B21,B22"
  ],
  "45": [
    "HYFQG8D4JWUTPGWZ78WRR6R2B4JGKE8E",
    "NFYY64S8L2N39LVF4A89BD5F55GYMY54"
  ],
  "46": [
    "G00:3,0,2;G01:4,2,2;G02:8,5,4;G03:5,4,3;G04:7,4,6;G05:4,2,3;G06:4,3,1;G07:3,2,1;G08:8,2,6|N00>N05>N08>N11>N16>N18>N24>N29>N35|Q078|214|33",
    "V86YBRVFV7S7FTE4XLD5ATQU9LAC3A9Q9P9H8YZ62XHPM6NNML84T7ETBUYRSW3MQN38MCYQECLUJ9BPBTAWEM|46:4,251:2|M:5,N:6,T:7,W:4"
  ],
  "47": [
    "QLK6Y7DIXT2VRTGP42ZLO2DUS3W26J5AIJSJHF2U4NPMUTCA",
    "22081,327455,340740,403849,420372,453510,617127,762026,816773"
  ],
  "48": [
    "A45N6EJXIOAI4ZXMF3RCXRFUHA2Y4VO4HY4G4JIAFCHQYNA25G3IDIMCGS5K2PLKYC33JS2AHDM42X|K02,K03,K05,K12,K20,K24,K25,K32,K35",
    "47,256,254,237,33,205,159,243,165,110,93,199,228,181,243,175,119,180,222,38,156,177"
  ],
  "49": [
    "84,21,114598781952288,8521633383136",
    "843|EGBCGEBCAGCACEEDEGFGBFCEECFCACGBFEEEGCEEBCFBCEGEACEBCEGFGBCEGGCACEEBCAEEECEGEGCAEEDEBCFBCEBCDEFGFHBFEGGBCECACEDACEGEEDHBFGBCEACEEGECGGCAGBCEGGEBFCAGGBCEAECDACEBFCACFBCACDDGBCFCEBCH"
  ],
  "50": [
    "4WDBWSEWFETESWF659AJHKMNRSSPFR7G",
    "VHSVSTYTFRZWSNATGBQYHV33OSCVXITFQMJGA7LO7YRADIIK"
  ],
  "51": [
    "7,1,2,3,4,6,10,8,9,5,0|8273",
    "-26,17,5,0,-19,-10,18,18,2|6,3,1,2,5,7,0,4|3,49|A002,A003,A004,A005,A006,A007,A012,A013,A014,A016,A017,A018,A019,A020,A021,A022,A027,A030,A033,A039,A041,A042,A043,A046,A047,B000,B002,B005,B006,B013,B014,B016,B020,B022,B023,B028,B031,B032,B038,B044,B046,B053,B058,B061,B063,B065,B069,B072,B079,B081,B085,B087,B091,B094,B096,B097,B099,B102,B103,B104,B105,B108"
  ],
  "52": [
    "XQNKKNCTXZHFMH6UFF89L52XDJZ2TUHTXF52U2RXHX3Q3LH3PQVP96LCWA3PWBU9|675/1350,900/1500,975/1350,975/1950,750/1950,975/1650,750/1275,675/1650,675/1950,750/2175,900/1950,675/1425,975/1500,750/1425,975/2100,900/1275,900/1350,900/1650,900/1425,975/1425,750/1650,750/1500,675/2100,975/1275,675/1275,900/2175,675/2175,750/1350,750/2100,975/2175,675/1500,900/2100",
    "4D7Q9:2.3,2.4,2.5|5LUSM:4.7|9Q5XZ:3.0,4.0,3.1,4.1,3.2|CRGEV:7.6,7.7,7.8|F9QWF:6.6,5.7,6.7,6.8|FY5NP:4.3|HHABK:6.4,5.5,6.5,7.5|J6WSB:3.8,4.8,5.8|JA6X5:3.4,3.5,3.6,3.7|JCH2V:4.4,4.5,4.6,5.6|JXVT5:8.1,8.2|KJ6BC:0.0,1.0,2.0,0.1,2.1|NKQKM:0.7,0.8|PHBTE:7.3,8.3,7.4,8.4|Q3SST:1.5,0.6,1.6,2.6,1.7,1.8|SXFMZ:6.1,6.2,7.2|UP3V2:5.0,6.0,7.0,8.0,5.1,5.2|UZUAK:2.7,2.8|VU2ZQ:8.5,8.6,8.7,8.8|WAGNU:0.2,1.2,1.3|Y87MQ:0.3,0.4,1.4,0.5|YRYP6:5.4"
  ],
  "53": [
    "38407",
    "5IF6MTICRUPWOSFYDWJRJIJR2BURAKCGFGVSGYRQTBNWPPNS"
  ],
  "54": [
    "Q6EQ3GV7SW4WQM6DPGCDWP9U7TJ75CL69D2F9QSFTSCEBF88MQLNR4VDJHLB787KHRCRXQ6UBZTHZQMB5B2QH8J4PEUACTQH",
    "526741447,831251129,139384916,177837981,907235018"
  ],
  "55": [
    "LB6DYNUNS6DWUZ587LESHNLQNC849FY4DZKEJE6E2KC37RKZN7YQ3MM4DWRA688G7U525SMJH258GAPMVA8EVNJT4H5Q2JAY6RUL4AUDYG4EV7YQF5VVCLTLNJHPUPXCUCW2XW3ZNHES|fdug,uarf,hg,yuu,zn,wjk,jjw,nhw,vyx,ufuk,qxdg,cs,avg,pxdu,vjy,bdu,aj,yr,kbkc,yqns,ugtz,jchx,pa,srj,bz,ndw,fjuw,qc,tvwm,jwvn,jtqz,at",
    "65537,20652,52669|849,51029,50909,59899,51550,45962,64683,41549,42154|20068,61386,12438,40946,28605,36629,1676,42366,1892|1210,2506,3662,5753,12906,21213,37543,49708"
  ],
  "56": [
    "26392,16960,28357,30801,64928,23016,37361,13638,41111,3525,34667|65358,20996,65382,23546,55894,13819,15405,60146,34543,4747,26712,4294,56704,62334,56114,41796,54353,64876,54700,30549,8546,17961,64655,49995,15985,28345,532,65097,30912,56559,28445,19073",
    "71dfbcc4d69f9ff45105f50751fbe14ce718e904|7,0,11,4,5,18,13,12,17,9,16,14,2,15,10,19,1,6,3,8|42:ROL,74:SWAP,118:XORMIX,120:ADD,130:MIX,216:MUL,230:XOR"
  ],
  "57": [
    "NGTR8AFJUHL48RYHAVAARJAQB9LPPDGZE8VUN5QYRHR7GRN9EC5YRBJWUCZB4A2KWDAX5LDJ9PD9LVRW73R7GH589LEHBER7|1,3,2,-2,-2,2,3,1,3,-3",
    "seed-many-carries-thorn-one-present|river-one-trades-copper-one-future|wind-one-calls-salt-one-past|stone-many-trades-thorn-one-future|thorn-one-trades-wolf-one-future|frost-many-hides-stone-one-future|salt-one-forges-moon-one-past|frost-many-hides-glass-one-present|wind-one-sees-glass-many-past|wind-one-carries-thorn-one-past|salt-one-hides-cloud-many-present|stone-one-follows-moon-many-past|frost-many-sees-glass-many-present|ash-many-forges-stone-many-past|wind-one-carries-thorn-many-future|glass-one-hides-oak-many-past|moss-many-calls-wind-many-future|stone-many-calls-cloud-many-future|wolf-many-trades-wind-many-future|iron-one-calls-copper-many-future|salt-one-trades-iron-many-past|moon-one-hides-moss-many-present|seed-one-sees-stone-many-past|glass-many-follows-stone-many-future|thorn-many-calls-river-one-present|dawn-many-trades-thorn-one-future|salt-one-sees-glass-one-present|moon-many-calls-glass-one-past|copper-one-calls-dawn-one-present|iron-one-trades-dawn-many-future|ash-one-sees-thorn-one-past|frost-many-follows-seed-one-past"
  ],
  "58": [
    "3VKQLZ48NVNEGXZHM9YCUJTW92WPCBRM",
    "L5JRV4JVEGUWFTZM6V9K2XFLHY86CL5PE3GEQYBHCUNM82BEW5ERD4XD3VCDF8UMDSND5AR67VEA53DN|ce8ecf8feeaeefafde9e5f1fffbf7e3ecc8cc5856c2c65251c5c95d5bdfd3474c686c787e6a6e7a7d6965717f7b77636c484cd8d64246d2d14549dddb5f53c7cca8a4303ebab6222db9bd292fbbbf2b2c88849096929e8a819591858b9f9b8f8c2824b0be3a36a2ad393da9af3b3fabac08041016121e0a011511050b1f1b0f04e0e4f0f6e2e6f2f5e1edf9f7f3ffebe4c0c4505ecace5a59cdc15553d7db4f446064707662667275616d7977737f6b644044d0de4a4edad94d41d5d3575bcfc4202cb8b6323eaaa53135a1a73337a3a4000c181e1a1602091d190d0317130704a0ac3836b2be2a25b1b52127b3b72324808c989e9a9682899d998d839793878"
  ],
  "59": [
    "002233021130213012310012012000112113|H01,H02,H08,H30,H31,H39,H57",
    "BQRYDYTME5VPNJDENLZHHVLXUVX6VAX7RONC5JTCRLKGJZ5I"
  ],
  "60": [
    "593|0,1,5,9,7,3,12,6,11,10,8,13,2,4,14",
    "10459"
  ]
}
```

## 8. Checks, failure modes, and evidence

### Validation actually performed

| Check | Result |
|---|---|
| Original file identity | SHA-256 and 702,333-byte size recorded |
| Outer assembler model | 48 fixtures analyzed; five damaged physical bytes located |
| Export bus | Full 80-source permutation with consensus masks |
| Opcode semantics | Unique mapping reproduces all 100 compound traces |
| Outer main program | 6,500 inverse steps and exact forward replay |
| Dispatch | Initial-frame structure and stored CRC32 pass |
| Puzzle chain | 120 answers independently computed from DATA |
| Inner plaintext structure | 60 complete ordered CVM4 records |
| Terminal plaintext | Literal flag from record 61 |
| Explicit answer hashes | All 36 fields named `answer_sha256` rechecked independently |
| Full stream consumption | All 61 zlib streams complete, with no trailing bytes |
| Standalone reproduction | Fresh process reproduces all 120 answers and 61 plaintext records |
| Test suite | 23 tests pass, including complete recovery and brute-force comparisons |

Individual puzzle handlers additionally enforce their specified CRCs, archive
hashes, calibration consistency, corruption counts, inverse replays, or
optimization constraints. The aggregate figure **36** above refers specifically
to the separate recursive `answer_sha256` check, not every checksum used inside
the handlers.

The archive does **not** supply per-record authenticated-encryption tags.
`record_manifest.json` records SHA-256 values computed from the recovered
plaintexts so that separate runs can be compared. Do not describe those computed
hashes as embedded challenge authentication.

### Common mistakes that break this challenge

1. Trusting a single assembler fixture or treating the exported register order as
   canonical. Infer by consensus, then replay complete traces.
2. Confusing `2*b+1` in the outer VM with `b|1` in the embedded VM specifications.
3. Reversing each instruction without reversing their sequence.
4. Stopping at the CRC-valid dispatch and mistaking it for the flag.
5. Using a dictionary for the repeated inner SPEC/DATA tags.
6. Importing a different challenge's stream domain, HMAC formula, salt, or
   sequence width. Here the domain is exactly ASCII `CR`, followed by u32be.
7. Adding a trailing newline or serializing the answer pair as JSON.
8. Using floating-point approximations as final evidence for modular or integer
   equations. Candidate generation may use numerical routines; all accepted
   models are checked against the puzzle's exact constraints.
9. Accepting the largest apparent consensus when another instrument or checksum
   distinguishes a deliberately false model.
10. Treating local packet/fragment CRC validity as sufficient for a whole
    reconstruction. The specified parent chains or global hashes also matter.
11. Ignoring tie-breaks. Equal objective values can lead to different canonical
    answers and therefore entirely different next-record streams.
12. Dropping leading zeros, changing sort orders, or confusing zero-based output
    indices with one-based powers inside a formula.

### Evidence files and their purpose

- `vm_evidence.json`: all inferred outer mappings, damaged fixture locations,
  consensus counts, replay counts, and dispatch CRC.
- `recordNN.raw`: exact inflated plaintext, including `record61.raw` containing
  the flag without a newline.
- `recordNN.json`: decoded ordered puzzle specifications and observations for
  records 1 through 60.
- `answers.json`: all 120 exact canonical strings.
- `details.json`: per-puzzle parameters, bad observations, routes, schedules,
  decoded models, and solver expression.
- `answer_hash_checks.json`: the 36 independent canonical-answer hash comparisons.
- `record_manifest.json`: ciphertext/plaintext sizes and computed comparison hashes.
- `verification_report.json`: local verification scope and counts.
- `validation/`: successful standalone, test, and Markdown reproduction logs in
  the solution package.
- `SHA256SUMS.txt`: hashes of packaged files.

## 9. Reproduction notes and limitations

This solution targets the uploaded instance. It infers secret matrices, codebooks,
VM mappings, models, dispatch, all puzzle answers, and the flag from the original
file. Some search bounds and expected dimensions deliberately follow the printed
puzzle specifications; this is not advertised as a universal decoder for unrelated
CVM formats or unconstrained optimization instances.

Randomized candidate-generation routines use fixed seeds and validate candidate
models against all supplied constraints and checksums. Their use does not mean
answers are guessed or read from the answer catalog.

The complete solver is provided below. Save its single code block as
`solve_clockwork_requiem.py`. Section 11 contains the separate test file.
Neither file needs any earlier write-up or solver from this conversation.

## 10. Complete standalone solver

**Filename: `solve_clockwork_requiem.py`**

```python
#!/usr/bin/env python3
"""Solve Clockwork Requiem directly from its original CVM file.

Python 3.10+; dependencies: numpy, scipy, Pillow.
No saved answers, keys, dispatch, or flag are used as inputs.
Usage: python solve_clockwork_requiem.py Clockwork_Requiem.cvm --out recovered
"""
from __future__ import annotations

import argparse
import base64
import collections
from collections import Counter
import hashlib
import hmac
import io
import itertools
import json
import math
from pathlib import Path
import random
import re
import struct
import sys
import time
import wave
import zlib

import numpy as np
from scipy.spatial import cKDTree
from PIL import Image

NAMES = ("XOR", "ADD", "ROL", "SWAP", "MIX", "MUL", "XORMIX")

def C_check(condition, message):
    if not condition:
        raise ValueError(message)

def C_solve_mod(A, b, p):
    """Gauss-Jordan elimination over a prime field, requiring a unique solution."""
    n = len(A[0])
    a = [[v % p for v in row] + [rhs % p] for row, rhs in zip(A, b)]
    pivots = []
    for c in range(n):
        k = next((k for k in range(len(pivots), len(a)) if a[k][c]), None)
        if k is None:
            continue
        j = len(pivots)
        a[j], a[k] = (a[k], a[j])
        inv = pow(a[j][c], -1, p)
        a[j] = [v * inv % p for v in a[j]]
        for k in range(len(a)):
            if k != j and a[k][c]:
                factor = a[k][c]
                a[k] = [(x - factor * y) % p for x, y in zip(a[k], a[j])]
        pivots.append(c)
    C_check(not any((all((x == 0 for x in row[:n])) and row[n] for row in a)), 'Inconsistent field equations')
    C_check(len(pivots) == n, 'Non-unique field solution')
    out = [0] * n
    for j, c in enumerate(pivots):
        out[c] = a[j][n]
    return out

def C_poly_eval(coeff, x, p):
    y = 0
    for a in reversed(coeff):
        y = (y * x + a) % p
    return y

def C_poly_div(num, den, p):
    num, den = (num[:], den[:])
    while len(num) > 1 and (not num[-1]):
        num.pop()
    while len(den) > 1 and (not den[-1]):
        den.pop()
    C_check(any(den), 'Zero polynomial divisor')
    q = [0] * max(1, len(num) - len(den) + 1)
    inv = pow(den[-1], -1, p)
    while any(num) and len(num) >= len(den):
        shift = len(num) - len(den)
        v = num[-1] * inv % p
        q[shift] = v
        for i, d in enumerate(den):
            num[shift + i] = (num[shift + i] - v * d) % p
        while len(num) > 1 and (not num[-1]):
            num.pop()
    return (q, num)

def C_nullspace_one(A, p):
    """Return the generator of a one-dimensional homogeneous nullspace."""
    a = [[v % p for v in row] for row in A]
    n = len(a[0])
    pivots = []
    for c in range(n):
        k = next((k for k in range(len(pivots), len(a)) if a[k][c]), None)
        if k is None:
            continue
        j = len(pivots)
        a[j], a[k] = (a[k], a[j])
        inv = pow(a[j][c], -1, p)
        a[j] = [v * inv % p for v in a[j]]
        for k in range(len(a)):
            if k != j and a[k][c]:
                v = a[k][c]
                a[k] = [(x - v * y) % p for x, y in zip(a[k], a[j])]
        pivots.append(c)
    free = [i for i in range(n) if i not in pivots]
    if len(free) != 1:
        return None
    out = [0] * n
    out[free[0]] = 1
    for j, c in enumerate(pivots):
        out[c] = -a[j][free[0]] % p
    return out

def C_projective_apply(matrix, x, p):
    a, b, c, d = matrix
    num, den = (a, c) if x == p else ((a * x + b) % p, (c * x + d) % p)
    return num * pow(den, -1, p) % p if den else p

def C_solve_projective(d):
    p = d['p']
    probes = d['probes']
    for triple in itertools.combinations(probes, 3):
        rows = []
        for x, y in triple:
            X, Z = (1, 0) if x == p else (x, 1)
            Y, W = (1, 0) if y == p else (y, 1)
            rows.append([W * X, W * Z, -Y * X, -Y * Z])
        m = C_nullspace_one(rows, p)
        if m is None or (m[0] * m[3] - m[1] * m[2]) % p == 0:
            continue
        bad = [i for i, (x, y) in enumerate(probes) if C_projective_apply(m, x, p) != y]
        if len(bad) != 9:
            continue
        a, b, c, dd = m
        inv = [dd, -b, -c, a]
        vals = [C_projective_apply(inv, y, p) for y in d['target']]
        if not all((0 <= x < 128 for x in vals)):
            continue
        answer = bytes(vals).decode('ascii')
        if hashlib.sha256(answer.encode()).hexdigest() == d['answer_sha256']:
            return (answer, {'matrix_normalized': m, 'bad_probe_indices': bad})
    raise ValueError('Projective map not recovered')

def C_solve_interaction(d):
    import numpy as np
    rows = d['rows']
    X = np.array([[1] + r['features'] for r in rows], dtype=np.int64)
    y = np.array([r['output'] for r in rows], dtype=np.int64)
    rng = random.Random(12636622)
    candidates = {}
    for a, b in itertools.combinations(range(d['features']), 2):
        M = np.column_stack([X, X[:, a + 1] * X[:, b + 1]])
        for trial in range(600):
            indices = rng.sample(range(len(rows)), M.shape[1])
            try:
                fit = np.linalg.solve(M[indices].astype(float), y[indices])
            except np.linalg.LinAlgError:
                continue
            if not np.all(np.isfinite(fit)):
                continue
            coef = np.rint(fit).astype(np.int64)
            if np.max(np.abs(fit - coef)) > 1e-06:
                continue
            if np.max(np.abs(coef)) > d['bound'] or not coef[-1]:
                continue
            bad = [r['id'] for r, pred in zip(rows, M @ coef) if int(pred) != r['output']]
            if len(bad) != d['corrupt_rows']:
                continue
            answer = f'{a},{b}|' + ','.join(map(str, coef.tolist())) + '|' + ','.join(sorted(bad))
            candidates[answer] = {'features': [a, b], 'coefficients': coef.tolist(), 'bad_ids': sorted(bad)}
            break
    C_check(len(candidates) == 1, 'Interaction search did not find one validated model')
    return next(iter(candidates.items()))

def C_solve_register(obs):
    import numpy as np
    d = obs['compound-lexicon.json']
    symbols = d['symbols']
    examples = d['examples']
    A = np.array([[ex['gloss'].count(s) for s in symbols] for ex in examples], dtype=np.int64)
    y = np.array([len(ex['encoded']) for ex in examples], dtype=np.int64)
    fit, _, rank, _ = np.linalg.lstsq(A.astype(float), y, rcond=None)
    C_check(rank == len(symbols), 'Underdetermined dictionary lengths')
    lens = np.rint(fit).astype(np.int64)
    C_check(np.array_equal(A @ lens, y), 'Inconsistent dictionary lengths')
    C_check(all((d['minimum_lexeme_length'] <= n <= d['maximum_lexeme_length'] for n in lens)), 'Lexeme length out of bounds')
    lengths = dict(zip(symbols, map(int, lens)))
    lex = {}
    for ex in examples:
        pos = 0
        for s in ex['gloss']:
            v = ex['encoded'][pos:pos + lengths[s]]
            C_check(s not in lex or lex[s] == v, 'Inconsistent lexeme')
            lex[s] = v
            pos += lengths[s]
        C_check(pos == len(ex['encoded']), 'Unconsumed training inscription')
    C_check(set(lex) == set(symbols), 'Incomplete alphabet')
    C_check(all((not lex[a].startswith(lex[b]) for a in symbols for b in symbols if a != b)), 'Dictionary is not prefix-free')
    inverse = {v: k for k, v in lex.items()}
    long = obs['long-inscription.json']
    cur, out = ('', '')
    for c in long['encoded']:
        cur += c
        if cur in inverse:
            out += inverse[cur]
            cur = ''
    C_check(not cur and len(out) == long['symbol_count'], 'Long inscription count mismatch')
    C_check(zlib.crc32(out.encode()) == long['crc32'], 'Long inscription CRC mismatch')
    return (out + '|' + ','.join((lex[s] for s in symbols)), {'dictionary': lex, 'message': out})

def C_observations(puzzle):
    result = {}
    for o in puzzle['observations']:
        if 'json' in o:
            result[o['name']] = o['json']
        elif 'text' in o:
            result[o['name']] = o['text']
        elif 'base64' in o:
            result[o['name']] = base64.b64decode(o['base64'], validate=True)
        else:
            raise ValueError(f"Unknown observation encoding: {o['name']}")
    return result

def C_binary_solve(rows, n):
    """Solve independent GF(2) equations; RHS may contain parallel bit lanes."""
    basis = {}
    for mask, rhs in rows:
        while mask:
            p = mask.bit_length() - 1
            if p in basis:
                a, b = basis[p]
                mask ^= a
                rhs ^= b
            else:
                basis[p] = (mask, rhs)
                break
        else:
            if rhs:
                return None
    if len(basis) != n:
        return None
    sol = [0] * n
    for p in range(n):
        mask, rhs = basis[p]
        mask ^= 1 << p
        while mask:
            bit = mask & -mask
            rhs ^= sol[bit.bit_length() - 1]
            mask ^= bit
        sol[p] = rhs
    return sol

def C_solve_binary_lattice(d):
    w = d['width']
    traces = d['traces']
    rng = random.Random(45476)
    found = {}
    for trial in range(5000):
        sample = rng.sample(traces, w + 1)
        sol = C_binary_solve([(x | 1 << w, y) for x, y in sample], w + 1)
        if sol is None:
            continue
        for j in range(w):
            if j in found:
                continue
            mask = sum(((sol[k] >> j & 1) << k for k in range(w + 1)))
            bad = [i for i, (x, y) in enumerate(traces) if (mask & (x | 1 << w)).bit_count() & 1 != y >> j & 1]
            if len(bad) <= d['max_faults_per_output_bit']:
                found[j] = (mask, bad)
        if len(found) == w:
            break
    C_check(len(found) == w, 'Robust binary calibration exhausted')
    masks = [found[j][0] for j in range(w)]
    results = []
    for y in d['capture']:
        rows = [(m & (1 << w) - 1, y >> j & 1 ^ m >> w & 1) for j, m in enumerate(masks)]
        bits = C_binary_solve(rows, w)
        C_check(bits is not None, 'Recovered binary map is not invertible')
        x = sum((bit << i for i, bit in enumerate(bits)))
        C_check(all(((m & (x | 1 << w)).bit_count() & 1 == y >> j & 1 for j, m in enumerate(masks))), 'Binary inverse replay failed')
        results.append(x)
    answer = ','.join((format(x, f'0{(w + 3) // 4}x') for x in results))
    return (answer, {'masks_including_constant': masks, 'faults_per_output_bit': [len(found[j][1]) for j in range(w)], 'consensus_trials': trial + 1})

def C_solve_affine_transport(obs):
    d = obs['card.json']
    found = []
    for a in range(1, 256, 2):
        counts = Counter(((y - a * x) % 256 for x, y in d['calibration']))
        for b, count in counts.items():
            if count == len(d['calibration']) - d['faults']:
                found.append((a, b))
    C_check(len(found) == 1, 'Affine arithmetic calibration ambiguous')
    a, b = found[0]
    inv = pow(a, -1, 256)
    prev = d['initial_feedback']
    out = bytearray()
    for y in obs['capture.bin']:
        out.append((y - b) * inv % 256 ^ prev)
        prev = y
    C_check(len(out) == d['size'], 'Affine stream length mismatch')
    C_check(hashlib.sha256(out).hexdigest() == d['archive_sha256'], 'Affine stream hash mismatch')
    return (bytes(out[256:304]).decode('ascii'), {'multiplier': a, 'bias': b, 'recovered_sha256': hashlib.sha256(out).hexdigest()})

def C_hamming74(nibble):
    """Seven canonical bits at positions 1..7; payload bits are MSB first."""
    b = [0] * 7
    for shift, pos in zip((3, 2, 1, 0), (3, 5, 6, 7)):
        b[pos - 1] = nibble >> shift & 1
    for parity in (1, 2, 4):
        b[parity - 1] = sum((b[i - 1] for i in range(1, 8) if i & parity)) & 1
    return b

def C_solve_sheared(obs):
    cal = obs['codebook-calibration.json']
    cap = obs['capture.json']
    training = [(C_hamming74(n), observed) for n, observed in cal['training']]
    perm, flips = ([], [])
    for j in range(7):
        options = sorted(((sum((x[k] ^ f != y[j] for x, y in training)), k, f) for k in range(7) for f in range(2)))
        C_check(options[0][0] < options[1][0], 'Ambiguous sheared lane')
        _, k, f = options[0]
        perm.append(k)
        flips.append(f)
    C_check(len(set(perm)) == 7, 'Sheared lanes not a permutation')
    C_check(all((sum((x[perm[j]] ^ flips[j] != y[j] for j in range(7))) <= 1 for x, y in training)), 'Sheared training has more than one error')
    tags = {entry['tag']: entry['actual_plane'] for entry in cal['plane_tags']}
    n = cap['word_count']
    C_check(len(cap['bits']) == 7 * n, 'Plane capture length mismatch')
    planes = [None] * 7
    for i, tag in enumerate(cap['planes']):
        planes[tags[tag]] = list(map(int, cap['bits'][i * n:(i + 1) * n]))
    nibbles = []
    corrections = 0
    for i in range(n):
        b = [0] * 7
        for j in range(7):
            b[perm[j]] = planes[j][i] ^ flips[j]
        syndrome = 0
        for j, bit in enumerate(b, 1):
            if bit:
                syndrome ^= j
        if syndrome:
            b[syndrome - 1] ^= 1
            corrections += 1
        nib = 0
        for pos in (3, 5, 6, 7):
            nib = nib * 2 + b[pos - 1]
        nibbles.append(nib)
    payload = bytes((nibbles[i] * 16 + nibbles[i + 1] for i in range(0, n, 2)))
    msg, crc = (payload[:-4], int.from_bytes(payload[-4:], 'big'))
    C_check(zlib.crc32(msg) == crc, 'Sheared codebook CRC mismatch')
    answer = msg.decode('ascii') + '|' + ','.join(map(str, perm)) + '|' + ''.join(map(str, flips))
    return (answer, {'exported_to_canonical': perm, 'polarity': flips, 'corrected_words': corrections, 'crc32': crc})

def C_solve_projection(d):
    import numpy as np
    from scipy.optimize import linprog
    w, h = (d['width'], d['height'])
    n = w * h
    rows = d['measurements']
    m = len(rows)
    M = np.array([r['mask'] for r in rows], dtype=np.int64)
    y = np.array([r['reading'] for r in rows], dtype=np.int64)
    E = np.zeros((h + w, n + m))
    for i in range(h):
        E[i, i * w:(i + 1) * w] = 1
    for j in range(w):
        E[h + j, j:n:w] = 1
    rhs = d['row_totals'] + d['column_totals']
    res = linprog(np.r_[np.zeros(n), np.ones(m)], A_ub=np.r_[np.c_[M, -np.eye(m)], np.c_[-M, -np.eye(m)]], b_ub=np.r_[y, -y], A_eq=E, b_eq=rhs, bounds=[(0, d['max_cell'])] * n + [(0, None)] * m, method='highs')
    C_check(res.success, 'Projection L1 reconstruction failed')
    x = np.rint(res.x[:n]).astype(np.int64)
    C_check(np.all((x >= 0) & (x <= d['max_cell'])), 'Grid outside bounds')
    C_check(np.array_equal(E[:, :n] @ x, rhs), 'Grid totals mismatch')
    bad = sorted((r['id'] for r, pred in zip(rows, M @ x) if pred != r['reading']))
    C_check(len(bad) == d['faults'], 'Grid does not satisfy required projection count')
    return (''.join(map(str, x.tolist())) + '|' + ','.join(bad), {'grid': x.reshape(h, w).tolist(), 'bad_ids': bad, 'l1_residual': float(res.fun)})

def C_solve_exponent(d):
    p = d['p']
    calibration = d['calibration']
    logs = {}
    bases = set((x for x, y in calibration))
    for base in bases:
        table = {}
        x = 1
        for e in range(p - 1):
            table[x] = e
            x = x * base % p
        C_check(len(table) == p - 1, 'Calibration base not a generator')
        logs[base] = table
    exponents = [logs[base][y] for base, y in calibration]
    C_check(all((e & 1 for e in exponents)), 'Even channel exponent')
    inv = [pow(e, -1, p - 1) for e in exponents]
    vals = [pow(y, inv[i % len(inv)], p) for i, y in enumerate(d['target'])]
    C_check(all((v < 128 for v in vals)), 'Exponent inverse not ASCII')
    raw = bytes(vals)
    C_check(hashlib.sha256(raw).hexdigest() == d['answer_sha256'], 'Exponent answer hash')
    return (raw.decode('ascii'), {'exponents': exponents})

def C_solve_bitbus(d):
    probes = d['probes']
    perm, flips = ([], [])
    for j in range(32):
        options = sorted(((sum((x >> k & 1 ^ f != y >> j & 1 for x, y in probes)), k, f) for k in range(32) for f in range(2)))
        C_check(options[0][0] < options[1][0], 'Ambiguous 32-bit bus lane')
        _, k, f = options[0]
        perm.append(k)
        flips.append(f)
    C_check(len(set(perm)) == 32, 'Bus mapping is not a permutation')
    errors = [(sum(((x >> perm[j] & 1 ^ flips[j]) << j for j in range(32))) ^ y).bit_count() for x, y in probes]
    C_check(sum(errors) == 9 and max(errors) <= 1, 'Bus probe error bound')
    raw = b''.join((sum(((y >> j & 1 ^ flips[j]) << perm[j] for j in range(32))).to_bytes(4, 'little') for y in d['target']))
    C_check(hashlib.sha256(raw).hexdigest() == d['answer_sha256'], 'Bus answer hash')
    return (raw.decode('ascii'), {'physical_to_logical': perm, 'xor_mask': sum((f << j for j, f in enumerate(flips)))})

def C_solve_textile(obs):
    card = obs['archive-card.json']
    cal = obs['codec-calibration.json']
    initial = [None] * len(cal['possible_characters'])
    for w in cal['witnesses']:
        v, count = Counter(w['observations']).most_common(1)[0]
        C_check(count >= 3, 'MTF witness lacks majority')
        initial[w['index']] = v
    C_check(set(initial) == set(cal['possible_characters']), 'MTF table is not a permutation')
    valid = {}
    rejected = 0
    for name, raw in obs.items():
        if not isinstance(raw, bytes):
            continue
        try:
            C_check(len(raw) >= 7 and (len(raw) - 7) % 2 == 0, 'Bad textile header/stream')
            crc, size, parent = struct.unpack('>IHB', raw[:7])
            C_check(size == 69, 'Unexpected textile block size')
            indices = []
            for i in range(7, len(raw), 2):
                count, index = raw[i:i + 2]
                C_check(count > 0 and index < len(initial), 'Bad MTF run')
                indices.extend([index] * count)
                C_check(len(indices) <= size, 'Run exceeds textile size')
            C_check(len(indices) == size, 'Truncated textile runs')
            table = initial[:]
            last = []
            for index in indices:
                c = table.pop(index)
                table.insert(0, c)
                last.append(c)
            rotations = [b''] * size
            for _ in range(size):
                rotations = sorted((bytes([last[i]]) + rotations[i] for i in range(size)))
            matches = []
            for primary, plain in enumerate(rotations):
                if zlib.crc32(plain) == crc and plain[:2].isdigit() and (plain[2:3] == b'|'):
                    chunk = int(plain[:2])
                    if 0 <= chunk < card['parts']:
                        matches.append((chunk, plain, primary))
            C_check(len(matches) == 1, 'No unique CRC-valid primary row')
            chunk, plain, primary = matches[0]
            key = (chunk, parent, crc, plain)
            valid.setdefault(key, {'chunk': chunk, 'parent': parent, 'crc32': crc, 'plaintext': plain, 'primary': primary, 'sources': []})['sources'].append(name)
        except (ValueError, IndexError, struct.error):
            rejected += 1
    choices = {}
    for entry in valid.values():
        choices.setdefault(entry['chunk'], []).append(entry)
    solutions = []

    def visit(i, parent, chain):
        if i == card['parts']:
            if chain[-1]['crc32'] != card['terminal_crc32']:
                return
            raw = b''.join((v['plaintext'][3:] for v in chain))
            if hashlib.sha256(raw).hexdigest() == card['archive_sha256']:
                solutions.append((raw, chain[:]))
            return
        for entry in choices.get(i, []):
            if entry['parent'] == parent:
                visit(i + 1, entry['crc32'] & 255, chain + [entry])
    visit(0, 0, [])
    C_check(len(solutions) == 1, 'Textile chain does not uniquely match archive hash')
    raw, chain = solutions[0]
    return (raw.decode('ascii'), {'initial_mtf': initial, 'valid_distinct_blocks': len(valid), 'rejected_fragments': rejected, 'chain': [{k: v for k, v in e.items() if k != 'plaintext'} for e in chain]})

def C_solve_echoes(obs):
    card = obs['directory-card.json']
    valid = {}
    rejected = 0
    for name, raw in obs.items():
        if not isinstance(raw, bytes):
            continue
        accepted = False
        for revision in ('A', 'B'):
            try:
                C_check(len(raw) >= 8, 'Short echo fragment')
                if revision == 'A':
                    parent, ordinal, size, crc = struct.unpack('<BBHI', raw[:8])
                else:
                    crc, ordinal, parent, size = struct.unpack('>IBBH', raw[:8])
                C_check(size == len(raw) - 8 and size % 2 == 0 and (ordinal < 8), 'Echo header mismatch')
                whiten = (parent ^ ordinal * 29) & 255
                payload = bytes((x ^ whiten for x in raw[8:]))
                delta = bytearray()
                for i in range(0, len(payload), 2):
                    a, b = payload[i:i + 2]
                    count, value = (a, b) if revision == 'A' else (b, a)
                    C_check(count > 0, 'Zero echo run')
                    delta.extend([value] * count)
                    C_check(len(delta) <= 65536, 'Echo expansion limit')
                prev = 0
                plain = bytearray()
                for d in delta:
                    prev ^= d
                    plain.append(prev)
                plain = bytes(plain)
                C_check(zlib.crc32(plain) == crc, 'Echo plaintext CRC mismatch')
                key = (ordinal, parent, crc, plain)
                valid.setdefault(key, {'ordinal': ordinal, 'parent': parent, 'crc32': crc, 'plaintext': plain, 'revision': revision, 'sources': []})['sources'].append(name)
                accepted = True
            except (ValueError, IndexError, struct.error):
                continue
        if not accepted:
            rejected += 1
    entries = list(valid.values())
    choices = {}
    for i, e in enumerate(entries):
        choices.setdefault((e['ordinal'], e['parent']), []).append(i)
    solutions = []

    def visit(depth, parent, chain, used):
        if depth == card['blocks']:
            if entries[chain[-1]]['crc32'] != card['terminal_crc32']:
                return
            raw = b''.join((entries[i]['plaintext'] for i in chain))
            if hashlib.sha256(raw).hexdigest() == card['archive_sha256']:
                solutions.append((raw, chain[:]))
            return
        for i in choices.get((depth % 8, parent), []):
            if i not in used:
                visit(depth + 1, entries[i]['crc32'] & 255, chain + [i], used | {i})
    visit(0, 0, [], set())
    C_check(len(solutions) == 1, 'Echo chain does not uniquely match archive hash')
    raw, chain = solutions[0]
    return (raw.decode('ascii'), {'valid_distinct_blocks': len(entries), 'rejected_fragments': rejected, 'chain': [{k: v for k, v in entries[i].items() if k != 'plaintext'} for i in chain]})

def C_solve_latent(d):
    states = d['states']
    dp = {d['start']: (0, '')}
    for o in d['observations']:
        dp = {j: min(((cost + d['transition_cost'][i][j] + d['emission_cost'][j][o], path + states[j]) for i, (cost, path) in dp.items())) for j in range(len(states))}
    cost, path = dp[d['terminal']]
    return (f'{cost}|{path}', {'cost': cost, 'path_length': len(path)})

def C_solve_column(d):
    blocks = []
    for plain, cipher in d['probes']:
        C_check(len(plain) == len(cipher) and len(plain) % 7 == 0, 'Bad column calibration')
        blocks.extend(((plain[i:i + 7], cipher[i:i + 7]) for i in range(0, len(plain), 7)))
    perm = []
    substitution = {}
    for j in range(7):
        options = []
        for k in range(7):
            mapping = {}
            valid = True
            for x, y in blocks:
                if x[k] in mapping and mapping[x[k]] != y[j]:
                    valid = False
                    break
                mapping[x[k]] = y[j]
            if valid and len(set(mapping.values())) == len(mapping):
                options.append((k, mapping))
        C_check(len(options) == 1, 'Column position is ambiguous')
        k, mapping = options[0]
        perm.append(k)
        for a, b in mapping.items():
            C_check(a not in substitution or substitution[a] == b, 'Inconsistent substitution')
            substitution[a] = b
    C_check(len(set(perm)) == 7, 'Column mapping not a permutation')
    C_check(set(substitution) == set(d['alphabet']) and set(substitution.values()) == set(d['alphabet']), 'Incomplete substitution')
    inverse = {v: k for k, v in substitution.items()}
    out = ''
    C_check(len(d['target']) % 7 == 0, 'Truncated target block')
    for i in range(0, len(d['target']), 7):
        block = [''] * 7
        for j, c in enumerate(d['target'][i:i + 7]):
            block[perm[j]] = inverse[c]
        out += ''.join(block)
    out = out[:d['length']]
    C_check(hashlib.sha256(out.encode()).hexdigest() == d['answer_sha256'], 'Column hash mismatch')
    return (out, {'exported_to_input': perm, 'substitution': substitution})

def C_solve_prism(obs):
    d = obs['calibration.json']
    cap = obs['capture.json']
    p = d['modulus']
    permutations = []
    for row in d['channel_labels']:
        if len(set(row['canonical'])) == 6 and set(row['exported']) == set(row['canonical']):
            permutations.append(tuple((row['canonical'].index(v) for v in row['exported'])))
    perm, count = Counter(permutations).most_common(1)[0]
    C_check(count == len(d['channel_labels']) - d['label_faults'], 'Prism label calibration')

    def canonical(exported):
        y = [0] * 6
        for j, k in enumerate(perm):
            y[k] = exported[j]
        return y
    rows = d['samples']
    X = [r['stimulus'] + [1] for r in rows]
    Y = [canonical(r['exported']) for r in rows]
    rng = random.Random(42593)
    solution = None
    for trial in range(5000):
        ix = rng.sample(range(len(rows)), 7)
        try:
            matrix = [C_solve_mod([X[i] for i in ix], [Y[i][j] for i in ix], p) for j in range(6)]
        except ValueError:
            continue
        bad = sorted((rows[i]['id'] for i in range(len(rows)) if any((sum((a * b for a, b in zip(m, X[i]))) % p != Y[i][j] for j, m in enumerate(matrix)))))
        if len(bad) == d['sample_faults']:
            solution = (matrix, bad)
            break
    C_check(solution is not None, 'Prism robust calibration exhausted')
    matrix, bad = solution
    A = [row[:6] for row in matrix]
    bias = [row[6] for row in matrix]
    prev = cap['initial_feedback']
    output = []
    for exported in cap['blocks']:
        y = canonical(exported)
        stim = C_solve_mod(A, [(v - b) % p for v, b in zip(y, bias)], p)
        output.extend(((v - old) % p for v, old in zip(stim, prev)))
        prev = y
    message = ''.join((cap['alphabet'][i] for i in output))
    C_check(zlib.crc32(message.encode()) == cap['crc32'], 'Prism message CRC')
    return (message + '|' + ','.join(bad), {'exported_to_canonical': list(perm), 'affine_rows_with_bias': matrix, 'bad_ids': bad, 'crc32': cap['crc32']})

def C_solve_phase_mesh(d):
    p = d['modulus']
    nodes = d['nodes']
    anchor, phase0 = d['anchor']
    delta = {}
    for r in d['readings']:
        delta[r['a'], r['b']] = r['delta']
        delta[r['b'], r['a']] = -r['delta'] % p
    phases = {anchor: phase0}
    margins = {}
    for node in nodes:
        if node == anchor:
            continue
        votes = [(phase0 + delta[anchor, k] + delta[k, node]) % p for k in nodes if k not in (anchor, node)]
        ranked = Counter(votes).most_common()
        C_check(ranked[0][1] > ranked[1][1], 'Phase vote tied')
        phases[node] = ranked[0][0]
        margins[node] = ranked[0][1]
    bad = sorted((r['id'] for r in d['readings'] if (phases[r['b']] - phases[r['a']]) % p != r['delta']))
    C_check(len(bad) == d['faults'], 'Phase mesh discrepancy count mismatch')
    return (','.join((str(phases[n]) for n in nodes)) + '|' + ','.join(bad), {'phases': phases, 'bad_ids': bad, 'winning_two_hop_vote_counts': margins})

def C_solve_carry(d):
    p = d['p']
    A, b = ([], [])
    for msg, cipher in d['probes']:
        mult, known = (1, 0)
        for x, y in zip(msg, cipher):
            A.append([x, 1, mult])
            b.append((y - known) % p)
            known = (3 * known + 5 * x + y) % p
            mult = mult * 3 % p
    gain, bias, initial = C_solve_mod(A, b, p)
    C_check(gain != 0, 'Carry gain is zero')
    state = initial
    out = []
    inv = pow(gain, -1, p)
    for y in d['target']:
        x = (y - bias - state) * inv % p
        C_check(x < 128, 'Carry inverse not ASCII')
        out.append(x)
        state = (3 * state + 5 * x + y) % p
    raw = bytes(out)
    C_check(hashlib.sha256(raw).hexdigest() == d['answer_sha256'], 'Carry answer hash')
    return (raw.decode('ascii'), {'gain': gain, 'bias': bias, 'initial_state': initial})

def C_berlekamp_welch(rows, p, k, errors):
    nq = k + errors
    A, b = ([], [])
    for x, y in rows:
        A.append([pow(x, j, p) for j in range(nq)] + [-y * pow(x, j, p) % p for j in range(errors)])
        b.append(y * pow(x, errors, p) % p)
    solution = C_solve_mod(A, b, p)
    E = solution[nq:] + [1]
    coeff, rem = C_poly_div(solution[:nq], E, p)
    C_check(not any(rem), 'BW nonzero polynomial remainder')
    coeff += [0] * (k - len(coeff))
    C_check(len(coeff) == k, 'BW degree mismatch')
    bad = [x for x, y in rows if C_poly_eval(coeff, x, p) != y]
    C_check(len(bad) <= errors, 'BW discrepancy bound')
    return (coeff, bad)

def C_poly_mul(a, b, p):
    out = [0] * (len(a) + len(b) - 1)
    for i, x in enumerate(a):
        for j, y in enumerate(b):
            out[i + j] = (out[i + j] + x * y) % p
    return out

def C_solve_mirrors(obs):
    bench = obs['bench.json']
    d = obs['mirrors.json']
    primes = []
    lo, hi = bench['prime_interval']
    for p in range(lo, hi + 1):
        if p < 2 or any((p % v == 0 for v in range(2, int(p ** 0.5) + 1))):
            continue
        bad = sum(((a * b + c) % p != y for a, b, c, y in bench['register_tests']))
        if bad == bench['register_faults']:
            primes.append(p)
    C_check(len(primes) == 1, 'Bench modulus is ambiguous')
    p = primes[0]
    affine = set()
    for (x1, y1), (x2, y2) in itertools.combinations(bench['tag_calibration'], 2):
        if (x2 - x1) % p == 0:
            continue
        gain = (y2 - y1) * pow((x2 - x1) % p, -1, p) % p
        if not gain:
            continue
        bias = (y1 - gain * x1) % p
        bad = sum(((gain * x + bias) % p != y for x, y in bench['tag_calibration']))
        if bad == bench['tag_faults']:
            affine.add((gain, bias))
    C_check(len(affine) == 1, 'Mirror tag calibration ambiguous')
    gain, bias = next(iter(affine))
    inv = pow(gain, -1, p)
    rows = [((r['tag'] - bias) * inv % p, r['pair']) for r in d['rows']]
    degree = d['degree']
    S, bads = C_berlekamp_welch([(x, sum(pair) % p) for x, pair in rows], p, degree + 1, d['corrupted_pairs'])
    P, badp = C_berlekamp_welch([(x, pair[0] * pair[1] % p) for x, pair in rows], p, 2 * degree + 1, d['corrupted_pairs'])
    C_check(set(bads) == set(badp), 'Sum/product error locations disagree')
    square = C_poly_mul(S, S, p)
    square += [0] * (len(P) - len(square))
    D = [(a - 4 * b) % p for a, b in zip(square, P)]
    roots = [v for v in range(p) if v * v % p == D[-1]]
    C_check(roots and roots[0] != 0, 'No nonzero leading square root')
    R = [0] * (degree + 1)
    R[-1] = roots[0]
    inverse = pow(2 * R[-1], -1, p)
    for k in range(degree - 1, -1, -1):
        known = sum((R[i] * R[j] for i in range(k + 1, degree + 1) for j in range(k + 1, degree + 1) if i + j == degree + k))
        R[k] = (D[degree + k] - known) * inverse % p
    C_check(C_poly_mul(R, R, p) == D, 'Discriminant is not the recovered polynomial square')
    inv2 = pow(2, -1, p)
    f = [(a + b) * inv2 % p for a, b in zip(S, R)]
    g = [(a - b) * inv2 % p for a, b in zip(S, R)]
    f, g = sorted((f, g))
    bad = sorted((x for x, pair in rows if sorted([C_poly_eval(f, x, p), C_poly_eval(g, x, p)]) != sorted(pair)))
    C_check(len(bad) == d['corrupted_pairs'], 'Mirror bad pair count')
    answer = f'{p},{gain},{bias}|' + '|'.join((','.join(map(str, v)) for v in (f, g, bad)))
    return (answer, {'prime': p, 'gain': gain, 'bias': bias, 'polynomials': [f, g], 'bad_points': bad})

def C_solve_telegraph(d):
    n = len(d['transmitted_bits'])
    lanes = d['lanes']
    sizes = [(n + lanes - 1 - j) // lanes for j in range(lanes)]
    starts = [sum(sizes[:j]) for j in range(lanes)]
    rawbits = ''.join((d['transmitted_bits'][starts[i % lanes] + i // lanes] for i in range(n)))
    damaged = int(rawbits, 2)
    transmitted_to_raw = {}
    for i in range(n):
        transmitted_to_raw[starts[i % lanes] + i // lanes] = i
    burst_options = []
    for lo, hi in d['burst_windows']:
        options = []
        for length in d['burst_lengths']:
            for start in range(lo, hi - length + 1):
                mask = sum((1 << n - 1 - transmitted_to_raw[t] for t in range(start, start + length)))
                options.append((start, length, mask))
        burst_options.append(options)
    unknown = sorted((c for c, v in d['partial_lengths'].items() if v is None))
    solutions = []
    for permutation in sorted(set(itertools.permutations(d['erased_length_multiset']))):
        lengths = dict(d['partial_lengths'])
        lengths.update(zip(unknown, permutation))
        maxlen = max(lengths.values())
        lookup = [None] * (1 << maxlen)
        code, old = (0, 0)
        valid = True
        for char, length in sorted(lengths.items(), key=lambda item: (item[1], item[0])):
            code <<= length - old
            if code >= 1 << length:
                valid = False
                break
            prefix = code << maxlen - length
            for suffix in range(1 << maxlen - length):
                lookup[prefix | suffix] = (ord(char), length)
            code += 1
            old = length
        if not valid:
            continue
        for b0, b1 in itertools.product(*burst_options):
            value = damaged ^ b0[2] ^ b1[2]
            remaining = n
            out = bytearray()
            while remaining and len(out) < d['plaintext_length']:
                index = value >> remaining - maxlen & (1 << maxlen) - 1 if remaining >= maxlen else (value & (1 << remaining) - 1) << maxlen - remaining
                entry = lookup[index]
                if entry is None or entry[1] > remaining:
                    break
                char, length = entry
                out.append(char)
                remaining -= length
            if remaining or len(out) != d['plaintext_length'] or zlib.crc32(out) != d['crc32']:
                continue
            answer = out.decode('ascii') + '|' + ','.join((f'{b[0]}:{b[1]}' for b in (b0, b1)))
            answer += '|' + ','.join((f'{c}:{lengths[c]}' for c in unknown))
            solutions.append((answer, {'burst_positions': [list(b0[:2]), list(b1[:2])], 'missing_lengths': {c: lengths[c] for c in unknown}, 'crc32': d['crc32'], 'plaintext': out.decode('ascii')}))
    C_check(len(solutions) == 1, 'Telegraph repair did not yield one CRC-valid result')
    return solutions[0]

def C_solve_residues(obs):
    captures = obs['captures.json']
    cal = obs['channel-calibration.json']
    models = {}
    for channel in cal['channels']:
        p = channel['modulus']
        vectors = channel['test_vectors']
        candidates = set()
        for (x1, y1), (x2, y2) in itertools.combinations(vectors, 2):
            if (x2 - x1) % p == 0:
                continue
            a = (y2 - y1) * pow((x2 - x1) % p, -1, p) % p
            if not a:
                continue
            b = (y1 - a * x1) % p
            if sum(((a * x + b) % p != y for x, y in vectors)) == cal['faults_per_channel']:
                candidates.add((a, b))
        C_check(len(candidates) == 1, 'Residue channel calibration ambiguous')
        a, b = next(iter(candidates))
        models[channel['channel']] = (p, a, b)
    rows = []
    for r in captures['records']:
        p, a, b = models[r['channel']]
        rows.append((r['channel'], p, (r['captured'] - b) * pow(a, -1, p) % p))
    M = 1
    for _, p, _ in rows:
        M *= p
    R = sum((residue * (M // p) * pow(M // p, -1, p) for _, p, residue in rows)) % M
    limit = 1 << captures['bit_limit']
    width = (captures['bit_limit'] + 7) // 8
    solutions = {}
    for erased in itertools.combinations(range(len(rows)), captures['faults']):
        removed = 1
        for i in erased:
            removed *= rows[i][1]
        x = R % (M // removed)
        if x >= limit:
            continue
        if hashlib.sha256(x.to_bytes(width, 'big')).hexdigest() != captures['sha256']:
            continue
        bad = sorted((name for name, p, r in rows if x % p != r))
        if len(bad) == captures['faults']:
            solutions[x] = bad
    C_check(len(solutions) == 1, 'Residue CRT recovery is not unique')
    x, bad = next(iter(solutions.items()))
    return (str(x) + '|' + ','.join(bad), {'integer': x, 'bad_channels': bad, 'channel_models': {name: {'modulus': p, 'gain': a, 'bias': b} for name, (p, a, b) in models.items()}})

def C_solve_circular(d):
    p = d['p']
    n = len(d['probes'][0][0])
    A, b = ([], [])
    for x, y in d['probes']:
        for i in range(n):
            A.append([x[(i - j) % n] for j in range(n)])
            b.append(y[i])
    kernel = C_solve_mod(A, b, p)
    matrix = [[kernel[(i - j) % n] for j in range(n)] for i in range(n)]
    out = bytearray()
    for y in d['target']:
        vals = C_solve_mod(matrix, y, p)
        C_check(all((v < 256 for v in vals)), 'Circular inverse has non-byte values')
        out.extend(vals)
    raw = bytes(out).rstrip(b'\x00')
    C_check(hashlib.sha256(raw).hexdigest() == d['answer_sha256'], 'Circular answer hash')
    return (raw.decode('ascii'), {'kernel': kernel})

def C_solve_syntax(d):
    terms = d['terminals']
    n = len(terms)
    dp = {}
    for i, t in enumerate(terms):
        for s in d['symbols']:
            dp[i, i + 1, s] = (d['leaf_costs'][s][t], f'{s}({t})')
    rules = {}
    for parent, left, right, cost in d['rules']:
        rules.setdefault(parent, []).append((left, right, cost))
    for length in range(2, n + 1):
        for i in range(n - length + 1):
            j = i + length
            for s in d['symbols']:
                choices = []
                for split in range(i + 1, j):
                    for left, right, cost in rules.get(s, []):
                        if (i, split, left) not in dp or (split, j, right) not in dp:
                            continue
                        lc, lt = dp[i, split, left]
                        rc, rt = dp[split, j, right]
                        choices.append((cost + lc + rc, f'{s}({lt},{rt})'))
                if choices:
                    dp[i, j, s] = min(choices)
    cost, tree = dp[0, n, d['root']]
    return (f'{cost}|{tree}', {'cost': cost, 'tree': tree})

def C_solve_unwritten(d):
    n = d['width'] ** 2
    rows = [(1 << int(i), bit) for i, bit in d['known'].items()]
    for r in d['parities']:
        mask = 0
        for i in r['cells']:
            mask ^= 1 << i
        rows.append((mask, r['parity']))
    bits = C_binary_solve(rows, n)
    C_check(bits is not None, 'Missing image cells not uniquely recoverable')
    packed = sum((v << j for j, v in enumerate(bits)))
    C_check(all(((packed & mask).bit_count() % 2 == b for mask, b in rows)), 'Image parity replay failed')
    answer = ''.join(map(str, bits))
    C_check(zlib.crc32(answer.encode()) == d['checksum'], 'Image CRC mismatch')
    return (answer, {'missing_cells': n - len(d['known']), 'crc32': d['checksum']})

def C_solve_triangular(d):
    w = d['width']
    probes = d['probes']
    model = []
    for i in range(w):
        lower = (1 << i) - 1
        pairs = [None] if i < 2 else list(itertools.combinations(range(i), 2))
        candidates = []
        for pair in pairs:
            equations = []
            for x, y in probes:
                rhs = (x ^ y) >> i & 1
                if pair is not None:
                    rhs ^= x >> pair[0] & x >> pair[1] & 1
                equations.append((x & lower | 1 << i, rhs))
            sol = C_binary_solve(equations, i + 1)
            if sol is not None:
                mask = sum((v << j for j, v in enumerate(sol)))
                candidates.append((mask, pair))
        C_check(len(candidates) == 1, 'Triangular bit model ambiguous')
        model.append(candidates[0])
    out = bytearray()
    for y in d['target']:
        x = 0
        for i, (mask, pair) in enumerate(model):
            bit = y >> i & 1 ^ (mask & (x | 1 << i)).bit_count() & 1
            if pair is not None:
                bit ^= x >> pair[0] & x >> pair[1] & 1
            x |= bit << i
        out.extend(x.to_bytes((w + 7) // 8, 'little'))
    raw = bytes(out).rstrip(b'\x00')
    C_check(hashlib.sha256(raw).hexdigest() == d['answer_sha256'], 'Triangular answer hash')
    return (raw.decode('ascii'), {'bit_models': [{'mask_with_constant': m, 'quadratic_pair': pair} for m, pair in model]})

def C_edit_distance(a, b):
    prev = list(range(len(b) + 1))
    for i, x in enumerate(a, 1):
        cur = [i]
        for j, y in enumerate(b, 1):
            cur.append(min(prev[j] + 1, cur[j - 1] + 1, prev[j - 1] + (x != y)))
        prev = cur
    return prev[-1]

def C_solve_scarred(d):
    alphabet = d['alphabet'].encode('ascii')
    length = d['original_length']
    originals = {}
    evidence = []
    for record in d['records']:
        longer = [s for s in record['copies'] if len(s) == length + 1]
        C_check(longer, 'No insertion-damaged witness available')
        witness = longer[0].encode('ascii')
        candidates = set()
        for deleted in range(len(witness)):
            base = witness[:deleted] + witness[deleted + 1:]
            if zlib.crc32(base) == record['crc32']:
                candidates.add(base)
            for pos in range(length):
                for char in alphabet:
                    if char == base[pos]:
                        continue
                    candidate = base[:pos] + bytes([char]) + base[pos + 1:]
                    if zlib.crc32(candidate) == record['crc32']:
                        candidates.add(candidate)
        good = []
        for raw in candidates:
            message = raw.decode('ascii')
            distances = [C_edit_distance(message, s) for s in record['copies']]
            if max(distances) <= 2:
                good.append((message, distances))
        C_check(len(good) == 1, 'Scarred inscription not uniquely recovered')
        message, distances = good[0]
        originals[record['index']] = message
        evidence.append({'index': record['index'], 'plaintext': message, 'edit_distances': distances, 'crc32': record['crc32']})
    return (''.join((originals[i] for i in sorted(originals))), {'inscriptions': sorted(evidence, key=lambda e: e['index'])})

def C_solve_stripes(obs):
    card = obs['rack-card.json']
    tagbytes = card['classification_tag_bytes']
    columns = card['value_columns']
    groups = {}
    for name, raw in obs.items():
        if not isinstance(raw, bytes):
            continue
        C_check(len(raw) == tagbytes + 1 + 2 * columns, 'Bad shard length')
        tag = raw[:tagbytes].decode('ascii')
        x = raw[tagbytes]
        values = struct.unpack('>' + str(columns) + 'H', raw[tagbytes + 1:])
        groups.setdefault(tag, []).append((name, x, values))
    chunks = {}
    bad_names = []
    evidence = []
    for tag, rows in groups.items():
        coeffs = []
        common_bad = None
        for col in range(columns):
            coeff, bad = C_berlekamp_welch([(x, values[col]) for name, x, values in rows], card['field'], card['degree'] + 1, card['corrupt_per_group'])
            if common_bad is None:
                common_bad = set(bad)
            C_check(set(bad) == common_bad, 'Shard error locations differ by column')
            C_check(all((v < 256 for v in coeff)), 'Non-byte shard coefficient')
            coeffs.append(coeff)
        frame = bytes((coeffs[col][row] for row in range(card['degree'] + 1) for col in range(columns)))
        index, length = frame[:2]
        end = 2 + length
        C_check(end + 4 <= len(frame), 'Stripe frame length overflow')
        crc = int.from_bytes(frame[end:end + 4], 'big')
        C_check(zlib.crc32(frame[:end]) == crc, 'Stripe frame CRC mismatch')
        C_check(not any(frame[end + 4:]), 'Stripe frame has nonzero padding')
        C_check(index not in chunks, 'Duplicate logical stripe index')
        chunks[index] = frame[2:end].decode('ascii')
        bad_here = [Path(name).stem for name, x, values in rows if x in common_bad]
        bad_names.extend(bad_here)
        evidence.append({'tag': tag, 'logical_index': index, 'text_length': length, 'bad_coordinates': sorted(common_bad), 'bad_shard_ids': sorted(bad_here), 'crc32': crc})
    C_check(sorted(chunks) == list(range(len(chunks))), 'Logical stripe index gap')
    answer = ''.join((chunks[i] for i in sorted(chunks))) + '|' + ','.join(sorted(bad_names))
    return (answer, {'groups': sorted(evidence, key=lambda e: e['logical_index']), 'bad_shard_ids': sorted(bad_names)})

def C_solve_alignment(d):
    a, b = (d['first'], d['second'])
    dp = {(len(a), len(b)): (0, '')}
    for i in range(len(a), -1, -1):
        for j in range(len(b), -1, -1):
            if i == len(a) and j == len(b):
                continue
            options = []
            if i < len(a):
                c, s = dp[i + 1, j]
                options.append((c + d['deletion'][a[i]], 'D' + s))
            if j < len(b):
                c, s = dp[i, j + 1]
                options.append((c + d['insertion'][b[j]], 'I' + s))
            if i < len(a) and j < len(b):
                c, s = dp[i + 1, j + 1]
                options.append((c + d['substitution'][a[i]][b[j]], 'M' + s))
            dp[i, j] = min(options)
    cost, path = dp[0, 0]
    return (f'{cost}|{path}', {'cost': cost, 'operations': path})

def C_split_symmetric_polynomials(S, P, p, degree):
    square = C_poly_mul(S, S, p)
    square += [0] * (len(P) - len(square))
    D = [(a - 4 * b) % p for a, b in zip(square, P)]
    leading = next((v for v in range(1, p) if v * v % p == D[-1]), None)
    C_check(leading is not None, 'Polynomial discriminant has no leading square root')
    R = [0] * (degree + 1)
    R[-1] = leading
    inv = pow(2 * leading, -1, p)
    for k in range(degree - 1, -1, -1):
        known = sum((R[i] * R[j] for i in range(k + 1, degree + 1) for j in range(k + 1, degree + 1) if i + j == degree + k))
        R[k] = (D[degree + k] - known) * inv % p
    C_check(C_poly_mul(R, R, p) == D, 'Polynomial square root replay failed')
    inv2 = pow(2, -1, p)
    return sorted(([(a + b) * inv2 % p for a, b in zip(S, R)], [(a - b) * inv2 % p for a, b in zip(S, R)]))

def C_solve_twins(d):
    p, degree = (d['modulus'], d['degree_each'])
    rows = [(r['x'], r['unordered_pair']) for r in d['rows'] if r['unordered_pair'] is not None]
    C_check(len(d['rows']) - len(rows) == d['erasures'], 'Twin erasure count mismatch')
    S, bads = C_berlekamp_welch([(x, sum(pair) % p) for x, pair in rows], p, degree + 1, d['bad_pairs'])
    P, badp = C_berlekamp_welch([(x, pair[0] * pair[1] % p) for x, pair in rows], p, 2 * degree + 1, d['bad_pairs'])
    C_check(set(bads) == set(badp), 'Twin symmetric errors disagree')
    f, g = C_split_symmetric_polynomials(S, P, p, degree)
    bad = sorted((x for x, pair in rows if sorted([C_poly_eval(f, x, p), C_poly_eval(g, x, p)]) != sorted(pair)))
    C_check(len(bad) == d['bad_pairs'], 'Twin corrupted pair count')
    answer = '|'.join((','.join(map(str, v)) for v in (f, g, bad)))
    return (answer, {'polynomials': [f, g], 'bad_points': bad})

def C_solve_fractional(d):
    from bisect import bisect_right
    weights = d['weights']
    cumulative = [0]
    for w in weights:
        C_check(w > 0, 'Nonpositive arithmetic-coding weight')
        cumulative.append(cumulative[-1] + w)
    total = cumulative[-1]
    num = int(d['tag_hex'], 16)
    den = 1 << d['denominator_power']
    out = ''
    for _ in range(d['length']):
        scaled = num * total
        index = bisect_right(cumulative, scaled // den) - 1
        C_check(0 <= index < len(weights), 'Arithmetic tag outside interval')
        out += d['alphabet'][index]
        num = scaled - cumulative[index] * den
        den *= weights[index]
    C_check(0 < num < den, 'Arithmetic tag not strictly inside final interval')
    C_check(zlib.crc32(out.encode()) == d['crc32'], 'Fractional press CRC')
    return (out, {'length': len(out), 'crc32': d['crc32']})

def C_solve_resonance(obs):
    import numpy as np
    d = obs['impulse-calibration.json']
    cap = obs['shuffled-ring.json']
    trials = d['trials']
    k = d['kernel_length']
    X = np.array([x[1:] + [1] for x, y in trials], dtype=np.int64)
    y = np.array([out - x[0] for x, out in trials], dtype=np.int64)
    rng = random.Random(61719)
    model = None
    for trial in range(5000):
        ix = rng.sample(range(len(trials)), k)
        try:
            v = np.linalg.solve(X[ix].astype(float), y[ix])
        except np.linalg.LinAlgError:
            continue
        if not np.all(np.isfinite(v)):
            continue
        c = np.rint(v).astype(np.int64)
        if np.max(np.abs(v - c)) > 1e-06:
            continue
        lo, hi = d['coefficient_range']
        blo, bhi = d['bias_range']
        if not all((lo <= a <= hi for a in c[:-1])) or not blo <= c[-1] <= bhi:
            continue
        bad = np.flatnonzero(X @ c != y).tolist()
        if len(bad) == d['faults']:
            model = ([1] + c[:-1].tolist(), int(c[-1]), bad)
            break
    C_check(model is not None, 'Resonance kernel robust fitting exhausted')
    coeff, bias, bad = model
    solutions = []
    samples = cap['samples']
    for start in range(len(samples)):
        history = cap['history_oldest_first'][:]
        out = []
        for y in samples[start:] + samples[:start]:
            x = y - bias - sum((coeff[j] * history[-j] for j in range(1, k)))
            if not 0 <= x < 128:
                break
            history.append(x)
            out.append(x)
        if len(out) == len(samples) and zlib.crc32(bytes(out)) == cap['message_crc32']:
            solutions.append((bytes(out).decode('ascii'), start))
    C_check(len(solutions) == 1, 'Resonance rotation is not uniquely CRC-valid')
    msg, start = solutions[0]
    answer = msg + '|' + ','.join(map(str, coeff + [bias]))
    return (answer, {'kernel_newest_first': coeff, 'bias': bias, 'bad_trial_indices': bad, 'chronological_rotation_start': start, 'crc32': cap['message_crc32']})

def C_solve_recurrence(d):
    p, n = (d['modulus'], d['order'])
    traces = d['traces']
    rng = random.Random(61954)
    model = None
    for trial in range(5000):
        subset = rng.sample(traces, n)
        try:
            coeff = C_solve_mod([row[:n][::-1] for row in subset], [row[n] for row in subset], p)
        except ValueError:
            continue
        errors = []
        valid = True
        for trace in traces:
            rebuilt = trace[:n]
            bad = []
            for i in range(n, len(trace)):
                value = sum((a * x for a, x in zip(coeff, rebuilt[-n:][::-1]))) % p
                if value != trace[i]:
                    bad.append(i)
                rebuilt.append(value)
                if len(bad) > 1:
                    valid = False
                    break
            if not valid or len(bad) != 1:
                valid = False
                break
            errors.append(bad[0])
        if valid:
            model = (coeff, errors)
            break
    C_check(model is not None, 'Frozen recurrence robust inference exhausted')
    coeff, errors = model
    values = d['terminal_seed'][:]
    forecast = []
    for _ in range(d['forecast_count']):
        value = sum((a * x for a, x in zip(coeff, values[-n:][::-1]))) % p
        values.append(value)
        forecast.append(value)
    return (','.join(map(str, coeff)) + '|' + ','.join(map(str, forecast)), {'coefficients_newest_first': coeff, 'damaged_indices_in_traces': errors, 'forecast': forecast})

def C_solve_numbered(d):
    p = d['p']
    positions = {}
    for x in range(1, 101):
        key = ((x * x + 17 * x + 9) % p, (x * x * x + 3 * x) % p)
        C_check(key not in positions, 'Position encoding is not injective')
        positions[key] = x
    rows = [(positions[a, b], y) for a, b, y in d['shares']]
    coeff, bad = C_berlekamp_welch(rows, p, 12, 9)
    C_check(len(bad) == 9, 'Numbered share error count')
    answer = ','.join(map(str, coeff))
    C_check(hashlib.sha256(answer.encode()).hexdigest() == d['answer_sha256'], 'Numbered share hash')
    return (answer, {'coefficients': coeff, 'bad_points': sorted(bad)})

def C_solve_mixed_radix(d):
    bases = d['bases']
    logical = []
    for value, exported in d['probes']:
        digits = []
        for base in bases:
            digits.append(value % base)
            value //= base
        C_check(value == 0, 'Calibration integer overflows mixed-radix range')
        logical.append(digits)
    perm = []
    for j in range(len(bases)):
        candidates = [k for k in range(len(bases)) if all((digits[k] == probe[1][j] for digits, probe in zip(logical, d['probes'])))]
        C_check(len(candidates) == 1, 'Mixed-radix lane ambiguous')
        perm.append(candidates[0])
    C_check(len(set(perm)) == len(bases), 'Mixed-radix mapping is not a permutation')
    digits = [0] * len(bases)
    for j, k in enumerate(perm):
        digits[k] = d['target'][j]
    C_check(all((0 <= v < b for v, b in zip(digits, bases))), 'Mixed-radix digit outside base')
    value, mult = (0, 1)
    for digit, base in zip(digits, bases):
        value += digit * mult
        mult *= base
    answer = str(value)
    C_check(hashlib.sha256(answer.encode()).hexdigest() == d['answer_sha256'], 'Mixed-radix answer hash')
    return (answer, {'exported_to_logical': perm, 'digits_least_significant_first': digits, 'integer': value})

def J_check(condition, message='Validation failed'):
    if not condition:
        raise ValueError(message)

def J_obs_note(note):
    out = {}
    for entry in note['evidence']:
        name = entry['name']
        J_check(name not in out, 'Duplicate evidence filename')
        if 'json' in entry:
            out[name] = entry['json']
        elif 'base64' in entry:
            out[name] = base64.b64decode(entry['base64'], validate=True)
        else:
            raise ValueError('Unsupported evidence entry: ' + name)
    return out

def J_read_pcm_bytes(blob):
    with wave.open(io.BytesIO(blob), 'rb') as wav:
        J_check(wav.getnchannels() == 1 and wav.getsampwidth() == 2 and (wav.getcomptype() == 'NONE'), 'Expected mono PCM evidence')
        return (wav.getframerate(), np.frombuffer(wav.readframes(wav.getnframes()), dtype='<i2').astype(float))

def J_solve_mod(A, b, p):
    """Gauss-Jordan elimination over a prime field, requiring a unique solution."""
    n = len(A[0])
    a = [[v % p for v in row] + [rhs % p] for row, rhs in zip(A, b)]
    pivots = []
    for c in range(n):
        k = next((k for k in range(len(pivots), len(a)) if a[k][c]), None)
        if k is None:
            continue
        j = len(pivots)
        a[j], a[k] = (a[k], a[j])
        inv = pow(a[j][c], -1, p)
        a[j] = [v * inv % p for v in a[j]]
        for k in range(len(a)):
            if k != j and a[k][c]:
                factor = a[k][c]
                a[k] = [(x - factor * y) % p for x, y in zip(a[k], a[j])]
        pivots.append(c)
    J_check(not any((all((x == 0 for x in row[:n])) and row[n] for row in a)), 'Inconsistent field equations')
    J_check(len(pivots) == n, 'Non-unique field solution')
    out = [0] * n
    for j, c in enumerate(pivots):
        out[c] = a[j][n]
    return out

def J_inverse_matrix(A, p):
    n = len(A)
    cols = [J_solve_mod(A, [int(i == j) for i in range(n)], p) for j in range(n)]
    return [list(row) for row in zip(*cols)]

def J_matvec(A, x, p):
    return [sum((a * b for a, b in zip(row, x))) % p for row in A]

def J_decode_hamming(words):
    nibbles = []
    corrected = []
    for i, w in enumerate(words):
        w = list(map(int, w))
        syndrome = 0
        for j, v in enumerate(w, 1):
            if v:
                syndrome ^= j
        if syndrome:
            w[syndrome - 1] ^= 1
            corrected.append([i, syndrome])
        nibbles.append(w[2] << 3 | w[4] << 2 | w[5] << 1 | w[6])
    bb = bytes((nibbles[i] << 4 | nibbles[i + 1] for i in range(0, len(nibbles), 2)))
    return (bb, corrected)

def J_solve_spread(obs):
    card = obs['receiver.json']
    pilot = np.frombuffer(obs['pilot.i16'], dtype='<i2').astype(float)
    recording = np.frombuffer(obs['capture.i16'], dtype='<i2').astype(float)
    timing_scores = []
    for base in card['base_candidates']:
        for period in card['extra_period_candidates']:
            chip = np.arange(len(pilot))
            lengths = base + ((chip + 1) % period == 0)
            expected = np.repeat(1 - 2 * (chip % 2), lengths)[:len(pilot)]
            timing_scores.append((float(np.mean(expected == np.sign(pilot))), base, period))
    timing_scores.sort(reverse=True)
    J_check(timing_scores[0][0] == 1.0 and timing_scores[0][0] > timing_scores[1][0], 'Pilot does not uniquely identify timing')
    _, base, period = timing_scores[0]
    codes = np.array(card['chip_candidates'], dtype=float)
    sync = np.array([int(c) for c in card['sync']])
    code_width = codes.shape[1]
    words = card['payload_bytes'] * 2
    bit_count = len(sync) + 7 * words
    chip_count = bit_count * code_width
    edge = np.arange(chip_count + 1) * base + np.arange(chip_count + 1) // period
    cumulative = np.r_[0.0, np.cumsum(recording)]
    solutions = {}
    passing_decoders = 0
    for start in range(card['start_interval'][0], card['start_interval'][1] + 1):
        if start + edge[-1] > len(recording):
            continue
        sums = cumulative[start + edge[1:]] - cumulative[start + edge[:-1]]
        correlations = sums.reshape(bit_count, code_width) @ codes.T
        for index in range(len(codes)):
            sync_score = float(correlations[:len(sync), index] @ (2 * sync - 1))
            polarity = 1 if sync_score >= 0 else -1
            bits = (correlations[:, index] * polarity > 0).astype(int)
            if not np.array_equal(bits[:len(sync)], sync):
                continue
            payload, corrected = J_decode_hamming(bits[len(sync):].reshape(7, words).T)
            crc = int.from_bytes(payload[-4:], 'big')
            if zlib.crc32(payload[:-4]) != crc:
                continue
            try:
                message = payload[:-4].decode('ascii')
            except UnicodeDecodeError:
                continue
            J_check(len(message) == card['payload_bytes'] - 4, 'Bad spread frame size')
            passing_decoders += 1
            ev = {'base': base, 'period': period, 'code_index': index, 'start': start, 'polarity': polarity, 'corrected': corrected, 'crc32': crc, 'sync_score': abs(sync_score)}
            if message not in solutions or ev['sync_score'] > solutions[message]['sync_score']:
                solutions[message] = ev
    J_check(len(solutions) == 1, 'Spread frame has no unique CRC-valid message')
    message, ev = next(iter(solutions.items()))
    ev['passing_decoders'] = passing_decoders
    ev['distinct_crc_valid_messages'] = len(solutions)
    return (message, ev)

def J_solve_dual_tone(obs):
    card = obs['terminal-card.json']
    fs, training = J_read_pcm_bytes(obs['training.wav'])
    fs2, recording = J_read_pcm_bytes(obs['recording.wav'])
    J_check(fs == fs2, 'Training and recording sample rates differ')
    alphabet = card['alphabet']
    order = card['training_symbols']
    J_check(len(training) % len(order) == 0, 'Unequal training symbol lengths')
    width = len(training) // len(order)
    clock = width / card['nominal_training_samples']
    frequencies = np.array(card['nominal_frequency_candidates'])
    basis = np.exp(-2j * np.pi * (frequencies / clock)[:, None] * np.arange(width)[None, :] / fs)
    power = np.abs(training.reshape(-1, width) @ basis.T) ** 2
    codebook = {char: sorted(frequencies[np.argsort(row)[-2:]].tolist()) for char, row in zip(order, power)}
    J_check(set(codebook) == set(alphabet), 'Incomplete training alphabet')
    reverse = {tuple(pair): char for char, pair in codebook.items()}
    J_check(len(reverse) == len(alphabet), 'Tone pairs are not one-to-one')
    basis = np.exp(-2j * np.pi * (frequencies / clock)[:, None] * np.arange(len(recording))[None, :] / fs)
    prefix = np.c_[np.zeros(len(frequencies)), np.cumsum(basis * recording[None, :], axis=1)]
    total_symbols = len(card['sync']) + card['payload_symbols'] + 7
    results = []
    for delta in card['actual_duration_delta_candidates']:
        for phase in (0, 1):
            sizes = width + delta * ((np.arange(total_symbols) + phase) % 2)
            edges = np.r_[0, np.cumsum(sizes)]
            starts = np.arange(card['start_interval'][0], card['start_interval'][1] + 1)
            starts = starts[starts + edges[-1] <= len(recording)]
            if not len(starts):
                continue
            ee = starts[:, None] + edges[None, :]
            powers = np.abs(prefix[:, ee[:, 1:]] - prefix[:, ee[:, :-1]]) ** 2
            top = np.sort(np.argpartition(powers, -2, axis=0)[-2:], axis=0)
            tones = frequencies[top].transpose(1, 2, 0)
            for i, (start, pairs) in enumerate(zip(starts, tones)):
                decoded = ''.join((reverse.get(tuple(pair), '?') for pair in pairs))
                if not decoded.startswith(card['sync']) or '?' in decoded:
                    continue
                message = decoded[len(card['sync']):-7]
                crc = 0
                for char in decoded[-7:]:
                    crc = crc * 32 + alphabet.index(char)
                if zlib.crc32(message.encode('ascii')) != crc:
                    continue
                purity = float(np.sum(np.take_along_axis(powers[:, i, :], top[:, i, :], axis=0)) / np.sum(powers[:, i, :]))
                results.append((purity, int(start), delta, phase, message, crc))
    J_check(results and len({r[4] for r in results}) == 1, 'Dual-tone search has no unique CRC-valid message')
    best = max(results)
    answer = best[4] + '|' + ','.join((f'{codebook[c][0]}/{codebook[c][1]}' for c in alphabet))
    return (answer, {'symbol_samples': width, 'clock_factor': clock, 'codebook': codebook, 'purity': best[0], 'start': best[1], 'delta': best[2], 'phase': best[3], 'message': best[4], 'crc32': best[5], 'passing_decoders': len(results)})

def J_solve_convolutional(obs):
    d = obs['known-experiments.json']
    cap = obs['capture.json']
    memory = d['memory']
    lanes = d['output_channels']
    state_mask = (1 << memory) - 1
    X = []
    Y = []
    for row in d['training']:
        state = 0
        y = [int(c) for c in row['output']]
        J_check(len(y) == len(row['input']) * lanes, 'Internal consistency check failed')
        for i, c in enumerate(row['input']):
            x = state << 1 | int(c)
            state = x & state_mask
            X.append(x)
            Y.append(y[i * lanes:(i + 1) * lanes])
    models = []
    for j in range(lanes):
        scores = sorted(((sum(((x & mask).bit_count() & 1 ^ pol != y[j] for x, y in zip(X, Y))), mask, pol) for mask in range(1, 1 << memory + 1) for pol in (0, 1)))
        J_check(scores[0][0] < scores[1][0], 'Internal consistency check failed')
        models.append(scores[0])
    masks = [m for e, m, p in models]
    pol = [p for e, m, p in models]
    dp = {0: (0, '')}
    received = [int(c) for c in cap['encoded']]
    for i in range(0, len(received), lanes):
        nxt = {}
        for state, (cost, path) in dp.items():
            for bit in (0, 1):
                x = state << 1 | bit
                out = [(x & m).bit_count() & 1 ^ p for m, p in zip(masks, pol)]
                cand = (cost + sum((a != b for a, b in zip(out, received[i:i + lanes]))), path + str(bit))
                ns = x & state_mask
                if ns not in nxt or cand < nxt[ns]:
                    nxt[ns] = cand
        dp = nxt
    distance, bits = dp[0]
    J_check(bits.endswith('0' * cap['tail_bits']), 'Internal consistency check failed')
    payload = bits[:-cap['tail_bits']]
    raw = int(payload, 2).to_bytes(len(payload) // 8, 'big')
    J_check(len(raw) == cap['payload_bytes'], 'Internal consistency check failed')
    J_check(zlib.crc32(raw[:-4]) == int.from_bytes(raw[-4:], 'big'), 'Internal consistency check failed')
    msg = raw[:-4].decode('ascii')
    return (msg + '|' + ','.join(map(str, masks)) + '|' + ''.join(map(str, pol)), {'masks': masks, 'polarity': pol, 'training_errors_per_channel': [e for e, m, p in models], 'viterbi_distance': distance, 'crc32': int.from_bytes(raw[-4:], 'big'), 'message': msg})

def J_solve_affine_exports(note):
    d = J_obs_note(note)['observations.json']
    p = d['p']
    probes = d['probes']
    width = len(probes[0][0])
    X = [x + [1] for x, y in probes]
    Y = [y for x, y in probes]
    rng = random.Random(45041)
    for trial in range(5000):
        ids = rng.sample(range(len(probes)), width + 1)
        try:
            model = [J_solve_mod([X[i] for i in ids], [Y[i][j] for i in ids], p) for j in range(width)]
        except ValueError:
            continue
        errs = [sum((a != b for a, b in zip(J_matvec(model, x, p), y))) for x, y in zip(X, Y)]
        if sum(errs) == 5 and max(errs) == 1:
            break
    else:
        raise ValueError('Affine consensus not found')
    A = [r[:-1] for r in model]
    bias = [r[-1] for r in model]
    inv = J_inverse_matrix(A, p)
    vals = [x for row in d['target'] for x in J_matvec(inv, [(v - b) % p for v, b in zip(row, bias)], p)]
    J_check(all((0 <= v < 256 for v in vals)), 'Internal consistency check failed')
    raw = bytes(vals).rstrip(b'\x00')
    J_check(hashlib.sha256(raw).hexdigest() == d['answer_sha256'], 'Internal consistency check failed')
    return (raw.decode(), {'matrix': A, 'bias': bias, 'bad_probe_indices': [i for i, n in enumerate(errs) if n], 'sha256': d['answer_sha256']})

def J_solve_serial(obs):
    d = obs['card.json']
    w = d['width']
    pairs = [(bytes.fromhex(x), bytes.fromhex(y)) for x, y in d['calibration']]
    perm = []
    masks = []
    for j in range(w):
        options = []
        for k in range(w):
            for mask, count in collections.Counter((x[k] ^ y[j] for x, y in pairs)).items():
                options.append((count, k, mask))
        options.sort(reverse=True)
        J_check(options[0][0] > options[1][0], 'Internal consistency check failed')
        count, k, mask = options[0]
        perm.append(k)
        masks.append(mask)
    J_check(len(set(perm)) == w, 'Internal consistency check failed')
    bad = [i for i, (x, y) in enumerate(pairs) if bytes((x[k] ^ mask for k, mask in zip(perm, masks))) != y]
    J_check(len(bad) == d['faults'], 'Internal consistency check failed')
    lanes = [obs[f'lanes/{j}.bin'] for j in range(w)]
    stream = bytearray()
    for values in zip(*lanes):
        word = bytearray(w)
        for j, k in enumerate(perm):
            word[k] = values[j] ^ masks[j]
        stream.extend(word)
    J_check(not any(stream[d['size']:]), 'Internal consistency check failed')
    raw = bytes(stream[:d['size']])
    J_check(hashlib.sha256(raw).hexdigest() == d['archive_sha256'], 'Internal consistency check failed')
    return (raw[256:304].decode(), {'exported_to_logical': perm, 'xor_masks': masks, 'bad_calibration_indices': bad, 'archive_sha256': d['archive_sha256'], 'reconstructed_hex': raw.hex()})

def J_solve_base32_records(obs):
    d = obs['card.json']
    mapping = {}
    for row in d['examples']:
        original = base64.b32encode(bytes.fromhex(row['raw'])).decode().rstrip('=')
        J_check(len(original) == len(row['encoded']), 'Internal consistency check failed')
        for a, b in zip(original, row['encoded']):
            J_check(b not in mapping or mapping[b] == a, 'Internal consistency check failed')
            mapping[b] = a
    J_check(len(mapping) == 32 and set(mapping.values()) == set(d['canonical_alphabet']), 'Internal consistency check failed')
    valid = {}
    rejected = []
    for i, r in enumerate(obs['records.json']):
        if zlib.crc32(r['content'].encode()) != r['crc32']:
            rejected.append(i)
            continue
        n = r['order']
        J_check(n not in valid or valid[n] == r['content'], 'Internal consistency check failed')
        valid[n] = r['content']
    J_check(sorted(valid) == list(range(len(valid))), 'Internal consistency check failed')
    rendered = ''.join((valid[i] for i in sorted(valid)))
    encoded = ''.join((mapping[c] for c in rendered))
    raw = base64.b32decode(encoded + '=' * (-len(encoded) % 8))
    J_check(len(raw) == d['size'] and hashlib.sha256(raw).hexdigest() == d['archive_sha256'], 'Internal consistency check failed')
    return (raw[256:304].decode(), {'rendered_to_standard': mapping, 'valid_record_orders': sorted(valid), 'rejected_record_indices': rejected, 'archive_sha256': d['archive_sha256'], 'reconstructed_hex': raw.hex()})

def J_solve_calibration_film(obs):
    d = obs['card.json']
    raw = obs['film.ppm']
    import re
    m = re.match(b'P6\\s+(\\d+)\\s+(\\d+)\\s+255\\s', raw)
    J_check(m is not None, 'Internal consistency check failed')
    width, height = map(int, m.groups())
    J_check((width, height) == (d['width'], d['height']), 'Internal consistency check failed')
    rgb = np.frombuffer(raw[m.end():], dtype=np.uint8).reshape(height, width, 3)
    red = np.vstack([np.roll(rgb[i, :, 0], shift) for i, shift in enumerate(d['row_left_shifts'])])
    prototypes = {r['nibble']: sum(r['samples']) / len(r['samples']) for r in d['calibration']}
    levels = np.array([prototypes[i] for i in range(16)])
    errors = np.abs(red.ravel()[:, None].astype(float) - levels[None, :])
    symbols = errors.argmin(axis=1)
    J_check(np.max(errors.min(axis=1)) <= 1, 'Internal consistency check failed')
    decoded = bytes((symbols[::2] << 4 | symbols[1::2]).tolist())
    archive = decoded[:d['size']]
    J_check(hashlib.sha256(archive).hexdigest() == d['archive_sha256'], 'Internal consistency check failed')
    return (archive[256:304].decode(), {'prototypes': [float(x) for x in levels], 'row_left_shifts': d['row_left_shifts'], 'archive_sha256': d['archive_sha256'], 'reconstructed_hex': archive.hex(), 'max_red_error': float(errors.min(axis=1).max())})

def E_require(ok, message):
    if not ok:
        raise ValueError(message)

def E_solve_nonlinear(obs):
    d = obs['logic-samples.json']
    w = d['width']
    monos = [0] + [1 << i for i in range(w)] + [1 << i | 1 << j for i in range(w) for j in range(i + 1, w)]
    feats = [sum((1 << j for j, mask in enumerate(monos) if x & mask == mask)) for x in range(1 << w)]
    rows = [(feats[x], y) for x, y in d['examples']]
    rng = random.Random(8237)
    best = [None] * w
    score = [len(rows) + 1] * w
    trials = 0
    for trial in range(256):
        sol = C_binary_solve(rng.sample(rows, len(monos)), len(monos))
        if sol is None:
            continue
        trials += 1
        predicted = []
        for x, y in d['examples']:
            value = 0
            m = feats[x]
            while m:
                bit = m & -m
                value ^= sol[bit.bit_length() - 1]
                m ^= bit
            predicted.append(value)
        for bit in range(w):
            errors = sum(((v ^ y) >> bit & 1 for v, (x, y) in zip(predicted, d['examples'])))
            if errors < score[bit]:
                score[bit] = errors
                best[bit] = sum(((c >> bit & 1) << j for j, c in enumerate(sol)))
        if max(score) <= 5 and trial >= 32:
            break
    E_require(all((v is not None for v in best)), 'No Boolean model')
    for bit in range(w):
        inliers = [(feats[x], y >> bit & 1) for x, y in d['examples'] if (feats[x] & best[bit]).bit_count() % 2 == y >> bit & 1]
        fit = C_binary_solve(inliers, len(monos))
        E_require(fit is not None, 'Boolean fit not uniquely determined')
        best[bit] = sum((c << j for j, c in enumerate(fit)))
    perm = [sum(((feats[x] & best[bit]).bit_count() % 2 << bit for bit in range(w))) for x in range(1 << w)]
    E_require(len(set(perm)) == len(perm), 'Recovered map is not a permutation')
    bad = []
    for i, (x, y) in enumerate(d['examples']):
        delta = perm[x] ^ y
        E_require(delta.bit_count() <= 1, 'Multiple wrong bits in a training observation')
        if delta:
            bad.append([i, delta.bit_length() - 1])
    inv = {v: i for i, v in enumerate(perm)}
    message = bytes((inv[y] for y in d['ciphertext']))
    E_require(zlib.crc32(message) == d['crc32'], 'Nonlinear message CRC')
    return (message.decode('ascii') + '|' + bytes(perm).hex(), {'anf_monomial_masks': monos, 'output_coefficient_masks': best, 'corrupt_examples': [{'row': i, 'bit': bit} for i, bit in bad], 'per_bit_errors': score, 'trials': trials, 'message': message.decode('ascii'), 'crc32': d['crc32']})

def E_solve_half_rounds(obs):
    d = obs['observations.json']
    F = {}
    G = {}
    for x, y in d['probes']:
        l, r = (x >> 4, x & 15)
        a, b = (y >> 4, y & 15)
        E_require(r not in F or F[r] == l ^ a, 'Conflicting F observations')
        E_require(a not in G or G[a] == r ^ b, 'Conflicting G observations')
        F[r] = l ^ a
        G[a] = r ^ b
    E_require(len(F) == len(G) == 16, 'Incomplete nibble-function coverage')
    msg = []
    for y in d['target']:
        a, b = (y >> 4, y & 15)
        r = b ^ G[a]
        l = a ^ F[r]
        msg.append(l << 4 | r)
    message = bytes(msg).decode('ascii')
    E_require(hashlib.sha256(message.encode()).hexdigest() == d['answer_sha256'], 'Half-round message hash')
    return (message, {'F': [F[i] for i in range(16)], 'G': [G[i] for i in range(16)]})

def E_solve_polyform(obs):
    d = obs['foundry.json']
    w = d['width']
    h = d['height']
    holes = {tuple(x) for x in d['holes']}
    board = {(x, y) for y in range(h) for x in range(w)} - holes
    names = sorted(d['pieces'])
    cells = sorted(board, key=lambda xy: (xy[1], xy[0]))
    cell_id = {xy: i for i, xy in enumerate(cells)}
    nc = len(cells)
    total = nc + len(names)
    anchors = {name: tuple(pt) for name, pt in d['anchors'].items()}
    rows = []
    indexes = [[] for _ in range(total)]
    for j, name in enumerate(names):
        transforms = set()
        for flip in (1, -1):
            for rot in range(4):
                pts = []
                for x, y in d['pieces'][name]:
                    x *= flip
                    for _ in range(rot):
                        x, y = (-y, x)
                    pts.append((x, y))
                mx = min((x for x, y in pts))
                my = min((y for x, y in pts))
                transforms.add(tuple(sorted(((x - mx, y - my) for x, y in pts))))
        placements = set()
        forbidden = set(anchors.values()) - {anchors[name]}
        for shape in transforms:
            for cx, cy in shape:
                dx = anchors[name][0] - cx
                dy = anchors[name][1] - cy
                ps = frozenset(((x + dx, y + dy) for x, y in shape))
                if ps <= board and (not ps & forbidden):
                    placements.add(ps)
        for ps in sorted(placements, key=lambda s: sorted(s)):
            mask = 1 << nc + j | sum((1 << cell_id[xy] for xy in ps))
            rowno = len(rows)
            rows.append((name, ps, mask))
            m = mask
            while m:
                b = m & -m
                indexes[b.bit_length() - 1].append(rowno)
                m ^= b
    full = (1 << total) - 1
    solutions = []
    nodes = 0

    def dfs(used, path):
        nonlocal nodes
        nodes += 1
        if used == full:
            solutions.append(path[:])
            return
        rem = full ^ used
        best = None
        while rem:
            b = rem & -rem
            rem ^= b
            opts = [r for r in indexes[b.bit_length() - 1] if not rows[r][2] & used]
            if not opts:
                return
            if best is None or len(opts) < len(best):
                best = opts
            if len(best) == 1:
                break
        for r in best:
            dfs(used | rows[r][2], path + [r])
            if len(solutions) > 1:
                return
    dfs(0, [])
    E_require(len(solutions) == 1, f'Polyform exact covers: {len(solutions)}')
    placement = {rows[r][0]: sorted(rows[r][1], key=lambda p: (p[1], p[0])) for r in solutions[0]}
    answer = '|'.join((name + ':' + ','.join((f'{x}.{y}' for x, y in placement[name])) for name in names))
    return (answer, {'placements': placement, 'cells_covered': nc, 'piece_count': len(names), 'candidate_placements': len(rows), 'search_nodes': nodes, 'solutions': len(solutions)})

def E_solve_serpentine(obs):
    d = obs['observations.json']
    rows = {}
    for y, exported, mask17 in d['rows']:
        row = [p ^ (mask17 ^ 17) for p in exported]
        if y & 1:
            row.reverse()
        E_require(len(row) == d['width'], 'Serpentine row width')
        E_require(y not in rows, 'Duplicate film row')
        rows[y] = row
    E_require(sorted(rows) == list(range(len(rows))), 'Film row gap')
    flat = [v for y in sorted(rows) for v in rows[y]]
    msg = ''.join((d['alphabet'][flat[i]] for i in d['indices']))
    E_require(hashlib.sha256(msg.encode()).hexdigest() == d['answer_sha256'], 'Serpentine message hash')
    return (msg, {'row_masks': {str(y): m ^ 17 for y, r, m in d['rows']}, 'raster': flat})

def E_solve_serial_operators(obs):
    d = obs['observations.json']
    p = d['p']
    maps = {}
    groups = collections.defaultdict(list)
    for name, x, y in d['probes']:
        groups[name].append((x, y))
    for name, rows in groups.items():
        (x0, y0), (x1, y1) = rows[:2]
        a = (y1 - y0) * pow(x1 - x0, -1, p) % p
        b = (y0 - a * x0) % p
        E_require(a != 0 and all(((a * x + b) % p == y for x, y in rows)), 'Affine operator calibration')
        maps[name] = (a, b)
    x = d['terminal']
    for name in reversed(d['program']):
        a, b = maps[name]
        x = (x - b) * pow(a, -1, p) % p
    answer = str(x)
    E_require(hashlib.sha256(answer.encode()).hexdigest() == d['answer_sha256'], 'Serial initial value hash')
    y = x
    for name in d['program']:
        a, b = maps[name]
        y = (a * y + b) % p
    E_require(y == d['terminal'], 'Serial forward replay')
    return (answer, {'operators': maps, 'initial': x, 'terminal': y, 'operations': len(d['program'])})

def E_solve_grammar(obs):
    d = obs['parallel-corpus.json']
    examples = d['examples']
    tenses = sorted({r['gloss'][5] for r in examples})
    orders = {}
    training = []
    roles = ('subject', 'object', 'verb')
    for tense in tenses:
        candidates = []
        group = [r for r in examples if r['gloss'][5] == tense]
        for perm in itertools.permutations(range(3)):
            maps = [{}, {}, {}]
            inverses = [{}, {}, {}]
            okay = True
            for row in group:
                g = row['gloss']
                words = row['utterance'].split()
                keys = [(g[0], g[1]), (g[3], g[4]), g[2]]
                for r, key in enumerate(keys):
                    if key == '?' or (isinstance(key, tuple) and key[0] == '?'):
                        continue
                    token = words[perm[r]]
                    if key in maps[r] and maps[r][key] != token or (token in inverses[r] and inverses[r][token] != key):
                        okay = False
                        break
                    maps[r][key] = token
                    inverses[r][token] = key
                if not okay:
                    break
            if okay:
                candidates.append(perm)
        E_require(len(candidates) == 1, 'Ambiguous tense-dependent word order')
        orders[tense] = candidates[0]
        for row in group:
            words = row['utterance'].split()
            training.append((row['gloss'], [words[i] for i in orders[tense]]))

    def lcp(values):
        pref = values[0]
        for s in values[1:]:
            while not s.startswith(pref):
                pref = pref[:-1]
        return pref
    prefixes = [lcp([words[i] for g, words in training]) for i in (0, 1)]
    E_require(all(prefixes) and prefixes[0] != prefixes[1], 'Role prefixes not distinct')
    nouns = {}
    verbs = {}
    number_tokens = collections.defaultdict(list)
    for g, words in training:
        for role, lex, num in ((0, g[0], g[1]), (1, g[3], g[4])):
            form = words[role][len(prefixes[role]):]
            number_tokens[num].append(form)
            if lex == '?':
                continue
            key = (lex, num)
            E_require(form not in nouns or nouns[form] == key, 'Conflicting noun stem-number form')
            nouns[form] = key
        if g[2] != '?':
            key = (g[2], g[5])
            E_require(words[2] not in verbs or verbs[words[2]] == key, 'Conflicting verb-tense form')
            verbs[words[2]] = key
    glosses = []
    for utterance in d['queries']:
        words = utterance.split()
        possibilities = []
        for tense, order in orders.items():
            s, o, v = [words[i] for i in order]
            if not s.startswith(prefixes[0]) or not o.startswith(prefixes[1]):
                continue
            if v not in verbs or verbs[v][1] != tense:
                continue
            sf = s[len(prefixes[0]):]
            of = o[len(prefixes[1]):]
            if sf not in nouns or of not in nouns:
                continue
            sn, snum = nouns[sf]
            on, onum = nouns[of]
            possibilities.append([sn, snum, verbs[v][0], on, onum, tense])
        E_require(len(possibilities) == 1, f'Query grammar ambiguous: {utterance}')
        glosses.append(possibilities[0])
    for g, words in training:
        for role, lex, num in ((0, g[0], g[1]), (1, g[3], g[4])):
            inferred = nouns[words[role][len(prefixes[role]):]]
            E_require(inferred[1] == num and (lex == '?' or inferred[0] == lex), 'Training noun mismatch')
        E_require(verbs[words[2]][1] == g[5] and (g[2] == '?' or verbs[words[2]][0] == g[2]), 'Training verb mismatch')
    suffixes = {num: lcp([s[::-1] for s in vals])[::-1] for num, vals in number_tokens.items()}
    return ('|'.join(('-'.join(g) for g in glosses)), {'role_position_indices': {k: list(v) for k, v in orders.items()}, 'subject_prefix': prefixes[0], 'object_prefix': prefixes[1], 'number_common_suffixes': suffixes, 'noun_forms': {k: list(v) for k, v in sorted(nouns.items())}, 'verb_forms': {k: list(v) for k, v in sorted(verbs.items())}, 'query_glosses': glosses, 'training_examples_verified': len(examples)})

def E_solve_state_echo(obs):
    d = obs['compound-traces.json']
    cap = obs['recording.json']
    states = sorted(d['states'])
    alphabet = d['input_symbols']
    outputs = {}
    repeated = collections.defaultdict(list)
    for r in d['traces']:
        key = (r['start'], r['inputs'][0])
        v = r['outputs'][0]
        E_require(key not in outputs or outputs[key] == v, 'Conflicting trusted first output')
        outputs[key] = v
        repeated[key, r['inputs'][1]].append(r['outputs'][1])
    E_require(len(outputs) == len(states) * len(alphabet), 'Incomplete emission table')
    signatures = {tuple((outputs[s, c] for c in alphabet)): s for s in states}
    E_require(len(signatures) == len(states), 'State output signatures collide')
    trans = {}
    for s in states:
        E_require(len({outputs[s, c] for c in alphabet}) == len(alphabet), 'Input emissions collide')
        for c in alphabet:
            sig = []
            for nxt in alphabet:
                counts = collections.Counter(repeated[(s, c), nxt]).most_common()
                E_require(counts and (len(counts) == 1 or counts[0][1] > counts[1][1]), 'Second-output vote ambiguous')
                sig.append(counts[0][0])
            E_require(tuple(sig) in signatures, 'No matching destination signature')
            trans[s, c] = signatures[tuple(sig)]
    wrong = []
    for i, r in enumerate(d['traces']):
        state = r['start']
        bad = []
        for j, (c, y) in enumerate(zip(r['inputs'], r['outputs'])):
            if outputs[state, c] != y:
                bad.append(j)
            state = trans[state, c]
        E_require(not bad or bad == [1], 'Unexpected corruption beyond second emission')
        E_require(state == r['end'], 'Trace terminal mismatch')
        if bad:
            wrong.append(i)
    state = cap['initial']
    decoded = []
    for y in cap['encoded']:
        opts = [c for c in alphabet if outputs[state, c] == y]
        E_require(len(opts) == 1, 'Recording output cannot be inverted')
        c = opts[0]
        decoded.append(c)
        state = trans[state, c]
    msg = ''.join(decoded)
    E_require(state == cap['terminal'], 'Recording terminal mismatch')
    E_require(zlib.crc32(msg.encode()) == cap['crc32'], 'State echo CRC')
    table = '\n'.join((f'{s},{c},{outputs[s, c]},{trans[s, c]}' for s in states for c in alphabet))
    digest = hashlib.sha256(table.encode()).hexdigest()
    return (msg + '|' + digest, {'transition_table': table, 'table_sha256': digest, 'corrupt_trace_indices': wrong, 'message': msg, 'terminal': state, 'crc32': cap['crc32']})

def E_solve_refraction(obs):
    d = obs['fractional.json']
    p = d['prime']
    e = d['faults']
    nd = d['numerator_degree']
    dd = d['denominator_degree']
    an = nd + e + 1
    bn = dd + e
    A = []
    rhs = []
    for x, y in d['rows']:
        powers = [pow(x, j, p) for j in range(max(an, bn + 1))]
        A.append(powers[:an] + [-y * v % p for v in powers[:bn]])
        rhs.append(y * powers[bn] % p)
    sol = C_solve_mod(A, rhs, p)
    P = sol[:an]
    Q = sol[an:] + [1]
    a, b = (P[:], Q[:])
    while any(b):
        _, r = C_poly_div(a, b, p)
        a, b = (b, r)
    gcd = [v * pow(a[-1], -1, p) % p for v in a]
    num, nr = C_poly_div(P, gcd, p)
    den, dr = C_poly_div(Q, gcd, p)
    E_require(not any(nr) and (not any(dr)), 'Rational polynomial gcd division')
    normalize = pow(den[-1], -1, p)
    num = [x * normalize % p for x in num]
    den = [x * normalize % p for x in den]
    E_require(len(num) == nd + 1 and len(den) == dd + 1, 'Recovered rational degrees mismatch')
    bad = []
    for x, y in d['rows']:
        q = C_poly_eval(den, x, p)
        E_require(q != 0, 'Evaluation at pole')
        if C_poly_eval(num, x, p) * pow(q, -1, p) % p != y:
            bad.append(x)
    E_require(len(bad) == e, 'Rational corruption count')
    answer = ','.join(map(str, num)) + '|' + ','.join(map(str, den)) + '|' + ','.join(map(str, sorted(bad)))
    return (answer, {'numerator': num, 'denominator': den, 'error_locator': gcd, 'bad_x': sorted(bad)})

def E_solve_differential_stream(obs):
    card = obs['card.json']
    valid = collections.defaultdict(dict)
    rejected = []
    for name, blob in obs.items():
        if not isinstance(blob, bytes):
            continue
        if len(blob) < 12:
            rejected.append(name)
            continue
        seq, parent, n, crc = struct.unpack_from('>HIHI', blob)
        if len(blob) != 12 + n:
            rejected.append(name)
            continue
        mask = (parent ^ seq * 41) & 255
        previous = 0
        plain = []
        for c in blob[12:]:
            value = c ^ previous ^ mask
            plain.append(value)
            previous = value
        raw = bytes(plain)
        if zlib.crc32(raw) != crc:
            rejected.append(name)
            continue
        valid[seq][parent, crc, raw] = name
    E_require(sorted(valid) == list(range(len(valid))), 'Differential sequence gaps')
    candidates = []

    def dfs(seq, parent, raw, chain):
        if seq == len(valid):
            if parent == card['terminal_crc'] and len(raw) == card['size'] and (hashlib.sha256(raw).hexdigest() == card['archive_sha256']):
                candidates.append((raw, chain))
            return
        for (pa, crc, data), name in valid[seq].items():
            if pa == parent:
                dfs(seq + 1, crc, raw + data, chain + [name])
    dfs(0, 0, b'', [])
    E_require(len(candidates) == 1, 'Differential archive not unique')
    raw, chain = candidates[0]
    return (raw[256:304].decode('ascii'), {'selected_blocks': chain, 'rejected_blocks': rejected, 'archive_sha256': card['archive_sha256'], 'terminal_crc': card['terminal_crc'], 'reconstructed_hex': raw.hex()})

def E_solve_integer_lifts(obs):
    d = obs['observations.json']
    state = list(map(int, d['terminal']))
    for i, j, c in reversed(d['operations']):
        E_require(i != j, 'Self-dependent square update is not directly reversible')
        state[i] -= c * state[j] ** 2
    ans = ','.join(map(str, state))
    E_require(hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256'], 'Integer lifts answer hash')
    replay = state[:]
    for i, j, c in d['operations']:
        replay[i] += c * replay[j] ** 2
    E_require(replay == list(map(int, d['terminal'])), 'Integer lift forward replay')
    return (ans, {'initial': state, 'operation_count': len(d['operations']), 'terminal': [str(x) for x in replay]})

def E_solve_overlapping(obs):
    d = obs['observations.json']
    cells = {}
    for start, rot, exported in d['records']:
        k = rot % len(exported)
        original = exported[-k:] + exported[:-k] if k else exported[:]
        for j, v in enumerate(original):
            i = (start + j) % 101
            E_require(i not in cells or cells[i] == v, 'Conflicting overlapping cells')
            cells[i] = v
    E_require(len(cells) == 101, 'Source cells not completely covered')
    ans = ','.join((str(cells[i]) for i in d['indices']))
    E_require(hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256'], 'Overlapping export hash')
    return (ans, {'source': [cells[i] for i in range(101)], 'requested_indices': d['indices']})

def E_solve_loom(obs):
    d = obs['loom.json']
    w = d['width']
    mask = (1 << w) - 1

    def rol(x, r):
        r %= w
        return (x << r | x >> w - r) & mask

    def F(row, rule):
        left = rol(row, 1)
        right = rol(row, w - 1)
        out = 0
        for i in range(8):
            if rule >> i & 1:
                out |= (left if i & 4 else ~left) & (row if i & 2 else ~row) & (right if i & 1 else ~right)
        return out & mask

    def step(pair, rule, n):
        a, b = pair
        for _ in range(n):
            a, b = (b, a ^ F(b, rule))
        return (a, b)
    options = []
    cal = d['calibration']
    for rule in range(256):
        pair = step(cal[0]['initial'], rule, cal[0]['steps'])
        for r in range(w):
            if [rol(x, r) for x in pair] != cal[0]['exported']:
                continue
            if all(([rol(x, r) for x in step(c['initial'], rule, c['steps'])] == c['exported'] for c in cal)):
                options.append((rule, r))
    E_require(len(options) == 1, 'Loom rule and export rotation ambiguous')
    rule, r = options[0]
    terminal = [rol(x, w - r) for x in d['exported_terminal']]
    a, b = terminal
    for _ in range(d['main_steps']):
        a, b = (b ^ F(a, rule), a)
    E_require(list(step((a, b), rule, d['main_steps'])) == terminal, 'Loom forward replay')
    return (f'{rule},{r},{a},{b}', {'rule': rule, 'export_rotation': r, 'initial': [a, b], 'canonical_terminal': terminal, 'steps': d['main_steps'], 'calibration_count': len(cal)})

def E_solve_state_bus(obs):
    d = obs['observations.json']
    table = {}
    for s, x, y, t in d['probes']:
        key = (s, y)
        val = (x, t)
        E_require(key not in table or table[key] == val, 'Conflicting bus transition')
        table[key] = val
    state = 0
    result = []
    for y in d['target']:
        E_require((state, y) in table, 'Missing bus calibration')
        x, state = table[state, y]
        result.append(str(x))
    ans = ''.join(result)
    E_require(hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256'], 'State bus answer hash')
    return (ans, {'terminal': state, 'transition_count': len(table)})

def E_solve_ghost(obs):
    cal = obs['calibration.json']
    aa = obs['instrument-a.json']
    bb = obs['instrument-b.json']
    w = len(cal['feature_pairs'][0]['canonical'])
    perm = []
    for j in range(w):
        counts = sorted(((sum((r['sensor_b'][j] == r['canonical'][k] for r in cal['feature_pairs'])), k) for k in range(w)))
        E_require(counts[-1][0] > counts[-2][0], 'Feature column correspondence tie')
        perm.append(counts[-1][1])
    E_require(len(set(perm)) == w, 'Feature mapping is not a permutation')
    bad_feat = [i for i, r in enumerate(cal['feature_pairs']) if [r['canonical'][k] for k in perm] != r['sensor_b']]
    E_require(len(bad_feat) == cal['feature_pair_faults'], 'Feature pair fault count')
    q = cal['quantum']
    gains = []
    for gain in cal['gain_options']:
        for bias in range(cal['bias_bounds'][0], cal['bias_bounds'][1] + 1):
            bad = [i for i, r in enumerate(cal['gain_calibration']) if (gain * r['level'] + bias) // q * q != r['reading']]
            if len(bad) == cal['gain_faults']:
                gains.append((gain, bias, bad))
    E_require(len(gains) == 1, 'Gain calibration is ambiguous')
    gain, bias, bad_gain = gains[0]
    A = np.array([[1] + r['features'] for r in aa['rows']], dtype=np.int64)
    ya = np.array([r['reading'] for r in aa['rows']], dtype=np.int64)
    B = []
    for row in bb['rows']:
        canonical = [0] * w
        for j, k in enumerate(perm):
            canonical[k] = row['features'][j]
        B.append([1] + canonical)
    B = np.array(B, dtype=np.int64)
    yb = np.array([r['reading'] for r in bb['rows']], dtype=np.int64)
    rng = random.Random(460923)
    observed_models = {}
    model = None
    for trial in range(50000):
        take = rng.sample(range(len(A)), w + 1)
        try:
            fit = np.linalg.solve(A[take].astype(float), ya[take])
        except np.linalg.LinAlgError:
            continue
        if not np.all(np.isfinite(fit)) or max(abs(fit)) > 27.00001:
            continue
        coeff = np.rint(fit).astype(np.int64)
        if max(abs(coeff - fit)) > 1e-06:
            continue
        ta = tuple(coeff.tolist())
        if ta in observed_models:
            continue
        bad_a = np.flatnonzero(A @ coeff != ya).tolist()
        bad_b = np.flatnonzero((gain * (B @ coeff) + bias) // q * q != yb).tolist()
        observed_models[ta] = [len(bad_a), len(bad_b)]
        if len(bad_a) == aa['bad_count'] and len(bad_b) == bb['bad_count']:
            model = coeff
            break
    E_require(model is not None, 'No shared sensor model passes required rejection counts')
    bad_ids = sorted([aa['rows'][i]['id'] for i in bad_a] + [bb['rows'][i]['id'] for i in bad_b])
    ans = ','.join(map(str, model.tolist())) + '|' + ','.join(map(str, perm)) + f'|{gain},{bias}|' + ','.join(bad_ids)
    return (ans, {'coefficients': model.tolist(), 'permutation': perm, 'gain': gain, 'bias': bias, 'quantum': q, 'bad_feature_calibrations': bad_feat, 'bad_gain_calibrations': bad_gain, 'bad_A_ids': [aa['rows'][i]['id'] for i in bad_a], 'bad_B_ids': [bb['rows'][i]['id'] for i in bad_b], 'sample_trials': trial + 1, 'observed_models': [{'coefficients': list(k), 'rejected_A_B': v} for k, v in observed_models.items()]})

def E_solve_bitplanes(obs):
    d = obs['card.json']
    perm = []
    polarity = []
    for j in range(8):
        opts = sorted(((sum((x >> k & 1 ^ pol != y >> j & 1 for x, y in d['samples'])), k, pol) for k in range(8) for pol in (0, 1)))
        E_require(opts[0][0] < opts[1][0], 'Bitplane calibration tie')
        _, k, pol = opts[0]
        perm.append(k)
        polarity.append(pol)
    E_require(len(set(perm)) == 8, 'Bitplane map is not a permutation')
    raw = np.zeros(d['size'], dtype=np.uint8)
    for j, k in enumerate(perm):
        blob = obs[f'planes/{j}.rle']
        bits = []
        E_require(len(blob) % 5 == 0, 'Truncated RLE plane')
        for off in range(0, len(blob), 5):
            bit, count = struct.unpack_from('<BI', blob, off)
            E_require(bit in (0, 1) and count > 0, 'Invalid RLE run')
            bits.extend([bit] * count)
        E_require(len(bits) == d['size'], 'Bitplane size mismatch')
        raw |= (np.array(bits, dtype=np.uint8) ^ polarity[j]) << k
    data = raw.tobytes()
    E_require(hashlib.sha256(data).hexdigest() == d['archive_sha256'], 'Bitplane archive hash')
    return (data[256:304].decode('ascii'), {'exported_bit_to_original': perm, 'polarities': polarity, 'archive_sha256': d['archive_sha256'], 'reconstructed_hex': data.hex()})

def E_solve_congruence(obs):
    d = obs['observations.json']
    residues = []
    mods = []
    evidence = []
    rng = random.Random(12983)
    for table in d['tables']:
        p = table['p']
        rows = table['rows']
        width = len(rows[0]) - 1
        solution = None
        for trial in range(10000):
            take = rng.sample(rows, width)
            try:
                sol = C_solve_mod([r[:-1] for r in take], [r[-1] for r in take], p)
            except ValueError:
                continue
            bad = [i for i, r in enumerate(rows) if sum((a * b for a, b in zip(r, sol))) % p != r[-1]]
            if len(bad) == 3:
                solution = sol
                break
        E_require(solution is not None, 'No consensus congruence solution')
        residues.append(solution)
        mods.append(p)
        evidence.append({'p': p, 'residues': solution, 'bad_rows': bad})
    M = math.prod(mods)
    values = []
    for j in range(len(residues[0])):
        v = sum((row[j] * (M // p) * pow(M // p, -1, p) for row, p in zip(residues, mods))) % M
        E_require(all((v % p == row[j] for row, p in zip(residues, mods))), 'CRT reconstruction')
        values.append(v)
    ans = ','.join(map(str, values))
    E_require(hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256'], 'Congruence matrix hash')
    return (ans, {'tables': evidence, 'modulus_product': M, 'values': values})

def E_solve_split_codeword(obs):
    d = obs['observations.json']
    p = d['p']
    coeff, bad = C_berlekamp_welch(d['observations'], p, 10, 5)
    E_require(coeff[-1] == 1 and len(bad) == 5, 'Split polynomial monicity/errors')
    roots = [x for x in range(p) if C_poly_eval(coeff, x, p) == 0]
    E_require(len(roots) == 9, 'Polynomial does not have nine distinct roots')
    ans = ','.join(map(str, roots))
    E_require(hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256'], 'Split polynomial roots hash')
    return (ans, {'coefficients': coeff, 'roots': roots, 'bad_x': bad})

def E_solve_feedback_cell(obs):
    d = obs['observations.json']
    p = d['p']
    a, b = C_solve_mod([r[:2] for r in d['probes']], [r[2] for r in d['probes']], p)
    E_require(a != 0, 'Feedback update cannot be reversed')
    state = d['terminal']
    inv = pow(a, -1, p)
    for x in reversed(d['inputs']):
        state = (state - b * x) * inv % p
    ans = str(state)
    E_require(hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256'], 'Feedback initial-state hash')
    replay = state
    for x in d['inputs']:
        replay = (a * replay + b * x) % p
    E_require(replay == d['terminal'], 'Feedback replay')
    return (ans, {'a': a, 'b': b, 'initial': state, 'terminal': replay})

def E_solve_pendulum(obs):
    d = obs['sensor.json']
    impulses = d['impulses']
    T = len(impulses)
    velocities = np.arange(d['final_velocity_bounds'][0], d['final_velocity_bounds'][1] + 1, dtype=np.int64)
    solutions = []
    considered = 0
    for divisor in range(d['divisors'][0], d['divisors'][1] + 1):
        x = np.full(len(velocities), d['final_position'], dtype=np.int64)
        v = velocities.copy()
        positions = np.empty((T, len(v)), dtype=np.int64)
        for t in range(T - 1, -1, -1):
            positions[t] = x
            x = x - v
            v = v - impulses[t] + x // divisor
        keep = np.flatnonzero((x >= d['initial_x_bounds'][0]) & (x <= d['initial_x_bounds'][1]) & (v >= d['initial_v_bounds'][0]) & (v <= d['initial_v_bounds'][1]))
        considered += len(keep)
        for index in keep:
            for shift in range(d['clock_shifts'][0], d['clock_shifts'][1] + 1):
                ticks = [r['tick'] + shift for r in d['readings']]
                if min(ticks) < 0 or max(ticks) >= T:
                    continue
                px = positions[ticks, index]
                for gain in d['gain_options']:
                    biases = [r['sensor'] - gain * int(value) for r, value in zip(d['readings'], px)]
                    for bias, count in collections.Counter(biases).items():
                        if count != len(biases) - d['corrupt_count'] or not d['bias_bounds'][0] <= bias <= d['bias_bounds'][1]:
                            continue
                        bad = sorted((r['tick'] for r, value in zip(d['readings'], px) if gain * int(value) + bias != r['sensor']))
                        values = [int(x[index]), int(v[index]), divisor, int(velocities[index]), shift, gain, bias]
                        solutions.append((values, bad))
    E_require(len(solutions) == 1, f'Pendulum models: {len(solutions)}')
    values, bad = solutions[0]
    x, v, divisor, fv, shift, gain, bias = values
    positions = []
    for impulse in impulses:
        v = v + impulse - x // divisor
        x = x + v
        positions.append(x)
    E_require(x == d['final_position'] and v == fv, 'Pendulum forward terminal verification')
    for r in d['readings']:
        predicted = gain * positions[r['tick'] + shift] + bias
        E_require((predicted != r['sensor']) == (r['tick'] in bad), 'Pendulum corruption verification')
    ans = ','.join(map(str, values)) + '|' + ','.join(map(str, bad))
    return (ans, {'initial_x': values[0], 'initial_v': values[1], 'divisor': divisor, 'final_velocity': fv, 'clock_shift': shift, 'gain': gain, 'bias': bias, 'bad_ticks': bad, 'bounded_initial_candidates': considered, 'positions': positions})

def E_solve_postfix(obs):
    d = obs['experiments.json']
    names = ['ADD', 'SUB', 'MUL', 'XOR', 'ROL', 'MIX']

    def calc(a, b, op):
        if op == 'ADD':
            return a + b & 255
        if op == 'SUB':
            return a - b & 255
        if op == 'MUL':
            return a * b & 255
        if op == 'XOR':
            return a ^ b
        if op == 'ROL':
            k = b % 8
            return (a << k | a >> 8 - k) & 255
        if op == 'MIX':
            return 3 * a + 5 * b & 255
        raise ValueError(op)

    def run(expression, mapping):
        stack = []
        for item in expression:
            if isinstance(item, int):
                stack.append(item)
            else:
                E_require(len(stack) >= 2, 'Postfix stack underflow')
                b = stack.pop()
                a = stack.pop()
                stack.append(calc(a, b, mapping[item]))
        E_require(len(stack) == 1, 'Postfix stack not singleton')
        return stack[0]
    candidates = []
    for perm in itertools.permutations(names):
        mapping = dict(zip(d['operators'], perm))
        bad = []
        for i, row in enumerate(d['calibration']):
            if run(row['expression'], mapping) != row['result']:
                bad.append(i)
            if len(bad) > d['faults']:
                break
        if len(bad) != d['faults']:
            continue
        message = bytes((run(e, mapping) for e in d['program']))
        if zlib.crc32(message) != d['crc32']:
            continue
        candidates.append((mapping, bad, message))
    E_require(len(candidates) == 1, 'Postfix opcode permutation ambiguous')
    mapping, bad, msg = candidates[0]
    return (msg.decode('ascii') + '|' + ','.join((f'{tag}:{mapping[tag]}' for tag in sorted(mapping))), {'operators': mapping, 'bad_calibration_rows': bad, 'message': msg.decode('ascii'), 'crc32': d['crc32']})

def E_solve_erased_stripes(obs):
    d = obs['card.json']
    stripes = collections.defaultdict(dict)
    for name, blob in obs.items():
        if not isinstance(blob, bytes):
            continue
        E_require(len(blob) == 3 + d['block_bytes'] + 4, 'Shard length mismatch')
        E_require(zlib.crc32(blob[:-4]) == int.from_bytes(blob[-4:], 'big'), 'Shard CRC mismatch')
        stripe, lane = struct.unpack_from('>HB', blob)
        E_require(lane not in stripes[stripe], 'Duplicate stripe lane')
        stripes[stripe][lane] = blob[3:-4]
    raw = bytearray()
    recovered = []
    E_require(sorted(stripes) == list(range(d['stripes'])), 'Missing stripe')
    for stripe in range(d['stripes']):
        lanes = stripes[stripe]
        missing = set(range(d['data_lanes'] + 1)) - set(lanes)
        E_require(len(missing) == 1, 'Stripe does not have exactly one missing lane')
        lane = next(iter(missing))
        out = bytearray(d['block_bytes'])
        for block in lanes.values():
            for j, v in enumerate(block):
                out[j] ^= v
        lanes[lane] = bytes(out)
        recovered.append([stripe, lane])
        for lane in range(d['data_lanes']):
            raw.extend(lanes[lane])
    E_require(not any(raw[d['size']:]), 'Nonzero stripe padding')
    data = bytes(raw[:d['size']])
    E_require(hashlib.sha256(data).hexdigest() == d['archive_sha256'], 'Erased stripe archive hash')
    return (data[256:304].decode('ascii'), {'recovered_lanes': recovered, 'archive_sha256': d['archive_sha256'], 'reconstructed_hex': data.hex()})

def E_solve_cages(obs):
    d = obs['cages.json']
    n = d['size']
    full = (1 << n) - 1
    groups = [[y * n + x for x in range(n)] for y in range(n)] + [[y * n + x for y in range(n)] for x in range(n)]
    domains = [full] * (n * n)
    for cell, v in d['givens']:
        domains[cell] = 1 << v - 1
    cages = []
    for cage in d['cages']:
        cells = cage['cells']
        target = cage['sum']
        variants = []

        def generate(j, remaining, vals):
            if j == len(cells):
                if remaining == 0:
                    variants.append(vals[:])
                return
            left = len(cells) - j - 1
            cell = cells[j]
            for v in range(1, n + 1):
                if not domains[cell] >> v - 1 & 1 or not left <= remaining - v <= n * left:
                    continue
                if any((v == a and (cell // n == other // n or cell % n == other % n) for a, other in zip(vals, cells[:j]))):
                    continue
                generate(j + 1, remaining - v, vals + [v])
        generate(0, target, [])
        E_require(variants, 'Cage has no assignments')
        cages.append((cells, np.array([[1 << v - 1 for v in row] for row in variants], dtype=np.uint16)))
    solutions = []
    nodes = 0

    def propagate(ds, cs):
        while True:
            changed = False
            for group in groups:
                fixed = [ds[c] for c in group if ds[c].bit_count() == 1]
                if len(set(fixed)) != len(fixed):
                    return None
                occupied = 0
                for v in fixed:
                    occupied |= v
                for c in group:
                    if ds[c].bit_count() == 1:
                        continue
                    nv = ds[c] & ~occupied
                    if not nv:
                        return None
                    if nv != ds[c]:
                        ds[c] = nv
                        changed = True
                for k in range(n):
                    bit = 1 << k
                    places = [c for c in group if ds[c] & bit]
                    if not places:
                        return None
                    if len(places) == 1 and ds[places[0]] != bit:
                        ds[places[0]] = bit
                        changed = True
                for size in (2, 3):
                    small = [c for c in group if 1 < ds[c].bit_count() <= size]
                    for subset in itertools.combinations(small, size):
                        union = 0
                        for c in subset:
                            union |= ds[c]
                        if union.bit_count() < size:
                            return None
                        if union.bit_count() != size:
                            continue
                        for c in group:
                            if c in subset:
                                continue
                            nv = ds[c] & ~union
                            if not nv:
                                return None
                            if nv != ds[c]:
                                ds[c] = nv
                                changed = True
            newc = []
            for cells, patterns in cs:
                mask = np.array([ds[c] for c in cells], dtype=np.uint16)
                patterns = patterns[np.all(patterns & mask == patterns, axis=1)]
                if not len(patterns):
                    return None
                allowed = np.bitwise_or.reduce(patterns, axis=0)
                for c, a in zip(cells, allowed):
                    nv = ds[c] & int(a)
                    if not nv:
                        return None
                    if nv != ds[c]:
                        ds[c] = nv
                        changed = True
                newc.append((cells, patterns))
            cs = newc
            if not changed:
                return (ds, cs)

    def dfs(ds, cs):
        nonlocal nodes
        nodes += 1
        reduced = propagate(ds, cs)
        if reduced is None:
            return
        ds, cs = reduced
        opts = [(m.bit_count(), i) for i, m in enumerate(ds) if m.bit_count() > 1]
        if not opts:
            solution = [m.bit_length() for m in ds]
            if solution not in solutions:
                solutions.append(solution)
            return
        _, c = min(opts)
        m = ds[c]
        while m:
            b = m & -m
            m ^= b
            nd = ds[:]
            nd[c] = b
            dfs(nd, cs)
            if len(solutions) > 1:
                return
    dfs(domains[:], cages)
    E_require(len(solutions) == 1, f'Cipher cage solutions: {len(solutions)}')
    board = solutions[0]
    E_require(all((sorted((board[c] for c in g)) == list(range(1, n + 1)) for g in groups)), 'Latin row/column')
    E_require(all((sum((board[c] for c in row['cells'])) == row['sum'] for row in d['cages'])), 'Cage sum')
    return (''.join(map(str, board)), {'grid': [board[y * n:(y + 1) * n] for y in range(n)], 'search_nodes': nodes, 'solutions': len(solutions), 'cages_verified': len(cages)})

def E_solve_network(obs):
    d = obs['network.json']
    names = d['nodes']
    n = len(names)
    perm = []
    for j in range(n):
        counts = sorted(((sum((x[k] == y[j] for x, y in d['label_calibration'])), k) for k in range(n)))
        E_require(counts[-1][0] > counts[-2][0], 'Network label calibration tie')
        perm.append(counts[-1][1])
    E_require(len(set(perm)) == n, 'Network label map is not a permutation')
    bad_labels = [i for i, (x, y) in enumerate(d['label_calibration']) if [x[k] for k in perm] != y]
    E_require(len(bad_labels) == 2, 'Network label fault count')
    X = np.array([r['probe'] for r in d['probe_tests']], dtype=np.int64)
    Y = np.array([r['measured'] for r in d['probe_tests']], dtype=np.int64)
    rng = random.Random(89273)
    adj = [None] * n
    bad_channels = {}
    for j, canonical in enumerate(perm):
        found = None
        for trial in range(5000):
            take = rng.sample(range(len(X)), n)
            try:
                fit = np.linalg.solve(X[take].astype(float), Y[take, j])
            except np.linalg.LinAlgError:
                continue
            if not np.all(np.isfinite(fit)):
                continue
            coeff = np.rint(fit).astype(np.int64)
            if max(abs(fit - coeff)) > 1e-07 or np.any((coeff < 0) | (coeff > 1)) or coeff[canonical]:
                continue
            bad = np.flatnonzero(X @ coeff != Y[:, j]).tolist()
            if len(bad) <= d['max_corrupt_per_channel']:
                found = coeff
                break
        E_require(found is not None, f'No binary network row for exported channel {j}')
        adj[canonical] = found.tolist()
        bad_channels[str(j)] = bad
    E_require(all((adj[i][j] == adj[j][i] for i in range(n) for j in range(n))), 'Network not undirected')
    edges = sorted((f'{names[i]}>{names[j]}' for i in range(n) for j in range(i + 1, n) if adj[i][j]))
    return (','.join(edges) + '|' + ','.join(map(str, perm)), {'edges': edges, 'exported_to_canonical': perm, 'adjacency': adj, 'bad_label_rows': bad_labels, 'bad_probe_rows_per_exported_channel': bad_channels})

def E_solve_adjacent(obs):
    d = obs['observations.json']
    mapping = {}
    for x, a, b in d['probes']:
        E_require(a not in mapping or mapping[a] == b, 'Adjacent powers contradiction')
        mapping[a] = b
    E_require(len(mapping) == 43 and set(mapping) == set(mapping.values()), 'Incomplete 43-label permutation')
    inverse = {v: k for k, v in mapping.items()}
    opts = []
    for exponent in range(43):
        okay = True
        for x, a, b in d['probes']:
            y = x
            for _ in range(exponent):
                y = mapping[y]
            if y != a:
                okay = False
                break
        if okay:
            opts.append(exponent)
    E_require(len(opts) == 1, 'Adjacent power exponent ambiguous')
    start = next(iter(mapping))
    visited = []
    v = start
    while v not in visited:
        visited.append(v)
        v = mapping[v]
    E_require(v == start and len(visited) == 43, 'Permutation is not a single 43-cycle')
    values = [inverse[x] for x in d['target']]
    ans = ','.join(map(str, values))
    E_require(hashlib.sha256(ans.encode()).hexdigest() == d['answer_sha256'], 'Adjacent powers hash')
    return (ans, {'power_k_mod_43': opts[0], 'cycle': visited, 'preimages': values})

def E_solve_feedback_alias(obs):
    d = obs['observations.json']
    p = 251
    candidates = []
    for period in range(5, 11):
        for a in range(p):
            buckets = [[] for _ in range(period)]
            for msg, cipher in d['probes']:
                for i in range(1, len(msg)):
                    buckets[i % period].append((cipher[i] - msg[i] - a * cipher[i - 1]) % p)
            key = [collections.Counter(vals).most_common(1)[0][0] for vals in buckets]
            residual = sum((sum((v != key[j] for v in vals)) for j, vals in enumerate(buckets)))
            if residual > 2:
                continue
            if a:
                ivs = [(cipher[0] - msg[0] - key[0]) * pow(a, -1, p) % p for msg, cipher in d['probes']]
                iv = collections.Counter(ivs).most_common(1)[0][0]
            else:
                iv = 0
            bad = []
            for n, (msg, cipher) in enumerate(d['probes']):
                prev = iv
                for i, m in enumerate(msg):
                    prev = (m + key[i % period] + a * prev) % p
                    if prev != cipher[i]:
                        bad.append([n, i])
            if len(bad) != 1:
                continue
            out = []
            prev = iv
            for i, c in enumerate(d['target']):
                out.append((c - key[i % period] - a * prev) % p)
                prev = c
            if not all((v < 128 for v in out)):
                continue
            raw = bytes(out)
            if hashlib.sha256(raw).hexdigest() == d['answer_sha256']:
                candidates.append((raw.decode('ascii'), {'period': period, 'multiplier': a, 'iv': iv, 'key': key, 'bad_cells': bad}))
    E_require(candidates and len({a for a, e in candidates}) == 1, 'Feedback plaintext is not unique')
    return (candidates[0][0], {'representative': candidates[0][1], 'equivalent_models': [e for a, e in candidates]})

def require(condition, message):
    if not condition:
        raise ValueError(message)

def canonical_previous(answers):
    require(all(isinstance(x, str) for x in answers), "Canonical answers must be strings")
    return "\n".join(answers).encode("utf-8")

def decrypt_record(ciphertext, sequence, previous, domain=b"CR"):
    key_stream = hashlib.shake_256(domain + sequence.to_bytes(4, "big") + previous).digest(len(ciphertext))
    compressed = bytes(a ^ b for a, b in zip(ciphertext, key_stream))
    inflater = zlib.decompressobj()
    plain = inflater.decompress(compressed) + inflater.flush()
    require(inflater.eof and not inflater.unused_data and not inflater.unconsumed_tail,
            "Incomplete zlib stream or trailing bytes")
    return plain

def json_default(value):
    if isinstance(value, np.ndarray):
        return value.tolist()
    if isinstance(value, np.generic):
        return value.item()
    if isinstance(value, (tuple, set)):
        return list(value)
    raise TypeError(f"Not JSON serializable: {type(value).__name__}")

def write_json(path, obj):
    path.write_text(json.dumps(obj, indent=2, ensure_ascii=True, default=json_default)+"\n",
                    encoding="utf-8")

def X_solve_spectrum(obs):
    """Exact weighted four-coloring with domain propagation and cost bounds."""
    d=obs["spectrum-graph.json"]
    costs=d["costs"]; n=len(costs)
    adj=[set() for _ in range(n)]
    for a,b in d["edges"]:
        adj[a].add(b);adj[b].add(a)
    best=(float("inf"), ())
    nodes=0
    def visit(colors,domains,cost,left):
        nonlocal best,nodes
        nodes+=1
        lower=cost+sum(min(costs[v][c] for c in range(4) if domains[v]>>c&1) for v in left)
        if lower>best[0]: return
        if not left:
            candidate=(cost,tuple(colors))
            if candidate<best: best=candidate
            return
        v=min(left,key=lambda v:(domains[v].bit_count(),-sum(u in left for u in adj[v]),v))
        rem=left-{v}
        for c in sorted((c for c in range(4) if domains[v]>>c&1),key=lambda c:(costs[v][c],c)):
            newdom=domains[:]
            possible=True
            for u in adj[v]&rem:
                newdom[u]&=~(1<<c)
                if not newdom[u]: possible=False;break
            if possible:
                colors[v]=c
                visit(colors,newdom,cost+costs[v][c],rem)
        colors[v]=-1
    visit([-1]*n,[15]*n,0,set(range(n)))
    require(best[0]<float("inf"),"No four-coloring")
    total,colors=best
    require(all(colors[a]!=colors[b] for a,b in d["edges"]),"Color conflict")
    require(total==sum(costs[i][c] for i,c in enumerate(colors)),"Cost mismatch")
    return str(total)+"|"+"".join(map(str,colors)),{"cost":total,"colors":colors,"search_nodes":nodes}

def X_vm_run(initial, program, mapping, reverse=False, odd_mode="or"):
    state=list(initial)
    for opcode,a,b in (reversed(program) if reverse else program):
        op=mapping[opcode]
        if op=="XOR": state[a]^=b
        elif op=="ADD": state[a]=(state[a]+(-b if reverse else b))&255
        elif op=="ROL":
            r=(-b if reverse else b)%8
            state[a]=((state[a]<<r)|(state[a]>>(8-r)))&255
        elif op=="SWAP": state[a],state[b]=state[b],state[a]
        elif op=="MIX":
            require(not reverse or a!=b,"Noninvertible aliased MIX")
            state[a]=(state[a]+(-state[b] if reverse else state[b]))&255
        elif op=="MUL":
            k=(b|1) if odd_mode=="or" else 2*b+1
            state[a]=state[a]*(pow(k,-1,256) if reverse else k)&255
        elif op=="XORMIX":
            require(not reverse or a!=b,"Noninvertible aliased XORMIX")
            state[a]^=state[b]
        else: raise ValueError("Unknown opcode")
    return state

def X_solve_packed(obs):
    d=obs["assembler-fixtures.json"]
    fixtures=[(f["logical"],bytes.fromhex(f["packed"])) for f in d["fixtures"]]
    order=[];masks=[]
    for s in range(3):
        opts=[]
        for j in range(3):
            mask,count=Counter(a[j]^b[s] for a,b in fixtures).most_common(1)[0]
            opts.append((count,j,mask))
        count,j,mask=max(opts)
        require(count>len(fixtures)//2,"No assembler consensus")
        order.append(j);masks.append(mask)
    require(len(set(order))==3,"Invalid field permutation")
    def decode(raw):
        require(len(raw)%3==0,"Partial instruction")
        out=[]
        for i in range(0,len(raw),3):
            logical=[0]*3
            for s,j in enumerate(order): logical[j]=raw[i+s]^masks[s]
            out.append(logical)
        return out
    bad=[i for i,(a,b) in enumerate(fixtures) if decode(b)[0]!=a]
    require(len(bad)==d["faults"],"Incorrect assembler fault count")
    d=obs["compound-traces.json"]; n=d["registers"]
    traces=[(bytes.fromhex(t["before"]),decode(bytes.fromhex(t["packed_stream"])),
             bytes.fromhex(t["exported_after"])) for t in d["traces"]]
    export=[]
    for slot in range(n):
        counts=[sum(a[src]==b[slot] for a,p,b in traces) for src in range(n)]
        src=max(range(n),key=lambda k:counts[k])
        require(counts[src]>len(traces)//2,"No export consensus")
        export.append(src)
    require(len(set(export))==n,"Invalid export permutation")
    def unexport(out):
        a=[0]*n
        for s,j in enumerate(export): a[j]=out[s]
        return a
    traces=[(a,p,unexport(b)) for a,p,b in traces]
    codes=sorted({op for a,p,b in traces for op,x,y in p})
    names=("XOR","ADD","ROL","SWAP","MIX","MUL","XORMIX")
    mappings=[]
    for perm in itertools.permutations(names):
        m=dict(zip(codes,perm))
        try:
            if all(X_vm_run(a,p,m)==b for a,p,b in traces): mappings.append(m)
        except IndexError: pass
    require(len(mappings)==1,"Opcode mapping not unique")
    mapping=mappings[0]
    program=decode(obs["program.bin"])
    terminal=unexport(bytes.fromhex(obs["terminal.json"]["exported"]))
    initial=X_vm_run(terminal,program,mapping,True)
    require(X_vm_run(initial,program,mapping)==terminal,"VM replay failed")
    answer="|".join([bytes(initial).hex(),",".join(map(str,order)),",".join(map(str,masks)),
                     ",".join(map(str,export)),",".join(f"{c}:{mapping[c]}" for c in codes)])
    return answer,{"initial":bytes(initial).hex(),"field_order":order,"xor_masks":masks,
                   "export_permutation":export,"opcodes":mapping,"bad_fixture_indices":bad,
                   "traces_verified":len(traces),"instructions":len(program)}

def X_solve_labyrinth(obs):
    import heapq
    d=obs["labyrinth.json"]; rows=d["rows"]; h=len(rows); w=len(rows[0])
    tiles={r*w+c:ch for r,line in enumerate(rows) for c,ch in enumerate(line) if ch!="#"}
    start=next(i for i,c in tiles.items() if c=="S")
    goal=next(i for i,c in tiles.items() if c=="X")
    moves=(("D",w),("L",-1),("R",1),("U",-w),("W",0))
    # A state contains position, permanently picked keys, permanently opened
    # doors, switch bits, and arrival time modulo five.
    initial=(start,0,0,0,0)
    best={initial:(0,"")}; queue=[(0,"",initial)]; popped=0
    while queue:
        tick,path,state=heapq.heappop(queue)
        if best.get(state)!=(tick,path): continue
        popped+=1
        pos,picked,opened,switches,phase=state
        if pos==goal:
            require((picked,opened,switches)==(7,7,15),"Invalid terminal state")
            return f"{tick}|{path}",{"time":tick,"moves":path,"visited_states":popped,
                                    "discovered_states":len(best),"goal_state":state}
        for move,delta in moves:
            dest=pos+delta
            if dest not in tiles: continue
            if move in ("L","R") and dest//w!=pos//w: continue
            ch=tiles[dest]
            nt=tick+(3 if move!="W" and ch=="~" else 1)
            if nt>d["time_limit"]: continue
            pk,op,sw=picked,opened,switches
            if move!="W":
                if ch in "abc": pk|=1<<(ord(ch)-ord("a"))
                elif ch in "ABC":
                    bit=1<<(ord(ch)-ord("A"))
                    if not op&bit:
                        if not pk&bit: continue
                        op|=bit
                elif ch in "1234": sw^=1<<(int(ch)-1)
                elif ch=="!" and sw!=15: continue
                elif ch=="%" and sw&5!=5: continue
                elif ch=="?" and nt%5 not in (0,1): continue
                elif ch=="X" and (pk,op,sw)!=(7,7,15): continue
            ns=(dest,pk,op,sw,nt%5); pair=(nt,path+move)
            if ns not in best or pair<best[ns]:
                best[ns]=pair
                heapq.heappush(queue,(pair[0],pair[1],ns))
    raise ValueError("No valid route before time limit")

def X_solve_factory(obs):
    """Exhaustive lexicographic dispatch search with admissible makespan bounds."""
    d=obs["job-shop.json"]; jobs=d["jobs"]; nj=len(jobs); nm=d["machines"]
    count=sum(map(len,jobs))
    best=10**9; best_path=None; nodes=0; seen=set()
    remaining_job=[[sum(t for m,t in job[k:]) for k in range(len(job)+1)] for job in jobs]
    def dfs(progress,jready,mready,path):
        nonlocal best,best_path,nodes
        nodes+=1
        rem=[0]*nm
        for j,k in enumerate(progress):
            for m,t in jobs[j][k:]: rem[m]+=t
        lower=max([jready[j]+remaining_job[j][progress[j]] for j in range(nj)]
                  +[mready[m]+rem[m] for m in range(nm)])
        if lower>=best: return
        if len(path)==count:
            best=lower;best_path=path
            return
        key=(progress,jready,mready)
        if key in seen: return
        seen.add(key)
        for j in range(nj):
            k=progress[j]
            if k==len(jobs[j]): continue
            m,t=jobs[j][k]; end=max(jready[j],mready[m])+t
            pp=list(progress);pp[j]+=1
            jj=list(jready);jj[j]=end
            mm=list(mready);mm[m]=end
            dfs(tuple(pp),tuple(jj),tuple(mm),path+(j,))
    dfs((0,)*nj,(0,)*nj,(0,)*nm,())
    require(best_path is not None,"No dispatch")
    prog=[0]*nj;jr=[0]*nj;mr=[0]*nm;timeline=[]
    for j in best_path:
        k=prog[j];m,t=jobs[j][k];start=max(jr[j],mr[m]);end=start+t
        timeline.append({"job":j,"operation":k,"machine":m,"start":start,"end":end})
        prog[j]+=1;jr[j]=end;mr[m]=end
    require(max(mr)==best,"Schedule replay mismatch")
    return str(best)+"|"+",".join(map(str,best_path)),{
        "makespan":best,"dispatch":best_path,"timeline":timeline,"search_nodes":nodes,
        "distinct_states":len(seen)}

def X_solve_itinerary(obs):
    from functools import lru_cache
    d=obs["itinerary.json"]; cost=d["costs"]; n=len(cost)
    prerequisites=[0]*n
    for a,b in d["precedence"]: prerequisites[b]|=1<<a
    full=(1<<n)-1
    @lru_cache(None)
    def dp(pos,mask):
        if mask==full:
            return (0,()) if pos==n-1 else (10**15,())
        best=(10**15,())
        for nxt in range(1,n):
            bit=1<<nxt
            if mask&bit or cost[pos][nxt] is None or prerequisites[nxt]&~mask: continue
            if nxt==n-1 and mask|bit!=full: continue
            value,path=dp(nxt,mask|bit)
            candidate=(cost[pos][nxt]+value,(nxt,)+path)
            if candidate<best: best=candidate
        return best
    value,suffix=dp(0,1);path=(0,)+suffix
    require(value<10**15 and len(path)==n and len(set(path))==n,"No Hamiltonian itinerary")
    require(all(path.index(a)<path.index(b) for a,b in d["precedence"]),"Precedence failed")
    require(sum(cost[a][b] for a,b in zip(path,path[1:]))==value,"Itinerary fee failed")
    return f"{value}|"+",".join(map(str,path)),{"cost":value,"path":path,"dp_states":dp.cache_info().currsize}

def X_solve_clockwork_oracle(obs):
    d=obs["calibration.json"]
    traces=[(bytes.fromhex(t["before"]),t["instructions"],bytes.fromhex(t["exported_after"]))
            for t in d["compound_traces"]]
    n=len(traces[0][0]); export=[]
    for slot in range(n):
        votes=[sum(a[src]==b[slot] for a,p,b in traces) for src in range(n)]
        src=max(range(n),key=lambda j:votes[j])
        require(votes[src]>len(traces)//2,"No register bus consensus")
        export.append(src)
    require(len(set(export))==n,"Register bus is not a permutation")
    def unexport(vals):
        out=[0]*n
        for slot,src in enumerate(export): out[src]=vals[slot]
        return out
    traces=[(a,p,unexport(b)) for a,p,b in traces]
    codes=sorted({op for a,p,b in traces for op,x,y in p})
    mappings=[]
    for perm in itertools.permutations(("XOR","ADD","ROL","SWAP","MIX","MUL","XORMIX")):
        m=dict(zip(codes,perm))
        try:
            if all(X_vm_run(a,p,m)==b for a,p,b in traces): mappings.append(m)
        except IndexError: pass
    require(len(mappings)==1,"Opcode mapping not unique")
    mapping=mappings[0];p=obs["program.json"]
    terminal=unexport(bytes.fromhex(p["exported_terminal"]))
    initial=X_vm_run(terminal,p["instructions"],mapping,True)
    require(X_vm_run(initial,p["instructions"],mapping)==terminal,"Reversed VM replay failed")
    answer=bytes(initial).hex()+"|"+",".join(map(str,export))+"|"+",".join(f"{k}:{mapping[k]}" for k in codes)
    return answer,{"initial":bytes(initial).hex(),"export_permutation":export,"opcodes":mapping,
                   "traces_verified":len(traces),"instructions":len(p["instructions"])}

def X_solve_root(obs):
    d=obs["observations.json"];p=d["p"]
    x=np.arange(p,dtype=np.int64);y=np.zeros(p,dtype=np.int64)
    require(p*p<2**63,"Field exceeds int64 polynomial evaluation bound")
    for c in reversed(d["coefficients"]): y=(y*x+c)%p
    roots=np.flatnonzero(y==0).tolist()
    require(len(roots)==len(d["coefficients"])-1,"Polynomial did not split distinctly")
    coeff=[1]
    for r in roots: coeff=C_poly_mul(coeff,[-r%p,1],p)
    require(coeff==d["coefficients"],"Factored polynomial mismatch")
    answer=",".join(map(str,roots))
    require(hashlib.sha256(answer.encode()).hexdigest()==d["answer_sha256"],"Root answer hash")
    return answer,{"roots":roots,"reconstructed_coefficients":coeff}

def X_recover_gate_schedules(data):
    obj = data["gate-experiments.json"]
    low, high = obj["period_range"]
    result = {}
    for gate in obj["gates"]:
        candidates = []
        for period in range(low, high + 1):
            for phase in range(period):
                for span in range(1, period):
                    errors = sum(
                        int((tick - phase) % period < span) != observed
                        for tick, observed in gate["observations"]
                    )
                    if errors == gate["faults"]:
                        candidates.append((period, phase, span))
        if len(candidates) != 1:
            raise ValueError("Gate schedule is not uniquely determined")
        result[gate["gate"]] = candidates[0]
    return ";".join(
        "%s:%d,%d,%d" % ((name,) + result[name])
        for name in sorted(result)
    )

def X_blackout_answer(data):
    """Exact branch-and-bound over this instance's forward-only route graph."""
    schedule_text = X_recover_gate_schedules(data)
    schedules = {}
    for item in schedule_text.split(";"):
        name, numbers = item.split(":")
        schedules[name] = tuple(map(int, numbers.split(",")))
    network = data["network.json"]
    node_index = {node: i for i, node in enumerate(network["nodes"])}
    adjacent = collections.defaultdict(list)
    for edge in network["edges"]:
        if node_index[edge[1]] >= node_index[edge[2]]:
            raise ValueError("This exact solver expects a forward-only DAG")
        adjacent[edge[1]].append(edge)
    target = network["nodes"][-1]
    lower = {target: 0}
    for node in reversed(network["nodes"][:-1]):
        lower[node] = min(
            (e[3] + lower[e[2]] for e in adjacent[node]), default=10**9)
    for edges in adjacent.values():
        edges.sort(key=lambda e: (e[3] + lower[e[2]], e[2], e[0]))

    best = (10**9, 10**9, (), "")
    required_checkpoints = (1 << len(network["checkpoints"])) - 1

    def search(node, tick, cost, energy, risk, colors, checkpoints,
               last_color, used, route, voucher):
        nonlocal best
        if (tick > network["deadline"] or energy > network["energy"]
                or risk > network["risk"]):
            return
        optimistic = cost + lower[node] - (0 if used else network["permit_discount"])
        if optimistic > best[0]:
            return
        for j, checkpoint in enumerate(network["checkpoints"]):
            if not (checkpoints >> j) & 1 and node_index[node] > node_index[checkpoint]:
                return
        if node == target:
            if checkpoints == required_checkpoints and colors == 15 and used:
                best = min(best, (cost, tick, route, voucher))
            return
        for edge in adjacent[node]:
            ident, _, dest, toll, duration, en, ri, color, gate = edge
            period, phase, span = schedules[gate]
            remainder = (tick - phase) % period
            departure = tick if remainder < span else tick + period - remainder
            next_checkpoints = checkpoints
            for j, checkpoint in enumerate(network["checkpoints"]):
                if dest == checkpoint:
                    next_checkpoints |= 1 << j
            fee = network["change_fee"] if last_color is not None and last_color != color else 0
            choices = [False]
            if not used and checkpoints & 1 and color == network["permit_color"]:
                choices.insert(0, True)
            for redeem in choices:
                edge_cost = max(0, toll - network["permit_discount"]) if redeem else toll
                next_cost = cost + edge_cost + fee
                if next_cost > best[0]:
                    continue
                search(dest, departure + duration, next_cost, energy + en, risk + ri,
                       colors | (1 << color), next_checkpoints, color, used or redeem,
                       route + (dest,), ident if redeem else voucher)

    start = network["nodes"][0]
    search(start, 0, 0, 0, 0, 0, 0, None, False, (start,), "")
    if best[0] == 10**9:
        raise ValueError("No valid route")
    cost, arrival, route, voucher = best
    return "%s|%s|%s|%d|%d" % (
        schedule_text, ">".join(route), voucher, cost, arrival)

def X_solve_blackout(obs):
    answer=X_blackout_answer(obs)
    sched,path,voucher,cost,arrival=answer.split("|")
    schedules={part.split(":")[0]:list(map(int,part.split(":")[1].split(","))) for part in sched.split(";")}
    route=path.split(">");net=obs["network.json"]
    edges={(e[1],e[2]):e for e in net["edges"]}
    require(len(edges)==len(net["edges"]),"Parallel edges need explicit route IDs")
    t=0;fee=0;energy=0;risk=0;colors=0;last=None;used=False;timeline=[]
    for a,b in zip(route,route[1:]):
        ident,_,_,toll,dur,en,ri,col,g=edges[a,b]
        p,phase,span=schedules[g]
        rem=(t-phase)%p;dep=t if rem<span else t+p-rem
        redeem=ident==voucher
        if redeem:
            require(not used and net["checkpoints"][0] in route[:route.index(a)+1]
                    and col==net["permit_color"],"Illegal voucher use")
            used=True
        pay=(max(0,toll-net["permit_discount"]) if redeem else toll)
        pay+=net["change_fee"] if last is not None and last!=col else 0
        fee+=pay;t=dep+dur;energy+=en;risk+=ri;colors|=1<<col;last=col
        timeline.append({"edge":ident,"departure":dep,"arrival":t,"paid":pay,"redeemed":redeem})
    require(fee==int(cost) and t==int(arrival),"Blackout cost/time replay mismatch")
    require(used and colors==15 and all(c in route for c in net["checkpoints"]),"Blackout missing requirement")
    require(t<=net["deadline"] and energy<=net["energy"] and risk<=net["risk"],"Blackout budget exceeded")
    bad={}
    for g in obs["gate-experiments.json"]["gates"]:
        p,a,s=schedules[g["gate"]]
        bad[g["gate"]]=sorted(t for t,y in g["observations"] if int((t-a)%p<s)!=y)
        require(len(bad[g["gate"]])==g["faults"],"Gate fault mismatch")
    return answer,{"schedules":schedules,"bad_observation_ticks":bad,"route":route,"voucher":voucher,
                   "cost":fee,"arrival":t,"energy":energy,"risk":risk,"timeline":timeline}

def X_solve_matching(obs):
    left=obs["left-register.json"]["records"];d=obs["right-register.json"]
    right=d["records"];cal=d["calibration"];n=len(cal[0][0]);transform=[]
    for slot in range(n):
        choices=[]
        for axis in range(n):
            for sign in (-1,1):
                offset,count=Counter(b[slot]-sign*a[axis] for a,b in cal).most_common(1)[0]
                choices.append((count,axis,sign,offset))
        count,axis,sign,offset=max(choices)
        require(count>=len(cal)-d["calibration_faults"],"Axis consensus insufficient")
        transform.append((axis,sign,offset))
    require(len({x[0] for x in transform})==n,"Axis mapping not a permutation")
    def apply(a): return [sign*a[axis]+offset for axis,sign,offset in transform]
    bad=[i for i,(a,b) in enumerate(cal) if apply(a)!=b]
    require(len(bad)==d["calibration_faults"],"Calibration fault count")
    choices={}
    faults={}
    for l in left:
        expected=apply(l["signature"]);opts=[]
        for r in right:
            badchannels=[i for i,(a,b) in enumerate(zip(expected,r["signature"])) if a!=b]
            if len(badchannels)==d["record_faults_per_signature"]:
                opts.append(r["id"]);faults[l["id"],r["id"]]=badchannels
        choices[l["id"]]=opts
    solutions=[]
    def rec(remaining,used,matched):
        if len(solutions)>1: return
        if not remaining: solutions.append(dict(matched));return
        l=min(remaining,key=lambda l:sum(r not in used for r in choices[l]))
        for r in sorted(choices[l]):
            if r in used: continue
            matched[l]=r
            rec(remaining-{l},used|{r},matched)
            del matched[l]
    rec(set(choices),set(),{})
    require(len(solutions)==1,"Registry matching not unique")
    match=solutions[0]
    answer=",".join(f"{l}:{match[l]}" for l in sorted(match))
    return answer,{"axis_transform":transform,"bad_calibration_indices":bad,"matching":match,
                   "bad_output_channels":{l:faults[l,r] for l,r in match.items()}}

def X_solve_budget(obs):
    d=obs["budgets.json"];items=sorted(d["items"],key=lambda x:x["id"]);budget=d["budgets"]
    split=len(items)//2
    def subsets(part):
        out=[((0,0,0),0,0)]
        for i,item in enumerate(part):
            extra=[]
            for costs,val,mask in out:
                c=tuple(a+b for a,b in zip(costs,item["costs"]))
                if all(a<=b for a,b in zip(c,budget)):
                    extra.append((c,val+item["value"],mask|(1<<i)))
            out+=extra
        return out
    left=subsets(items[:split]);right=subsets(items[split:])
    rc=np.array([x[0] for x in right],dtype=np.int64)
    rv=np.array([x[1] for x in right],dtype=np.int64)
    best=(-1,())
    for lc,lv,lmask in left:
        remaining=np.array(budget)-lc
        feasible=np.all(rc<=remaining,axis=1)
        eligible=np.flatnonzero(feasible)
        if not len(eligible):continue
        vmax=int(rv[eligible].max());total=lv+vmax
        if total<best[0]:continue
        for ri in eligible[rv[eligible]==vmax]:
            rmask=right[int(ri)][2]
            ids=tuple(item["id"] for i,item in enumerate(items)
                      if ((lmask>>i)&1 if i<split else (rmask>>(i-split))&1))
            if total>best[0] or ids<best[1]:best=(total,ids)
    value,selected=best
    chosen=[x for x in items if x["id"] in selected]
    sums=[sum(x["costs"][i] for x in chosen) for i in range(3)]
    require(all(a<=b for a,b in zip(sums,budget)) and sum(x["value"] for x in chosen)==value,
            "Budget solution verification failed")
    return str(value)+"|"+",".join(selected),{"value":value,"selected":selected,"costs":sums,
                                            "left_subsets":len(left),"right_subsets":len(right)}

def X_solve_placement(obs):
    """Exact quadratic assignment with Hungarian and pair-distance lower bounds."""
    from scipy.optimize import linear_sum_assignment
    d=obs["placement.json"];fixed=d["placement"];dist=d["distance"];inter=d["interaction"];n=len(fixed)
    require(all(dist[i][j]==sum(abs(a-b) for a,b in zip(d["sites"][i],d["sites"][j]))
                for i in range(n) for j in range(n)),"Distance matrix is not Manhattan")
    require(all(inter[i][j]==inter[j][i] and inter[i][j]>=0 for i in range(n) for j in range(n)),
            "Expected symmetric nonnegative interactions")
    best=10**15; solutions=[];nodes=0
    def dfs(remaining,sites,assigned,cost):
        nonlocal best,solutions,nodes
        nodes+=1
        if not remaining:
            vector=tuple(assigned[i] for i in range(n))
            if cost<best:best=cost;solutions=[vector]
            elif cost==best:solutions.append(vector)
            return
        if cost>=best:return
        rows=[]
        for i in remaining:
            row=[]
            for s in sites:
                if fixed[i][s] is None:row.append(10**12);continue
                incremental=fixed[i][s]+sum(inter[i][j]*dist[s][t] for j,t in assigned.items())
                pair_bound=0
                for j in remaining:
                    if j==i or not inter[i][j]:continue
                    options=[dist[s][t] for t in sites if t!=s and fixed[j][t] is not None]
                    if not options: pair_bound=10**12;break
                    pair_bound+=inter[i][j]*min(options)
                row.append(2*incremental+pair_bound)
            rows.append(row)
        matrix=np.array(rows,dtype=np.int64)
        ri,ci=linear_sum_assignment(matrix)
        bound=sum(int(matrix[i,j]) for i,j in zip(ri,ci))
        if 2*cost+bound>2*best:return
        if any(matrix[i,j]>=10**12 for i,j in zip(ri,ci)):return
        i=min(remaining,key=lambda i:(sum(fixed[i][s] is not None for s in sites),
                                     -sum(inter[i][j] for j in remaining),i))
        opts=[]
        for s in sites:
            if fixed[i][s] is not None:
                inc=fixed[i][s]+sum(inter[i][j]*dist[s][t] for j,t in assigned.items())
                opts.append((inc,s))
        rem=tuple(j for j in remaining if j!=i)
        for inc,s in sorted(opts):
            assigned[i]=s
            dfs(rem,tuple(t for t in sites if t!=s),assigned,cost+inc)
            del assigned[i]
    dfs(tuple(range(n)),tuple(range(n)),{},0)
    require(len(solutions)==1,"Placement optimum not unique")
    vector=solutions[0]
    value=sum(fixed[i][vector[i]] for i in range(n))+sum(
        inter[i][j]*dist[vector[i]][vector[j]] for i in range(n) for j in range(i+1,n))
    require(value==best,"Quadratic objective replay")
    return ",".join(map(str,vector))+f"|{best}",{"sites":vector,"cost":best,"optimum_count":len(solutions),
                                               "search_nodes":nodes}

def X_solve_reservoir(obs):
    """Integral min-cost flow by exact shortest augmenting paths."""
    d=obs["reservoir.json"];n=d["nodes"];source=0;sink=n-1;edges=d["edges"]
    graph=[[] for _ in range(n)];refs=[]
    for ident,u,v,cap,cost in edges:
        ui=len(graph[u]);vi=len(graph[v])
        graph[u].append([v,vi,cap,cost])
        graph[v].append([u,ui,0,-cost])
        refs.append((u,ui,cap))
    sent=0;augmentations=[]
    while sent<d["demand"]:
        dist=[10**30]*n;dist[source]=0;prev=[None]*n
        for _ in range(n-1):
            changed=False
            for u in range(n):
                if dist[u]==10**30:continue
                for j,(v,rev,cap,cost) in enumerate(graph[u]):
                    if cap>0 and dist[v]>dist[u]+cost:
                        dist[v]=dist[u]+cost;prev[v]=(u,j);changed=True
            if not changed:break
        require(prev[sink] is not None,"Insufficient network capacity")
        delta=d["demand"]-sent;v=sink;path=[]
        while v!=source:
            u,j=prev[v];delta=min(delta,graph[u][j][2]);path.append((u,j));v=u
        for u,j in path:
            v,rev,cap,cost=graph[u][j]
            graph[u][j][2]-=delta;graph[v][rev][2]+=delta
        sent+=delta
        augmentations.append({"units":delta,"marginal_cost":dist[sink]})
    flows=[cap-graph[u][j][2] for u,j,cap in refs]
    balance=[0]*n
    for flow,(_,u,v,cap,cost) in zip(flows,edges):
        require(0<=flow<=cap,"Flow outside capacity")
        balance[u]-=flow;balance[v]+=flow
    require(balance==[-d["demand"]]+[0]*(n-2)+[d["demand"]],"Flow conservation")
    total=sum(f*e[4] for f,e in zip(flows,edges))
    # Super-source Bellman-Ford potentials certify no negative residual cycle.
    potentials=[0]*n
    for iteration in range(n):
        changed=False
        for u in range(n):
            for v,rev,cap,cost in graph[u]:
                if cap>0 and potentials[v]>potentials[u]+cost:
                    potentials[v]=potentials[u]+cost;changed=True
        if not changed:break
    require(not changed,"Negative residual cycle: flow is not optimal")
    require(all(cost+potentials[u]-potentials[v]>=0
                for u in range(n) for v,rev,cap,cost in graph[u] if cap>0),
            "Invalid min-cost flow potential certificate")
    positives={e[0]:f for e,f in zip(edges,flows) if f}
    answer=str(total)+"|"+",".join(f"{i}:{positives[i]}" for i in sorted(positives))
    return answer,{"total_cost":total,"positive_flows":positives,"flow_balance":balance,
                   "augmentations":augmentations,"residual_potentials":potentials}

def X_solve_severance(obs):
    d=obs["partition.json"];n=d["vertices"];k=d["left_size"]
    quotas=[(sum(1<<v for v in q["vertices"]),q["left_count"]) for q in d["quotas"]]
    best=(10**15,());feasible=0
    for rest in itertools.combinations(range(1,n),k-1):
        left=(0,)+rest;mask=sum(1<<v for v in left)
        if not all((mask&q).bit_count()==wanted for q,wanted in quotas):continue
        feasible+=1
        cut=sum(weight for a,b,weight in d["edges"] if ((mask>>a)^(mask>>b))&1)
        best=min(best,(cut,left))
    require(feasible>0,"No quota-satisfying partition")
    cost,left=best
    return str(cost)+"|"+",".join(map(str,left)),{"cost":cost,"left":left,
        "right":[v for v in range(n) if v not in left],"feasible_partitions_checked":feasible}

def X_solve_subset(obs):
    d=obs["observations.json"];weights=d["weights"];n=len(weights);mid=n//2;k=15
    def enumerate_half(start,stop):
        length=stop-start;size=1<<length
        sums=[0]*size;checks=[0]*size
        for mask in range(1,size):
            bit=mask&-mask;i=bit.bit_length()-1;prev=mask^bit
            sums[mask]=sums[prev]+weights[start+i]
            checks[mask]=checks[prev]+(start+i+1)**3
        return sums,checks
    ls,lc=enumerate_half(0,mid);rs,rc=enumerate_half(mid,n)
    index={}
    for mask,(s,c) in enumerate(zip(ls,lc)):
        if mask.bit_count()<=k and s<=d["sum"] and c<=d["check"]:
            index.setdefault((mask.bit_count(),s,c),[]).append(mask)
    solutions=[]
    for mask,(s,c) in enumerate(zip(rs,rc)):
        key=(k-mask.bit_count(),d["sum"]-s,d["check"]-c)
        for left in index.get(key,[]):
            chosen=[i for i in range(n) if ((left>>i)&1 if i<mid else (mask>>(i-mid))&1)]
            answer=",".join(map(str,chosen))
            if hashlib.sha256(answer.encode()).hexdigest()==d["answer_sha256"]:
                solutions.append(chosen)
    require(len(solutions)==1,"Subset digest did not select one solution")
    chosen=solutions[0]
    require(len(chosen)==k and sum(weights[i] for i in chosen)==d["sum"]
            and sum((i+1)**3 for i in chosen)==d["check"],"Subset arithmetic verification")
    return ",".join(map(str,chosen)),{"selected":chosen,"sum":d["sum"],"cube_sum":d["check"],
                                    "left_subsets":len(ls),"right_subsets":len(rs)}

def X_solve_seating(obs):
    d=obs["seating.json"];names=d["names"];n=len(names);cons=d["constraints"]
    def okay(c,a,b):
        v=c["value"];kind=c["kind"]
        if kind=="distance":return abs(a-b)==v
        if kind=="before":return a<b
        if kind=="parity":return abs(a-b)%2==v
        if kind=="gap":return abs(a-b)>=v
        raise ValueError("Unknown seating constraint")
    byname={name:[] for name in names}
    for c in cons:
        byname[c["a"]].append(c);byname[c["b"]].append(c)
    solutions=[];nodes=0
    def search(placed,available):
        nonlocal nodes
        nodes+=1
        if len(placed)==n:
            solutions.append(dict(placed));return
        options={}
        for name in names:
            if name in placed:continue
            opts=[]
            for slot in available:
                good=True
                for c in byname[name]:
                    other=c["b"] if c["a"]==name else c["a"]
                    if other in placed:
                        a,b=(slot,placed[other]) if c["a"]==name else (placed[other],slot)
                        if not okay(c,a,b):good=False;break
                if good:opts.append(slot)
            if not opts:return
            options[name]=opts
        name=min(options,key=lambda x:(len(options[x]),-len(byname[x]),x))
        for slot in sorted(options[name]):
            placed[name]=slot
            search(placed,available-{slot})
            del placed[name]
            if len(solutions)>1:return
    search({},set(range(n)))
    require(len(solutions)==1,"Seating not uniquely determined")
    slots=solutions[0]
    require(all(okay(c,slots[c["a"]],slots[c["b"]]) for c in cons),"Seating constraint failed")
    order=sorted(names,key=lambda x:slots[x])
    return ",".join(order),{"order":order,"slots":slots,"search_nodes":nodes}

def tlvs(raw, magic):
    require(raw[:4] == magic, "Unexpected file/record magic")
    pos = 4
    result = []
    while pos < len(raw):
        require(pos + 8 <= len(raw), "Truncated TLV header")
        tag = raw[pos:pos+4].decode("ascii")
        size = int.from_bytes(raw[pos+4:pos+8], "big")
        pos += 8
        require(pos + size <= len(raw), "Truncated TLV payload")
        result.append((tag, raw[pos:pos+size]))
        pos += size
    return result

def rotate(value, amount):
    amount %= 8
    return ((value << amount) | (value >> (8 - amount))) & 255

def run_vm(initial, program, mapping, reverse=False):
    state = list(initial)
    for opcode, a, b in (reversed(program) if reverse else program):
        op = mapping[opcode]
        if op == "XOR":
            state[a] ^= b
        elif op == "ADD":
            state[a] = (state[a] + (-b if reverse else b)) & 255
        elif op == "ROL":
            state[a] = rotate(state[a], -b if reverse else b)
        elif op == "SWAP":
            state[a], state[b] = state[b], state[a]
        elif op == "MIX":
            require(not reverse or a != b, "Noninvertible MIX")
            state[a] = (state[a] + (-state[b] if reverse else state[b])) & 255
        elif op == "MUL":
            factor = 2*b + 1
            state[a] = (state[a] * (pow(factor, -1, 256) if reverse else factor)) & 255
        elif op == "XORMIX":
            require(not reverse or a != b, "Noninvertible XORMIX")
            state[a] ^= state[b]
        else:
            raise ValueError("Unknown VM operation")
    return state

def recover_vm(sections):
    raw = sections["ASMB"]
    require(len(raw) % 6 == 0, "Malformed assembler fixtures")
    fixtures = [(list(raw[i:i+3]), list(raw[i+3:i+6]))
                for i in range(0, len(raw), 6)]
    order, masks = [], []
    for physical in range(3):
        candidates = []
        for logical in range(3):
            counter = collections.Counter(
                before[logical] ^ packed[physical] for before, packed in fixtures)
            mask, count = counter.most_common(1)[0]
            candidates.append((count, logical, mask))
        count, logical, mask = max(candidates)
        require(count > len(fixtures)//2, "Ambiguous instruction packing")
        order.append(logical)
        masks.append(mask)
    require(len(set(order)) == 3, "Instruction field mapping is not a permutation")

    def decode(raw_program):
        require(len(raw_program) % 3 == 0, "Truncated VM instruction")
        program = []
        for offset in range(0, len(raw_program), 3):
            fields = [0, 0, 0]
            for slot, logical in enumerate(order):
                fields[logical] = raw_program[offset+slot] ^ masks[slot]
            program.append(tuple(fields))
        return program

    raw = sections["TRCE"]
    pos, traces = 0, []
    while pos < len(raw):
        count = raw[pos]
        pos += 1
        require(pos + 160 + 3*count <= len(raw), "Truncated calibration trace")
        before = list(raw[pos:pos+80])
        pos += 80
        program = decode(raw[pos:pos+3*count])
        pos += 3*count
        exported = list(raw[pos:pos+80])
        pos += 80
        traces.append((before, program, exported))
    require(len(traces) == 100, "Unexpected calibration trace count")

    export_map = []
    for slot in range(80):
        candidates = []
        for source in range(80):
            counter = collections.Counter(
                before[source] ^ exported[slot]
                for before, _, exported in traces)
            mask, count = counter.most_common(1)[0]
            candidates.append((count, source, mask))
        count, source, mask = max(candidates)
        require(count > len(traces)//2, "Ambiguous register export")
        export_map.append((source, mask))
    require(len({source for source, mask in export_map}) == 80,
            "Register export is not a permutation")

    def unexport(exported):
        require(len(exported) == 80, "Invalid exported state length")
        canonical = [0]*80
        for slot, (source, mask) in enumerate(export_map):
            canonical[source] = exported[slot] ^ mask
        return canonical

    canonical_traces = [
        (before, program, unexport(exported))
        for before, program, exported in traces
    ]
    opcodes = sorted({op for _, program, _ in canonical_traces for op, _, _ in program})
    require(len(opcodes) == 7, "Unexpected opcode set")
    candidates = []
    for names in itertools.permutations(NAMES):
        mapping = dict(zip(opcodes, names))
        if all(run_vm(before, program, mapping) == after
               for before, program, after in canonical_traces[:3]):
            if all(run_vm(before, program, mapping) == after
                   for before, program, after in canonical_traces):
                candidates.append(mapping)
    require(len(candidates) == 1, "VM opcode semantics are not uniquely verified")
    mapping = candidates[0]
    program = decode(sections["PROG"])
    terminal = unexport(sections["TERM"])
    initial = run_vm(terminal, program, mapping, reverse=True)
    require(run_vm(initial, program, mapping) == terminal,
            "Main VM forward/reverse check failed")
    frame = bytes(initial)
    require(frame[:2] == b"CV", "Recovered dispatch frame has wrong magic")
    size = frame[2]
    require(7 + size <= len(frame), "Recovered dispatch length is invalid")
    message = frame[3:3+size]
    checksum = int.from_bytes(frame[3+size:7+size], "big")
    require(zlib.crc32(message) == checksum, "Dispatch CRC32 failed")
    dispatch = message.decode("utf-8")
    print("VM: all 100 calibration traces verified")
    print("VM: %d main instructions reversed and replayed" % len(program))
    print("Dispatch: CRC32 verified (%08x)" % checksum)
    return dispatch, {
        "verified_traces": len(traces),
        "main_instructions": len(program),
        "physical_field_order": order,
        "physical_xor_masks": masks,
        "opcode_mapping": mapping,
        "export_mapping": [{"source": a, "xor": b} for a,b in export_map],
        "dispatch": dispatch,
        "dispatch_crc32": "%08x" % checksum,
    }

HANDLERS = {
    'Adjacent Powers': E_solve_adjacent,
    'Affine Transport': C_solve_affine_transport,
    'Archive of Echoes: Broken Directory': C_solve_echoes,
    'Balanced Severance': X_solve_severance,
    'Binary Lattice': lambda obs: C_solve_binary_lattice(obs['binary-calibration.json']),
    'Black Pendulum: Phantom Clock': E_solve_pendulum,
    'Blackout Timetable': X_solve_blackout,
    'Broken Telegraph: Lost Codebook': lambda obs: C_solve_telegraph(obs['telegraph.json']),
    'Calibration Film': J_solve_calibration_film,
    'Carry Cipher': lambda obs: C_solve_carry(obs['observations.json']),
    'Cipher Cages': E_solve_cages,
    'Circular Multiplication': lambda obs: C_solve_circular(obs['observations.json']),
    'Clockwork Oracle: Scrambled Register Bus': X_solve_clockwork_oracle,
    'Column Cipher': lambda obs: C_solve_column(obs['observations.json']),
    'Composite Register': lambda obs: J_solve_affine_exports({'evidence': [{'name': k, 'json': v} for k, v in obs.items()]}),
    'Congruence Matrix': E_solve_congruence,
    'Coupled Placement': X_solve_placement,
    'Differential Stream': E_solve_differential_stream,
    'Erased Stripes': E_solve_erased_stripes,
    'Exponent Ledger': lambda obs: C_solve_exponent(obs['observations.json']),
    'Factory Interlock': X_solve_factory,
    'Feedback Alphabet': E_solve_feedback_alias,
    'Feedback Cell': E_solve_feedback_cell,
    'Field of Mirrors': C_solve_mirrors,
    'Fractional Press': lambda obs: C_solve_fractional(obs['press.json']),
    'Fragmented Seating': X_solve_seating,
    'Frozen Recurrence': lambda obs: C_solve_recurrence(obs['recurrence.json']),
    'Ghost Instrument: Coupled Sensors': E_solve_ghost,
    'Integer Lifts': E_solve_integer_lifts,
    'Interaction Ghost': lambda obs: C_solve_interaction(obs['samples.json']),
    'Interference Spectrum': X_solve_spectrum,
    'Lane Permutation': J_solve_serial,
    'Latent Channel': lambda obs: C_solve_latent(obs['automaton.json']),
    'Locked Circuit: Clockwork Labyrinth': X_solve_labyrinth,
    'Matching Vault': X_solve_matching,
    'Mixed Radix': lambda obs: C_solve_mixed_radix(obs['observations.json']),
    'Network Projection': E_solve_network,
    'Nonlinear Parity': E_solve_nonlinear,
    'Numbered Shares': lambda obs: C_solve_numbered(obs['observations.json']),
    'Overlapping Export': E_solve_overlapping,
    'Packed Oracle': X_solve_packed,
    'Parity Cathedral: Twin Choirs': lambda obs: C_solve_twins(obs['paired-shares.json']),
    'Phase Mesh': lambda obs: C_solve_phase_mesh(obs['phase-mesh.json']),
    'Polyform Foundry': E_solve_polyform,
    'Postfix Scriptorium': E_solve_postfix,
    'Prism Matrix': C_solve_prism,
    'Projection Calc': lambda obs: C_solve_projection(obs['projection.json']),
    'Projective Alphabet': lambda obs: C_solve_projective(obs['observations.json']),
    'Quiet Carrier: Overlapping Frames': J_solve_spread,
    'Rational Refraction': E_solve_refraction,
    'Reordered Alphabet': J_solve_base32_records,
    'Reservoir Relay': X_solve_reservoir,
    'Residue Chronicle': C_solve_residues,
    'Resonance Kernel': C_solve_resonance,
    'Reversible Loom': E_solve_loom,
    'Root Register': X_solve_root,
    'Rotated Bit Bus': lambda obs: C_solve_bitbus(obs['observations.json']),
    'Sable Grammar: Fractured Dialects': E_solve_grammar,
    'Scarred Inscription': lambda obs: C_solve_scarred(obs['inscriptions.json']),
    'Sequence Alignment': lambda obs: C_solve_alignment(obs['alignment.json']),
    'Serial Operators': E_solve_serial_operators,
    'Serpentine Film': E_solve_serpentine,
    'Sheared Codebook': C_solve_sheared,
    'Single-Pass Itinerary': X_solve_itinerary,
    'Spectrum Card': J_solve_dual_tone,
    'Split Codeword': E_solve_split_codeword,
    'State Bus': E_solve_state_bus,
    'State Echo': E_solve_state_echo,
    'Stripe Morgue': C_solve_stripes,
    'Subset Transcript': X_solve_subset,
    'Textile Codec': C_solve_textile,
    'Threefold Budget': X_solve_budget,
    'Transposed Bitplanes': E_solve_bitplanes,
    'Trellis Echo': J_solve_convolutional,
    'Triangular Function': lambda obs: C_solve_triangular(obs['observations.json']),
    'Two Half-Rounds': E_solve_half_rounds,
    'Unglossed Register': C_solve_register,
    'Unwritten Parities': lambda obs: C_solve_unwritten(obs['parity-card.json']),
    'Weighted Syntax': lambda obs: C_solve_syntax(obs['parse.json']),
}

HANDLER_NAMES = {'Adjacent Powers': 'E_solve_adjacent', 'Affine Transport': 'C_solve_affine_transport', 'Archive of Echoes: Broken Directory': 'C_solve_echoes', 'Binary Lattice': "lambda obs: C_solve_binary_lattice(obs['binary-calibration.json'])", 'Black Pendulum: Phantom Clock': 'E_solve_pendulum', 'Broken Telegraph: Lost Codebook': "lambda obs: C_solve_telegraph(obs['telegraph.json'])", 'Calibration Film': 'J_solve_calibration_film', 'Carry Cipher': "lambda obs: C_solve_carry(obs['observations.json'])", 'Cipher Cages': 'E_solve_cages', 'Circular Multiplication': "lambda obs: C_solve_circular(obs['observations.json'])", 'Column Cipher': "lambda obs: C_solve_column(obs['observations.json'])", 'Composite Register': "lambda obs: J_solve_affine_exports({'evidence': [{'name': k, 'json': v} for k, v in obs.items()]})", 'Congruence Matrix': 'E_solve_congruence', 'Differential Stream': 'E_solve_differential_stream', 'Erased Stripes': 'E_solve_erased_stripes', 'Exponent Ledger': "lambda obs: C_solve_exponent(obs['observations.json'])", 'Feedback Alphabet': 'E_solve_feedback_alias', 'Feedback Cell': 'E_solve_feedback_cell', 'Field of Mirrors': 'C_solve_mirrors', 'Fractional Press': "lambda obs: C_solve_fractional(obs['press.json'])", 'Frozen Recurrence': "lambda obs: C_solve_recurrence(obs['recurrence.json'])", 'Ghost Instrument: Coupled Sensors': 'E_solve_ghost', 'Integer Lifts': 'E_solve_integer_lifts', 'Interaction Ghost': "lambda obs: C_solve_interaction(obs['samples.json'])", 'Lane Permutation': 'J_solve_serial', 'Latent Channel': "lambda obs: C_solve_latent(obs['automaton.json'])", 'Mixed Radix': "lambda obs: C_solve_mixed_radix(obs['observations.json'])", 'Network Projection': 'E_solve_network', 'Nonlinear Parity': 'E_solve_nonlinear', 'Numbered Shares': "lambda obs: C_solve_numbered(obs['observations.json'])", 'Overlapping Export': 'E_solve_overlapping', 'Parity Cathedral: Twin Choirs': "lambda obs: C_solve_twins(obs['paired-shares.json'])", 'Phase Mesh': "lambda obs: C_solve_phase_mesh(obs['phase-mesh.json'])", 'Polyform Foundry': 'E_solve_polyform', 'Postfix Scriptorium': 'E_solve_postfix', 'Prism Matrix': 'C_solve_prism', 'Projection Calc': "lambda obs: C_solve_projection(obs['projection.json'])", 'Projective Alphabet': "lambda obs: C_solve_projective(obs['observations.json'])", 'Quiet Carrier: Overlapping Frames': 'J_solve_spread', 'Rational Refraction': 'E_solve_refraction', 'Reordered Alphabet': 'J_solve_base32_records', 'Residue Chronicle': 'C_solve_residues', 'Resonance Kernel': 'C_solve_resonance', 'Reversible Loom': 'E_solve_loom', 'Rotated Bit Bus': "lambda obs: C_solve_bitbus(obs['observations.json'])", 'Sable Grammar: Fractured Dialects': 'E_solve_grammar', 'Scarred Inscription': "lambda obs: C_solve_scarred(obs['inscriptions.json'])", 'Sequence Alignment': "lambda obs: C_solve_alignment(obs['alignment.json'])", 'Serial Operators': 'E_solve_serial_operators', 'Serpentine Film': 'E_solve_serpentine', 'Sheared Codebook': 'C_solve_sheared', 'Spectrum Card': 'J_solve_dual_tone', 'Split Codeword': 'E_solve_split_codeword', 'State Bus': 'E_solve_state_bus', 'State Echo': 'E_solve_state_echo', 'Stripe Morgue': 'C_solve_stripes', 'Textile Codec': 'C_solve_textile', 'Transposed Bitplanes': 'E_solve_bitplanes', 'Trellis Echo': 'J_solve_convolutional', 'Triangular Function': "lambda obs: C_solve_triangular(obs['observations.json'])", 'Two Half-Rounds': 'E_solve_half_rounds', 'Unglossed Register': 'C_solve_register', 'Unwritten Parities': "lambda obs: C_solve_unwritten(obs['parity-card.json'])", 'Weighted Syntax': "lambda obs: C_solve_syntax(obs['parse.json'])", 'Interference Spectrum': 'X_solve_spectrum', 'Packed Oracle': 'X_solve_packed', 'Locked Circuit: Clockwork Labyrinth': 'X_solve_labyrinth', 'Factory Interlock': 'X_solve_factory', 'Single-Pass Itinerary': 'X_solve_itinerary', 'Clockwork Oracle: Scrambled Register Bus': 'X_solve_clockwork_oracle', 'Root Register': 'X_solve_root', 'Blackout Timetable': 'X_solve_blackout', 'Matching Vault': 'X_solve_matching', 'Threefold Budget': 'X_solve_budget', 'Coupled Placement': 'X_solve_placement', 'Reservoir Relay': 'X_solve_reservoir', 'Balanced Severance': 'X_solve_severance', 'Subset Transcript': 'X_solve_subset', 'Fragmented Seating': 'X_solve_seating'}

# ===== Bounded CVM parsing, complete answer-chain recovery, and CLI =====

def parse_puzzle_record(plain: bytes) -> list[dict]:
    pairs=tlvs(plain,b"CVM4")
    require([tag for tag,_ in pairs]==["SPEC","DATA","SPEC","DATA"],
            "Expected two ordered SPEC/DATA pairs")
    puzzles=[]
    for i in (0,2):
        spec=pairs[i][1].decode("utf-8")
        observations=json.loads(pairs[i+1][1].decode("utf-8"))
        require(isinstance(observations,list),"DATA must be a list of observations")
        puzzles.append({"record":spec.split("\n",1)[0],"spec":spec,"observations":observations})
    return puzzles

def extract_cvm_archive(payload: bytes, count: int) -> list[bytes]:
    pos=0;records=[]
    while pos<len(payload):
        require(pos+4<=len(payload),"Truncated archive length")
        n=int.from_bytes(payload[pos:pos+4],"big");pos+=4
        require(n>0 and pos+n<=len(payload),"Truncated or empty ciphertext")
        records.append(payload[pos:pos+n]);pos+=n
    require(len(records)==count,"Archive record count mismatch")
    return records

def answer_digest_checks(value, answer: str, path: str="") -> list[dict]:
    """Independently recheck embedded hashes explicitly labelled answer_sha256."""
    checks=[]
    if isinstance(value,dict):
        for k,v in value.items():
            next_path=path+"."+k if path else k
            if k=="answer_sha256":
                actual=hashlib.sha256(answer.encode("utf-8")).hexdigest()
                require(actual==v,f"Canonical answer SHA-256 mismatch: {next_path}")
                checks.append({"path":next_path,"expected":v,"actual":actual})
            else:
                checks.extend(answer_digest_checks(v,answer,next_path))
    elif isinstance(value,list):
        for i,v in enumerate(value):
            checks.extend(answer_digest_checks(v,answer,f"{path}[{i}]"))
    return checks

def outer_calibration_evidence(sections: dict, info: dict) -> dict:
    fixtures=[(sections["ASMB"][i:i+3],sections["ASMB"][i+3:i+6])
              for i in range(0,len(sections["ASMB"]),6)]
    votes=[];bad=[]
    for slot,(logical,mask) in enumerate(zip(info["physical_field_order"],info["physical_xor_masks"])):
        votes.append({"physical_slot":slot,"logical_field":logical,"xor_mask":mask,
                      "matching_fixtures":sum(a[logical]^mask==b[slot] for a,b in fixtures)})
        bad.extend({"fixture_index":i,"physical_slot":slot} for i,(a,b) in enumerate(fixtures)
                   if a[logical]^mask!=b[slot])
    raw=sections["TRCE"];pos=0;traces=[]
    while pos<len(raw):
        count=raw[pos];pos+=1
        before=raw[pos:pos+80];pos+=80+3*count
        exported=raw[pos:pos+80];pos+=80
        traces.append((before,exported))
    bus_votes=[sum(a[m["source"]]^m["xor"]==b[slot] for a,b in traces)
               for slot,m in enumerate(info["export_mapping"])]
    return {"assembler_fixtures":len(fixtures),"assembler_votes":votes,
            "damaged_fixture_bytes":bad,"export_consensus_per_slot":bus_votes}

def solve(input_path: Path, output_dir: Path) -> dict:
    """Recompute all models and answers; never read previous recovery outputs."""
    started=time.monotonic()
    input_path=Path(input_path);output_dir=Path(output_dir)
    blob=input_path.read_bytes()
    pairs=tlvs(blob,b"CVM3")
    require(len({tag for tag,_ in pairs})==len(pairs),"Duplicate outer TLV tag")
    sections=dict(pairs)
    for tag in ("HEAD","ASMB","TRCE","PROG","TERM","ARCI","ARCV"):
        require(tag in sections,f"Missing section {tag}")
    cfg=json.loads(sections["ARCI"].decode("utf-8"))
    require(cfg["edition"]=="4" and cfg["domain"]=="CR","Unexpected archive edition/domain")
    require(isinstance(cfg["count"],int) and cfg["count"]>1,"Invalid archive count")
    dispatch,vm_info=recover_vm(sections)
    vm_info.update(outer_calibration_evidence(sections,vm_info))
    archive=extract_cvm_archive(sections["ARCV"],cfg["count"])
    output_dir.mkdir(parents=True,exist_ok=True)
    (output_dir/"dispatch.txt").write_bytes(dispatch.encode("utf-8"))
    (output_dir/"vm_header.txt").write_bytes(sections["HEAD"])
    write_json(output_dir/"vm_evidence.json",vm_info)
    write_json(output_dir/"archive_info.json",cfg)
    layout=[];pos=4
    for tag,payload in pairs:
        layout.append({"tag":tag,"header_offset":pos,"payload_offset":pos+8,
                       "payload_bytes":len(payload)})
        pos+=8+len(payload)
    previous=dispatch.encode("utf-8")
    answers={};details={};manifest=[];titles=set();hash_checks=[];flag=None
    for seq,ciphertext in enumerate(archive,1):
        plain=decrypt_record(ciphertext,seq,previous,cfg["domain"].encode("ascii"))
        (output_dir/f"record{seq:02d}.raw").write_bytes(plain)
        entry={"sequence":seq,"ciphertext_bytes":len(ciphertext),"plaintext_bytes":len(plain),
               "plaintext_sha256_computed":hashlib.sha256(plain).hexdigest(),
               "previous_utf8_sha256_computed":hashlib.sha256(previous).hexdigest(),
               "zlib_stream_complete":True}
        manifest.append(entry)
        if seq==len(archive):
            flag=plain.decode("utf-8")
            require(re.fullmatch(r"BYPASS_CTF\{[^{}\r\n]+\}",flag) is not None,
                    "Terminal plaintext is not a literal flag")
            entry["terminal"]=True
            break
        puzzles=parse_puzzle_record(plain)
        write_json(output_dir/f"record{seq:02d}.json",puzzles)
        current=[];evidence=[]
        for task,puzzle in enumerate(puzzles,1):
            title=puzzle["record"];titles.add(title)
            require(title in HANDLERS,f"No solver for {title}")
            t=time.monotonic()
            answer,model=HANDLERS[title](C_observations(puzzle))
            require(isinstance(answer,str),"Canonical answer must be text")
            checks=answer_digest_checks(puzzle,answer)
            hash_checks.extend({"record":seq,"task":task,**check} for check in checks)
            current.append(answer)
            evidence.append({"title":title,"solver_expression":HANDLER_NAMES[title],
                             "evidence":model,"seconds":round(time.monotonic()-t,6),
                             "independent_answer_hash_checks":len(checks)})
        answers[str(seq)]=current;details[str(seq)]=evidence
        previous=canonical_previous(current)
        # These are output checkpoints only, never input shortcuts.
        write_json(output_dir/"answers.json",answers)
        write_json(output_dir/"details.json",details)
        write_json(output_dir/"record_manifest.json",manifest)
        print(f"{seq:02d}/{len(archive):02d}: "+" | ".join(p["record"] for p in puzzles),flush=True)
    require(flag is not None,"Missing terminal flag")
    (output_dir/"flag.txt").write_text(flag+"\n",encoding="utf-8")
    write_json(output_dir/"record_manifest.json",manifest)
    write_json(output_dir/"answer_hash_checks.json",hash_checks)
    report={"input_filename":input_path.name,"input_bytes":len(blob),
            "input_sha256":hashlib.sha256(blob).hexdigest(),"outer_sections":layout,
            "verified_vm_calibration_traces":vm_info["verified_traces"],
            "main_instructions_reversed_and_replayed":vm_info["main_instructions"],
            "dispatch":dispatch,"dispatch_crc32":vm_info["dispatch_crc32"],
            "archive_records":len(archive),"puzzle_records":len(answers),
            "puzzle_answers_computed":sum(len(row) for row in answers.values()),
            "distinct_puzzle_types":len(titles),
            "independent_embedded_answer_sha256_checks":len(hash_checks),
            "flag":flag,"flag_plaintext_bytes":len(plain),
            "flag_plaintext_sha256_computed":hashlib.sha256(plain).hexdigest(),
            "elapsed_seconds":round(time.monotonic()-started,3),
            "status":"PASS",
            "validation_scope":(
                "Independent VM inference, 100 complete trace replays, main-program reversal "
                "and replay, dispatch CRC32, all puzzle answers computed from observations, "
                "puzzle-specific model/digest checks, independent answer_sha256 checks, "
                "61 complete zlib streams, 60 ordered CVM4 records and literal terminal flag. "
                "Record-level SHA-256 values are computed reproducibility hashes, not stored "
                "authentication tags. No competition-server submission.")}
    write_json(output_dir/"verification_report.json",report)
    print("Flag:",flag,flush=True)
    print(f"PASS: {report['puzzle_answers_computed']} computed answers; "
          f"{len(archive)} records; {len(hash_checks)} independently checked answer hashes.",flush=True)
    return report

def main() -> None:
    parser=argparse.ArgumentParser(description=__doc__)
    parser.add_argument("artifact",type=Path,help="Original Clockwork_Requiem.cvm")
    parser.add_argument("--out",type=Path,default=Path("recovered"),
                        help="Output evidence directory; existing answers are never read")
    args=parser.parse_args()
    try:
        solve(args.artifact,args.out)
    except (OSError,ValueError,KeyError,IndexError,UnicodeError,zlib.error) as exc:
        print(f"Recovery failed: {exc}",file=sys.stderr)
        raise SystemExit(1) from exc

if __name__=="__main__":
    main()
```

## 11. Regression and integration tests

**Filename: `test_clockwork_requiem.py`**

These tests include malformed container rejection, exact stream derivation,
wrong key/domain/sequence rejection, trailing-zlib rejection, both VM multiplier
conventions, field algebra, small-instance brute-force optimization comparisons,
a clocked labyrinth, and a complete recovery from the original file. Known
expected flag/hash values are present in the tests only; the solver has none.

```python
#!/usr/bin/env python3
"""Portable regression tests for the Clockwork Requiem solver.

Run beside solve_clockwork_requiem.py and Clockwork_Requiem.cvm:
    python -m unittest -v test_clockwork_requiem.py

The integration test solves the original artifact in a fresh temporary directory.
Known flag/hash values appear only in these tests, never in the solver.
"""
from __future__ import annotations

import contextlib
import hashlib
import io
import itertools
from pathlib import Path
import random
import tempfile
import unittest
import zlib

import solve_clockwork_requiem as s


def tlv(tag: str, value: bytes) -> bytes:
    return tag.encode("ascii") + len(value).to_bytes(4, "big") + value


def seal(plain: bytes, sequence: int, previous: bytes,
         domain: bytes = b"CR", tail: bytes = b"") -> bytes:
    compressed = zlib.compress(plain) + tail
    stream = hashlib.shake_256(
        domain + sequence.to_bytes(4, "big") + previous
    ).digest(len(compressed))
    return bytes(a ^ b for a, b in zip(compressed, stream))


class ContainerTests(unittest.TestCase):
    def test_ordered_duplicate_tags_survive(self):
        data = b"CVM4" + tlv("SPEC", b"First\nRules") + tlv("DATA", b"[]")
        data += tlv("SPEC", b"Second\nRules") + tlv("DATA", b"[]")
        self.assertEqual([p["record"] for p in s.parse_puzzle_record(data)],
                         ["First", "Second"])

    def test_malformed_tlvs_rejected(self):
        bad = [b"BAD!", b"CVM3HEA", b"CVM3HEAD\x00\x00\x00\x05abc"]
        for data in bad:
            with self.subTest(data=data), self.assertRaises(ValueError):
                s.tlvs(data, b"CVM3")

    def test_wrong_inner_order_rejected(self):
        data = b"CVM4" + tlv("DATA", b"[]") + tlv("SPEC", b"Wrong")
        with self.assertRaises(ValueError):
            s.parse_puzzle_record(data)

    def test_ciphertext_lengths_and_counts(self):
        payload = (2).to_bytes(4, "big") + b"ab"
        self.assertEqual(s.extract_cvm_archive(payload, 1), [b"ab"])
        for value, count in [(payload, 2), (payload[:-1], 1),
                             (b"\0\0", 1), (b"\0\0\0\0", 1)]:
            with self.subTest(value=value, count=count), self.assertRaises(ValueError):
                s.extract_cvm_archive(value, count)

    def test_canonical_answers_have_one_internal_lf(self):
        self.assertEqual(s.canonical_previous(["abc", "def"]), b"abc\ndef")
        self.assertFalse(s.canonical_previous(["abc", "def"]).endswith(b"\n"))
        with self.assertRaises(ValueError):
            s.canonical_previous(["abc", 3])

    def test_stream_roundtrip(self):
        data = b"CVM4" + bytes(range(256)) * 4
        previous = b"alpha\nbeta"
        cipher = seal(data, 17, previous)
        self.assertEqual(s.decrypt_record(cipher, 17, previous), data)

    def test_wrong_key_domain_sequence_and_newline_rejected(self):
        cipher = seal(b"Exact canonical key material is essential.", 3, b"x\ny")
        cases = [(3, b"x\ny\n", b"CR"), (4, b"x\ny", b"CR"),
                 (3, b"x\ny", b"NR"), (3, b"x y", b"CR")]
        for seq, previous, domain in cases:
            with self.subTest(case=(seq, previous, domain)):
                with self.assertRaises((ValueError, zlib.error)):
                    s.decrypt_record(cipher, seq, previous, domain)

    def test_trailing_zlib_data_rejected(self):
        cipher = seal(b"valid compressed content", 1, b"key", tail=b"junk")
        with self.assertRaises(ValueError):
            s.decrypt_record(cipher, 1, b"key")

    def test_changed_ciphertext_rejected(self):
        cipher = bytearray(seal(b"sample" * 40, 1, b"key"))
        cipher[0] ^= 0xFF
        with self.assertRaises((ValueError, zlib.error)):
            s.decrypt_record(bytes(cipher), 1, b"key")

    def test_answer_hash_validation(self):
        answer = "1,2,3|exact"
        obj = {"a": [{"answer_sha256": hashlib.sha256(answer.encode()).hexdigest()}]}
        self.assertEqual(len(s.answer_digest_checks(obj, answer)), 1)
        with self.assertRaises(ValueError):
            s.answer_digest_checks(obj, answer + "\n")


class AlgebraTests(unittest.TestCase):
    def test_field_elimination_and_inconsistent_system(self):
        self.assertEqual(s.C_solve_mod([[1, 2], [3, 5]], [8, 21], 257), [2, 3])
        with self.assertRaises(ValueError):
            s.C_solve_mod([[1], [1]], [0, 1], 257)

    def test_both_vm_multipliers_roundtrip(self):
        rng = random.Random(9)
        initial = [rng.randrange(256) for _ in range(20)]
        mapping = {i: name for i, name in enumerate(s.NAMES)}
        program = []
        for _ in range(250):
            op = rng.randrange(7)
            a = rng.randrange(20)
            if mapping[op] in ("MIX", "SWAP", "XORMIX"):
                b = rng.choice([j for j in range(20) if j != a])
            else:
                b = rng.randrange(256)
            program.append((op, a, b))
        for mode in ("or", "twice"):
            with self.subTest(mode=mode):
                end = s.X_vm_run(initial, program, mapping, odd_mode=mode)
                self.assertEqual(
                    s.X_vm_run(end, program, mapping, reverse=True, odd_mode=mode),
                    initial)

    def test_noninvertible_aliased_operations_rejected(self):
        for op in ("MIX", "XORMIX"):
            with self.subTest(op=op), self.assertRaises(ValueError):
                s.X_vm_run([2, 3], [(0, 0, 0)], {0: op}, reverse=True)

    def test_root_factorization_and_checksum(self):
        roots = [2, 7, 19]
        coeff = [1]
        for r in roots:
            coeff = s.C_poly_mul(coeff, [-r % 101, 1], 101)
        answer = ",".join(map(str, roots))
        d = {"p": 101, "coefficients": coeff,
             "answer_sha256": hashlib.sha256(answer.encode()).hexdigest()}
        result, evidence = s.X_solve_root({"observations.json": d})
        self.assertEqual(result, answer)
        self.assertEqual(evidence["reconstructed_coefficients"], coeff)


class OptimizationTests(unittest.TestCase):
    def test_weighted_coloring_against_exhaustive_search(self):
        rng = random.Random(54)
        for costs in ([[0, 0, 0, 0]] * 5,
                      [[rng.randrange(1, 10) for _ in range(4)] for _ in range(5)]):
            edges = [[0, 1], [1, 2], [2, 3], [3, 4], [4, 0], [0, 2]]
            optimum = min(
                (sum(costs[i][c] for i, c in enumerate(colors)), colors)
                for colors in itertools.product(range(4), repeat=5)
                if all(colors[a] != colors[b] for a, b in edges))
            result, _ = s.X_solve_spectrum(
                {"spectrum-graph.json": {"costs": costs, "edges": edges}})
            self.assertEqual(result, str(optimum[0]) + "|" +
                             "".join(map(str, optimum[1])))

    def test_job_shop_against_all_dispatches(self):
        jobs = [[[0, 3], [1, 2]], [[1, 2], [0, 1]]]
        candidates = []
        for dispatch in sorted(set(itertools.permutations([0, 0, 1, 1]))):
            progress = [0, 0]
            jr = [0, 0]
            mr = [0, 0]
            for j in dispatch:
                machine, duration = jobs[j][progress[j]]
                end = max(jr[j], mr[machine]) + duration
                jr[j] = mr[machine] = end
                progress[j] += 1
            candidates.append((max(mr), dispatch))
        optimum = min(candidates)
        result, _ = s.X_solve_factory(
            {"job-shop.json": {"jobs": jobs, "machines": 2}})
        self.assertEqual(result, str(optimum[0]) + "|" +
                         ",".join(map(str, optimum[1])))

    def test_itinerary_against_permutations(self):
        rng = random.Random(23)
        n = 6
        costs = [[None if a == b else rng.randrange(1, 20)
                  for b in range(n)] for a in range(n)]
        precedence = [[1, 3], [2, 4]]
        candidates = []
        for middle in itertools.permutations(range(1, n - 1)):
            path = (0,) + middle + (n - 1,)
            if all(path.index(a) < path.index(b) for a, b in precedence):
                candidates.append((sum(costs[a][b] for a, b in zip(path, path[1:])), path))
        optimum = min(candidates)
        result, _ = s.X_solve_itinerary(
            {"itinerary.json": {"costs": costs, "precedence": precedence}})
        self.assertEqual(result, str(optimum[0]) + "|" +
                         ",".join(map(str, optimum[1])))

    def test_three_budgets_against_all_subsets(self):
        rng = random.Random(82)
        items = [{"id": f"B{i:02d}", "costs": [rng.randrange(1, 7) for _ in range(3)],
                  "value": rng.randrange(1, 30)} for i in range(8)]
        budget = [14, 13, 15]
        possible = []
        for mask in range(1 << len(items)):
            chosen = [v for i, v in enumerate(items) if mask >> i & 1]
            costs = [sum(v["costs"][j] for v in chosen) for j in range(3)]
            if all(a <= b for a, b in zip(costs, budget)):
                possible.append((-sum(v["value"] for v in chosen),
                                 tuple(v["id"] for v in chosen)))
        neg_value, selected = min(possible)
        result, _ = s.X_solve_budget(
            {"budgets.json": {"items": items, "budgets": budget}})
        self.assertEqual(result, str(-neg_value) + "|" + ",".join(selected))

    def test_quadratic_placement_against_permutations(self):
        sites = [[0, 0], [1, 0], [0, 2], [2, 2]]
        distance = [[sum(abs(a-b) for a, b in zip(u, v)) for v in sites] for u in sites]
        fixed = [[1 if i == j else 100 + 7*i + j for j in range(4)] for i in range(4)]
        interaction = [[0 if i == j else 1 + ((i+j) % 3) for j in range(4)] for i in range(4)]
        candidates = []
        for vector in itertools.permutations(range(4)):
            value = sum(fixed[i][vector[i]] for i in range(4))
            value += sum(interaction[i][j] * distance[vector[i]][vector[j]]
                         for i in range(4) for j in range(i+1, 4))
            candidates.append((value, vector))
        optimum = min(candidates)
        result, _ = s.X_solve_placement({"placement.json": {
            "sites": sites, "distance": distance, "placement": fixed, "interaction": interaction}})
        self.assertEqual(result, ",".join(map(str, optimum[1])) + "|" + str(optimum[0]))

    def test_balanced_cut_against_all_partitions(self):
        edges = [[0, 1, 3], [0, 2, 5], [1, 4, 2], [2, 3, 4],
                 [3, 5, 6], [4, 5, 7], [1, 5, 1]]
        quota = {"vertices": [1, 2, 3], "left_count": 1}
        candidates = []
        for left in itertools.combinations(range(6), 3):
            if 0 in left and len(set(left) & set(quota["vertices"])) == 1:
                candidates.append((sum(w for a, b, w in edges
                                       if (a in left) != (b in left)), left))
        optimum = min(candidates)
        result, _ = s.X_solve_severance({"partition.json": {
            "vertices": 6, "left_size": 3, "quotas": [quota], "edges": edges}})
        self.assertEqual(result, str(optimum[0]) + "|" + ",".join(map(str, optimum[1])))

    def test_min_cost_flow_against_enumeration(self):
        edges = [["A", 0, 1, 2, 1], ["B", 1, 3, 2, 2],
                 ["C", 0, 2, 2, 3], ["D", 2, 3, 2, 1], ["E", 1, 2, 1, 5]]
        candidates = []
        for flows in itertools.product(*(range(e[3]+1) for e in edges)):
            balance = [0]*4
            for f, (_, u, v, _, _) in zip(flows, edges):
                balance[u] -= f
                balance[v] += f
            if balance == [-3, 0, 0, 3]:
                candidates.append((sum(f*e[4] for f, e in zip(flows, edges)), flows))
        optimum = min(candidates)
        result, evidence = s.X_solve_reservoir(
            {"reservoir.json": {"nodes": 4, "demand": 3, "edges": edges}})
        self.assertEqual(int(result.split("|")[0]), optimum[0])
        self.assertEqual(evidence["flow_balance"], [-3, 0, 0, 3])
        self.assertEqual(evidence["positive_flows"], {"A": 2, "B": 2, "C": 1, "D": 1})

    def test_labyrinth_keys_doors_switches_time_gate(self):
        corridor = "SaAbBcC1234?~X"
        rows = ["#"*(len(corridor)+2), "#"+corridor+"#", "#"*(len(corridor)+2)]
        result, _ = s.X_solve_labyrinth({"labyrinth.json": {"rows": rows, "time_limit": 30}})
        self.assertEqual(result, "15|" + "R"*13)


class OriginalArtifactIntegration(unittest.TestCase):
    def test_complete_solve_from_original(self):
        source = Path(__file__).resolve().parent / "Clockwork_Requiem.cvm"
        self.assertTrue(source.is_file(), "Put the original challenge beside the tests.")
        self.assertEqual(hashlib.sha256(source.read_bytes()).hexdigest(),
                         "a48dbf7198c211dc2ac7e5e0dde423b2548cd27104aecd218f4bb33dcd0923ff")
        with tempfile.TemporaryDirectory(prefix="clockwork-test-") as td:
            with contextlib.redirect_stdout(io.StringIO()):
                report = s.solve(source, Path(td)/"recovered")
            self.assertEqual(report["status"], "PASS")
            self.assertEqual(report["verified_vm_calibration_traces"], 100)
            self.assertEqual(report["main_instructions_reversed_and_replayed"], 6500)
            self.assertEqual(report["puzzle_answers_computed"], 120)
            self.assertEqual(report["archive_records"], 61)
            self.assertEqual(report["independent_embedded_answer_sha256_checks"], 36)
            self.assertEqual(report["flag"],
                "BYPASS_CTF{clockwork_requiem_f38c7f1ac5e4b2e2c79f95b27d2120c6}")
            self.assertEqual(report["flag_plaintext_sha256_computed"],
                "cc81b2a313dbba3118aa84b7413083fbae3b4491f50b7dfcd540bfdd169c9227")


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

## Appendix A. Complete recovered outer export bus

For each exported slot, `canonical[source] = exported[slot] XOR mask`.
Mask values in this table are decimal.

| Export slot | Canonical source | XOR mask | Unchanged-cell consensus / 100 |
|---:|---:|---:|---:|
| 0 | 33 | 123 | 96 |
| 1 | 9 | 223 | 92 |
| 2 | 27 | 251 | 97 |
| 3 | 23 | 195 | 96 |
| 4 | 30 | 29 | 90 |
| 5 | 48 | 51 | 98 |
| 6 | 39 | 174 | 98 |
| 7 | 55 | 233 | 95 |
| 8 | 24 | 121 | 92 |
| 9 | 43 | 123 | 94 |
| 10 | 37 | 240 | 97 |
| 11 | 14 | 183 | 88 |
| 12 | 5 | 147 | 92 |
| 13 | 70 | 122 | 93 |
| 14 | 74 | 153 | 96 |
| 15 | 63 | 229 | 97 |
| 16 | 73 | 5 | 96 |
| 17 | 41 | 27 | 96 |
| 18 | 25 | 174 | 93 |
| 19 | 28 | 195 | 95 |
| 20 | 20 | 250 | 94 |
| 21 | 46 | 131 | 97 |
| 22 | 35 | 226 | 95 |
| 23 | 76 | 63 | 95 |
| 24 | 51 | 82 | 99 |
| 25 | 54 | 68 | 97 |
| 26 | 6 | 212 | 89 |
| 27 | 7 | 120 | 91 |
| 28 | 60 | 251 | 96 |
| 29 | 67 | 115 | 94 |
| 30 | 49 | 11 | 97 |
| 31 | 42 | 54 | 94 |
| 32 | 79 | 35 | 99 |
| 33 | 21 | 116 | 95 |
| 34 | 47 | 134 | 98 |
| 35 | 22 | 195 | 95 |
| 36 | 10 | 90 | 97 |
| 37 | 69 | 129 | 95 |
| 38 | 12 | 181 | 96 |
| 39 | 68 | 234 | 91 |
| 40 | 13 | 167 | 97 |
| 41 | 1 | 53 | 98 |
| 42 | 0 | 151 | 96 |
| 43 | 29 | 241 | 96 |
| 44 | 45 | 17 | 95 |
| 45 | 65 | 172 | 97 |
| 46 | 56 | 128 | 92 |
| 47 | 52 | 121 | 95 |
| 48 | 36 | 15 | 98 |
| 49 | 57 | 122 | 96 |
| 50 | 62 | 182 | 96 |
| 51 | 50 | 202 | 96 |
| 52 | 17 | 174 | 95 |
| 53 | 8 | 191 | 99 |
| 54 | 71 | 91 | 96 |
| 55 | 31 | 165 | 94 |
| 56 | 26 | 205 | 95 |
| 57 | 38 | 212 | 93 |
| 58 | 72 | 34 | 94 |
| 59 | 16 | 86 | 97 |
| 60 | 18 | 202 | 98 |
| 61 | 15 | 1 | 94 |
| 62 | 53 | 236 | 95 |
| 63 | 2 | 239 | 95 |
| 64 | 59 | 131 | 97 |
| 65 | 40 | 215 | 92 |
| 66 | 34 | 196 | 95 |
| 67 | 32 | 53 | 95 |
| 68 | 11 | 182 | 95 |
| 69 | 75 | 43 | 95 |
| 70 | 78 | 39 | 95 |
| 71 | 3 | 40 | 98 |
| 72 | 58 | 32 | 94 |
| 73 | 66 | 247 | 92 |
| 74 | 64 | 41 | 92 |
| 75 | 61 | 215 | 94 |
| 76 | 19 | 244 | 96 |
| 77 | 44 | 29 | 99 |
| 78 | 77 | 234 | 98 |
| 79 | 4 | 194 | 91 |

## Appendix B. Source grounding

The source of the challenge-specific claims in this write-up is the original
`Clockwork_Requiem.cvm` identified by its SHA-256 in section 1: outer `HEAD`,
`ASMB`, `TRCE`, `PROG`, `TERM`, and `ARCI`; followed by each decrypted record's
own `SPEC` and `DATA`. The recovered evidence files expose those sources and the
inferred results. Method explanations describe the included implementation.
No external website, live target, password list, or competition answer service
was needed.

**Final result: a complete, locally reproducible solve ending in the literal
flag from record 61.**

## Appendix C. Completed Markdown reproducibility check

The exact Python source in section 10 was extracted into a separate directory and
executed against the original CVM file with a new empty output directory.
The process exited successfully and produced byte-identical results:

| Comparison | Result |
|---|---|
| Extracted solver versus distributed solver | SHA-256 identical |
| Exact canonical answers | 120 / 120 identical |
| Decrypted plaintext files | 61 / 61 byte-identical |
| Literal final flag | Identical |
| Test source in Markdown versus test file | Identical |
| Executed regression/integration tests | 23 / 23 pass |

The extracted-code run took 19.362 seconds in the recorded
environment. Logs and `reproducibility_report.json` are included under
`validation/` in the solution package.

Solver SHA-256:

```text
fac44c404a378b66a196b3651323611a060858c0634e666e39d0d1452fb1cb0d
```
