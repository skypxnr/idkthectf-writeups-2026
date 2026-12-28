# Hash Puzzles 10: Eightfold
**Category:** Crypto *(under `hash puzzles` on the scoreboard)*

## Challenge
8 lanes (0..7), each taking a nonce `n` from `0` to `262143` (`2^18`), with `H(i, n) = SHA256(b"HP10|lane|" + bytes([i]) + BE32(n))[:9]` (72 bits). needed 8 distinct nonces, one per lane, whose hashes xor to 0, formatted as 5-char lowercase hex separated by commas.

## What I tried
obviously wasnt brute forcing `2^72`. added target masks (`t01`, `t45`, `t_mid`) to my solver so if the first tree didnt find anything, i could retry new slices fast without recomputing all the hashes, ended up hitting on the very first try anyway.

## Solution
the numbers fit wagner's k-tree generalized birthday algorithm almost too cleanly: 8 lanes (`2^3`), `2^18` options per lane, and 72 total bits (`4 * 18`).

so instead of cancelling all 72 bits at once, cancel them in a 3 level tree. level 1 pairs `(0,1)`, `(2,3)`, `(4,5)`, `(6,7)` cancel the bottom 18 bits (leaving 54 bits, each list stays ~`2^18`). level 2 quads `(01,23)` and `(45,67)` cancel the next 18 bits (leaving 36 bits, both lists stay ~`2^18`). level 3 matches `0123` against `4567` on the last 36 bits, where expected matches is about `(2^18 * 2^18) / 2^36 = 1`.

wrote `solve_hp10.c` using `CommonCrypto` for sha256, flat bucket arrays, and a `2^20`-slot hash table for the final 36 bit match, compiled with `clang -O3 -march=native`. precomputing all `8 * 262144` hashes took `0.575s`, and with `(t01=0x00000, t45=0x01337, t_mid=0x00000)` it hit after checking just 1085 entries of `L4567`, total runtime `0.603s`.

double checked all 8 nonces separately in python with `hashlib.sha256` and the xor came out `000000000000000000`, all distinct and in range.

## Why it worked
when you have 8 independent lists that need to xor to zero, merging them in pairs lets you cancel out 18 bits at each layer while keeping the list sizes small. turns a `2^72` problem into a couple quick table joins that finish in under a second.

## Flag
`01e4f,05047,223f7,3c79a,163cf,02a86,3454a,0042f`

---
