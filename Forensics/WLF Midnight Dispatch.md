# WLF Midnight Dispatch

> **Standalone writeup.** This document contains the complete solution narrative, every solver
> source file, all recovered answers and verification values, and the final flag inline.
> No external workspace files are required to follow or reproduce the solution.
>
> **Recovered flag:** `BYPASS_CTF{4_fr3qu3ncy_c4rr13d_h0p3}`

**Flag:** `BYPASS_CTF{4_fr3qu3ncy_c4rr13d_h0p3}`

## Description

the challenge handout `WLF_Midnight_Dispatch.pcap` contains a synthetic passive capture from the fictional "Silent Relay" network. It carries a fragmented control manifest and seven encoded application streams. The decoded streams interleave into a nested pcap, which contains 18 encrypted archive sequences plus a small inner control protocol (`LDP3`/`LDA3`/`LDC3`).

Sequences 1–17 each decrypt to two JSON puzzle records. Solving both records produces two canonical plaintext answers; joining them with LF (no trailing newline) gives the key material for the next sequence. Sequence 18 is the terminal sequence and decrypts directly to the UTF-8 flag.

The challenge spans 34 puzzles: clock/filter inversion, Reed–Solomon and Berlekamp–Welch decoding, Viterbi decoding, convolution and CRT recovery, audio tone codebooks, BWT/MTF coding, Huffman and Hamming codes, binary linear systems, combinatorial reconstruction, and hash-chained records.

## Challenge Mechanics

### Layer 1 — Fragmented pcap and seven masked streams

- The original capture is the challenge handout `WLF_Midnight_Dispatch.pcap`.
- IPv4 fragments must be reassembled by `(src, dst, proto, ip_id)` before interpreting UDP.
- IPv4 fragments from `192.0.2.1` (IP ID `1111`) reassemble to a 4914-byte UDP datagram whose payload is `SRCTRL9\0` followed by a 4906-byte JSON manifest (the `control.json` entry in Appendix C, SHA-256 `b0901bdc63bd72919e1974ccf15b9ee2e8099557d022a2bbaf29e5cfa0e5cec6`).
- The manifest defines 7 flows, each with 106 logical chunks. Frames use the layout:

  ```text
  magic "SR9" (3) | stream (1) | sequence:u16be | epoch (1) |
  body length:u16be | encoded body | CRC32be over preceding bytes
  ```

- Frames are accepted only when the CRC matches and the epoch equals the manifest value. Chunk order wraps modulo 65536 around the flow's `first_seq`.
- Each flow has 9 calibration pairs of 8-byte hex values. Every pair XORs to the same 8-byte mask. For chunk `logical_index`, decoded byte `j` is:

  ```text
  body[j] XOR mask[(j + logical_index) mod 8]
  ```

- Concatenating each flow's decoded chunks matches the manifest stream SHA-256. Interleaving streams 0–6 round-robin produces 474,764 bytes, and zlib inflation yields the nested pcap the recovered `archive.bin` value (536,835 bytes, SHA-256 `0c9d4f007ed0ce9f779f400247f389ae48060793edd3b2652a76274846065d32`).

### Layer 2 — Inner archive and encrypted sequences

- the recovered `archive.bin` value contains 1405 packets. After IPv4 reassembly there are 703 UDP datagrams: 659 `LDA3`, 35 `FILL` decoys, 8 `LDP3`, and 1 `LDC3`.
- `LDC3` carries the inner JSON control (the `inner_control.json` entry in Appendix C). Its defining fields are:

  ```json
  {
    "edition": "second set",
    "count": 18,
    "stream": "XOR SHAKE256(domain ASCII || sequence u32be || previous UTF-8); inflate zlib",
    "sequence": "1-based",
    "initial": "recovered dispatch",
    "previous": "canonical record answers in printed order, joined by LF, no trailing LF",
    "terminal": "UTF-8 flag",
    "record_encoding": "LNP3 magic; repeated u32le length | UTF-8 JSON records",
    "domain": "SR",
    "anchor_sha256": "020aa81df45d267af1e5b657e7082d3c73ead168487b02908f1c5c1b419aee5d"
  }
  ```

- `LDP3` records are six compressed dispatch fragments with deliberate duplicate candidates. Selecting the six parts whose concatenation hashes to `anchor_sha256` and inflating gives the initial previous value:

  ```text
  DISPATCH-E5B241C50A25B46745FF3982A11009449B701063650A22E0
  ```

- `LDA3` records use the framed format `magic:4 | sequence:u16be | part:u16be | total:u16be | len:u16be | payload | crc32be`. Reassembling CRC-valid parts yields encrypted sequence blobs 1–18 (the recovered `sequences.json` value).

### Layer 3 — Rolling decryption and record chain

- For sequence `n`, with 1-based sequence number and previous bytes `prev`:

  ```text
  key = SHAKE256(b"SR" || uint32be(n) || prev).digest(len(ciphertext))
  plaintext = zlib.decompress(ciphertext XOR key)
  ```

- For sequences 1–17, the plaintext is an `LNP3` record stream:

  ```text
  b"LNP3" | repeated (u32le length | UTF-8 JSON record)
  ```

  Each sequence contains exactly two records in printed order.
- For the first sequence, `prev` is the recovered `DISPATCH-...` string.
- For later sequences, `prev` is `answer1 + "\n" + answer2`, using the canonical answers of the previous sequence, with no trailing newline.
- Sequence 18 has no `LNP3` wrapper; its zlib-inflated plaintext is the terminal UTF-8 flag.

## Solve Flow

1. Reassemble IPv4 fragments from the original pcap and read the `SRCTRL9` manifest.
2. Validate and decode all seven `SR9` masked streams, verify stream hashes, interleave, and inflate `archive.bin`.
3. Reassemble the nested pcap, parse inner control and records, and recover the `LDP3` dispatch token using `anchor_sha256`.
4. Reassemble `LDA3` sequences 1–18 and save them as hex in the recovered `sequences.json` value.
5. Decrypt sequence 1 with the dispatch token; solve "Drift Register" and "Numbered Shares".
6. For sequences 2–17, alternate decryption and solving the two embedded puzzles; update `prev` with the LF-joined canonical answers.
7. Decrypt sequence 18 with the sequence-17 answer pair to obtain the flag.
8. Run `python3 verify_chain.py` to validate the archive digest, answer files, embedded hashes, all sequence decryptions, and the terminal flag.

## Key Steps by Sequence

| Seq | Rec | Puzzle | Key method | Answer |
|---:|---:|---|---|---|
| 1 | 1 | Drift Register | Brute-force gain/period and modal bias over 35 calibration rows per device (5 bad/device); invert monotone clock formula and sort event IDs by recovered time | the `ans01.txt` entry in Appendix B |
| 1 | 2 | Numbered Shares | Recover each share's `x` from the quadratic/cubic position fields; Berlekamp–Welch degree-11 recovery over F65537 with 9 corrupted of 40 shares; verify `answer_sha256` | the `ans02.txt` entry in Appendix B |
| 2 | 1 | Trellis Echo | Correlate the 12 training traces to infer masks `31,23,29` and polarities `010`; Viterbi-decode 756 input bits; check tail state and trailing CRC32 | the `ans03.txt` entry in Appendix B |
| 2 | 2 | Differential Stream | Undo per-frame XOR-differencing with key `(parent_crc XOR seq*41) & 255`; validate length/CRC and choose valid replicas; extract offset 256 | the `ans04.txt` entry in Appendix B |
| 3 | 1 | Latent Channel | 8-state dynamic programming over 180 observations; compare `(cost, path)` to enforce cost and lexicographically smallest path tie-break | the `ans05.txt` entry in Appendix B |
| 3 | 2 | Redundant Delta Log | Decode five replicas per sequence using starting previous byte and XOR key; differential decode and filter by CRC32; take unique valid 8-byte blocks | the `ans06.txt` entry in Appendix B |
| 4 | 1 | Circular Multiplication | Solve the 17-cell cyclic convolution kernel over F257 from 25 probe pairs; invert the kernel on two target blocks; strip zero padding | the `ans07.txt` entry in Appendix B |
| 4 | 2 | Phantom Choir: Detuned Pilot | Pilot bursts measure 656 and 820 samples, giving clock factor `41/40`; message alternates `820/656` samples from start 394; subtract stereo channels to cancel common-polarity decoys; decode 6 sync + 48 message + 7 base-32 CRC symbols | the `ans08.txt` entry in Appendix B |
| 5 | 1 | Last Logbook: Anonymous Media | Calibrate clock offsets (`amber +473`, `obsidian -219`); pair fragments within ±2 ticks; validate 42 SHA-256 headers and chain from genesis to the trusted terminal digest | the `ans09.txt` entry in Appendix B |
| 5 | 2 | Anonymous Erasure Rows | Map lanes to x coordinates using calibration labels; interpolate degree-5 polynomials over F257 from 7 of 9 lane values per stripe; concatenate constant-first coefficients | the `ans10.txt` entry in Appendix B |
| 6 | 1 | Spectrum Card | Training gives 624 samples/symbol and clock factor `39/40`; learn 32-symbol tone-pair codebook; determine delta 78 and start 254, alternate 624/702-sample durations; decode message and verify base-32 CRC | the `ans11.txt` entry in Appendix B |
| 6 | 2 | Lane Permutation | Calibration consensus (34/38 identical votes) gives original-byte position and XOR mask per exported lane; reconstruct 62 words, truncate to 491 bytes, verify SHA-256 | the `ans12.txt` entry in Appendix B |
| 7 | 1 | Erased Stripes | Parse six 199-byte shards; validate header+block CRC; recover missing lane 6 by XOR of present lanes 0–5; concatenate data lanes and verify SHA-256 | the `ans13.txt` entry in Appendix B |
| 7 | 2 | Archive of Echoes: Broken Directory | Parse two header revisions, XOR-whiten, expand RLE (`count,value` vs `value,count`), undo XOR-delta, validate CRC32; search 29-block chain by ordinal mod 8, parent low byte, terminal CRC, and archive SHA-256 | the `ans14.txt` entry in Appendix B |
| 8 | 1 | Eight-Lane Stegogram | Infer bit permutation and mask from 80 probes; invert channel samples; correct Hamming(7,4) low 7 bits; extract nibbles from positions 3,5,6,7 MSB-first | the `ans15.txt` entry in Appendix B |
| 8 | 2 | Sequence Alignment | Backward DP over 94×101 symbols with substitution/deletion/insertion costs; greedily choose `D`, then `I`, then `M` among optimal transitions for lexicographically smallest operation string | the `ans16.txt` entry in Appendix B |
| 9 | 1 | Textile Codec | Majority vote of four MTF witnesses per index; undo RLE, MTF, and cyclic BWT via CRC/format; chain 16 frames by index and previous CRC low byte; concatenate message chunks | the `ans17.txt` entry in Appendix B |
| 9 | 2 | Residue Chronicle | Infer each channel's nonzero gain/bias from 13 test vectors with 2 faults; compute affine residues; CRT over subsets of 19 of 24 channels where solution `< 2^150`; verify 19-byte SHA-256 | the `ans18.txt` entry in Appendix B |
| 10 | 1 | Resonance Kernel | RANSAC solve for 9 newest-first coefficients and bias from 41 trials with 9 replaced readings; try all 96 circular rotations and recursively invert the causal filter; verify ASCII CRC32 | the `ans19.txt` entry in Appendix B |
| 10 | 2 | Broken Telegraph: Lost Codebook | Try all 4! missing canonical-Huffman lengths and all burst positions/lengths in two windows; repair transmitted bits, deinterleave 4 lanes, decode exactly 86 symbols, verify CRC32 | the `ans20.txt` entry in Appendix B |
| 11 | 1 | Postfix Scriptorium | Brute-force 6! tag-to-operation bijections against 35 calibration traces (5 altered), accepting 30 matches; evaluate 60 programs as ASCII bytes and verify CRC32 | the `ans21.txt` entry in Appendix B |
| 11 | 2 | Adjacent Powers | Probe gives `A(x)=p^k(x)` and `B(x)=p^(k+1)(x)=p(A(x))`, so `p^-1(y)=A(B^-1(y))`; output preimages for the 23 targets | the `ans22.txt` entry in Appendix B |
| 12 | 1 | Sheared Codebook | Infer serializer permutation `5,2,3,1,4,6,0` and polarity `0011110` by consensus over 224 noisy nibble observations; reorder bitplanes, correct Hamming(7,4), extract nibbles, verify big-endian CRC32 | the `ans23.txt` entry in Appendix B |
| 12 | 2 | Fragment Pool | Reassemble 5 fragments per frame using page CRC32; validate 38-byte frames, BLAKE2s-96 digest, and CRC32; chain sequences 0–5 from zero parent to trusted terminal digest | the `ans24.txt` entry in Appendix B |
| 13 | 1 | Transposed Bitplanes | Recover bit permutation and polarity from 64 noisy calibration pairs; decode eight bit-plane RLE streams; reassemble 491 bytes and verify SHA-256 | the `ans25.txt` entry in Appendix B |
| 13 | 2 | Parity Cathedral: Twin Choirs | Berlekamp–Welch recovers degree-7 sum polynomial and degree-14 product polynomial from 36 surviving pairs with 9 corrupted pairs; branch over 256 root assignments on 8 good points to recover both degree-7 polynomials; list 9 bad x values | the `ans26.txt` entry in Appendix B |
| 14 | 1 | Carved Record Trail | Scan for marker `9d5352`; validate payload length bounds, SHA-256 digest prefix, and CRC32; chain records by sequence and parent digest from zero to trusted terminal, concatenating ASCII payloads | the `ans27.txt` entry in Appendix B |
| 14 | 2 | Affine Transport | Recover odd multiplier 205 and bias 248 from 41 calibration pairs with 6 faults; invert `e[i]=f(p[i] XOR prev_encoded)` starting with feedback 227; verify archive SHA-256 | the `ans28.txt` entry in Appendix B |
| 15 | 1 | Binary Lattice | For each of 20 output bits, RANSAC over 21 noisy traces to solve the 20-bit parity mask plus constant; invert the 20×20 GF(2) affine map on 47 capture blocks; emit five lowercase hex digits per block | the `ans29.txt` entry in Appendix B |
| 15 | 2 | Stripe Morgue | For each of 8 groups and 20 columns, Berlekamp–Welch degree-7 interpolation across 12 shards with 2 corrupted rows; verify good rows, identify corrupt shard IDs, parse 8 frames in logical chunk order, concatenate text | the `ans30.txt` entry in Appendix B |
| 16 | 1 | Overlapping Export | Fill cyclic 101-cell source from 15 rotated 16-cell fragments; consistency selects right-rotation (`-rot`) with zero overlap conflicts; return 22 requested cells | the `ans31.txt` entry in Appendix B |
| 16 | 2 | Drifted Public Clocks | RANSAC-fit an integer quadratic per channel (positive leading coefficient) from 13 tie points with false points; solve each target local tick for unique reference tick `< 100000` | the `ans32.txt` entry in Appendix B |
| 17 | 1 | Causal Order | Enumerate each group's four-position assignments satisfying slot sum and weighted rank sum; DFS over disjoint covers with precedence constraints; identify the unique order matching CRC32 | the `ans33.txt` entry in Appendix B |
| 17 | 2 | Feedback Alphabet | Calibrate `c[i]=m[i]+k[i mod period]+a*c[i-1] mod 251` across nine known probe sequences (one bad cell); find period 6, `a=222`, combined initial value 136; invert the 32-symbol target ciphertext | the `ans34.txt` entry in Appendix B |
| 18 | — | Terminal | Decrypt with the LF-joined answers from sequence 17; plaintext is the raw UTF-8 flag | the `flag.txt` entry in Appendix B |

