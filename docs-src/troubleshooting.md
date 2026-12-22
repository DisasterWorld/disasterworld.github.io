# Troubleshooting

## Installation and data

### Isaac Sim can’t see the GPU

Run these checks from the same account you use for `./dw`.

```bash
nvidia-smi
docker info
docker compose version
```

If `nvidia-smi` lists the GPU but Docker can’t use it, check the [NVIDIA Container Toolkit setup](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html). The [installation guide](installation.md) lists the driver and Compose requirements.

### Setup stops because a checkout has local changes

Setup needs to switch to the revision in `configs/release.lock.yaml`. To leave your work in place, point `--airstack-dir` at a clean AirStack checkout or use [local module directories](modules.md#development-checkouts).

### The launcher can’t find a scene manifest

For `--scene fire/suburban/level_1`, the default path is `data/disasterworld/scenes/fire/suburban/level_1/manifest.json`. If your data is elsewhere, set `dataset.root` to the directory containing `scenes/`. Relative paths start at the mission YAML’s directory.

For a [custom build](scene-builder.md#fly-in-your-scene), run `./dw dataset register` with the exported stage first, then use `--scene custom/NAME`.

### The download fails its checksum check

Check that the [archive URL and SHA-256 checksum](dataset.md#install-a-bundle) refer to the same version. The downloader discards the failed archive, so running the command again downloads a fresh copy.

## Scene generation

### The builder can’t find an index or Blender file

Point `--assets` at the [asset library](scene-builder.md#asset-library) directory containing `city/`, `suburban/` and `people/`. For example, if your index is `/data/assets/city/urban-sources.json`, use `--assets /data/assets`.

### The plan has no buildings

The builder only places parcels that fit entirely inside the scene. Increase `width` or `depth` in `configs/scene.json`, or change `layout`. Run `./dw scene build --plan-only` to check the new building count.

### The scene has fewer survivors than requested

Open the `.survivors.json` file and check `requested`, `count` and `shortfall`. The builder can run out of suitable locations in the damaged area. Try another `survivor_seed` or a larger area. A scene with `level: 0` has no damage.

### Textures are missing

The USD loads textures relative to the stage. When moving the scene, copy the folders beside the `.usdc` file, including `sky_textures/`, `survivor_textures/` and `vendor_textures/` when present. The editable Blender file may still need the original asset library.

### There aren’t enough takeoff positions

Count the entries in `spawn_points` in the `.spawns.json` file. Set `--robots` to that number or fewer. If the list is empty, try a larger layout with more open, level pavement.

## Mission execution

### The GPU runs out of memory

Check GPU memory with `nvidia-smi`. To reduce memory use, try `--robots 1` or reduce `simulation.fire.max_sites` in a fire scene. If you have a second GPU, [move inference to it](inference.md#choose-a-gpu).

### A robot can’t reach an inference server

Run `./dw config check --config configs/fire.yaml` with the path to your mission file. Check `inference.local_services` for the [servers](inference.md) that start locally. For a server running on the host, use an address reachable from the robot container. Inside the container, `localhost` points to the container itself.

If a [chat endpoint](configuration.md#connect-a-chat-endpoint) responds with an authentication or model error, check the API key environment variable and the model name.

### Takeoff fails or the clock stops

Open `container.log` in the run directory and look for PX4 preflight messages, missing odometry or a stalled simulation clock. For an error after takeoff, check the affected drone’s `reports/robot_N/policy.log` and `episode.json`.

### The Compose project is already running

If you started the previous run with `--keep-running`, stop it with `./dw down`. To run separate installations at the same time, give each one a distinct `runtime.project` and a nonoverlapping `runtime.network_subnet`.

### PPL is missing

Check `PPL_status` in `metrics.json`. PPL needs a [reference route](evaluation.md#reference-routes) for the survivors the team found, the number of drones and their starting positions. If the evaluator can’t find a match, it still returns Progress and TIP.
