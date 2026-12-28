# optimization2 (rev, 200 pts)

> I've saved so much time through compiler optimization. I've saved so
> much memory through stripping. But you're going to spend so much time
> because of it.

Yeah, no kidding. This one's stripped, so no `main`, no `scramble`
symbol, nothing to just click on in objdump's output and go "ah there it
is." Had to find the entry manually — look at what address gets loaded
into `rdi` right before the call to `__libc_start_main` (that's `main`'s
address), here `0x1169`. From there I just followed the calls, mostly in
Ghidra since raw asm for an optimized binary is painful to read by hand.

Once I got into it, the actual algorithm isn't *that* bad, just annoying
because it's repeated a lot. The 64-byte buffer gets split into 8 chunks
of 8 bytes, and each chunk goes through this, in order:

1. mix all 64 bytes together (each byte becomes `byte[i] + rotate(XOR of
   every other byte)`)
2. multiply-add the chunk as a 64-bit int: `x = x*0xC5 + 0xA9`, done a
   few hundred thousand times mod 2^64
3. mix again
4. an LFSR-style shift register, same deal, repeated a ton

The round counts aren't fixed, they're derived from the chunk index:

```
mul_rounds  = (i * 0x71edd  ^ 0x30f9) & 0xfffff
lfsr_rounds = (i * 0x38de82 ^ 0x5bd1) & 0xfffff
```

None of this is actually hard to reverse once you see it, it's just
tedious — everything here is invertible:

- the mix step: walk bytes 63 down to 0 and subtract instead of add
- the multiply: `x = (x - 0xA9) * modinverse(0xC5, 2**64)`
- the LFSR: shift the other way and recover the bit it dropped from the
  feedback math

Wrote it up in Python, went chunk 7 down to chunk 0 (order matters,
undo last thing first):

```python
import struct

M = (1 << 64) - 1
taps = sum(1 << (63 - k) for k in (13, 21, 34, 35, 43, 45, 51, 63))
rest = taps & ~1
inv = pow(0xc5, -1, 1 << 64)

def unmix(b):
    for i in range(63, -1, -1):
        x = 0
        for j in range(64):
            if j != i:
                x ^= b[j]
        x = ((x << 1) | (x >> 7)) & 255
        b[i] = (b[i] - x) & 255

b = bytearray.fromhex(open("output.txt").read().strip())
for i in range(7, -1, -1):
    q = struct.unpack_from("<Q", b, i * 8)[0]
    for _ in range(((i * 0x38de82) ^ 0x5bd1) & 0xfffff):
        o = (q << 1) & M
        q = o | ((q >> 63) ^ (bin(o & rest).count("1") & 1))
    struct.pack_into("<Q", b, i * 8, q)
    unmix(b)

    q = struct.unpack_from("<Q", b, i * 8)[0]
    for _ in range(((i * 0x71edd) ^ 0x30f9) & 0xfffff):
        q = ((q - 0xa9) * inv) & M
    struct.pack_into("<Q", b, i * 8, q)
    unmix(b)

print(bytes(b).decode())
```

Fed the recovered flag back through the actual binary afterward just to
be sure, and it spat out the exact same `output.txt`, so I knew I had it
right before even submitting.

**Flag:** `idk{G3tT1ng_f4stEr_f0R_m3_4nd_S10w3r_For_y0U_7cb495cd50e9082f15}`
