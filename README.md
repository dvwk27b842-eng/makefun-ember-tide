# makefun-ember-tide

[![make.fun bounty](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/dvwk27b842-eng/makefun-ember-tide/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/dvwk27b842-eng/makefun-ember-tide/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

**Ember & Tide** — an original card duel against the Keeper of the Drowned Bell.
Both duelists start at 30 life; each turn you gain energy and draw cards.
Ember cards burn, Tide cards shield, Leaf cards mend, Stone cards crush.
Shield absorbs damage first; first to fall loses the bell.

## Play

Open `game/index.html` in a desktop browser. Click a card (or press 1–7) to
play it, press E or the End Turn button to pass. No network requests; sounds
are synthesized with WebAudio.

## Hand in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to the output directory and writes
`dossier.json` with the vendored `vendor/makefun-game.ts`.
