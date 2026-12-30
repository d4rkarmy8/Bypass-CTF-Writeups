# Palimpsest Index

> **Standalone writeup.** This document contains the complete solution narrative, every solver
> source file, all recovered answers and verification values, and the final flag inline.
> No external workspace files are required to follow or reproduce the solution.
>
> **Recovered flag:** `BYPASS_CTF{palimpsest_index_3728eedc6adafdd0ff6359cb547e105e}`

**Author:** jasuskixd  
**Points:** 250  
**Flag:** `BYPASS_CTF{palimpsest_index_3728eedc6adafdd0ff6359cb547e105e}`

## Description

A recovered FEDRA archive holds the last surviving account of a quarantine zone's mysterious collapse.

The supplied file is `Palimpsest_Index.img`, a 2,354,688-byte sector image (4,599 × 512-byte sectors) holding a layered archive. The outer layer is a small custom palimpsest index built from `PALM2`, `CLK2`, `HIX2` and `PLF2` sectors; the recovered dispatch unlocks a second `PLX4`/`PLR4` archive with 61 SHAKE-256 encrypted sequences. Sequences 1–60 each contain two puzzle records, and sequence 61 is the raw UTF-8 terminal flag.

## Outer archive: PALM2 / CLK2 / HIX2 / PLF2

The first sector has magic `PALM2\x00`, a 32-byte terminal SHAKE-chain digest, and an ASCII notation card:

```text
512-byte sectors; big endian; trailing CRC32
CLK2 medium:u8 reference:u32 local:u32
HIX2 seq:u16 tick:u32 id:8 prev:32 sha256:32
PLF2 medium:u8 local:u32 fragment:16
digest=SHA256(seq|tick|id|prev|payload); payload=(A|B) XOR prev
D,index:u8,size:u8,data; N=notation; stream=zlib
```

- `HIX2` sectors form a 24-step hash chain (`seq` 0–23) with five candidate records per sequence.
- `PLF2` fragments live on two media (`medium` 0/1), each carrying 16 bytes; `payload = (A || B) XOR prev`.
- Only one candidate per sequence continues the chain; the final digest equals the PALM2 header digest.
- The selected payloads are either `N` (notation) or `D` (data) records. The `D` records index 0,1,2 form a zlib stream that yields the dispatch token:

```text
DISPATCH-DA1A39E06F54B507FA8DF85514F6775DDE6CC6230B467659
```

## Inner archive: PLX4 / PLV4 / PLR4

A `PLV4` calibration card describes the inner container:

- `PLX4` sector: `sequence:u16be | part:u16be | parts:u16be | size:u16be | bytes | crc32be`
- Reassembled sequences 1–61 are decrypted with:

```python
SHAKE256(b"PI" + seq.to_bytes(4, "big") + previous.encode())
```

then XORed and zlib-inflated.

- The decrypted `PLR4` archive is a sequence of records with JSON headers and attached observation files.
- For sequence *n*, `previous` is the two canonical answers of sequence *n−1*, joined by a single LF with no trailing LF.
- Sequence 1 uses the recovered dispatch as `previous`.
- Sequence 61 decrypts directly to the UTF-8 flag.

## Archive progression

Sequences 1–60 were solved in order; the 120 canonical answers are stored without trailing newlines in the `ans001.txt` entry in Appendix B–the `ans120.txt` entry in Appendix B, and the `seqXX.key` entry in Appendix B contains the LF-joined answers used to decrypt sequence `XX+1`.

| Sequence | Record 0 | Record 1 |
|---:|---|---|
| 1 | Trajectory Forge | Column Cipher |
| 2 | State Bus | Serpentine Film |
| 3 | Balanced Severance | Sealed Cargo |
| 4 | Stripe Morgue | Sable Grammar: Fractured Dialects |
| 5 | Latent Channel | Fractional Press |
| 6 | Glass Orchard: False Plates | Broken Telegraph: Lost Codebook |
| 7 | Transposed Bitplanes | Weighted Syntax |
| 8 | Affine Transport | Mosaic of Salt: Damaged Tesserae |
| 9 | Violet Transit: Curfew Network | Matching Vault |
| 10 | Mutual Preference | Fragmented Seating |
| 11 | Binary Lattice | Coupled Placement |
| 12 | Subset Transcript | Reordered Alphabet |
| 13 | Numbered Shares | Mixed Radix |
| 14 | Unglossed Register | Erased Stripes |
| 15 | Overlapping Export | Residue Mirror |
| 16 | Hidden Dendrite | Threefold Budget |
| 17 | Rotated Bit Bus | Twofold Inventory |
| 18 | Ivory Mosaic: Missing Runs | Sheared Codebook |
| 19 | Circular Bloom: Repeated Islands | Unwritten Parities |
| 20 | Factory Interlock | State Echo |
| 21 | Ghost Instrument: Coupled Sensors | Last Logbook: Anonymous Media |
| 22 | Interaction Ghost | Signed Road Register |
| 23 | Field of Mirrors | Lane Permutation |
| 24 | Calibration Film | Causal Order |
| 25 | Perspective Survey | Projection Calc |
| 26 | Sequence Alignment | Differential Stream |
| 27 | Nonlinear Parity | Congruence Matrix |
| 28 | Interference Spectrum | Archive of Echoes: Broken Directory |
| 29 | Relative Datum | Network Projection |
| 30 | Composite Register | Circular Multiplication |
| 31 | Meridian Ash: Broken Datum | Textile Codec |
| 32 | Single-Pass Itinerary | Drifted Public Clocks |
| 33 | Residue Chronicle | Drift Register |
| 34 | Scarred Inscription | Red Dispatch: Shared Rig |
| 35 | Prism Matrix | Adjacent Powers |
| 36 | Phase Mesh | Anonymous Scans |
| 37 | Polyform Foundry | Blackout Timetable |
| 38 | Copper Ledger: Split Settlement | Causal Order |
| 39 | Blackout Timetable | Signed Road Register |
| 40 | Affine Transport | Circular Bloom: Repeated Islands |
| 41 | Twofold Inventory | Lane Permutation |
| 42 | Factory Interlock | Projection Calc |
| 43 | Fractional Press | Trajectory Forge |
| 44 | Textile Codec | Anonymous Scans |
| 45 | Adjacent Powers | Serpentine Film |
| 46 | Relative Datum | Threefold Budget |
| 47 | Glass Orchard: False Plates | Sheared Codebook |
| 48 | Coupled Placement | Composite Register |
| 49 | Phase Mesh | Mosaic of Salt: Damaged Tesserae |
| 50 | Binary Lattice | Sequence Alignment |
| 51 | Calibration Film | Ivory Mosaic: Missing Runs |
| 52 | Sable Grammar: Fractured Dialects | Meridian Ash: Broken Datum |
| 53 | Numbered Shares | Latent Channel |
| 54 | Interaction Ghost | Copper Ledger: Split Settlement |
| 55 | Unglossed Register | Weighted Syntax |
| 56 | Hidden Dendrite | Differential Stream |
| 57 | Red Dispatch: Shared Rig | Column Cipher |
| 58 | Rotated Bit Bus | Single-Pass Itinerary |
| 59 | Network Projection | Matching Vault |
| 60 | Violet Transit: Curfew Network | Nonlinear Parity |

## Techniques used across records

- Exact arithmetic-coded rational interval decoding and finite-field (`F257`) linear algebra.
- Reed-Solomon/error-correcting interpolation, RANSAC consensus, and CRT over small primes.
- SHAKE-256/ZLIB stream reconstruction, CRC32/SHA-256 digest validation, BWT/MTF/RLE codecs.
- Dynamic programming (sequence alignment, weighted CYK parsing, TSP, Viterbi, resource-constrained route planning).
- CP-SAT exact cover, graph coloring, scheduling, polyomino packing, QAP and nonogram reconstruction.
- Robust affine/homography fitting, 2D/3D datum transforms, point-cloud translation consensus and beacon trilateration.
- Ledger reconciliation, clock-offset majority voting, collision-order matching and rational rounding.
- Constraint inference for permuted Huffman, Hamming(7,4), nonlinear parity Boolean maps and Mealy machines.
- State-machine, transducer and automaton reconstruction from noisy compound experiments.

## Terminal sequence

Decrypting sequence 61 with sequence 60's canonical answers produced:

```text
BYPASS_CTF{palimpsest_index_3728eedc6adafdd0ff6359cb547e105e}
```

## Self-Contained Reproduction Guide

- **Final flag:** `BYPASS_CTF{palimpsest_index_3728eedc6adafdd0ff6359cb547e105e}`
- **Solver/verification code:** included in Appendix A (`solve_chain.py`, `verify_chain.py`).
- **Recovered answers and flags:** reproduced verbatim in Appendix B.
- **Extracted inputs/working values:** reproduced in Appendix C where textual and compact; large original challenge media/archives remain the original challenge handouts and are fully parsed by the included solver code.

The appendices are part of this writeup; nothing below depends on files outside this document.

## Appendix A — Complete Solver and Verification Source Code

The following source listings are complete. Paths such as `data/...`, `answers/...`, or `/tmp/...` inside the code are working-directory locations used during the original run; every algorithm, constant, table, and parsing step is included here.

### `scripts/solve_chain.py`

````python
import struct, zlib, collections, hashlib, json, itertools, base64, sys

import os as _os
BASE_DIR = _os.path.dirname(_os.path.dirname(_os.path.abspath(__file__)))
IMG = _os.path.join(BASE_DIR, 'attachments', 'Palimpsest_Index.img')
data = open(IMG, 'rb').read()
NSEC = len(data) // 512

# ---------------- PLX4 reconstruction ----------------
parts = collections.defaultdict(dict)
for i in range(NSEC):
    s = data[i*512:(i+1)*512]
    if s[:4] == b'PLX4':
        seq, part, pn, size = struct.unpack('>HHHH', s[4:12])
        payload = s[12:12+size]
        crc = struct.unpack('>I', s[12+size:16+size])[0]
        if (zlib.crc32(s[:12+size]) & 0xffffffff) == crc:
            parts[seq][part] = payload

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

# ---------------- main chain ----------------
import os, pickle
CACHE_FILE = _os.path.join(BASE_DIR, 'data', 'answers_cache.json')
answers_cache = json.load(open(CACHE_FILE)) if os.path.exists(CACHE_FILE) else {}
prev = "DISPATCH-DA1A39E06F54B507FA8DF85514F6775DDE6CC6230B467659"
answers_by_seq = {}
for seq in range(1, 62):
    try:
        out = decrypt_seq(seq, prev)
    except Exception as e:
        print(f"seq {seq}: decrypt failed: {e}")
        break
    if not out.startswith(b'PLR4'):
        print('TERMINAL:', out.decode('utf-8', 'replace'))
        break
    blocks = parse_plr4(out)
    print(f"=== seq {seq}: {len(blocks)} records ===")
    if str(seq) in answers_cache and len(answers_cache[str(seq)]) == len(blocks):
        seq_answers = answers_cache[str(seq)]
        for idx, (hdr, files) in enumerate(blocks):
            print(f"  record {idx}: {hdr.get('record')} (cached)")
        print(f"seq {seq} done (cached)")
    else:
        seq_answers = []
        for idx, (hdr, files) in enumerate(blocks):
            title = hdr.get('record')
            print(f"  record {idx}: {title}  files={list(files.keys())}")
            solver = SOLVERS.get(title)
            if solver is None:
                spec = hdr.get('specification', '')
                if 'position(t)=x0+v*t' in spec: solver = solve_trajectory
                elif 'seven-symbol block' in spec: solver = solve_column_cipher
                elif 'next-state' in spec and 'bijection' in spec: solver = solve_state_bus
                elif 'Row records contain y' in spec: solver = solve_serpentine
                elif 'Partition the fictional graph' in spec: solver = solve_balanced_severance
                elif 'Pack fifteen fictional cargo' in spec: solver = solve_sealed_cargo
                elif 'polynomial-coded stripes' in spec: solver = solve_stripe_morgue
                elif 'fictional language has three surface words' in spec: solver = solve_sable_grammar
            if solver is None:
                print("UNKNOWN RECORD")
                print(json.dumps(hdr, indent=2))
                print("FILES:")
                for n, c in files.items():
                    print(f"  {n}: {len(c)} bytes")
                with open('/tmp/opencode/unknown.pkl', 'wb') as f:
                    pickle.dump((seq, idx, hdr, files), f)
                print("STOPPING. prev was:")
                print(prev)
                sys.exit(0)
            ans = solver(hdr, files)
            seq_answers.append(ans)
            print(f"    answer = {ans[:120]}{'...' if len(ans)>120 else ''}")
            print(f"    answer_len = {len(ans)}")
        answers_cache[str(seq)] = seq_answers
        json.dump(answers_cache, open(CACHE_FILE, 'w'))
    answers_by_seq[seq] = seq_answers
    prev = "\n".join(seq_answers)
    print(f"seq {seq} done, prev len {len(prev)}")
print("ALL SEQUENCES DONE")
print("FINAL prev:")
print(prev)
````

### `scripts/verify_chain.py`

````python
#!/usr/bin/env python3
import os, json, struct, zlib, hashlib, collections

BASE = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
IMG = os.path.join(BASE, 'attachments', 'Palimpsest_Index.img')
DISPATCH = 'DISPATCH-DA1A39E06F54B507FA8DF85514F6775DDE6CC6230B467659'

data = open(IMG, 'rb').read()
NSEC = len(data) // 512
parts = collections.defaultdict(dict)
for i in range(NSEC):
    s = data[i*512:(i+1)*512]
    if s[:4] == b'PLX4':
        seq, part, pn, size = struct.unpack('>HHHH', s[4:12])
        payload = s[12:12+size]
        crc = struct.unpack('>I', s[12+size:16+size])[0]
        if (zlib.crc32(s[:12+size]) & 0xffffffff) == crc:
            parts[seq][part] = payload

def decrypt_seq(seq, prev):
    ct = b''.join(parts[seq][p] for p in range(len(parts[seq])))
    ks = hashlib.shake_256(b'PI' + struct.pack('>I', seq) + prev.encode()).digest(len(ct))
    return zlib.decompress(bytes(a ^ b for a, b in zip(ct, ks)))

def parse_plr4(out):
    assert out[:4] == b'PLR4'
    pos = 4; blocks = []
    while pos < len(out):
        hlen, fc = struct.unpack('>II', out[pos:pos+8]); pos += 8
        hdr = json.loads(out[pos:pos+hlen]); pos += hlen
        files = {}
        for _ in range(fc):
            nlen, size = struct.unpack('>HI', out[pos:pos+6]); pos += 6
            name = out[pos:pos+nlen].decode(); pos += nlen
            files[name] = out[pos:pos+size]; pos += size
        blocks.append((hdr, files))
    assert pos == len(out)
    return blocks

flag = open(os.path.join(BASE, 'answers', 'flag.txt')).read()
terminal_note = open(os.path.join(BASE, 'notes', 'seq61_terminal.txt')).read()
assert flag == terminal_note

prev = DISPATCH
ans_no = 0
for seq in range(1, 61):
    out = decrypt_seq(seq, prev)
    blocks = parse_plr4(out)
    answers = []
    for _ in blocks:
        ans_no += 1
        a = open(os.path.join(BASE, 'answers', f'ans{ans_no:03d}.txt')).read()
        answers.append(a)
    key = '\n'.join(answers)
    seq_key_file = open(os.path.join(BASE, 'answers', f'seq{seq:02d}.key')).read()
    assert key == seq_key_file, f'seq{seq:02d}.key mismatch'
    prev = key

terminal = decrypt_seq(61, prev).decode('utf-8')
assert terminal == flag, (terminal, flag)
print('OK: 60 sequences / 120 answers verified; terminal flag:', flag)
````


## Appendix B — Complete Recovered Answers, Flags, and Canonical Values

Every recovered answer/flag file used by this challenge is reproduced below verbatim (except the human-readable answer index, which is represented by the actual answer files and the narrative above).

### `answers/flag.txt`

````text
BYPASS_CTF{palimpsest_index_3728eedc6adafdd0ff6359cb547e105e}
````

### `answers/ans001.txt`

````text
-729,-496,6,19,0,-3|-729,-496;-711,-448;-687,-426;-657,-466;-615,-648;-567,-1036;-483,-2177;-405,-3763;-291,-6993;-183,-11052;-69,-16391
````

### `answers/ans002.txt`

````text
K3NNZCAQKW9MPJSKGLHYJWQGNTCVBYGZ
````

### `answers/ans003.txt`

````text
0221300102031102321233020331300133010210312010033210023100121330211013010113020101111
````

### `answers/ans004.txt`

````text
6FKX5ATYVLHUSGMEUZH5ZZOCJJ3NP5F5
````

### `answers/ans005.txt`

````text
1542|0,1,2,3,4,9,10,11,18,20,21
````

### `answers/ans006.txt`

````text
6|0;1,2,4;3,11,12;5,8,9,10;6,14;7,13
````

### `answers/ans007.txt`

````text
36LGXM7JN685LCVG394RWVFRFQ9S44F75VWJRE2ZALW9NJVHY6YCG86XE3J99PT6LKK6AWY858548BEXHW4VJ5GE2EFDLPJTQWTCAJLEM7CEGGVAJEDBDP73U2KTFNC8ZEWCYTBLZNEUEH4TBXP7QYYX8TWH3E7DW2SJYF8NAMQK9NY9TXRQUA9J9E2GU2MHX9NC9EKDSRGQ6SN32ZP9C35B6DRNDVNVYEXSC39LF7KMYE5EXX3X7DVSFUQ5KTKFLPPPGEFXEXWJXNRU624ZU58295TXYNM9HRB8C7RZ7LJQE9H84UYXUPZ9L2Z45L9ZWAHK9TT5GCVPS33MY6943U9842BZBQGQ7H54PG29CEGZSFJ5X6DFWCZ946CKDXTWTYRPJNN3EHR4C7FZS5MMDYWF45PSFKMPEHAUF6AMHLTP978ALKYZ2BPYXTDZL7DT53K9U9FF6ECDJFASRQANNA5RY2TW58E8GRA7ZJSK9HHKFSHHV8LBAPZ432RQXDWC3HPU2VHHNKUU2GGMN4NE29KGE645FQLPGN9C6P6W9YGAT2BZAYGSGWYE64MMPPXZX9C6GECYWBPATTPGK67ZJPBT6WR9DT6J9MA2BTFQ2CZFLM6CXQCGKRXXUVEMPFXDLZ3Y74VCXSGVQJNY5DGVMYQVA67SWWP7JM8TZJF7V2GQXMD2CB5PH2RQ9JPWG8SX3P39WWTB7RBVV6GYEPJEZGKR5DCJRYUTUBF8VAZZRLSGHUT3NR7TXAFLUC4R9JSV56V6HAXJV25B6LLYGZAX63WC8KT4XXRLWG4K6K2LCW44JVX2UVWF6WBTVSEEMQTDL4XGW7WJUE5SK33PMDEDQXYFJ2CPHRZ468PGZS4GXNZMVWTB46A24DXRV2W7UHQ97GLKZLCEL2TUGXU42RXC7BEG27JF47XBRFT55ESLPJ62QXJE6S2V5JB64RYTSDK9KG9KW7FZHSQ6V6H9KTVB2KKS9G9MLAXASQT9R3AXW5VQ2SMXEUQRM7G465K5ETVX6GEEH53Y6JGRMXL5UKEJR2HK9U2GWNPJABEAYRYKUGEP9TRHTDYBVEDBWV96KMBCQFRFYJE6MR6TJ52RCXMUEMUWPY8RMB8A|2QEKMZZCP,345TLU8SW,4TD39TCM2,AHC9Z7GR6,BJ5U5TZD9,DQAZVMUY2,EVYLQRBWC,G9NZJDT78,GJMYCKB57,H866XBCDL,K6FZDLGB7,N6JVW7N6A,NUBT7SALG,TLM5W63UG,VLD9EVXLF,XWRS5ZXPK
````

### `answers/ans008.txt`

````text
ember-one-trades-oak-many-future|moss-one-marks-glass-one-future|moss-one-forges-thorn-one-present|thorn-many-trades-stone-many-past|moon-one-guards-oak-many-future|river-many-carries-frost-many-present|oak-many-hides-seed-many-present|frost-many-guards-wind-many-present|wolf-one-trades-thorn-one-present|cloud-one-guards-dawn-one-present|moon-one-calls-cloud-one-past|ash-one-sees-wind-many-present|moss-many-forges-dawn-one-present|salt-one-opens-river-many-present|iron-many-trades-wolf-one-present|moon-one-forges-wind-one-future|frost-many-hides-ash-one-present|iron-one-carries-glass-one-future|river-many-trades-wolf-one-present|glass-many-guards-ash-one-past|thorn-many-forges-dawn-many-present|wind-one-follows-salt-one-present|frost-one-forges-wind-many-future|oak-one-hides-wind-many-present|ash-one-carries-seed-many-present|stone-one-forges-frost-many-present|copper-one-carries-seed-many-past|river-many-marks-wolf-many-present|river-many-trades-frost-one-past|thorn-many-follows-cloud-many-present|thorn-many-calls-ember-many-future|iron-one-marks-oak-many-future
````

### `answers/ans009.txt`

````text
881|DFBFBFDADHABDADECHBADGABFDGAGABDGABDADHABHBDHACHBFDDFBBFBDADGAGABHBHFBAGABAFDBHBHFAEBFDBHBFDDAGADFBFBFBHFBFBHBHABDHBHABABHAEBHBABGADHADHBABFAFDHBHACGAECFDHADGABBFBFBDAGABHHAEBFBFBH
````

### `answers/ans010.txt`

````text
SQ79PZLYTBW8Y4ATFRXT78LCY8KKQ6ST4UD3PCBDJLAL7LCGUPMTMT79TXHXUMVFWL994GMWY8D9DZZ74JCZFX5QGE9BX6B5
````

### `answers/ans011.txt`

````text
BJYQQSX8GKQVJ7NG24PTWYKWYUB2PSSAWQDQ7MYQV2WSFRYA72YJF8P9G7DG
````

### `answers/ans012.txt`

````text
LMTL2JWKYCWKF9VFX2CGS5XJXHGPUEXB77TVR676V3BWKF4LZZ5KUYG838EJEV9E3M2RXZR4NS59ZSB3YHFDME|42:3,266:2|6:6,K:5,R:4,U:7
````

### `answers/ans013.txt`

````text
ZUV7B3DHZ3DSTFFOIPDFADDP7OD7ZSVMTTV77MEF7QPBVLAM
````

### `answers/ans014.txt`

````text
149|A(A(C(1),A(C(3),A(2))),A(C(3),A(C(1),A(C(3),A(C(D(0),D(0)),A(C(D(0),D(0)),A(C(D(D(0),B(B(B(B(B(C(2),D(0)),C(D(D(0),B(3)),D(0))),C(D(0),D(0))),A(2)),C(1))),D(0)),A(2))))))))
````

### `answers/ans015.txt`

````text
LNDLPIV72C5QHRJPJO3EYB5YZBI54MNM5HUTRVY4YLFFDZKI
````

### `answers/ans016.txt`

````text
MYHCNELZ:2,76VB25WV:0,5PBGS24F:0,PZ8N48V4:3,NEVWV6B4:1,599A4R6F:3,B3NKQQJE:0,M8E8UAVA:2,N7WCG7YW:1,U7SA2U5P:0,Q5PEE6PX:1,RAELYXHZ:3,TJ2HGGZG:0,6BUQVBEG:0,RJKMEL2B:2,S52HE7GV:1,CVBHNZH4:2,8VP58SYM:1,LDAMH7CN:2,QRJREXRZ:3,B6AL9MB7:0,XMSTBEKY:0,W56PM8PB:2,KCNEX4DY:2,5XA8KXHK:3,7CVG87R5:3,CNTLW6A8:1,9G5QPG8T:3,E7DHVYFQ:3,3GKP2VME:3,BB9VTK6T:1,YK4CDSVY:1,S8TCFF2N:1,69J4F322:3,F96TEUU8:2,UQX3SE38:0,4HGSQ36K:3,NN7JRKHU:3,HHL4JQ56:1,86B5Y3BA:3,FRXJ6VNW:1,48YQGD95:0,FRWWFH2S:3,45R6SMGS:2,UYUZV9YT:3,FB29EM6W:3,WNK3CNLP:2,8J3YHQ7L:1,USLUNG22:1
````

### `answers/ans017.txt`

````text
N00>N06>N08>N14>N15>N19>N24>N31>N32>N37>N43>N48|E153|174|54
````

### `answers/ans018.txt`

````text
4AGP8TW:NXQP9CH,4DFZFTE:4PFSHFL,6AGUTGA:KHG2VJG,A872KN8:UQEEHPZ,ADBGRDV:UZX8XEF,BDV42TS:UCGNPK5,BR9QB47:8YUSAJ3,C2273W6:FXNMYJL,CXWUBHF:VBXGX7R,FCEXXK6:Q9572QQ,FZ3NRLT:WPH4NLU,GZVJSC2:KTZBFU3,HY6MDDD:CHYTN5A,NL8BHNS:H4TBRW2,PGBY83E:WWUHBQN,RQ7WGBE:EKYRG6B,RSQQEGD:RNA74YK,TGJA4V8:EV8DSQL,WRPGBY3:TJ6L48K,XGJLPXP:NJ7D2QT,ZF2AWB8:RDVKX8E,ZYZB4A4:V8WKXTE,ZZ8MSGS:VLBPSH6
````

### `answers/ans019.txt`

````text
1488|0,2,7,1,8,4,6,5,3
````

### `answers/ans020.txt`

````text
RTLUU3,CRKJ2L,98JUYE,R8PPJX,3PTCTR,NJMPDG,NLFR7X,V732FN,YU945W,WR4M5U
````

### `answers/ans021.txt`

````text
cfc98,24412,552e6,02c35,41f6c,ebba7,aa82a,739df,c3bc6,0ae19,51e7e,a8089,cc452,7aa56,661e7,1f66b,3bee8,4c2cb,7afb3,3b589,151cd,36520,64064,14f5c,e968e,c659e,88711,84147,876fc,dceed,22561,01125,84d51,c8093,92ff8,e9ae6,d9876,42215,6fddf,4baae,f49d7,585b2,39c98,c48e1,ac295,7d60b,45378
````

### `answers/ans022.txt`

````text
0,10,6,8,7,5,9,4,3,2,1|6594
````

### `answers/ans023.txt`

````text
0,1,2,7,10,13,15,18,19,23,24,26,27,28,32
````

### `answers/ans024.txt`

````text
LLPNY53F2LKT6D5KIPI34UBFMZTJ62RLH2O4WEC5GLMMXNF4
````

### `answers/ans025.txt`

````text
46087,30952,64469,20477,2321,55993,46507,42759,41464,49894,34003,3391
````

### `answers/ans026.txt`

````text
1987040792562
````

### `answers/ans027.txt`

````text
CKNCKH25NUSBXM7TTBKU5RQ4USUDXB7QH22KTX4JRT5C6648ZZWE4HN4FPPQWMFDRTJFF34UUFSSZ9PHAZUPDLVSVHSMVSL9PKCW4PKDKCNSLP2DUKKBH852GQK9LY243CXXT4KFYKHH|vuw,zff,bna,mu,rd,tcna,gvy,njyw,kgd,zch,me,mb,xjd,ah,qj,vzty,amy,xn,ej,xgdx,nrmd,kekd,pr,tqaj,br,eda,agj,qyg,zmp,zst,gy,pzx
````

