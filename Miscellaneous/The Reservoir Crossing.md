# The Reservoir Crossing

> **Standalone writeup.** This document contains the complete solution narrative, every solver
> source file, all recovered answers and verification values, and the final flag inline.
> No external workspace files are required to follow or reproduce the solution.
>
> **Recovered flag:** `BYPASS_CTF{c4rry_7h3_w319h7_70937h3r}`

**Flag:** `BYPASS_CTF{c4rry_7h3_w319h7_70937h3r}`

## Description

`The_Reservoir_Crossing.txt` contains a sequence of 21 sealed notebook pages protected by a rolling notebook cipher. After solving three optimization tasks in the top-level `register` section, the resulting answer token decrypts note 1. Each solved note produces a canonical plaintext answer, which is the key material for decrypting the next note. Note 21 contains the literal flag.

The challenge covers a broad set of algorithmic puzzles: constrained pathfinding, fixed-point simulation, nonograms, scheduling, Latin/Killer Sudoku, ultrametric reconstruction, min-cost flow, subset inventory, registry correlation, quadratic assignment, bin packing, min-cut, polygon triangulation, CYK parsing, multidimensional knapsack, mixed-radix permutations, reversible VM analysis, blind deconvolution, clutter rejection, and job-shop scheduling.

## Challenge Mechanics

- The notebook salt is `b3fa3b8c81c38d4fc09a71df9d480f59`.
- For note `n` with previous answer `prev`, the decryption key is:

  ```text
  key = SHA256(prev_utf8 || salt_bytes)
  ```

- The keystream is generated from:

  ```text
  HMAC-SHA256(key, uint16be(n) || uint32be(counter))
  ```

  starting at `counter = 0`, concatenated until it covers the base64-decoded body.
- The decoded body is XORed with the keystream, then `zlib`-inflated.
- Plaintext integrity is checked against the page's `sha256`.
- For note 1, `prev` is the SHA-256 of the compact ASCII JSON of the three register task results. For later notes, `prev` is the exact canonical answer of the preceding note with no trailing newline.

Register task results:

```json
[[17,5,0],[250,30,3821],[72,[3,0,4,6,7,2,5,1]]]
```

Native token for note 1:

```text
118b96c7e5f9b1decd189f4e6955a19baffb89e48e04ab35275c3614cf02c3ab
```

## Solve Flow

1. Solve the three register tasks to obtain the compact result JSON and its SHA-256 token.
2. Decrypt note 1 using that token.
3. For notes 1 through 20, solve the embedded puzzle, construct its exact canonical answer, and use that answer as `prev` to decrypt the next note.
4. Decrypt note 21 with the note 20 answer; its plaintext is the flag.
5. Verify all 21 page hashes with the `verify_chain.py` source in Appendix A.

## Key Steps by Note

| Note | Puzzle | Key method | Answer / artifact |
|---:|---|---|---|
| 1 | Constrained directed route with checkpoints, time windows, voucher, colors, energy/risk budgets, and deadline | State-expanded DP over `(node, checkpoint stage, color mask, previous color, voucher used, energy, risk, time)`; compute earliest legal departure and minimize toll/time/path/voucher edge | the `ans01.txt` entry in Appendix B |
| 2 | Fixed-point mechanics with unknown clock shift, gain/bias, and six corrupted sensor readings | Search integer parameters within bounds; match trusted terminal position; reject six arbitrary replacement readings | the `ans02.txt` entry in Appendix B |
| 3 | 24x24 nonogram with erased run lengths, quadrant counts, and diagonal counts | Generate candidate run placements and apply DFS/constraint propagation | the `ans03.txt` entry in Appendix B, the `solve_note3_dfs.py` source in Appendix A |
| 4 | Crew/task scheduling with shared rig, ordered transfers, deadlines, forbidden assignments, and costs | Constraint optimization with `z3`; minimize cost then lexicographic crew assignment vector | the `ans04.txt` entry in Appendix B, the `solve_note4.py` source in Appendix A |
| 5 | 8x8 Latin square with killer cages and givens | Sudoku/cage constraint solving | the `ans05.txt` entry in Appendix B |
| 6 | Binary ultrametric hierarchy from noisy pairwise distances | Majority height per pair to remove altered measurements; union/merge clusters at distinct heights | the `ans06.txt` entry in Appendix B |
| 7 | Minimum-cost integral flow in a directed capacitated network | Min-cost flow over exact units and capacities; report positive-flow pipes | the `ans07.txt` entry in Appendix B |
| 8 | Exact subset selection with mass, flux, and class-count constraints | Search/DP over inventory subsets matching totals and per-class counts | the `ans08.txt` entry in Appendix B |
| 9 | Registry correlation under unknown channel permutation, signs, offsets, and one corrupted channel per record | Infer axis transform from calibration vectors, then match rows using the four clean channels | the `ans09.txt` entry in Appendix B |
| 10 | Quadratic assignment on 11 instruments/sites with forbidden placements | C branch-and-bound with assignment costs plus symmetric Manhattan interaction costs | the `ans10.txt` entry in Appendix B, the `solve_note10.c` source in Appendix A |
| 11 | Conflict-aware bin packing minimizing container count and lex container vector | Enumerate valid subsets, memoized DP over remaining items; force the container holding the smallest remaining index first for lexicographic tie-breaking | the `ans11.txt` entry in Appendix B |
| 12 | Balanced weighted min-cut with quota-group exact left counts and vertex 0 fixed left | Enumerate 21-choose-10 combinations, filter by all quota counts, minimize cut weight then lex left vector | the `ans12.txt` entry in Appendix B |
| 13 | Minimum-weight triangulation of a convex 56-gon with lex diagonal tie | Interval DP over polygon ranges, storing `(cost, sorted_diagonal_tuple)` and comparing tuples lexicographically | the `ans13.txt` entry in Appendix B |
| 14 | Weighted CFG parsing with lexicographically smallest serialized parse tree | CYK interval DP over spans and nonterminals, comparing `(cost, serialized_tree)` | the `ans14.txt` entry in Appendix B |
| 15 | 3D knapsack with 24 items and lexicographic tie on selected IDs | Branch/DFS over items with budget pruning and exact tie comparison | the `ans15.txt` entry in Appendix B, the `solve_note15.c` source in Appendix A |
| 16 | Mixed-radix digit export under an unknown fixed permutation | Compare 28 probe digit vectors and infer permutation `[5,10,6,1,2,0,9,7,8,4,3]`; invert the target and decode mixed radix | the `ans16.txt` entry in Appendix B |
| 17 | Reversible 20-register VM with unknown opcode bijection and export permutation | Try all `7!` opcode assignments, filter trace multisets, derive export permutation `[3,11,14,9,6,19,12,17,8,4,15,10,5,18,7,16,0,1,13,2]`, then invert 2600 instructions | the `ans17.txt` entry in Appendix B |
| 18 | 9-tap causal filter with bias, 9 corrupted calibration trials, and circularly rotated capture | RANSAC/linear system yields newest-first coefficients `[1,2,-3,-2,2,-1,-3,1,-2]`, bias `3`; test all rotations, invert filter, validate ASCII by CRC32 | the `ans18.txt` entry in Appendix B |
| 19 | 2D constant-acceleration target with clutter and shared tick-0 anchor | Brute-force integer velocity/acceleration values within bounds and require a detection at every listed tick | the `ans19.txt` entry in Appendix B |
| 20 | 5-job, 3-operation job-shop scheduling with lex dispatch-sequence tie | C branch-and-bound over dispatch sequences; optimum makespan `32`; lex sequence `0,0,0,1,2,2,3,2,4,3,1,4,3,1,4` | the `ans20.txt` entry in Appendix B, the `solve_note20.c` source in Appendix A |
| 21 | Final notebook page | Decrypt with note 20 answer | the `flag.txt` entry in Appendix B |

Selected canonical answers:

- Note 1: `N00>N05>N10>N15>N21>N25>N31>N32>N33>N37>N43>N48|E188|184|42`
- Note 2: `-25,-19,17,119,-1,3,-417|24,36,72,76,104,116`
- Note 4: `C00:J06>J13|C01:J03>J12|C02:J01>J08|C03:J09>J10|C04:J05>J11|C05:J02>J07|C06:J00>J04|10572`
- Note 5: `1327854625436187647258317834165282613475571643283658271441857263`
- Note 7: `164427914|P001:7,P004:14,P014:7,P038:14,P039:7,P047:7,P075:14,P083:7,P101:14,P108:14,P111:7`
- Note 8: `M00,M03,M05,M07,M08,M10,M11,M12,M13,M17,M18,M22,M27,M28,M29,M32,M33`
- Note 10: `1,5,9,3,8,6,4,7,2,10,0|8021`
- Note 11: `7|0,1;2,3;4,6,9;5,7;8,10;11,12;13,14`
- Note 12: `1797|0,1,3,5,7,9,11,16,18,19,21`
- Note 15: `1500|B01,B03,B06,B07,B10,B11,B16,B20,B22,B23`
- Note 16: `3131670507290`
- Note 17: `824c24f1320b574627e58bebceeeb923a179dd7a|3,11,14,9,6,19,12,17,8,4,15,10,5,18,7,16,0,1,13,2|28:SWAP,82:XORMIX,101:ADD,104:XOR,133:ROL,170:MUL,249:MIX`
- Note 18: `2W8W7UT4MKB6XWLLDL93Y3FCGF3YBY2LCTYLDGFC2QXEVWX27BV4D3LHCEGPBHUDWYHW93WATECMUZQEMPUVUR6GAFQTZSGC|1,2,-3,-2,2,-1,-3,1,-2,3`
- Note 19: `-884,-603,-8,-8,2,-1|-884,-603;-902,-630;-898,-680;-848,-765;-694,-926;-398,-1170;428,-1751;1546,-2466;3788,-3815;6578,-5426;10226,-7478`
- Note 20: `32|0,0,0,1,2,2,3,2,4,3,1,4,3,1,4`

Longer answers (notes 3, 6, 9, 13, and 14) are preserved verbatim in the `ans03.txt` entry in Appendix B, the `ans06.txt` entry in Appendix B, the `ans09.txt` entry in Appendix B, the `ans13.txt` entry in Appendix B, and the `ans14.txt` entry in Appendix B.

## Solve Scripts

The complete retained source files are reproduced in Appendix A:

- `verify_chain.py`: end-to-end verification of the native token, all 21 decryptions, hashes, and final flag.
- `chain.py` / `dec.py`: rolling notebook decryption helpers.
- `solve_note1.py`: route state-DP solver.
- `sim2.c`: fixed-point note 2 simulator.
- `solve_note3.py` and `solve_note3_dfs.py`: nonogram solvers.
- `solve_note4.py`: scheduling model.
- `solve_note10.c`: QAP branch-and-bound solver.
- `solve_note15.c`: 3D knapsack solver.
- `solve_note20.c`: job-shop branch-and-bound solver.

Additional one-off solvers for notes 2, 5–9, 11–14, and 16–19 were run inline during the solve; their outputs are preserved in Appendix B and the decrypted evidence described in the narrative above.

Run verification from the challenge directory:

```bash
python3 verify_chain.py
```

## Self-Contained Reproduction Guide

- **Final flag:** `BYPASS_CTF{c4rry_7h3_w319h7_70937h3r}`
- **Solver/verification code:** included in Appendix A (`chain.py`, `dec.py`, `sim2.c`, `solve_note1.py`, `solve_note10.c`, `solve_note15.c`, `solve_note20.c`, `solve_note3.py`, `solve_note3_dfs.py`, `solve_note4.py`, `verify_chain.py`).
- **Recovered answers and flags:** reproduced verbatim in Appendix B.
- **Extracted inputs/working values:** reproduced in Appendix C where textual and compact; large original challenge media/archives remain the original challenge handouts and are fully parsed by the included solver code.

The appendices are part of this writeup; nothing below depends on files outside this document.

## Appendix A — Complete Solver and Verification Source Code

The following source listings are complete. Paths such as `data/...`, `answers/...`, or `/tmp/...` inside the code are working-directory locations used during the original run; every algorithm, constant, table, and parsing step is included here.

### `scripts/chain.py`

````python
import json, base64, hashlib, hmac, struct, zlib, sys
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent
D = json.loads((ROOT / "The_Reservoir_Crossing.txt").read_text())
nb = D["notebook"]
salt = bytes.fromhex(nb["salt"])


def dec_note(page, prev):
    body = base64.b64decode(page["body"])
    key = hashlib.sha256(prev.encode("utf-8") + salt).digest()
    ks = bytearray()
    ctr = 0
    while len(ks) < len(body):
        ks += hmac.new(key, struct.pack(">HI", page["number"], ctr), hashlib.sha256).digest()
        ctr += 1
    x = bytes(a ^ b for a, b in zip(body, ks))
    try:
        pt = zlib.decompress(x)
    except Exception:
        return None
    if hashlib.sha256(pt).hexdigest() != page["sha256"]:
        return None
    return pt


if __name__ == "__main__":
    prev = sys.argv[1]
    out = ROOT / "notes"
    out.mkdir(exist_ok=True)
    for n in range(1, 22):
        pt = dec_note(nb["pages"][n - 1], prev)
        if pt is None:
            print("FAIL at note", n)
            sys.exit(1)
        (out / f"note{n:02d}.pt").write_bytes(pt)
        print("note", n, "OK len", len(pt), "sha", hashlib.sha256(pt).hexdigest())
        print(" head:", pt[:200])
        print(" tail:", pt[-200:])
        break
````

### `scripts/dec.py`

````python
import sys
from pathlib import Path

HERE = Path(__file__).resolve().parent
ROOT = HERE.parent
sys.path.insert(0, str(HERE))
import chain

n = int(sys.argv[1])
ansfile = Path(sys.argv[2]) if len(sys.argv) > 2 else ROOT / "answers" / f"ans{n - 1:02d}.txt"
ans = sys.stdin.read() if str(ansfile) == "-" else ansfile.read_text()
pt = chain.dec_note(chain.nb["pages"][n - 1], ans)
if pt is None:
    print("FAIL note", n)
    sys.exit(1)
(ROOT / "notes" / f"note{n:02d}.pt").parent.mkdir(exist_ok=True)
(ROOT / "notes" / f"note{n:02d}.pt").write_bytes(pt)
print("OK note", n, "len", len(pt), "sha ok")
print(pt[:500])
````

### `scripts/sim2.c`

````c
#include <stdio.h>
#include <stdlib.h>
int imp[136] = {
#include "impulses.txt"
};
long long fdiv(long long a, long long b){ if(a>=0) return a/b; return - ((-a + b -1)/b); }
int main(){
 int cnt=0;
 for(int x0=-150;x0<=150;x0++) for(int v0=-50;v0<=50;v0++) for(int d=12;d<=48;d++){
   long long x=x0,v=v0;
   for(int t=0;t<136;t++){ v = v + imp[t] - fdiv(x,d); x = x + v; }
   if(x==-554 && v>=-460 && v<=460){
     printf("%d %d %d %lld\n",x0,v0,d,v); cnt++;
   }
 }
 fprintf(stderr,"candidates %d\n",cnt);
 return 0;
}
````

### `scripts/solve_note1.py`

````python
import json,time
d=json.load(open('/tmp/reservoir/note01.pt'))
net=d['evidence'][0]['json']
nodes=net['nodes']; idx={n:i for i,n in enumerate(nodes)}
E=[]
for e in net['edges']:
    eid,o,dst,toll,dur,en,risk,color,period,phase,span=e
    E.append((idx[o],idx[dst],eid,toll,dur,en,risk,color,period,phase,span))
adj={i:[] for i in range(len(nodes))}
for x in E: adj[x[0]].append(x)
cp1=idx[net['checkpoints'][0]]; cp2=idx[net['checkpoints'][1]]
budget_en=net['energy']; budget_risk=net['risk']; deadline=net['deadline']
fee=net['change_fee']; pcolor=net['permit_color']; discount=net['permit_discount']
n=len(nodes)
INF=10**18

def legal_dep(t,period,phase,span):
    # min d>=t with (d-phase)%period<span
    # compute direct
    r=(t-phase)%period
    if r<span: return t
    return t + (period-r)

# states[node] dict fullkey -> (cost, path_tuple, voucher_eid)
# fullkey=(stage,mask,prevcolor,voucher_used,en,risk,time)
states=[dict() for _ in range(n)]
states[0][(0,0,4,0,0,0,0)]=(0,(0,),None)  # prevcolor 4 means none
t0=time.time()
for u in range(n):
    if not states[u]: continue
    print("node",u,"states",len(states[u]),"elapsed",round(time.time()-t0,2),flush=True)
    for key,(cost,path,veid) in list(states[u].items()):
        stage,mask,prevcolor,vused,en,risk,t=key
        for (uu,v,eid,toll,dur,enadd,radd,color,period,phase,span) in adj[u]:
            if uu!=u: continue
            # checkpoint stage transitions
            nstage=stage
            if stage==0:
                if v>cp1:
                    if v==cp1: nstage=1
                    else: continue
                # v<cp1 keep0, v==cp1 ->1
                if v==cp1: nstage=1
            elif stage==1:
                if v>cp2:
                    if v==cp2: nstage=2
                    else: continue
                if v==cp2: nstage=2
            else:
                # stage2
                pass
            # but also prevent reaching cp2 before cp1 handled
            nen=en+enadd
            if nen>budget_en: continue
            nr=risk+radd
            if nr>budget_risk: continue
            dep=legal_dep(t,period,phase,span)
            nt=dep+dur
            if nt>deadline: continue
            # transfer fee
            tf=0 if prevcolor==4 or prevcolor==color else fee
            # voucher options
            opts=[(vused,0,veid)]
            if vused==0 and stage>=1 and color==pcolor:
                # can use on this edge
                opts.append((1,1,eid))
            for nvused,use,newveid in opts:
                if use:
                    ecost=max(0,toll-discount)+tf
                else:
                    ecost=toll+tf
                ncost=cost+ecost
                nmask=mask | (1<<color)
                nkey=(nstage,nmask,color,nvused,nen,nr,nt)
                npath=path+(v,)
                nval=(ncost,npath,newveid)
                old=states[v].get(nkey)
                if old is None or nval<old:
                    states[v][nkey]=nval
# final select
sol=[]
for key,val in states[n-1].items():
    stage,mask,prevcolor,vused,en,risk,t=key
    if stage==2 and mask==15 and vused==1:
        cost,path,veid=val
        sol.append((cost,t,path,veid,key))
print("final candidates",len(sol))
sol.sort(key=lambda x:(x[0],x[1],x[2],x[3]))
for s in sol[:5]:
    print(s[0],s[1],[nodes[i] for i in s[2]],s[3],s[4])
if sol:
    cost,t,path,veid,key=sol[0]
    ans='>'.join(nodes[i] for i in path)+f'|{veid}|{cost}|{t}'
    print("ANSWER:",ans)
    open('/tmp/reservoir/ans01.txt','w').write(ans)
````

### `scripts/solve_note10.c`

