# SigmaHash

| Category | Points | Solved |
|---|---|---|
| Reverse Engineering | 500 | 26 Dec 2026 |

## Overview
A Scratch project (ID `1169326692`) with a custom hash and an AES encrypted flag.

## What's inside
- `info2.svg` has the encrypted flag.
- Comments in the sprites have four 48-bit target hashes.
- There's also a fake flag in there. Don't submit it.

## The hash
```
h1 = ((h1 ^ b) * 2246822507) & 0xFFFFFFFF
h2 = (rotl32(h2 ^ h1, 11) * 3266489909) & 0xFFFFFFFF
```
After that come 25 mixing rounds, all reversible because the multipliers are odd.

## Breaking it
Only 16 bits of `h2` are missing from the output, so there are just 65,536 possible end states. I used meet in the middle (`solve_mitm.c`): 5 characters forward, 3 backward. All four parts came out in 29 seconds.

| Part | Value |
|---|---|
| p1 | `fndziut3` |
| p2 | `bdtn90ga` |
| p3 | `8vniyvah` |
| p4 | `askatrg3` |

Joining them gives the AES-256-ECB key.

## Flag

```
idk{d4mn_5cr4tch_R3_1s_he11_o7!}
```
