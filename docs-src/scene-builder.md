# Build a scene

The scene builder runs Blender in the background. It lays out roads, terrain and buildings with interiors, applies damage, places survivors and exports an OpenUSD scene. Use the editable `.blend` for inspection and the `.usdc` for simulation.

## Asset library

Unpack the asset library under `data/assets/`, or pass its root to `--assets`. Keep the planning indexes and Blender packs from the same library version together.

```text
data/assets/
├── city/
│   ├── urban-sources.json
│   ├── designs.csv
│   └── pack*.blend
├── suburban/
│   ├── p0.json, p1.json, p2.json
│   ├── designs.csv
│   ├── suburban-assets.blend
│   └── pack*.blend
└── people/
    └── cast/
```

A layout preview needs the selected locality's planning data. A full build also needs its asset packs and the cast for populated scenes. The [benchmark bundle](dataset.md) contains assembled scenes and serves a different purpose.

## Choose the environment

Edit [`configs/scene.json`](https://github.com/DisasterWorld/DisasterWorld/blob/main/configs/scene.json), or save a separate JSON file and pass its path to `--config`. This example requests eight survivors in a 210 m × 210 m suburban fire.

```json
{
  "disaster": "fire",
  "locality": "suburban",
  "layout": 3,
  "width": 210,
  "depth": 210,
  "level": 3,
  "terrain": "rolling",
  "seed": 31,
  "terrain_seed": 31,
  "power_seed": 31,
  "occupancy_period": "day",
  "survivor_seed": 23,
  "survivor_count": 8,
  "appearance": "original"
}
```

| Setting | Meaning |
| --- | --- |
| `disaster` | `earthquake`, `fire`, `hurricane` or `tornado` |
| `locality`, `layout` | `urban` or `suburban` and a layout number from 1 to 3 |
| `width`, `depth` | Positive footprint dimensions in meters along X and Y. Only complete parcels are placed. |
| `level` | 0 for an intact environment, 1 for light damage, 2 for moderate damage or 3 for major damage |
| `terrain` | `flat`, `gentle`, `rolling` or `hilly` |
| `seed` | Controls design choices, hazard patterns and damage. |
| `terrain_seed`, `power_seed` | Control elevation and electrical faults independently. Both default to the scene seed. |
| `occupancy_period` | `day` or `night` selects an occupancy model for the buildings. |
| `survivor_seed` | Changes the people and their positions while keeping the damaged layout fixed. |
| `survivor_count` | `"auto"` derives a target from the affected population. An integer requests a count. Zero creates a scene without people. |
| `appearance` | `original` keeps the base materials. `auto` uses compatible optional materials and furniture when available. |

Damage varies across the map. A failed feeder can darken a whole block, including intact buildings. A local failure can disconnect one property. Change only `power_seed` to compare outage patterns on the same terrain and damage field.

## Preview and export

Run from the repository root. Preview a layout before committing to a large build.

```bash
./dw scene build --config configs/scene.json --assets data/assets \
  --output results/preview --plan-only
```

Inspect the `.plan.json` file and the reported building count. A very small footprint can exclude every parcel. If that happens, increase the dimensions or choose another layout. A preview estimates the survivor workload before Blender checks each proposed location.

Run the full build in a fresh output directory.

```bash
./dw scene build --config configs/scene.json --assets data/assets \
  --output results/custom
```

The first build creates the Docker image unless you already ran `./dw scene image` or `./dw setup --with-builder`. The builder prints the output paths. Each build has its own directory under `--output`. Keep the files together. Use `--threads` to set the number of Blender CPU threads (default 4).

| Output | How to use it |
| --- | --- |
| `.json` | Inspect the generated plan, hazards and electrical service. |
| `.blend` | Open the scene in Blender with its asset library available. |
| `.survivors.json` | Check the requested and accepted counts, positions and any shortfall. |
| `.spawns.json` | Inspect candidate road takeoff positions from the Blender survey. |
| `.usdc` | Load the static geometry in a USD viewer or register it for flight. |
| `sky_textures/`, `survivor_textures/`, `vendor_textures/` | Keep the texture directories alongside the USD when present. |

### Survivor placement

The builder searches affected, occupied sites for positions that fit the damaged geometry and offer an observation point. A survivor may be partially occluded. The actual count can be lower than requested if the search exhausts suitable locations. Compare `requested`, `count` and `shortfall` in `.survivors.json`. These counts define a search task and do not estimate real casualties.

To change only the survivor layout, set a new `survivor_seed` and build into a separate directory. For a fixed benchmark environment with verified placement candidates, use [survivor resampling](survivors.md) instead.

## Fly in your scene

Install the [benchmark runtime](installation.md) before flying. Use the `.usdc` path printed by the builder. The example below assumes one scene in `results/custom/`.

```bash
./dw dataset register --name suburban-fire --stage results/custom/*/*.usdc
./dw run --scene custom/suburban-fire --robots 4 --baseline frontier --dry-run
./dw run --scene custom/suburban-fire --robots 4 --baseline frontier
```

Registration copies the exported stage and its supporting data into `dataset.root/scenes/custom/suburban-fire/`. Keep the source files together during registration. Choose a unique name of 1–64 letters, digits, underscores or hyphens starting with a letter or digit. Registration checks the stage, plan and survivor records against the survey. If you change the source geometry, rebuild the export and survey together. The builder copies referenced images from optional packs under `data/assets/vendor/` into `vendor_textures/` for the USD. The editable Blender file still needs the source library. Choose `"appearance": "original"` to use only the base materials.

The survey samples clear, level pavement for up to 16 starts at least five meters apart. Check the `spawn_points` array in `.spawns.json` before choosing the fleet size. Reduce `--robots` or choose a larger scene if there are too few. Review the assignment preview and takeoff clearance before flight. A custom build has one survivor layout and uses its full footprint by default. Use a [custom search polygon](configuration.md#search-boundaries) to narrow that area. Scoring requires at least one placed survivor.

## Native Blender

With Blender 4.5 LTS and Python 3.11 or later installed, run the same build directly on the host.

```bash
./dw scene build --native --blender "$(command -v blender)" \
  --config configs/scene.json --assets data/assets --output results/native
```

If Blender is outside your shell's search path, supply its absolute executable path to `--blender`.