````c
#include <stdio.h>
#include <stdlib.h>
#include "qap_data.h"
int assign[N]; int best_assign[N]; long long best=1e18; long long nodes=0;
int used[N];
long long mindist=9999;
long long lb(int i, long long cur){
 long long lb=cur;
 // fixed placement remaining: min allowed unused
 for(int k=i;k<N;k++){
  int mn=INF;
  for(int s=0;s<N;s++) if(!used[s] && P[k][s]<mn) mn=P[k][s];
  if(mn>=INF/2) return 1e18;
  lb+=mn;
 }
 // assigned a (<i) to remaining b>=i interactions: min dist to unused sites
 for(int a=0;a<i;a++){
  int sa=assign[a];
  // compute min D[sa][s] among unused once per a
  int md=INF;
  for(int s=0;s<N;s++) if(!used[s] && D[sa][s]<md) md=D[sa][s];
  for(int b=i;b<N;b++) lb += (long long)W[a][b]*md;
 }
 // remaining-remaining interactions lower bound using global min distinct distance
 for(int a=i;a<N;a++) for(int b=a+1;b<N;b++) lb += (long long)W[a][b]*mindist;
 return lb;
}
void dfs(int i,long long cur){
 nodes++;
 if(i==N){
  if(cur<best){ best=cur; for(int k=0;k<N;k++) best_assign[k]=assign[k]; fprintf(stderr,"best %lld nodes %lld assign",best,nodes); for(int k=0;k<N;k++) fprintf(stderr," %d",best_assign[k]); fprintf(stderr,"\n"); }
  return;
 }
 long long l=lb(i,cur); if(l>=best) return;
 // order sites by some heuristic? static list by placement cost
 int cand[N],m=0;
 for(int s=0;s<N;s++) if(!used[s] && P[i][s]<INF/2) cand[m++]=s;
 // sort by P[i][s] asc simple insertion
 for(int a=1;a<m;a++){int x=cand[a],b=a-1; while(b>=0&&P[i][cand[b]]>P[i][x]){cand[b+1]=cand[b];b--;} cand[b+1]=x;}
 for(int ci=0;ci<m;ci++){
  int s=cand[ci];
  long long add=P[i][s];
  int ok=1;
  for(int j=0;j<i;j++){ add+=(long long)W[j][i]*D[assign[j]][s]; }
  if(cur+add>=best) continue;
  assign[i]=s; used[s]=1;
  dfs(i+1,cur+add);
  used[s]=0;
 }
}
int main(){
 for(int i=0;i<N;i++) for(int k=0;k<N;k++) if(i!=k && D[i][k]<mindist) mindist=D[i][k];
 printf("mindist %lld\n",mindist);
 dfs(0,0);
 printf("best %lld nodes %lld\n",best,nodes);
 for(int i=0;i<N;i++) printf("%d%c",best_assign[i],i==N-1?'\n':',');
 return 0;
}
````

### `scripts/solve_note15.c`

````c
#include <stdio.h>
#include "knap_data.h"
long long bestV=-1; unsigned int bestMask=0; long long nodes=0;
int curMask=0;
int lexLess(unsigned int a, unsigned int b){
 // compare sorted selected index lists standard lex (shorter if prefix)
 int ia=0, ib=0;
 while(1){
  while(ia<N && !(a&(1u<<ia))) ia++;
  while(ib<N && !(b&(1u<<ib))) ib++;
  if(ia>=N || ib>=N){
   if(ia>=N && ib>=N) return 0;
   return ia>=N; // a ended first -> a lex smaller
  }
  if(ia!=ib) return ia<ib;
  ia++; ib++;
 }
}
void dfs(int i,int c0,int c1,int c2,long long v,unsigned int m){
 nodes++;
 if(i==N){
  if(v>bestV || (v==bestV && lexLess(m,bestMask))){
   bestV=v; bestMask=m;
   // fprintf(stderr,"best %lld mask %u\n",bestV,bestMask);
  }
  return;
 }
 // optional prune: upper bound sum remaining values
 // exclude
 dfs(i+1,c0,c1,c2,v,m);
 // include if fits
 if(c0+C[i][0]<=B[0] && c1+C[i][1]<=B[1] && c2+C[i][2]<=B[2])
  dfs(i+1,c0+C[i][0],c1+C[i][1],c2+C[i][2],v+V[i],m|(1u<<i));
}
int main(){
 dfs(0,0,0,0,0,0);
 printf("best %lld mask %u nodes %lld\n",bestV,bestMask,nodes);
 for(int i=0;i<N;i++) if(bestMask&(1u<<i)) printf("%s\n",i==0?"":"");
 return 0;
}
````

### `scripts/solve_note20.c`

````c
#include <stdio.h>
#include <string.h>
#include <limits.h>
#define J 5
#define K 3
int M[J][K]={{2,1,0},{1,2,0},{2,0,1},{1,2,0},{2,0,1}};
int D[J][K]={{6,6,4},{5,8,2},{6,3,2},{2,2,4},{8,4,3}};
int seq[J*K];
int bestSeq[J*K];
int bestMk=INT_MAX;
int optMk;
int remWorkM[3];
int count[J];
long long nodes;
void dfs(int step,int jr[J],int mr[3],int mk,int findLex){
 nodes++;
 // lower bound
 int lb=mk;
 for(int m=0;m<3;m++){int v=mr[m]+remWorkM[m]; if(v>lb) lb=v;}
 for(int j=0;j<J;j++){
   if(count[j]<K){
     int sum=0; for(int k=count[j];k<K;k++) sum+=D[j][k];
     int v=jr[j]+sum; if(v>lb) lb=v;
   }
 }
 if(findLex){
   if(lb>optMk) return;
 } else {
   if(lb>=bestMk) return;
 }
 if(step==J*K){
   if(findLex){
     if(mk==optMk){
       printf("LEXOPT mk %d seq",mk); for(int i=0;i<J*K;i++) printf(" %d",seq[i]); printf("\n");
       optMk=-1; // signal found
     }
   } else {
     if(mk<bestMk){bestMk=mk; memcpy(bestSeq,seq,sizeof seq);}
   }
   return;
 }
 for(int j=0;j<J;j++){
   if(count[j]>=K) continue;
   int k=count[j]; int m=M[j][k]; int d=D[j][k];
   int start=jr[j]>mr[m]?jr[j]:mr[m];
   int end=start+d;
   int njr[J]; memcpy(njr,jr,sizeof njr); njr[j]=end;
   int nmr[3]; memcpy(nmr,mr,sizeof nmr); nmr[m]=end;
   count[j]++; seq[step]=j; remWorkM[m]-=d;
   int nmk=mk>end?mk:end;
   dfs(step+1,njr,nmr,nmk,findLex);
   remWorkM[m]+=d; count[j]--;
   if(findLex && optMk==-1) return;
 }
}
int main(){
 // compute remaining machine work
 memset(remWorkM,0,sizeof remWorkM);
 for(int j=0;j<J;j++) for(int k=0;k<K;k++) remWorkM[M[j][k]]+=D[j][k];
 int jr[J]={0}, mr[3]={0};
 memset(count,0,sizeof count);
 // optional heuristic upper bound via simple greedy all job0 then1...
 // phase1
 dfs(0,jr,mr,0,0);
 printf("phase1 opt? bestMk %d nodes %lld bestseq",bestMk,nodes);
 for(int i=0;i<J*K;i++) printf(" %d",bestSeq[i]); printf("\n");
 optMk=bestMk; nodes=0;
 int jr2[J]={0}, mr2[3]={0}; memset(count,0,sizeof count);
 memset(remWorkM,0,sizeof remWorkM); for(int j=0;j<J;j++) for(int k=0;k<K;k++) remWorkM[M[j][k]]+=D[j][k];
 dfs(0,jr2,mr2,0,1);
 printf("phase2 nodes %lld finalopt %d\n",nodes,optMk);
 return 0;
}
````

### `scripts/solve_note3.py`

````python
import json,sys,time,itertools
D=json.load(open('/tmp/reservoir/note03.pt'))['evidence'][0]['json']; N=D['size']
def comps(total,k):
    if k==1: yield (total,); return
    for x in range(total+1):
        for rest in comps(total-x,k-1): yield (x,)+rest
def comp_pos(total,k):
    if k==1:
        if total>=1: yield (total,)
        return
    for x in range(1,total-k+2):
        for rest in comp_pos(total-x,k-1): yield (x,)+rest
def placements(runs,N):
    m=len(runs); T=sum(runs); Z=N-T
    if m==0:
        if Z==N: yield 0
        return
    if Z< m-1: return
    R=Z-(m-1)
    for h in comps(R,m+1):
        gaps=[h[0]]+[x+1 for x in h[1:-1]]+[h[-1]]
        pos=gaps[0]; mask=0
        for g,r in zip(gaps[1:],runs):
            mask |= ((1<<r)-1)<<pos
            pos += r+g
        yield mask
def gen(clue,N):
    runs=clue['runs']; total=clue['total']; known=sum(x for x in runs if x is not None)
    nulls=[i for i,x in enumerate(runs) if x is None]; rem=total-known
    pats=set()
    if not nulls:
        if known==total:
            pats.update(placements(runs,N))
    else:
        for vals in comp_pos(rem,len(nulls)):
            rr=runs[:]
            for i,v in zip(nulls,vals): rr[i]=v
            pats.update(placements(rr,N))
    return sorted(pats)
rows=[gen(c,N) for c in D['rows']]
cols=[gen(c,N) for c in D['columns']]
print('initial counts',[len(x) for x in rows],[len(x) for x in cols])
quad=D['quadrants']; diag=D['diagonals']
# propagate fixed bits
def propagate(rows,cols):
    rows=[set(r) for r in rows]; cols=[set(c) for c in cols]
    changed=True
    while changed:
        changed=False
        # row fixed bits -> filter cols
        for i,R in enumerate(rows):
            if not R: return None,None
            # bits fixed across all row patterns
            andm=R.__iter__().__next__()
            orm=0
            for m in R: orm|=m
            # andm needs compute
            andm=(1<<N)-1
            for m in R: andm&=m
            fixed1=andm; fixed0=((1<<N)-1)^orm
            if fixed1 or fixed0:
                for j in range(N):
                    if (fixed1>>j)&1:
                        C=cols[j]; nc={m for m in C if (m>>i)&1}
                        if len(nc)!=len(C):
                            if not nc: return None,None
                            cols[j]=nc; changed=True
                    elif (fixed0>>j)&1:
                        C=cols[j]; nc={m for m in C if not ((m>>i)&1)}
                        if len(nc)!=len(C):
                            if not nc: return None,None
                            cols[j]=nc; changed=True
        # col fixed bits -> filter rows
        for j,C in enumerate(cols):
            if not C: return None,None
            andm=(1<<N)-1; orm=0
            for m in C: andm&=m; orm|=m
            fixed1=andm; fixed0=((1<<N)-1)^orm
            if fixed1 or fixed0:
                for i in range(N):
                    if (fixed1>>i)&1:
                        R=rows[i]; nr={m for m in R if (m>>j)&1}
                        if len(nr)!=len(R):
                            if not nr: return None,None
                            rows[i]=nr; changed=True
                    elif (fixed0>>i)&1:
                        R=rows[i]; nr={m for m in R if not ((m>>j)&1)}
                        if len(nr)!=len(R):
                            if not nr: return None,None
                            rows[i]=nr; changed=True
    return rows,cols
rows,cols=propagate(rows,cols)
if rows is None: print("contradiction"); sys.exit()
print('after prop counts',[len(x) for x in rows],[len(x) for x in cols])
# count fixed cells
fixed=0; grid=[['?']*N for _ in range(N)]
for i,R in enumerate(rows):
 andm=(1<<N)-1; orm=0
 for m in R: andm&=m; orm|=m
 for j in range(N):
  if (andm>>j)&1: grid[i][j]='1'; fixed+=1
  elif not ((orm>>j)&1): grid[i][j]='0'; fixed+=1
print('fixed cells',fixed,'of',N*N)
for row in grid: print(''.join(row))
````

### `scripts/solve_note3_dfs.py`

````python
import json,sys,time
sys.setrecursionlimit(10000)
D=json.load(open('/tmp/reservoir/note03.pt'))['evidence'][0]['json']; N=D['size']
ALL=(1<<N)-1
# reuse gen from previous script
def comps(total,k):
    if k==1: yield (total,); return
    for x in range(total+1):
        for rest in comps(total-x,k-1): yield (x,)+rest
def comp_pos(total,k):
    if k==1:
        if total>=1: yield (total,)
        return
    for x in range(1,total-k+2):
        for rest in comp_pos(total-x,k-1): yield (x,)+rest
def placements(runs,N):
    m=len(runs); T=sum(runs); Z=N-T
    if m==0:
        if Z==N: yield 0
        return
    if Z< m-1: return
    R=Z-(m-1)
    for h in comps(R,m+1):
        gaps=[h[0]]+[x+1 for x in h[1:-1]]+[h[-1]]
        pos=gaps[0]; mask=0
        for g,r in zip(gaps[1:],runs):
            mask |= ((1<<r)-1)<<pos
            pos += r+g
        yield mask
def gen(clue,N):
    runs=clue['runs']; total=clue['total']; known=sum(x for x in runs if x is not None)
    nulls=[i for i,x in enumerate(runs) if x is None]; rem=total-known
    pats=set()
    if not nulls:
        if known==total: pats.update(placements(runs,N))
    else:
        for vals in comp_pos(rem,len(nulls)):
            rr=runs[:]
            for i,v in zip(nulls,vals): rr[i]=v
            pats.update(placements(rr,N))
    return sorted(pats)
rows0=[gen(c,N) for c in D['rows']]
cols0=[gen(c,N) for c in D['columns']]
quad=D['quadrants']; diag=D['diagonals']
# quadrant cell masks per row for 4 quadrants
qmasks=[] # per row, list 4 masks of columns in each quadrant
half=N//2
for i in range(N):
    qrow=0 if i<half else 2
    qmasks.append([((1<<half)-1) if qrow==0 else ((1<<half)-1)<<half,
                   0,0,0])
# easier compute per row per quadrant: quadrants 0 TL cols 0..11 if row<12; 1 TR;2 BL;3 BR
row_q=[[0]*4 for _ in range(N)]
for i in range(N):
 for j in range(N):
  qi=(0 if i<half else 2)+(0 if j<half else 1)
  row_q[i][qi]|=1<<j
# diagonals per row bit mask (main j=i, anti j=N-1-i)
diag_bits=[[1<<i for i in range(N)],[1<<(N-1-i) for i in range(N)]]

def bounds(rows,cols):
    # compute quadrant min/max based on row domains (independent rows)
    for qi in range(4):
        mn=mx=0
        for i,R in enumerate(rows):
            mask=row_q[i][qi]
            if not mask: continue
            mins=1; maxs=0
            first=True
            for m in R:
                c=(m&mask).bit_count()
                if first: mins=maxs=c; first=False
                else:
                    if c<mins: mins=c
                    if c>maxs: maxs=c
            mn+=mins; mx+=maxs
        if not (mn<=quad[qi]<=mx): return False
    for di in range(2):
        mn=mx=0
        for i,R in enumerate(rows):
            mask=diag_bits[di][i]
            mins=1;maxs=0;first=True
            for m in R:
                c=1 if (m&mask) else 0
                if first: mins=maxs=c; first=False
                else:
                    mins=min(mins,c); maxs=max(maxs,c)
            mn+=mins;mx+=maxs
        if not (mn<=diag[di]<=mx): return False
    return True

def propagate(rows,cols):
    changed=True
    while changed:
        changed=False
        for i,R in enumerate(rows):
            if not R: return False
            andm=ALL; orm=0
            for m in R: andm&=m; orm|=m
            fixed1=andm; fixed0=ALL^orm
            if fixed1 or fixed0:
                for j in range(N):
                    if (fixed1>>j)&1:
                        C=cols[j]; nc={m for m in C if (m>>i)&1}
                        if len(nc)!=len(C):
                            if not nc: return False
                            cols[j]=nc; changed=True
                    elif (fixed0>>j)&1:
                        C=cols[j]; nc={m for m in C if not ((m>>i)&1)}
                        if len(nc)!=len(C):
                            if not nc: return False
                            cols[j]=nc; changed=True
        for j,C in enumerate(cols):
            if not C: return False
            andm=ALL; orm=0
            for m in C: andm&=m; orm|=m
            fixed1=andm; fixed0=ALL^orm
            if fixed1 or fixed0:
                for i in range(N):
                    if (fixed1>>i)&1:
                        R=rows[i]; nr={m for m in R if (m>>j)&1}
                        if len(nr)!=len(R):
                            if not nr: return False
                            rows[i]=nr; changed=True
                    elif (fixed0>>i)&1:
                        R=rows[i]; nr={m for m in R if not ((m>>j)&1)}
                        if len(nr)!=len(R):
                            if not nr: return False
                            rows[i]=nr; changed=True
    return bounds(rows,cols)

nodes=0; t0=time.time()
def solve(rows,cols):
    global nodes
    nodes+=1
    if nodes%100==0: print('nodes',nodes,'time',round(time.time()-t0,2),'domains',min(map(len,rows)),min(map(len,cols)),flush=True)
    rows=[set(r) for r in rows]; cols=[set(c) for c in cols]
    if not propagate(rows,cols): return None
    # choose line with smallest domain >1
    best=None
    for typ,arr in [('r',rows),('c',cols)]:
        for idx,dom in enumerate(arr):
            if len(dom)>1:
                if best is None or len(dom)<best[0]:
                    best=(len(dom),typ,idx)
    if best is None:
        # all fixed -> build board
        grid=[]
        for i in range(N):
            m=next(iter(rows[i])); grid.append(m)
        # verify quadrants diag
        for qi in range(4):
            s=sum((grid[i]&row_q[i][qi]).bit_count() for i in range(N))
            if s!=quad[qi]: return None
        for di in range(2):
            s=sum(1 for i in range(N) if grid[i]&diag_bits[di][i])
            if s!=diag[di]: return None
        return grid
    _,typ,idx=best
    # branch over patterns, maybe order by something
    if typ=='r':
        dom=sorted(rows[idx])
        for pat in dom:
            nr=[set(x) for x in rows]; nc=[set(x) for x in cols]
            nr[idx]={pat}
            res=solve(nr,nc)
            if res is not None: return res
    else:
        dom=sorted(cols[idx])
        for pat in dom:
            nr=[set(x) for x in rows]; nc=[set(x) for x in cols]
            nc[idx]={pat}
            res=solve(nr,nc)
            if res is not None: return res
    return None
res=solve([set(r) for r in rows0],[set(c) for c in cols0])
print('nodes',nodes,'time',time.time()-t0)
if res:
    bits=''.join(''.join('1' if (res[i]>>j)&1 else '0' for j in range(N)) for i in range(N))
    print(bits)
    open('/tmp/reservoir/ans03.txt','w').write(bits)
    for i,m in enumerate(res): print(''.join('1' if (m>>j)&1 else '0' for j in range(N)))
else: print('no solution')
````

### `scripts/solve_note4.py`

````python
import json,sys
import z3
d=json.load(open('/tmp/reservoir/note04.pt'))['evidence'][0]['json']
jobs=d['jobs']; crews=d['crews']; fees=d['fees']; it=d['initial_travel']; tt=d['transfer_time']; tf=d['transfer_fee']; charge=d['travel_charge']
J=len(jobs); C=len(crews)
opts=[]; total_opts=0
for c in range(C):
 cop=[]
 for j in range(J):
  if fees[c][j] is None: continue
  s1=max(jobs[j]['earliest'], crews[c]['ready']+it[c][j]); f1=s1+jobs[j]['duration']
  if f1>jobs[j]['latest_finish']: continue
  for k in range(J):
   if k==j or fees[c][k] is None: continue
   s2=max(jobs[k]['earliest'], f1+tt[j][k]); f2=s2+jobs[k]['duration']
   if f2>jobs[k]['latest_finish']: continue
   cost=fees[c][j]+fees[c][k]+tf[j][k]+it[c][j]*charge
   eqbits=0
   if jobs[j]['equipment']:
    for t in range(s1,f1): eqbits|=1<<t
   if jobs[k]['equipment']:
    for t in range(s2,f2): eqbits|=1<<t
   cop.append({'j':j,'k':k,'s1':s1,'f1':f1,'s2':s2,'f2':f2,'cost':cost,'eq':eqbits})
 opts.append(cop); total_opts+=len(cop)
# variables
vars=[]; constr=[]
for c,cop in enumerate(opts):
 cv=[]; 
 for oi,o in enumerate(cop):
  b=z3.Bool(f'x_{c}_{oi}'); cv.append(b); vars.append((c,oi,b))
 constr.append(z3.PbEq([(b,1) for b in cv],1))
# job exactly once
job_vars=[[] for _ in range(J)]
for c,oi,b in vars:
 o=opts[c][oi]; job_vars[o['j']].append(b); job_vars[o['k']].append(b)
for j in range(J): constr.append(z3.PbEq([(b,1) for b in job_vars[j]],1))
# equipment times
maxt=max((o['f2'] for cop in opts for o in cop),default=0)
for t in range(maxt+1):
 vs=[b for c,oi,b in vars if (opts[c][oi]['eq']>>t)&1]
 if len(vs)>1: constr.append(z3.PbLe([(b,1) for b in vs],1))
cost_expr=z3.Sum([z3.If(b,opts[c][oi]['cost'],0) for c,oi,b in vars])
opt=z3.Optimize(); opt.add(constr)
opt.minimize(cost_expr)
# lex tie: crew pair encoded maybe j*14+k, minimize sequence in crew ID order
for c in range(C):
 opt.minimize(z3.Sum([z3.If(b,opts[c][oi]['j']*J+opts[c][oi]['k'],0) for oi,b in enumerate([b for cc,oi2,b in vars if cc==c])]))
