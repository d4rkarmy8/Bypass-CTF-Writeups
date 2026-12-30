# The Broken Compass

**Flag:** `BYPASS_CTF{IT_WAS_TURNING_GRILLE_CIPHER_007}`

**Category:** Misc / Puzzle (stencil reconstruction + radio decoding)
**Artifact:** `The_Broken_Compass.html` — self-contained local HTML artifact
**Prompt:** "Beyond the quarantine zone, a missing survivor left behind three intercepted transmissions, a shattered stencil, and two compasses that disagree."

---

## 1. Overview

The HTML file contains a complete offline workbench:

- 7 stencil fragments that tile a 20 × 20 grid
- 3 intercepted 20 × 20 letter grids
- 2 compass dials that give conflicting lift orders

All puzzle data is embedded in the page as JSON:

```html
<script id="puzzle-data" type="application/json">{...}</script>
```

The intended solution chain is:

1. Reassemble the fragments from the cut marks, frame edges and rivet.
2. Repair the 25 rusted cells using the four-rotation partition rule.
3. Use the first burst's handshake to identify the true dial.
4. Follow the instructions decoded from each burst to read the next one.
5. Join the four labelled strips from the final burst.

---

## 2. Fragment model and reassembly

Each fragment is a full rectangle of cells. Every cell has:

- `s`: `O` = aperture, `X` = solid metal, `?` = rusted scar
- `e`: edge marks `[north, east, south, west]`

There are eight press dies (`D3`, `K7`, `M6`, `P8`, `Q2`, `R4`, `T5`, `V9`) plus `F` for a frame edge.

| Fragment | Stored shape | `O` | `?` | `X` | Notes |
|---|---:|---:|---:|---:|---|
| FLINT | 8 × 6 | 9 | 3 | 36 | |
| RUST | 6 × 6 | 10 | 2 | 24 | |
| MOTH | 6 × 6 | 8 | 3 | 25 | |
| SILT | 6 × 9 | 5 | 4 | 45 | |
| WREN | 13 × 8 | 25 | 8 | 71 | |
| ASH | 11 × 6 | 15 | 2 | 49 | |
| REED | 7 × 8 | 19 | 3 | 34 | Rivet at local `(6, 0)` |
| **Total** | **400 cells** | **91** | **25** | **284** | |

Rotation is a clockwise quarter-turn:

```text
(r, c) -> (c, h - 1 - r)
new edges = [old west, old north, old east, old south]
```

The seam rules are:

- A board-boundary edge must be `F`.
- `F` is never allowed on a seam between two fragments.
- Where two cut edges meet, their press marks must be identical.
- The seven rectangles must cover all 400 cells with no overlaps.

A backtracking fill of the first empty cell produces exactly four tilings. They are the same assembly rotated globally by 0°, 90°, 180° and 270°. The journal fixes the resting orientation:

> "The copper rivet sat at the upper-left corner when we carried it."

Only one tiling puts REED's rivet cell at board position R1 C1:

| Fragment | Clockwise rotation | Top-left position |
|---|---:|---:|
| REED | 90° | R1 C1 |
| WREN | 90° | R1 C8 |
| RUST | 270° | R9 C1 |
| FLINT | 90° | R9 C7 |
| MOTH | 180° | R9 C15 |
| ASH | 90° | R15 C1 |
| SILT | 180° | R15 C12 |

This assembly has 400 filled cells, every seam mark agrees, and no frame mark appears internally.

---

## 3. Repairing the rusted squares

The journal gives the rule:

> "Four quarter-turns and the whole sheet must breathe exactly once. No place is allowed to breathe twice. The rust ate twenty-five squares, but not twice in any family of four."

A "family of four" is the orbit of one paper cell under the four stencil orientations:

```text
(r, c), rot90(r, c), rot180(r, c), rot270(r, c)
```

Because 20 × 20 has no central cell, every orbit has size 4. There are 100 orbits. "Breathe exactly once" means every orbit must contain exactly one aperture. Therefore:

- If an orbit already contains an `O`, every scar in that orbit must be solid (`X`).
- If an orbit contains no `O`, its single scar must be repaired to `O`.

The repairs are forced:

| Check | Result |
|---|---:|
| Apertures before repair | 91 |
| Rusted cells | 25 |
| Scars repaired to apertures | 9 |
| Scars repaired to solid metal | 16 |
| Apertures after repair | 100 |
| Apertures exposed in each orientation | 100 |
| Distinct paper cells across all four orientations | 400 |

