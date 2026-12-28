# Come on.. not Island Man again!
**Category:** Misc / Forensics

## Challenge
gave us `contracts.pdf`, 95 pages of redacted pages

## What I tried
wasnt going to read 95 pages by eye so i just looked at the raw bytes in python. tried single byte xor on the `/Hidden` hex string at the bottom of the file first, nothing readable came out, so i figured the real key was buried inside the pdf objects somewhere. near the end, rot13 turned `vqx` into `idk`, digits still looked messed up, so i tried rot5 on the digits too.

## Solution
right before `%%EOF` there was a comment: `% /Hidden (343c262121222c2229263a2d3c23337d7c)`, and right after `%%EOF` there were 133 trailing bytes starting with `8c 0d 04 09 03 0a`, which is a symmetric openpgp packet (aes-256, iterated and salted sha-512 s2k).

checked the last few pdf objects (`5280` to `5285`) since they looked added on after the libreoffice export. page 94 (`obj 104`) pulled in stream `5283`, which draws a white rectangle to cover text up, and stream `5285`, which drew this hex string underneath: `584f525f4b455920474849534c41494e45`. from hex that reads `XOR_KEY GHISLAINE`.

xored the `/Hidden` bytes with `GHISLAINE` repeating:

```python
ct = bytes.fromhex("343c262121222c2229263a2d3c23337d7c")
key = b"GHISLAINE"
print(bytes(b ^ key[i % len(key)] for i, b in enumerate(ct)))
# b'stormcellardoor42'
```

didnt have `gpg` installed, so wrote a python script using `cryptography` to handle rfc 4880 s2k (sha-512, salt `5f3a166db6ba8298`, count `65011712`) and aes-256-cfb with a 16 byte zero iv. the mdc check passed so the key was right.

inflating the inner compressed packet gave `custom_payload_plain.txt` containing `vqx{96a2_a5_j9l_gu8_o6t_0gr6a_p5zz6g8q}`. ran rot13 on letters and rot5 on digits and got the flag.

## Why it worked
drawing a white box over text in a pdf only hides it on screen, the actual text is still sitting in the content stream. after that each layer just gave the key for the next one, hidden hex, repeating xor, openpgp packet, then rot13/rot5.

## Flag
`idk{41n7_n0_w4y_th3_b1g_5te1n_c0mm1t3d}`

---
