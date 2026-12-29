# CinaaaROokit

| Category | Points | Solved |
|---|---|---|
| Misc / Forensics | 200 | 26 Dec 2026 |

## Overview
A 12 MB ext2 disk image (`challenge.img`) with a fake rootkit inside.

```mermaid
flowchart LR
A[Disk image] --> B[Hidden VM program] --> C[Build seed] --> D[Run VM] --> E[Unshuffle + XOR]
```

## Digging through the disk
- 8 hidden bytes at offset `0x0`: `bc1c56e0f59ac372`
- Unallocated blocks 841 to 862 had data. Block 841 held an 83-byte VM program, and its MD5 matched the one in `bootkit.log`.
- `abyss_smb.ko` is really a normal ELF with a small VM in it.
- `smbtool` shuffles bytes (Fisher-Yates) and can reverse it with `-r`. It also has an anti-debug check.

## Building the seed
`bootkit.log` says to XOR three things:

| Part | Value |
|---|---|
| Boot sector bytes | `0xbc1c56e0f59ac372` |
| First 8 chars of MD5 of `abyss-smb-incident-2026` | `0x6164656665303436` |
| Config XOR byte repeated | `0x4242424242424242` |
| **Seed** | `0x9f3a71c4d2e8b506` |

## Getting the flag
Running the VM with the seed printed a seal (`a3731847`) and a 148-byte keystream. I ran `smbtool -r` on `rules.dat` and XORed it with the keystream.

The question marks and dots really are part of the flag.

## Flag

```
idk{f0r3ns1cs_r3v_c1naaa_r00k1t??????????????????????????????????..................................................lol_easy????????????????????????}
```
