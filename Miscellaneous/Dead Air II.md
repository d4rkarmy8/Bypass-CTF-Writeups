# Dead Air II

- **Category:** Miscellaneous
- **Points:** 250
- **Author:** jasuskixd
- **Flag:** `BYPASS_CTF{l00k_f0r_th3_l1ght_928dfa706c71ed47578f48a64d018efc87e299cb18e323f5}`

## Summary

Dead Air II is a desktop-themed browser game ("BypassOS") served from an instanced backend at `https://16.178.198.97:8444/`, launched from the CTF platform. The flag is only revealed after the player finishes a full chain:

1. Seven **circuit puzzles** (Power, Dispatch, Radio, Floor plan, Console, Memory, Isolation), each solved once and saved permanently.
2. Nine **live rounds** (three reflex/tracking "repeaters", three "evacuation" maze crossings, three "antenna" joystick rounds), each round saved as it is cleared.
3. A final **cutoff code** (15 letters) computed by combining the rules and recovered codes scattered across the seven circuit windows.

The circuit puzzles are pure logic and were solved offline. The nine live rounds are real-time skill challenges — the hard part of this challenge is **latency**, not logic, because the game is a server-rendered image stream and every frame is a round trip to a server in Sydney (`ap-southeast-2`). The cutoff is a self-contained reverse-engineering puzzle.

This writeup focuses on the parts that are non-obvious: the latency problem on the live rounds, the image-stream automation approach, and the cutoff derivation.

## Game architecture

- The play area is a server-rendered **image stream**: a `<img>` inside `#scope`, roughly 400×230 logical pixels, whose `src` is replaced with a fresh `blob`/URL every frame.
- Each new frame is fetched sequentially from `/api/scope` (HTTP/2, ~3 KB/frame). There is no client-side game logic to read — the server computes state and sends pictures.
- Input is sent back as synthetic `pointermove` events on the image (position) plus `keydown`/`keyup` on Space (the "hold" action). The server accepts untrusted synthetic events.
- Each live attempt is a fixed wall-clock window (12.8 s for repeaters, ~36 s for later rounds). **Score is dominated by how many frames you receive in the window** — more frames means finer tracking. On the repeaters, each received frame is worth roughly 1.6% of the "tracked" metric.

Because frames are sequential round trips, frames-per-attempt ≈ `window / per-frame-latency`. That makes network latency the single biggest lever.

## The latency problem (the actual challenge)

Repeater 3 required **70% tracked / 58% matched**, which needs roughly 42–43 frames in a 12.8 s window — i.e. about **288 ms per frame or faster**. Measurements:

| Path | Per-frame latency | Result on repeater 3 |
|------|-------------------|----------------------|
| Home Wi-Fi (2.4 GHz hotspot), direct | ~312 ms, with stalls | ~65% tracked (stuck below pass) |
| Other saved Wi-Fi, direct | worse / packet loss to the server | 6–29% |
| `yewale` Wi-Fi + **Cloudflare WARP** | **~240 ms** | **74% tracked / 64% matched (pass)** |

Two findings mattered:

1. **The route to Sydney was the bottleneck, not the local link.** `traceroute` to `16.178.198.97` showed a long, lossy path. Local RTT to the router/internet was single-digit ms. Tunnelling through **Cloudflare WARP** (MASQUE) gave Cloudflare's backbone a shorter path to AWS `ap-southeast-2`, cutting per-frame latency from ~312 ms to ~240 ms.
2. **Wi-Fi power-saving caused periodic stalls.** Idle Wi-Fi would sleep and inject multi-hundred-ms spikes (visible as frames at exactly 2× the base latency — one dropped round trip). A lightweight background ping to the router (one small packet every ~15–30 ms) kept the radio awake and removed most spikes.

