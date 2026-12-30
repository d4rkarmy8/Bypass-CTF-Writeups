# The Last Exposure

## Challenge

**Flag format:** `BYPASS_CTF{...}`

The challenge provides a ZIP archive containing `footage.avi`. The
footage appears to show an empty corridor, but the prompt hints that the
authentic message survives in changes between the camera's stored
memories. The archive also contains corrupted and deliberately
misleading records.

## Solution

### 1. Extract the footage

Extract `footage.avi` from `The_Last_Exposure.zip` and inspect the video
frame by frame. The useful information is not presented as ordinary text
in a single frame. Instead, it is encoded in differences between
versions of frames associated with the same camera capture.

### 2. Compare corresponding frames

Identify corresponding frame versions and compare them rather than
reading the corridor imagery directly. Subtracting one version from the
other and increasing the contrast makes the small changed regions
visible. These difference images reveal candidate transmission records
that are difficult to see in the original footage.

### 3. Separate authentic records from decoys

The recovered records include misleading or corrupted candidates. The
challenge's integrity rule links the five authentic data blocks with a
truncated SHA-256 checksum:

``` text
SHA256(PREV|NN|DATA)[0:8]
```

For each block:

-   `PREV` is the previous chain value.
-   `NN` is the two-digit block number.
-   `DATA` is the recovered text for that block.
-   The first eight hexadecimal characters of the SHA-256 digest must
    equal the record's `NEXT` value.

Starting from the initial chain value `9f07be62`, validate each
candidate in sequence. A candidate is accepted only when its computed
checksum matches its recorded `NEXT` value and the next block continues
from that value.

### 4. Validate the five blocks

The five matching records are:

  Block   Previous value   DATA            Expected NEXT
  ------- ---------------- --------------- ---------------
  01      `9f07be62`       `BYPASS_CTF{`   `693a93d0`
  02      `693a93d0`       `th3_c4m3r4_`   `84437af6`
  03      `84437af6`       `n3v3r_`        `8238ab5a`
  04      `8238ab5a`       `bl1nk3d`       `d52a77bc`
  05      `d52a77bc`       `}`             `61c61436`

The following Python snippet reproduces the checksum validation:

``` python
import hashlib

blocks = [
    ("9f07be62", "01", "BYPASS_CTF{", "693a93d0"),
    ("693a93d0", "02", "th3_c4m3r4_", "84437af6"),
    ("84437af6", "03", "n3v3r_", "8238ab5a"),
    ("8238ab5a", "04", "bl1nk3d", "d52a77bc"),
    ("d52a77bc", "05", "}", "61c61436"),
]

for previous, number, data, expected_next in blocks:
    message = f"{previous}|{number}|{data}".encode()
    actual_next = hashlib.sha256(message).hexdigest()[:8]

    assert actual_next == expected_next, (
        f"Block {number}: expected {expected_next}, got {actual_next}"
    )

print("All five blocks verified.")
```

All five checksum assertions pass, and the `NEXT` value of each block is
the `PREV` value of the following block.

### 5. Assemble the flag

Concatenate the `DATA` fields in block order:

``` text
BYPASS_CTF{ + th3_c4m3r4_ + n3v3r_ + bl1nk3d + }
```

## Flag

``` text
BYPASS_CTF{th3_c4m3r4_n3v3r_bl1nk3d}
```

## Conclusion

The authentic transmission is recovered by comparing corresponding frame
versions, enhancing the changed regions, and using the sequential
SHA-256 chain to distinguish the valid five-block message from the false
records.