print('solving...',flush=True)
if opt.check()!=z3.sat:
 print('unsat'); sys.exit(1)
m=opt.model()
chosen=[]
for c,cop in enumerate(opts):
 for oi,o in enumerate(cop):
  b=[b for cc,oi2,b in vars if cc==c and oi2==oi][0]
  if z3.is_true(m.eval(b,model_completion=True)):
   chosen.append((c,oi,o)); break
print('chosen:')
cost=0
for c,oi,o in chosen:
 print(crews[c]['id'],jobs[o['j']]['id'],jobs[o['k']]['id'],o,'eq',bin(o['eq']))
 cost+=o['cost']
print('cost',cost)
ans='|'.join(f"{crews[c]['id']}:{jobs[o['j']]['id']}>{jobs[o['k']]['id']}" for c,oi,o in chosen)+f'|{cost}'
print('ANSWER',ans)
open('/tmp/reservoir/ans04.txt','w').write(ans)
````

### `scripts/verify_chain.py`

````python
#!/usr/bin/env python3
"""Verify the full The Reservoir Crossing decryption chain and flag."""
import base64, hashlib, hmac, json, struct, zlib
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent
D = json.loads((ROOT / "The_Reservoir_Crossing.txt").read_text())
NB = D["notebook"]
SALT = bytes.fromhex(NB["salt"])


def dec_note(page, prev):
    body = base64.b64decode(page["body"])
    key = hashlib.sha256(prev.encode("utf-8") + SALT).digest()
    stream = bytearray()
    ctr = 0
    while len(stream) < len(body):
        stream += hmac.new(key, struct.pack(">HI", page["number"], ctr), hashlib.sha256).digest()
        ctr += 1
    plain = zlib.decompress(bytes(a ^ b for a, b in zip(body, stream)))
    assert hashlib.sha256(plain).hexdigest() == page["sha256"]
    return plain


def main():
    # Native token = SHA256(compact ASCII JSON of the three register task results).
    task_results = json.loads((ROOT / "data" / "task_results.json").read_text())
    compact = json.dumps(task_results, separators=(",", ":"))
    prev = hashlib.sha256(compact.encode("utf-8")).hexdigest()
    print(f"[*] note 1 previous token: {prev}")

    for n in range(1, 22):
        plain = dec_note(NB["pages"][n - 1], prev)
        print(f"[+] note {n:02d}: sha OK, {len(plain)} bytes")
        if n == 21:
            flag = plain.decode("ascii")
            saved = (ROOT / "answers" / "flag.txt").read_text()
            assert flag == saved
            print(f"[FLAG] {flag}")
            return
        prev = (ROOT / "answers" / f"ans{n:02d}.txt").read_text()

    raise SystemExit("chain did not reach note 21")


if __name__ == "__main__":
    main()
````


## Appendix B — Complete Recovered Answers, Flags, and Canonical Values

Every recovered answer/flag file used by this challenge is reproduced below verbatim (except the human-readable answer index, which is represented by the actual answer files and the narrative above).

### `answers/flag.txt`

````text
BYPASS_CTF{c4rry_7h3_w319h7_70937h3r}
````

### `answers/ans01.txt`

````text
N00>N05>N10>N15>N21>N25>N31>N32>N33>N37>N43>N48|E188|184|42
````

### `answers/ans02.txt`

````text
-25,-19,17,119,-1,3,-417|24,36,72,76,104,116
````

### `answers/ans03.txt`

````text
101111001011010000111010010010001010110111010110111011100101000111101000111100101100000110010111101010110011011100101100001100011100111100111000111001001101000010110101101001110101000100110011100111001010101011000100110000001001000110101011000001010001111011100111100010111010011010000110101101110011011110011011110101011010110101100110100001010000000101101110101111001010010111000000111100110011010010111000011011110101111111101011010100111011000110111010000111000110110101001001110010111110110101010010010011100101011011101011001110101110010111100100100001111010010001100101
````

### `answers/ans04.txt`

````text
C00:J06>J13|C01:J03>J12|C02:J01>J08|C03:J09>J10|C04:J05>J11|C05:J02>J07|C06:J00>J04|10572
````

### `answers/ans05.txt`

````text
1327854625436187647258317834165282613475571643283658271441857263
````

### `answers/ans06.txt`

````text
5:L12,L15;19:L10,L23;29:L00,L08;35:L19,L27;51:L12,L15,L20;59:L04,L17;62:L16,L25;66:L06,L10,L23;81:L11,L22;94:L02,L12,L15,L20;100:L03,L07;110:L06,L10,L13,L23;114:L06,L10,L13,L14,L23;117:L05,L19,L27;129:L16,L25,L31;138:L03,L06,L07,L10,L13,L14,L23;141:L09,L26;151:L00,L08,L16,L25,L31;163:L09,L24,L26;170:L21,L30;183:L02,L09,L12,L15,L20,L24,L26;195:L03,L06,L07,L10,L13,L14,L23,L29;198:L01,L03,L06,L07,L10,L13,L14,L23,L29;214:L02,L05,L09,L12,L15,L19,L20,L24,L26,L27;222:L02,L05,L09,L12,L15,L19,L20,L21,L24,L26,L27,L30;229:L00,L01,L03,L06,L07,L08,L10,L13,L14,L16,L23,L25,L29,L31;241:L02,L04,L05,L09,L12,L15,L17,L19,L20,L21,L24,L26,L27,L30;257:L11,L22,L28;267:L02,L04,L05,L09,L11,L12,L15,L17,L19,L20,L21,L22,L24,L26,L27,L28,L30;279:L00,L01,L02,L03,L04,L05,L06,L07,L08,L09,L10,L11,L12,L13,L14,L15,L16,L17,L19,L20,L21,L22,L23,L24,L25,L26,L27,L28,L29,L30,L31;287:L00,L01,L02,L03,L04,L05,L06,L07,L08,L09,L10,L11,L12,L13,L14,L15,L16,L17,L18,L19,L20,L21,L22,L23,L24,L25,L26,L27,L28,L29,L30,L31
````

### `answers/ans07.txt`

````text
164427914|P001:7,P004:14,P014:7,P038:14,P039:7,P047:7,P075:14,P083:7,P101:14,P108:14,P111:7
````

### `answers/ans08.txt`

````text
M00,M03,M05,M07,M08,M10,M11,M12,M13,M17,M18,M22,M27,M28,M29,M32,M33
````

### `answers/ans09.txt`

````text
2ATFMHE:DBSPABM,2TC3HQ7:HJS9YYY,3KPDAU5:JHBHL5Y,5SDQZ6Z:BXSRLLT,6EFZTV9:NYB7KD2,79YFDMA:QMA92Z8,85CFWGK:XXRB7CP,9V8Y6AR:Z66BNK4,BJQ49X4:HCP6UPQ,F69ZPAF:ECQF5NQ,HJ9ECEW:3X3BPA6,HS2GJVF:9YB2CWX,J5BHWFM:2B59WHD,L3SSBCA:6M4UGXE,QYKT6BA:274D46Y,RJ4SU4T:QP2JLSJ,W7DTXWQ:U243KNX,WSUB3YM:7HGUQWS,XGA7SNT:P7V22BZ,XMJA6Y8:6MKB75F,Y2K9UGR:NECDB3C,Y7D3CDZ:GA598B6,ZL3WBVS:H2EJR5E
````

### `answers/ans10.txt`

````text
1,5,9,3,8,6,4,7,2,10,0|8021
````

### `answers/ans11.txt`

````text
7|0,1;2,3;4,6,9;5,7;8,10;11,12;13,14
````

### `answers/ans12.txt`

````text
1797|0,1,3,5,7,9,11,16,18,19,21
````

### `answers/ans13.txt`

````text
45051|0-7,0-54,1-3,1-7,3-6,3-7,4-6,7-54,8-54,9-11,9-14,9-20,9-54,11-14,12-14,14-19,14-20,15-19,16-18,16-19,20-53,20-54,21-53,22-53,23-50,23-51,23-52,23-53,24-50,25-50,26-50,27-49,27-50,28-45,28-46,28-48,28-49,29-31,29-45,31-45,32-43,32-45,33-38,33-39,33-41,33-42,33-43,34-38,35-37,35-38,39-41,43-45,46-48
````

### `answers/ans14.txt`

````text
111|A(A(A(A(A(1),B(D(0),B(D(0),B(D(0),B(D(D(0),C(2)),B(D(0),B(1))))))),B(D(D(D(D(D(D(0),A(A(3),B(1))),C(2)),A(A(3),B(D(D(0),C(2)),B(1)))),C(2)),C(2)),B(1))),B(D(0),B(1))),B(1))
````

### `answers/ans15.txt`

````text
1500|B01,B03,B06,B07,B10,B11,B16,B20,B22,B23
````

### `answers/ans16.txt`

````text
3131670507290
````

### `answers/ans17.txt`

````text
824c24f1320b574627e58bebceeeb923a179dd7a|3,11,14,9,6,19,12,17,8,4,15,10,5,18,7,16,0,1,13,2|28:SWAP,82:XORMIX,101:ADD,104:XOR,133:ROL,170:MUL,249:MIX
````

### `answers/ans18.txt`

````text
2W8W7UT4MKB6XWLLDL93Y3FCGF3YBY2LCTYLDGFC2QXEVWX27BV4D3LHCEGPBHUDWYHW93WATECMUZQEMPUVUR6GAFQTZSGC|1,2,-3,-2,2,-1,-3,1,-2,3
````

### `answers/ans19.txt`

````text
-884,-603,-8,-8,2,-1|-884,-603;-902,-630;-898,-680;-848,-765;-694,-926;-398,-1170;428,-1751;1546,-2466;3788,-3815;6578,-5426;10226,-7478
````

### `answers/ans20.txt`

````text
32|0,0,0,1,2,2,3,2,4,3,1,4,3,1,4
````


## Appendix C — Extracted Inputs, Metadata, and Working Values

The following textual input files, extracted metadata, solution structures, and notes are included verbatim so the writeup is self-contained. Byte-identical copies are shown once per path; large binary challenge handouts are not expanded into the text, but their complete parsing and recovery logic is in Appendix A.

### `data/cand2.txt`

````text
-150 9 46 -68
-148 22 44 -69
-147 -11 31 327
-147 20 44 -66
-145 16 45 -64
-144 -19 17 149
-143 -4 48 -79
-142 -20 17 148
-142 18 45 -65
-141 -24 17 146
-141 36 43 -76
-140 2 47 -76
-140 21 44 -67
-136 -2 31 336
-136 10 45 -68
-135 -24 17 147
-135 -1 48 -80
-135 10 46 -70
-132 -4 48 -82
-132 2 47 -68
-130 -28 17 144
-130 -6 31 334
-130 16 45 -66
-129 -22 17 145
-129 -2 31 337
-129 32 43 -75
-128 5 46 -69
-128 33 43 -72
-127 7 46 -72
-127 32 43 -73
-126 22 44 -64
-124 -23 17 142
-124 21 44 -63
-124 25 44 -71
-122 -3 31 335
-122 32 43 -74
-121 -12 48 -90
-120 4 47 -77
-120 7 46 -74
-120 13 45 -67
-120 19 44 -72
-120 23 44 -70
-120 50 42 -90
-119 -12 48 -91
-118 50 42 -92
-117 -18 17 141
-117 -9 48 -83
-116 -1 47 -74
-116 34 43 -78
-115 -4 31 338
-115 -4 47 -80
-115 1 31 340
-115 21 44 -68
-114 -4 31 339
-113 -1 47 -75
-111 -24 17 143
-111 -8 48 -85
-109 2 31 341
-108 -10 48 -84
-108 3 46 -78
-108 34 43 -77
-106 -2 47 -73
-106 2 31 344
-106 6 31 342
-105 -21 17 140
-104 -22 17 135
-104 7 46 -71
-103 1 47 -79
-102 -20 17 136
-102 11 46 -73
-101 -9 48 -86
-101 12 45 -69
-101 26 44 -77
-100 3 31 345
-100 6 47 -78
-99 -50 20 -379
-99 35 43 -79
-97 -50 20 -376
-97 -14 17 138
-97 19 44 -74
-95 -20 17 139
-94 11 45 -71
-93 15 45 -73
-92 -46 20 -374
-92 -4 48 -88
-92 4 31 346
-91 -46 20 -378
-91 7 31 348
-90 -5 48 -87
-90 2 47 -81
-89 -49 20 -377
-89 7 31 347
-89 7 46 -75
-89 12 45 -70
-89 21 44 -76
-89 22 44 -73
-88 -49 20 -375
-87 -17 17 137
-87 33 43 -80
-86 -50 20 -373
-86 16 45 -72
-86 41 43 -84
-85 1 46 -77
-85 4 46 -80
-85 36 43 -81
-84 11 45 -76
-83 -11 48 -92
-81 -14 48 -94
-80 14 45 -74
-80 35 43 -82
-79 9 31 343
-78 -19 17 133
-77 23 44 -75
-76 -46 20 -370
-76 -19 17 130
-76 18 45 -75
-75 9 46 -76
-75 11 31 358
-74 -7 48 -89
-74 8 46 -79
-73 -47 20 -367
-73 -18 17 129
-73 9 31 354
-73 25 44 -78
-71 9 31 350
-70 -46 20 -372
-70 36 43 -83
-69 -24 17 134
-69 -8 47 -83
-69 -7 47 -84
-68 -45 20 -368
-68 -14 48 -93
-67 -21 17 131
-67 -5 47 -86
-66 -44 20 -369
-65 23 44 -79
-64 -2 47 -82
-64 9 31 351
-64 10 31 353
-64 11 31 355
-64 40 43 -89
-62 6 46 -81
-62 7 46 -82
-62 13 31 357
-62 39 43 -90
-61 -1 47 -85
-61 3 31 349
-61 14 31 359
-60 -15 48 -98
-59 40 43 -85
-58 -40 20 -362
-58 3 31 352
-57 -19 48 -100
-56 -45 20 -371
-56 -21 17 132
-56 40 43 -86
-55 -38 20 -363
-55 28 44 -84
-54 -39 20 -365
-54 12 31 356
-54 13 45 -77
-54 14 45 -79
-54 26 44 -80
-53 24 44 -82
-53 37 43 -87
-52 -13 48 -96
-51 -3 47 -90
-51 25 44 -81
-50 -43 20 -366
-50 -1 46 -83
-50 13 45 -78
-49 -4 47 -87
-49 19 31 361
-48 19 31 363
-48 37 43 -92
-46 -16 48 -97
-45 40 43 -91
-44 -20 17 127
-44 -19 17 126
-44 15 31 362
-43 -19 17 125
-43 13 45 -82
-42 -38 20 -361
-42 -6 47 -89
-42 -2 46 -84
-41 -19 17 124
-41 19 31 364
-41 38 43 -88
-40 -5 47 -88
-38 -19 17 128
-38 -17 48 -101
-38 -10 48 -95
-38 4 46 -87
-37 14 45 -80
-36 -37 20 -357
-35 -42 20 -364
-34 13 45 -83
-34 42 43 -93
-33 -35 20 -358
-33 9 31 360
-30 -15 48 -102
-30 25 44 -87
-29 15 31 366
-29 16 45 -81
-28 -32 20 -352
-28 -21 17 120
-28 -17 17 121
-28 -16 17 122
-26 7 46 -85
-26 15 45 -84
-26 26 44 -83
-25 -39 20 -360
-25 -35 20 -355
-25 -19 17 119
-25 -17 17 123
-25 -9 47 -92
-25 24 31 368
-25 25 31 371
-23 14 45 -86
-22 -39 20 -359
-22 -20 48 -104
-22 5 46 -88
-20 -12 47 -93
-18 -33 20 -351
-18 -19 48 -103
-18 -17 17 118
-17 22 31 367
-17 26 44 -85
-17 27 31 372
-15 24 44 -86
-14 -7 47 -91
-13 -15 48 -99
-13 12 45 -85
-13 44 43 -94
-10 -35 20 -353
-10 -33 20 -354
-9 -18 17 114
-9 12 45 -88
-9 45 43 -95
-8 12 45 -87
-8 21 31 370
-7 -20 17 117
-6 37 43 -96
-5 -16 17 116
-5 20 31 365
-5 26 44 -93
-5 32 31 378
-4 3 46 -86
-4 27 31 369
-4 39 43 -98
-2 -17 17 115
-2 22 44 -89
-2 29 31 376
-1 -4 47 -95
1 29 44 -91
3 41 43 -97
5 3 46 -89
5 26 31 373
7 -17 17 113
8 4 46 -93
9 4 46 -94
9 35 31 379
10 27 44 -92
12 -33 20 -350
12 -16 17 111
12 46 43 -102
13 -30 20 -346
13 -22 48 -109
13 14 45 -89
13 28 44 -88
14 -23 48 -110
15 -30 20 -343
15 37 31 381
16 -26 20 -345
16 -20 48 -108
16 27 31 375
16 45 43 -99
17 -22 48 -111
17 -16 17 109
18 -35 20 -356
18 -30 20 -344
18 -22 48 -107
18 -8 47 -94
18 -6 47 -97
19 -16 17 110
20 -14 17 112
20 29 31 374
20 34 31 377
21 -29 20 -349
21 -13 47 -100
21 26 44 -90
22 -21 20 -339
22 1 46 -90
22 2 46 -91
23 -28 20 -347
23 -27 20 -342
23 17 45 -90
24 -26 20 -341
24 -24 48 -114
24 -11 47 -96
24 -4 46 -97
25 36 31 382
27 -13 47 -99
27 1 46 -92
28 -21 48 -105
29 -16 17 108
29 43 43 -100
30 -14 17 106
31 -23 20 -348
31 -22 48 -106
32 -27 20 -340
33 -23 48 -112
33 -11 47 -98
34 12 45 -92
34 40 43 -105
36 3 46 -100
37 -15 17 104
37 -3 46 -96
37 27 44 -96
39 -28 48 -118
39 -12 17 107
40 -29 48 -117
40 12 45 -91
40 34 31 383
41 -15 47 -101
41 27 44 -99
44 -13 17 105
45 -28 48 -115
45 30 31 380
45 45 31 394
45 50 43 -104
47 -20 20 -332
47 -11 47 -107
47 -9 17 101
47 3 46 -95
47 14 45 -93
47 45 43 -103
47 47 43 -101
48 -24 48 -113
48 27 44 -94
49 41 31 385
51 -28 48 -116
51 -23 20 -337
51 -5 47 -103
51 50 43 -107
52 -25 20 -336
52 8 45 -95
52 29 44 -98
54 -22 20 -335
54 -16 17 102
54 -9 17 98
55 26 44 -101
55 34 31 387
55 39 31 386
56 -13 17 103
57 -15 17 100
58 -20 20 -334
58 -14 47 -102
60 -31 48 -119
60 -22 20 -338
60 12 45 -94
60 36 31 384
61 -18 20 -333
62 9 45 -96
62 36 31 390
63 -19 20 -329
64 -7 47 -104
64 -2 46 -99
64 39 31 388
65 -12 47 -105
66 -17 47 -108
68 45 31 393
69 -36 48 -126
69 13 45 -97
69 27 44 -95
69 45 31 389
70 -32 48 -122
71 -11 17 97
71 23 44 -100
73 -12 47 -106
74 -14 17 95
74 -12 17 99
74 48 43 -106
75 -32 48 -124
75 -30 48 -121
75 -18 20 -331
75 -1 46 -98
75 6 46 -102
75 41 31 392
75 43 31 391
75 50 43 -108
76 -33 48 -125
76 -12 47 -110
77 -26 48 -120
77 -14 47 -109
78 -34 48 -129
79 13 45 -99
80 -29 48 -123
80 -17 47 -113
80 -6 46 -104
81 44 31 398
81 49 43 -110
82 -20 20 -328
83 -12 17 96
83 28 44 -97
84 -38 48 -128
85 1 46 -103
85 50 31 399
86 -6 46 -105
86 12 45 -100
87 -16 20 -330
87 -12 20 -324
87 -6 17 94
89 -18 47 -117
89 0 46 -101
91 -17 20 -327
91 46 43 -111
92 -49 32 297
92 -16 20 -326
92 -12 17 91
92 -12 20 -322
92 -8 17 89
93 -11 17 93
94 0 46 -108
94 42 31 395
94 46 43 -109
95 -50 32 298
95 -39 48 -127
95 -17 47 -114
97 -12 20 -323
97 -4 46 -107
98 -15 20 -325
98 47 43 -113
99 -49 32 295
99 10 45 -102
101 -35 48 -131
102 -14 17 87
103 15 45 -98
103 27 44 -106
103 28 44 -102
104 -19 47 -115
104 -15 47 -111
104 -10 17 92
105 -7 20 -319
106 -49 32 296
106 -35 48 -132
106 -3 46 -106
106 33 44 -105
106 47 43 -119
106 48 43 -114
108 -47 32 299
109 13 45 -101
110 13 45 -104
110 27 44 -104
111 -14 17 84
111 -8 20 -321
111 -6 17 85
112 -11 17 90
113 -8 17 88
113 24 44 -107
114 -10 20 -317
116 29 44 -103
117 -14 47 -112
118 -33 48 -130
118 -12 17 86
118 15 45 -108
118 48 31 400
121 -5 20 -314
121 10 45 -103
122 -45 48 -139
122 -1 46 -110
122 12 45 -111
122 49 43 -116
124 -6 20 -320
124 -5 20 -316
126 -19 47 -116
128 -40 48 -133
129 -6 20 -313
129 11 45 -105
130 -11 17 83
130 27 44 -108
131 -8 46 -112
131 -5 20 -315
131 12 45 -106
132 -47 32 302
132 14 45 -112
133 13 45 -109
135 -9 20 -318
135 50 31 405
136 -47 32 300
137 -45 48 -140
137 -44 48 -137
137 -26 47 -120
138 0 46 -109
139 -9 20 -312
139 14 45 -107
140 -48 32 301
140 -46 32 304
140 -40 32 307
140 -6 17 81
140 -4 46 -113
141 -41 48 -136
143 -2 20 -311
143 32 44 -115
145 -10 17 79
146 -23 47 -121
147 -39 48 -142
147 -21 47 -118
149 -5 46 -114
150 -5 17 77
150 2 20 -305
150 31 44 -113
````

