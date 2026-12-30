# Jackson Gatekeeper

## Result

**Flag:** **BYPASS_CTF{7h3_l47ch_k3p7_175_pr0m153}**

The embedded prose in the binary was treated as challenge data. The supplied artifact was analyzed locally; no live controller or external service was involved.

## Artifact and container

- Input: **C:\Users\sahil\Downloads\Jackson_Gatekeeper.bin**
- Size: 223,083 bytes
- SHA-256: **3FB12DE83DC32DC2C4E8B365288DE2172F8D942A3291F33219722003D68BAEAA**
- Header: **JGATE4**, a zero separator byte, then a little-endian JSON length of 215,872 bytes.
- The JSON is followed by 7,200 program bytes: twenty 120-word programs, with each instruction encoded in three bytes.

The JSON describes five modules with independent opcode permutations, calibration records, initial machine states, and a notebook containing 21 sealed pages. Each module's calibration records are enough to infer its opcode map directly from before/after state changes.

## Notebook decryption

The notebook uses a chained HMAC stream. The first previous-answer value is the native VM token. After that, each page uses the exact canonical answer for the prior page, with no trailing newline.

For page number n, the page key and stream are:

~~~text
key = SHA256(UTF8(previous_answer) || bytes.fromhex(salt))
block_i = HMAC-SHA256(key, uint16_be(n) || uint32_be(i)), i = 0, 1, ...
compressed_plaintext = base64_decode(body) XOR concatenated(block_i)
plaintext = zlib_decompress(compressed_plaintext)
~~~ 

Each decrypted plaintext SHA-256 matched the digest stored in the container. This verified the chain page by page, including the final literal flag.

## Native program: recover the notebook seed

For each of the five modules, I compared every calibration instruction's before/after state against the documented operation semantics. That uniquely mapped all 16 opcodes in each module. I then decoded and ran all 20 programs, honoring the per-module maps, 16-bit wraparound, stack behavior, and conditional jumps.

The result is a list of 20 terminal triples in module order and then program order. Serializing that list as compact ASCII JSON and hashing it gives the native token:

~~~text
36a03859e1ba77603d20912c10459768954a942d8751f89c2588959d49616e21
~~~

That token decrypted notebook page 1.

The independently inferred module maps, sorted by numeric opcode, were:

~~~text
module 0: 64 SELECT, 88 SAVE, 90 MUL, 91 XOR, 96 SWAP, 97 DROP, 122 ADD, 123 DUP, 129 AND, 132 SUB, 147 OR, 148 NEG, 191 JNZ, 221 PUSH, 223 ROT, 244 LOAD
module 1: 7 SAVE, 14 DUP, 29 PUSH, 59 NEG, 89 JNZ, 95 ROT, 126 SUB, 136 LOAD, 144 DROP, 182 SWAP, 191 XOR, 206 ADD, 207 MUL, 213 SELECT, 232 OR, 246 AND
module 2: 54 ADD, 62 SWAP, 75 DROP, 78 PUSH, 105 NEG, 119 XOR, 141 LOAD, 149 AND, 170 MUL, 201 OR, 205 DUP, 217 SAVE, 228 SELECT, 234 JNZ, 235 SUB, 249 ROT
module 3: 11 DROP, 29 ADD, 33 JNZ, 47 SELECT, 48 LOAD, 76 XOR, 79 NEG, 84 OR, 105 MUL, 124 AND, 169 DUP, 180 ROT, 183 SUB, 196 PUSH, 197 SAVE, 232 SWAP
module 4: 2 JNZ, 4 SAVE, 15 NEG, 21 ADD, 41 DUP, 51 SELECT, 57 LOAD, 74 XOR, 141 MUL, 165 SWAP, 173 ROT, 176 DROP, 199 AND, 225 PUSH, 243 OR, 253 SUB
~~~

## Notebook layers

### Page 1 — packed register VM

Eighty calibration records per module identify each module's independent opcode permutation. Running the 20 programs yields the native token above.

Canonical answer used to open page 2:

~~~text
3f264dffedee4e0acbd8c6cac1c7a939638b7e7b|8,7,17,15,2,13,19,0,16,14,6,1,3,12,18,4,10,5,9,11|16:XORMIX,78:MUL,133:ROL,139:MIX,157:XOR,175:SWAP,233:ADD
~~~

