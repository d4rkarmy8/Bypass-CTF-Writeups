# PALIMPSEST

| Field | Value |
|---|---|
| Category | Cryptography |
| Points | 150 |
| Author | devjr |
| Flag format | `BYPASS_CTF{...}` |
| Status | Solved; AES-GCM authentication verified |

## 1. Challenge overview

A ten-wheel field cipher machine has survived with its complete wiring diagram, but the mechanism that advances its wheels after each keypress is missing. Calibration records reveal exact per-keypress window positions, while longer known-plaintext messages expose only word-end positions. The goal is to recover the state transition algorithm, decrypt the target message, derive the AES key, and authenticate and decrypt the flag.

## 2. Inventory and initial inspection

Extract the challenge archive:

```bash
unzip 'palimpsest (3)(1).zip' -d palimpsest
cd palimpsest
ls -l
cat README.md
cat final.json
cat flag.enc
```

| File | Purpose |
|---|---|
| `machine.json` | Alphabet, ten wheel permutations and inverses, tree linkage, engage sets, and letter traversal order |
| `short_records.json` | 14 calibration records with known plaintext, ciphertext, and per-keypress windows |
| `samples.json` | Seven longer known-plaintext messages with word-end window checkpoints |
| `final.json` | Target ciphertext and starting windows |
| `flag.enc` | Base64-encoded AES-256-GCM nonce, ciphertext, and authentication tag |
| `README.md` | Public machine specification and flag key derivation |

The target starts at:

```text
11,16,18,9,3,3,9,9,1,1
```

Target ciphertext:

```text
PIHCBPPBCKAUFUURLXZZBCSVSMTRJVJNXKUXEQTGHXTSUKIW
```

## 3. Understanding the public cipher

Letters are represented as integers from 0 (A) to 25 (Z). Each wheel implements a shifted permutation. For a wheel `w` with window `s[w]`, the forward transform is:

```python
x = (wiring[w][(x + s[w]) % 26] - s[w]) % 26
```

The letter traverses all ten wheels in the following order:

```text
9 → 4 → 7 → 1 → 3 → 6 → 8 → 0 → 2 → 5
```

Decryption traverses the same path backwards using `wiring_inverse`. Thus the wiring is fully reversible whenever the current windows are known. The real unknown is the state transition between successive letters.

The linkage has the following tree structure; it governs stepping, not the letter traversal order:

```text
0
├── 1
│   ├── 3
│   │   ├── 7
│   │   └── 8
│   └── 4
│       └── 9
└── 2
    ├── 5
    └── 6
```

Every wheel also has an engage set, which is a subset of the possible window positions.

## 4. Reconstructing the missing mechanism

### 4.1. Determine the timing of encryption

For every calibration keypress, encrypt the known plaintext twice: first under the windows before the press, and then under the windows reported after it.

The pre-press windows consistently reproduce the given ciphertext. The machine therefore performs the substitution **before** advancing its wheels. During decryption, the plaintext letter must be recovered before the stepping rule is applied because the rule uses the plaintext value.

### 4.2. Inspect modular differences

Compute the difference between successive observed windows:

```python
delta = [(after - before) % 26 for before, after in zip(old, new)]
```

A difference of 1 is forward movement; 25 means backward movement; 0 means no movement. The short traces show that moving wheels form a connected path through the linkage tree, rather than the familiar carry mechanism of an odometer or Enigma.

For example:

| Record | Letter | Wheels that move |
|---|---|---|
| R1 | Q | 7 (+1) |
| R2 | Q | 9 (+1) |
| R3 | P | 3 (+1), 7 (+1) |
| R6 | A | 1 (+1), 3 (+1) |
| R7 | S | 1 (+1), 0 (+1) |
| R9 | J | 5, 2, 0, 1, 3, 7 (+1 each, in traversal order) |

The moving-wheel lists for multi-wheel records can initially be inferred as sets; their order follows from reconstructing the traversal rule.

### 4.3. Find the initial wheel and the remembered wheel

The first keypress of every calibration record is consistent with this initial-wheel formula:

```python
seed = (plaintext_value + windows[7]) % 10
```

Examples:

- R1: Q = 16; window 7 = 11; (16 + 11) mod 10 = 7.
- R2: Q = 16; window 7 = 13; (16 + 13) mod 10 = 9.
- R6: A = 0; window 7 = 21; (0 + 21) mod 10 = 1.
- R9: J = 9; window 7 = 16; (9 + 16) mod 10 = 5.

However, continuing to use wheel 7 on subsequent presses fails. Record R11 exposes the missing memory:

| Press | Plaintext | Remembered wheel | Its window | Seed | Final wheel visited |
|---|---|---:|---:|---:|---:|
| 1 | C (2) | 7 | 19 | 1 | 3 |
| 2 | G (6) | 3 | 23 | 9 | 9 |
| 3 | Y (24) | 9 | 13 | 7 | 7 |