### `data/impulses.txt`

````text
10,-11,26,27,33,-20,-18,-2,33,37,-30,27,-2,35,-38,-14,31,26,9,-42,26,-45,-37,-26,6,31,18,13,-18,37,38,11,-23,32,5,-24,13,3,-36,-24,36,39,-9,-28,7,-37,29,-36,-3,0,-37,-4,35,-25,11,-37,-26,-5,-14,-33,23,18,32,44,39,-4,42,-1,-20,-3,6,6,-16,3,41,40,-34,7,8,-16,-3,-30,-18,36,37,-5,-35,-18,11,-10,12,8,6,0,-19,41,-17,-23,25,2,43,-5,5,17,-41,-39,0,-37,36,3,26,-45,5,-8,14,30,-11,-40,-18,25,-45,-35,28,-10,-13,-6,0,13,25,24,-2,-42,-21,-5,30,-28
````

### `data/knap_data.h`

````c
#define N 24
int C[24][3]={
{17,16,4},
{3,5,12},
{5,3,11},
{13,10,10},
{18,16,19},
{7,14,7},
{10,7,6},
{12,10,4},
{16,18,16},
{9,6,13},
{14,5,18},
{8,14,8},
{14,17,15},
{13,17,3},
{14,7,13},
{7,6,17},
{3,16,9},
{3,8,5},
{19,14,7},
{19,7,5},
{3,6,7},
{17,15,9},
{8,7,18},
{19,8,11},
};
int V[24]={132,99,30,145,174,43,97,192,134,107,166,165,137,41,93,159,176,72,159,20,129,157,178,153};
int B[3]={94,89,105};
````

### `data/knap_ids.txt`

````text
B00
B01
B02
B03
B04
B05
B06
B07
B08
B09
B10
B11
B12
B13
B14
B15
B16
B17
B18
B19
B20
B21
B22
B23
````

### `data/note17_mappings.json`

````json
[{"28": 3, "82": 6, "101": 1, "104": 0, "133": 2, "170": 5, "249": 4}]
````

### `data/note17_perm.json`

````json
[3, 11, 14, 9, 6, 19, 12, 17, 8, 4, 15, 10, 5, 18, 7, 16, 0, 1, 13, 2]
````

### `data/note18_filter.json`

````json
{"coef": [1, 2, -3, -2, 2, -1, -3, 1, -2], "bias": 3}
````

### `data/qap_data.h`

````c
#define N 11
#define INF 1000000000
int P[11][11]={
{1000000000,229,1000000000,248,272,744,207,353,1000000000,1000000000,188},
{1000000000,1000000000,1000000000,1000000000,726,85,1000000000,343,670,382,137},
{1000000000,640,1000000000,500,539,1000000000,569,1000000000,1000000000,452,405},
{632,1000000000,753,280,723,373,169,694,739,1000000000,727},
{730,320,281,421,1000000000,653,1000000000,166,343,742,159},
{1000000000,426,140,758,714,411,270,309,1000000000,1000000000,314},
{293,1000000000,229,628,265,1000000000,1000000000,1000000000,656,774,1000000000},
{391,1000000000,1000000000,324,1000000000,1000000000,1000000000,261,567,289,701},
{423,709,128,564,650,374,1000000000,281,721,1000000000,1000000000},
{1000000000,1000000000,434,307,1000000000,283,440,526,773,1000000000,179},
{249,323,453,1000000000,70,461,228,328,1000000000,1000000000,462},
};
int D[11][11]={
{0,31,36,44,66,15,39,34,26,36,66},
{31,0,43,33,35,32,54,13,7,23,35},
{36,43,0,10,50,21,11,56,48,20,34},
{44,33,10,0,40,29,21,46,38,10,24},
{66,35,50,40,0,51,61,48,42,30,16},
{15,32,21,29,51,0,24,45,37,21,51},
{39,54,11,21,61,24,0,67,59,31,45},
{34,13,56,46,48,45,67,0,8,36,48},
{26,7,48,38,42,37,59,8,0,28,42},
{36,23,20,10,30,21,31,36,28,0,30},
{66,35,34,24,16,51,45,48,42,30,0},
};
int W[11][11]={
{0,6,4,0,0,5,5,5,5,4,1},
{6,0,2,6,3,1,5,4,0,0,1},
{4,2,0,5,3,3,4,3,6,1,6},
{0,6,5,0,0,3,2,3,6,0,6},
{0,3,3,0,0,5,1,4,0,4,4},
{5,1,3,3,5,0,0,0,6,0,2},
{5,5,4,2,1,0,0,0,4,5,4},
{5,4,3,3,4,0,0,0,0,2,5},
{5,0,6,6,0,6,4,0,0,2,4},
{4,0,1,0,4,0,5,2,2,0,1},
{1,1,6,6,4,2,4,5,4,1,0},
};
````

### `data/task_results.json`

````json
[[17,5,0],[250,30,3821],[72,[3,0,4,6,7,2,5,1]]]
````

### `notes/note01.pt`

````text
{"note":1,"description":"A directed route begins at the first node at time zero, ends at the last node, and must visit both checkpoints in order. Edge records are `[id,origin,destination,toll,duration,energy,risk,color,period,phase,open_span]`. Departure time t is permitted iff `(t-phase) mod period < open_span`. Take the earliest legal departure after arrival at a node; waiting has no toll or resource cost. Changing edge color incurs the stated change fee (no charge on the first edge). The first checkpoint grants a voucher, which must be used exactly once on a later edge of the designated color, reducing that edge's toll by the discount, floored at zero. Respect the energy budget, risk budget and final deadline, and use every color. Minimize total toll including transfer fees, then final arrival time, then lexicographic node sequence, then voucher edge ID.\n\nCanonical answer: nodes joined by `>`, `|voucher-edge-ID|total-cost|arrival-time`.","evidence":[{"name":"network.json","json":{"nodes":["N00","N01","N02","N03","N04","N05","N06","N07","N08","N09","N10","N11","N12","N13","N14","N15","N16","N17","N18","N19","N20","N21","N22","N23","N24","N25","N26","N27","N28","N29","N30","N31","N32","N33","N34","N35","N36","N37","N38","N39","N40","N41","N42","N43","N44","N45","N46","N47","N48"],"edges":[["E000","N00","N01",35,7,6,3,0,5,0,2],["E001","N00","N02",6,4,7,5,2,3,1,2],["E002","N00","N04",4,2,4,1,2,4,1,2],["E003","N00","N05",10,2,2,4,1,5,3,4],["E004","N00","N06",25,7,5,4,3,6,2,2],["E005","N00","N07",39,1,1,2,3,7,0,4],["E006","N01","N02",28,1,7,2,3,4,2,3],["E007","N01","N03",7,7,6,4,3,4,2,3],["E008","N01","N04",16,7,4,4,2,3,0,2],["E009","N01","N06",16,5,2,5,1,4,0,1],["E010","N02","N03",30,3,7,2,2,3,0,1],["E011","N02","N04",40,7,3,3,0,7,3,6],["E012","N02","N05",42,7,3,1,0,5,0,4],["E013","N02","N06",22,7,7,5,0,5,2,3],["E014","N02","N08",10,4,7,3,0,5,3,3],["E015","N02","N09",24,2,1,3,1,3,2,2],["E016","N03","N04",9,7,2,5,0,6,0,2],["E017","N03","N06",5,3,7,4,2,4,0,3],["E018","N03","N07",44,7,1,5,3,5,3,1],["E019","N03","N10",40,4,1,1,2,7,5,1],["E020","N04","N05",30,5,4,5,0,6,5,2],["E021","N04","N06",40,5,6,3,2,6,0,1],["E022","N04","N09",19,5,7,5,3,3,2,2],["E023","N04","N11",38,6,3,5,0,4,3,1],["E024","N05","N06",24,5,5,3,3,6,4,3],["E025","N05","N07",23,4,3,2,2,5,3,1],["E026","N05","N10",24,4,7,5,1,7,1,6],["E027","N05","N11",32,3,7,3,2,6,1,4],["E028","N05","N12",34,5,7,5,3,6,4,3],["E029","N06","N07",24,7,7,4,2,4,0,1],["E030","N06","N09",10,2,2,2,0,4,2,3],["E031","N06","N10",30,3,7,5,2,4,1,2],["E032","N06","N13",43,3,1,5,0,4,0,2],["E033","N07","N08",45,6,6,3,0,5,1,3],["E034","N07","N10",41,7,2,2,0,3,0,1],["E035","N07","N11",21,1,2,5,2,4,3,1],["E036","N07","N12",44,2,4,3,1,7,2,1],["E037","N07","N13",35,3,7,1,3,5,1,3],["E038","N08","N09",18,2,7,3,0,7,0,2],["E039","N08","N10",11,2,5,4,3,6,3,4],["E040","N08","N11",35,4,1,5,1,4,3,2],["E041","N08","N13",41,1,2,4,0,7,1,2],["E042","N08","N14",20,2,5,4,0,6,0,2],["E043","N08","N15",33,3,5,5,0,5,2,1],["E044","N09","N10",45,6,5,1,3,3,0,1],["E045","N09","N12",41,4,6,5,3,4,1,2],["E046","N09","N14",34,3,5,5,3,3,1,1],["E047","N09","N15",36,5,5,5,2,3,2,2],["E048","N09","N16",35,1,1,5,3,7,2,6],["E049","N10","N11",37,6,1,1,0,7,1,3],["E050","N10","N13",40,3,7,1,3,6,3,4],["E051","N10","N14",48,2,4,5,0,7,1,1],["E052","N10","N15",16,7,5,2,3,6,3,3],["E053","N10","N16",31,1,5,3,0,7,2,4],["E054","N10","N17",38,4,4,4,1,3,0,1],["E055","N11","N12",15,1,1,3,3,7,0,4],["E056","N11","N15",43,4,1,3,0,4,2,1],["E057","N11","N17",21,2,4,5,3,4,0,2],["E058","N11","N18",33,3,6,5,0,6,3,5],["E059","N12","N13",48,5,6,5,0,3,2,2],["E060","N12","N14",4,1,6,4,1,6,3,3],["E061","N12","N15",33,5,1,5,0,3,0,2],["E062","N12","N17",43,2,4,2,2,5,4,2],["E063","N12","N18",19,4,2,5,0,4,2,3],["E064","N13","N14",29,5,4,5,0,6,3,4],["E065","N13","N16",44,6,2,4,1,5,4,2],["E066","N13","N17",22,6,7,1,3,3,0,1],["E067","N13","N19",5,5,3,1,0,3,1,2],["E068","N14","N15",4,1,2,2,2,3,1,1],["E069","N14","N16",8,7,1,3,3,4,3,1],["E070","N14","N17",39,5,3,5,3,5,0,3],["E071","N14","N18",8,7,4,3,0,7,1,5],["E072","N14","N19",30,7,5,5,1,3,0,1],["E073","N14","N20",19,6,1,3,0,4,3,3],["E074","N15","N16",37,7,2,3,1,7,2,6],["E075","N15","N17",9,4,4,5,3,3,1,2],["E076","N15","N18",48,6,1,5,0,7,2,5],["E077","N15","N20",11,1,2,4,0,7,6,4],["E078","N15","N21",47,4,7,5,0,5,0,4],["E079","N16","N17",11,4,5,4,0,3,0,1],["E080","N16","N20",22,7,4,5,1,6,3,1],["E081","N16","N21",27,3,1,1,1,3,1,2],["E082","N16","N23",28,6,4,4,1,5,4,4],["E083","N17","N18",10,3,2,4,2,4,3,1],["E084","N17","N19",25,7,6,4,0,7,2,3],["E085","N17","N20",35,5,4,4,2,7,5,4],["E086","N17","N21",9,4,7,5,1,6,4,2],["E087","N17","N22",27,4,5,3,0,7,3,3],["E088","N17","N24",43,5,6,2,3,3,2,1],["E089","N18","N19",35,1,5,1,0,3,2,2],["E090","N18","N21",15,4,7,1,2,3,2,2],["E091","N18","N24",9,7,2,4,2,7,5,2],["E092","N19","N20",39,6,4,2,2,3,1,2],["E093","N19","N22",32,3,1,5,1,3,1,2],["E094","N19","N23",40,5,6,5,0,4,0,2],["E095","N19","N26",14,7,5,4,0,5,0,3],["E096","N20","N21",43,2,6,4,0,7,3,4],["E097","N20","N22",34,5,3,2,1,7,2,4],["E098","N20","N23",3,6,7,4,1,3,0,1],["E099","N21","N22",8,2,3,1,3,6,0,5],["E100","N21","N23",13,6,2,1,0,5,2,3],["E101","N21","N24",13,7,7,3,3,3,0,2],["E102","N21","N25",8,3,1,2,2,7,3,5],["E103","N21","N27",44,3,2,5,0,6,1,5],["E104","N22","N23",3,1,2,4,0,6,5,5],["E105","N22","N24",5,7,6,1,0,5,2,2],["E106","N22","N25",27,5,6,3,1,4,2,2],["E107","N22","N26",14,1,6,5,1,6,1,5],["E108","N22","N28",4,1,4,4,0,6,2,5],["E109","N22","N29",34,1,4,2,2,5,2,2],["E110","N23","N24",36,1,4,2,0,5,0,4],["E111","N23","N26",4,4,1,5,1,4,2,2],["E112","N23","N28",31,6,6,1,3,5,0,2],["E113","N23","N29",14,3,7,3,2,3,2,1],["E114","N23","N30",45,4,7,2,1,7,4,5],["E115","N24","N25",27,6,2,4,1,4,3,3],["E116","N24","N27",18,6,6,2,1,5,4,2],["E117","N24","N29",46,2,6,2,0,7,0,5],["E118","N25","N26",32,3,7,1,3,7,6,4],["E119","N25","N27",34,7,3,3,1,5,4,3],["E120","N25","N29",6,6,3,5,2,3,0,2],["E121","N25","N31",5,3,5,1,1,3,2,1],["E122","N26","N27",8,6,4,3,2,4,3,2],["E123","N26","N28",10,1,7,1,3,4,3,1],["E124","N26","N29",32,3,6,3,1,7,3,3],["E125","N26","N30",16,1,3,1,0,4,1,1],["E126","N26","N31",29,2,7,2,3,7,0,2],["E127","N26","N32",35,7,1,2,1,3,0,2],["E128","N26","N33",36,6,1,4,1,5,2,1],["E129","N27","N28",17,3,1,1,3,7,4,3],["E130","N27","N29",30,7,1,4,1,4,1,1],["E131","N27","N30",41,7,3,5,0,7,5,5],["E132","N27","N32",17,4,7,2,1,6,0,4],["E133","N27","N33",35,6,7,1,3,3,1,2],["E134","N27","N34",43,4,4,3,3,3,2,1],["E135","N28","N29",6,7,6,1,1,5,2,2],["E136","N28","N30",13,6,3,1,0,3,2,2],["E137","N28","N31",14,4,5,5,0,4,1,3],["E138","N28","N32",28,7,1,3,2,5,0,2],["E139","N28","N33",29,7,5,1,1,7,4,2],["E140","N28","N35",18,1,4,4,1,7,0,2],["E141","N29","N30",4,6,6,5,2,4,3,1],["E142","N29","N31",39,5,3,3,1,3,2,1],["E143","N29","N32",13,7,3,3,0,3,0,1],["E144","N29","N33",12,2,3,1,1,4,1,1],["E145","N29","N34",20,2,6,3,2,6,1,3],["E146","N30","N31",15,2,7,4,1,5,1,3],["E147","N30","N32",33,5,3,1,3,3,0,1],["E148","N30","N34",49,5,7,2,2,3,2,2],["E149","N30","N35",7,1,1,3,1,6,1,2],["E150","N30","N36",14,2,2,3,3,4,0,3],["E151","N31","N32",8,7,4,2,2,3,2,1],["E152","N31","N34",31,7,5,2,3,5,1,3],["E153","N31","N35",43,3,4,4,1,7,4,6],["E154","N31","N36",33,6,3,2,2,4,3,1],["E155","N32","N33",3,1,1,4,2,6,0,5],["E156","N32","N34",10,1,4,1,2,6,5,2],["E157","N32","N36",3,2,5,3,2,6,1,4],["E158","N32","N37",34,1,2,4,2,7,4,1],["E159","N32","N38",42,1,2,3,3,4,2,2],["E160","N32","N39",32,5,7,5,1,5,3,2],["E161","N33","N34",40,5,6,5,2,3,2,2],["E162","N33","N37",10,1,4,1,3,5,4,1],["E163","N33","N38",48,4,7,4,1,7,3,6],["E164","N33","N39",19,3,7,3,1,4,1,1],["E165","N33","N40",32,4,1,1,0,7,2,3],["E166","N34","N35",12,3,7,1,2,7,3,1],["E167","N34","N37",46,3,4,4,1,6,3,1],["E168","N34","N38",41,6,3,3,1,3,1,1],["E169","N34","N39",22,1,1,2,1,7,2,5],["E170","N34","N40",13,2,6,5,2,4,3,3],["E171","N34","N41",37,7,5,4,3,4,3,1],["E172","N35","N36",5,6,1,4,1,3,2,1],["E173","N35","N37",9,4,6,4,2,4,2,2],["E174","N35","N38",22,5,1,1,3,7,4,4],["E175","N35","N39",21,1,2,5,1,7,3,4],["E176","N35","N40",49,6,5,3,1,4,1,1],["E177","N35","N41",12,6,4,2,1,3,2,1],["E178","N35","N42",29,4,5,3,1,6,1,1],["E179","N36","N37",22,5,1,5,3,3,1,1],["E180","N36","N38",49,6,1,4,2,7,6,5],["E181","N36","N39",26,1,6,2,2,6,3,4],["E182","N36","N40",35,7,7,5,1,4,1,1],["E183","N36","N41",46,6,7,4,2,4,3,2],["E184","N36","N42",41,6,5,2,2,6,2,4],["E185","N37","N38",8,3,1,2,2,7,6,5],["E186","N37","N40",3,3,5,3,3,3,0,1],["E187","N37","N42",29,6,4,4,2,4,2,1],["E188","N37","N43",14,6,5,3,2,6,3,3],["E189","N37","N44",16,4,7,2,1,7,6,5],["E190","N38","N39",40,5,4,4,0,3,2,2],["E191","N38","N40",33,4,1,3,2,4,0,3],["E192","N38","N41",41,6,6,1,1,5,2,3],["E193","N39","N40",4,2,1,1,3,6,4,2],["E194","N39","N42",9,2,1,3,3,6,1,1],["E195","N39","N44",8,4,3,3,2,5,3,4],["E196","N39","N45",44,3,3,5,0,3,1,2],["E197","N39","N46",48,6,2,5,1,4,0,2],["E198","N40","N41",35,1,4,5,1,5,2,2],["E199","N40","N45",17,1,2,2,1,5,1,1],["E200","N40","N47",12,2,5,4,2,4,3,1],["E201","N41","N42",38,2,1,5,0,3,2,2],["E202","N41","N44",49,4,6,5,2,5,1,3],["E203","N41","N45",13,3,7,1,1,5,0,1],["E204","N41","N46",46,2,5,2,2,7,2,4],["E205","N41","N47",5,4,7,5,3,6,5,3],["E206","N42","N43",49,4,2,4,3,6,3,1],["E207","N42","N45",43,4,1,3,1,4,2,2],["E208","N42","N46",8,6,6,4,1,6,2,4],["E209","N42","N47",24,3,4,4,1,3,0,1],["E210","N43","N44",10,7,7,2,0,3,1,1],["E211","N43","N45",15,1,1,5,3,4,2,2],["E212","N43","N46",6,3,3,5,0,5,4,1],["E213","N43","N48",13,1,4,2,0,5,0,3],["E214","N44","N45",36,5,5,5,1,3,0,1],["E215","N44","N46",34,6,3,3,1,3,2,1],["E216","N44","N47",4,4,2,3,2,4,3,1],["E217","N45","N46",5,5,3,4,1,3,2,2],["E218","N45","N47",29,2,7,2,2,4,1,3],["E219","N45","N48",46,4,2,3,0,7,1,1],["E220","N46","N47",30,6,2,5,1,5,1,1],["E221","N46","N48",3,5,2,3,3,4,2,2],["E222","N47","N48",48,6,5,2,3,6,2,1]],"checkpoints":["N15","N32"],"energy":48,"risk":32,"deadline":102,"permit_color":2,"permit_discount":17,"change_fee":5}}]}
````

