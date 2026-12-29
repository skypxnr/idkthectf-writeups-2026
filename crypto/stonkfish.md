# Stonkfish

| Category | Points | Solved |
|---|---|---|
| Crypto | 400 | 27 Dec 2026 |

## The idea
This is a custom chess engine (`stonkfish.c`) that sometimes plays its second best move instead of the best one. An LFSR decides when. That means every "weak" move leaks information about the secret seed.

```mermaid
flowchart LR
A[100 recorded games] --> B[Find 2nd best moves] --> C[Linear equations] --> D[Recover seed] --> E[AES decrypt]
```

## What I did
1. From `stonkfish.html` I pulled out the games (`SFG_B64`, 2,044 engine moves), the engine source and the encrypted flag (AES-128-GCM).
2. At the start of each game the LFSR state is `gf2_mul(seed, SHA-256(opponent)[:16])`.
3. The engine takes two bits and uses `choice = b1 & b2`. So whenever it plays the second best move, I know both bits are 1. Everything is linear over GF(2), so that gives 2 equations on the seed.
4. I replayed games 0 to 47 with `solve_games.c`, compiled against the engine so move ordering stayed identical. Forced moves don't advance the PRNG, so I skipped them.
5. That gave 239 second best moves, so 478 equations. Gaussian elimination (`solve_key.py`) reached full rank 128/128.

Seed: `3a12dbd4531eb1e9fd0daed230a4cc94`

I checked it against all 975 non-forced moves (0 mismatches) and then used it as the AES key.

## Takeaway
`b1 & b2` looks random, but when it is 1 it tells you both bits exactly.

## Flag

```
idk{1_h0p3_y0u_3nj0y3d_my_f1n4l_f1shy_ch4l1}
```
