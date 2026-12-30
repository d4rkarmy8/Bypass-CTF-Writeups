# dead air

> Descriptive title: the supplied prompt does not give an official challenge name.

## Result

**Solvable: yes.** The supplied capture decodes to:

```text
BYPASS_CTF{B4UD_R4T3_1S_NOT_G1V3N}
```

This is the exact case-sensitive message recovered from the uploaded artifact.
It was not submitted to a live CTF scoreboard. Verification consists of clean
UART framing, consistent packet checks, complete index coverage, exact waveform
reconstruction, forward scrambling, and an independently implemented decoder.
There is no separate organizer-supplied hash of the correct flag in this handout.
The SHA-256 values below are reproducibility fingerprints calculated during this
analysis, not an external acceptance oracle.

## 1. Supplied evidence and tools

Input: `handout (3).zip`. Its only non-directory member is
`handout/capture.vcd` (73,556 bytes).

| Artifact | Size | SHA-256 |
|---|---:|---|
| Original ZIP | 29,709 bytes | `fd283c9cb168c5c0964925eb3ae62b104a351576e076b268e0ea8b975c07436f` |
| `capture.vcd` | 73,556 bytes | `f8bab0ab9d6949b85a1e8dba32fb886e9c743a512d0c85312d12f2d4aca5e41d` |

The capture is **a digital logic trace, not an audio file**. An audio spectrogram
or sound decoder is unnecessary.

Requirements: **Python 3.10+; standard library only.** No `pip install` step,
external services, secret keys, or commercial logic-analyzer software are needed.
A waveform viewer is optional; the provided solver operates directly on the VCD.

Run the complete solver directly against the ZIP:

```bash
python solve.py "handout (3).zip" --out work
```

Or run it against an extracted capture:

```bash
python solve.py handout/capture.vcd --out work
```

The solution bundle preserves the uploaded ZIP unchanged under a simpler filename:

```bash
python solve.py original/handout.zip --out replay
python verify_capture.py original/handout.zip
```

## 2. Read the VCD header and identify the useful wire

The header is:

```text
$timescale 1ps $end
$scope module logic $end
$var wire 1 d DATA $end
$var wire 1 n NOISE $end
$upscope $end
$enddefinitions $end
#0
$dumpvars
1d
0n
$end
```

A timestamp such as `#127899045` gives a time in units of the declared
**one picosecond**. A scalar update such as `0d` sets wire `d` to zero.
Its value remains unchanged until the next update for that wire.

The useful signal is **`DATA`, identifier `d`**. The other wire is
**`NOISE`, identifier `n`**. The names suggest their roles, but timing provides
an independent reason to select the data wire:

| Measurement | DATA | NOISE |
|---|---:|---:|
| Recorded levels, including the initial value | 783 | 3,851 |
| Actual edges after the initial value | 782 | 3,850 |
| Smallest recorded dwell interval | 42,633,015 ps | 8,528,314 ps |
| GCD of dwell intervals | 42,633,015 ps | 1 ps |

`DATA` has a clear, exact timing lattice. The noise wire does not have a useful
common clock quantum: its GCD is one picosecond even though its intervals are
millions of picoseconds long.

The actual recording lasts approximately **72.291587464 milliseconds**. The
story's "one night" describes the scenario, not the literal VCD duration.

## 3. Recover the bit period and baud rate

Extract consecutive timestamp differences from the data wire:

```text
127899045, 255798090, 42633015, 85266030, 42633015, ...
```

Every difference is an integer multiple of:

```text
T = 42,633,015 ps = 42.633015 microseconds
```

Compute it rather than guessing a standard baud rate:

```python
from functools import reduce
from math import gcd
T = reduce(gcd, (b - a for a, b in zip(times, times[1:])))
```

The resulting rate is:

```text
baud = 10^12 / 42,633,015
     = 23,456.00000375296 bits/second
     ~= 23,456 baud
```

The tiny difference from 23,456 is consistent with expressing the bit duration
as an integer number of picoseconds. Using 9,600, 19,200, or 38,400 baud would
sample the wrong positions.

Important limitation: the exact-GCD technique works well here because the
handout's data transitions are on an exact grid. A jittery physical capture
would usually need clustering or a timing fit rather than a literal GCD.

## 4. Infer and decode the UART framing

The data wire starts high, and its first falling edge occurs at:

```text
127,899,045 ps = 3 * T
```

The clean interpretation is:

```text
Idle = 1
Start = 0
8 data bits, least-significant bit first
No parity
1 stop bit = 1
Normal, non-inverted polarity
```

