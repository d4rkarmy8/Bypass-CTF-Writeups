# tweaked

**Challenge:** "A cracked licensing server left one binary behind. It validates keys with what the vendor swears is industry-standard crypto — symbols and all. One binary, one flag: recover the key it actually accepts. Don't trust everything you see."

**Category:** Reversing / Crypto
**Binary:** `tweaked` (ELF 64-bit LSB PIE, x86-64, dynamically linked, **not stripped**, BuildID `824602616f4fc157e7b3faeca34254676cd4d322`, 16736 bytes)

**Flag:**

```
BYPASS_CTF{tw34k3d_sb0x_n0t_4es_tr4c3_m3_1f_u_c4n}
```

---

## 1. Summary

The binary is a license-key validator. It ships with two complete verification routines:

1. `verify_license()` — a trivial 44-byte XOR check against two visible tables `DKEY` and `DCT`. Solving it yields `BYPASS_CTF{d3c0y_v3r1f13r_n0t_th3_r34l_fl4g}` — **a decoy**. The branch that reaches it is guarded by an arithmetic predicate that is *mathematically always false*, so the function is dead code.
2. The real check, inlined in `main()`: a 50-byte, position-dependent SPN-style round applied per byte, using four 50-byte key schedules (`K1`, `K2`, `R`, `TGT`) and a 256-byte substitution box (`SBOX`).

All five tables are stored XOR-encrypted in `.rodata` (`eSBOX`, `eK1`, `eK2`, `eR`, `eTGT`) and decrypted at load time by a constructor, `boot()`. `boot()` calls `ptrace(PTRACE_TRACEME)` and selects the XOR key based on the result: `0x3c` when untraced, `0xc3` when a debugger is attached. Under a debugger the tables decrypt to garbage and every key is silently rejected — no error, no hint.

The `SBOX` is byte-for-byte the AES S-box **except for ten entries, which form five transpositions**. That is the challenge name and the flag's content: `tw34k3d_sb0x_n0t_4es`.

The round function is fully invertible per byte, so the accepted key is recovered algebraically with no brute force.

---

## 2. Recon

```
$ file tweaked
tweaked: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked,
interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=824602616f4fc157e7b3faeca34254676cd4d322,
for GNU/Linux 3.2.0, not stripped
```

Imports are a giveaway for the shape of the program:

```
fgets  strcspn  strncpy  strlen  puts  __printf_chk  ptrace  __stack_chk_fail
```

`ptrace` in a license checker means anti-debug. Strings confirm the UX:

```
flag: 
Access granted.
Incorrect.
Correct! The flag is %s
```

The binary is not stripped, so the local symbol table hands over the whole design:

```
$ readelf -sW tweaked | grep -Ei 'DKEY|DCT|boot|SBOX|K1|K2|^.*R$|TGT|ready|verify'
  4: 00000000000014e0    63 FUNC    LOCAL  DEFAULT  16 verify_license
  5: 00000000000020a0    44 OBJECT  LOCAL  DEFAULT  18 DKEY
  6: 0000000000002060    44 OBJECT  LOCAL  DEFAULT  18 DCT
  7: 0000000000001140   251 FUNC    LOCAL  DEFAULT  16 boot
  9: 00000000000021e0   256 OBJECT  LOCAL  DEFAULT  18 eSBOX
 14: 00000000000021a0    50 OBJECT  LOCAL  DEFAULT  18 eK1
 15: 0000000000002160    50 OBJECT  LOCAL  DEFAULT  18 eK2
 16: 0000000000002120    50 OBJECT  LOCAL  DEFAULT  18 eR
 17: 00000000000020e0    50 OBJECT  LOCAL  DEFAULT  18 eTGT
 18: 0000000000004040     4 OBJECT  LOCAL  DEFAULT  26 ready
```

Two parallel universes are visible immediately: a `DKEY`/`DCT` pair feeding `verify_license`, and an `e*` family of "encrypted" tables feeding something else. The `e` prefix plus a `boot()` function plus `ready` flag says: constructor decrypts tables, sets a flag, real check consumes them.

