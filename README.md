![p53ud0p4n1c — idktheCTF 2026 Banner](assets/banner.png)

# idktheCTF 2026 — Team `p53ud0p4n1c`

![Rank](https://img.shields.io/badge/Rank-33rd-gold?style=for-the-badge)
![Points](https://img.shields.io/badge/Points-24%2C244-blue?style=for-the-badge)
![Solves](https://img.shields.io/badge/Solves-76-success?style=for-the-badge)
![Writeups](https://img.shields.io/badge/Writeups-52%20%2F%2076%20(68.4%25)-informational?style=for-the-badge)

> **idktheCTF 2026** · **December 26–28, 2026** · **4-Member Squad** · [Official Challenges](https://ctf.idktheflag.sh/challenges)

Our team's solve log and writeups from [idktheCTF 2026](https://ctf.idktheflag.sh/challenges). We played for about 40 hours as a 4-person squad, solved **76 challenges** across crypto, hash puzzles, rev, programming, OSINT, forensics, pwn, web, and misc, and finished **33rd with 24,244 points**.

---

## Table of Contents

- [Roster](#roster)
- [Score Breakdown & Writeup Coverage](#score-breakdown--writeup-coverage)
- [How the Run Went](#how-the-run-went)
- [Writeup Index](#writeup-index)
  - [Cryptography](#cryptography-crypto)
  - [Hash Puzzles](#hash-puzzles-hash-puzzles)
  - [Programming](#programming-programming)
  - [Reverse Engineering](#reverse-engineering-rev)
  - [OSINT](#osint-osint)
  - [Misc & Misc/Forensics](#misc--miscforensics-misc)
  - [Forensics, Pwn, Web & Feedback](#forensics-forensics-pwn-pwn-web-web--feedback)
- [Full Solve Timeline](#full-solve-timeline)
- [Repository Structure](#repository-structure)

---

## Roster

| Member | Role | Score | Share |
| :--- | :--- | ---: | ---: |
| [1y@d](https://ctf.idktheflag.sh/users/453) | Member | 8,794 | 36.3% |
| [zerogravity](https://ctf.idktheflag.sh/users/879) | Member | 5,500 | 22.7% |
| [aelitorse](https://ctf.idktheflag.sh/users/930) | Member | 5,100 | 21.0% |
| [wafa rafiq](https://ctf.idktheflag.sh/users/452) | Captain | 4,850 | 20.0% |
| **Total** | **4 Members** | **24,244** | **100.0%** |

---

## Score Breakdown & Writeup Coverage

| Category | Solves | Points | Writeups | Coverage |
| :--- | ---: | ---: | ---: | ---: |
| `crypto` | 26 | 5,500 | 21 / 26 | 80.8% |
| `hash puzzles` | 9 | 5,400 | 6 / 9 | 66.7% |
| `programming` | 8 | 3,600 | 4 / 8 | 50.0% |
| `rev` | 10 | 3,400 | 9 / 10 | 90.0% |
| `misc/forensics` | 9 | 2,700 | 6 / 9 | 66.7% |
| `OSINT` | 8 | 1,750 | 3 / 8 | 37.5% |
| `feedback` *(uncategorized)* | 1 | 1,234 | 0 / 1 | — |
| `forensics` | 1 | 300 | 1 / 1 | 100.0% |
| `pwn` | 1 | 200 | 1 / 1 | 100.0% |
| `web` | 1 | 100 | 1 / 1 | 100.0% |
| `misc` | 2 | 60 | 0 / 2 | 0.0% |
| **Total** | **76** | **24,244** | **52 / 76** | **68.4%** |

Big solves still missing writeups: `Hash Puzzles 12` (1,000), `No Common ground` (800), `Hash Puzzles 8` (600), `Hash Puzzles 4` (400), `Mahlzeit` (400).

---

## How the Run Went

- **Opening Sprint (Dec 26, 9:59 AM–12:01 PM):** We swept the `optimization` rev ladder (`optimization0` → `optimizationfast`) right out of the gate, grabbed the early OSINT and classical crypto solves, and picked up `Ghost Machine` (500) and `SigmaHash` (500) before noon.
- **Afternoon & Evening Push (Dec 26):** Heavy crypto stretch. We cleared `ADFGX_V2`, `Hill_Climbing`, `Personal_Bombe`, `Smooth_Paint`, `Polyleak`, `Committee_Uprising`, `Hidden Song`, and `Infinite Compression`, plus `M1cro$oft` (500), `Resonance` (400), `Overhead` (500), `Relic Duel 1` (100), and `No_More_Crashes` (200).
- **Day 2 Grind (Dec 27):** Shifted over to algorithms and hashing. Swept all **8 `programming` challenges** capped by `No Common ground` (800) and `Fault Domain` (1,000), knocked out **9 `hash puzzles`** through `Hash Puzzles 12` (1,000), and wrapped up with `Stonkfish` (400), `Hash Puzzles 9` (700), and `FEEDBACK` at 1:47 AM on Dec 28.

---

## Writeup Index

### Cryptography (`crypto/`)

| Challenge | Points | Solved | Writeup |
| :--- | ---: | :--- | :--- |
| Mystical Magic Number | 100 | Dec 26, 10:22 AM | [mystical-magic-number.md](crypto/mystical-magic-number.md) |
| 😋 | 100 | Dec 26, 10:24 AM | [yum.md](crypto/yum.md) |
| esrever | 100 | Dec 26, 10:26 AM | [esrever.md](crypto/esrever.md) |
| Layered Feathers | 200 | Dec 26, 10:34 AM | [Layered_Feathers.md](crypto/Layered_Feathers.md) |
| Spartan_Attack | 100 | Dec 26, 10:45 AM | [Spartan_Attack.md](crypto/Spartan_Attack.md) |
| twenty-four bytes | 300 | Dec 26, 10:48 AM | [twenty-four-bytes.md](crypto/twenty-four-bytes.md) |
| unlucky sevens | 400 | Dec 26, 11:11 AM | [unlucky_sevens.md](crypto/unlucky_sevens.md) |
| Octs are fun! | 200 | Dec 26, 11:16 AM | — |
| FIRE_FIRE | 100 | Dec 26, 11:20 AM | — |
| Laurel_Wreath | 100 | Dec 26, 11:22 AM | — |
| First_Cryptanalysis | 100 | Dec 26, 11:25 AM | — |
| Multiple_Ciphers | 100 | Dec 26, 11:28 AM | — |
| Square_and_Fair | 200 | Dec 26, 11:33 AM | [square-and-fair.md](crypto/square-and-fair.md) |
| Pentimento | 300 | Dec 26, 11:37 AM | [pentimento.md](crypto/pentimento.md) |
| vernamvernamvernam | 200 | Dec 26, 12:43 PM | [vernam.md](crypto/vernam.md) |
| ADFGX_V2 | 200 | Dec 26, 2:00 PM | [ADFGX_V2.md](crypto/ADFGX_V2.md) |
| Hill_Climbing | 200 | Dec 26, 4:53 PM | [hill-climbing.md](crypto/hill-climbing.md) |
| Personal_Bombe | 200 | Dec 26, 5:12 PM | [personal_bombe.md](crypto/personal_bombe.md) |
| Smooth_Paint | 200 | Dec 26, 5:27 PM | [smooth-paint.md](crypto/smooth-paint.md) |
| Polyleak | 200 | Dec 26, 5:36 PM | [polyleak.md](crypto/polyleak.md) |
| Committee_Uprising | 300 | Dec 26, 6:00 PM | [Committee_Uprising.md](crypto/Committee_Uprising.md) |
| Hidden Song | 400 | Dec 26, 6:24 PM | [Hidden_Song.md](crypto/Hidden_Song.md) |
| Infinite Compression | 400 | Dec 26, 7:03 PM | [Infinite-Compression.md](crypto/Infinite-Compression.md) |
| ternary-ring | 100 | Dec 27, 11:06 AM | [ternary-ring.md](crypto/ternary-ring.md) |
| OTP Reuses Time | 300 | Dec 27, 11:10 AM | [otp-reuses-time.md](crypto/otp-reuses-time.md) |
| Stonkfish | 400 | Dec 27, 8:41 PM | [stonkfish.md](crypto/stonkfish.md) |

### Hash Puzzles (`hash-puzzles/`)

| Challenge | Points | Solved | Writeup |
| :--- | ---: | :--- | :--- |
| Hash Puzzles 1 | 300 | Dec 27, 10:37 AM | [hash_puzzles_1.md](hash-puzzles/hash_puzzles_1.md) |
| Hash Puzzles 2 | 300 | Dec 27, 10:57 AM | [hash_puzzles_2.md](hash-puzzles/hash_puzzles_2.md) |
| Hash Puzzles 3 | 400 | Dec 27, 12:10 PM | [hash_puzzles_3.md](hash-puzzles/hash_puzzles_3.md) |
| Hash Puzzles 4 | 400 | Dec 27, 12:18 PM | — |
| Hash Puzzles 8 | 600 | Dec 27, 12:35 PM | — |
| Hash Puzzles 9 | 700 | Dec 27, 9:42 PM | [hash_puzzles_9.md](hash-puzzles/hash_puzzles_9.md) |
| Hash Puzzles 10 | 800 | Dec 27, 12:57 PM | [hash_puzzles_10.md](hash-puzzles/hash_puzzles_10.md) |
| Hash Puzzles 11 | 900 | Dec 27, 12:58 PM | [hash_puzzles_11.md](hash-puzzles/hash_puzzles_11.md) |
| Hash Puzzles 12 | 1,000 | Dec 27, 11:48 AM | — |

### Programming (`programming/`)

| Challenge | Points | Solved | Writeup |
| :--- | ---: | :--- | :--- |
| Bad Ledger | 100 | Dec 27, 10:26 AM | [Bad_Ledger.md](programming/Bad_Ledger.md) |
| Dead Reckoning | 200 | Dec 27, 10:42 AM | — |
| Nighttime Shift | 500 | Dec 27, 11:56 AM | [night-time-shift.md](programming/night-time-shift.md) |
| Temporary Friends | 400 | Dec 27, 11:59 AM | [temporary_friends.md](programming/temporary_friends.md) |
| Garbage Day | 300 | Dec 27, 12:13 PM | — |
| String Surgery | 300 | Dec 27, 1:09 PM | — |
| Fault Domain | 1,000 | Dec 27, 2:35 PM | [fault_domain.md](programming/fault_domain.md) |
| No Common ground | 800 | Dec 27, 2:38 PM | — |

### Reverse Engineering (`rev/`)

| Challenge | Points | Solved | Writeup |
| :--- | ---: | :--- | :--- |
| optimization0 | 100 | Dec 26, 10:07 AM | [optimization-0.md](rev/optimization-0.md) |
| optimization1 | 100 | Dec 26, 10:08 AM | [optimization-1.md](rev/optimization-1.md) |
| optimization2 | 200 | Dec 26, 10:09 AM | [optimization-2.md](rev/optimization-2.md) |
| optimization3 | 300 | Dec 26, 10:10 AM | [optimization-3.md](rev/optimization-3.md) |
| optimizationfast | 500 | Dec 26, 10:12 AM | [optimization-fast.md](rev/optimization-fast.md) |
| Ghost Machine | 500 | Dec 26, 11:55 AM | [ghost-machine.md](rev/ghost-machine.md) |
| SigmaHash | 500 | Dec 26, 12:01 PM | [sigma-hash.md](rev/sigma-hash.md) |
| M1cro$oft | 500 | Dec 26, 12:59 PM | [M1cro$oft.md](rev/M1cro$oft.md) |
| Resonance | 400 | Dec 26, 2:19 PM | [resonance.md](rev/resonance.md) |
| poisoned symbol server | 300 | Dec 27, 10:27 AM | — |

### OSINT (`OSINT/`)

| Challenge | Points | Solved | Writeup |
| :--- | ---: | :--- | :--- |
| fortnite world tour 1 | 100 | Dec 26, 10:06 AM | — |
| Washington | 100 | Dec 26, 10:39 AM | — |
| Pottuh | 100 | Dec 26, 10:56 AM | [pottuh.md](OSINT/pottuh.md) |
| Sanity Check | 200 | Dec 26, 11:28 AM | [sanity-check.md](OSINT/sanity-check.md) |
| Ocean Source Intelligence | 300 | Dec 26, 11:38 AM | — |
| Planes and tanks | 300 | Dec 26, 1:05 PM | — |
| Overhead | 500 | Dec 26, 6:33 PM | [Overhead.md](OSINT/Overhead.md) |
| koreaboo | 150 | Dec 27, 10:29 AM | — |

### Misc & Misc/Forensics (`misc/`)

| Challenge | Category | Points | Solved | Writeup |
| :--- | :--- | ---: | :--- | :--- |
| Rules | `misc` | 10 | Dec 26, 9:59 AM | — |
| Easy Math | `misc` | 50 | Dec 26, 10:00 AM | — |
| The fastest runner receives the crown | `misc/forensics` | 300 | Dec 26, 11:47 AM | [the-fastest-runner.md](forensics/the-fastest-runner.md) |
| CinaaaROokit | `misc/forensics` | 200 | Dec 26, 12:09 PM | [cinaa-R0otkit.md](forensics/cinaa-R0otkit.md) |
| The Grass is not Green | `misc/forensics` | 200 | Dec 26, 12:10 PM | [grass-is-not-green.md](forensics/grass-is-not-green.md) |
| Insanity Check | `misc/forensics` | 400 | Dec 26, 12:13 PM | [Insanity-check.md](misc/Insanity-check.md) |
| Come on.. not Island Man again! | `misc/forensics` | 300 | Dec 26, 12:17 PM | [come-on..not-The-Island-man-again!.md](misc/come-on..not-The-Island-man-again!.md) |
| entropy | `misc/forensics` | 500 | Dec 26, 12:27 PM | [entropy.md](misc/entropy.md) |
| Huh? Huh! | `misc/forensics` | 100 | Dec 26, 10:00 PM | — |
| Qǐdòng Yuánshén | `misc/forensics` | 300 | Dec 27, 10:51 AM | — |
| Mahlzeit | `misc/forensics` | 400 | Dec 27, 10:55 AM | — |

### Forensics (`forensics/`), Pwn (`pwn/`), Web (`web/`) & Feedback

| Challenge | Category | Points | Solved | Writeup |
| :--- | :--- | ---: | :--- | :--- |
| JPEG Quantization Seance | `forensics` | 300 | Dec 27, 10:32 AM | [jpeg_quantization_seance.md](forensics/jpeg_quantization_seance.md) |
| No_More_Crashes | `pwn` | 200 | Dec 26, 6:49 PM | [no_more_crashes.md](pwn/no_more_crashes.md) |
| Relic Duel 1 | `web` | 100 | Dec 26, 2:28 PM | [relic_duel_1.md](web/relic_duel_1.md) |
| FEEDBACK | — | 1,234 | Dec 28, 1:47 AM | — |

---

## Full Solve Timeline

| # | Challenge | Category | Value | Solved (Local Time) |
| ---: | :--- | :--- | ---: | :--- |
| 1 | [Rules](https://ctf.idktheflag.sh/challenges#Rules-11) | `misc` | 10 | Dec 26, 2026 · 9:59 AM |
| 2 | [Easy Math](https://ctf.idktheflag.sh/challenges#Easy%20Math-108) | `misc` | 50 | Dec 26, 2026 · 10:00 AM |
| 3 | [fortnite world tour 1](https://ctf.idktheflag.sh/challenges#fortnite%20world%20tour%201-56) | `OSINT` | 100 | Dec 26, 2026 · 10:06 AM |
| 4 | [optimization0](https://ctf.idktheflag.sh/challenges#optimization0-63) | `rev` | 100 | Dec 26, 2026 · 10:07 AM |
| 5 | [optimization1](https://ctf.idktheflag.sh/challenges#optimization1-65) | `rev` | 100 | Dec 26, 2026 · 10:08 AM |
| 6 | [optimization2](https://ctf.idktheflag.sh/challenges#optimization2-66) | `rev` | 200 | Dec 26, 2026 · 10:09 AM |
| 7 | [optimization3](https://ctf.idktheflag.sh/challenges#optimization3-67) | `rev` | 300 | Dec 26, 2026 · 10:10 AM |
| 8 | [optimizationfast](https://ctf.idktheflag.sh/challenges#optimizationfast-68) | `rev` | 500 | Dec 26, 2026 · 10:12 AM |
| 9 | [Mystical Magic Number](https://ctf.idktheflag.sh/challenges#Mystical%20Magic%20Number-22) | `crypto` | 100 | Dec 26, 2026 · 10:22 AM |
| 10 | [😋](https://ctf.idktheflag.sh/challenges#😋-54) | `crypto` | 100 | Dec 26, 2026 · 10:24 AM |
| 11 | [esrever](https://ctf.idktheflag.sh/challenges#esrever-73) | `crypto` | 100 | Dec 26, 2026 · 10:26 AM |
| 12 | [Layered Feathers](https://ctf.idktheflag.sh/challenges#Layered%20Feathers-60) | `crypto` | 200 | Dec 26, 2026 · 10:34 AM |
| 13 | [Washington](https://ctf.idktheflag.sh/challenges#Washington-50) | `OSINT` | 100 | Dec 26, 2026 · 10:39 AM |
| 14 | [Spartan_Attack](https://ctf.idktheflag.sh/challenges#Spartan_Attack-74) | `crypto` | 100 | Dec 26, 2026 · 10:45 AM |
| 15 | [twenty-four bytes](https://ctf.idktheflag.sh/challenges#twenty-four%20bytes-52) | `crypto` | 300 | Dec 26, 2026 · 10:48 AM |
| 16 | [Pottuh](https://ctf.idktheflag.sh/challenges#Pottuh-72) | `OSINT` | 100 | Dec 26, 2026 · 10:56 AM |
| 17 | [unlucky sevens](https://ctf.idktheflag.sh/challenges#unlucky%20sevens-121) | `crypto` | 400 | Dec 26, 2026 · 11:11 AM |
| 18 | [Octs are fun!](https://ctf.idktheflag.sh/challenges#Octs%20are%20fun!-26) | `crypto` | 200 | Dec 26, 2026 · 11:16 AM |
| 19 | [FIRE_FIRE](https://ctf.idktheflag.sh/challenges#FIRE_FIRE-75) | `crypto` | 100 | Dec 26, 2026 · 11:20 AM |
| 20 | [Laurel_Wreath](https://ctf.idktheflag.sh/challenges#Laurel_Wreath-76) | `crypto` | 100 | Dec 26, 2026 · 11:22 AM |
| 21 | [First_Cryptanalysis](https://ctf.idktheflag.sh/challenges#First_Cryptanalysis-77) | `crypto` | 100 | Dec 26, 2026 · 11:25 AM |
| 22 | [Sanity Check](https://ctf.idktheflag.sh/challenges#Sanity%20Check-10) | `OSINT` | 200 | Dec 26, 2026 · 11:28 AM |
| 23 | [Multiple_Ciphers](https://ctf.idktheflag.sh/challenges#Multiple_Ciphers-78) | `crypto` | 100 | Dec 26, 2026 · 11:28 AM |
| 24 | [Square_and_Fair](https://ctf.idktheflag.sh/challenges#Square_and_Fair-79) | `crypto` | 200 | Dec 26, 2026 · 11:33 AM |
| 25 | [Pentimento](https://ctf.idktheflag.sh/challenges#Pentimento-106) | `crypto` | 300 | Dec 26, 2026 · 11:37 AM |
| 26 | [Ocean Source Intelligence](https://ctf.idktheflag.sh/challenges#Ocean%20Source%20Intelligence-59) | `OSINT` | 300 | Dec 26, 2026 · 11:38 AM |
| 27 | [The fastest runner receives the crown](https://ctf.idktheflag.sh/challenges#The%20fastest%20runner%20receives%20the%20crown-49) | `misc/forensics` | 300 | Dec 26, 2026 · 11:47 AM |
| 28 | [Ghost Machine](https://ctf.idktheflag.sh/challenges#Ghost%20Machine-42) | `rev` | 500 | Dec 26, 2026 · 11:55 AM |
| 29 | [SigmaHash](https://ctf.idktheflag.sh/challenges#SigmaHash-45) | `rev` | 500 | Dec 26, 2026 · 12:01 PM |
| 30 | [CinaaaROokit](https://ctf.idktheflag.sh/challenges#CinaaaROokit-46) | `misc/forensics` | 200 | Dec 26, 2026 · 12:09 PM |
| 31 | [The Grass is not Green](https://ctf.idktheflag.sh/challenges#The%20Grass%20is%20not%20Green-25) | `misc/forensics` | 200 | Dec 26, 2026 · 12:10 PM |
| 32 | [Insanity Check](https://ctf.idktheflag.sh/challenges#Insanity%20Check-39) | `misc/forensics` | 400 | Dec 26, 2026 · 12:13 PM |
| 33 | [Come on.. not Island Man again!](https://ctf.idktheflag.sh/challenges#Come%20on..%20not%20Island%20Man%20again!-120) | `misc/forensics` | 300 | Dec 26, 2026 · 12:17 PM |
| 34 | [entropy](https://ctf.idktheflag.sh/challenges#entropy-41) | `misc/forensics` | 500 | Dec 26, 2026 · 12:27 PM |
| 35 | [vernamvernamvernam](https://ctf.idktheflag.sh/challenges#vernamvernamvernam-80) | `crypto` | 200 | Dec 26, 2026 · 12:43 PM |
| 36 | [M1cro$oft](https://ctf.idktheflag.sh/challenges#M1cro$oft-53) | `rev` | 500 | Dec 26, 2026 · 12:59 PM |
| 37 | [Planes and tanks](https://ctf.idktheflag.sh/challenges#Planes%20and%20tanks-55) | `OSINT` | 300 | Dec 26, 2026 · 1:05 PM |
| 38 | [ADFGX_V2](https://ctf.idktheflag.sh/challenges#ADFGX_V2-81) | `crypto` | 200 | Dec 26, 2026 · 2:00 PM |
| 39 | [Resonance](https://ctf.idktheflag.sh/challenges#Resonance-30) | `rev` | 400 | Dec 26, 2026 · 2:19 PM |
| 40 | [Relic Duel 1](https://ctf.idktheflag.sh/challenges#Relic%20Duel%201-95) | `web` | 100 | Dec 26, 2026 · 2:28 PM |
| 41 | [Hill_Climbing](https://ctf.idktheflag.sh/challenges#Hill_Climbing-83) | `crypto` | 200 | Dec 26, 2026 · 4:53 PM |
| 42 | [Personal_Bombe](https://ctf.idktheflag.sh/challenges#Personal_Bombe-109) | `crypto` | 200 | Dec 26, 2026 · 5:12 PM |
| 43 | [Smooth_Paint](https://ctf.idktheflag.sh/challenges#Smooth_Paint-110) | `crypto` | 200 | Dec 26, 2026 · 5:27 PM |
| 44 | [Polyleak](https://ctf.idktheflag.sh/challenges#Polyleak-111) | `crypto` | 200 | Dec 26, 2026 · 5:36 PM |
| 45 | [Committee_Uprising](https://ctf.idktheflag.sh/challenges#Committee_Uprising-112) | `crypto` | 300 | Dec 26, 2026 · 6:00 PM |
| 46 | [Hidden Song](https://ctf.idktheflag.sh/challenges#Hidden%20Song-14) | `crypto` | 400 | Dec 26, 2026 · 6:24 PM |
| 47 | [Overhead](https://ctf.idktheflag.sh/challenges#Overhead-43) | `OSINT` | 500 | Dec 26, 2026 · 6:33 PM |
| 48 | [No_More_Crashes](https://ctf.idktheflag.sh/challenges#No_More_Crashes-62) | `pwn` | 200 | Dec 26, 2026 · 6:49 PM |
| 49 | [Infinite Compression](https://ctf.idktheflag.sh/challenges#Infinite%20Compression-44) | `crypto` | 400 | Dec 26, 2026 · 7:03 PM |
| 50 | [Huh? Huh!](https://ctf.idktheflag.sh/challenges#Huh?%20Huh!-71) | `misc/forensics` | 100 | Dec 26, 2026 · 10:00 PM |
| 51 | [Bad Ledger](https://ctf.idktheflag.sh/challenges#Bad%20Ledger-152) | `programming` | 100 | Dec 27, 2026 · 10:26 AM |
| 52 | [poisoned symbol server](https://ctf.idktheflag.sh/challenges#poisoned%20symbol%20server-150) | `rev` | 300 | Dec 27, 2026 · 10:27 AM |
| 53 | [koreaboo](https://ctf.idktheflag.sh/challenges#koreaboo-167) | `OSINT` | 150 | Dec 27, 2026 · 10:29 AM |
| 54 | [JPEG Quantization Seance](https://ctf.idktheflag.sh/challenges#JPEG%20Quantization%20Seance-149) | `forensics` | 300 | Dec 27, 2026 · 10:32 AM |
| 55 | [Hash Puzzles 1](https://ctf.idktheflag.sh/challenges#Hash%20Puzzles%201-158) | `hash puzzles` | 300 | Dec 27, 2026 · 10:37 AM |
| 56 | [Dead Reckoning](https://ctf.idktheflag.sh/challenges#Dead%20Reckoning-153) | `programming` | 200 | Dec 27, 2026 · 10:42 AM |
| 57 | [Qǐdòng Yuánshén](https://ctf.idktheflag.sh/challenges#Qǐdòng%20Yuánshén-147) | `misc/forensics` | 300 | Dec 27, 2026 · 10:51 AM |
| 58 | [Mahlzeit](https://ctf.idktheflag.sh/challenges#Mahlzeit-127) | `misc/forensics` | 400 | Dec 27, 2026 · 10:55 AM |
| 59 | [Hash Puzzles 2](https://ctf.idktheflag.sh/challenges#Hash%20Puzzles%202-159) | `hash puzzles` | 300 | Dec 27, 2026 · 10:57 AM |
| 60 | [ternary-ring](https://ctf.idktheflag.sh/challenges#ternary-ring-132) | `crypto` | 100 | Dec 27, 2026 · 11:06 AM |
| 61 | [OTP Reuses Time](https://ctf.idktheflag.sh/challenges#OTP%20Reuses%20Time-151) | `crypto` | 300 | Dec 27, 2026 · 11:10 AM |
| 62 | [Hash Puzzles 12](https://ctf.idktheflag.sh/challenges#Hash%20Puzzles%2012-175) | `hash puzzles` | 1,000 | Dec 27, 2026 · 11:48 AM |
| 63 | [Nighttime Shift](https://ctf.idktheflag.sh/challenges#Nighttime%20Shift%20-157) | `programming` | 500 | Dec 27, 2026 · 11:56 AM |
| 64 | [Temporary Friends](https://ctf.idktheflag.sh/challenges#Temporary%20Friends-156) | `programming` | 400 | Dec 27, 2026 · 11:59 AM |
| 65 | [Hash Puzzles 3](https://ctf.idktheflag.sh/challenges#Hash%20Puzzles%203-160) | `hash puzzles` | 400 | Dec 27, 2026 · 12:10 PM |
| 66 | [Garbage Day](https://ctf.idktheflag.sh/challenges#Garbage%20Day-155) | `programming` | 300 | Dec 27, 2026 · 12:13 PM |
| 67 | [Hash Puzzles 4](https://ctf.idktheflag.sh/challenges#Hash%20Puzzles%204-161) | `hash puzzles` | 400 | Dec 27, 2026 · 12:18 PM |
| 68 | [Hash Puzzles 8](https://ctf.idktheflag.sh/challenges#Hash%20Puzzles%208-170) | `hash puzzles` | 600 | Dec 27, 2026 · 12:35 PM |
| 69 | [Hash Puzzles 10](https://ctf.idktheflag.sh/challenges#Hash%20Puzzles%2010-172) | `hash puzzles` | 800 | Dec 27, 2026 · 12:57 PM |
| 70 | [Hash Puzzles 11](https://ctf.idktheflag.sh/challenges#Hash%20Puzzles%2011-174) | `hash puzzles` | 900 | Dec 27, 2026 · 12:58 PM |
| 71 | [String Surgery](https://ctf.idktheflag.sh/challenges#String%20Surgery-154) | `programming` | 300 | Dec 27, 2026 · 1:09 PM |
| 72 | [Fault Domain](https://ctf.idktheflag.sh/challenges#Fault%20Domain-173) | `programming` | 1,000 | Dec 27, 2026 · 2:35 PM |
| 73 | [No Common ground](https://ctf.idktheflag.sh/challenges#No%20Common%20ground-169) | `programming` | 800 | Dec 27, 2026 · 2:38 PM |
| 74 | [Stonkfish](https://ctf.idktheflag.sh/challenges#Stonkfish-165) | `crypto` | 400 | Dec 27, 2026 · 8:41 PM |
| 75 | [Hash Puzzles 9](https://ctf.idktheflag.sh/challenges#Hash%20Puzzles%209-171) | `hash puzzles` | 700 | Dec 27, 2026 · 9:42 PM |
| 76 | [FEEDBACK](https://ctf.idktheflag.sh/challenges#FEEDBACK%20-183) | — | 1,234 | Dec 28, 2026 · 1:47 AM |

---

## Repository Structure

```text
idkthectf-writeups-2026/
├── assets/         # README banner image
├── crypto/         # Cryptography writeups (21)
├── forensics/      # Forensics & misc/forensics writeups (4)
├── hash-puzzles/   # Hash Puzzles series writeups (6)
├── misc/           # Misc & misc/forensics writeups (3)
├── OSINT/          # Open-source intelligence writeups (3)
├── programming/    # Algorithmic / competitive programming writeups (4)
├── pwn/            # Binary exploitation writeups (1)
├── rev/            # Reverse engineering writeups (9)
├── web/            # Web exploitation writeups (1)
└── README.md
```

---

*Compiled for **p53ud0p4n1c** — idktheCTF 2026.*