### `answers/ans028.txt`

````text
BUBZYE5WQKD7NVHAKSZFREUTUPOEHJO36EMRWSXPS6GUFEAN
````

### `answers/ans029.txt`

````text
73,47,12,83,3,121,107,62,114,152,220,214,188,69,24,140,108,45,8,70,237,148
````

### `answers/ans030.txt`

````text
17636066485949431089821615341388
````

### `answers/ans031.txt`

````text
15:L08,L27;28:L13,L23;31:L20,L28;35:L10,L21;42:L04,L08,L27;45:L04,L08,L16,L27;54:L05,L29;57:L06,L18;69:L14,L19;72:L14,L19,L24;77:L01,L14,L19,L24;91:L13,L22,L23;102:L06,L17,L18;117:L00,L12;131:L09,L30;147:L00,L02,L12;160:L01,L14,L19,L24,L25;176:L01,L14,L19,L20,L24,L25,L28;188:L03,L10,L21;194:L00,L01,L02,L12,L14,L19,L20,L24,L25,L28;200:L00,L01,L02,L09,L12,L14,L19,L20,L24,L25,L28,L30;207:L03,L10,L11,L21;215:L07,L31;222:L03,L10,L11,L21,L26;233:L04,L05,L08,L16,L27,L29;240:L07,L13,L22,L23,L31;254:L06,L07,L13,L17,L18,L22,L23,L31;270:L00,L01,L02,L06,L07,L09,L12,L13,L14,L17,L18,L19,L20,L22,L23,L24,L25,L28,L30,L31;277:L00,L01,L02,L04,L05,L06,L07,L08,L09,L12,L13,L14,L16,L17,L18,L19,L20,L22,L23,L24,L25,L27,L28,L29,L30,L31;291:L00,L01,L02,L04,L05,L06,L07,L08,L09,L12,L13,L14,L15,L16,L17,L18,L19,L20,L22,L23,L24,L25,L27,L28,L29,L30,L31;294:L00,L01,L02,L03,L04,L05,L06,L07,L08,L09,L10,L11,L12,L13,L14,L15,L16,L17,L18,L19,L20,L21,L22,L23,L24,L25,L26,L27,L28,L29,L30,L31
````

### `answers/ans032.txt`

````text
1520|B03,B07,B08,B10,B14,B15,B18,B20,B22
````

### `answers/ans033.txt`

````text
KSR8XUR6G2PP4HFKP4UJJ7K5UHFDLTZ8
````

### `answers/ans034.txt`

````text
M00,M02,M09,M10,M13,M14,M16,M18,M20,M22,M24,M27,M28,M29,M31,M32,M35
````

### `answers/ans035.txt`

````text
010101010111110000110010010011111000110111101001001111101100101110100100001110101110000000000110001011101110101101001011001101111101111011011010010101011000111110011100011110100100010101001101001011000101000100101010101010101101010111101000000100101110100010111011010110111101001101110100000110011100001101100000011110000110101001011110101110011001111010011100111110110111110010101011011101101001000000110111101010101001101011100010100101110110010000010111001101110110011101011110011011110100101110111101110010011011001111101100001110101101100110001010011001100100010011101110
````

### `answers/ans036.txt`

````text
2SK4NZ2WFHANPBWJ4F9JX9FC86LW22NVXNC94TKC29Z5L7527EBXTQTXRCVZBVD9SUELFAJPXBEUDVQVFN3C988X37BTBBDY3K5WYKDNTM3RJSQ55AF2QYUQ|5,2,4,1,0,3,6|0111000
````

### `answers/ans037.txt`

````text
GGACCAAAATTTATCGCAAGCCTCTTAGTTGTTAACATTCCGTTAGGTGCAATCTAATGTACAATTCGTACCTCTGGCTAGTTTCGGGCGGATAGTCATATACTGCACCGTGAAAATTACGCGCCCTAGCGCGATATACATATGAGCGTCACAGATGCTTTAGAGATGGGACCCATGAGGTAGCTAGTTTCGGGCGGATAGTCATATACTGCCGCAACCTGGGAATCCACAGACATAATTATCTTGATGCTTCGCATGATGGATATTGTCCTTGCTCTTCCGTTGGCCGCTAGTTTCGGGCGGATAGTCATATACTGCAGAGAGAGAGTTGTTGACTGTATCTGCGATCTAGAGAATTCCTATACCATAAGAACGTCTTTGTGCCAATCCGATTGCTAGTTTCGGGCGGATAGTCATATACTGCCCCCGTAAGAAGCGCTCAAAGAATACCGTACGGGCGTCTTGCCTGGTTCACTTAGTAGGCTTTTCCACTTGCGATGGCTAGTTTCGGGCGGATAGTCATATACTGCGTAGAGCGGTGACATTTATTCGTTCTCAATGTAACACTAACGGCGTGAATCTATGATAGTGGCGCGGTCATACGCGGCTAGTTTCGGGCGGATAGTCATATACTGCCTAACTGCCTATGCTGGTGAACCTTCCCAGCTTCTGCTCCACGGTTCTTGGACGAACACCACCCGGGTGCCGTGCGGCTAGTTTCGGGCGGATAGTCATATACTGC
````

### `answers/ans038.txt`

````text
1000111110101001001111010011110111110011011110011100110111010010001011010111001011111110110010010011111000000111010110011111000001111100001100001111001000011110010110110
````

### `answers/ans039.txt`

````text
26|0,0,1,0,1,2,3,3,1,4,2,3,4,2,4
````

### `answers/ans040.txt`

````text
BDCDCACAADCBBCBAAABADADCDBDACCDBABCDDBDCBDBBACCCAAABDACADDDDACDBABCCCCCDCAADDACBCCCCAABACBADDDCABAAABABDDCDDBADDDBDBDAABDBCAADDBDADCDAACCDABBCCDCBCBCADCACBBBABDBADBADBBABAADBABCBAAADCCABACBCCBDDBBCDAADBCDBBABCCCACCBCBCCD|1a4130c5e47f5f3507bdcf5f6c86de87ee9a4dc15d96735b2c817d6c5a77f2e3
````

### `answers/ans041.txt`

````text
5,13,-27,21,-16,-20,23,-20,-6|0,1,6,5,7,3,2,4|3,52|A000,A002,A003,A005,A008,A014,A017,A018,A019,A021,A022,A023,A024,A027,A029,A030,A034,A037,A040,A041,A042,A043,A044,A045,A047,B000,B001,B007,B015,B020,B023,B025,B026,B029,B031,B033,B035,B042,B045,B050,B051,B052,B059,B062,B064,B068,B070,B073,B075,B081,B082,B083,B085,B090,B091,B092,B094,B095,B097,B102,B104,B108
````

### `answers/ans042.txt`

````text
LMUGCNQG4FFT,LMAK7C3BRTM7,7SMQW3LATRF9,MYSPPKQKDKSU,EHHAJA5EUJ3A,UE8YJUSUN6U3,BSGYEQNVLRKY,Q2QBDVVGNJ5C,L6GCP9WHRNYT,9MS5T24M36B5,MQQ65RCMPRSB,C9LXGUEPAKEU,WL742AYB9V2P,CGGLX828AYYH,GN6YWJUPR7U2,FJZ84SZT4QBY,43ATCK3Q7F5B,DY7LGMD6ZSSE,NNYCREJ8WUK8,HWM8W6C2PD5F,JQNQVJLPDGBB,UVA2F834G35H,HZYYYZEES7ZE,L4MFTZGEP8J3,HB6PWLRMRSW3,FJ6APHP4C75P,YYBXN6YY4VFE,KVJB6N5ZN39F,WG9MB5PZ3SBQ,HV4CDEPLTYX2,43PPD6A2K6G8,6Y8H7ZQ92K6W,DT3CLNEPNMGP,SU75E2YBXU2S,NBUQLMPZZLNB,SQBQYNUEECFR,DZ8Z58Z7K32L,LM44U3TLZP2H,3AZFPP2XC5VR,LFMLK975R7BP,TR66B7CNU7T5,DAFBKXAL4E6L|b3d791269de994aa81bcbc7e64ac94892355e79cd3f21054caf42180289456ac
````

### `answers/ans043.txt`

````text
0,3|-10,-10,-8,6,6,11,-5,3|I00,I02,I03,I09,I14,I18,I19,I20,I23,I27,I35,I38,I41,I43
````

### `answers/ans044.txt`

````text
VYNLE,FBCA7,6THCG,346TE,TYZBS,A7JRC,7QHS7,PCHX3,LFPN4,3PZ7U,VKA5A,LQMWM,FDRVS,BM465,E96HK,GJQ2B,53X57,VXN4X,6WMNS,6RT7L,45E3S,Y422V,APNMJ,8TRGM
````

### `answers/ans045.txt`

````text
65543,40493,62948|25193,17458,34521,25888,38634,44035,11154,55651,64734|52769,21459,56067,58584,37894,35301,22016,31904,34721|9659,13425,18772,26659,36140,45683,54291,59502
````

### `answers/ans046.txt`

````text
JWNHRAG5NJHSBZ37GQO5PEEVQDPLQBPBJ6MZD3FDIGUFHFPC
````

### `answers/ans047.txt`

````text
RDJQ7PC2PNRAHZASVODARHVNBYKHAS6FVDCIHUDMYOAKVEKV
````

### `answers/ans048.txt`

````text
EHLMXRG7,BFUTVN76,X6CUPDZ3,G7TMSNT9,R2777N26,ADSNU3WV,8KUFZXGX,YW3PVLVD,XTEGZJKE,JSDM2P6F,LJTM4BRU,927XXTKF,GF3PZ5JK,YJV2SV58,W5LG5796,QG3V6UKU,WKFEUBE9,TV3T4QXD,6RGFENNV,J5H44GFD,FVCBEFVD,WPSSTEAT,TTC9U953,ZWFYNSZR
````

### `answers/ans049.txt`

````text
7,1
````

### `answers/ans050.txt`

````text
302301300313002322110230130302223132|H14,H40,H45,H47,H52,H56,H59
````

### `answers/ans051.txt`

````text
127|IMMMMMDIMMMMDMMMMMMMMIIMMMMMDMMMMMMDIMMMDMMMMMMMMMMMMMMMMMMIMMMMMMMMMMMMDMMMDMMMMIMIMMMIMDMMMMMMMMMMMMM
````

### `answers/ans052.txt`

````text
NOWGJ5PU6JDY46MYDZ7CAC3PCCAP2I5UF42MJMFEYJXQKEOX
````

### `answers/ans053.txt`

````text
9WTG4DJKE4ZMADL3VZFKZGGUFKK98ABPKHJJJU3A6J3S22QW49TLMZQ9SE9NQTWJMFE5S9939KB5YWWP|6e6a6f03eeeaef836c686d01ece8ed814e8a4fe3ce0acf634c884de1cc08cd617e5a511dfedad19d7c58531ffcd8d39f5eba71fdde3af17d5cb873ffdc38f37f6662e78be6e2670b6460e589e4e065094682c76bc60247eb4480c569c40045e97652d995f6d259157450db97f4d05b1756b2f975d63279f554b0fb77d4307bf72e2a2f43aeaaafc32c282d41aca8adc18e4a8f230eca0fa38c488d210cc80da13e1a115dbe9a91dd3c18135fbc9893df9e7ab13d1efa31bd9c78b33f1cf833bfa6a2274b2622a7cba4a025492420a5c906c2872b864207ab04c08529844005a9b6921955361299d5b4901b5734109bd716f2b935967239b514f0bb3794703bb7
````

### `answers/ans054.txt`

````text
610502522,749458948,891644845,575770844,376170163
````

### `answers/ans055.txt`

````text
942|303200111311230222002
````

### `answers/ans056.txt`

````text
TT9GGP2DN6JRRENWPK7EQJHQASM4RL9LPRAAFNGUZL7YFRWK6V2HST356TGPSK2LGJKK8ZC3KEY44HVW6LF9ZL2YAQKTBRMBFFPT5PRKUZPKGA86STXNMMDGYX27GNVEXJDECGBL4JV496YW33ZJAZ74JCFKB3E7DUV48JVXRJ53VUXWD3A2VSN4T6HNSLFQZTK2GT6VGDNF925WUCWTAQT3LHN9N2PNF688NLW86RBPQMCHKGH565K4BZLBBA7ZUMSFHX3HG6CRUKEJD8UW6N3JYWHBRERY96KCWXDAXQTVP6AGXVCULN42FHTWC2JPVQYFVXLW7BCBAH2DKTAFQEBSSLHRTTL9AYDB4NWY3FM95WMM2BSFQZYEZ7ECPUP8ZYC732YTQJB6DL5WKR6LRN5KHWTHPGKCP4KCTXL7AAEEKE5KH2WXN3UXMQ4MSZRHJYECBDF2K6TYYRPC6LFSWVGD5RWKWAHJWYFKVK6HVKBF7N8B7YDLBPVWU7YU4G4J5PBN9LMB6CJFBGVZ4GV6FYN9FMHBL7HZL95AE6M2SGLZSNG9D7NXCNNPV9L49SMX5Z28F962KJQQNRGKY3QS88C9YXP4JRYVN69FTAGZWWMCCKRYZ6TEPXR5TTZMME7DYBT7D76L4PAMQ72WREYAZB55V6UTHAL8HMEZLCWHFACDKVW45KD37B9TNAW6CZC75AUSSXMNRT2FKVPP2EXSERB6G4GZPNQKGKG7999LCMQZZNN5GVAVLQRBNNHNN8SP8V82YTRPAU79E5J8T5JD5JCZKXJWBJ5EA7CEE38Y52P5N9PTEXDWSELKQQ5MV8DR3G297SB74SLPE9F7J4VRDKZG4YHUKJ5HMH6Y3TWSE2DA9Z4NAZWW7V3J2ZRE78G8TP3PM54BW9LGEV42CXRWLYUPNDAZCP3WDCVND7FT48RAXH
````

### `answers/ans057.txt`

````text
728,258,-67|01T02,01T07,01T11,03T02,03T07,03T11,12T02,12T07,12T11,14T02,14T07,14T11,23T02,23T07,23T11,34T02,34T07,34T11|S01,S02,S05,S07,S08,S10,S13,S14,S17,S18,S19,S20,S23,S24,S26,S28,S30,S31
````

### `answers/ans058.txt`

````text
V00>V01,V00>V12,V00>V21,V00>V24,V01>V02,V01>V13,V01>V15,V01>V16,V01>V19,V02>V03,V02>V14,V02>V24,V03>V04,V03>V08,V03>V12,V03>V22,V04>V05,V04>V20,V04>V22,V04>V23,V05>V06,V05>V24,V06>V07,V06>V13,V06>V24,V07>V08,V08>V09,V08>V17,V09>V10,V09>V14,V10>V11,V10>V14,V10>V16,V10>V22,V11>V12,V11>V14,V11>V20,V12>V13,V13>V14,V14>V15,V15>V16,V15>V22,V16>V17,V16>V18,V17>V18,V17>V24,V18>V19,V18>V23,V19>V20,V19>V23,V20>V21,V20>V22,V21>V22,V22>V23,V23>V24|20,13,17,4,18,2,14,24,16,0,21,22,9,8,12,15,19,10,7,6,23,3,5,11,1
````

### `answers/ans059.txt`

````text
FG6RWXLYEAS9PAW4Q9DFLZVYNS8WUHT6
````

### `answers/ans060.txt`

````text
9UHX8SUF3KAAGBTAD2TMVBVQ7SL5C5VA
````

### `answers/ans061.txt`

````text
989,-117|AT02,AT06,AT11,AT13,BT02,BT06,BT11,BT13,CT02,CT06,CT11,CT13|R00,R02,R03,R05,R06,R07,R09,R10,R11,R12,R13,R14,R16,R17,R18,R19,R20,R23,R24,R25,R28,R30,R31,R32,R34,R35,R36,R37,R39,R40,R41,R44,R45,R46,R47,R48,R49,R51,R52,R53,R55,R56,R57,R60,R63,R64,R65
````

### `answers/ans062.txt`

````text
N3SULMT8MD5RTCY6386U576EPNKUPT2R5QYFLJ9EUBSK4UEVM2A42Z4B54RH5RMHZT7L3R686LYVE3W6F3BFYVUEZMMYMMTLWVL46W38MVSREABAQA8KQPVGKVKJ8FDKQTQF2QU2FWG3TDHFSLCD9V5X7T7RT57C5SCGKEACAG4MF9K65HSZ63Z4LGP35UUECEH3JSDSK9UTFSWLPUDJNK372Q8TFJSGBJECNQXJHXJ2869BT75Y6XRN2JKAXFKA2EUT8RMH24EGKLXKJ88CYQ94SNH4V6VVW4MGTJ6VWTYYN2EGCLD78RE7VGBVQBLC7QK9ENMTPSPAWJ9FEESXPG7L8A9QH37WAFYTJFXXSRJ8K7UTR7WP2LV2Z64GE9A2S5LSFZNHS83S9RLR3573F2HKLTQXMC2BMA4BYFPED46DD48EFWCV9ZLUHERCQ7ZG68ZJ47EEF4N24U6RG9MBQGQ22UKA2XLPCLA2UPQKUYZTSZKZUVBAMQKF8NVYBFZHZNHGJMZXS88MVWZGMUQNUK3ABYQSSPFB7R6XDC9DL74Q7C58Q2EY5J5KV4BNLDTEZ46UXDSSPLZQ56YSAVJPXFEX7278HMEJK8J83B8H2H3AEY6H6EFLTP4U2B5TM67DQ3M8AZVY7MDEXXRZZ9EPLYFFDBSKNC4B5GZPKV9XDGL2J97WBL52FBFGT8W5GHLEDHGHUH5VNLBFYSSLANFXUBT379MBGSBRYNGGBMV2BVSB4HN5PEE6593A3EYEKYYZHBWBZUJ2G7VMLTJHFRZED8KY8PY6FKJNJS65KZSAPCCD86CAQYFQUFKUAYVD3DMDKH9888RR8CFKBZN9MWWY5QM7E2LDKL58KGCH8PWK8HTU63FQ5JE8M6SKC4J7GRT4T555WDPK6K29VXYHN22EBF99QLMLY7N9652ZM8QV6WZ7V3XYYPMKLQGX26SLNFE28B4GJ3RY65WDMVM3VQ88CR2EDY8DSCRSQSPGSULSNJ45WUVLH44Y4CDAVXAXXG8XX6Y6HM7M65A9VU7ZFTKZSW6YNGZ4P8R9
````

### `answers/ans063.txt`

````text
422|0,8,9,13,5,12,6,4,1,3,11,7,2,10,14
````

### `answers/ans064.txt`

````text
42056,28893,39676,73382,40164,25500,14391,48578,9326
````

### `answers/ans065.txt`

````text
525918358771622159716026609060564936914572166|C04,C07,C08,C12,C23
````

### `answers/ans066.txt`

````text
2YXCXHB8H,TY6KN89GT,W74YYTPBH,YW5C7GRCF,9AFG6HRLL,SUB2TQEUN,NDXDM5QXN,DXSHN5X6A,8364EUVHN,UHS7JDY3G,9QJG3GVKB,G76957AFW,TD5PMHLBW,PMUWYJMB8,3BRTHP9H7,HWZJATQSS,TRPYXXWE6,5276UVGZP,DELXBZW9Y,89KDHC5GA,T4TDAX94E,QZAT8ZKSZ,DE5EQJF4E,GKPKAMXTX,H7PT79KEF,DYLGSPV5G,4T4EW4QLP,XD378TXD9,2Y72GAMLQ,S9JA66KSZ,7JAWNESRF,QL7BECATS,VYKF7UNR9,DYRG2R76H,AM98C3BV6,99S6GA495,3WQ6GB3GB,WDYKNJ28J,82VDNYSBV,Q5E6WHPYE,2ULSVKJER,9ZX7XFXU9,G4E9KJF4J,9WE6FMLUM,N5VX2FNX8,YA6UCLAJL,AWJNZ9FA9,TWVPHF55V,XUZEU6W8E,8QAJQS3EH,E6STD54ZC,QLCV3RQDE,4N3UMA59Z,LAUENCEGF,CGJTLTZNY,BREAURHPS,XVGXZT8DU,6N4WAKV6P,MNJQEZ639,FWLHADDHG,4RH729ZZQ,HW8WNDZZS,B3YMHBAPQ,H522X3CM2,6ATG53BQH,6DCG6UF84,ARYBQGUK7,H59T42659,S2MU4UTD4,UNGJ4NAQE,Q32YHTEPJ,BXXF6HSUY,LETW82YGP,PQMXHAVQV,GJYUE5ZJE,GEZFKXT5S,KM7TRLWEB,BZUAE25SD,TYZ738JZG,YKN6ZUETG,HWDZD39UQ,4U9BKR2HR,J6N2K8LT6,EPESYURBW,S2553VSLV,J3WQ8QWH5,ZAMVCQJRD,AVQ7FN3XR,AD9DED4DE,W3XRRCY8M,X75FU27JW,BVQXUDXFZ,K3UMR8QNK,5P7GAFQ48,NJKFS999Y,FSSWNZXZR,65EJ4K35B,FH9HAE7LZ,9MKGUJ3LH,JLMTHCYMN|D00:5,250,7;D01:3,-413,8;D02:3,534,9;D03:4,63,9;D04:4,588,6;D05:5,182,8;D06:4,152,6
````

### `answers/ans067.txt`

````text
B3ZETVZFH939M2G77GW8ARPCB88ZD2522JLUTUF8ZKU3896HZUYQY4DXDJMHATSPMMGFL5RLWNVJC2LT2DCRU2TXAYJMURKHS45MNYSKFQJ4ZVR6BQU86ARFCSF3CSKQ3ZSZZCTAYM5XQW22ZRZUUKEKHT5EVW2RCBTDFJBB9ASLNR5M67YFZR8UGPUERL3XL4LE7ZW84NN4F4WBJMCADY7U6L68GKZT9EQZET2FDM9FZ8HEV3Q4MXKZY4Y4T4TKFS87SPLD9JSRA87H5LAK
````

### `answers/ans068.txt`

````text
C00:J00>J04|C01:J10>J13|C02:J05>J11|C03:J03>J12|C04:J08>J09|C05:J01>J07|C06:J06>J02|12067
````

### `answers/ans069.txt`

````text
JWMKVABCV32KKEQQJ3OFD6X3GC3RJPTHJGTQIOEPTV5QBWGELUC33KXDG56EFYUDF6546KLWOGPFTC|K01,K05,K10,K11,K15,K18,K30,K31,K33
````

### `answers/ans070.txt`

````text
4,3,2,20,19,9,42,9,39,15,22,3,36,21,11,20,18,19,14,41,12,0,29
````

### `answers/ans071.txt`

````text
237,234,10,32,85,253,217,141,31,39,111,244,242,126,197,26,45,48,74,3,206,152,245,250,238,154,157,165,133,143,170,20,3,178,11,54,92,87,141,204,218,120,170,127,66,248,85,135,129,33,134,204,212,251,53|E0007,E0011,E0020,E0026,E0034,E0036,E0040,E0063,E0064,E0084,E0088,E0092,E0097,E0103,E0105,E0108,E0118,E0126,E0131,E0135,E0139,E0140,E0141,E0161,E0163,E0169,E0171,E0189,E0192,E0201,E0210,E0213,E0217,E0218,E0222,E0224,E0231,E0239,E0240,E0243,E0245,E0262,E0277,E0291,E0294,E0296,E0302,E0303,E0312,E0316,E0319,E0330,E0335,E0336,E0346,E0353,E0372,E0375,E0376,E0380,E0381,E0385,E0387,E0389,E0390,E0391,E0400,E0403,E0409,E0416,E0419,E0428,E0430,E0431,E0436,E0451,E0452,E0457,E0459,E0461,E0477,E0487,E0488,E0495,E0497,E0499,E0501,E0506,E0508,E0521,E0525,E0527,E0528,E0532,E0534,E0542,E0553,E0554,E0556,E0581,E0582,E0585,E0588,E0591,E0595,E0596,E0599,E0600,E0606,E0620,E0624,E0632,E0633,E0647,E0648,E0651,E0654,E0667,E0671,E0673,E0675,E0678,E0685,E0687,E0704,E0708,E0709,E0712,E0721,E0722,E0731,E0738,E0753,E0757,E0758,E0771,E0777,E0778,E0785,E0791,E0798,E0804,E0812,E0817,E0821,E0828,E0836,E0840,E0855,E0858,E0860,E0862,E0867,E0875,E0876,E0877,E0899,E0909,E0911,E0913,E0914,E0917,E0928,E0929,E0933,E0938,E0943,E0945,E0967,E0972,E0977,E0978,E0982,E0986,E0987,E0988,E1008,E1020,E1029,E1032,E1038,E1043,E1044,E1048,E1051,E1055,E1057,E1069,E1071,E1077,E1087,E1089,E1101,E1103,E1105,E1109,E1120,E1126,E1129,E1136,E1143,E1145,E1148,E1154,E1160,E1165,E1169,E1178,E1181,E1182,E1184,E1185,E1190,E1191,E1195,E1211,E1216,E1218,E1229,E1236,E1241,E1246,E1249,E1253,E1263,E1269,E1280,E1281,E1282,E1284,E1295,E1296,E1303,E1315,E1319,E1326,E1345,E1348,E1361,E1380,E1382,E1384,E1393,E1395,E1397,E1401,E1409,E1411,E1416,E1422,E1430,E1436,E1452,E1456,E1458,E1460,E1472,E1478,E1481,E1484
````

### `answers/ans072.txt`

````text
R00:0,1,2,1,1,1,257,-1076,1078;R01:0,2,1,-1,1,-1,-648,-274,1899;R02:0,1,2,1,-1,1,775,-136,-383;R03:1,2,0,1,1,1,-231,659,1904;R04:2,1,0,-1,1,1,-459,1107,-1290
````

### `answers/ans073.txt`

````text
3BTLS:1.3|524NZ:8.2,7.3,8.3,7.4,8.4|7RWJ7:0.1,1.1,0.2,1.2,2.2|855RJ:6.5,5.6,6.6,5.7,5.8|A4KZP:3.1|B84YS:6.1,6.2,7.2|BTE92:2.5,0.6,1.6,2.6|DS2SA:8.8|E3QUX:7.5|ECCZQ:0.0,1.0,2.0|LYJFV:4.4,3.5,4.5,4.6|MPPU8:3.0,4.0,5.0,6.0,4.1,5.1|PLLWY:8.5,7.6,8.6,7.7,8.7,7.8|QYKCP:7.0,7.1|R67TL:4.2,3.3,4.3,1.4,2.4,3.4|RQNG6:3.6,3.7,4.7,4.8|T8FJQ:6.7|YL7A7:0.3,0.4,0.5,1.5|YYN46:5.2,5.3,6.3,5.4,6.4,5.5|YZJCM:0.7,1.7,2.7,0.8,1.8,2.8
````

### `answers/ans074.txt`

