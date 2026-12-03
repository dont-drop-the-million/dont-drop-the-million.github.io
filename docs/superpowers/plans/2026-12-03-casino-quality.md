# Casino quality, animations and sounds Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** The casino hall looks more crafted (softer baked light, light pools, contact darkening, film grade), moves more smoothly, and every sound has a room and more body.

**Architecture:** All in `index.html`. The hall is merged chunk meshes (`Acc`) with baked vertex colours and `MeshBasicMaterial`; improve the bake in `Acc.prototype.mesh` (relight pass) rather than adding real lights. Post grade in `POST`'s `mCo` shader. Audio: a generated-impulse `ConvolverNode` send from `sfxBus`, a layered `tone()`, and a hall ambience bed switched by `HALLMUSIC`.

**Tech Stack:** three.js r128, WebAudio, no new files or hosts.

**Spec:** `docs/superpowers/specs/2026-12-03-casino-quality-design.md`

## Global Constraints
- No audio/texture files, no new hosts (CSP unchanged).
- Phone-friendly: no new real-time lights, no shadow casters in the hall.
- No gameplay or payout changes.
- Test copies fully silent (zero-gain destination wrapper).

## Review Focus
- `GFX === "low"`: post is off; the bake changes must still look right without post.
- Studio (not hall) must look unchanged except the gentle grade.
- Audio before first user gesture: `ensureAudio` must not throw if `createConvolver` fails.
- Mute / sfx volume 0 must also silence reverb and ambience.
- Leaving the hall stops the ambience bed (no stuck loop).

---

### Task 1: Hall bake relight
**Files:** Modify `index.html` (`Acc.prototype.add` / `.mesh`, `pool()` ~6309-6350)
- [ ] `Acc.add` stores per vertex the world y and a glow flag (`this.w`), colours unchanged.
- [ ] `pool(x,u,r,col)` also pushes `{x, z: Zu(u), r, col}` into `LPOOLS`.
- [ ] `Acc.mesh` relight (non-glow verts only): contact darkening `0.62 + 0.38*smoothstep(0, 1.1, y)`, plus warm pool light `sum(col * 0.55 * (1 - d/(r*1.6))^2)` over `LPOOLS` (grid-bucketed), plus a cool top tint for y > 3.
- [ ] Verify: parse check, screenshot of the hall.

### Task 2: Post grade
**Files:** `POST` `mCo` shader (~5507)
- [ ] Add a soft filmic curve (`c = c*(2.51c+0.03)/(c*(2.43c+0.59)+0.14)` mixed 55%), slight warm lift in shadows, vignette unchanged.
- [ ] Verify: studio and hall screenshots.

### Task 3: Smoother animations
**Files:** slot loop (~12430), `remoteSpin`/spin start (~12400)
- [ ] Spin start: reels wind up (move back 0.25 symbol over 140 ms, ease) before running; speed ramps in over 250 ms instead of jumping.
- [ ] Stop: longer settle (d 360 -> 520) with a clearer overshoot bounce.
- [ ] Motion blur on the reel screen while `r.v` is high (draw the symbol column with a vertical smear / lower alpha copies).

### Task 4: Sounds
**Files:** `ensureAudio` (~3640), `tone` (~3660), `hallTick` (~3996)
- [ ] Reverb: `sfxBus -> convolver (2.2 s generated stereo decaying noise impulse) -> wet gain` into `soft`; wet 0.16 in the studio, 0.26 in the hall (set in `hallTick`).
- [ ] `tone()`: adds a quiet partner oscillator (sine, +1 octave, 0.18 vol, 0.6x dur) and a softer 6 ms attack.
- [ ] Hall ambience: looping band-passed noise murmur (~0.02) + a random far slot chime every 2-6 s, on only while `HALLMUSIC` and not muted.
- [ ] Verify silently: `audioCtx.destination.gain.value === 0` in the test copy, no console errors.

### Task 5: Ship
- [ ] Parse check all inline scripts, screenshots, update CLAUDE.md notes, commit, push to `main`.
