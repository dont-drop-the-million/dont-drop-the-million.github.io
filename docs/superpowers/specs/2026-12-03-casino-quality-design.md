# Casino quality, animations and sounds (Dec 2026)

## Why
The user wants the casino to look and feel higher quality, and every sound in the game to sound better.
Not "shinier" — more crafted. A little heavier on the GPU is fine (user said "טיפה טיפה יותר כבד").

## Goals
- Casino surfaces get real texture (carpet pattern, wood grain, felt weave) instead of flat colour.
- Softer, warmer lighting, a pool of light over each table.
- Rounder shapes / gold trims where boxes look raw.
- Smoother animations: slot reels ease out with a small bounce, chips and cards glide with easing, idle machines breathe softly.
- Sounds everywhere: a room reverb (big hall), layered richer one-shots, a quiet casino ambience bed in the hall.

## Non-goals / anti-goals
- No mirror-like shine everywhere.
- No audio files, no new outside hosts (CSP stays as is).
- Must stay playable on a phone: textures are small procedural canvases, shared and cached; no extra real-time shadow lights.
- No gameplay or payout changes.

## Approaches
1. Procedural canvas textures + tuned lights + eased animations + WebAudio convolver reverb (picked: no files, fits the single-page game, small cost).
2. Swap casino to MeshStandardMaterial with env maps like the studio (rejected: user does not want shiny, heavier).
3. Load sampled audio / texture files (rejected: new files and hosts, larger download).

## Left to the builder
Exact colours, texture patterns, reverb length and mix, which animations get eased first.
Order: look -> animations -> sounds, user checks after each step.
