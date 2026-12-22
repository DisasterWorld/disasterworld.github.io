# Run a benchmark

An episode combines a scene, a survivor layout, a team of drones and a search policy. AirStack handles flight and mapping. The selected policy chooses where to search, and MIGHTY plans motion to each goal.

## Launch a four-drone search

After [installation](installation.md), run these commands from the DisasterWorld checkout. The first creates a preview. Open `.local/preview/assignments.svg` to inspect the starting points and search sectors.

```bash
./dw prepare --scene fire/suburban/level_1 --survivor-variant 1 \
  --robots 4 --baseline frontier --output .local/preview
```

Launch the same task and save it to a new run directory.

```bash
./dw run --scene fire/suburban/level_1 --survivor-variant 1 \
  --robots 4 --baseline frontier --output results/fire-frontier
```

`run` prepares its own mission files, so the preview is optional. Add `--dry-run` to validate the complete launch without starting containers. Omit `--output` to give each run its own timestamped directory under `results_root`.

- `--scene` selects an entry in the [scene bundle](dataset.md) or a [registered custom scene](scene-builder.md#fly-in-your-scene).
- `--survivor-variant` selects one of five fixed layouts on the same benchmark geometry.
- `--robots` selects the first N spawn points in the scene manifest. The manifest must contain enough usable starts for the requested fleet.
- `--baseline` selects a search policy. Use the same flag with `prepare` and `run`.

## Choose a policy

| Baseline | Search behavior | Inference and mapping |
| --- | --- | --- |
| `lawnmower` | Sweep each assigned region in parallel passes. | Local detector |
| `frontier` | Explore boundaries between observed and unobserved space. | Local detector |
| `vlfm` | Rank frontiers with visual and language information. | Local detector and BLIP |
| `conavgpt` | Coordinate the team with one shared planner. | Local detector and a local or [remote VLM](vlm-api.md) |
| `raven` | Search with a semantic scene representation. | One RayFronts mapper per drone |

For example, run a cooperative search on a different survivor layout.

```bash
./dw run --scene hurricane/urban/level_2 --survivor-variant 3 \
  --robots 2 --baseline conavgpt
```

`--baseline conavgpt` selects `--region whole_map --assignment shared` automatically. If you set the baseline in YAML, set those two options in the same file. To implement a different policy, see [Add a baseline](custom-baselines.md).

## Save a mission configuration

Create an override such as `configs/fire.yaml`. The launcher merges it with [the defaults](https://github.com/DisasterWorld/DisasterWorld/blob/main/configs/default.yaml) and applies command-line overrides last. Paths in the merged configuration resolve relative to the selected YAML file. Keep overrides under `configs/` to preserve the default data and results locations.

```yaml
scene: fire/suburban/level_1
survivor_variant: 1
robots: 4
baseline: frontier
mission_seconds: 600
search:
  region: affected_area
  assignment: partitioned
navigation:
  maximum_speed_mps: 1.5
  flight_altitude_m: 15.0
  minimum_altitude_m: 5.0
  maximum_altitude_m: 40.0
inference:
  gpu: 0
simulation:
  gpu: 0
  headless: true
  fire:
    max_sites: 2
    max_blocks: 4096
```

```bash
./dw config check --config configs/fire.yaml
./dw run --config configs/fire.yaml
```

`config check` validates the settings and lists the required inference services. Use `prepare` or `run --dry-run` to check the selected scene and spawns.

### Search boundaries

Choose `affected_area` to search the disaster footprint, `whole_map` to search the entire map or `custom` to supply a convex polygon within the map. Coordinates are world XY positions in meters. Omit the repeated closing point.

```yaml
search:
  region: custom
  custom_polygon: [[-60, -40], [60, -40], [60, 40], [-60, 40]]
  assignment: shared
```

`partitioned` divides the polygon into equal-area strips. `shared` gives each drone the entire polygon. Search boundaries limit goal selection and do not describe obstacle clearance.

### Runtime fire

In a fire scene with eligible sources, Isaac Sim adds NVIDIA Flow effects during playback. `max_sites` limits the number of active locations across the scene. `max_blocks` sets the shared Flow pool. Set `max_sites: 0` for static fire damage alone. These settings leave the exported geometry unchanged. Record both values when comparing runs.

## Timing and results

After takeoff, all drones share a start time and a budget in **simulated seconds**. Local inference services initialize before the mission. Search policy startup and map initialization count toward the budget. A slow simulator can take longer than the configured duration in wall time.

The run directory contains the resolved configuration, version pins, assignments, container logs and per-robot reports and trajectories. Policies receive task boundaries and observations. The host evaluator reads survivor ground truth separately.

[Evaluate the saved episode](evaluation.md) once every drone has completed its mission. Containers stop automatically unless you pass `--keep-running`. Use `./dw down` to stop a retained run.