## Selected Canonical Answers

- Sequence 1 / Numbered Shares: `11540,9449,7881,10318,52953,25129,1736,38012,11176,29138,15245,23213`
- Sequence 2 / Trellis Echo: `P9LUF4TSJXNNBMYBAY3WDCMMDHRLE9E5Q4BNDYXYHQGU4JLNEDYCZ9RNHR9NHNPNT6B2KZU6C7ZLPNS87WYXEBNSUS|31,23,29|010`
- Sequence 2 / Differential Stream: `NT3KXMCCG5MWI76YPGQUNMYVGL46DFIPS4KORBCRLVX6M2ZO`
- Sequence 4 / Circular Multiplication: `BHR5CJLRXQK4CZZJ3FYUNUK8KGPF8AKH`
- Sequence 4 / Phantom Choir: `LSBDY9LC7XK28B4WXEFFJGLE8LMQDT25KRLVBHT2YBGTFH83`
- Sequence 6 / Lane Permutation: `SHARPYUF4ET7RZM55JBXB6QVMV4IW4AWD24QAFLLDKGUTAFL`
- Sequence 7 / Erased Stripes: `5QIXSRXDQ7ONHPURNSRO6RELGAFBEDT3KACWFCMMJIJVQK3B`
- Sequence 8 / Eight-Lane Stegogram: `MSE4UU25ZTSP34UJTVYTDLJNKB7DF5DFFSGNZEL5TC5QHF6M`
- Sequence 9 / Residue Chronicle: `281334436544721811827645983324748684604864091|C01,C02,C04,C06,C17`
- Sequence 11 / Adjacent Powers: `12,34,32,4,3,13,6,5,18,26,42,0,14,40,17,23,26,37,35,40,0,23,18`
- Sequence 12 / Fragment Pool: `DCTJWL3DEG8KEKF85GXUBUWMUKBF45GSYK4NCD8Q6ZEST4WE`
- Sequence 14 / Carved Record Trail: `F4NG8GC2GSCKRXG52TEFGG3RY8E5LQZWZ4MDDFE67AHUFEZS`
- Sequence 14 / Affine Transport: `GKWFSNBNLCB3NE5ZXR2R2QIYZRMGXAA547JNV6DDBEOC2FJA`
- Sequence 16 / Overlapping Export: `7,148,183,233,109,17,64,71,133,32,191,93,144,118,64,2,203,208,241,214,125,136`
- Sequence 16 / Drifted Public Clocks: `20782,67015,56149,55579,14384,78284,68694,49040,34389`
- Sequence 17 / Feedback Alphabet: `83CK6UCFSGCZC3JT3GWTFBFH295C5FUW`

All 34 canonical answers are preserved verbatim in the `ans01.txt` entry in Appendix B through the `ans34.txt` entry in Appendix B. Longer answers include:

- Sequence 1 / Drift Register (1086 bytes) → the `ans01.txt` entry in Appendix B
- Sequence 5 / Last Logbook (610 bytes) → the `ans09.txt` entry in Appendix B
- Sequence 6 / Spectrum Card (352 bytes) → the `ans11.txt` entry in Appendix B
- Sequence 7 / Archive of Echoes (993 bytes) → the `ans14.txt` entry in Appendix B
- Sequence 9 / Textile Codec (1056 bytes) → the `ans17.txt` entry in Appendix B
- Sequence 15 / Binary Lattice (281 bytes) → the `ans29.txt` entry in Appendix B
- Sequence 15 / Stripe Morgue (1280 bytes) → the `ans30.txt` entry in Appendix B

## Solve Scripts

The complete retained source files are reproduced in Appendix A and use only the Python standard library:

- `recover_archive.py`: reassembles IPv4 fragments from the original pcap, decodes the seven `SR9` streams, validates hashes, inflates the recovered `archive.bin` value, parses inner `LDP3`/`LDA3`/`LDC3` records, recovers the dispatch token, and writes the recovered `sequences.json` value.
- `decrypt_chain.py`: decrypts and parses sequences 1–17 using the canonical answer values in Appendix B and verifies the sequence-18 terminal flag. Use `--write-notes` to regenerate the decrypted JSON records.
- `verify_chain.py`: end-to-end verification of archive digest, dispatch token, sequence set, answer files (no trailing newlines), per-sequence key hashes, embedded answer hashes, record notes, and the terminal flag.

Run verification from the challenge directory:

```bash
python3 recover_archive.py
python3 verify_chain.py
```

Additional one-off solvers for the 34 record puzzles were executed inline during the solve; their exact canonical outputs are preserved in Appendix B and the decrypted evidence described in the narrative above.

## Self-Contained Reproduction Guide

- **Final flag:** `BYPASS_CTF{4_fr3qu3ncy_c4rr13d_h0p3}`
- **Solver/verification code:** included in Appendix A (`decrypt_chain.py`, `recover_archive.py`, `verify_chain.py`).
- **Recovered answers and flags:** reproduced verbatim in Appendix B.
- **Extracted inputs/working values:** reproduced in Appendix C where textual and compact; large original challenge media/archives remain the original challenge handouts and are fully parsed by the included solver code.

The appendices are part of this writeup; nothing below depends on files outside this document.

## Appendix A — Complete Solver and Verification Source Code

The following source listings are complete. Paths such as `data/...`, `answers/...`, or `/tmp/...` inside the code are working-directory locations used during the original run; every algorithm, constant, table, and parsing step is included here.

### `scripts/decrypt_chain.py`

````python
#!/usr/bin/env python3
"""Decrypt and parse the 18 WLF Midnight Dispatch archive sequences."""

from __future__ import annotations

import argparse
import hashlib
import json
import struct
import zlib
from pathlib import Path

ROOT = Path(__file__).resolve().parents[1]
DATA = ROOT / "data"
ANSWERS = ROOT / "answers"
NOTES = ROOT / "notes"


def load_sequences() -> dict[int, bytes]:
    raw = json.loads((DATA / "sequences.json").read_text(encoding="utf-8"))
    return {int(k): bytes.fromhex(v) for k, v in raw.items()}


def load_metadata() -> dict:
    return json.loads((DATA / "sequence_metadata.json").read_text(encoding="utf-8"))


def decrypt_sequence(sequences: dict[int, bytes], sequence: int, previous: bytes) -> bytes:
    ciphertext = sequences[sequence]
    key = hashlib.shake_256(
        b"SR" + struct.pack("!I", sequence) + previous
    ).digest(len(ciphertext))
    plaintext = bytes(a ^ b for a, b in zip(ciphertext, key))
    return zlib.decompress(plaintext)


def parse_lnp3(buffer: bytes) -> list[dict]:
    if buffer[:4] != b"LNP3":
        raise ValueError(f"missing LNP3 magic: {buffer[:16]!r}")
    position = 4
    records: list[dict] = []
    while position < len(buffer):
        length = struct.unpack("<I", buffer[position : position + 4])[0]
        position += 4
        records.append(json.loads(buffer[position : position + length].decode("utf-8")))
        position += length
    return records


def answer_bytes(answer_file: str) -> bytes:
    return (ROOT / answer_file).read_bytes()


def sequence_key(metadata: dict, sequence: int) -> bytes:
    entry = next(item for item in metadata["sequences"] if item["sequence"] == sequence)
    first = answer_bytes(entry["records"][0]["answer_file"])
    second = answer_bytes(entry["records"][1]["answer_file"])
    return first + b"\n" + second


def decrypt_all(write_notes: bool = False) -> dict:
    sequences = load_sequences()
    metadata = load_metadata()
    dispatch = (DATA / "dispatch.txt").read_bytes()

    result = {"sequences": [], "terminal_flag": None}
    for entry in metadata["sequences"]:
        sequence = entry["sequence"]
        previous = dispatch if sequence == 1 else sequence_key(metadata, sequence - 1)
        plaintext = decrypt_sequence(sequences, sequence, previous)
        records = parse_lnp3(plaintext)
        names = [record["record"] for record in records]
        expected = [record["record"] for record in entry["records"]]
        if names != expected:
            raise AssertionError(f"sequence {sequence}: record names {names} != {expected}")
        if write_notes:
            (NOTES / f"seq{sequence:02d}_records.json").write_text(
                json.dumps(records, indent=2) + "\n", encoding="utf-8"
            )
        result["sequences"].append({"sequence": sequence, "records": names})

    final_previous = sequence_key(metadata, 17)
    terminal = decrypt_sequence(sequences, 18, final_previous).decode("utf-8")
    flag_file = (ANSWERS / "flag.txt").read_text(encoding="utf-8")
    if terminal != flag_file:
        raise AssertionError("terminal plaintext does not match answers/flag.txt")
    result["terminal_flag"] = terminal
    return result


