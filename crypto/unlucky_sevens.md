# Unlucky sevens — CTF Writeup

**Category:** Cryptography / Coding Theory  
**Flag:** `idk{h4mm1ng_7s_ar3_lucky_6s}`

---

## 1. Challenge Overview

We are given a single text file, `message.txt`, along with the following prompt:

> *Some sevens were never meant to be trusted. Good thing luck corrects itself. But bad luck always leaves a trail.*

Inspecting `message.txt` shows 56 seven-digit strings arranged in 8 rows of 7 blocks, composed strictly of the digits `6` and `7`:

```text
7666666 6667766 6667666 6676767 7766667 7776667 7667666
6777666 7767677 7777766 7677766 7666776 6666667 6777767
6666766 6667766 6766777 7776767 7767767 7676667 7667666
7766766 7666667 7767676 7766767 6776776 7666666 6666667
7766766 6776666 7767677 6766777 6667666 7666666 7766767
6767666 7666777 7666776 6666676 7666666 7666666 6766776
6667766 6667676 6667666 7776776 7767767 6667666 6667676
6776766 6666676 7766667 6766666 6666777 6676666 7776777
```

---

## 2. Step 1: Binary Mapping & Hamming(7,4) Decoding

Two digits (`6` and `7`) naturally suggest a binary encoding, and the 7-bit block length paired with *"Good thing luck corrects itself"* strongly points to a **Hamming(7,4)** error-correcting code.

Mapping `6 -> 0` and `7 -> 1` converts the input into 56 7-bit codewords. In standard even-parity Hamming(7,4), the 7 bit positions are ordered as $(p_1, p_2, d_1, p_4, d_2, d_3, d_4)$, where $p_1, p_2, p_4$ are parity bits and $d_1, d_2, d_3, d_4$ are the 4 data bits.

The parity check (syndrome) bits are calculated as:

$$c_1 = b_1 \oplus b_3 \oplus b_5 \oplus b_7$$
$$c_2 = b_2 \oplus b_3 \oplus b_6 \oplus b_7$$
$$c_4 = b_4 \oplus b_5 \oplus b_6 \oplus b_7$$
$$\text{syndrome} = c_1 + 2c_2 + 4c_4$$

Running this check across all 56 codewords produces a non-zero syndrome (`1` through `7`) for **every single block**:

```text
Syndromes (1..7):
[1, 1, 4, 1, 4, 7, 5, 5, 6, 1, 3, 2, 7, 7,
 5, 1, 6, 2, 5, 5, 5, 6, 6, 1, 1, 2, 1, 7,
 6, 1, 6, 6, 4, 1, 1, 6, 5, 2, 6, 1, 1, 1,
 1, 2, 4, 3, 5, 4, 2, 4, 6, 4, 2, 4, 3, 4]
```

This confirms a single-bit error was intentionally flipped in every codeword. Flipping the bit at position `syndrome - 1`, extracting the 4 data bits $(d_1, d_2, d_3, d_4)$, and packing consecutive nibbles (MSB first) produces 28 bytes:

```text
Data bytes (hex):
04 0d 18 4c 1c 46 0c 04 5d 1d 46 32 5e 00
68 15 00 52 36 00 06 42 06 10 2c 01 07 0f
```

---

## 3. Step 2: Identifying the Second Layer (XOR)

Every single byte in the recovered 28-byte buffer has its most significant bit clear (`0x00`–`0x68`), including three `0x00` bytes. This is a strong indicator of 7-bit ASCII plaintext XORed with an ASCII key.

Since we know the flag format is `idk{...}`, we can run a known-plaintext attack against the start and end of the data:

* `data[0:4] ^ b"idk{"` $\rightarrow$ `b"mis7"`
* `data[27] ^ ord("}")` $\rightarrow$ `b"r"`

The fact that both checks produce clean, readable ASCII characters suggests a **repeating-key XOR** cipher.

---

## 4. Step 3: Key Length & Key Recovery

We test candidate repeating-key lengths from `4` to `28`, keeping only lengths where applying the known key bytes (`mis7` at indices `0..3` and `r` at `27 % klen`) yields printable ASCII across every corresponding position:

```text
klen=10: idk{...v..+[-7... ..k+u'...}
klen=11: idk{.4....._7s_.r.....ky_6.}
klen=16: idk{.......@....m;E7.......}
klen=17: idk{......4......?_s1......}
klen=18: idk{.....o........[iuu.....}
klen=19: idk{..../..........mo11....}
klen=20: idk{...v............k+u'...}
klen=22: idk{.4................ky_6.}
klen=23: idk{n..................}Er0}
klen=28: idk{.......................}
```

**`klen = 11`** immediately stands out, revealing a very plausible leetspeak flag structure:

```text
idk{.4....._7s_.r.....ky_6.}
```

With the key length fixed at 11, we already know:
* `key[0..3] = "mis7"`
* `key[5] = "r"`

Brute-forcing the remaining 6 key positions (`4, 6, 7, 8, 9, 10`) such that all decrypted flag characters fall within `[a-zA-Z0-9_]` quickly narrows down the candidates and reveals the 11-byte key:

```text
key = b"mis7trails!"
```

This also ties back nicely to the challenge prompt: *"But bad luck always leaves a trail."*

---

## 5. Complete Solve Script

```python
with open("message.txt") as f:
    words = f.read().split()

nibbles = []
for w in words:
    # Map '6' -> 0, '7' -> 1
    bits = [0 if c == "6" else 1 for c in w]

    # Standard even-parity Hamming(7,4) syndrome
    c1 = bits[0] ^ bits[2] ^ bits[4] ^ bits[6]
    c2 = bits[1] ^ bits[2] ^ bits[5] ^ bits[6]
    c4 = bits[3] ^ bits[4] ^ bits[5] ^ bits[6]
    syn = c1 + (c2 << 1) + (c4 << 2)

    # Flip the erroneous bit
    if syn:
        bits[syn - 1] ^= 1

    # Extract 4 data bits: d1, d2, d3, d4 (positions 3, 5, 6, 7)
    nibbles.append((bits[2] << 3) | (bits[4] << 2) | (bits[5] << 1) | bits[6])

# Pack consecutive 4-bit nibbles into bytes (MSB first)
data = bytes((nibbles[i] << 4) | nibbles[i + 1] for i in range(0, len(nibbles), 2))

# Decrypt with the 11-byte repeating XOR key
key = b"mis7trails!"
flag = bytes(b ^ key[i % len(key)] for i, b in enumerate(data)).decode()

print(flag)
```

---

## 6. Flag

```text
idk{h4mm1ng_7s_ar3_lucky_6s}
```