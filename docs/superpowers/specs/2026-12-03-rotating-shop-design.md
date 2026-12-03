# Rotating physical Lucky Shop (design)

## Why
Today the Lucky Shop opens a window that lists every item, always. The user wants it to feel like a real
shop (inspired by the idea of a physical counter in a roguelike slot game, not copying any game): only a few
goods at a time, standing on the counter in 3D, changing every few minutes, so checking the shop often pays
off. Pranks move into the same shop, so only players who keep checking can grab them.

## Decided with the user
- Shared stock in a room: everyone sees the same goods; whoever buys first gets it, and it is gone for the others until the next change.
- The goods change every 5 minutes.
- The separate prank machine is removed; pranks appear only in the rotating shop.
- Buying: walk freely by the counter, aim at a good, see a tag with name + price, press E to buy (no sitting, no list window).

## Design (my calls, open to change)
- 5 spots on the counter. Each window (5 min) picks goods from a seed = window number + room code (solo: + your uid),
  so every page computes the same goods with no network traffic.
  - Lucky items (story `ITEMS`, cost 🎟️ tickets, as today) fill most spots.
  - In a room with friends, 1-2 spots are pranks (cost money from the shared pot, as today). Solo: no pranks.
  - A spot never offers an item you already own at max.
- Bought spots: room field `shop` = { w: window, s: { <spot>: <seat> } } (solo: localStorage). A bought spot shows an empty stand with "SOLD" and who bought it.
- 3D: each good is a glowing icon card (emoji drawn on a canvas) floating and slowly turning over a small pedestal on the counter, with a price tag under it. A sign over the counter: "NEW GOODS IN 3:12" counting down. When the goods change: a short sparkle + sound for anyone nearby, and a chat line "🛍️ New goods in the Lucky Shop!".
- Aim + E: when you stand within ~3 m of the counter and the center of the screen points at a good, it lights up and a tag shows "🍌 Banana peel · ₪45,700 · E to buy" (or "🎟️ 2"). E buys; not enough tickets/money → red tag text.
- The between-levels shop pop-up (3 random items) stays as it is.
- Story mission arrow keeps pointing to the shop when your tickets can buy something that is on the counter now.
- Removed: `prankDesk` station, `PHYS.prank`, `#prOv`. The Lucky Shop station no longer opens `#shopOv` (the window stays for the between-levels pop-up).

## Not now
- Rerolling the stock for money, rare/legendary tiers, discounts.