def main() -> None:
    parser = argparse.ArgumentParser()
    parser.add_argument(
        "--write-notes",
        action="store_true",
        help="rewrite notes/seqXX_records.json from the decrypted data",
    )
    args = parser.parse_args()
    result = decrypt_all(write_notes=args.write_notes)
    print(f"[+] decrypted {len(result['sequences'])} sequences (34 records)")
    print(f"[+] terminal flag: {result['terminal_flag']}")


if __name__ == "__main__":
    main()
````

### `scripts/recover_archive.py`

````python
#!/usr/bin/env python3
"""Recover the inner archive and encrypted sequence blobs from the original pcap.

Pipeline:
  1. Reassemble IPv4 fragments in WLF_Midnight_Dispatch.pcap.
  2. Read the SRCTRL9 control manifest and decode the seven app streams.
  3. Interleave streams, zlib-inflate the nested pcap, and extract LDA3 blocks.
  4. Recover the LDP3 dispatch token and save the 18 encrypted sequences.
"""

from __future__ import annotations

import hashlib
import itertools
import json
import struct
import zlib
from collections import defaultdict
from pathlib import Path

ROOT = Path(__file__).resolve().parents[1]
PCAP = ROOT / "attachments" / "WLF_Midnight_Dispatch.pcap"
DATA = ROOT / "data"


def read_ipv4_packets(path: Path) -> list[bytes]:
    data = path.read_bytes()
    magic = data[:4]
    if magic in (b"\xd4\xc3\xb2\xa1", b"\x4d\x3c\xb2\xa1"):
        endian = "<"
    elif magic in (b"\xa1\xb2\xc3\xd4", b"\xa1\xb2\x3c\x4d"):
        endian = ">"
    else:
        raise ValueError(f"unsupported pcap magic {magic.hex()}")

    linktype = struct.unpack(endian + "I", data[20:24])[0]
    pos = 24
    packets: list[bytes] = []
    while pos + 16 <= len(data):
        _ts_sec, _ts_frac, incl_len, _orig_len = struct.unpack(
            endian + "IIII", data[pos : pos + 16]
        )
        pos += 16
        frame = data[pos : pos + incl_len]
        pos += incl_len
        if linktype == 1:  # Ethernet
            ethertype = struct.unpack("!H", frame[12:14])[0]
            if ethertype != 0x0800:
                continue
            packets.append(frame[14:])
        elif linktype == 101:  # Raw IPv4
            packets.append(frame)
        else:
            raise ValueError(f"unsupported pcap linktype {linktype}")
    return packets


def reassemble_udp(ip_packets: list[bytes]) -> list[dict]:
    groups: dict[tuple, list[tuple[int, bytes]]] = defaultdict(list)
    unfragmented: list[tuple[tuple, bytes]] = []

    for ip in ip_packets:
        if len(ip) < 20 or ip[0] >> 4 != 4:
            continue
        ihl = (ip[0] & 0x0F) * 4
        total_len = struct.unpack("!H", ip[2:4])[0]
        proto = ip[9]
        ident = struct.unpack("!H", ip[4:6])[0]
        flags_frag = struct.unpack("!H", ip[6:8])[0]
        offset = (flags_frag & 0x1FFF) * 8
        more = (flags_frag >> 13) & 1
        key = (ip[12:16], ip[16:20], proto, ident)
        payload = ip[ihl:total_len]
        if more or offset:
            groups[key].append((offset, payload))
        else:
            unfragmented.append((key, payload))

    ip_datagrams: list[tuple[tuple, bytes]] = []
    for key, frags in groups.items():
        frags.sort(key=lambda item: item[0])
        buf = bytearray()
        for offset, fragment in frags:
            end = offset + len(fragment)
            if len(buf) < end:
                buf.extend(b"\x00" * (end - len(buf)))
            buf[offset:end] = fragment
        ip_datagrams.append((key, bytes(buf)))
    ip_datagrams.extend(unfragmented)

    datagrams: list[dict] = []
    for key, ip_payload in ip_datagrams:
        if len(ip_payload) < 8:
            continue
        sport, dport, udp_len, _checksum = struct.unpack("!HHHH", ip_payload[:8])
        if 8 <= udp_len <= len(ip_payload):
            payload = ip_payload[8:udp_len]
        else:
            payload = ip_payload[8:]
        datagrams.append(
            {
                "src": ".".join(map(str, key[0])),
                "dst": ".".join(map(str, key[1])),
                "sport": sport,
                "dport": dport,
                "payload": payload,
            }
        )
    return datagrams


def recover_outer_archive() -> None:
    datagrams = reassemble_udp(read_ipv4_packets(PCAP))

    control_payload = None
    for datagram in datagrams:
        if datagram["payload"].startswith(b"SRCTRL9\x00"):
            control_payload = datagram["payload"][len(b"SRCTRL9\x00") :]
            break
    if control_payload is None:
        raise RuntimeError("SRCTRL9 control message not found")

    manifest = json.loads(control_payload.decode("utf-8"))
    (DATA / "control.json").write_text(
        json.dumps(manifest, indent=2) + "\n", encoding="utf-8"
    )

    flow_payloads: dict[int, dict[int, bytes]] = defaultdict(dict)
    flows_by_tuple = {
        (flow["src"], flow["dst"], flow["sport"], flow["dport"]): flow
        for flow in manifest["flows"]
    }

    for datagram in datagrams:
        payload = datagram["payload"]
        if len(payload) < 13 or payload[:3] != b"SR9":
            continue
        key = (datagram["src"], datagram["dst"], datagram["sport"], datagram["dport"])
        flow = flows_by_tuple.get(key)
        if flow is None:
            continue
        stream = payload[3]
        sequence = int.from_bytes(payload[4:6], "big")
        epoch = payload[6]
        body_len = int.from_bytes(payload[7:9], "big")
        if len(payload) != 13 + body_len:
            continue
        body = payload[9 : 9 + body_len]
        crc = int.from_bytes(payload[9 + body_len : 13 + body_len], "big")
        if (zlib.crc32(payload[:-4]) & 0xFFFFFFFF) != crc:
            continue
        if stream != flow["stream"] or epoch != flow["epoch"]:
            continue
        logical_index = (sequence - flow["first_seq"]) % 65536

        masks = {
            bytes(a ^ b for a, b in zip(bytes.fromhex(pair[0]), bytes.fromhex(pair[1])))
            for pair in flow["calibration"]
        }
        if len(masks) != 1:
            raise RuntimeError(f"inconsistent calibration for stream {stream}")
        mask = next(iter(masks))
        decoded = bytes(
            byte ^ mask[(j + logical_index) % 8] for j, byte in enumerate(body)
        )
        flow_payloads[stream][logical_index] = decoded

    decoded_streams: dict[int, bytes] = {}
    for flow in manifest["flows"]:
        stream = flow["stream"]
        chunks = flow_payloads[stream]
        expected_chunks = (flow["length"] + 639) // 640
        if sorted(chunks) != list(range(expected_chunks)):
            raise RuntimeError(
                f"stream {stream}: expected chunks 0..{expected_chunks - 1}, "
                f"got {len(chunks)}"
            )
        stream_bytes = b"".join(chunks[i] for i in range(expected_chunks))
        digest = hashlib.sha256(stream_bytes).hexdigest()
        if digest != flow["sha256"] or len(stream_bytes) != flow["length"]:
            raise RuntimeError(f"stream {stream} digest/length mismatch")
        decoded_streams[stream] = stream_bytes

    interleaved = bytearray()
    max_len = max(len(value) for value in decoded_streams.values())
    for index in range(max_len):
        for stream in sorted(decoded_streams):
            data = decoded_streams[stream]
            if index < len(data):
                interleaved.append(data[index])

    archive = zlib.decompress(bytes(interleaved))
    archive_digest = hashlib.sha256(archive).hexdigest()
    if archive_digest != manifest["archive_sha256"]:
        raise RuntimeError("nested archive SHA-256 mismatch")
    if len(interleaved) != manifest["compressed_bytes"]:
        raise RuntimeError("interleaved byte count mismatch")
    (DATA / "archive.bin").write_bytes(archive)

    manifest["_recovered"] = {
        "decoded_stream_count": len(decoded_streams),
        "nested_archive_bytes": len(archive),
        "nested_archive_sha256": archive_digest,
        "control_sha256": hashlib.sha256(control_payload).hexdigest(),
    }
    (DATA / "manifest_summary.json").write_text(
        json.dumps(manifest["_recovered"], indent=2) + "\n", encoding="utf-8"
    )
    print(
        f"[+] outer archive recovered: {len(archive)} bytes, "
        f"sha256={archive_digest}"
    )


def recover_inner_sequences() -> None:
    archive_path = DATA / "archive.bin"
    datagrams = reassemble_udp(read_ipv4_packets(archive_path))

    lda_parts: dict[int, dict[int, bytes]] = defaultdict(dict)
    ldp_parts: dict[int, list[bytes]] = defaultdict(list)
    ldc_payloads: list[bytes] = []

    for datagram in datagrams:
        payload = datagram["payload"]
        magic = payload[:4]
        if magic == b"LDC3":
            ldc_payloads.append(payload[4:])
            continue
        if magic not in (b"LDA3", b"LDP3"):
            continue
        if len(payload) < 16:
            continue
        sequence, part, total, body_len = struct.unpack("!HHHH", payload[4:12])
        if len(payload) != 16 + body_len:
            continue
        body = payload[12 : 12 + body_len]
        crc = int.from_bytes(payload[12 + body_len : 16 + body_len], "big")
        if (zlib.crc32(payload[: 12 + body_len]) & 0xFFFFFFFF) != crc:
            continue
        if magic == b"LDA3":
            if part in lda_parts[sequence]:
                raise RuntimeError(f"duplicate LDA3 part {sequence}/{part}")
            lda_parts[sequence][part] = body
        elif magic == b"LDP3":
            ldp_parts[part].append(body)

    if len(ldc_payloads) != 1:
        raise RuntimeError(f"expected one LDC3 control, got {len(ldc_payloads)}")
    inner_control = json.loads(ldc_payloads[0].decode("utf-8"))
    (DATA / "inner_control.json").write_text(
        json.dumps(inner_control, indent=2) + "\n", encoding="utf-8"
    )

    sequences: dict[str, str] = {}
    for sequence in sorted(lda_parts):
        parts = lda_parts[sequence]
        if sorted(parts) != list(range(len(parts))):
            raise RuntimeError(f"missing LDA3 parts for sequence {sequence}")
        blob = b"".join(parts[i] for i in range(len(parts)))
        sequences[str(sequence)] = blob.hex()
    if sorted(map(int, sequences)) != list(range(1, 19)):
        raise RuntimeError(f"unexpected sequence set: {sorted(map(int, sequences))}")
    (DATA / "sequences.json").write_text(
        json.dumps(sequences, separators=(",", ":")) + "\n", encoding="utf-8"
    )

    anchor = inner_control["anchor_sha256"]
    choices = [sorted(set(ldp_parts[i])) for i in sorted(ldp_parts)]
    dispatch = None
    for combination in itertools.product(*choices):
        compressed = b"".join(combination)
        if hashlib.sha256(compressed).hexdigest() == anchor:
            dispatch = zlib.decompress(compressed).decode("utf-8")
            break
    if dispatch is None:
        raise RuntimeError("could not recover matching LDP3 dispatch")
    (DATA / "dispatch.txt").write_text(dispatch, encoding="utf-8")
    print(
        f"[+] inner archive parsed: {len(sequences)} sequences, "
        f"dispatch={dispatch}"
    )


def main() -> None:
    DATA.mkdir(parents=True, exist_ok=True)
    recover_outer_archive()
    recover_inner_sequences()


if __name__ == "__main__":
    main()
````

### `scripts/verify_chain.py`

````python
#!/usr/bin/env python3
"""End-to-end verification of the WLF Midnight Dispatch artifacts."""

from __future__ import annotations

