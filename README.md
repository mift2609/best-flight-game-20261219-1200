# ORANGE SKIES — Archipelago Mail Run

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![make.fun rank](https://make.fun/badge/best-flight-game-20261219-1200/mift2609/best-flight-game-20261219-1200/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![make.fun reward](https://make.fun/badge/best-flight-game-20261219-1200/mift2609/best-flight-game-20261219-1200/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

An entry for the make.fun bounty **"Make the best flight game"**
([bounty page](https://make.fun/bounty/best-flight-game-20261219-1200)).

Golden hour over a volcanic archipelago, and six mail bags still aboard your
little orange seaplane. Thread every glowing ring over the islands, mind the
fuel gauge, then grease the landing on Kala runway heading 090 — PAPI lights,
edge lights and a lighthouse beam to bring you home.

![Chasing the first mail ring](screenshots/2-ring.jpg)

## The game

- **Chase view** behind a hand-drawn orange seaplane (spinning prop, banking
  wings, blinking nav lights, registration `PK-OREN`) over a real heightfield:
  two volcanoes with glowing craters, jungle slopes, beaches, villages with
  lit windows, palm trees, a rotating lighthouse beam, sunset sea-glitter.
- **Lit instrument panel**: airspeed, artificial horizon, altimeter, heading
  compass, vertical speed, throttle quadrant, FUEL / STALL / LAND lamps.
- **HUD**: compass tape with target bug, altitude / speed / heading readouts,
  score, mail count, timer, fuel bar, and a round minimap with the route.
- **A complete route**: six mail rings in sequence across six named islands,
  then a runway landing finale with touchdown judgement, star rating, score
  and a saved best time. Crash, splash-down (it is a seaplane), stall warning,
  fuel starvation, pause and restart are all in.
- **Synthesised sound** (WebAudio, no audio files): engine note that follows
  the throttle, delivery chimes, a crash thud. `M` mutes.

## How to play

| Input | Action |
| --- | --- |
| `←` `→` or `A` `D` | Bank left / right |
| `↑` `↓` or `W` `S` | Climb / descend |
| Mouse drag | Steer (bank + pitch) |
| `Shift` / `Ctrl` (or `+` / `-`, mouse wheel) | Throttle up / down |
| `Space` | Boost |
| `P` or `Esc` | Pause |
| `M` | Mute |
| `R` | Restart the route |
| `Enter` / click | Take off / fly again |

Fly through the glowing ring to deliver that island's mail — the compass tape
bug, the minimap route line and the beacon pillar all point at it. After the
last bag, land on Kala runway (heading 090, gentle sink rate, under ~150 kt).
Too fast or too steep and it ends in bent floats; ditch slowly on water and
you can climb away again, minus a few points.

## Run it

The game is plain static files with **zero network requests** — no libraries,
no assets, everything drawn in code on a 2D canvas:

```sh
node serve.ts          # serves game/ on http://localhost:8080
```

or open `game/index.html` directly in a desktop browser.

The make.fun hand-in program (Node 22, standard library only) copies `game/`
and `screenshots/` to the output directory and writes the dossier:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Layout

- `game/index.html` — the whole game (flight model, terrain, rendering, HUD,
  instruments, sound) in one self-contained file.
- `main.ts` — the hand-in program, using `vendor/makefun-game.ts` unchanged.
- `serve.ts` — a tiny static server for local play.
- `screenshots/` — real renders of the game (`?shot=start|ring|runway|delivered`
  stages each scene through the game's own rendering code; see `shots.json`).

## License

MIT — see [LICENSE](LICENSE).