The nine new holes, in 1-based coordinates, are:

```text
R1 C10, R3 C3, R6 C18, R8 C5, R10 C16,
R14 C20, R16 C17, R18 C20, R19 C6
```

The other 16 scars become solid metal.

---

## 4. Dials and reading mechanics

The receiver's orientation selector maps to:

| Orientation | Quarter-turns clockwise |
|---:|---:|
| North / rest | 0 |
| East | 90° |
| South | 180° |
| West | 270° |

Only the stencil rotates; the paper and scan path stay fixed. Rotating an aperture at `(r, c)` uses the same mapping as rotation of the fragment:

```text
(r, c) -> (c, 19 - r)
```

The two dials give these four-lift sequences:

| Dial | Needle / first lift | Curl | Lift order | Orientation codes |
|---|---|---|---|---|
| I / WREN | East | clockwise | E → S → W → N | `1, 2, 3, 0` |
| II / MOTH | West | counterclockwise | W → S → E → N | `3, 2, 1, 0` |

Burst I must be read in `row-snake-nw` order: start at the northwest corner, go east across row 1, west across row 2, and zigzag downward.

With WREN, the handshake `CHECK/EMBER-27/` appears at the very start of the first lift. With MOTH it appears only on the third lift and the text does not begin with a valid handshake. So **Dial I / WREN** is the true dial.

A useful consistency check: the four repaired orientations expose 100 + 100 + 100 + 100 = 400 distinct cells, so every cell of the 20 × 20 message grid is consumed exactly once.

---

## 5. Burst I — EMBER

**Settings:** grid I, scan `row-snake-nw`, WREN order `E → S → W → N` (`k = 1, 2, 3, 0`).

Decoded message:

```text
CHECK/EMBER-27/ TRUE DIAL CONFIRMED. KEEP ITS SENSE FOR THE SECOND LEAF. START THE SECOND LEAF TWO QUARTERS CLOCKWISE FROM THIS LEAF'S FIRST LIFT. READ COLUMNS FROM THE EAST WALL; CLIMB THE FIRST FROM SOUTH TO NORTH, THEN DESCEND THE NEXT. ALTERNATE UNTIL THE WEST WALL. THE SECOND LEAF BEGINS ACK/QUARRY-41/.
```

Everything after the first `#` is line noise. A centered dot `·` in the grid is a space.

Instructions extracted for Burst II:

- **First lift:** two quarters clockwise from East = West.
- **Sense:** keep WREN's clockwise sense.
- **Sequence:** W → N → E → S, i.e. orientation codes `3, 0, 1, 2`.
- **Scan:** columns starting at the east wall, first column south-to-north, next north-to-south, alternating toward the west = `col-snake-se`.
- **Expected handshake:** `ACK/QUARRY-41/`.

Note that the second handshake is `ACK/...`, not `CHECK/...`; that is what the decoded text actually says.

---

## 6. Burst II — QUARRY

**Settings:** grid II, scan `col-snake-se`, order `W → N → E → S` (`k = 3, 0, 1, 2`).

Decoded message:

```text
ACK/QUARRY-41/ THE THIRD LEAF STARTS ONE QUARTER COUNTERCLOCKWISE FROM THIS LEAF'S FIRST LIFT. REVERSE THE TRUE DIAL'S SENSE. FOLLOW THE PERIMETER INWARD: NORTHWEST CORNER EAST, DOWN THE EAST WALL, WEST, THEN NORTH. REPEAT ON EACH INNER RING. THE LAST LEAF STARTS CACHE/9/. JOIN THE FOUR LABELLED WORD STRIPS IN NORTH EAST SOUTH WEST ORDER WITH UNDERSCORES.
```

Instructions extracted for Burst III:

- **First lift:** one quarter counterclockwise from West = South.
- **Sense:** reverse WREN's clockwise sense = counterclockwise.
- **Sequence:** S → E → N → W, i.e. orientation codes `2, 1, 0, 3`.
- **Scan:** perimeter inward, starting northwest corner and going east, down the east wall, west along the bottom, north up the west wall, then repeat inward = `spiral-nw`.
- **Expected handshake:** `CACHE/9/`.

---

## 7. Burst III — CACHE

**Settings:** grid III, scan `spiral-nw`, order `S → E → N → W` (`k = 2, 1, 0, 3`).

Decoded message:

```text
CACHE/9/ THE LAST SUPPLY RECORD. THE STRIPS SURVIVED: WEST=007; EAST=TURNING_GRILLE; SOUTH=CIPHER; NORTH=IT_WAS. BEWARE FALSE SUPPLY IDS: GATE=STILL_ALIVE; RADIO=NO_SIGNAL; TUNNEL=ECHO_19. WRAP THE JOINED STRIPS IN THE EVENT FLAG FORMAT. IF YOU FOUND THIS, KEEP WALKING. WE LEFT THE LIGHTS ON AS LONG AS WE COULD.
```

The four labelled strips are:

| Direction | Strip |
|---|---|
| North | `IT_WAS` |
| East | `TURNING_GRILLE` |
| South | `CIPHER` |
| West | `007` |

`GATE`, `RADIO` and `TUNNEL` are explicitly marked as false supply IDs and are not used.

---

## 8. Final flag

Join the strips in **North, East, South, West** order with underscores:

```text
IT_WAS + TURNING_GRILLE + CIPHER + 007
= IT_WAS_TURNING_GRILLE_CIPHER_007
```

Wrap in the event flag format:

```text
BYPASS_CTF{IT_WAS_TURNING_GRILLE_CIPHER_007}
```

---

## 9. Takeaways

- The 20 × 20 four-rotation rule turns the scar repair into a forced orbit problem; no guessing of individual cells is needed.
- The tiling constraints alone leave four global rotations; the rivet at the upper-left corner is what makes "north / rest" unambiguous.
- Read each burst's instructions literally: the second leaf starts two clockwise quarters from East (West) and keeps the clockwise sense, while the third starts one counterclockwise quarter from West (South) and reverses the sense to counterclockwise.
- Dots are spaces and everything from the first `#` onward is filler. All four strips must be joined in N–E–S–W order, not in the order they are printed.

---

## Appendix: Reference solver

The script below solves the artifact end-to-end with only the Python standard library:

```python
#!/usr/bin/env python3
"""Reference solver for The_Broken_Compass.html (stdlib only)."""
import json, re, sys

N = 20
DIRS = [(-1, 0), (0, 1), (1, 0), (0, -1)]


def load(path):
    html = open(path, encoding="utf-8").read()
    blob = re.search(
        r'<script id="puzzle-data" type="application/json">(.*?)</script>',
        html, re.S
    ).group(1)
    return json.loads(blob)


def rotate_piece(pc, k):
    h, w = pc["h"], pc["w"]
    cells = [dict(a, e=list(a["e"])) for a in pc["cells"]]
    for _ in range(k):
        cells = [
            dict(r=a["c"], c=h - 1 - a["r"], s=a["s"],
                 e=[a["e"][3], a["e"][0], a["e"][1], a["e"][2]],
                 **({"mark": True} if a.get("mark") else {}))
            for a in cells
        ]
        h, w = w, h
    arr = [[None] * w for _ in range(h)]
    for a in cells:
        arr[a["r"]][a["c"]] = a
    return h, w, arr


def solve_tiling(D):
    orients = {}
    for pc in D["pieces"]:
        seen, opts = set(), []
        for k in range(4):
            h, w, arr = rotate_piece(pc, k)
            key = tuple(
                (a["s"], tuple(a["e"]), bool(a.get("mark")))
                for row in arr for a in row
            )
            if key in seen:
                continue
            seen.add(key)
            rivet = [
                (r, c) for r in range(h) for c in range(w)
                if arr[r][c].get("mark")
            ]
            opts.append((k, h, w, arr, rivet))
        orients[pc["id"]] = opts

    board = [[None] * N for _ in range(N)]
    solutions = []

    def fits(h, w, arr, r0, c0):
        if r0 + h > N or c0 + w > N:
            return False
        for i in range(h):
            for j in range(w):
                if board[r0 + i][c0 + j] is not None:
                    return False
        for i in range(h):
            for j in range(w):
                a = arr[i][j]
                for d, (dr, dc) in enumerate(DIRS):
                    r, c = r0 + i + dr, c0 + j + dc
                    m = a["e"][d]
                    if not (0 <= r < N and 0 <= c < N):
                        if m != "F":
                            return False
                    elif board[r][c] is not None:
                        om = board[r][c]["e"][(d + 2) % 4]
                        if m == "F" or om == "F" or m != om:
                            return False
        return True

    def dfs(placed):
        if len(placed) == len(orients):
            solutions.append(list(placed))
            return
        spot = next(
            ((r, c) for r in range(N) for c in range(N)
             if board[r][c] is None),
            None
        )
        if spot is None:
            return
        r0, c0 = spot
        used = {p["id"] for p in placed}
        for pid, opts in orients.items():
            if pid in used:
                continue
            for k, h, w, arr, rivet in opts:
                if not fits(h, w, arr, r0, c0):
                    continue
                for i in range(h):
                    for j in range(w):
                        board[r0 + i][c0 + j] = arr[i][j]
                placed.append(dict(
                    id=pid, k=k, r=r0, c=c0, h=h, w=w,
                    arr=arr, rivet=rivet
                ))
                dfs(placed)
                placed.pop()
                for i in range(h):
                    for j in range(w):
                        board[r0 + i][c0 + j] = None

    dfs([])

    # The four tilings are global quarter-turn variants.
    # The rivet selects the resting (north) orientation.
    sol = next(
        s for s in solutions
        if any(
            p["id"] == "REED"
            and (p["r"] + p["rivet"][0][0], p["c"] + p["rivet"][0][1]) == (0, 0)
            for p in s
        )
    )
    return sol, solutions


def rot(r, c, k):
    for _ in range(k):
        r, c = c, N - 1 - r
    return r, c


def repair_scars(sol):
    board = [[None] * N for _ in range(N)]
    for p in sol:
        arr = p["arr"]
        for i in range(p["h"]):
            for j in range(p["w"]):
                a = arr[i][j]
                board[p["r"] + i][p["c"] + j] = dict(
                    id=p["id"], r=p["r"] + i, c=p["c"] + j,
                    s=a["s"], e=a["e"], scar=a["s"] == "?"
                )

    seen = set()
    for r in range(N):
        for c in range(N):
            if (r, c) in seen:
                continue
            orbit = {rot(r, c, k) for k in range(4)}
            seen |= orbit
            holes = [x for x in orbit if board[x[0]][x[1]]["s"] == "O"]
            scars = [x for x in orbit if board[x[0]][x[1]]["s"] == "?"]
            if not holes:
                board[scars[0][0]][scars[0][1]]["s"] = "O"
            for rr, cc in scars:
                if board[rr][cc]["s"] != "O":
                    board[rr][cc]["s"] = "X"
    return board


def scan_path(mode):
    path = []
    if mode.startswith("spiral"):
        for q in range(10):
            b = N - 1 - q
            path += [(q, c) for c in range(q, b + 1)]
            path += [(r, b) for r in range(q + 1, b + 1)]
            path += [(b, c) for c in range(b - 1, q - 1, -1)]
            path += [(r, q) for r in range(b - 1, q, -1)]
        if mode.endswith("se"):
            path = [(N - 1 - r, N - 1 - c) for r, c in path]
        return path

    col = mode.startswith("col")
    snake = "snake" in mode
    se = mode.endswith("se")
    for i in range(N):
        for j in range(N):
            k = N - 1 - j if snake and i % 2 else j
            r, c = (k, i) if col else (i, k)
            if se:
                r, c = N - 1 - r, N - 1 - c
            path.append((r, c))
    return path


def read_transmission(board, grid, order, mode):
    apertures = [
        (r, c) for r in range(N) for c in range(N)
        if board[r][c]["s"] == "O"
    ]
    text = []
    for k in order:
        visible = {rot(r, c, k) for r, c in apertures}
        text += [
            grid[r][c] for r, c in scan_path(mode)
            if (r, c) in visible
        ]
    return "".join(text).replace("\u00b7", " ").split("#", 1)[0]


def main(path):
    D = load(path)
    sol, all_sols = solve_tiling(D)
    print(f"tilings={len(all_sols)}; chosen:")
    for p in sol:
        print(f"  {p['id']:5s} k={p['k']} at R{p['r']+1} C{p['c']+1}")

    board = repair_scars(sol)
    print("holes:", sum(
        board[r][c]["s"] == "O" for r in range(N) for c in range(N)
    ))

    print("\nBurst I  :", read_transmission(
        board, D["grids"][0], [1, 2, 3, 0], "row-snake-nw"
    ))
    print("\nBurst II :", read_transmission(
        board, D["grids"][1], [3, 0, 1, 2], "col-snake-se"
    ))
    print("\nBurst III:", read_transmission(
        board, D["grids"][2], [2, 1, 0, 3], "spiral-nw"
    ))


if __name__ == "__main__":
    main(sys.argv[1])
```
