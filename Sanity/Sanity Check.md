# Sanity Check

- **Category:** Sanity
- **Points:** 101
- **Author:** jasuskixd
- **Flag:** `BYPASS_CTF{sanity_d924f4a033da49725022ef069792f78325bb773f449d2848}`

## Summary

> SANITY is supposed to be easy ig? is it really xD

Sanity Check is a clone of *The Password Game*, served from `https://16.178.198.97:8443/sanity/` and launched from the CTF platform. The flag is revealed after three stages:

1. Build a password that satisfies **29 rules at the same time**.
2. **Retype** the exact password before a timer runs out.
3. Survive **three final rounds** of memory and reaction ("Split attention") with two lives in total.

There is no exploit in this solution. The difficulty is in keeping every rule satisfied while later rules add digits, letters and length, and in the server round-trip time during the timed parts.

## Recon

- Opening the game URL directly returns `403` with "This browser has no active challenge session". It must be opened through **Lemme Try** on the challenge page while signed in.
- The frontend is one React bundle, `/sanity/assets/index-D-AVC-ZP.js`. Endpoints seen in the bundle or in network traffic: `/sanity/api/evaluate`, `/reflex/hit`, `/lock`, `/confirm`, `/finale`, `/video` and `/claim`.
- `/claim` sends only a `sessionId` and returns the flag. I did not test calling it before finishing the game.
- Rule text is rendered as noisy images, so the rules have to be read visually rather than scraped from the DOM.

## Stage 1: the 29 rules

Values marked "varies" changed between my two runs or are tied to the date, so read them fresh.

| # | Rule | What I used | Varies |
|---|------|-------------|--------|
| 1 | At least 17 characters | Satisfied by length | |
| 2 | A non-famous country currency sign | `₮` (Mongolian tugrik) | |
| 3 | Passed automatically; the card was only partly visible, probably an uppercase letter | `V` | |
| 4 | A special character | `#`, `&` | |
| 5 | Digits add up to 67 | See "Balancing" below | |
| 6 | A month of the year | `may` | |
| 7 | A Roman numeral | `V` | |
| 8 | A moderator name | `jasuskixd` | |
| 9 | Roman numerals multiply to 35 | `V` and `VII` | |
| 10 | Include the shown CAPTCHA | Typed by hand | Yes |
| 11 | Today's Wordle answer | `react` (26 Dec 2026) | Yes |
| 12 | A two-letter periodic table symbol | `Br`, from `Brazil` | |
| 13 | Current moon phase as an emoji | 🌖 | Yes |
| 14 | Name of the pictured country | `Brazil` | Yes |
| 15 | A leap year | `2000` | |
| 16 | Best chess move in algebraic notation | `Rc1#` | Yes |
| 17 | Keep Bugs the caterpillar | 🐛, added by the game | |
| 18 | Clean up the poop | Delete every 💩 before there are ten | |
| 19 | Three weightlifter emojis | 🏋️🏋️🏋️ | |
| 20 | A compliment about jasuskixd | `i love jasuskixd` | |
| 21 | The given YouTube link at exactly 0:04 | `https://www.youtube.com/watch?v=xvFZjo5PgG0&t=4s` | |
| 22 | Sacrifice two letters permanently | `N` and `Q` | |
| 23 | The shown color in hex | `#1c3f2c` | Yes |
| 24 | Include the password's length | `131` | |
| 25 | Length must be prime | 131 | |
| 26 | Server time when the rule unlocked | `11:41` | Yes |
| 27 | No character four or more times in a row | Avoid `9999` and `0000` | |
| 28 | Four-letter word from Morse audio | `jjjy` | Yes |
| 29 | Hit a moving target three times, include the token | `jfas` | Yes |

### Notes on individual rules

**Rule 11, Wordle.** The NYT endpoint returns the answer for a given date:

```bash
curl -s "https://www.nytimes.com/svc/wordle/v2/2026-12-26.json"
```

**Rule 14, country.** Run 1 showed a "CENTRO" sign and the Colosseum (Italy). Run 2 showed "DEVAGAR" and Christ the Redeemer (Brazil).

**Rule 16, chess.** Both boards were back-rank mates in one: `Rd8#` for White, then `Rc1#` for Black.

**Rule 18, poop.** The pile grows quickly once Rule 17 unlocks. Adding the weightlifters and the video link *before* the chess move meant that cleaning up the poop jumped straight to Rule 22.

**Rule 21, video link.** Setting the whole link into the box at once was rejected, but typing it normally worked. The box also stopped accepting input at 139 UTF-16 units.

**Rule 24, length.** The game counts visible characters (graphemes), not `string.length`. The final password is 131 graphemes but 139 UTF-16 units, because emojis take more than one unit.