### `notes/note02.pt`

````text
{"note":2,"description":"The instrument follows exact fixed-point mechanics: on tick t, update `v=v+impulse[t]-floor(x/d)` then `x=x+v`. Its secondary sensor samples positions after updates, but the recorded tick has an unknown constant shift k: a record labeled t measures physical tick t+k. A sensor reading is `gain*x+bias`; six readings were replaced by arbitrary different values. The terminal physical position is trusted. All unknown integer bounds and admissible gains appear in the file. Recover the initial state, divisor, terminal velocity, clock shift, sensor gain and bias, and the false readings.\n\nCanonical answer: `initial_x,initial_v,d,final_v,k,gain,bias|` followed by the six corrupted recorded ticks sorted numerically, comma-separated.","evidence":[{"name":"sensor.json","json":{"impulses":[10,-11,26,27,33,-20,-18,-2,33,37,-30,27,-2,35,-38,-14,31,26,9,-42,26,-45,-37,-26,6,31,18,13,-18,37,38,11,-23,32,5,-24,13,3,-36,-24,36,39,-9,-28,7,-37,29,-36,-3,0,-37,-4,35,-25,11,-37,-26,-5,-14,-33,23,18,32,44,39,-4,42,-1,-20,-3,6,6,-16,3,41,40,-34,7,8,-16,-3,-30,-18,36,37,-5,-35,-18,11,-10,12,8,6,0,-19,41,-17,-23,25,2,43,-5,5,17,-41,-39,0,-37,36,3,26,-45,5,-8,14,30,-11,-40,-18,25,-45,-35,28,-10,-13,-6,0,13,25,24,-2,-42,-21,-5,30,-28],"final_position":-554,"final_velocity_bounds":[-460,460],"initial_x_bounds":[-150,150],"initial_v_bounds":[-50,50],"divisors":[12,48],"clock_shifts":[-3,3],"gain_options":[2,3,5],"bias_bounds":[-600,600],"corrupt_count":6,"readings":[{"tick":44,"sensor":-21},{"tick":68,"sensor":3177},{"tick":48,"sensor":-2400},{"tick":84,"sensor":-2592},{"tick":116,"sensor":3811},{"tick":40,"sensor":1695},{"tick":96,"sensor":2160},{"tick":32,"sensor":-273},{"tick":16,"sensor":333},{"tick":60,"sensor":54},{"tick":124,"sensor":747},{"tick":64,"sensor":2100},{"tick":36,"sensor":2190},{"tick":108,"sensor":-3279},{"tick":76,"sensor":3572},{"tick":28,"sensor":-1977},{"tick":12,"sensor":549},{"tick":112,"sensor":-1851},{"tick":92,"sensor":2340},{"tick":8,"sensor":114},{"tick":104,"sensor":-5201},{"tick":52,"sensor":-3528},{"tick":128,"sensor":-1899},{"tick":120,"sensor":2238},{"tick":88,"sensor":300},{"tick":20,"sensor":-279},{"tick":56,"sensor":-2058},{"tick":72,"sensor":3469},{"tick":100,"sensor":-237},{"tick":24,"sensor":-1325},{"tick":80,"sensor":-3378}]}}]}
````

### `notes/note03.pt`

````text
{"note":3,"description":"Reconstruct a 24-by-24 nonogram. Runs describe positive lengths of consecutive filled cells, in order, separated by at least one empty cell. A null is an erased positive run length. Every line retains its total filled-cell count. Seven rows and seven columns have two missing run lengths each. The four quadrant counts are in top-left, top-right, bottom-left, bottom-right order. Two additional counts are the main and anti-diagonals. All remaining clues and counts are exact. The combined constraints establish a unique board.\n\nCanonical answer: 576 binary digits, row-major, 1 for filled and 0 for empty.","evidence":[{"name":"damaged-clues.json","json":{"size":24,"rows":[{"runs":[1,4,1,2,1,3,1],"total":13},{"runs":[1,1,1,1,2,3,1,2],"total":12},{"runs":[3,3,1,1,4,1],"total":13},{"runs":[4,1,2,null,null,3],"total":13},{"runs":[1,1,1,2,2,3,1,2],"total":13},{"runs":[2,3,4,3],"total":12},{"runs":[3,1,2,1,1,2,1,1],"total":12},{"runs":[1,1,3,1,1,1,2,2],"total":12},{"runs":[1,3,1,1,1,1,2,1],"total":11},{"runs":[2,1,1,2,1,1,2],"total":10},{"runs":[1,1,4,3,3],"total":12},{"runs":[1,1,3,1,2,1,2],"total":11},{"runs":[1,null,3,2,null,2,2],"total":16},{"runs":[2,1,1,2,1,2,1,2,2],"total":14},{"runs":[null,1,1,null,2,3],"total":9},{"runs":[1,4,1,1,1,3],"total":11},{"runs":[4,2,2,1,1,3],"total":13},{"runs":[2,4,1,8,1,2],"total":18},{"runs":[1,1,3,2,2,3,1],"total":13},{"runs":[3,2,2,1,1,1,1],"total":11},{"runs":[2,1,5,null,1,null,1,1],"total":14},{"runs":[1,3,null,1,2,3,null,2],"total":14},{"runs":[3,null,null,1,4,1],"total":13},{"runs":[1,4,null,1,null,1,1],"total":11}],"columns":[{"runs":[1,3,4,6,1,1],"total":16},{"runs":[3,1,1,1,3,2],"total":11},{"runs":[1,null,1,3,null],"total":12},{"runs":[1,1,1,1,2,null,2,null],"total":11},{"runs":[3,1,null,1,1,1,null],"total":12},{"runs":[1,1,3,1,4,1,1,1,1],"total":14},{"runs":[3,1,2,3,4],"total":13},{"runs":[2,null,5,3,1,null],"total":13},{"runs":[2,1,2,2,1,1,1,1,1,2],"total":14},{"runs":[2,3,1,4],"total":10},{"runs":[2,1,1,3,2,3,2],"total":14},{"runs":[1,1,1,2,2,1,3,1],"total":12},{"runs":[1,null,1,1,null,1,2],"total":8},{"runs":[2,2,4,3,5],"total":16},{"runs":[null,null,3,1,1],"total":8},{"runs":[5,1,1,4,4,1],"total":16},{"runs":[3,1,null,null,2],"total":15},{"runs":[2,1,1,3,1,5],"total":13},{"runs":[1,1,4,2,2,3,3],"total":16},{"runs":[2,1,3,1,1,1,1],"total":10},{"runs":[1,1,2,1,1,1,4,1],"total":12},{"runs":[1,2,1,1,2,2,2],"total":11},{"runs":[2,1,1,6,2,2],"total":14},{"runs":[1,2,2,1,1,1,1,1],"total":10}],"quadrants":[72,72,80,77],"diagonals":[13,10]}}]}
````

### `notes/note04.pt`

````text
{"note":4,"description":"Fourteen tasks must be performed by seven fictional crews, exactly two tasks per crew, in chosen order. Every task is executed exactly once. The first task begins at max(job earliest, crew ready + initial travel). Its finishing time is start plus duration. The second task begins at max(second earliest, first finish + ordered transfer time). A task must finish by its latest_finish. Fees are crew/job-specific, and null means forbidden. An equipment-marked task reserves the single shared rig at every integer time in [start,finish); rig reservations may never overlap between crews. Start times follow these earliest-start formulas, with no discretionary waiting. Total cost = both fees + the ordered transfer fee + initial travel time times travel_charge, summed across crews. Minimize cost, breaking ties by the lexicographically smallest ordered-pair vector in crew ID order.\n\nCanonical answer: `C00:Jxx>Jyy|C01:Jxx>Jyy|...|C06:Jxx>Jyy|total-cost`, without spaces.","evidence":[{"name":"schedule.json","json":{"jobs":[{"id":"J00","earliest":6,"latest_finish":24,"duration":4,"equipment":false},{"id":"J01","earliest":1,"latest_finish":10,"duration":5,"equipment":true},{"id":"J02","earliest":9,"latest_finish":27,"duration":4,"equipment":true},{"id":"J03","earliest":3,"latest_finish":18,"duration":4,"equipment":false},{"id":"J04","earliest":12,"latest_finish":25,"duration":4,"equipment":true},{"id":"J05","earliest":7,"latest_finish":18,"duration":5,"equipment":false},{"id":"J06","earliest":5,"latest_finish":14,"duration":4,"equipment":false},{"id":"J07","earliest":28,"latest_finish":43,"duration":5,"equipment":true},{"id":"J08","earliest":25,"latest_finish":44,"duration":2,"equipment":false},{"id":"J09","earliest":33,"latest_finish":54,"duration":4,"equipment":false},{"id":"J10","earliest":29,"latest_finish":50,"duration":4,"equipment":true},{"id":"J11","earliest":26,"latest_finish":40,"duration":3,"equipment":false},{"id":"J12","earliest":21,"latest_finish":32,"duration":2,"equipment":false},{"id":"J13","earliest":21,"latest_finish":37,"duration":5,"equipment":true}],"crews":[{"id":"C00","ready":7},{"id":"C01","ready":3},{"id":"C02","ready":2},{"id":"C03","ready":3},{"id":"C04","ready":6},{"id":"C05","ready":3},{"id":"C06","ready":0}],"fees":[[1863,1221,1060,null,866,null,693,1926,null,628,1328,1444,733,439],[238,1008,471,468,634,532,1962,814,null,425,1428,1240,228,1074],[1351,1509,1482,1550,1543,1656,null,1529,291,1058,null,1000,595,1784],[1434,1585,1005,1354,744,null,372,1950,null,842,267,1653,957,236],[1110,1088,464,null,1896,1034,783,1491,null,null,1903,586,1846,1729],[null,null,624,1468,627,756,228,202,null,null,1555,594,1401,1004],[421,167,353,788,724,828,1895,939,1680,1145,571,922,null,null]],"initial_travel":[[3,1,5,4,5,3,1,7,4,6,2,7,8,5],[9,7,5,3,2,4,6,1,3,1,3,2,9,5],[9,1,4,1,3,9,1,9,8,2,2,9,6,5],[5,6,4,4,4,9,2,5,2,6,3,4,5,5],[4,3,6,1,1,1,9,8,2,9,7,2,6,9],[5,6,1,1,5,7,3,1,4,9,2,2,6,4],[3,2,7,8,3,4,1,6,3,4,2,7,6,9]],"transfer_time":[[7,8,9,5,7,2,3,6,5,2,7,9,10,10],[6,7,8,4,4,10,3,6,11,10,5,5,7,11],[6,6,6,7,11,10,9,9,4,9,2,7,6,5],[2,2,5,8,9,4,10,3,5,3,6,11,6,7],[6,10,2,4,7,9,10,3,5,11,8,6,5,10],[4,9,7,8,7,7,4,7,10,2,7,7,4,8],[8,3,7,6,11,3,5,10,10,8,4,4,6,6],[3,6,4,8,4,9,9,3,2,3,10,9,5,11],[2,7,6,11,3,11,4,3,11,6,9,4,11,11],[2,3,4,7,9,9,4,2,10,5,8,11,3,11],[11,11,10,8,4,9,11,10,2,9,8,2,9,6],[2,8,7,3,4,6,7,5,9,3,11,4,5,6],[5,11,7,10,3,7,8,9,3,11,8,6,10,3],[4,11,4,11,5,9,4,3,3,3,3,6,3,5]],"transfer_fee":[[553,339,701,725,268,471,328,588,233,587,309,20,693,413],[358,476,346,784,762,153,113,84,327,654,439,183,165,505],[232,663,262,170,395,170,769,67,141,34,345,375,355,566],[108,620,721,273,398,756,425,619,41,664,517,421,224,267],[695,462,352,35,403,476,441,605,63,462,537,451,790,273],[495,672,316,661,603,486,82,468,430,133,45,501,645,107],[21,267,340,115,645,179,554,361,694,193,148,534,490,35],[780,776,586,101,621,507,515,650,224,207,568,648,57,240],[777,46,257,399,435,349,308,551,579,93,238,554,190,398],[477,404,647,559,375,516,158,744,327,649,534,62,518,492],[557,118,696,293,758,283,653,695,704,67,717,246,489,251],[595,135,404,792,106,336,223,225,33,169,480,212,37,336],[197,193,539,152,438,738,669,601,410,685,243,782,444,267],[300,284,576,422,580,740,569,587,270,795,388,646,397,36]],"travel_charge":18}}]}
````

### `notes/note05.pt`

````text
{"note":5,"description":"An 8-by-8 grid uses every digit 1 through 8 exactly once per row and column. Cells are numbered row-major from zero. Each cage lists its member cells and their exact sum; repeats inside a cage are permitted when they do not violate row/column uniqueness. The sparse givens list cell indices and digits. Establish the unique complete grid.\n\nCanonical answer: 64 digits, row-major, no separators.","evidence":[{"name":"cages.json","json":{"size":8,"cages":[{"cells":[63,62,61],"sum":11},{"cells":[13,21,5,4],"sum":22},{"cells":[60,52,44,59],"sum":18},{"cells":[14,22,15,7],"sum":24},{"cells":[40,41,42],"sum":13},{"cells":[3,2],"sum":9},{"cells":[25,33,17],"sum":14},{"cells":[9,1,10,11],"sum":15},{"cells":[19,27,26],"sum":9},{"cells":[31,39,47],"sum":15},{"cells":[48,49,50],"sum":14},{"cells":[12,20,28,36],"sum":15},{"cells":[56,57,58],"sum":13},{"cells":[51,43,35,34],"sum":21},{"cells":[37,29,45,30],"sum":18},{"cells":[8,16],"sum":8},{"cells":[53,54,55],"sum":12},{"cells":[46,38],"sum":9},{"cells":[24,32],"sum":15},{"cells":[6],"sum":4},{"cells":[0],"sum":1},{"cells":[23],"sum":1},{"cells":[18],"sum":7}],"givens":[[16,6],[29,6],[1,3],[21,8],[33,2],[53,7],[8,2],[10,4],[41,7],[35,1],[0,1],[27,4],[19,2],[3,7],[34,6],[18,7],[57,1],[43,6]]}}]}
````

### `notes/note07.pt`

````text
{"note":7,"description":"Move exactly the specified number of integral units through a fictional directed pipe network, from node zero to the last node. Each pipe record is `[id,from,to,capacity,cost_per_unit]`. Flow conservation applies to every intermediate node. Minimize total cost without exceeding capacities. The costs include fixed per-edge precision suffixes, chosen so the intended optimum is unique.\n\nCanonical answer: total cost, `|`, every positive-flow pipe as `id:amount` sorted by ID and joined by commas. Omit zero-flow pipes.","evidence":[{"name":"reservoir.json","json":{"nodes":31,"edges":[["P000",0,1,12,4594953],["P001",0,2,21,4060471],["P002",0,4,28,4499415],["P003",0,5,13,4244945],["P004",0,8,27,3647698],["P005",1,2,16,2509887],["P006",1,3,28,3254811],["P007",1,5,9,544316],["P008",1,8,14,2644069],["P009",1,9,24,2979674],["P010",2,3,18,4234506],["P011",2,4,27,996752],["P012",2,6,14,767469],["P013",2,8,23,1411290],["P014",2,9,15,582325],["P015",2,10,24,3051543],["P016",3,4,13,232415],["P017",3,5,28,674699],["P018",3,6,23,3205126],["P019",3,7,24,4407438],["P020",3,8,12,893362],["P021",3,9,22,4802186],["P022",3,10,24,2657024],["P023",4,5,12,977085],["P024",4,7,25,3232853],["P025",4,10,22,3921449],["P026",5,6,15,4022595],["P027",5,8,11,1469005],["P028",5,10,16,2575152],["P029",5,12,14,2603929],["P030",5,13,23,1228001],["P031",6,7,10,1751692],["P032",6,8,22,2521851],["P033",6,12,11,2615803],["P034",7,8,28,3626033],["P035",7,11,21,2927313],["P036",8,9,16,1995910],["P037",8,12,19,285456],["P038",8,16,27,187880],["P039",9,10,27,1069164],["P040",9,12,10,1436884],["P041",9,13,22,1031407],["P042",9,14,14,576514],["P043",9,15,25,330489],["P044",9,17,22,2407231],["P045",10,11,23,4596655],["P046",10,15,8,4214387],["P047",10,18,23,2348205],["P048",11,12,21,808397],["P049",11,13,21,501557],["P050",11,17,11,2076838],["P051",11,18,18,541606],["P052",11,19,11,556578],["P053",12,13,16,4080551],["P054",12,14,13,1355505],["P055",12,15,11,3463824],["P056",12,17,9,3910712],["P057",13,14,9,3516471],["P058",13,17,26,267905],["P059",13,18,28,3066124],["P060",13,19,18,4922270],["P061",13,21,15,4504452],["P062",14,15,26,1554559],["P063",14,16,17,2026833],["P064",14,17,27,1662923],["P065",14,19,15,1002595],["P066",14,21,11,1760639],["P067",15,16,20,4472992],["P068",15,17,13,286786],["P069",15,18,23,3832515],["P070",16,17,11,3173885],["P071",16,18,16,4851808],["P072",16,19,20,582232],["P073",16,20,18,4123185],["P074",16,21,9,4560162],["P075",16,23,14,989524],["P076",16,24,15,4455500],["P077",17,18,11,3257692],["P078",17,21,19,3346318],["P079",18,19,11,3492564],["P080",18,20,24,2765632],["P081",18,23,9,961733],["P082",18,24,8,378880],["P083",18,25,17,421122],["P084",18,26,21,4156633],["P085",19,20,22,1443354],["P086",19,21,16,3097116],["P087",19,22,11,4465609],["P088",19,26,13,3259155],["P089",19,27,18,1098952],["P090",20,21,14,2166485],["P091",20,22,10,2397140],["P092",20,24,15,3530157],["P093",20,27,24,1453021],["P094",21,22,19,3876233],["P095",21,24,26,3133949],["P096",21,29,10,262814],["P097",22,23,23,1477810],["P098",22,26,26,1645758],["P099",22,27,11,739329],["P100",22,30,12,4285595],["P101",23,24,17,1805487],["P102",23,26,17,612587],["P103",23,29,12,2093720],["P104",24,25,26,1910636],["P105",24,26,19,3376524],["P106",24,27,15,2508959],["P107",24,28,18,2277735],["P108",24,30,20,669363],["P109",25,26,16,817433],["P110",25,29,10,4347412],["P111",25,30,11,408511],["P112",26,27,26,3831034],["P113",26,28,9,1488890],["P114",26,30,24,3618085],["P115",27,28,11,3199742],["P116",27,29,13,3273834],["P117",28,29,8,612898],["P118",29,30,22,4398190]],"demand":21}}]}
````

