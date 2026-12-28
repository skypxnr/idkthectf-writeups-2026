# Hidden Song

Category: Cryptography

## Challenge

> The Institute needs your help! We recovered an MP3 from the Island but we can't tell what the song is. We recovered a cryptographic clue left by the guy who scrambled it though. Recover the song and the key left by the guy who made it!

Flag format: `idk{song_name_message}`, all lowercase, for example `idk{never_gonna_give_you_up_1337qu1ck}`.

We are given `enc.wav` (the scrambled audio) and `enc.py` (the scrambler). The flag has two parts: the song name, and a message hidden in the audio.

## Overview

1. Read the scrambler: it adds seeded random noise in the frequency domain, frame by frame.
2. Use 4 silent frames at the start to leak the PRNG output.
3. Recover the full Mersenne Twister state, then the exact seed.
4. Subtract the same noise to restore the audio.
5. Identify the song, then find and transcribe the hidden spoken message.

## How the scrambler works

`enc.py` splits the audio into frames of 4096 samples. It prepends 4 frames of zeros, then for each frame:

1. takes the real FFT,
2. adds `1000 * (k_re + i * k_im)` to bins 1 to 2047, where each `k` is `(rng.getrandbits(8) - 128) / 128`,
3. converts back with the inverse FFT.

The noise comes from Python's `random.Random(SEED)`, which is a Mersenne Twister (MT19937) with a 256-bit seed. Each frame uses `2 * 2047 = 4094` calls to `getrandbits(8)`.

## The leak: silent frames

For the 4 zero-filled frames the input spectrum is zero, so the output spectrum is only the noise:

```
X[j] = 1000 * (k_re + i * k_im)
```

Taking the FFT of the first 4 frames of `enc.wav` and dividing by 1000 gives every `k` exactly. Then `getrandbits(8) = k * 128 + 128`.

That gives `4 * 4094 = 16,376` consecutive outputs of `getrandbits(8)`. Each one is the top 8 bits of a 32-bit MT19937 output.

## Recovering the PRNG state

MT19937 is linear over GF(2): every output bit is an XOR of bits of the 19,937-bit internal state. So:

1. Treat the 19,937 state bits as unknowns.
2. Each known output bit gives one linear equation. 16,376 outputs of 8 bits is 131,008 equations, far more than needed.
3. Solve the system over GF(2). The reported solution satisfied all 16,376 observed outputs.
4. With the state known, the generator can be run forward to produce all later noise.

## Recovering the seed

The state alone is enough to decrypt, but the challenge asks for the key. Python seeds a large integer with `init_by_array`. Inverting that procedure from the recovered state gives the exact seed:

```python
SEED = 0x4d6e979f51b140c106631a66f0b746387dcd85219d3e09516d47cb932bdb2322
```

## Decrypting

Seeding `random.Random(SEED)` and running the scrambler's noise generation in the same order lets us subtract the noise from every frame:

```python
import random
import numpy as np
from scipy.io import wavfile

SEED = 0x4d6e979f51b140c106631a66f0b746387dcd85219d3e09516d47cb932bdb2322

sr, data = wavfile.read("enc.wav")
frames = data.reshape(-1, 4096)

rng = random.Random(SEED)
dec = np.empty_like(frames)

for i, frame in enumerate(frames):
    X = np.fft.rfft(frame)
    k = np.array([(rng.getrandbits(8) - 128) / 128.0
                  for _ in range(2 * (4096 // 2 - 1))])
    X[1:-1] -= 1000 * (k[0::2] + 1j * k[1::2])
    dec[i] = np.fft.irfft(X, n=4096)

audio = dec[4:].ravel()          # drop the 4 silent frames
wavfile.write("recovered_raw.wav", sr, audio.astype(np.float32))
norm = audio / np.max(np.abs(audio))
wavfile.write("recovered.wav", sr, (norm * 32767).astype(np.int16))
```

The result is 570 frames in total (52.57 s at 44.1 kHz), so 566 frames of audio remain after removing the silent ones. The scrambling is fully removed. The recovered audio is clean and playable.

## Part 1: the song

Listening to the clean sections, from 0 to 15 s and from 36 s to the end, identified the song as **"I Just Wanna Run" by The Downtown Fiction**. In flag format that is `i_just_wanna_run`.

## Part 2: the hidden message

A level check on the decrypted audio shows a clear anomaly in the middle:

| Time | Behavior |
| --- | --- |
| 0 s to 15 s | Normal song audio (peak about 0.8 to 1.0, RMS about 0.20) |
| 16 s to 35 s | Large jump (peak up to about 7.2, RMS up to about 0.6) and a 10x to 126x power increase between 0 and 6 kHz |
| 36 s to 52.5 s | Back to normal (peak about 1.0, RMS about 0.31) |

The peaks above 1.0 clip badly when written to a 16-bit file without normalizing, which is why `recovered.wav` is normalized by its maximum.

The burst was not an image in the spectrogram. It is a spoken voice reading one character about every 0.9 s, mixed over the song. Isolating it is simple:

```python
import numpy as np
from scipy.io import wavfile
from scipy import signal

sr, audio = wavfile.read("recovered_raw.wav")
voice = audio[int(16.2 * sr): int(36.3 * sr)]

b, a = signal.butter(4, [150 / (sr / 2), 6000 / (sr / 2)], btype="band")
filt = signal.filtfilt(b, a, voice)
filt /= np.max(np.abs(filt)) + 1e-9
wavfile.write("voice_filtered.wav", sr, (filt * 32767).astype(np.int16))
```

The bandpass keeps 150 Hz to 6 kHz, where the voice lives, and normalizing the filtered clip avoids clipping.

The 22 spoken characters, from about 16.9 s to 35.6 s, read:

| Characters | Time | Spoken |
| --- | --- | --- |
| 1 to 6 | 16.9 s to 21.3 s | `2 0 0 7 1 0` |
| 7 to 12 | 22.2 s to 26.5 s | `I S L A N D` |
| 13 to 15 | 27.3 s to 29.2 s | `M A N` |
| 16 to 22 | 30.1 s to 35.6 s | `R E M A I N S` |

Joined together, the message is `200710islandmanremains`.

Some characters were hard to hear. Early readings gave `fan` or `fam` for characters 13 to 15, and `remarns` for the last group, because the voice overlaps the lead vocal and the clipping is severe. Listening to the filtered, normalized clip resolved these as `man` and `remains`, which also makes the phrase "island man remains" read as sensible words.

## Flag

```
idk{i_just_wanna_run_200710islandmanremains}
```

Verification note: the song name and the spoken characters were identified by ear. The scrambling itself is verified, since the state matched all 16,376 observed outputs, but the transcription is not machine-checked. If the platform rejects the flag, recheck characters 13 to 15 and 20 to 21 first.

## Takeaways

- Never encrypt with a PRNG whose output an attacker can observe. Here the silent frames printed the generator's output directly.
- MT19937 is linear over GF(2), so about 20,000 output bits are enough to recover its full state. Python's `random` is not for cryptography.
- A recovered state can be turned back into the original seed by inverting the seeding routine.
- Check amplitude over time after decrypting. A sudden change in level points to hidden content.
- Normalize before saving audio, or loud sections will clip and make a spoken message harder to read.