import hashlib
import json
from pathlib import Path

from decrypt_chain import decrypt_all, load_sequences, load_metadata

ROOT = Path(__file__).resolve().parents[1]
DATA = ROOT / "data"
ANSWERS = ROOT / "answers"
NOTES = ROOT / "notes"
EXPECTED_TERMINAL = "BYPASS_CTF{4_fr3qu3ncy_c4rr13d_h0p3}"


def verify_files() -> None:
    archive = (DATA / "archive.bin").read_bytes()
    control = json.loads((DATA / "control.json").read_text(encoding="utf-8"))
    digest = hashlib.sha256(archive).hexdigest()
    assert digest == control["archive_sha256"], "nested archive digest mismatch"

    dispatch = (DATA / "dispatch.txt").read_text(encoding="utf-8")
    assert dispatch == "DISPATCH-E5B241C50A25B46745FF3982A11009449B701063650A22E0"

    sequences = load_sequences()
    assert sorted(sequences) == list(range(1, 19)), "sequence set mismatch"

    metadata = load_metadata()
    assert len(metadata["sequences"]) == 17

    for entry in metadata["sequences"]:
        sequence = entry["sequence"]
        answer_paths = []
        for index, record in enumerate(entry["records"]):
            path = ROOT / record["answer_file"]
            answer = path.read_bytes()
            assert not answer.endswith(b"\n"), f"{path} has trailing newline"
            assert len(answer) == record["answer_length"], f"{path} length mismatch"
            answer_paths.append(answer)
        key = answer_paths[0] + b"\n" + answer_paths[1]
        key_digest = hashlib.sha256(key).hexdigest()
        assert key_digest == entry["prev_key_sha256"], f"sequence {sequence} key digest mismatch"

        notes_path = NOTES / f"seq{sequence:02d}_records.json"
        assert notes_path.exists(), f"missing {notes_path}"

    terminal = (NOTES / "seq18_terminal.txt").read_text(encoding="utf-8")
    flag = (ANSWERS / "flag.txt").read_text(encoding="utf-8")
    assert terminal == flag == EXPECTED_TERMINAL

    # Verify hashes embedded in notes where an answer_sha256 field exists.
    for entry in metadata["sequences"]:
        sequence = entry["sequence"]
        records = json.loads((NOTES / f"seq{sequence:02d}_records.json").read_text(encoding="utf-8"))
        for index, record in enumerate(records):
            answer = (ROOT / entry["records"][index]["answer_file"]).read_bytes()
            answer_digest = hashlib.sha256(answer).hexdigest()
            found = _find_key(record, "answer_sha256")
            if found is not None:
                assert found == answer_digest, f"answer hash mismatch at seq {sequence} rec {index + 1}"

    # Seq 9 record 2's sha256 hashes the 19-byte big-endian integer, not the answer text.
    residue_answer = (ANSWERS / "ans18.txt").read_text(encoding="utf-8")
    residue_int = int(residue_answer.split("|", 1)[0])
    residue_hash = hashlib.sha256(residue_int.to_bytes(19, "big")).hexdigest()
    assert residue_hash == "662242b36d909afa3119839d9f29cdfde9e791171474694556266a74ca6cbd60"


def _find_key(value, key: str):
    if isinstance(value, dict):
        if key in value and isinstance(value[key], str):
            return value[key]
        for child in value.values():
            found = _find_key(child, key)
            if found is not None:
                return found
    elif isinstance(value, list):
        for child in value:
            found = _find_key(child, key)
            if found is not None:
                return found
    return None


def main() -> None:
    verify_files()
    result = decrypt_all(write_notes=False)
    assert result["terminal_flag"] == EXPECTED_TERMINAL
    print("[+] artifacts, record hashes, sequence keys, and terminal flag verified")
    print(f"[+] flag: {result['terminal_flag']}")


if __name__ == "__main__":
    main()
````


## Appendix B — Complete Recovered Answers, Flags, and Canonical Values

Every recovered answer/flag file used by this challenge is reproduced below verbatim (except the human-readable answer index, which is represented by the actual answer files and the narrative above).

### `answers/flag.txt`

````text
BYPASS_CTF{4_fr3qu3ncy_c4rr13d_h0p3}
````

### `answers/ans01.txt`

````text
T953TN338,X2T8BATAV,UKZ5YV6VL,VMUC6J3EV,GGDPWCL5G,36QVMZ68X,S765Y5BFT,YFTHEDUFZ,6BKBWDVK7,549ETQGHH,2QT3Z72KV,P64Z7VLDQ,6XJ9ENGXV,3UTYCQAH3,WHZKGN5QW,78HS8357V,DHBTWXE7A,Q8EGR58HP,7VK8UVZUD,89QGJADCN,FM8LMWY4Q,MSQ4MBKEH,H35PNT35E,YGNB9DZDP,VMKXJJBVF,GD6BXGYGN,2UF7PMWHV,TNPBRUL7J,F5W33253W,7368FERJC,63WPSF878,TQU57GTB9,S3VH2XN69,KHVWBSQK7,S63G6ZD3M,ZUQ7ECRPA,ERWWGJSW2,7VXBZBB3X,3PHBJ33AP,KQKC77R9A,VDBR4W4BB,27E33FAPS,P2ABE4RHJ,7KHJPTF7Y,NXJUHTJFH,S6TPZ5U73,EKNA9R3MV,HVPHHMEWU,LJP3H6SAK,GGEDR2G7R,7D52J36VQ,VQMDW6VAS,UBBLBS8MP,FX55PMN3Y,4N7UPF9HT,MH28PH9NY,R5NGNZ5G7,P7WSGCQV7,9XUAVYR76,YX5ALRSKD,ATZ6KPB6F,ZX4V2JKC7,NZUPPT4Y7,ADZAJ5N2P,3UQ45VV9F,B9HWR53TT,XKP8CW5PD,MSYSKT9Y3,3HTNSMUMD,TLJMV4E8Q,3ZP5N8HRL,SUT4732UV,CCJTWBP6M,JAWSL9NDV,UYLV8M45Q,K4HH828V6,3UY3GZCZF,TRZYYLQ85,JS2VPCRWB,RCD23KRSK,94KW84ZAM,CE39ETHPQ,XZJMET97N,HRBJS9YG2,5NGEWYW5F,495EXYKFE,9PKQ42AJ3,4HQVYHL4H,6AL38YV8Y,ATCZVB3AF,HW7XCXAUK,D577TXU3M,XG7T978A8,U6Y357JY5,4AW8PSJ9Z,JGA3UE85K,PFNPF8GKN,XBAFKEPL7,KN56H2LLR,ZKYD8UFKA|D00:3,-344,7;D01:3,-14,10;D02:4,30,6;D03:5,559,9;D04:4,-647,10;D05:5,179,8;D06:4,701,8
````

### `answers/ans02.txt`

````text
11540,9449,7881,10318,52953,25129,1736,38012,11176,29138,15245,23213
````

### `answers/ans03.txt`

````text
P9LUF4TSJXNNBMYBAY3WDCMMDHRLE9E5Q4BNDYXYHQGU4JLNEDYCZ9RNHR9NHNPNT6B2KZU6C7ZLPNS87WYXEBNSUS|31,23,29|010
````

### `answers/ans04.txt`

````text
NT3KXMCCG5MWI76YPGQUNMYVGL46DFIPS4KORBCRLVX6M2ZO
````

### `answers/ans05.txt`

````text
958|FDFCAFECEFCEGHAFGAFAFCEGABFDBAFGAABACCBFAFBHABFABBFEGHABFAFECECCEFCAFEDGAAFDGFCCCAFGAFCECEGAFABFCAFGABBGABHAFDAFCCCCAFCABHHAFDGBFACEBHHAFCCEFCCCCFCCEDGAAFCCCCCAFGAFACCCCCEEGACEGABH
````

### `answers/ans06.txt`

````text
NFVE4SKR59Q7KKFDMEG94XWFWSFN7X48MYRDXHCNKDAMFRLZ
````

### `answers/ans07.txt`

````text
BHR5CJLRXQK4CZZJ3FYUNUK8KGPF8AKH
````

### `answers/ans08.txt`

````text
LSBDY9LC7XK28B4WXEFFJGLE8LMQDT25KRLVBHT2YBGTFH83
````

### `answers/ans09.txt`

````text
EP32R6E7QXE7,9UDWZ8S3GWMG,PYUBCUCV7Y2Y,GPMTZYS5Q6YP,DKE6VAX8F2CS,K3NMDV9Z23NS,D7JJCF3XFFZP,UXAV9KRUZVJB,CZNS68RXAJQY,XRAUKFXHKPRF,A4JFB7BJLZSR,6LCZ4Q9PSTWL,3EAJBBBQ9PXD,NM5ZZUQRM78Y,V5KUQKQNBAWW,WFKCFP33XUB4,SQRY2VG8ZP9H,6ZMD42FGS64P,LQNKL8P34J4B,VBWKLDQRHKJF,SXDRQ4S44Q7N,GBUL5YV54BTJ,4CCG69VY52M2,THFRAY62XN9Q,98BCM9L65ZXL,LXH2PD9HM3Q4,P9YC3XJXJWBZ,EXVCUKGR68VU,RXERGAJT26J2,2A8AFXG9UM9N,945AXYTYS5D3,TG7RB763DJSR,GNTGE82ZYXT5,93ZEE75U4UWX,3J8KKWJEGLUG,WC26JRQH7LER,P2LNRTR82HR5,GQ8BK3XS6PZH,XENSK3RKF89M,JSLGQRC639JZ,KXHVC3ZFRVQR,RKC8YBEHNNKP|3b3a0911c65ea35984f9aec34bae0a31f225686380e1fd4c35e6d25aaaf0cdb0
````

### `answers/ans10.txt`

````text
RVCGARNV8WEGD3D9WJYVKF6KDC2YJFBMM5958L3W9JNEXLEV
````

### `answers/ans11.txt`

````text
XAFJKJ3M299LA4EVL3LVQFFGLQYHHZQA3GC87ERZTGXE39S8LR2EKTN929WPMDN9|750/2025,750/1875,375/1500,675/2175,375/1200,975/2250,975/1500,975/2175,675/2025,975/1200,375/1575,675/1200,675/1875,750/2250,750/2175,675/1500,675/1575,375/1875,750/1500,750/1950,750/1575,375/2250,375/1950,675/2250,375/2025,750/1200,975/2025,975/1950,375/2175,975/1875,675/1950,975/1575
````

### `answers/ans12.txt`

````text
SHARPYUF4ET7RZM55JBXB6QVMV4IW4AWD24QAFLLDKGUTAFL
````

### `answers/ans13.txt`

````text
5QIXSRXDQ7ONHPURNSRO6RELGAFBEDT3KACWFCMMJIJVQK3B
````

### `answers/ans14.txt`

````text
4RWSP5RJRS8WBX67NMJ6ETKZXJDTLH2N7TRFFMGN3HRMCUSUXJ4A5HVVWCHL22LAP2XT7VEYYVTFAENCL49QWFJGYQA2NBWLHYRC98TQ2S9E6TKD6P4WYAPZQAKW4Y9VL72S8A7F72BL7MEACHRYQ4SSCWW3RQCW7G4SAPMFZ63PAW92AWRYV3A8AH5GUDQVMMUR2QJBDCRPEG4ZG7UB23JCMLURC32RXECQY5MBK6S8ZC4MSAZC36GKUHCDBYTX955J9ERXP7GBB5D3M2WEXUKXEXPAE2DKJHYJL5HURAEPRAL6J8FFZV72KAG457A8ZH42MV8ZG266BDS4K99BKPKZZLKYB2MZQL8ARL96UF39U4BSRV4LYNYH9MEFQLVADVJW9WGJLA88GUC3Z32R7E7S7KE2V6W9UKXZXDE3FNB3X8WJE73QHR5Y9CQM93H9NS862F255HSVZ25NXXWMR7YZR7U7BXKJTMRAZTU96BMDSJ6AAU8PHUWGRF3U4LR7PEAMBSELHNPQ6VZZS5FHTMJU2PWXBXMDKPDVV52PJBVQZQMAEFG7N62VWKPUDGN7X7DRS3JVTSHLM3L6WUW8W44UQJRLTSRTT5HKR9FEQYQCZPKAKQ6XSQA45PSWZUY23VLUC5BFDZA4W5RC8ZT8X7NX6ZSX6ZXC2VHUZLTYW3AZK6MSVDFWATY3C6SGDRJ248XGHKX6SSE947976DXYXVLYRD5WF5CKPWLD99LNKUMMJBHGAZGCG6NCZ3WNWUQHPB2A4XUB93V5NA2PZ9HXVTCP7CADHXM3JKX76UPMVJPWJY76DFHKKS5HB49WX7FCRTM4NX7DAE3MFKPXMD89CS69QS5QL8FNAQRA83BQVEQ2JUFAX3ZJAM53QX9W8HLZL3MXV97HX62PH8KY7FBLEX5HFPESRSSP7TBXER7RHB5E74T3SXL9C7UKRKF3T6S87EXVQSCTHRYYSM9TN6E3T32NWX32LWXV8
````

