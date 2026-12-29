# Pentimento

| Category | Points | Solved |
|---|---|---|
| Crypto | 300 | 26 Dec 2026 |

## Overview
`TileVault` locks the flag using a picture. It splits the image into 17x15 tiles and uses Reed-Solomon RS(255,200). The preview has been painted over (birds and other edits).

```mermaid
flowchart LR
A[Preview] --> B[Find original] --> C[Diff tiles] --> D[Erase changed ones] --> E[Decode]
```

## Steps
1. A reverse image search found the original on Wikimedia Commons: `Phila_PW&B_Railroad_Bridge11.png`.
2. The original opened the `spare` slot but not `main`, because more than 27 tiles were edited.
3. I resized it the same way the vault does (LANCZOS, max side 800, JPEG quality 70) and ranked tiles by how different they were.
4. RS can fix 27 unknown errors but 55 erasures. So I marked the most different tiles as erasures. It worked at 29 erased.

There are some fake flags planted in the files, so ignore those.

## Flag

```
idk{3r4sur3s_s33_und3r_th3_p41nt_01331f23}
```
