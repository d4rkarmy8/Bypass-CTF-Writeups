# Hollow Automaton

**Flag:** `BYPASS_CTF{hollow_automaton_02be89f94ee7acaa85671ca7c3b50e9f}`

**Category:** Reversing / Crypto (multi-stage)
**Artifact:** `Hollow_Automaton.cvm` — 1,652,222 bytes — SHA-256 `e5a325ed1089b3e9e2927204c48e75c6ab91757819d1a756479a1d3731184ecd`
**Prompt:** "An abandoned FEDRA controller still holds the remnants of its final operation. Its operator disappeared before the system could be shut down."

---

## 1. Overview

The file is a custom self-describing container ("CVM3"). It holds a tiny register VM plus an encrypted archive. Recovering the flag is a chain: crack the instruction encoding → reverse the main VM program to recover a "dispatch" seed → use that seed to decrypt a 55-record chained stream cipher whose final record is the flag.

---

## 2. Container format

Layout: magic `CVM3HEAD`, a u32be length, a human-readable spec text, then length-prefixed sections `tag(4) | u32be len | body`.

| Section | Length | Purpose |
|---|---|---|
| HEAD | 383 | spec text describing the machine |
| ASMB | 288 | 48 assembler fixtures: `logical[3]` → `physical[3]` |
| TRCE | 17165 | 100 calibration traces: `count:u8, before[80], physical[3*count], export[80]` |
| PROG | 19500 | main program: 6500 physical instructions |
| TERM | 80 | exported terminal cells (the VM output) |
| ARCI | 418 | JSON spec of the archive |
| ARCV | 1614328 | 55 length-prefixed ciphertext records (the real payload) |

The spec text states: 80 unsigned byte cells, mod 256; logical instruction = `opcode,a,b`; operations `XOR a^=b; ADD a+=b; ROL rotate a left b; SWAP cells a,b; MIX a+=cell[b]; MUL a*=2*b+1; XORMIX a^=cell[b]`; initial frame = `CV | length:u8 | data | crc32be | padding`.

---

## 3. Instruction encoding (from ASMB fixtures)

Each physical instruction is 3 bytes `(x, y, z)`. The 48 ASMB pairs reveal the packing as simple per-field XOR masks (a few fixtures are deliberate decoys/"remnants"):

```
opcode = z ^ 0x5c
a      = y ^ 0xa3
b      = x ^ 0x9f
```

Opcode numbering (does **not** follow the spec's text order — recover it from the traces):

```
0 ROL   1 ADD   2 MUL   3 MIX   4 XOR   5 XORMIX   6 SWAP
```

> Note: these simple XOR masks are equivalent to the bit-twiddling closed forms I derived while solving blind — `op=(z-92)&7`, and bijective maps for `a`,`b` — but the clean form above is just XOR by the per-field constant.

---

## 4. The key trap: the export bus

The operations really are **per-cell** (each instruction touches only 1–2 cells). Yet in every calibration trace, 2–5 instructions appear to change *all 80 bytes* with full bidirectional avalanche and changing popcount. That mismatch with the "per-cell" spec is the whole trick, and it's why a naive per-cell emulator never matches the traces.

The resolution: the 80-byte `export[80]` is **not** the raw cell array. It is the cell array passed through a fixed **export bus** = a register **permutation** plus a **per-slot XOR mask**:

```
export[i] = cells[ source[i] ] ^ mask[i]
```

The permutation+mask is constant across all frames and is reconstructed directly from the 100 calibration traces (solve `source[i]` and `mask[i]` per output slot), rather than trusting any stored mapping. Once you account for the export bus, the per-cell emulator matches 100/100 traces exactly.

---

## 5. Recovering the dispatch (reverse the main VM)

- Decode all 6500 `PROG` instructions with the encoding above.
- The VM transforms a `CV | length | data | crc32be | padding` initial frame into `TERM` (observed through the export bus). Reverse it: undo the export bus on `TERM`, then apply the inverse of each instruction in reverse order. Every op is invertible (XOR/SWAP/XORMIX self-inverse; ADD↔SUB; ROL↔ROR; MIX subtract cell[b]; MUL multiply by the modular inverse of the odd `2b+1`).
- The recovered initial frame begins `CV`, carries a length and a CRC32 (`708401f5`) that validates, and its data is the dispatch string:

```
DISPATCH-152035707A662EA746BBDF89044EC6E2688DB81D7845FC40
```

---

## 6. The archive chain (ARCV → flag)

`ARCI` describes a 55-record chained stream cipher. For record index `i` (1-based):

```
stream    = SHAKE256( b"HA" + i.to_bytes(4,"big") + previous.encode("utf-8") )
plaintext = zlib_decompress( ciphertext XOR stream[:len(ciphertext)] )
```

- Record 1: `previous` = the recovered dispatch string (not the literal words "recovered dispatch" — that was a description).
- Record `i>1`: `previous` = the previous record's canonical answers in printed order, joined by a single `\n`, no trailing newline.
- Records 1–54 are `CVM4` containers (two `SPEC`/`DATA` TLV pairs each) holding 108 sub-puzzles (algebraic reconstruction, optimization, custom-VM recovery, audio/image decode, ECC, ledger reconciliation, constrained pathfinding, …). Their canonical answers feed the next record's keystream.
- Record 55 decrypts to the UTF-8 flag.

---

## 7. Verification

A standard-library verifier (`verify.py`) run against the original artifact independently reconstructs the export bus from the traces, reverses PROG to the dispatch, and walks the full 55-record chain:

- 100/100 calibration traces match exactly
- 6500-instruction PROG reverses and replays exactly
- dispatch CRC32 `708401f5`
- all 54 puzzle records decrypt and parse; 34 embedded `answer_sha256` checks pass
- all 55 plaintext records match the manifest
- record 55 = flag → **PASS**

```
BYPASS_CTF{hollow_automaton_02be89f94ee7acaa85671ca7c3b50e9f}
```

---

## 8. Lessons

- When a per-cell spec seems to avalanche, suspect an output/observation transform (here a permute+XOR "export bus"), not a fancier cipher. I burned a lot of time testing bignum multiply, mod-prime multiply, xor-taps, prefix sums, and ARX before the real answer was "the output is scrambled, the core is simple."
- Self-describing formats lie by omission: the spec's op *names* and *order* didn't match the numeric opcodes; trust the fixtures/traces to pin down the real mapping.
- Calibration traces are a gift — they exist precisely to let you reconstruct the parts the header hides (the export bus), so solve for them instead of guessing.
