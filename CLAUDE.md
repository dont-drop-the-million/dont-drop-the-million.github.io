# אל תפיל את המיליון (Don't Drop the Million)

A Hebrew TV-studio quiz game for 1 to 4 players with a big 3D casino, built as a single page: `index.html`.

## About the user
- The user writes in Hebrew and is not technical. Answer in simple Hebrew, step by step, and do the technical work yourself.
- They work from both their phone and a PC (they also run a Claude session on the PC and use GitHub Desktop there). Don't ask them to run commands.
- After a change, they view the site and send screenshots. Tell them to close and reopen the tab (or add `?v=N` to the URL) if they still see an old version.
- They like iterating in small steps ("a bit more / a bit less"). When they say something "looks weird", look at a screenshot before guessing.

## Where things live
- GitHub repo: `dont-drop-the-million/dont-drop-the-million.github.io` (public). The account was renamed from `agamhadida11-sketch`; the old repo name `dont-drop-the-million` redirects.
- Live site (GitHub Pages, from `main`, root): https://dont-drop-the-million.github.io — this is the link they share with friends. It updates 1–2 minutes after a push to `main`.
- Old claude.ai Artifact (no longer the main link): https://claude.ai/artifact/RYnXADVLkyrgrtZHdbZT4j

## The game (index.html)
- Everything (HTML, CSS, JS, three.js r128 WebGL) lives in `index.html`. The UI is right-to-left Hebrew, with an English toggle (🌐 in the main menu; a dictionary + DOM/canvas translator near the top of the file).
- Font: Fredoka (rounded) everywhere.
- Web mode: outside Claude there is no `window.claude`, so a small shim (first inline script) provides `db` / `room` / `user` over a public MQTT broker (wss://broker.emqx.io:8084, fallback hivemq). Rooms, leaderboard and friends work with no sign-in. Inside Claude the shim does nothing.
- Character customizer: shirts, pants, shoes, hats, hair, skin, body-shape slider. Avatars have knees; walking / running / side steps / jumping / crouching are animated per direction.
- First person: own body without head; hands swing when moving; when pressing a button the index finger really presses it.
- Casino: slots (every machine always shows its real reels; several can run at once), Plinko (giant hall machines with real deterministic physics, played right at the machine), Mines, blackjack, poker, hi-lo, roulette, dice (craps), baccarat, horse racing, video poker, money wheel (multipliers x0.1…x10 + free spin), bar, cashier, Tony (v202: no loans at all any more; the pool table is gone).
- Tables: card tables (blackjack, poker, hi-lo) = you sit, first-person view with only fingertips on the felt. Roulette / dice / baccarat / mines = straight high view of the table.
- Friends in a room see your slot spins and plinko balls, and see effects (lights, coins) when you win at a table — but never a "WIN"/amount text for someone else's win.
- Can't copy other games (e.g. Who's Cheating, Gamble With Your Friends); build original versions inspired by the idea.