````text
G00:7,1,6;G01:3,1,1;G02:9,5,7;G03:4,0,2;G04:3,0,1;G05:5,0,3;G06:4,1,3;G07:4,0,1;G08:9,2,4|N00>N05>N10>N11>N18>N19>N24>N29>N35|Q089|138|32
````

### `answers/ans075.txt`

````text
AC008:95687,AC011:95959,AC022:64478,AC042:-85589,AC057:-25816,AC070:-31138,AC088:47270,AC089:58035,AC103:20416,AC104:-62692,AC109:-22702
````

### `answers/ans076.txt`

````text
QBXN56N6,3D5VD8X8,D47CVDKT,RXW34PKY,THUFTBSJ,DNCQJJ6N,WSUU32EY,ET3WWW9A,ME54XADU,5U85PB7G,7T9JP34B,5YZ3WPHC,5DK87LRK,6MSLBC9P,LMHTKJEQ,M2355A34,GJZX7B9S,WQEEGJJ9,ERVE9SY3,7H2NTR7E,BS3BZ5JH,SHSAXNR9,MCPX3XXB,KZJ4H77E
````

### `answers/ans077.txt`

````text
G00:8,0,2;G01:4,3,2;G02:5,0,3;G03:3,2,1;G04:7,2,2;G05:5,4,2;G06:7,4,2;G07:5,3,2;G08:8,4,5|N00>N07>N09>N11>N12>N19>N24>N29>N35|Q120|187|38
````

### `answers/ans078.txt`

````text
QHNPN,9QBCY,TXW2Q,WS52B,U2CPJ,QRJHQ,HTYT5,JHLF9,8956R,MUSSQ,RAWL9,VWMYM,2YYC6,QPZE6,3D2X5,LGMJC,S7RD3,F9DSJ,Y64H9,6ZM8M,KRT5L,G7TMC,2NKN5,L3BNE
````

### `answers/ans079.txt`

````text
3NS2K7NASMGPTMVXMFE3DBA3METXI3O5F7NYKXY2KEG46356
````

### `answers/ans080.txt`

````text
GGGGAGGCTAGATGAGTGCGGCGCCGCTCCTTTCTACGAGGAGCGGGACCTAATAAGACCATTCTGAGCGCCGCCGAAGGGTACAAACGTATGCTGCTCATGACGGCGCCTTCGTACGATAGCGGCACATTTAATGGAGCCGATAGCTTGCGTGTTGAGCAATCAAGATTTACGTTGCTGACAAGGGTACAAACGTATGCTGCTCATGACGGAGGCCCTGTCTCTAGGCTGTTGGACGTGACGTATCAACATCGGATGCATCTCCGCGTAGCTGTCGTTCGACCCACGAAGGGTACAAACGTATGCTGCTCATGACGGATTGATATATAACCGTTTTGGCGCTCTATGATTCGCTACAGGTAAATGTCCCGATAGAATATCGAATGTGGTTTTCAAGGGTACAAACGTATGCTGCTCATGACGGCGACTTAGGGTCGTAAATCAGAACGATAAAGGGCTTCTGTTGACCTCCCGCGCGAGGCGCAAAGACGCAGTGGTGTAAGGGTACAAACGTATGCTGCTCATGACGGCTTACCTGATAGGCGCAGCGGGGAGTCCGTCCACATAGTTTTACAAACGCTGATGTCTACTGATACAGTCATGTAAAAGGGTACAAACGTATGCTGCTCATGACGGGGACTTTCGATACCCTCTGTTGAAAGAACAGCGTCGGGAACTATATTTGAAGCTCGGGTTGTAAGTATATCTATTGAAGGGTACAAACGTATGCTGCTCATGACGG
````

### `answers/ans081.txt`

````text
M00,M01,M03,M05,M06,M09,M11,M13,M17,M20,M23,M24,M30,M32,M33,M34,M35
````

### `answers/ans082.txt`

````text
72BIYL46G3W2FJ3F7RX3NGRBFWE7RBDA4P274F5GSWGWQI5P
````

### `answers/ans083.txt`

````text
26|0,0,1,2,1,3,3,2,3,4,0,1,2,4,4
````

### `answers/ans084.txt`

````text
333032323032323113211121312233321033|H01,H02,H12,H23,H41,H47,H53
````

### `answers/ans085.txt`

````text
L2YAAZ68VX668WXLN4P7CEUKAMKN7HP88K3KE6FMULV7XUXVZGENHDC2VAAJ7VZBAYYWLQN35HUHFNMYBEYK7SC8QG5FSVYS
````

### `answers/ans086.txt`

````text
-740,-844,9,3,-3,2|-740,-844;-722,-829;-740,-781;-830,-676;-1082,-445;-1550,-61;-2831,919;-4547,2180;-7967,4631;-12206,7619;-17735,11476
````

### `answers/ans087.txt`

````text
S7UG4CNEC63CUX5SLLZWMNK3RD3N9AGCA99W8YE8J3MMSHQ9TLXHNCZLYW5ZGR64RZ6D4998SWHK9R3V3ANXDB4L6D7NWPW67QY4PKBZSLJ2JQUTEAXVP7V8VP3DBPPRFCF3YQZDBTEJ3XWR7EBYTQP4V522VFH5892UN3FEE9B7SVLKUAYYYNJK9QXVBHBQ6MEWBNV68EG28UMX6WSS93DMYSCYUW6YU9S49SNGK4VNV2MBBXZNP7SRPU54A6H9UUZR7QFZRLHR8WJV7JTAJCEV3DNCK5B4NP48ZRJSJSV4UZQGQPXBBFUQVFES7M6RL75HKL6PQ3AALBG4CSFSKSVVACY49BZSRJS7C52WD6U7E974QWTEXF3QEUB6MQ5HMUWDJXY8TR4C4U5MX353ACZTXQFDEG8QUUHNN2FBPFBP8GPSRDZ4GRAJ3KN4WVHUSHC5YZXC6PKFCSN5PY47BAT8YZCVLMLZ2ML8XE8J59HA7A3JV9VPLUUT7PNNEB4EPAHDPLVKCJLNACWV6JE7674ZW59TA8LH8KBBA758MRRPF7BU6YZ7HATGQBB75GCY8NQJYQWVMYMG7XYEZBEUT2Z24HCD2VTBKZ44LPVA2KMWEY2MD8UVX9ML56QPDRRCRS6EH4RE8H5V3ZW2LMR2W9LPPEZ7MSVYRVDYQREX364JSMMT33DEQ5S22BT7ZARWVGJMZ7M8ZHZPXA7ZE6KZZ7DZWPHJEGGJ4NE8B47T6N6BBZHAL68JRKEHPTFCVQ3TPADSLYQCB8PDR5ND2E2J729SNVBFXBVTPTV45W47EFUUK3ZN875J7326JH693YRBE36KVQYAMQ645YGLTR9X97DPKJMZCMAY3BD7S7KFY3UDDTBURFMB6E38NWT49F5QHV838UXR22WRGL29A3WHNKCE76FBN4U29L8AZ3HCQEK3FL9TDBDJ5552XMD2GZ27P4DMSFYKXT9TANRPKG5X9M4KBLZSKGY39E8GVQWRA35R5MQKTTPKZ4Y4T452ZH2Y6G7FQD7LMKEC2ZGYNWDG8SZA9XD4FADG
````

### `answers/ans088.txt`

````text
R00:0,1,2,1,1,1,1966,-622,11;R01:2,1,0,-1,-1,-1,34,-402,1733;R02:1,0,2,-1,1,1,1598,1975,446;R03:0,1,2,-1,-1,-1,1892,-896,1156;R04:1,2,0,-1,-1,1,869,-1174,1523
````

### `answers/ans089.txt`

````text
41,42,34,26,19,14,14,17,35,16,1,10,9,10,35,24,31,6,19,39,13,15,9
````

### `answers/ans090.txt`

````text
XRT6G44RIKP5PAOJJ4JEF4XQLVZT6XLO
````

### `answers/ans091.txt`

````text
-566,1000,18|01T02,01T07,01T11,03T02,03T07,03T11,12T02,12T07,12T11,14T02,14T07,14T11,23T02,23T07,23T11,34T02,34T07,34T11|S00,S04,S07,S09,S11,S12,S13,S14,S15,S17,S18,S21,S24,S25,S26,S30,S31,S34
````

### `answers/ans092.txt`

````text
1636|B00,B01,B05,B06,B07,B09,B11,B16,B17,B19
````

### `answers/ans093.txt`

````text
TF34NXX5TZFCMVP57MHMPBV3527LYYRFTHYCHM26J9RLN244MBS8XLGVWMDD
````

### `answers/ans094.txt`

````text
C7HZ6W6DA5B4L6RDLF2S6HJ38ZVJR7JQG4DW7GMVEEVQ48YENU7PCLBYRBUN8XRGPF9UFZJFL26PATZZGAWVJAMKYCHGBGTFH99GRZ8L3XNMCDNCDUEC3UBG|0,2,6,4,3,5,1|1110110
````

### `answers/ans095.txt`

````text
1,7,8,0,3,5,9,6,2,4,10|7517
````

### `answers/ans096.txt`

````text
RRCNEP96RWYGQGLE6Z737ERHPL3TKZTK
````

### `answers/ans097.txt`

````text
120,133,85,166,26,31,239,105,197,153,47,102,52,114,224,52,184,112,177,91,215,30,8,32,49,252,33,110,223,21,242,88,120,178,31,79,62,38,93,53,69,42,181,194,193,86,85,225,122,252,233,162,190,63,83|E0002,E0005,E0009,E0011,E0018,E0027,E0030,E0037,E0064,E0065,E0069,E0070,E0081,E0083,E0090,E0093,E0099,E0100,E0103,E0126,E0128,E0129,E0144,E0151,E0152,E0158,E0165,E0168,E0172,E0178,E0190,E0197,E0199,E0208,E0217,E0223,E0224,E0230,E0232,E0236,E0246,E0254,E0268,E0285,E0296,E0303,E0308,E0310,E0311,E0318,E0319,E0323,E0326,E0327,E0329,E0340,E0342,E0343,E0350,E0352,E0361,E0377,E0389,E0391,E0395,E0399,E0409,E0417,E0423,E0434,E0438,E0439,E0440,E0445,E0454,E0456,E0458,E0462,E0469,E0472,E0476,E0479,E0484,E0495,E0500,E0501,E0512,E0513,E0515,E0517,E0520,E0524,E0525,E0526,E0527,E0533,E0534,E0535,E0537,E0549,E0557,E0569,E0576,E0578,E0586,E0593,E0599,E0640,E0643,E0654,E0656,E0660,E0661,E0670,E0676,E0678,E0683,E0711,E0714,E0716,E0737,E0740,E0745,E0748,E0750,E0752,E0755,E0760,E0762,E0769,E0784,E0785,E0789,E0800,E0808,E0809,E0827,E0834,E0835,E0840,E0841,E0849,E0873,E0881,E0886,E0889,E0896,E0913,E0916,E0918,E0919,E0927,E0928,E0930,E0934,E0937,E0942,E0946,E0962,E0969,E0979,E0988,E0990,E0991,E0994,E0998,E1014,E1016,E1018,E1019,E1027,E1028,E1032,E1033,E1037,E1039,E1044,E1058,E1061,E1064,E1067,E1070,E1079,E1082,E1088,E1091,E1103,E1109,E1115,E1116,E1120,E1123,E1125,E1132,E1140,E1141,E1145,E1156,E1160,E1162,E1203,E1209,E1212,E1214,E1215,E1217,E1220,E1223,E1225,E1244,E1245,E1263,E1268,E1270,E1272,E1273,E1278,E1282,E1283,E1289,E1294,E1299,E1311,E1315,E1316,E1321,E1328,E1329,E1336,E1338,E1361,E1364,E1369,E1370,E1373,E1384,E1394,E1402,E1408,E1413,E1414,E1416,E1417,E1419,E1420,E1421,E1434,E1437,E1441,E1442,E1443,E1448,E1449,E1451,E1454,E1456,E1460,E1462,E1472,E1482
````

### `answers/ans098.txt`

````text
735WDVR4:1,5M82ZTXY:2,EZKA8RCE:0,8P5RZHSH:2,8W996VWN:2,XME4939L:2,7QC76H8P:3,AF3LJBY6:3,Q3CQWY9C:0,KBKUYSR4:3,NWMZ27H2:2,BUBGX5Z7:2,QNN2JSSG:1,QTCB9B2U:2,VHQTATYL:1,RFJVD8EW:3,XJMKF2E6:1,56VR97SN:0,3SQ7RMZR:1,GGT92KCV:1,KHC3XGCG:0,N2QUKZYZ:1,B5BZ6F5W:3,6HXYZQTN:1,J6ACFYKZ:1,V5NEQHVJ:1,X9H7JGS6:1,R972VQ9S:1,E9FCG9FT:2,WDJ2BT3D:0,VDD3WRTH:2,NQSKTVCN:3,ZR8G6C2E:1,PRS94NMS:1,MZA8672R:2,APLVCMVE:2,PXHC3BYM:3,BTW4PVUW:1,T7JWWBJP:0,S3URM3S8:2,YQYHQZX8:1,855W5MJB:1,2CADN57L:0,ER356JKL:2,UYNKE5LS:0,UTFUN842:1,L6XTCWNG:2,DVQ448AJ:0,KCEQHPU5:0
````

### `answers/ans099.txt`

````text
de22a,41339,1295a,1284e,ba124,86f19,2c146,d82e3,386c9,40b39,87ade,dce12,9eb26,24c54,74067,ee2b5,7d27a,dc86e,52a60,3e0a5,cad0e,d2baa,16ca5,76cc8,6b0f6,7e24e,0bc58,bebb5,a2405,c823e,da580,6986a,2d78a,b6b3d,d8c78,38e69,8965c,6e0f0,15496,918eb,f0750,5d8e4,b52f9,f54c4,9eb9c,13c62,24f7d
````

### `answers/ans100.txt`

````text
156|IMDMMMMMMMMMMDIMMMMIMDDMMDMDMMMMMMMMMMMMMMMMMMIMDMMDMMDMMMMMMDDMDIMMMMMMMMMMMMMIMDMMMMMMMMMMMMMMMIMMM
````

### `answers/ans101.txt`

````text
FJ7YTTO3RVT623DJZ7ZCB235SSVJELA4W6N3XAMYTPWAISD2
````

### `answers/ans102.txt`

````text
000101101111000111001110000000111010000101101011111001010100010000100011111111001111001101000101111000001110011100011000011111010011100011101100001000111101110110000011000000001101110010001000111001101110011010010100101111010011100111101010001111001111111101100100100001101111010110010100111010001000010101100101110101101011011111100110011001000111111110110110111010000100100011111111001100010001011011111100010000001011101011101001011110101000011110100001111101111101101101000110100011001110111100110101010101000101000010100010110001001101111011111111101100101101100110011100
````

### `answers/ans103.txt`

````text
iron-one-carries-thorn-one-past|glass-one-guards-oak-many-past|river-one-sees-oak-many-past|wind-many-marks-cloud-many-present|glass-many-marks-moon-one-present|ember-one-marks-moon-many-future|stone-one-calls-river-many-past|river-many-hides-moss-one-past|thorn-many-opens-cloud-many-past|glass-many-forges-stone-one-present|moss-many-opens-salt-many-past|salt-one-hides-stone-many-future|moon-many-guards-wolf-one-present|ash-many-forges-stone-many-future|stone-one-forges-cloud-one-past|stone-one-trades-seed-one-present|iron-many-carries-ash-one-future|oak-many-carries-thorn-one-present|cloud-many-follows-glass-one-past|stone-one-guards-copper-many-present|frost-many-trades-ash-one-present|iron-many-follows-wind-many-future|iron-one-carries-copper-many-future|iron-one-forges-thorn-one-past|seed-many-guards-cloud-many-present|moon-many-marks-thorn-one-future|wolf-many-carries-stone-many-future|frost-many-forges-wolf-one-future|iron-one-follows-ember-one-past|wolf-many-forges-copper-one-past|ash-one-guards-glass-one-present|salt-one-calls-oak-many-past
````

### `answers/ans104.txt`

````text
-243,-618|AT02,AT06,AT11,AT13,BT02,BT06,BT11,BT13,CT02,CT06,CT11,CT13|R00,R01,R02,R03,R04,R05,R06,R07,R08,R09,R11,R12,R14,R15,R18,R21,R23,R26,R27,R29,R30,R32,R34,R35,R36,R37,R38,R40,R41,R42,R44,R45,R47,R49,R50,R51,R53,R54,R55,R56,R57,R58,R61,R62,R63,R64,R65
````

### `answers/ans105.txt`

````text
39442,5174,57075,11737,36067,49859,41397,52871,4553,59757,17491,16110
````

### `answers/ans106.txt`

````text
950|AHBFBHHHBGDDEGFCBDEHHHHHBCAGDEBFCEGEHBGFFGEHHHBFCGFBCGFDEDEHHHCGDEHHBBGFDEGFCAEHHBGHHBGCAHCGFGFBHHCAAEHBGFCAEGFDEHBDDEHBFBGDEHHBFFDEGECAACEGCGFDEGFCHHBFGFGHCAHBFGEHHHHHHBBFDEHCCDEH
````

### `answers/ans107.txt`

````text
1,4|-12,-5,2,11,-8,-15,6,5|I01,I12,I14,I17,I23,I26,I27,I29,I32,I35,I38,I39,I40,I42
````

### `answers/ans108.txt`

````text
AC002:-51620,AC006:84747,AC022:22805,AC038:112,AC044:83267,AC059:72028,AC063:-14449,AC065:-5190,AC073:16525,AC085:-88065,AC093:78094
````

### `answers/ans109.txt`

````text
X8TGJKK8MXCL2QEPTH7JXHX9LLXLL5LH6KEB6NR4R7QUUREUJ349YAAVQFXMSCN4Z8XR43CDWN83NMJZ5NEQC5NSBVX65LAUZ5QBW5GVGH52DQG72T7A6VW4RK572MA2LY7MCWCN6H9M|ruj,prr,ky,zp,thej,bd,fq,sjyb,jnw,mbx,qcqb,fhkn,sq,fa,ztx,nw,qybp,jgeg,rd,vm,fnt,wa,uxfy,yc,kg,us,ght,zj,gn,mgn,ucxv,tpk
````

### `answers/ans110.txt`

````text
97|A(D(C(C(D(C(D(C(C(D(C(D(C(0),A(2)),A(2)),A(0)),A(2)),B(3)),A(0)),A(0)),A(1)),A(0)),B(3)),A(0)),D(C(D(C(D(C(D(C(C(B(3),A(0)),B(3)),A(2)),A(1)),A(2)),A(0)),A(0)),A(0)),A(1)))
````

### `answers/ans111.txt`

````text
11:L04,L29;14:L09,L20;19:L09,L20,L24;25:L00,L15;34:L13,L18;44:L01,L25;52:L05,L21;68:L03,L23;82:L10,L14;97:L16,L28;101:L04,L13,L18,L29;108:L00,L02,L15;111:L08,L12;122:L05,L10,L14,L21;125:L00,L02,L15,L16,L28;138:L00,L02,L09,L15,L16,L20,L24,L28;151:L11,L31;163:L07,L11,L31;173:L00,L02,L09,L15,L16,L20,L24,L28,L30;180:L01,L25,L27;188:L00,L02,L07,L09,L11,L15,L16,L20,L24,L28,L30,L31;195:L03,L05,L10,L14,L21,L23;206:L08,L12,L17;218:L00,L01,L02,L07,L09,L11,L15,L16,L20,L24,L25,L27,L28,L30,L31;227:L06,L19;243:L06,L08,L12,L17,L19;252:L06,L08,L12,L17,L19,L22;256:L00,L01,L02,L07,L09,L11,L15,L16,L20,L24,L25,L26,L27,L28,L30,L31;264:L00,L01,L02,L03,L05,L07,L09,L10,L11,L14,L15,L16,L20,L21,L23,L24,L25,L26,L27,L28,L30,L31;274:L00,L01,L02,L03,L04,L05,L07,L09,L10,L11,L13,L14,L15,L16,L18,L20,L21,L23,L24,L25,L26,L27,L28,L29,L30,L31;288:L00,L01,L02,L03,L04,L05,L06,L07,L08,L09,L10,L11,L12,L13,L14,L15,L16,L17,L18,L19,L20,L21,L22,L23,L24,L25,L26,L27,L28,L29,L30,L31
````

### `answers/ans112.txt`

````text
BJEBTJ2QNT6HAWQ57AXPY3WHUFD5SVL5D3RW3G6FKHYBLFG4
````

### `answers/ans113.txt`

````text
C00:J03>J09|C01:J00>J08|C02:J06>J07|C03:J04>J12|C04:J01>J05|C05:J10>J13|C06:J02>J11|9507
````

### `answers/ans114.txt`

````text
KMRNTLULBNCAC8K4TDPAFMDMGQDC56UT
````

### `answers/ans115.txt`

````text
PC2BL3XS95V2A5LP84ZZCS3WAZ3L6BMA
````

### `answers/ans116.txt`

````text
520|0,1,4,11,6,13,5,7,12,2,3,8,9,10,14
````

### `answers/ans117.txt`

````text
V00>V01,V00>V13,V00>V19,V00>V24,V01>V02,V01>V08,V01>V09,V01>V22,V02>V03,V02>V06,V02>V11,V02>V14,V02>V20,V02>V21,V02>V22,V03>V04,V03>V16,V03>V18,V03>V23,V03>V24,V04>V05,V04>V07,V04>V23,V05>V06,V05>V12,V05>V20,V06>V07,V06>V11,V06>V14,V06>V16,V06>V21,V06>V24,V07>V08,V07>V19,V08>V09,V08>V12,V09>V10,V09>V12,V09>V19,V10>V11,V10>V19,V11>V12,V11>V23,V12>V13,V12>V20,V13>V14,V13>V17,V13>V23,V14>V15,V14>V21,V15>V16,V15>V17,V16>V17,V16>V20,V17>V18,V18>V19,V18>V20,V19>V20,V19>V23,V19>V24,V20>V21,V21>V22,V22>V23,V23>V24|22,24,19,23,15,7,3,11,21,1,16,4,0,10,9,2,20,17,12,6,5,8,14,18,13
````

### `answers/ans118.txt`

````text
24JA9X7:BMXTGHY,2K57TFH:V35EMFH,3QMS596:QKPRAK6,4REUBCD:BNTZ6EX,64AHNUU:6V5HGUC,8VPN928:EYARGSF,9F7NSHJ:TPPHC8S,AGSNQXQ:GE2M3MX,E38RKR7:UTVNPZZ,FBP8NSC:Z2HJ8SQ,GPVDQN6:Z6DQNFH,NMG8ZGN:PKYJVKZ,NSUXY7A:5C9M9DQ,QL24CVW:CSY6HHH,SPJMC9W:QDDZUPN,TGDQGR7:AXMPBDX,UVHTFA8:T7ZP8TS,V29357Y:78ABB5H,V4NECVW:MPSP85Y,WRMCSB7:3HNUVCK,X4Z27S3:JY27PLZ,XLZCZTA:SWBAKY9,YBBV2HB:SD7DJXJ
````

### `answers/ans119.txt`

````text
N00>N07>N14>N15>N21>N27>N32>N36>N42>N46>N48|E139|197|48
````

### `answers/ans120.txt`

````text
3XGD2XQW8WTT83CYCP2P7E8EN244GKN39372D4RJXW8P2B8FJ42LEXUYVLQSCPQB9WVSB8AN3BMMPPR3|e1e3e5e7a1a7a5a3f1f7f5f3b1b3b5b7c1c3c5c781878583d1d7d5d391939597e9eaedeea9aeadaaf9fefdfab9babdbec9cacdce898e8d8ad9deddda999a9d9e6143654721072503755371573517311341634567012705235573517715371133290a2d0e694e6d4a3d1a391e7d5e795a092a0d2e496e4d6a1d3a193e5d7e597ae0e2e4e6a0a6a4a2f0f6f4f2b0b2b4b6c0c2c4c680868482d0d6d4d290929496ecefe8ebacaba8affcfbf8ffbcbfb8bbcccfc8cb8c8b888fdcdbd8df9c9f989b60426446200624027452705634163012406244660026042254725076143610322c0f280b6c4b684f381f3c1b785b7c5f0c2f082b4c6b486f183f1c3b587b5c7f
````

### `answers/seq01.key`

````text
-729,-496,6,19,0,-3|-729,-496;-711,-448;-687,-426;-657,-466;-615,-648;-567,-1036;-483,-2177;-405,-3763;-291,-6993;-183,-11052;-69,-16391
K3NNZCAQKW9MPJSKGLHYJWQGNTCVBYGZ
````

### `answers/seq02.key`

````text
0221300102031102321233020331300133010210312010033210023100121330211013010113020101111
6FKX5ATYVLHUSGMEUZH5ZZOCJJ3NP5F5
````

### `answers/seq03.key`

````text
1542|0,1,2,3,4,9,10,11,18,20,21
6|0;1,2,4;3,11,12;5,8,9,10;6,14;7,13
````

### `answers/seq04.key`

````text
36LGXM7JN685LCVG394RWVFRFQ9S44F75VWJRE2ZALW9NJVHY6YCG86XE3J99PT6LKK6AWY858548BEXHW4VJ5GE2EFDLPJTQWTCAJLEM7CEGGVAJEDBDP73U2KTFNC8ZEWCYTBLZNEUEH4TBXP7QYYX8TWH3E7DW2SJYF8NAMQK9NY9TXRQUA9J9E2GU2MHX9NC9EKDSRGQ6SN32ZP9C35B6DRNDVNVYEXSC39LF7KMYE5EXX3X7DVSFUQ5KTKFLPPPGEFXEXWJXNRU624ZU58295TXYNM9HRB8C7RZ7LJQE9H84UYXUPZ9L2Z45L9ZWAHK9TT5GCVPS33MY6943U9842BZBQGQ7H54PG29CEGZSFJ5X6DFWCZ946CKDXTWTYRPJNN3EHR4C7FZS5MMDYWF45PSFKMPEHAUF6AMHLTP978ALKYZ2BPYXTDZL7DT53K9U9FF6ECDJFASRQANNA5RY2TW58E8GRA7ZJSK9HHKFSHHV8LBAPZ432RQXDWC3HPU2VHHNKUU2GGMN4NE29KGE645FQLPGN9C6P6W9YGAT2BZAYGSGWYE64MMPPXZX9C6GECYWBPATTPGK67ZJPBT6WR9DT6J9MA2BTFQ2CZFLM6CXQCGKRXXUVEMPFXDLZ3Y74VCXSGVQJNY5DGVMYQVA67SWWP7JM8TZJF7V2GQXMD2CB5PH2RQ9JPWG8SX3P39WWTB7RBVV6GYEPJEZGKR5DCJRYUTUBF8VAZZRLSGHUT3NR7TXAFLUC4R9JSV56V6HAXJV25B6LLYGZAX63WC8KT4XXRLWG4K6K2LCW44JVX2UVWF6WBTVSEEMQTDL4XGW7WJUE5SK33PMDEDQXYFJ2CPHRZ468PGZS4GXNZMVWTB46A24DXRV2W7UHQ97GLKZLCEL2TUGXU42RXC7BEG27JF47XBRFT55ESLPJ62QXJE6S2V5JB64RYTSDK9KG9KW7FZHSQ6V6H9KTVB2KKS9G9MLAXASQT9R3AXW5VQ2SMXEUQRM7G465K5ETVX6GEEH53Y6JGRMXL5UKEJR2HK9U2GWNPJABEAYRYKUGEP9TRHTDYBVEDBWV96KMBCQFRFYJE6MR6TJ52RCXMUEMUWPY8RMB8A|2QEKMZZCP,345TLU8SW,4TD39TCM2,AHC9Z7GR6,BJ5U5TZD9,DQAZVMUY2,EVYLQRBWC,G9NZJDT78,GJMYCKB57,H866XBCDL,K6FZDLGB7,N6JVW7N6A,NUBT7SALG,TLM5W63UG,VLD9EVXLF,XWRS5ZXPK
ember-one-trades-oak-many-future|moss-one-marks-glass-one-future|moss-one-forges-thorn-one-present|thorn-many-trades-stone-many-past|moon-one-guards-oak-many-future|river-many-carries-frost-many-present|oak-many-hides-seed-many-present|frost-many-guards-wind-many-present|wolf-one-trades-thorn-one-present|cloud-one-guards-dawn-one-present|moon-one-calls-cloud-one-past|ash-one-sees-wind-many-present|moss-many-forges-dawn-one-present|salt-one-opens-river-many-present|iron-many-trades-wolf-one-present|moon-one-forges-wind-one-future|frost-many-hides-ash-one-present|iron-one-carries-glass-one-future|river-many-trades-wolf-one-present|glass-many-guards-ash-one-past|thorn-many-forges-dawn-many-present|wind-one-follows-salt-one-present|frost-one-forges-wind-many-future|oak-one-hides-wind-many-present|ash-one-carries-seed-many-present|stone-one-forges-frost-many-present|copper-one-carries-seed-many-past|river-many-marks-wolf-many-present|river-many-trades-frost-one-past|thorn-many-follows-cloud-many-present|thorn-many-calls-ember-many-future|iron-one-marks-oak-many-future
````

