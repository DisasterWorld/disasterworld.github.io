# Build a scene

Run `./dw scene build` from the repository root to create an editable Blender scene and export it to OpenUSD. The builder runs independently of AirStack. Install the [benchmark runtime](installation.md) if you want to fly in the scene.

## Asset library

Unpack the asset library into `data/assets/`. If you store it elsewhere, pass the directory containing `city/`, `suburban/` and `people/` to `--assets`.

```text
data/assets/
├── city/
│   ├── urban-sources.json
│   └── pack*.blend
├── suburban/
│   ├── p0.json, p1.json, p2.json
│   ├── suburban-assets.blend
│   └── pack*.blend
└── people/
    └── cast/
```

A preview uses only the JSON files for the selected locality. A full build also loads the Blender packs and, for scenes with survivors, the people in `people/cast/`.

## Choose the environment

Edit [`configs/scene.json`](https://github.com/DisasterWorld/DisasterWorld/blob/main/configs/scene.json) or pass a different file with `--config`. The default scene is a 210 m × 210 m suburban fire with a target of eight survivors.

```json
{
  "disaster": "fire",
  "locality": "suburban",
  "layout": 3,
  "level": 3,
  "width": 210,
  "depth": 210,
  "terrain": "rolling",
  "seed": 31,
  "terrain_seed": 31,
  "power_seed": 31,
  "occupancy_period": "day",
  "survivor_count": 8,
  "survivor_seed": 23,
  "appearance": "original"
}
```

| Setting | Options |
| --- | --- |
| `disaster` | `earthquake`, `fire`, `hurricane` or `tornado` |
| `locality`, `layout` | Choose `urban` or `suburban` and a street layout from 1 to 3. |
| `level` | 0 for intact, 1 for light damage, 2 for moderate damage or 3 for major damage |
| `width`, `depth` | Positive dimensions in meters along the X and Y axes. The builder includes only parcels that fit entirely within the footprint. |
| `terrain` | `flat`, `gentle`, `rolling` or `hilly` |
| `seed` | Sets the building selection, hazard pattern and damage. |
| `terrain_seed`, `power_seed` | Set terrain elevations and power outages independently. Both default to `seed`. |
| `occupancy_period` | `day` or `night` sets building occupancy. |
| `survivor_count` | Use `"auto"` for a target based on affected occupants, a positive integer for a specific target or `0` to omit people. |
| `survivor_seed` | Changes the people and their positions while preserving the damaged layout. |
| `appearance` | `original` uses the base materials. `auto` also loads compatible materials and furniture from the asset library’s optional `vendor/` directory. |

## Preview and export

The optional preview writes the layout and estimated survivor count to a `.plan.json` file without starting Blender.

```bash
./dw scene build --plan-only --output results/preview
```

Run the full build to assemble the scene in Blender and export it to USD.

```bash
./dw scene build
```

The first build creates the Blender Docker image if it is missing. Each scene gets its own folder under `results/custom/`. The builder prints the paths to the `.blend` and `.usdc` files and saves the scene plan, survivor placements, takeoff positions and textures alongside them.

To specify another configuration, library or output directory, pass the paths explicitly. Blender uses four CPU threads by default.

```bash
./dw scene build --config configs/scene.json --assets data/assets \
  --output results/fire --threads 8
```

The builder preserves existing scenes. To rebuild the same configuration, choose another `--output` directory.

### Survivor placement

The builder places people at affected, occupied sites and checks each pose for clearance and visibility. The `.survivors.json` file records the target (`requested`), the number placed (`count`) and any `shortfall`. To change just the placements, edit `survivor_seed` and rebuild. For a fixed benchmark scene, use [survivor resampling](survivors.md).

## Fly in your scene

With the [runtime installed](installation.md), register the exported `.usdc` under a unique name. The example assumes there is one scene in `results/custom/`. If there are several, replace the wildcard with the path printed by the builder.

```bash
./dw dataset register --name suburban-fire --stage results/custom/*/*.usdc
./dw run --scene custom/suburban-fire --robots 4 --baseline frontier
```

Registration verifies the stage against its accompanying files and copies the runtime files to `dataset.root/scenes/custom/suburban-fire/`. The name can contain 1–64 letters, digits, underscores or hyphens and must start with a letter or digit.

Each drone needs one takeoff position. The `spawn_points` array in `.spawns.json` lists up to 16 available positions. Custom scenes use survivor variant 1 and cover the full footprint by default.

## Native Blender

If you have Blender 4.5 LTS and Python 3.11 or later installed locally, use `--native` to run the builder without Docker.

```bash
./dw scene build --native
```

If Blender is outside your shell’s search path, pass its executable directly. The `--blender` option selects native mode automatically.

```bash
./dw scene build --blender /opt/blender/blender --output results/native
```
