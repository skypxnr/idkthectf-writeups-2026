# Overhead
**Category:** OSINT

## Challenge
got a 200 second wav file, prompt said the cameras name and picture are gone, all thats left is wind, water, and a faint tone that falls, flag format `idk{lat,lon}` rounded to 4 decimals.

## What I tried
a boat motor hum around 97 Hz had a 3x harmonic that messed up my doppler curve fit at t=68s until i realized it wasnt the plane and tossed that point out. also ended up downloading like 3.6gb of adsb history just to grab a few minutes of flight data oops. checked the other close webcam matches too (lincoln harbor nj at 1.631 Hz rmse and lake tahoe at 1.835 Hz rmse) and other flights near lorain/cleveland just to be sure.

## Solution
checked the wav header metadata first before doing audio stuff, good thing i did because there was a `RIFF LIST/INFO` chunk sitting in it: `ICRD` was `2026-06-15T21:13:25Z` and `ICMT` said "Excerpt start time is approximate (plus or minus 15 seconds)." file itself was 4000 Hz mono pcm.

looked at the spectrogram next, mostly wind and water, seagulls around 30 to 41s (850 to 1600 Hz ish), and that wandering 97 Hz boat hum for the first ~76s. mains hum showed up at 60, 120, 240, and 360 Hz (120 and 240 correlated at +0.56 across 30s windows), no 50 Hz, so 60 Hz grid means north america.

tracked the faint falling tone from t=72s to 109.5s, dropping from 267.78 Hz down to 148.04 Hz. once i dropped the bad t=68s boat point, a retarded-time doppler fit came out clean at 0.247 Hz rmse, giving speed around 190 to 210 m/s (369 to 408 kt), slant distance 7.2 to 9.6 km, rest freq 161 to 169 Hz, and closest approach around `2026-06-15T21:14:39Z` to `21:14:43Z` (+/- 15s).

grabbed historical adsb data for `2026-06-15` from `adsblol/globe_history_2026` (`v2026.06.15-planes-readsb-prod-0`) and extracted 10369 aircraft active around `21:12:25Z` to `21:17:45Z`. scanned all of them against 272 water/harbor/lake webcams with audio to see which flight's doppler curve actually fit the audio.

one match beat everything else by a mile: Lorain Lighthouse OH (rough pin `41.4785, -82.1904`), aircraft `ad0f15` / `N940VT`, a SOCATA TBM-940 (5 blade turboprop, blade passing freq ~166.67 Hz, max gs 382.9 kt, alt 23925 ft, slant distance 7.84 km, rmse 0.763 Hz). confirmed it really has a 24/7 live cam with audio on lake erie (`lorainlighthouse.com/lake-erie-web-cam/`), and grabbed the exact coords (osm had `-82.1906`, wikipedia had `-82.1905`, `-82.1906` was the one that worked).

## Why it worked
a plane flying past a mic leaves a pretty unique doppler curve that depends on its speed, distance, and exact time. combining the timestamp in the wav metadata, the 60 Hz power hum, and free historical adsb tracks lets you match the recording to one specific flight and live webcam.

## Flag
`idk{41.4776,-82.1906}`

---
