# Hash Puzzles 9
**Category:** Crypto

## Challenge
700 pt puzzle with a truncated 40 bit (5 byte) hash function: `F(state, nonce) = SHA256(state || BE32(nonce))[:5]`. starts with 16 states `H[i] = SHA256(b"HP9|prefix|" + bytes([i]))[:5]` for `i = 0..15`, and you have to merge them into one final state over 4 levels (`16 -> 8 -> 4 -> 2 -> 1`). for every `(L, R)` pair you find 32 bit nonces `a` and `b` where `F(L, a) == F(R, b)`, then submit all 15 pairs in level order plus the final 5 byte root: `a0,b0;a1,b1;...;a14,b14|root`.

## What I tried
didnt really hit a dead end on this one, just did the birthday math first. since the state is only 40 bits, hashing ~`2^20` nonces on one side and looping on the other finds a collision pretty fast. python would have been slow for 15 merges of around 2m hashes each, so i just wrote it in c with threads.

## Solution
wrote `solve_hp9.c` with `pthreads` and `CommonCrypto` for sha256. for each `(L, R)` merge, one thread computes `F(L, a)` for `a = 0` to `2^20 - 1` (1048576 values), sticks them in a `2^21`-slot hash table, then loops `b = 0, 1, 2, ...` checking `F(R, b)` until something collides.

to keep the table compact, i packed each 40 bit hash and `a + 1` (21 bits) into one 64 bit int, adding 1 so `0` can stay as the empty slot marker:

```c
ht[slot] = (val << 21) | (uint64_t)(a + 1u);
```

ran each level in parallel (8 threads on level 0, 4 on level 1, 2 on level 2, 1 on level 3) and passed the colliding states up to the next level. all 15 merges finished in `3.374s` with root `63b252842a`. verified every single pair and the root separately in python with `hashlib.sha256`, plus checked the exact hex formatting (8 chars per nonce, 10 chars for root, no spaces).

## Why it worked
40 bits is small enough for a basic meet-in-the-middle collision search. storing `2^20` hashes for `L` makes every new hash on `R` have good odds of matching something already in the table, so every merge finishes fast and the whole tree takes just a few seconds.

## Flag
`0005e4e9,000cb177;000a8a37,00064c53;000b8d19,00056e4e;000ff780,0003b926;0005bccb,0007d770;000f6398,0006e85f;0007d065,0007d2b1;000d3f62,001dff5b;000a87fb,000ef269;00025254,00058c20;00039a4c,000bdbcf;0007e19b,0004b485;000ef2e6,0002a4bf;000697a4,0020d309;0008cada,00295994|63b252842a`
