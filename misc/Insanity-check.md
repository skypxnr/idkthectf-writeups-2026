# Insanity Check
**Category:** Misc / Forensics

## Challenge
this one was 400 pts and just gave us `scribble.png` with "Free points. Just read my handwriting." when you open it, its literally just `idk{fake_flag!}` written messy on a whiteboard.



<img width="415" height="433" alt="scribble" src="https://github.com/user-attachments/assets/c286012b-c725-4e4b-9af9-eb04021d037a" />


## What I tried
i submitted `idk{fake_flag!}` first just in case, obviously wrong. then checked lsbs on the R, G, and B channels one by one and got random junk, only worked when i tried all 3 interleaved together. also when i found the url from the qr code and visited `/get-flag/17354671904` it gave me `idk{s0rry_404_noT_f0und}`, and there was a `flags.txt` with 10,000 fake flags, checked for outliers or if any worked as keys and nope just a decoy. at the very end i decoded the binary flag to ascii (`idk{take_a_step_back_and_relax}`) and submitted that first, wrong again, turns out it wanted the raw binary string itself.

## Solution
first i dumped the png chunks in python and two things looked weird right away, a giant `eXIf` chunk (25127 bytes for a tiny drawing) and 111 extra bytes sitting after `IEND`.

inside the `eXIf` chunk, past some fake camera metadata (`notes - do not distribute`, `idk Optics`, `Whiteboard Mk.II`, `scribble-export 0.9`), there was an embedded jpeg thumbnail starting at `ff d8 ff`. carved it out, opened it, and right at the bottom in super faint gray text it said `/get-flag/17354671904`. almost missed it.

also saw `qr_broken.png` mentioned in the `eXIf` strings, so i checked after the jpeg end marker (`ff d9`) and found a 1306 byte password protected zip. went back to `scribble.png` pixels, tried interleaved RGB LSBs, and the first bytes spelled `ez_peasy\x00`. unzipped `qr_broken.png` with `ez_peasy`.

`qr_broken.png` was a 360x360 qr code (version 5, 37x37 modules, 8x8 px blocks, 4 module border) with the finder, timing, and alignment patterns wiped white. the format info was still untouched (ec H, mask 1), so i wrote a quick python script to read the zigzag data bits, unmask, de-interleave, and pull out the url: `https://idk-flags.world168158.workers.dev/`

since `/get-flag/17354671904` on that site was just a troll, i went back to the 111 trailing bytes after `IEND`. around offset 44 there was a chunk (`rtp6w54`) that looked like zlib patterns after xoring with `1735467`, so i tried repeating xor with the full number `17354671904` and raw deflate:

```python
import zlib

key = b"17354671904"
xored = bytes(b ^ key[i % len(key)] for i, b in enumerate(trailing_bytes))
data = zlib.decompress(xored, -15)
print(data[37:].decode())
```

it decompressed cleanly with zero leftovers, first 37 bytes were junk, then the binary flag was sitting right there. pasted the raw 1s and 0s into the scoreboard and it took it.

## Why it worked
basically a bunch of basic png stego tricks stacked together, extra chunk data, hidden files after `ff d9` and `IEND`, interleaved RGB LSB, and a half wiped qr code. the site path itself was a bait, it was mainly there to hand you the number `17354671904` to use as the xor key for the compressed bytes at the end.

## Flag
`idk{0111010001100001011010110110010101011111011000010101111101110011011101000110010101110000010111110110001001100001011000110110101101011111011000010110111001100100010111110111001001100101011011000110000101111000}`