### `notes/note08.pt`

````text
{"note":8,"description":"A fictional inventory records two exact integer measurements per object, together with a class label. A surviving audit provides total mass, total flux, and exact count from each of the five classes for the selected shipment. Identify the unique subset matching all constraints.\n\nCanonical answer: selected object IDs sorted ascending and comma-separated.","evidence":[{"name":"inventory.json","json":{"items":[{"id":"M21","mass":58563592279,"flux":16235080064,"class":1},{"id":"M28","mass":63923230178,"flux":24277724310,"class":3},{"id":"M11","mass":37606685200,"flux":435620381,"class":1},{"id":"M32","mass":39003638468,"flux":3820032636,"class":2},{"id":"M30","mass":56228878146,"flux":24292581615,"class":0},{"id":"M24","mass":35235655041,"flux":39435235803,"class":4},{"id":"M31","mass":41021719374,"flux":28323710728,"class":1},{"id":"M18","mass":19004984599,"flux":46633161740,"class":3},{"id":"M04","mass":47532510768,"flux":47695218733,"class":4},{"id":"M35","mass":52249087252,"flux":39513559774,"class":0},{"id":"M10","mass":17251187920,"flux":4385521411,"class":0},{"id":"M02","mass":32492420403,"flux":3801166723,"class":2},{"id":"M34","mass":53712596566,"flux":18738811955,"class":4},{"id":"M26","mass":19041233053,"flux":47959223626,"class":1},{"id":"M23","mass":50145777881,"flux":53903007484,"class":3},{"id":"M22","mass":45985361228,"flux":6780769281,"class":2},{"id":"M03","mass":16482641097,"flux":20299330901,"class":3},{"id":"M29","mass":49236266837,"flux":25573569022,"class":4},{"id":"M00","mass":62597258498,"flux":32880925927,"class":0},{"id":"M08","mass":31710289968,"flux":18887195812,"class":3},{"id":"M27","mass":1277455333,"flux":11068491972,"class":2},{"id":"M17","mass":50405100210,"flux":26890630145,"class":2},{"id":"M19","mass":36187838910,"flux":18397077334,"class":4},{"id":"M06","mass":29059275793,"flux":10208023631,"class":1},{"id":"M15","mass":8185255768,"flux":18036551313,"class":0},{"id":"M07","mass":1711916753,"flux":40349598371,"class":2},{"id":"M13","mass":21177902754,"flux":57750102035,"class":3},{"id":"M33","mass":58880791002,"flux":27891581588,"class":3},{"id":"M14","mass":62085659944,"flux":57073601505,"class":4},{"id":"M05","mass":42225647743,"flux":56164581387,"class":0},{"id":"M09","mass":44233174618,"flux":62740164427,"class":4},{"id":"M16","mass":62206421874,"flux":68127783673,"class":1},{"id":"M25","mass":16764838341,"flux":53650862071,"class":0},{"id":"M12","mass":42950606176,"flux":36755017201,"class":2},{"id":"M01","mass":36506668581,"flux":37134196228,"class":1},{"id":"M20","mass":47694595705,"flux":49756940230,"class":0}],"total_mass":601430963964,"total_flux":440843854120,"class_counts":[3,1,6,6,1]}}]}
````

### `notes/note09.pt`

````text
{"note":9,"description":"Two anonymous fictional registries describe the same 23 objects. Each left record has five canonical integer channels. The right registry applies an unknown axis permutation, independent signs and fixed offsets, then corrupts one arbitrary channel of each record. Two calibration vectors are additionally damaged. Infer the axis transform and uniquely match records by agreement on the other four channels.\n\nCanonical answer: sorted left records as `leftID:rightID`, comma-separated.","evidence":[{"name":"left-register.json","json":{"records":[{"id":"XMJA6Y8","signature":[15425,36766,24924,14759,32338]},{"id":"6EFZTV9","signature":[37465,52902,13992,55780,16942]},{"id":"2ATFMHE","signature":[22755,58774,54466,56756,43297]},{"id":"Y2K9UGR","signature":[24823,9131,18626,39191,43407]},{"id":"2TC3HQ7","signature":[32697,45869,9590,12438,19308]},{"id":"HJ9ECEW","signature":[36779,37351,26755,38232,28350]},{"id":"Y7D3CDZ","signature":[48432,16881,53813,18864,12387]},{"id":"5SDQZ6Z","signature":[30359,13735,5967,26606,21246]},{"id":"85CFWGK","signature":[59299,33007,41702,49317,3341]},{"id":"3KPDAU5","signature":[57497,29732,37422,57432,35495]},{"id":"RJ4SU4T","signature":[43593,59121,46515,29188,25138]},{"id":"L3SSBCA","signature":[31927,32777,5272,48579,25913]},{"id":"79YFDMA","signature":[35206,51065,50548,21498,56735]},{"id":"9V8Y6AR","signature":[7755,12079,20560,33366,53376]},{"id":"XGA7SNT","signature":[16649,59783,18346,22053,46826]},{"id":"QYKT6BA","signature":[41783,38586,23785,38146,9086]},{"id":"ZL3WBVS","signature":[47620,56200,24154,14456,37366]},{"id":"W7DTXWQ","signature":[51558,50311,19701,56626,42077]},{"id":"WSUB3YM","signature":[33176,20043,31091,4505,57852]},{"id":"F69ZPAF","signature":[47178,45254,30121,24223,55426]},{"id":"J5BHWFM","signature":[51325,49573,43621,17103,49070]},{"id":"HS2GJVF","signature":[54077,49285,26106,16707,18641]},{"id":"BJQ49X4","signature":[57755,41772,48049,10933,17244]}]}},{"name":"right-register.json","json":{"records":[{"id":"HJS9YYY","signature":[32518,-19058,9386,-46111,59364]},{"id":"7HGUQWS","signature":[32997,-20727,30887,-20285,4523]},{"id":"NECDB3C","signature":[24644,-43157,27273,-9373,39209]},{"id":"2B59WHD","signature":[51146,-48820,43417,-36938,17121]},{"id":"9YB2CWX","signature":[53898,-18391,25902,-1144,16725]},{"id":"H2EJR5E","signature":[47441,-37116,27506,-56442,14474]},{"id":"6M4UGXE","signature":[48549,-25663,5068,-33019,48597]},{"id":"U243KNX","signature":[51379,-41827,19497,-50553,69024]},{"id":"274D46Y","signature":[41604,-8836,23581,-10853,38164]},{"id":"BXSRLLT","signature":[30180,-20996,5763,-13242,26624]},{"id":"NYB7KD2","signature":[70592,-16692,13788,-53144,55798]},{"id":"DBSPABM","signature":[22576,12370,54262,-59016,56774]},{"id":"QP2JLSJ","signature":[43414,-24888,55503,-59363,29206]},{"id":"QMA92Z8","signature":[35027,-56485,50344,-51307,48248]},{"id":"GA598B6","signature":[48253,-12137,53609,-2800,18882]},{"id":"P7V22BZ","signature":[16470,-46576,28059,-60025,22071]},{"id":"Z66BNK4","signature":[7576,-53126,20356,-12321,67389]},{"id":"XXRB7CP","signature":[59120,23118,41498,-33249,49335]},{"id":"JHBHL5Y","signature":[57318,-26860,37218,-29974,57450]},{"id":"HCP6UPQ","signature":[57576,12992,47845,-42014,10951]},{"id":"3X3BPA6","signature":[39674,-28100,26551,-37593,38250]},{"id":"6MKB75F","signature":[15246,15081,24720,-37008,14777]},{"id":"ECQF5NQ","signature":[46999,-55176,33209,-45496,24241]}],"calibration":[[[-741,995,-886,613,255],[-920,-5,-1090,-1237,631]],[[-712,908,-840,475,574],[-891,-324,-1044,-1150,493]],[[767,689,-297,427,-770],[588,1020,-501,-931,445]],[[-871,831,168,-352,717],[-1050,-167,-36,-1073,-334]],[[574,766,230,870,-324],[395,574,26,-1008,888]],[[477,928,233,147,-645],[298,895,29,-1170,165]],[[87,440,44,-861,-866],[-92,1116,-160,-682,-843]],[[961,-796,-287,-256,881],[782,-631,-491,554,-238]],[[760,-174,-364,-130,948],[581,-698,-568,-68,-112]],[[-302,-900,859,460,-925],[-481,1475,655,658,478]],[[476,-288,164,-452,-38],[297,288,-40,46,-434]],[[-210,562,-876,337,13],[-389,237,-1080,-804,355]],[[572,-498,808,-108,-18],[393,268,604,256,-90]]],"calibration_faults":2,"record_faults_per_signature":1}}]}
````

### `notes/note10.pt`

````text
{"note":10,"description":"Place eleven fictional instruments bijectively at eleven sites. The placement matrix records fixed instrument-site cost (null means forbidden). Pairwise interactions incur additional cost equal to the symmetric interaction coefficient multiplied by Manhattan distance between assigned sites; count each unordered pair once. Establish the unique optimum.\n\nCanonical answer: eleven zero-based assigned site indices in instrument order, comma-separated, `|` minimum decimal cost.","evidence":[{"name":"placement.json","json":{"sites":[[47,40],[21,35],[40,11],[31,12],[0,21],[45,27],[44,4],[21,48],[22,41],[30,21],[8,13]],"distance":[[0,31,36,44,66,15,39,34,26,36,66],[31,0,43,33,35,32,54,13,7,23,35],[36,43,0,10,50,21,11,56,48,20,34],[44,33,10,0,40,29,21,46,38,10,24],[66,35,50,40,0,51,61,48,42,30,16],[15,32,21,29,51,0,24,45,37,21,51],[39,54,11,21,61,24,0,67,59,31,45],[34,13,56,46,48,45,67,0,8,36,48],[26,7,48,38,42,37,59,8,0,28,42],[36,23,20,10,30,21,31,36,28,0,30],[66,35,34,24,16,51,45,48,42,30,0]],"placement":[[null,229,null,248,272,744,207,353,null,null,188],[null,null,null,null,726,85,null,343,670,382,137],[null,640,null,500,539,null,569,null,null,452,405],[632,null,753,280,723,373,169,694,739,null,727],[730,320,281,421,null,653,null,166,343,742,159],[null,426,140,758,714,411,270,309,null,null,314],[293,null,229,628,265,null,null,null,656,774,null],[391,null,null,324,null,null,null,261,567,289,701],[423,709,128,564,650,374,null,281,721,null,null],[null,null,434,307,null,283,440,526,773,null,179],[249,323,453,null,70,461,228,328,null,null,462]],"interaction":[[0,6,4,0,0,5,5,5,5,4,1],[6,0,2,6,3,1,5,4,0,0,1],[4,2,0,5,3,3,4,3,6,1,6],[0,6,5,0,0,3,2,3,6,0,6],[0,3,3,0,0,5,1,4,0,4,4],[5,1,3,3,5,0,0,0,6,0,2],[5,5,4,2,1,0,0,0,4,5,4],[5,4,3,3,4,0,0,0,0,2,5],[5,0,6,6,0,6,4,0,0,2,4],[4,0,1,0,4,0,5,2,2,0,1],[1,1,6,6,4,2,4,5,4,1,0]]}}]}
````

### `notes/note11.pt`

````text
{"note":11,"description":"Pack fifteen fictional cargo items into identical containers of given capacity. Incompatible item pairs cannot share a container. Minimize container count, then sort the zero-based item indices inside each container, sort container vectors lexicographically, and select the lexicographically smallest complete vector.\n\nCanonical answer: minimum count, `|`, comma-separated item indices in each container, containers separated by semicolons.","evidence":[{"name":"cargo.json","json":{"weights":[17,15,7,21,6,19,20,15,15,8,20,14,19,15,20],"capacity":35,"incompatibilities":[[0,5],[0,7],[0,8],[0,11],[1,2],[2,10],[3,6],[4,5],[4,7],[4,8],[6,7],[6,12],[8,9],[8,14],[10,12],[12,13]]}}]}
````

### `notes/note12.pt`

````text
{"note":12,"description":"Partition the fictional graph's vertices into two sets of eleven. Vertex zero lies on the left. Every quota group imposes its exact count of left vertices. Each weighted edge contributes its weight iff its endpoints are on opposite sides. Minimize the total cut weight, then choose the lexicographically smallest ascending left vertex vector among ties.\n\nCanonical answer: minimum cut cost, `|`, left vertex indices in ascending decimal comma-separated order.","evidence":[{"name":"partition.json","json":{"vertices":22,"left_size":11,"edges":[[0,5,47],[0,6,61],[0,8,36],[0,11,18],[0,15,65],[0,17,77],[0,19,29],[0,20,50],[0,21,65],[1,6,45],[1,8,34],[1,9,72],[1,16,61],[1,17,40],[1,20,72],[2,3,17],[2,4,37],[2,7,23],[2,9,74],[2,10,68],[2,15,45],[2,18,6],[2,19,52],[3,4,9],[3,5,46],[3,8,16],[3,10,16],[3,11,59],[3,12,2],[3,15,22],[3,17,73],[3,19,4],[3,21,61],[4,8,25],[4,10,10],[4,11,48],[4,14,77],[4,17,66],[4,18,32],[5,10,40],[5,11,46],[5,14,38],[5,19,39],[5,20,24],[6,7,1],[6,8,34],[6,15,46],[6,18,35],[6,19,55],[6,20,43],[7,9,35],[7,10,60],[7,12,8],[7,13,29],[7,18,55],[7,20,33],[7,21,14],[8,10,17],[8,12,2],[8,13,43],[8,14,21],[8,16,14],[8,20,72],[9,10,50],[9,11,24],[9,12,55],[9,14,76],[9,15,8],[9,18,75],[9,21,62],[10,11,3],[10,17,55],[10,18,76],[10,19,29],[10,21,31],[11,15,41],[11,16,33],[11,17,13],[11,18,78],[11,20,9],[11,21,6],[12,13,10],[12,15,57],[12,16,4],[12,17,73],[12,18,18],[12,19,36],[12,20,63],[13,14,13],[13,15,55],[13,18,28],[14,15,37],[14,17,9],[14,20,60],[14,21,25],[15,16,44],[15,20,61],[17,20,22],[18,21,61],[19,20,44],[19,21,22]],"quotas":[{"vertices":[15,19,17,14,12,4,18,2,3],"left_count":3},{"vertices":[15,21,13,4,7,14,19,16,20],"left_count":4},{"vertices":[9,20,18,13,7,17,14,15],"left_count":3},{"vertices":[7,13,6,12,14],"left_count":1},{"vertices":[20,8,21,6,13,16,0,10,2],"left_count":3}]}}]}
````

### `notes/note13.pt`

