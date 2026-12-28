# optimization0 (rev, 100 pts)
 
Got handed a binary called `optimization0` and an `output.txt` full of hex.
Challenge description says:
 
> Reversing this is as simple as 0, 1, 2, 3!
 
which is basically a giant neon sign pointing at "this is XOR with the index."
 
Popped the binary into objdump (`objdump -d -M intel --no-show-raw-insn`)
and found the scramble loop almost immediately — nothing fancy, just:
 
```c
for (int i = 0; i < len; i++)
    out[i] = in[i] ^ i;
```
 
So each byte gets XORed with its own position in the buffer. XOR being
XOR, doing it a second time undoes it, so you don't even need to think
about "inverting" anything — just run the exact same operation on the
output:
 
```python
data = bytes.fromhex(open("output.txt").read().strip())
flag = bytes(b ^ i for i, b in enumerate(data))
print(flag.decode())
```
 
Ran it, got the flag immediately, no drama.
 
**Flag:** `idk{7H47_W45_C0mP13731y_uN0P7!M!z3d_097c3079732b0815c032eae8fb4}`
 
