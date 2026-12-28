# Spartan_Attack

Category: Cryptography

Challenge page: [Spartan_Attack](https://ctf.idktheflag.sh/challenges#Spartan_Attack-74)

## Challenge

The prompt is “Do you like anagrams? The Spartans sure did!”, with a file of 561 characters of scrambled text, beginning `Ttp,oiirnsretm...`.

Flag format: `idk{...}`

## Recon

Each half of the clue says something useful:

- **Anagrams** rearrange letters without changing them. This suggests a transposition cipher, not a substitution cipher.
- **Spartans** are associated with the **scytale**, an early transposition device.

The ciphertext supports this. It contains ordinary letters, punctuation and braces, just in a strange order.

## The scytale

A strip of parchment was wrapped around a rod, and the message was written along the rod. Once unwrapped, the letters appeared scrambled. Wrapping the strip around a rod of the same diameter brought the message back.

In code, the rod’s diameter becomes the key: a number that sets the shape of a grid.

## Finding the grid

The length is 561, which factors as 3 × 11 × 17. A full rectangle therefore has a side of 1, 3, 11, 17, 33, 51, 187 or 561. With so few options, we can try them all and keep any result containing `idk{`, `The` near the start, or `Sparta`.

The grid that works has 17 rows and 33 columns. Write the ciphertext into it row by row, then read it column by column.

A small example of the same idea, with 2 rows and 3 columns: the plaintext `ABCDEF` read by columns gives `ADBECF`. Writing that in rows of 2 and reading by columns restores `ABCDEF`.

## Solution

```python
ct = open("ciphertext(1).txt").read().strip()
step = 33
print("".join(ct[r::step] for r in range(step)))
```

`ct[r::33]` starts at position `r` and takes every 33rd character, which reads one column of the grid. Joining the columns for `r` from 0 to 32 rebuilds the plaintext.

The output describes the scytale itself, then ends with:

```
...Thistechniqueisknownastransposition.Goodjobfiguringthatout!Enjoytheflag!idk{S3nd_Th15_f14g_t0_Ly5and3r_3e89636e333529e53e27d71629b6a25a}XXXXXXXXX
```

The message has no spaces. The trailing `X` characters are padding that fills out the grid, and they are not part of the flag.

## Flag

`idk{S3nd_Th15_f14g_t0_Ly5and3r_3e89636e333529e53e27d71629b6a25a}`

The flag refers to Lysander, a Spartan commander linked to the scytale in ancient accounts.

## Takeaways

- If the characters look right but the order is wrong, think of transposition.
- Factor the ciphertext length to narrow down the possible grid sizes.
- Remove padding by taking only the text from `idk{` to `}`.
