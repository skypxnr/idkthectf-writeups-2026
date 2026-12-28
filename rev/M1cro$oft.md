# M1cro$oft
**Category:** Rev

## Challenge
got `m1crosoft.xlsx`, the prompt said the hardware simulator license expired but the spreadsheet still had a trace of the transmission, flag format `idk{<64 lowercase hex>}`.

## What I tried
i ran the default all-A route and an all-B route first just to see what happens, kinda got confused because both gave `ok=64, err=0, drain=0, cap_cnt=0`. turns out both lanes pass crc-8 so `FRAME OK` fires either way. later on, i also wasted a run of my solver because i accidentally checked word `W3` against frame 51 instead of frame 49 and got 0 solutions.

## Solution
opened the `.xlsx` like a zip with python `zipfile` and `ElementTree` and pulled out `sheet1.xml` (sheet name `Terminal`, iterative calc on with `iterateCount=1000`). mapped the cells: `B5` is RESET, `C5` TARGET, `D5` LANE, `E5` BATCH, `B15` is the 64 char `ROUTE` string, `B18` is the cycle counter ticking 162 cycles per frame, and `J22:J3703` is a 3682 entry ROM.

column B is literally a digital circuit: `B29:B720` are 692 master latches (`MOD(B18,162)>=83`), `B721:B1412` are 692 slave latches (`MOD(B18,162)<78`), and `B1413:B15678` are 14266 combinational gates (all NOT, NAND, and NOR, with no forward refs so already topologically sorted).

dumped it to `netlist.h` and wrote a fast c sim (`sim.c`). the ROM had 64 frames of 57 entries plus 34 trailing zeros for draining. `V2` is valid, `V1` is lane A, `V0` is lane B. decoding each frame gave 7 bytes, where `b4` differs by 1 bit between lane A and B on frames 0..47, `b5` is seq num `0x00..0x3f`, and `b6` is crc-8 (poly `0x07`).

traced `FF12` (drain) backwards, it only latches when `FF690==0` and `FF691==0` at the end of frame 63. checking which gates feed those flags showed 4 separate 16-bit check words, and the whole thing was split nicely by frame ranges: `W0` (`FF101..116`) stops updating after frame 11 and gets checked at frame 48 (`0d6e / 0d6c`), `W3` (`FF674..689`) stops after frame 23 and gets checked at frame 49 (`71a2 / 71a0`), `W2` (`FF658..673`) stops after frame 35 and gets checked at frame 50 (`8697 / 8693`), and `W1` (`FF642..657`) stops after frame 47 and gets checked at frame 51 (`1185 / 1985`).

so instead of brute forcing `2^48`, i just solved 12 bits at a time (4096 tries each) with a 64-way bit-sliced c solver (`solve_all2.c` using `uint64_t`). took under 3 mins and went 16 sols, then 128, then 80, then 128. ran those 128 through frames 52..63 in `solve_final.c` keeping `FF690==0` and `FF691==0`, and literally 1 route survived: `AAAAAAABABAAAAABBBABAABBBBBBBBBBABBABABBBBABBAABAAABBAABBBABABBB` (`0xeb989bd6ffcb8280`).

verified it matching exact excel `B18` timing (`verify_excel.c`), got `ok=64, err=0, drain=35`, all 32 bytes captured (`RX OK`), and it dumped the flag.

## Why it worked
the spreadsheet is just a circuit written in excel formulas, so pulling it into c makes it super fast to simulate. the real break is that each of the 4 check words only depends on its own 12 frames, which cuts an impossible `2^48` search down into four tiny 4096-try searches.

## Flag
`idk{791e4da650212d4b62bcf3e3775643945cfafb0338933f8edae8ba9e83c0034f}`

---
