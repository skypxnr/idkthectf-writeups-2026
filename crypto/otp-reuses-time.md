# OTP Reuses Time (crypto, 300pts)
 
**Flag:** `idk{tim3_b4s3d_crypto_w4s_n3v3r_r4nd0m}`
 
> A chat relay trusted local time for one-time pad generation. The logs disagree with the clock just enough to matter.
 
Files: `access.log`, `ntp_drift.csv` and `messages.enc` (5 encrypted messages, one per line as `index:hex`).
 
## The log
 
```
2026-04-12T07:33:17.111Z relay[4112]: worker online pid=4112 boot_probe=steady
2026-04-12T07:33:17.400Z relay[4112]: perf counter sync boot_delta_ms=+137 source=tsc
2026-04-12T07:33:19.877Z relay[4112]: POST /api/chat/0 status=202 mono_ms=1842 bytes=54
2026-04-12T07:33:20.459Z relay[4112]: POST /api/chat/1 status=202 mono_ms=2417 bytes=54
2026-04-12T07:33:21.069Z relay[4112]: POST /api/chat/2 status=202 mono_ms=3019 bytes=58
2026-04-12T07:33:21.990Z relay[4112]: POST /api/chat/3 status=202 mono_ms=3928 bytes=60
2026-04-12T07:33:22.773Z relay[4112]: POST /api/chat/4 status=202 mono_ms=4701 bytes=65
```
 
Two things stood out right away:
 
- The `bytes=` values match the ciphertext lengths (54, 54, 58, 60, 65).
- If you subtract `mono_ms` from each wall-clock timestamp, you get the same time every time, around 07:33:18.0xx. So the log really points at one boot moment, and the `boot_delta_ms=+137` line and the drift CSV are there to make that moment a bit off from the obvious value.
 
## Dead end: pad reuse
 
The title says "reuses", so first I XORed the ciphertexts with each other hoping for a classic two-time pad. Nothing readable came out. The pads are different, they're just all derived from the time.
 
## Finding the seed
 
I made a window of millisecond timestamps around the candidates (wall-clock base, monotonic base, with and without the +137) and for each one tried a pile of generators, XORing the start of ciphertext 0 with the keystream and checking for printable ASCII. I tried:
 
- `random.Random(seed)` with `randint(0,255)`, `getrandbits(8)`, `randbytes` and `random()*256`
- SHA-1/256/512/MD5 in counter and chain modes
- a few common LCGs, xorshift and splitmix
 
The hit was:
 
```python
random.Random(1775979198137)   # one byte per randint(0, 255)
```
 
It decrypted the start of message 0 to `msg[00]|from=ops`. That seed is `2026-04-12T07:33:18.137Z` in Unix milliseconds, which is the log's boot base plus the `+137` from the log.
 
## Why the other messages didn't work at first
 
I tried seeding per message with nearby timestamps and got nothing. Then I figured the relay probably seeds once and just keeps drawing bytes, so each message gets the next chunk of the same stream. The offsets are the running total of the previous lengths:
 
| msg | length | offset into stream |
|---|---|---|
| 0 | 54 | 0 |
| 1 | 54 | 54 |
| 2 | 58 | 108 |
| 3 | 60 | 166 |
| 4 | 65 | 226 |
 
That worked for all five.
 
## Solve script
 
```python
import random
 
r = random.Random(1775979198137)
for line in open("messages.enc"):
    c = bytes.fromhex(line.split(":")[1])
    print(bytes(b ^ r.randint(0, 255) for b in c).decode())
```
 
Output:
 
```
msg[00]|from=ops|body=rotate the quarter-hour notebook
msg[01]|from=noc|body=packet captures begin after sync
msg[02]|from=ops|body=the same pad should never wake twice
msg[03]|from=auditor|body=clock drift is evidence, not noise
msg[04]|from=flagbot|body=idk{tim3_b4s3d_crypto_w4s_n3v3r_r4nd0m}
```
 
The other messages are basically hints about the bug.
 
## Takeaways
 
- Python's `random` is a Mersenne Twister, not a crypto RNG, and a clock-based seed has almost no entropy. A few thousand guesses cover it.
- Logs leak the seed. Boot time, request times and drift data narrow it down to a tiny window.
- A real pad should come from `os.urandom` / `secrets` and never be reused.
 
