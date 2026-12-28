# ternary-ring (crypto, 100pts)
 
**Flag:** `idk{y0u_f0rg3d_7h3_73rn4ry_r1ng5}`
 
The challenge gives you one binary. You pass it a string and it prints `Nope.` or `Yep!`. The description talks about twelve stones in a circle, a book with 27 answers and "forging a key", which turned out to be a pretty literal description of what's inside.
 
## First look
 
```bash
file ternary-ring
strings -n 6 ternary-ring | grep -iE "nope|yep"
nm ternary-ring | grep -E "Main|Ternary|VM|Program"
```
 
It's a GHC (Haskell) binary and the symbols are still in it, which saved me a lot of time. I could see modules called `Program`, `VM` and `Ternary`, and from `main` the flow is basically:
 
```
input -> flagToRegs -> evalVM lut prog -> compare with targets (ringVerify)
```
 
So the input gets turned into registers, a program runs on them, and the result is checked against some constants.
 
## Pulling the data out
 
Haskell keeps its static data as closures, so I didn't bother reversing the machine code for this part. I just read the closures from the ELF file and walked the cons cells. That gave me:
 
- `prog`: 240 instructions (`Add`, `AddK`, `Mul`, `Rot`, `Lut`)
- `lut`: a table with 27 entries (the "book of twenty-seven answers")
- `targets`: 12 rows of 6 constants `(a, b, c, d, e, f)`, one per stone
 
## What it actually does
 
Everything works on numbers made of 11 base-3 digits, so values are below 3^11 = 177147. These are polynomials over GF(3) reduced by some degree-11 polynomial, so it's GF(3^11). Addition is digit by digit mod 3, and multiplication is polynomial multiplication plus reduction.
 
**Input encoding.** The flag has to be exactly 33 characters from `a-zA-Z0-9_{}`. Each character's index in that alphabet becomes 4 trits (least significant first). 33 × 4 = 132 trits, which fills 12 registers of 11 trits each. Those are the twelve stones.
 
**The program.** Each instruction updates its destination register in place:
 
- `Add` / `AddK`: add another register or a constant
- `Mul`: multiply by another register (in the field)
- `Rot`: rotate the trits
- `Lut`: look up a value using one trit from each of three registers, then multiply it by 243 and add it in
 
The important thing is that the destination is never also the other operand, so every instruction can be undone.
 
**The check.** For stone `i`, take `x = r[i]` and `y = r[i-1]` (it wraps around, hence "ring"). The binary needs:
 
```
x^2 + a*x*y + b*y^2 + c*x + d*y + e = f
```
 
with the constants from `targets[i]`.
 
## The annoying part: the field
 
I couldn't tell from the disassembly which reduction polynomial it used, or which way `Rot` rotates. So I ran the real binary in gdb with a known input (`abcdefghijklmnopqrstuvwxyzABCDEFG`) and grabbed the 12 left-hand-side values:
 
```
64404, 105851, 119365, 165488, 14198, 73953, 85234, 15142, 165733, 127418, 112985, 155097
```
 
Then I wrote a Python emulator of the VM and brute-forced reduction polynomials (skipping any with a root in GF(3)) and both rotation directions until all 12 numbers matched. Only one setup worked:
 
```
x^11 = 1 + 2x^2, rotating right
```
 
After that the emulator matched the binary exactly, so I could trust it for the rest.
 
## Solving it
 
**1. The ring.** If I fix `y = r[-1]`, each stone becomes a quadratic in `x`. With `B = a*y + c` and `C = b*y^2 + d*y + e - f`, completing the square in characteristic 3 gives:
 
```
x = B ± sqrt(B^2 - C)
```
 
I made log/antilog tables for the field, so square roots are just lookups. Then I tried all 3^11 starting values for `y`, followed the chain around all 12 stones (keeping both roots at each step), and kept only the chains that came back to the start. That left 2 solutions.
 
**2. Running the program backwards.** I went through the 240 instructions in reverse: subtract instead of add, rotate the other way, and multiply by the inverse for `Mul` using the log tables. For `Lut` I recomputed the table value from the registers that didn't change and subtracted it.
 
**3. Decoding.** I split the 132 trits into 33 groups of 4, turned them into alphabet indices, and mapped them to characters. Only one of the two solutions gave valid indices (all below 65):
 
```
idk{y0u_f0rg3d_7h3_73rn4ry_r1ng5}
```
 
## Checking it
 
```console
$ ./ternary-ring 'idk{y0u_f0rg3d_7h3_73rn4ry_r1ng5}'
Yep!
```
 
## What I took from this
 
- With symbols still in the binary, reading the data directly was much faster than reversing the code.
- If a program is built only from reversible steps, it isn't really a one-way check. Solve the end condition, then run it backwards.
- When I wasn't sure about details like the polynomial or the rotation direction, grabbing real values from gdb and matching them in my emulator was quicker than staring at assembly.
