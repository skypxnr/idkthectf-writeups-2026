# Hash Puzzles 3

* **Description:** *"Two was easy. How about three? Three messages. One fingerprint. Good luck."*

## Challenge Overview

We need to find three distinct ASCII strings with the prefixes:

* `red_<nonce1>`
* `blue_<nonce2>`
* `green_<nonce3>`

where each `<nonce>` is a decimal integer in the range $[0, 9999999]$ with no leading zeroes, such that all three SHA-256 digests share the exact same **first 7 hexadecimal characters** ($28$ bits).

The submission format is `red_<nonce1>|blue_<nonce2>|green_<nonce3>`.

## Approach

A naive search for a 3-way collision on a 28-bit prefix ($2^{28} = 268{,}435{,}456$ possible prefixes) can be solved quickly in three staged lookups:

1. **Precompute `red_` hashes:** Hash $N = 1{,}000{,}000$ `red_` candidates and store their 28-bit prefixes in a dictionary (`red_map`).
2. **Find `red_`–`blue_` collisions:** Hash $N = 1{,}000{,}000$ `blue_` candidates and record every 28-bit prefix that already exists in `red_map` into a much smaller dictionary (`rb_map`). The expected number of 2-way collisions is:
   $$
   \frac{N^2}{2^{28}} = \frac{10^{12}}{268{,}435{,}456} \approx 3{,}725
   $$
   Once built, `red_map` can be discarded to free memory.
3. **Match with `green_`:** Iterate through `green_` candidates until a 28-bit prefix appears in `rb_map`. With $\approx 3{,}725$ targets in `rb_map`, the expected number of `green_` hashes needed is:
   $$
   \frac{2^{28}}{3{,}725} \approx 72{,}063
   $$

To optimize hashing speed, we reuse pre-initialized `sha256` states for `b"red_"`, `b"blue_"`, and `b"green_"`, and pack the first 28 bits into an integer key:

```python
key = (d[0] << 20) | (d[1] << 12) | (d[2] << 4) | (d[3] >> 4)
```

### Solve Script

```python
import hashlib
import time

t0 = time.time()
red_base = hashlib.sha256(b"red_")
blue_base = hashlib.sha256(b"blue_")
green_base = hashlib.sha256(b"green_")

N = 1_000_000

# Step 1: Hash red_0 .. red_(N-1), keep 28-bit prefix -> nonce
red_map = {}
for i in range(N):
    h = red_base.copy()
    h.update(str(i).encode("ascii"))
    d = h.digest()
    key = (d[0] << 20) | (d[1] << 12) | (d[2] << 4) | (d[3] >> 4)
    red_map[key] = i

print(f"Red map: {len(red_map)} entries in {time.time() - t0:.2f}s")

# Step 2: Hash blue_0 .. blue_(N-1), collect collisions with red_map
rb_map = {}
for j in range(N):
    h = blue_base.copy()
    h.update(str(j).encode("ascii"))
    d = h.digest()
    key = (d[0] << 20) | (d[1] << 12) | (d[2] << 4) | (d[3] >> 4)
    if key in red_map:
        rb_map[key] = (red_map[key], j)

del red_map
print(f"Red-Blue collisions: {len(rb_map)} in {time.time() - t0:.2f}s")

# Step 3: Hash green_0 .. green_9999999 until we hit rb_map
for k in range(10_000_000):
    h = green_base.copy()
    h.update(str(k).encode("ascii"))
    d = h.digest()
    key = (d[0] << 20) | (d[1] << 12) | (d[2] << 4) | (d[3] >> 4)
    if key in rb_map:
        i, j = rb_map[key]
        s1 = f"red_{i}"
        s2 = f"blue_{j}"
        s3 = f"green_{k}"
        h1 = hashlib.sha256(s1.encode("ascii")).hexdigest()
        h2 = hashlib.sha256(s2.encode("ascii")).hexdigest()
        h3 = hashlib.sha256(s3.encode("ascii")).hexdigest()
        assert h1[:7] == h2[:7] == h3[:7]
        assert 0 <= i <= 9_999_999 and 0 <= j <= 9_999_999 and 0 <= k <= 9_999_999
        print(f"FOUND in {time.time() - t0:.2f}s (checked {k + 1} green hashes)")
        print(f"Submission: {s1}|{s2}|{s3}")
        print(f"{s1}   -> {h1}")
        print(f"{s2}  -> {h2}")
        print(f"{s3} -> {h3}")
        break
```

## Verification

The script collects 3,700 `red_`–`blue_` collisions and finds a 3-way match in 5.42 seconds after checking 108,490 `green_` candidates:

* `red_147061` $\rightarrow$ **`a30d022`**`0d49f3412fd1f8ce655b6d08ff7c119266d3ba40fc7586b136ae08f03`
* `blue_280671` $\rightarrow$ **`a30d022`**`957560818b06a469751150209ca9b60a008dccd37c22e68757cbd97c1`
* `green_108489` $\rightarrow$ **`a30d022`**`2a0cc54f623639cac30629366c9e7a7553e904c14594cedef0e15990d`

All three digests share the 7-hex-character prefix `a30d022`.

## Solution

```
red_147061|blue_280671|green_108489
```