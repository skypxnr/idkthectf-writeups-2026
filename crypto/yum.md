# 😋

Category: Cryptography

## Challenge

We are given one image with the caption “My favorite breakfast that I look forward to every week”. It shows a plate and a fork, with this hex string on the plate:

```
5eb67f9f8409b9c3f739735633cbdf92121393d0e13bd0f464b1b2a6a15ad2dc
```

## Recon

The string is 64 hex characters, or 256 bits. That is the length of a SHA-256 digest.

The caption asks for a breakfast food, and the thing on the plate is a hash. Together they suggest **hash browns**.

## First attempt

I hashed a list of breakfast foods, including `hashbrown`, `hash brown` and `hash browns`, with several capitalizations and wrappers. None of the 414 variants matched.

The mistake was hashing the whole dish name. The image already supplies the “hash”, so only the other half of the name should be the input.

## Solution

Hashing `brown` gives an exact match:

```python
import hashlib

target = "5eb67f9f8409b9c3f739735633cbdf92121393d0e13bd0f464b1b2a6a15ad2dc"
print(hashlib.sha256(b"brown").hexdigest() == target)  # True
```

The input is lowercase with no trailing newline. `Brown` and `brown` followed by a newline both give different digests.

Hash + brown = **hash brown**.

## Takeaways

- A 64-character hex string is a good sign of SHA-256, though other 256-bit hashes look the same.
- In a pun challenge, the hash itself can be part of the answer.
- When whole phrases fail, try the individual words.