The winning combination: join the low-loss `yewale` AP, enable WARP in full-tunnel mode, and keep Wi-Fi awake with background pings. A 750 KB wallpaper asset was also being re-fetched between attempts and competing with the frame stream; pre-warming a tiny font asset (48 KB) instead kept the connection hot without the bandwidth hit.

## Automating the live rounds

No game source was used and `/api/scope` was never called directly — the rounds were played through the normal UI by reading the rendered image and sending synthetic pointer/key events, one injected driver per round type. All image processing was done client-side in the page via `canvas.getImageData`.

### Repeaters (tracking + hold)

- **Read:** threshold the frame for the cream "light" blob(s) and the gold "wave" band at the top of the image.
- **Multiple lights:** repeater 2 had 9 simultaneous lights. Each light was tracked across frames with a short quadratic curve-fit per axis, then matched frame-to-frame with a greedy + 2-opt assignment to survive crossings. Wall bounces were handled by reflecting the predicted position at the arena edges (x 13–387, y 43–217).
- **Act:** emit a `pointermove` toward the extrapolated position of the marked light; press/release Space based on whether the gold "wave" band is present.
- A glide/pace layer smoothed the cursor so it moved *with* the light instead of lagging or leading.

### Evacuations (moving-gap maze)

- Walls are vertical amber bars with a single moving gap each; the gaps move as clean sine waves. The player walks toward the pointer at ~60 px/s while holding Space.
- **Learn:** observe ~6 s, then fit each wall's gap as `C + S·sin(ωt) + K·cos(ωt)` (period ~3–7 s, RMS ~1–3 px). This gives a full forward model of every gap.
- **Plan:** for each wall, search over (target-y, timing) for the earliest moment the gap stays safe for the whole crossing window, then chain walls with a small dynamic-programming pass to the exit.
- **Followers:** later crossings add 1 then 2 trailing people who copy your path, so the required safe-gap margin was widened (extra ~0.4–0.75 s of clearance) so the trail also fits through.
- Result: all three crossings cleared with **0 hits**.

### Antennas (rotated joystick)

- The pointer acts as a joystick relative to a fixed screen centre; speed scales with distance. Goal: drive a cross into five rings, holding each for 0.9 s (shown by a filling bar).
- **Read:** cross = white blob, ring = amber circle. Steer with a velocity-compensated P-controller; brake (release) inside the ring.
- **Antenna 2** rotates the controls by an unknown multiple of 90°. The driver **auto-learns the rotation** by comparing commanded direction to observed cross motion and snapping to the nearest quarter-turn.
- **Antenna 3** additionally rotates another quarter-turn clockwise **after each lock**. The lock counter was keyed off the **progress-bar fill** (`floor((bar+6)/320)`) rather than ring-position jumps, because a 2–3 s network freeze had earlier mis-counted a lock and flipped the controls the wrong way. Rings also drift here, so ring velocity was added to the prediction.
- Result: all three antennas cleared **5/5**.

## The cutoff code

With all nine rounds saved, the backup is exposed and the final "Shut down" window asks for a **15-letter cutoff code** (alphabet A–I), with two surviving beats given as a check:

| Voice | Hop | Bead | Line | Heat | Rack # |
|-------|-----|------|------|------|--------|
| B | 1 | F | P | COLD | 1 |
| G | 2 | M | X | HOT | 17 |

The rules are distributed across the seven circuit windows and the recovered code from each circuit is reused as data:

- **Recovered codes:** Radio `016506522144216`, Console `DDEEFFDAAEEFDAABBFHHBBGGHIICCGHIICCG`, Memory `CFHABKLPJDNGQEM`, Isolation HOT set `FIJOX`, Floor-plan exit `EAST` (→ start on the first bead, direction +1).
- **Hops:** at each beat the hop distance is `Radio digit + 1`; a "replay" beat (positions 2, 4, 7) reverses the hand direction *before* the hop. Hops move around a 15-bead ring.
- **Line:** convert the landed bead letter (Memory string) to a pad value, add the beat number (from 0), wrap at 25 → line letter A..Y.
- **Heat:** a line in the Isolation HOT set `FIJOX` is HOT, all others COLD. HOT hops forward one whole hop on the 36-cell rack (Console string), COLD hops backward; wrap; copy that rack letter.