The general formula is therefore:

```python
seed = (plaintext_value + windows[last]) % 10
```

The remembered wheel `last` is initialized to 7 at the start of each message and becomes the final wheel visited during each stepping walk.

### 4.4. Reconstruct the tree walk using engage sets

The following hypothesis explains the calibration movement paths:

1. Advance the selected wheel by one step in its current direction (modulo 26).
2. If its **updated** window is in its engage set, move up to its parent.
3. Otherwise, attempt to move down to one of its children.
4. Stop if no next wheel exists or if it has already been visited during this keypress.

Record R9 demonstrates why the path need not simply descend or ascend. The plaintext J gives seed wheel 5. Its traversal is:

| Wheel | Old position | New position | Updated position engaged? | Next wheel |
|---:|---:|---:|---|---:|
| 5 | 13 | 14 | Yes | 2 |
| 2 | 11 | 12 | Yes | 0 |
| 0 | 13 | 14 | No | 1 |
| 1 | 19 | 20 | No | 3 |
| 3 | 23 | 24 | No | 7 |
| 7 | 16 | 17 | No | Stop (leaf) |

It reproduces the exact R9 checkpoint. But some later transitions involve negative steps, so traversal alone is insufficient.

### 4.5. Recover direction changes and child selection

Each wheel has persistent direction state, initially +1. Calibration R12 demonstrates backward movement in its second press:

- First letter L: seed 3 moves 4 → 5, then wheel 7 moves 2 → 3.
- Second letter U: the remembered wheel is 7, so (20 + 3) mod 10 = 3. Wheel 3 moves 5 → 6, while wheel 7 moves backwards from 3 → 2.

To infer the rule exactly, the longer samples are useful. For each known plaintext letter, enumerate candidate simple paths starting at the inferred seed. At each visited node, temporarily consider both +1 and -1 movements, and explore candidate parent/child transitions according to the updated engage test. Retain only states that encrypt the following known plaintext letter correctly. At word boundaries, discard states not equal to the supplied checkpoint; within words, prune states that cannot reach the checkpoint with the remaining presses (each position can move at most one unit per keypress). This keeps the candidate set small and yields complete sample traces.

Comparing successive visits to a wheel reveals two important facts:

- A visit as the seed does not change that wheel's persistent direction.
- For a wheel reached from another wheel, its direction reverses **after the current movement** precisely when its updated window is smaller than the predecessor's updated window.

The inferred comparison matched all 357 observed non-seed visits with a subsequent visit in the recovered sample paths.

In code:

```python
windows[w] = (windows[w] + direction[w]) % 26
if previous is not None and windows[w] < windows[previous]:
    direction[w] *= -1
```

Record R12 illustrates this: after moving wheel 3 to 5 and wheel 7 to 3, 3 < 5, so wheel 7's direction flips to -1 for subsequent movement. Its first movement is still +1 because the comparison occurs after the position update.

For internal wheels, the **updated direction** also selects the child when the engage test fails:

- Direction +1: choose the first child in the linkage list.
- Direction -1: choose the last child in the linkage list.
- No children: stop.
- If the chosen wheel has already been visited, stop rather than choosing an alternative.

This child-selection rule agreed with all 227 two-child decisions for which the subsequent direction was observable in the recovered sample paths.

## 5. Complete stepping mechanism

At the start of a message:

```text
windows = supplied starting positions
direction = [+1] * 10
last = 7
```

For each keypress:

1. Encrypt or decrypt using the current windows.
2. Choose the initial wheel using the recovered plaintext and remembered wheel window.
3. Traverse the tree, advancing each wheel according to its direction.
4. Flip the direction of a non-seed wheel if its new window is smaller than the preceding wheel's new window.
5. Choose the parent if engaged, otherwise the first/last child according to the updated direction.
6. End at a missing or previously visited wheel, retaining the last visited wheel and all direction states.

The state machine is reset separately for each message, not for each word.

## 6. Full reproducible solver

Install the only external dependency if required:

```bash
python -m pip install cryptography
```

Save the following code as `solve.py` next to the extracted JSON files and `flag.enc`.

