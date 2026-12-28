# Hill_Climbing (idkTheCTF 2026, crypto, 200)

Challenge text: *Will a hill climbing algorithm crack the Hill cipher? Go climb the hill to find out!*

Flag: `idk{y0u_c4nt_u53_h1l1_c1imb1ng_f0r_h11l_c1ph3r_dd76d36d84555c79}`

## First look

Opening the ciphertext, only the letters are scrambled. Spaces, commas, capitals and numbers (like `1929` and `26`) are untouched, so you can still see the word lengths.

The first three words are `Wfl Jxbz yzerfa`. That's 3, 4 and 6 letters with the first two capitalised, which looks a lot like "The Hill cipher". Combined with the challenge name, I was fairly sure it's an encyclopedia-style intro about the Hill cipher.

## Block size

Hill cipher works on blocks of n letters: `c = K * p mod 26`. Same plaintext block gives the same ciphertext block, so repeated chunks tell you the alignment.

The string `wfljxbzyz` shows up 3 times in the letters-only text, at offsets 0, 1314 and 3474. All multiples of 9, so n = 9. I tried a 3x3 key first and got garbage, so that was wrong.

## Why not hill climbing

A 9x9 key is way too big. One row alone is 26^9 (about 5.4 trillion) options and there are 9 rows, and hill climbing needs a score that improves gradually, which you don't get until most of the key is right. The flag basically says the same thing.

Since Hill is linear, known plaintext is the way to go.

## Known plaintext

I guessed the start of the text from the Wikipedia article on the Hill cipher:

> The Hill cipher is a polygraphic substitution cipher that uses matrix operations to encrypt groups of characters using the same key for every block. It was introduced in 1929 by the American mathematician Lester S. Hill and was the first cipher of its type to make the simultaneous encryption of more than three symbols practical, although only to a limited extent.

My first guess had a few wrong words, so some blocks disagreed with each other. I solved using only the blocks that agreed, read the partly decrypted text, fixed the wrong words, and solved again. On the second pass all the blocks fit with no contradictions.

The setup: put the ciphertext blocks as rows of a matrix `C` and the plaintext blocks as rows of `P`. I want a matrix `X` with `C * X = P (mod 26)`. The crib gives 30+ blocks and I only need 9, so it's heavily overdetermined.

26 isn't prime, so normal Gaussian elimination can get stuck on pivots that have no inverse. The fix is to solve mod 2 and mod 13 separately (26 = 2 * 13) and combine with CRT:

```
X = 13*X2 + 14*X13  (mod 26)
```

(13 is 1 mod 2 and 0 mod 13, 14 is 0 mod 2 and 1 mod 13.)

Then multiply every ciphertext block by `X`, put the case and punctuation back, and the last paragraph says:

> Did you use hill climbing to solve this? If you did, you probably wouldn't know that the flag is idk{...} and only lowercase.

So the flag is at the very end.

## Script

```python
import numpy as np, re

ct = open('ciphertext.txt').read()
letters = [ord(c) - 65 for c in ct.upper() if c.isalpha()]
n = 9
C = np.array(letters[: len(letters) // n * n]).reshape(-1, n)

crib = ("The Hill cipher is a polygraphic substitution cipher that uses matrix operations "
        "to encrypt groups of characters using the same key for every block. It was "
        "introduced in 1929 by the American mathematician Lester S. Hill and was the first "
        "cipher of its type to make the simultaneous encryption of more than three symbols "
        "practical, although only to a limited extent.")
p = [ord(c) - 65 for c in crib.upper() if c.isalpha()]
k = len(p) // n
P = np.array(p[: k * n]).reshape(-1, n)

def solve_mod(Cb, Pb, m):
    # gauss-jordan mod a prime, solves Cb @ X = Pb
    A = np.hstack([Cb, Pb]) % m
    r, piv = 0, []
    for col in range(n):
        q = [i for i in range(r, len(A)) if A[i, col] % m]
        if not q: continue
        A[[r, q[0]]] = A[[q[0], r]]
        A[r] = A[r] * pow(int(A[r, col]), -1, m) % m
        for i in range(len(A)):
            if i != r: A[i] = (A[i] - A[i, col] * A[r]) % m
        piv.append(col); r += 1
    X = np.zeros((n, n), int)
    for i, col in enumerate(piv): X[col] = A[i, n:]
    return X

X2, X13 = solve_mod(C[:k], P, 2), solve_mod(C[:k], P, 13)
X = (13 * X2 + 14 * X13) % 26   # crt

dec = iter(''.join(chr(65 + v) for v in (C @ X % 26).ravel()))
out = ''.join((next(dec) if ch.isupper() else next(dec).lower()) if ch.isalpha() else ch for ch in ct)
print(re.search(r'idk\{.*?\}', out).group(0))
```

## Notes

- Careful copying the flag, it mixes `1` and `l` on purpose (`h1l1`, `c1imb1ng`, `h11l`).
- Keeping spaces and punctuation in the ciphertext made guessing the plaintext a lot easier.
