# Build Games

**Flag:** `BYPASS_CTF{1d0r_pl4y3r_l0ck3r_1d_sw4p}`

**Target:** http://20.207.193.56:8081
**Vulnerability class:** IDOR / Broken Object Level Authorization (BOLA) — OWASP API1:2023
**Severity:** High (unauthenticated-within-app access to other users' private data)
**Date:** 2026-12-27

---

## Summary

The player profile page `/player/<id>` renders a per-user "Private vault" (private locker). The server returns the vault contents for **any** `<id>` passed in the URL and never checks that the requested player matches the authenticated session. Swapping the numeric id to the staff account exposes its private vault, which holds the flag.

## Environment

- Demo account used: `priya` / `priya123`
- After login, `priya` is rank #8, own profile at `/player/8`.
- Leaderboard shows a rank #1 account `BuildGamesStaff` (favourite "private", best 999,999) whose own profile id is `1`.

## Steps to Reproduce

1. Sign in with the demo account `priya` / `priya123`.
2. Open own profile `/player/8`. The vault is locked and shows:
   `Private locker for priya — nothing shared here.`
3. Change the id in the URL to the staff account: `/player/1`.
4. The page renders the staff account's Private vault with no authorization error:
   `Staff arcade master code: BYPASS_CTF{1d0r_pl4y3r_l0ck3r_1d_sw4p}`

## Root Cause

`/player/<id>` loads the vault for the object named in the path and returns it to any authenticated session. There is no object-level authorization check tying the requested `<id>` to the session user, so a direct object reference (the sequential integer id) is enough to read another user's private data.

## Impact

- Any logged-in user can read every other user's private vault by iterating `/player/<id>` (ids are small sequential integers).
- Leaks data explicitly marked private, including staff-only secrets.

## Remediation

- Enforce object-level authorization: on `/player/<id>`, only render the private vault when `session.user_id == id` (or the session holds a staff/admin role).
- Return `403`/`404` for vault content on any mismatch; keep only truly public fields on other users' profiles.
- Consider non-sequential, unguessable identifiers (UUIDs) as defence in depth — not a substitute for the authz check.

## Evidence

| Request | Result |
|---------|--------|
| `GET /player/8` (own) | Vault locked: "nothing shared here" |
| `GET /player/1` (staff) | Vault leaked: flag disclosed |
