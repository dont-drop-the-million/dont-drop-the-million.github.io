# Friends fun Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** In a room with friends: a live "who earned us what" board with funny titles, and a prank machine in the casino that sells pranks (shove, banana, screen mess) for shared-pot money.

**Architecture:** All in `index.html`. Stats = one per-seat room field `fs_<seat>` written only by that seat (same pattern as `td_<seat>`). Prank events travel in the live presence like `tb`/`sl` (`pr: [[id, kind, toSeat, a, b], ...]`, kept 5 s, de-duplicated by id). The victim's own page applies the effect to itself; its fall pose goes back out in presence (`kd`) so everyone sees it. Bananas are presence events too: every page draws the peel and the page that steps on it slips and broadcasts a "gone" event.

**Tech Stack:** plain JS + three.js r128 in a single page.

**Spec:** `docs/superpowers/specs/2026-12-03-friends-fun-design.md`

## Global Constraints
- Only when `TEAM && TEAM.got` (room with 2+ players); solo shows no board button, no machine use (machine says "only with friends").
- Every new Hebrew text gets an English entry in the dictionary `D` (`Object.assign(D, {...})`).
- Never write another seat's field. Never block the game on a failed write (try/catch like `teamWrite`).
- Prank price = max(₪1,000, round(pct × team money)): shove 1%, banana 1%, flip 2%, blur 2%, reverse 3%. Refused if money after buying < ₪100 × players + price safety (keep ≥ ₪1,000).
- Victim protection: 6 s after any prank hit, further pranks on you do nothing. Screen mess 4 s (2 s while seated at a table / `casOpen`).
- Test copies silent (stub AudioContext). No test helpers in `index.html`.

## Review Focus
1. Prank arrives while the victim is seated at a table → shove/banana ignored, screen mess shortened, no crash.
2. Friend leaves mid-prank / target seat empty → buying still fine, using lists only present friends.
3. A death (new wallet era) → stats keep counting (not reset), pocket stays.
4. Two players stepping on the same banana at once → both may slip, peel removed everywhere, no double-remove errors.
5. English mode → every new label translated.

---

### Task 1: Stats + board
- `casApply(delta, kind)` → passes `kind` to `teamApply`. `teamApply` updates `FS = {w, l, pk, big, bl}` (won total, lost total, prank spend, biggest single gain, biggest single loss) and writes `fs_<role>` (throttled 400 ms). `kind === "prank"` counts only in `pk`.
- Board: `📊` chip next to `#storyChip` (hidden unless TEAM). Overlay `#fsOv` with one row per player in `players(doc)`: name (seat color), net = w − l, won, lost, pranks. Titles: 👑 highest net, 💸 lowest net (only if negative), 😈 most prank spend (>0), 🎰 biggest single gain.
- Verify: parse check; browser: fake two-seat doc → board renders, titles right.

### Task 2: Prank machine + pocket
- New casino station `g: "prank"` built like `shopDesk` (purple/green, "PRANKS" sign) at a free spot; `PHYS.prank` opens overlay `#prOv` with 5 rows (icon, name, price, count owned, Buy). Buying: `casApply(-price, "prank")`, `PK[kind]++` (localStorage `dd-pk-<room code>`), toast to everyone via `CHAT.say`.
- Pocket HUD `#pkBar` (bottom, only when any count > 0 and not seated): one button per owned prank with count; keys: F = shove, B = banana, G = screen mess (opens friend picker if 2+ friends).
- Verify: buy → money drops, pocket shows, board pk grows.

### Task 3: Delivering pranks
- `prSend(kind, to, a, b)` pushes into `PR_OUT`; `prOut()` in presence as `pr`; `prRemote(list, fromSeat)` called in `syncPeer` like `tbRemote`.
- Shove: allowed if a friend is within 1.8 m in front (angle < 60°). Victim: `me.kb = {vx, vz}` impulse 7 m/s away from pusher + `me.kd` knockdown 1 → 0 over 2 s, no movement while `kd > 0.3`; camera tilts/rolls. Presence sends `kd`; `setAvatar` lays the body back by `kd` (`rotation.x -= kd*1.35`, lower y).
- Banana: peel mesh at my feet; all pages draw it (`BAN[id]`); stepping within 0.45 m (not the thrower for the first 1.5 s) → slip = shove without push, forward slide; send `["gone", id]`.
- Screen mess: classes on `#game`: `pr-flip` (rotate 180°), `pr-blur` (wobble + blur), `pr-rev` (reverse WASD + look). Timer clears.
- Funny sound + toast "😂 <name> דחף/ה אותך!" etc.
- Verify: two browser tabs on a test namespace: shove, banana, flip seen on the other tab.

### Task 4: Ship
- Translations, CLAUDE.md section, parse check, commit, push.
