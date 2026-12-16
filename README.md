# The Twin Observatory — Spot the Difference

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/Yalo-z/twin-observatory-spot-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/Yalo-z/twin-observatory-spot-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

Two pictures. Twelve differences. One sharp pair of eyes.

A complete spot-the-difference game in three hand-drawn scenes —
**The Observatory** under a ringed planet, **The Conservatory** at
noon, and **The Night Platform** where the last train waits. Each
scene is drawn twice from the same canvas code; the twin quietly
changes twelve things: a moon fills in, a flag changes colour, a
passenger vanishes, a clock's hands move. Found differences ring
gold on both pictures while the counter tracks how many still hide.

## How to play

- **Click** a difference in either picture to mark it on both.
- A find scores 100 plus a growing **streak bonus**; a wrong click
  costs 5 seconds and the streak.
- **Three hints** per scene (H or the Hint button) pulse a pink ring
  around one still-hidden difference.
- Three minutes per scene; clearing one banks a time bonus, clearing
  all three earns a grade from S to C.
- Keyboard play: arrow keys move the magnifier, Tab switches picture,
  Enter marks, R restarts, 1/2/3 jumps between scenes, M mutes.
- Synthesized WebAudio cues, screen-reader status line, zero assets,
  zero network: open `game/index.html` in a desktop browser and play.
  `?shot=observatory|conservatory|platform|hint` shows deterministic
  showcase states.

## Design notes

Each scene is drawn from one code path, with the twin applying a
single named variant per difference, so the two pictures can never
drift apart by accident. Differences mix kinds on purpose — colour
swaps, missing objects, counts changing, lights going dark — so
scanning for only one kind of change never clears a scene. Markers
ring gold on both panels, the counter always shows how many still
hide, and the hint ring pulses pink so it reads at a glance.
Screenshots are deterministic showcase states rendered by the game's
own drawing code, mid-hunt, with several differences still unfound.

MIT licensed; see `LICENSE`.
