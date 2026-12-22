# Run a benchmark

After [installing the runtime and scene bundle](installation.md), run the following commands from the DisasterWorld directory.

## Launch a four-drone search

This command starts four drones in a suburban fire scene. Each drone runs Frontier in its own part of the affected area. MIGHTY plans the flight path to each goal.

```bash
./dw run --scene fire/suburban/level_1 --survivor-variant 1 \
  --robots 4 --baseline frontier --output results/fire-frontier
```

Add `--dry-run` to check the launch settings without starting containers. To preview just the starting positions and search areas, use `prepare` and open `.local/preview/assignments.svg`.

```bash
./dw prepare --scene fire/suburban/level_1 --survivor-variant 1 \
  --robots 4 --baseline frontier --output .local/preview
```

Both commands accept the same scene and policy options.

| Option | What it changes |
| --- | --- |
| `--scene` | Loads a [benchmark map](dataset.md) or a [scene you registered](scene-builder.md#fly-in-your-scene). |
| `--survivor-variant` | Selects one of five survivor layouts on a benchmark map. |
| `--robots` | Uses the first N takeoff positions in the scene’s `spawn_points` list. |
| `--baseline` | Selects the search policy for the fleet. |
| `--output` | Sets the destination directory. Without this option, `run` creates a timestamped folder under `results_root`. |

## Choose a policy

| `--baseline` | How it searches | Additional services |
| --- | --- | --- |
| `lawnmower` | Flies parallel passes across the assigned region. | Detector |
| `frontier` | Visits the edges of explored space. | Detector |
| `vlfm` | Scores frontiers by matching camera views to a text prompt. | Detector and BLIP-2 |
| `conavgpt` | Uses a shared planner to assign goals to the team. | Detector and [chat endpoint](#connect-a-chat-endpoint) |
| `raven` | Uses a semantic map to choose goals. | One RayFronts mapper per drone |

For example, use this command to send two drones into an urban hurricane scene.

```bash
./dw run --scene hurricane/urban/level_2 --survivor-variant 3 \
  --robots 2 --baseline conavgpt
```

Passing `--baseline conavgpt` sets `--region whole_map --assignment shared` automatically. If you select this policy in YAML, include both settings in the file.

See [Inference servers](inference.md) for GPU selection and model endpoints, or [Add a baseline](custom-baselines.md) to run your own policy.

## Save a mission configuration

Save the following as `configs/fire.yaml`. You only need to include the settings you want to change. The launcher reads [`configs/default.yaml`](https://github.com/DisasterWorld/DisasterWorld/blob/main/configs/default.yaml) first, then your file, then any command-line options.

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

Relative paths such as `../data/disasterworld` and `../results` resolve from the directory containing your YAML file. Saving it under `configs/` keeps the default paths working.

```bash
./dw config check --config configs/fire.yaml
./dw run --config configs/fire.yaml
```

`config check` validates the YAML and lists the inference services. To check the scene files and takeoff positions too, use `./dw run --config configs/fire.yaml --dry-run`.

### Search boundaries

Set `search.region` to `affected_area` for the disaster footprint or `whole_map` for the entire scene. To draw your own search area, use `custom` and list the vertices of a convex polygon inside the map. Use world XY coordinates in meters and list each corner once.

```yaml
search:
  region: custom
  custom_polygon: [[-60, -40], [60, -40], [60, 40], [-60, 40]]
  assignment: shared
```

With `shared`, every drone searches the same polygon. With `partitioned`, the launcher splits it into strips of equal area and assigns one to each drone.

### Runtime fire

Isaac Sim adds flames and smoke at eligible sites during playback. Under `simulation.fire`, set `max_sites` to limit the number of active sites and `max_blocks` to size the shared NVIDIA Flow memory pool. Set `max_sites: 0` to turn off flames and smoke. The damage in the exported scene stays visible.

### Connect a chat endpoint

The built-in chat client uses a [local server](inference.md) by default. To use an existing server, save the example below as `configs/chat.yaml` and replace the address and model name with yours.

```yaml
baseline: conavgpt
search:
  region: whole_map
  assignment: shared
inference:
  vlm_url: https://provider.example/v1
  vlm_model: provider/model-name
  vlm_api_key_env: DW_VLM_API_KEY
```

The client appends `/chat/completions` to the base URL and sends the images and prompts to that address. The service must accept OpenAI-compatible requests with base64 images in `image_url` and support `response_format: {"type": "json_object"}`. The detector still runs locally.

If the service requires a key, set it in your shell before launching.

```bash
read -rs -p 'API key ' DW_VLM_API_KEY
export DW_VLM_API_KEY
```

```bash
./dw run --config configs/chat.yaml --robots 4
```

To switch back to the local model, set `inference.vlm_url` to `null`. Run `unset DW_VLM_API_KEY` to clear the key from your shell.

## Timing and results

The mission clock starts after takeoff. All drones get the same `mission_seconds` in simulated time. The local model servers load before the clock starts. Policy startup and map initialization count toward the mission time.

For the first example, open `results/fire-frontier/` to find these files.

| File | Contents |
| --- | --- |
| `resolved_config.yaml`, `versions.json` | Settings and software versions used for the run |
| `assignments.svg` | Starting positions and search areas |
| `container.log` | Output from the containers |
| `reports/robot_1/` | The first drone’s `episode.json`, `policy.log`, `detections.jsonl` and `trajectory.jsonl`. Each drone has its own directory. |

[Evaluate the run](evaluation.md) to generate `metrics.json`. The containers stop automatically when the mission ends. If you used `--keep-running`, stop them with `./dw down`.
