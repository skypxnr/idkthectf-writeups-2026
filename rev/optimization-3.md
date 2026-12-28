# optimization3 (rev, 300 pts)

> Everyone knows Rivest because of RSA. A little known paper from 2001
> helped me write this challenge.

This hint had me stuck for a bit honestly — RSA's obviously not involved
here, there's no modular exponentiation, no primes anywhere in the
binary. Took some searching to land on what Rivest paper from 2001 could
possibly matter, and it turns out he wrote about permutation
polynomials mod 2^n — basically, when is a weird mashup of `+`, `×`,
`&`, `|`, `^` on fixed-width integers actually a bijection, and if it
is, how do you invert it.

Same overall structure as optimization2 (8 chunks, mix step, per-chunk
transform), but this time the per-chunk transform is this nasty
polynomial `f(x)` built from a pile of powers of x combined with
bitwise ops:

```c
u64 a = x*x, c = x*a, b = a*a;
u64 P = ...bunch of terms mixing x, a, c, b with +, *, constants...;
u64 rc = ((x6 & mask) + (x2 | mask) + P) ^ k1;
return rc + ((x13 << 3) ^ k2);
```

My first instinct was "there's no way I'm algebraically inverting that,"
and I was right — you don't need to. The trick (this is the Rivest
paper thing): for any function built purely out of `+`, `-`, `×`, `&`,
`|`, `^` with no bit-losing shifts, bit *k* of the output only ever
depends on bits 0 through *k* of the input. So you can recover `x` one
bit at a time starting from the bottom, and earlier bits you've already
locked in never get messed up by later fixes:

```c
u64 x = 0, d;
while ((d = f(x) ^ y)) {
    x ^= d & -d;   // flip the lowest bit that's still wrong
}
```

Each loop iteration fixes exactly one more bit, so worst case it's 64
iterations and you're done — assuming `f` really is a bijection, which
it has to be for this to terminate, and it does.

Round counts per chunk come from `((i*4 | i) * 0x4eec6) ^ 0x95caa`, and
with hundreds of thousands of rounds per chunk, doing this bit-recovery
loop in Python was painfully slow, so I just wrote it in C and compiled
with `-O3 -march=native`. Whole thing runs in about 12 seconds, way
better than watching Python chug for ten minutes.

Verified the same way as before — ran the flag back through the binary,
got an exact match against `output.txt`.

**Flag:** `idk{7h1S_1s_s0_fa57_Bu7_cAn_w3_G0_f4St3r?_fc9387294f3b76861cf44}`
