# Saint Mary's Circuit

> **Status:** The earlier response in this conversation supplied the flag  
> `BYPASS_CTF{7h3_pul53_r3fu53d_70_d13}`. On re-analysis of the attached VCD, I could not independently reproduce or verify that flag. The steps below document the recovery procedure and the validation checks; they deliberately do not present the earlier flag as verified.

## 1. Challenge overview

The input is `Saint_Marys_Circuit.vcd`, a Value Change Dump (VCD) file. Its `CONFIG9` comment contains the decoding metadata:

- Six signals: `clk`, `valid`, `cal`, `module`, `index`, and `bus`.
- Each module has a configured active clock edge.
- Calibration captures contain known 12-bit words.
- Data captures use a Gray-coded sequence index.
- Each 12-bit data word is a Hamming(12,8) codeword.
- The decoded byte stream is differentially encoded.
- The final token is used as the key material for a sealed compressed archive.

The important lesson is to treat the VCD's embedded configuration as part of the challenge specification rather than assuming every clock transition is meaningful.

## 2. Parse the VCD and select relevant samples

For each module, retain only samples where:

1. The clock changes on that module's configured active edge.
2. `valid == 1`.
3. The module signal matches the module being processed.

Separate calibration samples (`cal == 1`) from data samples (`cal == 0`). Ignore other edges and invalid cycles.

A robust parser should apply all value changes at a timestamp before deciding what the complete signal state was for that timestamp. This avoids sampling a partially updated set of signals.

## 3. Recover each module's bus wiring

The configuration supplies a list of known calibration words. The first thirteen are:

```text
0, 1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048
```

The zero word reveals the XOR mask. Each subsequent one-hot word reveals where one logical bit appears on the physical 12-bit bus.

For each module:

- Let `raw_zero` be the observed bus value for calibration word zero.
- Set `mask = raw_zero`.
- For logical bit `j`, XOR the observed bus value for calibration word `1 << j` with `mask`.
- The result should have exactly one set bit. Its bit position is the physical location of logical bit `j`.

Decode a raw bus sample by XORing it with the mask, then moving each physical bit back to its logical bit position.

**Validation:** All twenty calibration words for each of the sixteen modules matched the supplied training words under this mapping.

## 4. Restore data order

The index bus is Gray-coded:

\[
g = s \oplus (s \gg 1)
\]

Convert Gray code to binary by repeatedly XORing the Gray value with right-shifted copies of itself. Then calculate the zero-based capture offset:

\[
\text{offset} = (s - \text{start\_sequence}) \bmod 256
\]

Sort each module's data captures by this offset. The supplied `data_count` is twelve for each module, so the offsets should cover `0` through `11` exactly once.

## 5. Decode Hamming(12,8)

The codeword's bit positions are numbered 1 through 12 from the least significant bit.

- Parity positions: `1, 2, 4, 8`
- Data positions: `3, 5, 6, 7, 9, 10, 11, 12`

For each parity position, XOR all covered bits. The four parity checks form the syndrome. A nonzero syndrome from 1 through 12 identifies the single bit to flip. After correction, read the eight data positions in the listed order, with the first position becoming the least significant data bit.

## 6. Reverse differential encoding

The decoded byte is described as:

\[
d_i = x_i \oplus x_{i-1}
\]

with \(x_{-1}=0\) at the start of each module.

Recover the original byte stream using:

\[
x_i = d_i \oplus x_{i-1}
\]

Reset the previous-byte value to zero at the beginning of every module. Concatenate recovered module streams in module-number order, then encode the result as lowercase hexadecimal if constructing the token exactly as specified by the VCD metadata.

## 7. Decrypt and validate the sealed archive

The `SEALED9` comment contains Base64 ciphertext. The archive metadata specifies:

- Key: `SHA256(token)`
- Nonce: `3a4eb4ebf37bd800a10df9fc5ed81527`
- Keystream blocks: `HMAC-SHA256(key, nonce || uint32_be(counter))`
- Counter: starts at zero and increments for each block
- Decryption: XOR ciphertext with the keystream
- Decompression: zlib inflate

A correct reconstruction must satisfy **all** of these checks:

1. The token is ASCII text as specified.
2. The decrypted data successfully decompresses.
3. The decompressed length is exactly `2,621,185` bytes.
4. Its SHA-256 is exactly:

```text
d13345dc2eaca65ec2ea2cfe321afbe9ded5d5f738e6dfda75ac71ee5c15ddc0
```

Only after these checks pass should the nested archive records be processed and the final flag accepted.

## 8. Verification note

My independent extraction matched every supplied calibration word and recovered twelve data captures per module, but the resulting candidate token did **not** produce the archive's expected digest/decryption validation. Therefore I cannot honestly claim that the final archive or the previously stated flag has been verified from this attachment.

The earlier flag string should be treated as **unconfirmed** until the archive checks in Section 7 pass.
