# Committee_Uprising

Category: Cryptography

## Challenge

The CEO of idkthefriedrice split a vault key with Shamir's Secret Sharing among 100 committee members, with a threshold of 41. The committee later grew to 1,000 members. At an emergency meeting every share was collected, but the vault will not open, so some shares are wrong and nobody knows which.

We get `public_info.json`, which holds:

- the prime `p = 2^255 - 19`
- 1,000 shares `(x, y)`
- an AES-256-ECB ciphertext (the vault)

Flag format: `idk{...}`

> Status note: the final solver run is not included here, so this writeup covers the analysis and method only. The flag is intentionally left out.

## Background

Shamir's scheme hides the secret `s` as the constant term of a random polynomial `f` of degree 40 over `F_p`. Share `i` is `(x_i, f(x_i))`. Any 41 correct shares recover `f` by interpolation, and `s = f(0)`.

The shares are also a Reed-Solomon codeword: the vector `(f(x_1), ..., f(x_1000))` for a message polynomial of degree at most 40. Corrupted shares are errors in that codeword, so the task is a decoding problem.

## Recon

Interpolating from 41 arbitrary shares fails because there is no way to tell which ones are honest. Picking 41 random shares and hoping they are all honest only works if almost everything is honest, which the failed unlock rules out.

Two numbers frame the problem, with n = 1000 and degree d = 40:

- **Unique decoding** (Berlekamp-Welch) corrects up to (n - d - 1) / 2 errors. That needs at least 521 honest shares.
- **List decoding** (Guruswami-Sudan) can recover `f` when the number of honest shares t exceeds sqrt(n * d) = sqrt(40000) = 200. So at least 201 honest shares can be enough, even if about 80% are corrupt.

## What was ruled out

Earlier attempts narrowed the number of honest shares:

| Attempt | Result | Meaning |
| --- | --- | --- |
| Berlekamp-Welch on all 1,000 shares | Fails | Fewer than 521 honest |
| Berlekamp-Welch on each 100-share block | Fails | Fewer than 71 honest per block |
| Sudan decoding (multiplicity 1, list size 2 to 7) | Fails | Fewer than 263 honest |
| Guruswami-Sudan (multiplicity 2 to 5) on the first 100 shares | Fails down to t = 66 | Weak or no signal in that block |

So the corruption is heavy, and the intended route is list decoding on the full set.

The story is also a hint: 100 original members grew to 1,000. The 900 later shares may be random or built differently, so it is worth checking whether the first 100 shares behave differently from the rest.

## Approach: Guruswami-Sudan

Guruswami-Sudan has two steps.

**1. Interpolation.** Find a nonzero bivariate polynomial `Q(x, y)` that:

- vanishes with multiplicity `m` at every point `(x_i, y_i)`, and
- has weighted degree at most `D`, where `x` has weight 1 and `y` has weight `d = 40`.

Multiplicity `m` at one point imposes `m(m+1)/2` linear conditions, so all 1,000 points impose `1000 * m(m+1)/2` conditions. A nonzero `Q` exists once the available monomials outnumber them. The `y`-degree is capped at the list size `l`.

**2. Root finding.** If `m * t > D`, then `y - f(x)` divides `Q(x, y)` for the true polynomial `f`. The needed multiplicity and list size for each honest-share count are:

| Multiplicity m | List size l | Min honest shares t |
| --- | --- | --- |
| 2 | 11 | 236 |
| 3 | 16 | 225 |
| 4 | 21 | 219 |
| 5 | 26 | 216 |
| 6 | 31 | 213 |

Higher multiplicity pushes the threshold toward 201 but costs more computation.

## Getting the secret without factoring Q

Only `s = f(0)` is needed, not all of `f`. Suppose `x^v` is the largest power of `x` dividing `Q`. Dividing it out gives `Q'(x, y)` that still has `y - f(x)` as a factor. Setting `x = 0` then gives `Q'(0, y)`, a univariate polynomial in `y` with `s` among its roots, provided it is not identically zero.

Each root is a candidate secret. The correct one is found by trying it as an AES key. The key is the candidate as a 32-byte big-endian integer, and only the right one gives valid PKCS#7 padding and readable plaintext.

## Implementation

The solver has two parts.

**`gs.cpp` (interpolation).** It uses Kötter's algorithm, which builds `Q` one constraint at a time from a basis of `l + 1` polynomials. For each point and each Hasse derivative `(a, b)` with `a + b < m`, it:

1. evaluates the discrepancy of each basis polynomial,
2. picks the one with the smallest weighted degree and nonzero discrepancy as the pivot,
3. eliminates the discrepancy from the others, and
4. multiplies the pivot by `(x - x_i)`.

Arithmetic over `F_p` uses four 64-bit limbs, with `2^256 = 38 (mod p)` for fast reduction, because `p = 2^255 - 19`.

**`solve_sss.py` (roots and decryption).** For each `(m, l)` in the table:

1. run `./gs` on the shares,
2. for each output polynomial, factor `Q'(0, y)` over `F_p` with Cantor-Zassenhaus (a gcd with `y^p - y`, then random splits using `(y + r)^((p-1)/2) - 1`),
3. try every root as an AES-256-ECB key and print the plaintext if the padding is valid.

To run it, put `public_info.json` next to the scripts and run:

```
python3 solve_sss.py
```

## Flag

Not included. The solver was written and checked against the analysis above, but its output on the real `public_info.json` is not part of this writeup.

## Takeaways

- Shamir shares with bad entries are a Reed-Solomon decoding problem.
- Unique decoding needs more than about half the shares to be honest. List decoding can work with far fewer.
- The Johnson-style threshold sqrt(n * d) tells you how many honest shares are enough.
- When only the constant term matters, evaluating `Q` at `x = 0` and testing each root as the key avoids full bivariate factoring.
- Story details such as "100 original members" can point at how the data was generated.
