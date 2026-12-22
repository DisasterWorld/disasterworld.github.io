# Troubleshooting

## Installation and data

**The simulator cannot see a GPU.** Check `nvidia-smi`, `docker info`, `docker compose version` and NVIDIA Container Toolkit access from the same account that runs `./dw`. Confirm that the GPU and driver meet [Isaac Sim requirements](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/requirements.html).

**Setup finds tracked changes in a managed checkout.** Preserve those changes in your development checkout. Use a separate clean checkout at the revision in `configs/release.lock.yaml` for the benchmark.

**A scene manifest is missing.** Check that `dataset.root` contains `scenes/` directly and that the selected scene ID matches its subdirectory. Relative paths resolve from the chosen mission YAML. See [install a bundle](dataset.md#install-a-bundle) or [register a custom build](scene-builder.md#fly-in-your-scene).

**A download fails verification.** Check that the archive URL and SHA-256 digest describe the same version. Retry the command with that pair. Use an empty destination when installing a different archive.

## Scene generation

**Planning cannot find an index or Blender cannot find a pack.** Point `--assets` at the parent of `city/`, `suburban/` and `people/`. The [library layout](scene-builder.md#asset-library) differs from the benchmark scene directory.

**The plan contains no buildings.** Increase the footprint or change the layout and rerun `./dw scene build --plan-only`. The generator selects complete parcels, so small footprints can be empty.

**Fewer people appear than requested.** Inspect `requested`, `count` and `shortfall` in `.survivors.json`. Try a larger damaged area, a different survivor seed or an automatic count. Level 0 represents an intact environment.

**Textures are missing.** Keep the exported USD together with its relative texture directories, including `sky_textures/` and `survivor_textures/` when present. Register a fresh copy after correcting incomplete inputs.

**There are too few takeoff positions.** Check `.spawns.json`. The survey samples level pavement and rejects obstructed areas. Reduce the fleet size or build a scene with more clear road space.

## Mission execution

**The GPU runs out of memory.** Start with one robot and Frontier or Lawnmower. Check other GPU processes. If another GPU is available, move model services with `inference.gpu`. For a fire scene, reduce `simulation.fire.max_sites`. For CoNavGPT, an [external VLM](vlm-api.md) can replace the local model.

**An inference endpoint is unreachable.** Test the VLM base URL from the robot container's network. Check the model name and API key environment variable. A container's loopback address points to the container itself.

**Takeoff fails or the clock stalls.** Inspect `container.log` and `reports/robot_N/policy.log` under the run directory. Check the simulator clock, odometry and PX4 preflight messages. The evaluator rejects incomplete missions.

**The Compose project is already running.** Use `./dw down` to stop a retained run. For independent installations, use distinct `runtime.project` values and nonoverlapping `runtime.network_subnet` ranges.

**PPL is unavailable.** Check `PPL_status` in `metrics.json`. A [validated reference route](evaluation.md#reference-routes) must match the exact discoveries, fleet size and starts. Progress and TIP can still be computed.
