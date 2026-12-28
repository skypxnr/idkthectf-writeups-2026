# entropy
**Category:** Misc / Forensics

## Challenge
we got `entropy.pcapng`, around 298mb of network traffic from some storage/archiving setup.

## What I tried
the clock sync jump tripped me up for a bit, almost thought `amber` was the active profile instead of `cobalt`. later i also wasted a bit scanning all 201 million samples in c for outliers or stego just in case, nothing weird was hiding there. at the end i had to test a couple header formats before hashing because the manifest was kind of vague about keeping the 5 byte header from `expanded.bin`.

## Solution
parsed the pcapng blocks directly in python, about 370k packets across 4 bridges (`br-ent-ing`, `br-ent-arc`, `br-ent-sto`, `br-ent-mgt`). on `br-ent-sto` port 4600 there was a custom framing starting with `EA\x01`. reassembled the tcp streams, super clean with 0 crc errors and no gaps, and dumped the metadata and shard data.

then i fixed the timestamps using the `E-SYNC-v1` udp sync packets. there was a 1.75s jump between seq 7 and 8, and once lined up properly, `activate cobalt` (`tx=0x7001`, around `1797237722.565`) ran before `seal snap-17` (`tx=0x7002`, around `1797237722.868`), while `activate amber` (`tx=0x7003`, around `1797237723.070`) came after. so `cobalt` was the active profile (`ENTROPY1`, interleaved signed `int32le`).

missing shards were handled with reed-solomon `RS(6,4)` over `GF(2^8)` with poly `0x11d`. we had shards 0, 1, 4, 5 and were missing 2 and 3, so i inverted the 2x2 matrix in python with numpy lookup tables (`recover_rs.py`) and got `dict.bin` (130 bytes, 64 pairs) and `series.bin` (251502128 bytes). sha256 of `series.bin` matched the manifest exact: `d2c1f3edee8ab6a6dc2bf483b31a3f3779966604cbc2032cd2ef6ab6c590085f`.

`series.bin` turned out to be a 12-bit rANS stream using the 16-bit pair dict in `dict.bin`. definitely wasnt decoding 805mb in python so i wrote a small c decoder (`decode.c`), it finished in a few secs at state `0x00800000` with 805306373 bytes (`expanded.bin`) and 0 bad tokens.

inside `expanded.bin` there was a 5 byte header (`u32be(67108864) + u8(3)`) and 3 channels of signed `int32be` samples. undid the order-2 predictor `[2, -1]` per channel, then ran the 256-point fast walsh-hadamard transform (`fwht256`) per chunk to recover the signal `S`.

wrote `hash_canonical2.c` to try a few header combinations and the one that kept `expanded.bin`'s exact 5 byte header gave the right sha256:

```text
"ENTROPY1" + u32be(67108864) + u8(3) + interleaved int32le(S)
```

## Why it worked
all the formats and checksums were already sitting inside the capture metadata, so you could check every step as you went. the main traps were just catching the clock jump so you picked `cobalt` instead of `amber`, and getting the exact header bytes right before hashing.

## Flag
`idk{f1ea423f8c85080a7ad882fe6e97bc91772a4953b4193e3779641f66319ac507}`

---
