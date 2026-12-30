# WLF Courier Intercept

**Challenge:** WLF Courier Intercept  
**Category:** Network forensics / protocol reconstruction  
**Flag:** `BYPASS_CTF{7h3_3mp7y_ch4nn3l_r3m41n5}`

## 1. Overview

The capture contains multiple UDP conversations, decoy traffic, and a set of field-note records. The objective is not to concatenate every packet in capture order. The genuine courier exchange must first be identified, then reconstructed using its protocol metadata and integrity checks.

## 2. Triage the capture

Open `WLF_Courier_Intercept.pcap` in Wireshark and inspect **Statistics → Conversations → UDP** (or use `tshark` to enumerate UDP endpoints).

The main protocol endpoint is `198.51.100.20:43100`. Several clients send short records to this port, with source ports in the `43000` range. The capture also contains unrelated UDP datagrams from `192.0.2.100`, including records sent to many unrelated destination ports. Those should not be treated as courier fragments merely because they occur near the same time.

Useful display filter:

```wireshark
udp.dstport == 43100
```

## 3. Separate protocol traffic from decoys

Inspect the payload bytes rather than relying only on addresses or timestamps. The courier records use the `WLC4` marker. This gives a reliable first-pass filter:

```wireshark
udp contains 57:4c:43:34
```

(`57 4c 43 34` is the ASCII string `WLC4`.) Keep these records and examine their header fields. Do not mix in arbitrary UDP payloads from the noisy host or the `NOTE` records; the latter are supporting field notes, not courier message fragments.

## 4. Reconstruct the genuine exchange

The capture includes more than one session and packets are not guaranteed to be in useful message order. Reassemble by the protocol's session/fragment metadata, not by blindly concatenating packet payloads in timestamp order.

For each candidate session:

1. Group records by the session identifier in the `WLC4` header.
2. Use the fragment sequence information to put fragments in their intended order.
3. Discard duplicate copies and fragments belonging to earlier sessions.
4. Check the fragment integrity values before accepting a reconstructed message.
5. Validate the completed stream against the hash information in the field notes.

This is the key distinction in the challenge: multiple surviving copies are present, but only one coherent exchange passes the protocol and integrity checks. Out-of-sequence arrivals must be reordered; earlier-session material and duplicate records must not be appended to the final stream.

## 5. Follow the sealed field notes

The `NOTE` datagrams contain the sealed field-notes material. Treat them as structured supporting data rather than as plaintext courier messages. The notes describe a chained derivation: each stage depends on the previous answer and the supplied salt, and each recovered stage is checked using its accompanying authentication/hash data.

Work through the stages sequentially. A candidate answer that does not satisfy the stage's integrity check is not the correct input to the next stage. Continue until the final plaintext is recovered, then verify its SHA-256 against the digest recorded in the notes.

## 6. Final result

The reconstructed dispatch resolves to the flag:

```text
BYPASS_CTF{7h3_3mp7y_ch4nn3l_r3m41n5}
```

The important lessons are to identify the protocol by its payload marker, distinguish the genuine exchange from noisy/decoy UDP traffic, reassemble using protocol metadata rather than capture order, and require integrity checks to pass before accepting a reconstruction.
