# Reverse Chase

A maze chase played from the ghosts' side. Plan a route for each of four ghosts, then take over up to two of them live and catch the runner 3 times within 3 minutes. If the runner survives until the timer runs out, it wins and you lose. If it eats every dot first, the dots come back.

## Play
Open `index.html` in a browser. No install or build step. On a phone, turn it sideways. On iPad, play in landscape: a control pad sits under each thumb, and each pad can be switched between buttons and a joystick.

**Draw first.** The round only starts once all four ghosts have a route. Trace from the ringed ghost along the corridors; drag back to rub out. A Loop must end on the tile it started from, or Play shows an error. Closing a loop moves you on to the next ghost.

**Quick start** is the easier runner. A new player starts with no rules; rules you saved earlier are kept. **Plan my own team** keeps your own settings. Maps and difficulty are at the top. There are 15 maps: Classic Grid, Long Halls, Tower Blocks, Open Plaza, Ring Roads, Tight Corners, Pillar Hall (open floor with pillars), Twin Plazas, Cross Roads and Moat, plus five shaped maps whose walls form a design and each have their own colour: Diamond Core, Fortress, Twin X, Lanes and Pyramid. When the runner can eat ghosts they turn grey but keep a coloured outline and a numbered badge, so you can tell which one is which. Each map keeps its own routes. An optional 90-second challenge limits drawing time.

Ghosts follow only the routes you draw, unless you steer them, give a quick command, or turn on advanced rules.

## Advanced rules (optional)
Every ghost starts with no rules. Open **Advanced rules** to pick a preset (Balanced, All attack, Defence) or give a ghost up to two rules. A rule lets the ghost leave its route.

| Rule | What the ghost does |
|---|---|
| Hunter | Chases when the runner comes within 6 steps |
| Ambusher | Waits at its spot, then strikes when the runner is near |
| Cutter | When another ghost is chasing, blocks the likely escape |
| Guard | Stays around its spot and attacks anything close to it |

Priority: manual steering, then a quick command, then rules that are reacting, then waiting or guarding, then the route. Ghosts with rules retreat while the runner is powered up.

## Quick commands
Hold, Chase, Cut off and Return (route only, rules off). Tap the active command again to go back to the rules.

## Replay
After a round, watch it again at 0.25× to 4× speed, and drag the progress bar to jump.

## Controls
| Action | Key |
|---|---|
| Take or release a ghost | 1–4, or the card button |
| Manual control 1 | W A S D, or on-screen pad |
| Manual control 2 | Arrow keys, or on-screen pad |
| Slow the runner (−300) | Z |
| Speed up ghosts (−300) | X |
| Seal a section (−500), then tap the maze | C |
| Pause | Space |
| Draw a route without a mouse | Focus the maze, then arrow keys or WASD |
| Place a Wait point or Spot without a mouse | Pick the tool, move with arrows, press Enter |
| Close Help or a dialog | Escape |

## Scoring
You start with 1000 points. A catch adds 1000. An eaten ghost costs 200, and boosts cost 300 or 500; a boost needs enough points, and the score never drops below zero. Winning adds 5 points per second left, plus 10 per remaining dot if the dots never refilled. Best records winning scores only.

## Saving
Routes, rules, map and difficulty are saved in the browser, so they survive a reload. **Quit round** asks before leaving a live round.

## Runner behaviour
The runner predicts where ghosts on fixed routes will be and avoids arriving at a tile when a ghost will be there. It picks safety over dots: it will not enter a dead-end pocket for a dot, and it works out whether it can reach a tile before any ghost, using each ghost's real speed. On Easy it is a little faster and makes fewer random mistakes.
