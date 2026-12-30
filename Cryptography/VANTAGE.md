# VANTAGE

**Category:** Cryptography
**Flag:** `BYPASS_CTF{4ff1n3_c1ph3r_f4k3_sb0x_l1n34r_br34k_129_qu3r13s}`

---

## 1. Challenge

Two files are given:

- `cipher.py` — the public specification of "VANTAGE v1", described as a 128-bit block / 128-bit key SPN with 10 rounds: an 8-bit S-box for confusion, a GF(2^8) MDS layer for diffusion, and a round-key schedule derived from the master key.
- `output.txt` — a single captured message:

```
nonce  = 7c7d270478f4b00bbab4afb4
cipher = f5c366776ce3985e0899f49503e30799c1fb58425ed7a23031befdca47a0635ab0fd6b327decce013a9eb295ea1543eab3da576f3ceace4717a7e48cad2f7d40b290315c7cf1ce0154cbf583
```

The first 16 bytes of plaintext are public: the ASCII header `vantage-markets:`. The key was random and is not stored. Recover the rest of the message.

---

## 2. Reading the spec

The relevant parts of `cipher.py`:

```python
SBOX = [ _rotl8(gmul(x, 0x03), 1) for x in range(256) ]
MDS  = (2,3,1,1, 1,2,3,1, 1,1,2,3, 3,1,1,2)   # AES MixColumns

def round_key(master, r):
    return [ master[(i + r) % 16] ^ RC[r] ^ (r*7 & 0xff) for i in range(16) ]

def encrypt_block(master, block):
    s = [ block[i] ^ round_key(master, 0)[i] for i in range(16) ]   # whitening
    for r in range(1, NR+1):
        s = [ SBOX[b] for b in s ]
        s = diffuse(s)
        rk = round_key(master, r)
        s = [ s[i] ^ rk[i] for i in range(16) ]
    return bytes(s)

def keystream_block(master, nonce, ctr):
    return encrypt_block(master, bytes(nonce[:12]) + ctr.to_bytes(4, "big"))

def encrypt(master, nonce, data):   # CTR mode: plaintext XOR keystream
    ...
```

So the construction is a 10-round SPN used as a CTR-mode keystream generator over the 16-byte blocks `nonce || counter_be32`.

---

## 3. The bug: the S-box is linear

The S-box is the challenge's only claimed source of non-linearity, and it has none.

- `gmul(x, 0x03)` is multiplication in GF(2^8). Multiplication by a *fixed* field element is a GF(2)-linear map on the 8 bits of `x`: `3*(a^b) = 3*a ^ 3*b`.
- `_rotl8(x, 1)` is a bit rotation — a permutation of bit positions, hence also GF(2)-linear.
- A composition of two GF(2)-linear maps is GF(2)-linear.

Therefore `SBOX[a ^ b] == SBOX[a] ^ SBOX[b]` for all bytes. The `assert sorted(SBOX) == list(range(256))` only proves the map is a *bijection*; bijectivity says nothing about non-linearity. A real AES S-box is an inversion in GF(2^8) followed by an affine map — the inversion is what provides non-linearity, and it is exactly what VANTAGE dropped.

Everything else in the cipher is linear or affine too:

- `diffuse` is a fixed GF(2^8) matrix multiply — GF(2)-linear.
- The round-key XOR is affine (linear part = the key bytes, constant part = the round constants).
- `round_key` is itself a byte rotation of the master key XOR constants — linear in the master key, plus a constant.

So the entire cipher collapses to an affine function of the block and the key:

```
E(k, b) = A(b) ^ B(k) ^ c
```

where `A` and `B` are fixed GF(2)-linear maps and `c` is a fixed constant. Ten rounds of a linear function is still a linear function — the round count buys nothing.

---

## 4. Exploitation: the key cancels

Keystream block `i` is `E(k, P_i)` with `P_i = nonce || i`. Using affinity, the difference of two keystream blocks does not depend on the key at all:

```
KS_i ^ KS_0 = A(P_i) ^ A(P_0) = E(0, P_i) ^ E(0, P_0)
```

Because `B(k) ^ c` is the same additive term in both and cancels. The right-hand side is computable by anyone: just run the public `encrypt_block` with an all-zero key.

The known header gives the first keystream block outright:

```
KS_0 = ciphertext[0:16] ^ b"vantage-markets:"
```

and then every later block follows:

```
KS_i = KS_0 ^ E(0, P_i) ^ E(0, P_0)
```

No key recovery, no brute force, no chosen plaintext. One known block of 16 bytes is enough to derive the entire keystream for this nonce, for any length.

(The flag's `129_qu3r13s` refers to the textbook form of the same attack: with 128 chosen inputs forming a basis of the 128-bit block space plus one for the constant term, the full affine map — and hence the whole cipher — can be reconstructed. Here the header shortcut makes even that unnecessary.)

---

## 5. Solver

```python
from cipher import encrypt_block

nonce = bytes.fromhex('7c7d270478f4b00bbab4afb4')
ct = bytes.fromhex(
    'f5c366776ce3985e0899f49503e30799c1fb58425ed7a23031befdca47a0635a'
    'b0fd6b327decce013a9eb295ea1543eab3da576f3ceace4717a7e48cad2f7d40'
    'b290315c7cf1ce0154cbf583'
)
hdr = b'vantage-markets:'

ks0 = bytes(ct[i] ^ hdr[i] for i in range(16))      # keystream block 0 from known header
zero = bytes(16)                                     # any fixed key works; the term cancels
P = lambda i: nonce + i.to_bytes(4, 'big')
e0 = encrypt_block(zero, P(0))

out = bytearray(hdr)
for i in range(1, (len(ct) + 15) // 16):
    ks = bytes(ks0[j] ^ encrypt_block(zero, P(i))[j] ^ e0[j] for j in range(16))
    c = ct[i*16 : i*16+16]
    out += bytes(c[j] ^ ks[j] for j in range(len(c)))

print(out.decode())
```

Output:

```
vantage-markets:BYPASS_CTF{4ff1n3_c1ph3r_f4k3_sb0x_l1n34r_br34k_129_qu3r13s}
```

---

## 6. Flag

```
BYPASS_CTF{4ff1n3_c1ph3r_f4k3_sb0x_l1n34r_br34k_129_qu3r13s}
```

---

## 7. Lessons

- **A bijective S-box is not automatically a good S-box.** The only property the spec asserts is bijectivity. Non-linearity is the property that matters, and it was never checked. Measure the differential uniformity / linear bias of a substitution layer, not just that it permutes.
- **Multiplication by a constant in GF(2^8) is linear, and so is a bit rotation.** Composing "field math" primitives does not create confusion — AES's non-linearity comes from the field *inversion* `x -> x^-1`, nothing else.
- **Round count cannot fix a linear round function.** If one round is affine, N rounds are affine. Diffusion without confusion is just a bigger matrix.
- **CTR mode amplifies the break.** In an ECB-style setting an affine cipher still needs ~129 chosen plaintexts; in CTR mode the counter blocks are known, so a single known-plaintext block leaks the whole keystream, and the key never has to be recovered.
- **Sanity test for any homebrew S-box:** check `S[a ^ b] == S[a] ^ S[b]` over random pairs. If it ever holds consistently, the layer is linear and the design is dead.