### `answers/seq05.key`

````text
881|DFBFBFDADHABDADECHBADGABFDGAGABDGABDADHABHBDHACHBFDDFBBFBDADGAGABHBHFBAGABAFDBHBHFAEBFDBHBFDDAGADFBFBFBHFBFBHBHABDHBHABABHAEBHBABGADHADHBABFAFDHBHACGAECFDHADGABBFBFBDAGABHHAEBFBFBH
SQ79PZLYTBW8Y4ATFRXT78LCY8KKQ6ST4UD3PCBDJLAL7LCGUPMTMT79TXHXUMVFWL994GMWY8D9DZZ74JCZFX5QGE9BX6B5
````

### `answers/seq06.key`

````text
BJYQQSX8GKQVJ7NG24PTWYKWYUB2PSSAWQDQ7MYQV2WSFRYA72YJF8P9G7DG
LMTL2JWKYCWKF9VFX2CGS5XJXHGPUEXB77TVR676V3BWKF4LZZ5KUYG838EJEV9E3M2RXZR4NS59ZSB3YHFDME|42:3,266:2|6:6,K:5,R:4,U:7
````

### `answers/seq07.key`

````text
ZUV7B3DHZ3DSTFFOIPDFADDP7OD7ZSVMTTV77MEF7QPBVLAM
149|A(A(C(1),A(C(3),A(2))),A(C(3),A(C(1),A(C(3),A(C(D(0),D(0)),A(C(D(0),D(0)),A(C(D(D(0),B(B(B(B(B(C(2),D(0)),C(D(D(0),B(3)),D(0))),C(D(0),D(0))),A(2)),C(1))),D(0)),A(2))))))))
````

### `answers/seq08.key`

````text
LNDLPIV72C5QHRJPJO3EYB5YZBI54MNM5HUTRVY4YLFFDZKI
MYHCNELZ:2,76VB25WV:0,5PBGS24F:0,PZ8N48V4:3,NEVWV6B4:1,599A4R6F:3,B3NKQQJE:0,M8E8UAVA:2,N7WCG7YW:1,U7SA2U5P:0,Q5PEE6PX:1,RAELYXHZ:3,TJ2HGGZG:0,6BUQVBEG:0,RJKMEL2B:2,S52HE7GV:1,CVBHNZH4:2,8VP58SYM:1,LDAMH7CN:2,QRJREXRZ:3,B6AL9MB7:0,XMSTBEKY:0,W56PM8PB:2,KCNEX4DY:2,5XA8KXHK:3,7CVG87R5:3,CNTLW6A8:1,9G5QPG8T:3,E7DHVYFQ:3,3GKP2VME:3,BB9VTK6T:1,YK4CDSVY:1,S8TCFF2N:1,69J4F322:3,F96TEUU8:2,UQX3SE38:0,4HGSQ36K:3,NN7JRKHU:3,HHL4JQ56:1,86B5Y3BA:3,FRXJ6VNW:1,48YQGD95:0,FRWWFH2S:3,45R6SMGS:2,UYUZV9YT:3,FB29EM6W:3,WNK3CNLP:2,8J3YHQ7L:1,USLUNG22:1
````

### `answers/seq09.key`

````text
N00>N06>N08>N14>N15>N19>N24>N31>N32>N37>N43>N48|E153|174|54
4AGP8TW:NXQP9CH,4DFZFTE:4PFSHFL,6AGUTGA:KHG2VJG,A872KN8:UQEEHPZ,ADBGRDV:UZX8XEF,BDV42TS:UCGNPK5,BR9QB47:8YUSAJ3,C2273W6:FXNMYJL,CXWUBHF:VBXGX7R,FCEXXK6:Q9572QQ,FZ3NRLT:WPH4NLU,GZVJSC2:KTZBFU3,HY6MDDD:CHYTN5A,NL8BHNS:H4TBRW2,PGBY83E:WWUHBQN,RQ7WGBE:EKYRG6B,RSQQEGD:RNA74YK,TGJA4V8:EV8DSQL,WRPGBY3:TJ6L48K,XGJLPXP:NJ7D2QT,ZF2AWB8:RDVKX8E,ZYZB4A4:V8WKXTE,ZZ8MSGS:VLBPSH6
````

### `answers/seq10.key`

````text
1488|0,2,7,1,8,4,6,5,3
RTLUU3,CRKJ2L,98JUYE,R8PPJX,3PTCTR,NJMPDG,NLFR7X,V732FN,YU945W,WR4M5U
````

### `answers/seq11.key`

````text
cfc98,24412,552e6,02c35,41f6c,ebba7,aa82a,739df,c3bc6,0ae19,51e7e,a8089,cc452,7aa56,661e7,1f66b,3bee8,4c2cb,7afb3,3b589,151cd,36520,64064,14f5c,e968e,c659e,88711,84147,876fc,dceed,22561,01125,84d51,c8093,92ff8,e9ae6,d9876,42215,6fddf,4baae,f49d7,585b2,39c98,c48e1,ac295,7d60b,45378
0,10,6,8,7,5,9,4,3,2,1|6594
````

### `answers/seq12.key`

````text
0,1,2,7,10,13,15,18,19,23,24,26,27,28,32
LLPNY53F2LKT6D5KIPI34UBFMZTJ62RLH2O4WEC5GLMMXNF4
````

### `answers/seq13.key`

````text
46087,30952,64469,20477,2321,55993,46507,42759,41464,49894,34003,3391
1987040792562
````

### `answers/seq14.key`

````text
CKNCKH25NUSBXM7TTBKU5RQ4USUDXB7QH22KTX4JRT5C6648ZZWE4HN4FPPQWMFDRTJFF34UUFSSZ9PHAZUPDLVSVHSMVSL9PKCW4PKDKCNSLP2DUKKBH852GQK9LY243CXXT4KFYKHH|vuw,zff,bna,mu,rd,tcna,gvy,njyw,kgd,zch,me,mb,xjd,ah,qj,vzty,amy,xn,ej,xgdx,nrmd,kekd,pr,tqaj,br,eda,agj,qyg,zmp,zst,gy,pzx
BUBZYE5WQKD7NVHAKSZFREUTUPOEHJO36EMRWSXPS6GUFEAN
````

### `answers/seq15.key`

````text
73,47,12,83,3,121,107,62,114,152,220,214,188,69,24,140,108,45,8,70,237,148
17636066485949431089821615341388
````

### `answers/seq16.key`

````text
15:L08,L27;28:L13,L23;31:L20,L28;35:L10,L21;42:L04,L08,L27;45:L04,L08,L16,L27;54:L05,L29;57:L06,L18;69:L14,L19;72:L14,L19,L24;77:L01,L14,L19,L24;91:L13,L22,L23;102:L06,L17,L18;117:L00,L12;131:L09,L30;147:L00,L02,L12;160:L01,L14,L19,L24,L25;176:L01,L14,L19,L20,L24,L25,L28;188:L03,L10,L21;194:L00,L01,L02,L12,L14,L19,L20,L24,L25,L28;200:L00,L01,L02,L09,L12,L14,L19,L20,L24,L25,L28,L30;207:L03,L10,L11,L21;215:L07,L31;222:L03,L10,L11,L21,L26;233:L04,L05,L08,L16,L27,L29;240:L07,L13,L22,L23,L31;254:L06,L07,L13,L17,L18,L22,L23,L31;270:L00,L01,L02,L06,L07,L09,L12,L13,L14,L17,L18,L19,L20,L22,L23,L24,L25,L28,L30,L31;277:L00,L01,L02,L04,L05,L06,L07,L08,L09,L12,L13,L14,L16,L17,L18,L19,L20,L22,L23,L24,L25,L27,L28,L29,L30,L31;291:L00,L01,L02,L04,L05,L06,L07,L08,L09,L12,L13,L14,L15,L16,L17,L18,L19,L20,L22,L23,L24,L25,L27,L28,L29,L30,L31;294:L00,L01,L02,L03,L04,L05,L06,L07,L08,L09,L10,L11,L12,L13,L14,L15,L16,L17,L18,L19,L20,L21,L22,L23,L24,L25,L26,L27,L28,L29,L30,L31
1520|B03,B07,B08,B10,B14,B15,B18,B20,B22
````

### `answers/seq17.key`

````text
KSR8XUR6G2PP4HFKP4UJJ7K5UHFDLTZ8
M00,M02,M09,M10,M13,M14,M16,M18,M20,M22,M24,M27,M28,M29,M31,M32,M35
````

### `answers/seq18.key`

````text
010101010111110000110010010011111000110111101001001111101100101110100100001110101110000000000110001011101110101101001011001101111101111011011010010101011000111110011100011110100100010101001101001011000101000100101010101010101101010111101000000100101110100010111011010110111101001101110100000110011100001101100000011110000110101001011110101110011001111010011100111110110111110010101011011101101001000000110111101010101001101011100010100101110110010000010111001101110110011101011110011011110100101110111101110010011011001111101100001110101101100110001010011001100100010011101110
2SK4NZ2WFHANPBWJ4F9JX9FC86LW22NVXNC94TKC29Z5L7527EBXTQTXRCVZBVD9SUELFAJPXBEUDVQVFN3C988X37BTBBDY3K5WYKDNTM3RJSQ55AF2QYUQ|5,2,4,1,0,3,6|0111000
````

### `answers/seq19.key`

````text
GGACCAAAATTTATCGCAAGCCTCTTAGTTGTTAACATTCCGTTAGGTGCAATCTAATGTACAATTCGTACCTCTGGCTAGTTTCGGGCGGATAGTCATATACTGCACCGTGAAAATTACGCGCCCTAGCGCGATATACATATGAGCGTCACAGATGCTTTAGAGATGGGACCCATGAGGTAGCTAGTTTCGGGCGGATAGTCATATACTGCCGCAACCTGGGAATCCACAGACATAATTATCTTGATGCTTCGCATGATGGATATTGTCCTTGCTCTTCCGTTGGCCGCTAGTTTCGGGCGGATAGTCATATACTGCAGAGAGAGAGTTGTTGACTGTATCTGCGATCTAGAGAATTCCTATACCATAAGAACGTCTTTGTGCCAATCCGATTGCTAGTTTCGGGCGGATAGTCATATACTGCCCCCGTAAGAAGCGCTCAAAGAATACCGTACGGGCGTCTTGCCTGGTTCACTTAGTAGGCTTTTCCACTTGCGATGGCTAGTTTCGGGCGGATAGTCATATACTGCGTAGAGCGGTGACATTTATTCGTTCTCAATGTAACACTAACGGCGTGAATCTATGATAGTGGCGCGGTCATACGCGGCTAGTTTCGGGCGGATAGTCATATACTGCCTAACTGCCTATGCTGGTGAACCTTCCCAGCTTCTGCTCCACGGTTCTTGGACGAACACCACCCGGGTGCCGTGCGGCTAGTTTCGGGCGGATAGTCATATACTGC
1000111110101001001111010011110111110011011110011100110111010010001011010111001011111110110010010011111000000111010110011111000001111100001100001111001000011110010110110
````

### `answers/seq20.key`

````text
26|0,0,1,0,1,2,3,3,1,4,2,3,4,2,4
BDCDCACAADCBBCBAAABADADCDBDACCDBABCDDBDCBDBBACCCAAABDACADDDDACDBABCCCCCDCAADDACBCCCCAABACBADDDCABAAABABDDCDDBADDDBDBDAABDBCAADDBDADCDAACCDABBCCDCBCBCADCACBBBABDBADBADBBABAADBABCBAAADCCABACBCCBDDBBCDAADBCDBBABCCCACCBCBCCD|1a4130c5e47f5f3507bdcf5f6c86de87ee9a4dc15d96735b2c817d6c5a77f2e3
````

### `answers/seq21.key`

````text
5,13,-27,21,-16,-20,23,-20,-6|0,1,6,5,7,3,2,4|3,52|A000,A002,A003,A005,A008,A014,A017,A018,A019,A021,A022,A023,A024,A027,A029,A030,A034,A037,A040,A041,A042,A043,A044,A045,A047,B000,B001,B007,B015,B020,B023,B025,B026,B029,B031,B033,B035,B042,B045,B050,B051,B052,B059,B062,B064,B068,B070,B073,B075,B081,B082,B083,B085,B090,B091,B092,B094,B095,B097,B102,B104,B108
LMUGCNQG4FFT,LMAK7C3BRTM7,7SMQW3LATRF9,MYSPPKQKDKSU,EHHAJA5EUJ3A,UE8YJUSUN6U3,BSGYEQNVLRKY,Q2QBDVVGNJ5C,L6GCP9WHRNYT,9MS5T24M36B5,MQQ65RCMPRSB,C9LXGUEPAKEU,WL742AYB9V2P,CGGLX828AYYH,GN6YWJUPR7U2,FJZ84SZT4QBY,43ATCK3Q7F5B,DY7LGMD6ZSSE,NNYCREJ8WUK8,HWM8W6C2PD5F,JQNQVJLPDGBB,UVA2F834G35H,HZYYYZEES7ZE,L4MFTZGEP8J3,HB6PWLRMRSW3,FJ6APHP4C75P,YYBXN6YY4VFE,KVJB6N5ZN39F,WG9MB5PZ3SBQ,HV4CDEPLTYX2,43PPD6A2K6G8,6Y8H7ZQ92K6W,DT3CLNEPNMGP,SU75E2YBXU2S,NBUQLMPZZLNB,SQBQYNUEECFR,DZ8Z58Z7K32L,LM44U3TLZP2H,3AZFPP2XC5VR,LFMLK975R7BP,TR66B7CNU7T5,DAFBKXAL4E6L|b3d791269de994aa81bcbc7e64ac94892355e79cd3f21054caf42180289456ac
````

### `answers/seq22.key`

````text
0,3|-10,-10,-8,6,6,11,-5,3|I00,I02,I03,I09,I14,I18,I19,I20,I23,I27,I35,I38,I41,I43
VYNLE,FBCA7,6THCG,346TE,TYZBS,A7JRC,7QHS7,PCHX3,LFPN4,3PZ7U,VKA5A,LQMWM,FDRVS,BM465,E96HK,GJQ2B,53X57,VXN4X,6WMNS,6RT7L,45E3S,Y422V,APNMJ,8TRGM
````

### `answers/seq23.key`

````text
65543,40493,62948|25193,17458,34521,25888,38634,44035,11154,55651,64734|52769,21459,56067,58584,37894,35301,22016,31904,34721|9659,13425,18772,26659,36140,45683,54291,59502
JWNHRAG5NJHSBZ37GQO5PEEVQDPLQBPBJ6MZD3FDIGUFHFPC
````

### `answers/seq24.key`

````text
RDJQ7PC2PNRAHZASVODARHVNBYKHAS6FVDCIHUDMYOAKVEKV
EHLMXRG7,BFUTVN76,X6CUPDZ3,G7TMSNT9,R2777N26,ADSNU3WV,8KUFZXGX,YW3PVLVD,XTEGZJKE,JSDM2P6F,LJTM4BRU,927XXTKF,GF3PZ5JK,YJV2SV58,W5LG5796,QG3V6UKU,WKFEUBE9,TV3T4QXD,6RGFENNV,J5H44GFD,FVCBEFVD,WPSSTEAT,TTC9U953,ZWFYNSZR
````

### `answers/seq25.key`

````text
7,1
302301300313002322110230130302223132|H14,H40,H45,H47,H52,H56,H59
````

### `answers/seq26.key`

````text
127|IMMMMMDIMMMMDMMMMMMMMIIMMMMMDMMMMMMDIMMMDMMMMMMMMMMMMMMMMMMIMMMMMMMMMMMMDMMMDMMMMIMIMMMIMDMMMMMMMMMMMMM
NOWGJ5PU6JDY46MYDZ7CAC3PCCAP2I5UF42MJMFEYJXQKEOX
````

### `answers/seq27.key`

````text
9WTG4DJKE4ZMADL3VZFKZGGUFKK98ABPKHJJJU3A6J3S22QW49TLMZQ9SE9NQTWJMFE5S9939KB5YWWP|6e6a6f03eeeaef836c686d01ece8ed814e8a4fe3ce0acf634c884de1cc08cd617e5a511dfedad19d7c58531ffcd8d39f5eba71fdde3af17d5cb873ffdc38f37f6662e78be6e2670b6460e589e4e065094682c76bc60247eb4480c569c40045e97652d995f6d259157450db97f4d05b1756b2f975d63279f554b0fb77d4307bf72e2a2f43aeaaafc32c282d41aca8adc18e4a8f230eca0fa38c488d210cc80da13e1a115dbe9a91dd3c18135fbc9893df9e7ab13d1efa31bd9c78b33f1cf833bfa6a2274b2622a7cba4a025492420a5c906c2872b864207ab04c08529844005a9b6921955361299d5b4901b5734109bd716f2b935967239b514f0bb3794703bb7
610502522,749458948,891644845,575770844,376170163
````

### `answers/seq28.key`

````text
942|303200111311230222002
TT9GGP2DN6JRRENWPK7EQJHQASM4RL9LPRAAFNGUZL7YFRWK6V2HST356TGPSK2LGJKK8ZC3KEY44HVW6LF9ZL2YAQKTBRMBFFPT5PRKUZPKGA86STXNMMDGYX27GNVEXJDECGBL4JV496YW33ZJAZ74JCFKB3E7DUV48JVXRJ53VUXWD3A2VSN4T6HNSLFQZTK2GT6VGDNF925WUCWTAQT3LHN9N2PNF688NLW86RBPQMCHKGH565K4BZLBBA7ZUMSFHX3HG6CRUKEJD8UW6N3JYWHBRERY96KCWXDAXQTVP6AGXVCULN42FHTWC2JPVQYFVXLW7BCBAH2DKTAFQEBSSLHRTTL9AYDB4NWY3FM95WMM2BSFQZYEZ7ECPUP8ZYC732YTQJB6DL5WKR6LRN5KHWTHPGKCP4KCTXL7AAEEKE5KH2WXN3UXMQ4MSZRHJYECBDF2K6TYYRPC6LFSWVGD5RWKWAHJWYFKVK6HVKBF7N8B7YDLBPVWU7YU4G4J5PBN9LMB6CJFBGVZ4GV6FYN9FMHBL7HZL95AE6M2SGLZSNG9D7NXCNNPV9L49SMX5Z28F962KJQQNRGKY3QS88C9YXP4JRYVN69FTAGZWWMCCKRYZ6TEPXR5TTZMME7DYBT7D76L4PAMQ72WREYAZB55V6UTHAL8HMEZLCWHFACDKVW45KD37B9TNAW6CZC75AUSSXMNRT2FKVPP2EXSERB6G4GZPNQKGKG7999LCMQZZNN5GVAVLQRBNNHNN8SP8V82YTRPAU79E5J8T5JD5JCZKXJWBJ5EA7CEE38Y52P5N9PTEXDWSELKQQ5MV8DR3G297SB74SLPE9F7J4VRDKZG4YHUKJ5HMH6Y3TWSE2DA9Z4NAZWW7V3J2ZRE78G8TP3PM54BW9LGEV42CXRWLYUPNDAZCP3WDCVND7FT48RAXH
````

### `answers/seq29.key`

````text
728,258,-67|01T02,01T07,01T11,03T02,03T07,03T11,12T02,12T07,12T11,14T02,14T07,14T11,23T02,23T07,23T11,34T02,34T07,34T11|S01,S02,S05,S07,S08,S10,S13,S14,S17,S18,S19,S20,S23,S24,S26,S28,S30,S31
V00>V01,V00>V12,V00>V21,V00>V24,V01>V02,V01>V13,V01>V15,V01>V16,V01>V19,V02>V03,V02>V14,V02>V24,V03>V04,V03>V08,V03>V12,V03>V22,V04>V05,V04>V20,V04>V22,V04>V23,V05>V06,V05>V24,V06>V07,V06>V13,V06>V24,V07>V08,V08>V09,V08>V17,V09>V10,V09>V14,V10>V11,V10>V14,V10>V16,V10>V22,V11>V12,V11>V14,V11>V20,V12>V13,V13>V14,V14>V15,V15>V16,V15>V22,V16>V17,V16>V18,V17>V18,V17>V24,V18>V19,V18>V23,V19>V20,V19>V23,V20>V21,V20>V22,V21>V22,V22>V23,V23>V24|20,13,17,4,18,2,14,24,16,0,21,22,9,8,12,15,19,10,7,6,23,3,5,11,1
````

### `answers/seq30.key`

````text
FG6RWXLYEAS9PAW4Q9DFLZVYNS8WUHT6
9UHX8SUF3KAAGBTAD2TMVBVQ7SL5C5VA
````

### `answers/seq31.key`

````text
989,-117|AT02,AT06,AT11,AT13,BT02,BT06,BT11,BT13,CT02,CT06,CT11,CT13|R00,R02,R03,R05,R06,R07,R09,R10,R11,R12,R13,R14,R16,R17,R18,R19,R20,R23,R24,R25,R28,R30,R31,R32,R34,R35,R36,R37,R39,R40,R41,R44,R45,R46,R47,R48,R49,R51,R52,R53,R55,R56,R57,R60,R63,R64,R65
N3SULMT8MD5RTCY6386U576EPNKUPT2R5QYFLJ9EUBSK4UEVM2A42Z4B54RH5RMHZT7L3R686LYVE3W6F3BFYVUEZMMYMMTLWVL46W38MVSREABAQA8KQPVGKVKJ8FDKQTQF2QU2FWG3TDHFSLCD9V5X7T7RT57C5SCGKEACAG4MF9K65HSZ63Z4LGP35UUECEH3JSDSK9UTFSWLPUDJNK372Q8TFJSGBJECNQXJHXJ2869BT75Y6XRN2JKAXFKA2EUT8RMH24EGKLXKJ88CYQ94SNH4V6VVW4MGTJ6VWTYYN2EGCLD78RE7VGBVQBLC7QK9ENMTPSPAWJ9FEESXPG7L8A9QH37WAFYTJFXXSRJ8K7UTR7WP2LV2Z64GE9A2S5LSFZNHS83S9RLR3573F2HKLTQXMC2BMA4BYFPED46DD48EFWCV9ZLUHERCQ7ZG68ZJ47EEF4N24U6RG9MBQGQ22UKA2XLPCLA2UPQKUYZTSZKZUVBAMQKF8NVYBFZHZNHGJMZXS88MVWZGMUQNUK3ABYQSSPFB7R6XDC9DL74Q7C58Q2EY5J5KV4BNLDTEZ46UXDSSPLZQ56YSAVJPXFEX7278HMEJK8J83B8H2H3AEY6H6EFLTP4U2B5TM67DQ3M8AZVY7MDEXXRZZ9EPLYFFDBSKNC4B5GZPKV9XDGL2J97WBL52FBFGT8W5GHLEDHGHUH5VNLBFYSSLANFXUBT379MBGSBRYNGGBMV2BVSB4HN5PEE6593A3EYEKYYZHBWBZUJ2G7VMLTJHFRZED8KY8PY6FKJNJS65KZSAPCCD86CAQYFQUFKUAYVD3DMDKH9888RR8CFKBZN9MWWY5QM7E2LDKL58KGCH8PWK8HTU63FQ5JE8M6SKC4J7GRT4T555WDPK6K29VXYHN22EBF99QLMLY7N9652ZM8QV6WZ7V3XYYPMKLQGX26SLNFE28B4GJ3RY65WDMVM3VQ88CR2EDY8DSCRSQSPGSULSNJ45WUVLH44Y4CDAVXAXXG8XX6Y6HM7M65A9VU7ZFTKZSW6YNGZ4P8R9
````

### `answers/seq32.key`

````text
422|0,8,9,13,5,12,6,4,1,3,11,7,2,10,14
42056,28893,39676,73382,40164,25500,14391,48578,9326
````

### `answers/seq33.key`

````text
525918358771622159716026609060564936914572166|C04,C07,C08,C12,C23
2YXCXHB8H,TY6KN89GT,W74YYTPBH,YW5C7GRCF,9AFG6HRLL,SUB2TQEUN,NDXDM5QXN,DXSHN5X6A,8364EUVHN,UHS7JDY3G,9QJG3GVKB,G76957AFW,TD5PMHLBW,PMUWYJMB8,3BRTHP9H7,HWZJATQSS,TRPYXXWE6,5276UVGZP,DELXBZW9Y,89KDHC5GA,T4TDAX94E,QZAT8ZKSZ,DE5EQJF4E,GKPKAMXTX,H7PT79KEF,DYLGSPV5G,4T4EW4QLP,XD378TXD9,2Y72GAMLQ,S9JA66KSZ,7JAWNESRF,QL7BECATS,VYKF7UNR9,DYRG2R76H,AM98C3BV6,99S6GA495,3WQ6GB3GB,WDYKNJ28J,82VDNYSBV,Q5E6WHPYE,2ULSVKJER,9ZX7XFXU9,G4E9KJF4J,9WE6FMLUM,N5VX2FNX8,YA6UCLAJL,AWJNZ9FA9,TWVPHF55V,XUZEU6W8E,8QAJQS3EH,E6STD54ZC,QLCV3RQDE,4N3UMA59Z,LAUENCEGF,CGJTLTZNY,BREAURHPS,XVGXZT8DU,6N4WAKV6P,MNJQEZ639,FWLHADDHG,4RH729ZZQ,HW8WNDZZS,B3YMHBAPQ,H522X3CM2,6ATG53BQH,6DCG6UF84,ARYBQGUK7,H59T42659,S2MU4UTD4,UNGJ4NAQE,Q32YHTEPJ,BXXF6HSUY,LETW82YGP,PQMXHAVQV,GJYUE5ZJE,GEZFKXT5S,KM7TRLWEB,BZUAE25SD,TYZ738JZG,YKN6ZUETG,HWDZD39UQ,4U9BKR2HR,J6N2K8LT6,EPESYURBW,S2553VSLV,J3WQ8QWH5,ZAMVCQJRD,AVQ7FN3XR,AD9DED4DE,W3XRRCY8M,X75FU27JW,BVQXUDXFZ,K3UMR8QNK,5P7GAFQ48,NJKFS999Y,FSSWNZXZR,65EJ4K35B,FH9HAE7LZ,9MKGUJ3LH,JLMTHCYMN|D00:5,250,7;D01:3,-413,8;D02:3,534,9;D03:4,63,9;D04:4,588,6;D05:5,182,8;D06:4,152,6
````

