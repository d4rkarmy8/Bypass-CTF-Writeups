# Greedy Admins?

**Flag:** `BYPASS_CTF{make.me.richh@fam}`

## Challenge
We get a UPI QR code (`send_money_get_flag.jpeg`) and a price list: hints and the flag are "for sale". The text suggests the till may be empty, so the aim is to solve it without paying.

## Analysis
Decoding the QR code gives:

```
upi://pay?pa=singh.make.me.richh@fam
```

The same ID is printed above the QR code. Checks for appended files, extra metadata and steghide data found nothing.

## Solution
The answer is in the riddle's last paragraph:

| Clue | Meaning |
|---|---|
| "The username must not be ignored" | Start from the UPI ID |
| Forget what was "handed down from his family" | Remove the surname, `singh.` |
| "The road that starts where the name ends" | Keep `@fam` |
| "Add nothing, change nothing" | Leave the dots and `richh` as they are |

Result: `make.me.richh@fam`

## Takeaway
No payment needed. Read what is already in front of you before chasing hidden data.
