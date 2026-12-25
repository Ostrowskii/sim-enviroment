# Ecosystem Observer

A 2D ecosystem simulation in TypeScript and HTML5 Canvas. Plants, insects, fish, ducks and leopards compete for energy while you watch the balance change.

**[See it running](https://ostrowskii.github.io/sim-enviroment/)** (interface in Portuguese)

![Forest and lake with the animals, and the simulation panel](docs/screenshot.png)

## Install

```bash
npm install
```

## Run

```bash
npm run dev
```

Then open the local URL shown by Vite.

## Simulation rules

- World biomes:
  - Forest on the left
  - Lake on the right
  - Soft transition zone in the middle
- Tick-based simulation (default `10 ticks/s`) with deterministic seeded RNG.
- Resource loop:
  - Nutrients are local (grid-based) for soil and water.
  - Trees and algae gain energy from sunlight plus local nutrients.
  - Insects eat trees and can scavenge land carcasses/rests.
  - Fish eat algae, insects in water, and aquatic carcasses/rests.
  - Ducks prioritize fish, then insects/algae, and can scavenge.
  - Leopards only hunt ducks when energy is needed; otherwise they rest.
  - Predators absorb prey energy up to `maxEnergy`; overflow becomes leftovers.
  - Any animal death (predation/starvation/age) leaves a body resource.
  - Decomposition starts after `4h` of simulation (`~167 ticks`) and returns nutrients slowly.
- Population dynamics include hunger, energy targets (hysteresis rest/hunt), age, reproduction, starvation, predation, and old-age death.

## Controls

- Pause / Resume
- Speed: `1x`, `2x`, `5x`
- Restart simulation
- Seed input (restart with same seed for similar outcomes)
- Optional debug overlay:
  - Selected entity vision radius
  - Selected entity state label
  - Entity info panel on click

## Project Structure (summary)

- `src/main.ts`: app wiring (simulation + renderer + UI + input)
- `src/game/`: fixed tick loop
- `src/render/`: canvas rendering
- `src/world/`: biome map and bounds helpers
- `src/entities/`: shared types and entity creation
- `src/species/`: species behavior and decomposition updates
- `src/sim/`: resources, query helpers, mortality, reproduction, simulation orchestrator
- `src/ui/`: debug/control panel logic
- `src/utils/`: RNG and math utilities

The energy model is documented in [docs/energy-balance.txt](docs/energy-balance.txt).

bronze