The runtime (`.bss`) destinations also have symbols:

```
SBOX @ 0x4160 (256)   K1 @ 0x4120 (50)   K2 @ 0x40e0 (50)   R @ 0x40a0 (50)   TGT @ 0x4060 (50)
```

Because `.rodata` is mapped at the same offset as its virtual address in this binary (`.rodata` vaddr `0x2000`, file offset `0x2000`), every `0x20xx`/`0x21xx` address above can be read directly out of the file at the same offset. No loader needed.

---

## 3. The decoy: `verify_license`

```asm
00000000000014e0 <verify_license>:
    14e0:  xor    eax,eax
    14e2:  cmp    esi,0x2c                 ; length must be 44
    14e5:  jne    1518
    14e7:  xor    eax,eax
    14e9:  lea    rsi,[rip+0xbb0]          # 20a0 <DKEY>
    14f0:  lea    rcx,[rip+0xb69]          # 2060 <DCT>
    14f7:  jmp    150a
    1500:  add    rax,0x1
    1504:  cmp    rax,0x2c
    1508:  je     1519
    150a:  movzx  edx,BYTE PTR [rdi+rax*1] ; input[i]
    150e:  xor    dl,BYTE PTR [rsi+rax*1]  ; ^ DKEY[i]
    1511:  cmp    dl,BYTE PTR [rcx+rax*1]  ; == DCT[i] ?
    1514:  je     1500
    1516:  xor    eax,eax
    1518:  ret
    1519:  mov    eax,0x1
    151e:  ret
```

Plain 44-byte XOR: `input[i] ^ DKEY[i] == DCT[i]`, i.e. `input = DKEY ^ DCT`. Both tables are plaintext in `.rodata` — no `boot()` involvement. That is exactly what a hurried solver finds first:

```python
dk = data[0x20a0:0x20a0+44]
dc = data[0x2060:0x2060+44]
print(bytes(a ^ b for a, b in zip(dk, dc)))
# b'BYPASS_CTF{d3c0y_v3r1f13r_n0t_th3_r34l_fl4g}'
```

> `BYPASS_CTF{d3c0y_v3r1f13r_n0t_th3_r34l_fl4g}`

The decoy announces itself, but only after you submit it. The interesting part is *why* it can never be the answer.

---

## 4. The dead branch — an always-false predicate

From `main()`, after reading the candidate key and taking its length into `r8`:

```asm
    128a:  call   10e0 <strlen@plt>
    128f:  mov    r8,rax
    1292:  lea    eax,[rax-0x61c88647]     ; x = (uint32)(len - 0x61c88647)
    1298:  mov    QWORD PTR [rsp+0x8],rax
    129d:  mov    rdx,QWORD PTR [rsp+0x8]
    12a2:  mov    rcx,QWORD PTR [rsp+0x8]
    12a7:  mov    rax,QWORD PTR [rsp+0x8]
    12ac:  imul   rdx,rcx                  ; x * x
    12b0:  sub    rdx,rax                  ; x*x - x
    12b3:  and    edx,0x1                  ; parity
    12b6:  jne    1352                     ; -> verify_license path
    12bc:  mov    eax,DWORD PTR [rip+0x2d7e]  # 4040 <ready>   (real path)
```

`x * x - x = x(x - 1)`. Of any two consecutive integers one is even, so the product is always even and the low bit is always `0`. The `jne` is never taken, for *every* input length, including 44. The `0x61c88647` constant (the negation of the golden-ratio constant `0x9e3779b9`) is pure decoration to make the expression look like a hash.

Consequence: `verify_license` is unreachable. `DKEY`, `DCT` and the decoy flag exist only to burn solver time. This is the "don't trust everything you see" of the prompt — *everything you see with symbols on it*.

---

## 5. `boot()` — table decryption plus anti-debug

`boot()` is in `.init_array` (constructor), so it runs before `main()`.

