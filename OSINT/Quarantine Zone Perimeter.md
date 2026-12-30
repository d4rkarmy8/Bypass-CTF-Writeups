# Quarantine Zone Perimeter

**Category:** OSINT / geolocation / Google Plus Codes  
**Input:** Challenge clue and the Google Maps location supplied by the user  
**Status:** Accepted answer confirmed by the user; coordinate-to-code calculation independently reproduced.

## Flag

```text
BYPASS_CTF{JV4G+Q2}
```

## Challenge

> The picture was taken from outside the wall. Nothing on it says whose wall it is, and the sign that would have told you was cut out of the frame. But the survivors never marked their camps; they marked what stood beside them. Look past the wall, and find the one place nearby that everyone in this city could name.

The final format is `BYPASS_CTF{CODE}`. The important resolution was that **CODE means the location's short Plus Code**, not an airport identifier.

## Evidence boundary

The user supplied a Google Maps link identifying **Army Institute of Technology** and later explicitly confirmed that `BYPASS_CTF{JV4G+Q2}` was the answer. This writeup reproduces the code from that supplied place location. It does not claim to have independently rediscovered the cropped wall or identified a different landmark beyond it.

Earlier suggestions `PNQ` and `VAPO` were rejected. Those failed submissions are useful negative evidence, not alternative answers to keep trying.

## 1. Extract the place coordinates, not the camera coordinates

The supplied Maps URL contains two different coordinate pairs:

| URL component | Coordinates | Use in this solution |
|---|---|---|
| Place marker, `!3d...!4d...` | `18.6069264, 73.8750865` | Encode this target position. |
| Camera / viewport, `@...` | `18.6069966, 73.8733971` | Do not use it as the place marker. |

Relevant URL fragments:

```text
/maps/place/Army+Institute+of+Technology/
@18.6069966,73.8733971,...
...
!3d18.6069264!4d73.8750865
```

The coordinate choice matters. Encoding the `@` pair gives `7JCMJV4F+Q9`, which is different from the accepted target code.

## 2. Calculate the full Plus Code

Google's Open Location Code specification encodes latitude and longitude using the alphabet below. The default ten-symbol form interleaves five latitude and five longitude digits, placing `+` after eight symbols. [S1]

```text
23456789CFGHJMPQRVWX
```

For the supplied place marker:

```text
Latitude:  18.6069264
Longitude: 73.8750865
Full code: 7JCMJV4G+Q2
```

The short local representation used by the accepted answer removes the four-character area prefix:

```text
7JCM + JV4G+Q2
        ^^^^^^^
        accepted local code
```

A short code relies on a known locality; it is not globally unique on its own. The `+` is a required formatting separator, not a space or an underscore. [S1]

## 3. Reproduce the result without installing a library

From the writeup package:

```bash
python3 solvers/verify_quarantine_plus_code.py
```

Expected output:

```text
Full code: 7JCMJV4G+Q2
Local code: JV4G+Q2
BYPASS_CTF{JV4G+Q2}
Camera/viewport code (not the target): 7JCMJV4F+Q9
```

The essential pair-encoding calculation is:

```python
from decimal import Decimal, ROUND_FLOOR

alphabet = '23456789CFGHJMPQRVWX'
latitude = Decimal('18.6069264')
longitude = Decimal('73.8750865')

lat = int(((latitude + 90) * 8000).to_integral_value(rounding=ROUND_FLOOR))
lon = int(((longitude + 180) * 8000).to_integral_value(rounding=ROUND_FLOOR))

digits = ''
for _ in range(5):
    digits = alphabet[lat % 20] + alphabet[lon % 20] + digits
    lat //= 20
    lon //= 20

full_code = digits[:8] + '+' + digits[8:]
local_code = full_code[4:]
print('BYPASS_CTF{' + local_code + '}')
```

This is a deliberately limited implementation for the ten-symbol encoding used here, not an implementation of all Plus Code lengths, pole handling, normalization, or automatic locality selection. The supplied helper validates its coordinate range and uses decimal arithmetic.

## 4. Format the confirmed answer exactly

```text
BYPASS_CTF{JV4G+Q2}
```

Preserve uppercase letters and the literal `+`. Do not add the `7JCM` prefix, a city name, a country, an extra precision digit, or a comma. The full code is useful for verification, but the user-confirmed submission uses the short code above.

## Pitfalls

Using an airport interpretation caused the initial wrong guesses. A generic `{CODE}` placeholder does not establish the type of code. Likewise, the coordinates at the start of a Maps URL are not automatically the target business's position. Match the requested representation only after identifying the relevant location and distinguishing the place marker from the view position.

## Sources and verification

- **User-supplied location:** [Original Google Maps link for Army Institute of Technology](https://www.google.com/maps/place/Army+Institute+of+Technology/@18.6069966,73.8733971,602a,75y,125.23h,69.76t/data=!3m8!1e1!3m6!1sIu04AEO2WqYdDL0vc-PzYg!2e0!5s20260301T000000!6shttps:%2F%2Fstreetviewpixels-pa.clients6.google.com%2Fv1%2Fthumbnail%3Fcb_client%3Dmaps_sv.tactile%26w%3D900%26h%3D600%26pitch%3D20.244433414836976%26panoid%3DIu04AEO2WqYdDL0vc-PzYg%26yaw%3D125.23320425259314!7i16384!8i8192!4m6!3m5!1s0x3bc2c70090000001:0x160a20f3d0273495!8m2!3d18.6069264!4d73.8750865!16zL20vMGMxODE0?entry=ttu&g_ep=EgoyMDI2MTIxNi4wIKXMDSoASAFQAw%3D%3D), with marker coordinates `18.6069264, 73.8750865` and panorama ID `Iu04AEO2WqYdDL0vc-PzYg`.
- **User confirmation:** The user explicitly supplied `BYPASS_CTF{JV4G+Q2}` as the answer when requesting these writeups.
- **S1:** Google's [Open Location Code specification](https://github.com/google/open-location-code/blob/main/Documentation/Specification/specification.md), particularly the character set, ten-symbol pair encoding, formatting separator, and short-code sections.
- **Local reproduction:** [Ten-symbol encoding helper](solvers/verify_quarantine_plus_code.py).

**Key lesson:** A location code and a famous nearby facility's identifier are different kinds of evidence. Here the accepted code is reproducible directly from the supplied place marker.
