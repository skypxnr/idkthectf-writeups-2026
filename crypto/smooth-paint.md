# Smooth_Paint

| Category | Points | Solved |
|---|---|---|
| Crypto | 200 | 26 Dec 2026 |

## The bug
It's Diffie-Hellman with a 2048-bit prime, but `p - 1` only has small factors (52 bits at most). That means Pohlig-Hellman works.

```mermaid
flowchart LR
A[Factor p-1] --> B[Small discrete logs] --> C[CRT] --> D[Shared secret] --> E[AES-ECB decrypt]
```

## Steps
1. Factored `p - 1` with Pollard rho (`factor_all.py`): 2, then 63 primes of 32 bits and one 52-bit prime (`3916668333707357`).
2. Solved the small ones with Baby-Step Giant-Step (`solve_small.py`), about 71s.
3. The 52-bit one got its own multithreaded Pollard rho in C (`rho.c`), about 68s.
4. Combined everything with CRT to get `a`, and checked `pow(g, a, p) == A`.
5. `secret = pow(B, a, p)`, key is `SHA-256(str(secret))`, then AES-ECB.

## Watch out
I had a copying mismatch in `B`. Reading `output.txt` straight from the file fixed it.

## Flag

```
idk{4_Gr0Up_15_0N1y_A5_5Tr0nG_4S_1t5_14rG35t_PR1m3_5d4b7040fd61}
```
