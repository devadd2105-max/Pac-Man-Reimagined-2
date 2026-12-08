# Reverse Chase

A maze chase played from the ghosts' side. Plan a route for each of four ghosts, then take over up to two of them live and catch the runner 3 times within 3 minutes. If the runner survives until the timer runs out, it wins and you lose. If it eats every dot first, the dots come back.

## Play
Open `index.html` in a browser. No install or build step. On a phone, turn it sideways. On iPad, play in landscape: a control pad sits under each thumb, and each pad can be switched between buttons and a joystick.

**Draw first.** The round only starts once all four ghosts have a route. Trace from the ringed ghost along the corridors; drag back to rub out. A Loop must end on the tile it started from, or Play shows an error. Closing a loop moves you on to the next ghost.

**Quick start** is the easier runner. A new player starts with no rules; rules you saved earlier are kept. **Plan my own team** keeps your own settings. Maps and difficulty are at the top. There are 19 maps: Classic Grid, Long Halls, Tower Blocks, Open Plaza, Ring Roads, Tight Corners, Pillar Hall (open floor with pillars), Twin Plazas, Cross Roads and Moat, plus five shaped maps whose walls form a design and each have their own colour: Diamond Core, Fortress, Twin X, Lanes and Pyramid. Every built-in map has two **side tunnels** (glowing cyan arrows at the edges): leave one side and come out of the other, for ghosts and runner alike. When drawing a route, drag off the edge at a tunnel mouth. Warp Rows, Warp Diamond and Warp Lanes use different tunnel rows. **My Map** is yours to build in the Map editor. When the runner can eat ghosts they turn grey but keep a coloured outline and a numbered badge, so you can tell which one is which. Each map keeps its own routes. An optional 90-second challenge limits drawing time.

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
Hold, Chase, Cut off and Return (route only, rules off). Tap the active command again to go back to the rules. At most 3 ghosts can Chase and 2 can Cut off at once.

## Ghost tricks
Each ghost has one trick on a cooldown, on its card next to Steer (or hold Shift and press 1–4):

| Ghost | Trick | Cooldown | Effect |
|---|---|---|---|
| Ember | Dash | 14 s | 1.7× speed for 1.6 s |
| Frost | Freeze | 18 s | Freezes the runner for 1.1 s (runner within 8 tiles) |
| Blaze | Fire | 16 s | Leaves a fire trail for 4 s; burning tiles slow the runner by half for 5 s |
| Mint | Cloak | 20 s | The runner cannot see this ghost for 4 s |

## Stars, daily challenge and sharing
Win for 1 star, with 45 s or more left for 2, and on the Hard runner with 90 s or more left for 3. Stars show next to each map. **Daily challenge** gives everyone the same map (Hard runner) and the same runner luck each day, keeps your best score for the day and shows a share code. **Share score card** saves or shares a picture of the result. **Two players** puts Ember on Control 1 and Mint on Control 2 when the round starts.

## Map editor
Paint walls on the left half (the right half mirrors it). Start and power-cell tiles stay open. Saving removes dead ends and cut-off areas, and checks that every ghost has two exits. The map is saved in the browser as **My Map**.

## Replay
After a round, watch it again at 0.25× to 4× speed, drag the progress bar to jump, or use the Catch 1, 2, 3 buttons to jump to each catch.

## Controls
| Action | Key |
|---|---|
| Take or release a ghost | 1–4, or the card button |
| Manual control 1 | W A S D, or on-screen pad |
| Manual control 2 | Arrow keys, or on-screen pad |
| Slow the runner (−300) | Z |
| Speed up ghosts (−300) | X |
| Seal a section (−500), then tap the maze | C |
| Use a ghost's trick | Shift + 1–4, or the button on its card |
| Pause | Space |
| Draw a route without a mouse | Focus the maze, then arrow keys or WASD |
| Place a Wait point or Spot without a mouse | Pick the tool, move with arrows, press Enter |
| Close Help or a dialog | Escape |

## Scoring
You start with 1000 points. A catch adds 1000. An eaten ghost costs 200, and boosts cost 300 or 500; a boost needs enough points, and the score never drops below zero. Winning adds 5 points per second left, plus 10 per remaining dot if the dots never refilled. Best records winning scores only.

## Saving
Routes, rules, map, difficulty, stars, sound setting and your own map are saved in the browser, so they survive a reload. The game also works offline once it has been opened online, and can be added to a home screen. Sound can be muted with the speaker button. **Quit round** asks before leaving a live round.

## Runner behaviour
The runner predicts where ghosts on fixed routes will be and avoids arriving at a tile when a ghost will be there. It picks safety over dots: it will not enter a dead-end pocket for a dot, and it works out whether it can reach a tile before any ghost, using each ghost's real speed. On Easy it is a little faster and makes fewer random mistakes.

On Hard, the runner gets a short burst of speed (about 2.5 s) when its power runs out, and it plans a few seconds ahead so it avoids dead ends.

The runner now plays Easy at nearly Hard speed with far fewer random moves, and on every move it looks for the direction that keeps the most corridor open to it before any ghost can arrive, only chasing dots when no ghost is close. It uses tunnels to escape.