This is **UART 8N1**, with a ten-bit frame:

```text
[start][d0][d1][d2][d3][d4][d5][d6][d7][stop]
```

For a falling start edge at time `s`, sample the eight data bits at:

```text
s + (1.5 + k) * T, for k = 0..7
```

Check the stop bit at `s + 9.5*T`. After consuming the frame, resume looking
for the next start edge. Do not mistake falling edges inside data bits for
new frames.

The complete solver tests both polarities, 5 through 9 data bits, no/even/odd
parity, and one/two stop bits: **60 candidate formats** at the recovered clock.
Only normal-polarity **8N1** decodes the capture with zero framing/parity errors.
It yields **144 bytes**.

The first three decoded bytes are:

```text
20 b3 93
```

The first byte is `0x20`: its data bits in chronological, LSB-first order are
`0 0 0 0 0 1 0 0`.

For protocol background only, Microchip's official USART documentation describes
idle-high framing, a start bit, least-significant data bit first, optional parity,
and stop bits. The particular baud rate and format above were inferred from this
capture, not supplied by that documentation:

[Microchip: Frame Formats](https://onlinedocs.microchip.com/oxy/GUID-74F8229E-4C43-4FA0-BE7D-1AA303C6F8A4-en-US-6/GUID-585072A2-2328-4EDD-B24F-E2E7672632B5.html)

## 5. Recover packet boundaries from the gaps

Within a burst, consecutive UART frames start exactly `10*T` apart. After each
third byte, the next start is `13*T` through `17*T` after the previous start.
Those longer intervals identify packet boundaries.

Thus each burst is exactly **three bytes**, and there are **48 bursts**.
The additional idle time beyond the completed ten-bit frame is:

| Extra idle bits between packets | Number of occurrences |
|---:|---:|
| 3 | 6 |
| 4 | 11 |
| 5 | 9 |
| 6 | 11 |
| 7 | 10 |

The total is 47 gaps, as expected between 48 packets. These gaps are longer than
within-packet spacing, but they are not seconds-long silences.

Use the gap structure first; simply grouping every three arbitrary bytes would
not independently establish the packet size.

## 6. Recognize the index/value/check structure

The packet structure is:

```text
[index, scrambled_value, check]
```

The useful integrity relation is:

```python
check == (index ^ scrambled_value)
```

For example:

```text
20 b3 93 -> 0x20 XOR 0xb3 = 0x93 -> keep
07 0a 0d -> 0x07 XOR 0x0a = 0x0d -> keep
19 68 ba -> 0x19 XOR 0x68 = 0x71, not 0xba -> discard
```

Applying this relation gives:

```text
48 total packets
34 checksum-valid packets
14 checksum-invalid packets
```

The valid first bytes are **exactly the indices 0 through 33**, each present
once. Sort those valid packets by index and concatenate their second bytes.
The resulting scrambled payload is:

```text
13ad3c2e0e09c80a7a24f666001101b3620b0c79be5f78bbaba414a727473065b38f
```

This is **34 bytes**. The packet arrival order is deliberately different from
the message order.

**Filter before storing by index.** Several rejected packets reuse valid
indices. For example, the final arrival has index 29:

```text
1d 7e 57 -> bad: 0x1d XOR 0x7e = 0x63
```

Keeping the last occurrence without checking integrity would overwrite the valid
index-29 packet `1d 47 5a` and corrupt the message.

An XOR check is weak error detection, not cryptographic authentication. Here its
interpretation is supported by the complete index sequence, known-prefix fit,
readable full result, and round-trip checks.

## 7. Infer the byte scrambling using the supplied flag prefix

The prompt explicitly gives the flag format, so the first eleven plaintext
bytes are known:

```text
BYPASS_CTF{
```

Try the small family of reversible byte transforms:

```text
encoded[i] = ROL8(plaintext[i], r) XOR ((base + step*i) mod 256)
```

For each rotation `r` from 0 to 7, compute the mask bytes required by the known
prefix. The first two determine `base` and `step`; the remaining nine prefix
bytes test the proposed pattern.

Exactly one candidate in this family fits the complete supplied prefix:

```text
r    = 4
base = 0x37
step = 1
```

Rotating an eight-bit byte by four positions swaps its two nibbles. For the known
prefix the required masks are simply:

```text
37 38 39 3a 3b 3c 3d 3e 3f 40 41
```

A few worked bytes:

| Index | Plaintext | ASCII hex | Nibble-swapped | Mask | Encoded |
|---:|:---:|:---:|:---:|:---:|:---:|
| 0 | B | 42 | 24 | 37 | 13 |
| 1 | Y | 59 | 95 | 38 | ad |
| 2 | P | 50 | 05 | 39 | 3c |
| 3 | A | 41 | 14 | 3a | 2e |
| 4 | S | 53 | 35 | 3b | 0e |

The recovered inverse is:

```python
def swap_nibbles(x: int) -> int:
    return ((x & 0x0f) << 4) | (x >> 4)

plaintext = bytes(
    swap_nibbles(value ^ ((index + 0x37) & 0xff))
    for index, value in enumerate(encoded)
)
```

The important order is **undo XOR first, then swap nibbles**. Swapping before
XORing with the unswapped mask would be a different transformation.

The decoded bytes are:

```text
BYPASS_CTF{B4UD_R4T3_1S_NOT_G1V3N}
```

The last `}` and the entire flag body are recovered from the capture; only the
published prefix was used to infer the transform. Neither solver hard-codes the
final flag string.

## 8. Verification and solvability assessment

The supplied data is sufficient to recover the flag without a missing file or
an unknown external secret. Checks performed:

1. **UART:** 144 frames, zero framing errors; only one clean format among the
   60 tested formats at the recovered bit period.
2. **Packet integrity and coverage:** 34 accepted packets, 14 rejected packets,
   exactly one accepted byte at each index from 0 through 33.
3. **Waveform round trip:** re-encoding all 144 decoded UART bytes at their
   recovered start times reproduces **all 783 recorded DATA levels**, including
   the initial value: all **782 actual edges match exactly**. This checks the
   raw byte decoder, including bytes in rejected packets.
4. **Payload round trip:** reapplying the recovered scrambling formula to the
   decoded text reproduces all 34 accepted scrambled payload bytes.
5. **Replay:** the main solver was run against both the ZIP and the extracted
   VCD. The flag, UART-byte file, and frame records match byte-for-byte.
6. **Independent implementation:** `verify_capture.py` expands the data wire
   onto its recovered bit grid rather than using the main solver's event-based
   midpoint sampling. It returns the same flag and packet counts.

The final flag's SHA-256, computed over the 34 ASCII bytes with **no newline**, is:

```text
bdf462558455a4c71dbcb029cc8c302c839ab580440960e31f9aed65c7373faf
```

`flag.txt` intentionally has a final newline for convenience, so hashing that
file directly produces a different digest. To reproduce the digest above:

```bash
python -c "import hashlib,pathlib; b=pathlib.Path('work/flag.txt').read_bytes().rstrip(b'\n'); print(hashlib.sha256(b).hexdigest())"
```

**Verdict: solved from the provided artifact.** No live scoreboard submission
was performed, and there is no claim of server-side acceptance.

## 9. Expected main-solver output

```text
Capture SHA256: f8bab0ab9d6949b85a1e8dba32fb886e9c743a512d0c85312d12f2d4aca5e41d
Channel: DATA (d)
Bit period: 42633015 ticks = 42.633015 us
Baud: 23456.000003753
UART: 8N1, normal polarity; framing errors: 0
Decoded bytes: 144; bursts: 48; bytes/burst: 3
Packet XOR checks: 34 valid, 14 invalid
Valid indices: 0..33
Encode: ROL8(plain[i], 4) XOR ((0x37 + 1*i) & 0xff)
Waveform round trip: 783 recorded levels match exactly
Payload round trip: all valid payload bytes match exactly
FLAG: BYPASS_CTF{B4UD_R4T3_1S_NOT_G1V3N}
Flag SHA256 (no newline): bdf462558455a4c71dbcb029cc8c302c839ab580440960e31f9aed65c7373faf
```

## 10. Solution-bundle contents

```text
Dead_Drop_Radio_solution/
  README.md
  writeup.md                  This write-up, including both scripts
  solve.py                    End-to-end solver and parameter inference
  verify_capture.py           Independent bit-grid verifier
  original/handout.zip         Unmodified uploaded ZIP, renamed for convenience
  replay.log                  Main solver output for the ZIP
  replay_vcd.log              Main solver output for the extracted VCD
  independent_verification.log
  evidence/
    capture.vcd               Extracted original capture
    uart_bytes.bin            All 144 decoded UART bytes, including bad packets
    encoded_payload.bin       34 accepted, index-ordered scrambled bytes
    flag.txt                  Decoded flag followed by a newline
    frames.json               Start timestamps and byte values for all frames
    evidence.json             Parameters, hashes, format tests, and all packets
```

The next sections contain the complete code, so the Markdown is usable on its
own. Save the first code block as `solve.py`; the independent checker is optional.

## 11. Complete Python solver

```python
#!/usr/bin/env python3
"""Recover the flag from handout/capture.vcd. Python standard library only.

The solver infers the channel, bit period, UART format, packet boundaries,
and a rotation/affine-XOR byte transform, and verifies the packet XOR check. The supplied flag
prefix is used as known plaintext; the final flag is not hard-coded.
"""
from __future__ import annotations

import argparse
from bisect import bisect_right
from collections import Counter
from dataclasses import asdict, dataclass
from functools import reduce
from hashlib import sha256
import json
from math import gcd
from pathlib import Path
import re
import sys
from typing import Any
import zipfile


@dataclass
class Wire:
    identifier: str
    name: str
    events: list[tuple[int, int]]


@dataclass
class Frame:
    start: int
    value: int


@dataclass
class UART:
    data_bits: int
    parity: str
    stop_bits: int
    inverted: bool
    errors: int
    frames: list[Frame]

    @property
    def frame_bits(self) -> int:
        return 1 + self.data_bits + int(self.parity != "none") + self.stop_bits


def load_capture(path: Path) -> tuple[bytes, dict[str, Any]]:
    """Read either the given VCD or the single VCD member of a ZIP safely."""
    source = path.read_bytes()
    info: dict[str, Any] = {
        "input_name": path.name,
        "input_bytes": len(source),
        "input_sha256": sha256(source).hexdigest(),
    }
    if zipfile.is_zipfile(path):
        with zipfile.ZipFile(path) as archive:
            members = [m for m in archive.infolist()
                       if not m.is_dir() and m.filename.lower().endswith(".vcd")]
            if len(members) != 1:
                raise ValueError(f"Expected exactly one VCD member, found {len(members)}")
            member = members[0]
            if member.file_size > 16 * 1024 * 1024:
                raise ValueError("VCD member exceeds the safety limit of 16 MiB")
            raw = archive.read(member)  # Reading also checks the ZIP CRC.
            info["zip_member"] = member.filename
    else:
        raw = source
    info.update(capture_bytes=len(raw), capture_sha256=sha256(raw).hexdigest())
    return raw, info


def parse_vcd(raw: bytes) -> tuple[dict[str, Wire], float, int]:
    """Parse scalar, binary-valued wires and the VCD timescale.

    This deliberately small parser supports the scalar VCD subset in the
    handout. It does not pretend to be a general multi-bit VCD parser.
    """
    text = raw.decode("ascii")
    match = re.search(r"\$timescale\s+(\d+)\s*(s|ms|us|ns|ps|fs)\s+\$end", text)
    if not match:
        raise ValueError("Missing or unsupported VCD timescale")
    seconds_per_tick = int(match[1]) * {
        "s": 1.0, "ms": 1e-3, "us": 1e-6,
        "ns": 1e-9, "ps": 1e-12, "fs": 1e-15,
    }[match[2]]
    wires: dict[str, Wire] = {}
    for width, identifier, name in re.findall(
        r"\$var\s+\S+\s+(\d+)\s+(\S+)\s+(\S+)(?:\s+[^$]*?)?\s+\$end", text
    ):
        if int(width) == 1:
            wires[identifier] = Wire(identifier, name, [])
    t = 0
    for raw_line in text.splitlines():
        line = raw_line.strip()
        if line.startswith("#"):
            new_t = int(line[1:])
            if new_t < t:
                raise ValueError("Non-monotonic VCD timestamps")
            t = new_t
        elif line and line[0] in "01xXzZ" and line[1:] in wires:
            if line[0] not in "01":
                raise ValueError("Unknown/high-impedance values are unsupported")
            events = wires[line[1:]].events
            value = int(line[0])
            if not events or events[-1][1] != value:
                events.append((t, value))
    if not wires or any(not w.events for w in wires.values()):
        raise ValueError("Missing scalar wire events")
    return wires, seconds_per_tick, t


def period_of(wire: Wire) -> int:
    deltas = [b[0] - a[0] for a, b in zip(wire.events, wire.events[1:])]
    positive = [d for d in deltas if d > 0]
    return reduce(gcd, positive) if positive else 0


def decode_uart(wire: Wire, period: int, end_time: int, data_bits: int,
                parity: str, stop_bits: int, inverted: bool) -> UART:
    """Resynchronize at start edges, then sample every bit at its center.

    Doubled timestamps make all half-bit samples exact integer arithmetic.
    No sample grid proportional to the picosecond capture length is allocated.
    """
    times2 = [2 * t for t, _ in wire.events]
    levels = [v ^ int(inverted) for _, v in wire.events]

    def sample(at2: int) -> int:
        j = bisect_right(times2, at2) - 1
        if j < 0:
            raise ValueError("Sample before the first recorded level")
        return levels[j]

    result = UART(data_bits, parity, stop_bits, inverted, 0, [])
    busy_until = -1
    for j in range(1, len(wire.events)):
        start = wire.events[j][0]
        if start < busy_until or levels[j-1] != 1 or levels[j] != 0:
            continue
        if start + result.frame_bits * period > end_time:
            break
        # Start-bit midpoint is start + 0.5 T.
        result.errors += sample(2 * start + period) != 0
        data = [sample(2 * start + (2 * k + 3) * period)
                for k in range(data_bits)]
        value = sum(bit << k for k, bit in enumerate(data))
        offset = 1 + data_bits
        if parity != "none":
            parity_value = sample(2 * start + (2 * offset + 1) * period)
            result.errors += (sum(data) + parity_value) % 2 != int(parity == "odd")
            offset += 1
        result.errors += any(
            sample(2 * start + (2 * (offset + k) + 1) * period) != 1
            for k in range(stop_bits)
        )
        result.frames.append(Frame(start, value))
        busy_until = start + result.frame_bits * period
    return result


def infer_uart(wires: dict[str, Wire], end_time: int
               ) -> tuple[Wire, int, UART, dict[str, Any]]:
    """Choose the regular clocked wire and unique error-free UART format."""
    matches: list[tuple[Wire, int, UART]] = []
    diagnostics: dict[str, Any] = {}
    for wire in wires.values():
        period = period_of(wire)
        deltas = [b[0] - a[0] for a, b in zip(wire.events, wire.events[1:])]
        minimum = min(deltas) if deltas else 0
        diagnostics[wire.name] = {
            "identifier": wire.identifier,
            "recorded_levels": len(wire.events),
            "actual_edges": len(wire.events) - 1,
            "interval_gcd_ticks": period,
            "minimum_interval_ticks": minimum,
            "formats_tested": [],
        }
        # An exact synthetic signal has a useful lattice quantum. Random
        # transitions instead have gcd=1 while their intervals are millions
        # of ticks. This filter avoids treating picoseconds as UART bits.
        if period <= 0 or minimum > 16 * period:
            diagnostics[wire.name]["rejected"] = "No useful exact timing lattice"
            continue
        for inverted in (False, True):
            for width in range(5, 10):
                for parity in ("none", "even", "odd"):
                    for stops in (1, 2):
                        attempt = decode_uart(wire, period, end_time,
                                              width, parity, stops, inverted)
                        diagnostics[wire.name]["formats_tested"].append({
                            "data_bits": width, "parity": parity,
                            "stop_bits": stops, "inverted": inverted,
                            "errors": attempt.errors, "frames": len(attempt.frames),
                        })
                        if attempt.errors == 0 and len(attempt.frames) >= 8:
                            matches.append((wire, period, attempt))
    if len(matches) != 1:
        raise ValueError(f"Expected one clean UART interpretation, found {len(matches)}")
    return (*matches[0], diagnostics)


def reconstruct_events(uart: UART, period: int) -> list[tuple[int, int]]:
    """Regenerate the entire chosen wire from decoded frames and timings."""
    level = 1 ^ int(uart.inverted)
    events = [(0, level)]
    for frame in uart.frames:
        data = [(frame.value >> k) & 1 for k in range(uart.data_bits)]
        logical = [0] + data
        if uart.parity != "none":
            logical.append((sum(data) & 1) ^ int(uart.parity == "odd"))
        logical += [1] * uart.stop_bits
        for k, value in enumerate(logical):
            physical = value ^ int(uart.inverted)
            if physical != level:
                events.append((frame.start + k * period, physical))
                level = physical
    return events


def split_bursts(uart: UART, period: int) -> list[list[Frame]]:
    bursts: list[list[Frame]] = []
    for frame in uart.frames:
        if (not bursts or
                frame.start > bursts[-1][-1].start + uart.frame_bits * period):
            bursts.append([])
        bursts[-1].append(frame)
    return bursts


def rol8(value: int, amount: int) -> int:
    amount %= 8
    return ((value << amount) | (value >> ((8 - amount) % 8))) & 0xff


def infer_transform(encoded: bytes, prefix: bytes
                   ) -> tuple[int, int, int, bytes]:
    """Fit e[i] = ROL8(p[i], r) XOR ((base + step*i) mod 256).

    For each of eight rotations, the first two known prefix bytes determine
    base and step. Every remaining known byte is a test, not a fitted free
    parameter. Require a unique prefix fit before examining the rest.
    """
    if len(prefix) < 3 or len(prefix) > len(encoded):
        raise ValueError("Known prefix must have 3..payload_length bytes")
    candidates: list[tuple[int, int, int, bytes]] = []
    for rotation in range(8):
        keys = [encoded[i] ^ rol8(p, rotation) for i, p in enumerate(prefix)]
        base = keys[0]
        step = (keys[1] - keys[0]) & 0xff
        if all(key == (base + i * step) & 0xff for i, key in enumerate(keys)):
            plain = bytes(rol8(value ^ ((base + i * step) & 0xff), -rotation)
                          for i, value in enumerate(encoded))
            candidates.append((rotation, base, step, plain))
    if len(candidates) != 1:
        raise ValueError(f"Expected one prefix-consistent transform, found {len(candidates)}")
    return candidates[0]


def solve(path: Path, out: Path, prefix: bytes) -> str:
    raw, evidence = load_capture(path)
    wires, tick_seconds, end_time = parse_vcd(raw)
    wire, period, uart, diagnostics = infer_uart(wires, end_time)
    reconstructed = reconstruct_events(uart, period)
    if reconstructed != wire.events:
        raise ValueError("Decoded frames do not reproduce every data-wire transition")
    if uart.data_bits != 8:
        raise ValueError("Expected byte-wide UART frames")
    bursts = split_bursts(uart, period)
    sizes = Counter(map(len, bursts))
    if set(sizes) != {3}:
        raise ValueError(f"Expected fixed three-byte bursts, got {dict(sizes)}")
    packets: list[dict[str, Any]] = []
    recovered: dict[int, int] = {}
    valid = 0
    for arrival, burst in enumerate(bursts):
        index, value, check = (frame.value for frame in burst)
        ok = index ^ value == check
        packets.append({
            "arrival": arrival, "start_tick": burst[0].start,
            "start_bit": burst[0].start // period,
            "index": index, "encoded": value, "check": check,
            "raw_hex": bytes([index, value, check]).hex(), "xor_valid": ok,
        })
        if ok:
            if index in recovered and recovered[index] != value:
                raise ValueError(f"Conflicting valid packets at index {index}")
            recovered[index] = value
            valid += 1
    indices = sorted(recovered)
    if indices != list(range(len(indices))):
        raise ValueError(f"Valid packet indices are not contiguous from zero: {indices}")
    encoded = bytes(recovered[i] for i in indices)
    rotation, base, step, plain = infer_transform(encoded, prefix)
    if not re.fullmatch(rb"BYPASS_CTF\{[\x20-\x7e]+\}", plain):
        raise ValueError(f"Decoded bytes do not match the expected flag syntax: {plain!r}")
    forward = bytes(rol8(value, rotation) ^ ((base + i * step) & 0xff)
                    for i, value in enumerate(plain))
    if forward != encoded:
        raise ValueError("Forward scrambling check failed")
    gaps = [
        (b[0].start - a[-1].start) // period - uart.frame_bits
        for a, b in zip(bursts, bursts[1:])
    ]
    evidence.update({
        "timescale_seconds_per_tick": tick_seconds,
        "capture_end_tick": end_time,
        "channel": wire.name, "channel_identifier": wire.identifier,
        "bit_period_ticks": period, "bit_period_seconds": period * tick_seconds,
        "baud": 1.0 / (period * tick_seconds),
        "uart": {"data_bits": uart.data_bits, "parity": uart.parity,
                 "stop_bits": uart.stop_bits, "inverted": uart.inverted,
                 "framing_errors": uart.errors},
        "decoded_bytes": len(uart.frames), "burst_count": len(bursts),
        "burst_size_histogram": dict(sizes),
        "inter_burst_extra_idle_bits": dict(sorted(Counter(gaps).items())),
        "valid_packets": valid, "invalid_packets": len(packets) - valid,
        "indices": indices, "encoded_payload_hex": encoded.hex(),
        "transform": {"left_rotation": rotation, "mask_base": base,
                      "mask_step": step, "known_prefix": prefix.decode("ascii")},
        "flag": plain.decode("ascii"), "flag_length": len(plain),
        "flag_sha256_no_newline": sha256(plain).hexdigest(),
        "checks": {"all_data_events_reconstructed": True,
                   "recorded_data_levels_matched": len(reconstructed),
                   "forward_scrambling_matches": True,
                   "unique_uart_format": True, "unique_transform_in_tested_family": True},
        "packets": packets, "channel_diagnostics": diagnostics,
    })
    out.mkdir(parents=True, exist_ok=True)
    (out / "capture.vcd").write_bytes(raw)
    (out / "uart_bytes.bin").write_bytes(bytes(f.value for f in uart.frames))
    (out / "encoded_payload.bin").write_bytes(encoded)
    (out / "flag.txt").write_bytes(plain + b"\n")
    (out / "evidence.json").write_text(json.dumps(evidence, indent=2) + "\n", encoding="utf-8")
    (out / "frames.json").write_text(
        json.dumps([asdict(f) for f in uart.frames], indent=2) + "\n", encoding="utf-8")
    print(f"Capture SHA256: {evidence['capture_sha256']}")
    print(f"Channel: {wire.name} ({wire.identifier})")
    print(f"Bit period: {period} ticks = {period * tick_seconds * 1e6:.6f} us")
    print(f"Baud: {evidence['baud']:.9f}")
    print(f"UART: {uart.data_bits}N{uart.stop_bits}, normal polarity; framing errors: {uart.errors}")
    print(f"Decoded bytes: {len(uart.frames)}; bursts: {len(bursts)}; bytes/burst: 3")
    print(f"Packet XOR checks: {valid} valid, {len(packets) - valid} invalid")
    print(f"Valid indices: {indices[0]}..{indices[-1]}")
    print(f"Encode: ROL8(plain[i], {rotation}) XOR (({base:#04x} + {step}*i) & 0xff)")
    print(f"Waveform round trip: {len(reconstructed)} recorded levels match exactly")
    print("Payload round trip: all valid payload bytes match exactly")
    print(f"FLAG: {plain.decode('ascii')}")
    print(f"Flag SHA256 (no newline): {sha256(plain).hexdigest()}")
    return plain.decode("ascii")


def main() -> int:
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("input", type=Path, help="Original handout ZIP or extracted capture.vcd")
    parser.add_argument("--out", type=Path, default=Path("work"), help="Evidence directory")
    parser.add_argument("--prefix", default="BYPASS_CTF{", help="Known ASCII flag prefix")
    args = parser.parse_args()
    try:
        solve(args.input, args.out, args.prefix.encode("ascii"))
    except (OSError, ValueError, zipfile.BadZipFile) as exc:
        print(f"ERROR: {exc}", file=sys.stderr)
        return 1
    return 0


if __name__ == "__main__":
    raise SystemExit(main())

```

## 12. Independent verification script

```python
#!/usr/bin/env python3
"""Independent, bit-grid replay of the recovered interpretation; stdlib only.

Unlike solve.py, this verifier uses the inferred 8N1/XOR/nibble-swap protocol
as known parameters. It does not read solve.py or the included evidence.
Usage: python verify_capture.py original/handout.zip
"""
from __future__ import annotations
from functools import reduce
from hashlib import sha256
from math import gcd
from pathlib import Path
import re
import sys
import zipfile


def verify(path: Path) -> str:
    if zipfile.is_zipfile(path):
        with zipfile.ZipFile(path) as z:
            names = [n for n in z.namelist() if n.endswith('.vcd')]
            if len(names) != 1:
                raise ValueError('Expected exactly one VCD')
            raw = z.read(names[0])
    else:
        raw = path.read_bytes()
    text = raw.decode('ascii')
    times = []
    levels = []
    t = 0
    for line in text.splitlines():
        if line.startswith('#'):
            t = int(line[1:])
        elif line in ('0d', '1d'):
            times.append(t)
            levels.append(int(line[0]))
    period = reduce(gcd, (b-a for a,b in zip(times,times[1:])))
    if period != 42633015:
        raise ValueError(f'Unexpected period: {period}')
    grid = []
    for i, (start, level) in enumerate(zip(times, levels)):
        end = times[i+1] if i+1 < len(times) else (t//period+1)*period
        if start % period or end % period:
            raise ValueError('Off-grid DATA transition')
        grid.extend([level] * ((end-start)//period))
    values, starts = [], []
    i = 1
    while i+9 < len(grid):
        if grid[i-1] == 1 and grid[i] == 0:
            if grid[i+9] != 1:
                raise ValueError('Bad stop bit')
            value = sum(grid[i+1+k] << k for k in range(8))
            values.append(value)
            starts.append(i)
            i += 10
        else:
            i += 1
    groups = []
    for j, (start, value) in enumerate(zip(starts, values)):
        if not j or start-starts[j-1] > 10:
            groups.append([])
        groups[-1].append(value)
    if len(values) != 144 or len(groups) != 48 or any(len(g)!=3 for g in groups):
        raise ValueError('Unexpected byte/packet counts')
    good = [(a,b) for a,b,c in groups if a^b==c]
    good.sort()
    if [a for a,b in good] != list(range(34)):
        raise ValueError('Missing or duplicate valid indices')
    plain = bytearray()
    for index, scrambled in good:
        unmasked = scrambled ^ ((index+0x37)&255)
        plain.append(((unmasked & 15)<<4) | (unmasked>>4))
    if not re.fullmatch(rb'BYPASS_CTF\{[\x20-\x7e]+\}', plain):
        raise ValueError('Invalid flag syntax')
    print('Independent bit-grid decode: PASS')
    print('UART frames: 144; stop errors: 0; bursts: 48')
    print('Checksum-valid packets: 34; checksum-invalid packets: 14')
    print(plain.decode('ascii'))
    print('SHA256 (no newline):', sha256(plain).hexdigest())
    return plain.decode('ascii')


if __name__ == '__main__':
    if len(sys.argv) != 2:
        raise SystemExit('Usage: python verify_capture.py <handout.zip|capture.vcd>')
    try:
        verify(Path(sys.argv[1]))
    except (OSError, ValueError, zipfile.BadZipFile) as exc:
        raise SystemExit(f'ERROR: {exc}')

```

## 13. Complete packet audit

Arrival numbers are zero-based, matching `evidence.json`. Values and checks are hexadecimal; indices are decimal.

| Arrival | Index | Scrambled byte | Check | Result |
|---:|---:|:---:|:---:|:---:|
| 0 | 32 | `b3` | `93` | Keep |
| 1 | 7 | `0a` | `0d` | Keep |
| 2 | 3 | `2e` | `2d` | Keep |
| 3 | 29 | `47` | `5a` | Keep |
| 4 | 25 | `68` | `ba` | Reject |
| 5 | 13 | `11` | `1c` | Keep |
| 6 | 23 | `bb` | `ac` | Keep |
| 7 | 9 | `24` | `2d` | Keep |
| 8 | 4 | `0e` | `0a` | Keep |
| 9 | 17 | `0b` | `1a` | Keep |
| 10 | 22 | `78` | `6e` | Keep |
| 11 | 11 | `66` | `6d` | Keep |
| 12 | 10 | `f6` | `fc` | Keep |
| 13 | 38 | `87` | `66` | Reject |
| 14 | 8 | `7a` | `72` | Keep |
| 15 | 30 | `30` | `2e` | Keep |
| 16 | 6 | `d9` | `cc` | Reject |
| 17 | 33 | `8f` | `ae` | Keep |
| 18 | 51 | `9f` | `09` | Reject |
| 19 | 15 | `b3` | `bc` | Keep |
| 20 | 35 | `22` | `16` | Reject |
| 21 | 49 | `aa` | `c4` | Reject |
| 22 | 26 | `14` | `0e` | Keep |
| 23 | 24 | `ab` | `b3` | Keep |
| 24 | 25 | `a4` | `bd` | Keep |
| 25 | 16 | `62` | `72` | Keep |
| 26 | 5 | `09` | `0c` | Keep |
| 27 | 31 | `65` | `7a` | Keep |
| 28 | 53 | `b4` | `3c` | Reject |
| 29 | 57 | `21` | `b2` | Reject |
| 30 | 39 | `bb` | `54` | Reject |
| 31 | 19 | `79` | `6a` | Keep |
| 32 | 2 | `3c` | `3e` | Keep |
| 33 | 14 | `01` | `0f` | Keep |
| 34 | 27 | `a7` | `bc` | Keep |
| 35 | 21 | `5f` | `4a` | Keep |
| 36 | 0 | `13` | `13` | Keep |
| 37 | 20 | `be` | `aa` | Keep |
| 38 | 40 | `b8` | `9d` | Reject |
| 39 | 28 | `27` | `3b` | Keep |
| 40 | 4 | `d0` | `1b` | Reject |
| 41 | 18 | `0c` | `1e` | Keep |
| 42 | 6 | `c8` | `ce` | Keep |
| 43 | 50 | `a0` | `ea` | Reject |
| 44 | 12 | `00` | `0c` | Keep |
| 45 | 56 | `ce` | `ce` | Reject |
| 46 | 1 | `ad` | `ac` | Keep |
| 47 | 29 | `7e` | `57` | Reject |