### `answers/seq34.key`

````text
B3ZETVZFH939M2G77GW8ARPCB88ZD2522JLUTUF8ZKU3896HZUYQY4DXDJMHATSPMMGFL5RLWNVJC2LT2DCRU2TXAYJMURKHS45MNYSKFQJ4ZVR6BQU86ARFCSF3CSKQ3ZSZZCTAYM5XQW22ZRZUUKEKHT5EVW2RCBTDFJBB9ASLNR5M67YFZR8UGPUERL3XL4LE7ZW84NN4F4WBJMCADY7U6L68GKZT9EQZET2FDM9FZ8HEV3Q4MXKZY4Y4T4TKFS87SPLD9JSRA87H5LAK
C00:J00>J04|C01:J10>J13|C02:J05>J11|C03:J03>J12|C04:J08>J09|C05:J01>J07|C06:J06>J02|12067
````

### `answers/seq35.key`

````text
JWMKVABCV32KKEQQJ3OFD6X3GC3RJPTHJGTQIOEPTV5QBWGELUC33KXDG56EFYUDF6546KLWOGPFTC|K01,K05,K10,K11,K15,K18,K30,K31,K33
4,3,2,20,19,9,42,9,39,15,22,3,36,21,11,20,18,19,14,41,12,0,29
````

### `answers/seq36.key`

````text
237,234,10,32,85,253,217,141,31,39,111,244,242,126,197,26,45,48,74,3,206,152,245,250,238,154,157,165,133,143,170,20,3,178,11,54,92,87,141,204,218,120,170,127,66,248,85,135,129,33,134,204,212,251,53|E0007,E0011,E0020,E0026,E0034,E0036,E0040,E0063,E0064,E0084,E0088,E0092,E0097,E0103,E0105,E0108,E0118,E0126,E0131,E0135,E0139,E0140,E0141,E0161,E0163,E0169,E0171,E0189,E0192,E0201,E0210,E0213,E0217,E0218,E0222,E0224,E0231,E0239,E0240,E0243,E0245,E0262,E0277,E0291,E0294,E0296,E0302,E0303,E0312,E0316,E0319,E0330,E0335,E0336,E0346,E0353,E0372,E0375,E0376,E0380,E0381,E0385,E0387,E0389,E0390,E0391,E0400,E0403,E0409,E0416,E0419,E0428,E0430,E0431,E0436,E0451,E0452,E0457,E0459,E0461,E0477,E0487,E0488,E0495,E0497,E0499,E0501,E0506,E0508,E0521,E0525,E0527,E0528,E0532,E0534,E0542,E0553,E0554,E0556,E0581,E0582,E0585,E0588,E0591,E0595,E0596,E0599,E0600,E0606,E0620,E0624,E0632,E0633,E0647,E0648,E0651,E0654,E0667,E0671,E0673,E0675,E0678,E0685,E0687,E0704,E0708,E0709,E0712,E0721,E0722,E0731,E0738,E0753,E0757,E0758,E0771,E0777,E0778,E0785,E0791,E0798,E0804,E0812,E0817,E0821,E0828,E0836,E0840,E0855,E0858,E0860,E0862,E0867,E0875,E0876,E0877,E0899,E0909,E0911,E0913,E0914,E0917,E0928,E0929,E0933,E0938,E0943,E0945,E0967,E0972,E0977,E0978,E0982,E0986,E0987,E0988,E1008,E1020,E1029,E1032,E1038,E1043,E1044,E1048,E1051,E1055,E1057,E1069,E1071,E1077,E1087,E1089,E1101,E1103,E1105,E1109,E1120,E1126,E1129,E1136,E1143,E1145,E1148,E1154,E1160,E1165,E1169,E1178,E1181,E1182,E1184,E1185,E1190,E1191,E1195,E1211,E1216,E1218,E1229,E1236,E1241,E1246,E1249,E1253,E1263,E1269,E1280,E1281,E1282,E1284,E1295,E1296,E1303,E1315,E1319,E1326,E1345,E1348,E1361,E1380,E1382,E1384,E1393,E1395,E1397,E1401,E1409,E1411,E1416,E1422,E1430,E1436,E1452,E1456,E1458,E1460,E1472,E1478,E1481,E1484
R00:0,1,2,1,1,1,257,-1076,1078;R01:0,2,1,-1,1,-1,-648,-274,1899;R02:0,1,2,1,-1,1,775,-136,-383;R03:1,2,0,1,1,1,-231,659,1904;R04:2,1,0,-1,1,1,-459,1107,-1290
````

### `answers/seq37.key`

````text
3BTLS:1.3|524NZ:8.2,7.3,8.3,7.4,8.4|7RWJ7:0.1,1.1,0.2,1.2,2.2|855RJ:6.5,5.6,6.6,5.7,5.8|A4KZP:3.1|B84YS:6.1,6.2,7.2|BTE92:2.5,0.6,1.6,2.6|DS2SA:8.8|E3QUX:7.5|ECCZQ:0.0,1.0,2.0|LYJFV:4.4,3.5,4.5,4.6|MPPU8:3.0,4.0,5.0,6.0,4.1,5.1|PLLWY:8.5,7.6,8.6,7.7,8.7,7.8|QYKCP:7.0,7.1|R67TL:4.2,3.3,4.3,1.4,2.4,3.4|RQNG6:3.6,3.7,4.7,4.8|T8FJQ:6.7|YL7A7:0.3,0.4,0.5,1.5|YYN46:5.2,5.3,6.3,5.4,6.4,5.5|YZJCM:0.7,1.7,2.7,0.8,1.8,2.8
G00:7,1,6;G01:3,1,1;G02:9,5,7;G03:4,0,2;G04:3,0,1;G05:5,0,3;G06:4,1,3;G07:4,0,1;G08:9,2,4|N00>N05>N10>N11>N18>N19>N24>N29>N35|Q089|138|32
````

### `answers/seq38.key`

````text
AC008:95687,AC011:95959,AC022:64478,AC042:-85589,AC057:-25816,AC070:-31138,AC088:47270,AC089:58035,AC103:20416,AC104:-62692,AC109:-22702
QBXN56N6,3D5VD8X8,D47CVDKT,RXW34PKY,THUFTBSJ,DNCQJJ6N,WSUU32EY,ET3WWW9A,ME54XADU,5U85PB7G,7T9JP34B,5YZ3WPHC,5DK87LRK,6MSLBC9P,LMHTKJEQ,M2355A34,GJZX7B9S,WQEEGJJ9,ERVE9SY3,7H2NTR7E,BS3BZ5JH,SHSAXNR9,MCPX3XXB,KZJ4H77E
````

### `answers/seq39.key`

````text
G00:8,0,2;G01:4,3,2;G02:5,0,3;G03:3,2,1;G04:7,2,2;G05:5,4,2;G06:7,4,2;G07:5,3,2;G08:8,4,5|N00>N07>N09>N11>N12>N19>N24>N29>N35|Q120|187|38
QHNPN,9QBCY,TXW2Q,WS52B,U2CPJ,QRJHQ,HTYT5,JHLF9,8956R,MUSSQ,RAWL9,VWMYM,2YYC6,QPZE6,3D2X5,LGMJC,S7RD3,F9DSJ,Y64H9,6ZM8M,KRT5L,G7TMC,2NKN5,L3BNE
````

### `answers/seq40.key`

````text
3NS2K7NASMGPTMVXMFE3DBA3METXI3O5F7NYKXY2KEG46356
GGGGAGGCTAGATGAGTGCGGCGCCGCTCCTTTCTACGAGGAGCGGGACCTAATAAGACCATTCTGAGCGCCGCCGAAGGGTACAAACGTATGCTGCTCATGACGGCGCCTTCGTACGATAGCGGCACATTTAATGGAGCCGATAGCTTGCGTGTTGAGCAATCAAGATTTACGTTGCTGACAAGGGTACAAACGTATGCTGCTCATGACGGAGGCCCTGTCTCTAGGCTGTTGGACGTGACGTATCAACATCGGATGCATCTCCGCGTAGCTGTCGTTCGACCCACGAAGGGTACAAACGTATGCTGCTCATGACGGATTGATATATAACCGTTTTGGCGCTCTATGATTCGCTACAGGTAAATGTCCCGATAGAATATCGAATGTGGTTTTCAAGGGTACAAACGTATGCTGCTCATGACGGCGACTTAGGGTCGTAAATCAGAACGATAAAGGGCTTCTGTTGACCTCCCGCGCGAGGCGCAAAGACGCAGTGGTGTAAGGGTACAAACGTATGCTGCTCATGACGGCTTACCTGATAGGCGCAGCGGGGAGTCCGTCCACATAGTTTTACAAACGCTGATGTCTACTGATACAGTCATGTAAAAGGGTACAAACGTATGCTGCTCATGACGGGGACTTTCGATACCCTCTGTTGAAAGAACAGCGTCGGGAACTATATTTGAAGCTCGGGTTGTAAGTATATCTATTGAAGGGTACAAACGTATGCTGCTCATGACGG
````

### `answers/seq41.key`

````text
M00,M01,M03,M05,M06,M09,M11,M13,M17,M20,M23,M24,M30,M32,M33,M34,M35
72BIYL46G3W2FJ3F7RX3NGRBFWE7RBDA4P274F5GSWGWQI5P
````

### `answers/seq42.key`

````text
26|0,0,1,2,1,3,3,2,3,4,0,1,2,4,4
333032323032323113211121312233321033|H01,H02,H12,H23,H41,H47,H53
````

### `answers/seq43.key`

````text
L2YAAZ68VX668WXLN4P7CEUKAMKN7HP88K3KE6FMULV7XUXVZGENHDC2VAAJ7VZBAYYWLQN35HUHFNMYBEYK7SC8QG5FSVYS
-740,-844,9,3,-3,2|-740,-844;-722,-829;-740,-781;-830,-676;-1082,-445;-1550,-61;-2831,919;-4547,2180;-7967,4631;-12206,7619;-17735,11476
````

### `answers/seq44.key`

````text
S7UG4CNEC63CUX5SLLZWMNK3RD3N9AGCA99W8YE8J3MMSHQ9TLXHNCZLYW5ZGR64RZ6D4998SWHK9R3V3ANXDB4L6D7NWPW67QY4PKBZSLJ2JQUTEAXVP7V8VP3DBPPRFCF3YQZDBTEJ3XWR7EBYTQP4V522VFH5892UN3FEE9B7SVLKUAYYYNJK9QXVBHBQ6MEWBNV68EG28UMX6WSS93DMYSCYUW6YU9S49SNGK4VNV2MBBXZNP7SRPU54A6H9UUZR7QFZRLHR8WJV7JTAJCEV3DNCK5B4NP48ZRJSJSV4UZQGQPXBBFUQVFES7M6RL75HKL6PQ3AALBG4CSFSKSVVACY49BZSRJS7C52WD6U7E974QWTEXF3QEUB6MQ5HMUWDJXY8TR4C4U5MX353ACZTXQFDEG8QUUHNN2FBPFBP8GPSRDZ4GRAJ3KN4WVHUSHC5YZXC6PKFCSN5PY47BAT8YZCVLMLZ2ML8XE8J59HA7A3JV9VPLUUT7PNNEB4EPAHDPLVKCJLNACWV6JE7674ZW59TA8LH8KBBA758MRRPF7BU6YZ7HATGQBB75GCY8NQJYQWVMYMG7XYEZBEUT2Z24HCD2VTBKZ44LPVA2KMWEY2MD8UVX9ML56QPDRRCRS6EH4RE8H5V3ZW2LMR2W9LPPEZ7MSVYRVDYQREX364JSMMT33DEQ5S22BT7ZARWVGJMZ7M8ZHZPXA7ZE6KZZ7DZWPHJEGGJ4NE8B47T6N6BBZHAL68JRKEHPTFCVQ3TPADSLYQCB8PDR5ND2E2J729SNVBFXBVTPTV45W47EFUUK3ZN875J7326JH693YRBE36KVQYAMQ645YGLTR9X97DPKJMZCMAY3BD7S7KFY3UDDTBURFMB6E38NWT49F5QHV838UXR22WRGL29A3WHNKCE76FBN4U29L8AZ3HCQEK3FL9TDBDJ5552XMD2GZ27P4DMSFYKXT9TANRPKG5X9M4KBLZSKGY39E8GVQWRA35R5MQKTTPKZ4Y4T452ZH2Y6G7FQD7LMKEC2ZGYNWDG8SZA9XD4FADG
R00:0,1,2,1,1,1,1966,-622,11;R01:2,1,0,-1,-1,-1,34,-402,1733;R02:1,0,2,-1,1,1,1598,1975,446;R03:0,1,2,-1,-1,-1,1892,-896,1156;R04:1,2,0,-1,-1,1,869,-1174,1523
````

### `answers/seq45.key`

````text
41,42,34,26,19,14,14,17,35,16,1,10,9,10,35,24,31,6,19,39,13,15,9
XRT6G44RIKP5PAOJJ4JEF4XQLVZT6XLO
````

### `answers/seq46.key`

````text
-566,1000,18|01T02,01T07,01T11,03T02,03T07,03T11,12T02,12T07,12T11,14T02,14T07,14T11,23T02,23T07,23T11,34T02,34T07,34T11|S00,S04,S07,S09,S11,S12,S13,S14,S15,S17,S18,S21,S24,S25,S26,S30,S31,S34
1636|B00,B01,B05,B06,B07,B09,B11,B16,B17,B19
````

### `answers/seq47.key`

````text
TF34NXX5TZFCMVP57MHMPBV3527LYYRFTHYCHM26J9RLN244MBS8XLGVWMDD
C7HZ6W6DA5B4L6RDLF2S6HJ38ZVJR7JQG4DW7GMVEEVQ48YENU7PCLBYRBUN8XRGPF9UFZJFL26PATZZGAWVJAMKYCHGBGTFH99GRZ8L3XNMCDNCDUEC3UBG|0,2,6,4,3,5,1|1110110
````

### `answers/seq48.key`

````text
1,7,8,0,3,5,9,6,2,4,10|7517
RRCNEP96RWYGQGLE6Z737ERHPL3TKZTK
````

### `answers/seq49.key`

````text
120,133,85,166,26,31,239,105,197,153,47,102,52,114,224,52,184,112,177,91,215,30,8,32,49,252,33,110,223,21,242,88,120,178,31,79,62,38,93,53,69,42,181,194,193,86,85,225,122,252,233,162,190,63,83|E0002,E0005,E0009,E0011,E0018,E0027,E0030,E0037,E0064,E0065,E0069,E0070,E0081,E0083,E0090,E0093,E0099,E0100,E0103,E0126,E0128,E0129,E0144,E0151,E0152,E0158,E0165,E0168,E0172,E0178,E0190,E0197,E0199,E0208,E0217,E0223,E0224,E0230,E0232,E0236,E0246,E0254,E0268,E0285,E0296,E0303,E0308,E0310,E0311,E0318,E0319,E0323,E0326,E0327,E0329,E0340,E0342,E0343,E0350,E0352,E0361,E0377,E0389,E0391,E0395,E0399,E0409,E0417,E0423,E0434,E0438,E0439,E0440,E0445,E0454,E0456,E0458,E0462,E0469,E0472,E0476,E0479,E0484,E0495,E0500,E0501,E0512,E0513,E0515,E0517,E0520,E0524,E0525,E0526,E0527,E0533,E0534,E0535,E0537,E0549,E0557,E0569,E0576,E0578,E0586,E0593,E0599,E0640,E0643,E0654,E0656,E0660,E0661,E0670,E0676,E0678,E0683,E0711,E0714,E0716,E0737,E0740,E0745,E0748,E0750,E0752,E0755,E0760,E0762,E0769,E0784,E0785,E0789,E0800,E0808,E0809,E0827,E0834,E0835,E0840,E0841,E0849,E0873,E0881,E0886,E0889,E0896,E0913,E0916,E0918,E0919,E0927,E0928,E0930,E0934,E0937,E0942,E0946,E0962,E0969,E0979,E0988,E0990,E0991,E0994,E0998,E1014,E1016,E1018,E1019,E1027,E1028,E1032,E1033,E1037,E1039,E1044,E1058,E1061,E1064,E1067,E1070,E1079,E1082,E1088,E1091,E1103,E1109,E1115,E1116,E1120,E1123,E1125,E1132,E1140,E1141,E1145,E1156,E1160,E1162,E1203,E1209,E1212,E1214,E1215,E1217,E1220,E1223,E1225,E1244,E1245,E1263,E1268,E1270,E1272,E1273,E1278,E1282,E1283,E1289,E1294,E1299,E1311,E1315,E1316,E1321,E1328,E1329,E1336,E1338,E1361,E1364,E1369,E1370,E1373,E1384,E1394,E1402,E1408,E1413,E1414,E1416,E1417,E1419,E1420,E1421,E1434,E1437,E1441,E1442,E1443,E1448,E1449,E1451,E1454,E1456,E1460,E1462,E1472,E1482
735WDVR4:1,5M82ZTXY:2,EZKA8RCE:0,8P5RZHSH:2,8W996VWN:2,XME4939L:2,7QC76H8P:3,AF3LJBY6:3,Q3CQWY9C:0,KBKUYSR4:3,NWMZ27H2:2,BUBGX5Z7:2,QNN2JSSG:1,QTCB9B2U:2,VHQTATYL:1,RFJVD8EW:3,XJMKF2E6:1,56VR97SN:0,3SQ7RMZR:1,GGT92KCV:1,KHC3XGCG:0,N2QUKZYZ:1,B5BZ6F5W:3,6HXYZQTN:1,J6ACFYKZ:1,V5NEQHVJ:1,X9H7JGS6:1,R972VQ9S:1,E9FCG9FT:2,WDJ2BT3D:0,VDD3WRTH:2,NQSKTVCN:3,ZR8G6C2E:1,PRS94NMS:1,MZA8672R:2,APLVCMVE:2,PXHC3BYM:3,BTW4PVUW:1,T7JWWBJP:0,S3URM3S8:2,YQYHQZX8:1,855W5MJB:1,2CADN57L:0,ER356JKL:2,UYNKE5LS:0,UTFUN842:1,L6XTCWNG:2,DVQ448AJ:0,KCEQHPU5:0
````

### `answers/seq50.key`

````text
de22a,41339,1295a,1284e,ba124,86f19,2c146,d82e3,386c9,40b39,87ade,dce12,9eb26,24c54,74067,ee2b5,7d27a,dc86e,52a60,3e0a5,cad0e,d2baa,16ca5,76cc8,6b0f6,7e24e,0bc58,bebb5,a2405,c823e,da580,6986a,2d78a,b6b3d,d8c78,38e69,8965c,6e0f0,15496,918eb,f0750,5d8e4,b52f9,f54c4,9eb9c,13c62,24f7d
156|IMDMMMMMMMMMMDIMMMMIMDDMMDMDMMMMMMMMMMMMMMMMMMIMDMMDMMDMMMMMMDDMDIMMMMMMMMMMMMMIMDMMMMMMMMMMMMMMMIMMM
````

### `answers/seq51.key`

````text
FJ7YTTO3RVT623DJZ7ZCB235SSVJELA4W6N3XAMYTPWAISD2
000101101111000111001110000000111010000101101011111001010100010000100011111111001111001101000101111000001110011100011000011111010011100011101100001000111101110110000011000000001101110010001000111001101110011010010100101111010011100111101010001111001111111101100100100001101111010110010100111010001000010101100101110101101011011111100110011001000111111110110110111010000100100011111111001100010001011011111100010000001011101011101001011110101000011110100001111101111101101101000110100011001110111100110101010101000101000010100010110001001101111011111111101100101101100110011100
````

### `answers/seq52.key`

````text
iron-one-carries-thorn-one-past|glass-one-guards-oak-many-past|river-one-sees-oak-many-past|wind-many-marks-cloud-many-present|glass-many-marks-moon-one-present|ember-one-marks-moon-many-future|stone-one-calls-river-many-past|river-many-hides-moss-one-past|thorn-many-opens-cloud-many-past|glass-many-forges-stone-one-present|moss-many-opens-salt-many-past|salt-one-hides-stone-many-future|moon-many-guards-wolf-one-present|ash-many-forges-stone-many-future|stone-one-forges-cloud-one-past|stone-one-trades-seed-one-present|iron-many-carries-ash-one-future|oak-many-carries-thorn-one-present|cloud-many-follows-glass-one-past|stone-one-guards-copper-many-present|frost-many-trades-ash-one-present|iron-many-follows-wind-many-future|iron-one-carries-copper-many-future|iron-one-forges-thorn-one-past|seed-many-guards-cloud-many-present|moon-many-marks-thorn-one-future|wolf-many-carries-stone-many-future|frost-many-forges-wolf-one-future|iron-one-follows-ember-one-past|wolf-many-forges-copper-one-past|ash-one-guards-glass-one-present|salt-one-calls-oak-many-past
-243,-618|AT02,AT06,AT11,AT13,BT02,BT06,BT11,BT13,CT02,CT06,CT11,CT13|R00,R01,R02,R03,R04,R05,R06,R07,R08,R09,R11,R12,R14,R15,R18,R21,R23,R26,R27,R29,R30,R32,R34,R35,R36,R37,R38,R40,R41,R42,R44,R45,R47,R49,R50,R51,R53,R54,R55,R56,R57,R58,R61,R62,R63,R64,R65
````

### `answers/seq53.key`

````text
39442,5174,57075,11737,36067,49859,41397,52871,4553,59757,17491,16110
950|AHBFBHHHBGDDEGFCBDEHHHHHBCAGDEBFCEGEHBGFFGEHHHBFCGFBCGFDEDEHHHCGDEHHBBGFDEGFCAEHHBGHHBGCAHCGFGFBHHCAAEHBGFCAEGFDEHBDDEHBFBGDEHHBFFDEGECAACEGCGFDEGFCHHBFGFGHCAHBFGEHHHHHHBBFDEHCCDEH
````

### `answers/seq54.key`

````text
1,4|-12,-5,2,11,-8,-15,6,5|I01,I12,I14,I17,I23,I26,I27,I29,I32,I35,I38,I39,I40,I42
AC002:-51620,AC006:84747,AC022:22805,AC038:112,AC044:83267,AC059:72028,AC063:-14449,AC065:-5190,AC073:16525,AC085:-88065,AC093:78094
````

### `answers/seq55.key`

````text
X8TGJKK8MXCL2QEPTH7JXHX9LLXLL5LH6KEB6NR4R7QUUREUJ349YAAVQFXMSCN4Z8XR43CDWN83NMJZ5NEQC5NSBVX65LAUZ5QBW5GVGH52DQG72T7A6VW4RK572MA2LY7MCWCN6H9M|ruj,prr,ky,zp,thej,bd,fq,sjyb,jnw,mbx,qcqb,fhkn,sq,fa,ztx,nw,qybp,jgeg,rd,vm,fnt,wa,uxfy,yc,kg,us,ght,zj,gn,mgn,ucxv,tpk
97|A(D(C(C(D(C(D(C(C(D(C(D(C(0),A(2)),A(2)),A(0)),A(2)),B(3)),A(0)),A(0)),A(1)),A(0)),B(3)),A(0)),D(C(D(C(D(C(D(C(C(B(3),A(0)),B(3)),A(2)),A(1)),A(2)),A(0)),A(0)),A(0)),A(1)))
````

### `answers/seq56.key`

````text
11:L04,L29;14:L09,L20;19:L09,L20,L24;25:L00,L15;34:L13,L18;44:L01,L25;52:L05,L21;68:L03,L23;82:L10,L14;97:L16,L28;101:L04,L13,L18,L29;108:L00,L02,L15;111:L08,L12;122:L05,L10,L14,L21;125:L00,L02,L15,L16,L28;138:L00,L02,L09,L15,L16,L20,L24,L28;151:L11,L31;163:L07,L11,L31;173:L00,L02,L09,L15,L16,L20,L24,L28,L30;180:L01,L25,L27;188:L00,L02,L07,L09,L11,L15,L16,L20,L24,L28,L30,L31;195:L03,L05,L10,L14,L21,L23;206:L08,L12,L17;218:L00,L01,L02,L07,L09,L11,L15,L16,L20,L24,L25,L27,L28,L30,L31;227:L06,L19;243:L06,L08,L12,L17,L19;252:L06,L08,L12,L17,L19,L22;256:L00,L01,L02,L07,L09,L11,L15,L16,L20,L24,L25,L26,L27,L28,L30,L31;264:L00,L01,L02,L03,L05,L07,L09,L10,L11,L14,L15,L16,L20,L21,L23,L24,L25,L26,L27,L28,L30,L31;274:L00,L01,L02,L03,L04,L05,L07,L09,L10,L11,L13,L14,L15,L16,L18,L20,L21,L23,L24,L25,L26,L27,L28,L29,L30,L31;288:L00,L01,L02,L03,L04,L05,L06,L07,L08,L09,L10,L11,L12,L13,L14,L15,L16,L17,L18,L19,L20,L21,L22,L23,L24,L25,L26,L27,L28,L29,L30,L31
BJEBTJ2QNT6HAWQ57AXPY3WHUFD5SVL5D3RW3G6FKHYBLFG4
````

### `answers/seq57.key`

````text
C00:J03>J09|C01:J00>J08|C02:J06>J07|C03:J04>J12|C04:J01>J05|C05:J10>J13|C06:J02>J11|9507
KMRNTLULBNCAC8K4TDPAFMDMGQDC56UT
````

### `answers/seq58.key`

````text
PC2BL3XS95V2A5LP84ZZCS3WAZ3L6BMA
520|0,1,4,11,6,13,5,7,12,2,3,8,9,10,14
````

### `answers/seq59.key`