The HOT set was first recovered from the Isolation puzzle: 12 meter rows, each = (count of hot lines in a 5-group + two recovered-code pad values, combined per the route stamp). Brute-forcing all 5-of-25 subsets against the 12 constraints yields a unique solution, `FIJOX`, and the two given beats (B/1/F/P/COLD/1 and G/2/M/X/HOT/17) both match the model exactly.

Running the model for 15 beats:

```
Cutoff: DBDAAGHBDEIDFAD
```

Committing it reveals the **OFF AIR** screen and the flag.

### Solver (cutoff)

```python
from itertools import combinations
C = dict(
    R="016506522144216",
    C="DDEEFFDAAEEFDAABBFHHBBGGHIICCGHIICCG",
    M="CFHABKLPJDNGQEM",
)
# Isolation: 12 meter rows -> recover the 5 HOT lines
T = """HIKMNU M7 R6 28;CDGWX C16 R1 12;HKLPQU R1 C9 10;ABOUVY M15 R10 24;BCHLVW C14 M8 35;EFJKNQ C34 R8 16;HLMQRU M14 C13 27;BDMNRS C27 R4 23;DKQRVW M1 R12 16;DEGIJQ R5 C6 17;BCILVW C11 R15 21;GRSWX R2 C28 14;MNRSU C31 M3 34;MOPTU R15 C4 21;CDFGKL C23 M10 30;BESTXY R13 C22 14;DEOXY C22 M9 32;AEFNOY R7 M1 19;BCFGH R8 C13 16;EHIMNV C24 M8 6;ORSWX R5 M2 17;ABIPUV C29 M11 0;CDFHI C1 R14 16;JLQRVW R9 C32 21;ABFGIP C22 M14 27"""
p = lambda s: int(C[s[0]][int(s[1:]) - 1], 36)
rows = [(set(g), (int(m) - p(a) - p(b)) % 36) for g, a, b, m in (r.split() for r in T.split(";"))]

for h in combinations("ABCDEFGHIJKLMNOPQRSTUVWXY", 5):
    if all(len(g & set(h)) == n for g, n in rows):
        print("HOT", "".join(h))                 # FIJOX
        pos, d, out = 0, 1, ""                    # EAST: first bead, dir +1
        for i in range(15):
            if i % 8 in (1, 3, 6):                # replay beats reverse the hand first
                d = -d
            hop = int(C["R"][i]) + 1              # hop = Radio digit + 1
            pos = (pos + d * hop) % 15
            line = chr(65 + (int(C["M"][pos], 36) + i) % 25)  # bead->pad + beat, wrap 25
            out += C["C"][(pos + (hop if line in h else -hop)) % 36]  # HOT fwd / COLD back
        print("CUTOFF", out)                      # DBDAAGHBDEIDFAD
```

## Key takeaways

- The "Misc" label hides three very different sub-challenges: offline logic (circuits + cutoff), real-time computer-vision automation (live rounds), and — unusually — a **network-engineering** problem.
- For a server-rendered image-stream game, frames-per-window is everything, and that is a pure latency game. A VPN/overlay network that shortens the path to the origin (here Cloudflare WARP to AWS Sydney) can be the difference between failing and passing, independent of any game logic.
- Fit-and-predict beats react-and-chase: once the gaps/rings were modelled as periodic signals, the later rounds were solved deterministically rather than by reflex.

## Notes

- The game counts failed attempts per terminal; the automation runs inflated that counter (264 at flag time). If an event's rules forbid automation, confirm before relying on this method.
- No game source was read and `/api/scope` was never called directly; the rounds were played through the normal rendered UI with synthetic input events.
