# Aurelia Vale — The Sunken Crown

![make.fun](https://make.fun/badge/best-open-world-game-20261224-0000.svg)
![rank](https://make.fun/badge/best-open-world-game-20261224-0000/qq297154117/aurelia-vale/rank.svg)
![reward](https://make.fun/badge/best-open-world-game-20261224-0000/qq297154117/aurelia-vale/reward.svg)

Entry for the [Make the best open world game](https://make.fun/bounty/best-open-world-game-20261224-0000) bounty on make.fun.

A single-file, open-world browser adventure. A crown of sunlight sank beneath
the vale a hundred years ago, scattering **twelve Sun Shards** across meadow,
forest, shore and snow. Roam freely, meet the valley folk, light the **three
old beacons**, discover **six landmarks** — and gather the light before the
long night.

![Ember Village at dawn](screenshots/01-ember-village-dawn.jpg)
![Mirror Lake at noon](screenshots/02-mirror-lake-noon.jpg)
![Gullwatch Light at dusk](screenshots/03-gullwatch-light-dusk.jpg)
![The Crystal Grove at night](screenshots/04-crystal-grove-night.jpg)

## Play

Open **`game/index.html`** in any modern browser. That's it — no build step,
no server, no network, no external assets. The whole game (world, renderer,
sound) is one self-contained HTML file (~60 KB).

## Controls

| Input | Action |
|---|---|
| **W A S D** / arrow keys | Move (camera-relative) |
| **Mouse drag** | Look around |
| **Mouse wheel** | Zoom camera |
| **Shift** | Sprint (drains stamina) |
| **Space** | Jump |
| **E** | Talk to villagers / light beacons |
| **M** | Full map |
| **P** / **Esc** | Pause |
| **R** | Restart |

## The world

- **A whole vale to roam** — a procedural heightfield world (~236 × 236 units)
  with a snow peak, highlands, deep forest, meadows, paths, a village plaza
  and Mirror Lake, ringed by rim mountains.
- **Six landmarks**: Ember Village, the Sunken Ruins, Mirror Lake, Gullwatch
  Light (a lighthouse), the Summit Shrine and the Crystal Grove.
- **A living day** — a full day/night cycle in about six minutes: sunrise and
  dusk colour grading, sun and moon, stars, lit windows and street lamps,
  fireflies at night, pollen by day.
- **Weather** that rolls in on its own: clear, cloudy and rain.
- **People and creatures** — six named villagers with rotating dialogue who
  wander their home ground; deer that flee when you approach, rabbits, and
  birds circling overhead.
- **A gentle quest chain** — gather shards, wake the beacons, name every
  landmark, restore the crown — with XP, levels, health and stamina.
- **Navigation** — compass strip with a live shard marker and distance,
  circular minimap, and a full labelled map (M).
- **Procedural sound** — birdsong, chimes and beacon whooshes synthesised
  with WebAudio; nothing is downloaded.
- **Adaptive quality** — terrain density adjusts automatically to hold a
  smooth frame rate on slower machines.

Scenic viewpoints for screenshots are built in as real game states, e.g.
`game/index.html?scene=dawn` (also `noon`, `dusk`, `night`, `rain`).

## Tech

Canvas 2D with a custom software-3D projection renderer: painter-sorted
terrain quads with biome/slope/height shading, distance fog, billboarded
trees, houses, ruins, lighthouse, crystals and characters, plus particles
and a colour-grade pass. Height and terrain-colour grids and map bases are
precomputed at load; object culling and camera-trig caching keep the frame
cheap. Deterministic seeded world generation — every player gets the same vale.

## Submission notes (make.fun)

`makefun.json` in this folder is a **draft** — before formal submission it
must be validated against the current make.fun kit format (field names and
the entry path). The AI conversation record (`chat.jsonl`) is packaged
separately from the real session; it is intentionally not fabricated here.
