# Frostline Curling

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/syemzknd/frostline-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/syemzknd/frostline-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

A complete top-down curling match in one static HTML file — no build step, no
network, no assets. Open `game/index.html` in a desktop browser and play.

You throw crimson stones against the CPU's teal across four ends, eight stones
a side per end, with the hammer passing to the team that did not score.

- Move the mouse to aim; the dotted line previews the curl.
- Hold click to charge power, release to deliver.
- A / D choose curl direction, S throws straight.
- Hold SPACE (or the mouse button) while your stone runs to sweep: the brush
  melts a visible trail, cutting friction and curl so the stone carries
  farther and straighter.
- Real stone-on-stone collisions, guards, takeouts, hog-line removal, and
  proper end scoring (closest stone counts, every stone beating the
  opponent's best adds a point).
- The CPU draws, guards and attempts takeouts depending on who is lying shot.
- Synthesised stone clacks and UI tones via WebAudio (M to mute).

Built for the make.fun "Make the best curling game" bounty. `main.ts` copies
`game/` and `screenshots/` to the output directory and writes the dossier with
the vendored make.fun library.
