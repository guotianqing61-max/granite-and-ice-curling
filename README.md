# Granite & Ice — Curling

[![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/c/best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/guotianqing61-max/granite-and-ice-curling/rank.svg)](https://make.fun/c/best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/guotianqing61-max/granite-and-ice-curling/reward.svg)](https://make.fun/c/best-curling-game-20261228-2125)

A complete, original curling game that plays offline in a desktop browser from
its own static files. Entry for the make.fun bounty "Make the best curling game".

![cover](screenshots/1-play.png)

## Play

Open `game/index.html` in Chrome, or serve the folder:

```sh
node serve.ts   # then open http://localhost:8080
```

Four ends against the house skip, six stones each per end, hammer to the team
that did not score (a blank end keeps the hammer). Only the team with the shot
stone scores, one point per stone closer than the opponent's best.

- **Mouse** aims — the dotted line previews the curling path and resting spot.
- **Hold and release** to build weight: guard, draw, or takeout.
- **Q / E** sets the turn; the stone curls more as it slows.
- **Hold mouse or S** while your stone runs to sweep: less friction, straighter
  and farther, with the brush and its trail on the ice.

Stones collide with elastic takeouts; stones past the back line, off the sides,
or short of the hog line leave play. The skip draws, guards, and takes out your
shot stone when you are counting.

## Layout

- `game/index.html` — the whole game (canvas, no libraries, no network).
- `main.ts` — hands the entry in: copies `game/` and `screenshots/` to
  `/output` (`MAKEFUN_OUTPUT_DIR` locally) and writes `dossier.json` with
  `buildDossier` from `vendor/makefun-game.ts` (the kit's copy, unchanged).
- `screenshots/` — real renders of the game (`?shot=start|play|end` stages them).

MIT licensed; see `LICENSE`.
