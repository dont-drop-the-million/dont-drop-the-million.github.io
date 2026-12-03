# Friends fun: who earned what + paid pranks (design)

## Why
The user plays in the casino with friends, each from home, talking by voice. Today everyone plays
alone next to each other: there is no way to affect a friend, so it gets boring. They love working on
each other, arguing, silly stuff and crazy bets. The money stays shared (one team, as now): stealing
money is pointless, so the fun is in blame ("you lost us 5M!") and pranks.

## Goals
1. **Who earned what board**: every player sees how much each friend added to or lost from the shared
   pot, live, plus funny titles (👑 king of the pot, 💸 money wrecker, 🎰 biggest single bet...).
2. **Paid pranks**: a prank machine in the casino. Pranks cost shared-pot money, and the cost is
   counted against the buyer on the board ("you paid 50k of OUR money to flip my screen?!").
   - Push / knock down: walk up to a friend and shove: they fly and fall in a silly way for ~2 s.
   - Banana peel: drop it on the floor; whoever steps on it slips and falls.
   - Screen mess on a chosen friend for a few seconds: upside-down screen, wobbly/blurred screen,
     reversed controls.

## Non-goals (for now)
- Betting on friends (the user rejected every form).
- Text chat (they talk by voice).
- Fixing "waiting a lot" / "ends fast" — later, separately.
- Any prank that takes or moves money between players.

## Anti-goals
- A prank that makes someone lose a bet they could not see (screen mess stays short).
- Prank spam: a prank must stay a fun moment, not ruin someone's whole game.

## Approaches considered
- A. Free pranks with a cooldown — always ready, spontaneous.
- **B. Pranks bought with shared-pot money at a prank machine (picked by the user)** — adds
  argue-about-it value; the purchase is logged on the board against the buyer.

## Decisions (my calls, open to change)
- Rooms only (2+ players, shared wallet = existing team mode). Solo: no machine.
- Bought pranks go to a "prank pocket" and are used whenever you like (keeps them spontaneous even
  though you buy them at the machine). Shove / banana need you to be near; screen mess picks a friend.
- Price = a % of the current shared pot (e.g. shove 1%, banana 1%, screen mess 2–3%) so it always
  stings, with a small minimum. Not allowed if it would bring the pot under the death line.
- A friend just hit by a prank is protected for a few seconds (no chain-pranking).
- Screen mess lasts ~4 s; while seated at a table it still works but shorter (~2 s).
- Board: a small panel (key/button) + a short summary at the end of a session/death. Counts per seat
  in this room: won, lost, spent on pranks, biggest win, biggest loss. Survives deaths (not tied to
  the wallet era).
- Everyone sees the shove/fall and banana slips on the avatars; a short funny sound + pop text
  ("Agam pushed you! 😂").

## Left to the builder
- Room fields for prank events and per-seat stats (follow the per-seat-field pattern: only the seat
  writes its own field).
- Exact fall animation, machine model and placement in the casino, title thresholds.
- English translations for every new text.
