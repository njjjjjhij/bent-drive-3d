# BENT DRIVE 3D — Crash Lab

A 3D soft-body crash sandbox that runs in the browser. One city map, five cars, real crash physics, and a mobile-first driving interface.

**Play now:** https://njjjjjhij.github.io/bent-drive-3d/

No install, no account, no network calls. The whole game is one self-contained `index.html` file (Three.js r128 is inlined).

## Features

- **Main menu with map select** — one map, **TEST**, a 3D city with 12 blocks, 35 buildings, a park, storefronts, street lamps, trees and a skyline.
- **3D showroom** — five cars on a turntable: Velo Hatch, Comet GT, Haulix ST, Tusk 4x4 and Bruiser '88. Each car has four paint colours and its own stats.
- **Crash physics** — rigid-body impacts with impulses and friction. Damage depends on closing speed, mass and armour. Panels dent, glass shatters, and doors, hoods, bumpers, mirrors, spoilers and wheels tear off and fly as debris. Badly damaged cars smoke and catch fire.
- **Living city** — traffic AI, parked cars, knockable cones, barrels, bins, hydrants, crates and planters.
- **Gameplay** — crash score with combo multiplier, minimap, three camera modes (Chase, Wide, Hood), slow motion, pause, wrecked screen with tow and repair, synthesised sound, and a saved best score.
- **Cockpit HUD** — speedometer dial with needle, arc and gear, damage bar and dial rim, combo timer bar, glass toolbar, steering pad, drift button and pedals.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Drive | W A S D or arrow keys | Hold **GAS** |
| Brake / reverse | S or Down | Hold **BRAKE** |
| Steer | A / D or Left / Right | Drag the **STEER** pad or tap its arrows |
| Handbrake / drift | Space | Hold **DRIFT** |
| Camera | C | Camera button |
| Repair and respawn | R | Repair button |
| Slow motion | Slow-mo button | Slow-mo button |
| Pause | Esc or P | Pause button |
| Mute | M | Sound button |

## Project layout

```
index.html          built single-file game (open this to play)
build.js            build script: joins vendor + src into index.html
src/
  body.html         page markup (loading, menu, HUD, modals)
  style.css         interface styles
  js/
    01_config.js        constants, car definitions, city layout data
    02_utils.js         math, geometry helpers
    03_textures.js      procedural canvas textures
    04_car_parts.js     car body, cabin, roof, pillars, wheels
    05_car_build.js     car assembly, dents, detachable parts, glass
    06_car_details.js   interior, hood, trunk, doors, bumpers
    07_car_details2.js  lights, grille, trim, paint
    08_city.js          city builder, ground heights, sky dome
    09_fx.js            smoke, sparks, glass shards, skid marks, debris, popups
    10_audio.js         Web Audio engine and crash sounds
    11_physics_core.js  OBB math, vehicle step, AI drivers
    12_physics_world.js props, collisions, impacts, detachments
    13_input.js         keyboard and multitouch input
    14a_game_core.js    game state, renderer, showroom, menu, cameras
    14b_gameplay.js     HUD, scoring, run flow, main loop
    15_boot.js          loading stages, boot, debug API
vendor/
  three.js          Three.js r128 (MIT licence), inlined at build time
```

## Build

```bash
node build.js
```

This writes `index.html` from `vendor/three.js`, `src/style.css`, `src/body.html` and `src/js/*.js`. There are no npm dependencies.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/.

## GitHub Pages

The site is served from the `main` branch root. `index.html` is the entry point, so the game runs directly at the Pages URL.

## Credits

- Three.js r128 — MIT licence, © three.js authors.
- Everything else (models, textures, physics, audio, interface) is generated in code in this repository.
