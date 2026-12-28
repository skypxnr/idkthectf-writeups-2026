# twenty-four bytes (crypto, 300)

idktheCTF 2026. Lots of files, but most are noise: `oven_log.txt`, `recipe_vault.bin`, `signing_timings.csv`, the intern notes. The flag in `chall.py` and the code in receipt #1009 are fake too. The real data is `output.txt`: a public key `Q`, nine ECDSA signatures, and `ct`.

## The bug

Nonces come from `os.urandom(24)`, which is 192 bits. The curve order is 256 bits. So every nonce has 64 leading zero bits. That's a Hidden Number Problem, which a lattice can solve.

## Attack

From `s*k = h + r*d (mod n)` I get, for each signature:

```
k_i = t_i*d + u_i (mod n)
t_i = r_i / s_i
u_i = h_i / s_i
k_i < 2^192
```

Nine signatures leak 9 x 64 = 576 bits and `d` only has 256, so there's enough. I centred the nonces by subtracting 2^191 and built an 11-dimensional lattice scaled by n:

```
rows 0..8 : n^2 on the diagonal
row 9     : t_0*n ... t_8*n, 2^192, 0
row 10    : u_0*n ... u_8*n, 0, 2^191*n
```

I didn't have fpylll or Sage in the sandbox, so I wrote a small exact LLL with Python `Fraction`. At this size it runs fast. One row of the reduced basis has `d * 2^192` in the second-to-last slot. I checked `d*G == Q` to be sure.

## Decrypting

```python
key = hashlib.sha256(d.to_bytes(32, "big")).digest()
stream = hashlib.shake_256(key).digest(len(ct))
flag = bytes(x ^ y for x, y in zip(ct, stream))
```

## Flag

`idk{tw3nty_f0ur_byt3s_w4snt_3n0ugh}`

## Notes

- Even a few biased nonce bits are enough once you have a handful of signatures.
- Use deterministic nonces (RFC 6979) or a full-range random nonce.
