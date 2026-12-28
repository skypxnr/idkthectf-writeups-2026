# vernamvernamvernam (Crypto, 200 pts) - idkTheCTF

**Author:** pork_roast / Highest-Climber
**Flag:** `idk{y0U_mU57_bE_a_m4G1c14n!_64338b18f209d89603607deeab0020ea894}`

## The challenge

> I was told the Vernam Cipher is impossible to break. My random number generator takes too long to generate the key though, so I just reused it. No big deal, right?

We get three files: `ciphertext1.bin` (505 bytes), `ciphertext2.bin` (501 bytes) and `ciphertext3.bin` (488 bytes).

The title and description give the whole game away. The Vernam cipher is the one-time pad, and it's only unbreakable if you never reuse the key. Here the key was reused for all three messages.

## Why key reuse is fatal

Encryption is just XOR: `C = P ^ K`. If two messages share a key and you XOR the ciphertexts together, the key drops out:

```
C1 ^ C2 = (P1 ^ K) ^ (P2 ^ K) = P1 ^ P2
```

So you're left with two English texts XORed together. That's still a puzzle, but a very solvable one, because English is predictable. Once you figure out any one of the plaintexts, you get the key, and the key opens everything else. This is called the "many-time pad" attack.

## How I solved it

### 1. Quick look

The files are about 500 bytes each, so the key is at least that long. The important point is that byte `i` of every message was XORed with the same key byte `K[i]`.

### 2. Rebuilding the key one byte at a time

Everything should decrypt to normal printable text. For each position `i`, I tried all 256 possible key bytes and threw out any that made one of the three messages come out as unprintable junk. That narrows things down a lot, but a handful of candidates usually survive.

To pick between them, I ran a beam search. I went through the key byte by byte, scored how English-like the decrypted letters looked using a small character n-gram model, and only kept the best few hundred partial keys at each step. I fed the model some ordinary English plus some text about one-time pads, since the messages turned out to be about exactly that.

After a few minutes, messages 1 and 2 came out as clean English. The first one begins:

> unlike most encryption methods, the one-time pad (OTP) provides perfect secrecy when used correctly. It works by converting a readable message, known as plaintext, into an encrypted message called ciphertext...

A few key bytes were still slightly off, so some words came out garbled, like `rHinvented`. Since I could read the other messages at the same position, it was easy to see what the real letter was (`reinvented`) and fix the key byte.

### 3. Decrypting message 3

XORing the clean `ciphertext3` with the recovered key gives:

> the concept dates back to 1882, when Frank Miller first described it. In 1917, the method was independently reinvented, and Gilbert Vernam received a patent in 1919 for an encryption operation associated with it. Joseph Mauborgne later recognized the importance of random, single-use keys. Some pads were printed on flammable material for easy destruction. The one-time pad makes it impossible for you to decrypt this flag: **idk{y0U_mU57_bE_a_m4G1c14n!_64338b18f209d89603607deeab0020ea894}**

The flag sits at the very end of the message (around bytes 424 to 487). Messages 1 and 2 both decrypt to normal English at those positions too, which tells us the key bytes there are right.

## Decryption script

With the key in hand, the final step is just an XOR (full script with the recovered key: [`solve.py`](solve.py)):

```python
import sys

key = bytes.fromhex("<recovered key, hex>")
ct = open(sys.argv[1], "rb").read()
print(bytes(a ^ b for a, b in zip(ct, key)).decode("latin-1"))
```

## What I took away from it

- Never reuse a one-time-pad key. Reusing it even once hands the attacker `P1 ^ P2`, and with three messages the key falls out quickly.
- A language model (even a simple n-gram one) is a great tool for picking the right key byte when several look plausible.

## Flag

```
idk{y0U_mU57_bE_a_m4G1c14n!_64338b18f209d89603607deeab0020ea894}
```
