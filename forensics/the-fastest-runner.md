# The fastest runner receives the crown

| Category | Points | Solved |
|---|---|---|
| Misc / Forensics | 300 | 26 Dec 2026 |

## The hint
"Crown" and "racing to 100%" pointed me to the achievements in the [Run 3 beta](https://player03.com/run/3/beta/). Each number in the challenge is an achievement ID, found in `Run3.js` or the achievement JSON files.

## Decoding
I took the first letter of every achievement name:

| IDs | Letters |
|---|---|
| 22, 25, 18 | IDK |
| 16, 2302, 2001, 2302, 27, 2, 32, 24, 0 | REVERSING |
| 1, 21, 23, 10, 12, 4, 3, 2302, 2004 | BSFUCATED |
| 13, 28 | JS |

For example 22, 25, 18 are *I Would Bounce 500 More*, *Dodge the Squares*, *Keep It Simple*.

"bsfucated" is spelled that way in the flag, so keep it as is.

## Flag

```
idk{reversing_bsfucated_js}
```
