# crosstalk

**Flag:** `BYPASS_CTF{dns_txid_br34dcrumb_n0_s1gn4tur3_cr0ss_4rt1f4ct}`

**Category:** Network forensics + crypto (cross-artifact)
**Given files:** `capture.pcap` (2072 bytes), `dump.bin` (512 bytes)
**Prompt:** "An endpoint was beaconing out while an encrypted blob sat on disk. We captured the traffic and grabbed the blob. Work out what actually left the network, then open it."

---

## 1. Artifacts at a glance

```
capture.pcap   2072 bytes   classic pcap, little-endian (magic d4c3b2a1), linktype 1 (Ethernet)
dump.bin        512 bytes   uniform high entropy (7.58 bits/byte, 218 distinct values), no header, no magic
```

`dump.bin` had no structure to grab onto: all 32 of its 16-byte blocks are unique (so no ECB-mode giveaway), no archive/image magic, no `Salted__` prefix, no printable runs. Everything therefore had to come out of the pcap.

## 2. Parsing the capture

The pcap is exactly `24 + 16 * (16 + 112)` = 2072 bytes — 16 packets, no slack bytes, nothing hidden between records and nothing odd in the global header (`snaplen 0xffff`, `network 1`, `thiszone 0`, `sigfigs 0`).

Each packet is the same shape: Ethernet → IPv4 (10.0.0.5 → 10.0.0.53) → UDP (sport 40000+i → 53) → a single DNS standard query, type A.

Decoding the first query name:

```
label (0x28 = 40 bytes): 6e6f745f7468655f7265616c5f6368616e6e656c
   -> hex-decodes to: not_the_real_channel
followed by: example / com
```

So the obvious covert channel — data smuggled in the QNAME — is explicitly a decoy. The label is byte-for-byte identical in all 16 packets.

## 3. Finding the real channel: byte-position diffing

Rather than guess which header field was abused, diff every byte offset across all 16 packets and print only the positions that vary:

```python
import struct
d = open("capture.pcap","rb").read()
off, pk = 24, []
while off + 16 <= len(d):
    incl = struct.unpack("<I", d[off+8:off+12])[0]
    off += 16
    pk.append(d[off:off+incl]); off += incl

for i in range(len(pk[0])):
    vals = [p[i] for p in pk]
    if len(set(vals)) > 1:
        print(i, [hex(v) for v in vals])
```

Output — only five byte positions in the whole packet ever change:

| Offset | Field | Values | Verdict |
|---|---|---|---|
| 19 | IP ID, low byte | `00 01 02 … 0f` | counter, noise |
| 25 | IP header checksum, low byte | `52 51 50 … 43` | follows the IP ID, noise |
| 35 | UDP source port, low byte | `40 41 42 … 4f` | counter, noise |
| 42 | **DNS transaction ID, high byte** | `55 53 45 5f 54 48 45 5f 4c 4f 57 5f 49 44 53 21` | **signal** |
| 43 | **DNS transaction ID, low byte** | `32 85 e6 42 a1 af fb bb 46 ff a9 74 9c eb e3 4a` | **signal** |

The DNS transaction ID is the real channel — 2 bytes per beacon, 32 bytes total.

**High bytes, in packet order, as ASCII:**

```
55 53 45 5f 54 48 45 5f 4c 4f 57 5f 49 44 53 21
 U  S  E  _  T  H  E  _  L  O  W  _  I  D  S  !
```

→ `USE_THE_LOW_IDS!` — the capture tells you where the payload is.

**Low bytes, in packet order, are the 16-byte key:**

```
3285e642a1affbbb46ffa9749cebe34a
```

That is "what actually left the network": the qname is a taunt, the TXID high half is an instruction, and the TXID low half is the exfiltrated key.

## 4. Opening the blob

`dump.bin` is a **raw keystream XOR with no header** — no IV, no nonce, no tag, no length prefix. The keystream is SHA-256 run as a counter-mode PRF:

```
block_i = SHA-256( key || b"CTR" || i.to_bytes(4, "big") )   for i = 0, 1, 2, …
keystream = block_0 || block_1 || block_2 || …
plaintext = dump.bin XOR keystream[:len(dump.bin)]
```

512 bytes / 32 bytes per SHA-256 block = exactly 16 keystream blocks.

### Solver

```python
import hashlib

key = bytes.fromhex("3285e642a1affbbb46ffa9749cebe34a")   # low bytes of the 16 DNS TXIDs
blob = open("dump.bin", "rb").read()

ks = b"".join(
    hashlib.sha256(key + b"CTR" + i.to_bytes(4, "big")).digest()
    for i in range((len(blob) + 31) // 32)
)
pt = bytes(a ^ b for a, b in zip(blob, ks))
print(pt)
```