````text
{"note":13,"description":"A fictional convex 56-sided plate must be partitioned into triangles using noncrossing diagonals. Boundary segments are free; diagonal weights are supplied. Use exactly n-3 internal diagonals and minimize their sum. Resolve ties by lexicographic order of the sorted endpoint pairs.\n\nCanonical answer: optimum cost, `|`, all internal diagonals as `i-j`, sorted numerically by first then second endpoint, comma-separated.","evidence":[{"name":"polygon.json","json":{"vertices":56,"diagonal_cost":[[0,952,3718,3222,4328,3468,3154,339,1022,2858,4869,3227,2027,4829,1214,4451,3925,4499,3567,1181,2394,2536,2649,4165,2054,2355,1222,245,1958,467,2718,1624,517,4000,4660,2336,4233,924,847,3116,2636,4446,3186,2006,597,2863,3842,2523,1753,192,738,2914,1637,3788,316,4669],[952,0,4538,1477,1973,2589,4326,2576,2703,3063,2029,4032,3904,2603,4887,2837,3498,4438,1655,1923,4935,1560,2833,348,2681,3936,3664,709,3958,2284,4226,2830,1393,4303,1628,4280,1549,4791,4705,2908,2214,1448,3901,2661,1896,4473,1496,412,2079,1300,2091,1776,1153,4211,4785,4555],[3718,4538,0,2684,4023,2594,1592,3799,2710,2482,2722,435,4871,4604,138,1527,816,820,1245,960,4751,1400,3553,1911,4998,1269,179,3196,2183,2289,1958,4170,73,3037,1635,282,1941,2276,3332,247,4564,1707,4027,1129,1135,1527,2245,4027,2886,4826,3116,1522,1366,1680,3292,565],[3222,1477,2684,0,872,1307,418,1896,2460,4950,3047,1621,1583,2529,1238,682,3518,4419,1749,4539,994,1318,1621,3722,1004,4874,3824,28,1341,4686,3350,1183,840,4332,65,3602,4171,1957,3736,1258,4262,2188,4772,2766,3222,1379,1059,3217,1032,3242,2254,2349,2012,910,4354,2494],[4328,1973,4023,872,0,1983,69,2698,2908,165,3267,399,2114,3577,4995,702,913,3563,3192,4971,499,4543,4155,3930,2931,847,1659,3507,511,4588,1210,2168,1247,1496,2239,2318,343,4020,4623,589,739,1781,2309,1092,871,339,3524,2710,4160,2265,943,2441,3525,4919,1320,472],[3468,2589,2594,1307,1983,0,3649,3822,2714,1899,1807,3632,2243,2179,2221,2378,272,4814,960,2641,1202,517,417,3066,1306,221,4359,4017,3219,1180,76,3413,1490,3626,491,3845,4052,2347,1490,4644,1277,4532,3616,4165,2777,4810,22,3604,4727,2738,4929,4183,1420,2839,2657,3325],[3154,4326,1592,418,69,3649,0,4418,4178,1435,2070,1794,1740,2142,855,4468,2870,3225,4615,2395,448,944,3301,1183,1843,1014,703,4115,4232,3601,1270,3445,613,1013,337,189,789,3470,4264,3776,3660,3856,1227,4407,1592,1176,80,2940,3970,2834,3593,437,4202,4879,1527,1336],[339,2576,3799,1896,2698,3822,4418,0,552,3115,1124,3296,311,320,826,1178,3812,3107,3564,3227,1227,2869,646,4932,539,3127,3962,1655,1397,2270,162,3475,4541,1654,80,2569,2967,2254,1401,858,4328,2332,368,2197,970,2250,1890,457,1424,1997,904,1769,517,4322,229,1239],[1022,2703,2710,2460,2908,2714,4178,552,0,3824,2380,4898,3662,4280,308,2624,406,4665,2303,3499,2979,3410,3640,3281,3408,4459,551,930,3391,1295,3709,1089,3290,761,17,4208,2742,1285,4683,3497,2302,2923,369,359,3769,4926,3707,2256,2963,1206,2096,4884,301,2132,568,3382],[2858,3063,2482,4950,165,1899,1435,3115,3824,0,2418,647,929,4605,1562,3765,2286,951,3155,3236,553,3965,870,2619,3242,1917,2526,2917,3653,180,4847,2441,2522,684,4236,2273,446,1817,1072,2651,3837,3392,1682,4520,511,1533,317,3852,3820,4233,4031,2322,4114,2636,833,4494],[4869,2029,2722,3047,3267,1807,2070,1124,2380,2418,0,2313,1933,2878,3760,2493,3968,3523,3586,2248,4954,23,1606,2417,3980,3389,196,3670,3174,4384,3878,1904,4557,1185,4275,187,2698,4189,2674,2484,1549,403,2743,1156,2560,3915,2650,4941,430,1018,3148,2683,1807,2906,2348,4000],[3227,4032,435,1621,399,3632,1794,3296,4898,647,2313,0,3333,3170,303,148,2726,4157,2028,4041,3331,3175,2436,588,2632,2971,2135,4989,4426,3840,211,1610,2470,3353,4402,3559,117,4343,3045,2511,455,4837,4239,2081,4593,1393,1774,1339,3518,2696,2362,4225,1794,3807,2713,3496],[2027,3904,4871,1583,2114,2243,1740,311,3662,929,1933,3333,0,2900,184,888,1195,1082,185,1903,1787,2305,3812,3725,2429,4102,3885,1797,2955,4438,2296,414,4651,1740,749,741,4596,3235,2229,2232,385,4909,2825,3122,454,3650,4629,351,1704,3444,3110,1249,4889,2340,4131,3951],[4829,2603,4604,2529,3577,2179,2142,320,4280,4605,2878,3170,2900,0,4002,1530,4329,2949,4045,4904,2457,1895,3319,2098,1867,1040,2553,2294,4634,1564,133,4771,3753,4481,623,4098,1601,2284,4709,4340,4252,1735,1692,404,4209,3890,1254,138,57,4510,927,3334,4622,3790,1318,2606],[1214,4887,138,1238,4995,2221,855,826,308,1562,3760,303,184,4002,0,4651,4408,286,1364,97,604,1724,3384,1415,3359,4194,2000,4066,2169,1182,2728,1644,1068,4843,4869,4120,2428,3373,4225,3479,4445,2306,359,786,2522,443,1076,3902,14,3114,2971,670,1756,3830,4118,915],[4451,2837,1527,682,702,2378,4468,1178,2624,3765,2493,148,888,1530,4651,0,1921,3165,1093,693,3841,3877,1976,2745,376,317,3330,3761,4353,1157,2373,4509,4522,3704,2706,4479,3503,4223,4126,2697,4027,48,2156,1306,1832,513,3817,4553,3680,4460,3049,4891,3835,911,2045,2732],[3925,3498,816,3518,913,272,2870,3812,406,2286,3968,2726,1195,4329,4408,1921,0,560,1449,255,4716,3613,1302,2164,782,4494,4504,2668,2339,4950,1918,3846,3339,1189,917,3053,974,2275,3349,4141,2628,2422,3453,2996,4463,4307,4897,3288,2360,3134,4058,4007,4515,1618,1803,2405],[4499,4438,820,4419,3563,4814,3225,3107,4665,951,3523,4157,1082,2949,286,3165,560,0,2102,4728,1336,3476,3175,478,4818,4392,3698,3105,2643,292,313,2751,4665,278,1228,3293,2940,274,423,1735,845,4067,4007,3140,2457,4994,3456,4758,4080,2662,4209,3863,913,1631,2152,4503],[3567,1655,1245,1749,3192,960,4615,3564,2303,3155,3586,2028,185,4045,1364,1093,1449,2102,0,4083,3760,3743,1790,4559,662,1285,4117,2248,630,4086,3973,2717,4926,2135,3989,2796,1741,1818,2355,1665,2496,13,1434,578,3138,4366,511,1599,3482,2310,3810,4385,1391,3209,335,2086],[1181,1923,960,4539,4971,2641,2395,3227,3499,3236,2248,4041,1903,4904,97,693,255,4728,4083,0,4082,2292,2198,2400,1839,2610,2715,2359,4987,3428,392,826,3411,496,1089,4182,2437,3078,1601,3457,152,2674,3642,2366,2089,1910,1453,2238,1997,4514,2607,491,1022,1736,3785,2363],[2394,4935,4751,994,499,1202,448,1227,2979,553,4954,3331,1787,2457,604,3841,4716,1336,3760,4082,0,1088,2416,2479,1026,2933,4107,491,3308,4314,2692,2246,213,781,4447,4869,106,1103,1384,1337,243,4363,238,4915,3140,4665,67,4711,1605,3775,2558,1618,1367,120,723,516],[2536,1560,1400,1318,4543,517,944,2869,3410,3965,23,3175,2305,1895,1724,3877,3613,3476,3743,2292,1088,0,1700,4222,2359,79,2168,2683,1154,4013,223,1977,2692,20,4569,3008,4628,3055,3320,1047,4701,4902,2018,1326,3073,4187,3208,918,4160,4098,2062,4785,4626,1231,1355,3983],[2649,2833,3553,1621,4155,417,3301,646,3640,870,1606,2436,3812,3319,3384,1976,1302,3175,1790,2198,2416,1700,0,2354,2037,2247,1309,3187,4754,3458,4103,4615,4292,1056,1891,1448,4853,4441,3282,4734,3121,3450,1368,2635,2134,1935,3265,3306,2069,3787,2887,3908,2859,267,2032,4822],[4165,348,1911,3722,3930,3066,1183,4932,3281,2619,2417,588,3725,2098,1415,2745,2164,478,4559,2400,2479,4222,2354,0,1620,4565,3799,2770,4128,1791,1630,484,4522,4550,87,1710,3192,1582,3931,244,4685,2477,4388,3693,2414,2268,2088,3186,2124,431,281,334,1198,2146,3193,3334],[2054,2681,4998,1004,2931,1306,1843,539,3408,3242,3980,2632,2429,1867,3359,376,782,4818,662,1839,1026,2359,2037,1620,0,945,1456,4429,2328,3575,3325,2532,2848,677,2878,3788,4682,1794,4952,1712,1049,742,3338,99,3929,2126,1534,2191,796,1767,2003,2545,1146,4421,2129,2479],[2355,3936,1269,4874,847,221,1014,3127,4459,1917,3389,2971,4102,1040,4194,317,4494,4392,1285,2610,2933,79,2247,4565,945,0,384,2843,3958,86,4786,559,3361,408,2713,4846,3229,2888,3873,4644,3585,3666,4513,2198,2632,1076,38,3773,2848,1155,45,1677,2900,960,3795,497],[1222,3664,179,3824,1659,4359,703,3962,551,2526,196,2135,3885,2553,2000,3330,4504,3698,4117,2715,4107,2168,1309,3799,1456,384,0,3703,1337,3914,3641,2435,1227,3954,2375,3064,1116,2912,1506,2361,194,2878,480,2939,4752,2075,2249,1567,3964,2812,87,1288,4404,3180,1526,2692],[245,709,3196,28,3507,4017,4115,1655,930,2917,3670,4989,1797,2294,4066,3761,2668,3105,2248,2359,491,2683,3187,2770,4429,2843,3703,0,3107,2291,3474,800,1699,4404,4855,781,2337,681,288,1475,268,3867,3370,2228,3664,2488,2201,1688,1368,352,323,2849,1224,1585,307,1101],[1958,3958,2183,1341,511,3219,4232,1397,3391,3653,3174,4426,2955,4634,2169,4353,2339,2643,630,4987,3308,1154,4754,4128,2328,3958,1337,3107,0,2455,3028,3895,1671,1730,4437,4260,383,695,4107,4311,4863,1577,3154,2370,1605,45,284,3340,1275,1054,2513,3635,790,1835,2168,2570],[467,2284,2289,4686,4588,1180,3601,2270,1295,180,4384,3840,4438,1564,1182,1157,4950,292,4086,3428,4314,4013,3458,1791,3575,86,3914,2291,2455,0,3571,836,518,2400,3738,2076,611,4361,4462,1336,4514,1316,3449,3487,1551,1202,1951,2140,3673,1333,4965,4485,429,3537,4881,4483],[2718,4226,1958,3350,1210,76,1270,162,3709,4847,3878,211,2296,133,2728,2373,1918,313,3973,392,2692,223,4103,1630,3325,4786,3641,3474,3028,3571,0,3334,4679,1325,4660,956,4900,2491,2047,718,491,191,2540,3239,3529,3152,563,348,4268,2631,1882,1003,2074,4746,3002,562],[1624,2830,4170,1183,2168,3413,3445,3475,1089,2441,1904,1610,414,4771,1644,4509,3846,2751,2717,826,2246,1977,4615,484,2532,559,2435,800,3895,836,3334,0,2378,2839,840,3174,2834,4752,280,3732,710,1253,2762,3656,3595,114,1737,897,4550,1883,3308,4362,1607,3059,1987,1568],[517,1393,73,840,1247,1490,613,4541,3290,2522,4557,2470,4651,3753,1068,4522,3339,4665,4926,3411,213,2692,4292,4522,2848,3361,1227,1699,1671,518,4679,2378,0,1370,3497,3694,152,611,117,3436,1294,4131,2715,1887,3591,895,797,1832,3319,2551,2135,2003,4935,3972,1347,2434],[4000,4303,3037,4332,1496,3626,1013,1654,761,684,1185,3353,1740,4481,4843,3704,1189,278,2135,496,781,20,1056,4550,677,408,3954,4404,1730,2400,1325,2839,1370,0,693,4238,4734,4793,2826,1519,3809,370,2029,126,533,2265,1233,3097,2637,3764,915,2214,600,170,3464,3013],[4660,1628,1635,65,2239,491,337,80,17,4236,4275,4402,749,623,4869,2706,917,1228,3989,1089,4447,4569,1891,87,2878,2713,2375,4855,4437,3738,4660,840,3497,693,0,2991,4986,3256,1566,3581,628,3482,3236,4155,657,1935,3569,817,3042,1502,270,1191,1328,3371,1737,4649],[2336,4280,282,3602,2318,3845,189,2569,4208,2273,187,3559,741,4098,4120,4479,3053,3293,2796,4182,4869,3008,1448,1710,3788,4846,3064,781,4260,2076,956,3174,3694,4238,2991,0,1652,1578,453,3189,4758,770,4303,2209,535,843,840,3898,2628,4967,4613,2759,2871,4647,410,144],[4233,1549,1941,4171,343,4052,789,2967,2742,446,2698,117,4596,1601,2428,3503,974,2940,1741,2437,106,4628,4853,3192,4682,3229,1116,2337,383,611,4900,2834,152,4734,4986,1652,0,3518,2681,3920,2165,4804,3179,2821,2906,2898,4674,4194,4070,1928,3215,438,2943,1139,1544,1996],[924,4791,2276,1957,4020,2347,3470,2254,1285,1817,4189,4343,3235,2284,3373,4223,2275,274,1818,3078,1103,3055,4441,1582,1794,2888,2912,681,695,4361,2491,4752,611,4793,3256,1578,3518,0,4825,3011,3685,2126,1661,1332,844,3217,199,2236,2118,3271,123,3790,1118,1651,114,976],[847,4705,3332,3736,4623,1490,4264,1401,4683,1072,2674,3045,2229,4709,4225,4126,3349,423,2355,1601,1384,3320,3282,3931,4952,3873,1506,288,4107,4462,2047,280,117,2826,1566,453,2681,4825,0,4015,2219,3375,4590,717,1125,4941,4595,1107,3129,2231,4931,1521,2899,2420,1687,2244],[3116,2908,247,1258,589,4644,3776,858,3497,2651,2484,2511,2232,4340,3479,2697,4141,1735,1665,3457,1337,1047,4734,244,1712,4644,2361,1475,4311,1336,718,3732,3436,1519,3581,3189,3920,3011,4015,0,2073,1143,2895,4464,4874,1157,3321,262,1509,3103,3217,4087,2897,3248,1956,4415],[2636,2214,4564,4262,739,1277,3660,4328,2302,3837,1549,455,385,4252,4445,4027,2628,845,2496,152,243,4701,3121,4685,1049,3585,194,268,4863,4514,491,710,1294,3809,628,4758,2165,3685,2219,2073,0,3508,3292,2600,3925,1262,3489,230,1241,2325,3805,1418,1153,2982,2420,393],[4446,1448,1707,2188,1781,4532,3856,2332,2923,3392,403,4837,4909,1735,2306,48,2422,4067,13,2674,4363,4902,3450,2477,742,3666,2878,3867,1577,1316,191,1253,4131,370,3482,770,4804,2126,3375,1143,3508,0,4102,2506,2767,2156,2905,455,2541,2041,1086,1604,3927,3288,4522,2418],[3186,3901,4027,4772,2309,3616,1227,368,369,1682,2743,4239,2825,1692,359,2156,3453,4007,1434,3642,238,2018,1368,4388,3338,4513,480,3370,3154,3449,2540,2762,2715,2029,3236,4303,3179,1661,4590,2895,3292,4102,0,3976,2108,4477,889,2137,66,4619,4905,4501,994,2348,2578,4580],[2006,2661,1129,2766,1092,4165,4407,2197,359,4520,1156,2081,3122,404,786,1306,2996,3140,578,2366,4915,1326,2635,3693,99,2198,2939,2228,2370,3487,3239,3656,1887,126,4155,2209,2821,1332,717,4464,2600,2506,3976,0,2218,211,3322,4184,1369,4655,4450,2130,4791,3665,775,1471],[597,1896,1135,3222,871,2777,1592,970,3769,511,2560,4593,454,4209,2522,1832,4463,2457,3138,2089,3140,3073,2134,2414,3929,2632,4752,3664,1605,1551,3529,3595,3591,533,657,535,2906,844,1125,4874,3925,2767,2108,2218,0,2939,4368,3348,3922,844,1441,3243,449,3001,3943,651],[2863,4473,1527,1379,339,4810,1176,2250,4926,1533,3915,1393,3650,3890,443,513,4307,4994,4366,1910,4665,4187,1935,2268,2126,1076,2075,2488,45,1202,3152,114,895,2265,1935,843,2898,3217,4941,1157,1262,2156,4477,211,2939,0,4258,4538,2687,4612,1706,3758,4109,4135,3387,172],[3842,1496,2245,1059,3524,22,80,1890,3707,317,2650,1774,4629,1254,1076,3817,4897,3456,511,1453,67,3208,3265,2088,1534,38,2249,2201,284,1951,563,1737,797,1233,3569,840,4674,199,4595,3321,3489,2905,889,3322,4368,4258,0,51,1460,2081,3233,441,1603,3136,3549,1725],[2523,412,4027,3217,2710,3604,2940,457,2256,3852,4941,1339,351,138,3902,4553,3288,4758,1599,2238,4711,918,3306,3186,2191,3773,1567,1688,3340,2140,348,897,1832,3097,817,3898,4194,2236,1107,262,230,455,2137,4184,3348,4538,51,0,3362,3575,799,4515,3861,4039,702,2328],[1753,2079,2886,1032,4160,4727,3970,1424,2963,3820,430,3518,1704,57,14,3680,2360,4080,3482,1997,1605,4160,2069,2124,796,2848,3964,1368,1275,3673,4268,4550,3319,2637,3042,2628,4070,2118,3129,1509,1241,2541,66,1369,3922,2687,1460,3362,0,3032,1035,4181,2457,4091,3402,392],[192,1300,4826,3242,2265,2738,2834,1997,1206,4233,1018,2696,3444,4510,3114,4460,3134,2662,2310,4514,3775,4098,3787,431,1767,1155,2812,352,1054,1333,2631,1883,2551,3764,1502,4967,1928,3271,2231,3103,2325,2041,4619,4655,844,4612,2081,3575,3032,0,3248,593,269,1576,267,797],[738,2091,3116,2254,943,4929,3593,904,2096,4031,3148,2362,3110,927,2971,3049,4058,4209,3810,2607,2558,2062,2887,281,2003,45,87,323,2513,4965,1882,3308,2135,915,270,4613,3215,123,4931,3217,3805,1086,4905,4450,1441,1706,3233,799,1035,3248,0,682,3141,2459,4131,1119],[2914,1776,1522,2349,2441,4183,437,1769,4884,2322,2683,4225,1249,3334,670,4891,4007,3863,4385,491,1618,4785,3908,334,2545,1677,1288,2849,3635,4485,1003,4362,2003,2214,1191,2759,438,3790,1521,4087,1418,1604,4501,2130,3243,3758,441,4515,4181,593,682,0,2315,2857,390,473],[1637,1153,1366,2012,3525,1420,4202,517,301,4114,1807,1794,4889,4622,1756,3835,4515,913,1391,1022,1367,4626,2859,1198,1146,2900,4404,1224,790,429,2074,1607,4935,600,1328,2871,2943,1118,2899,2897,1153,3927,994,4791,449,4109,1603,3861,2457,269,3141,2315,0,2041,2815,2494],[3788,4211,1680,910,4919,2839,4879,4322,2132,2636,2906,3807,2340,3790,3830,911,1618,1631,3209,1736,120,1231,267,2146,4421,960,3180,1585,1835,3537,4746,3059,3972,170,3371,4647,1139,1651,2420,3248,2982,3288,2348,3665,3001,4135,3136,4039,4091,1576,2459,2857,2041,0,1437,3589],[316,4785,3292,4354,1320,2657,1527,229,568,833,2348,2713,4131,1318,4118,2045,1803,2152,335,3785,723,1355,2032,3193,2129,3795,1526,307,2168,4881,3002,1987,1347,3464,1737,410,1544,114,1687,1956,2420,4522,2578,775,3943,3387,3549,702,3402,267,4131,390,2815,1437,0,1040],[4669,4555,565,2494,472,3325,1336,1239,3382,4494,4000,3496,3951,2606,915,2732,2405,4503,2086,2363,516,3983,4822,3334,2479,497,2692,1101,2570,4483,562,1568,2434,3013,4649,144,1996,976,2244,4415,393,2418,4580,1471,651,172,1725,2328,392,797,1119,473,2494,3589,1040,0]]}}]}
````

### `notes/note14.pt`

````text
{"note":14,"description":"A fictional parser uses weighted binary rules `[parent,left,right,cost]` and leaf costs indexed `[nonterminal][observed terminal]`. Build a full binary parse spanning the terminal sequence in order, with specified root. A leaf is `A(0)` or equivalent, a branch `A(left,right)`. Minimize total rule and leaf cost, then choose lexicographically smallest serialized tree.\n\nCanonical answer: optimum cost, `|`, parse tree with no spaces.","evidence":[{"name":"parse.json","json":{"symbols":["A","B","C","D"],"terminals":[1,0,0,0,0,2,0,1,0,3,1,2,3,0,2,1,2,2,1,0,1,1],"leaf_costs":{"A":[10,5,8,2],"B":[13,4,8,3],"C":[13,9,5,4],"D":[1,4,16,13]},"rules":[["A","A","A",12],["A","A","B",1],["A","A","C",5],["A","A","D",12],["A","B","A",7],["A","B","D",5],["A","C","A",8],["A","C","C",11],["A","C","D",9],["A","D","A",5],["A","D","D",14],["B","A","A",5],["B","A","B",3],["B","A","D",8],["B","B","A",5],["B","B","B",12],["B","B","D",16],["B","C","A",8],["B","C","C",4],["B","C","D",12],["B","D","A",16],["B","D","B",4],["B","D","C",6],["B","D","D",9],["C","A","A",1],["C","A","D",6],["C","B","B",16],["C","B","C",14],["C","B","D",12],["C","C","A",5],["C","C","B",6],["C","C","C",14],["C","D","A",15],["C","D","B",15],["D","A","B",8],["D","B","A",7],["D","B","C",12],["D","B","D",15],["D","C","A",13],["D","C","B",4],["D","C","C",15],["D","C","D",10],["D","D","A",1],["D","D","C",1],["D","D","D",5]],"root":"A"}}]}
````

### `notes/note15.pt`

````text
{"note":15,"description":"Select a subset of fictional items. Each has three nonnegative costs and positive benefit. The sum in each cost dimension may not exceed its corresponding budget. Maximize total benefit, breaking ties by the lexicographically smallest sorted selected-ID list.\n\nCanonical answer: optimum benefit, `|`, selected item IDs in ascending comma-separated order.","evidence":[{"name":"budgets.json","json":{"items":[{"id":"B00","costs":[17,16,4],"value":132},{"id":"B01","costs":[3,5,12],"value":99},{"id":"B02","costs":[5,3,11],"value":30},{"id":"B03","costs":[13,10,10],"value":145},{"id":"B04","costs":[18,16,19],"value":174},{"id":"B05","costs":[7,14,7],"value":43},{"id":"B06","costs":[10,7,6],"value":97},{"id":"B07","costs":[12,10,4],"value":192},{"id":"B08","costs":[16,18,16],"value":134},{"id":"B09","costs":[9,6,13],"value":107},{"id":"B10","costs":[14,5,18],"value":166},{"id":"B11","costs":[8,14,8],"value":165},{"id":"B12","costs":[14,17,15],"value":137},{"id":"B13","costs":[13,17,3],"value":41},{"id":"B14","costs":[14,7,13],"value":93},{"id":"B15","costs":[7,6,17],"value":159},{"id":"B16","costs":[3,16,9],"value":176},{"id":"B17","costs":[3,8,5],"value":72},{"id":"B18","costs":[19,14,7],"value":159},{"id":"B19","costs":[19,7,5],"value":20},{"id":"B20","costs":[3,6,7],"value":129},{"id":"B21","costs":[17,15,9],"value":157},{"id":"B22","costs":[8,7,18],"value":178},{"id":"B23","costs":[19,8,11],"value":153}],"budgets":[94,89,105]}}]}
````

