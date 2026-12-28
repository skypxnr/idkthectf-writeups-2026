# optimizationfast (rev, 500 pts)

> This challenge is about a marvelous, animated, revolutionary,
> gargantuan, obscure, legendary, unforgettable, and spectacular
> neighborhood.

Took me a second read to notice it, but the first letters spell
**MARGOLUS**. Neighborhood. As in the Margolus neighborhood from
cellular automata. That's a pretty specific nudge once you catch it,
and yep — that's exactly what the binary's doing.

Digging through the disassembly there are two separate things chained
together:

**Part 1 — a shift register with an ugly feedback function.** Every
round it shifts the register left one bit, the top bit falls off, and
what gets fed back in at the bottom is `(dropped bit) XOR f(register)`,
where `f` reads from like 15 different bit positions with nested
AND/OR/XOR. Looks like nonsense at first glance but a shift register can
only ever lose the one bit it drops each round, and that's always
recoverable from the feedback relation, so reversing it is mechanical
once you see the pattern.

**Part 2 — an actual Margolus-neighborhood cellular automaton**, running
on the whole 512-bit buffer laid out as a 64×8 grid. This is the
"Critters" rule specifically: partition the grid into 2×2 blocks, apply
a rule based on how many cells in the block are alive, and — the
defining Margolus thing — the block partition itself shifts diagonally
by one cell every other step, so you're not grinding on the same
block boundaries twice in a row.

Full pipeline, forward direction:

```
7 chunks (bytes 3-58)        -> shift register, per-chunk round count
remaining bytes (0-2, 59-63) -> same register, ~5.6M rounds
whole 512-bit buffer         -> 64x8 grid -> ~86k Critters steps
grid -> bytes -> hex output
```

Critters rule, since I had to look this up properly to get it right:

| live cells in block | what happens |
|---|---|
| 2 | nothing, leave it alone |
| 0, 1, or 4 | flip all four cells |
| 3 | flip all four, then rotate the block 180° |

Good news: this rule is its own kind of reversible mess, but it *is*
a bijection, so you can literally run the same rule backwards and just
check the live-count *after* undoing the flip to know whether you also
need to undo the rotation:

```python
def margolus_step_inverse(grid, phase):
    for r in range(phase, 64 + phase, 2):
        for c in range(phase, 8 + phase, 2):
            A, B, C, D = cell(r, c), cell(r, c+1), cell(r+1, c), cell(r+1, c+1)
            t = A + B + C + D
            if t == 2:
                continue
            A ^= 1; B ^= 1; C ^= 1; D ^= 1
            if t == 1:
                A, D = D, A
                B, C = C, B
```

Chained the inverse Critters pass, then the inverse 5.6M-round register
pass, then the 7 inverse chunk passes, and got a clean flag out. This
one was actually fast to run — unlike optimization3's bit-by-bit
polynomial search, both the Critters and register inversions are O(1)
per step, so the whole solve script finishes in under a second once
it's written correctly.

Checked it against the real binary same as the others, matched
`output.txt` byte for byte.

**Flag:** `idk{Th15_1s_T00_f4St_F0r_m3_8ut_h0W_Ab0ut_Y0u_cd1a8ee7fcae02f53}`