````text
V00>V01,V00>V13,V00>V19,V00>V24,V01>V02,V01>V08,V01>V09,V01>V22,V02>V03,V02>V06,V02>V11,V02>V14,V02>V20,V02>V21,V02>V22,V03>V04,V03>V16,V03>V18,V03>V23,V03>V24,V04>V05,V04>V07,V04>V23,V05>V06,V05>V12,V05>V20,V06>V07,V06>V11,V06>V14,V06>V16,V06>V21,V06>V24,V07>V08,V07>V19,V08>V09,V08>V12,V09>V10,V09>V12,V09>V19,V10>V11,V10>V19,V11>V12,V11>V23,V12>V13,V12>V20,V13>V14,V13>V17,V13>V23,V14>V15,V14>V21,V15>V16,V15>V17,V16>V17,V16>V20,V17>V18,V18>V19,V18>V20,V19>V20,V19>V23,V19>V24,V20>V21,V21>V22,V22>V23,V23>V24|22,24,19,23,15,7,3,11,21,1,16,4,0,10,9,2,20,17,12,6,5,8,14,18,13
24JA9X7:BMXTGHY,2K57TFH:V35EMFH,3QMS596:QKPRAK6,4REUBCD:BNTZ6EX,64AHNUU:6V5HGUC,8VPN928:EYARGSF,9F7NSHJ:TPPHC8S,AGSNQXQ:GE2M3MX,E38RKR7:UTVNPZZ,FBP8NSC:Z2HJ8SQ,GPVDQN6:Z6DQNFH,NMG8ZGN:PKYJVKZ,NSUXY7A:5C9M9DQ,QL24CVW:CSY6HHH,SPJMC9W:QDDZUPN,TGDQGR7:AXMPBDX,UVHTFA8:T7ZP8TS,V29357Y:78ABB5H,V4NECVW:MPSP85Y,WRMCSB7:3HNUVCK,X4Z27S3:JY27PLZ,XLZCZTA:SWBAKY9,YBBV2HB:SD7DJXJ
````

### `answers/seq60.key`

````text
N00>N07>N14>N15>N21>N27>N32>N36>N42>N46>N48|E139|197|48
3XGD2XQW8WTT83CYCP2P7E8EN244GKN39372D4RJXW8P2B8FJ42LEXUYVLQSCPQB9WVSB8AN3BMMPPR3|e1e3e5e7a1a7a5a3f1f7f5f3b1b3b5b7c1c3c5c781878583d1d7d5d391939597e9eaedeea9aeadaaf9fefdfab9babdbec9cacdce898e8d8ad9deddda999a9d9e6143654721072503755371573517311341634567012705235573517715371133290a2d0e694e6d4a3d1a391e7d5e795a092a0d2e496e4d6a1d3a193e5d7e597ae0e2e4e6a0a6a4a2f0f6f4f2b0b2b4b6c0c2c4c680868482d0d6d4d290929496ecefe8ebacaba8affcfbf8ffbcbfb8bbcccfc8cb8c8b888fdcdbd8df9c9f989b60426446200624027452705634163012406244660026042254725076143610322c0f280b6c4b684f381f3c1b785b7c5f0c2f082b4c6b486f183f1c3b587b5c7f
````


## Appendix C — Extracted Inputs, Metadata, and Working Values

The following textual input files, extracted metadata, solution structures, and notes are included verbatim so the writeup is self-contained. Byte-identical copies are shown once per path; large binary challenge handouts are not expanded into the text, but their complete parsing and recovery logic is in Appendix A.

### `data/answers_cache.json`

