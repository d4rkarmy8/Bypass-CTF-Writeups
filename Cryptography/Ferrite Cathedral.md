# Ferrite Cathedral

> **Standalone writeup.** This document contains the complete solution narrative, every solver
> source file, all recovered answers and verification values, and the final flag inline.
> No external workspace files are required to follow or reproduce the solution.
>
> **Recovered flag:** `BYPASS_CTF{ferrite_cathedral_37dce52831380bc71f42511bdab8c12c}`

**Author:** jasuskixd  
**Flag:** `BYPASS_CTF{ferrite_cathedral_37dce52831380bc71f42511bdab8c12c}`

## Overview

`Ferrite_Cathedral.json` is a 60-folio archive. Each folio contains two
cryptograms, and an outer archive record (entry 61) decrypts directly to the
terminal flag once all 60 folios have been solved.

Top-level challenge layers:

1. **Instrument FC9 / streams** — recovered the initial dispatch string.
2. **Outer `FC` archive** — 61 hexadecimal zlib records chained by canonical
   answers.
3. **60 folios × 2 cryptograms** — mixed optimisation, algebra, coding,
   simulation, VM/automata and signal-processing puzzles.
4. **Entry 61** — terminal flag.

## 1. Recovering the dispatch

The arithmetic bench format is `a,b,c,(a*b+c) mod p`. Searching the candidate
modulus range over the bench rows identified:

- `p = 65539`
- 15 of 18 bench rows were consistent (3 false rows).

The two streams each had calibration rows `x,tag,y,export` for two unknown
invertible affine export maps:

- `tag = gain_x * x + bias_x`
- `export = gain_y * y + bias_y`

A few calibration cells were corrupted, so the affine maps were recovered by
majority consensus across all calibration pairs.

For each stream, the sample rows were `tag, export(sum), export(product)`. After
inverting the affine maps, decoding the exported sum gave a degree-9 polynomial,
while decoding the exported product gave a degree-18 polynomial. Their
discriminant is a perfect square of a degree-9 polynomial:

```text
(P + Q)^2 - 4*P*Q = (P - Q)^2
S = P + Q            (degree 9)
H = P * Q            (degree 18)
D = sqrt(S^2 - 4*H)  (degree 9)
P = (S + D)/2
Q = (S - D)/2
```

This recovered two degree-9 polynomials per stream. Serializing their ten
coefficients each as `u16be` produced four 20-byte chunks (80 bytes total).
Ordering the recovered chunks into the packed bitstream gave:

```text
00 39
44 49 53 50 41 54 43 48 2d 32 35 44 30 46 44 38 37 33
34 42 46 33 42 36 34 30 39 35 30 37 34 30 33 30 34 37 42 38
33 38 43 46 39 34 37 41 39 38 32 33 37 41 43 30 46 32
fa de f0 5f
```

- `u16be length = 00 39 = 57`
- next 57 bytes are the ASCII data:
  `DISPATCH-25D0FD8734BF3B6409507403047B838CF947AA98237AC0F2`
- next 4 bytes `fa de f0 5f` are the big-endian CRC32 of those 57 bytes.
- remaining bytes are unused padding.

Recovered dispatch:

```text
DISPATCH-25D0FD8734BF3B6409507403047B838CF947AA98237AC0F2
```

## 2. Outer archive format

Control record:

- `edition = "4"`
- `count = 61`
- `domain = "FC"`
- `transport = JSON archive.entries: hexadecimal ciphertext in order; inflated UTF-8 JSON`
- `sequence = 1-based`
- `initial = recovered dispatch`
- `previous = canonical record answers in printed order, joined by LF, no trailing LF`
- `terminal = UTF-8 flag`

Decryption:

```python
ct = bytes.fromhex(entries[seq - 1])
key = hashlib.shake_256(
    b"FC" + seq.to_bytes(4, "big") + previous.encode()
).digest(len(ct))
plaintext = zlib.decompress(bytes(a ^ b for a, b in zip(ct, key)))
```

Every folio answer was used to decrypt the next folio, so each step is
self-verifying. After folio 60 was solved, entry 61 decrypted to:

```text
BYPASS_CTF{ferrite_cathedral_37dce52831380bc71f42511bdab8c12c}
```

## Folio index

| Folio | Case 0 | Case 1 |
|---:|---|---|
| 1 | Rational Refraction | Circular Multiplication |
| 2 | Field of Mirrors | Fractional Press |
| 3 | Clockwork Oracle: Scrambled Register Bus | Interference Spectrum |
| 4 | Unwritten Parities | Affine Transport |
| 5 | Stripe Morgue | Coupled Placement |
| 6 | Reversible Loom | Serial Operators |
| 7 | Residue Mirror | Unglossed Register |
| 8 | Feedback Alphabet | Reordered Alphabet |
| 9 | Carry Cipher | State Echo |
| 10 | Serpentine Film | Two Half-Rounds |
| 11 | Lane Permutation | Numbered Shares |
| 12 | Resonance Kernel | Quiet Carrier: Overlapping Frames |
| 13 | Differential Stream | Erased Stripes |
| 14 | Split Codeword | Nonlinear Parity |
| 15 | Feedback Cell | Adjacent Powers |
| 16 | Integer Lifts | Trellis Echo |
| 17 | Column Cipher | Locked Circuit: Clockwork Labyrinth |
| 18 | Phase Mesh | Subset Transcript |
| 19 | Exponent Ledger | Transposed Bitplanes |
| 20 | Scarred Inscription | Broken Telegraph: Lost Codebook |
| 21 | Composite Register | Sheared Codebook |
| 22 | Packed Oracle | Rotated Bit Bus |
| 23 | Ghost Instrument: Coupled Sensors | Mixed Radix |
| 24 | State Bus | Binary Lattice |
| 25 | Prism Matrix | Cipher Cages |
| 26 | Sable Grammar: Fractured Dialects | Fragmented Seating |
| 27 | Projection Calc | Weighted Syntax |
| 28 | Glass Orchard: False Plates | Residue Chronicle |
| 29 | Textile Codec | Black Pendulum: Phantom Clock |
| 30 | Sequence Alignment | Calibration Film |
| 31 | Twofold Inventory | Latent Channel |
| 32 | Triangular Function | Frozen Recurrence |
| 33 | Interaction Ghost | Root Register |
| 34 | Parity Cathedral: Twin Choirs | Postfix Scriptorium |
| 35 | Matching Vault | Network Projection |
| 36 | Congruence Matrix | Archive of Echoes: Broken Directory |
| 37 | Ivory Mosaic: Missing Runs | Projective Alphabet |
| 38 | Lane Permutation | State Echo |
| 39 | Differential Stream | Residue Chronicle |
| 40 | Feedback Alphabet | Scarred Inscription |
| 41 | Weighted Syntax | Integer Lifts |
| 42 | Two Half-Rounds | Interaction Ghost |
| 43 | Projective Alphabet | Sable Grammar: Fractured Dialects |
| 44 | Column Cipher | Calibration Film |
| 45 | Cipher Cages | Reversible Loom |
| 46 | Fractional Press | Circular Multiplication |
| 47 | Root Register | State Bus |
| 48 | Split Codeword | Locked Circuit: Clockwork Labyrinth |
| 49 | Mixed Radix | Phase Mesh |
| 50 | Composite Register | Field of Mirrors |
| 51 | Exponent Ledger | Prism Matrix |
| 52 | Feedback Cell | Triangular Function |
| 53 | Rotated Bit Bus | Sheared Codebook |
| 54 | Erased Stripes | Stripe Morgue |
| 55 | Serial Operators | Rational Refraction |
| 56 | Coupled Placement | Affine Transport |
| 57 | Fragmented Seating | Twofold Inventory |
| 58 | Carry Cipher | Projection Calc |
| 59 | Quiet Carrier: Overlapping Frames | Parity Cathedral: Twin Choirs |
| 60 | Packed Oracle | Ivory Mosaic: Missing Runs |

## Selected solves

### Rational Refraction (folio 1)
Recovered a degree-5 numerator / monic degree-4 denominator rational function
over `F65537`. Cross-multiplication gives linear equations in 9 coefficients;
RANSAC over 45 evaluation rows with 12 altered outputs found the exact model and
the 12 corrupted x values.

### Field of Mirrors (folio 2)
Recovered modulus `65539` from the bench; inferred the affine tag calibration
from 12 good rows; recovered unordered pair sums and products as two
polynomials, factored the discriminant to split the twin polynomials, and
identified the 8 corrupted pairs.

### Clockwork Oracle / Packed Oracle (folios 3, 22, 60)
Both are reversible-VM identification puzzles. For Clockwork Oracle, brute
force over the seven-opcode bijections (5040) plus per-slot consensus recovered
the bus permutation and opcode semantics. For Packed Oracle, fixtures gave the
three-field packing permutation/masks; unpacked traces then identified the
opcode bijection, and the export bus was recovered from compound traces.
Reversing the main program with inverse semantics yielded the canonical initial
register state.

### Reversible Loom (folios 6, 45)
Recovered the radius-one binary rule and cyclic export rotation by testing all
256 rules × width rotations against calibration traces. Rewinding used:
`(A,B) -> (B, A xor F(B))` with inverse `(A',B') -> (B' xor F(A'), A')`.

### Resonance Kernel (folio 12)
Recovered the nine newest-first coefficients and bias from 41 calibration
trials with 9 corrupted readings. Brute-forced all circular rotations of the
captured output ring, inverted the causal filter using the given eight-sample
history, and checked the ASCII CRC.

### Quiet Carrier: Overlapping Frames (folios 12, 59)
Pilot run lengths revealed base repetition and extra-sample period. Sync bits
identified frame start/code candidates by correlation. After choosing the
strongest candidate, 31-chip despreading, Hamming(7,4) codeword extraction,
column-major deinterleaving, single-bit correction, and CRC validation recovered
the genuine 32-byte message.

### Broken Telegraph: Lost Codebook (folio 20)
Recovered the four missing Huffman lengths by permuting the erased length
multiset, rebuilt the canonical code, tested all legal burst positions/lengths
inside both windows, deinterleaved the four lanes, and validated the decoded
message CRC.

### Black Pendulum: Phantom Clock (folio 29)
Vectorized simulation over all initial `(x, v, d)` candidates, filtered by the
trusted terminal position and velocity bounds, then tested clock shifts, gains,
biases and reading consensus to recover the unique trajectory and corrupted
readings.

### Parity Cathedral: Twin Choirs (folios 34, 59)
Recovered sum and product polynomials from unordered pairs using
Berlekamp-Welch with 9 errors (4 erased rows excluded), factored the degree-14
discriminant via polynomial square root, and split into the two degree-7
polynomials.

### Postfix Scriptorium (folio 34)
Brute-forced the 6! mapping from six postfix tags to ADD/SUB/MUL/XOR/ROL/MIX,
scored against 35 calibration expressions with five altered results, then
evaluated all 60 program expressions and verified CRC32.

### Projective Alphabet (folios 37, 43)
Recovered an invertible fractional-linear map over `F257` with `257 = infinity`
from 41 probes (9 false) via RANSAC on three-point homogeneous linear systems;
inverted the Möbius map on the target cells to recover the ASCII message.

### Frozen Recurrence (folio 32)
Recovered an order-11 linear recurrence over `F65537` from seventh-seed
equations across 70 traces with one corrupted post-seed value per trace, then
forecasted 32 residues from the terminal seed.

### Final folios
- **59**: Quiet Carrier recovered the genuine frame; Parity Cathedral split the
  twin polynomials.
- **60**: Packed Oracle VM inference and Ivory Mosaic nonogram solved; this
  decrypted entry 61 to the terminal flag.

## Self-Contained Reproduction Guide

- **Final flag:** `BYPASS_CTF{ferrite_cathedral_37dce52831380bc71f42511bdab8c12c}`
- **Solver/verification code:** included in Appendix A (`auto_advance.py`, `ferrite.py`, `packed_oracle.py`, `palsolvers.py`, `pendulum.py`, `projective.py`, `quiet.py`, `solve_morgue.py`, `solve_qap.py`).
- **Recovered answers and flags:** reproduced verbatim in Appendix B.
- **Extracted inputs/working values:** reproduced in Appendix C where textual and compact; large original challenge media/archives remain the original challenge handouts and are fully parsed by the included solver code.

The appendices are part of this writeup; nothing below depends on files outside this document.

## Appendix A — Complete Solver and Verification Source Code

The following source listings are complete. Paths such as `data/...`, `answers/...`, or `/tmp/...` inside the code are working-directory locations used during the original run; every algorithm, constant, table, and parsing step is included here.

### `scripts/auto_advance.py`

````python
import sys,json,hashlib,zlib
sys.path.insert(0,'/tmp/ferrite'); import palsolvers,ferrite as F
start=int(sys.argv[1]) if len(sys.argv)>1 else 24
ansall=F.load_answers()
for seq in range(start,62):
 p=f'/tmp/ferrite/records/{seq:02d}.raw'
 try: r=json.load(open(p))
 except Exception: r=F.get_record(seq)
 if not isinstance(r,dict) or 'cryptograms' not in r:
  print('TERMINAL?',seq,r); break
 cs=r['cryptograms']; outs=[]
 for i,c in enumerate(cs):
  title=c['record']
  if title not in palsolvers.SOLVERS:
   print(f'seq {seq} case{i} UNSOLVED TITLE {title}'); sys.exit(0)
  a,err=palsolvers.call_solver(c)
  if a is None:
   print(f'seq {seq} case{i} {title} SOLVER ERR {err}'); sys.exit(0)
  outs.append(a); print(f'seq {seq} case{i} {title} OK len {len(a)} head {a[:80]}')
 ansall[str(seq)]=outs; F.save_answers(ansall)
 prev='\n'.join(outs)
 try:
  raw=F.decrypt(seq+1,prev); open(f'/tmp/ferrite/records/{seq+1:02d}.raw','wb').write(raw); print(f'decrypted {seq+1} len {len(raw)}')
 except Exception as e:
  print('decrypt next fail',seq+1,e); break
````

### `scripts/ferrite.py`

````python
import json,base64,zlib,hashlib,sys
SRC='Ferrite_Cathedral.json'
D=json.load(open(SRC)); ENTRIES=D['archive']['entries']; CTRL=D['archive']['control']; DOMAIN=CTRL['domain'].encode()
ANS='/tmp/ferrite/answers.json'
def load_answers():
 try: return json.load(open(ANS))
 except FileNotFoundError: return {}
def save_answers(a): json.dump(a,open(ANS,'w'),separators=(',',':'))
def decrypt(seq,prev):
 ct=bytes.fromhex(ENTRIES[seq-1]); ks=hashlib.shake_256(DOMAIN+seq.to_bytes(4,'big')+prev.encode()).digest(len(ct))
 return zlib.decompress(bytes(a^b for a,b in zip(ct,ks)))
def get_record(seq,prev=None):
 if prev is None:
  ans=load_answers(); prev=open('/tmp/ferrite/dispatch.txt').read().strip() if seq==1 else '\n'.join(ans[str(seq-1)])
 raw=decrypt(seq,prev)
 try: return json.loads(raw)
 except json.JSONDecodeError: return raw.decode()
def save_batch(seq, answers):
 p=f'/tmp/ferrite/records/{seq:02d}.json'; json.dump(answers,open(p,'w'),separators=(',',':'))
 return answers
````

### `scripts/packed_oracle.py`

````python
import json,base64,itertools,collections
def solve_packed(c):
 obs={o['name']:o for o in c['observations']}; fix=obs['assembler-fixtures.json']['json']; fixtures=fix['fixtures']; perm=[];masks=[]
 for j in range(3):
  best=None
  for k in range(3):
   for m in range(256):
    cnt=sum(logical[k]^m==int(fr['packed'][2*j:2*j+2],16) for fr in fixtures for logical in [fr['logical']])
    if best is None or cnt>best[0]:best=(cnt,k,m)
  perm.append(best[1]);masks.append(best[2])
 def unpack(bs):
  out=[]
  for i in range(0,len(bs),3):
   logical=[0]*3
   for j in range(3):logical[perm[j]]=bs[i+j]^masks[j]
   out.append(logical)
  return out
 obs2=obs['compound-traces.json']['json']; traces=obs2['traces']; nreg=obs2['registers']; data=[]
 for tr in traces:
  before=list(bytes.fromhex(tr['before']));ins=unpack(bytes.fromhex(tr['packed_stream']));exp=list(bytes.fromhex(tr['exported_after']));data.append((before,ins,exp))
 ops=collections.Counter(it[0] for _,ins,_ in data for it in ins)
 OPS=['XOR','ADD','ROL','SWAP','MIX','MUL','XORMIX']
 def apply(st,ins,op):
  opcode,a,b=ins
  if op=='XOR':st[a]^=b
  elif op=='ADD':st[a]=(st[a]+b)&255
  elif op=='ROL':
   k=b%8;v=st[a];st[a]=((v<<k)|(v>>(8-k)))&255 if k else v
  elif op=='SWAP':st[a],st[b]=st[b],st[a]
  elif op=='MIX':st[a]=(st[a]+st[b])&255
  elif op=='MUL':st[a]=(st[a]*(b|1))&255
  elif op=='XORMIX':st[a]^=st[b]
 valid=None
 for mp_perm in itertools.permutations(OPS):
  mp=dict(zip(sorted(ops),mp_perm));cand=[set(range(nreg)) for _ in range(nreg)];ok=True
  for before,ins,exp in data:
   st=before[:]
   for it in ins:apply(st,it,mp[it[0]])
   for k in range(nreg):
    cand[k].intersection_update(i for i in range(nreg) if st[i]==exp[k])
    if not cand[k]:ok=False;break
   if not ok:break
  if ok and all(len(x)==1 for x in cand):valid=(mp,cand);break
 assert valid;mp,cand=valid;bus=[next(iter(x)) for x in cand]
 progbytes=base64.b64decode(obs['program.bin']['base64']);insall=unpack(progbytes)
 exp_term=bytes.fromhex(obs['terminal.json']['json']['exported']); st=[None]*nreg
 for k,i in enumerate(bus):st[i]=exp_term[k]
 def inv(st,ins,op):
  opcode,a,b=ins
  if op=='XOR':st[a]^=b
  elif op=='ADD':st[a]=(st[a]-b)&255
  elif op=='ROL':
   k=b%8;v=st[a];st[a]=((v>>k)|(v<<(8-k)))&255 if k else v
  elif op=='SWAP':st[a],st[b]=st[b],st[a]
  elif op=='MIX':st[a]=(st[a]-st[b])&255
  elif op=='MUL':st[a]=(st[a]*pow(b|1,-1,256))&255
  elif op=='XORMIX':st[a]^=st[b]
 for ins in reversed(insall):inv(st,ins,mp[ins[0]])
 init=bytes(st)
 # verify forward
 cur=list(init)
 for ins in insall:apply(cur,ins,mp[ins[0]])
 assert bytes(cur[bus[k]] for k in range(nreg))==exp_term
 return init.hex()+'|'+','.join(map(str,perm))+'|'+','.join(map(str,masks))+'|'+','.join(map(str,bus))+'|'+','.join(f'{op}:{name}' for op,name in sorted(mp.items()))
````

### `scripts/palsolvers.py`

````python
import json,base64
src=open('generic_solve_chain.py').read()
cut=src.index('# ---------------- main chain ----------------')
ns={'__file__':'generic_solve_chain.py','__name__':'palsolve_defs'}
exec(compile(src[:cut],'solve_chain_defs','exec'),ns)
SOLVERS=ns['SOLVERS']
def call_solver(crypt, title=None):
 title=title or crypt.get('record')
 hdr=dict(crypt)
 files={}
 for o in crypt.get('observations',[]):
  nm=o['name']
  if nm in files: continue
  if 'json' in o: files[nm]=json.dumps(o['json']).encode()
  elif 'base64' in o: files[nm]=base64.b64decode(o['base64'])
 fn=SOLVERS.get(title)
 if fn is None: return None,None
 try: return fn(hdr,files),None
 except Exception as e: return None,repr(e)
````

### `scripts/pendulum.py`