```asm
0000000000001140 <boot>:
    1140:  endbr64
    1146:  xor    ecx,ecx
    1148:  xor    edx,edx
    114a:  xor    esi,esi
    114e:  xor    edi,edi
    1150:  xor    eax,eax
    1156:  call   1120 <ptrace@plt>        ; ptrace(0,0,0,0) = PTRACE_TRACEME
    115b:  mov    ecx,0x3c                 ; default XOR key 0x3c
    1160:  mov    edx,0x5f
    1165:  lea    rsi,[rip+0x2ff4]        # 4160 <SBOX>
    116c:  cmp    rax,0xffffffffffffffff   ; traced?  (returns -1)
    1170:  mov    eax,0xffffffc3
    1175:  lea    rdi,[rip+0x1064]        # 21e0 <eSBOX>
    117c:  cmove  ecx,eax                  ; if traced, key = 0xc3
    ...
    1188:  movzx  edx,BYTE PTR [rdi+rax*1]
    118c:  xor    edx,ecx
    118e:  mov    BYTE PTR [rsi+rax*1],dl
    1191:  add    rax,0x1
    1195:  cmp    rax,0x100
    119b:  jne    1188
```

`PTRACE_TRACEME` returns `-1` when the process is already being traced. The result selects the decryption key via `cmove`:

| state | `ecx` | effect |
|---|---|---|
| normal run | `0x3c` | tables decrypt correctly |
| under `gdb`/`ltrace`/`strace` | `0xc3` | tables are garbage, all keys rejected |

Note there is **no crash, no message, no `exit`** on detection. The program behaves identically and just says `Incorrect.` forever. A solver who starts in a debugger and brute-forces the length will conclude no key is accepted.

The second loop decrypts the four 50-byte schedules in one pass:

```asm
    11b4:  lea    rbx,[rip+0x2f65]        # 4120 <K1>     <- eK1  @ 21a0
    11bb:  lea    r11,[rip+0x2f1e]        # 40e0 <K2>     <- eK2  @ 2160
    11c2:  lea    r10,[rip+0x2ed7]        # 40a0 <R>      <- eR   @ 2120
    11c9:  lea    r9, [rip+0x2e90]        # 4060 <TGT>    <- eTGT @ 20e0
    ...
    1206:  xor    edx,ecx
    1208:  xor    esi,ecx
    120a:  xor    edi,ecx
    120c:  xor    r8d,ecx
    120f:  mov    BYTE PTR [rbx+rax*1],dl
    1212:  mov    BYTE PTR [r11+rax*1],sil
    1216:  mov    BYTE PTR [r10+rax*1],dil
    121a:  mov    BYTE PTR [r9+rax*1],r8b
    121e:  add    rax,0x1
    1222:  cmp    rax,0x32                 ; 50 bytes
    1226:  jne    11f0
    1228:  mov    DWORD PTR [rip+0x2e0e],0x1  # 4040 <ready> = 1
```

### 5.1 The rotated-loop trap

Both loops are **rotated by the compiler**: the entry `jmp` lands *past* the load instructions, so the first iteration uses values already sitting in registers instead of reading the encrypted table.

```asm
    1160:  mov    edx,0x5f
    1181:  jmp    118c                 ; skips the load at 1188
    1188:  movzx  edx,BYTE PTR [rdi+rax*1]
    118c:  xor    edx,ecx              ; iteration 0 uses edx = 0x5f
```

Same pattern for the second loop, whose pre-seeded registers are at `0x119f`–`0x11af`:

```asm
    119f:  mov    r8d,0xfffffffb       ; TGT[0] source = 0xfb
    11a5:  mov    edi,0x38             ; R[0]   source = 0x38
    11aa:  mov    esi,0xfffffff0       ; K2[0]  source = 0xf0
    11af:  mov    edx,0xffffffb8       ; K1[0]  source = 0xb8
    11ec:  jmp    1206                 ; skips the loads at 11f0-1200
```

So index 0 of all five tables comes from **immediates in `.text`**, not from `.rodata`. Dumping the `e*` tables from the file and XOR-ing with `0x3c` gives the wrong byte 0 in each — and byte 0 of the key is `B`, the first character of the flag. Any solver who ignores this gets 49 correct characters and one wrong one, which is a brutal way to lose an hour.

Patch after bulk-decryption:

