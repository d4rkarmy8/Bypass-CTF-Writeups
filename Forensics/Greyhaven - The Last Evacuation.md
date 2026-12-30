# Greyhaven: The Last Evacuation

## Result

**Flag:** `BYPASS_CTF{RUN-19B7067568_ACK-59B72360AA_AK-6D62D1450D_CL-0B39B69950}`

| README question | Verified answer | Key evidence |
|---|---|---|
| Export run committed by the verified operator | `RUN-19B7067568` | Dispatch `DS-224E33C1DD`; verified session `SS-F30D92BCCF`; clock-corrected workstation `EXPORT_COMMIT` |
| Relay acknowledgement for the accepted finalized receipt | `ACK-59B72360AA` | Completed browser download, `FINAL` scanner capture `CAP-F69D7BBA0C`, pcap `ACK` event |
| Archive key from the committed document reconstruction | `AK-6D62D1450D` | Unique fragment reconstruction matching committed archive digest |
| Closure with both independent reviewers accepting the same sealed register | `CL-0B39B69950` | Latest verified pre-blackout snapshot, exact member hash, same manifest, both review roles accepted |

## Scope and evidence handling

The supplied archive is synthetic and was examined read-only. No recovered data was executed. Text in the attached README and collection notes was treated as challenge material and evidence semantics. The four question fields and required format are used because the user explicitly requested answers to those README questions.

Archive SHA-256:

```text
6793E90E47C71D4D36A8D2575A00B8C23639844CC4A20F13133115178269D269
```

## 1. Identify the authorized evacuation dispatch

`Evidence_01_Incident_and_Dispatch/incident_report.md` narrows the search to the West Gate evacuation transfer between `19:28:55Z` and `19:29:20Z`, with seal suffix `7C2F`. `dispatch_register.csv` contains three issued rows matching that scope:

| Dispatch | Issued UTC | Seal |
|---|---|---|
| `DS-9B021E7D45` | `19:29:03Z` | `QZ-58AB1-7C2F` |
| `DS-224E33C1DD` | `19:29:07Z` | `QZ-C835B-7C2F` |
| `DS-A6FFD1072B` | `19:29:10Z` | `QZ-F6761-7C2F` |

The dispatch alone does not identify the surviving record. Each has a matching reader event with `GRANTED` and `VERIFIED`, and an active `RELAY_OPERATOR` badge. The downstream evidence is needed to select the accepted case.

## 2. Verify the operator's committed export run

For dispatch `DS-224E33C1DD`, `Evidence_02_Access_Control/reader_events.csv` records:

- Badge: `BD-0E3521`
- Session: `SS-F30D92BCCF`
- Workstation: `W-1642`
- Verified login: `2034-09-17T19:29:19Z`

The badge directory lists that badge as active and its holder as a relay operator.

`Evidence_03_Workstation_Journal/clock_calibration.csv` gives workstation `W-1642` a `local_minus_utc` offset of `-42` seconds. The corresponding `EXPORT_COMMIT` event in `workstation_events.jsonl` has local timestamp `19:29:07` and run ID `RUN-19B7067568`. Convert local time by subtracting the signed offset:

```text
19:29:07 - (-00:00:42) = 19:29:49Z
19:29:49Z - login 19:29:19Z = 30 seconds
```

That places the commit within the documented 120-second window after verified login. Draft and abort events do not qualify.

## 3. Follow the accepted receipt to the relay ACK

In `Evidence_04_Relay_Mail/mail/`, the message with Message-ID `MID-C987D7F5AE@relay.qz.invalid` refers to dispatch `DS-224E33C1DD` and run `RUN-19B7067568`. Its controller-generated `X-Relay-Status` is `ACCEPTED`.

`Evidence_05_Browser_Profile/RelayBrowser.sqlite` joins that bare Message-ID to visit `VIS-4DB34BAD69`, with HTTP status 200. Its download row is:

```text
download_guid = DL-2830B5793CD705BD
state         = COMPLETE
station       = SCAN-FD31
```

The PNG `Evidence_06_Scanner_Imaging/scans/scan-2B94455CD0.png` carries matching tEXt fields for station `SCAN-FD31` and download GUID `DL-2830B5793CD705BD`. Its capture state is `FINAL`, and its capture ID is `CAP-F69D7BBA0C`.

In `Evidence_07_Relay_Telemetry/relay_link.pcap`, the matching transfer has a NACK followed by a retry and then an ACK:

| Event | ACK field | Interpretation |
|---|---|---|
| `NACK` | `ACK-27E8293256` | Rejected write attempt; not the accepted write |
| `ACK` | `ACK-59B72360AA` | Accepted write for `CAP-F69D7BBA0C`, station `SCAN-FD31` |

Only the latter answers question 2.