````python
import json,numpy as np,collections,sys
sys.path.insert(0,'/tmp/ferrite'); import ferrite as F
r=json.load(open('/tmp/ferrite/records/29.raw')); d=r['cryptograms'][1]['observations'][0]['json']; imp=np.array(d['impulses'],dtype=np.int64); L=len(imp); print('L',L)
x0lo,x0hi=d['initial_x_bounds']; v0lo,v0hi=d['initial_v_bounds']; dlo,dhi=d['divisors']; ks=range(d['clock_shifts'][0],d['clock_shifts'][1]+1); gains=d['gain_options']; blo,bhi=d['bias_bounds']; vfl,vfh=d['final_velocity_bounds']; fp=d['final_position']; readings=d['readings']; corrupt=d['corrupt_count']
xs=np.arange(x0lo,x0hi+1,dtype=np.int64)[:,None,None]; vs=np.arange(v0lo,v0hi+1,dtype=np.int64)[None,:,None]; ds=np.arange(dlo,dhi+1,dtype=np.int64)[None,None,:]
x=np.broadcast_to(xs,(len(xs),len(vs[0]),len(ds[0]))).copy(); v=np.broadcast_to(vs,x.shape).copy(); shape=x.shape
for t in range(L):
 v = v + imp[t] - (x // ds)
 x = x + v
mask=(x==fp)&(v>=vfl)&(v<=vfh); idx=np.argwhere(mask); print('candidates',len(idx),'of',x.size)
if len(idx)>0:
 # simulate each candidate and evaluate readings
 found=[]
 for a,b,c in idx:
  x0=int(xs[a,0,0]); v0=int(vs[0,b,0]); div=int(ds[0,0,c]); X=x0; V=v0; pos=[]
  for t in range(L):
   V=V+int(imp[t])-(X//div); X=X+V; pos.append(X)
  assert X==fp
  # try k,gain,bias mode
  for k in ks:
   for gain in gains:
    vals=[]
    for rd in readings:
     phy=rd['tick']+k
     if not(0<=phy<L): vals.append(None); continue
     vals.append(rd['sensor']-gain*pos[phy])
    cnt=collections.Counter(vals)
    if None in cnt: del cnt[None]
    bias,c=cnt.most_common(1)[0]
    if c>=len(readings)-corrupt and blo<=bias<=bhi:
     good=sum(1 for rd,val in zip(readings,vals) if val==bias)
     if good==len(readings)-corrupt:
      bad=sorted(rd['tick'] for rd,val in zip(readings,vals) if val!=bias)
      found.append((x0,v0,div,int(v[a,b,c]),k,gain,bias,bad,X,V))
 print('found',len(found))
 for f in found[:5]: print(f)
 if len(found)==1:
  x0,v0,div,fv,k,gain,bias,bad,_,_=found[0]; ans=f'{x0},{v0},{div},{fv},{k},{gain},{bias}|'+','.join(map(str,bad)); print('ANS1',ans); open('/tmp/ferrite/r29c1.txt','w').write(ans)
  # save record29: case0 from auto? auto stopped before saving; get via palsolver
  import palsolvers; a0,err=palsolvers.call_solver(r['cryptograms'][0]); print('case0',a0[:80],err); ansd=F.load_answers(); ansd['29']=[a0,ans]; F.save_answers(ansd); raw=F.decrypt(30,'\n'.join([a0,ans])); open('/tmp/ferrite/records/30.raw','wb').write(raw); print('decrypted30',len(raw))
````

### `scripts/projective.py`

````python
import random
def solve_projective(d):
 p=d['p'];probes=d['probes'];target=d['target'];INF=p
 def eq_pair(x,y):
  u,v=(x,1) if x!=INF else (1,0)
  return [0,0,u,v] if y==INF else [u,v,(-y*u)%p,(-y*v)%p]
 def nullvec(rows):
  M=[[v%p for v in row] for row in rows];row=0;pivs=[]
  for col in range(4):
   piv=next((rr for rr in range(row,len(M)) if M[rr][col]%p),None)
   if piv is None:continue
   M[row],M[piv]=M[piv],M[row];iv=pow(M[row][col],-1,p);M[row]=[(v*iv)%p for v in M[row]]
   for rr in range(len(M)):
    if rr!=row and M[rr][col]%p:
     f=M[rr][col];M[rr]=[(a-f*b)%p for a,b in zip(M[rr],M[row])]
   pivs.append(col);row+=1
  if len(pivs)!=3:return None
  free=[c for c in range(4) if c not in pivs][0];vec=[0]*4;vec[free]=1
  for r,col in enumerate(pivs):vec[col]=(-M[r][free])%p
  return vec
 def apply(co,x):
  a,b,c0,d0=co;u,v=(x,1) if x!=INF else (1,0);w0=(a*u+b*v)%p;w1=(c0*u+d0*v)%p
  return INF if w1==0 else w0*pow(w1,-1,p)%p
 random.seed(1);sol=None;bad=d.get('faults',9)
 for tr in range(3000):
  sel=random.sample(probes,3);vec=nullvec([eq_pair(x,y) for x,y in sel])
  if vec is None:continue
  if (vec[0]*vec[3]-vec[1]*vec[2])%p==0:continue
  if sum(apply(vec,x)==y for x,y in probes)==len(probes)-bad: sol=vec;break
 assert sol
 a,b,c0,d0=sol;det=(a*d0-b*c0)%p;inv=pow(det,-1,p);invco=[d0*inv%p,(-b)*inv%p,(-c0)*inv%p,a*inv%p]
 msg=bytes(apply(invco,y)%256 for y in target); return msg
````

### `scripts/quiet.py`

````python
import base64,struct,zlib,collections
def solve_quiet(obs):
 def load(nm):
  b=base64.b64decode(obs[nm]['base64']); return list(struct.unpack('<'+'h'*(len(b)//2),b))
 cap=load('capture.i16'); pil=load('pilot.i16'); rec=obs['receiver.json']['json']; codes=rec['chip_candidates']; sync=rec['sync']; lo,hi=rec['start_interval']; payload_bytes=rec['payload_bytes']
 # pilot timing
 runs=[];cur=pil[0];n=1
 for x in pil[1:]:
  if x==cur:n+=1
  else:runs.append(n);cur=x;n=1
 runs.append(n)
 B=collections.Counter(runs).most_common(1)[0][0]; extra=[i for i,r in enumerate(runs) if r>B]; per=extra[1]-extra[0] if len(extra)>=2 else 0
 print('pilot B',B,'period',per)
 # search sync peaks
 nch=len(sync)*31; j=range(nch); best=[]
 for S in range(lo,min(hi,len(cap)- 2000)+1):
  vals=[]
  ok=True
  for cj in range(nch):
   L=B+(1 if cj%per==per-1 else 0) if per else B
   idx=S+cj*B+(cj//per if per else 0)+B//2
   if idx>=len(cap):ok=False;break
   vals.append(cap[idx])
  if not ok:continue
  for ci,code in enumerate(codes):
   sc=0
   for bit,bch in enumerate(sync):
    sign=1 if bch=='1' else -1
    for c in range(31): sc+=vals[bit*31+c]*code[c]*sign
   best.append((abs(sc),sc,S,ci))
 best.sort(reverse=True)
 bits_total=16+payload_bytes*2*7
 nchips=bits_total*31
 starts=[];lens=[];off=0
 for cj in range(nchips):
  starts.append(off); L=(B+(1 if (per and cj%per==per-1) else 0)); lens.append(L); off+=L
 def hamming_decode(bits):
  b=[0]+bits[:]; s1=b[1]^b[3]^b[5]^b[7];s2=b[2]^b[3]^b[6]^b[7];s4=b[4]^b[5]^b[6]^b[7];syn=s1+2*s2+4*s4
  if syn:b[syn]^=1
  return (b[3]<<3)|(b[5]<<2)|(b[6]<<1)|b[7]
 seen=set()
 for abssc,sc,S,ci in best[:80]:
  if (S,ci) in seen:continue
  seen.add((S,ci)); code=codes[ci]
  # ensure frame fits capture
  if S+off>len(cap):continue
  corrs=[]
  for bit in range(bits_total):
   co=0
   for cj in range(31):
    jj=bit*31+cj; idx=S+starts[jj]; L=lens[jj]; val=sum(cap[idx:idx+L]); co+=val*code[cj]
   corrs.append(co)
  sym=[1 if ch=='1' else -1 for ch in sync]
  pol=1 if sum(corrs[i]*sym[i] for i in range(16))>=0 else -1
  if sum((1 if pol*corrs[i]>0 else -1)!=sym[i] for i in range(16))>1: continue
  pbits=[1 if pol*x>0 else 0 for x in corrs[16:]]
  nib=[]
  for cw in range(payload_bytes*2):
   cb=[pbits[pos*(payload_bytes*2)+cw] for pos in range(7)]; nib.append(hamming_decode(cb))
  by=bytes((nib[2*i]<<4)|nib[2*i+1] for i in range(payload_bytes)); crc=int.from_bytes(by[-4:],'big'); calc=zlib.crc32(by[:-4])&0xffffffff
  if crc==calc:
   print('FOUND start',S,'code',ci,'pol',pol,'B',B,'per',per)
   return by[:-4].decode()
 raise Exception('quiet fail')
````

### `scripts/solve_morgue.py`

````python
import json,base64,collections,itertools,zlib,random
def solve_rack(card,shards):
 P=card['field']; deg=card['degree']; C=card['value_columns']; groups=collections.defaultdict(list)
 for o in shards:
  b=base64.b64decode(o['base64']); tag=b[:card['classification_tag_bytes']].decode(); x=b[card['classification_tag_bytes']]; vals=[int.from_bytes(b[card['classification_tag_bytes']+1+2*i:card['classification_tag_bytes']+3+2*i],'big')%P for i in range(C)]; sid=o['name'].split('/')[-1].rsplit('.',1)[0]; groups[tag].append((sid,x,vals))
 def fit(xs,ys):
  A=[[pow(x,k,P) for k in range(deg+1)]+[y%P] for x,y in zip(xs,ys)]
  for col in range(deg+1):
   piv=next((r for r in range(col,len(A)) if A[r][col]%P),None)
   if piv is None:return None
   A[col],A[piv]=A[piv],A[col];iv=pow(A[col][col],-1,P);A[col]=[(v*iv)%P for v in A[col]]
   for r in range(len(A)):
    if r!=col and A[r][col]%P:
     f=A[r][col];A[r]=[(u-f*v)%P for u,v in zip(A[r],A[col])]
  return [A[i][-1] for i in range(deg+1)]
 allbad=set(); allbytes=b''
 for tag,shards in sorted(groups.items()):
  xs=[x for _,x,_ in shards]; sids=[sid for sid,_,_ in shards]; bads=None
  for c in range(C):
   ys=[v[c] for _,_,v in shards]; cands=[]
   for ii,jj in itertools.combinations(range(len(shards)),2):
    keep=[k for k in range(len(shards)) if k not in (ii,jj)]
    co=fit([xs[k] for k in keep[:deg+1]],[ys[k] for k in keep[:deg+1]])
    if co is None:continue
    if all(sum(co[d]*pow(xs[k],d,P) for d in range(deg+1))%P==ys[k] for k in keep): cands.append((ii,jj))
   assert len(cands)==1,(tag,c,cands)
   bads=cands[0]
  allbad.update(sids[b] for b in bads)
  cols=[]
  for c in range(C):
   ys=[v[c] for _,_,v in shards]; keep=[k for k in range(len(shards)) if k not in bads]; co=fit([xs[k] for k in keep[:deg+1]],[ys[k] for k in keep[:deg+1]]); assert all(sum(co[d]*pow(xs[k],d,P) for d in range(deg+1))%P==ys[k] for k in keep); cols.append(co)
  raw=bytes(cols[c][d] for d in range(deg+1) for c in range(C)); allbytes+=raw
 # parse fixed chunk size? detect chunk size from total/groups
 # In previous rack each group raw len160 chunk; frame chunks fixed len = len(raw) per group
 chunks={}; clen=len(allbytes)//len(groups)
 for pos in range(0,len(allbytes),clen):
  b=allbytes[pos:pos+clen]; ix=b[0]; ln=b[1]; txt=b[2:2+ln].decode('ascii'); crc=int.from_bytes(b[2+ln:6+ln],'big'); assert crc==zlib.crc32(b[:2+ln])&0xffffffff; chunks[ix]=txt
 ans=''.join(chunks[i] for i in sorted(chunks))+'|'+','.join(sorted(allbad))
 return ans,allbytes,chunks,allbad
````

### `scripts/solve_qap.py`

````python
import json
from ortools.sat.python import cp_model
def solve_placement(d):
 N=len(d['sites']); pl=d['placement']; D=d['distance']; I=d['interaction']; m=cp_model.CpModel(); x=[m.NewIntVar(0,N-1,f'x{i}') for i in range(N)]; m.AddAllDifferent(x); terms=[]
 for i in range(N):
  allowed=[(s,v) for s,v in enumerate(pl[i]) if v is not None]; cv=m.NewIntVar(min(v for s,v in allowed),max(v for s,v in allowed),f'cf{i}'); m.AddAllowedAssignments([x[i],cv],allowed); terms.append(cv)
 for i in range(N):
  for j in range(i+1,N):
   pairs=[(s,t,I[i][j]*D[s][t]) for s in range(N) for t in range(N) if s!=t]; vals=[v for s,t,v in pairs]; cv=m.NewIntVar(min(vals),max(vals),f'ci{i}_{j}'); m.AddAllowedAssignments([x[i],x[j],cv],pairs); terms.append(cv)
 m.Minimize(sum(terms)); solver=cp_model.CpSolver(); solver.parameters.num_search_workers=8; solver.parameters.max_time_in_seconds=30; res=solver.Solve(m); assert res in (cp_model.OPTIMAL,cp_model.FEASIBLE),solver.StatusName(res)
 ass=[solver.Value(v) for v in x]; cost=sum(pl[i][ass[i]] for i in range(N))+sum(I[i][j]*D[ass[i]][ass[j]] for i in range(N) for j in range(i+1,N)); return ','.join(map(str,ass))+'|'+str(cost)
````

The following complete puzzle-bank definitions are the generic `SOLVERS` functions used by `palsolvers.py`. The Palimpsest archive-loading preamble has been removed; only the reusable solver functions and helpers are included, so this section has no dependency on any other challenge.

### `generic_solve_chain.py`

````python
import struct, zlib, collections, hashlib, json, itertools, base64, sys
import os as _os

def get_seq_ct(seq):
    return b''.join(parts[seq][p] for p in range(len(parts[seq])))

def decrypt_seq(seq, prev):
    ct = get_seq_ct(seq)
    ks = hashlib.shake_256(b"PI" + struct.pack(">I", seq) + prev.encode()).digest(len(ct))
    pt = bytes(a ^ b for a, b in zip(ct, ks))
    return zlib.decompress(pt)

def parse_plr4(out):
    if out[:4] != b'PLR4':
        raise ValueError('bad magic')
    pos = 4
    blocks = []
    while pos < len(out):
        hlen, fc = struct.unpack('>II', out[pos:pos+8]); pos += 8
        hdr = json.loads(out[pos:pos+hlen]); pos += hlen
        files = {}
        for k in range(fc):
            nlen, size = struct.unpack('>HI', out[pos:pos+6]); pos += 6
            name = out[pos:pos+nlen].decode(); pos += nlen
            files[name] = out[pos:pos+size]; pos += size
        blocks.append((hdr, files))
    assert pos == len(out)
    return blocks

def sha_str(s):
    return hashlib.sha256(s.encode()).hexdigest()

# ---------------- solvers ----------------
def solve_trajectory(hdr, files):
    obj = json.loads(files['tracks.json'])
    frames = obj['frames']
    x0, y0 = obj['anchored_position']
    vmin, vmax = obj['velocity_bounds']
    amin, amax = obj['acceleration_bounds']
    ticks = [f['tick'] for f in frames]
    pts = [set(map(tuple, f['points'])) for f in frames]
    # brute force (with order checks)
    for vx in range(vmin, vmax+1):
        for vy in range(vmin, vmax+1):
            for ax in range(amin, amax+1):
                for ay in range(amin, amax+1):
                    coords = []
                    ok = True
                    for t, pset in zip(ticks, pts):
                        x = x0 + vx*t + ax*t*(t-1)//2
                        y = y0 + vy*t + ay*t*(t-1)//2
                        if (x, y) not in pset:
                            ok = False; break
                        coords.append((x, y))
                    if ok:
                        ans = f"{x0},{y0},{vx},{vy},{ax},{ay}|" + ';'.join(f"{x},{y}" for x,y in coords)
                        return ans
    raise RuntimeError('no trajectory solution')

def solve_column_cipher(hdr, files):
    obs = json.loads(files['observations.json'])
    alpha = obs['alphabet']; probes = obs['probes']; target = obs['target']
    length = obs.get('length', len(target)); want = obs.get('answer_sha256')
    def solve_orient(pairs):
        sols = []
        for perm in itertools.permutations(range(7)):
            S = {}; inv = {}; ok = True
            for P, C in pairs:
                for b in range(len(P)//7):
                    pb = P[b*7:(b+1)*7]; cb = C[b*7:(b+1)*7]
                    for j in range(7):
                        p = pb[perm[j]]; c = cb[j]
                        if p in S and S[p] != c: ok=False; break
                        if c in inv and inv[c] != p: ok=False; break
                        S[p]=c; inv[c]=p
                    if not ok: break
                if not ok: break
            if ok:
                # require full bijection
                if len(S)==len(alpha) and len(set(S.values()))==len(alpha):
                    sols.append((perm,S,inv))
        return sols
    candidates = []
    for orient, pairs in [(1, [(a,b) for a,b in probes]), (2, [(b,a) for a,b in probes])]:
        for perm, S, inv in solve_orient(pairs):
            def dec(C):
                res=''
                for b in range(len(C)//7):
                    cb=C[b*7:(b+1)*7]; pb=['?']*7
                    for j in range(7): pb[perm[j]]=inv[cb[j]]
                    res+=''.join(pb)
                return res
            def enc(P):
                res=''
                for b in range(len(P)//7):
                    pb=P[b*7:(b+1)*7]
                    res+=''.join(S[pb[perm[j]]] for j in range(7))
                return res
            T = dec(target)
            candidates.append(T)
            candidates.append(T[:length])
            candidates.append(enc(target))
            candidates.append(enc(target)[:length])
            # also trims of trailing A's
            candidates.append(T.rstrip('A'))
    if want:
        for c in candidates:
            if sha_str(c) == want:
                return c
    # fallback: if unique candidate trimmed
    for c in candidates:
        if len(c)==length:
            return c
    return candidates[0]

def solve_state_bus(hdr, files):
    obj = json.loads(files['observations.json'])
    probes = obj['probes']; target = obj['target']; want = obj.get('answer_sha256')
    outmap = {}; trans = {}
    for st, inp, out, nxt in probes:
        outmap.setdefault(st, {})[inp] = out
        trans[(st, inp)] = nxt
    st = 0; ins = []
    for out in target:
        inv = {v:k for k,v in outmap[st].items()}
        inp = inv[out]
        ins.append(inp)
        st = trans[(st, inp)]
    ans = ''.join(str(x) for x in ins)
    if want and sha_str(ans) != want:
        raise RuntimeError('state bus sha mismatch')
    return ans

def solve_serpentine(hdr, files):
    obj = json.loads(files['observations.json'])
    width = obj['width']; rows = obj['rows']; indices = obj['indices']
    alpha = obj['alphabet']; want = obj.get('answer_sha256')
    # spec says row mask XOR 17; infer by trying stored mask xor constants
    H = len(rows)
    # try maskxor 17 and pixel xor mask (standard)
    grid = [[None]*width for _ in range(H)]
    for y, pix, mask in rows:
        true_mask = mask ^ 17
        p = [x ^ true_mask for x in pix]
        if y % 2 == 1:
            p = p[::-1]
        grid[y] = p
    flat = [grid[y][x] for y in range(H) for x in range(width)]
    picked = [flat[i] for i in indices]
    ans = ''.join(alpha[v] for v in picked)
    if want and sha_str(ans) != want:
        raise RuntimeError('serpentine sha mismatch')
    return ans

def solve_balanced_severance(hdr, files):
    obj = json.loads(files['partition.json'])
    V = obj['vertices']; L = obj['left_size']; edges = obj['edges']; quotas = obj['quotas']
    # vertex 0 must be on left
    qmasks = [(sum(1 << v for v in q['vertices']), q['left_count']) for q in quotas]
    best = None; bestcost = None
    for comb in itertools.combinations(range(1, V), L-1):
        lm = 1 | sum(1 << v for v in comb)
        ok = True
        for m, c in qmasks:
            if (lm & m).bit_count() != c:
                ok = False; break
        if not ok:
            continue
        cost = sum(w for a, b, w in edges if ((lm >> a) & 1) != ((lm >> b) & 1))
        cand = (0,) + comb
        if best is None or cost < bestcost or (cost == bestcost and cand < best):
            bestcost = cost; best = cand
    ans = f"{bestcost}|" + ','.join(map(str, best))
    return ans

def solve_sealed_cargo(hdr, files):
    obj = json.loads(files['cargo.json'])
    weights = obj['weights']; cap = obj['capacity']
    inc = set(tuple(sorted(e)) for e in obj['incompatibilities'])
    N = len(weights); FULL = (1 << N) - 1
    feas = [False] * (1 << N)
    for m in range(1, 1 << N):
        inds = [i for i in range(N) if (m >> i) & 1]
        if sum(weights[i] for i in inds) <= cap:
            good = True
            for a in range(len(inds)):
                for b in range(a+1, len(inds)):
                    if (inds[a], inds[b]) in inc:
                        good = False; break
                if not good: break
            if good: feas[m] = True
    from functools import lru_cache
    @lru_cache(None)
    def dp(mask):
        if mask == 0: return 0
        low = mask & -mask
        rest = mask ^ low
        bestv = 10**9
        sub = rest
        while True:
            bm = sub | low
            if feas[bm]:
                v = 1 + dp(mask ^ bm)
                if v < bestv: bestv = v
            if sub == 0: break
            sub = (sub - 1) & rest
        return bestv
    k = dp(FULL)
    bins = []
    for m in range(1, 1 << N):
        if feas[m]:
            tup = tuple(i for i in range(N) if (m >> i) & 1)
            bins.append((tup, m))
    bins.sort()
    def dfs(rem, left, min_idx):
        if rem == 0:
            return [] if left == 0 else None
        if left == 0 or dp(rem) > left:
            return None
        for idx in range(min_idx, len(bins)):
            tup, m = bins[idx]
            if (m & rem) == m and dp(rem ^ m) == left - 1:
                r = dfs(rem ^ m, left - 1, idx)
                if r is not None:
                    return [tup] + r
        return None
    sol = dfs(FULL, k, 0)
    ans = str(k) + "|" + ";".join(','.join(map(str, t)) for t in sol)
    return ans

def solve_stripe_morgue(hdr, files):
    rack = json.loads(files['rack-card.json'])
    P = rack['field']; degree = rack['degree']; tag_len = rack['classification_tag_bytes']
    cols = rack['value_columns']; corrupt_per_group = rack['corrupt_per_group']
    shards = {}
    for name, c in files.items():
        if not name.startswith('shards/'):
            continue
        sid = name.split('/')[1].rsplit('.', 1)[0]
        tag = c[:tag_len].decode(); coord = c[tag_len]
        vals = list(struct.unpack('>' + 'H' * cols, c[tag_len+1:tag_len+1+2*cols]))
        shards[sid] = (tag, coord, vals)
    by = collections.defaultdict(list)
    for sid, (tag, coord, vals) in shards.items():
        by[tag].append((sid, coord, vals))
    def inv(a): return pow(a % P, P - 2, P)
    def poly_mul(a, b):
        r = [0] * (len(a) + len(b) - 1)
        for i, ai in enumerate(a):
            for j, bj in enumerate(b):
                r[i+j] = (r[i+j] + ai*bj) % P
        return r
    def poly_add(a, b):
        n = max(len(a), len(b))
        return [((a[i] if i < len(a) else 0) + (b[i] if i < len(b) else 0)) % P for i in range(n)]
    def poly_scale(a, s): return [(x*s) % P for x in a]
    def interpolate(xs, ys):
        n = len(xs); res = [0]
        for i in range(n):
            basis = [1]; denom = 1
            for j in range(n):
                if j == i: continue
                basis = poly_mul(basis, [(-xs[j]) % P, 1])
                denom = denom * (xs[i] - xs[j]) % P
            res = poly_add(res, poly_scale(basis, ys[i] * inv(denom) % P))
        return res
    def eval_poly(coef, x):
        r = 0
        for c in reversed(coef): r = (r*x + c) % P
        return r
    corrupt_all = []; chunks = {}
    for tag, lst in sorted(by.items()):
        nsh = len(lst)
        found = []
        for pair in itertools.combinations(range(nsh), corrupt_per_group):
            bad = set(pair)
            good = [lst[i] for i in range(nsh) if i not in bad]
            if len(good) < degree + 2:
                continue
            base = good[:degree+1]; check = good[degree+1:]
            ok = True
            for col in range(cols):
                coef = interpolate([g[1] for g in base], [g[2][col] for g in base])
                if any(eval_poly(coef, g[1]) != g[2][col] for g in check):
                    ok = False; break
            if ok:
                found.append(pair)
        if len(found) != 1:
            raise RuntimeError(f'stripe group {tag}: expected 1 corrupt set, got {len(found)}')
        pair = found[0]
        corrupt_all += [lst[pair[0]][0], lst[pair[1]][0]]
        bad = set(pair)
        good = [lst[i] for i in range(nsh) if i not in bad]
        base = good[:degree+1]
        frame = bytearray()
        for deg in range(degree+1):
            for col in range(cols):
                coef = interpolate([g[1] for g in base], [g[2][col] for g in base])
                coef = coef + [0] * (degree + 1 - len(coef))
                v = coef[deg]
                frame.append(v % 256)
        idx = frame[0]; length = frame[1]
        chars = frame[2:2+length]
        crc = struct.unpack('>I', frame[2+length:6+length])[0]
        calc = zlib.crc32(frame[:2+length]) & 0xffffffff
        if crc != calc:
            raise RuntimeError(f'stripe frame crc mismatch tag {tag}')
        chunks[idx] = chars.decode()
    text = ''.join(chunks[i] for i in sorted(chunks))
    ans = text + '|' + ','.join(sorted(corrupt_all))
    return ans

def solve_sable_grammar(hdr, files):
    corpus = json.loads(files['parallel-corpus.json'])
    exs = corpus['examples']; queries = corpus['queries']
    parsed_ex = []
    for e in exs:
        parsed_ex.append((e['utterance'].split(), e['gloss']))
    tenses = sorted({g[5] for _, g in parsed_ex if g[5] != '?'})
    # Determine tense suffix length L and verb position per tense
    chosen = None
    for L in range(4, 0, -1):
        vpos = {}; tsuf = {}; ok = True
        for t in tenses:
            exs_t = [(w, g) for w, g in parsed_ex if g[5] == t]
            cand = []
            for i in range(3):
                ss = {w[i][-L:] for w, g in exs_t}
                if len(ss) == 1:
                    cand.append((i, next(iter(ss))))
            if len(cand) != 1:
                ok = False; break
            vpos[t] = cand[0][0]; tsuf[t] = cand[0][1]
        if not ok or len(set(tsuf.values())) != len(tsuf):
            continue
        # check verb stems consistent across tenses for known verb glosses
        verb_stems = collections.defaultdict(set)
        for w, g in parsed_ex:
            t = g[5]; v = g[2]
            if t == '?' or v == '?':
                continue
            verb_stems[v].add(w[vpos[t]][:-L])
        if all(len(s) == 1 for s in verb_stems.values()):
            chosen = (L, vpos, tsuf)
            break
    if chosen is None:
        raise RuntimeError('sable: could not infer tense suffix')
    tlen, vpos, tsuf = chosen
    # Try role assignments for each tense (subject position among the two non-verb spots)
    role_choices = {}
    for t in tenses:
        others = [i for i in range(3) if i != vpos[t]]
        role_choices[t] = [(others[0], others[1]), (others[1], others[0])]  # (Spos,Opos)
    valid_scheme = None
    for combo in itertools.product(*[ [0,1] for _ in tenses ]):
        assign = {}
        for t, c in zip(tenses, combo):
            assign[t] = role_choices[t][c]
        # collect role words (even gloss '?'; role is determined by tense order)
        s_words = []; o_words = []
        for w, g in parsed_ex:
            t = g[5]
            if t not in assign: continue
            sp, op = assign[t]
            s_words.append((w[sp], g)); o_words.append((w[op], g))
        # LCP prefixes
        def lcp(ws):
            pre = ws[0]
            for x in ws[1:]:
                i = 0
                while i < min(len(pre), len(x)) and pre[i] == x[i]:
                    i += 1
                pre = pre[:i]
            return pre
        spref = lcp([w for w, g in s_words]); opref = lcp([w for w, g in o_words])
        if not spref or not opref or spref == opref:
            continue
        if any(len(w) <= len(spref) + 1 for w, g in s_words) or any(len(w) <= len(opref) + 1 for w, g in o_words):
            continue
        # choose number suffix length: largest L such that suffix depends only on number, same map for S/O
        num_suf = None
        for Ln in range(4, 0, -1):
            ok = True; maps = {}
            for role, words, pref in [('S', s_words, spref), ('O', o_words, opref)]:
                m = {}
                for w, g in words:
                    if role == 'S':
                        if g[1] == '?': continue
                        num = g[1]
                    else:
                        if g[4] == '?': continue
                        num = g[4]
                    suf = w[-Ln:]
                    if num in m and m[num] != suf:
                        ok = False; break
                    m[num] = suf
                if not ok or len(m) < 2 or len(set(m.values())) != len(m):
                    ok = False; break
                maps[role] = m
            if ok and maps['S'] == maps['O']:
                num_suf = maps['S']; num_len = Ln; break
        if num_suf is None:
            continue
        # validate stems consistent per (lexeme, number) between roles
        stemmap = {}
        stems_ok = True
        for role, words, pref in [('S', s_words, spref), ('O', o_words, opref)]:
            for w, g in words:
                if role == 'S':
                    lex = g[0]; num = g[1]
                else:
                    lex = g[3]; num = g[4]
                if lex == '?' or num == '?': continue
                suf = w[-num_len:]
                if num_suf.get(num) != suf:
                    stems_ok = False; break
                stem = w[len(pref):-num_len]
                key = (stem, num)
                if key in stemmap and stemmap[key] != lex:
                    stems_ok = False; break
                stemmap[key] = lex
            if not stems_ok: break
        if not stems_ok:
            continue
        valid_scheme = (assign, spref, opref, num_suf, num_len, stemmap)
        break
    if valid_scheme is None:
        raise RuntimeError('sable: could not infer role scheme')
    assign, spref, opref, num_suf, num_len, stemmap = valid_scheme
    # Build full noun and verb maps
    noun_map = {}
    verb_map = {}
    inv_num_suf = {v: k for k, v in num_suf.items()}
    for w, g in parsed_ex:
        t = g[5]
        if t == '?':
            continue
        sp, op = assign[t]
        vp = vpos[t]
        # subject
        if g[0] != '?' and g[1] != '?':
            sw = w[sp]
            snum = g[1]; ssfx = sw[-num_len:]
            if inv_num_suf.get(ssfx) == snum:
                stem = sw[len(spref):-num_len]
                noun_map[(stem, snum)] = g[0]
        # object
        if g[3] != '?' and g[4] != '?':
            ow = w[op]
            onum = g[4]; osfx = ow[-num_len:]
            if inv_num_suf.get(osfx) == onum:
                stem = ow[len(opref):-num_len]
                noun_map[(stem, onum)] = g[3]
        # verb
        if g[2] != '?':
            vw = w[vp]
            stem = vw[:-tlen]
            verb_map[stem] = g[2]
    # Parse queries
    glosses = []
    for q in queries:
        ws = q.split()
        # find verb by ending with one of tsuf values
        vmedia = [(t, i) for t, suf in tsuf.items() for i, w in enumerate(ws) if w.endswith(suf)]
        # require exactly one distinct (tense,pos) consistent; use the one whose word length>suffix
        if len(vmedia) != 1:
            # fallback: try assigning positions via suffix lengths
            raise RuntimeError(f'sable query ambiguity: {q} {vmedia}')
        tense, vp = vmedia[0]
        sp, op = assign[tense]
        sw = ws[sp]; ow = ws[op]; vw = ws[vp]
        # subject
        ssfx = sw[-num_len:]
        snum = inv_num_suf[ssfx]
        sstem = sw[len(spref):-num_len]
        slex = noun_map[(sstem, snum)]
        osfx = ow[-num_len:]
        onum = inv_num_suf[osfx]
        ostem = ow[len(opref):-num_len]
        olex = noun_map[(ostem, onum)]
        vstem = vw[:-tlen]
        vlex = verb_map[vstem]
        glosses.append([slex, snum, vlex, olex, onum, tense])
    ans = '|'.join('-'.join(g) for g in glosses)
    return ans

def solve_latent_channel(hdr, files):
    obj = json.loads(files['automaton.json'])
    states = obj['states']; trans = obj['transition_cost']; emit = obj['emission_cost']
    start = obj['start']; terminal = obj['terminal']; obs = obj['observations']
    n = len(states); INF = 10**18
    cost = [INF]*n; path = [None]*n
    o0 = obs[0]
    for j in range(n):
        cost[j] = trans[start][j] + emit[j][o0]
        path[j] = states[j]
    for t in range(1, len(obs)):
        nc = [INF]*n; np = [None]*n; o = obs[t]
        for j in range(n):
            best_c = INF; best_p = None
            for i in range(n):
                c = cost[i] + trans[i][j] + emit[j][o]
                p = path[i] + states[j]
                if c < best_c or (c == best_c and (best_p is None or p < best_p)):
                    best_c = c; best_p = p
            nc[j] = best_c; np[j] = best_p
        cost, path = nc, np
    return f"{cost[terminal]}|{path[terminal]}"

def solve_fractional_press(hdr, files):
    from fractions import Fraction
    obj = json.loads(files['press.json'])
    alpha = obj['alphabet']; weights = obj['weights']; length = obj['length']
    tag = int(obj['tag_hex'], 16); power = obj['denominator_power']; want = obj.get('crc32')
    W = sum(weights)
    T = Fraction(tag, 1 << power)
    L = Fraction(0); U = Fraction(1)
    cum = [0]
    for w in weights: cum.append(cum[-1] + w)
    out = []
    for _ in range(length):
        D = U - L
        for i in range(len(alpha)):
            lo = L + D * cum[i] / W
            hi = L + D * cum[i+1] / W
            if lo <= T < hi:
                out.append(alpha[i]); L, U = lo, hi
                break
        else:
            raise RuntimeError('fractional press: no symbol')
    ans = ''.join(out)
    if want is not None and (zlib.crc32(ans.encode()) & 0xffffffff) != want:
        raise RuntimeError('fractional press crc mismatch')
    return ans

def solve_glass_orchard(hdr, files):
    import numpy as np
    card = json.loads(files['plate-card.json'])
    cols = [tuple(c) for c in card['fiducial_bgr']]
    combined = card['combined_crc32']
    W = H = 128
    def load_bgr(name):
        b = files[name]
        return np.frombuffer(b, dtype=np.uint8, offset=54, count=W*H*3).reshape(H, W, 3)
    def triads_for(p):
        ref = load_bgr(f'plate-{p}-reference.bmp')
        poss = []
        for c in cols:
            mask = np.all(ref == np.array(c, dtype=np.uint8), axis=2)
            ys, xs = np.where(mask)
            poss.append(list(zip(xs.tolist(), ys.tolist())))
        triads = []
        for p00 in poss[0]:
            for p10 in poss[1]:
                ex = (p10[0]-p00[0], p10[1]-p00[1])
                if not ((ex[0] == 0) ^ (ex[1] == 0)): continue
                k = abs(ex[0]) + abs(ex[1])
                if k == 0: continue
                for p01 in poss[2]:
                    ey = (p01[0]-p00[0], p01[1]-p00[1])
                    if not ((ey[0] == 0) ^ (ey[1] == 0)): continue
                    if abs(ey[0]) + abs(ey[1]) != k: continue
                    if ex[0]*ey[0] + ex[1]*ey[1] != 0: continue
                    ok = True
                    for y in range(0, 16):
                        for x in range(0, 16):
                            px = p00[0] + x*ex[0] + y*ey[0]
                            py = p00[1] + x*ex[1] + y*ey[1]
                            if not (0 <= px < W and 0 <= py < H):
                                ok = False; break
                        if not ok: break
                    if ok: triads.append((p00, ex, ey))
        return triads
    def bits_to_bytes(bits):
        bs = bytearray()
        for i in range(0, len(bits)//8*8, 8):
            v = 0
            for b in bits[i:i+8]: v = (v << 1) | b
            bs.append(v)
        return bytes(bs)
    def parse_frame(by):
        if len(by) < 26: return None
        fr = by[:26]
        part = fr[0]; length = fr[1]; msg = fr[2:22]
        crc = struct.unpack('>I', fr[22:26])[0]
        if part in (0, 1, 2) and length == 20 and (zlib.crc32(fr[:22]) & 0xffffffff) == crc and all(32 <= b < 127 for b in msg):
            return part, msg
        return None
    frames = []
    for p in range(4):
        ref = load_bgr(f'plate-{p}-reference.bmp'); exp = load_bgr(f'plate-{p}-exposed.bmp')
        for ti, (p00, ex, ey) in enumerate(triads_for(p)):
            for c in range(3):
                for order in ('yx', 'xy'):
                    coords = ([(x, y) for y in range(1, 16) for x in range(1, 16)] if order == 'yx'
                              else [(x, y) for x in range(1, 16) for y in range(1, 16)])
                    bits = []
                    for (x, y) in coords:
                        px = p00[0] + x*ex[0] + y*ey[0]
                        py = p00[1] + x*ex[1] + y*ey[1]
                        ch = (x + 2*y + c) % 3
                        bits.append((int(exp[py, px, ch]) ^ int(ref[py, px, ch])) & 1)
                    for off in (0, len(bits) - 208):
                        if off < 0: continue
                        by = bits_to_bytes(bits[off:off+208])
                        pf = parse_frame(by)
                        if pf:
                            frames.append((pf[0], pf[1]))
    by_part = collections.defaultdict(list)
    for part, msg in frames:
        by_part[part].append(msg)
    for m0 in by_part[0]:
        for m1 in by_part[1]:
            for m2 in by_part[2]:
                s = m0 + m1 + m2
                if (zlib.crc32(s) & 0xffffffff) == combined:
                    return s.decode()
    raise RuntimeError('glass orchard: no matching combined crc')

def solve_broken_telegraph(hdr, files):
    obj = json.loads(files['telegraph.json'])
    partial = obj['partial_lengths']; multiset = obj['erased_length_multiset']
    Tbits = obj['transmitted_bits']; windows = obj['burst_windows']
    burst_lengths = obj['burst_lengths']; plen = obj['plaintext_length']; want_crc = obj['crc32']
    N = len(Tbits)
    lane_sizes = [len([p for p in range(N) if p % 4 == j]) for j in range(4)]
    lane_starts = []; s = 0
    for sz in lane_sizes:
        lane_starts.append(s); s += sz
    t_to_r = [None] * N
    for j in range(4):
        st = lane_starts[j]
        for k in range(lane_sizes[j]):
            t_to_r[st + k] = 4 * k + j
    Tarr = [1 if c == '1' else 0 for c in Tbits]
    Rbase = [0] * N
    for p in range(N):
        Rbase[t_to_r[p]] = Tarr[p]
    win_options = []
    for (a, b) in windows:
        opts = []
        for L in burst_lengths:
            for st in range(a, b - L + 1):
                raw_idx = [t_to_r[st + i] for i in range(L)]
                opts.append((st, L, raw_idx))
        win_options.append(opts)
    nulls = [k for k, v in partial.items() if v is None]
    for perm in itertools.permutations(multiset):
        lengths = dict(partial)
        for ch, L in zip(nulls, perm):
            lengths[ch] = L
        items = sorted(lengths.items(), key=lambda kv: (kv[1], ord(kv[0])))
        codes = {}; code = 0; prev_len = items[0][1]
        for i, (ch, L) in enumerate(items):
            if i == 0:
                code = 0
            else:
                code = (code + 1) << (L - prev_len)
            codes[ch] = code
            prev_len = L
        left = [-1]; right = [-1]; leaf = [None]
        for ch, L in items:
            c = codes[ch]; node = 0
            for bitpos in range(L - 1, -1, -1):
                b = (c >> bitpos) & 1
                if b == 0:
                    if left[node] == -1:
                        left[node] = len(left); left.append(-1); right.append(-1); leaf.append(None)
                    node = left[node]
                else:
                    if right[node] == -1:
                        right[node] = len(left); left.append(-1); right.append(-1); leaf.append(None)
                    node = right[node]
            leaf[node] = ch
        def decode(R):
            node = 0; out = []
            for b in R:
                node = left[node] if b == 0 else right[node]
                if node == -1: return None
                if leaf[node] is not None:
                    out.append(leaf[node]); node = 0
                    if len(out) > plen: return None
            if node != 0 or len(out) != plen:
                return None
            return ''.join(out)
        for st0, L0, raw0 in win_options[0]:
            for st1, L1, raw1 in win_options[1]:
                R = Rbase.copy()
                for r in raw0: R[r] ^= 1
                for r in raw1: R[r] ^= 1
                msg = decode(R)
                if msg is not None and (zlib.crc32(msg.encode()) & 0xffffffff) == want_crc:
                    missing = sorted(nulls)
                    return msg + '|' + f"{st0}:{L0},{st1}:{L1}" + '|' + ','.join(f"{ch}:{lengths[ch]}" for ch in missing)
    raise RuntimeError('broken telegraph: no solution')

def solve_transposed_bitplanes(hdr, files):
    card = json.loads(files['card.json'])
    samples = card['samples']; size = card['size']; want_sha = card['archive_sha256']
    planes = []
    for p in range(8):
        b = files[f'planes/{p}.rle']; pos = 0; bits = []
        while pos < len(b):
            bit = b[pos]; cnt = struct.unpack('<I', b[pos+1:pos+5])[0]; pos += 5
            bits.extend([bit] * cnt)
        if len(bits) != size:
            raise RuntimeError('bitplane length mismatch')
        planes.append(bits)
    perm = []; mask = []
    for j in range(8):
        best = None
        for i in range(8):
            agree = sum(1 for a, b in samples if (((b >> j) & 1) ^ ((a >> i) & 1)) == 0)
            inv = len(samples) - agree
            score = max(agree, inv); mbit = 0 if agree >= inv else 1
            if best is None or score > best[0]:
                best = (score, i, mbit)
        perm.append(best[1]); mask.append(best[2])
    invperm = [None] * 8
    for j, i in enumerate(perm): invperm[i] = j
    def reconstruct(plane_msb_first):
        exported = []
        for idxb in range(size):
            val = 0
            for p in range(8):
                bitpos = (7 - p) if plane_msb_first else p
                val |= (planes[p][idxb] << bitpos)
            exported.append(val)
        src = bytearray()
        for ex in exported:
            s = 0
            for i in range(8):
                j = invperm[i]
                bit = ((ex >> j) & 1) ^ mask[j]
                s |= bit << i
            src.append(s)
        return bytes(src)
    for msb in (False, True):
        src = reconstruct(msb)
        if hashlib.sha256(src).hexdigest() == want_sha:
            return src[256:256+48].decode()
    raise RuntimeError('transposed bitplanes: sha mismatch')

def solve_weighted_syntax(hdr, files):
    obj = json.loads(files['parse.json'])
    syms = obj['symbols']; terms = obj['terminals']; leaf = obj['leaf_costs']
    rules = obj['rules']; root = obj['root']
    n = len(terms)
    dp = [[{} for _ in range(n+1)] for __ in range(n+1)]
    for i, t in enumerate(terms):
        for s in syms:
            dp[i][i+1][s] = (leaf[s][t], f"{s}({t})")
    for L in range(2, n+1):
        for i in range(0, n-L+1):
            j = i + L
            best = {}
            for k in range(i+1, j):
                left = dp[i][k]; right = dp[k][j]
                if not left or not right: continue
                for par, ls, rs, c in rules:
                    if ls in left and rs in right:
                        lc, lt = left[ls]; rc, rt = right[rs]
                        cost = lc + rc + c
                        tree = f"{par}({lt},{rt})"
                        if par not in best or cost < best[par][0] or (cost == best[par][0] and tree < best[par][1]):
                            best[par] = (cost, tree)
            dp[i][j] = best
    cost, tree = dp[0][n][root]
    return f"{cost}|{tree}"

def solve_affine_transport(hdr, files):
    card = json.loads(files['card.json'])
    C = files['capture.bin']; cal = card['calibration']
    init = card['initial_feedback']; want = card['archive_sha256']
    best = None
    for a in range(1, 256, 2):
        bc = collections.Counter((v - a*u) % 256 for u, v in cal)
        b, cnt = bc.most_common(1)[0]
        if best is None or cnt > best[0]:
            best = (cnt, a, b)
    _, a, b = best
    ainv = pow(a, -1, 256)
    X = bytearray()
    for i, c in enumerate(C):
        fb = C[i-1] if i > 0 else init
        inp = (ainv * (c - b)) % 256
        X.append(inp ^ fb)
    if hashlib.sha256(X).hexdigest() != want:
        raise RuntimeError('affine transport sha mismatch')
    return bytes(X[256:256+48]).decode()

def solve_mosaic_of_salt(hdr, files):
    import numpy as np
    card = json.loads(files['mural-card.json'])
    size = card['size']; threshold = card['threshold']; anchor = card['anchor']
    def parse_ppm(b):
        i = b.find(b'\n255\n') + 5
        return np.frombuffer(b[i:], dtype=np.uint8).reshape(24, 24, 3)
    arrs = {}
    for name, c in files.items():
        if name.startswith('tiles/'):
            tid = name.split('/')[1].rsplit('.', 1)[0]
            arrs[tid] = parse_ppm(c)
    tids = sorted(arrs)
    def get_edges(arr):
        return {'N': arr[0, 1:23], 'E': arr[1:23, 23], 'S': arr[23, 1:23][::-1], 'W': arr[1:23, 0][::-1]}
    opp = {'N': 'S', 'S': 'N', 'E': 'W', 'W': 'E'}
    sides = ['N', 'E', 'S', 'W']; side_idx = {s: i for i, s in enumerate(sides)}
    opts = []
    for tid in tids:
        for k in range(4):
            r = np.rot90(arrs[tid], -k)
            es = get_edges(r)
            dark = frozenset(s for s, e in es.items() if e.max() <= 6)
            opts.append({'tid': tid, 'k': k, 'edges': es, 'dark': dark})
    comp = [[set() for _ in range(4)] for __ in opts]
    for oi, od in enumerate(opts):
        for si, s in enumerate(sides):
            if s in od['dark']: continue
            e = od['edges'][s].astype(int)
            for oj, od2 in enumerate(opts):
                if od2['tid'] == od['tid']: continue
                s2 = opp[s]
                if s2 in od2['dark']: continue
                d = int(np.abs(e - od2['edges'][s2][::-1].astype(int)).sum())
                if d <= threshold:
                    comp[oi][si].add(oj)
    def outward(r, c):
        req = set()
        if r == 0: req.add('N')
        if r == size - 1: req.add('S')
        if c == 0: req.add('W')
        if c == size - 1: req.add('E')
        return frozenset(req)
    dom = []
    for pos in range(size * size):
        r, c = divmod(pos, size)
        req = outward(r, c)
        dom.append({oi for oi, od in enumerate(opts) if od['dark'] == req})
    dom[0] = {oi for oi in dom[0] if opts[oi]['tid'] == anchor}
    edges_pos = []
    for r in range(size):
        for c in range(size):
            p = r * size + c
            if c + 1 < size: edges_pos.append((p, p + 1, 'E', 'W'))
            if r + 1 < size: edges_pos.append((p, p + size, 'S', 'N'))
    def propagate(doms):
        changed = True
        while changed:
            changed = False
            for d in doms:
                if not d: return False
            singletons = [(p, next(iter(d))) for p, d in enumerate(doms) if len(d) == 1]
            for p, o in singletons:
                tid = opts[o]['tid']
                for q in range(len(doms)):
                    if q == p: continue
                    rem = [x for x in doms[q] if opts[x]['tid'] == tid]
                    if rem:
                        for x in rem: doms[q].discard(x)
                        changed = True
                        if not doms[q]: return False
            for p, q, sp, sq in edges_pos:
                si = side_idx[sp]; sj = side_idx[sq]
                dp = doms[p]; dq = doms[q]
                if not dp or not dq: return False
                remp = [o for o in dp if not (comp[o][si] & dq)]
                if remp:
                    for o in remp: dp.discard(o)
                    changed = True
                    if not dp: return False
                remq = [o for o in dq if not (comp[o][sj] & dp)]
                if remq:
                    for o in remq: dq.discard(o)
                    changed = True
                    if not dq: return False
        return True
    if not propagate(dom):
        raise RuntimeError('mosaic: propagation failed')
    if all(len(d) == 1 for d in dom):
        sol = [next(iter(d)) for d in dom]
    else:
        found = []
        def dfs(doms):
            if not propagate(doms): return
            un = [p for p in range(len(doms)) if len(doms[p]) > 1]
            if not un:
                found.append([next(iter(d)) for d in doms]); return
            p = min(un, key=lambda x: len(doms[x]))
            for o in sorted(doms[p]):
                nd = [set(d) for d in doms]
                nd[p] = {o}
                dfs(nd)
                if found: return
        dfs(dom)
        if not found:
            raise RuntimeError('mosaic: no solution')
        sol = found[0]
    return ','.join(f"{opts[o]['tid']}:{opts[o]['k']}" for o in sol)

def solve_violet_transit(hdr, files):
    obj = json.loads(files['network.json'])
    nodes = obj['nodes']; edges = obj['edges']; cps = obj['checkpoints']
    Ebud = obj['energy']; Rbud = obj['risk']; deadline = obj['deadline']
    permit_color = obj['permit_color']; discount = obj['permit_discount']; change_fee = obj['change_fee']
    n = len(nodes); idx_of = {name: i for i, name in enumerate(nodes)}
    adj = collections.defaultdict(list)
    for e in edges:
        eid, orig, dest, toll, dur, en, risk, color, period, phase, span = e
        adj[idx_of[orig]].append(dict(id=eid, dest=idx_of[dest], toll=toll, dur=dur, en=en,
                                      risk=risk, color=color, period=period, phase=phase, span=span))
    cp0 = idx_of[cps[0]]; cp1 = idx_of[cps[1]]
    states = [dict() for _ in range(n)]
    states[0][(0, 0, 0, -1, 0, 0, 0)] = (0, (0,), "")
    for u in range(n):
        for key, val in states[u].items():
            tm, en, risk, lastcol, mask, cp, vs = key
            cost, path, vid = val
            for e in adj[u]:
                r = (tm - e['phase']) % e['period']
                dep = tm if r < e['span'] else tm + (e['period'] - r)
                arr = dep + e['dur']
                if arr > deadline: continue
                en2 = en + e['en']; risk2 = risk + e['risk']
                if en2 > Ebud or risk2 > Rbud: continue
                color = e['color']; add = e['toll']
                if lastcol != -1 and color != lastcol: add += change_fee
                cost_base = cost + add
                mask2 = mask | (1 << color)
                dest = e['dest']
                options = [(vs, cost_base, vid)]
                if vs == 1 and color == permit_color:
                    options.append((2, cost_base - min(e['toll'], discount), e['id']))
                for vs_trav, cost2, vid2 in options:
                    cp2 = cp; vs2 = vs_trav
                    if dest == cp0 and cp2 == 0:
                        cp2 = 1
                        if vs2 == 0: vs2 = 1
                    if dest == cp1 and cp2 == 1:
                        cp2 = 2
                    key2 = (arr, en2, risk2, color, mask2, cp2, vs2)
                    path2 = path + (dest,)
                    cand = (cost2, path2, vid2)
                    old = states[dest].get(key2)
                    if old is None or cand < old:
                        states[dest][key2] = cand
    end = n - 1
    finds = []
    for key, val in states[end].items():
        tm, en, risk, lastcol, mask, cp, vs = key
        cost, path, vid = val
        if cp == 2 and vs == 2 and mask == 15:
            finds.append((cost, tm, path, vid))
    if not finds:
        raise RuntimeError('violet transit: no route')
    finds.sort(key=lambda x: (x[0], x[1], x[2], x[3]))
    cost, tm, path, vid = finds[0]
    nodepath = '>'.join(nodes[i] for i in path)
    return f"{nodepath}|{vid}|{cost}|{tm}"

def solve_matching_vault(hdr, files):
    left = json.loads(files['left-register.json'])['records']
    right_obj = json.loads(files['right-register.json'])
    cal = right_obj['calibration']; recs = right_obj['records']
    cal_l = [p[0] for p in cal]; cal_r = [p[1] for p in cal]
    ncal = len(cal)
    best = None
    for perm in itertools.permutations(range(5)):
        for signs in itertools.product((1, -1), repeat=5):
            total = 0; offsets = []
            for j in range(5):
                i = perm[j]; s = signs[j]
                vals = [cal_r[k][j] - s*cal_l[k][i] for k in range(ncal)]
                b, cnt = collections.Counter(vals).most_common(1)[0]
                total += cnt; offsets.append(b)
            if best is None or total > best[0]:
                best = (total, perm, signs, offsets)
    _, perm, signs, offsets = best
    def transform(sig):
        return [signs[j]*sig[perm[j]] + offsets[j] for j in range(5)]
    # candidate matching by <=1 differing channel
    cands = {}
    for l in left:
        tv = transform(l['signature'])
        cl = []
        for r in recs:
            diffs = sum(1 for j in range(5) if tv[j] != r['signature'][j])
            if diffs <= 1:
                cl.append(r['id'])
        cands[l['id']] = cl
    # exact matching by backtracking
    lids = sorted(cands, key=lambda x: (len(cands[x]), x))
    assign = {}
    def bt(idx, used):
        if idx == len(lids):
            return True
        lid = lids[idx]
        for rid in cands[lid]:
            if rid not in used:
                assign[lid] = rid
                used.add(rid)
                if bt(idx+1, used):
                    return True
                used.remove(rid); del assign[lid]
        return False
    if not bt(0, set()):
        raise RuntimeError('matching vault: no matching')
    return ','.join(f"{lid}:{assign[lid]}" for lid in sorted(assign))

def solve_mutual_preference(hdr, files):
    obj = json.loads(files['preferences.json'])
    lp = obj['left_preferences']; rp = obj['right_preferences']; costs = obj['costs']
    n = len(lp)
    lrank = [[0]*n for _ in range(n)]; rrank = [[0]*n for _ in range(n)]
    for i in range(n):
        for pos, j in enumerate(lp[i]): lrank[i][j] = pos
    for j in range(n):
        for pos, i in enumerate(rp[j]): rrank[j][i] = pos
    bestcost = None; bestperm = None
    for perm in itertools.permutations(range(n)):
        cost = sum(costs[i][perm[i]] for i in range(n))
        if bestcost is not None and cost > bestcost:
            continue
        inv = [0]*n
        for i, j in enumerate(perm): inv[j] = i
        stable = True
        for i in range(n):
            pi = perm[i]
            for j in range(n):
                if j == pi: continue
                if lrank[i][j] < lrank[i][pi] and rrank[j][i] < rrank[j][inv[j]]:
                    stable = False; break
            if not stable: break
        if stable and (bestcost is None or cost < bestcost or (cost == bestcost and perm < bestperm)):
            bestcost = cost; bestperm = perm
    return f"{bestcost}|" + ','.join(map(str, bestperm))

def solve_fragmented_seating(hdr, files):
    obj = json.loads(files['seating.json'])
    names = obj['names']; cons = obj['constraints']; N = len(names)
    idxmap = {n: i for i, n in enumerate(names)}
    pairs = {}
    for c in cons:
        a = idxmap[c['a']]; b = idxmap[c['b']]
        pairs.setdefault((min(a, b), max(a, b)), []).append(c)
    pos = [-1]*N; used = [False]*N
    sols = []
    def bt(slot):
        if slot == N:
            sols.append(tuple(names[i] for i in sorted(range(N), key=lambda x: pos[x])))
            return
        for i in range(N):
            if used[i]: continue
            ok = True
            for (a, b), clist in pairs.items():
                if a != i and b != i: continue
                j = b if a == i else a
                if pos[j] == -1: continue
                pi = slot; pj = pos[j]; d = abs(pi - pj)
                for c in clist:
                    aa = idxmap[c['a']]; kind = c['kind']; val = c['value']
                    if kind == 'distance' and d != val: ok = False; break
                    if kind == 'before':
                        if not ((pi < pj) if aa == i else (pj < pi)): ok = False; break
                    if kind == 'parity' and d % 2 != val: ok = False; break
                    if kind == 'gap' and d < val: ok = False; break
                if not ok: break
            if not ok: continue
            pos[i] = slot; used[i] = True
            bt(slot + 1)
            pos[i] = -1; used[i] = False
    bt(0)
    if len(sols) != 1:
        raise RuntimeError(f'fragmented seating: {len(sols)} solutions')
    return ','.join(sols[0])

def solve_binary_lattice(hdr, files):
    import random
    obj = json.loads(files['binary-calibration.json'])
    w = obj['width']; traces = obj['traces']; capture = obj['capture']; maxf = obj['max_faults_per_output_bit']
    FULL = (1 << w) - 1
    feats = [x | (1 << w) for x, y in traces]
    ys = [y for x, y in traces]
    def gf2_solve(eqs, n):
        M = [(c & ((1 << n) - 1)) | ((r & 1) << n) for c, r in eqs]
        row = 0; pivcols = []
        for col in range(n):
            sel = None
            for r in range(row, len(M)):
                if (M[r] >> col) & 1:
                    sel = r; break
            if sel is None: continue
            M[row], M[sel] = M[sel], M[row]
            for r in range(len(M)):
                if r != row and ((M[r] >> col) & 1):
                    M[r] ^= M[row]
            pivcols.append(col); row += 1
        if row < n:
            return None
        for r in range(row, len(M)):
            if (M[r] & ((1 << n) - 1)) == 0 and ((M[r] >> n) & 1):
                return None
        sol = 0
        for r, col in enumerate(pivcols):
            if (M[r] >> n) & 1:
                sol |= 1 << col
        return sol
    rng = random.Random(12345)
    n = w + 1
    rows_all = list(range(len(traces)))
    masks = []; consts = []
    for j in range(w):
        target = [(y >> j) & 1 for y in ys]
        found = None
        for attempt in range(5000):
            sel = rng.sample(rows_all, n)
            sol = gf2_solve([(feats[i], target[i]) for i in sel], n)
            if sol is None: continue
            mism = sum(((bin(feats[i] & sol).count('1') & 1) != target[i]) for i in range(len(traces)))
            if mism <= maxf:
                found = sol; break
        if found is None:
            sol = gf2_solve([(feats[i], target[i]) for i in range(n)], n)
            if sol is not None:
                mism = sum(((bin(feats[i] & sol).count('1') & 1) != target[i]) for i in range(len(traces)))
                if mism <= maxf:
                    found = sol
        if found is None:
            raise RuntimeError('binary lattice: failed to recover output bit')
        masks.append(found & FULL); consts.append((found >> w) & 1)
    rows = [masks[j] | (1 << (w + j)) for j in range(w)]
    r = 0
    for col in range(w):
        sel = None
        for k in range(r, w):
            if (rows[k] >> col) & 1:
                sel = k; break
        if sel is None:
            raise RuntimeError('binary lattice: singular transform')
        rows[r], rows[sel] = rows[sel], rows[r]
        for k in range(w):
            if k != r and ((rows[k] >> col) & 1):
                rows[k] ^= rows[r]
        r += 1
    invrows = [(rows[j] >> w) for j in range(w)]
    cval = sum(consts[j] << j for j in range(w))
    outs = []
    for y in capture:
        z = y ^ cval
        x = 0
        for i in range(w):
            if bin(invrows[i] & z).count('1') & 1:
                x |= 1 << i
        outs.append(x)
    return ','.join(f"{x:05x}" for x in outs)

def solve_coupled_placement(hdr, files):
    import numpy as np
    from scipy.optimize import milp, LinearConstraint, Bounds
    from scipy.sparse import lil_matrix, vstack
    obj = json.loads(files['placement.json'])
    placement = obj['placement']; distance = obj['distance']; interaction = obj['interaction']
    n = len(placement)
    x_idx = lambda i, s: i*n + s
    c = [0 if placement[i][s] is None else placement[i][s] for i in range(n) for s in range(n)]
    z_vars = []
    for i in range(n):
        for j in range(i+1, n):
            coef_ij = interaction[i][j]
            if coef_ij == 0: continue
            for s in range(n):
                for t in range(s+1, n):
                    coeff = coef_ij * distance[s][t]
                    if coeff == 0: continue
                    vid = len(c); c.append(coeff); z_vars.append((vid, i, j, s, t))
    rows = []; lb = []; ub = []
    for i in range(n):
        row = lil_matrix((1, len(c)))
        for s in range(n): row[0, x_idx(i, s)] = 1
        rows.append(row); lb.append(1); ub.append(1)
    for s in range(n):
        row = lil_matrix((1, len(c)))
        for i in range(n): row[0, x_idx(i, s)] = 1
        rows.append(row); lb.append(1); ub.append(1)
    for vid, i, j, s, t in z_vars:
        row = lil_matrix((1, len(c))); row[0, x_idx(i, s)] = 1; row[0, x_idx(j, t)] = 1; row[0, vid] = -1
        rows.append(row); lb.append(-np.inf); ub.append(1)
        row = lil_matrix((1, len(c))); row[0, x_idx(i, t)] = 1; row[0, x_idx(j, s)] = 1; row[0, vid] = -1
        rows.append(row); lb.append(-np.inf); ub.append(1)
    A = vstack(rows).tocsr()
    integrality = np.ones(len(c)); vl = np.zeros(len(c)); vu = np.ones(len(c))
    for i in range(n):
        for s in range(n):
            if placement[i][s] is None:
                vu[x_idx(i, s)] = 0
    res = milp(c=np.array(c), integrality=integrality, bounds=Bounds(vl, vu),
               constraints=LinearConstraint(A, np.array(lb), np.array(ub)),
               options={'time_limit': 120, 'presolve': True})
    if res.x is None:
        raise RuntimeError('coupled placement: no solution')
    sol = []
    for i in range(n):
        for s in range(n):
            if res.x[x_idx(i, s)] > 0.5:
                sol.append(s); break
    cost = sum(placement[i][sol[i]] for i in range(n))
    cost += sum(interaction[i][j] * distance[sol[i]][sol[j]] for i in range(n) for j in range(i+1, n))
    return ','.join(map(str, sol)) + '|' + str(cost)

def solve_subset_transcript(hdr, files):
    import re
    obj = json.loads(files['observations.json'])
    w = obj['weights']; target = obj['sum']; check = obj['check']; want = obj.get('answer_sha256')
    m = re.search(r'exactly (\d+) set bits', hdr.get('specification', ''))
    nth = int(m.group(1)) if m else 15
    n = len(w); A = n // 2; B = n - A
    rd = {}
    for mask in range(1 << B):
        cnt = 0; sw = 0; sc = 0; mm = mask
        while mm:
            lb = mm & -mm; j = lb.bit_length() - 1; mm ^= lb
            gi = A + j; cnt += 1; sw += w[gi]; sc += (gi + 1) ** 3
        if cnt <= nth and sw <= target and sc <= check:
            rd[(cnt, sw, sc)] = mask
    found = None
    for mask in range(1 << A):
        cnt = 0; sw = 0; sc = 0; mm = mask
        while mm:
            lb = mm & -mm; i = lb.bit_length() - 1; mm ^= lb
            cnt += 1; sw += w[i]; sc += (i + 1) ** 3
        if cnt > nth or sw > target or sc > check: continue
        key = (nth - cnt, target - sw, check - sc)
        if key in rd:
            rmask = rd[key]
            inds = sorted([i for i in range(A) if (mask >> i) & 1] + [A + j for j in range(B) if (rmask >> j) & 1])
            ans = ','.join(map(str, inds))
            if want is None or sha_str(ans) == want:
                found = ans; break
    if found is None:
        raise RuntimeError('subset transcript: no solution')
    return found

def solve_reordered_alphabet(hdr, files):
    card = json.loads(files['card.json'])
    recs = json.loads(files['records.json'])
    canon = card['canonical_alphabet']
    mapping = collections.defaultdict(collections.Counter)
    for ex in card['examples']:
        raw = bytes.fromhex(ex['raw'])
        bits = ''.join(f'{b:08b}' for b in raw)
        if len(bits) % 5:
            bits += '0' * (5 - len(bits) % 5)
        canon_s = ''.join(canon[int(bits[i:i+5], 2)] for i in range(0, len(bits), 5))
        for cc, ec in zip(canon_s, ex['encoded']):
            mapping[cc][ec] += 1
    alphabet = ''.join(mapping[cc].most_common(1)[0][0] for cc in canon)
    inv = {ch: i for i, ch in enumerate(alphabet)}
    valid = []
    for r in recs:
        if (zlib.crc32(r['content'].encode()) & 0xffffffff) == r['crc32']:
            valid.append(r)
    valid.sort(key=lambda r: r['order'])
    content = ''.join(r['content'] for r in valid)
    bits = ''.join(f'{inv[c]:05b}' for c in content)
    data = bytes(int(bits[i:i+8], 2) for i in range(0, len(bits)//8*8, 8))
    if hashlib.sha256(data).hexdigest() != card['archive_sha256']:
        raise RuntimeError('reordered alphabet: sha mismatch')
    return data[256:256+48].decode()

def solve_numbered_shares(hdr, files):
    import random, re
    obj = json.loads(files['observations.json'])
    p = obj['p']; shares = obj['shares']; want = obj.get('answer_sha256')
    spec = hdr.get('specification', '')
    mdeg = re.search(r'degree-(\d+)', spec)
    degree = int(mdeg.group(1)) if mdeg else 11
    merr = re.search(r'(\w+) altered observations', spec)
    word2num = {'zero':0,'one':1,'two':2,'three':3,'four':4,'five':5,'six':6,'seven':7,'eight':8,'nine':9,'ten':10,'eleven':11,'twelve':12}
    if merr:
        w = merr.group(1).lower()
        max_errors = int(w) if w.isdigit() else word2num.get(w, 9)
    else:
        max_errors = 9
    # parse position formulas
    mpos = re.search(r'Position fields are (.+?) and (.+?) mod p', spec)
    def eval_formula(formula, x):
        expr = formula.replace('²', '**2').replace('³', '**3')
        expr = re.sub(r'(\d)(x)', r'\1*\2', expr)
        return eval(expr, {'x': x}) % p
    if mpos:
        f1str, f2str = mpos.group(1), mpos.group(2)
    else:
        f1str, f2str = 'x**2+17*x+9', 'x**3+3*x'
    xtab = {}
    for x in range(1, 101):
        xtab[(eval_formula(f1str, x), eval_formula(f2str, x))] = x
    pts = []
    for f1, f2, y in shares:
        x = xtab.get((f1, f2))
        if x is not None:
            pts.append((x, y % p))
    k = degree + 1
    def solve_coeff(sample):
        n = len(sample)
        A = [[pow(x, j, p) for j in range(n)] + [y % p] for x, y in sample]
        for col in range(n):
            piv = None
            for r in range(col, n):
                if A[r][col] % p:
                    piv = r; break
            if piv is None: return None
            A[col], A[piv] = A[piv], A[col]
            inv = pow(A[col][col], p - 2, p)
            A[col] = [(v * inv) % p for v in A[col]]
            for r in range(n):
                if r != col and A[r][col] % p:
                    f = A[r][col]
                    A[r] = [(A[r][c] - f * A[col][c]) % p for c in range(n + 1)]
        return [A[i][n] % p for i in range(n)]
    def evalpoly(coef, x):
        r = 0
        for c in reversed(coef): r = (r * x + c) % p
        return r
    rng = random.Random(1)
    need = len(pts) - max_errors
    for _ in range(50000):
        if len(pts) < k: break
        sample = rng.sample(pts, k)
        coef = solve_coeff(sample)
        if coef is None: continue
        matches = sum(1 for x, y in pts if evalpoly(coef, x) == y)
        if matches >= need:
            ans = ','.join(map(str, coef))
            if want is None or sha_str(ans) == want:
                return ans
    raise RuntimeError('numbered shares: no solution')

def solve_mixed_radix(hdr, files):
    obj = json.loads(files['observations.json'])
    bases = obj['bases']; probes = obj['probes']; target = obj['target']; want = obj.get('answer_sha256')
    def digits_of(n):
        ds = []
        for b in bases:
            n, r = divmod(n, b); ds.append(r)
        return ds
    canons = [digits_of(p[0]) for p in probes]
    n = len(bases)
    mapping = []
    for k in range(n):
        scores = [sum(1 for (ds, (_, obs)) in zip(canons, probes) if obs[k] == ds[i]) for i in range(n)]
        best = max(range(n), key=lambda i: scores[i])
        mapping.append(best)
    if sorted(mapping) != list(range(n)):
        raise RuntimeError('mixed radix: mapping not bijective')
    canon = [None]*n
    for k, i in enumerate(mapping):
        canon[i] = target[k]
    val = 0; mult = 1
    for b, d in zip(bases, canon):
        val += d * mult; mult *= b
    ans = str(val)
    if want is not None and sha_str(ans) != want:
        raise RuntimeError('mixed radix: sha mismatch')
    return ans

def solve_unglossed_register(hdr, files):
    lex = json.loads(files['compound-lexicon.json'])
    longj = json.loads(files['long-inscription.json'])
    examples = lex['examples']; symbols = lex['symbols']
    minl = lex['minimum_lexeme_length']; maxl = lex['maximum_lexeme_length']
    split_cache = {}
    def valid_splits(L, k):
        key = (L, k)
        if key not in split_cache:
            split_cache[key] = [t for t in itertools.product(range(minl, maxl+1), repeat=k) if sum(t) == L]
        return split_cache[key]
    cand = {s: None for s in symbols}
    for ex in examples:
        g = ex['gloss']; e = ex['encoded']; k = len(g)
        pos_cands = [set() for _ in range(k)]
        for lens in valid_splits(len(e), k):
            pos = 0
            for p, L in enumerate(lens):
                pos_cands[p].add(e[pos:pos+L]); pos += L
        for p, s in enumerate(g):
            cand[s] = set(pos_cands[p]) if cand[s] is None else (cand[s] & pos_cands[p])
    code = {}
    for s in symbols:
        if not cand[s] or len(cand[s]) != 1:
            raise RuntimeError(f'unglossed register: ambiguous/missing code for {s}: {cand[s]}')
        code[s] = next(iter(cand[s]))
    vals = list(code.values())
    if len(set(vals)) != len(vals):
        raise RuntimeError('unglossed register: duplicate codewords')
    for a in vals:
        for b in vals:
            if a != b and b.startswith(a):
                raise RuntimeError('unglossed register: not prefix free')
    # decode long inscription
    enc = longj['encoded']; out = []; pos = 0
    byte_to_codes = {}
    for s, w in code.items():
        byte_to_codes.setdefault(w[0], []).append((s, w))
    while pos < len(enc):
        matched = None
        for s, w in byte_to_codes.get(enc[pos], []):
            if enc.startswith(w, pos):
                matched = (s, w); break
        if matched is None:
            raise RuntimeError('unglossed register: cannot decode')
        out.append(matched[0]); pos += len(matched[1])
    msg = ''.join(out)
    if len(out) != longj['symbol_count']:
        raise RuntimeError('unglossed register: symbol count mismatch')
    if (zlib.crc32(msg.encode()) & 0xffffffff) != longj['crc32']:
        raise RuntimeError('unglossed register: crc mismatch')
    return msg + '|' + ','.join(code[s] for s in symbols)

def solve_erased_stripes(hdr, files):
    card = json.loads(files['card.json'])
    size = card['size']; data_lanes = card['data_lanes']; block = card['block_bytes']; stripes = card['stripes']
    by = collections.defaultdict(dict)
    for name, c in files.items():
        if not name.startswith('shards/'): continue
        stripe = struct.unpack('>H', c[:2])[0]
        lane = c[2]
        blk = c[3:3+block]
        crc = struct.unpack('>I', c[3+block:7+block])[0]
        if (zlib.crc32(c[:3+block]) & 0xffffffff) == crc:
            by[stripe][lane] = blk
    stream = bytearray()
    parity_lane = data_lanes
    for s in range(stripes):
        d = by.get(s)
        if d is None:
            raise RuntimeError('erased stripes: missing stripe')
        if parity_lane in d:
            for l in range(data_lanes):
                if l not in d:
                    x = bytearray(d[parity_lane])
                    for o in range(data_lanes):
                        if o != l and o in d:
                            for i in range(block): x[i] ^= d[o][i]
                    d[l] = bytes(x)
        for l in range(data_lanes):
            if l not in d:
                raise RuntimeError('erased stripes: unrecoverable lane')
            stream.extend(d[l])
    stream = bytes(stream[:size])
    if hashlib.sha256(stream).hexdigest() != card['archive_sha256']:
        raise RuntimeError('erased stripes: sha mismatch')
    return stream[256:256+48].decode()

def solve_overlapping_export(hdr, files):
    import re
    obj = json.loads(files['observations.json'])
    recs = obj['records']; indices = obj['indices']; want = obj.get('answer_sha256')
    m = re.search(r'(\d+)-cell source', hdr.get('specification', ''))
    N = int(m.group(1)) if m else 101
    source = [None]*N
    for start, rot, frag in recs:
        L = len(frag)
        for k, v in enumerate(frag):
            si = (start + ((k + rot) % L)) % N
            if source[si] is not None and source[si] != v:
                raise RuntimeError('overlapping export: conflict')
            source[si] = v
    vals = [source[i] for i in indices]
    if any(v is None for v in vals):
        raise RuntimeError('overlapping export: missing value')
    ans = ','.join(str(v) for v in vals)
    if want is not None and sha_str(ans) != want:
        raise RuntimeError('overlapping export: sha mismatch')
    return ans

def solve_residue_mirror(hdr, files):
    import re
    obj = json.loads(files['observations.json'])
    rows = obj['rows']; want = obj.get('answer_sha256')
    cs = []; mods = []
    for p, S, P, a, b, Q, C in rows:
        roots = [x for x in range(p) if (x*x - S*x + P) % p == 0]
        good = [r for r in roots if (a*r*r + b*r) % p == Q and (r*r*r + 3*r + 5) % p == C]
        if len(good) != 1:
            raise RuntimeError('residue mirror: root not unique')
        cs.append(good[0]); mods.append(p)
    M = 1
    for m in mods: M *= m
    v = 0
    for r, m in zip(cs, mods):
        Mi = M // m
        v = (v + r * Mi * pow(Mi, -1, m)) % M
    mbits = re.search(r'below 2\^(\d+)', hdr.get('specification', ''))
    if mbits and v >= (1 << int(mbits.group(1))):
        # try negative? no; CRT residue should be below bound
        raise RuntimeError('residue mirror: value above bound')
    ans = str(v)
    if want is not None and sha_str(ans) != want:
        raise RuntimeError('residue mirror: sha mismatch')
    return ans

def solve_hidden_dendrite(hdr, files):
    obj = json.loads(files['echo-ranges.json'])
    leaves = obj['leaves']; reps = obj['replicates']
    by = collections.defaultdict(list)
    for a, b, v in reps:
        key = tuple(sorted((a, b)))
        by[key].append(v)
    dist = {}
    for k, vals in by.items():
        c = collections.Counter(vals).most_common()
        dist[k] = c[0][0]
    heights = sorted(set(dist.values()))
    clusters = {i: {leaves[i]} for i in range(len(leaves))}
    leaf_to_cid = {leaves[i]: i for i in range(len(leaves))}
    nextid = len(leaves)
    merges = []
    for h in heights:
        pairs = [k for k, v in dist.items() if v == h]
        cids = set()
        for a, b in pairs:
            cids.add(leaf_to_cid[a]); cids.add(leaf_to_cid[b])
        if len(cids) != 2:
            raise RuntimeError(f'hidden dendrite: height {h} involves {len(cids)} clusters')
        c1, c2 = list(cids)
        newset = clusters[c1] | clusters[c2]
        for leaf in newset:
            leaf_to_cid[leaf] = nextid
        clusters[nextid] = newset
        merges.append((h, newset))
        nextid += 1
    return ';'.join(f"{h}:" + ','.join(sorted(s)) for h, s in merges)

def solve_threefold_budget(hdr, files):
    import numpy as np
    obj = json.loads(files['budgets.json'])
    items = sorted(obj['items'], key=lambda x: x['id'])
    B = obj['budgets']; n = len(items)
    dims = len(B)
    # currently 3 dimensions per spec
    B0, B1, B2 = B[0], B[1], B[2]
    total_val = sum(it['value'] for it in items)
    dtype = np.uint16 if total_val < 65536 else np.uint32
    dp = np.zeros((n+1, B0+1, B1+1, B2+1), dtype=dtype)
    for i in range(n-1, -1, -1):
        dp[i] = dp[i+1]
        c0, c1, c2 = items[i]['costs']; val = items[i]['value']
        if c0 <= B0 and c1 <= B1 and c2 <= B2:
            src = dp[i+1][:B0-c0+1, :B1-c1+1, :B2-c2+1].astype(np.uint32) + val
            tgt = dp[i][c0:, c1:, c2:]
            np.maximum(tgt, src, out=tgt, casting='unsafe')
    opt = int(dp[0, B0, B1, B2])
    rem_val = opt; b = [B0, B1, B2]; sel = []
    for i, it in enumerate(items):
        c = it['costs']; v = it['value']
        if all(c[d] <= b[d] for d in range(3)):
            cand = v + int(dp[i+1][b[0]-c[0], b[1]-c[1], b[2]-c[2]])
            if cand == rem_val:
                sel.append(it['id']); rem_val -= v
                b = [b[d]-c[d] for d in range(3)]
    return f"{opt}|" + ','.join(sel)

def solve_rotated_bit_bus(hdr, files):
    obj = json.loads(files['observations.json'])
    probes = obj['probes']; target = obj['target']; want = obj.get('answer_sha256')
    W = 32
    perm = [None]*W; mask = [0]*W
    for j in range(W):
        best = None
        for i in range(W):
            aq = sum(1 for x, y in probes if (((y >> j) & 1) ^ ((x >> i) & 1)) == 0)
            inv = len(probes) - aq
            score = max(aq, inv); mbit = 0 if aq >= inv else 1
            if best is None or score > best[0]:
                best = (score, i, mbit)
        perm[j] = best[1]; mask[j] = best[2]
    if sorted(perm) != list(range(W)):
        raise RuntimeError('rotated bit bus: non-bijective permutation')
    invperm = [None]*W
    for j, i in enumerate(perm): invperm[i] = j
    out = bytearray()
    for y in target:
        x = 0
        for i in range(W):
            j = invperm[i]
            bit = ((y >> j) & 1) ^ mask[j]
            x |= bit << i
        out.extend(x.to_bytes(4, 'little'))
    msg = out.decode('latin1')
    if want is not None and hashlib.sha256(out).hexdigest() != want and sha_str(msg) != want:
        raise RuntimeError('rotated bit bus: sha mismatch')
    return msg

def solve_twofold_inventory(hdr, files):
    obj = json.loads(files['inventory.json'])
    items = obj['items']; tm = obj['total_mass']; tf = obj['total_flux']; counts = obj['class_counts']
    by = collections.defaultdict(list)
    for it in items:
        by[it['class']].append(it)
    nclasses = len(counts)
    subs = {}
    for c in range(nclasses):
        lst = []
        for comb in itertools.combinations(by[c], counts[c]):
            mass = sum(x['mass'] for x in comb)
            flux = sum(x['flux'] for x in comb)
            ids = tuple(sorted(x['id'] for x in comb))
            lst.append((mass, flux, ids))
        subs[c] = lst
    # balance classes into two groups by subset count
    groups = [[], []]
    prod = [1, 1]
    for c in sorted(range(nclasses), key=lambda c: -len(subs[c])):
        g = 0 if prod[0] <= prod[1] else 1
        groups[g].append(c); prod[g] *= max(1, len(subs[c]))
    def enumerate_group(cls_list):
        res = []
        for combo in itertools.product(*[subs[c] for c in cls_list]):
            mass = sum(x[0] for x in combo)
            flux = sum(x[1] for x in combo)
            ids = tuple(sorted(itertools.chain.from_iterable(x[2] for x in combo)))
            res.append((mass, flux, ids))
        return res
    L = enumerate_group(groups[0]); R = enumerate_group(groups[1])
    rd = collections.defaultdict(list)
    for mass, flux, ids in R:
        rd[(mass, flux)].append(ids)
    sols = []
    for mass, flux, ids in L:
        need = (tm - mass, tf - flux)
        if need in rd:
            for ids2 in rd[need]:
                sols.append(tuple(sorted(ids + ids2)))
    if len(sols) != 1:
        raise RuntimeError(f'twofold inventory: {len(sols)} solutions')
    return ','.join(sols[0])

def solve_ivory_mosaic(hdr, files):
    from ortools.sat.python import cp_model
    obj = json.loads(files['damaged-clues.json'])
    size = obj['size']; rows = obj['rows']; cols = obj['columns']
    quads = obj['quadrants']; diags = obj['diagonals']
    def compositions(total, parts, minval):
        if parts == 1:
            if total >= minval: yield (total,)
            return
        for first in range(minval, total - minval*(parts-1) + 1):
            for rest in compositions(total-first, parts-1, minval):
                yield (first,) + rest
    def gen_patterns(clue):
        runs = clue['runs']; total = clue['total']; k = len(runs)
        known = sum(x for x in runs if x is not None)
        nullidx = [i for i, x in enumerate(runs) if x is None]
        rem = total - known; m = len(nullidx)
        if m == 0:
            if rem != 0: return []
            run_vals_list = [tuple(runs)]
        else:
            if rem < m: return []
            run_vals_list = []
            for vals in compositions(rem, m, 1):
                rv = list(runs)
                for j, val in zip(nullidx, vals): rv[j] = val
                run_vals_list.append(tuple(rv))
        extra = size - total - (k - 1)
        if extra < 0: return []
        masks = set()
        for gap_extra in compositions(extra, k+1, 0):
            gaps = [gap_extra[0]] + [1 + gap_extra[i] for i in range(1, k)] + [gap_extra[k]]
            for rv in run_vals_list:
                mask = 0; pos = gaps[0]
                for i, L in enumerate(rv):
                    for x in range(pos, pos+L): mask |= 1 << x
                    pos += L + gaps[i+1]
                masks.add(mask)
        return list(masks)
    rp = [gen_patterns(r) for r in rows]
    cp = [gen_patterns(c) for c in cols]
    model = cp_model.CpModel()
    x = [[model.NewBoolVar(f'x_{r}_{c}') for c in range(size)] for r in range(size)]
    for r in range(size):
        tuples = [tuple((m >> c) & 1 for c in range(size)) for m in rp[r]]
        model.AddAllowedAssignments(x[r], tuples)
    for c in range(size):
        tuples = [tuple((m >> r) & 1 for r in range(size)) for m in cp[c]]
        model.AddAllowedAssignments([x[r][c] for r in range(size)], tuples)
    half = size // 2
    model.Add(sum(x[r][c] for r in range(half) for c in range(half)) == quads[0])
    model.Add(sum(x[r][c] for r in range(half) for c in range(half, size)) == quads[1])
    model.Add(sum(x[r][c] for r in range(half, size) for c in range(half)) == quads[2])
    model.Add(sum(x[r][c] for r in range(half, size) for c in range(half, size)) == quads[3])
    model.Add(sum(x[i][i] for i in range(size)) == diags[0])
    model.Add(sum(x[i][size-1-i] for i in range(size)) == diags[1])
    solver = cp_model.CpSolver()
    solver.parameters.max_time_in_seconds = 180
    solver.parameters.num_search_workers = 8
    status = solver.Solve(model)
    if status not in (cp_model.OPTIMAL, cp_model.FEASIBLE):
        raise RuntimeError('ivory mosaic: no solution')
    return ''.join('1' if solver.Value(x[r][c]) else '0' for r in range(size) for c in range(size))

def solve_sheared_codebook(hdr, files):
    cal = json.loads(files['codebook-calibration.json'])
    cap = json.loads(files['capture.json'])
    training = cal['training']; plane_tags = cal['plane_tags']
    planes = cap['planes']; bits = cap['bits']; wc = cap['word_count']
    def hamming_word(nib):
        d3 = (nib >> 3) & 1; d2 = (nib >> 2) & 1; d1 = (nib >> 1) & 1; d0 = nib & 1
        c = [0]*7
        c[2] = d3; c[4] = d2; c[5] = d1; c[6] = d0
        c[0] = c[2] ^ c[4] ^ c[6]
        c[1] = c[2] ^ c[5] ^ c[6]
        c[3] = c[4] ^ c[5] ^ c[6]
        return c
    cw = [hamming_word(n) for n in range(16)]
    cs = [cw[t[0]] for t in training]; obs = [t[1] for t in training]
    perm = []; mask = []
    for j in range(7):
        best = None
        for i in range(7):
            aq = sum(1 for c, o in zip(cs, obs) if (o[j] ^ c[i]) == 0)
            inv = len(cs) - aq; sc = max(aq, inv); mb = 0 if aq >= inv else 1
            if best is None or sc > best[0]:
                best = (sc, i, mb)
        perm.append(best[1]); mask.append(best[2])
    if sorted(perm) != list(range(7)):
        raise RuntimeError('sheared codebook: non-bijective permutation')
    invperm = [None]*7
    for j, i in enumerate(perm): invperm[i] = j
    tag2actual = {pt['tag']: pt['actual_plane'] for pt in plane_tags}
    plane_bits = [None]*7
    for ci, tag in enumerate(planes):
        chunk = bits[ci*wc:(ci+1)*wc]
        plane_bits[tag2actual[tag]] = chunk
    nibbles = []
    for w in range(wc):
        obsb = [int(plane_bits[j][w]) for j in range(7)]
        crec = [0]*7
        for i in range(7):
            j = invperm[i]
            crec[i] = obsb[j] ^ mask[j]
        best = None
        for n, c in enumerate(cw):
            d = sum(1 for i in range(7) if c[i] != crec[i])
            if best is None or d < best[0]:
                best = (d, n)
        if best[0] > 1:
            raise RuntimeError('sheared codebook: uncorrectable word')
        c = cw[best[1]]
        nibbles.append((c[2] << 3) | (c[4] << 2) | (c[5] << 1) | c[6])
    data = bytes((nibbles[i] << 4) | nibbles[i+1] for i in range(0, len(nibbles), 2))
    msg = data[:-4]
    crc = zlib.crc32(msg) & 0xffffffff
    if crc != int.from_bytes(data[-4:], 'big'):
        raise RuntimeError('sheared codebook: crc mismatch')
    text = msg.decode('latin1')
    return text + '|' + ','.join(map(str, perm)) + '|' + ''.join(map(str, mask))

def solve_circular_bloom(hdr, files):
    sr = json.loads(files['short-reads.json'])
    pr = json.loads(files['paired-reads.json'])
    L = sr['length']; k = sr['k']; depth = sr['nominal_depth']; anchor = sr['anchor']
    reads = sr['reads']; bridges = pr['bridges']
    def rc(s): return s.translate(str.maketrans('ACGT', 'TGCA'))[::-1]
    cnt = collections.Counter(min(r, rc(r)) for r in reads)
    mult = {km: round(c / depth) for km, c in cnt.items() if round(c / depth) > 0}
    out = collections.defaultdict(list)
    for km, m in mult.items():
        for u in (km, rc(km)):
            out[u[:k-1]].append((u[1:], u, m))
    adj = collections.defaultdict(set)
    for p, lst in out.items():
        for s, u, m in lst:
            adj[p].add(s); adj[s].add(p)
    # component containing the anchor
    seen = set(); stack = [anchor[:-1]]
    while stack:
        x = stack.pop()
        if x in seen: continue
        seen.add(x)
        for y in adj[x]:
            if y not in seen: stack.append(y)
    comp = seen
    outc = {p: [e for e in out[p] if e[0] in comp] for p in comp if p in out}
    inc = collections.defaultdict(list)
    for p, lst in outc.items():
        for s, u, m in lst: inc[s].append((p, u, m))
    special = {p for p in comp if len(outc.get(p, [])) > 1} | {n for n in comp if len(inc.get(n, [])) > 1}
    unitigs = []
    for st in sorted(special):
        for s, u, m in outc.get(st, []):
            seqc = u; mults = [m]; cur = s; edges = [u]
            while cur not in special and len(outc.get(cur, [])) == 1:
                s2, u2, m2 = outc[cur][0]
                seqc += u2[-1]; mults.append(m2); edges.append(u2); cur = s2
            unitigs.append({'start': st, 'end': cur, 'edges': edges, 'mults': mults, 'len': len(seqc)})
    maxmult = max(mult.values())
    reps = [U for U in unitigs if len(U['edges']) > 1 and len(set(U['mults'])) == 1 and U['mults'][0] == maxmult]
    if not reps:
        raise RuntimeError('circular bloom: repeat unitig not found')
    rep = max(reps, key=lambda U: len(U['edges']))
    G = rep['start']; D = rep['end']
    longs = [U for U in unitigs if all(m == 1 for m in U['mults']) and len(U['edges']) > 50]
    if len(longs) < 2:
        raise RuntimeError('circular bloom: long cycles not found')
    ubystart = collections.defaultdict(list)
    for U in unitigs: ubystart[U['start']].append(U)
    long_ids = {id(U) for U in longs}
    def connect_path(src, dst):
        if src == dst: return []
        from collections import deque
        q = deque([(src, [])]); vis = {src}
        while q:
            node, path = q.popleft()
            for U in ubystart[node]:
                if U is rep or id(U) in long_ids: continue
                nn = U['end']; np = path + [U]
                if nn == dst: return np
                if nn not in vis:
                    vis.add(nn); q.append((nn, np))
        return None
    cycles = []; edge_map = collections.defaultdict(list)
    for U in longs:
        prefix = connect_path(D, U['start'])
        if prefix is None:
            raise RuntimeError('circular bloom: prefix path missing')
        tail = connect_path(U['end'], G)
        if tail is None:
            raise RuntimeError('circular bloom: tail path missing')
        edges = list(rep['edges'])
        for T in prefix: edges += list(T['edges'])
        edges += list(U['edges'])
        for T in tail: edges += list(T['edges'])
        for i in range(len(edges)-1):
            if edges[i][1:] != edges[i+1][:-1]:
                raise RuntimeError('circular bloom: overlap mismatch')
        if edges[-1][1:] != G:
            raise RuntimeError('circular bloom: cycle does not close')
        ci = len(cycles); cycles.append(edges)
        for off, e in enumerate(edges):
            edge_map[e].append((ci, off))
    cycle_len = len(cycles[0])
    if any(len(c) != cycle_len for c in cycles):
        raise RuntimeError('circular bloom: unequal cycle lengths')
    ncyc = len(cycles)
    nextc = {}
    for b in bridges:
        d = b['start_distance']
        occ = {
            'L': edge_map.get(b['left'], []), 'R': edge_map.get(b['right'], []),
            'rcL': edge_map.get(rc(b['left']), []), 'rcR': edge_map.get(rc(b['right']), [])
        }
        cands = set()
        for first_label, second_label in (('L', 'R'), ('rcR', 'rcL')):
            for c1, o1 in occ[first_label]:
                for c2, o2 in occ[second_label]:
                    if c1 != c2 and (cycle_len - o1 + o2) == d:
                        cands.add((c1, c2))
                    elif c1 == c2 and o2 > o1 and (o2 - o1) == d:
                        pass  # same-block constraint; does not order cycles
        if len(cands) != 1:
            raise RuntimeError(f'circular bloom: bridge ambiguous {cands}')
        c1, c2 = next(iter(cands))
        if c1 in nextc and nextc[c1] != c2:
            raise RuntimeError('circular bloom: conflicting bridge order')
        nextc[c1] = c2
    if len(nextc) != ncyc:
        raise RuntimeError('circular bloom: incomplete cycle order')
    order = []; cur = 0
    for _ in range(ncyc):
        order.append(cur); cur = nextc[cur]
    if cur != 0 or len(set(order)) != ncyc:
        raise RuntimeError('circular bloom: cycle graph not a single ring')
    anchor_occ = edge_map.get(anchor, [])
    if len(anchor_occ) != 1:
        raise RuntimeError('circular bloom: anchor not unique')
    ac, ao = anchor_occ[0]
    idx = order.index(ac)
    walk = list(cycles[ac][ao:])
    for j in range(1, ncyc):
        walk += list(cycles[order[(idx+j) % ncyc]])
    walk += list(cycles[ac][:ao])
    if len(walk) != L:
        raise RuntimeError('circular bloom: wrong walk length')
    sequence = ''.join(e[0] for e in walk)
    # verify canonical kmer multiset
    kmc = collections.Counter()
    circ = sequence + sequence
    for i in range(L):
        w = circ[i:i+k]
        kmc[min(w, rc(w))] += 1
    if kmc != mult:
        raise RuntimeError('circular bloom: recovered sequence does not match read counts')
    return sequence

def solve_unwritten_parities(hdr, files):
    obj = json.loads(files['parity-card.json'])
    w = obj['width']; n = w*w
    known = {int(k): v for k, v in obj['known'].items()}
    pars = obj['parities']; checksum = obj['checksum']
    unknown = [i for i in range(n) if i not in known]
    uid = {cell: j for j, cell in enumerate(unknown)}
    m = len(unknown)
    M = []
    for peq in pars:
        rhs = peq['parity']; mask = 0
        for cell in peq['cells']:
            if cell in known: rhs ^= known[cell]
            else: mask ^= 1 << uid[cell]
        M.append(mask | (rhs << m))
    M = list(dict.fromkeys(M))
    row = 0; pivcols = []
    for col in range(m):
        sel = None
        for r in range(row, len(M)):
            if (M[r] >> col) & 1:
                sel = r; break
        if sel is None: continue
        M[row], M[sel] = M[sel], M[row]
        for r in range(len(M)):
            if r != row and ((M[r] >> col) & 1):
                M[r] ^= M[row]
        pivcols.append(col); row += 1
    if row != m:
        raise RuntimeError('unwritten parities: underdetermined')
    for r in range(row, len(M)):
        if (M[r] & ((1 << m) - 1)) == 0 and ((M[r] >> m) & 1):
            raise RuntimeError('unwritten parities: inconsistent')
    sol = [0]*m
    for r, col in enumerate(pivcols):
        sol[col] = (M[r] >> m) & 1
    bits = [None]*n
    for i, v in known.items(): bits[i] = v
    for cell, val in zip(unknown, sol): bits[cell] = val
    ans = ''.join(str(b) for b in bits)
    if (zlib.crc32(ans.encode()) & 0xffffffff) != checksum:
        raise RuntimeError('unwritten parities: checksum mismatch')
    return ans

def solve_factory_interlock(hdr, files):
    obj = json.loads(files['job-shop.json'])
    jobs = obj['jobs']; M = obj['machines']; n = len(jobs); ops_per = len(jobs[0])
    rem_job = [[0]*(ops_per+1) for _ in range(n)]
    for i in range(n):
        s = 0
        for p in range(ops_per-1, -1, -1):
            s += jobs[i][p][1]; rem_job[i][p] = s
    rem_jm = [[[0]*M for _ in range(ops_per+1)] for _ in range(n)]
    for i in range(n):
        for p in range(ops_per+1):
            arr = [0]*M
            for q in range(p, ops_per):
                m, d = jobs[i][q]; arr[m] += d
            rem_jm[i][p] = arr
    def lb(prog, J, MR):
        lbv = 0
        for i in range(n):
            v = J[i] + rem_job[i][prog[i]]
            if v > lbv: lbv = v
        for m in range(M):
            rem = sum(rem_jm[i][prog[i]][m] for i in range(n))
            v = MR[m] + rem
            if v > lbv: lbv = v
        return lbv
    def greedy_rule(rule):
        prog = [0]*n; J = [0]*n; MR = [0]*M; seq = []
        for _ in range(n*ops_per):
            cand = []
            for i in range(n):
                if prog[i] >= ops_per: continue
                m, d = jobs[i][prog[i]]
                st = max(J[i], MR[m]); comp = st + d
                if rule == 'ect': key = (comp, i)
                elif rule == 'est': key = (st, comp, i)
                elif rule == 'dur': key = (-d, comp, i)
                else: key = (MR[m], comp, i)
                cand.append((key, i, m, comp))
            cand.sort()
            _, i, m, comp = cand[0]
            seq.append(i); prog[i] += 1; J[i] = comp; MR[m] = comp
        return max(J), seq
    best_mk = 10**9; best_seq = None
    for rule in ('ect', 'est', 'dur', 'mw'):
        mk, sq = greedy_rule(rule)
        if mk < best_mk:
            best_mk = mk; best_seq = sq
    holder = [best_mk, best_seq]
    prog = [0]*n; J = [0]*n; MR = [0]*M; seq = []
    def dfs():
        if lb(prog, J, MR) >= holder[0]: return
        if len(seq) == n*ops_per:
            mk = max(max(J), max(MR))
            if mk < holder[0]:
                holder[0] = mk; holder[1] = seq.copy()
            return
        cand = []
        for i in range(n):
            if prog[i] >= ops_per: continue
            m, d = jobs[i][prog[i]]
            st = max(J[i], MR[m]); comp = st + d
            cand.append((comp, i, m, comp))
        cand.sort()
        for comp, i, m, comp2 in cand:
            if prog[i] >= ops_per: continue
            m2, d2 = jobs[i][prog[i]]
            st2 = max(J[i], MR[m2]); comp2 = st2 + d2
            oldj = J[i]; oldm = MR[m2]; oldp = prog[i]
            prog[i] += 1; J[i] = comp2; MR[m2] = comp2; seq.append(i)
            if lb(prog, J, MR) < holder[0]:
                dfs()
            seq.pop(); prog[i] = oldp; J[i] = oldj; MR[m2] = oldm
    dfs()
    opt = holder[0]
    memo = {}
    def feasible(prog, J, MR):
        key = (tuple(prog), tuple(J), tuple(MR))
        if key in memo: return memo[key]
        if lb(prog, J, MR) > opt:
            memo[key] = False; return False
        if all(p == ops_per for p in prog):
            res = max(max(J), max(MR)) <= opt
            memo[key] = res; return res
        cand = []
        for i in range(n):
            if prog[i] >= ops_per: continue
            m, d = jobs[i][prog[i]]
            st = max(J[i], MR[m]); comp = st + d
            cand.append((comp, i, m, comp))
        cand.sort()
        for comp, i, m, comp2 in cand:
            oldj = J[i]; oldm = MR[m]
            prog[i] += 1; J[i] = comp2; MR[m] = comp2
            if feasible(prog, J, MR):
                prog[i] -= 1; J[i] = oldj; MR[m] = oldm
                memo[key] = True; return True
            prog[i] -= 1; J[i] = oldj; MR[m] = oldm
        memo[key] = False; return False
    prog = [0]*n; J = [0]*n; MR = [0]*M
    feasible(prog, J, MR)
    prog = [0]*n; J = [0]*n; MR = [0]*M; seq = []
    while any(p < ops_per for p in prog):
        chosen = None
        for i in range(n):
            if prog[i] >= ops_per: continue
            m, d = jobs[i][prog[i]]
            st = max(J[i], MR[m]); comp = st + d
            oldj = J[i]; oldm = MR[m]
            prog[i] += 1; J[i] = comp; MR[m] = comp
            if lb(prog, J, MR) <= opt and feasible(prog, J, MR):
                chosen = i; seq.append(i); break
            prog[i] -= 1; J[i] = oldj; MR[m] = oldm
        if chosen is None:
            raise RuntimeError('factory interlock: reconstruction failed')
    return f"{opt}|" + ','.join(map(str, seq))

def solve_state_echo(hdr, files):
    from z3 import Int, Solver, Or, And, sat
    obj = json.loads(files['compound-traces.json'])
    rec = json.loads(files['recording.json'])
    states = obj['states']; symbols = obj['input_symbols']; traces = obj['traces']
    n = len(states); m = len(symbols)
    sidx = {s: i for i, s in enumerate(states)}
    aidx = {c: i for i, c in enumerate(symbols)}
    out = [[None]*m for _ in range(n)]
    for t in traces:
        s = sidx[t['start']]; a = aidx[t['inputs'][0]]; o = t['outputs'][0]
        if out[s][a] is None: out[s][a] = o
        elif out[s][a] != o:
            raise RuntimeError('state echo: conflicting output')
    for row in out:
        if any(x is None for x in row):
            raise RuntimeError('state echo: incomplete output table')
    # unique trusted compound experiments
    by = {}
    for t in traces:
        key = (t['start'], t['inputs'])
        if key not in by:
            by[key] = t
    uniq = list(by.values())
    solver = Solver()
    nxt = [[Int(f'n_{s}_{a}') for a in range(m)] for s in range(n)]
    for s in range(n):
        for a in range(m):
            solver.add(nxt[s][a] >= 0, nxt[s][a] < n)
    for ti, t in enumerate(uniq):
        L = len(t['inputs'])
        p = [Int(f'p_{ti}_{j}') for j in range(L+1)]
        solver.add(p[0] == sidx[t['start']], p[L] == sidx[t['end']])
        for j in range(1, L):
            solver.add(p[j] >= 0, p[j] < n)
        for step in range(0, L):
            a = aidx[t['inputs'][step]]; o = t['outputs'][step]
            prev = p[step]; cur = p[step+1]
            solver.add(Or([And(prev == s, nxt[s][a] == cur) for s in range(n)]))
            if step != 1:
                allowed = [s for s in range(n) if out[s][a] == o]
                if not allowed:
                    solver.add(False)
                else:
                    solver.add(Or([prev == s for s in allowed]))
    if solver.check() != sat:
        raise RuntimeError('state echo: unsat')
    model = solver.model()
    nv = [[model.eval(nxt[s][a]).as_long() for a in range(m)] for s in range(n)]
    # decode recording
    curr = sidx[rec['initial']]; chars = []
    for o in rec['encoded']:
        matches = [a for a in range(m) if out[curr][a] == o]
        if len(matches) != 1:
            raise RuntimeError('state echo: decode ambiguity')
        a = matches[0]; chars.append(symbols[a]); curr = nv[curr][a]
    instream = ''.join(chars)
    if curr != sidx[rec['terminal']]:
        raise RuntimeError('state echo: terminal mismatch')
    if (zlib.crc32(instream.encode()) & 0xffffffff) != rec['crc32']:
        raise RuntimeError('state echo: crc mismatch')
    lines = []
    for s in sorted(range(n), key=lambda i: states[i]):
        for a in range(m):
            lines.append(f"{states[s]},{symbols[a]},{out[s][a]},{states[nv[s][a]]}")
    table = '\n'.join(lines)
    digest = hashlib.sha256(table.encode()).hexdigest()
    return instream + '|' + digest

def solve_ghost_instrument(hdr, files):
    import random, numpy as np
    cal = json.loads(files['calibration.json'])
    A = json.loads(files['instrument-a.json']); B = json.loads(files['instrument-b.json'])
    # feature permutation from calibration pairs
    perm_counts = collections.Counter()
    for pair in cal['feature_pairs']:
        can = pair['canonical']; sb = pair['sensor_b']
        if len(set(can)) == len(can) and sorted(can) == sorted(sb):
            try:
                perm = tuple(can.index(v) for v in sb)
            except ValueError:
                continue
            if sorted(perm) == list(range(len(can))):
                perm_counts[perm] += 1
    if not perm_counts:
        raise RuntimeError('ghost instrument: no feature permutation')
    perm = list(perm_counts.most_common(1)[0][0])
    # gain and bias
    q = cal['quantum']; gc = cal['gain_calibration']
    best = None
    for g in cal['gain_options']:
        for b in range(cal['bias_bounds'][0], cal['bias_bounds'][1] + 1):
            cnt = 0
            for item in gc:
                pred = ((g * item['level'] + b) // q) * q
                if pred == item['reading']: cnt += 1
            if best is None or cnt > best[0]:
                best = (cnt, g, b)
    _, gain, bias = best
    rowsA = A['rows']; badA = A['bad_count']; rowsB = B['rows']; badB = B['bad_count']
    nA = len(rowsA); target_counts = {nA - badA, badA}
    # RANSAC for affine models
    rng = random.Random(0)
    known_models = {}
    trials = 0
    while len(known_models) < len(target_counts) and trials < 50000:
        trials += 1
        samp = rng.sample(rowsA, 9)
        X = np.array([[1] + r['features'] for r in samp], dtype=float)
        y = np.array([r['reading'] for r in samp], dtype=float)
        try:
            coef = np.linalg.solve(X, y)
        except np.linalg.LinAlgError:
            continue
        ci = np.rint(coef).astype(int)
        if np.max(np.abs(ci)) > 27: continue
        if np.max(np.abs(X @ ci - y)) > 1e-6: continue
        key = tuple(ci.tolist())
        if key in known_models: continue
        def model(x, c):
            return c[0] + sum(c[i+1]*x[i] for i in range(8))
        match_ids = [r['id'] for r in rowsA if model(r['features'], ci) == r['reading']]
        if len(match_ids) in target_counts:
            known_models[key] = len(match_ids)
    if len(known_models) < len(target_counts):
        raise RuntimeError('ghost instrument: models not found')
    def canon_B(featB):
        can = [None]*8
        for j, v in enumerate(featB): can[perm[j]] = v
        return can
    def reading_B(featB, coef):
        x = canon_B(featB)
        m = coef[0] + sum(coef[i+1]*x[i] for i in range(8))
        return ((gain*m + bias) // q) * q
    genuine = None
    for key in known_models:
        coef = list(key)
        rejB = sum(1 for r in rowsB if reading_B(r['features'], coef) != r['reading'])
        if rejB == badB:
            genuine = coef; break
    if genuine is None:
        raise RuntimeError('ghost instrument: genuine model not identified')
    rej = []
    for r in rowsA:
        pred = genuine[0] + sum(genuine[i+1]*r['features'][i] for i in range(8))
        if pred != r['reading']: rej.append(r['id'])
    for r in rowsB:
        if reading_B(r['features'], genuine) != r['reading']:
            rej.append(r['id'])
    rej = sorted(rej)
    return (','.join(map(str, genuine)) + '|' + ','.join(map(str, perm)) + '|' +
            f"{gain},{bias}|" + ','.join(rej))

def solve_last_logbook(hdr, files):
    amber = json.loads(files['amber.json'])['fragments']
    obs = json.loads(files['obsidian.json'])['fragments']
    H = json.loads(files['headers.json'])
    headers = H['headers']; terminal = H['terminal']; genesis = H['genesis']
    cal = H['clock_calibration']
    offsets = {}
    for med in ('amber', 'obsidian'):
        diffs = collections.Counter(c['trusted'] - c['raw'] for c in cal if c['medium'] == med)
        offsets[med] = diffs.most_common(1)[0][0]
    def group(frags, offset):
        by = collections.defaultdict(list)
        for f in frags:
            by[f['raw_time'] + offset].append(f['fragment'])
        return by
    AB = group(amber, offsets['amber']); OB = group(obs, offsets['obsidian'])
    valid = []
    for h in headers:
        t = h['time']; af = []; of = []
        for dt in range(-2, 3):
            af += AB.get(t + dt, []); of += OB.get(t + dt, [])
        a_list = list(dict.fromkeys(af)); o_list = list(dict.fromkeys(of))
        found = None
        for a in a_list:
            for b in o_list:
                payload = a + b
                s = f"{h['id']}|{h['sequence']}|{h['time']}|{payload}|{h['parent']}"
                if hashlib.sha256(s.encode()).hexdigest() == h['digest']:
                    found = payload; break
            if found is not None: break
        if found is not None:
            valid.append((h, found))
    bydig = collections.defaultdict(list)
    for h, p in valid:
        bydig[h['digest']].append((h, p))
    nrec = H['records']
    chain = []; curr = terminal
    for seqtar in range(nrec-1, -1, -1):
        cands = [(h, p) for h, p in bydig.get(curr, []) if h['sequence'] == seqtar]
        if not cands:
            raise RuntimeError(f'last logbook: missing sequence {seqtar}')
        h, p = cands[0]
        chain.append((h, p)); curr = h['parent']
    if curr != genesis:
        raise RuntimeError('last logbook: genesis mismatch')
    chain.reverse()
    if [h['sequence'] for h, p in chain] != list(range(nrec)):
        raise RuntimeError('last logbook: sequence order mismatch')
    ids = ','.join(h['id'] for h, p in chain)
    ph = hashlib.sha256(''.join(p for h, p in chain).encode()).hexdigest()
    return ids + '|' + ph

def solve_interaction_ghost(hdr, files):
    import random, numpy as np
    obj = json.loads(files['samples.json'])
    nf = obj['features']; bound = obj['bound']; corrupt = obj['corrupt_rows']; rows = obj['rows']
    nrows = len(rows); need = nrows - corrupt
    y = np.array([r['output'] for r in rows], dtype=float)
    rng = random.Random(0)
    for p, q in itertools.combinations(range(nf), 2):
        X = np.array([[1] + r['features'] + [r['features'][p] * r['features'][q]] for r in rows], dtype=float)
        for _ in range(3000):
            samp = rng.sample(range(nrows), nf + 2)
            Xs = X[samp]; ys = y[samp]
            try:
                coef = np.linalg.solve(Xs, ys)
            except np.linalg.LinAlgError:
                continue
            ci = np.rint(coef).astype(int)
            if np.max(np.abs(ci)) > bound: continue
            if np.max(np.abs(Xs @ ci - ys)) > 1e-6: continue
            if ci[-1] == 0: continue
            matched = set()
            for r in rows:
                x = r['features']
                pred = int(ci[0] + sum(int(ci[i+1]) * x[i] for i in range(nf)) + int(ci[-1]) * x[p] * x[q])
                if pred == r['output']:
                    matched.add(r['id'])
            if len(matched) >= need:
                bad = sorted(set(r['id'] for r in rows) - matched)
                return (f"{p},{q}|" + ','.join(map(str, ci.tolist())) + '|' + ','.join(bad))
    raise RuntimeError('interaction ghost: model not found')

def solve_signed_road_register(hdr, files):
    import random, re
    obj = json.loads(files['observations.json'])
    cons = obj['constraints']; want = obj.get('answer_sha256')
    word2num = {'zero':0,'one':1,'two':2,'three':3,'four':4,'five':5,'six':6,'seven':7,'eight':8,'nine':9,'ten':10}
    m = re.search(r'Exactly (\w+) extra constraints', hdr.get('specification', ''))
    nbad = 6
    if m:
        w = m.group(1).lower()
        nbad = int(w) if w.isdigit() else word2num.get(w, 6)
    labels = sorted(set([a for a, b, d in cons] + [b for a, b, d in cons]))
    lidx = {l: i for i, l in enumerate(labels)}; n = len(labels)
    edges = [(lidx[a], lidx[b], d) for a, b, d in cons]
    need_sat = len(edges) - nbad
    rng = random.Random(0)
    for _ in range(20000):
        order = list(range(len(edges))); rng.shuffle(order)
        parent = list(range(n))
        def find(x):
            while parent[x] != x:
                parent[x] = parent[parent[x]]; x = parent[x]
            return x
        tree = []; comps = n
        for ei in order:
            u, v, d = edges[ei]
            ru, rv = find(u), find(v)
            if ru != rv:
                parent[ru] = rv; tree.append(ei); comps -= 1
                if comps == 1: break
        if comps != 1: continue
        adj = collections.defaultdict(list)
        for ei in tree:
            u, v, d = edges[ei]
            adj[u].append((v, d)); adj[v].append((u, -d))
        pos = [None]*n; pos[0] = 0; st = [0]
        while st:
            u = st.pop()
            for v, d in adj[u]:
                if pos[v] is None:
                    pos[v] = pos[u] + d; st.append(v)
        if any(x is None for x in pos): continue
        sat = sum(1 for u, v, d in edges if pos[v] - pos[u] == d)
        if sat < need_sat: continue
        order_idx = sorted(range(n), key=lambda i: (pos[i], labels[i]))
        asc = ','.join(labels[i] for i in order_idx)
        desc = ','.join(labels[i] for i in reversed(order_idx))
        if want is not None:
            if sha_str(asc) == want: return asc
            if sha_str(desc) == want: return desc
        else:
            return asc
    raise RuntimeError('signed road register: no consistent order found')

def solve_field_of_mirrors(hdr, files):
    import random, math
    bench = json.loads(files['bench.json'])
    mirrors = json.loads(files['mirrors.json'])
    tests = bench['register_tests']; regf = bench['register_faults']
    pmin, pmax = bench['prime_interval']
    def isprime(n):
        if n < 2: return False
        if n % 2 == 0: return n == 2
        for q in range(3, int(math.isqrt(n)) + 1, 2):
            if n % q == 0: return False
        return True
    bestp = None
    for p0 in range(pmin, pmax + 1):
        if not isprime(p0): continue
        cnt = sum(1 for a, b, c, res in tests if (a*b + c) % p0 == res)
        if cnt >= len(tests) - regf:
            if bestp is None or cnt > bestp[0]:
                bestp = (cnt, p0)
    if bestp is None:
        raise RuntimeError('field of mirrors: prime not found')
    p = bestp[1]
    cal = bench['tag_calibration']; tagf = bench['tag_faults']
    need_cal = len(cal) - tagf
    cand = collections.Counter()
    for i, j in itertools.combinations(range(len(cal)), 2):
        x1, t1 = cal[i]; x2, t2 = cal[j]
        if (x2 - x1) % p == 0: continue
        g = (t2 - t1) * pow(x2 - x1, -1, p) % p
        if g == 0: continue
        b = (t1 - g * x1) % p
        cnt = sum(1 for x, t in cal if (g*x + b) % p == t)
        if cnt >= need_cal:
            cand[(g, b)] += 1
    if not cand:
        raise RuntimeError('field of mirrors: affine calibration not found')
    (gain, bias), _ = cand.most_common(1)[0]
    invg = pow(gain, -1, p)
    rows = mirrors['rows']; deg = mirrors['degree']; ncorr = mirrors['corrupted_pairs']
    pts = []
    for r in rows:
        x = ((r['tag'] - bias) * invg) % p
        u, v = r['pair'][0] % p, r['pair'][1] % p
        pts.append((x, u, v))
    n = len(pts); need = n - ncorr
    def interp_mod(xs, ys):
        m = len(xs)
        A = [[pow(xs[i], j, p) for j in range(m)] + [ys[i] % p] for i in range(m)]
        for col in range(m):
            piv = None
            for r in range(col, m):
                if A[r][col] % p:
                    piv = r; break
            if piv is None: return None
            A[col], A[piv] = A[piv], A[col]
            inv = pow(A[col][col], p - 2, p)
            A[col] = [(v * inv) % p for v in A[col]]
            for r in range(m):
                if r != col and A[r][col] % p:
                    f = A[r][col]
                    A[r] = [(A[r][c] - f * A[col][c]) % p for c in range(m + 1)]
        return [A[i][m] % p for i in range(m)]
    def evalpoly(coef, x):
        r = 0
        for c in reversed(coef): r = (r*x + c) % p
        return r
    rng = random.Random(0)
    S = None
    for _ in range(20000):
        samp = rng.sample(range(n), deg + 1)
        xs = [pts[i][0] for i in samp]; ys = [(pts[i][1] + pts[i][2]) % p for i in samp]
        coef = interp_mod(xs, ys)
        if coef is None: continue
        if sum(1 for x, u, v in pts if evalpoly(coef, x) == (u + v) % p) >= need:
            S = coef; break
    if S is None:
        raise RuntimeError('field of mirrors: sum polynomial not found')
    P = None
    for _ in range(50000):
        samp = rng.sample(range(n), 2*deg + 1)
        xs = [pts[i][0] for i in samp]; ys = [(pts[i][1] * pts[i][2]) % p for i in samp]
        coef = interp_mod(xs, ys)
        if coef is None: continue
        if sum(1 for x, u, v in pts if evalpoly(coef, x) == (u * v) % p) >= need:
            P = coef; break
    if P is None:
        raise RuntimeError('field of mirrors: product polynomial not found')
    inliers = []; bad = []
    for idx, (x, u, v) in enumerate(pts):
        ok_s = evalpoly(S, x) == (u + v) % p
        ok_p = evalpoly(P, x) == (u * v) % p
        if ok_s and ok_p: inliers.append((idx, x, u, v))
        else: bad.append(idx)
    base = inliers[:deg + 1]
    xs_base = [q[1] for q in base]
    sols = set()
    for mask in range(1 << (deg + 1)):
        ys = []
        for j, q in enumerate(base):
            ys.append(q[3] if (mask >> j) & 1 else q[2])
        f = interp_mod(xs_base, ys)
        if f is None: continue
        f = f + [0] * (deg + 1 - len(f))
        g = [(S[j] - f[j]) % p for j in range(deg + 1)]
        if f[-1] == 0 or g[-1] == 0 or f[-1] == g[-1]:
            continue
        ok = True
        for idx, x, u, v in inliers:
            if {evalpoly(f, x), evalpoly(g, x)} != {u, v}:
                ok = False; break
        if ok:
            sols.add(tuple(f)); sols.add(tuple(g))
    if len(sols) < 2:
        raise RuntimeError('field of mirrors: factors not recovered')
    ss = sorted(sols)
    fvec, gvec = ss[0], ss[1]
    badx = sorted(pts[i][0] for i in bad)
    return (f"{p},{gain},{bias}|" + ','.join(map(str, fvec)) + '|' +
            ','.join(map(str, gvec)) + '|' + ','.join(map(str, badx)))

def solve_lane_permutation(hdr, files):
    card = json.loads(files['card.json'])
    width = card['width']; size = card['size']; want = card['archive_sha256']
    cal = []
    for oh, eh in card['calibration']:
        cal.append((list(bytes.fromhex(oh)), list(bytes.fromhex(eh))))
    perm = []; mask = []
    for j in range(width):
        best = None
        for i in range(width):
            c = collections.Counter(E[j] ^ O[i] for O, E in cal)
            m, cnt = c.most_common(1)[0]
            if best is None or cnt > best[0]:
                best = (cnt, i, m)
        perm.append(best[1]); mask.append(best[2])
    if sorted(perm) != list(range(width)):
        raise RuntimeError('lane permutation: non-bijective')
    lanes = [files[f'lanes/{j}.bin'] for j in range(width)]
    nwords = len(lanes[0])
    orig = bytearray()
    for w in range(nwords):
        word = [0]*width
        for j in range(width):
            word[perm[j]] = lanes[j][w] ^ mask[j]
        orig.extend(word)
    orig = bytes(orig[:size])
    if hashlib.sha256(orig).hexdigest() != want:
        raise RuntimeError('lane permutation: sha mismatch')
    return orig[256:256+48].decode()

def solve_calibration_film(hdr, files):
    import numpy as np
    card = json.loads(files['card.json'])
    b = files['film.ppm']
    off = b.find(b'\n255\n') + 5
    W = card['width']; H = card['height']; size = card['size']
    arr = np.frombuffer(b[off:], dtype=np.uint8).reshape(H, W, 3)
    protos = {}
    for entry in card['calibration']:
        s = sorted(entry['samples'])
        protos[entry['nibble']] = s[len(s)//2]
    # lookup each observed red value to nearest prototype
    lookup = {}
    for nib, proto in protos.items():
        for dv in (-1, 0, 1):
            lookup[proto + dv] = nib
    rows = []
    for r in range(H):
        row = [lookup[int(arr[r, c, 0])] for c in range(W)]
        s = card['row_left_shifts'][r]
        orig = [row[(i - s) % W] for i in range(W)]
        rows.append(orig)
    flat = [x for row in rows for x in row]
    data = bytes((flat[2*i] << 4) | flat[2*i+1] for i in range(len(flat)//2))[:size]
    if hashlib.sha256(data).hexdigest() != card['archive_sha256']:
        raise RuntimeError('calibration film: sha mismatch')
    return data[256:256+48].decode()

def solve_causal_order(hdr, files):
    obj = json.loads(files['chronology.json'])
    events = obj['events']; groups = obj['groups']; prec = obj['precedence']; want_crc = obj['order_crc32']
    n = len(events)
    prec_list = [tuple(p) for p in prec]
    cands = []
    for g in groups:
        mem = g['members']; k = len(mem)
        ranks = {m: i+1 for i, m in enumerate(sorted(mem))}
        rank_vec = [ranks[m] for m in mem]
        sols = []
        for comb in itertools.combinations(range(n), k):
            if sum(comb) != g['slot_sum']: continue
            for perm in itertools.permutations(comb):
                if sum(rank_vec[i]*perm[i] for i in range(k)) != g['weighted']: continue
                posmap = dict(zip(mem, perm))
                ok = True
                for a, b in prec_list:
                    if a in posmap and b in posmap and not posmap[a] < posmap[b]:
                        ok = False; break
                if ok:
                    sols.append(posmap)
        cands.append(sols)
    order = sorted(range(len(groups)), key=lambda gi: len(cands[gi]))
    pos = {}
    used_positions = set()
    solution = [None]
    def dfs(idx):
        if solution[0] is not None: return
        if idx == len(order):
            if len(pos) != n: return
            seq_ids = [None]*n
            for ev, p in pos.items(): seq_ids[p] = ev
            s = ','.join(seq_ids)
            if (zlib.crc32(s.encode()) & 0xffffffff) == want_crc:
                solution[0] = s
            return
        gi = order[idx]
        for ass in cands[gi]:
            if any(p in used_positions for p in ass.values()): continue
            ok = True
            for m, p in ass.items():
                for a, b in prec_list:
                    if a == m and b in pos and not p < pos[b]: ok = False; break
                    if b == m and a in pos and not pos[a] < p: ok = False; break
                if not ok: break
            if not ok: continue
            for m, p in ass.items():
                pos[m] = p; used_positions.add(p)
            dfs(idx + 1)
            for m, p in ass.items():
                del pos[m]; used_positions.discard(p)
            if solution[0] is not None: return
    dfs(0)
    if solution[0] is None:
        raise RuntimeError('causal order: no solution')
    return solution[0]

def solve_perspective_survey(hdr, files):
    import random, re
    import numpy as np
    from fractions import Fraction
    obj = json.loads(files['observations.json'])
    control = obj['control']; photo = obj['photograph']; want = obj.get('answer_sha256')
    pts = []
    for x, y, us, vs in control:
        fu = Fraction(us); fv = Fraction(vs)
        pts.append((x, y, fu.numerator, fu.denominator, fv.numerator, fv.denominator))
    mconst = re.search(r'constant (\d+)', hdr.get('specification', ''))
    D0 = int(mconst.group(1)) if mconst else 101
    def build_rows(p):
        x, y, pn, pd, vn, vd = p
        r1 = [pd*x, pd*y, pd, 0, 0, 0, -pn*x, -pn*y]; b1 = D0 * pn
        r2 = [0, 0, 0, vd*x, vd*y, vd, -vn*x, -vn*y]; b2 = D0 * vn
        return r1, b1, r2, b2
    def verify(si):
        a, b, c, d, e, f, g, h = map(int, si)
        matched = []
        for xi, yi, pn, pd, vn, vd in pts:
            D = g*xi + h*yi + D0
            if D != 0 and pd*(a*xi + b*yi + c) == pn*D and vd*(d*xi + e*yi + f) == vn*D:
                matched.append((xi, yi))
        return matched
    rng = random.Random(0)
    model = None
    for _ in range(20000):
        samp = rng.sample(range(len(pts)), 4)
        A = []; rhs = []
        for idx in samp:
            r1, b1, r2, b2 = build_rows(pts[idx])
            A.extend([r1, r2]); rhs.extend([b1, b2])
        try:
            sol = np.linalg.solve(np.array(A, dtype=float), np.array(rhs, dtype=float))
        except np.linalg.LinAlgError:
            continue
        si = np.rint(sol).astype(int)
        if np.max(np.abs(np.array(A) @ si - np.array(rhs))) > 1e-6:
            continue
        matched = verify(si)
        if len(matched) >= len(pts) - 5:
            model = si.tolist(); break
    if model is None:
        raise RuntimeError('perspective survey: homography not found')
    a, b, c, d, e, f, g, h = model
    fu = Fraction(photo[0]); fv = Fraction(photo[1])
    matches = []
    for xx in range(1, 12):
        for yy in range(1, 12):
            D = g*xx + h*yy + D0
            if D != 0 and Fraction(a*xx + b*yy + c, D) == fu and Fraction(d*xx + e*yy + f, D) == fv:
                matches.append((xx, yy))
    if len(matches) != 1:
        raise RuntimeError('perspective survey: source coordinate ambiguous')
    ans = f"{matches[0][0]},{matches[0][1]}"
    if want is not None and sha_str(ans) != want:
        raise RuntimeError('perspective survey: sha mismatch')
    return ans

def solve_projection_calc(hdr, files):
    from ortools.sat.python import cp_model
    obj = json.loads(files['projection.json'])
    w = obj['width']; h = obj['height']; maxc = obj['max_cell']
    rowtot = obj['row_totals']; coltot = obj['column_totals']
    meas = obj['measurements']; faults = obj['faults']
    n = w * h
    model = cp_model.CpModel()
    x = [model.NewIntVar(0, maxc, f'x{i}') for i in range(n)]
    for r in range(h):
        model.Add(sum(x[r*w + c] for c in range(w)) == rowtot[r])
    for c in range(w):
        model.Add(sum(x[r*w + c] for r in range(h)) == coltot[c])
    bad = []
    for mi, m in enumerate(meas):
        mask = m['mask']; reading = m['reading']
        expr = sum(mask[j] * x[j] for j in range(n) if mask[j] != 0)
        b = model.NewBoolVar(f'bad{mi}'); bad.append(b)
        mn = sum(mask[j] * maxc for j in range(n) if mask[j] < 0)
        mx = sum(mask[j] * maxc for j in range(n) if mask[j] > 0)
        M = max(abs(reading - mn), abs(mx - reading), 1)
        model.Add(expr - reading <= M * b)
        model.Add(reading - expr <= M * b)
    model.Minimize(sum(bad))
    solver = cp_model.CpSolver()
    solver.parameters.max_time_in_seconds = 120
    solver.parameters.num_search_workers = 8
    status = solver.Solve(model)
    if status not in (cp_model.OPTIMAL, cp_model.FEASIBLE):
        raise RuntimeError('projection calc: no solution')
    grid = [solver.Value(x[i]) for i in range(n)]
    mism = []
    for m in meas:
        val = sum(m['mask'][j] * grid[j] for j in range(n))
        if val != m['reading']:
            mism.append(m['id'])
    if len(mism) > faults:
        raise RuntimeError('projection calc: too many violations')
    gridstr = ''.join(str(v) for v in grid)
    return gridstr + '|' + ','.join(sorted(mism))

def solve_sequence_alignment(hdr, files):
    obj = json.loads(files['alignment.json'])
    a = obj['first']; b = obj['second']
    sub = obj['substitution']; dele = obj['deletion']; ins = obj['insertion']
    n = len(a); m = len(b)
    dp = [[None]*(m+1) for _ in range(n+1)]
    dp[0][0] = (0, '')
    for i in range(1, n+1):
        c, op = dp[i-1][0]
        dp[i][0] = (c + dele[a[i-1]], op + 'D')
    for j in range(1, m+1):
        c, op = dp[0][j-1]
        dp[0][j] = (c + ins[b[j-1]], op + 'I')
    for i in range(1, n+1):
        for j in range(1, m+1):
            cands = []
            c, op = dp[i-1][j-1]; cands.append((c + sub[a[i-1]][b[j-1]], op + 'M'))
            c, op = dp[i-1][j]; cands.append((c + dele[a[i-1]], op + 'D'))
            c, op = dp[i][j-1]; cands.append((c + ins[b[j-1]], op + 'I'))
            dp[i][j] = min(cands, key=lambda x: (x[0], x[1]))
    cost, ops = dp[n][m]
    return f"{cost}|{ops}"

def solve_differential_stream(hdr, files):
    card = json.loads(files['card.json'])
    size = card['size']; terminal = card['terminal_crc']; want = card['archive_sha256']
    valid = []
    for name, c in files.items():
        if not name.startswith('blocks/'): continue
        if len(c) < 12: continue
        seq, parent, plen, crc = struct.unpack('>HIHI', c[:12])
        if len(c) - 12 != plen: continue
        key = (parent ^ (seq * 41)) & 0xff
        prev = 0; plain = bytearray()
        for s in c[12:]:
            p = s ^ prev ^ key
            plain.append(p); prev = p
        if (zlib.crc32(plain) & 0xffffffff) == crc:
            valid.append((seq, parent, crc, bytes(plain)))
    chain = []
    seq = 0; prev_crc = 0
    while True:
        cands = [x for x in valid if x[0] == seq and x[1] == prev_crc]
        if not cands: break
        # dedupe identical payloads
        payloads = {x[3] for x in cands}
        if len(payloads) != 1:
            raise RuntimeError('differential stream: ambiguous replica')
        plain = next(iter(payloads))
        crc = cands[0][2]
        chain.append(plain)
        prev_crc = crc; seq += 1
        if crc == terminal: break
    stream = b''.join(chain)
    if len(stream) != size or prev_crc != terminal:
        raise RuntimeError('differential stream: incomplete chain')
    if hashlib.sha256(stream).hexdigest() != want:
        raise RuntimeError('differential stream: sha mismatch')
    return stream[256:256+48].decode()

def solve_nonlinear_parity(hdr, files):
    import random
    obj = json.loads(files['logic-samples.json'])
    w = obj['width']; deg = obj['algebraic_degree_bound']
    examples = obj['examples']; ct = obj['ciphertext']; want_crc = obj['crc32']
    mons = [()]
    for d in range(1, deg + 1):
        mons += list(itertools.combinations(range(w), d))
    def featmask(x):
        m = 0
        for idx, mon in enumerate(mons):
            val = 1
            for i in mon:
                val &= (x >> i) & 1
            if val: m |= 1 << idx
        return m
    fm = [featmask(x) for x, _ in examples]
    yb = [[(y >> b) & 1 for _, y in examples] for b in range(w)]
    def gf2_solve(rows, n):
        M = rows[:]
        row = 0; piv = []
        for col in range(n):
            sel = None
            for r in range(row, len(M)):
                if (M[r] >> col) & 1:
                    sel = r; break
            if sel is None: continue
            M[row], M[sel] = M[sel], M[row]
            for r in range(len(M)):
                if r != row and ((M[r] >> col) & 1):
                    M[r] ^= M[row]
            piv.append(col); row += 1
        if row < n: return None
        for r in range(row, len(M)):
            if (M[r] & ((1 << n) - 1)) == 0 and ((M[r] >> n) & 1):
                return None
        sol = 0
        for r, col in enumerate(piv):
            if (M[r] >> n) & 1:
                sol |= 1 << col
        return sol
    rng = random.Random(0)
    mlen = len(mons)
    coeffs = []
    for bit in range(w):
        ys = yb[bit]; best_cnt = -1; best_c = None
        for _ in range(3000):
            samp = rng.sample(range(len(examples)), mlen)
            sol = gf2_solve([fm[i] | (ys[i] << mlen) for i in samp], mlen)
            if sol is None: continue
            cnt = sum(1 for i in range(len(examples)) if (bin(fm[i] & sol).count('1') & 1) == ys[i])
            if cnt > best_cnt:
                best_cnt = cnt; best_c = sol
        coeffs.append(best_c)
    size = 1 << w
    perm = []
    for x in range(size):
        m = featmask(x); out = 0
        for bit, c in enumerate(coeffs):
            if bin(m & c).count('1') & 1:
                out |= 1 << bit
        perm.append(out)
    if len(set(perm)) != size:
        raise RuntimeError('nonlinear parity: not a permutation')
    inv = [None]*size
    for x, y in enumerate(perm): inv[y] = x
    pt = bytes(inv[c] for c in ct)
    if (zlib.crc32(pt) & 0xffffffff) != want_crc:
        raise RuntimeError('nonlinear parity: crc mismatch')
    msg = pt.decode('latin1')
    hexperm = ''.join(f'{v:02x}' for v in perm)
    return msg + '|' + hexperm

def solve_congruence_matrix(hdr, files):
    import random
    obj = json.loads(files['observations.json'])
    tables = obj['tables']; want = obj.get('answer_sha256')
    def solve_linear_mod(A, b, p):
        n = len(A)
        M = [[A[i][j] % p for j in range(n)] + [b[i] % p] for i in range(n)]
        for col in range(n):
            piv = None
            for r in range(col, n):
                if M[r][col] % p:
                    piv = r; break
            if piv is None: return None
            M[col], M[piv] = M[piv], M[col]
            inv = pow(M[col][col], p - 2, p)
            M[col] = [(v * inv) % p for v in M[col]]
            for r in range(n):
                if r != col and M[r][col] % p:
                    f = M[r][col]
                    M[r] = [(M[r][c] - f * M[col][c]) % p for c in range(n + 1)]
        return [M[i][n] % p for i in range(n)]
    rng = random.Random(0)
    residues = []; mods = []
    for t in tables:
        p = t['p']; rows = t['rows']; need = len(rows) - 3
        found = None
        for _ in range(20000):
            samp = rng.sample(range(len(rows)), 5)
            A = [rows[i][:5] for i in samp]; b = [rows[i][5] for i in samp]
            sol = solve_linear_mod(A, b, p)
            if sol is None: continue
            cnt = sum(1 for r in rows if sum(r[j] * sol[j] for j in range(5)) % p == r[5] % p)
            if cnt >= need:
                found = sol; break
        if found is None:
            raise RuntimeError(f'congruence matrix: no solution mod {p}')
        residues.append(found); mods.append(p)
    M = 1
    for p in mods: M *= p
    vals = []
    for j in range(5):
        x = 0
        for r, p in zip([res[j] for res in residues], mods):
            Mi = M // p
            x = (x + r * Mi * pow(Mi, -1, p)) % M
        vals.append(x)
    ans = ','.join(map(str, vals))
    if want is not None and sha_str(ans) != want:
        raise RuntimeError('congruence matrix: sha mismatch')
    return ans

def solve_interference_spectrum(hdr, files):
    from ortools.sat.python import cp_model
    obj = json.loads(files['spectrum-graph.json'])
    edges = obj['edges']; costs = obj['costs']
    n = len(costs); ncolors = len(costs[0])
    m = cp_model.CpModel()
    c = [m.NewIntVar(0, ncolors-1, f'c{i}') for i in range(n)]
    for u, v in edges:
        m.Add(c[u] != c[v])
    costvars = []
    for i in range(n):
        cv = m.NewIntVar(min(costs[i]), max(costs[i]), f'cost{i}')
        m.AddElement(c[i], costs[i], cv)
        costvars.append(cv)
    BIG = ncolors ** n
    m.Minimize(sum(costvars[i] * BIG for i in range(n)) +
               sum(c[i] * (ncolors ** (n-1-i)) for i in range(n)))
    solver = cp_model.CpSolver()
    solver.parameters.max_time_in_seconds = 120
    solver.parameters.num_search_workers = 8
    status = solver.Solve(m)
    if status not in (cp_model.OPTIMAL, cp_model.FEASIBLE):
        raise RuntimeError('interference spectrum: no solution')
    vec = [solver.Value(c[i]) for i in range(n)]
    tc = sum(costs[i][vec[i]] for i in range(n))
    return f"{tc}|" + ''.join(str(v) for v in vec)

def solve_archive_of_echoes(hdr, files):
    card = json.loads(files['directory-card.json'])
    blocks = card['blocks']; terminal = card['terminal_crc32']; want_sha = card['archive_sha256']
    cands = []
    for name in sorted(files):
        if not name.startswith('fragments/'): continue
        c = files[name]
        if len(c) < 8: continue
        parses = []
        parent = c[0]; ordinal = c[1]
        plen = struct.unpack('<H', c[2:4])[0]
        crc = struct.unpack('<I', c[4:8])[0]
        if 8 + plen == len(c):
            parses.append(('A', parent, ordinal, crc, c[8:]))
        crc = struct.unpack('>I', c[:4])[0]; ordinal = c[4]; parent = c[5]
        plen = struct.unpack('>H', c[6:8])[0]
        if 8 + plen == len(c):
            parses.append(('B', parent, ordinal, crc, c[8:]))
        for rev, parent, ordinal, crc, payload in parses:
            key = (parent ^ (ordinal * 29)) & 0xff
            un = bytes(b ^ key for b in payload)
            if len(un) % 2: continue
            runs = []; ok = True
            for i in range(0, len(un), 2):
                if rev == 'A': cnt, val = un[i], un[i+1]
                else: val, cnt = un[i], un[i+1]
                if cnt == 0: ok = False; break
                runs.append((cnt, val))
            if not ok: continue
            plain = bytearray(); prev = 0
            for cnt, val in runs:
                for _ in range(cnt):
                    p = val ^ prev; plain.append(p); prev = p
            if (zlib.crc32(plain) & 0xffffffff) == crc:
                cands.append({'file': name, 'parent': parent, 'ordinal': ordinal,
                              'crc': crc, 'plain': bytes(plain)})
    by_ord = collections.defaultdict(list)
    for x in cands: by_ord[x['ordinal']].append(x)
    result = [None]
    def dfs(pos, prev_crc, chain_plain):
        if result[0] is not None: return
        if pos == blocks:
            if prev_crc == terminal:
                raw = b''.join(chain_plain)
                if hashlib.sha256(raw).hexdigest() == want_sha:
                    result[0] = raw
            return
        want_parent = 0 if pos == 0 else (prev_crc & 0xff)
        for x in by_ord.get(pos % 8, []):
            if x['parent'] != want_parent: continue
            if pos == blocks - 1 and x['crc'] != terminal: continue
            chain_plain.append(x['plain'])
            dfs(pos + 1, x['crc'], chain_plain)
            chain_plain.pop()
            if result[0] is not None: return
    dfs(0, 0, [])
    if result[0] is None:
        raise RuntimeError('archive of echoes: no genuine chain')
    return result[0].decode('latin1')

def solve_relative_datum(hdr, files):
    import random, numpy as np
    rc = json.loads(files['relative-control.json'])
    br = json.loads(files['beacon-ranges.json'])
    frames = rc['frames']; global_frame = rc['global_frame']
    scales = rc['scales']; genuine = rc['genuine_per_pair']; ties = rc['ties']
    stations = br['stations']; bounds = br['bounds']; genuine_ranges = br['genuine_ranges']
    bypair = collections.defaultdict(list)
    for t in ties:
        bypair[tuple(sorted((t['a'], t['b'])))].append(t)
    def apply_T(T, pt):
        if T is None: return tuple(pt)
        perm, signs, scale, off = T
        return tuple(off[k] + signs[k]*scale*pt[perm[k]] for k in range(3))
    def fit_candidates(known_T, known_frame, recs):
        cands = []
        for perm in itertools.permutations(range(3)):
            for signs in itertools.product((1, -1), repeat=3):
                for s in scales:
                    off_list = []
                    counts = collections.Counter()
                    for t in recs:
                        if t['a'] == known_frame:
                            lk = t['a_local']; lu = t['b_local']
                        else:
                            lk = t['b_local']; lu = t['a_local']
                        G = apply_T(known_T, lk)
                        o = tuple(G[k] - s*signs[k]*lu[perm[k]] for k in range(3))
                        off_list.append((t, o)); counts[o] += 1
                    if counts:
                        off, cnt = counts.most_common(1)[0]
                        if cnt >= genuine:
                            cands.append((cnt, (perm, signs, s, off)))
        cands.sort(key=lambda x: -x[0])
        return cands
    T = {global_frame: ((0, 1, 2), (1, 1, 1), 1, (0, 0, 0))}
    while len(T) < len(frames):
        progress = False
        for pair, recs in bypair.items():
            a, b = pair
            if (a in T) ^ (b in T):
                known = a if a in T else b
                unknown = b if a in T else a
                cands = fit_candidates(T[known], known, recs)
                if cands:
                    T[unknown] = cands[0][1]
                    progress = True
        if not progress:
            raise RuntimeError('relative datum: could not recover frame transforms')
    bad_ties = []
    for t in ties:
        ga = apply_T(T[t['a']], t['a_local'])
        gb = apply_T(T[t['b']], t['b_local'])
        if ga != gb:
            bad_ties.append(t['id'])
    # stations in global coordinates
    pts = []
    for st in stations:
        G = apply_T(T[st['frame']], st['local'])
        pts.append({'id': st['id'], 'G': G, 'r': st['squared_range']})
    rng = random.Random(0)
    candidates = {}
    for _ in range(3000):
        samp = rng.sample(range(len(pts)), 4)
        p0 = pts[samp[0]]; G0 = p0['G']; n0 = sum(x*x for x in G0); r0 = p0['r']
        A = []; rhs = []
        for idx in samp[1:]:
            p = pts[idx]; G = p['G']; nn = sum(x*x for x in G)
            A.append([2*(G[k] - G0[k]) for k in range(3)])
            rhs.append((nn - n0) - (p['r'] - r0))
        try:
            sol = np.linalg.solve(np.array(A, dtype=float), np.array(rhs, dtype=float))
        except np.linalg.LinAlgError:
            continue
        B = tuple(int(round(x)) for x in sol)
        if max(abs(sol[k] - B[k]) for k in range(3)) > 1e-6:
            continue
        matched = [p['id'] for p in pts if sum((p['G'][k] - B[k])**2 for k in range(3)) == p['r']]
        if len(matched) >= 4:
            candidates[B] = matched
    true_candidates = [(B, m) for B, m in candidates.items()
                       if len(m) == genuine_ranges and all(bounds[0] <= x <= bounds[1] for x in B)]
    if len(true_candidates) != 1:
        raise RuntimeError('relative datum: true beacon ambiguous')
    trueB, matched_true = true_candidates[0]
    all_ids = set(p['id'] for p in pts)
    bad_ranges = sorted(all_ids - set(matched_true))
    return (f"{trueB[0]},{trueB[1]},{trueB[2]}|" +
            ','.join(sorted(bad_ties)) + '|' + ','.join(bad_ranges))

def solve_network_projection(hdr, files):
    import random, numpy as np
    obj = json.loads(files['network.json'])
    nodes = obj['nodes']; cal = obj['label_calibration']
    probes = obj['probe_tests']; maxcorr = obj['max_corrupt_per_channel']
    n = len(nodes)
    perm_counts = collections.Counter()
    for can, exp in cal:
        if len(can) != n or len(set(can)) != n: continue
        if sorted(can) != sorted(exp): continue
        try:
            perm = tuple(can.index(v) for v in exp)
        except ValueError:
            continue
        if sorted(perm) == list(range(n)):
            perm_counts[perm] += 1
    if not perm_counts:
        raise RuntimeError('network projection: no calibration permutation')
    perm = list(perm_counts.most_common(1)[0][0])
    # unpermute measured vectors to canonical order
    Y = []
    for tr in probes:
        y = [None]*n
        for j, v in enumerate(tr['measured']):
            y[perm[j]] = v
        Y.append(y)
    X = np.array([tr['probe'] for tr in probes], dtype=float)
    nprobes = len(probes); need = nprobes - maxcorr
    rng = random.Random(0)
    A = np.zeros((n, n), dtype=int)
    for i in range(n):
        y = np.array([Y[t][i] for t in range(nprobes)], dtype=float)
        best = None; best_cnt = -1; found = None
        for _ in range(5000):
            samp = rng.sample(range(nprobes), n)
            Xs = X[samp]; ys = y[samp]
            try:
                sol = np.linalg.solve(Xs, ys)
            except np.linalg.LinAlgError:
                continue
            ai = np.rint(sol).astype(int)
            if np.max(np.abs(Xs @ ai - ys)) > 1e-6:
                continue
            if any(v not in (0, 1) for v in ai):
                continue
            pred = X @ ai
            cnt = int(np.sum(np.abs(pred - y) < 1e-6))
            if cnt > best_cnt:
                best_cnt = cnt; best = ai.copy()
            if cnt >= need:
                found = ai.copy(); break
        if found is None:
            found = best
        if found is None or best_cnt < need:
            raise RuntimeError('network projection: row not recovered')
        A[i] = found
    if not np.array_equal(A, A.T) or np.any(np.diag(A) != 0):
        raise RuntimeError('network projection: invalid adjacency')
    edges = []
    for i in range(n):
        for j in range(i+1, n):
            if A[i, j]:
                edges.append(f"{nodes[i]}>{nodes[j]}")
    edges.sort()
    return ','.join(edges) + '|' + ','.join(map(str, perm))

def solve_composite_register(hdr, files):
    import random, re
    obj = json.loads(files['observations.json'])
    p = obj['p']; probes = obj['probes']; target = obj['target']; want = obj.get('answer_sha256')
    din = len(probes[0][0]); dout = len(probes[0][1])
    word2num = {'zero':0,'one':1,'two':2,'three':3,'four':4,'five':5,'six':6,'seven':7,'eight':8,'nine':9,'ten':10}
    m = re.search(r'([A-Za-z0-9]+) probe exports have one erroneous cell', hdr.get('specification', ''))
    nerr = 5
    if m:
        w = m.group(1).lower()
        nerr = int(w) if w.isdigit() else word2num.get(w, 5)
    need = len(probes) - nerr
    def solve_mod(A, b, mod):
        n = len(A)
        M = [[A[i][j] % mod for j in range(n)] + [b[i] % mod] for i in range(n)]
        for col in range(n):
            piv = None
            for r in range(col, n):
                if M[r][col] % mod:
                    piv = r; break
            if piv is None: return None
            M[col], M[piv] = M[piv], M[col]
            inv = pow(M[col][col], mod - 2, mod)
            M[col] = [(v * inv) % mod for v in M[col]]
            for r in range(n):
                if r != col and M[r][col] % mod:
                    f = M[r][col]
                    M[r] = [(M[r][c] - f * M[col][c]) % mod for c in range(n + 1)]
        return [M[i][n] % mod for i in range(n)]
    rng = random.Random(0)
    coeffs = []
    for j in range(dout):
        best = None; best_cnt = -1; found = None
        for _ in range(5000):
            samp = rng.sample(range(len(probes)), din + 1)
            A = [[1] + probes[i][0] for i in samp]
            b = [probes[i][1][j] % p for i in samp]
            sol = solve_mod(A, b, p)
            if sol is None: continue
            cnt = sum(1 for inp, out in probes
                      if (sol[0] + sum(sol[k+1] * inp[k] for k in range(din))) % p == out[j] % p)
            if cnt > best_cnt:
                best_cnt = cnt; best = sol
            if cnt >= need:
                found = sol; break
        if found is None: found = best
        if found is None or best_cnt < need:
            raise RuntimeError('composite register: output row not recovered')
        coeffs.append(found)
    M = [[coeffs[r][c+1] % p for c in range(din)] for r in range(dout)]
    bvec = [coeffs[r][0] % p for r in range(dout)]
    vals = []
    for y in target:
        z = [(y[r] - bvec[r]) % p for r in range(dout)]
        x = solve_mod(M, z, p)
        if x is None:
            raise RuntimeError('composite register: non-invertible map')
        vals.extend(x)
    while vals and vals[-1] == 0:
        vals.pop()
    if any(v >= 256 for v in vals):
        raise RuntimeError('composite register: non-byte value')
    msg = bytes(vals).decode('latin1')
    if want is not None and hashlib.sha256(bytes(vals)).hexdigest() != want and sha_str(msg) != want:
        raise RuntimeError('composite register: sha mismatch')
    return msg

def solve_circular_multiplication(hdr, files):
    obj = json.loads(files['observations.json'])
    p = obj['p']; probes = obj['probes']; target = obj['target']; want = obj.get('answer_sha256')
    n = len(probes[0][0])
    rows = []
    for x, y in probes:
        for i in range(n):
            rows.append([x[(i-j) % n] % p for j in range(n)] + [y[i] % p])
    M = [row[:] for row in rows]
    rank = 0; piv = []
    for col in range(n):
        pivrow = None
        for r in range(rank, len(M)):
            if M[r][col] % p:
                pivrow = r; break
        if pivrow is None: continue
        M[rank], M[pivrow] = M[pivrow], M[rank]
        inv = pow(M[rank][col], p - 2, p)
        M[rank] = [(v * inv) % p for v in M[rank]]
        for r in range(len(M)):
            if r != rank and M[r][col] % p:
                f = M[r][col]
                M[r] = [(M[r][c] - f * M[rank][c]) % p for c in range(n + 1)]
        piv.append(col); rank += 1
    if rank != n:
        raise RuntimeError('circular multiplication: kernel not determined')
    h = [0]*n
    for r, col in enumerate(piv):
        h[col] = M[r][n] % p
    A = [[h[(i-k) % n] % p for k in range(n)] for i in range(n)]
    # invert A mod p
    aug = [A[i][:] + [1 if i == j else 0 for j in range(n)] for i in range(n)]
    for col in range(n):
        pivrow = None
        for r in range(col, n):
            if aug[r][col] % p:
                pivrow = r; break
        if pivrow is None:
            raise RuntimeError('circular multiplication: kernel not invertible')
        aug[col], aug[pivrow] = aug[pivrow], aug[col]
        inv = pow(aug[col][col], p - 2, p)
        aug[col] = [(v * inv) % p for v in aug[col]]
        for r in range(n):
            if r != col and aug[r][col] % p:
                f = aug[r][col]
                aug[r] = [(aug[r][c] - f * aug[col][c]) % p for c in range(2*n)]
    Ainv = [aug[i][n:] for i in range(n)]
    vals = []
    for y in target:
        x = [sum(Ainv[i][k] * y[k] for k in range(n)) % p for i in range(n)]
        vals.extend(x)
    while vals and vals[-1] == 0:
        vals.pop()
    if any(v >= 256 for v in vals):
        raise RuntimeError('circular multiplication: non-byte value')
    msg_bytes = bytes(vals)
    if want is not None and hashlib.sha256(msg_bytes).hexdigest() != want and sha_str(msg_bytes.decode('latin1')) != want:
        raise RuntimeError('circular multiplication: sha mismatch')
    return msg_bytes.decode('latin1')

def solve_meridian_ash(hdr, files):
    import random, numpy as np
    cp = json.loads(files['control-points.json'])
    sv = json.loads(files['surveys.json'])
    scales = cp['scales']; valid = cp['valid_per_frame']; ties = cp['ties']
    stations = sv['stations']; validr = sv['valid_ranges']; limit = sv['limit']
    byframe = collections.defaultdict(list)
    for t in ties:
        byframe[t['frame']].append(t)
    signed = []
    for perm in itertools.permutations(range(2)):
        for signs in itertools.product((1, -1), repeat=2):
            signed.append((perm, signs))
    T = {}
    for f, recs in byframe.items():
        cands = []
        for perm, signs in signed:
            for s in scales:
                offs = []
                for t in recs:
                    l = t['local']; g = t['global']
                    o = tuple(g[k] - s*signs[k]*l[perm[k]] for k in range(2))
                    offs.append((t, o))
                counts = collections.Counter(o for _, o in offs)
                for o, cnt in counts.items():
                    if cnt >= valid:
                        cands.append((cnt, perm, signs, s, o))
        if not cands:
            raise RuntimeError(f'meridian ash: no transform for {f}')
        cands.sort(key=lambda x: -x[0])
        cnt, perm, signs, s, o = cands[0]
        T[f] = (perm, signs, s, o)
    def applyT(f, loc):
        perm, signs, s, o = T[f]
        return tuple(o[k] + signs[k]*s*loc[perm[k]] for k in range(2))
    bad_ties = []
    for t in ties:
        if applyT(t['frame'], t['local']) != tuple(t['global']):
            bad_ties.append(t['id'])
    pts = []
    for st in stations:
        G = applyT(st['frame'], st['local'])
        pts.append({'id': st['id'], 'G': G, 'r': st['square_range']})
    rng = random.Random(0)
    found = {}
    for _ in range(5000):
        samp = rng.sample(range(len(pts)), 3)
        p0 = pts[samp[0]]; G0 = p0['G']; n0 = G0[0]**2 + G0[1]**2; r0 = p0['r']
        A = []; rhs = []
        for idx in samp[1:]:
            p = pts[idx]; G = p['G']; nn = G[0]**2 + G[1]**2
            A.append([2*(G[0]-G0[0]), 2*(G[1]-G0[1])])
            rhs.append((nn - n0) - (p['r'] - r0))
        try:
            sol = np.linalg.solve(np.array(A, dtype=float), np.array(rhs, dtype=float))
        except np.linalg.LinAlgError:
            continue
        B = tuple(int(round(x)) for x in sol)
        if max(abs(sol[k] - B[k]) for k in range(2)) > 1e-6:
            continue
        matched = [p['id'] for p in pts if (p['G'][0]-B[0])**2 + (p['G'][1]-B[1])**2 == p['r']]
        if len(matched) >= 4:
            found[B] = matched
    true_cands = [(B, m) for B, m in found.items()
                  if len(m) == validr and all(abs(x) <= limit for x in B)]
    if len(true_cands) != 1:
        raise RuntimeError('meridian ash: true beacon ambiguous')
    B, matched = true_cands[0]
    all_ids = set(p['id'] for p in pts)
    bad_ranges = sorted(all_ids - set(matched))
    return (f"{B[0]},{B[1]}|" + ','.join(sorted(bad_ties)) + '|' + ','.join(bad_ranges))

def solve_textile_codec(hdr, files):
    card = json.loads(files['archive-card.json'])
    cal = json.loads(files['codec-calibration.json'])
    possible = cal['possible_characters']; witnesses = cal['witnesses']
    parts = card['parts']; terminal = card['terminal_crc32']; want_sha = card['archive_sha256']
    table = [None]*len(possible)
    for w in witnesses:
        table[w['index']] = collections.Counter(w['observations']).most_common(1)[0][0]
    if any(x is None for x in table) or sorted(table) != sorted(possible):
        raise RuntimeError('textile codec: invalid MTF table')
    def inverse_bwt_rows(L):
        n = len(L); tbl = [b''] * n
        for _ in range(n):
            tbl = sorted(bytes([L[i]]) + tbl[i] for i in range(n))
        return tbl
    cands = collections.defaultdict(list)
    for fi in range(10000):
        name = f'weaves/{fi:03d}.dat'
        if name not in files: break
        b = files[name]
        if len(b) < 7: continue
        crc = int.from_bytes(b[:4], 'big')
        usize = int.from_bytes(b[4:6], 'big')
        parent = b[6]; runs = b[7:]
        if len(runs) % 2: continue
        pairs = [(runs[i], runs[i+1]) for i in range(0, len(runs), 2)]
        if any(c == 0 or ix >= len(table) for c, ix in pairs): continue
        idxs = []
        for c, ix in pairs: idxs.extend([ix] * c)
        if len(idxs) != usize: continue
        mtf = list(table); L = bytearray()
        for ix in idxs:
            ch = mtf.pop(ix); mtf.insert(0, ch); L.append(ch)
        for row in inverse_bwt_rows(L):
            if len(row) != usize: continue
            if not (len(row) >= 3 and row[2:3] == b'|' and row[:2].isdigit()): continue
            if (zlib.crc32(row) & 0xffffffff) != crc: continue
            if not all(32 <= c < 127 for c in row): continue
            chunk_idx = int(row[:2].decode())
            cands[chunk_idx].append({'file': name, 'crc': crc, 'parent': parent,
                                     'msg': row[3:].decode('latin1')})
    result = [None]
    def dfs(pos, prev_crc, msgs):
        if result[0] is not None: return
        if pos == parts:
            if prev_crc == terminal:
                msg = ''.join(msgs)
                if hashlib.sha256(msg.encode()).hexdigest() == want_sha:
                    result[0] = msg
            return
        want_parent = 0 if pos == 0 else (prev_crc & 0xff)
        for c in cands.get(pos, []):
            if c['parent'] != want_parent: continue
            if pos == parts - 1 and c['crc'] != terminal: continue
            msgs.append(c['msg'])
            dfs(pos + 1, c['crc'], msgs)
            msgs.pop()
            if result[0] is not None: return
    dfs(0, 0, [])
    if result[0] is None:
        raise RuntimeError('textile codec: no genuine chain')
    return result[0]

def solve_single_pass_itinerary(hdr, files):
    obj = json.loads(files['itinerary.json'])
    costs = obj['costs']; prec = obj['precedence']; n = len(costs)
    pred = [0]*n
    for a, b in prec:
        pred[b] |= 1 << a
    FULL = (1 << n) - 1
    start = 0; end = n - 1
    dp = {1 << start: {start: (0, (start,))}}
    for mask in range(1 << n):
        if mask not in dp: continue
        for last, (cost, path) in dp[mask].items():
            for j in range(n):
                if (mask >> j) & 1: continue
                c = costs[last][j]
                if c is None: continue
                if pred[j] & ~mask: continue
                if j == end and mask != (FULL ^ (1 << end)): continue
                nm = mask | (1 << j)
                nc = cost + c; np = path + (j,)
                nd = dp.setdefault(nm, {})
                old = nd.get(j)
                if old is None or nc < old[0] or (nc == old[0] and np < old[1]):
                    nd[j] = (nc, np)
    res = dp.get(FULL, {}).get(end)
    if res is None:
        raise RuntimeError('single-pass itinerary: no path')
    cost, path = res
    return f"{cost}|" + ','.join(map(str, path))

def solve_drifted_public_clocks(hdr, files):
    import math
    from fractions import Fraction
    obj = json.loads(files['observations.json'])
    ties = obj['tie_points']; targets = obj['targets']; want = obj.get('answer_sha256')
    by = collections.defaultdict(list)
    for c, t, y in ties:
        by[c].append((t, y))
    def solve3(pts):
        A = [[Fraction(t*t), Fraction(t), Fraction(1), Fraction(y)] for t, y in pts]
        for col in range(3):
            piv = None
            for r in range(col, 3):
                if A[r][col] != 0:
                    piv = r; break
            if piv is None: return None
            A[col], A[piv] = A[piv], A[col]
            inv = A[col][col]
            A[col] = [v / inv for v in A[col]]
            for r in range(3):
                if r != col and A[r][col] != 0:
                    f = A[r][col]
                    A[r] = [A[r][c] - f*A[col][c] for c in range(4)]
        return [A[i][3] for i in range(3)]
    models = {}
    for c, pts in by.items():
        best_cnt = -1; best_coef = None
        for comb in itertools.combinations(pts, 3):
            sol = solve3(comb)
            if sol is None: continue
            if any(x.denominator != 1 for x in sol): continue
            a, b, cc = [int(x) for x in sol]
            if a <= 0: continue
            cnt = sum(1 for t, y in pts if a*t*t + b*t + cc == y)
            if cnt > best_cnt:
                best_cnt = cnt; best_coef = (a, b, cc)
        if best_coef is None:
            raise RuntimeError('drifted public clocks: no quadratic fit')
        models[c] = best_coef
    refs = []
    for c, local in targets:
        a, b, cc = models[c]
        D = b*b - 4*a*(cc - local)
        roots = []
        if D >= 0:
            s = math.isqrt(D)
            if s*s == D:
                for sign in (1, -1):
                    num = -b + sign*s
                    den = 2*a
                    if num % den == 0:
                        t = num // den
                        if 0 <= t < 100000:
                            roots.append(t)
        roots = sorted(set(roots))
        if len(roots) != 1:
            raise RuntimeError('drifted public clocks: target root not unique')
        refs.append(roots[0])
    ans = ','.join(map(str, refs))
    if want is not None and sha_str(ans) != want:
        raise RuntimeError('drifted public clocks: sha mismatch')
    return ans

def solve_residue_chronicle(hdr, files):
    import random, math
    cap = json.loads(files['captures.json'])
    cal = json.loads(files['channel-calibration.json'])
    records = cap['records']; bit_limit = cap['bit_limit']; faults = cap['faults']; want_sha = cap['sha256']
    channels = cal['channels']; fpc = cal['faults_per_channel']
    calmap = {}
    for ch in channels:
        p = ch['modulus']; vecs = ch['test_vectors']; cid = ch['channel']
        best = None
        for i, j in itertools.combinations(range(len(vecs)), 2):
            x1, y1 = vecs[i]; x2, y2 = vecs[j]
            if (x2 - x1) % p == 0: continue
            g = (y2 - y1) * pow(x2 - x1, -1, p) % p
            if g == 0: continue
            b = (y1 - g*x1) % p
            cnt = sum(1 for x, y in vecs if (g*x + b) % p == y % p)
            if best is None or cnt > best[0]:
                best = (cnt, g, b)
        if best is None or best[0] < len(vecs) - fpc:
            raise RuntimeError('residue chronicle: calibration not recovered')
        calmap[cid] = (p, best[1], best[2])
    res = {}
    for r in records:
        cid = r['channel']; p, g, b = calmap[cid]
        val = (r['captured'] - b) * pow(g, -1, p) % p
        res[cid] = (p, val)
    chids = sorted(res)
    bound = 1 << bit_limit
    # choose sample size k such that any k-subset's modulus product exceeds bound
    primes_sorted = sorted(res[c][0] for c in chids)
    k = 0; prod = 1
    while k < len(primes_sorted) and prod <= bound:
        prod *= primes_sorted[k]; k += 1
    if prod <= bound:
        raise RuntimeError('residue chronicle: insufficient modulus product')
    byte_len = (bit_limit + 7) // 8
    rng = random.Random(0)
    for _ in range(100000):
        samp = rng.sample(chids, k)
        M = 1
        for c in samp: M *= res[c][0]
        if M <= bound: continue
        X = 0
        for c in samp:
            p, r = res[c]; Mi = M // p
            X = (X + r * Mi * pow(Mi, -1, p)) % M
        if X >= bound: continue
        mism = [c for c in chids if X % res[c][0] != res[c][1]]
        if len(mism) == faults and hashlib.sha256(X.to_bytes(byte_len, 'big')).hexdigest() == want_sha:
            return str(X) + '|' + ','.join(sorted(mism))
    raise RuntimeError('residue chronicle: integer not found')

def solve_drift_register(hdr, files):
    obj = json.loads(files['clock-register.json'])
    cal = obj['calibration']; events = obj['events']
    gains = obj['gain_options']; bmin, bmax = obj['bias_bounds']
    pmin, pmax = obj['step_period_bounds']; bad = obj['bad_per_device']
    bydev = collections.defaultdict(list)
    for c in cal:
        bydev[c['device']].append((c['reference'], c['raw']))
    params = {}
    for dev in sorted(bydev):
        recs = bydev[dev]; best = None
        for g in gains:
            for period in range(pmin, pmax + 1):
                counts = collections.Counter()
                for t, raw in recs:
                    b = raw - g*t - (t // period)
                    if bmin <= b <= bmax:
                        counts[b] += 1
                if counts:
                    b, cnt = counts.most_common(1)[0]
                    if cnt >= len(recs) - bad:
                        if best is None or cnt > best[0]:
                            best = (cnt, g, b, period)
        if best is None:
            raise RuntimeError(f'drift register: calibration failed for {dev}')
        params[dev] = (best[1], best[2], best[3])
    def invert(dev, raw):
        g, b, per = params[dev]
        def f(t): return g*t + b + (t // per)
        lo = 0; hi = 0
        if f(0) <= raw:
            hi = 1
            while f(hi) < raw:
                hi *= 2
        else:
            lo = -1
            while f(lo) > raw:
                lo *= 2
        # binary search in [lo,hi]
        while lo <= hi:
            mid = (lo + hi) // 2
            val = f(mid)
            if val == raw: return mid
            if val < raw: lo = mid + 1
            else: hi = mid - 1
        return None
    evs = []
    for e in events:
        t = invert(e['device'], e['raw'])
        if t is None:
            raise RuntimeError('drift register: cannot invert event')
        evs.append((t, e['id']))
    if len(set(t for t, _ in evs)) != len(evs):
        raise RuntimeError('drift register: duplicate physical times')
    evs.sort()
    ids = ','.join(i for t, i in evs)
    cals = ';'.join(f"{dev}:{params[dev][0]},{params[dev][1]},{params[dev][2]}"
                    for dev in sorted(params))
    return ids + '|' + cals

def solve_scarred_inscription(hdr, files):
    obj = json.loads(files['inscriptions.json'])
    alphabet = obj['alphabet']; L = obj['original_length']; records = obj['records']
    def editdist(a, b):
        n = len(a); m = len(b)
        dp = list(range(m + 1))
        for i in range(1, n + 1):
            prev = dp[0]; dp[0] = i
            for j in range(1, m + 1):
                cur = dp[j]
                if a[i-1] == b[j-1]: dp[j] = prev
                else: dp[j] = 1 + min(prev, dp[j], dp[j-1])
                prev = cur
        return dp[m]
    alist = list(alphabet)
    orig_by_idx = {}
    for rec in records:
        copies = rec['copies']; crc = rec['crc32']
        found = None
        c_long = next((c for c in copies if len(c) == L + 1), None)
        if c_long is not None:
            for d in range(L + 1):
                base = c_long[:d] + c_long[d+1:]
                if len(base) != L: continue
                for s in range(L):
                    orig_ch = base[s]
                    for ch in alist:
                        if ch == orig_ch: continue
                        cand = base[:s] + ch + base[s+1:]
                        if any(x not in alphabet for x in cand): continue
                        if (zlib.crc32(cand.encode()) & 0xffffffff) != crc: continue
                        if all(editdist(cand, c) <= 2 for c in copies):
                            found = cand; break
                    if found: break
                if found: break
        else:
            c_short = next((c for c in copies if len(c) == L - 1), None)
            if c_short is None:
                raise RuntimeError('scarred inscription: unexpected copy length')
            for ins in range(L):
                for ch in alist:
                    base = c_short[:ins] + ch + c_short[ins:]
                    # try one substitution on base (could be same position)
                    for s in range(L):
                        orig_ch = base[s]
                        for ch2 in alist:
                            if ch2 == orig_ch: continue
                            cand = base[:s] + ch2 + base[s+1:]
                            if any(x not in alphabet for x in cand): continue
                            if (zlib.crc32(cand.encode()) & 0xffffffff) != crc: continue
                            if all(editdist(cand, c) <= 2 for c in copies):
                                found = cand; break
                        if found: break
                    if found: break
                if found: break
        if found is None:
            raise RuntimeError('scarred inscription: original not found')
        orig_by_idx[rec['index']] = found
    return ''.join(orig_by_idx[i] for i in sorted(orig_by_idx))

def solve_red_dispatch(hdr, files):
    from ortools.sat.python import cp_model
    obj = json.loads(files['schedule.json'])
    jobs0 = obj['jobs']; crews0 = obj['crews']
    fees0 = obj['fees']; init0 = obj['initial_travel']
    tt0 = obj['transfer_time']; tf0 = obj['transfer_fee']; charge = obj['travel_charge']
    nj = len(jobs0); nc = len(crews0)
    jorder = sorted(range(nj), key=lambda i: jobs0[i]['id'])
    corder = sorted(range(nc), key=lambda i: crews0[i]['id'])
    jobs = [jobs0[i] for i in jorder]
    crews = [crews0[i] for i in corder]
    fees = [[fees0[ci][j] for j in jorder] for ci in corder]
    init = [[init0[ci][j] for j in jorder] for ci in corder]
    tt = [[tt0[jorder[a]][jorder[b]] for b in range(nj)] for a in range(nj)]
    tf = [[tf0[jorder[a]][jorder[b]] for b in range(nj)] for a in range(nj)]
    cands = []
    alltimes = set()
    for ci, c in enumerate(crews):
        ready = c['ready']; cl = []
        for a in range(nj):
            if fees[ci][a] is None: continue
            s1 = max(jobs[a]['earliest'], ready + init[ci][a])
            f1 = s1 + jobs[a]['duration']
            if f1 > jobs[a]['latest_finish']: continue
            for b in range(nj):
                if b == a or fees[ci][b] is None: continue
                s2 = max(jobs[b]['earliest'], f1 + tt[a][b])
                f2 = s2 + jobs[b]['duration']
                if f2 > jobs[b]['latest_finish']: continue
                cost = fees[ci][a] + fees[ci][b] + tf[a][b] + init[ci][a]*charge
                slots = set()
                if jobs[a]['equipment']: slots.update(range(s1, f1))
                if jobs[b]['equipment']: slots.update(range(s2, f2))
                cl.append({'a': a, 'b': b, 'cost': cost, 'slots': slots})
                alltimes.update(slots)
        cands.append(cl)
    model = cp_model.CpModel()
    xvars = [[model.NewBoolVar(f'x_{ci}_{i}') for i in range(len(cands[ci]))]
             for ci in range(nc)]
    for ci in range(nc):
        model.Add(sum(xvars[ci]) == 1)
    for j in range(nj):
        terms = []
        for ci in range(nc):
            for i, cd in enumerate(cands[ci]):
                if cd['a'] == j or cd['b'] == j:
                    terms.append(xvars[ci][i])
        model.Add(sum(terms) == 1)
    for t in sorted(alltimes):
        terms = []
        for ci in range(nc):
            for i, cd in enumerate(cands[ci]):
                if t in cd['slots']:
                    terms.append(xvars[ci][i])
        model.Add(sum(terms) <= 1)
    cost_expr = sum(cands[ci][i]['cost'] * xvars[ci][i]
                    for ci in range(nc) for i in range(len(cands[ci])))
    model.Minimize(cost_expr)
    solver = cp_model.CpSolver()
    solver.parameters.max_time_in_seconds = 120
    solver.parameters.num_search_workers = 8
    status = solver.Solve(model)
    if status not in (cp_model.OPTIMAL, cp_model.FEASIBLE):
        raise RuntimeError('red dispatch: no feasible schedule')
    opt = int(round(solver.ObjectiveValue()))
    model.Add(cost_expr == opt)
    B = nj
    lex_terms = []
    for ci in range(nc):
        w1 = B ** (2*nc - 1 - 2*ci)
        w2 = B ** (2*nc - 2 - 2*ci)
        for i, cd in enumerate(cands[ci]):
            lex_terms.append((cd['a']*w1 + cd['b']*w2) * xvars[ci][i])
    model.Minimize(sum(lex_terms))
    status2 = solver.Solve(model)
    if status2 not in (cp_model.OPTIMAL, cp_model.FEASIBLE):
        raise RuntimeError('red dispatch: lex phase failed')
    chosen = []
    for ci in range(nc):
        for i, cd in enumerate(cands[ci]):
            if solver.Value(xvars[ci][i]):
                chosen.append(cd); break
    parts = [f"{crews[ci]['id']}:{jobs[chosen[ci]['a']]['id']}>{jobs[chosen[ci]['b']]['id']}"
             for ci in range(nc)]
    return '|'.join(parts) + f"|{opt}"

def solve_prism_matrix(hdr, files):
    import random
    cal = json.loads(files['calibration.json'])
    cap = json.loads(files['capture.json'])
    p = cal['modulus']; labels = cal['channel_labels']
    samples = cal['samples']; sample_faults = cal['sample_faults']
    perm_counts = collections.Counter()
    for pair in labels:
        can = pair['canonical']; exp = pair['exported']
        if len(set(can)) != len(can) or sorted(can) != sorted(exp):
            continue
        try:
            perm = tuple(can.index(v) for v in exp)
        except ValueError:
            continue
        if sorted(perm) == list(range(len(can))):
            perm_counts[perm] += 1
    if not perm_counts:
        raise RuntimeError('prism matrix: no label permutation')
    perm = list(perm_counts.most_common(1)[0][0]); n = len(perm)
    def unperm(vec):
        y = [None]*len(perm)
        for j, v in enumerate(vec):
            y[perm[j]] = v
        return y
    def solve_mod(A, b, mod):
        m = len(A)
        M = [[A[i][j] % mod for j in range(m)] + [b[i] % mod] for i in range(m)]
        for col in range(m):
            piv = None
            for r in range(col, m):
                if M[r][col] % mod:
                    piv = r; break
            if piv is None: return None
            M[col], M[piv] = M[piv], M[col]
            inv = pow(M[col][col], mod - 2, mod)
            M[col] = [(v * inv) % mod for v in M[col]]
            for r in range(m):
                if r != col and M[r][col] % mod:
                    f = M[r][col]
                    M[r] = [(M[r][c] - f * M[col][c]) % mod for c in range(m + 1)]
        return [M[i][m] % mod for i in range(m)]
    X = [[1] + [v % p for v in s['stimulus']] for s in samples]
    Y = [[v % p for v in unperm(s['exported'])] for s in samples]
    need = len(samples) - sample_faults
    rng = random.Random(0)
    coeffs = []
    for out in range(n):
        y = [Y[i][out] for i in range(len(samples))]
        best = None; bestc = -1; found = None
        for _ in range(20000):
            samp = rng.sample(range(len(samples)), n + 1)
            A = [X[i] for i in samp]; b = [y[i] for i in samp]
            sol = solve_mod(A, b, p)
            if sol is None: continue
            cnt = sum(1 for i in range(len(samples))
                      if sum(sol[k] * X[i][k] for k in range(n+1)) % p == y[i])
            if cnt > bestc:
                bestc = cnt; best = sol
            if cnt >= need:
                found = sol; break
        if found is None: found = best
        if found is None or bestc < need:
            raise RuntimeError('prism matrix: affine row not recovered')
        coeffs.append(found)
    bad_samples = []
    for i, s in enumerate(samples):
        pred = [sum(coeffs[out][k] * X[i][k] for k in range(n+1)) % p for out in range(n)]
        if pred != Y[i]:
            bad_samples.append(s['id'])
    bvec = [coeffs[out][0] % p for out in range(n)]
    M = [[coeffs[out][k+1] % p for k in range(n)] for out in range(n)]
    # invert M mod p
    aug = [M[i][:] + [1 if i == j else 0 for j in range(n)] for i in range(n)]
    for col in range(n):
        piv = None
        for r in range(col, n):
            if aug[r][col] % p:
                piv = r; break
        if piv is None:
            raise RuntimeError('prism matrix: singular affine map')
        aug[col], aug[piv] = aug[piv], aug[col]
        inv = pow(aug[col][col], p - 2, p)
        aug[col] = [(v * inv) % p for v in aug[col]]
        for r in range(n):
            if r != col and aug[r][col] % p:
                f = aug[r][col]
                aug[r] = [(aug[r][c] - f * aug[col][c]) % p for c in range(2*n)]
    Minv = [aug[i][n:] for i in range(n)]
    alpha = cap['alphabet']; prev_fb = [v % p for v in cap['initial_feedback']]
    chars = []
    for exp_block in cap['blocks']:
        y = [v % p for v in unperm(exp_block)]
        z = [(y[i] - bvec[i]) % p for i in range(n)]
        inp = [sum(Minv[i][k] * z[k] for k in range(n)) % p for i in range(n)]
        plain = [(inp[i] - prev_fb[i]) % p for i in range(n)]
        prev_fb = y
        for v in plain:
            if v >= len(alpha):
                raise RuntimeError('prism matrix: symbol out of alphabet')
            chars.append(alpha[v])
    msg = ''.join(chars)
    if (zlib.crc32(msg.encode()) & 0xffffffff) != cap['crc32']:
        raise RuntimeError('prism matrix: crc mismatch')
    return msg + '|' + ','.join(sorted(bad_samples))

def solve_adjacent_powers(hdr, files):
    obj = json.loads(files['observations.json'])
    probes = obj['probes']; targets = obj['target']; want = obj.get('answer_sha256')
    p = {}
    for x, a, b in probes:
        if a in p and p[a] != b:
            raise RuntimeError('adjacent powers: conflicting permutation')
        p[a] = b
    if len(set(p.values())) != len(p):
        raise RuntimeError('adjacent powers: non-bijective')
    inv = {v: k for k, v in p.items()}
    ans = ','.join(str(inv[t]) for t in targets)
    if want is not None and sha_str(ans) != want:
        raise RuntimeError('adjacent powers: sha mismatch')
    return ans

def solve_phase_mesh(hdr, files):
    obj = json.loads(files['phase-mesh.json'])
    p = obj['modulus']; anchor_name, anchor_val = obj['anchor']
    nodes = obj['nodes']; readings = obj['readings']; faults = obj['faults']
    diff = {}
    for r in readings:
        a, b, d = r['a'], r['b'], r['delta'] % p
        diff[(a, b)] = d; diff[(b, a)] = (-d) % p
    phases = {}
    for v in nodes:
        if v == anchor_name:
            phases[v] = anchor_val % p
            continue
        votes = collections.Counter()
        votes[(anchor_val + diff[(anchor_name, v)]) % p] += 1
        for u in nodes:
            if u == anchor_name or u == v: continue
            cand = (anchor_val + diff[(anchor_name, u)] + diff[(u, v)]) % p
            votes[cand] += 1
        phases[v] = votes.most_common(1)[0][0]
    bad = []
    for r in readings:
        if (phases[r['b']] - phases[r['a']]) % p != r['delta'] % p:
            bad.append(r['id'])
    return ','.join(str(phases[v]) for v in nodes) + '|' + ','.join(sorted(bad))

def solve_anonymous_scans(hdr, files):
    obj = json.loads(files['clouds.json'])
    G = [tuple(p) for p in obj['global']]
    scans = obj['scans']; mp = obj['matching_points']
    Gset = set(G)
    results = []
    for sc in scans:
        pts = [tuple(p) for p in sc['points']]
        cands = []
        for perm in itertools.permutations(range(3)):
            for signs in itertools.product((1, -1), repeat=3):
                trans = collections.Counter()
                for l in pts:
                    P = (signs[0]*l[perm[0]], signs[1]*l[perm[1]], signs[2]*l[perm[2]])
                    for g in G:
                        trans[(g[0]-P[0], g[1]-P[1], g[2]-P[2])] += 1
                if not trans: continue
                T, cnt = trans.most_common(1)[0]
                if cnt < mp: continue
                matched = sum(1 for l in pts
                              if (signs[0]*l[perm[0]]+T[0],
                                  signs[1]*l[perm[1]]+T[1],
                                  signs[2]*l[perm[2]]+T[2]) in Gset)
                if matched >= mp:
                    cands.append((matched, perm, signs, T))
        if not cands:
            raise RuntimeError('anonymous scans: no transform')
        matched, perm, signs, T = max(cands, key=lambda x: x[0])
        results.append((sc['id'], list(perm) + list(signs) + list(T)))
    results.sort(key=lambda x: x[0])
    return ';'.join(sid + ':' + ','.join(map(str, vals)) for sid, vals in results)

def solve_polyform_foundry(hdr, files):
    from ortools.sat.python import cp_model
    obj = json.loads(files['foundry.json'])
    W = obj['width']; H = obj['height']
    holes = set(tuple(p) for p in obj['holes'])
    pieces = obj['pieces']; anchors = obj['anchors']
    def orientations(cells):
        out = set()
        for sx, sy, swap in ((1,1,0),(1,-1,0),(-1,1,0),(-1,-1,0),
                             (1,1,1),(1,-1,1),(-1,1,1),(-1,-1,1)):
            pts = []
            for x, y in cells:
                a, b = (x, y) if not swap else (y, x)
                pts.append((sx*a, sy*b))
            minx = min(p[0] for p in pts); miny = min(p[1] for p in pts)
            out.add(tuple(sorted((x-minx, y-miny) for x, y in pts)))
        return list(out)
    placements = {}
    for pid, cells in pieces.items():
        pls = set(); ax, ay = anchors[pid]
        for shape in orientations(cells):
            maxx = max(x for x, y in shape); maxy = max(y for x, y in shape)
            for tx in range(0, W - maxx):
                for ty in range(0, H - maxy):
                    glob = frozenset((tx+x, ty+y) for x, y in shape)
                    if any(c in holes for c in glob): continue
                    if (ax, ay) not in glob: continue
                    pls.add(glob)
        placements[pid] = list(pls)
    model = cp_model.CpModel()
    vars_ = {}
    for pid in sorted(pieces):
        arr = [model.NewBoolVar(f'{pid}_{i}') for i in range(len(placements[pid]))]
        vars_[pid] = arr
        model.Add(sum(arr) == 1)
    boardcells = [(x, y) for x in range(W) for y in range(H) if (x, y) not in holes]
    cell_terms = collections.defaultdict(list)
    for pid in sorted(pieces):
        for i, pl in enumerate(placements[pid]):
            for c in pl:
                cell_terms[c].append(vars_[pid][i])
    for c in boardcells:
        model.Add(sum(cell_terms[c]) == 1)
    solver = cp_model.CpSolver()
    solver.parameters.max_time_in_seconds = 120
    solver.parameters.num_search_workers = 8
    status = solver.Solve(model)
    if status not in (cp_model.OPTIMAL, cp_model.FEASIBLE):
        raise RuntimeError('polyform foundry: no exact cover')
    chosen = {}
    for pid in sorted(pieces):
        for i, pl in enumerate(placements[pid]):
            if solver.Value(vars_[pid][i]):
                chosen[pid] = pl; break
    parts = []
    for pid in sorted(chosen):
        cells_sorted = sorted(chosen[pid], key=lambda p: (p[1], p[0]))
        parts.append(pid + ':' + ','.join(f"{x}.{y}" for x, y in cells_sorted))
    return '|'.join(parts)

def solve_blackout_timetable(hdr, files):
    ge = json.loads(files['gate-experiments.json'])
    net = json.loads(files['network.json'])
    pmin, pmax = ge['period_range']
    sched = {}
    for g in ge['gates']:
        obs = g['observations']; best = None
        for p in range(pmin, pmax + 1):
            for a in range(p):
                for s in range(1, p):
                    cnt = sum(1 for t, bit in obs if (((t - a) % p) < s) == bool(bit))
                    if best is None or cnt > best[0]:
                        best = (cnt, p, a, s)
        if best is None or best[0] < len(obs) - g['faults']:
            raise RuntimeError('blackout timetable: gate schedule not recovered')
        sched[g['gate']] = best[1:]
    sched_str = ';'.join(f"{tag}:{sched[tag][0]},{sched[tag][1]},{sched[tag][2]}"
                         for tag in sorted(sched))
    nodes = net['nodes']; edges = net['edges']; cps = net['checkpoints']
    Ebud = net['energy']; Rbud = net['risk']; deadline = net['deadline']
    permit_color = net['permit_color']; discount = net['permit_discount']; change_fee = net['change_fee']
    n = len(nodes); idx_of = {x: i for i, x in enumerate(nodes)}
    adj = collections.defaultdict(list)
    for e in edges:
        eid, orig, dest, toll, dur, en, risk, color, gate = e
        p, a, sp = sched[gate]
        adj[idx_of[orig]].append(dict(id=eid, dest=idx_of[dest], toll=toll, dur=dur,
                                      en=en, risk=risk, color=color, period=p, phase=a, span=sp))
    cp0 = idx_of[cps[0]]; cp1 = idx_of[cps[1]]
    states = [dict() for _ in range(n)]
    states[0][(0, 0, 0, -1, 0, 0, 0)] = (0, (0,), "")
    for u in range(n):
        for (tm, en, risk, lastcol, mask, cp, vs), (cost, path, vid) in states[u].items():
            for e in adj[u]:
                r = (tm - e['phase']) % e['period']
                dep = tm if r < e['span'] else tm + (e['period'] - r)
                arr = dep + e['dur']
                if arr > deadline: continue
                en2 = en + e['en']; risk2 = risk + e['risk']
                if en2 > Ebud or risk2 > Rbud: continue
                color = e['color']
                add = e['toll'] + (change_fee if lastcol != -1 and color != lastcol else 0)
                cost_base = cost + add; mask2 = mask | (1 << color); dest = e['dest']
                options = [(vs, cost_base, vid)]
                if vs == 1 and color == permit_color:
                    options.append((2, cost_base - min(e['toll'], discount), e['id']))
                for vs_trav, cost2, vid2 in options:
                    cp2 = cp; vs2 = vs_trav
                    if dest == cp0 and cp2 == 0:
                        cp2 = 1
                        if vs2 == 0: vs2 = 1
                    if dest == cp1 and cp2 == 1:
                        cp2 = 2
                    key = (arr, en2, risk2, color, mask2, cp2, vs2)
                    path2 = path + (dest,)
                    cand = (cost2, path2, vid2)
                    old = states[dest].get(key)
                    if old is None or cand < old:
                        states[dest][key] = cand
    end = n - 1
    finds = []
    for key, val in states[end].items():
        tm, en, risk, lastcol, mask, cp, vs = key
        cost, path, vid = val
        if cp == 2 and vs == 2 and mask == 15:
            finds.append((cost, tm, path, vid))
    if not finds:
        raise RuntimeError('blackout timetable: no route')
    finds.sort(key=lambda x: (x[0], x[1], x[2], x[3]))
    cost, tm, path, vid = finds[0]
    nodepath = '>'.join(nodes[i] for i in path)
    return f"{sched_str}|{nodepath}|{vid}|{cost}|{tm}"

def solve_copper_ledger(hdr, files):
    bal = json.loads(files['balances.json'])
    cl = json.loads(files['clearing.json'])
    me = json.loads(files['merchant.json'])
    credits0 = cl['credits']; cal = cl['clock_calibration']; rates = cl['rates']
    events0 = me['events']; refunds0 = me['refunds']
    offsets = {}
    byterm = collections.defaultdict(list)
    for c in cal:
        byterm[c['terminal']].append(c)
    for term, lst in byterm.items():
        offsets[term] = collections.Counter(c['raw'] - c['trusted'] for c in lst).most_common(1)[0][0]
    def dedupe(lst):
        d = {}
        for r in lst:
            if r['id'] not in d:
                d[r['id']] = r
        return list(d.values())
    credits = dedupe(credits0); events = dedupe(events0); refunds = dedupe(refunds0)
    def conv(amount, rate):
        n, d = rates[rate]
        return (2*n*amount + d) // (2*d)
    paygroups = collections.defaultdict(list)
    credgroups = collections.defaultdict(list)
    for e in events:
        amt = conv(e['minor'], e['rate'])
        key = (e['terminal'], e['auth'], e['rate'], amt)
        paygroups[key].append(e)
    for c in credits:
        key = (c['terminal'], c['auth'], c['rate'], c['settled_minor'])
        corrected = c['raw_time'] - offsets[c['terminal']]
        credgroups[key].append((corrected, c))
    match_credit = {}
    for key, ps in paygroups.items():
        cs = credgroups[key]
        ps_sorted = sorted(ps, key=lambda e: (e['time'], e['id']))
        cs_sorted = sorted(cs, key=lambda x: (x[0], x[1]['id']))
        if len(ps_sorted) != len(cs_sorted):
            raise RuntimeError('copper ledger: group size mismatch')
        for e, (corr, c) in zip(ps_sorted, cs_sorted):
            if corr - e['time'] not in (0, 1):
                raise RuntimeError('copper ledger: timestamp mismatch')
            match_credit[e['id']] = c
    event_by_id = {e['id']: e for e in events}
    comp = dict(bal['opening'])
    for eid, c in match_credit.items():
        e = event_by_id[eid]
        comp[e['source']] -= e['minor']
        comp[c['destination']] += c['settled_minor']
    for r in refunds:
        p = event_by_id[r['payment']]
        c = match_credit[p['id']]
        comp[p['source']] += r['minor']
        comp[c['destination']] -= conv(r['minor'], p['rate'])
    mism = []
    for acct in sorted(bal['opening']):
        reported = bal['reported_close'][acct]
        if reported != comp.get(acct, 0):
            mism.append(f"{acct}:{reported - comp.get(acct, 0)}")
    return ','.join(mism)

SOLVERS = {
    'Trajectory Forge': solve_trajectory,
    'Column Cipher': solve_column_cipher,
    'State Bus': solve_state_bus,
    'Serpentine Film': solve_serpentine,
    'Balanced Severance': solve_balanced_severance,
    'Sealed Cargo': solve_sealed_cargo,
    'Stripe Morgue': solve_stripe_morgue,
    'Sable Grammar: Fractured Dialects': solve_sable_grammar,
    'Latent Channel': solve_latent_channel,
    'Fractional Press': solve_fractional_press,
    'Glass Orchard: False Plates': solve_glass_orchard,
    'Broken Telegraph: Lost Codebook': solve_broken_telegraph,
    'Transposed Bitplanes': solve_transposed_bitplanes,
    'Weighted Syntax': solve_weighted_syntax,
    'Affine Transport': solve_affine_transport,
    'Mosaic of Salt: Damaged Tesserae': solve_mosaic_of_salt,
    'Violet Transit: Curfew Network': solve_violet_transit,
    'Matching Vault': solve_matching_vault,
    'Mutual Preference': solve_mutual_preference,
    'Fragmented Seating': solve_fragmented_seating,
    'Binary Lattice': solve_binary_lattice,
    'Coupled Placement': solve_coupled_placement,
    'Subset Transcript': solve_subset_transcript,
    'Reordered Alphabet': solve_reordered_alphabet,
    'Numbered Shares': solve_numbered_shares,
    'Mixed Radix': solve_mixed_radix,
    'Unglossed Register': solve_unglossed_register,
    'Erased Stripes': solve_erased_stripes,
    'Overlapping Export': solve_overlapping_export,
    'Residue Mirror': solve_residue_mirror,
    'Hidden Dendrite': solve_hidden_dendrite,
    'Threefold Budget': solve_threefold_budget,
    'Rotated Bit Bus': solve_rotated_bit_bus,
    'Twofold Inventory': solve_twofold_inventory,
    'Ivory Mosaic: Missing Runs': solve_ivory_mosaic,
    'Sheared Codebook': solve_sheared_codebook,
    'Circular Bloom: Repeated Islands': solve_circular_bloom,
    'Unwritten Parities': solve_unwritten_parities,
    'Factory Interlock': solve_factory_interlock,
    'State Echo': solve_state_echo,
    'Ghost Instrument: Coupled Sensors': solve_ghost_instrument,
    'Last Logbook: Anonymous Media': solve_last_logbook,
    'Interaction Ghost': solve_interaction_ghost,
    'Signed Road Register': solve_signed_road_register,
    'Field of Mirrors': solve_field_of_mirrors,
    'Lane Permutation': solve_lane_permutation,
    'Calibration Film': solve_calibration_film,
    'Causal Order': solve_causal_order,
    'Perspective Survey': solve_perspective_survey,
    'Projection Calc': solve_projection_calc,
    'Sequence Alignment': solve_sequence_alignment,
    'Differential Stream': solve_differential_stream,
    'Nonlinear Parity': solve_nonlinear_parity,
    'Congruence Matrix': solve_congruence_matrix,
    'Interference Spectrum': solve_interference_spectrum,
    'Archive of Echoes: Broken Directory': solve_archive_of_echoes,
    'Relative Datum': solve_relative_datum,
    'Network Projection': solve_network_projection,
    'Composite Register': solve_composite_register,
    'Circular Multiplication': solve_circular_multiplication,
    'Meridian Ash: Broken Datum': solve_meridian_ash,
    'Textile Codec': solve_textile_codec,
    'Single-Pass Itinerary': solve_single_pass_itinerary,
    'Drifted Public Clocks': solve_drifted_public_clocks,
    'Residue Chronicle': solve_residue_chronicle,
    'Drift Register': solve_drift_register,
    'Scarred Inscription': solve_scarred_inscription,
    'Red Dispatch: Shared Rig': solve_red_dispatch,
    'Prism Matrix': solve_prism_matrix,
    'Adjacent Powers': solve_adjacent_powers,
    'Phase Mesh': solve_phase_mesh,
    'Anonymous Scans': solve_anonymous_scans,
    'Polyform Foundry': solve_polyform_foundry,
    'Blackout Timetable': solve_blackout_timetable,
    'Copper Ledger: Split Settlement': solve_copper_ledger,
}
````


## Appendix B — Complete Recovered Answers, Flags, and Canonical Values

Every recovered answer/flag file used by this challenge is reproduced below verbatim (except the human-readable answer index, which is represented by the actual answer files and the narrative above).

### `flag.txt`

````text
BYPASS_CTF{ferrite_cathedral_37dce52831380bc71f42511bdab8c12c}
````

### `answers.json`

````text
{"1":["15392,26253,8905,56688,20668,42328|37818,62304,47019,47765,1|937,8448,10157,16570,31082,32984,35452,38355,42619,51631,52215,52436","QVCRH7MKQ5T797A3HCG3X36QWSM9NRHP"],"2":["65539,54697,44907|16660,13410,60297,3309,50714,37537,58495,39708,26495|22880,394,443,47481,7661,57740,38132,39967,9924|3763,18491,35121,41807,47872,59720,64441,65496","R5A7B7W5HSYS9C386JHGY4H4RHNH6ZS9QF2QAH8L8SHETECYHJ7CJZ5BKSKKMKNGLDR2ASV2EL7CT95TGNVZVBM2A4FJS8LQ"],"3":["7ace3a9abdbb52cc4801071ab5a5221df8e35b1b|0,2,12,1,7,8,4,3,6,14,18,13,19,15,9,10,5,16,17,11|19:MIX,37:XORMIX,63:SWAP,70:ADD,218:ROL,230:XOR,244:MUL","965|333222112211032002313"],"4":["0101111001010111000111010011110011001011011001011100110100001101010000001100001001111100111000011110000000100010000110010101011010111010101100110001010110000100001001001","NJYCXBSKK6U6QONYWCF3RU6CESZH2XLHAJLSCG7XOXCO6AZE"],"5":["GXQ2AAY9HJ2FWVCBWJP57D257NVKZR32TXRVNAP9K43N9RFQMS42CFUTQDJN54KBR6SR5CU8B3JAK4KY5E3BNJTZWV7BK5AWSK3CCXZNSYMBW6BU6UUVHVYQGLC7EJP76ULSTWFSUFH22UNE7CTCM8FMZDWUYUGE7F8XWZMTP2UAPTJR6L3GN4VUDHLKWVBKW7HUYPPQ7ZLF4NYS5YUXY87AMW2KJHHDGCX7FRFHNUY5E5FJL85TZHPWECXTU4AVDW66SCY4ZEV5DK555SH2TANUHEVFWX5AG6Z2GR6X32HHE6778EZBFBEDXZDKCSBEGK4MAUL84XRCPGSVP3UXNRJ2GRBHTK799223HSDS3T9LY37BWZA45TCJVCGEYWVLZ8MXG8LVBAFPYXUPQEGSMZ7RKVFF96BRAEU9KPCZ4GCDCV35V2798RKREFR3KC8M3VALDHSDRLHF2VWA7T766P5M5C65J796MT9MTA4G8VH4DPKRLXQU5PM832CWD4YM82NM5RF6VXFCFNXEWRLVTXW86X2UETS5MCA2STH762QDRRSMBA8SQCXWR2L3HKUZ3RXGKTWZEZ88DXNFEUU3PGUESYDBAT5UDAJ6KPZVDXCMW7WZMX8BWUR68S8QYN9HLBP3CDMW28AJEN8UFVH559QVMB83XZ4UNXTN4NVVD2LNJA3UKYVV5STCZCMMBRAHE4BXS52WADM4ABQA45DG3MN2FQMXBNFY4M2DTFLTV7CMFZ3ZP3Z97ZK37U5AXM6HQMF3M2ZVNBFPRM5PD53ADU8GXF736T5TJ7WBELVJSBP6FGJ3PQTD2A5PKPRNHTP56SP32T7CCR537PSA25BVVESSUVM65U88W5F23M5AGBKW2DGQDQYLYPT38W9WCLPCKFF6LD4GN7QQMUBRWZNBNR4AVTKFVSMGL7B23QZ3WQ99QAJN935ESC6JSGAQEBLXLXLHVBRCCVSRHH75694HBG6S8LWCD9USMBMHAVY5BQF9C95DM2S3HRRAZ682247UP6P6M2LFUJB94BDB8GG7F8QZDG6QPABCD5QBRWCGDGB66Y8SGUACX8A45L2C5KNMGCX3L3N2URRS99VKQAXA6UAAYTAX5GSZ|4HFCQU4BK,7NXJJ24QK,95QMXSJ9N,DREGEVCTD,FGD9ZUSZ5,H55PLAMXW,HHX7ZUCVU,HNNHEPDMU,K3W43NTQR,M57EKZM3Q,PTLNPMY69,PZMFG4DG6,QCPJ7BL38,QFRWJNM7A,SW4B8965M,UNJFRE8L3","5,1,9,7,6,0,2,3,10,4,8|8980"],"6":["245,37,48413722964487,111532641741141","33652"],"7":["18763338640782975630448766581274","JWWWZK6N5AATJWM8DC3H3DH75F5DJU9FN74GMSAPFFQQ4ZTUNJ6UR32GNSDRWJW4EUXEPZ83A4X3QPMF4EVWYHPYSWZZBULVCK6FP5XCWD9KYWFTPZYWWKKHJAJXW7DB4X5JHBLLWWQE|zz,fyj,hqkd,rt,ep,tpc,tymp,ngsr,afcx,mw,hcgy,yhr,edn,evt,zb,csy,gwvy,zgz,bqjx,zd,dw,fzxw,zq,czp,wzw,fbza,xh,udk,kwzp,jz,tt,ru"],"8":["GS79AHSKTUSVAHZRYA4P5ERAXRU9UVVN","YGCR5KIAALXAAWJKA4D4SSB6GHBFR4VMOILLO35M4AZ4VBAT"],"9":["7PBMKD6LH6SJCE9E233EUWX7CTWNYLDK","BACBACBDBDCCCDAABACCACBCACBAAAADCCBABCCBDCDCBDCBDCDCACADDBABACBACBABADADBDBBBACCCDCCDCBCDCDDCBBADDBACCACACBCADCCCACDBBBACABACBABCBBCCBCBBACBCBCBCBABBADCDDDCDACCBAADCCACBCDBBADCCBCCCBCBADAADBCCDDBCBCAADBBADBBDCDDABCBBDCDA|9c924f1cdb8be8e4772fc8dc846fca154dda89945b19c4bda1b278c8dc058f4e"],"10":["HVQEBSZR7QO2M272VYAPU6FYRS4ZP22L","D7LLPCSQZ567SXLDTUER653Z76QGF2K6"],"11":["65MI523XJOHJNIK5KLCPWE3TCUI4MOHE5FSIMBXVMRKO22XM","36959,34481,13639,31904,40128,3485,49305,29609,25331,38957,33303,19207"],"12":["D9DBHMA9WWP6MRPBLEG4YHTERA9FTS6FY6F7RKCLS9K62B3LGU27DXXUJB46P8SZY7Z7VJ6JULZHM463G8MXV66GLN23DHY3|1,-1,-2,2,-1,2,3,-1,2,-41","E9PXLW9SDH9HGGAD8WBLHE4KQFQMCLEJ"],"13":["GFPDVOITQVGLRTAIE264UOLJNL44ITTBF5C6THCCCXZH776N","WYQLMDSESRMKCIJF3MMEDKCKKZPLXJJEJOG45IUJT7NEAGFE"],"14":["5,53,58,102,105,121,143,168,194","LS9K4WLCDWLC9FKNB2ELMC9L6L6VCXP897MG9MB9B6VUCDPLLWZPXAGWGHFLEPWGJWH98YK949VWXFFD|a7a3a6a2afabaeaae7e3f4f0efebfcf8a5a12024ada9282c6165f6f2696dfefab7b3b6b2bfbbbebaf7f3e4e0fffbece83531b0b43d39b8bcf1f56662f9fd6e6a272322262f2b2a2e676370746f6b787c2521a4a02d29aca8e1e57276e9ed7a7e373332363f3b3a3e777360647f7b686cb5b13430bdb93c387175e2e6797deaee878396928f8b9e9ad5d1d6d2ddd9deda050190940d09989cd3d75450dbdf5c58979386829f9b8e8ac5c1c6c2cdc9ceca959100049d99080c4347c4c04b4fccc8070312160f0b1a1e555152565d595a5e858114108d891c185357d0d45b5fd8dc171302061f1b0a0e454142464d494a4e151184801d198c88c3c74044cbcf484c"],"15":["35080","8,14,37,5,33,24,1,23,36,40,5,5,35,19,41,21,41,34,3,9,6,35,39"],"16":["15,18,21,25,-25,20,25,12","KZZW9JAF585T38MC72EYX6XGFDAUN8FC2MUE3ZC9A8WM5HB5LYUMQNMD249SM5AU6UVN7JGNRCMSN4BG7LNXYAWGPQ|19,23,29|000"],"17":["MYBEUNCFSZPCJTV3URYLNCU97DHRGQAT","90|LDDDDDRRLLUUUULUUULLLLULRDRRRDDDLLULLRRDDDDLLDDRLLLRDDDDLLRRRRRRRRRRRRRRRUDLLLRLLLLLUU"],"18":["231,120,218,214,35,117,47,24,21,254,74,59,107,144,78,206,238,112,81,50,113,182,176,167,147,195,152,145,248,225,185,29,233,197,250,185,163,4,31,33,197,82,219,209,186,202,209,27,75,191,9,84,27,169,7|E0006,E0022,E0030,E0035,E0037,E0038,E0044,E0047,E0050,E0052,E0057,E0058,E0069,E0072,E0076,E0088,E0090,E0091,E0105,E0107,E0117,E0122,E0131,E0134,E0149,E0154,E0161,E0166,E0174,E0185,E0186,E0197,E0206,E0214,E0220,E0224,E0228,E0229,E0232,E0240,E0244,E0250,E0291,E0292,E0294,E0297,E0298,E0302,E0324,E0332,E0350,E0354,E0357,E0362,E0370,E0378,E0380,E0383,E0387,E0389,E0393,E0397,E0399,E0400,E0408,E0410,E0412,E0419,E0421,E0431,E0439,E0449,E0457,E0460,E0462,E0467,E0473,E0476,E0478,E0485,E0488,E0492,E0499,E0501,E0514,E0517,E0527,E0536,E0537,E0539,E0550,E0560,E0561,E0562,E0564,E0566,E0574,E0576,E0584,E0586,E0608,E0613,E0615,E0621,E0651,E0653,E0654,E0658,E0661,E0662,E0679,E0683,E0686,E0688,E0694,E0696,E0721,E0728,E0731,E0734,E0738,E0742,E0743,E0751,E0763,E0764,E0766,E0768,E0774,E0779,E0782,E0783,E0788,E0789,E0796,E0802,E0808,E0812,E0814,E0820,E0831,E0839,E0840,E0845,E0848,E0855,E0856,E0872,E0881,E0884,E0887,E0891,E0893,E0897,E0899,E0900,E0901,E0906,E0907,E0908,E0914,E0918,E0936,E0940,E0942,E0948,E0950,E0955,E0963,E0971,E0975,E0976,E0978,E0991,E1001,E1002,E1011,E1016,E1021,E1032,E1033,E1042,E1046,E1047,E1050,E1056,E1058,E1061,E1090,E1096,E1099,E1101,E1114,E1115,E1117,E1121,E1122,E1128,E1132,E1136,E1140,E1160,E1162,E1165,E1166,E1169,E1175,E1184,E1199,E1200,E1211,E1212,E1214,E1217,E1218,E1220,E1225,E1227,E1228,E1237,E1242,E1243,E1246,E1255,E1258,E1259,E1265,E1267,E1285,E1289,E1296,E1299,E1315,E1320,E1326,E1329,E1330,E1333,E1334,E1354,E1360,E1370,E1374,E1387,E1391,E1394,E1398,E1420,E1421,E1434,E1435,E1440,E1446,E1448,E1449,E1451,E1458,E1474,E1477,E1479","0,1,6,7,8,9,10,13,15,17,20,21,26,27,31"],"19":["6BY6XYWGXANJD3TNX8FQV46GCBFCGWYR","SMTRSFNSXZQL34KOGY3JFFDGUQ6HPJJ5VIIUX6RVGTYODMCR"],"20":["URT33F3D3YZVLARYQBJVB5MWYWY8CFDVX46MY8CHJQTSZA9SQQCQPEYDLPM2UT34NS7LVXR7CQMLHEWMMUK9LDS8QTZNE89NTNJFG6JD9LQ7DZMN5EMYSEBTP5K4BK65S7U3RDCSJLX9NAR6EQX8TZS73HRUHKZGJRHB38SN9673EKUF44XVRN4CQDMGNDFBAMZNPF36HLTN7PVUH8YUX4VTZKBXRWCYWXRQ5VTHF77VCQ9S2UYE888LGSTLFAWFDE3RP6NKKVX5FTWKGH5J","Y92UA5ZW335PFL9CSL4YNL2GN6ZUN6CUHC693HBU47M5NKSWZJZGPH7XKZTY89XMJ98PNYMY2PXX6T75PNHMZH|40:3,245:3|4:5,9:4,M:7,T:6"],"21":["WJJQGXKU7CKRKUBNBN82PLNZGFUQDR3W","U2QQSZJURSZT8X65WZF4UXZSJCNF26E79GBTXR9E33TE4U2LDXUUJHLL89TNZM4L7DWQTUTK2WQ3YAV7LDRF595GZEMHN6VQ77BB2DXH5DZ4AQ8QFPS54PGX|1,0,4,3,5,6,2|0100011"],"22":["f335de54efec6cbe75a759f4d1ec55dd|1,0,2|182,203,71|6,15,2,11,0,1,9,13,10,14,8,7,4,5,3,12|59:ROL,98:XOR,128:MUL,135:SWAP,176:ADD,202:XORMIX,222:MIX","QY86HQG6H73X3V42SPQ4GVWRTWE3A58Y"],"23":["-6,-10,17,-15,10,22,5,10,1|7,1,6,5,3,0,4,2|3,-32|A000,A001,A002,A004,A005,A006,A007,A008,A010,A011,A013,A014,A015,A017,A020,A021,A023,A024,A029,A030,A033,A040,A041,A044,A045,B001,B008,B015,B016,B024,B030,B036,B037,B040,B042,B043,B044,B045,B047,B048,B050,B053,B056,B057,B062,B063,B065,B069,B077,B079,B085,B086,B088,B089,B093,B094,B097,B098,B099,B104,B105,B109","2858756597951"],"24":["3033010112030221301123023003310201232230122013003131023011133020131022120032322100023","c2d4c,8327e,a1430,76218,e142d,ac0e3,c5b93,847c2,94db8,336ac,b40c6,ab6d2,b6270,a9fe1,90eaa,9dadf,ee77f,6f6f3,836a4,eaccd,384c9,10616,09aae,a39aa,38b5a,81c7e,375f5,34918,49198,cf9e7,68781,cd664,4bc8d,d08be,ce49a,7baef,68f65,b13a8,0f904,3e596,4992c,659ea,8d135,c6121,5569c,d5246,343cd"],"25":["N3HVUX5X2V2GFVZ53NRESWXFJ3SCQKGZODNIOTYM5PZKJDU6AUIGF4YANAFGUCHB6HRA35AENJ6QY4|K00,K09,K11,K12,K14,K24,K26,K27,K35","6743518245382716216478355826134714753628735284618617425332816574"],"26":["moss-many-marks-copper-many-past|cloud-many-follows-thorn-one-present|salt-one-follows-cloud-one-past|river-many-marks-moss-many-future|salt-many-trades-wind-many-future|frost-many-forges-oak-one-past|iron-one-trades-wind-one-past|glass-many-hides-dawn-one-past|river-one-sees-wind-many-future|stone-one-marks-river-many-past|frost-many-calls-copper-many-present|oak-many-trades-copper-one-future|seed-one-marks-stone-many-future|seed-one-opens-dawn-one-past|moss-many-opens-wind-one-present|river-many-forges-ash-one-past|dawn-many-opens-thorn-one-future|copper-many-marks-cloud-many-future|frost-one-calls-wind-many-present|iron-one-carries-river-one-past|wind-many-follows-wolf-one-present|copper-one-forges-ash-one-past|river-many-sees-iron-many-future|seed-one-opens-thorn-one-future|ash-many-trades-glass-one-past|glass-one-marks-seed-many-past|ash-many-sees-thorn-one-past|wind-one-follows-river-many-future|iron-many-opens-copper-one-past|stone-one-sees-copper-many-past|copper-one-opens-glass-one-future|wind-one-hides-cloud-many-present","NDBXNJ,HFYS6A,E5RW6Y,CQU3LR,5VJC8T,SUSLVR,CGJWCD,GS9MH8,4JM942,C5ETR3"],"27":["211222001223033222223131333212133113|H00,H10,H19,H26,H45,H48,H57","111|A(C(C(C(C(C(C(D(1),D(C(A(2),C(A(2),C(C(3),C(A(2),C(C(C(C(C(C(D(1),D(1)),C(3)),C(D(1),D(1))),C(2)),C(2)),C(2)))))),B(0))),C(3)),C(3)),C(2)),C(B(0),C(D(1),D(1)))),C(3)),A(2))"],"28":["M3AL3UVA4LMCN2W8399JWW3YF6XEUZPTCRK6GBG5XAHHRRZTNUG6TLBBZ3UN","1211781689216169895512799117677377380751536102|C04,C05,C06,C10,C21"],"29":["PWMK2QCF55796KNCVP3SUAQ8PZPWSQVFQ84RSXEDBCHN96GPZKCWMSDP6CBG4JCQBFSYTES8U54UYVXYGPE8U7D58GB7UQRYNKMNEAKV4TX4J65DQ26S6WQAYWQZ2T2KHGMWUFQJKQVL8YBVCEMFBP9YEJPP27A6KV8TNP4XJ9LHTL747LMYTXAPWZPQZ768YFBLYFFH4X5G5SSPSJDD5N8S8C49UPG4BGBQF75EZSTKN26H56B8ZZWY56L4BFE89NTLJZ5C7MCTYLWHHJG65JRQCF6FNHJGW6FGUC236UGYNY2H634REWNFT35YPDCF9UDFEHD7WZTGPXCJDRU6BJCWG5P6DZDMUKJZSA9VYYH6AU8EZJ2A8R5KTSPY3N8QS2HVBS9MTQH32FXKVTGL8H427K9CNQYSUCUQE2ETRENGDPPAHYMJSSZ6UNHPJNEM84M6BZARHJSZXSYP8UBHKP7SBCF6L272U44ZSRY5649ZWSLE3NQCV9MF2DU4B76QCE3W93JEBVFWJBCEFPTU5YJ8KJM7967XC2LKZBWKTXCHN8QFDKJCMZQF3GXV68EM7E84U675VFC5AAS6UB8NGS6RQ7N8DDS9VQ6BT83WLZJRTH3KPUE8RZ65XEANGDZP6ERQEQRCSM3D4AQCVJSYEJT5CKVSNBAXPQWEQV4HJEEHXGEP9CMCX234HVH4SWEE42PVKG5BMEJ6ZX5WH3YDX2A7YCNS2QAQ7KRUAAH7UFRZ7VKYL29YEHGQQDZF2CYKHNXB2MJUGVM4VEGNVXA8UV68FZ43GTPYL9G682F5DQ2MM6DZ2HYLVQWQQ5FWWDDKSU4S2PKSNHH5W5VJ5D2VB3SL5N5NY6ZNU66H26CLEDLF5QD5CL9YKBS8HDA5SLVTWWSL54GQH2W73W9E55G4LCZGSUYNCTGUDR5KSX2SMP6HKX86RNSSQWU5VE7MU94UDVEAUA5745QPB7LCLKLBGS4X2B5ZZA4ECF6TZKASAE96U65P7EJZZ3YU32EN73E7CK5PDY8HCPGYQ3RNLZ7ZA9EX89JSC372","-99,42,38,-92,-2,5,-520|32,56,92,104,120,128"],"30":["170|MMMMMIMMMMMMMDMMMMMMDIMMMMMIMMMMMMMMMMMMMMMMMMMMIMMMDMMMMMMMMMMMMMMMMMMMMMMIMMMDIMMMMMMMMMMMIMMMMMDMM","ZJF5MXHCMAA66FZ3JSJ737OFNLACIH6Y3OZLZHR3EGHSDY2K"],"31":["M00,M01,M03,M08,M10,M11,M16,M18,M21,M22,M23,M24,M25,M28,M32,M33,M35","962|ECGBCGBCGBBBBBBCDCGCGCGCCDCDHEFAAAEGBCGBBEGGBBBBEFAAAEGBEGGBCAEFCGBBBBBBBBBCGBBBBBCGBBBCGBEFCGBCAAAEBCGBBCAEGGAAAEBBCGCHGBBBBCCGGBBCAEBBEFAAAEHGAEFCGGBBBCAEBBBCGGBBEGBBBEFCGBBBBCGH"],"32":["KC78NVMQ27E2S3ELB6ZLLZ3AL3MDXBTR","22263,7813,64375,52400,51580,25746,10698,9456,25403,43377,31774|34645,2989,9460,1225,63303,53345,54953,63641,11426,53443,1828,5194,3296,3204,63891,19321,59927,4546,29898,3458,56960,24906,44762,4227,29823,39509,8658,25675,54443,14798,33471,9832"],"33":["0,1|9,-11,-10,1,-13,3,-9,3|I00,I03,I06,I11,I15,I17,I18,I21,I24,I26,I30,I33,I36,I37","141456,160649,336926,546733,576176,601205,632783,669537,795282"],"34":["12676,57916,3057,15884,2878,14960,31198,40560|25588,34477,35512,38078,40925,10020,14773,33579|2316,8643,15711,17957,17984,18769,21781,23310,26117","8R6EH3UA52Q2TGDK2D3NXTWML5H4WM5XHLAPSS9T8BEN3ZFYAQ9X2ZAK5N5D|ez:MIX,ko:SUB,mi:XOR,ra:ROL,su:ADD,ve:MUL"],"35":["26ABQM5:34DSC8E,3GGJZHH:AHT8DWN,8DL6WEM:9BSXYTU,8DPYS6C:QBWBM34,8USTWCN:S27WWZD,9VM9QAN:BMM8X54,A4RYNFQ:4T488WC,ACENS9M:8THKBFD,C2RNXKP:7QC7UJD,EEPVHGG:9PXXT9Q,FYY4C5E:4AQ9UXE,GVFPY35:KLYJCND,KWPLGDY:B527BPD,L62DG7N:KVR4R6V,LAJSEH5:PTX9BNM,LTD9SK6:GXXFAQ3,M7MMLGV:7T8UHBM,NDP7U9A:F8M8ABT,U3VDV4X:NAV5Q3F,X8C4DNV:GHQ4TMR,XESUGZF:KA9M7V5,ZHA854U:ZHT64KH,ZYKLZZG:LKDFUM7","V00>V01,V00>V11,V00>V20,V00>V24,V01>V02,V01>V06,V01>V07,V01>V18,V02>V03,V02>V17,V03>V04,V03>V08,V03>V15,V03>V22,V04>V05,V04>V06,V04>V19,V04>V20,V04>V22,V05>V06,V05>V10,V05>V14,V05>V20,V06>V07,V07>V08,V07>V11,V07>V16,V08>V09,V08>V20,V08>V23,V09>V10,V09>V22,V09>V23,V10>V11,V10>V12,V10>V14,V10>V23,V11>V12,V11>V21,V12>V13,V12>V16,V12>V23,V13>V14,V14>V15,V14>V16,V14>V18,V14>V22,V15>V16,V15>V21,V15>V22,V16>V17,V17>V18,V18>V19,V19>V20,V19>V23,V19>V24,V20>V21,V21>V22,V22>V23,V23>V24|17,8,22,16,3,6,19,0,9,18,15,5,4,20,14,10,21,2,23,11,7,24,13,1,12"],"36":["878050482,477019542,136722477,452280658,116798549","3SLRB9AKXJ9TTHC364B3R4UQ2MFY27P5MEF82XNWFSFFUFKDD437ZPMH4VU5GR2EUSRRZNXSF64CECKHPTSSMSALPUKUSVW59GDLQ36DZDN6QGXUE5B62MGLJKY3PPJW7Z437PJMNRUW5WJHXT8AJEP42NGVVMPFBW2XMV5SREFYMKLBMH8DVTLYSDLXMS4PVXHMJFRF6PMJVSG5RLZBK4CATQZJKB3N2YZ7NGVBHPJPF9PA8FGUZUSN4D5NWRCRMM9UBWG42UNCVFZNP76Y7UWR2N2KA4QN2FPHFQX2K6S6NAPVQWCWJRYP78AQUE5P4Y9A56MTSQA5PYJCHT57U54UDSKKB332XA8HWHP2ANLKNDAX3FGFKCC2HDJ3N8U4JBKRH2BKFGFHR3SMFPWGL9EJRQDWY44VXXD8TN9RUVHV46PDQ3V5BE2VDG8U8PV93JLUE7YKH4J4LLX54G67X4MPW8XN6G4GSA9SJYC5U6CT97JJ754XZC3NRHDFQKLGGJWU2VJ854E6XYPTRSUHH58MM22ZMJDM758G66PGR4UTFEXLPTGAPX5NARN3BJW2FPKUQZLFWWD8LKZY3SEL4S7FBUQZD2F7KC427KRCH3S2MYMKY243BY4UTLKWAGQKCKTKTV2FZ2LD3GJ75M7XMWBBDKJ75SZT3UXKU9S7EPRXHS2FQSPAA4DGFA6CXZ5X9Q4WG52DZ82FGUGJ8ED9HKYHCETPHKNP3DC9A42G98DSW5GWEXG36Z3ENQY4HBU28FT86E5KQUV8PVAAUBEJU3EC2GL2K5MM2MX3DA3XCW8CSGLR88CLGHANVND8GUPK2XJXF3824GMNU7TTS3P9DDNPCLLW47QESVH86QAPQ2H3RDQRFE68WJC5HQ3CSE5WKTC256W69KA7PPY8TCYM7MQBYTMR9JM5M7L4JPYQ7ZHYQLJRF43PBPD5W9L648GNVFPZY622LC76CD5AWFX9NJ9P6D"],"37":["110101111100111001000110000101000111010011100011011111111110010011000000110000010111001000000010001010011011010111010000001000011001010111111111011111100101110011110101111110110011110011100110001000110110001001011101111111111111101011111000000111011010110110000000010001011001110101110000100011011000111111000100101110010100011110101101110100101111111100010100010011000010010011011000101111001100110001001110111101000101100000110111100101011110000110110001110010011001110000100011001101101111101011001110010000011000011010001100111011000010110000001111101001110011000010110010","JNEKVWDYGTV9NGCTZR8HKMSJ36U9D2V2"],"38":["LBJLAKFG47U7WNIIFPMBGAHB46ULN7YOJIIQPADDB4KYFA6T","BCABCBBCABACDCCBBCDDBABDADCAABAACDDDCABDACBBDCDBABACCAADDACBBBDCDACCCCBBCCABBDBABCAAAADBDCDDCBCADAABCBADAACABCACDDAADCBDCBBAABCBDBAAACADBDBBDADBDCCDCDACADCDBCCDACCDADBCCDCCBDDAADADBCCACDDCBBACCCDADDCCCCCADDDBABCDBADBCDAC|f4916f804d91ffbe8e4d02a7ec85d8f22186c9e4ff1b5bbe4261b31576fb0c86"],"39":["LBE7GTQLWFU4GN6DEUCB6W2WCOZVS5UOJ2HD637U6SWPRUG5","647467962957412697553244471508664334773232564|C07,C08,C16,C19,C20"],"40":["2U3YQ8KXL5QY2C2BUSFJAN8FRGNN5EEX","WZUGNVSSJWQKVLQNTCH2KTKJY89KU4XKKCWGDNR2UG3QXR8VRK7VK9TCRPHHF7KVDLNQ3JXHW2DA8LWUNMN9VHKDN36ZP8A2NFPMB6W6X4L7EVQSY4WUDDU7ALJ8ZA9RRKHZLFR545R6542495PBPRFMNT9AQ7MH4C7EPAT44TUWE8WG45TMC73SEM7PX64R23UM55SHBC2DX49KYMJSK25E8VMQMN9CK9WKWXTKQZ7B3PBEKBWE2G36C25P64FG8LF5AXWL4UEARUU975B6"],"41":["124|A(A(0),A(A(0),A(A(3),A(A(0),A(A(3),A(A(A(A(A(A(A(A(C(2),B(A(0),B(A(0),B(1)))),A(C(2),B(A(3),B(A(3),B(1))))),A(0)),A(C(2),B(2))),A(0)),A(3)),A(C(2),B(A(0),B(1)))),A(3)))))))","19,25,4,-17,-19,26,14,11"],"42":["9UC2XKWYYQC3TK22W89GWGQTL52CDNTE","2,5|7,4,12,5,-10,-10,14,6|I02,I03,I06,I08,I10,I11,I12,I13,I16,I17,I22,I25,I32,I39"],"43":["9JSRCJXEVN2D8USCBBTLME9PWAAAV9WL","salt-one-hides-ember-many-past|glass-many-guards-iron-one-present|river-one-hides-seed-many-past|thorn-many-carries-glass-many-past|wind-one-trades-frost-one-past|glass-many-trades-dawn-one-future|glass-many-trades-seed-many-future|iron-one-forges-seed-many-present|glass-many-calls-river-one-present|wind-one-forges-salt-many-past|frost-one-marks-wind-many-past|stone-one-carries-salt-one-past|ember-many-carries-seed-many-future|thorn-many-hides-oak-many-present|river-one-carries-copper-one-present|ember-many-carries-wind-many-present|moss-many-guards-salt-one-future|glass-many-sees-copper-many-present|ash-many-carries-copper-one-past|moon-many-trades-cloud-many-present|oak-one-marks-thorn-one-future|moon-one-marks-dawn-one-future|moon-one-hides-wolf-many-future|frost-many-follows-glass-one-present|wolf-one-follows-dawn-one-future|copper-many-guards-wolf-one-future|ember-one-hides-glass-many-present|moon-one-opens-river-one-future|river-one-marks-cloud-many-future|wind-many-marks-seed-many-past|river-many-trades-iron-one-past|copper-many-hides-wolf-one-present"],"44":["2MPFB6RBZXHQT9KKM6LDTECX9WHK8PR2","OWZTE5QADQGAA22UXAGYM2IIANOD6PH3AFOSO4BJX67VNCRE"],"45":["3457618221734568761584231264387585321746438672515841263767285314","158,21,125148874195621,69541576189021"],"46":["U944PHCX5FRGWYBXY88FLLN8K42E8CAT7FBEGQSJ9BPUPHDQNEG2T7DH8XHSWKLBB2MMQKY4TZAAA57P5JJ46GC4DUJZYL3L","MVRW3QXY7GWLQ4HGVGMYM3CGBY8DY6UW"],"47":["26903,261218,287447,319336,348576,521599,709629,854118,934354","3321302223000031002313332000120330232030332033023133010221131020230102233303111212200"],"48":["25,49,61,104,129,227,231,232,251","84|RRRRRRRRDRRRDDDRDULLULLLDDLLLLRRUURUUUULLUUURRULLLLLUULULLDLDRDDDLDDRRRURU"],"49":["1741317597948","98,13,140,105,203,217,35,236,247,101,184,0,163,213,230,209,59,40,144,36,105,251,91,149,213,152,118,138,110,139,199,30,169,166,188,60,75,195,21,89,222,254,126,194,38,129,102,11,200,252,0,15,151,4,185|E0000,E0002,E0006,E0008,E0012,E0019,E0025,E0026,E0038,E0044,E0054,E0066,E0068,E0077,E0086,E0094,E0095,E0098,E0102,E0104,E0107,E0125,E0128,E0148,E0160,E0164,E0178,E0179,E0184,E0211,E0237,E0251,E0254,E0255,E0262,E0263,E0271,E0272,E0290,E0291,E0295,E0298,E0304,E0311,E0312,E0326,E0352,E0353,E0356,E0360,E0367,E0376,E0380,E0381,E0384,E0385,E0407,E0408,E0414,E0416,E0425,E0428,E0443,E0448,E0452,E0468,E0475,E0478,E0490,E0494,E0495,E0503,E0505,E0507,E0514,E0516,E0521,E0522,E0525,E0531,E0543,E0544,E0546,E0548,E0550,E0555,E0558,E0564,E0575,E0577,E0578,E0604,E0608,E0615,E0624,E0628,E0633,E0649,E0652,E0653,E0656,E0658,E0659,E0671,E0689,E0694,E0706,E0709,E0711,E0712,E0721,E0725,E0742,E0748,E0761,E0764,E0765,E0768,E0770,E0772,E0773,E0778,E0780,E0781,E0784,E0785,E0788,E0794,E0796,E0798,E0800,E0815,E0816,E0823,E0829,E0830,E0839,E0846,E0847,E0853,E0880,E0882,E0887,E0889,E0895,E0897,E0903,E0917,E0921,E0930,E0937,E0939,E0942,E0950,E0951,E0967,E0969,E0973,E0974,E0977,E0984,E0988,E0990,E1003,E1015,E1018,E1021,E1025,E1031,E1035,E1040,E1042,E1046,E1051,E1057,E1060,E1069,E1076,E1083,E1085,E1096,E1097,E1099,E1103,E1113,E1130,E1134,E1143,E1145,E1151,E1166,E1168,E1177,E1179,E1180,E1186,E1200,E1202,E1205,E1207,E1212,E1213,E1218,E1221,E1224,E1226,E1230,E1232,E1234,E1237,E1251,E1254,E1256,E1268,E1271,E1272,E1273,E1288,E1303,E1306,E1313,E1314,E1320,E1336,E1337,E1338,E1339,E1340,E1341,E1348,E1354,E1357,E1359,E1382,E1383,E1385,E1388,E1389,E1390,E1391,E1392,E1404,E1407,E1415,E1419,E1420,E1430,E1432,E1438,E1445,E1447,E1453,E1454,E1460,E1461,E1468,E1470,E1471,E1478,E1482"],"50":["T3RDS66XBVD5326VVXWTZ4NF6Y56AYZF","65543,29227,3417|32226,33532,13404,33861,24828,19077,12004,17573,2017|35055,60683,38879,2013,52553,35104,38438,49876,8081|12251,12416,18966,31732,32229,38947,42853,46674"],"51":["5NZAH6MUS2UA4SL4RQRURPZEZ3M9S8AV","V2MWSQGUGO4R5FWIMD5KVQF3J52X6PWPNCVMI2XOPL4ZSNGLUTMZWFJ2NPFEQIZQYQU6LTXSGSFAP5|K01,K03,K06,K07,K09,K16,K21,K26,K31"],"52":["63958","4KQLN6KP8R3V2BZSHU3SNPFZRWFQJ4XU"],"53":["CVUBA696DLJK94YG4EVFQWYBNYD26N69","FCPWY937YDT88MXQQF943HGRTAPMNU8CNNYFD8Y6TM7CFS72M3F3WDBYJC5R58UGZSQMJZ2R34GYJ7SQ2TKKABWHMBGY29UV2WE2EC966HJB5N3ZUJLMNMCH|0,4,5,6,1,3,2|1000001"],"54":["6HFVNDE3D3P4IXH7CYJOO43TOCSRMYC3BK2FYJDUWAKKZ74Y","72YSES9Z4WYRDZXSJ3F976FXPEZHD4BWY636YMQ9UXWLSWRKXBS6X678JCCKR63WK5PNKF6H7A4KH5Y3VRC4FAUHN4KWHWK4CXV8XBRQ873GYY33YCATY949Q3KHRB39ZGHKZPSA3PYU9Q2R9CFVE833KECQADN2FTBE8L5PHEU3HKNA38GASTSNVJJAG4J335TBU95PRG4C6M563K7URTZ33CR92H3FZ6WZUFQFSAKEYZE9EGBZYNPNEJUMSC5ZLTX9ZSXSY9CJYY9VY23WPEWGEZ4AFRAHVKUXS9M6H3ZG37PS4G4WSDQTH6KTVTVHNDYBMVNJ7FXAX25U2W7MF3LGJBS55TQE47G82RVA6Y53Z55GYLKX896GKENDGBGRMETVN4UEYDCNBM39SYYSQTCZHHPVLA5WWPLSMTLKKMGRDA5VNMF5Z8YCR3DYJ3JUBLA7AB63HXXXBFNFXLY7XTLYUAPQZU6S74J3GLTVC8CANW9UWX58BQW8BLQSB6V9FFQNNZZVNX55KXCT37FGDRGGS77F52Z9BAGCUAAVP4THL3GKPY49HMM69LBTTYMQYD8R758NBE3R3EG4YXJMNHUXE6RWC5URZH5XQLF3PK7MLLPRME5M9GCYCVNR76PQ4U5Z2XF383N3SV7RBZFHT389AP8JVYHES4THBNU8EZEVHQ8HA322AB4A9DHPZZHNZ7JBXS4G3U785VLWAFQRL7DU2SEBMZZFCWLGGSTUSZAAQRU28XMJJ4CLVDSKTWHTEYU3SZH62Q3S88TZFZKEH9BX7QGHT9663PBMATGSHQENRUMVXTT3M8H6QN6Z87YD75D39E662CGGNUD5S89RR9P3PYUAX7XZWGQBYX9997LQYQ6WETEXMR9ULEMS4J6K6283DYEZXYQU2M37F6P8PHFN2VTAN65K96QRXVNPKLFN9R3KCCCVYN33J7NUECDTBGETCVLQTDB68U6HSVMGNSNUHV9T5HVRGWXBGXUCKFY8Q4N96KYBL4MAVYALCB54YHYQF2HESUX3RJVBV8W6S2RSPB4UQZDDWF25BSN9Y2RDHNMAKK92QTZY6DB2NYXD9CAAH4QAWXJ3XARKDLFTUUCU4RK596EJ|674XHEK6E,6LFDNRYXU,9L8F3URPL,AJBSCQUSC,DCGS3THH8,DDVDK79M4,DPJ9FA5H8,FCRXAVQFK,FMN4XRDAY,K3UUA9HNN,KS7WJL34J,KSEAA3YKK,L84JLCUET,RLXH7KMSN,XEGDGHAFB,ZAZ9JY24N"],"55":["12901","31026,61296,51136,47684,13941,1118|32650,1117,65313,60999,1|1337,11167,17331,26191,26779,27646,37278,40206,45869,49613,57887,60325"],"56":["7,6,8,10,5,9,1,0,2,4,3|8950","34XAZATHLGV62IKDGJSCUVCJV2Q7GSRTEOX26WWKXMTTOAN6"],"57":["JR3NTJ,JFHGQ2,66FWDM,JW7MR5,5AJ233,73STUM,GV22MA,WC7LBB,Z8LJJY,K3A9UC","M02,M08,M09,M10,M11,M12,M13,M15,M16,M17,M18,M19,M21,M26,M29,M30,M34"],"58":["YC2SYKV4PJ4GHZH8LUAZQB3MBJTNEPKE","030200310003101111322232032102313222|H00,H07,H10,H18,H57,H58,H59"],"59":["G9WYSCVBMBYNPVQMK2E4TX3W7V3Z6U3U","36456,40905,43542,32174,20692,33018,10483,23464|48246,9041,56974,32186,9454,24514,58659,1111|99,4815,11119,13691,14909,15473,15805,20710,26928"],"60":["02e6fd43bd92e5a256878ccb670c824a|2,0,1|166,89,90|5,2,12,9,11,15,13,1,8,0,6,14,4,10,3,7|53:ROL,70:XOR,88:XORMIX,90:MUL,118:MIX,125:ADD,233:SWAP","111111001011110000101111001100100101101110001100000111111101110111111100001111011011110000101011001010111001110010011011011100000110011101000111010111000101011000011001100011000100101101100000111110010100001111010110010000111110110010011010010101111111111010010011111111000101010100100001111110000011110000111000010110110101010011111110001001100110101011101101101100111100111101010100101010100101000001111000110001101110001110001010001011001100001111100010100111111110111100101010111111000011110101101011010111111001001010011101100110101011111000010001100001010010010001010101"]}
````

### `answers/folio01.txt`

````text
15392,26253,8905,56688,20668,42328|37818,62304,47019,47765,1|937,8448,10157,16570,31082,32984,35452,38355,42619,51631,52215,52436

QVCRH7MKQ5T797A3HCG3X36QWSM9NRHP
````

### `answers/folio02.txt`

````text
65539,54697,44907|16660,13410,60297,3309,50714,37537,58495,39708,26495|22880,394,443,47481,7661,57740,38132,39967,9924|3763,18491,35121,41807,47872,59720,64441,65496

R5A7B7W5HSYS9C386JHGY4H4RHNH6ZS9QF2QAH8L8SHETECYHJ7CJZ5BKSKKMKNGLDR2ASV2EL7CT95TGNVZVBM2A4FJS8LQ
````

### `answers/folio03.txt`

````text
7ace3a9abdbb52cc4801071ab5a5221df8e35b1b|0,2,12,1,7,8,4,3,6,14,18,13,19,15,9,10,5,16,17,11|19:MIX,37:XORMIX,63:SWAP,70:ADD,218:ROL,230:XOR,244:MUL

965|333222112211032002313
````

### `answers/folio04.txt`

````text
0101111001010111000111010011110011001011011001011100110100001101010000001100001001111100111000011110000000100010000110010101011010111010101100110001010110000100001001001

NJYCXBSKK6U6QONYWCF3RU6CESZH2XLHAJLSCG7XOXCO6AZE
````

### `answers/folio05.txt`

````text
GXQ2AAY9HJ2FWVCBWJP57D257NVKZR32TXRVNAP9K43N9RFQMS42CFUTQDJN54KBR6SR5CU8B3JAK4KY5E3BNJTZWV7BK5AWSK3CCXZNSYMBW6BU6UUVHVYQGLC7EJP76ULSTWFSUFH22UNE7CTCM8FMZDWUYUGE7F8XWZMTP2UAPTJR6L3GN4VUDHLKWVBKW7HUYPPQ7ZLF4NYS5YUXY87AMW2KJHHDGCX7FRFHNUY5E5FJL85TZHPWECXTU4AVDW66SCY4ZEV5DK555SH2TANUHEVFWX5AG6Z2GR6X32HHE6778EZBFBEDXZDKCSBEGK4MAUL84XRCPGSVP3UXNRJ2GRBHTK799223HSDS3T9LY37BWZA45TCJVCGEYWVLZ8MXG8LVBAFPYXUPQEGSMZ7RKVFF96BRAEU9KPCZ4GCDCV35V2798RKREFR3KC8M3VALDHSDRLHF2VWA7T766P5M5C65J796MT9MTA4G8VH4DPKRLXQU5PM832CWD4YM82NM5RF6VXFCFNXEWRLVTXW86X2UETS5MCA2STH762QDRRSMBA8SQCXWR2L3HKUZ3RXGKTWZEZ88DXNFEUU3PGUESYDBAT5UDAJ6KPZVDXCMW7WZMX8BWUR68S8QYN9HLBP3CDMW28AJEN8UFVH559QVMB83XZ4UNXTN4NVVD2LNJA3UKYVV5STCZCMMBRAHE4BXS52WADM4ABQA45DG3MN2FQMXBNFY4M2DTFLTV7CMFZ3ZP3Z97ZK37U5AXM6HQMF3M2ZVNBFPRM5PD53ADU8GXF736T5TJ7WBELVJSBP6FGJ3PQTD2A5PKPRNHTP56SP32T7CCR537PSA25BVVESSUVM65U88W5F23M5AGBKW2DGQDQYLYPT38W9WCLPCKFF6LD4GN7QQMUBRWZNBNR4AVTKFVSMGL7B23QZ3WQ99QAJN935ESC6JSGAQEBLXLXLHVBRCCVSRHH75694HBG6S8LWCD9USMBMHAVY5BQF9C95DM2S3HRRAZ682247UP6P6M2LFUJB94BDB8GG7F8QZDG6QPABCD5QBRWCGDGB66Y8SGUACX8A45L2C5KNMGCX3L3N2URRS99VKQAXA6UAAYTAX5GSZ|4HFCQU4BK,7NXJJ24QK,95QMXSJ9N,DREGEVCTD,FGD9ZUSZ5,H55PLAMXW,HHX7ZUCVU,HNNHEPDMU,K3W43NTQR,M57EKZM3Q,PTLNPMY69,PZMFG4DG6,QCPJ7BL38,QFRWJNM7A,SW4B8965M,UNJFRE8L3

5,1,9,7,6,0,2,3,10,4,8|8980
````

### `answers/folio06.txt`

````text
245,37,48413722964487,111532641741141

33652
````

### `answers/folio07.txt`

````text
18763338640782975630448766581274

JWWWZK6N5AATJWM8DC3H3DH75F5DJU9FN74GMSAPFFQQ4ZTUNJ6UR32GNSDRWJW4EUXEPZ83A4X3QPMF4EVWYHPYSWZZBULVCK6FP5XCWD9KYWFTPZYWWKKHJAJXW7DB4X5JHBLLWWQE|zz,fyj,hqkd,rt,ep,tpc,tymp,ngsr,afcx,mw,hcgy,yhr,edn,evt,zb,csy,gwvy,zgz,bqjx,zd,dw,fzxw,zq,czp,wzw,fbza,xh,udk,kwzp,jz,tt,ru
````

### `answers/folio08.txt`

````text
GS79AHSKTUSVAHZRYA4P5ERAXRU9UVVN

YGCR5KIAALXAAWJKA4D4SSB6GHBFR4VMOILLO35M4AZ4VBAT
````

### `answers/folio09.txt`

````text
7PBMKD6LH6SJCE9E233EUWX7CTWNYLDK

BACBACBDBDCCCDAABACCACBCACBAAAADCCBABCCBDCDCBDCBDCDCACADDBABACBACBABADADBDBBBACCCDCCDCBCDCDDCBBADDBACCACACBCADCCCACDBBBACABACBABCBBCCBCBBACBCBCBCBABBADCDDDCDACCBAADCCACBCDBBADCCBCCCBCBADAADBCCDDBCBCAADBBADBBDCDDABCBBDCDA|9c924f1cdb8be8e4772fc8dc846fca154dda89945b19c4bda1b278c8dc058f4e
````

### `answers/folio10.txt`

````text
HVQEBSZR7QO2M272VYAPU6FYRS4ZP22L

D7LLPCSQZ567SXLDTUER653Z76QGF2K6
````

### `answers/folio11.txt`

````text
65MI523XJOHJNIK5KLCPWE3TCUI4MOHE5FSIMBXVMRKO22XM

36959,34481,13639,31904,40128,3485,49305,29609,25331,38957,33303,19207
````

### `answers/folio12.txt`

````text
D9DBHMA9WWP6MRPBLEG4YHTERA9FTS6FY6F7RKCLS9K62B3LGU27DXXUJB46P8SZY7Z7VJ6JULZHM463G8MXV66GLN23DHY3|1,-1,-2,2,-1,2,3,-1,2,-41

E9PXLW9SDH9HGGAD8WBLHE4KQFQMCLEJ
````

### `answers/folio13.txt`

````text
GFPDVOITQVGLRTAIE264UOLJNL44ITTBF5C6THCCCXZH776N

WYQLMDSESRMKCIJF3MMEDKCKKZPLXJJEJOG45IUJT7NEAGFE
````

### `answers/folio14.txt`

````text
5,53,58,102,105,121,143,168,194

LS9K4WLCDWLC9FKNB2ELMC9L6L6VCXP897MG9MB9B6VUCDPLLWZPXAGWGHFLEPWGJWH98YK949VWXFFD|a7a3a6a2afabaeaae7e3f4f0efebfcf8a5a12024ada9282c6165f6f2696dfefab7b3b6b2bfbbbebaf7f3e4e0fffbece83531b0b43d39b8bcf1f56662f9fd6e6a272322262f2b2a2e676370746f6b787c2521a4a02d29aca8e1e57276e9ed7a7e373332363f3b3a3e777360647f7b686cb5b13430bdb93c387175e2e6797deaee878396928f8b9e9ad5d1d6d2ddd9deda050190940d09989cd3d75450dbdf5c58979386829f9b8e8ac5c1c6c2cdc9ceca959100049d99080c4347c4c04b4fccc8070312160f0b1a1e555152565d595a5e858114108d891c185357d0d45b5fd8dc171302061f1b0a0e454142464d494a4e151184801d198c88c3c74044cbcf484c
````

### `answers/folio15.txt`

````text
35080

8,14,37,5,33,24,1,23,36,40,5,5,35,19,41,21,41,34,3,9,6,35,39
````

### `answers/folio16.txt`

````text
15,18,21,25,-25,20,25,12

KZZW9JAF585T38MC72EYX6XGFDAUN8FC2MUE3ZC9A8WM5HB5LYUMQNMD249SM5AU6UVN7JGNRCMSN4BG7LNXYAWGPQ|19,23,29|000
````

### `answers/folio17.txt`

````text
MYBEUNCFSZPCJTV3URYLNCU97DHRGQAT

90|LDDDDDRRLLUUUULUUULLLLULRDRRRDDDLLULLRRDDDDLLDDRLLLRDDDDLLRRRRRRRRRRRRRRRUDLLLRLLLLLUU
````

### `answers/folio18.txt`

````text
231,120,218,214,35,117,47,24,21,254,74,59,107,144,78,206,238,112,81,50,113,182,176,167,147,195,152,145,248,225,185,29,233,197,250,185,163,4,31,33,197,82,219,209,186,202,209,27,75,191,9,84,27,169,7|E0006,E0022,E0030,E0035,E0037,E0038,E0044,E0047,E0050,E0052,E0057,E0058,E0069,E0072,E0076,E0088,E0090,E0091,E0105,E0107,E0117,E0122,E0131,E0134,E0149,E0154,E0161,E0166,E0174,E0185,E0186,E0197,E0206,E0214,E0220,E0224,E0228,E0229,E0232,E0240,E0244,E0250,E0291,E0292,E0294,E0297,E0298,E0302,E0324,E0332,E0350,E0354,E0357,E0362,E0370,E0378,E0380,E0383,E0387,E0389,E0393,E0397,E0399,E0400,E0408,E0410,E0412,E0419,E0421,E0431,E0439,E0449,E0457,E0460,E0462,E0467,E0473,E0476,E0478,E0485,E0488,E0492,E0499,E0501,E0514,E0517,E0527,E0536,E0537,E0539,E0550,E0560,E0561,E0562,E0564,E0566,E0574,E0576,E0584,E0586,E0608,E0613,E0615,E0621,E0651,E0653,E0654,E0658,E0661,E0662,E0679,E0683,E0686,E0688,E0694,E0696,E0721,E0728,E0731,E0734,E0738,E0742,E0743,E0751,E0763,E0764,E0766,E0768,E0774,E0779,E0782,E0783,E0788,E0789,E0796,E0802,E0808,E0812,E0814,E0820,E0831,E0839,E0840,E0845,E0848,E0855,E0856,E0872,E0881,E0884,E0887,E0891,E0893,E0897,E0899,E0900,E0901,E0906,E0907,E0908,E0914,E0918,E0936,E0940,E0942,E0948,E0950,E0955,E0963,E0971,E0975,E0976,E0978,E0991,E1001,E1002,E1011,E1016,E1021,E1032,E1033,E1042,E1046,E1047,E1050,E1056,E1058,E1061,E1090,E1096,E1099,E1101,E1114,E1115,E1117,E1121,E1122,E1128,E1132,E1136,E1140,E1160,E1162,E1165,E1166,E1169,E1175,E1184,E1199,E1200,E1211,E1212,E1214,E1217,E1218,E1220,E1225,E1227,E1228,E1237,E1242,E1243,E1246,E1255,E1258,E1259,E1265,E1267,E1285,E1289,E1296,E1299,E1315,E1320,E1326,E1329,E1330,E1333,E1334,E1354,E1360,E1370,E1374,E1387,E1391,E1394,E1398,E1420,E1421,E1434,E1435,E1440,E1446,E1448,E1449,E1451,E1458,E1474,E1477,E1479

0,1,6,7,8,9,10,13,15,17,20,21,26,27,31
````

### `answers/folio19.txt`

````text
6BY6XYWGXANJD3TNX8FQV46GCBFCGWYR

SMTRSFNSXZQL34KOGY3JFFDGUQ6HPJJ5VIIUX6RVGTYODMCR
````

### `answers/folio20.txt`

````text
URT33F3D3YZVLARYQBJVB5MWYWY8CFDVX46MY8CHJQTSZA9SQQCQPEYDLPM2UT34NS7LVXR7CQMLHEWMMUK9LDS8QTZNE89NTNJFG6JD9LQ7DZMN5EMYSEBTP5K4BK65S7U3RDCSJLX9NAR6EQX8TZS73HRUHKZGJRHB38SN9673EKUF44XVRN4CQDMGNDFBAMZNPF36HLTN7PVUH8YUX4VTZKBXRWCYWXRQ5VTHF77VCQ9S2UYE888LGSTLFAWFDE3RP6NKKVX5FTWKGH5J

Y92UA5ZW335PFL9CSL4YNL2GN6ZUN6CUHC693HBU47M5NKSWZJZGPH7XKZTY89XMJ98PNYMY2PXX6T75PNHMZH|40:3,245:3|4:5,9:4,M:7,T:6
````

### `answers/folio21.txt`

````text
WJJQGXKU7CKRKUBNBN82PLNZGFUQDR3W

U2QQSZJURSZT8X65WZF4UXZSJCNF26E79GBTXR9E33TE4U2LDXUUJHLL89TNZM4L7DWQTUTK2WQ3YAV7LDRF595GZEMHN6VQ77BB2DXH5DZ4AQ8QFPS54PGX|1,0,4,3,5,6,2|0100011
````

### `answers/folio22.txt`

````text
f335de54efec6cbe75a759f4d1ec55dd|1,0,2|182,203,71|6,15,2,11,0,1,9,13,10,14,8,7,4,5,3,12|59:ROL,98:XOR,128:MUL,135:SWAP,176:ADD,202:XORMIX,222:MIX

QY86HQG6H73X3V42SPQ4GVWRTWE3A58Y
````

### `answers/folio23.txt`

````text
-6,-10,17,-15,10,22,5,10,1|7,1,6,5,3,0,4,2|3,-32|A000,A001,A002,A004,A005,A006,A007,A008,A010,A011,A013,A014,A015,A017,A020,A021,A023,A024,A029,A030,A033,A040,A041,A044,A045,B001,B008,B015,B016,B024,B030,B036,B037,B040,B042,B043,B044,B045,B047,B048,B050,B053,B056,B057,B062,B063,B065,B069,B077,B079,B085,B086,B088,B089,B093,B094,B097,B098,B099,B104,B105,B109

2858756597951
````

### `answers/folio24.txt`

````text
3033010112030221301123023003310201232230122013003131023011133020131022120032322100023

c2d4c,8327e,a1430,76218,e142d,ac0e3,c5b93,847c2,94db8,336ac,b40c6,ab6d2,b6270,a9fe1,90eaa,9dadf,ee77f,6f6f3,836a4,eaccd,384c9,10616,09aae,a39aa,38b5a,81c7e,375f5,34918,49198,cf9e7,68781,cd664,4bc8d,d08be,ce49a,7baef,68f65,b13a8,0f904,3e596,4992c,659ea,8d135,c6121,5569c,d5246,343cd
````

### `answers/folio25.txt`

````text
N3HVUX5X2V2GFVZ53NRESWXFJ3SCQKGZODNIOTYM5PZKJDU6AUIGF4YANAFGUCHB6HRA35AENJ6QY4|K00,K09,K11,K12,K14,K24,K26,K27,K35

6743518245382716216478355826134714753628735284618617425332816574
````

### `answers/folio26.txt`

````text
moss-many-marks-copper-many-past|cloud-many-follows-thorn-one-present|salt-one-follows-cloud-one-past|river-many-marks-moss-many-future|salt-many-trades-wind-many-future|frost-many-forges-oak-one-past|iron-one-trades-wind-one-past|glass-many-hides-dawn-one-past|river-one-sees-wind-many-future|stone-one-marks-river-many-past|frost-many-calls-copper-many-present|oak-many-trades-copper-one-future|seed-one-marks-stone-many-future|seed-one-opens-dawn-one-past|moss-many-opens-wind-one-present|river-many-forges-ash-one-past|dawn-many-opens-thorn-one-future|copper-many-marks-cloud-many-future|frost-one-calls-wind-many-present|iron-one-carries-river-one-past|wind-many-follows-wolf-one-present|copper-one-forges-ash-one-past|river-many-sees-iron-many-future|seed-one-opens-thorn-one-future|ash-many-trades-glass-one-past|glass-one-marks-seed-many-past|ash-many-sees-thorn-one-past|wind-one-follows-river-many-future|iron-many-opens-copper-one-past|stone-one-sees-copper-many-past|copper-one-opens-glass-one-future|wind-one-hides-cloud-many-present

NDBXNJ,HFYS6A,E5RW6Y,CQU3LR,5VJC8T,SUSLVR,CGJWCD,GS9MH8,4JM942,C5ETR3
````

### `answers/folio27.txt`

````text
211222001223033222223131333212133113|H00,H10,H19,H26,H45,H48,H57

111|A(C(C(C(C(C(C(D(1),D(C(A(2),C(A(2),C(C(3),C(A(2),C(C(C(C(C(C(D(1),D(1)),C(3)),C(D(1),D(1))),C(2)),C(2)),C(2)))))),B(0))),C(3)),C(3)),C(2)),C(B(0),C(D(1),D(1)))),C(3)),A(2))
````

### `answers/folio28.txt`

````text
M3AL3UVA4LMCN2W8399JWW3YF6XEUZPTCRK6GBG5XAHHRRZTNUG6TLBBZ3UN

1211781689216169895512799117677377380751536102|C04,C05,C06,C10,C21
````

### `answers/folio29.txt`

````text
PWMK2QCF55796KNCVP3SUAQ8PZPWSQVFQ84RSXEDBCHN96GPZKCWMSDP6CBG4JCQBFSYTES8U54UYVXYGPE8U7D58GB7UQRYNKMNEAKV4TX4J65DQ26S6WQAYWQZ2T2KHGMWUFQJKQVL8YBVCEMFBP9YEJPP27A6KV8TNP4XJ9LHTL747LMYTXAPWZPQZ768YFBLYFFH4X5G5SSPSJDD5N8S8C49UPG4BGBQF75EZSTKN26H56B8ZZWY56L4BFE89NTLJZ5C7MCTYLWHHJG65JRQCF6FNHJGW6FGUC236UGYNY2H634REWNFT35YPDCF9UDFEHD7WZTGPXCJDRU6BJCWG5P6DZDMUKJZSA9VYYH6AU8EZJ2A8R5KTSPY3N8QS2HVBS9MTQH32FXKVTGL8H427K9CNQYSUCUQE2ETRENGDPPAHYMJSSZ6UNHPJNEM84M6BZARHJSZXSYP8UBHKP7SBCF6L272U44ZSRY5649ZWSLE3NQCV9MF2DU4B76QCE3W93JEBVFWJBCEFPTU5YJ8KJM7967XC2LKZBWKTXCHN8QFDKJCMZQF3GXV68EM7E84U675VFC5AAS6UB8NGS6RQ7N8DDS9VQ6BT83WLZJRTH3KPUE8RZ65XEANGDZP6ERQEQRCSM3D4AQCVJSYEJT5CKVSNBAXPQWEQV4HJEEHXGEP9CMCX234HVH4SWEE42PVKG5BMEJ6ZX5WH3YDX2A7YCNS2QAQ7KRUAAH7UFRZ7VKYL29YEHGQQDZF2CYKHNXB2MJUGVM4VEGNVXA8UV68FZ43GTPYL9G682F5DQ2MM6DZ2HYLVQWQQ5FWWDDKSU4S2PKSNHH5W5VJ5D2VB3SL5N5NY6ZNU66H26CLEDLF5QD5CL9YKBS8HDA5SLVTWWSL54GQH2W73W9E55G4LCZGSUYNCTGUDR5KSX2SMP6HKX86RNSSQWU5VE7MU94UDVEAUA5745QPB7LCLKLBGS4X2B5ZZA4ECF6TZKASAE96U65P7EJZZ3YU32EN73E7CK5PDY8HCPGYQ3RNLZ7ZA9EX89JSC372

-99,42,38,-92,-2,5,-520|32,56,92,104,120,128
````

### `answers/folio30.txt`

````text
170|MMMMMIMMMMMMMDMMMMMMDIMMMMMIMMMMMMMMMMMMMMMMMMMMIMMMDMMMMMMMMMMMMMMMMMMMMMMIMMMDIMMMMMMMMMMMIMMMMMDMM

ZJF5MXHCMAA66FZ3JSJ737OFNLACIH6Y3OZLZHR3EGHSDY2K
````

### `answers/folio31.txt`

````text
M00,M01,M03,M08,M10,M11,M16,M18,M21,M22,M23,M24,M25,M28,M32,M33,M35

962|ECGBCGBCGBBBBBBCDCGCGCGCCDCDHEFAAAEGBCGBBEGGBBBBEFAAAEGBEGGBCAEFCGBBBBBBBBBCGBBBBBCGBBBCGBEFCGBCAAAEBCGBBCAEGGAAAEBBCGCHGBBBBCCGGBBCAEBBEFAAAEHGAEFCGGBBBCAEBBBCGGBBEGBBBEFCGBBBBCGH
````

### `answers/folio32.txt`

````text
KC78NVMQ27E2S3ELB6ZLLZ3AL3MDXBTR

22263,7813,64375,52400,51580,25746,10698,9456,25403,43377,31774|34645,2989,9460,1225,63303,53345,54953,63641,11426,53443,1828,5194,3296,3204,63891,19321,59927,4546,29898,3458,56960,24906,44762,4227,29823,39509,8658,25675,54443,14798,33471,9832
````

### `answers/folio33.txt`

````text
0,1|9,-11,-10,1,-13,3,-9,3|I00,I03,I06,I11,I15,I17,I18,I21,I24,I26,I30,I33,I36,I37

141456,160649,336926,546733,576176,601205,632783,669537,795282
````

### `answers/folio34.txt`

````text
12676,57916,3057,15884,2878,14960,31198,40560|25588,34477,35512,38078,40925,10020,14773,33579|2316,8643,15711,17957,17984,18769,21781,23310,26117

8R6EH3UA52Q2TGDK2D3NXTWML5H4WM5XHLAPSS9T8BEN3ZFYAQ9X2ZAK5N5D|ez:MIX,ko:SUB,mi:XOR,ra:ROL,su:ADD,ve:MUL
````

### `answers/folio35.txt`

````text
26ABQM5:34DSC8E,3GGJZHH:AHT8DWN,8DL6WEM:9BSXYTU,8DPYS6C:QBWBM34,8USTWCN:S27WWZD,9VM9QAN:BMM8X54,A4RYNFQ:4T488WC,ACENS9M:8THKBFD,C2RNXKP:7QC7UJD,EEPVHGG:9PXXT9Q,FYY4C5E:4AQ9UXE,GVFPY35:KLYJCND,KWPLGDY:B527BPD,L62DG7N:KVR4R6V,LAJSEH5:PTX9BNM,LTD9SK6:GXXFAQ3,M7MMLGV:7T8UHBM,NDP7U9A:F8M8ABT,U3VDV4X:NAV5Q3F,X8C4DNV:GHQ4TMR,XESUGZF:KA9M7V5,ZHA854U:ZHT64KH,ZYKLZZG:LKDFUM7

V00>V01,V00>V11,V00>V20,V00>V24,V01>V02,V01>V06,V01>V07,V01>V18,V02>V03,V02>V17,V03>V04,V03>V08,V03>V15,V03>V22,V04>V05,V04>V06,V04>V19,V04>V20,V04>V22,V05>V06,V05>V10,V05>V14,V05>V20,V06>V07,V07>V08,V07>V11,V07>V16,V08>V09,V08>V20,V08>V23,V09>V10,V09>V22,V09>V23,V10>V11,V10>V12,V10>V14,V10>V23,V11>V12,V11>V21,V12>V13,V12>V16,V12>V23,V13>V14,V14>V15,V14>V16,V14>V18,V14>V22,V15>V16,V15>V21,V15>V22,V16>V17,V17>V18,V18>V19,V19>V20,V19>V23,V19>V24,V20>V21,V21>V22,V22>V23,V23>V24|17,8,22,16,3,6,19,0,9,18,15,5,4,20,14,10,21,2,23,11,7,24,13,1,12
````

### `answers/folio36.txt`

````text
878050482,477019542,136722477,452280658,116798549

3SLRB9AKXJ9TTHC364B3R4UQ2MFY27P5MEF82XNWFSFFUFKDD437ZPMH4VU5GR2EUSRRZNXSF64CECKHPTSSMSALPUKUSVW59GDLQ36DZDN6QGXUE5B62MGLJKY3PPJW7Z437PJMNRUW5WJHXT8AJEP42NGVVMPFBW2XMV5SREFYMKLBMH8DVTLYSDLXMS4PVXHMJFRF6PMJVSG5RLZBK4CATQZJKB3N2YZ7NGVBHPJPF9PA8FGUZUSN4D5NWRCRMM9UBWG42UNCVFZNP76Y7UWR2N2KA4QN2FPHFQX2K6S6NAPVQWCWJRYP78AQUE5P4Y9A56MTSQA5PYJCHT57U54UDSKKB332XA8HWHP2ANLKNDAX3FGFKCC2HDJ3N8U4JBKRH2BKFGFHR3SMFPWGL9EJRQDWY44VXXD8TN9RUVHV46PDQ3V5BE2VDG8U8PV93JLUE7YKH4J4LLX54G67X4MPW8XN6G4GSA9SJYC5U6CT97JJ754XZC3NRHDFQKLGGJWU2VJ854E6XYPTRSUHH58MM22ZMJDM758G66PGR4UTFEXLPTGAPX5NARN3BJW2FPKUQZLFWWD8LKZY3SEL4S7FBUQZD2F7KC427KRCH3S2MYMKY243BY4UTLKWAGQKCKTKTV2FZ2LD3GJ75M7XMWBBDKJ75SZT3UXKU9S7EPRXHS2FQSPAA4DGFA6CXZ5X9Q4WG52DZ82FGUGJ8ED9HKYHCETPHKNP3DC9A42G98DSW5GWEXG36Z3ENQY4HBU28FT86E5KQUV8PVAAUBEJU3EC2GL2K5MM2MX3DA3XCW8CSGLR88CLGHANVND8GUPK2XJXF3824GMNU7TTS3P9DDNPCLLW47QESVH86QAPQ2H3RDQRFE68WJC5HQ3CSE5WKTC256W69KA7PPY8TCYM7MQBYTMR9JM5M7L4JPYQ7ZHYQLJRF43PBPD5W9L648GNVFPZY622LC76CD5AWFX9NJ9P6D
````

### `answers/folio37.txt`

````text
110101111100111001000110000101000111010011100011011111111110010011000000110000010111001000000010001010011011010111010000001000011001010111111111011111100101110011110101111110110011110011100110001000110110001001011101111111111111101011111000000111011010110110000000010001011001110101110000100011011000111111000100101110010100011110101101110100101111111100010100010011000010010011011000101111001100110001001110111101000101100000110111100101011110000110110001110010011001110000100011001101101111101011001110010000011000011010001100111011000010110000001111101001110011000010110010

JNEKVWDYGTV9NGCTZR8HKMSJ36U9D2V2
````

### `answers/folio38.txt`

````text
LBJLAKFG47U7WNIIFPMBGAHB46ULN7YOJIIQPADDB4KYFA6T

BCABCBBCABACDCCBBCDDBABDADCAABAACDDDCABDACBBDCDBABACCAADDACBBBDCDACCCCBBCCABBDBABCAAAADBDCDDCBCADAABCBADAACABCACDDAADCBDCBBAABCBDBAAACADBDBBDADBDCCDCDACADCDBCCDACCDADBCCDCCBDDAADADBCCACDDCBBACCCDADDCCCCCADDDBABCDBADBCDAC|f4916f804d91ffbe8e4d02a7ec85d8f22186c9e4ff1b5bbe4261b31576fb0c86
````

### `answers/folio39.txt`

````text
LBE7GTQLWFU4GN6DEUCB6W2WCOZVS5UOJ2HD637U6SWPRUG5

647467962957412697553244471508664334773232564|C07,C08,C16,C19,C20
````

### `answers/folio40.txt`

````text
2U3YQ8KXL5QY2C2BUSFJAN8FRGNN5EEX

WZUGNVSSJWQKVLQNTCH2KTKJY89KU4XKKCWGDNR2UG3QXR8VRK7VK9TCRPHHF7KVDLNQ3JXHW2DA8LWUNMN9VHKDN36ZP8A2NFPMB6W6X4L7EVQSY4WUDDU7ALJ8ZA9RRKHZLFR545R6542495PBPRFMNT9AQ7MH4C7EPAT44TUWE8WG45TMC73SEM7PX64R23UM55SHBC2DX49KYMJSK25E8VMQMN9CK9WKWXTKQZ7B3PBEKBWE2G36C25P64FG8LF5AXWL4UEARUU975B6
````

### `answers/folio41.txt`

````text
124|A(A(0),A(A(0),A(A(3),A(A(0),A(A(3),A(A(A(A(A(A(A(A(C(2),B(A(0),B(A(0),B(1)))),A(C(2),B(A(3),B(A(3),B(1))))),A(0)),A(C(2),B(2))),A(0)),A(3)),A(C(2),B(A(0),B(1)))),A(3)))))))

19,25,4,-17,-19,26,14,11
````

### `answers/folio42.txt`

````text
9UC2XKWYYQC3TK22W89GWGQTL52CDNTE

2,5|7,4,12,5,-10,-10,14,6|I02,I03,I06,I08,I10,I11,I12,I13,I16,I17,I22,I25,I32,I39
````

### `answers/folio43.txt`

````text
9JSRCJXEVN2D8USCBBTLME9PWAAAV9WL

salt-one-hides-ember-many-past|glass-many-guards-iron-one-present|river-one-hides-seed-many-past|thorn-many-carries-glass-many-past|wind-one-trades-frost-one-past|glass-many-trades-dawn-one-future|glass-many-trades-seed-many-future|iron-one-forges-seed-many-present|glass-many-calls-river-one-present|wind-one-forges-salt-many-past|frost-one-marks-wind-many-past|stone-one-carries-salt-one-past|ember-many-carries-seed-many-future|thorn-many-hides-oak-many-present|river-one-carries-copper-one-present|ember-many-carries-wind-many-present|moss-many-guards-salt-one-future|glass-many-sees-copper-many-present|ash-many-carries-copper-one-past|moon-many-trades-cloud-many-present|oak-one-marks-thorn-one-future|moon-one-marks-dawn-one-future|moon-one-hides-wolf-many-future|frost-many-follows-glass-one-present|wolf-one-follows-dawn-one-future|copper-many-guards-wolf-one-future|ember-one-hides-glass-many-present|moon-one-opens-river-one-future|river-one-marks-cloud-many-future|wind-many-marks-seed-many-past|river-many-trades-iron-one-past|copper-many-hides-wolf-one-present
````

### `answers/folio44.txt`

````text
2MPFB6RBZXHQT9KKM6LDTECX9WHK8PR2

OWZTE5QADQGAA22UXAGYM2IIANOD6PH3AFOSO4BJX67VNCRE
````

### `answers/folio45.txt`

````text
3457618221734568761584231264387585321746438672515841263767285314

158,21,125148874195621,69541576189021
````

### `answers/folio46.txt`

````text
U944PHCX5FRGWYBXY88FLLN8K42E8CAT7FBEGQSJ9BPUPHDQNEG2T7DH8XHSWKLBB2MMQKY4TZAAA57P5JJ46GC4DUJZYL3L

MVRW3QXY7GWLQ4HGVGMYM3CGBY8DY6UW
````

### `answers/folio47.txt`

````text
26903,261218,287447,319336,348576,521599,709629,854118,934354

3321302223000031002313332000120330232030332033023133010221131020230102233303111212200
````

### `answers/folio48.txt`

````text
25,49,61,104,129,227,231,232,251

84|RRRRRRRRDRRRDDDRDULLULLLDDLLLLRRUURUUUULLUUURRULLLLLUULULLDLDRDDDLDDRRRURU
````

### `answers/folio49.txt`

````text
1741317597948

98,13,140,105,203,217,35,236,247,101,184,0,163,213,230,209,59,40,144,36,105,251,91,149,213,152,118,138,110,139,199,30,169,166,188,60,75,195,21,89,222,254,126,194,38,129,102,11,200,252,0,15,151,4,185|E0000,E0002,E0006,E0008,E0012,E0019,E0025,E0026,E0038,E0044,E0054,E0066,E0068,E0077,E0086,E0094,E0095,E0098,E0102,E0104,E0107,E0125,E0128,E0148,E0160,E0164,E0178,E0179,E0184,E0211,E0237,E0251,E0254,E0255,E0262,E0263,E0271,E0272,E0290,E0291,E0295,E0298,E0304,E0311,E0312,E0326,E0352,E0353,E0356,E0360,E0367,E0376,E0380,E0381,E0384,E0385,E0407,E0408,E0414,E0416,E0425,E0428,E0443,E0448,E0452,E0468,E0475,E0478,E0490,E0494,E0495,E0503,E0505,E0507,E0514,E0516,E0521,E0522,E0525,E0531,E0543,E0544,E0546,E0548,E0550,E0555,E0558,E0564,E0575,E0577,E0578,E0604,E0608,E0615,E0624,E0628,E0633,E0649,E0652,E0653,E0656,E0658,E0659,E0671,E0689,E0694,E0706,E0709,E0711,E0712,E0721,E0725,E0742,E0748,E0761,E0764,E0765,E0768,E0770,E0772,E0773,E0778,E0780,E0781,E0784,E0785,E0788,E0794,E0796,E0798,E0800,E0815,E0816,E0823,E0829,E0830,E0839,E0846,E0847,E0853,E0880,E0882,E0887,E0889,E0895,E0897,E0903,E0917,E0921,E0930,E0937,E0939,E0942,E0950,E0951,E0967,E0969,E0973,E0974,E0977,E0984,E0988,E0990,E1003,E1015,E1018,E1021,E1025,E1031,E1035,E1040,E1042,E1046,E1051,E1057,E1060,E1069,E1076,E1083,E1085,E1096,E1097,E1099,E1103,E1113,E1130,E1134,E1143,E1145,E1151,E1166,E1168,E1177,E1179,E1180,E1186,E1200,E1202,E1205,E1207,E1212,E1213,E1218,E1221,E1224,E1226,E1230,E1232,E1234,E1237,E1251,E1254,E1256,E1268,E1271,E1272,E1273,E1288,E1303,E1306,E1313,E1314,E1320,E1336,E1337,E1338,E1339,E1340,E1341,E1348,E1354,E1357,E1359,E1382,E1383,E1385,E1388,E1389,E1390,E1391,E1392,E1404,E1407,E1415,E1419,E1420,E1430,E1432,E1438,E1445,E1447,E1453,E1454,E1460,E1461,E1468,E1470,E1471,E1478,E1482
````

### `answers/folio50.txt`

````text
T3RDS66XBVD5326VVXWTZ4NF6Y56AYZF

65543,29227,3417|32226,33532,13404,33861,24828,19077,12004,17573,2017|35055,60683,38879,2013,52553,35104,38438,49876,8081|12251,12416,18966,31732,32229,38947,42853,46674
````

### `answers/folio51.txt`

````text
5NZAH6MUS2UA4SL4RQRURPZEZ3M9S8AV

V2MWSQGUGO4R5FWIMD5KVQF3J52X6PWPNCVMI2XOPL4ZSNGLUTMZWFJ2NPFEQIZQYQU6LTXSGSFAP5|K01,K03,K06,K07,K09,K16,K21,K26,K31
````

### `answers/folio52.txt`

````text
63958

4KQLN6KP8R3V2BZSHU3SNPFZRWFQJ4XU
````

### `answers/folio53.txt`

````text
CVUBA696DLJK94YG4EVFQWYBNYD26N69

FCPWY937YDT88MXQQF943HGRTAPMNU8CNNYFD8Y6TM7CFS72M3F3WDBYJC5R58UGZSQMJZ2R34GYJ7SQ2TKKABWHMBGY29UV2WE2EC966HJB5N3ZUJLMNMCH|0,4,5,6,1,3,2|1000001
````

### `answers/folio54.txt`

````text
6HFVNDE3D3P4IXH7CYJOO43TOCSRMYC3BK2FYJDUWAKKZ74Y

72YSES9Z4WYRDZXSJ3F976FXPEZHD4BWY636YMQ9UXWLSWRKXBS6X678JCCKR63WK5PNKF6H7A4KH5Y3VRC4FAUHN4KWHWK4CXV8XBRQ873GYY33YCATY949Q3KHRB39ZGHKZPSA3PYU9Q2R9CFVE833KECQADN2FTBE8L5PHEU3HKNA38GASTSNVJJAG4J335TBU95PRG4C6M563K7URTZ33CR92H3FZ6WZUFQFSAKEYZE9EGBZYNPNEJUMSC5ZLTX9ZSXSY9CJYY9VY23WPEWGEZ4AFRAHVKUXS9M6H3ZG37PS4G4WSDQTH6KTVTVHNDYBMVNJ7FXAX25U2W7MF3LGJBS55TQE47G82RVA6Y53Z55GYLKX896GKENDGBGRMETVN4UEYDCNBM39SYYSQTCZHHPVLA5WWPLSMTLKKMGRDA5VNMF5Z8YCR3DYJ3JUBLA7AB63HXXXBFNFXLY7XTLYUAPQZU6S74J3GLTVC8CANW9UWX58BQW8BLQSB6V9FFQNNZZVNX55KXCT37FGDRGGS77F52Z9BAGCUAAVP4THL3GKPY49HMM69LBTTYMQYD8R758NBE3R3EG4YXJMNHUXE6RWC5URZH5XQLF3PK7MLLPRME5M9GCYCVNR76PQ4U5Z2XF383N3SV7RBZFHT389AP8JVYHES4THBNU8EZEVHQ8HA322AB4A9DHPZZHNZ7JBXS4G3U785VLWAFQRL7DU2SEBMZZFCWLGGSTUSZAAQRU28XMJJ4CLVDSKTWHTEYU3SZH62Q3S88TZFZKEH9BX7QGHT9663PBMATGSHQENRUMVXTT3M8H6QN6Z87YD75D39E662CGGNUD5S89RR9P3PYUAX7XZWGQBYX9997LQYQ6WETEXMR9ULEMS4J6K6283DYEZXYQU2M37F6P8PHFN2VTAN65K96QRXVNPKLFN9R3KCCCVYN33J7NUECDTBGETCVLQTDB68U6HSVMGNSNUHV9T5HVRGWXBGXUCKFY8Q4N96KYBL4MAVYALCB54YHYQF2HESUX3RJVBV8W6S2RSPB4UQZDDWF25BSN9Y2RDHNMAKK92QTZY6DB2NYXD9CAAH4QAWXJ3XARKDLFTUUCU4RK596EJ|674XHEK6E,6LFDNRYXU,9L8F3URPL,AJBSCQUSC,DCGS3THH8,DDVDK79M4,DPJ9FA5H8,FCRXAVQFK,FMN4XRDAY,K3UUA9HNN,KS7WJL34J,KSEAA3YKK,L84JLCUET,RLXH7KMSN,XEGDGHAFB,ZAZ9JY24N
````

### `answers/folio55.txt`

````text
12901

31026,61296,51136,47684,13941,1118|32650,1117,65313,60999,1|1337,11167,17331,26191,26779,27646,37278,40206,45869,49613,57887,60325
````

### `answers/folio56.txt`

````text
7,6,8,10,5,9,1,0,2,4,3|8950

34XAZATHLGV62IKDGJSCUVCJV2Q7GSRTEOX26WWKXMTTOAN6
````

### `answers/folio57.txt`

````text
JR3NTJ,JFHGQ2,66FWDM,JW7MR5,5AJ233,73STUM,GV22MA,WC7LBB,Z8LJJY,K3A9UC

M02,M08,M09,M10,M11,M12,M13,M15,M16,M17,M18,M19,M21,M26,M29,M30,M34
````

### `answers/folio58.txt`

````text
YC2SYKV4PJ4GHZH8LUAZQB3MBJTNEPKE

030200310003101111322232032102313222|H00,H07,H10,H18,H57,H58,H59
````

### `answers/folio59.txt`

````text
G9WYSCVBMBYNPVQMK2E4TX3W7V3Z6U3U

36456,40905,43542,32174,20692,33018,10483,23464|48246,9041,56974,32186,9454,24514,58659,1111|99,4815,11119,13691,14909,15473,15805,20710,26928
````

### `answers/folio60.txt`

````text
02e6fd43bd92e5a256878ccb670c824a|2,0,1|166,89,90|5,2,12,9,11,15,13,1,8,0,6,14,4,10,3,7|53:ROL,70:XOR,88:XORMIX,90:MUL,118:MIX,125:ADD,233:SWAP

111111001011110000101111001100100101101110001100000111111101110111111100001111011011110000101011001010111001110010011011011100000110011101000111010111000101011000011001100011000100101101100000111110010100001111010110010000111110110010011010010101111111111010010011111111000101010100100001111110000011110000111000010110110101010011111110001001100110101011101101101100111100111101010100101010100101000001111000110001101110001110001010001011001100001111100010100111111110111100101010111111000011110101101011010111111001001010011101100110101011111000010001100001010010010001010101
````


## Appendix C — Extracted Inputs, Metadata, and Working Values

The following textual input files, extracted metadata, solution structures, and notes are included verbatim so the writeup is self-contained. Byte-identical copies are shown once per path; large binary challenge handouts are not expanded into the text, but their complete parsing and recovery logic is in Appendix A.

### `dispatch.txt`

````text
DISPATCH-25D0FD8734BF3B6409507403047B838CF947AA98237AC0F2
````