```python
import json,hashlib,base64
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
m=json.load(open('machine.json')); eng=list(map(set,m['engage'])); pa=m['linkage']['parent']; ch=[m['linkage']['children'][str(i)] for i in range(10)]
class Machine:
 def __init__(self,s):self.s=list(s);self.d=[1]*10;self.last=7
 def transform(self,x,dec=False):
  for w in (m['letter_path'][::-1] if dec else m['letter_path']):
   x=(m['wiring_inverse' if dec else 'wiring'][w][(x+self.s[w])%26]-self.s[w])%26
  return x
 def step(self,p):
  w=(p+self.s[self.last])%10; prev=None; seen=set()
  while w!=-1 and w not in seen:
   seen.add(w)
   self.s[w]=(self.s[w]+self.d[w])%26
   if prev is not None and self.s[w]<self.s[prev]:self.d[w]*=-1
   self.last=w
   n=pa[w] if self.s[w] in eng[w] else (ch[w][0 if self.d[w]==1 else -1] if ch[w] else -1)
   prev,w=w,n
 def press(self,x,dec=False):
  y=self.transform(x,dec)
  self.step(y if dec else x)
  return y
for r in json.load(open('short_records.json'))['records']:
 a=Machine(r['start_windows'])
 for p,c,s in zip(r['plaintext'],r['ciphertext'],r['windows_after_each_press']):
  assert a.press(ord(p)-65)==ord(c)-65,(r['id'],p,c)
  assert a.s==s,(r['id'],p,a.s,s)
print('All 14 calibration records verified')
for r in json.load(open('samples.json'))['messages']:
 a=Machine(r['start_windows']);i=0
 for n,s in zip(r['word_lengths'],r['word_end_windows']):
  for p,c in zip(r['plaintext'][i:i+n],r['ciphertext'][i:i+n]):
   assert a.press(ord(p)-65)==ord(c)-65,(r['id'],i,p,c,a.s)
  assert a.s==s,(r['id'],i,a.s,s)
  i+=n
 print(r['id'],'verified',i,'letters')
r=json.load(open('final.json')); a=Machine(r['start_windows'])
p=''.join(chr(a.press(ord(c)-65,True)+65) for c in r['ciphertext'])
s=','.join(map(str,a.s))
key=hashlib.sha256(f'PALIMPSEST-v1|{p}|{s}'.encode()).digest()
print('Plaintext:',p);print('Final windows:',s);print('Key:',key.hex())
f=json.load(open('flag.enc')); b=lambda k:base64.b64decode(f[k+'_b64'])
print('FLAG:',AESGCM(key).decrypt(b('nonce'),b('ciphertext')+b('tag'),None).decode())

```

Run:

```bash
python solve.py
```

## 7. Validation and target decryption

Actual solver output:

```text
All 14 calibration records verified
S1 verified 58 letters
S2 verified 42 letters
S3 verified 54 letters
S4 verified 54 letters
S5 verified 35 letters
S6 verified 44 letters
S7 verified 51 letters
Plaintext: WBRBCZARZGIIEJVULRSXDDFPSNKEJYGXLKRGODGNBVJFIZPH
Final windows: 10,14,17,14,6,25,9,15,4,17
Key: cf5a01829d3798f5aa400ffe779433dd11a128ddff99298025cd948fa9ddac7d
FLAG: BYPASS_CTF{the_quill_remembers_which_way_it_last_turned}

```

The reconstruction matches all 14 calibration records and all seven longer samples (338 letters), including every supplied word-end window checkpoint. This is an independent check of the stepping mechanism before applying it to the unknown target.

The recovered 48-letter target plaintext is:

```text
WBRBCZARZGIIEJVULRSXDDFPSNKEJYGXLKRGODGNBVJFIZPH
```

The final positions after the last keypress are:

```text
10,14,17,14,6,25,9,15,4,17
```

## 8. Derive the AES-256 key and decrypt the flag

The challenge specifies the following key derivation (with no extra spaces or newline):

```python
key = SHA256(
    b"PALIMPSEST-v1|" + final_plaintext.encode()
    + b"|" + final_end_windows.encode()
)
```

Here SHA256 denotes taking the 32-byte digest. Its exact input string is:

```text
PALIMPSEST-v1|WBRBCZARZGIIEJVULRSXDDFPSNKEJYGXLKRGODGNBVJFIZPH|10,14,17,14,6,25,9,15,4,17
```

Derived 256-bit key in hexadecimal:

```text
cf5a01829d3798f5aa400ffe779433dd11a128ddff99298025cd948fa9ddac7d
```

Decode the nonce, ciphertext and tag from base64. The Python `AESGCM.decrypt` API expects the ciphertext and tag concatenated; no additional authenticated data is supplied. A successful decryption verifies the GCM authentication tag, confirming the recovered plaintext and final wheel positions.

## 9. Final flag

```text
BYPASS_CTF{the_quill_remembers_which_way_it_last_turned}
```

## 10. Conclusion

The challenge is a state-machine reconstruction problem disguised as a rotor cipher. The important discoveries are the remembered final wheel, persistent per-wheel direction, position-dependent direction reversal, and tree-based routing. Without the exact state transitions, the target appears random and the AES-GCM tag cannot validate. The reconstructed algorithm reproduces every provided calibration and sample checkpoint, and the recovered key successfully authenticates the flag.

**Verification note:** The terminal transcript above was captured from the actual local solver run. The flag has been cryptographically verified; submission to the CTF platform was not performed.
