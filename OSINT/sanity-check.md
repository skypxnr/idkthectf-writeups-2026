# Sanity Check (OSINT, 200)

idktheCTF 2026. One photo, `aeroplanee.jpg`, and the question "What's my flight number?" with the format `idk{JBU191}`.

**Status:** the flag below is my best inference. I haven't confirmed it against the scoreboard.

## Clues in the photo

- The laptop clock reads Tuesday, June 30, 20:31. June 30 is a Tuesday in 2026.
- A gate sign in the window says B47.
- The plane outside is a 747 in Air China colours: blue cheatline, red tail, Star Alliance logo on the nose.
- No EXIF, so no GPS.

## Working it out

An Air China 747 at a B gate points to Washington Dulles. Flight-tracker pages list Air China CA818 (Dulles to Beijing) leaving from gate B47. It flies with a 747 on Tuesdays and Fridays, in the late evening, which matches a plane at the gate at 20:31.

The format example uses JetBlue's ICAO code (JBU), not the two-letter IATA one. Air China's ICAO code is CCA, so I went with CCA818.

## Flag

`idk{CCA818}`

If that's rejected, try `idk{CA818}`.