### Page 2 — finite-state encoder

The first emission in each compound trace is trusted and covers all 44 state/input pairs. This recovers each state's output function. Repeated second-emission observations then identify the next state; a few second emissions are corrupted, so I selected the repeated consistent transition rather than trusting a single trace.

Inverting the resulting Mealy machine against the 220 recorded output bytes gives a 220-symbol input. The transition table digest is **8913a0941db873e189699a1e902b82570daf85bd98a05ec3a4370f5378a49b97**. The recovered stream's CRC-32 is 2,616,828,807, matching the recording.

### Page 3 — packed byte VM

The assembler fixtures reveal field order **[0,1,2]** and XOR masks **[148,152,39]**; 28 of 32 fixtures agree completely and the remaining four are damaged. Compound traces uniquely map the numeric opcodes. Reversing the 3,200-instruction main program gives the initial registers:

~~~text
86fd2dd389f3517d4574703c36e78990
~~~

Opcode map: **14 ADD, 29 XORMIX, 32 XOR, 137 SWAP, 142 MIX, 153 ROL, 229 MUL**.

### Page 4 — detector grid

I modeled the 36 cells as integers in **[0,3]**, constrained the trusted row and column totals, and maximized the number of satisfied projection equations. The solution meets all margins and 53 of 60 projections; the seven discrepancies equal the stated fault count.

~~~text
grid: 310122033321220123222133001300133030
bad projections: H11,H16,H21,H29,H46,H48,H55
~~~

### Page 5 — noisy graph measurements

Thirteen of the 15 label calibrations agree on the export bus permutation; two are damaged:

~~~text
6,15,24,18,13,21,9,7,11,14,2,8,16,17,12,4,23,22,3,20,1,0,10,5,19
~~~

For each output channel, the probe vectors define a binary neighborhood row. Robust fitting tolerates the per-channel measurement noise. The recovered graph is undirected, has no self-loops, and contains 68 edges. Its degree sequence in vertex order is:

~~~text
4,9,7,3,2,3,8,4,6,6,6,6,7,8,7,4,7,5,7,6,5,7,4,4,1
~~~

The recovered permutation and graph jointly explain the probe measurements within the stated corruption limit.

### Page 6 — quadratic Boolean permutation

Each output bit is an algebraic normal form with 37 possible monomials: constant, eight input bits, and 28 pairwise products. A robust fit across the samples yields nine total bit disagreements, matching the nine one-bit corruptions. The output-to-input bit permutation is:

~~~text
22,2,0,20,8,24,14,23,26,11,15,21,9,17,30,13,31,25,19,28,27,16,5,18,29,4,12,3,1,7,6,10
~~~

The XOR mask bits, in output-bit order, are:

~~~text
10011000001000111101011010001101
~~~

Applying the inverse permutation to the target cells, then reading each 32-bit word as little-endian ASCII, gives:

~~~text
SCV2P6SPUX5GBPUM9X46SVXVR642PPJ3SFV65J9J5DDP3JEKUCTRXN3CXDQ9CKWGTRD5KFRTKK5K2YAR
~~~

The decoded message CRC-32 is 3,436,748,853, matching the record.

### Page 7 — postfix calculator

Enumerating the six-operation bijection and evaluating every calibration expression leaves one mapping. Five altered calibration results are rejected. The 60 main expressions decode to ASCII and pass CRC-32:

~~~text
ko MIX, ra XOR, ve ROL, su ADD, mi SUB, ez MUL
KS448E5XDNQD2ADN9WRH836BPYMVURP497V8S2B9F5QCDQ5FYL734WFK46NV
CRC-32: 1,563,704,176
~~~

### Page 8 — weighted graph coloring

I solved the four-channel assignment as a binary optimization problem, minimized total cost, then fixed vertices in order to select the lexicographically smallest assignment among optimum solutions.

~~~text
cost: 918
channels: 301222221011033301221
~~~

### Page 9 — state-dependent output stream

The 20 probes cover the five-state, four-input table. In each state, outputs are distinct, so each target output identifies one input symbol; the transition table advances the state for the next output. Starting at state 0, the decoded 85-symbol input is:

~~~text
3101231110312003121300210223021121332321130100132013312231100300000133002101101210033
~~~

Its SHA-256 is **d5b812b1409af941893b19f3091c830e0a8ae0042fadc6ddb5b9e0699be9d9fe**.

