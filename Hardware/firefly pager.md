# firefly pager

**Flag** `BYPASS_CTF{F0LLOW_THE_C4LL_GR4PH}`

The handout contains a 417-byte raw ARM Cortex-M0 firmware image. The firmware runs two routines that produce flag-like text or data. I traced the buffer read by the memory-mapped transmit loop, then reproduced that path in Python to recover the flag.

## 1. Find the reset handler

Load `handout/firefly_pager.bin` at address `0x00000000` as little-endian ARM Thumb code. The first eight bytes form the initial stack pointer and reset vector.

| Image offset | Value | Meaning |
| --- | --- | --- |
| `0x0000` | `0x20004000` | Initial stack pointer |
| `0x0004` | `0x00000009` | Reset vector, with bit 0 selecting Thumb mode |

Clearing bit 0 gives the first instruction address, `0x0008`. That instruction calls the main routine at `0x00F8`.

## 2. Trace the buffer used by the transmitter

The main routine constructs the bytes `DE C0 AD 42` and combines them into the seed `0xDEC0AD42`. It passes that seed to both generators. The destination pointers show which output actually reaches the transmit loop.

| Call site | Target | Output buffer | What happens to the output |
| --- | --- | --- | --- |
| `0x012C` | `0x0078` | `SP + 4` | Produces a convincing 28-byte decoy. The transmit path never reads this buffer. |
| `0x0134` | `0x0098` | `SP + 32` | Produces 33 bytes. The loop at `0x013E` XORs them with the table at `0x0180` and writes the result to `SP + 68`. |

The decoy is reached from reset too. The decisive evidence is at `0x0152`, where the transmit loop loads each byte from the final buffer at `SP + 68`. The `STR` at `0x0156` stores that byte value in a word write to `0x40000000`. The loop sends 33 values before entering the idle loop.

## 3. Reproduce the 33 transmitted bytes

The generator at `0x0098` initializes four 32-bit words from the seed and three literals at `0x00EC`, `0x00F0`, and `0x00F4`. It calls the add–XOR–rotate routine at `0x0018` four times before emitting any bytes.

For byte index `i`, it takes word `i % 4` and extracts byte `(i // 4) % 4` from that word, counting from the least significant byte. It mixes the state again after every group of four output bytes. The main routine XORs those bytes with the table addressed by the literal at `0x0160`.

Run the following from the directory containing the original ZIP. It uses only the Python standard library and reads the firmware directly from the archive.

```bash
python3 - 'handout (4).zip' <<'PY'
import sys
from struct import unpack_from
from zipfile import ZipFile

with ZipFile(sys.argv[1]) as archive:
    rom = archive.read("handout/firefly_pager.bin")

_, reset = unpack_from("<II", rom)
assert reset == 0x00000009

seed = 0xDEC0AD42
literal_b, literal_c, literal_d = unpack_from("<III", rom, 0x00EC)
state = (seed, literal_b, seed ^ literal_c, literal_d)
table, = unpack_from("<I", rom, 0x0160)
mask = 0xFFFFFFFF

def rol32(word, count):
    return ((word << count) | (word >> (32 - count))) & mask

def mix(a, b, c, d):
    a = (a + b) & mask
    d = rol32(d ^ a, 16)
    c = (c + d) & mask
    b = rol32(b ^ c, 12)
    a = (a + b) & mask
    d = rol32(d ^ a, 8)
    c = (c + d) & mask
    b = rol32(b ^ c, 7)
    return a, b, c, d

for _ in range(4):
    state = mix(*state)

transmitted = bytearray()
for i in range(33):
    byte_index = (i // 4) % 4
    stream_byte = (state[i % 4] >> (8 * byte_index)) & 0xFF
    transmitted.append(rom[table + i] ^ stream_byte)
    if i % 4 == 3:
        state = mix(*state)

print(transmitted.decode("ascii"))
PY
```

The static reconstruction prints the bytes in transmit order.

```text
BYPASS_CTF{F0LLOW_THE_C4LL_GR4PH}
```