```python
SBOX[0] = 0x5f ^ 0x3c
K1[0]   = 0xb8 ^ 0x3c
K2[0]   = 0xf0 ^ 0x3c
R[0]    = 0x38 ^ 0x3c
TGT[0]  = 0xfb ^ 0x3c
```

(Equivalently: let the real process do the decryption and dump `.bss` at a breakpoint on `main` — but the `ptrace` check makes that path poisonous unless you neutralise it first. See §8.)

---

## 6. The real check in `main()`

```asm
    12bc:  mov    eax,DWORD PTR [rip+0x2d7e]  # 4040 <ready>
    12c2:  test   eax,eax
    12c4:  je     1323                     ; not booted -> Incorrect.
    12c6:  cmp    r8,0x32                  ; length must be exactly 50
    12ca:  jne    1323
    12cc:  xor    edx,edx                  ; i = 0
    12ce:  lea    r10,[rip+0x2e8b]        # 4160 <SBOX>
    12d5:  lea    r9, [rip+0x2e44]        # 4120 <K1>
    12dc:  lea    r8, [rip+0x2dbd]        # 40a0 <R>
    12e3:  lea    rdi,[rip+0x2df6]        # 40e0 <K2>
    12ea:  lea    rsi,[rip+0x2d6f]        # 4060 <TGT>
    12f1:  jmp    1306
    12f8:  add    rdx,0x1
    12fc:  cmp    rdx,0x32
    1300:  je     13bf                     ; all 50 matched -> print flag
    1306:  movzx  ecx,BYTE PTR [r12+rdx*1] ; c = input[i]
    130b:  movzx  eax,BYTE PTR [r9+rdx*1]  ; a = K1[i]
    1310:  add    al,BYTE PTR [r10+rcx*1]  ; a += SBOX[c]
    1314:  movzx  ecx,BYTE PTR [r8+rdx*1]  ; r = R[i]
    1319:  rol    al,cl                    ; a = rol8(a, r)
    131b:  xor    al,BYTE PTR [rdi+rdx*1]  ; a ^= K2[i]
    131e:  cmp    al,BYTE PTR [rsi+rdx*1]  ; == TGT[i] ?
    1321:  je     12f8
    1323:  ... puts("Incorrect.")
```

The predicate, for every `i` in `[0, 50)`:

```
TGT[i] == ( rol8( (K1[i] + SBOX[input[i]]) mod 256 , R[i] ) ) ^ K2[i]
```

Four operations: S-box substitution, modular add, position-dependent rotate, XOR. No diffusion between byte positions whatsoever — each output byte depends on exactly one input byte. That is the whole weakness. "Industry-standard crypto, symbols and all" is a lie of *composition*: real AES primitives (the S-box) glued into a structure with zero diffusion.

Also note `main` accepts the key either as `argv[1]` (via `strncpy`, 0xff cap) or on stdin via `fgets` + `strcspn` newline strip, printed with the `flag: ` prompt. Success path at `0x13bf` echoes the key back with `Correct! The flag is %s`, so the key **is** the flag.

### 6.1 Decrypted tables (XOR `0x3c`, byte 0 patched)

```
K1  84db2e60576da160ed7e3d41df9ccc5f2789542f8c1eb3fe5453e908aee30c72
    4ed98f3229bd68d2ecebb42970ec35f0ca8c
K2  ccdbbf68604101c7995a7dc2b202134bda8bdc384cec2042f3da4b772b012d43
    745f1dde3ea8e5c50244d47e5ffc9bfea494
R   0404020405040305030506050503070205040307020307040305040602010506
    060602070703030201070303050602010306
TGT c7b1b956e8e48288f141eab828eb6130c347c56794fd979e6c30fc8230615e13
    4c1983485bccc008751d51b9fe125beeef76
```

`SBOX` (256 bytes):

