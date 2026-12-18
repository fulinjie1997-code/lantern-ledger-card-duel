# Lantern Ledger — a card duel

[![make.fun bounty](https://make.fun/bounty/best-card-game-20261218-0000/badge.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme)

[![bounty](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/fulinjie1997-code/lantern-ledger-card-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/fulinjie1997-code/lantern-ledger-card-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme)

An original single-file card game. You are the Lamplighter; the Gloam Warden
has collected every light the town lent and never got back. Win it back
one card at a time.

## How to run

Run the entry point (Node.js 22.18+, standard library only):

```
node main.ts          # then open http://localhost:4173/
```

Or simply open `game/index.html` in any desktop browser. No build step,
no network requests, no accounts, no external assets: the whole game
(art, sound, logic) lives in that one file. Screenshots of real gameplay
are in `screenshots/`.

## How to play

- Each turn you have **3 energy** and draw up to a hand of 5 cards.
  Click a card, or press its number key `1`–`7`, to play it.
- The Warden's **intent** is always telegraphed before your turn ends,
  so every decision is informed: race it, ward up, or dim its next blow.
- **Ward** absorbs damage and fades at the start of your next turn.
  **Burn** sears the Warden as its turn begins. **Dim** weakens its
  attacks. **Bright** makes every attack of yours hit harder.
- Playing 3+ cards in a turn builds a combo worth bonus score.
  Every 4th turn the Warden grows bolder.
- Win by bringing the Warden to 0 health; lose if your light goes out.
  Score rewards damage, combos, speed and health kept. Best score and
  duels won persist in your browser's local storage.

## What's inside

- 12 original cards (attacks, skills, powers, two rares) in a 21-card deck
  with draw / discard / reshuffle and spent powers.
- An intent-driven enemy with five behaviours: swipe, talon strike,
  double swipe, wing ward and moonlight heal.
- Three difficulties (Ember / Lantern / Gloam), synthesized sound effects
  with a toggle, full keyboard play (`1`–`7`, `Enter` to end turn),
  a chronicle log, floating damage numbers and a help dialog.
- Laid out for 1366×768 and 1920×1080, and usable down to phone widths.

## License

MIT — see `LICENSE`. All names, text and artwork (drawn with type and
CSS) are original to this project.
