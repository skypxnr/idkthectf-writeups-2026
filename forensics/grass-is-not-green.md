# The Grass is not Green

| Category | Points | Solved |
|---|---|---|
| Misc / Forensics | 200 | 26 Dec 2026 |

## Overview
We get `IMG_1483.png` with hidden data inside.

```mermaid
flowchart LR
A[PNG] --> B[OpenStego] --> C[Base64] --> D[Vigenère] --> E[Flag]
```

## Steps
**1. Spot the tool.** The PNG looked like it was written by Java's ImageIO. In the flat blue sky, 27 single pixels had one colour value off by 1. That pointed to OpenStego RandomLSB.

**2. Extract with an empty password.**
```powershell
java -jar openstego.jar extract -a RandomLSB -sf IMG_1483.png -xd os_out --password=
```
The text file says everything depends on the key, and ends with a base64 string.

**3. Decode it.**
```
bmx4e1htM19hWDdfMTVfUjB5XzhUaDN9  ->  nlx{Xm3_aX7_15_R0y_8Th3}
```

**4. Vigenère** with key `fine` (the first word of the message). The key only moves on letters.

The flag reads "the sky is not blue", a nice nod to the title.

## Flag

```
idk{Th3_sK7_15_N0t_8Lu3}
```