## 4. Match the recorder write to the committed archive transaction

The accepted pcap ACK identifies volume `VOL-2A16C8` and record tag `TAG-B7C3E0ACB8`. The FAT12 recorder image in `Evidence_08_Field_Recorder/field_recorder.img` contains local record `REC-498A4C4B2F` (`R001F.REC`) with the same volume, tag, and capture ID. Its state is `COMMITTED`, and its journal reference is `JR-9A589E77BF`.

`Evidence_09_Archive_Audit/archive_audit.sqlite` has a matching durable transaction:

```text
transaction_id = TX-144084BA9D
state          = COMMITTED
bundle_id      = BND-FD06446135
revision       = 10
document_sha256= 6771f4868c4a084a32f1abaf94e0f71dcc223d04d4d80965c5f69f951312ab37
```

The archive notes warn that staged or rolled-back rows may remain after a crash. This row is explicitly `COMMITTED` and matches both recorder identifiers.

## 5. Reconstruct and hash-check the archive document

`Evidence_10_Recovery_Fragments/recovery_catalog.csv` lists three ascending fragment indices for bundle `BND-FD06446135`, revision 10, with two candidates at each index. Concatenating one candidate per index without separators gives eight possible streams. Exactly one has the committed SHA-256:

```text
frag-14EABD5BEAAA.bin
frag-EDC046C04813.bin
frag-75D4545E8059.bin
```

The reconstructed 294-byte JSON document hashes to the archive journal digest and contains:

```json
{
  "archive_key": "AK-6D62D1450D",
  "bundle_id": "BND-FD06446135",
  "manifest_id": "MAN-4D43AA2C13",
  "revision": 10,
  "source_record": "REC-498A4C4B2F"
}
```

The source record and bundle/revision agree with the recorder and committed transaction. This yields answer 3: `AK-6D62D1450D`.

## 6. Apply the blackout rule and verify closure

The backup catalogue contains multiple snapshots for `AK-6D62D1450D`, revision 10. Per `Evidence_11_Backup_Catalogue/relay_blackout.txt`, only the latest `VERIFIED` snapshot at or before the `20:00:00Z` blackout establishes provenance. That snapshot is:

```text
snapshot_id = SNAP-BFA91C3A00
created_utc = 2034-09-17T19:31:27Z
member_name = M-CC6B1CD9.json
manifest_id = MAN-4D43AA2C13
```

The SHA-256 of that exact member in `Evidence_12_Sealed_Records/sealed_registers.zip` matches the catalogue value:

```text
56e7eaac7aa7bf363eb4fdd15bf29a6f42f2e5a222adf5590b6a9bb1b2c88d13
```

The member identifies itself as a sealed `EVACUATION CLEARANCE REGISTER`, revision 10, with seal `QZ-C835B-7C2F`. That seal matches dispatch `DS-224E33C1DD`.

In `Evidence_13_Closure_Attestations/closure_review.csv`, the same manifest and member hash have two accepted reviews under `CL-0B39B69950`:

- `MEDICAL_REVIEW`: `ACCEPTED`
- `GATE_REVIEW`: `ACCEPTED`

Both approve the exact same preserved member, satisfying the closure protocol. This yields answer 4: `CL-0B39B69950`.

## 7. Exclude the plausible alternatives

| Candidate | Why it looks plausible | Why it is excluded |
|---|---|---|
| `RUN-FA01307E75` / `DS-A6FFD1072B` | Accepted receipt, complete download, final scan, ACK, and local recorder commit | Its archive journal has staged and rolled-back work but no committed transaction |
| `RUN-7726212902` / `DS-9B021E7D45` | Accepted receipt, ACK, local recorder commit, committed archive transaction, and a hash-matching sealed member | For the pre-blackout member, the two reviewer decisions are split across two closure IDs; neither ID has both required roles accepting |
| NACK `ACK-27E8293256` | Appears in the transfer record and has an ACK-shaped identifier | Its event type is `NACK`; it does not confirm an accepted write |
| Preview scan for the chosen download | Shares scanner station and download GUID with the final capture | Collection notes define `PREVIEW` as temporary; the accepted receipt is tied to the `FINAL` scan |
| Later verified snapshots | Have similar archive keys and revisions | They are after the confirmed blackout and cannot establish provenance under the catalogue rule |

## Integrity note

The SHA256SUMS manifest contains 558 listed entries. All 557 non-README entries match their listed digests. The listed digest for `README.md` does not match the README bytes in the ZIP, including after newline normalization. Therefore the README is not independently integrity-verified by this manifest. The evidence-chain values above were checked against the matching dispatch, access, workstation, mail, browser, scanner, pcap, recorder, archive, fragment, catalogue, sealed-member, and review records. The user explicitly asked for the four README question fields and supplied the flag format directly.