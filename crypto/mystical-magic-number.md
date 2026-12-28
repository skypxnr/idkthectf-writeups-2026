# Mystical Magic Number (crypto, 100)
 
idktheCTF 2026. Two files: `secret.txt` (a wall of random-looking symbols) and `glevwix.txt` (a short string).
 
## What I noticed
 
The second file's name looked off. `glevwix` shifted back by 4 letters is `charset`. So that file is an alphabet, not a message.
 
It has 67 unique characters, so the encoding is base 67 with that string as the digit order (position 0 is the first character, and so on).
 
## Decoding
 
Normal base64 tools won't work because the alphabet is custom. The trick is to treat the whole of `secret.txt` as one big base-67 number and turn that into bytes:
 
```python
a = open("glevwix.txt").read().strip()
s = open("secret.txt").read().strip()
 
n = 0
for c in s:
    n = n * len(a) + a.index(c)
 
print(n.to_bytes((n.bit_length() + 7) // 8, "big").decode("latin1"))
```
 
That prints a taunting message from the "Mason" rejecting the application, with the flag at the end.
 
## Flag
 
`idk{cuSt0m_ch4r53t_n_b4s3_ftw!}`
 
## Notes
 
- Count the unique characters in a custom alphabet to find the base.
- A small extra file with a strange name is usually a key. Try shifting the name.
 