### `answers/ans15.txt`

````text
MSE4UU25ZTSP34UJTVYTDLJNKB7DF5DFFSGNZEL5TC5QHF6M
````

### `answers/ans16.txt`

````text
161|MMDMMIMMMMMMMMMMMMMMMMMMMIIMMDDMIMMMMMIMMMIMMMMDMIMMIMDMMMMMIMMMMMMMMMMMMIMMMMMMMMMMMMIMMMMIMDMMDIMMMDMMMIIMM
````

### `answers/ans17.txt`

````text
GP2JL3QD2K9MV24U2Y2VGDUSPL9NY2WZFK2C2DKXUN4N7TTBRE4ZD6ETVQA9QAD3E4SZFFSTXH9PKVJUZMCH8LZGFHRKE2EG8NP8ZGNX8FVMBRC4C3224VMQTZP7V4NE49Z7KFUMEHUE4FPTX75K7BVAAYJVLAR2QDTT7QZ6X9JQLJDS4U3JMG6QN5N2XZF2UV9WXU926L3FB5ZUPRYFAHJBL2HY6VHQKUF2ZECLDPC9QWFUQRTYEXG2769YDKEUGSEL9G9UQMXYW6STRMX9WUSQ5U6HA9J3C8DDSW36GYJYKTGESVV3VPANBBJ7P8CZ5XP69MSFM4GTB9EVU4P3XXU6L9VDL2TNP9VE3KVG7X6EH9LA2G3D4RBM28RWRZ28KW69RZURGQPCD4N4Z443G7EB5F5DKV78CJMM6VFVWLWDKNA88D8CEA4WF979K4FBBUHTJR8YV46W5K947HBDSP9FD6UKC2HWA5YHN3PMVPFHD5AMEJALUAP8MAQTX9Q6UT849JPJXTZG85BGZGX835H2ULSUTCURHQNNVHPWAKPHE9RKM3WCE7K9GDWBSCKLNJ8FKXHGEQZDHE7FHKM2S3R5NWHUTM8QCYF73Z5WAXLK2SYM56VYLEZ93QEQLLEE7ZRNDFUMMAHB5EDKV99KWGTYYMTNZEYNRE3637V2DMEMZH63KDMA5SEENX6UQVCMWSAC7R9HGCTA83UF7YKKAPHG4YU5ZQCFNZPV2ZS53C9KDGCUPT49D6X2ZBUBW6FXVKC4AJ6FT8R6UFAZJ6GC6MUQSCFU454XJPAYSW9K7J7U43EPK7HNFCWPAS9CPRXMLHW32D4KK5HC2UM2UTPK5J3TYL25SN576BD5T5D2AYWCP8XMFYWKGV7ETJ243LZJQJ8DP2AZJTZMSE83VTG989BP4H953JQ8HELH982SSF3MC4GU2F8JW4ART4M6UTDU8YUM5M9A2TV8CZ6Y7P72FV36NU4NGB9YWQAVYRS6ESRZ5QLHU7XQAEUP5LCBET3KM27PF4VMPA4X65H46MLBPQKHUJP5439P
````

### `answers/ans18.txt`

````text
281334436544721811827645983324748684604864091|C01,C02,C04,C06,C17
````

### `answers/ans19.txt`

````text
EDTD5S76C4WS9ULK2DJZXDWWUPS5RAP966GNPMMNL9V5356EFX57B3ZS3V5P3APL4ZTND8GA6JLC2D2QJASSLU9EUDU5Z6TN|1,-3,-3,3,1,2,2,-3,-3,-9
````

### `answers/ans20.txt`

````text
KR2FWWR2X8G7KFDKHW5KZ242TQRGBCPKS2Z39S5FXN25NCP2EZRH32DBBBMPXHM9MWZSRHHGSPRYN47SPFT72V|48:3,257:2|4:6,5:5,F:7,M:4
````

### `answers/ans21.txt`

````text
Y89HQAPUYN6LA7MF7AHB9JCNSKAFYX7FZNZFUL795TFMJTAV3ABME4U29BS8|ez:SUB,ko:XOR,mi:ROL,ra:MIX,su:MUL,ve:ADD
````

### `answers/ans22.txt`

````text
12,34,32,4,3,13,6,5,18,26,42,0,14,40,17,23,26,37,35,40,0,23,18
````

### `answers/ans23.txt`

````text
9DSNDK92RQQSKH4UYY3AEJH77FP4P87M2UN9NY768G8FPHCS6PQPPMLKQJW6KSGS94MFGTW28YQCUJ8ZPZLLKRYZNFKXXTDC3VTJFSKCVQH43VGS8FD8SEAE|5,2,3,1,4,6,0|0011110
````

### `answers/ans24.txt`

````text
DCTJWL3DEG8KEKF85GXUBUWMUKBF45GSYK4NCD8Q6ZEST4WE
````

### `answers/ans25.txt`

````text
OJE2FS72F5S27FOWXQCMR2AIFP76LID4QULD2LB47V4M7IA2
````

### `answers/ans26.txt`

````text
53581,35587,55413,17647,6341,29581,45074,28269|54160,2434,4978,57709,53648,44473,55252,21398|745,2477,6372,6385,17411,23043,23764,25969,26859
````

### `answers/ans27.txt`

````text
F4NG8GC2GSCKRXG52TEFGG3RY8E5LQZWZ4MDDFE67AHUFEZS
````

### `answers/ans28.txt`

````text
GKWFSNBNLCB3NE5ZXR2R2QIYZRMGXAA547JNV6DDBEOC2FJA
````

### `answers/ans29.txt`

````text
b3a35,9b499,0b770,3b7cf,63ecb,01f76,9f623,d1ab7,749af,96de1,e3add,ee5d0,d93f9,91385,3fd69,5ff2f,e6a1f,95408,de1da,42aa1,4ba1e,29dd6,bb89d,63a78,d87e4,5c8f8,8da8b,9476b,d8834,442d1,48e65,dc70b,265e9,31909,6a7f6,d946c,f5929,900e3,44315,154da,dbe23,f4d8d,e0e65,3b544,f6f2c,e6d59,82e42
````

### `answers/ans30.txt`

````text
CBCGF9AMXUU7Z6CB2UYVGAMBVBRGMZJC84CTZK5L9MY9ANYZEHT3MZPE8K6EHNNBJKRNC4GPEYAEDLBZ5VED9GD6E2D7PKV3QV9EB7K5BPFEQQ9D4U5RA2CM4F3H8PUTBFKF5RWXZCH5M4MN4N64FXZG9DXBXLWQFRASMPVHL8VBX6QA6FW8V5VMHW8VCWRS4WMZV53ACEY7XMWUWEXU8W6HBH59ULS8P3EXZXJNBCWXNMN7Q6MXS7FN9WNHVJPSR5PV64XWZWEWXJB9R5D7WYR5FGUJKJ8NMQDY37UBN94BMA2FMU57GALMRKHGS6PPK84U8ZQGRBERRXE88FJNDBVNRN6PEYLYT9KG92TGMUCAL4WBCZENAE4E6A523UKVWDH82MBM82YTBU487W439N7YXQXQRBZB58VRPSUTHUCA8BPFAGCSBU4R8KN5CADV2J28H3KEQ4U3UGRCYEJFHK5XM3ZDU59BL4XDQAMMBVH8TG3YHPPMJCC8X89XUKAMUWGVLVSAKZV5G5YPDUGTFTLZTHUP48A8JZHP6UTNMCCDBBMXYTX7DGJ4MLYMUVSJBKCNN46KRA242GYUFCFK9E8PCEXYJTPNA86349SSXLCL26AQ9ZWX7GWLY5A6MP783H4FVRVMJPD2QQBRHREPXE2LKZLHHLN5NR2UDPFFD8NJ79PTRP725J7NGZ459B6B4ZVK9NR8P2KNZAPLT5NCD47PTZB9HA3BTCEGWQKZQ53WNUNSMFCWJ292VBHC3356CZ852WWDFDBFZ67TQ7TBGYT42VMUCUUXWFRM3WVSCECQVDJWDBNFR5C4D9BUHNKYRHG6AMVKZT3HUUGG6ALTTAZJG24R4TDSSWN2X3AEDNHTRGMA82HESMXC865BKHXFWCUNVCC6MQHUQDQX79JDZSGX7QGW5RZ8JTJ2NMU4GPUNSCSSTNWSFWNTNUV3LNKNUS9MKSHTTK2PQ74LPJH3LCPGQHWKLPPPBYA7CN95SJCKBS8TZHNYKFEYLT7MH6J74XMUW6Z8VTMBKMHBC8JFX5UJ5GNLKKPTSAWLCBP6MVRHEQ2XV33XQF3LE5NX6976H2MXAFKL8P4TRB5CSVAGVXQGXLCK44K2|7ZRRQ6AHB,9BFFRDLHF,DKAA6Y8ZH,DQJ4B5HYD,FZABMRUME,HJQ9QQ4M2,JG32K8DMF,K5N2U3ZJB,KV2BKKWH3,LFEYVQ4L5,QL282WJ9V,R942XX3MR,WB7MLCKZP,WMS23TYNF,XFHNPRGYU,YARK4FGAH
````

### `answers/ans31.txt`

````text
7,148,183,233,109,17,64,71,133,32,191,93,144,118,64,2,203,208,241,214,125,136
````

### `answers/ans32.txt`

````text
20782,67015,56149,55579,14384,78284,68694,49040,34389
````

### `answers/ans33.txt`

````text
4LYHLAAC,7TBH6H29,92F6RWNH,F3LDRDG3,4UY5BSDG,K6CLSBEK,VDK6HDV5,KHF6T43U,G3533QYV,5G39YS7Y,26E4SEHN,LKD8ZVAR,PZPUTGLV,K6DDAWFD,ER4GFZPD,JGY6ZXUT,4PQMFM2Z,XVC6FZ39,7PD7LMU8,MK7RDADB,CZ7CUYE3,HBJ4QD96,F6XS2V8W,3SQQTJRL
````

### `answers/ans34.txt`

````text
83CK6UCFSGCZC3JT3GWTFBFH295C5FUW
````

### `answers/seq01.key`

