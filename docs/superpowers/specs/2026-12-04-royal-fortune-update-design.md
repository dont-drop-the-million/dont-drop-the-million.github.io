# Royal Fortune update: 64 requests (design)

Date: 2026-12-04. Source: the user's list of 64 requests (Hebrew), answered questions below.

## Why
The user plays with friends and wants the game to feel like the best party gambling games: big swings (one friend loses
everything and everyone shouts), a cool hangout lobby between rounds, voice chat, pranks that look real, and a casino that
looks high quality. Inspiration: the *ideas* of party gambling games (Gamble With Your Friends, Who's Cheating, Clover Pit).
**Constraint:** we build original versions of those ideas (our names, our look, our rules); we never copy a game's name,
characters, art, levels or look.

## Decisions the user made
- Casino name: **Royal Fortune** (#32).
- Stage 3 = debt to Tony with a deadline; **each level gives more time** (#20, #45, #52).
- Secret shop: **only funny things** (no money effects) (#43).

## Anti-goals (from memory / CLAUDE.md)
- No piles of lights/decorations; "nicer" = cleaner, more real, better materials (clean-simple-visuals).
- No reverb/echo on sound effects; no noise beds (wind-like murmur).
- No email anywhere. No loans. Test copies fully silent.
- Never draw emoji/shadowed text per frame on canvases (cache sprites).

## Design by area (request numbers in brackets)

### A. Bugs
- [19] Crouch closes the window: crouch is bound to Ctrl too, so Ctrl+W closes the tab. Crouch = C only (and the user's key).
- [48] Walking sideways forever: a key held while focus leaves never gets keyup. Clear all keys on window blur,
  visibilitychange, pointer-lock loss and when any overlay opens.
- [2] Bet bar stays after leaving blackjack: hide the bet HUD (wcHud) in every table cleanup path.
- [11] Mines sometimes stuck loading: find the await/guard that never resolves; make the game always start.
- [31] Black stripe over some eyes: find the look/part (glasses or outline) that makes it; remove.
- [21] People vanish far away: LOD/culling/fog distances must respect the view-distance setting; far = really far.
- [12] Planters in strange places: audit the planter/palm placement; remove the ones in walkways, doors, odd spots.

### B. Stage 3, money and limits
- [20][45][52] Stage 3 levels = Tony's debt. Level n: Tony demands D(n) by a deadline. D grows about x1.5 per level (not x2).
  Time per level grows too (e.g. 6 min, then +1.5 min per level). You pay at Tony (walk up, he takes the money); paid money
  leaves the wallet. Paid in full → level up → loading screen → lobby (E). Time runs out → Tony kills you (scene: he aims,
  flash) → stage 3 restarts. Running under ₪100 still kills you. Tony looks threatening: suit, scar, pistol in hand (or knife),
  menacing lines, a visible countdown in the mission box.
- [1] Bet limits rise visibly with the level: each new level shows "MAX BET now X" and the chip selector unlocks new chips.
  Limits are tuned so reaching D(n) in the time is realistic.
- [36][51][52] All games pay back about the same (~100% before items), with high variance: big wins come often, and you can
  lose everything fast. No game is clearly best, so people mix games.
- [50] Horse race ends when the first horse crosses the line.
- [24] Stamina lasts longer.

### C. Lucky Shop (the stand)
- [8] Open only in stage 3. In stages 1-2 it has metal bars over the front and looks locked ("OPENS AT STAGE 3").
- [18] No shop pop-up between levels: buying only at the stand.
- [37] One free good at the stand: "3 free tickets" (once per level / per rotation).
- [7] Bought goods are shared by all friends in the room (team owns them; anyone can buy; everyone gets the effect).
  Pranks too: one shared pocket per room.
- [35][54] Many more, cooler items with builds: items that stack on one machine/game (e.g. several slot items that
  combine), rarities, synergies, and charms that change rules (not just +75%). Original names and effects.
- [58] Stand looks old and magical: wood, candles, dusty jars, old maps, a crystal ball, many small details (still tidy).
- [57] Close the open sides of the stand and the left bar (no see-through gaps you can't pass).

### D. Casino look
- [32] Name: Royal Fortune (signs, loading screen, texts).
- [30] Remove the loan desk / sign to the right of the entrance.
- [3][62][56][59] Better floors, carpets, walls, ceiling, lamps, furniture (chairs, tables, sofas), plants, songs (music).
- [4] Poker room and the banker (baccarat) room: real glass (thin metal frames, light reflection, slight tint);
  add the missing back glass of the poker room.
- [33][34] Band stage: real stage (lights rig, speakers, drum riser, curtain); remove the flashing giant sign.
- [38] Better fountain. [39] Better statues by the bar. [15] People don't all stare at the fountain.
- [47][60] Better signs: clean lettering, frames; hanging signs really hang from wires that touch the sign and the ceiling.
- [23] Red LUCKY 7 slot: the lever attaches to the cabinet.
- [59] Toilets: a restroom with stalls; you can go in, door closes, sound, flush.
- [43] Secret shop hidden in a side corridor: funny things only (cigarette with smoke, sunglasses, gold chain, cigar,
  fake mustache...). Bought with money, worn/used by your character, friends see it.

### E. Characters and people
- [16][42] Customizer and characters: better shirts (collars, sleeves, folds), pants, real shoes (soles, laces), hair
  styles with volume, faces (eyes, brows, nose, mouth). Still one look language, more real.
- [28][49] Fewer NPCs in the casino; most are slim/normal (few heavy ones).
- [14][56] You cannot walk through players, NPCs, plants, columns.
- [17] Dances on B (a few dances, B cycles; friends see it).
- [22] Bar: the bartender pours and slides you the glass (animated), no screen menu.
- [25] Waiters with trays: you can buy a drink from them; you can throw a glass at a friend (it flies, splashes, the friend
  gets a wet effect).
- [26] Drinking really shows (hand brings glass/bottle to the mouth, first and third person).
- [44] Alcohol makes you a bit tipsy (soft sway of the camera, slight wobbly walk, fades).
- [55] Pranks look real: a pushed friend really falls and lies on the floor on your screen too, gets up.

### F. Tables and games
- [5] Dealers have hands and fingers and deal like real dealers: take the card from the shoe, slide/flip it to the spot.
- [6] Video poker and every seated table: pressing E sits you in the chair, you play, you can stand up; friends see you seated.
- [13] Top-view tables: you see everyone around the table (NPCs, friends and yourself).
- [41] Friends see your wins: lights/coins from your machine and they hear its sound (by distance).
- [46] Wins feel more exciting (scaled by size: small, big, huge).
- [10] Nicer plinko and wheel sounds. [40] Nicer, softer click sounds everywhere. [27] No "someone won" sound every few seconds.

### G. Lobby, social, UI
- [63] Outdoor lobby at sunset: terrace with a basketball court (ball you can pick up and shoot), benches, palms, lights,
  a dressing booth (opens the customizer), an invite board, and a ready pad: everyone stands on it to continue. Used: at the
  start of a game with friends (instead of the waiting screen; invite from there) → stage 1; in stage 3 after every level
  passed or death (loading screen → lobby → pad → casino). Not between stages 1-2 and 2-3.
- [53] Proximity voice chat (WebRTC between friends, signaling over the room): louder when closer, settings: mic on/off,
  mic volume, speaker choice, voice volume; a talking indicator over heads. Needs mic permission; on some networks a
  direct connection can fail (no relay server).
- [64] Money table on the right, casino only: each player +X green / -X red since entering the casino this level (starts 0).
- [9] Mission box: only the stage and what to do; no arrow / distance.
- [29] All buttons rounder and softer.
- [61] Stage-pass screens: less childish, a different scene per stage (stage 1, stage 2, stage 3 levels, death).
- [60] Better text/titles everywhere (wins, stage pass).

## What is left to the builder
Exact numbers (debt curve, times, limits), item list and effects, look details, and the order of work. Work is done in
small pushes so the live site improves step by step.
