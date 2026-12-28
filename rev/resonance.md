# Resonance (rev/crypto-ish, 400 pts) — unfinished

Being upfront right away: I never actually got a confirmed flag on this
one. Writing this up anyway because the signal-decoding part came out
clean and might be useful to whoever picks it up next, but don't expect
a tidy ending here.

> A lab has recovered recordings from an acoustic computing apparatus.
> The notes are sparse and the machine has no conventional instruction
> stream. Reconstruct the synchronized state transitions from its
> measurements and recover the flag.

We get a handful of 8-channel WAV files (calibration, startup, some
probes, and a full session), plus lab notes describing the rig.

## Figuring out what's actually in the audio

First thing I did was throw the calibration recording at a frequency
fit — least squares against cosine/sine pairs, then nudged the
frequencies around with a little coordinate-descent search to lock them
in precisely. Each of the 8 channels turns out to carry not one tone but
three:

- a base tone, call it `f_c`, specific to that channel
- its second harmonic, `2*f_c`
- a cross term combining this channel's base with the *next* channel's
  base: `f_c + f_(c+1)`

Base frequencies came out roughly:

```
311, 487, 683, 907, 1151, 1423, 1699, 1999 Hz
```

Nice and evenly-ish spaced, so that felt like confirmation I had the
right structure.

## Breaking it into ticks

The recordings are chopped into fixed 4096-sample blocks (~85ms at
48kHz) — one "tick" per block. For each tick, on each channel:

- amplitude of the base tone quantizes to 8 clean levels, 0 through 7
- phase of all three tones quantizes to 8 steps of 45°, once you correct
  for a slow linear phase drift from the recording clock (fit that drift
  per channel using the calibration file, since calibration should be
  static the whole way through)

So every tick gives you two independent base-8 digits per channel — an
amplitude bank and a phase bank.

The lab notes mention encoding each 3-bit value as 5-bit groups through
this alphabet (skips 0, 1, i, l, o — all easy to misread):

```
23456789abcdefghjklmnpqrstuvwxyz
```

## Where I landed

Decoded the very last tick of the session recording:

```
amplitude bank: 0 6 4 3 4 6 4 7
phase bank:     7 0 0 4 3 4 0 4
```

Ran those through the labeling scheme and got a handful of candidates,
none of which I actually confirmed correct:

```
idk{jtk8z52946}
idk{92g6aswam9}
idk{jtk8h}
idk{92g6a}
```

## Where it fell apart

The challenge title says "reconstruct the synchronized state
transitions," which means there's supposed to be a rule connecting one
tick's amplitude/phase state (plus whatever control inputs are active)
to the next tick's state. I tried fitting that rule — linear mod 8,
then quadratic mod 8, across every recording I had — and nothing fit
cleanly. A few possibilities for why:

- the actual rule isn't linear/quadratic at all, maybe it's table-driven
  and buried in the session notes somewhere I didn't dig deep enough
- I've got the control-line-to-channel mapping wrong
- the labeling alphabet assumption (which bank is "first," big vs
  little endian ordering, whatever) is off somewhere

If someone wants to pick this back up: the `03_probe_N` files isolate
one control line at a time, which is probably the right place to
nail down the single-lane transition behavior before trying to solve
for all 8 at once. I ran out of steam before getting there properly.
