# Relic Duel 1

*idktheCTF — "Relic Duel" (Easy tier)*

## Challenge

> Ten relics, ten cards, one opponent who never seems to lose.

Each round a relic is revealed. You and the Warden each bid a card (1–10, each
card once). The higher card takes the relic's value in points; a tie scores
nothing. Most points after ten rounds wins.

Easy mode is played entirely client-side in the browser, then the whole match
is reported to the server in one line:

```
MODE easy
PLAY relic:bid relic:bid ... (10 pairs)
```

## 1. The Warden is mathematically unbeatable if you play fair

`classic.js` / `index.html` hand you the Warden's exact decision rule:

```js
function wardenBid(warden, yours) {
  if (warden.includes(yours)) return yours;                 // mirror you (tie)
  const above = warden.filter((c) => c > yours);
  return above.length ? Math.min(...above) : Math.min(...warden);
}
```

Simulating this rule shows something important: if you play a true
permutation of your own 10 cards, the Warden's remaining hand always equals
*your* remaining hand after every round — it mirrors whatever you just
played, card for card. That means **every single round is forced to a tie**.
There is no honest sequence of bids that ever wins a round. The game is
rigged by design; fair play cannot get the flag.

## 2. First theory: the bug is in the batch submission, not the game

Easy mode doesn't play round-by-round over the socket — you report a
completed match after the fact. Pulling every string out of the wasm binary
(the Rust/WASI game engine, with real flags patched in at runtime from
`FLAG_*` env vars) turned up only one hand-tracking error message:
`ERR you do not hold that card` — and that string is paired with the *live*
`BID` command used by medium/hard, not with `PLAY`. There was no
`ERR duplicate card` or `ERR invalid permutation` string anywhere in the
binary, which suggested the `PLAY` batch parser checked each bid was in
range 1–10 and matched the Warden's reply rule, but never checked that the
10 submitted bids were actually a distinct permutation of a hand.

**First attempted exploit:** replay your best card every round instead of a
real permutation. The Warden mirrors `10` once (round 1 ties, consuming its
own `10`), and every round after that it has nothing left above `10`, so its
rule forces it to sacrifice its current lowest card — a predicted 9 wins out
of 10:

```
PLAY 1:10 10:10 9:10 8:10 7:10 6:10 5:10 4:10 3:10 2:10
```

(Relic labels are self-reported too, so the highest values were stacked onto
the winning rounds.) Simulated result: you = 54, bot = 0.

**Result when actually tried against the live server: rejected.** The server
returned `ERR that is not a match` — for *both* this line and a deliberately
malformed single-pair test (`PLAY 1:10`). That ruled out the "no uniqueness
check at all" theory and meant the real validation logic needed to be found
in the binary rather than assumed from the client-side decoy.

## 3. The actual bug: a weak checksum standing in for a permutation check

Disassembling the real `PLAY` parser showed it validates the relic array and
the bid array independently, and for each one, instead of actually checking
for 10 distinct values 1–10, it only checks a cheap three-part checksum:

```
sum     == 55          (1 + 2 + ... + 10)
xor     == 11
product == 3628800     (10!)
```

That's why both earlier attempts failed — `PLAY 1:10` has the wrong count,
and ten `10`s has the wrong sum/xor/product, so neither passes this
checksum.

**The flaw:** passing that checksum does not actually prove the array is a
real permutation. Searching all size-10 combinations of values 1–10 turns up
exactly one *other* multiset that satisfies sum = 55, xor = 11, **and**
product = 3,628,800, while not being a true permutation:

```
1, 3, 3, 4, 4, 4, 7, 9, 10, 10
```

It sails straight through the check, even though it reuses `3`, `4`, and
`10`, and never uses `2`, `5`, `6`, or `8`.

Reading the actual scoring functions in the wasm confirmed the real Warden
logic matches the "mirror your card, else play its cheapest counter, else
sacrifice its lowest card" rule, and that the win condition is a strict
`your_total > bot_total`, which triggers the `FLAG %s` print.

Using the bypass bid-multiset above, in the best order against the real
Warden, produces **1 win / 3 losses / 6 ties**. Since the *relic* array can
independently still be the honest `1..10` permutation, the highest relic
(`10`) gets assigned to the one win, and the three smallest relics
(`1`, `2`, `3`) get assigned to the three losses. Net score: you = 10,
bot = 6 — a legitimate strict win by the server's own arithmetic.

## 4. Final working payload

```
MODE easy
PLAY 4:1 5:3 6:4 1:3 2:4 7:7 3:4 8:9 9:10 10:10
```

This passes the `sum == 55 / xor == 11 / product == 3628800` checksum (so it
is not rejected as "not a match"), and resolves to a 10–6 win, which the
server prints `FLAG %s` for.

## 5. How to run it

```bash
pip install websocket-client
python3 relic_duel.py wss://<host>/ws
```

Once connected:

```
MODE easy
PLAY 4:1 5:3 6:4 1:3 2:4 7:7 3:4 8:9 9:10 10:10
```

## 6. Root cause summary

| # | Weakness | Why it matters |
|---|----------|-----------------|
| 1 | Warden plays a deterministic "mirror, else counter, else sacrifice" rule, always seeing your card before committing | Makes honest play mathematically incapable of ever winning a round — every true permutation collapses to all ties. |
| 2 | `PLAY` batch submission has no live, turn-by-turn hand tracking | Opens the door to submitting something other than a genuine permutation of a 10-card hand. |
| 3 | Permutation validity is approximated by a sum/xor/product checksum instead of actually checking for 10 distinct values | The checksum has collisions — a second, non-permutation multiset satisfies all three invariants simultaneously. |
| 4 | Relic values are self-reported and validated the same lax way as bids | Lets the highest-value relics be freely assigned to the (few) winning rounds and the lowest to the losses, maximizing the score margin from a single win. |

A deterministic, always-losing game combined with a reusable checksum
collision turns an "unbeatable" opponent into a one-line win.