## Multiplayer (2-4 players, shared pot)
- Seats: `host`, `guest`, `p3`, `p4` (`ROLES`). Per-seat fields in the room document: `<seat>Id`, `<seat>Name`, placements/ready/start via `SEAT[r]` (ah/ag/a3/a4, rh/rg/r3/r4, gh/gg/g3/g4), plus `pos_`/`hb_`/`gone_<seat>`.
- `players(d)` = taken seats, `voters(d)` = who must agree (players who closed the page don't block). Joining takes the first free seat and re-reads to resolve races.
- `others` = one character per other player; `syncPeer(c, ...)` follows each one. Players 3 and 4 pile money in front of players 1 and 2 on each podium. End money is split equally.
- To test multiplayer here: run a local MQTT broker (aedes + ws) and open the page with `?broker=ws://localhost:PORT/mqtt&ns=test...` in separate browser contexts with `bypassCSP: true`.

## Other files (Dec 2026)
- `design-tokens.css`: colors, fonts, spacing for every page (index.html loads it right after the reset styles). `pages.css`: shared look of the text pages.
- `accessibility.html`, `privacy.html`, `404.html`: text pages, Hebrew RTL, same header/footer. The footer links to them from the main menu too.
- `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`, `og-image.png` (1200x630), `robots.txt`, `sitemap.xml`, `CREDITS.md`, `.gitignore`.
- index.html has a Content-Security-Policy meta tag: a new outside host (script, font, websocket) must be added there or it is blocked.
- Accessibility: skip link, `<main id="main">`, footer, and a small script at the end of the file that moves focus into pop-up windows (settings, rules, leaderboard, friends), keeps Tab inside, and returns focus on close.
- The user asked: nothing related to email anywhere (no contact email, no email placeholders).
- In this cloud container cdnjs is blocked: for Playwright tests serve three.js r128 from `npm pack three@0.128.0` with `page.route`.

## Workflow
- After a change: check the inline JS parses (`new Function` over each inline script), take a Playwright screenshot to verify visually, then commit with a short message and push to `main`.
- Test helpers go in a scratch copy of the file, never into `index.html`.
- The user hears the browser pane: every test copy must be fully silent. Suspending the AudioContext is NOT enough (sound leaked, Dec 2026): wrap `AudioContext` so each context gets a zero-gain GainNode as its `destination`, stays suspended, `resume` is a no-op; `HTMLMediaElement.prototype.play` does nothing. Check `audioCtx.destination.gain.value === 0`. Close the tab when done.
- Both this cloud session and the user's PC session push to `main`: always `git pull` before starting work.

## Story mode (v192, Dec 2026)
- Personal progress per player (also in rooms with friends), stored in localStorage `dd-story` and in the cloud score doc (`story`).
- Stage 1: win the trivia once (game ends with money in the pot, `creditWin` -> `storyTrivia`) -> the player gets their own random 4-digit casino code (`STORY.code`). The casino keypad only opens with your own code; the old fixed code 4827 is gone. A friend who opens the door opens it for everyone in the room (`doorOpen`).
- Stage 2: reach ₪10,000,000 personal money. Stage 3: levels (`STORY_TIERS`, then x2). No loans at all (v202). Under ₪100 in the casino for 3 s with nothing in play = death, in stage 2 too (v202: back to the start of stage 2 with ₪1M, `storyStart`) -> stage 3: back to level 1 with ₪10M, items lost (a 🛡️ shield saves you once).
- v193 lucky tickets 🎟️ (`STORY.tk`, a currency of their own): stage 1 pays 3, stage 2 pays 4, level n of stage 3 pays n+2. Death resets to 4 tickets and no items. Items cost tickets (`c` + 1 per copy owned), never money.
- Items (`ITEMS`, groups game / all / story): one per game via the `winFx` kind (+75% profit each copy: slot, roulette, blackjack, hilo, dice, baccarat, horses, vp), plus mechanics: 🥅 plinko net (`plkPayMult`), 📡 mines detector (in the mines `pick`), 🎡 wheel brake (`whPayMult`); casino-wide 🪙 coin, ⭐ shooting star (id "die"), 💎 diamond; story 🧲 magnet, 🐷 piggy, 🛡️ shield. Shop: pop-up between levels (3 random, 2 of them game items) and the Lucky Shop desk in the casino (`PHYS.shop`, all items by group).
- UI: 📖 chip in the game (top-left), line in the main menu (`#mmStory`), pop-ups `#storyPop`, `#storyOv`, `#shopOv`.
- v194 mission box under the chip (`#storyTL` > `#storyTask`, `storyTask()`): the current concrete step (win the game / go to the casino door with your code / go into the casino / go to the Lucky Shop when tickets can buy something / play the game your item boosts) and an arrow + distance that point where to walk (forward = (-sin yaw, -cos yaw); casino map spot (x, u) -> world (-(XEND+u), EXIT_Z-x)).
- v195/v196 team story (a room with 2+ players, not the solo game): the room plays like ONE player. One progress in the room field `rs` (same shape as `STORY`, plus `n` = version, `w` = writer seat, `e` = wallet era, `base`, `pg` = piggy gift; a higher `n` wins, a tie goes to the higher seat). `STORY` = the progress in use, `STORY_ME` = your own (untouched while in a team). `storyRoom(d)` runs on every room snapshot.
  - ONE shared wallet: team money = `rs.base` + each seat's counter `td_<seat>` = {e, v} of the current era (only that seat writes it). In a team, `localTotal()` = team money (`teamTotal()`), `casApply` goes to `teamApply`, and `meTotal()` = your own saved money (untouched, leaderboard). Trivia end: every player adds their share, so the whole pot lands once.
  - Every change goes through `storyCommit(next)`; `storyFx(old, new)` shows the pop-ups on every player. Death = new era (`e`+1) with base 10M x players; shield / piggy add to `base`.
  - Goals x the number of players (`teamN()` = voters). Tickets, items and the casino code (`teamCode()`, from the room code) are shared. Death when the shared money is under ₪100 and nobody has money in play (`tm_<seat>` = {b, n}).
  - Shim fix: an incoming write to a field is skipped only if it is an older echo of our own write (a friend's write is never skipped).
  - Test: scratchpad `team.js` (3 players).

## Friends fun (v197, Dec 2026)
- Only in rooms with 2+ players (`TEAM && TEAM.got`). Spec/plan: `docs/superpowers/specs/2026-12-03-friends-fun-design.md`, `docs/superpowers/plans/2026-12-03-friends-fun.md`.
- 📊 board (`#fsChip` -> `#fsOv`, `fsRender()`): per-seat room field `fs_<seat>` = {n: net money brought into the pot, pk: spent on pranks, big: biggest single payout}, written only by that seat from `teamApply(delta, kind)` -> `fsNote`. `casApply(delta, "prank")` counts only as prank spending. Titles: 👑 top net, 💸 lowest net (if negative), 😈 most prank spending, 🎰 biggest payout.
- Pranks are bought only in the rotating Lucky Shop (v201; the prank machine is gone). Pranks (`PRANKS`): push F, banana B, flip G, blur H, rev J; price = % of team money (1/1/2/2/3%, min ₪1,000), must leave ≥ ₪1,000. Bought pranks sit in a pocket (`PK`, localStorage `dd-pk-<room code>`), shown in `#pkBar`.
- Delivery: presence field `pr` (`prOut`/`prSig`/`prRemote(list, fromSeat)`, events kept 5 s, de-duplicated by id). The victim applies it to itself (`prHit`): push = knock-back + `me.kd` knockdown (`prKnock`, ~2.2 s; sent in presence as `kd`, `setAvatar` lays the body back); screen = class `pr-flip`/`pr-blur`/`pr-rev` on `#game` (4 s, 2 s at a table), rev also flips WASD via `PRK.rev`. 6 s protection after any hit (`PRK.safe`). Seated players can't be pushed.
- Bananas: event `ban` (x, z) draws a peel on every page (`BAN`, `world.scene3()`); stepping within 0.45 m slips you and sends `bgone`. Peels expire after 2 minutes.
- Testing in the desktop app: a background tab draws no frames (presence goes out from `frame`), so drive it by calling `frame(t)` in a loop through a test-only eval hook.
- v198 topic pick (TV): the mouse stays locked (no extra click); pick by aiming at the TV and clicking, the cards, or keys 1-4 (`topicMine()`, `topicPickIx(ix)`). Don't free the mouse for it again.
- v200 friend requests arrive at once: `frLink` puts `fq: [{u: other uid, at}]` (90 s) into the lobby presence; `frPingCheck()` (every frTick + onPeers) reloads requests and shows a toast. The 20 s poll stays as a fallback. Testing two users: second origin http://127.0.0.1:PORT has its own localStorage.

## Rotating Lucky Shop (v201)
- Spec: `docs/superpowers/specs/2026-12-03-rotating-shop-design.md`. The counter (`shopDesk`) has 5 stands; `casApi().shopSpots` = [{hx, hz (hall), x, u (map), y}] + `.sign`.
- Goods change every 5 min (`SHOP_MS`): `shopStock(window, key)` from a seed (window + room code, or `s:<uid>` alone), so every page shows the same goods with no traffic. Rooms: 1-2 spots are pranks (money), the rest lucky items (tickets).
- First come first served: each seat lists its bought spots in `sb_<seat>` = {w, s: [spots]}; solo: localStorage `dd-shopb`. `shopSold()` merges them.
- Buying: aim the screen center at a good (`shopAimIx`, within ~4 m, ~9°) and press E (`takeHere` -> `shopBuyAim`); the E prompt label is `shopLabel()`. The station no longer opens a window (`#shopOv` stays for the between-levels pop-up).
- v228 info card: while `SHOP.aim >= 0`, `shopInfo()` (called from the shop interval) shows `#shopInfo` (`.shopinfo`, under the crosshair, z 35 above the chat): emoji, name, description (`shopGood(k).d` from ITEMS/PRANKS), price, owned x/max, and a green/red status (press E / sold / max / not enough tickets or pot money). Hidden when not aiming.
- Drawing: sprites (icon card + price tag, Hebrew drawn rtl) and a "NEW GOODS IN m:ss" sign, refreshed every 60 ms in a setInterval.

## v202-v203 (Dec 2026)
- Slot islands: back-to-back rows at `off = 0.56 * SLS` (0.38 made their backs overlap and flicker).
- View distance setting (`settings.vd` near/normal/far -> `VD_K` 1/1.6/2.4 -> `world.setView`, multiplies fog and camera far).
- Stage passed: `stageFx(fx, done)` (gold rays, huge title, confetti, fanfare) runs before any story pop-up that has `fx`. Winning the trivia at stage 1 stays in the studio (`stayWin`): no end screen, the host starts a new trivia game 9 s later.
- Sounds: sfxBus -> low-pass 3600 Hz -> soft compressor -> 0.55 gain; music x0.7.
- Mines: `mnsMult` = fair odds x1.06 per gem; gem flips don't block the next click; shorter waits after a mine / cash-out.
- Invite link: `#invLinkBtn` in the room copies `?join=CODE` (share sheet on phones); opening it auto-joins once the main menu and a user name are there.
- Hall decor: planters with plants and rim lamps around the nave columns (their collision radius is now 1.25) and potted palms halfway between them where nothing else stands.
- v204 settings screen (full screen, `#settings.setfull` when not in character mode): tabs `game` / `kb` / `vid` / `snd` (+ `char` for the customizer), one `.setrow` per setting (label · control · value), option rows are `.sw.cyc` (the old buttons stay hidden, `‹ value ›` arrows click them), check rows `.chkrow` with ON/OFF text, sliders fill via `--p`, footer `#setFoot` with `#setReset` (defaults).
- v205 main menu: one `.mm-pill` (inside `#paths`, positioned by the item's offsetLeft/Top via --x/--y + width/height) slides with a bouncy ease to the `.sel` item (`movePill`), with a shine sweep after each move; a ResizeObserver keeps it in place when the menu changes size.
- v206 studio audience: 16 looks (`LOOKS[k]`), each baked in 3 poses (`bakeAud(k, pose)`: 0 seated, 1 half up with both arms in the air, 2 hands on the head with an "oh" mouth) as separate InstancedMeshes (`c.ims[pose]`, `c.ys[pose]`); `crowdPose` shows one pose per person (others get `HIDE`). `MOOD.g` / `MOOD.b` = good answer / money fell (set in the studio update from `d.lost`), each person reacts after their own delay `c.dl` if they are enough of a fan `c.fan`; own size `c.sc`; soft warm emissive on `audMat`.
- v207: the user's Windows has reduced animations on (`prefers-reduced-motion: reduce` matches), so anything that should visibly move for them must not be switched off by that media query; the menu pill keeps its slide there (only the shine is skipped).
- v210 presses: the lock/start button gets a real finger press (`world.lockTop()` -> `world.poke(1, point)`); the button sinks ~0.29 s after the press (when the finger lands), springs back with a small bounce and flashes (`setLock`, `lockPressT`, also set in `startGo`). The door no longer pokes a stray hand (a keypad opens instead); the keypad pops in, keys light up (`.hit`), right code grows, wrong code shakes.
- v211: every oscillator of the game context plays square/sawtooth as triangle (patched `audioCtx.createOscillator` in `ensureAudio`); the "X left the game" pill hides after 4 s (`goneHideT`, the chat keeps the line); the top question bar shows a gold "שאלה N/12" badge (`#qov[data-n]::before`).
- v212 mouse: the 3D canvas hides the cursor only while the pointer is really locked (`#game.locked`); `show(which)` releases pointer lock whenever you leave the game screen (sets `__freeAt` so it does not count as a pause).
- v215 casino quality (spec/plan `2026-12-03-casino-quality`): the hall's merged chunks (`Acc`) get a second bake in `Acc.prototype.relight` before `mesh()`: contact shade toward the floor (`RL.lo`) and colour spill from every floor light pool (`pool()` -> `LPOOLS`, strength `RL.pk`). POST composite has a soft film curve (`gr` uniform, 0.45). Slot reels wind back, ramp up (`r.t0`, `r.p0`, effective speed `r.vv` drives the blur) and land with an ease-out-back (470 ms). Sound: `tone()` adds an octave sine and a detuned body partner, hall ambience (`HAMB`, `hallAmb()` from `hallTick`): far slot chimes only, in the hall, through sfxBus. v227: the noise crowd murmur was removed (the user heard it as strong wind); do not add noise beds again.
- v221/v222 bets: chips `DEN` go up to 10M (500K, 1M, 5M, 10M added, labels "M"). Limits follow the story (`betLim()` -> {lim, box, top}): stages 1-2 = old (top chip 100K, 1M per bet, craps 100K per box); stage 3 level n: lim = min(50M, 1M x 2^n), top chip = biggest DEN <= lim/4, craps box = lim/10. Chip selector and MAX clamp to `top`, bar shows "MAX BET" (`#wcLim`); table signs say "MAX BY STAGE". Bet bar (`wcHud`): big − / + buttons (`.wcpm`, ids `wcDn`/`wcUp`) around the chip value (`.wcchip`), larger text/buttons (CSS block "v221" after the `#wc #wcGo` rule). NEVER put a `//` comment in the middle of a long one-line statement (it swallows the rest of the line; happened twice).
- v229: the bundles are DOM elements (`.ld-b` in `#ldStackW`, one sprite dataURL per size, z-index = slot) with a CSS fall `ldDrop` (runs off the main thread, so it stays smooth while the boot work blocks for ~60 ms chunks and one ~1.2 s world build); the canvas only paints the still spotlight + podium on resize; the wrapper clips (overflow hidden).
- v226 loading screen look: instead of the spinning coin and % bar, a canvas `#ldStack` (module `STK` inside LOADSCR) stacks the million: (v230) 36 thicker bundles (bh = 0.46 bw) fall (380 ms, small squash on landing) into a true 8-7-6-5-4-3-2-1 pyramid (counter = landed/36 of 1,000,000) on a lit podium ring, each row filling from the centre outward; `#loadPct` shows the money on the stack (`setMoney`, class `full` at 1,000,000). `done()` now starts a closing phase: the remaining bundles rain down fast, the full stack stays 0.7 s, then `closeNow()` fades it (max 2.6 s). The old coin/bar CSS is unused.
- v224 loading screens: `#loadScr` starts visible with class `boot` (HTML), `LOADSCR.start("boot")` runs right after LOADSCR is defined: boot tips, ends when `NPCBAKE` exists with nothing left, `window.__audReady` (studio audience baked) and >3.5 s (+ steady frames or 2.5 s grace), max 20 s, 6 s if no `world`; then the sound splash shows (`splashShow` defers via `__splashWait` while boot is up). Game entry ("game" mode) now ≥2.5 s with 8 steady frames (max 15 s). Measured: boot ~8.5 s, entry ~3 s, both smooth after. `buildAud` steps with 0 ms gap while `__ldOn`.
- v223: blackjack and hi-lo: DEAL is always enabled in the bet phase; with nothing on the table it places the chosen chip (`place()`) and deals, and (v225) clicking the circle on the felt no longer bets at all (it placed bets by accident; the `wcInput` calls there are removed). Prompt "PICK AN AMOUNT AND PRESS DEAL". Baccarat / horses / roulette / craps still need a spot (several places to bet).
- v220 save and exit (solo only): pause "תפריט ראשי" in a solo game shows `#pzSave` / `#pzNoSave` (`pzSaveAsk`, reset in `openPause`). `soloSave()` stores localStorage `dd-save` = {v:1, at, doc (whole game doc), pos {x,z,yaw,pitch}}; (v231) `startSolo` with a save opens `#saveov` (`soloAsk`: question n of 12, pot, saved time, casino; buttons `#saveGo` continue / `#saveNew` deletes the save and starts fresh; Esc / ✕ close) and resumes via `soloResume` (new local db with that doc, `enterRoom(true)`, then door + position once `me` exists) and deletes the save (one use). Rooms keep the double-click exit.
- v219 studio audience: 5 rows (`AR` 5, `RISE` 0.56, `RD` 1.0), seats 1.5 m apart with ~86% filled, red seat backs with gold tops, a warm `PointLight` (0.45) over the stand; calm crowd sways (rotation x/z per person) and fans jump up now and then; `buildAud` waits in the menu while the player uses it (like the casino bake).
- v218: the sound-effect reverb is gone everywhere (the user found it bad); do not add a room echo to effects again. The music keeps its own old small reverb (`MX.rev`).
- v216 menu lag: the casino crowd bake (`npcStep`) does one pose per step (~25 ms, was a whole look ~65 ms); in the menu it waits while the player used mouse/keys/touch in the last second (`window.__lastIn`, `menuBusy()`) and steps every 90 ms; the loading screen still bakes flat out. Both `warmHall` calls also wait for an idle menu. Measured: menu max frame 42 ms while in use (was 181 ms, ~20 frames of 60-70 ms).
- Test server: the parent folder's `.claude/launch.json` "game" config serves pages silent and with `window.__T(expr)` eval hook; enter: click the gate button, `__T("startSolo()")`, then `exitOpen[-1]=true; world.exitDoor(-1,true); me.x=-(XEND+30); me.z=EXIT_Z`.
- v214 no leaderboard (the user asked): `#lbBtn`, `#pzLb`, `#lbBtn2` and the menu side `.mm-panel` are `hidden` (forced by CSS); the board over the casino cashier draws a "GOOD LUCK" sign (`cashLbPaint` early return) and `cashLbLoad` does nothing.