### `notes/note16.pt`

````text
{"note":16,"description":"The bases supply least-significant-first mixed-radix digits. A fixed unknown export permutation acts on all digit vectors.\n\nCanonical answer: decimal integer.","evidence":[{"name":"observations.json","json":{"bases":[3,5,7,11,13,17,19,23,29,31,37],"probes":[[1219936309409,[11,12,5,4,6,2,5,13,3,5,9]],[2468189869363,[7,24,7,4,2,1,19,0,0,8,9]],[545782020008,[7,5,18,2,0,2,13,19,20,11,5]],[934938585097,[1,9,0,2,6,1,10,14,0,0,4]],[2850135586826,[7,28,11,3,6,2,13,2,2,11,7]],[264371842091,[10,2,7,3,3,2,19,1,21,3,8]],[1769794786286,[4,17,15,3,5,2,20,22,2,8,2]],[3591986686336,[2,35,9,0,5,1,25,16,11,6,10]],[1737814201265,[8,17,12,1,4,2,10,6,6,7,0]],[300917373535,[4,3,15,3,6,1,0,15,0,1,5]],[3563324619720,[2,35,11,0,5,0,16,17,15,12,9]],[49679276604,[1,0,9,3,4,0,15,8,10,1,7]],[3127474940929,[4,31,15,1,6,1,5,9,23,4,6]],[1011970540380,[6,10,7,0,2,0,2,4,24,5,0]],[3204831923815,[15,31,3,3,1,1,29,21,20,7,4]],[1216984634277,[0,12,13,4,1,0,4,2,6,9,0]],[2973133892966,[15,29,16,3,2,2,20,17,2,3,7]],[397284986461,[15,3,0,0,5,1,29,14,23,7,2]],[1766254186703,[7,17,14,2,5,2,19,5,0,6,0]],[3171298629590,[2,31,17,1,2,2,19,6,10,12,2]],[80430056159,[15,0,0,4,5,2,24,1,25,1,2]],[1880277325096,[5,18,8,0,1,1,23,10,7,1,0]],[2212707271229,[13,22,16,4,0,2,2,14,0,8,2]],[1221797158674,[14,12,18,3,6,0,5,5,20,1,8]],[1059486201406,[2,10,14,0,2,1,17,3,15,7,5]],[2932809131827,[9,29,4,2,1,1,7,6,18,6,6]],[1996251614896,[1,19,8,0,6,1,28,3,3,6,5]],[1895848812516,[16,18,2,2,2,0,28,1,2,2,3]]],"target":[0,31,17,1,5,2,7,0,3,4,6],"answer_sha256":"9022d4dcf6626957573b67f744d94ca1d78ac8f807663a63aec6a333bbf1c041"}}]}
````

### `notes/note18.pt`

````text
{"note":18,"description":"A fictional discrete filter adds an unknown constant bias to a nine-tap weighted sum. Calibration stimuli are listed from newest sample to oldest sample. Nine of the calibration readings were replaced. The newest coefficient equals one, and all coefficients and bias are bounded as specified. The capture is a circularly rotated recording of the successive causal outputs for ASCII message samples; the eight history samples precede the start of the message. Recover the kernel, bias and chronological rotation, then invert the filter and validate the ASCII message by its CRC.\n\nCanonical answer: the complete message, `|`, the nine newest-first coefficients plus bias, comma-separated.","evidence":[{"name":"impulse-calibration.json","json":{"kernel_length":9,"coefficient_range":[-3,3],"bias_range":[-50,50],"faults":9,"trials":[[[10,-5,-12,-2,-14,-13,12,16,-6],20],[[-11,2,9,8,-18,3,11,8,-1],662],[[-6,11,-10,-16,-15,-12,-9,-19,-19],109],[[6,-16,6,-20,-11,20,-10,-19,2],-36],[[6,15,13,14,-8,-14,-5,20,16],-27],[[-18,-13,8,0,5,-3,17,14,5],13],[[-2,1,13,5,-15,6,7,-6,-17],-75],[[-14,16,-13,-18,-18,-11,12,8,7],29],[[-4,8,17,8,9,19,11,-19,18],-141],[[-12,0,9,-7,8,17,-14,-7,7],-2],[[5,13,8,15,0,5,-4,16,2],732],[[-13,9,11,-14,-7,-7,20,0,9],-82],[[18,20,-19,-12,9,17,-6,8,-2],173],[[0,-15,14,-2,-13,14,-1,12,8],-106],[[11,17,-14,-1,8,-6,-17,3,-15],1056],[[11,0,14,-11,17,5,13,10,17],-40],[[5,-1,11,-7,16,9,-18,-11,-10],73],[[-10,7,6,6,19,0,6,4,-14],29],[[1,-19,-20,0,6,-18,-7,3,-3],86],[[-4,-7,-18,-14,16,6,-9,2,2],170],[[10,5,2,0,-5,-4,-3,-10,-16],42],[[5,19,4,2,1,-18,-2,-9,8],31],[[10,-14,-5,17,6,20,17,-18,-15],182],[[10,-1,5,-20,2,19,-4,4,-19],75],[[4,-16,5,-7,16,12,20,0,15],-96],[[9,-4,19,11,-6,-13,-1,20,-13],-25],[[13,-10,-16,-14,-11,-7,-9,-16,18],32],[[13,9,-20,20,11,-14,16,-11,-7],907],[[-10,-20,-2,-16,-16,-10,12,8,-6],-47],[[13,12,2,-16,6,-1,18,1,-11],48],[[10,-1,-9,13,14,3,-8,-9,8],36],[[14,14,-11,15,-20,-5,-12,-16,20],-7],[[6,-12,7,-19,-18,6,-18,-5,-12],33],[[-13,8,14,12,7,-11,15,-4,2],588],[[-10,18,-11,-4,0,10,16,-5,12],-17],[[-3,5,14,1,2,4,-4,-20,18],-78],[[8,-16,6,12,-18,-15,-17,13,3],-26],[[4,10,12,-3,7,8,-17,6,2],56],[[4,12,15,11,-20,-14,-5,18,3],-35],[[-11,10,4,17,1,18,4,-2,0],244],[[4,8,16,-12,-15,8,-2,-5,2],-42]]}},{"name":"shuffled-ring.json","json":{"history_oldest_first":[67,44,93,56,91,124,116,118],"samples":[-197,-409,-416,-334,-325,-421,-401,-386,-277,-436,-388,-208,-361,-394,-260,-308,-309,-399,-366,-288,-351,-293,-406,-347,-451,-272,-413,-422,-390,-268,-328,-441,-282,-259,-481,-460,-340,-320,-382,-504,-297,-312,-287,-334,-330,-356,-237,-373,-346,-334,-302,-399,-337,-306,-466,-369,-409,-461,-239,-420,-451,-279,-388,-318,-258,-441,-372,-412,-339,-361,-417,-393,-396,-440,-448,-361,-372,-426,-336,-313,-396,-338,-417,-550,-402,-448,-432,-534,-537,-321,-471,-396,-356,-223,-544,-324],"message_crc32":1394171387}}]}
````

### `notes/note19.pt`

````text
{"note":19,"description":"Anonymous exact two-dimensional detections contain fictional objects executing discrete constant acceleration, background clutter, and missing samples. The target and a false track share the known position at tick zero. Each axis obeys `position(t)=x0+v*t+a*t*(t-1)/2`. Initial velocity and acceleration lie within the listed bounds. Only the genuine anchored trajectory has a detection at every recorded tick. Recover its six parameters and all of its coordinates at the listed ticks.\n\nCanonical answer: `x0,y0,vx,vy,ax,ay|` then all target coordinates as `x,y` pairs joined by semicolons in chronological frame order.","evidence":[{"name":"tracks.json","json":{"frames":[{"tick":0,"points":[[-884,-603],[6,85],[193,-825],[6483,-44658],[757,-1234],[-34557,42102],[690,-284],[-26647,-30974],[-1016,1387],[26421,25811],[-1050,731],[33880,13512],[-1305,1434],[-1256,-1476],[-1277,-805],[1401,-351],[-24295,-32109],[258,686],[-1143,-923],[380,959],[59,487],[-1489,728],[-10339,-7571],[1302,-849],[-948,1187],[-1838,-42848],[-1268,-1099],[-32772,29843],[1026,-655],[-401,-742],[-4420,-33469],[-779,-830],[-83,-1195],[45533,-31216],[34,-254],[1382,-148],[-175,797],[-1127,355],[39855,32804],[293,1027],[-1199,684],[-1365,855],[1202,460],[-6106,-46275],[175,956],[-16077,-1581],[-863,1046],[-100,-91],[-21,1058],[1103,-832],[-884,-603],[-515,-939],[-25,-933],[73,-503],[-43700,-19272],[-1097,338],[-228,-453]]},{"tick":3,"points":[[29,-966],[-1543,704],[-23665,15916],[213,629],[-912,1169],[-431,-721],[1017,-670],[-533,-972],[14702,-45964],[-791,-842],[-1244,-1060],[-1133,415],[14,541],[-63,1109],[416,935],[-1287,1401],[269,1045],[627,797],[-941,-600],[-44559,16714],[724,-1291],[17675,-37146],[20022,-9263],[46652,35059],[-1163,702],[-222,-465],[1238,490],[720,-227],[9778,46612],[19257,6849],[-1016,1417],[-175,-155],[31673,8640],[-902,-630],[94,-248],[15,43],[1374,-315],[-10183,27805],[1331,-115],[-905,1034],[142,-780],[-112,-118],[-1002,755],[-1140,-938],[1257,-891],[-26764,-49571],[-1283,-805],[-226,791],[-1374,861],[23174,41029],[-68,-1141],[-36557,-34956],[34039,-2342],[38949,43172],[124,-494],[-1304,-1482]]},{"tick":7,"points":[[37352,-6084],[-12650,2490],[371,1005],[-974,1485],[-849,-900],[111,553],[-1003,976],[7763,20744],[8456,25134],[-172,-439],[-1414,897],[605,767],[174,-282],[-1059,-554],[-266,769],[-46106,40612],[-139,-151],[-1958,13687],[-20295,-19616],[-1396,-1476],[-457,-721],[-2173,49786],[-952,829],[279,1069],[-898,-680],[478,889],[1189,-5539],[-19073,34016],[-1235,1385],[164,-454],[27,29],[-9084,-45831],[-43141,-43494],[2251,36500],[-7601,-45637],[-88,613],[1047,-732],[-142,-140],[-1249,-847],[-1113,495],[-1226,-1008],[732,-165],[60,-706],[-62,-1097],[28773,46926],[-1115,740],[1380,-239],[1197,-975],[680,-1381],[1277,-43],[1258,516],[-1178,-944],[-147,1163],[-1174,282]]},{"tick":12,"points":[[625,-1516],[-84,458],[1238,526],[-804,953],[25672,-3552],[-44083,-42931],[-283,703],[1232,92],[578,809],[40495,35672],[46493,43525],[137,-903],[274,-392],[-1274,-429],[1122,-1125],[1455,-99],[-1043,595],[5762,-14969],[-33791,1220],[-1125,1410],[1152,-877],[-467,-766],[32347,8469],[-15633,-8564],[-854,1615],[-40452,-12347],[-912,989],[42583,9812],[-1193,836],[-848,-765],[169,-359],[-297,1208],[-1055,810],[-1705,470],[30917,-22978],[-4004,-25384],[-271,719],[-1293,-929],[-1139,-967],[-42,-339],[-65,-591],[42,79],[555,752],[-1556,-1446],[47797,-41167],[-21957,-17761],[359,1099],[702,-110],[-21012,-36950],[-1199,242],[-77,-1087],[601,1100],[-202,-145]]},{"tick":19,"points":[[-483,325],[7235,4706],[1686,181],[-1585,514],[266,-73],[-1580,-866],[-898,1339],[-325,-1452],[760,655],[-887,1529],[1049,1317],[14967,5969],[-560,1881],[548,-1747],[-20729,-24790],[-282,-388],[28197,-21053],[-3376,24260],[1017,-1419],[165,-686],[17674,-2374],[-194,607],[-223,-331],[-694,-926],[-140,-1157],[-1268,-852],[-682,829],[597,1141],[63,275],[-24967,-9416],[2707,-44360],[-861,735],[-1864,-1362],[1211,365],[10461,-12320],[92,-142],[39100,39586],[-328,-110],[-1192,186],[-1311,-1362],[-1726,1197],[-439,-913],[-971,950],[-16186,-20340],[-1831,120],[1425,-1206],[-4243,25689],[-29628,-37905],[414,-672],[-3094,7737],[-859,-1261],[12199,45944]]},{"tick":27,"points":[[-532,-10],[1778,572],[-624,53],[1028,419],[1049,1189],[-24634,9877],[18664,-47562],[-29,-1884],[-495,1785],[1917,-1762],[312,-95],[-2213,-34],[-37855,18159],[34487,-3957],[-31750,-33779],[-2369,396],[460,-2071],[11201,18715],[-1318,973],[-942,1919],[-32172,25500],[-439,-611],[-1124,122],[-359,-1777],[-2094,1557],[-48559,24440],[-2088,-734],[-1119,173],[-347,-1201],[-1975,-460],[1247,797],[-875,1170],[-533,895],[14,419],[7667,-38626],[1741,1685],[137,-258],[574,-1172],[-1376,-748],[-272,-1357],[-116,226],[-18062,-42807],[24294,-30087],[-590,-96],[878,406],[255,857],[19765,-35349],[20202,46795],[-44,2305],[2130,621],[-10470,-42814],[-2336,-1206],[-398,-1170],[798,411],[-13056,-21416],[-1047,1193]]},{"tick":41,"points":[[129,1848],[1464,1861],[686,-64],[-1043,319],[-3046,2495],[-3470,-779],[428,-1751],[349,1175],[-458,-284],[2702,2161],[45060,-35042],[-66,953],[34424,2482],[-456,-1396],[306,-2792],[3369,1699],[-3439,-349],[3240,-3197],[-2399,42622],[854,-2509],[25085,-33771],[30264,-48554],[-3774,-1455],[1321,3355],[-3280,-3331],[1651,-148],[48521,-14028],[499,2541],[-788,1178],[-22324,-44202],[-1283,569],[-2227,-1937],[-2694,-93],[-1719,-566],[-657,-2015],[-26447,25700],[-4000,1775],[-28883,-22168],[687,-2981],[-2153,976],[797,-2948],[-28592,-7399],[-707,1709],[-228,1158],[-21811,-2963],[3414,2637],[49333,-34003],[-34396,40970],[-1173,3396],[-32,-2013],[-851,10],[-1125,-1409],[6683,-39344],[978,-3142],[2302,1273],[10101,17700]]},{"tick":54,"points":[[-1563,5294],[492,-4359],[-430,2604],[-2213,-397],[3992,1351],[-46129,46069],[1841,3200],[4011,3462],[-1693,800],[-551,2385],[168,3460],[-4882,1459],[-1190,-2977],[2405,-850],[1773,3594],[-422,-94],[-3531,599],[-4874,-207],[1661,-688],[-22936,-33389],[-2113,-2501],[163,-3637],[39656,-30873],[-904,-377],[3911,4163],[-1524,-635],[28223,-9771],[1915,-4287],[24280,-34476],[2746,-4936],[4948,-12865],[-5220,184],[4995,-5056],[-5126,-5177],[-43481,19170],[436,-3118],[33312,-48843],[1546,-2466],[-5750,-3301],[-35819,46304],[-34075,-44003],[3115,4681],[-2461,-3835],[-852,1613],[-49302,4116],[-2102,1362],[-41360,-2176],[-300,-3268],[19951,-5250],[1519,1435],[-4281,3717],[1114,-4277],[-3906,44075],[5494,3872],[7682,-47606]]},{"tick":73,"points":[[-46,-5176],[-3796,4826],[-33952,-4088],[3788,-3815],[225,6728],[-7534,933],[-19523,1775],[17564,-26063],[-2947,1807],[207,-6981],[-8736,-8787],[-9550,-6911],[-9936,7135],[-1266,5929],[-2068,2582],[992,21279],[12325,11761],[-3603,2825],[3694,-1904],[-6153,-256],[3811,-2180],[8472,-8685],[7374,1465],[28371,27710],[3837,1815],[10530,38756],[-41093,18069],[6242,-8470],[7583,6920],[-8701,1801],[6649,7227],[2696,5765],[-3239,-150],[25084,30815],[-3032,-1365],[34542,27912],[-48160,-34804],[8409,5635],[1424,-5341],[4243,5741],[9446,6285],[-72,-6916],[4157,-6852],[-33606,-5949],[-2803,-7521],[-6694,6111],[33815,-35352],[-5094,-29291],[-2273,-4991],[509,-246],[48666,6894],[-8735,1267],[-3690,-1452],[-323,3677],[-8502,-701],[-2437,8980],[6286,8001]]},{"tick":91,"points":[[-5714,-2634],[-40366,-42275],[16046,35138],[-6775,-7459],[6947,-9948],[5476,-3773],[-3632,-7565],[-244,-6967],[-27038,32407],[2693,-8113],[43162,-33578],[-3553,3833],[-2391,10078],[12765,-13122],[1854,-12084],[-13119,-1043],[-107,5234],[-13155,-13206],[6578,-5426],[10553,-12817],[-4468,3094],[14189,9237],[-10720,2346],[7249,8441],[144,-11371],[-63,-10131],[-3127,-12012],[44083,-17100],[2838,17850],[-6388,7778],[-13318,2125],[-6408,-2559],[19309,-40016],[35259,30346],[-33792,-43671],[-2003,-29685],[12594,8749],[1724,-390],[9202,12636],[-25323,17082],[-27206,-35386],[-13064,2626],[11966,11195],[-4544,84],[-14625,11500],[-3598,13471],[6286,-3389],[279,10823],[7530,-17015],[6699,2175],[-9303,-1399],[47443,49461],[3839,8861],[42929,-25111],[-9646,9045]]},{"tick":110,"points":[[17943,-37006],[-10233,-11069],[-6273,331],[-1789,-5472],[10226,-7478],[12983,18583],[25590,17503],[-19047,-1404],[24614,-29533],[5397,12832],[11151,-7147],[-9827,11597],[-17407,2048],[121,7229],[-13465,12845],[10595,-13919],[-18874,-18925],[10423,2555],[-20058,-17049],[-44547,-24885],[-35291,-3189],[-13331,-2957],[-3930,15512],[-5472,5505],[23138,8020],[18066,12739],[2234,-17689],[-39629,-39304],[-19246,2467],[-14202,47601],[46094,18775],[17288,26612],[17068,1687],[9725,-5308],[18351,-18860],[-5175,19266],[-9248,-4325],[-14786,4189],[-348,-14159],[16158,-18460],[-453,-9209],[7585,-5806],[31856,45064],[17647,16762],[372,-17128],[-9980,-4079],[4384,-11742],[-7562,6710],[-11089,44190],[11125,11994],[3358,-542],[-18688,4412],[20250,13056],[-20629,17162]]}],"anchored_position":[-884,-603],"velocity_bounds":[-20,20],"acceleration_bounds":[-3,3],"genuine_detections":11}}]}
````

### `notes/note20.pt`

````text
{"note":20,"description":"Five fictional jobs have three ordered operations `[machine,duration]`. Each machine performs one at a time. Build a dispatch sequence by selecting a job's next operation, scheduling it at max(job ready,machine ready), and updating both to completion. Every operation must appear. Minimize makespan, then select lexicographically smallest full dispatch sequence of job indices.\n\nCanonical answer: minimum makespan, `|`, fifteen zero-based job indices comma-separated.","evidence":[{"name":"job-shop.json","json":{"machines":3,"jobs":[[[2,6],[1,6],[0,4]],[[1,5],[2,8],[0,2]],[[2,6],[0,3],[1,2]],[[1,2],[2,2],[0,4]],[[2,8],[0,4],[1,3]]]}}]}
````

### `notes/note21.pt`

````text
BYPASS_CTF{c4rry_7h3_w319h7_70937h3r}
````