The plaintext is mostly random filler with the flag embedded around offset ~301:

```
BYPASS_CTF{dns_txid_br34dcrumb_n0_s1gn4tur3_cr0ss_4rt1f4ct}
```

The flag text names the whole gimmick: a DNS **TXID breadcrumb**, **no signature** to grep for, and a **cross-artifact** dependency (pcap holds the key, disk blob holds the data — neither solves alone).

## 5. What burned time, and the lesson

The key was recovered in minutes; opening the blob took far longer, because I assumed a *named* cipher. Ruled out, exhaustively, with the correct key:

- **AES-128-ECB and AES-128-CBC** — eliminated outright for *every* IV. CBC decryption is per-block, so a wrong IV only corrupts block 0; a correct key would still have exposed the flag in blocks 1-31. It never appeared.
- **AES-128/256** in CTR / OFB / CFB-128 / CFB-8, over IVs = zero, first 16 bytes, last 16 bytes, key itself, `0xff`×16 — and over ciphertext start offsets 0-64, including every unaligned offset for ECB/CBC.
- **AEADs** — GCM, EAX, CCM, OCB with nonce lengths 8/11/12/13/15/16, both "tag at end" and "tag before ciphertext" layouts.
- **Stream / other ciphers** — RC4, ChaCha20 (nonce 8 and 12), Salsa20, Blowfish, CAST, RC2, 3DES, plus a shell sweep over *every* cipher `openssl enc -ciphers` lists, with `-K`/`-iv` and with `-k` passphrase mode (both the legacy EVP_BytesToKey KDF and `-pbkdf2`).
- **Key derivations** — MD5/SHA-1/SHA-224/SHA-256/SHA-512/BLAKE2b/BLAKE2s of the key, of its hex string (upper and lower), of the ASCII message, of key‖message in both orders, of the interleaved 32-byte TXID stream; iterated SHA-256; PBKDF2-HMAC-SHA256 across 4 passwords × 6 salts × 5 iteration counts × 2 key lengths. ~25,500 key/mode/offset combinations in one sweep alone.
- **Homemade XOR schemes** — repeating 16-byte key at all 16 rotations, key ⊕ index, key ⊕ block number, add/subtract instead of XOR, hash-chain keystreams, `sha256(key+str(i))`, `sha256(i+key)`, Python `random.seed()` keystreams.
- **Container transforms** — reversed file, per-block reversal, nibble swap, bit rotations, 2/4/8-byte endian swaps.

Two structural tests were worth more than all of that brute force, and both correctly said "keep looking":

1. **High-bit column test.** If the blob were ASCII plaintext under a repeating 16-byte XOR key, every byte in a given key column would share the same top bit. All 16 columns contained both values → not a repeating-key XOR of ASCII.
2. **Known-plaintext keystream test.** For any XOR-based cipher, `dump[i:i+11] ^ b"BYPASS_CTF{"` is the keystream at that offset. No offset produced a keystream slice that matched any rotation of the key (ruling out short-period XOR) or that was itself printable ASCII (ruling out an ASCII passphrase).

What those tests *could not* rule out is exactly what the challenge used: a long-period keystream from a hash-based PRF with a non-standard personalization string (`b"CTR"`). No amount of sweeping the standard cipher catalogue reaches that — the construction has to be stated or found in the implant. The real lesson: when a 16-byte key is handed to you cleanly and no standard mode fits, stop widening the cipher sweep and start looking for the generator (the dropper, the script, the challenge text) that defines the custom KDF.

## 6. Timeline

1. Size/entropy triage of both files; `dump.bin` has no exploitable structure.
2. Parse pcap by hand; decode QNAME → `not_the_real_channel` (decoy).
3. Byte-position diff across all 16 packets → only the DNS TXID carries signal.
4. TXID high bytes → `USE_THE_LOW_IDS!`; TXID low bytes → 16-byte key.
5. Long, fruitless standard-cipher sweep (section 5).
6. Apply the SHA-256-CTR keystream construction → flag at offset ~301.

## 7. Indicators / detection notes

For blue-team reuse, this beacon is deliberately signature-poor:

- Identical QNAME on every query (`<40 hex chars>.example.com`) — repetition, not content, is the tell; the hex label decodes to ASCII.
- DNS transaction IDs that are **not** uniformly random: here the high byte stays inside printable ASCII (`0x21`-`0x5f`) across every query in the session. A resolver-side check for low-entropy or ASCII-ranged TXIDs catches the channel.
- Perfectly linear IP ID, source port, and 1.001 s inter-packet timing — machine-generated, no jitter.
- Query sent, no response captured: a beacon that only needs the request to leave.
