# Personal_Bombe

| Category | Points | Solved |
|---|---|---|
| Crypto | 200 | 26 Dec 2026 |

## Overview
An Enigma ciphertext. The job is to find the machine settings.

## Steps
1. First I tried rotor orders and start positions with default rings and scored results by Index of Coincidence. Then I swept the right rotor's ring setting.
2. I switched to a Bombe style crib attack. The fragment `wqx 20sf fxgqmka` lines up with `the 20th century`.
3. I allowed up to 5 plugboard cables and used an IoC threshold of 0.058.

## Settings found
| Setting | Value |
|---|---|
| Reflector | UKW-C |
| Rotors (left to right) | II, V, I |
| Plugboard | bm cl eg hi st |
| Start state (0-indexed) | (2, 5, 13) |
| Rings | Ring2 = M, Ring3 = N |

The end of the decrypted text gives the flag (all lowercase).

## Flag

```
idk{m0dern_c0mput3r5_4r3_b3t73r_7h4n_b0mbe5_f46eb5bd4bf1dc1d3ce}
```
