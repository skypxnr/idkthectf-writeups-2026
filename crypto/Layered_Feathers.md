# Layered Feathers

Category: Cryptography

## Challenge

“Some feathers got lost in the sauce can you find them?” We are given `chall.txt`, a long Base64-looking string beginning `NTEgNjUgMzIg...` and ending in `=`.

Flag format: `idk{...}`

## Overview

The flag is wrapped in five layers, removed in this order:

1. Base64
2. Decimal ASCII
3. Hex
4. Caesar shift of -3 on letters
5. ROT47

## Layers 1 to 3: encodings

The character set and the `=` padding point to Base64. Decoding it gives numbers separated by spaces:

```
51 65 32 51 53 32 51 67 ...
```

These are decimal ASCII codes. For example, `51` is `3`, `65` is `A` and `32` is a space. Converting them gives:

```
3A 35 3C 4F 33 60 46 35 ...
```

This is hex. Decoding it gives:

```
:5<O3`F5_7r07e2H96F07`@4<0H@86H96FQ
```

## Layer 4 and 5: finding the hidden shift

The text is printable symbols, so ROT47 is a natural guess. ROT47 rotates the 94 printable ASCII characters from `!` to `~` by 47 places. Applying it directly gives:

```
idk~b1ud0fC_f6awheu_f1ock_wogewheu"
```

This is close. `idk`, `b1`, `d0f` and `f1ock` are right, but other characters are wrong. We expect `{` where there is `~`, and `}` where there is `"`.

Comparing each bad character with the hex output shows a pattern. Every one of them came from a letter before ROT47: `O`, `F`, `r`, `e`, `H` and `Q`. Characters that came from digits or symbols were already correct.

So a second cipher had shifted only the letters. Shifting them back by 3 before ROT47 fixes every error:

```
Before: :5<O3`F5_7r07e2H96F07`@4<0H@86H96FQ
After:  :5<L3`C5_7o07b2E96C07`@4<0E@86E96CN
```

The order matters. The Caesar step must be undone first, because ROT47 turns many letters into symbols.

## Solution

```python
import base64

s = open("chall.txt").read().strip()

# 1. Base64
decimals = base64.b64decode(s).decode()

# 2. Decimal ASCII
hex_text = "".join(chr(int(x)) for x in decimals.split())

# 3. Hex
raw = bytes.fromhex(hex_text.replace(" ", "")).decode()

# 4. Caesar -3, letters only
def unshift(c):
    for base in ("a", "A"):
        if 0 <= ord(c) - ord(base) < 26:
            return chr((ord(c) - ord(base) - 3) % 26 + ord(base))
    return c

shifted = "".join(unshift(c) for c in raw)

# 5. ROT47
flag = "".join(
    chr(33 + (ord(c) - 33 + 47) % 94) if 33 <= ord(c) <= 126 else c
    for c in shifted
)
print(flag)
```

## Flag

`idk{b1rd0f@_f3ather_f1ock_together}`

It is a leetspeak version of “birds of a feather flock together”, which explains the feathers in the prompt. Note the `@`, which is easy to mistype as `a`.

## Takeaways

- Decode one layer at a time and check what the output looks like.
- A nearly readable result usually means one step is missing, so keep the parts that work.
- Compare wrong characters with their inputs to find what they have in common.
