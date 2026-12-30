# When the Network Went Dark

**Event:** BYPASS CTF
**Points:** 200
**Author:** jasuskixd
**Files:** `cordyceps.py`, `recovered_signal.json`
**Flag:** `BYPASS{the_infection_outlived_the_network_bb44fd920c4bb893a5893dbd70065310}`

---

## Challenge

> Decades after the outbreak, an abandoned FEDRA relay network continues to transmit fragmented recordings. The operators are long gone, but something within the corrupted signals has survived.

---

## Summary

This is a lattice challenge. A small hidden integer matrix is shared across 12 noisy linear systems, each over a different prime. Each prime is missing a few rows, so the systems can't simply be merged with CRT. A single lattice that respects every prime's own constraints still exposes the hidden matrix, and once it is known the rest is linear algebra.

---

## 1. The generator

`cordyceps.py` builds a hidden matrix `H` with **144 rows and 13 columns**. Each row comes from six random values `z` in `[-2, 2]`:

- columns 0–5 are `z` itself
- columns 6–11 are the cyclic products `z[i] * z[i+1]`
- column 12 is `z[0] * z[2] * z[4]`

For each of **12 primes** `q` near **8200** it picks random secrets `S` (38×6) and `E` (13×6) and publishes rows of the form

```
b = a·S + g·(H[t]·E)   (mod q)
```

with `t`, `g`, `a` and `b` given. Each prime leaves out 12 of the 144 rows, and every row is left out by exactly one prime.

The flag is encrypted with SHAKE-256 and authenticated with HMAC. The key is SHA-256 of all 12 `S` matrices plus the six `z` columns of `H`, sign-normalised and sorted. To decrypt, you need `H` and every `S`.

---

## 2. Why the obvious attacks fail

Dividing each row by its `g` gives, for each prime,

```
B = A·S + H·E
```

where `A` is 132×38 and `E` has only 6 columns.

- **One prime at a time:** the span of `A` and `B` contains only six combinations of `H`'s columns, mixed with random values mod `q`. If `E` had 13 or more columns, the whole of `H` would sit in that span and reduction would find it directly. With 6, it doesn't.
- **CRT across primes:** combining primes needs rows that every prime shares, and the omissions leave none.

---

## 3. The key observation

`H` is identical for every prime. Each column of `H` is a small integer vector of length 144 that, reduced mod `q`, lies in the span of that prime's `A` and `B` columns. That holds once the rows the prime didn't receive are left free — those rows simply add no constraint for that prime.

So the lattice to look at is:

> all integer vectors of length 144 that, for every prime, lie in that prime's span on the rows it received

---

## 4. Building and reducing the lattice

1. For each prime, take the span of the `A` and `B` columns (after dividing by `g`), plus a unit vector for each omitted row. That is **56 basis vectors** mod `q`.
2. Combine the 12 bases with **CRT** into one basis modulo the product of the primes, and add that product times the identity.
3. Run **LLL** on the resulting 144-dimensional lattice. It takes a few minutes.

The output splits clearly. Exactly **13 vectors** have length around `2^88.7`, and the rest are around `2^100`. Those 13 vectors span the same space as `H`'s columns, but they are not yet `H` itself.

---

## 5. Recovering H exactly

The 13 short vectors are scaled-up combinations of `H`'s columns. To get the columns themselves:

1. Take every integer vector inside the span of those 13 vectors (the **saturation** of their sublattice).
2. Run LLL on that sublattice.

The result matches `H`'s structure exactly:

- **6 vectors** with entries up to 2: the `z` columns
- **6 vectors** with entries up to 4: the pair products
- **1 vector** with entries up to 8: the triple product

As a check, multiplying the `z` columns pairwise reproduces the product columns, in a cyclic pattern.

---

## 6. Decrypting

With `H` known, each prime's data is a plain linear system in the unknowns `S` and `E`. Solving it mod `q` gives every `S` matrix. The `z` columns are sign-normalised and sorted the way `encode_key` does it, and the key is rebuilt from them.

The rebuilt key reproduces the HMAC tag in the transmission, which confirms `H` and all 12 `S` matrices are correct. Decrypting the ciphertext gives:

```
BYPASS{the_infection_outlived_the_network_bb44fd920c4bb893a5893dbd70065310}
```

---

## Takeaway

The omitted rows are there to stop CRT, but they don't hide the secret. The small matrix `H` is shared by every prime, so one lattice that applies each prime's constraints only where that prime has data still exposes it.
