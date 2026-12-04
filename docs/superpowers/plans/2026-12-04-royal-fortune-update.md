# Royal Fortune update Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement the user's 64 requests (bugs, stage 3 debt to Tony, shop, casino look, characters, tables, outdoor lobby, voice chat, money table).

**Architecture:** Everything lives in `index.html` (HTML + CSS + JS + three.js r128). Each task edits one area of that file, is verified in a silent test copy (test server "game" from `../.claude/launch.json`, `window.__T(expr)` eval hook), then committed and pushed to `main` so the live site updates.

**Tech Stack:** three.js r128, WebAudio, WebRTC (voice), MQTT shim for rooms.

**Spec:** `docs/superpowers/specs/2026-12-04-royal-fortune-update-design.md`

## Global Constraints
- No copying other games' names, characters, art or look: original versions of ideas only.
- Clean, simple, real look; no piles of lights. No reverb on sound effects; no noise beds.
- No loans, no email anywhere. Test copies fully silent (zero-gain destination). `git pull` before work.
- Never put a `//` comment inside a long one-line statement. Never draw emoji/shadowed text per frame.
- New outside hosts must be added to the CSP meta tag.
- Every inline script must parse (`new Function` check) before each commit.

## Review Focus
- Rooms with 2-4 players: every new shared thing (items, debt, lobby pad, glasses thrown, dances, seats) must sync and survive a player leaving.
- Solo play must keep working with none of the room-only features breaking it.
- Phone (touch) players: every new action needs a touch path (buttons) or must not block them.
- English toggle: new Hebrew texts need dictionary entries.
- Performance: new models must be merged/instanced; keep the hall frame rate.

---

### Task 1: Bugs and quick fixes
Requests 19, 48, 2, 11, 31, 21, 12, 24, 27, 50, 9, 30, 32, 23, 15, 28, 49, 29.
- [ ] Crouch: C only (remove Control from FIXED / CODE_KEYS_OLD / keyup); clear `keys` on blur, visibilitychange, pointerlockchange.
- [ ] Bet HUD hidden in every table cleanup; mines start bug found and fixed; eye stripe found and fixed.
- [ ] Far LOD/culling distances follow `VD_K`; odd planters removed; stamina x1.6; ambient "win" chimes removed.
- [ ] Horse race ends at first finisher; mission box text only (no arrow/distance).
- [ ] Loan desk removed; casino named Royal Fortune; LUCKY 7 lever attached; NPC count lower, mostly slim; NPCs face varied targets.
- [ ] Rounder buttons (global button radius).
- [ ] Verify in test copy, screenshots, commit + push.

### Task 2: Stage 3 = Tony's debt with a deadline; money balance; limits
Requests 20, 45, 52, 1, 36, 51.
- [ ] `storyDebt(tier)` = level debt (x1.5 per level), `storyTime(tier)` = minutes (6 + 1.5·tier), stored in STORY as `dl` (deadline ms) and `pd` (paid).
- [ ] Tony: pay buttons (25% / 50% / all), full payment → level up; deadline → Tony kill scene → death. Threatening look: pistol in hand.
- [ ] Mission box shows debt left + countdown. Limits (`betLim`) from the debt; level-up toast "MAX BET now X".
- [ ] Payout tables: every game ≈ 100% return, higher variance.
- [ ] Verify (solo + team), commit + push.

### Task 3: Lucky Shop rework and secret shop
Requests 8, 18, 37, 7, 35, 54, 58, 57, 43.
- [ ] Stand locked with bars in stages 1-2; no between-level shop pop-up; free "3 tickets" good.
- [ ] Shared team items and shared prank pocket.
- [ ] New item set with builds/synergies.
- [ ] Old magic look with small details; closed sides of stand and left bar.
- [ ] Secret shop in a side corridor: funny cosmetics (cigarette with smoke, sunglasses, chain, cigar, mustache), friends see them.
- [ ] Verify, commit + push.

### Task 4: Casino look
Requests 3, 4, 33, 34, 38, 39, 47, 59 (furniture, toilets), 60, 62, 56.
- [ ] Glass rooms with frames + poker back glass; band stage; fountain; statues; signs and wires; floors/walls/lamps/furniture; restroom.
- [ ] Verify screenshots, commit + push.

### Task 5: Characters and social actions
Requests 16, 42, 14, 56, 17, 22, 25, 26, 44, 55.
- [ ] Better clothes, shoes, hair, faces; collisions with players/NPCs/props; dances on B; bartender pours; waiters sell; throw glass; drinking animation; tipsy; pushed friend lies on floor.
- [ ] Verify (two players), commit + push.

### Task 6: Tables and wins
Requests 5, 6, 13, 41, 46, 10, 40, 61.
- [ ] Dealer hands deal from the shoe; sit in chairs at every seated game (friends see); top-view shows people around; friends see/hear your wins; win celebrations by size; nicer plinko/wheel/click sounds; new stage-pass scenes.
- [ ] Verify, commit + push.

### Task 7: Lobby, voice chat, money table
Requests 63, 53, 64.
- [ ] Outdoor sunset lobby (court + ball, dressing booth, invite board, ready pad), used at room start and after stage 3 level-ups/deaths.
- [ ] Proximity voice chat with settings.
- [ ] Right-side money table in the casino.
- [ ] Verify (two/three players), commit + push.
