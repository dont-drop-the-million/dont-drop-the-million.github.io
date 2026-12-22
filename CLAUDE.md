# אל תפיל את המיליון (Don't Drop the Million)

A Hebrew TV-studio quiz game for 1 to 4 players with a big 3D casino and a sunset lobby. One page: `index.html` (HTML, CSS, JS, three.js r128, no build step).

**Details live in `docs/notes-history.md`** (how each feature was built, numbers, what was tried and rejected). Before you change a feature, search that file for its name or function and read those notes only.

## The user
- Writes Hebrew, is not technical. Answer in short, simple Hebrew and do all technical work yourself.
- Nothing goes live until they approve it ("תעלה"). A push to `main` updates the live site.
- Plays on a strong PC: 2560x1440, 480 Hz, Chrome at 110% zoom. PC first: no new work on the phone version, keep what works there.
- Their Windows has reduced animations on: never switch motion off under `prefers-reduced-motion`, only make it smaller.
- When something "looks weird", look at a screenshot before guessing. Visual choices: three clearly different numbered options side by side.
- If a request could mean "remove" or only "rename / change", do the smaller change or ask.

## Where things live
- Repo `dont-drop-the-million/dont-drop-the-million.github.io` (public). Live: https://dont-drop-the-million.github.io, 1-2 minutes after a push to `main`.
- Claude and Codex both push to `main`: fetch before you start, and leave changes you did not make alone. `AGENTS.md` = who does what.
- `design-tokens.css`, `pages.css`: shared look. `accessibility.html`, `privacy.html`, `404.html`: text pages. `sounds/`: recordings (`CREDITS.md`). `hand-fp.json`: the first-person hand.

## Workflow
1. Work on a copy or a worktree. Test helpers never go into `index.html`.
2. Check that every inline script parses, then look at screenshots from several sides and up close.
3. Test copies are fully silent: wrap `AudioContext` so its `destination` is a zero-gain node, `resume` does nothing, `HTMLMediaElement.prototype.play` does nothing. Suspending is not enough. Close them when done.
4. Test copies slow the user's PC: `settings.cap = 60`, and run speed tests one at a time.
5. After an approved change add a dated note to the end of `docs/notes-history.md`. Touch this file only when a rule changes, and keep it under 200 lines.

## Taste: decided, do not undo
- Cute, clean, simple, cartoony; not realistic. Black ink lines stay. "Better" = more craft and fewer things, no piles of lights, glow or decorations.
- People: dark eyes with no whites; no two locks of hair alike, no realistic strands, no smooth helmet; labels "גבר" / "אישה"; the body choice changes looks only, never speed or height; no adult emphasis on the body (child-like faces). Never draw shapes that read as lips or faces by accident.
- Sounds: quiet and soft. No reverb or echo on effects, no noise beds, no chip sounds, no flush. Natural sounds = real free recordings the user heard first.
- Money bands are gold for everyone. The home menu is the classic right-hand text list with the sliding gold pill. The backboard is bright white with thick red lines. Both views stay ("גוף ראשון", "גוף שלישי").
- Lobby: pink sunset, bright enough; the middle stays open; low, far mountains; fine palm leaflets.
- No leaderboard, no loans, no clickable story windows (celebration + short note instead), no meter that shows where the basket is, no number for the bubble gun, no Z / X / Y keys.
- The casino guard has no sunglasses. The restroom stalls can't be entered. Puddles stay pale.
- Nothing about email anywhere. Original designs only, never copies of other games.

## Rules that keep the game working
- **Fixed orders:** never reorder `LOOK_OPTS` or `FACES`, add only at the end. Saves and friends' pages keep the index; `lookKey` packs fields in bits.
- **Text:** every new visible text or aria-label needs an English entry in the dictionary `D`.
- **Outside hosts** (script, font, websocket) must be in the Content-Security-Policy tag.
- **Pop-ups** with buttons: add them to `needsMouse()` or give `role="dialog"`, or the mouse stays locked.
- **Never** put a `//` comment inside a long one-line statement: it swallows the rest.
- **Time steps:** clamp `dt` at both ends (0 to 0.05). Create effects per second, never per frame (the user plays at ~480 fps).
- **Frame order:** a flag computed at the end of a frame may change what is visible only after the next pose. A "mini crash" is usually one wrong frame: measure picture differences, not only frame times.
- **Flicker:** parallel faces at least 1 cm apart, stacked parts overlap a little.
- **Drawing:** never draw emoji or shadowed text on a canvas every frame, cache it. Never change the number of lights while playing (all shaders rebuild). Instanced meshes far from the origin need `frustumCulled = false`. Effect objects need `userData.fx` (else `studioCull` hides them).
- **Canvas size:** use exact device pixels (`resizeStage`, `setScale`), never css size x ratio. Test with `--force-device-scale-factor=1.1`.
- **Skinned parts:** anything that swaps an avatar's materials needs a skinning version.
- **New casino game:** call `winFx` on a win and `luckLoss` on a loss.
- **New camera height:** needs a ceiling cap per room. Going past `CAS_W / 2` is only for the restroom (`WCR`).
- **New still things in the restroom:** add them before the block that joins the meshes.

## How the game is arranged
- **Flow:** every game starts in the studio (trivia). Winning gives a personal casino code. The lobby is entered only after a stage, a level or a death. While everybody is out of the studio the trivia waits (`showHeld`).
- **Story:** stage 1 win the trivia; stage 2 reach 10 million; stage 3 levels = Tony's debt with a deadline. State `STORY`; in a room one shared `rs` field and one shared wallet (`storyCommit`, `teamApply`). `Lucky Truck` in the lobby sells the goods (`ITEMS`) for tickets.
- **Rooms:** seats `host`, `guest`, `p3`, `p4`. Outside Claude a shim gives `db` / `room` / `user` over a public MQTT broker. Slow state = the room document, fast state = presence (`peers`).
- **Casino:** slots, plinko, mines, blackjack, poker, hi-lo, roulette, dice, baccarat, horses, video poker, money wheel. All about 99% return. Limits follow the story (`betLim`).
- **People:** `CHAR` (`makeAvatar`, `setAvatar`, `bodyShape`), crowds are baked. First-person hands `vmHands`, things from the secret shop `gearStep` / `gearAvatar`, inventory `HB` (keys 1-4).
- **Picture:** `POST` (sharpness, glow), `REFL` (floor), `WCMIR` (restroom mirror), `studioCull`.

## Testing recipes
- Lobby in tests: `enterLobby("back")`. Casino: see "Test server" in the history file.
- **What friends see:** never set the friend's fields by hand. Loop the real presence back (recipe: history, "Two things friends did not really see"). Check four bodies: default, `{g:1}`, `{g:2}`, `{g:1, bw:4}` with `settings.lookSet = true`.
- **Several players:** a local MQTT broker and `?broker=ws://localhost:PORT/mqtt&ns=test...`, separate browser contexts.
- **Mouse lock:** headless Chrome has none (recipe: history, "The mouse goes back into the game after the door code").
- A hidden tab draws no frames: step `frame(t)` yourself, and keep the virtual clock from running ahead of the real one.
- Headless Chrome gives wrong FPS above 60 when pictures are skipped: measure in a real window.
