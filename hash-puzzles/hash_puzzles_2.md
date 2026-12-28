# Hash Puzzles 2

* **Points:** 300
* **Author:** Zemi
* **Description:** *"Two different messages. One matching fingerprint. SHA-256 is supposed to make collisions practically impossible. Fortunately, we're only interested in part of the hash."*

## Challenge Overview

We need to find two distinct ASCII strings of the form:
* `left_<nonce1>`
* `right_<nonce2>`

where each `<nonce>` is a decimal integer in the range $[0, 9999999]$ with no leading zeroes, such that the SHA-256 digests of the two strings share the same **first 9 hexadecimal characters** ($36$ bits).

The submission format is `left_<nonce1>|right_<nonce2>`.

## Approach

Instead of searching for a specific preimage (which would take on the order of $2^{36} \approx 6.87 \times 10^{10}$ hashes), we only need *any* pair of `left_` and `right_` inputs that collide on their 36-bit prefix.

By the **birthday paradox** (meet-in-the-middle), if we precompute a lookup table of $N$ `left_` hashes and then iterate through `right_` hashes checking for a match, the expected number of `right_` hashes needed to find a collision is:

$$
\frac{2^{36}}{N}
$$

Choosing $N = 500{,}000$:
* Building the table takes under 2 seconds and uses very little memory.
* The expected number of `right_` hashes to check is $\frac{2^{36}}{500{,}000} \approx 137{,}439$.

To speed things up further, we clone pre-initialized `sha256` states for `b"left_"` and `b"right_"` and extract the first 36 bits directly as an integer key:

```python
key = (d[0] << 28) | (d[1] << 20) | (d[2] << 12) | (d[3] << 4) | (d[4] >> 4)
```

### Solve Script

```python
import hashlib
import time

t0 = time.time()
left_base = hashlib.sha256(b"left_")
right_base = hashlib.sha256(b"right_")

# Build table of 500,000 left hashes (36-bit prefix = first 9 hex chars)
table = {}
N_LEFT = 500_000

for i in range(N_LEFT):
    h = left_base.copy()
    h.update(str(i).encode("ascii"))
    d = h.digest()
    key = (d[0] << 28) | (d[1] << 20) | (d[2] << 12) | (d[3] << 4) | (d[4] >> 4)
    table[key] = i

print(f"Built table of {len(table)} left hashes in {time.time() - t0:.2f}s")

for j in range(10_000_000):
    h = right_base.copy()
    h.update(str(j).encode("ascii"))
    d = h.digest()
    key = (d[0] << 28) | (d[1] << 20) | (d[2] << 12) | (d[3] << 4) | (d[4] >> 4)
    if key in table:
        i = table[key]
        s1 = f"left_{i}"
        s2 = f"right_{j}"
        h1 = hashlib.sha256(s1.encode("ascii")).hexdigest()
        h2 = hashlib.sha256(s2.encode("ascii")).hexdigest()
        assert h1[:9] == h2[:9]
        print(f"FOUND in {time.time() - t0:.2f}s (checked {j + 1} right hashes)")
        print(f"Submission: {s1}|{s2}")
        print(f"{s1} -> {h1}")
        print(f"{s2} -> {h2}")
        break
```

## Verification

Running the script finds a collision in under 2 seconds after checking 60,439 `right_` candidates:

* `left_199687` $\rightarrow$ **`eb655fd58`**`9063fe88928526b1031dea8d76b5d78cc5b23c7fab91663581cf5b8`
* `right_60438` $\rightarrow$ **`eb655fd58`**`bc8ce7e067ffde0118e79c01b1da0d0f84473f73bafaad8fa11afca`

Both digests share the 9-hex-character prefix `eb655fd58`.

## Solution

```
left_199687|right_60438
```