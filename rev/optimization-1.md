# optimization1 (rev, 100 pts)

Description this time:

> Time for some... pie? PIE? Pi? I forgot.

I half expected this to be about PIE (position-independent executables)
since that's a common rev pun, but nope — the binary isn't even PIE
related here, it's a straight-up bit permutation inside each byte.

Disassembling `scramble`, instead of one clean loop like optimization0,
it's a wall of `movzx`/`mov` pairs, each one yanking a single bit from
somewhere in the byte and writing it somewhere else. Tedious to read but
not hard — you just track, for every output bit position, which input
bit it pulled from. Counting from MSB = position 0:

| out pos | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| comes from in pos | 7 | 1 | 4 | 0 | 2 | 3 | 5 | 6 |

To undo it you just do the mapping backwards — for every output byte,
put each bit back where it started:

```python
p = [7, 1, 4, 0, 2, 3, 5, 6]

data = bytes.fromhex(open("output.txt").read().strip())
flag = ""
for c in data:
    new = f"{c:08b}"
    old = [""] * 8
    for i, j in enumerate(p):
        old[j] = new[i]
    flag += chr(int("".join(old), 2))

print(flag)
```

and the flag just falls out. The "pi" hint in the description — I think
it's just there because the challenge name has π jokes in it, nothing
you actually need to solve this.

**Flag:** `idk{D1d_y0U_n0t1C3_pi_1n_th3_p3rMu7A7i0n?_77d1989bea50162ae46b3}`