```
637c777bf26b6fc53001672bfed7ab76 d682c97dfa5947f0add4a2af9ca472c0
64fd9326363ff7cc34a5e5f171d83115 04c723a11896059a071280e2eb27b275
09832c1a1b6e5aa0523bcab329e32f84 53d100ed2033b15b6acbbe394a4c58cf
d0efaafb434dfc8545f9027f503c9fa8 51a3408f929d38f5bcb6da2110ff1cd2
cd0c13ec5f974417c4a77e3db75d1973 60814fdc222a908846eeb814de5e0bdb
e0323a0a4906245cc2d3ac629195e479 e7c8376d8dd54ea96c56f4ea657aae08
ba78252ef3a6b4c6e8dd741f4bbd8b8a 703eb5664803f60e613557b986c11d9e
e1f8981169d98e949b1e87e9ce5528df 8cc3890dbfe6426841992d0fb054bb16
```

---

## 7. "Industry-standard crypto" — the tweaked S-box

The first line is the genuine AES S-box, verbatim. The second line should begin `ca 82 c9 7d` and begins `d6 82 c9 7d`. Diffing the whole table against the real AES S-box:

| index | AES | tweaked |
|---|---|---|
| `0x10` | `ca` | `d6` |
| `0x20` | `b7` | `64` |
| `0x33` | `c3` | `a1` |
| `0x4a` | `d6` | `ca` |
| `0x55` | `fc` | `33` |
| `0x66` | `33` | `fc` |
| `0x7e` | `f3` | `1c` |
| `0x8c` | `64` | `b7` |
| `0xc4` | `1c` | `f3` |
| `0xf1` | `a1` | `c3` |

Ten changed entries, and they pair up perfectly: `(0x10, 0x4a)`, `(0x20, 0x8c)`, `(0x33, 0xf1)`, `(0x55, 0x66)`, `(0x7e, 0xc4)`. Five transpositions applied to the AES S-box — which is why the table is still a bijection (`len(set(SBOX)) == 256`), and why a solver who hardcodes the standard AES S-box gets a *mostly* correct answer that fails verification.

Does the tweak actually matter for this key? Yes. ASCII `'3'` is `0x33`, one of the swapped indices, and the flag contains `'3'` five times. Using the real AES value `c3` instead of `a1` corrupts every one of those positions.

The challenge name, the symbol names (`eSBOX`, `K1`, `K2`, `R`), and the flag content (`tw34k3d_sb0x_n0t_4es`) all point at this.

---

## 8. Solving

### 8.1 Inversion

Each position is independent and every operation is invertible:

| forward | inverse |
|---|---|
| `s = SBOX[c]` | `c = SBOX⁻¹[s]` |
| `a = (K1[i] + s) & 0xff` | `s = (a - K1[i]) & 0xff` |
| `a = rol8(a, R[i])` | `a = ror8(a, R[i])` |
| `out = a ^ K2[i]` | `a = out ^ K2[i]` |

So:

```
input[i] = SBOX⁻¹[ ( ror8( TGT[i] ^ K2[i], R[i] ) - K1[i] ) mod 256 ]
```

Note `rol al, cl` on x86 masks the count to 5 bits but rotates an 8-bit operand, so the effective shift is `R[i] & 7`. Every `R[i]` here is in `1..7` anyway, so it makes no difference — but the mask matters if you re-use this solver on another build.

### 8.2 Solver

```python
#!/usr/bin/env python3
# solve.py — recover the key accepted by `tweaked`
data = open('tweaked', 'rb').read()

X = 0x3c  # untraced XOR key from boot(); 0xc3 if a debugger is attached

def dec(off, n):
    return bytearray(b ^ X for b in data[off:off + n])

SBOX = dec(0x21e0, 256); SBOX[0] = 0x5f ^ X   # rotated-loop immediates
K1   = dec(0x21a0,  50); K1[0]   = 0xb8 ^ X
K2   = dec(0x2160,  50); K2[0]   = 0xf0 ^ X
R    = dec(0x2120,  50); R[0]    = 0x38 ^ X
TGT  = dec(0x20e0,  50); TGT[0]  = 0xfb ^ X

assert len(set(SBOX)) == 256, 'S-box is not a bijection'
INV = [0] * 256
for i, v in enumerate(SBOX):
    INV[v] = i

def rol(v, c):
    c &= 7
    return ((v << c) | (v >> (8 - c))) & 0xff if c else v

def ror(v, c):
    c &= 7
    return ((v >> c) | (v << (8 - c))) & 0xff if c else v

key = bytes(INV[(ror(TGT[i] ^ K2[i], R[i]) - K1[i]) & 0xff] for i in range(50))
print(key.decode())

# forward re-check against the exact predicate in main()
assert all(rol((K1[i] + SBOX[key[i]]) & 0xff, R[i]) ^ K2[i] == TGT[i]
           for i in range(50))
print('[+] forward verification passed')
```

