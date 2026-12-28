# esrever

Category: Cryptography

## Challenge

We are given the clue “It’s reversed, but not this kind of reversed”, itself written backwards, and this ciphertext:

```
rwp{Z_g0_A_4mw_a_G0_z_yu0wvu3u75yuzv9yzy3u738483y200wux71y30742}
```

Flag format: `idk{...}`

## Recon

The braces, underscores and digits look like an ordinary flag, so only the letters seem to be changed.

Reading the string backwards would move `{` and `}` to the wrong places. The ciphertext already has them where a flag should, so the characters are in the right order. This matches the clue: something is reversed, but it is not the order of the text.

The prefix `rwp` stands where we expect `idk`. That gives three known pairs:

| Cipher | Plain | Alphabet positions (A = 1) |
| --- | --- | --- |
| `r` | `i` | 18 and 9 |
| `w` | `d` | 23 and 4 |
| `p` | `k` | 16 and 11 |

Each pair adds up to 27. A Caesar shift would keep the same difference between cipher and plain letters, but these differences are not the same. A constant sum means the alphabet is mirrored.

## The Atbash cipher

Atbash reverses the alphabet: the first letter swaps with the last, the second with the second last, and so on.

```
Plain:  abcdefghijklmnopqrstuvwxyz
Cipher: zyxwvutsrqponmlkjihgfedcba
```

Case is preserved, and digits and symbols stay as they are. It has no key, and applying it twice returns the original text, so one function both encrypts and decrypts.

## Solution

```python
ct = "rwp{Z_g0_A_4mw_a_G0_z_yu0wvu3u75yuzv9yzy3u738483y200wux71y30742}"

def atbash(s):
    res = []
    for c in s:
        if 'a' <= c <= 'z':
            res.append(chr(ord('z') - (ord(c) - ord('a'))))
        elif 'A' <= c <= 'Z':
            res.append(chr(ord('Z') - (ord(c) - ord('A'))))
        else:
            res.append(c)
    return "".join(res)

print(atbash(ct))
```

For each letter, `ord(c) - ord('a')` finds its distance from the start of the alphabet. Subtracting that distance from `ord('z')` picks the letter the same distance from the end. Uppercase letters work the same way, and everything else is copied unchanged.

Output:

```
idk{A_t0_Z_4nd_z_T0_a_bf0def3f75bfae9bab3f738483b200dfc71b30742}
```

The readable part, “A to Z and z to a”, describes the cipher and confirms the answer.

## Flag

`idk{A_t0_Z_4nd_z_T0_a_bf0def3f75bfae9bab3f738483b200dfc71b30742}`

## Takeaways

- A known flag prefix is a quick way to identify a substitution cipher.
- A constant difference between letter pairs suggests Caesar. A constant sum suggests Atbash.
- The long tail looks like random hex, so copy it exactly instead of retyping it.