````text
T953TN338,X2T8BATAV,UKZ5YV6VL,VMUC6J3EV,GGDPWCL5G,36QVMZ68X,S765Y5BFT,YFTHEDUFZ,6BKBWDVK7,549ETQGHH,2QT3Z72KV,P64Z7VLDQ,6XJ9ENGXV,3UTYCQAH3,WHZKGN5QW,78HS8357V,DHBTWXE7A,Q8EGR58HP,7VK8UVZUD,89QGJADCN,FM8LMWY4Q,MSQ4MBKEH,H35PNT35E,YGNB9DZDP,VMKXJJBVF,GD6BXGYGN,2UF7PMWHV,TNPBRUL7J,F5W33253W,7368FERJC,63WPSF878,TQU57GTB9,S3VH2XN69,KHVWBSQK7,S63G6ZD3M,ZUQ7ECRPA,ERWWGJSW2,7VXBZBB3X,3PHBJ33AP,KQKC77R9A,VDBR4W4BB,27E33FAPS,P2ABE4RHJ,7KHJPTF7Y,NXJUHTJFH,S6TPZ5U73,EKNA9R3MV,HVPHHMEWU,LJP3H6SAK,GGEDR2G7R,7D52J36VQ,VQMDW6VAS,UBBLBS8MP,FX55PMN3Y,4N7UPF9HT,MH28PH9NY,R5NGNZ5G7,P7WSGCQV7,9XUAVYR76,YX5ALRSKD,ATZ6KPB6F,ZX4V2JKC7,NZUPPT4Y7,ADZAJ5N2P,3UQ45VV9F,B9HWR53TT,XKP8CW5PD,MSYSKT9Y3,3HTNSMUMD,TLJMV4E8Q,3ZP5N8HRL,SUT4732UV,CCJTWBP6M,JAWSL9NDV,UYLV8M45Q,K4HH828V6,3UY3GZCZF,TRZYYLQ85,JS2VPCRWB,RCD23KRSK,94KW84ZAM,CE39ETHPQ,XZJMET97N,HRBJS9YG2,5NGEWYW5F,495EXYKFE,9PKQ42AJ3,4HQVYHL4H,6AL38YV8Y,ATCZVB3AF,HW7XCXAUK,D577TXU3M,XG7T978A8,U6Y357JY5,4AW8PSJ9Z,JGA3UE85K,PFNPF8GKN,XBAFKEPL7,KN56H2LLR,ZKYD8UFKA|D00:3,-344,7;D01:3,-14,10;D02:4,30,6;D03:5,559,9;D04:4,-647,10;D05:5,179,8;D06:4,701,8
11540,9449,7881,10318,52953,25129,1736,38012,11176,29138,15245,23213
````

### `answers/seq02.key`

````text
P9LUF4TSJXNNBMYBAY3WDCMMDHRLE9E5Q4BNDYXYHQGU4JLNEDYCZ9RNHR9NHNPNT6B2KZU6C7ZLPNS87WYXEBNSUS|31,23,29|010
NT3KXMCCG5MWI76YPGQUNMYVGL46DFIPS4KORBCRLVX6M2ZO
````

### `answers/seq03.key`

````text
958|FDFCAFECEFCEGHAFGAFAFCEGABFDBAFGAABACCBFAFBHABFABBFEGHABFAFECECCEFCAFEDGAAFDGFCCCAFGAFCECEGAFABFCAFGABBGABHAFDAFCCCCAFCABHHAFDGBFACEBHHAFCCEFCCCCFCCEDGAAFCCCCCAFGAFACCCCCEEGACEGABH
NFVE4SKR59Q7KKFDMEG94XWFWSFN7X48MYRDXHCNKDAMFRLZ
````

### `answers/seq04.key`

````text
BHR5CJLRXQK4CZZJ3FYUNUK8KGPF8AKH
LSBDY9LC7XK28B4WXEFFJGLE8LMQDT25KRLVBHT2YBGTFH83
````

### `answers/seq05.key`

````text
EP32R6E7QXE7,9UDWZ8S3GWMG,PYUBCUCV7Y2Y,GPMTZYS5Q6YP,DKE6VAX8F2CS,K3NMDV9Z23NS,D7JJCF3XFFZP,UXAV9KRUZVJB,CZNS68RXAJQY,XRAUKFXHKPRF,A4JFB7BJLZSR,6LCZ4Q9PSTWL,3EAJBBBQ9PXD,NM5ZZUQRM78Y,V5KUQKQNBAWW,WFKCFP33XUB4,SQRY2VG8ZP9H,6ZMD42FGS64P,LQNKL8P34J4B,VBWKLDQRHKJF,SXDRQ4S44Q7N,GBUL5YV54BTJ,4CCG69VY52M2,THFRAY62XN9Q,98BCM9L65ZXL,LXH2PD9HM3Q4,P9YC3XJXJWBZ,EXVCUKGR68VU,RXERGAJT26J2,2A8AFXG9UM9N,945AXYTYS5D3,TG7RB763DJSR,GNTGE82ZYXT5,93ZEE75U4UWX,3J8KKWJEGLUG,WC26JRQH7LER,P2LNRTR82HR5,GQ8BK3XS6PZH,XENSK3RKF89M,JSLGQRC639JZ,KXHVC3ZFRVQR,RKC8YBEHNNKP|3b3a0911c65ea35984f9aec34bae0a31f225686380e1fd4c35e6d25aaaf0cdb0
RVCGARNV8WEGD3D9WJYVKF6KDC2YJFBMM5958L3W9JNEXLEV
````

### `answers/seq06.key`

````text
XAFJKJ3M299LA4EVL3LVQFFGLQYHHZQA3GC87ERZTGXE39S8LR2EKTN929WPMDN9|750/2025,750/1875,375/1500,675/2175,375/1200,975/2250,975/1500,975/2175,675/2025,975/1200,375/1575,675/1200,675/1875,750/2250,750/2175,675/1500,675/1575,375/1875,750/1500,750/1950,750/1575,375/2250,375/1950,675/2250,375/2025,750/1200,975/2025,975/1950,375/2175,975/1875,675/1950,975/1575
SHARPYUF4ET7RZM55JBXB6QVMV4IW4AWD24QAFLLDKGUTAFL
````

### `answers/seq07.key`

````text
5QIXSRXDQ7ONHPURNSRO6RELGAFBEDT3KACWFCMMJIJVQK3B
4RWSP5RJRS8WBX67NMJ6ETKZXJDTLH2N7TRFFMGN3HRMCUSUXJ4A5HVVWCHL22LAP2XT7VEYYVTFAENCL49QWFJGYQA2NBWLHYRC98TQ2S9E6TKD6P4WYAPZQAKW4Y9VL72S8A7F72BL7MEACHRYQ4SSCWW3RQCW7G4SAPMFZ63PAW92AWRYV3A8AH5GUDQVMMUR2QJBDCRPEG4ZG7UB23JCMLURC32RXECQY5MBK6S8ZC4MSAZC36GKUHCDBYTX955J9ERXP7GBB5D3M2WEXUKXEXPAE2DKJHYJL5HURAEPRAL6J8FFZV72KAG457A8ZH42MV8ZG266BDS4K99BKPKZZLKYB2MZQL8ARL96UF39U4BSRV4LYNYH9MEFQLVADVJW9WGJLA88GUC3Z32R7E7S7KE2V6W9UKXZXDE3FNB3X8WJE73QHR5Y9CQM93H9NS862F255HSVZ25NXXWMR7YZR7U7BXKJTMRAZTU96BMDSJ6AAU8PHUWGRF3U4LR7PEAMBSELHNPQ6VZZS5FHTMJU2PWXBXMDKPDVV52PJBVQZQMAEFG7N62VWKPUDGN7X7DRS3JVTSHLM3L6WUW8W44UQJRLTSRTT5HKR9FEQYQCZPKAKQ6XSQA45PSWZUY23VLUC5BFDZA4W5RC8ZT8X7NX6ZSX6ZXC2VHUZLTYW3AZK6MSVDFWATY3C6SGDRJ248XGHKX6SSE947976DXYXVLYRD5WF5CKPWLD99LNKUMMJBHGAZGCG6NCZ3WNWUQHPB2A4XUB93V5NA2PZ9HXVTCP7CADHXM3JKX76UPMVJPWJY76DFHKKS5HB49WX7FCRTM4NX7DAE3MFKPXMD89CS69QS5QL8FNAQRA83BQVEQ2JUFAX3ZJAM53QX9W8HLZL3MXV97HX62PH8KY7FBLEX5HFPESRSSP7TBXER7RHB5E74T3SXL9C7UKRKF3T6S87EXVQSCTHRYYSM9TN6E3T32NWX32LWXV8
````

### `answers/seq08.key`

````text
MSE4UU25ZTSP34UJTVYTDLJNKB7DF5DFFSGNZEL5TC5QHF6M
161|MMDMMIMMMMMMMMMMMMMMMMMMMIIMMDDMIMMMMMIMMMIMMMMDMIMMIMDMMMMMIMMMMMMMMMMMMIMMMMMMMMMMMMIMMMMIMDMMDIMMMDMMMIIMM
````

### `answers/seq09.key`

````text
GP2JL3QD2K9MV24U2Y2VGDUSPL9NY2WZFK2C2DKXUN4N7TTBRE4ZD6ETVQA9QAD3E4SZFFSTXH9PKVJUZMCH8LZGFHRKE2EG8NP8ZGNX8FVMBRC4C3224VMQTZP7V4NE49Z7KFUMEHUE4FPTX75K7BVAAYJVLAR2QDTT7QZ6X9JQLJDS4U3JMG6QN5N2XZF2UV9WXU926L3FB5ZUPRYFAHJBL2HY6VHQKUF2ZECLDPC9QWFUQRTYEXG2769YDKEUGSEL9G9UQMXYW6STRMX9WUSQ5U6HA9J3C8DDSW36GYJYKTGESVV3VPANBBJ7P8CZ5XP69MSFM4GTB9EVU4P3XXU6L9VDL2TNP9VE3KVG7X6EH9LA2G3D4RBM28RWRZ28KW69RZURGQPCD4N4Z443G7EB5F5DKV78CJMM6VFVWLWDKNA88D8CEA4WF979K4FBBUHTJR8YV46W5K947HBDSP9FD6UKC2HWA5YHN3PMVPFHD5AMEJALUAP8MAQTX9Q6UT849JPJXTZG85BGZGX835H2ULSUTCURHQNNVHPWAKPHE9RKM3WCE7K9GDWBSCKLNJ8FKXHGEQZDHE7FHKM2S3R5NWHUTM8QCYF73Z5WAXLK2SYM56VYLEZ93QEQLLEE7ZRNDFUMMAHB5EDKV99KWGTYYMTNZEYNRE3637V2DMEMZH63KDMA5SEENX6UQVCMWSAC7R9HGCTA83UF7YKKAPHG4YU5ZQCFNZPV2ZS53C9KDGCUPT49D6X2ZBUBW6FXVKC4AJ6FT8R6UFAZJ6GC6MUQSCFU454XJPAYSW9K7J7U43EPK7HNFCWPAS9CPRXMLHW32D4KK5HC2UM2UTPK5J3TYL25SN576BD5T5D2AYWCP8XMFYWKGV7ETJ243LZJQJ8DP2AZJTZMSE83VTG989BP4H953JQ8HELH982SSF3MC4GU2F8JW4ART4M6UTDU8YUM5M9A2TV8CZ6Y7P72FV36NU4NGB9YWQAVYRS6ESRZ5QLHU7XQAEUP5LCBET3KM27PF4VMPA4X65H46MLBPQKHUJP5439P
281334436544721811827645983324748684604864091|C01,C02,C04,C06,C17
````

### `answers/seq10.key`

````text
EDTD5S76C4WS9ULK2DJZXDWWUPS5RAP966GNPMMNL9V5356EFX57B3ZS3V5P3APL4ZTND8GA6JLC2D2QJASSLU9EUDU5Z6TN|1,-3,-3,3,1,2,2,-3,-3,-9
KR2FWWR2X8G7KFDKHW5KZ242TQRGBCPKS2Z39S5FXN25NCP2EZRH32DBBBMPXHM9MWZSRHHGSPRYN47SPFT72V|48:3,257:2|4:6,5:5,F:7,M:4
````

### `answers/seq11.key`

````text
Y89HQAPUYN6LA7MF7AHB9JCNSKAFYX7FZNZFUL795TFMJTAV3ABME4U29BS8|ez:SUB,ko:XOR,mi:ROL,ra:MIX,su:MUL,ve:ADD
12,34,32,4,3,13,6,5,18,26,42,0,14,40,17,23,26,37,35,40,0,23,18
````

### `answers/seq12.key`

````text
9DSNDK92RQQSKH4UYY3AEJH77FP4P87M2UN9NY768G8FPHCS6PQPPMLKQJW6KSGS94MFGTW28YQCUJ8ZPZLLKRYZNFKXXTDC3VTJFSKCVQH43VGS8FD8SEAE|5,2,3,1,4,6,0|0011110
DCTJWL3DEG8KEKF85GXUBUWMUKBF45GSYK4NCD8Q6ZEST4WE
````

