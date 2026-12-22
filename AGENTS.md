# Rules for Codex (and any other agent)

Read this first, then `CLAUDE.md` (short: rules and map). The details of every feature are in `docs/notes-history.md`: it is long, so search it for the feature you are working on instead of reading all of it.

## The user
- Writes Hebrew and is not technical. Answer in short, simple Hebrew. Do the technical work yourself and never ask them to run commands.
- Nothing goes live until they approve it. Their word for that is "תעלה". A push to `main` updates the live site.

## Who does what
- Claude leads: game logic, casino rules, state, multiplayer, physics, movement, camera, planning.
- Codex leads: screens, menus, HUD, buttons, layout, light, materials, effects, the look of 3D objects, visual bugs, and bugs Claude could not fix.
- When one of them is out of quota, the other continues alone with everything.
- Only one agent edits the game at a time. Before you start: `git status` and `git pull`. If there are changes you did not make, ask the user whose they are.

## The project
- One page: `index.html` (HTML, CSS and JS together, three.js r128, no build step). Never move it to Vite, TypeScript, React or modules, and do not upgrade three.js, also when a skill suggests it.
- Hebrew, right to left, with an English switch: every new visible text also needs its entry in the dictionary.
- It must work on a phone and on a PC.
- Touch only what the task needs. Do not rename functions or change logic during visual work.
- Saved games and friends' pages depend on fixed orders: never reorder the lists in `LOOK_OPTS` or `FACES`, only add at the end.
- A new outside host must be added to the Content-Security-Policy tag, or it is blocked.

## The user's taste
- Cute, clean, simple, cartoony. Not realistic. The black ink lines stay.
- "Better" means more craft and fewer things: no piles of lights, glow or decorations.
- No white eyes on the characters. Shapes must vary, never look copied or robotic.
- Sounds: quiet and soft, no echo, no looping noise.
- Tiny differences are invisible to them. Show three clearly different options side by side with numbers, recommend one, and let them choose.

## Before you say it is done
- Check that every inline script still parses, open the game, and look at screenshots from several sides and up close.
- Test copies must be completely silent (see "silent" in `CLAUDE.md`). Test code never goes into `index.html`.
- Say honestly what you did not check.
- After an approved change, add a short dated note to the end of `docs/notes-history.md`. Change `CLAUDE.md` only when a rule changes.