### Page 10 — modular linear recurrence

From the 24 probes, the recurrence over **F_65537** is:

~~~text
S_next = 7677*S + 27974*input (mod 65537)
~~~

Reversing the 80 recorded inputs from terminal state 51,611 gives initial state 48,620. Forward replay returns to 51,611, and the initial state's SHA-256 matches the supplied digest.

### Page 11 — reversible integer cell updates

Each operation updates one cell by **cell[i] += coefficient * cell[j]^2**. Reversing the operations in reverse order yields:

~~~text
16,4,4,-13,-7,18,-10,-11
~~~

Forward replay exactly reproduces all eight terminal integers; the canonical answer SHA-256 matches.

### Page 12 — 32-bit bit permutation

For each output bit, I compared all 32 possible source bits and both XOR mask values over 64 probes, then enforced a one-to-one source assignment. The nine disagreements match the stated corruptions. Inverting the transformation on the eight little-endian target cells gives:

~~~text
SL397BVFG2TMG2F9BFKLF8DMWK6W78RV
~~~

This message's SHA-256 matches the supplied answer digest.

### Page 13 — letter-indexed affine maps

Each letter has an affine map **a*x+b mod 65537**; seven probes per letter determine and verify each map:

~~~text
A: (41878,32327)   B: (50784,7867)   C: (21365,21905)
D: (13152,11305)   E: (2671,22006)   F: (59789,39702)
G: (22923,62416)
~~~

Applying inverse maps through the 80-letter program recovers initial cell 42,847. Forward replay reaches terminal state 12,781; the supplied SHA-256 agrees.

### Page 14 — 16-bit register VM

The 60 compound traces uniquely determine the physical opcode map:

~~~text
68 ROT, 88 ADD, 110 SWAP, 144 ANDXOR, 178 XOR, 204 MIX, 229 MUL
~~~

Reversing the 2,400-instruction program from its terminal registers gives:

~~~text
5841,48721,26224,49224,22061,42612,37489,10061,17159,52072,55916,27904
~~~

The initial-register digest matches, and forward execution reproduces the terminal registers.

### Page 15 — conditional byte operations

The 90 authentic traces uniquely identify each physical opcode's modulus:

~~~text
120:3, 125:11, 155:7, 177:5
~~~

Reversing the 4,200 conditional updates gives the initial byte sequence:

~~~text
5dc593ec981d0f8d
~~~

Forward execution matches the terminal state.

### Page 16 — fixed-point motion and damaged sensor readings

I enumerated the allowed divisors and initial states, simulated all 136 impulses with floor division, and required the trusted terminal position and velocity bounds. Sensor residuals identify gain 2, bias 64, shift **k=-1**, and six bad recorded ticks. The page hash disambiguates the sensor indexing convention: physical tick t is the position after update t, so its position array index is t+1.

~~~text
initial_x=-139, initial_v=-42, divisor=17
final_v=123, k=-1, gain=2, bias=64
bad ticks=16,52,72,88,108,116
~~~

### Page 17 — two noisy affine instruments

Three of 16 feature-calibration pairs are rejected; the remaining pairs establish B's canonical feature order. Gain calibration gives gain 3 and bias -36. A 9-row RANSAC fit from A's exact readings, checked against both instruments, recovered the genuine coefficient vector. This avoids choosing A's coherent majority alternate model.

~~~text
coefficients: 12,15,0,14,-24,24,-19,7,-19
B-to-canonical feature order: 6,5,3,2,7,0,1,4
gain,bias: 3,-36
~~~

Exactly 23 A rows and 73 B rows fit the genuine model. Rejected IDs, in ASCII order:

~~~text
A002,A003,A005,A006,A008,A010,A013,A015,A016,A018,A019,A021,A025,A027,A029,A031,A034,A035,A036,A038,A041,A042,A044,A045,A046,B000,B001,B002,B004,B007,B008,B014,B018,B022,B025,B029,B030,B031,B033,B035,B040,B042,B044,B052,B055,B059,B064,B067,B068,B073,B077,B078,B081,B085,B087,B088,B090,B096,B098,B102,B103,B105
~~~

### Page 18 — reversible cellular process

All calibration experiments agree only for rule byte 80 and common left rotation 2. The update is reversed with **(A,B) <- (B xor F(A), A)** after undoing the export rotation.

