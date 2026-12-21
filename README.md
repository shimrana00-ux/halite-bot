# Halite Bot

A Halite-style grid territory simulation you play against a bot opponent, in a
single self-contained HTML file. Command a small fleet on a 24×18 board:
harvest halite from rich cells, haul it back to your base to bank it, grow
your ships' strength, spawn reinforcements, and finish turn 200 with more
banked halite than the bot.

The map is mirrored left-to-right, so both sides start with equally rich
halves. The bot plays a real heuristic strategy — it seeks high-value cells,
heads home when its cargo hold is full (or before the final buzzer), avoids
stronger enemy ships, jumps weaker loaded ones, and grows its fleet when it
can afford to.

## Features

- **Canvas board** — 24×18 grid with per-cell halite values (brighter gold =
  richer), territory tinting, bases, ships with cargo bars, waypoint markers,
  and a selected-ship order arrow.
- **Harvesting economy** — staying put collects 25% of a cell's halite per
  turn (up to 500 cargo); ending a turn on your base deposits cargo into your
  banked score. Only banked halite counts at the end.
- **Strength & combat** — strength grows while a ship stays put (+5/turn, cap
  100). When opposing ships land on the same cell, or swap places head-on,
  the higher total strength wins and the loser is destroyed with its cargo.
- **Territory** — bases and ships project influence. On your own turf you
  harvest 25% extra and fight at +10 strength.
- **Production** — spawn a new ship at your base for 400 banked halite
  (queued automatically if the base is occupied). More ships harvest faster,
  but each one costs score.
- **Bot opponent** — seeks rich cells, returns home when loaded, flees
  stronger ships, attacks weaker loaded ones, banks before the deadline,
  and spawns its own reinforcements.
- **Full controls** — click to select, arrow keys / WASD or click a neighbor
  to move, click a far cell to set a waypoint, Space to stay and harvest,
  Tab to cycle ships, B to spawn, P to play/pause, Enter to step a turn.
- **Simulation controls** — play/pause, single-step, 0.5×–4× speed, turn
  counter with progress bar, live banked scores, fleet cargo, territory
  percentages, an event log, restart-same-map (same seed), and new-map
  buttons. Optional auto-return for full ships and auto-pilot for idle ships.
- **200-turn game** with a winner banner (banked halite decides; fleet cargo,
  then ship count, break ties).
- **No dependencies** — no external assets, fonts, or CDNs. Dark, responsive
  layout that stacks on narrow screens.

## How to run locally

Open `index.html` in any modern web browser — double-click the file, or serve
the folder with any static file server, for example:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

The game starts paused so you can give your first orders. Press **Play** to
run the simulation, or **Step turn** to advance one turn at a time.

## Rules at a glance

| Mechanic | Value |
| --- | --- |
| Board | 24×18, mirrored halite field |
| Game length | 200 turns |
| Starting bank / ships | 600 halite, 2 ships per side |
| Harvest rate | 25% of cell per turn staying put (+25% on home turf) |
| Cargo capacity | 500 |
| Spawn cost | 400 banked halite |
| Strength | +5/turn staying, +1/turn moving, cap 100 |
| Combat | Higher total strength on a contested cell wins; loser destroyed |
| Territory bonus | +10 combat strength, +25% harvest |

## Author

Shimran Alam

## License

MIT — see [LICENSE](LICENSE).

**Play:** https://shimrana00-ux.github.io/halite-bot/