**Rule 28, Morse.** I decoded the audio in the page with WebAudio, measuring the loudness of each 10 ms window:

- Tone of about 60–100 ms: dot
- Tone of about 240–290 ms: dash
- Silence of about 380–400 ms: gap between letters

Run 2 gave `.--- .--- .--- -.--`, which is `JJJY`. One dash had a 20 ms dropout in the middle, so very short silences should be merged. Lowercase was accepted, which keeps the word from adding Roman numerals.

**Rule 29, moving target.** The marker crosses the bar in about 326 ms, while one request took about 336 ms. Clicking when the marker looked centered was a miss. Clicking about 165 ms early, roughly half a round trip, registered as a hit.

### Balancing digits and length

Rules 5, 24 and 25 affect each other, and nearly every later rule adds digits or characters. I kept one adjustable block of digits next to `₮` and recalculated it after each change:

1. Add up the digits outside the block. The block must supply the remainder up to 67.
2. Choose a prime target length and put that number inside the block.
3. Fill the block with digits so that both the sum and the total length are right.

For the final password:

| Part | Digit sum |
|------|-----------|
| `11:41` | 7 |
| Block `13199970` (contains `131`) | 39 |
| CAPTCHA | 3 |
| `2000` | 2 |
| Video link | 9 |
| `Rc1#` | 1 |
| `#1c3f2c` | 6 |
| **Total** | **67** |

To fit under the input limit I reused text between rules:

- `jasuskixd` covers both the moderator name and the compliment.
- `i love jasuskixd` is two characters shorter than `jasuskixd is great`.
- `Brazil` with a capital B covers both the country and the element `Br`.

### Final password

```text
11:41₮13199970VmayVIIi love jasuskixdTRvhJ3react🌖2000Brazil🏋️🏋️🏋️https://www.youtube.com/watch?v=xvFZjo5PgG0&t=4s Rc1#🐛#1c3f2cjjjyjfas
```

This exact string will not work in another session, because several values change.

### The mistake that ended run 1

I reached Rule 28 on the first run and then lost everything. The password contained `VpreacherVII`, and I deleted `preacher` before inserting its replacement. For a moment the text read `VVII`, which is not a valid Roman numeral, and the game ended with "Rule 7, 9 broken. Password erased."

Two habits fixed this:

- **Insert the replacement first, then delete the old text.**
- Separate `V` and `VII` with something permanent. `VmayVII` uses the month, which never needs to be removed.

Breaking the digit sum or the length for a moment did not end the game.

## Stage 2: retype the password

After **Yes, Lock It In**, the password must be typed again before the timer ends. Save it before clicking, because the original box disappears. I checked that the new entry was 131 graphemes and 139 UTF-16 units before confirming.

## Stage 3: Split attention

Each round has three phases:

1. **Memorize** a numbered path on a 3×3 grid.
2. **React** to arrows with an instruction: Follow, Opposite, Turn left 90° or Turn right 90°.
3. **Recall** the path after a rotation. Round 3 is entered last to first.

| Round | Path length | Reactions | Time per reaction |
|-------|-------------|-----------|-------------------|
| 1 | 5 | 6 | Not recorded |
| 2 | 6 | 8 | 1250 ms |
| 3 | 7 | 10 | 1050 ms |

I used a small in-page script that read the visible page and sent the matching key presses. It did not call the game API directly.

**Arrows.** With directions ordered `↑ → ↓ ←`, the answer is `(arrow + offset) mod 4`. The offsets are Follow 0, Turn right 1, Opposite 2 and Turn left 3.

**Path.** For a tile at row `r`, column `c`, one clockwise turn is:

```text
(r, c) -> (c, 2 - r)
```

Apply it once for 90° clockwise, twice for 180° and three times for 90° counterclockwise. Reverse the list if the label says "Last to first".

Example from round 3, rotated 90° clockwise and entered last to first:

```text
Memorized: 9 6 4 2 8 3 5
Entered:   5 9 4 6 2 8 7
```

I lost one life in round 2 with every answer correct. A single server reply took 1600 ms, and the script was also waiting 180 ms before each key press. Reducing that wait to 20 ms was enough to clear rounds 2 and 3 on the last life.

After round 3, **Reveal flag** shows the flag.

## Takeaways

- Treat the password as a budget: every new rule costs digits and length, so reuse text wherever possible.
- Make edits in an order that never breaks an earlier rule, even briefly.
- Work out what "length" means before calculating it. Here it was graphemes.
- For timed input judged by a server, account for the round trip and act early.
- Rule 10 is a CAPTCHA and was typed by hand in both runs. The other rules were worked out with AI assistance.