~~~text
rule=80, rotation=2
initial A=38001934046985
initial B=104447893547368
~~~

Forward replay for 3,612 steps and re-export reproduces both terminal rows.

### Page 19 — weighted binary parse

A span dynamic program minimizes leaf plus rule costs. Each state stores the least cost and, on a tie, the lexicographically smallest serialized subtree. The specified root A gives:

~~~text
181|A(A(3),D(A(A(A(A(A(C(2),C(A(1),C(A(0),C(A(1),C(A(3),C(A(0),C(A(0),C(2)))))))),D(2)),D(B(1),A(3))),D(A(0),D(A(3),D(B(1),A(0))))),D(2)),D(A(0),D(A(0),D(A(3),D(B(1),A(1)))))))
~~~

### Page 20 — four-byte packed VM

Assembler rows recover serialized source-field order **[0,3,1,2]** and masks **[255,92,217,99]**; 33 of 40 rows agree completely, consistent with seven rows each containing one bad byte. The 60 compound traces uniquely map the numeric opcodes:

~~~text
29 SWAP, 87 ADDDIFF, 184 ROT, 193 XORMIX
~~~

Reversing the 1,700-instruction main program gives initial registers:

~~~text
32c34bab76f620f51ce1a8ba7446ba80
~~~

Its SHA-256 matches the program's answer digest; forward execution returns to the supplied terminal register state.

### Page 21 — final record

The canonical answer from page 20 decrypts the final page. Its plaintext is the literal flag:

~~~text
BYPASS_CTF{7h3_l47ch_k3p7_175_pr0m153}
~~~

## Conclusion

The failure was not a simple missing log. The container held a five-module VM and a 21-page encrypted notebook. Recovering the intended interpreter behavior produced the seed token; each decrypted page then exposed the next reconstruction task. Every page digest, supplied CRC or answer digest, and forward replay available in the artifact was checked before accepting the final flag.



## Reproduction appendix: long handoff values

Page 2's full canonical answer is the 220-symbol input followed by the recovered transition-table digest:

~~~text
DBBADBBDBABBDACABBCCBCCDDDBBCBBCBCBCDBCCDBBDDDADACCCCCDBCDCBCCDADCACCDBABDDCCDADCDBCBABDCBDBBCCBADCDBBBDBAACAACDBDADDDDCCBDABCCACCAAADACDBACBDDBACBCAACCCADDDDDBCDDDCDDCDBCBAAAACDCBADACADDBADBDBDDAADADADDADDCCCCBCDCDDCACA|8913a0941db873e189699a1e902b82570daf85bd98a05ec3a4370f5378a49b97
~~~

Page 5's exact graph edge list, followed by its export permutation, is:

~~~text
V00>V01,V00>V10,V00>V20,V00>V21,V01>V02,V01>V06,V01>V09,V01>V13,V01>V15,V01>V16,V01>V18,V01>V23,V02>V03,V02>V10,V02>V11,V02>V13,V02>V14,V02>V18,V03>V04,V03>V21,V04>V05,V05>V06,V05>V15,V06>V07,V06>V08,V06>V12,V06>V14,V06>V19,V06>V21,V07>V08,V07>V12,V07>V13,V08>V09,V08>V10,V08>V11,V08>V16,V09>V10,V09>V19,V09>V20,V09>V21,V10>V11,V10>V14,V11>V12,V11>V13,V11>V18,V12>V13,V12>V16,V12>V19,V12>V21,V13>V14,V13>V17,V13>V18,V14>V15,V14>V17,V14>V22,V15>V16,V16>V17,V16>V18,V16>V19,V17>V18,V17>V22,V18>V19,V19>V20,V20>V21,V20>V23,V21>V22,V22>V23,V23>V24|6,15,24,18,13,21,9,7,11,14,2,8,16,17,12,4,23,22,3,20,1,0,10,5,19
~~~

For page 6, the full 256-byte forward permutation in the canonical answer can be regenerated from the recovered bit map. For each input byte x and output bit j:

~~~text
output_bit[j] = ((x >> source_bit[j]) & 1) XOR mask_bit[j]
~~~

Concatenate the eight output bits as a byte and emit outputs for x=0 through 255 as lowercase hex. This is the table used with the decoded message to open page 7.