````json
{"1": ["-729,-496,6,19,0,-3|-729,-496;-711,-448;-687,-426;-657,-466;-615,-648;-567,-1036;-483,-2177;-405,-3763;-291,-6993;-183,-11052;-69,-16391", "K3NNZCAQKW9MPJSKGLHYJWQGNTCVBYGZ"], "2": ["0221300102031102321233020331300133010210312010033210023100121330211013010113020101111", "6FKX5ATYVLHUSGMEUZH5ZZOCJJ3NP5F5"], "3": ["1542|0,1,2,3,4,9,10,11,18,20,21", "6|0;1,2,4;3,11,12;5,8,9,10;6,14;7,13"], "4": ["36LGXM7JN685LCVG394RWVFRFQ9S44F75VWJRE2ZALW9NJVHY6YCG86XE3J99PT6LKK6AWY858548BEXHW4VJ5GE2EFDLPJTQWTCAJLEM7CEGGVAJEDBDP73U2KTFNC8ZEWCYTBLZNEUEH4TBXP7QYYX8TWH3E7DW2SJYF8NAMQK9NY9TXRQUA9J9E2GU2MHX9NC9EKDSRGQ6SN32ZP9C35B6DRNDVNVYEXSC39LF7KMYE5EXX3X7DVSFUQ5KTKFLPPPGEFXEXWJXNRU624ZU58295TXYNM9HRB8C7RZ7LJQE9H84UYXUPZ9L2Z45L9ZWAHK9TT5GCVPS33MY6943U9842BZBQGQ7H54PG29CEGZSFJ5X6DFWCZ946CKDXTWTYRPJNN3EHR4C7FZS5MMDYWF45PSFKMPEHAUF6AMHLTP978ALKYZ2BPYXTDZL7DT53K9U9FF6ECDJFASRQANNA5RY2TW58E8GRA7ZJSK9HHKFSHHV8LBAPZ432RQXDWC3HPU2VHHNKUU2GGMN4NE29KGE645FQLPGN9C6P6W9YGAT2BZAYGSGWYE64MMPPXZX9C6GECYWBPATTPGK67ZJPBT6WR9DT6J9MA2BTFQ2CZFLM6CXQCGKRXXUVEMPFXDLZ3Y74VCXSGVQJNY5DGVMYQVA67SWWP7JM8TZJF7V2GQXMD2CB5PH2RQ9JPWG8SX3P39WWTB7RBVV6GYEPJEZGKR5DCJRYUTUBF8VAZZRLSGHUT3NR7TXAFLUC4R9JSV56V6HAXJV25B6LLYGZAX63WC8KT4XXRLWG4K6K2LCW44JVX2UVWF6WBTVSEEMQTDL4XGW7WJUE5SK33PMDEDQXYFJ2CPHRZ468PGZS4GXNZMVWTB46A24DXRV2W7UHQ97GLKZLCEL2TUGXU42RXC7BEG27JF47XBRFT55ESLPJ62QXJE6S2V5JB64RYTSDK9KG9KW7FZHSQ6V6H9KTVB2KKS9G9MLAXASQT9R3AXW5VQ2SMXEUQRM7G465K5ETVX6GEEH53Y6JGRMXL5UKEJR2HK9U2GWNPJABEAYRYKUGEP9TRHTDYBVEDBWV96KMBCQFRFYJE6MR6TJ52RCXMUEMUWPY8RMB8A|2QEKMZZCP,345TLU8SW,4TD39TCM2,AHC9Z7GR6,BJ5U5TZD9,DQAZVMUY2,EVYLQRBWC,G9NZJDT78,GJMYCKB57,H866XBCDL,K6FZDLGB7,N6JVW7N6A,NUBT7SALG,TLM5W63UG,VLD9EVXLF,XWRS5ZXPK", "ember-one-trades-oak-many-future|moss-one-marks-glass-one-future|moss-one-forges-thorn-one-present|thorn-many-trades-stone-many-past|moon-one-guards-oak-many-future|river-many-carries-frost-many-present|oak-many-hides-seed-many-present|frost-many-guards-wind-many-present|wolf-one-trades-thorn-one-present|cloud-one-guards-dawn-one-present|moon-one-calls-cloud-one-past|ash-one-sees-wind-many-present|moss-many-forges-dawn-one-present|salt-one-opens-river-many-present|iron-many-trades-wolf-one-present|moon-one-forges-wind-one-future|frost-many-hides-ash-one-present|iron-one-carries-glass-one-future|river-many-trades-wolf-one-present|glass-many-guards-ash-one-past|thorn-many-forges-dawn-many-present|wind-one-follows-salt-one-present|frost-one-forges-wind-many-future|oak-one-hides-wind-many-present|ash-one-carries-seed-many-present|stone-one-forges-frost-many-present|copper-one-carries-seed-many-past|river-many-marks-wolf-many-present|river-many-trades-frost-one-past|thorn-many-follows-cloud-many-present|thorn-many-calls-ember-many-future|iron-one-marks-oak-many-future"], "5": ["881|DFBFBFDADHABDADECHBADGABFDGAGABDGABDADHABHBDHACHBFDDFBBFBDADGAGABHBHFBAGABAFDBHBHFAEBFDBHBFDDAGADFBFBFBHFBFBHBHABDHBHABABHAEBHBABGADHADHBABFAFDHBHACGAECFDHADGABBFBFBDAGABHHAEBFBFBH", "SQ79PZLYTBW8Y4ATFRXT78LCY8KKQ6ST4UD3PCBDJLAL7LCGUPMTMT79TXHXUMVFWL994GMWY8D9DZZ74JCZFX5QGE9BX6B5"], "6": ["BJYQQSX8GKQVJ7NG24PTWYKWYUB2PSSAWQDQ7MYQV2WSFRYA72YJF8P9G7DG", "LMTL2JWKYCWKF9VFX2CGS5XJXHGPUEXB77TVR676V3BWKF4LZZ5KUYG838EJEV9E3M2RXZR4NS59ZSB3YHFDME|42:3,266:2|6:6,K:5,R:4,U:7"], "7": ["ZUV7B3DHZ3DSTFFOIPDFADDP7OD7ZSVMTTV77MEF7QPBVLAM", "149|A(A(C(1),A(C(3),A(2))),A(C(3),A(C(1),A(C(3),A(C(D(0),D(0)),A(C(D(0),D(0)),A(C(D(D(0),B(B(B(B(B(C(2),D(0)),C(D(D(0),B(3)),D(0))),C(D(0),D(0))),A(2)),C(1))),D(0)),A(2))))))))"], "8": ["LNDLPIV72C5QHRJPJO3EYB5YZBI54MNM5HUTRVY4YLFFDZKI", "MYHCNELZ:2,76VB25WV:0,5PBGS24F:0,PZ8N48V4:3,NEVWV6B4:1,599A4R6F:3,B3NKQQJE:0,M8E8UAVA:2,N7WCG7YW:1,U7SA2U5P:0,Q5PEE6PX:1,RAELYXHZ:3,TJ2HGGZG:0,6BUQVBEG:0,RJKMEL2B:2,S52HE7GV:1,CVBHNZH4:2,8VP58SYM:1,LDAMH7CN:2,QRJREXRZ:3,B6AL9MB7:0,XMSTBEKY:0,W56PM8PB:2,KCNEX4DY:2,5XA8KXHK:3,7CVG87R5:3,CNTLW6A8:1,9G5QPG8T:3,E7DHVYFQ:3,3GKP2VME:3,BB9VTK6T:1,YK4CDSVY:1,S8TCFF2N:1,69J4F322:3,F96TEUU8:2,UQX3SE38:0,4HGSQ36K:3,NN7JRKHU:3,HHL4JQ56:1,86B5Y3BA:3,FRXJ6VNW:1,48YQGD95:0,FRWWFH2S:3,45R6SMGS:2,UYUZV9YT:3,FB29EM6W:3,WNK3CNLP:2,8J3YHQ7L:1,USLUNG22:1"], "9": ["N00>N06>N08>N14>N15>N19>N24>N31>N32>N37>N43>N48|E153|174|54", "4AGP8TW:NXQP9CH,4DFZFTE:4PFSHFL,6AGUTGA:KHG2VJG,A872KN8:UQEEHPZ,ADBGRDV:UZX8XEF,BDV42TS:UCGNPK5,BR9QB47:8YUSAJ3,C2273W6:FXNMYJL,CXWUBHF:VBXGX7R,FCEXXK6:Q9572QQ,FZ3NRLT:WPH4NLU,GZVJSC2:KTZBFU3,HY6MDDD:CHYTN5A,NL8BHNS:H4TBRW2,PGBY83E:WWUHBQN,RQ7WGBE:EKYRG6B,RSQQEGD:RNA74YK,TGJA4V8:EV8DSQL,WRPGBY3:TJ6L48K,XGJLPXP:NJ7D2QT,ZF2AWB8:RDVKX8E,ZYZB4A4:V8WKXTE,ZZ8MSGS:VLBPSH6"], "10": ["1488|0,2,7,1,8,4,6,5,3", "RTLUU3,CRKJ2L,98JUYE,R8PPJX,3PTCTR,NJMPDG,NLFR7X,V732FN,YU945W,WR4M5U"], "11": ["cfc98,24412,552e6,02c35,41f6c,ebba7,aa82a,739df,c3bc6,0ae19,51e7e,a8089,cc452,7aa56,661e7,1f66b,3bee8,4c2cb,7afb3,3b589,151cd,36520,64064,14f5c,e968e,c659e,88711,84147,876fc,dceed,22561,01125,84d51,c8093,92ff8,e9ae6,d9876,42215,6fddf,4baae,f49d7,585b2,39c98,c48e1,ac295,7d60b,45378", "0,10,6,8,7,5,9,4,3,2,1|6594"], "12": ["0,1,2,7,10,13,15,18,19,23,24,26,27,28,32", "LLPNY53F2LKT6D5KIPI34UBFMZTJ62RLH2O4WEC5GLMMXNF4"], "13": ["46087,30952,64469,20477,2321,55993,46507,42759,41464,49894,34003,3391", "1987040792562"], "14": ["CKNCKH25NUSBXM7TTBKU5RQ4USUDXB7QH22KTX4JRT5C6648ZZWE4HN4FPPQWMFDRTJFF34UUFSSZ9PHAZUPDLVSVHSMVSL9PKCW4PKDKCNSLP2DUKKBH852GQK9LY243CXXT4KFYKHH|vuw,zff,bna,mu,rd,tcna,gvy,njyw,kgd,zch,me,mb,xjd,ah,qj,vzty,amy,xn,ej,xgdx,nrmd,kekd,pr,tqaj,br,eda,agj,qyg,zmp,zst,gy,pzx", "BUBZYE5WQKD7NVHAKSZFREUTUPOEHJO36EMRWSXPS6GUFEAN"], "15": ["73,47,12,83,3,121,107,62,114,152,220,214,188,69,24,140,108,45,8,70,237,148", "17636066485949431089821615341388"], "16": ["15:L08,L27;28:L13,L23;31:L20,L28;35:L10,L21;42:L04,L08,L27;45:L04,L08,L16,L27;54:L05,L29;57:L06,L18;69:L14,L19;72:L14,L19,L24;77:L01,L14,L19,L24;91:L13,L22,L23;102:L06,L17,L18;117:L00,L12;131:L09,L30;147:L00,L02,L12;160:L01,L14,L19,L24,L25;176:L01,L14,L19,L20,L24,L25,L28;188:L03,L10,L21;194:L00,L01,L02,L12,L14,L19,L20,L24,L25,L28;200:L00,L01,L02,L09,L12,L14,L19,L20,L24,L25,L28,L30;207:L03,L10,L11,L21;215:L07,L31;222:L03,L10,L11,L21,L26;233:L04,L05,L08,L16,L27,L29;240:L07,L13,L22,L23,L31;254:L06,L07,L13,L17,L18,L22,L23,L31;270:L00,L01,L02,L06,L07,L09,L12,L13,L14,L17,L18,L19,L20,L22,L23,L24,L25,L28,L30,L31;277:L00,L01,L02,L04,L05,L06,L07,L08,L09,L12,L13,L14,L16,L17,L18,L19,L20,L22,L23,L24,L25,L27,L28,L29,L30,L31;291:L00,L01,L02,L04,L05,L06,L07,L08,L09,L12,L13,L14,L15,L16,L17,L18,L19,L20,L22,L23,L24,L25,L27,L28,L29,L30,L31;294:L00,L01,L02,L03,L04,L05,L06,L07,L08,L09,L10,L11,L12,L13,L14,L15,L16,L17,L18,L19,L20,L21,L22,L23,L24,L25,L26,L27,L28,L29,L30,L31", "1520|B03,B07,B08,B10,B14,B15,B18,B20,B22"], "17": ["KSR8XUR6G2PP4HFKP4UJJ7K5UHFDLTZ8", "M00,M02,M09,M10,M13,M14,M16,M18,M20,M22,M24,M27,M28,M29,M31,M32,M35"], "18": ["010101010111110000110010010011111000110111101001001111101100101110100100001110101110000000000110001011101110101101001011001101111101111011011010010101011000111110011100011110100100010101001101001011000101000100101010101010101101010111101000000100101110100010111011010110111101001101110100000110011100001101100000011110000110101001011110101110011001111010011100111110110111110010101011011101101001000000110111101010101001101011100010100101110110010000010111001101110110011101011110011011110100101110111101110010011011001111101100001110101101100110001010011001100100010011101110", "2SK4NZ2WFHANPBWJ4F9JX9FC86LW22NVXNC94TKC29Z5L7527EBXTQTXRCVZBVD9SUELFAJPXBEUDVQVFN3C988X37BTBBDY3K5WYKDNTM3RJSQ55AF2QYUQ|5,2,4,1,0,3,6|0111000"], "19": ["GGACCAAAATTTATCGCAAGCCTCTTAGTTGTTAACATTCCGTTAGGTGCAATCTAATGTACAATTCGTACCTCTGGCTAGTTTCGGGCGGATAGTCATATACTGCACCGTGAAAATTACGCGCCCTAGCGCGATATACATATGAGCGTCACAGATGCTTTAGAGATGGGACCCATGAGGTAGCTAGTTTCGGGCGGATAGTCATATACTGCCGCAACCTGGGAATCCACAGACATAATTATCTTGATGCTTCGCATGATGGATATTGTCCTTGCTCTTCCGTTGGCCGCTAGTTTCGGGCGGATAGTCATATACTGCAGAGAGAGAGTTGTTGACTGTATCTGCGATCTAGAGAATTCCTATACCATAAGAACGTCTTTGTGCCAATCCGATTGCTAGTTTCGGGCGGATAGTCATATACTGCCCCCGTAAGAAGCGCTCAAAGAATACCGTACGGGCGTCTTGCCTGGTTCACTTAGTAGGCTTTTCCACTTGCGATGGCTAGTTTCGGGCGGATAGTCATATACTGCGTAGAGCGGTGACATTTATTCGTTCTCAATGTAACACTAACGGCGTGAATCTATGATAGTGGCGCGGTCATACGCGGCTAGTTTCGGGCGGATAGTCATATACTGCCTAACTGCCTATGCTGGTGAACCTTCCCAGCTTCTGCTCCACGGTTCTTGGACGAACACCACCCGGGTGCCGTGCGGCTAGTTTCGGGCGGATAGTCATATACTGC", "1000111110101001001111010011110111110011011110011100110111010010001011010111001011111110110010010011111000000111010110011111000001111100001100001111001000011110010110110"], "20": ["26|0,0,1,0,1,2,3,3,1,4,2,3,4,2,4", "BDCDCACAADCBBCBAAABADADCDBDACCDBABCDDBDCBDBBACCCAAABDACADDDDACDBABCCCCCDCAADDACBCCCCAABACBADDDCABAAABABDDCDDBADDDBDBDAABDBCAADDBDADCDAACCDABBCCDCBCBCADCACBBBABDBADBADBBABAADBABCBAAADCCABACBCCBDDBBCDAADBCDBBABCCCACCBCBCCD|1a4130c5e47f5f3507bdcf5f6c86de87ee9a4dc15d96735b2c817d6c5a77f2e3"], "21": ["5,13,-27,21,-16,-20,23,-20,-6|0,1,6,5,7,3,2,4|3,52|A000,A002,A003,A005,A008,A014,A017,A018,A019,A021,A022,A023,A024,A027,A029,A030,A034,A037,A040,A041,A042,A043,A044,A045,A047,B000,B001,B007,B015,B020,B023,B025,B026,B029,B031,B033,B035,B042,B045,B050,B051,B052,B059,B062,B064,B068,B070,B073,B075,B081,B082,B083,B085,B090,B091,B092,B094,B095,B097,B102,B104,B108", "LMUGCNQG4FFT,LMAK7C3BRTM7,7SMQW3LATRF9,MYSPPKQKDKSU,EHHAJA5EUJ3A,UE8YJUSUN6U3,BSGYEQNVLRKY,Q2QBDVVGNJ5C,L6GCP9WHRNYT,9MS5T24M36B5,MQQ65RCMPRSB,C9LXGUEPAKEU,WL742AYB9V2P,CGGLX828AYYH,GN6YWJUPR7U2,FJZ84SZT4QBY,43ATCK3Q7F5B,DY7LGMD6ZSSE,NNYCREJ8WUK8,HWM8W6C2PD5F,JQNQVJLPDGBB,UVA2F834G35H,HZYYYZEES7ZE,L4MFTZGEP8J3,HB6PWLRMRSW3,FJ6APHP4C75P,YYBXN6YY4VFE,KVJB6N5ZN39F,WG9MB5PZ3SBQ,HV4CDEPLTYX2,43PPD6A2K6G8,6Y8H7ZQ92K6W,DT3CLNEPNMGP,SU75E2YBXU2S,NBUQLMPZZLNB,SQBQYNUEECFR,DZ8Z58Z7K32L,LM44U3TLZP2H,3AZFPP2XC5VR,LFMLK975R7BP,TR66B7CNU7T5,DAFBKXAL4E6L|b3d791269de994aa81bcbc7e64ac94892355e79cd3f21054caf42180289456ac"], "22": ["0,3|-10,-10,-8,6,6,11,-5,3|I00,I02,I03,I09,I14,I18,I19,I20,I23,I27,I35,I38,I41,I43", "VYNLE,FBCA7,6THCG,346TE,TYZBS,A7JRC,7QHS7,PCHX3,LFPN4,3PZ7U,VKA5A,LQMWM,FDRVS,BM465,E96HK,GJQ2B,53X57,VXN4X,6WMNS,6RT7L,45E3S,Y422V,APNMJ,8TRGM"], "23": ["65543,40493,62948|25193,17458,34521,25888,38634,44035,11154,55651,64734|52769,21459,56067,58584,37894,35301,22016,31904,34721|9659,13425,18772,26659,36140,45683,54291,59502", "JWNHRAG5NJHSBZ37GQO5PEEVQDPLQBPBJ6MZD3FDIGUFHFPC"], "24": ["RDJQ7PC2PNRAHZASVODARHVNBYKHAS6FVDCIHUDMYOAKVEKV", "EHLMXRG7,BFUTVN76,X6CUPDZ3,G7TMSNT9,R2777N26,ADSNU3WV,8KUFZXGX,YW3PVLVD,XTEGZJKE,JSDM2P6F,LJTM4BRU,927XXTKF,GF3PZ5JK,YJV2SV58,W5LG5796,QG3V6UKU,WKFEUBE9,TV3T4QXD,6RGFENNV,J5H44GFD,FVCBEFVD,WPSSTEAT,TTC9U953,ZWFYNSZR"], "25": ["7,1", "302301300313002322110230130302223132|H14,H40,H45,H47,H52,H56,H59"], "26": ["127|IMMMMMDIMMMMDMMMMMMMMIIMMMMMDMMMMMMDIMMMDMMMMMMMMMMMMMMMMMMIMMMMMMMMMMMMDMMMDMMMMIMIMMMIMDMMMMMMMMMMMMM", "NOWGJ5PU6JDY46MYDZ7CAC3PCCAP2I5UF42MJMFEYJXQKEOX"], "27": ["9WTG4DJKE4ZMADL3VZFKZGGUFKK98ABPKHJJJU3A6J3S22QW49TLMZQ9SE9NQTWJMFE5S9939KB5YWWP|6e6a6f03eeeaef836c686d01ece8ed814e8a4fe3ce0acf634c884de1cc08cd617e5a511dfedad19d7c58531ffcd8d39f5eba71fdde3af17d5cb873ffdc38f37f6662e78be6e2670b6460e589e4e065094682c76bc60247eb4480c569c40045e97652d995f6d259157450db97f4d05b1756b2f975d63279f554b0fb77d4307bf72e2a2f43aeaaafc32c282d41aca8adc18e4a8f230eca0fa38c488d210cc80da13e1a115dbe9a91dd3c18135fbc9893df9e7ab13d1efa31bd9c78b33f1cf833bfa6a2274b2622a7cba4a025492420a5c906c2872b864207ab04c08529844005a9b6921955361299d5b4901b5734109bd716f2b935967239b514f0bb3794703bb7", "610502522,749458948,891644845,575770844,376170163"], "28": ["942|303200111311230222002", "TT9GGP2DN6JRRENWPK7EQJHQASM4RL9LPRAAFNGUZL7YFRWK6V2HST356TGPSK2LGJKK8ZC3KEY44HVW6LF9ZL2YAQKTBRMBFFPT5PRKUZPKGA86STXNMMDGYX27GNVEXJDECGBL4JV496YW33ZJAZ74JCFKB3E7DUV48JVXRJ53VUXWD3A2VSN4T6HNSLFQZTK2GT6VGDNF925WUCWTAQT3LHN9N2PNF688NLW86RBPQMCHKGH565K4BZLBBA7ZUMSFHX3HG6CRUKEJD8UW6N3JYWHBRERY96KCWXDAXQTVP6AGXVCULN42FHTWC2JPVQYFVXLW7BCBAH2DKTAFQEBSSLHRTTL9AYDB4NWY3FM95WMM2BSFQZYEZ7ECPUP8ZYC732YTQJB6DL5WKR6LRN5KHWTHPGKCP4KCTXL7AAEEKE5KH2WXN3UXMQ4MSZRHJYECBDF2K6TYYRPC6LFSWVGD5RWKWAHJWYFKVK6HVKBF7N8B7YDLBPVWU7YU4G4J5PBN9LMB6CJFBGVZ4GV6FYN9FMHBL7HZL95AE6M2SGLZSNG9D7NXCNNPV9L49SMX5Z28F962KJQQNRGKY3QS88C9YXP4JRYVN69FTAGZWWMCCKRYZ6TEPXR5TTZMME7DYBT7D76L4PAMQ72WREYAZB55V6UTHAL8HMEZLCWHFACDKVW45KD37B9TNAW6CZC75AUSSXMNRT2FKVPP2EXSERB6G4GZPNQKGKG7999LCMQZZNN5GVAVLQRBNNHNN8SP8V82YTRPAU79E5J8T5JD5JCZKXJWBJ5EA7CEE38Y52P5N9PTEXDWSELKQQ5MV8DR3G297SB74SLPE9F7J4VRDKZG4YHUKJ5HMH6Y3TWSE2DA9Z4NAZWW7V3J2ZRE78G8TP3PM54BW9LGEV42CXRWLYUPNDAZCP3WDCVND7FT48RAXH"], "29": ["728,258,-67|01T02,01T07,01T11,03T02,03T07,03T11,12T02,12T07,12T11,14T02,14T07,14T11,23T02,23T07,23T11,34T02,34T07,34T11|S01,S02,S05,S07,S08,S10,S13,S14,S17,S18,S19,S20,S23,S24,S26,S28,S30,S31", "V00>V01,V00>V12,V00>V21,V00>V24,V01>V02,V01>V13,V01>V15,V01>V16,V01>V19,V02>V03,V02>V14,V02>V24,V03>V04,V03>V08,V03>V12,V03>V22,V04>V05,V04>V20,V04>V22,V04>V23,V05>V06,V05>V24,V06>V07,V06>V13,V06>V24,V07>V08,V08>V09,V08>V17,V09>V10,V09>V14,V10>V11,V10>V14,V10>V16,V10>V22,V11>V12,V11>V14,V11>V20,V12>V13,V13>V14,V14>V15,V15>V16,V15>V22,V16>V17,V16>V18,V17>V18,V17>V24,V18>V19,V18>V23,V19>V20,V19>V23,V20>V21,V20>V22,V21>V22,V22>V23,V23>V24|20,13,17,4,18,2,14,24,16,0,21,22,9,8,12,15,19,10,7,6,23,3,5,11,1"], "30": ["FG6RWXLYEAS9PAW4Q9DFLZVYNS8WUHT6", "9UHX8SUF3KAAGBTAD2TMVBVQ7SL5C5VA"], "31": ["989,-117|AT02,AT06,AT11,AT13,BT02,BT06,BT11,BT13,CT02,CT06,CT11,CT13|R00,R02,R03,R05,R06,R07,R09,R10,R11,R12,R13,R14,R16,R17,R18,R19,R20,R23,R24,R25,R28,R30,R31,R32,R34,R35,R36,R37,R39,R40,R41,R44,R45,R46,R47,R48,R49,R51,R52,R53,R55,R56,R57,R60,R63,R64,R65", "N3SULMT8MD5RTCY6386U576EPNKUPT2R5QYFLJ9EUBSK4UEVM2A42Z4B54RH5RMHZT7L3R686LYVE3W6F3BFYVUEZMMYMMTLWVL46W38MVSREABAQA8KQPVGKVKJ8FDKQTQF2QU2FWG3TDHFSLCD9V5X7T7RT57C5SCGKEACAG4MF9K65HSZ63Z4LGP35UUECEH3JSDSK9UTFSWLPUDJNK372Q8TFJSGBJECNQXJHXJ2869BT75Y6XRN2JKAXFKA2EUT8RMH24EGKLXKJ88CYQ94SNH4V6VVW4MGTJ6VWTYYN2EGCLD78RE7VGBVQBLC7QK9ENMTPSPAWJ9FEESXPG7L8A9QH37WAFYTJFXXSRJ8K7UTR7WP2LV2Z64GE9A2S5LSFZNHS83S9RLR3573F2HKLTQXMC2BMA4BYFPED46DD48EFWCV9ZLUHERCQ7ZG68ZJ47EEF4N24U6RG9MBQGQ22UKA2XLPCLA2UPQKUYZTSZKZUVBAMQKF8NVYBFZHZNHGJMZXS88MVWZGMUQNUK3ABYQSSPFB7R6XDC9DL74Q7C58Q2EY5J5KV4BNLDTEZ46UXDSSPLZQ56YSAVJPXFEX7278HMEJK8J83B8H2H3AEY6H6EFLTP4U2B5TM67DQ3M8AZVY7MDEXXRZZ9EPLYFFDBSKNC4B5GZPKV9XDGL2J97WBL52FBFGT8W5GHLEDHGHUH5VNLBFYSSLANFXUBT379MBGSBRYNGGBMV2BVSB4HN5PEE6593A3EYEKYYZHBWBZUJ2G7VMLTJHFRZED8KY8PY6FKJNJS65KZSAPCCD86CAQYFQUFKUAYVD3DMDKH9888RR8CFKBZN9MWWY5QM7E2LDKL58KGCH8PWK8HTU63FQ5JE8M6SKC4J7GRT4T555WDPK6K29VXYHN22EBF99QLMLY7N9652ZM8QV6WZ7V3XYYPMKLQGX26SLNFE28B4GJ3RY65WDMVM3VQ88CR2EDY8DSCRSQSPGSULSNJ45WUVLH44Y4CDAVXAXXG8XX6Y6HM7M65A9VU7ZFTKZSW6YNGZ4P8R9"], "32": ["422|0,8,9,13,5,12,6,4,1,3,11,7,2,10,14", "42056,28893,39676,73382,40164,25500,14391,48578,9326"], "33": ["525918358771622159716026609060564936914572166|C04,C07,C08,C12,C23", "2YXCXHB8H,TY6KN89GT,W74YYTPBH,YW5C7GRCF,9AFG6HRLL,SUB2TQEUN,NDXDM5QXN,DXSHN5X6A,8364EUVHN,UHS7JDY3G,9QJG3GVKB,G76957AFW,TD5PMHLBW,PMUWYJMB8,3BRTHP9H7,HWZJATQSS,TRPYXXWE6,5276UVGZP,DELXBZW9Y,89KDHC5GA,T4TDAX94E,QZAT8ZKSZ,DE5EQJF4E,GKPKAMXTX,H7PT79KEF,DYLGSPV5G,4T4EW4QLP,XD378TXD9,2Y72GAMLQ,S9JA66KSZ,7JAWNESRF,QL7BECATS,VYKF7UNR9,DYRG2R76H,AM98C3BV6,99S6GA495,3WQ6GB3GB,WDYKNJ28J,82VDNYSBV,Q5E6WHPYE,2ULSVKJER,9ZX7XFXU9,G4E9KJF4J,9WE6FMLUM,N5VX2FNX8,YA6UCLAJL,AWJNZ9FA9,TWVPHF55V,XUZEU6W8E,8QAJQS3EH,E6STD54ZC,QLCV3RQDE,4N3UMA59Z,LAUENCEGF,CGJTLTZNY,BREAURHPS,XVGXZT8DU,6N4WAKV6P,MNJQEZ639,FWLHADDHG,4RH729ZZQ,HW8WNDZZS,B3YMHBAPQ,H522X3CM2,6ATG53BQH,6DCG6UF84,ARYBQGUK7,H59T42659,S2MU4UTD4,UNGJ4NAQE,Q32YHTEPJ,BXXF6HSUY,LETW82YGP,PQMXHAVQV,GJYUE5ZJE,GEZFKXT5S,KM7TRLWEB,BZUAE25SD,TYZ738JZG,YKN6ZUETG,HWDZD39UQ,4U9BKR2HR,J6N2K8LT6,EPESYURBW,S2553VSLV,J3WQ8QWH5,ZAMVCQJRD,AVQ7FN3XR,AD9DED4DE,W3XRRCY8M,X75FU27JW,BVQXUDXFZ,K3UMR8QNK,5P7GAFQ48,NJKFS999Y,FSSWNZXZR,65EJ4K35B,FH9HAE7LZ,9MKGUJ3LH,JLMTHCYMN|D00:5,250,7;D01:3,-413,8;D02:3,534,9;D03:4,63,9;D04:4,588,6;D05:5,182,8;D06:4,152,6"], "34": ["B3ZETVZFH939M2G77GW8ARPCB88ZD2522JLUTUF8ZKU3896HZUYQY4DXDJMHATSPMMGFL5RLWNVJC2LT2DCRU2TXAYJMURKHS45MNYSKFQJ4ZVR6BQU86ARFCSF3CSKQ3ZSZZCTAYM5XQW22ZRZUUKEKHT5EVW2RCBTDFJBB9ASLNR5M67YFZR8UGPUERL3XL4LE7ZW84NN4F4WBJMCADY7U6L68GKZT9EQZET2FDM9FZ8HEV3Q4MXKZY4Y4T4TKFS87SPLD9JSRA87H5LAK", "C00:J00>J04|C01:J10>J13|C02:J05>J11|C03:J03>J12|C04:J08>J09|C05:J01>J07|C06:J06>J02|12067"], "35": ["JWMKVABCV32KKEQQJ3OFD6X3GC3RJPTHJGTQIOEPTV5QBWGELUC33KXDG56EFYUDF6546KLWOGPFTC|K01,K05,K10,K11,K15,K18,K30,K31,K33", "4,3,2,20,19,9,42,9,39,15,22,3,36,21,11,20,18,19,14,41,12,0,29"], "36": ["237,234,10,32,85,253,217,141,31,39,111,244,242,126,197,26,45,48,74,3,206,152,245,250,238,154,157,165,133,143,170,20,3,178,11,54,92,87,141,204,218,120,170,127,66,248,85,135,129,33,134,204,212,251,53|E0007,E0011,E0020,E0026,E0034,E0036,E0040,E0063,E0064,E0084,E0088,E0092,E0097,E0103,E0105,E0108,E0118,E0126,E0131,E0135,E0139,E0140,E0141,E0161,E0163,E0169,E0171,E0189,E0192,E0201,E0210,E0213,E0217,E0218,E0222,E0224,E0231,E0239,E0240,E0243,E0245,E0262,E0277,E0291,E0294,E0296,E0302,E0303,E0312,E0316,E0319,E0330,E0335,E0336,E0346,E0353,E0372,E0375,E0376,E0380,E0381,E0385,E0387,E0389,E0390,E0391,E0400,E0403,E0409,E0416,E0419,E0428,E0430,E0431,E0436,E0451,E0452,E0457,E0459,E0461,E0477,E0487,E0488,E0495,E0497,E0499,E0501,E0506,E0508,E0521,E0525,E0527,E0528,E0532,E0534,E0542,E0553,E0554,E0556,E0581,E0582,E0585,E0588,E0591,E0595,E0596,E0599,E0600,E0606,E0620,E0624,E0632,E0633,E0647,E0648,E0651,E0654,E0667,E0671,E0673,E0675,E0678,E0685,E0687,E0704,E0708,E0709,E0712,E0721,E0722,E0731,E0738,E0753,E0757,E0758,E0771,E0777,E0778,E0785,E0791,E0798,E0804,E0812,E0817,E0821,E0828,E0836,E0840,E0855,E0858,E0860,E0862,E0867,E0875,E0876,E0877,E0899,E0909,E0911,E0913,E0914,E0917,E0928,E0929,E0933,E0938,E0943,E0945,E0967,E0972,E0977,E0978,E0982,E0986,E0987,E0988,E1008,E1020,E1029,E1032,E1038,E1043,E1044,E1048,E1051,E1055,E1057,E1069,E1071,E1077,E1087,E1089,E1101,E1103,E1105,E1109,E1120,E1126,E1129,E1136,E1143,E1145,E1148,E1154,E1160,E1165,E1169,E1178,E1181,E1182,E1184,E1185,E1190,E1191,E1195,E1211,E1216,E1218,E1229,E1236,E1241,E1246,E1249,E1253,E1263,E1269,E1280,E1281,E1282,E1284,E1295,E1296,E1303,E1315,E1319,E1326,E1345,E1348,E1361,E1380,E1382,E1384,E1393,E1395,E1397,E1401,E1409,E1411,E1416,E1422,E1430,E1436,E1452,E1456,E1458,E1460,E1472,E1478,E1481,E1484", "R00:0,1,2,1,1,1,257,-1076,1078;R01:0,2,1,-1,1,-1,-648,-274,1899;R02:0,1,2,1,-1,1,775,-136,-383;R03:1,2,0,1,1,1,-231,659,1904;R04:2,1,0,-1,1,1,-459,1107,-1290"], "37": ["3BTLS:1.3|524NZ:8.2,7.3,8.3,7.4,8.4|7RWJ7:0.1,1.1,0.2,1.2,2.2|855RJ:6.5,5.6,6.6,5.7,5.8|A4KZP:3.1|B84YS:6.1,6.2,7.2|BTE92:2.5,0.6,1.6,2.6|DS2SA:8.8|E3QUX:7.5|ECCZQ:0.0,1.0,2.0|LYJFV:4.4,3.5,4.5,4.6|MPPU8:3.0,4.0,5.0,6.0,4.1,5.1|PLLWY:8.5,7.6,8.6,7.7,8.7,7.8|QYKCP:7.0,7.1|R67TL:4.2,3.3,4.3,1.4,2.4,3.4|RQNG6:3.6,3.7,4.7,4.8|T8FJQ:6.7|YL7A7:0.3,0.4,0.5,1.5|YYN46:5.2,5.3,6.3,5.4,6.4,5.5|YZJCM:0.7,1.7,2.7,0.8,1.8,2.8", "G00:7,1,6;G01:3,1,1;G02:9,5,7;G03:4,0,2;G04:3,0,1;G05:5,0,3;G06:4,1,3;G07:4,0,1;G08:9,2,4|N00>N05>N10>N11>N18>N19>N24>N29>N35|Q089|138|32"], "38": ["AC008:95687,AC011:95959,AC022:64478,AC042:-85589,AC057:-25816,AC070:-31138,AC088:47270,AC089:58035,AC103:20416,AC104:-62692,AC109:-22702", "QBXN56N6,3D5VD8X8,D47CVDKT,RXW34PKY,THUFTBSJ,DNCQJJ6N,WSUU32EY,ET3WWW9A,ME54XADU,5U85PB7G,7T9JP34B,5YZ3WPHC,5DK87LRK,6MSLBC9P,LMHTKJEQ,M2355A34,GJZX7B9S,WQEEGJJ9,ERVE9SY3,7H2NTR7E,BS3BZ5JH,SHSAXNR9,MCPX3XXB,KZJ4H77E"], "39": ["G00:8,0,2;G01:4,3,2;G02:5,0,3;G03:3,2,1;G04:7,2,2;G05:5,4,2;G06:7,4,2;G07:5,3,2;G08:8,4,5|N00>N07>N09>N11>N12>N19>N24>N29>N35|Q120|187|38", "QHNPN,9QBCY,TXW2Q,WS52B,U2CPJ,QRJHQ,HTYT5,JHLF9,8956R,MUSSQ,RAWL9,VWMYM,2YYC6,QPZE6,3D2X5,LGMJC,S7RD3,F9DSJ,Y64H9,6ZM8M,KRT5L,G7TMC,2NKN5,L3BNE"], "40": ["3NS2K7NASMGPTMVXMFE3DBA3METXI3O5F7NYKXY2KEG46356", "GGGGAGGCTAGATGAGTGCGGCGCCGCTCCTTTCTACGAGGAGCGGGACCTAATAAGACCATTCTGAGCGCCGCCGAAGGGTACAAACGTATGCTGCTCATGACGGCGCCTTCGTACGATAGCGGCACATTTAATGGAGCCGATAGCTTGCGTGTTGAGCAATCAAGATTTACGTTGCTGACAAGGGTACAAACGTATGCTGCTCATGACGGAGGCCCTGTCTCTAGGCTGTTGGACGTGACGTATCAACATCGGATGCATCTCCGCGTAGCTGTCGTTCGACCCACGAAGGGTACAAACGTATGCTGCTCATGACGGATTGATATATAACCGTTTTGGCGCTCTATGATTCGCTACAGGTAAATGTCCCGATAGAATATCGAATGTGGTTTTCAAGGGTACAAACGTATGCTGCTCATGACGGCGACTTAGGGTCGTAAATCAGAACGATAAAGGGCTTCTGTTGACCTCCCGCGCGAGGCGCAAAGACGCAGTGGTGTAAGGGTACAAACGTATGCTGCTCATGACGGCTTACCTGATAGGCGCAGCGGGGAGTCCGTCCACATAGTTTTACAAACGCTGATGTCTACTGATACAGTCATGTAAAAGGGTACAAACGTATGCTGCTCATGACGGGGACTTTCGATACCCTCTGTTGAAAGAACAGCGTCGGGAACTATATTTGAAGCTCGGGTTGTAAGTATATCTATTGAAGGGTACAAACGTATGCTGCTCATGACGG"], "41": ["M00,M01,M03,M05,M06,M09,M11,M13,M17,M20,M23,M24,M30,M32,M33,M34,M35", "72BIYL46G3W2FJ3F7RX3NGRBFWE7RBDA4P274F5GSWGWQI5P"], "42": ["26|0,0,1,2,1,3,3,2,3,4,0,1,2,4,4", "333032323032323113211121312233321033|H01,H02,H12,H23,H41,H47,H53"], "43": ["L2YAAZ68VX668WXLN4P7CEUKAMKN7HP88K3KE6FMULV7XUXVZGENHDC2VAAJ7VZBAYYWLQN35HUHFNMYBEYK7SC8QG5FSVYS", "-740,-844,9,3,-3,2|-740,-844;-722,-829;-740,-781;-830,-676;-1082,-445;-1550,-61;-2831,919;-4547,2180;-7967,4631;-12206,7619;-17735,11476"], "44": ["S7UG4CNEC63CUX5SLLZWMNK3RD3N9AGCA99W8YE8J3MMSHQ9TLXHNCZLYW5ZGR64RZ6D4998SWHK9R3V3ANXDB4L6D7NWPW67QY4PKBZSLJ2JQUTEAXVP7V8VP3DBPPRFCF3YQZDBTEJ3XWR7EBYTQP4V522VFH5892UN3FEE9B7SVLKUAYYYNJK9QXVBHBQ6MEWBNV68EG28UMX6WSS93DMYSCYUW6YU9S49SNGK4VNV2MBBXZNP7SRPU54A6H9UUZR7QFZRLHR8WJV7JTAJCEV3DNCK5B4NP48ZRJSJSV4UZQGQPXBBFUQVFES7M6RL75HKL6PQ3AALBG4CSFSKSVVACY49BZSRJS7C52WD6U7E974QWTEXF3QEUB6MQ5HMUWDJXY8TR4C4U5MX353ACZTXQFDEG8QUUHNN2FBPFBP8GPSRDZ4GRAJ3KN4WVHUSHC5YZXC6PKFCSN5PY47BAT8YZCVLMLZ2ML8XE8J59HA7A3JV9VPLUUT7PNNEB4EPAHDPLVKCJLNACWV6JE7674ZW59TA8LH8KBBA758MRRPF7BU6YZ7HATGQBB75GCY8NQJYQWVMYMG7XYEZBEUT2Z24HCD2VTBKZ44LPVA2KMWEY2MD8UVX9ML56QPDRRCRS6EH4RE8H5V3ZW2LMR2W9LPPEZ7MSVYRVDYQREX364JSMMT33DEQ5S22BT7ZARWVGJMZ7M8ZHZPXA7ZE6KZZ7DZWPHJEGGJ4NE8B47T6N6BBZHAL68JRKEHPTFCVQ3TPADSLYQCB8PDR5ND2E2J729SNVBFXBVTPTV45W47EFUUK3ZN875J7326JH693YRBE36KVQYAMQ645YGLTR9X97DPKJMZCMAY3BD7S7KFY3UDDTBURFMB6E38NWT49F5QHV838UXR22WRGL29A3WHNKCE76FBN4U29L8AZ3HCQEK3FL9TDBDJ5552XMD2GZ27P4DMSFYKXT9TANRPKG5X9M4KBLZSKGY39E8GVQWRA35R5MQKTTPKZ4Y4T452ZH2Y6G7FQD7LMKEC2ZGYNWDG8SZA9XD4FADG", "R00:0,1,2,1,1,1,1966,-622,11;R01:2,1,0,-1,-1,-1,34,-402,1733;R02:1,0,2,-1,1,1,1598,1975,446;R03:0,1,2,-1,-1,-1,1892,-896,1156;R04:1,2,0,-1,-1,1,869,-1174,1523"], "45": ["41,42,34,26,19,14,14,17,35,16,1,10,9,10,35,24,31,6,19,39,13,15,9", "XRT6G44RIKP5PAOJJ4JEF4XQLVZT6XLO"], "46": ["-566,1000,18|01T02,01T07,01T11,03T02,03T07,03T11,12T02,12T07,12T11,14T02,14T07,14T11,23T02,23T07,23T11,34T02,34T07,34T11|S00,S04,S07,S09,S11,S12,S13,S14,S15,S17,S18,S21,S24,S25,S26,S30,S31,S34", "1636|B00,B01,B05,B06,B07,B09,B11,B16,B17,B19"], "47": ["TF34NXX5TZFCMVP57MHMPBV3527LYYRFTHYCHM26J9RLN244MBS8XLGVWMDD", "C7HZ6W6DA5B4L6RDLF2S6HJ38ZVJR7JQG4DW7GMVEEVQ48YENU7PCLBYRBUN8XRGPF9UFZJFL26PATZZGAWVJAMKYCHGBGTFH99GRZ8L3XNMCDNCDUEC3UBG|0,2,6,4,3,5,1|1110110"], "48": ["1,7,8,0,3,5,9,6,2,4,10|7517", "RRCNEP96RWYGQGLE6Z737ERHPL3TKZTK"], "49": ["120,133,85,166,26,31,239,105,197,153,47,102,52,114,224,52,184,112,177,91,215,30,8,32,49,252,33,110,223,21,242,88,120,178,31,79,62,38,93,53,69,42,181,194,193,86,85,225,122,252,233,162,190,63,83|E0002,E0005,E0009,E0011,E0018,E0027,E0030,E0037,E0064,E0065,E0069,E0070,E0081,E0083,E0090,E0093,E0099,E0100,E0103,E0126,E0128,E0129,E0144,E0151,E0152,E0158,E0165,E0168,E0172,E0178,E0190,E0197,E0199,E0208,E0217,E0223,E0224,E0230,E0232,E0236,E0246,E0254,E0268,E0285,E0296,E0303,E0308,E0310,E0311,E0318,E0319,E0323,E0326,E0327,E0329,E0340,E0342,E0343,E0350,E0352,E0361,E0377,E0389,E0391,E0395,E0399,E0409,E0417,E0423,E0434,E0438,E0439,E0440,E0445,E0454,E0456,E0458,E0462,E0469,E0472,E0476,E0479,E0484,E0495,E0500,E0501,E0512,E0513,E0515,E0517,E0520,E0524,E0525,E0526,E0527,E0533,E0534,E0535,E0537,E0549,E0557,E0569,E0576,E0578,E0586,E0593,E0599,E0640,E0643,E0654,E0656,E0660,E0661,E0670,E0676,E0678,E0683,E0711,E0714,E0716,E0737,E0740,E0745,E0748,E0750,E0752,E0755,E0760,E0762,E0769,E0784,E0785,E0789,E0800,E0808,E0809,E0827,E0834,E0835,E0840,E0841,E0849,E0873,E0881,E0886,E0889,E0896,E0913,E0916,E0918,E0919,E0927,E0928,E0930,E0934,E0937,E0942,E0946,E0962,E0969,E0979,E0988,E0990,E0991,E0994,E0998,E1014,E1016,E1018,E1019,E1027,E1028,E1032,E1033,E1037,E1039,E1044,E1058,E1061,E1064,E1067,E1070,E1079,E1082,E1088,E1091,E1103,E1109,E1115,E1116,E1120,E1123,E1125,E1132,E1140,E1141,E1145,E1156,E1160,E1162,E1203,E1209,E1212,E1214,E1215,E1217,E1220,E1223,E1225,E1244,E1245,E1263,E1268,E1270,E1272,E1273,E1278,E1282,E1283,E1289,E1294,E1299,E1311,E1315,E1316,E1321,E1328,E1329,E1336,E1338,E1361,E1364,E1369,E1370,E1373,E1384,E1394,E1402,E1408,E1413,E1414,E1416,E1417,E1419,E1420,E1421,E1434,E1437,E1441,E1442,E1443,E1448,E1449,E1451,E1454,E1456,E1460,E1462,E1472,E1482", "735WDVR4:1,5M82ZTXY:2,EZKA8RCE:0,8P5RZHSH:2,8W996VWN:2,XME4939L:2,7QC76H8P:3,AF3LJBY6:3,Q3CQWY9C:0,KBKUYSR4:3,NWMZ27H2:2,BUBGX5Z7:2,QNN2JSSG:1,QTCB9B2U:2,VHQTATYL:1,RFJVD8EW:3,XJMKF2E6:1,56VR97SN:0,3SQ7RMZR:1,GGT92KCV:1,KHC3XGCG:0,N2QUKZYZ:1,B5BZ6F5W:3,6HXYZQTN:1,J6ACFYKZ:1,V5NEQHVJ:1,X9H7JGS6:1,R972VQ9S:1,E9FCG9FT:2,WDJ2BT3D:0,VDD3WRTH:2,NQSKTVCN:3,ZR8G6C2E:1,PRS94NMS:1,MZA8672R:2,APLVCMVE:2,PXHC3BYM:3,BTW4PVUW:1,T7JWWBJP:0,S3URM3S8:2,YQYHQZX8:1,855W5MJB:1,2CADN57L:0,ER356JKL:2,UYNKE5LS:0,UTFUN842:1,L6XTCWNG:2,DVQ448AJ:0,KCEQHPU5:0"], "50": ["de22a,41339,1295a,1284e,ba124,86f19,2c146,d82e3,386c9,40b39,87ade,dce12,9eb26,24c54,74067,ee2b5,7d27a,dc86e,52a60,3e0a5,cad0e,d2baa,16ca5,76cc8,6b0f6,7e24e,0bc58,bebb5,a2405,c823e,da580,6986a,2d78a,b6b3d,d8c78,38e69,8965c,6e0f0,15496,918eb,f0750,5d8e4,b52f9,f54c4,9eb9c,13c62,24f7d", "156|IMDMMMMMMMMMMDIMMMMIMDDMMDMDMMMMMMMMMMMMMMMMMMIMDMMDMMDMMMMMMDDMDIMMMMMMMMMMMMMIMDMMMMMMMMMMMMMMMIMMM"], "51": ["FJ7YTTO3RVT623DJZ7ZCB235SSVJELA4W6N3XAMYTPWAISD2", "000101101111000111001110000000111010000101101011111001010100010000100011111111001111001101000101111000001110011100011000011111010011100011101100001000111101110110000011000000001101110010001000111001101110011010010100101111010011100111101010001111001111111101100100100001101111010110010100111010001000010101100101110101101011011111100110011001000111111110110110111010000100100011111111001100010001011011111100010000001011101011101001011110101000011110100001111101111101101101000110100011001110111100110101010101000101000010100010110001001101111011111111101100101101100110011100"], "52": ["iron-one-carries-thorn-one-past|glass-one-guards-oak-many-past|river-one-sees-oak-many-past|wind-many-marks-cloud-many-present|glass-many-marks-moon-one-present|ember-one-marks-moon-many-future|stone-one-calls-river-many-past|river-many-hides-moss-one-past|thorn-many-opens-cloud-many-past|glass-many-forges-stone-one-present|moss-many-opens-salt-many-past|salt-one-hides-stone-many-future|moon-many-guards-wolf-one-present|ash-many-forges-stone-many-future|stone-one-forges-cloud-one-past|stone-one-trades-seed-one-present|iron-many-carries-ash-one-future|oak-many-carries-thorn-one-present|cloud-many-follows-glass-one-past|stone-one-guards-copper-many-present|frost-many-trades-ash-one-present|iron-many-follows-wind-many-future|iron-one-carries-copper-many-future|iron-one-forges-thorn-one-past|seed-many-guards-cloud-many-present|moon-many-marks-thorn-one-future|wolf-many-carries-stone-many-future|frost-many-forges-wolf-one-future|iron-one-follows-ember-one-past|wolf-many-forges-copper-one-past|ash-one-guards-glass-one-present|salt-one-calls-oak-many-past", "-243,-618|AT02,AT06,AT11,AT13,BT02,BT06,BT11,BT13,CT02,CT06,CT11,CT13|R00,R01,R02,R03,R04,R05,R06,R07,R08,R09,R11,R12,R14,R15,R18,R21,R23,R26,R27,R29,R30,R32,R34,R35,R36,R37,R38,R40,R41,R42,R44,R45,R47,R49,R50,R51,R53,R54,R55,R56,R57,R58,R61,R62,R63,R64,R65"], "53": ["39442,5174,57075,11737,36067,49859,41397,52871,4553,59757,17491,16110", "950|AHBFBHHHBGDDEGFCBDEHHHHHBCAGDEBFCEGEHBGFFGEHHHBFCGFBCGFDEDEHHHCGDEHHBBGFDEGFCAEHHBGHHBGCAHCGFGFBHHCAAEHBGFCAEGFDEHBDDEHBFBGDEHHBFFDEGECAACEGCGFDEGFCHHBFGFGHCAHBFGEHHHHHHBBFDEHCCDEH"], "54": ["1,4|-12,-5,2,11,-8,-15,6,5|I01,I12,I14,I17,I23,I26,I27,I29,I32,I35,I38,I39,I40,I42", "AC002:-51620,AC006:84747,AC022:22805,AC038:112,AC044:83267,AC059:72028,AC063:-14449,AC065:-5190,AC073:16525,AC085:-88065,AC093:78094"], "55": ["X8TGJKK8MXCL2QEPTH7JXHX9LLXLL5LH6KEB6NR4R7QUUREUJ349YAAVQFXMSCN4Z8XR43CDWN83NMJZ5NEQC5NSBVX65LAUZ5QBW5GVGH52DQG72T7A6VW4RK572MA2LY7MCWCN6H9M|ruj,prr,ky,zp,thej,bd,fq,sjyb,jnw,mbx,qcqb,fhkn,sq,fa,ztx,nw,qybp,jgeg,rd,vm,fnt,wa,uxfy,yc,kg,us,ght,zj,gn,mgn,ucxv,tpk", "97|A(D(C(C(D(C(D(C(C(D(C(D(C(0),A(2)),A(2)),A(0)),A(2)),B(3)),A(0)),A(0)),A(1)),A(0)),B(3)),A(0)),D(C(D(C(D(C(D(C(C(B(3),A(0)),B(3)),A(2)),A(1)),A(2)),A(0)),A(0)),A(0)),A(1)))"], "56": ["11:L04,L29;14:L09,L20;19:L09,L20,L24;25:L00,L15;34:L13,L18;44:L01,L25;52:L05,L21;68:L03,L23;82:L10,L14;97:L16,L28;101:L04,L13,L18,L29;108:L00,L02,L15;111:L08,L12;122:L05,L10,L14,L21;125:L00,L02,L15,L16,L28;138:L00,L02,L09,L15,L16,L20,L24,L28;151:L11,L31;163:L07,L11,L31;173:L00,L02,L09,L15,L16,L20,L24,L28,L30;180:L01,L25,L27;188:L00,L02,L07,L09,L11,L15,L16,L20,L24,L28,L30,L31;195:L03,L05,L10,L14,L21,L23;206:L08,L12,L17;218:L00,L01,L02,L07,L09,L11,L15,L16,L20,L24,L25,L27,L28,L30,L31;227:L06,L19;243:L06,L08,L12,L17,L19;252:L06,L08,L12,L17,L19,L22;256:L00,L01,L02,L07,L09,L11,L15,L16,L20,L24,L25,L26,L27,L28,L30,L31;264:L00,L01,L02,L03,L05,L07,L09,L10,L11,L14,L15,L16,L20,L21,L23,L24,L25,L26,L27,L28,L30,L31;274:L00,L01,L02,L03,L04,L05,L07,L09,L10,L11,L13,L14,L15,L16,L18,L20,L21,L23,L24,L25,L26,L27,L28,L29,L30,L31;288:L00,L01,L02,L03,L04,L05,L06,L07,L08,L09,L10,L11,L12,L13,L14,L15,L16,L17,L18,L19,L20,L21,L22,L23,L24,L25,L26,L27,L28,L29,L30,L31", "BJEBTJ2QNT6HAWQ57AXPY3WHUFD5SVL5D3RW3G6FKHYBLFG4"], "57": ["C00:J03>J09|C01:J00>J08|C02:J06>J07|C03:J04>J12|C04:J01>J05|C05:J10>J13|C06:J02>J11|9507", "KMRNTLULBNCAC8K4TDPAFMDMGQDC56UT"], "58": ["PC2BL3XS95V2A5LP84ZZCS3WAZ3L6BMA", "520|0,1,4,11,6,13,5,7,12,2,3,8,9,10,14"], "59": ["V00>V01,V00>V13,V00>V19,V00>V24,V01>V02,V01>V08,V01>V09,V01>V22,V02>V03,V02>V06,V02>V11,V02>V14,V02>V20,V02>V21,V02>V22,V03>V04,V03>V16,V03>V18,V03>V23,V03>V24,V04>V05,V04>V07,V04>V23,V05>V06,V05>V12,V05>V20,V06>V07,V06>V11,V06>V14,V06>V16,V06>V21,V06>V24,V07>V08,V07>V19,V08>V09,V08>V12,V09>V10,V09>V12,V09>V19,V10>V11,V10>V19,V11>V12,V11>V23,V12>V13,V12>V20,V13>V14,V13>V17,V13>V23,V14>V15,V14>V21,V15>V16,V15>V17,V16>V17,V16>V20,V17>V18,V18>V19,V18>V20,V19>V20,V19>V23,V19>V24,V20>V21,V21>V22,V22>V23,V23>V24|22,24,19,23,15,7,3,11,21,1,16,4,0,10,9,2,20,17,12,6,5,8,14,18,13", "24JA9X7:BMXTGHY,2K57TFH:V35EMFH,3QMS596:QKPRAK6,4REUBCD:BNTZ6EX,64AHNUU:6V5HGUC,8VPN928:EYARGSF,9F7NSHJ:TPPHC8S,AGSNQXQ:GE2M3MX,E38RKR7:UTVNPZZ,FBP8NSC:Z2HJ8SQ,GPVDQN6:Z6DQNFH,NMG8ZGN:PKYJVKZ,NSUXY7A:5C9M9DQ,QL24CVW:CSY6HHH,SPJMC9W:QDDZUPN,TGDQGR7:AXMPBDX,UVHTFA8:T7ZP8TS,V29357Y:78ABB5H,V4NECVW:MPSP85Y,WRMCSB7:3HNUVCK,X4Z27S3:JY27PLZ,XLZCZTA:SWBAKY9,YBBV2HB:SD7DJXJ"], "60": ["N00>N07>N14>N15>N21>N27>N32>N36>N42>N46>N48|E139|197|48", "3XGD2XQW8WTT83CYCP2P7E8EN244GKN39372D4RJXW8P2B8FJ42LEXUYVLQSCPQB9WVSB8AN3BMMPPR3|e1e3e5e7a1a7a5a3f1f7f5f3b1b3b5b7c1c3c5c781878583d1d7d5d391939597e9eaedeea9aeadaaf9fefdfab9babdbec9cacdce898e8d8ad9deddda999a9d9e6143654721072503755371573517311341634567012705235573517715371133290a2d0e694e6d4a3d1a391e7d5e795a092a0d2e496e4d6a1d3a193e5d7e597ae0e2e4e6a0a6a4a2f0f6f4f2b0b2b4b6c0c2c4c680868482d0d6d4d290929496ecefe8ebacaba8affcfbf8ffbcbfb8bbcccfc8cb8c8b888fdcdbd8df9c9f989b60426446200624027452705634163012406244660026042254725076143610322c0f280b6c4b684f381f3c1b785b7c5f0c2f082b4c6b486f183f1c3b587b5c7f"]}
````

