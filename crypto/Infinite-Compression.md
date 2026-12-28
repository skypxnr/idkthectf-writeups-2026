# Infinite Compression
**Category:** Crypto

## Challenge
only got a tiny 2752 byte file called `archive.icf`, no source code or binary, just a simple note about a research group compressing a huge dataset into a tiny file.

## What I tried
after getting the 64 raw bytes out, xoring with `0x6d` still looked like total garbage (58/64 unique bytes, totally flat popcounts). honestly wasted way too long here trying everything on `raw` and `raw ^ 0x6d`: single byte ops, repeating xor keys (even indexed by `j%p`, `pr%p`, `off%p`), splitmix64, fmix64, fnv1a, crc32, sha256, md5, blake2b, rc4, lfsrs, python/java random, aes, chacha20, gf(2) bit-7 checks, single shifted affine masks, quadratic masks, all 0 hits.

## Solution
looked at the raw bytes first, starts with magic `ICF1`, node count `138` (`0x8a`), root id `137`, and a 157 byte metadata string at offset 14:

```text
ICF1 nonce 0x51A7; h=SHA256(metadata||root_length_be); s0=int(h); for i: s=(s*0x100000001B3+h[i%32]+i+0x9E3779B97F4A7C15) mod 2^256; index=s mod root_length.
```

parsed the rest record by record until exact eof (2752 bytes), nodes were `0x00` LIT, `0x01` CAT, `0x02` REP, `0x03` OP3, `0x05` OP5, `0x06` OP6, and `0x08` OP8. knew the varints were big-endian base-128 because the last one (`86 83 ff 6e`) decoded to `0xC0FFEE`.

the graph is two halves `A` (node 66) and `B` (node 133), each length `2^139`, made of repeated `0x00` bytes with 32 literal 1-byte leaves in each. on top sit `OP6(66, 133, 0x25)` (length `2^140`), `OP5(134, 0x6d)`, `OP3(135)`, and root `OP8(136, 0xC0FFEE)`.

ran the metadata prng for `i=0..63` to get the 64 indices `j`. treating `OP3` as reverse and `OP6` as byte interleave rotated left by `0x25` made all 64 indices land right on the 64 literal bytes (32 in A, 32 in B), zero misses and no index shift from `0xC0FFEE`:

```python
p_rev = root_len - 1 - j
p_int = (p_rev + 0x25) % root_len
off, side = divmod(p_int, 2)  # 0 -> A, 1 -> B
```

finally stopped shotgunning random ciphers and realized i never tried a linear combo of two different bytes of `j`. set `j0 = j & 0xff` and `j1 = (j >> 8) & 0xff`, solved `a*j0 + b*j1 + c == raw[t] ^ 0x6d ^ b"idk{"[t] (mod 256)` for `t=0..3`, and it hit on the first run with `a=238` (`0xEE`, literally `0xC0FFEE & 0xff`), `b=1`, `c=0`.

so `OP5` really was `child[idx] ^ 0x6d` and `OP8` was:

```python
child[idx] ^ ((idx * arg + (idx >> 8)) & 0xff)
```

evaluated the whole tree recursively with that and all 64 bytes printed cleanly.

## Why it worked
the huge virtual string is never actually materialized, its just a node tree you can evaluate at any single index `j`. knowing the flag starts with `idk{` gave 4 known plaintext bytes, which was enough to solve the small linear formula hiding inside `OP8`.

## Flag
`idk{compressed_positions_require_symbolic_index_algebra_solvers}`

---
