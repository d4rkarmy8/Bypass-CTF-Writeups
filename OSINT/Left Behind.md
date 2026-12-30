# Left Behind

**Event:** BYPASS CTF 2026–27
**Category:** OSINT
**Points:** 250
**Author:** Jack Sparrow
**Flag:** `BYPASS_CTF{Dighe_08012024}`

---

## Challenge

> You are standing on the wrong road. The name on that board is a doorway, not a destination, and the door is shut. But doors open for those who know which last letter to change.
>
> Where the new name leads, travellers once knew the place by another name, short and rustic, spoken by grandfathers who never saw the new sign. Someone with a stamp and a signature decided it should no longer be called that and changed.

**Flag format:** `BYPASS_CTF{oldname_DDMMYYYY}`

Don't forget the state where the organising club is based.

**Attachment:** `you_cant_find.png` (713 × 642 pixels)

---

## 1. Find the hill

The photo showed two people at the end of a narrow green ridge. A trail ran up the centre, with apartment blocks close to the slope on the left. I couldn't read a sign anywhere in the frame.

I checked the original PNG from the ZIP. It contained no GPS tags, and the file ended at the PNG end marker. That left the skyline and the shape of the ridge as the best clues.

Google Lens returned a sunset photo tagged **Dighi Hills, Pune** with a similar trail and apartment blocks on the left. It also surfaced a Google Maps result for Dighi. Neither was an exact copy, so I treated Dighi as a lead.

The state hint helped narrow the search. The event listing identifies the host as **Army Institute of Technology in Pune, Maharashtra**. The institute itself is in Dighi.

---

## 2. Change the last letter

The first line warned that the place name was only a starting point. I kept the first four letters of **Dighi** and changed the final `i` to `e`, giving **Dighe**.

The references to travellers and a new sign suggested a railway station. I searched for `"Dighe" "railway station" renamed Maharashtra` and found Central Railway's notification index. Under **ARN Coaching 2024**, entry 02 records the change from **Dighe** to **Digha Gaon**, between Airoli and Thane.

That explained the "wrong road" clue. The photograph pointed to Pune, while the renaming took place near Navi Mumbai. The flag needed the name that appeared in the existing name column, so I kept **Dighe**.

---

## 3. Find the date on the signed order

Central Railway's **Advance Rates Notification No. 2 of 2024** contains three relevant dates. The clue about a stamp and signature made it worth reading through to the last page.

| Date | What happened | Where to check |
| --- | --- | --- |
| 20 December 2023 | The Union Ministry of Home Affairs issued its no-objection letter. | Page 3, opening paragraph |
| 8 January 2024 | The Maharashtra Home Department ordered the name change. | Page 3, dated order and name table |
| 10 January 2024 | Central Railway circulated the change. | Page 1, below the station details |

Page 3 carries the name of **Bharat Langhi, Under Secretary to Government**. The order lists **DIGHE** as the existing name and **DIGHA GAON** as the new name. Its date, **8 January 2024**, becomes `08012024` in DDMMYYYY format.

The official timeline also explains why the reference to grandfathers was misleading. The contemporary reporting describes a newly built station. The official table settled which name counted as "old."

---

## Flag

```
BYPASS_CTF{Dighe_08012024}
```