### `data/dispatch.txt`

````text
DISPATCH-DA1A39E06F54B507FA8DF85514F6775DDE6CC6230B467659
````

### `data/notation.json`

````json
{
  "edition": "4",
  "count": 61,
  "transport": "512-byte sectors. PLX4|sequence:u16be|part:u16be|parts:u16be|size:u16be|bytes|crc32be over prefix+bytes; part zero first. Inflated PLR4, repeat header_length:u32be, file_count:u32be, JSON header, then files [name_length:u16be,size:u32be,name,bytes].",
  "stream": "XOR SHAKE256(domain ASCII || sequence u32be || previous UTF-8); inflate zlib",
  "domain": "PI",
  "sequence": "1-based",
  "initial": "recovered dispatch",
  "previous": "canonical record answers in printed order, joined by LF, no trailing LF",
  "terminal": "UTF-8 flag"
}
````

### `data/palm2_header.json`

````json
{
  "magic": "PALM2",
  "root_sha256": "2b781b8cce0b227706a9bb6e70f9576eda06db42613f275823765b91faea12bc",
  "notation": [
    "512-byte sectors; big endian; trailing CRC32",
    "CLK2 medium:u8 reference:u32 local:u32",
    "HIX2 seq:u16 tick:u32 id:8 prev:32 sha256:32",
    "PLF2 medium:u8 local:u32 fragment:16",
    "digest=SHA256(seq|tick|id|prev|payload); payload=(A|B) XOR prev",
    "D,index:u8,size:u8,data; N=notation; stream=zlib"
  ]
}
````

### `data/sequence_metadata.json`

````json
{
  "sequences": [
    {
      "sequence": 1,
      "records": [
        {
          "record": "Trajectory Forge",
          "answer_file": "answers/ans001.txt",
          "answer_length": 136
        },
        {
          "record": "Column Cipher",
          "answer_file": "answers/ans002.txt",
          "answer_length": 32
        }
      ]
    },
    {
      "sequence": 2,
      "records": [
        {
          "record": "State Bus",
          "answer_file": "answers/ans003.txt",
          "answer_length": 85
        },
        {
          "record": "Serpentine Film",
          "answer_file": "answers/ans004.txt",
          "answer_length": 32
        }
      ]
    },
    {
      "sequence": 3,
      "records": [
        {
          "record": "Balanced Severance",
          "answer_file": "answers/ans005.txt",
          "answer_length": 31
        },
        {
          "record": "Sealed Cargo",
          "answer_file": "answers/ans006.txt",
          "answer_length": 36
        }
      ]
    },
    {
      "sequence": 4,
      "records": [
        {
          "record": "Stripe Morgue",
          "answer_file": "answers/ans007.txt",
          "answer_length": 1280
        },
        {
          "record": "Sable Grammar: Fractured Dialects",
          "answer_file": "answers/ans008.txt",
          "answer_length": 1079
        }
      ]
    },
    {
      "sequence": 5,
      "records": [
        {
          "record": "Latent Channel",
          "answer_file": "answers/ans009.txt",
          "answer_length": 184
        },
        {
          "record": "Fractional Press",
          "answer_file": "answers/ans010.txt",
          "answer_length": 96
        }
      ]
    },
    {
      "sequence": 6,
      "records": [
        {
          "record": "Glass Orchard: False Plates",
          "answer_file": "answers/ans011.txt",
          "answer_length": 60
        },
        {
          "record": "Broken Telegraph: Lost Codebook",
          "answer_file": "answers/ans012.txt",
          "answer_length": 113
        }
      ]
    },
    {
      "sequence": 7,
      "records": [
        {
          "record": "Transposed Bitplanes",
          "answer_file": "answers/ans013.txt",
          "answer_length": 48
        },
        {
          "record": "Weighted Syntax",
          "answer_file": "answers/ans014.txt",
          "answer_length": 176
        }
      ]
    },
    {
      "sequence": 8,
      "records": [
        {
          "record": "Affine Transport",
          "answer_file": "answers/ans015.txt",
          "answer_length": 48
        },
        {
          "record": "Mosaic of Salt: Damaged Tesserae",
          "answer_file": "answers/ans016.txt",
          "answer_length": 538
        }
      ]
    },
    {
      "sequence": 9,
      "records": [
        {
          "record": "Violet Transit: Curfew Network",
          "answer_file": "answers/ans017.txt",
          "answer_length": 59
        },
        {
          "record": "Matching Vault",
          "answer_file": "answers/ans018.txt",
          "answer_length": 367
        }
      ]
    },
    {
      "sequence": 10,
      "records": [
        {
          "record": "Mutual Preference",
          "answer_file": "answers/ans019.txt",
          "answer_length": 22
        },
        {
          "record": "Fragmented Seating",
          "answer_file": "answers/ans020.txt",
          "answer_length": 69
        }
      ]
    },
    {
      "sequence": 11,
      "records": [
        {
          "record": "Binary Lattice",
          "answer_file": "answers/ans021.txt",
          "answer_length": 281
        },
        {
          "record": "Coupled Placement",
          "answer_file": "answers/ans022.txt",
          "answer_length": 27
        }
      ]
    },
    {
      "sequence": 12,
      "records": [
        {
          "record": "Subset Transcript",
          "answer_file": "answers/ans023.txt",
          "answer_length": 40
        },
        {
          "record": "Reordered Alphabet",
          "answer_file": "answers/ans024.txt",
          "answer_length": 48
        }
      ]
    },
    {
      "sequence": 13,
      "records": [
        {
          "record": "Numbered Shares",
          "answer_file": "answers/ans025.txt",
          "answer_length": 69
        },
        {
          "record": "Mixed Radix",
          "answer_file": "answers/ans026.txt",
          "answer_length": 13
        }
      ]
    },
    {
      "sequence": 14,
      "records": [
        {
          "record": "Unglossed Register",
          "answer_file": "answers/ans027.txt",
          "answer_length": 264
        },
        {
          "record": "Erased Stripes",
          "answer_file": "answers/ans028.txt",
          "answer_length": 48
        }
      ]
    },
    {
      "sequence": 15,
      "records": [
        {
          "record": "Overlapping Export",
          "answer_file": "answers/ans029.txt",
          "answer_length": 74
        },
        {
          "record": "Residue Mirror",
          "answer_file": "answers/ans030.txt",
          "answer_length": 32
        }
      ]
    },
    {
      "sequence": 16,
      "records": [
        {
          "record": "Hidden Dendrite",
          "answer_file": "answers/ans031.txt",
          "answer_length": 963
        },
        {
          "record": "Threefold Budget",
          "answer_file": "answers/ans032.txt",
          "answer_length": 40
        }
      ]
    },
    {
      "sequence": 17,
      "records": [
        {
          "record": "Rotated Bit Bus",
          "answer_file": "answers/ans033.txt",
          "answer_length": 32
        },
        {
          "record": "Twofold Inventory",
          "answer_file": "answers/ans034.txt",
          "answer_length": 67
        }
      ]
    },
    {
      "sequence": 18,
      "records": [
        {
          "record": "Ivory Mosaic: Missing Runs",
          "answer_file": "answers/ans035.txt",
          "answer_length": 576
        },
        {
          "record": "Sheared Codebook",
          "answer_file": "answers/ans036.txt",
          "answer_length": 142
        }
      ]
    },
    {
      "sequence": 19,
      "records": [
        {
          "record": "Circular Bloom: Repeated Islands",
          "answer_file": "answers/ans037.txt",
          "answer_length": 742
        },
        {
          "record": "Unwritten Parities",
          "answer_file": "answers/ans038.txt",
          "answer_length": 169
        }
      ]
    },
    {
      "sequence": 20,
      "records": [
        {
          "record": "Factory Interlock",
          "answer_file": "answers/ans039.txt",
          "answer_length": 32
        },
        {
          "record": "State Echo",
          "answer_file": "answers/ans040.txt",
          "answer_length": 285
        }
      ]
    },
    {
      "sequence": 21,
      "records": [
        {
          "record": "Ghost Instrument: Coupled Sensors",
          "answer_file": "answers/ans041.txt",
          "answer_length": 360
        },
        {
          "record": "Last Logbook: Anonymous Media",
          "answer_file": "answers/ans042.txt",
          "answer_length": 610
        }
      ]
    },
    {
      "sequence": 22,
      "records": [
        {
          "record": "Interaction Ghost",
          "answer_file": "answers/ans043.txt",
          "answer_length": 82
        },
        {
          "record": "Signed Road Register",
          "answer_file": "answers/ans044.txt",
          "answer_length": 143
        }
      ]
    },
    {
      "sequence": 23,
      "records": [
        {
          "record": "Field of Mirrors",
          "answer_file": "answers/ans045.txt",
          "answer_length": 172
        },
        {
          "record": "Lane Permutation",
          "answer_file": "answers/ans046.txt",
          "answer_length": 48
        }
      ]
    },
    {
      "sequence": 24,
      "records": [
        {
          "record": "Calibration Film",
          "answer_file": "answers/ans047.txt",
          "answer_length": 48
        },
        {
          "record": "Causal Order",
          "answer_file": "answers/ans048.txt",
          "answer_length": 215
        }
      ]
    },
    {
      "sequence": 25,
      "records": [
        {
          "record": "Perspective Survey",
          "answer_file": "answers/ans049.txt",
          "answer_length": 3
        },
        {
          "record": "Projection Calc",
          "answer_file": "answers/ans050.txt",
          "answer_length": 64
        }
      ]
    },
    {
      "sequence": 26,
      "records": [
        {
          "record": "Sequence Alignment",
          "answer_file": "answers/ans051.txt",
          "answer_length": 107
        },
        {
          "record": "Differential Stream",
          "answer_file": "answers/ans052.txt",
          "answer_length": 48
        }
      ]
    },
    {
      "sequence": 27,
      "records": [
        {
          "record": "Nonlinear Parity",
          "answer_file": "answers/ans053.txt",
          "answer_length": 593
        },
        {
          "record": "Congruence Matrix",
          "answer_file": "answers/ans054.txt",
          "answer_length": 49
        }
      ]
    },
    {
      "sequence": 28,
      "records": [
        {
          "record": "Interference Spectrum",
          "answer_file": "answers/ans055.txt",
          "answer_length": 25
        },
        {
          "record": "Archive of Echoes: Broken Directory",
          "answer_file": "answers/ans056.txt",
          "answer_length": 942
        }
      ]
    },
    {
      "sequence": 29,
      "records": [
        {
          "record": "Relative Datum",
          "answer_file": "answers/ans057.txt",
          "answer_length": 191
        },
        {
          "record": "Network Projection",
          "answer_file": "answers/ans058.txt",
          "answer_length": 504
        }
      ]
    },
    {
      "sequence": 30,
      "records": [
        {
          "record": "Composite Register",
          "answer_file": "answers/ans059.txt",
          "answer_length": 32
        },
        {
          "record": "Circular Multiplication",
          "answer_file": "answers/ans060.txt",
          "answer_length": 32
        }
      ]
    },
    {
      "sequence": 31,
      "records": [
        {
          "record": "Meridian Ash: Broken Datum",
          "answer_file": "answers/ans061.txt",
          "answer_length": 256
        },
        {
          "record": "Textile Codec",
          "answer_file": "answers/ans062.txt",
          "answer_length": 1056
        }
      ]
    },
    {
      "sequence": 32,
      "records": [
        {
          "record": "Single-Pass Itinerary",
          "answer_file": "answers/ans063.txt",
          "answer_length": 38
        },
        {
          "record": "Drifted Public Clocks",
          "answer_file": "answers/ans064.txt",
          "answer_length": 52
        }
      ]
    },
    {
      "sequence": 33,
      "records": [
        {
          "record": "Residue Chronicle",
          "answer_file": "answers/ans065.txt",
          "answer_length": 65
        },
        {
          "record": "Drift Register",
          "answer_file": "answers/ans066.txt",
          "answer_length": 1083
        }
      ]
    },
    {
      "sequence": 34,
      "records": [
        {
          "record": "Scarred Inscription",
          "answer_file": "answers/ans067.txt",
          "answer_length": 276
        },
        {
          "record": "Red Dispatch: Shared Rig",
          "answer_file": "answers/ans068.txt",
          "answer_length": 89
        }
      ]
    },
    {
      "sequence": 35,
      "records": [
        {
          "record": "Prism Matrix",
          "answer_file": "answers/ans069.txt",
          "answer_length": 114
        },
        {
          "record": "Adjacent Powers",
          "answer_file": "answers/ans070.txt",
          "answer_length": 61
        }
      ]
    },
    {
      "sequence": 36,
      "records": [
        {
          "record": "Phase Mesh",
          "answer_file": "answers/ans071.txt",
          "answer_length": 1757
        },
        {
          "record": "Anonymous Scans",
          "answer_file": "answers/ans072.txt",
          "answer_length": 157
        }
      ]
    },
    {
      "sequence": 37,
      "records": [
        {
          "record": "Polyform Foundry",
          "answer_file": "answers/ans073.txt",
          "answer_length": 415
        },
        {
          "record": "Blackout Timetable",
          "answer_file": "answers/ans074.txt",
          "answer_length": 137
        }
      ]
    },
    {
      "sequence": 38,
      "records": [
        {
          "record": "Copper Ledger: Split Settlement",
          "answer_file": "answers/ans075.txt",
          "answer_length": 136
        },
        {
          "record": "Causal Order",
          "answer_file": "answers/ans076.txt",
          "answer_length": 215
        }
      ]
    },
    {
      "sequence": 39,
      "records": [
        {
          "record": "Blackout Timetable",
          "answer_file": "answers/ans077.txt",
          "answer_length": 137
        },
        {
          "record": "Signed Road Register",
          "answer_file": "answers/ans078.txt",
          "answer_length": 143
        }
      ]
    },
    {
      "sequence": 40,
      "records": [
        {
          "record": "Affine Transport",
          "answer_file": "answers/ans079.txt",
          "answer_length": 48
        },
        {
          "record": "Circular Bloom: Repeated Islands",
          "answer_file": "answers/ans080.txt",
          "answer_length": 742
        }
      ]
    },
    {
      "sequence": 41,
      "records": [
        {
          "record": "Twofold Inventory",
          "answer_file": "answers/ans081.txt",
          "answer_length": 67
        },
        {
          "record": "Lane Permutation",
          "answer_file": "answers/ans082.txt",
          "answer_length": 48
        }
      ]
    },
    {
      "sequence": 42,
      "records": [
        {
          "record": "Factory Interlock",
          "answer_file": "answers/ans083.txt",
          "answer_length": 32
        },
        {
          "record": "Projection Calc",
          "answer_file": "answers/ans084.txt",
          "answer_length": 64
        }
      ]
    },
    {
      "sequence": 43,
      "records": [
        {
          "record": "Fractional Press",
          "answer_file": "answers/ans085.txt",
          "answer_length": 96
        },
        {
          "record": "Trajectory Forge",
          "answer_file": "answers/ans086.txt",
          "answer_length": 136
        }
      ]
    },
    {
      "sequence": 44,
      "records": [
        {
          "record": "Textile Codec",
          "answer_file": "answers/ans087.txt",
          "answer_length": 1056
        },
        {
          "record": "Anonymous Scans",
          "answer_file": "answers/ans088.txt",
          "answer_length": 158
        }
      ]
    },
    {
      "sequence": 45,
      "records": [
        {
          "record": "Adjacent Powers",
          "answer_file": "answers/ans089.txt",
          "answer_length": 64
        },
        {
          "record": "Serpentine Film",
          "answer_file": "answers/ans090.txt",
          "answer_length": 32
        }
      ]
    },
    {
      "sequence": 46,
      "records": [
        {
          "record": "Relative Datum",
          "answer_file": "answers/ans091.txt",
          "answer_length": 192
        },
        {
          "record": "Threefold Budget",
          "answer_file": "answers/ans092.txt",
          "answer_length": 44
        }
      ]
    },
    {
      "sequence": 47,
      "records": [
        {
          "record": "Glass Orchard: False Plates",
          "answer_file": "answers/ans093.txt",
          "answer_length": 60
        },
        {
          "record": "Sheared Codebook",
          "answer_file": "answers/ans094.txt",
          "answer_length": 142
        }
      ]
    },
    {
      "sequence": 48,
      "records": [
        {
          "record": "Coupled Placement",
          "answer_file": "answers/ans095.txt",
          "answer_length": 27
        },
        {
          "record": "Composite Register",
          "answer_file": "answers/ans096.txt",
          "answer_length": 32
        }
      ]
    },
    {
      "sequence": 49,
      "records": [
        {
          "record": "Phase Mesh",
          "answer_file": "answers/ans097.txt",
          "answer_length": 1752
        },
        {
          "record": "Mosaic of Salt: Damaged Tesserae",
          "answer_file": "answers/ans098.txt",
          "answer_length": 538
        }
      ]
    },
    {
      "sequence": 50,
      "records": [
        {
          "record": "Binary Lattice",
          "answer_file": "answers/ans099.txt",
          "answer_length": 281
        },
        {
          "record": "Sequence Alignment",
          "answer_file": "answers/ans100.txt",
          "answer_length": 105
        }
      ]
    },
    {
      "sequence": 51,
      "records": [
        {
          "record": "Calibration Film",
          "answer_file": "answers/ans101.txt",
          "answer_length": 48
        },
        {
          "record": "Ivory Mosaic: Missing Runs",
          "answer_file": "answers/ans102.txt",
          "answer_length": 576
        }
      ]
    },
    {
      "sequence": 52,
      "records": [
        {
          "record": "Sable Grammar: Fractured Dialects",
          "answer_file": "answers/ans103.txt",
          "answer_length": 1064
        },
        {
          "record": "Meridian Ash: Broken Datum",
          "answer_file": "answers/ans104.txt",
          "answer_length": 257
        }
      ]
    },
    {
      "sequence": 53,
      "records": [
        {
          "record": "Numbered Shares",
          "answer_file": "answers/ans105.txt",
          "answer_length": 69
        },
        {
          "record": "Latent Channel",
          "answer_file": "answers/ans106.txt",
          "answer_length": 184
        }
      ]
    },
    {
      "sequence": 54,
      "records": [
        {
          "record": "Interaction Ghost",
          "answer_file": "answers/ans107.txt",
          "answer_length": 82
        },
        {
          "record": "Copper Ledger: Split Settlement",
          "answer_file": "answers/ans108.txt",
          "answer_length": 132
        }
      ]
    },
    {
      "sequence": 55,
      "records": [
        {
          "record": "Unglossed Register",
          "answer_file": "answers/ans109.txt",
          "answer_length": 261
        },
        {
          "record": "Weighted Syntax",
          "answer_file": "answers/ans110.txt",
          "answer_length": 175
        }
      ]
    },
    {
      "sequence": 56,
      "records": [
        {
          "record": "Hidden Dendrite",
          "answer_file": "answers/ans111.txt",
          "answer_length": 949
        },
        {
          "record": "Differential Stream",
          "answer_file": "answers/ans112.txt",
          "answer_length": 48
        }
      ]
    },
    {
      "sequence": 57,
      "records": [
        {
          "record": "Red Dispatch: Shared Rig",
          "answer_file": "answers/ans113.txt",
          "answer_length": 88
        },
        {
          "record": "Column Cipher",
          "answer_file": "answers/ans114.txt",
          "answer_length": 32
        }
      ]
    },
    {
      "sequence": 58,
      "records": [
        {
          "record": "Rotated Bit Bus",
          "answer_file": "answers/ans115.txt",
          "answer_length": 32
        },
        {
          "record": "Single-Pass Itinerary",
          "answer_file": "answers/ans116.txt",
          "answer_length": 38
        }
      ]
    },
    {
      "sequence": 59,
      "records": [
        {
          "record": "Network Projection",
          "answer_file": "answers/ans117.txt",
          "answer_length": 576
        },
        {
          "record": "Matching Vault",
          "answer_file": "answers/ans118.txt",
          "answer_length": 367
        }
      ]
    },
    {
      "sequence": 60,
      "records": [
        {
          "record": "Violet Transit: Curfew Network",
          "answer_file": "answers/ans119.txt",
          "answer_length": 55
        },
        {
          "record": "Nonlinear Parity",
          "answer_file": "answers/ans120.txt",
          "answer_length": 593
        }
      ]
    }
  ],
  "terminal": {
    "sequence": 61,
    "flag": "BYPASS_CTF{palimpsest_index_3728eedc6adafdd0ff6359cb547e105e}",
    "file": "answers/flag.txt"
  }
}
````