### `answers/seq13.key`

````text
OJE2FS72F5S27FOWXQCMR2AIFP76LID4QULD2LB47V4M7IA2
53581,35587,55413,17647,6341,29581,45074,28269|54160,2434,4978,57709,53648,44473,55252,21398|745,2477,6372,6385,17411,23043,23764,25969,26859
````

### `answers/seq14.key`

````text
F4NG8GC2GSCKRXG52TEFGG3RY8E5LQZWZ4MDDFE67AHUFEZS
GKWFSNBNLCB3NE5ZXR2R2QIYZRMGXAA547JNV6DDBEOC2FJA
````

### `answers/seq15.key`

````text
b3a35,9b499,0b770,3b7cf,63ecb,01f76,9f623,d1ab7,749af,96de1,e3add,ee5d0,d93f9,91385,3fd69,5ff2f,e6a1f,95408,de1da,42aa1,4ba1e,29dd6,bb89d,63a78,d87e4,5c8f8,8da8b,9476b,d8834,442d1,48e65,dc70b,265e9,31909,6a7f6,d946c,f5929,900e3,44315,154da,dbe23,f4d8d,e0e65,3b544,f6f2c,e6d59,82e42
CBCGF9AMXUU7Z6CB2UYVGAMBVBRGMZJC84CTZK5L9MY9ANYZEHT3MZPE8K6EHNNBJKRNC4GPEYAEDLBZ5VED9GD6E2D7PKV3QV9EB7K5BPFEQQ9D4U5RA2CM4F3H8PUTBFKF5RWXZCH5M4MN4N64FXZG9DXBXLWQFRASMPVHL8VBX6QA6FW8V5VMHW8VCWRS4WMZV53ACEY7XMWUWEXU8W6HBH59ULS8P3EXZXJNBCWXNMN7Q6MXS7FN9WNHVJPSR5PV64XWZWEWXJB9R5D7WYR5FGUJKJ8NMQDY37UBN94BMA2FMU57GALMRKHGS6PPK84U8ZQGRBERRXE88FJNDBVNRN6PEYLYT9KG92TGMUCAL4WBCZENAE4E6A523UKVWDH82MBM82YTBU487W439N7YXQXQRBZB58VRPSUTHUCA8BPFAGCSBU4R8KN5CADV2J28H3KEQ4U3UGRCYEJFHK5XM3ZDU59BL4XDQAMMBVH8TG3YHPPMJCC8X89XUKAMUWGVLVSAKZV5G5YPDUGTFTLZTHUP48A8JZHP6UTNMCCDBBMXYTX7DGJ4MLYMUVSJBKCNN46KRA242GYUFCFK9E8PCEXYJTPNA86349SSXLCL26AQ9ZWX7GWLY5A6MP783H4FVRVMJPD2QQBRHREPXE2LKZLHHLN5NR2UDPFFD8NJ79PTRP725J7NGZ459B6B4ZVK9NR8P2KNZAPLT5NCD47PTZB9HA3BTCEGWQKZQ53WNUNSMFCWJ292VBHC3356CZ852WWDFDBFZ67TQ7TBGYT42VMUCUUXWFRM3WVSCECQVDJWDBNFR5C4D9BUHNKYRHG6AMVKZT3HUUGG6ALTTAZJG24R4TDSSWN2X3AEDNHTRGMA82HESMXC865BKHXFWCUNVCC6MQHUQDQX79JDZSGX7QGW5RZ8JTJ2NMU4GPUNSCSSTNWSFWNTNUV3LNKNUS9MKSHTTK2PQ74LPJH3LCPGQHWKLPPPBYA7CN95SJCKBS8TZHNYKFEYLT7MH6J74XMUW6Z8VTMBKMHBC8JFX5UJ5GNLKKPTSAWLCBP6MVRHEQ2XV33XQF3LE5NX6976H2MXAFKL8P4TRB5CSVAGVXQGXLCK44K2|7ZRRQ6AHB,9BFFRDLHF,DKAA6Y8ZH,DQJ4B5HYD,FZABMRUME,HJQ9QQ4M2,JG32K8DMF,K5N2U3ZJB,KV2BKKWH3,LFEYVQ4L5,QL282WJ9V,R942XX3MR,WB7MLCKZP,WMS23TYNF,XFHNPRGYU,YARK4FGAH
````

### `answers/seq16.key`

````text
7,148,183,233,109,17,64,71,133,32,191,93,144,118,64,2,203,208,241,214,125,136
20782,67015,56149,55579,14384,78284,68694,49040,34389
````

### `answers/seq17.key`

````text
4LYHLAAC,7TBH6H29,92F6RWNH,F3LDRDG3,4UY5BSDG,K6CLSBEK,VDK6HDV5,KHF6T43U,G3533QYV,5G39YS7Y,26E4SEHN,LKD8ZVAR,PZPUTGLV,K6DDAWFD,ER4GFZPD,JGY6ZXUT,4PQMFM2Z,XVC6FZ39,7PD7LMU8,MK7RDADB,CZ7CUYE3,HBJ4QD96,F6XS2V8W,3SQQTJRL
83CK6UCFSGCZC3JT3GWTFBFH295C5FUW
````


## Appendix C — Extracted Inputs, Metadata, and Working Values

The following textual input files, extracted metadata, solution structures, and notes are included verbatim so the writeup is self-contained. Byte-identical copies are shown once per path; large binary challenge handouts are not expanded into the text, but their complete parsing and recovery logic is in Appendix A.

### `data/control.json`

````json
{
  "format": "Silent Relay passive capture; fictional stations, no network access required",
  "app_frame": "UDP payload SR9 magic, logical stream uint8, sequence:uint16be, epoch:uint8, body length:uint16be, encoded body, CRC32be over all preceding payload bytes.",
  "flows": [
    {
      "stream": 0,
      "src": "192.0.2.20",
      "dst": "198.51.100.10",
      "sport": 42000,
      "dport": 43119,
      "first_seq": 65511,
      "epoch": 82,
      "length": 67824,
      "calibration": [
        [
          "8021018b24190169",
          "3e55d0f0d6c7e5cd"
        ],
        [
          "2e4e5bd15f60466d",
          "903a8aaaadbea2c9"
        ],
        [
          "48d9d386a744d4c3",
          "f6ad02fd559a3067"
        ],
        [
          "b71d2738ef8eb26b",
          "0969f6431d5056cf"
        ],
        [
          "cc6adc116e8e6615",
          "721e0d6a9c5082b1"
        ],
        [
          "d82deb2b66828777",
          "66593a50945c63d3"
        ],
        [
          "f9a52f41962dfde1",
          "47d1fe3a64f31945"
        ],
        [
          "6a51a58b0600689f",
          "d42574f0f4de8c3b"
        ],
        [
          "3df3fe9d4374186d",
          "83872fe6b1aafcc9"
        ]
      ],
      "sha256": "5b8a0e39b30a8696f72f26e49cf60ca9b043746d2338a8344b6aeceac1a542d4"
    },
    {
      "stream": 1,
      "src": "192.0.2.21",
      "dst": "198.51.100.10",
      "sport": 42001,
      "dport": 43119,
      "first_seq": 65515,
      "epoch": 176,
      "length": 67824,
      "calibration": [
        [
          "96bad93f4f9dd720",
          "731757972bed6cac"
        ],
        [
          "beddcdd75d26123c",
          "5b70437f3956a9b0"
        ],
        [
          "1c00240c368087cb",
          "f9adaaa452f03c47"
        ],
        [
          "fa0c0f2e046a5f58",
          "1fa18186601ae4d4"
        ],
        [
          "fb11824a5b83e6bc",
          "1ebc0ce23ff35d30"
        ],
        [
          "7debfcc8b617e507",
          "98467260d2675e8b"
        ],
        [
          "14ecd8e5fbbddd5c",
          "f141564d9fcd66d0"
        ],
        [
          "9b23d0430b907fba",
          "7e8e5eeb6fe0c436"
        ],
        [
          "232dcfdef45dd03d",
          "c6804176902d6bb1"
        ]
      ],
      "sha256": "3e1cf34bac9ba727494ea40e3bd94cfd6003df31ecb8ca5431e9776cf408c515"
    },
    {
      "stream": 2,
      "src": "192.0.2.22",
      "dst": "198.51.100.10",
      "sport": 42002,
      "dport": 43119,
      "first_seq": 65510,
      "epoch": 171,
      "length": 67824,
      "calibration": [
        [
          "502ed1264206c094",
          "d85466b34752f4e7"
        ],
        [
          "e4be7db01de2c181",
          "6cc4ca2518b6f5f2"
        ],
        [
          "af80541bda88aed8",
          "27fae38edfdc9aab"
        ],
        [
          "b0ed90a4fceafad4",
          "38972731f9becea7"
        ],
        [
          "943b99beb70325d5",
          "1c412e2bb25711a6"
        ],
        [
          "afe9074833fc6776",
          "2793b0dd36a85305"
        ],
        [
          "b087ba0eb5e47e8a",
          "38fd0d9bb0b04af9"
        ],
        [
          "eb522d93784769ea",
          "63289a067d135d99"
        ],
        [
          "7f6d1b07795d1cda",
          "f717ac927c0928a9"
        ]
      ],
      "sha256": "edf2adfbb0571b24ece8c58e3349a2d30a954780adc77d850633995019d6c531"
    },
    {
      "stream": 3,
      "src": "192.0.2.23",
      "dst": "198.51.100.10",
      "sport": 42003,
      "dport": 43119,
      "first_seq": 65519,
      "epoch": 183,
      "length": 67823,
      "calibration": [
        [
          "b3d659cc9463e2a1",
          "0eac211196adce39"
        ],
        [
          "88592f20a25597cd",
          "352357fda09bbb55"
        ],
        [
          "d04df8cf25143929",
          "6d37801227da15b1"
        ],
        [
          "ec46eb9c1d812fe4",
          "513c93411f4f037c"
        ],
        [
          "3e86f687452a9910",
          "83fc8e5a47e4b588"
        ],
        [
          "ceb5005ae6044e98",
          "73cf7887e4ca6200"
        ],
        [
          "ad2f9fce4a00e5b2",
          "1055e71348cec92a"
        ],
        [
          "fe4bdecb02448ba5",
          "4331a616008aa73d"
        ],
        [
          "e110be2610126127",
          "5c6ac6fb12dc4dbf"
        ]
      ],
      "sha256": "3b28aa9f9004737aafda6bcbb15ba3a68cbdb54690caed17bee79645e994ec13"
    },
    {
      "stream": 4,
      "src": "192.0.2.24",
      "dst": "198.51.100.10",
      "sport": 42004,
      "dport": 43119,
      "first_seq": 65511,
      "epoch": 165,
      "length": 67823,
      "calibration": [
        [
          "b926498cb0eff948",
          "7783b934d92aefc5"
        ],
        [
          "7d8977b7f2490517",
          "b32c870f9b8c139a"
        ],
        [
          "30c680a13d7e26ad",
          "fe63701954bb3020"
        ],
        [
          "e95fe444aa18840b",
          "27fa14fcc3dd9286"
        ],
        [
          "e21e7304845faa02",
          "2cbb83bced9abc8f"
        ],
        [
          "e008741b64bd417c",
          "2ead84a30d7857f1"
        ],
        [
          "5ec1845f2788be43",
          "906474e74e4da8ce"
        ],
        [
          "f2ab8c941d0ea365",
          "3c0e7c2c74cbb5e8"
        ],
        [
          "465faf7e51734c54",
          "88fa5fc638b65ad9"
        ]
      ],
      "sha256": "ac19d1373bec5268221019597907735d7216dc0fdfde7d7026fc67cd526f72f2"
    },
    {
      "stream": 5,
      "src": "192.0.2.25",
      "dst": "198.51.100.10",
      "sport": 42005,
      "dport": 43119,
      "first_seq": 65515,
      "epoch": 39,
      "length": 67823,
      "calibration": [
        [
          "39009cecd9932b68",
          "947d5aeff0b88682"
        ],
        [
          "7abbdaee70637848",
          "d7c61ced5948d5a2"
        ],
        [
          "122a99b3340a8c64",
          "bf575fb01d21218e"
        ],
        [
          "44e3c385eaf784a3",
          "e99e0586c3dc2949"
        ],
        [
          "8a698eac0149ac73",
          "271448af28620199"
        ],
        [
          "32e7abde94e4ceed",
          "9f9a6dddbdcf6307"
        ],
        [
          "4763057ce1e80dd6",
          "ea1ec37fc8c3a03c"
        ],
        [
          "c12a4227b45d39f5",
          "6c5784249d76941f"
        ],
        [
          "b7a89792210d6c23",
          "1ad551910826c1c9"
        ]
      ],
      "sha256": "572814522bca759b41000a02ae6a84f59d0ca222eab53f5185fb97c3efa79f8a"
    },
    {
      "stream": 6,
      "src": "192.0.2.26",
      "dst": "198.51.100.10",
      "sport": 42006,
      "dport": 43119,
      "first_seq": 65520,
      "epoch": 186,
      "length": 67823,
      "calibration": [
        [
          "de5f77e65b41491c",
          "971be9d7507c93e0"
        ],
        [
          "9c37c568fbd06bec",
          "d5735b59f0edb110"
        ],
        [
          "44b5609f24d29321",
          "0df1feae2fef49dd"
        ],
        [
          "1f561a399e5ba91d",
          "56128408956673e1"
        ],
        [
          "5da2b290721274b4",
          "14e62ca1792fae48"
        ],
        [
          "1b1efed0c2a0191b",
          "525a60e1c99dc3e7"
        ],
        [
          "f70cef4315dc93d9",
          "be4871721ee14925"
        ],
        [
          "2eef7870639fac7b",
          "67abe64168a27687"
        ],
        [
          "dadac9b0ab96f68d",
          "939e5781a0ab2c71"
        ]
      ],
      "sha256": "0227bac7182745f540091465dd2acd4d10d2d386457a41a089d30d9a9c6c7c25"
    }
  ],
  "assembly": "Reassemble IPv4 fragments by source/destination/protocol/identification; fragment offset in 8-byte units. Validate app CRC and accepted stream epoch. Sequence wraps at 65536; logical index=(seq-first_seq) mod 65536. Each stream body XOR repeats its eight-byte calibrated mask, starting at mask index logical_index modulo 8. Concatenate chunks in order, verify stream digest. Interleave bytes of streams 0..6 round robin until exhausted, then zlib inflate.",
  "compressed_bytes": 474764,
  "archive_sha256": "0c9d4f007ed0ce9f779f400247f389ae48060793edd3b2652a76274846065d32"
}
````