```
$ python3 solve.py
BYPASS_CTF{tw34k3d_sb0x_n0t_4es_tr4c3_m3_1f_u_c4n}
[+] forward verification passed
```

Length is 50 = `0x32`, matching the `cmp r8,0x32` gate.

### 8.3 Confirming on the binary

```
$ ./tweaked 'BYPASS_CTF{tw34k3d_sb0x_n0t_4es_tr4c3_m3_1f_u_c4n}'
Correct! The flag is BYPASS_CTF{tw34k3d_sb0x_n0t_4es_tr4c3_m3_1f_u_c4n}
```

Run it **outside** a debugger. Under `gdb` the same key prints `Incorrect.`

### 8.4 Dynamic alternative (defeating the anti-debug)

If you would rather let the binary decrypt its own tables than reimplement `boot()`:

- `LD_PRELOAD` a stub `long ptrace(int r, ...) { return 0; }`, or
- patch `cmove ecx,eax` at `0x117c` to `nop` (5 bytes, `0f 44 c8` → `90 90 90` keeps `ecx = 0x3c`), or
- in gdb, `set $rax = 0` right after the `call 1120 <ptrace@plt>` at `0x115b`.

Then break at `main` and dump `.bss`:

```
(gdb) break *($base + 0x1240)
(gdb) run AAAA
(gdb) dump binary memory sbox.bin ($base+0x4160) ($base+0x4260)
(gdb) dump binary memory sched.bin ($base+0x4060) ($base+0x4152)
```

This also sidesteps the rotated-loop trap entirely, since the real `boot()` writes index 0 from the register immediates for you. Static is faster here, but dynamic is the safer answer if you do not trust your reading of the loop rotation.

---

## 9. Defence-in-depth the challenge used

| trick | location | effect | counter |
|---|---|---|---|
| Decoy verifier with its own fake flag | `verify_license`, `DKEY`, `DCT` | Plausible, trivially solvable, wrong | Check reachability before solving |
| Always-false guard `x(x-1) & 1` | `main+0x72` | Makes the decoy dead code | Reason about the predicate, don't just read the branch |
| Golden-ratio-looking constant `0x61c88647` | `main+0x52` | Makes the guard look like a hash | Ignore; it is cosmetic |
| XOR-encrypted tables | `eSBOX/eK1/eK2/eR/eTGT` | Hides constants from `strings`/casual `xxd` | XOR `0x3c` |
| `ptrace(PTRACE_TRACEME)` key selection | `boot+0x16`..`0x3c` | Silent failure under a debugger | Patch `cmove`, `LD_PRELOAD`, or go static |
| Compiler loop rotation | `boot+0x41`, `boot+0xac` | Byte 0 of all 5 tables lives in `.text` immediates | Patch index 0 by hand |
| AES S-box with 5 transpositions | `SBOX` | Hardcoded AES tables give a near-miss | Diff against the real S-box |
| Real crypto primitives, zero diffusion | `main` round | Looks strong, is byte-independent | Invert per byte |

The lesson the author is teaching: **using a real primitive is not using real crypto**. Authentic AES S-box bytes in a construction with no diffusion, no key derivation and a per-byte comparison is a substitution cipher with extra steps. The target vector `TGT` is simply the encrypted flag, and the "validation" is decryption-by-comparison.

---

## 10. Flag

```
BYPASS_CTF{tw34k3d_sb0x_n0t_4es_tr4c3_m3_1f_u_c4n}
```

Decoy, for the record:

```
BYPASS_CTF{d3c0y_v3r1f13r_n0t_th3_r34l_fl4g}
```
