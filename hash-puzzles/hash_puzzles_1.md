# Hash Puzzles 1

* **Points:** 300
* **Author:** Zemi
* **Description:** *"Ve got a hash. You've got a computer. Find the string that produces the exact SHA-256 digest below."*

## Challenge Overview

We are given a target SHA-256 hash:

```
5e90e15538b1c1985c83f6122e0452e9d4227474c2c7114a96c60c3131ad4e9c
```

The plaintext follows a strict format:

```
idktheCTF-2026:<nonce>
```

where `<nonce>` is a decimal integer in the range $[0, 20000000]$ with no leading zeroes (except for `0` itself).

## Approach

Because the search space is bounded to $20{,}000{,}001$ possible candidates, this is a straightforward brute-force search. Hashing ~20 million short ASCII strings with SHA-256 takes only a few seconds on a modern CPU (and even less using multiprocessing or a compiled language like C/Rust).

### Solve Script

```python
import hashlib

target = bytes.fromhex("5e90e15538b1c1985c83f6122e0452e9d4227474c2c7114a96c60c3131ad4e9c")
prefix = b"idktheCTF-2026:"

for nonce in range(20_000_001):
    candidate = prefix + str(nonce).encode()
    if hashlib.sha256(candidate).digest() == target:
        print("Found:", candidate.decode())
        break
```

Running the script locates the matching nonce at `19382417`.

## Solution

```
idktheCTF-2026:19382417
```