### `data/dispatch.txt`

````text
DISPATCH-E5B241C50A25B46745FF3982A11009449B701063650A22E0
````

### `data/inner_control.json`

````json
{
  "edition": "second set",
  "count": 18,
  "stream": "XOR SHAKE256(domain ASCII || sequence u32be || previous UTF-8); inflate zlib",
  "sequence": "1-based",
  "initial": "recovered dispatch",
  "previous": "canonical record answers in printed order, joined by LF, no trailing LF",
  "terminal": "UTF-8 flag",
  "record_encoding": "LNP3 magic; repeated u32le length | UTF-8 JSON records",
  "domain": "SR",
  "transport": "IPv4 fragments; UDP: LDC3 JSON control; LDP3 and LDA3 records [magic:4, sequence:u16be, part:u16be, total:u16be, len:u16be, payload, crc32be over preceding bytes]. LDP3 sequence=0; compressed dispatch digest below. LDA3 sequence=archive index. Reassemble fragments before parsing records.",
  "anchor_sha256": "020aa81df45d267af1e5b657e7082d3c73ead168487b02908f1c5c1b419aee5d"
}
````

### `data/manifest_summary.json`

````json
{
  "decoded_stream_count": 7,
  "nested_archive_bytes": 536835,
  "nested_archive_sha256": "0c9d4f007ed0ce9f779f400247f389ae48060793edd3b2652a76274846065d32",
  "control_sha256": "b0901bdc63bd72919e1974ccf15b9ee2e8099557d022a2bbaf29e5cfa0e5cec6"
}
````

### `data/sequence_metadata.json`

````json
{
  "sequences": [
    {
      "sequence": 1,
      "prev_key_sha256": "70a4b218a84a757e991701ab7d23fdf67788031657481f8a9964788c32995966",
      "records": [
        {
          "record": "Drift Register",
          "answer_file": "answers/ans01.txt",
          "answer_length": 1086
        },
        {
          "record": "Numbered Shares",
          "answer_file": "answers/ans02.txt",
          "answer_length": 68
        }
      ]
    },
    {
      "sequence": 2,
      "prev_key_sha256": "290eb2cbc6c37677587e1c811354027cef02c23901c1aacd19d31eb141621ee5",
      "records": [
        {
          "record": "Trellis Echo",
          "answer_file": "answers/ans03.txt",
          "answer_length": 103
        },
        {
          "record": "Differential Stream",
          "answer_file": "answers/ans04.txt",
          "answer_length": 48
        }
      ]
    },
    {
      "sequence": 3,
      "prev_key_sha256": "05102ba4f3d82408079d776072b6fe44a89c46cb849fe35f49a3f7132455899f",
      "records": [
        {
          "record": "Latent Channel",
          "answer_file": "answers/ans05.txt",
          "answer_length": 184
        },
        {
          "record": "Redundant Delta Log",
          "answer_file": "answers/ans06.txt",
          "answer_length": 48
        }
      ]
    },
    {
      "sequence": 4,
      "prev_key_sha256": "86a02e345bdd97f2894cc650eebd6a5a7bc31c9bb640bcccba9c640b4766cd8b",
      "records": [
        {
          "record": "Circular Multiplication",
          "answer_file": "answers/ans07.txt",
          "answer_length": 32
        },
        {
          "record": "Phantom Choir: Detuned Pilot",
          "answer_file": "answers/ans08.txt",
          "answer_length": 48
        }
      ]
    },
    {
      "sequence": 5,
      "prev_key_sha256": "c196ebbba17eda481c26c23fd1a7ce00812855cec88adcc26ef7bedcc146b99d",
      "records": [
        {
          "record": "Last Logbook: Anonymous Media",
          "answer_file": "answers/ans09.txt",
          "answer_length": 610
        },
        {
          "record": "Anonymous Erasure Rows",
          "answer_file": "answers/ans10.txt",
          "answer_length": 48
        }
      ]
    },
    {
      "sequence": 6,
      "prev_key_sha256": "551af7401203e2454c7e5af4487b874a0d115c863d501f3aedc9946b201131d0",
      "records": [
        {
          "record": "Spectrum Card",
          "answer_file": "answers/ans11.txt",
          "answer_length": 352
        },
        {
          "record": "Lane Permutation",
          "answer_file": "answers/ans12.txt",
          "answer_length": 48
        }
      ]
    },
    {
      "sequence": 7,
      "prev_key_sha256": "6791e57baa0feca281afe12ecd54792f4db181c290fd2eb2106fb17d5350edc5",
      "records": [
        {
          "record": "Erased Stripes",
          "answer_file": "answers/ans13.txt",
          "answer_length": 48
        },
        {
          "record": "Archive of Echoes: Broken Directory",
          "answer_file": "answers/ans14.txt",
          "answer_length": 993
        }
      ]
    },
    {
      "sequence": 8,
      "prev_key_sha256": "9196ca7bcdd2417048bff2f2d5dd04397c70b0c76179d97e9a689afacf790f3b",
      "records": [
        {
          "record": "Eight-Lane Stegogram",
          "answer_file": "answers/ans15.txt",
          "answer_length": 48
        },
        {
          "record": "Sequence Alignment",
          "answer_file": "answers/ans16.txt",
          "answer_length": 113
        }
      ]
    },
    {
      "sequence": 9,
      "prev_key_sha256": "8b20f382fb43d86311221f939a5fba4d02d825866e98639b86f8bb469c9b9ebe",
      "records": [
        {
          "record": "Textile Codec",
          "answer_file": "answers/ans17.txt",
          "answer_length": 1056
        },
        {
          "record": "Residue Chronicle",
          "answer_file": "answers/ans18.txt",
          "answer_length": 65
        }
      ]
    },
    {
      "sequence": 10,
      "prev_key_sha256": "95e7c81d921317ba61395ae94547ebe1aff1f9c96b48b84adc83f2f55d59de1f",
      "records": [
        {
          "record": "Resonance Kernel",
          "answer_file": "answers/ans19.txt",
          "answer_length": 121
        },
        {
          "record": "Broken Telegraph: Lost Codebook",
          "answer_file": "answers/ans20.txt",
          "answer_length": 113
        }
      ]
    },
    {
      "sequence": 11,
      "prev_key_sha256": "bab1af97156499896133cb9230f8ac4337aedfd39b1dd4271639b449f03c8a89",
      "records": [
        {
          "record": "Postfix Scriptorium",
          "answer_file": "answers/ans21.txt",
          "answer_length": 102
        },
        {
          "record": "Adjacent Powers",
          "answer_file": "answers/ans22.txt",
          "answer_length": 62
        }
      ]
    },
    {
      "sequence": 12,
      "prev_key_sha256": "8065849ae17f5c5bc57b61e5255b408ef0cca7dd128000f02299fb7ca3619698",
      "records": [
        {
          "record": "Sheared Codebook",
          "answer_file": "answers/ans23.txt",
          "answer_length": 142
        },
        {
          "record": "Fragment Pool",
          "answer_file": "answers/ans24.txt",
          "answer_length": 48
        }
      ]
    },
    {
      "sequence": 13,
      "prev_key_sha256": "fd82720ff94f8cde4948f86639d6394145141dbc4a11a440e78ad1ae28c245fb",
      "records": [
        {
          "record": "Transposed Bitplanes",
          "answer_file": "answers/ans25.txt",
          "answer_length": 48
        },
        {
          "record": "Parity Cathedral: Twin Choirs",
          "answer_file": "answers/ans26.txt",
          "answer_length": 141
        }
      ]
    },
    {
      "sequence": 14,
      "prev_key_sha256": "e0601678abb39aff332133228f9517603cf7e6db7f00a12d303156a5f62c7331",
      "records": [
        {
          "record": "Carved Record Trail",
          "answer_file": "answers/ans27.txt",
          "answer_length": 48
        },
        {
          "record": "Affine Transport",
          "answer_file": "answers/ans28.txt",
          "answer_length": 48
        }
      ]
    },
    {
      "sequence": 15,
      "prev_key_sha256": "777489b95f50220de7e766ee084273ed23442d7a09d795c72bfe02c9ec5b9ffa",
      "records": [
        {
          "record": "Binary Lattice",
          "answer_file": "answers/ans29.txt",
          "answer_length": 281
        },
        {
          "record": "Stripe Morgue",
          "answer_file": "answers/ans30.txt",
          "answer_length": 1280
        }
      ]
    },
    {
      "sequence": 16,
      "prev_key_sha256": "f5297cf986e24703002dadd56285f2382f74014d24b7250234ac3778fbee1f11",
      "records": [
        {
          "record": "Overlapping Export",
          "answer_file": "answers/ans31.txt",
          "answer_length": 77
        },
        {
          "record": "Drifted Public Clocks",
          "answer_file": "answers/ans32.txt",
          "answer_length": 53
        }
      ]
    },
    {
      "sequence": 17,
      "prev_key_sha256": "dcb201963038f09ea7de8270dc6fa1a6686a81e260c666f46aa690c1ef22f5d2",
      "records": [
        {
          "record": "Causal Order",
          "answer_file": "answers/ans33.txt",
          "answer_length": 215
        },
        {
          "record": "Feedback Alphabet",
          "answer_file": "answers/ans34.txt",
          "answer_length": 32
        }
      ]
    }
  ],
  "terminal": {
    "sequence": 18,
    "flag": "BYPASS_CTF{4_fr3qu3ncy_c4rr13d_h0p3}",
    "file": "answers/flag.txt"
  }
}
````
