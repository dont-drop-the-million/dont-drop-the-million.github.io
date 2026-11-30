# אל תפיל את המיליון (Don't Drop the Million)

A two-player Hebrew TV-studio quiz game with a big 3D casino, built as a single page: `index.html`.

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
- Casino: slots (every machine always shows its real reels; several can run at once), Plinko (giant hall machines with real deterministic physics, played right at the machine), Mines, blackjack, poker, hi-lo, roulette, dice (craps), baccarat, horse racing, pool, video poker, money wheel (multipliers x0.1…x10 + free spin), bar, cashier, Tony the loan shark.
- Tables: card tables (blackjack, poker, hi-lo) = you sit, first-person view with only fingertips on the felt. Roulette / dice / baccarat / mines = straight high view of the table.
- Friends in a room see your slot spins and plinko balls, and see effects (lights, coins) when you win at a table — but never a "WIN"/amount text for someone else's win.
- Can't copy other games (e.g. Who's Cheating, Gamble With Your Friends); build original versions inspired by the idea.

## Workflow
- After a change: check the inline JS parses (`new Function` over each inline script), take a Playwright screenshot to verify visually, then commit with a short message and push to `main`.
- Test helpers go in a scratch copy of the file, never into `index.html`.
- The user hears the browser pane: make every test copy silent (stub `window.AudioContext` so it stays suspended), and close the tab when done.
- Both this cloud session and the user's PC session push to `main`: always `git pull` before starting work.
