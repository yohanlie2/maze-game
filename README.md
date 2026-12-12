# Lantern Labyrinth

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/yohanlie2/maze-game/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/yohanlie2/maze-game/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

Entry for the [Make the best maze game bounty on make.fun](https://make.fun/bounty/best-maze-game-20261212-1200): **Lantern Labyrinth**, an original timed maze escape that runs offline in a desktop browser from static files.

Three flooded mazes, one sunrise lantern. Mira the lighthouse keeper must find each maze's brass key, gather five sunrise shards, dodge the patrolling shadow wisps, and escape through the glowing exit gate before her light burns down. The minimap only fills where her lantern has been, so every run is part memory, part nerve. Runs are timed and counted: time left, run time, steps, shards, hearts and score are always on screen.

## Play

Open `game/index.html` in a desktop browser (or serve `game/` with any static server) and press **Enter**.

- **WASD / arrows** — move (walls slide, no sticking)
- **Click a lit corridor** — Mira pathfinds there, route shown as gold dots
- **Shift** — hurry
- **P** — pause · **R** — new maze · **M** — mute

Each level is a freshly generated maze (recursive backtracker with loop knock-throughs) that grows from 15×11 to 23×15, with more wisps and a tighter par time. A wisp touch costs five seconds and a heart and sends Mira back to the entrance; shards add four seconds of light each.

## Layout

- `game/index.html` — the whole game: maze generation, BFS pathfinding, lantern fog and explored minimap, wisp patrol AI, canvas rendering, WebAudio synth sounds
- `main.ts` — hands the entry in: copies `game/` and `screenshots/` to `/output`, writes `dossier.json`
- `vendor/makefun-game.ts` — the bounty kit's dossier library

Staged screenshots are reproducible renders of the game's own code:
`game/index.html?shot=start|play|gate|end&seed=N`.

## Hand in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
