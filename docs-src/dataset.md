# Scene bundles

Use `--scene DISASTER/LOCALITY/level_N` to select a map and `--survivor-variant` to choose where the survivors appear. For example, this launches four drones in an urban area after a major earthquake, using the second survivor layout.

```bash
./dw run --scene earthquake/urban/level_3 --survivor-variant 2 \
  --robots 4 --baseline frontier
```

Each of the 24 maps covers 1 km × 1 km and comes with five survivor layouts, for a total of 120 tasks.

| Setting | Options |
| --- | --- |
| Disaster | `earthquake`, `fire`, `hurricane`, `tornado` |
| Locality | `urban`, `suburban` |
| Damage level | `level_1` (light), `level_2` (moderate), `level_3` (major) |
| Survivor layout | `1` through `5` |

If you [registered a scene](scene-builder.md#fly-in-your-scene) as `suburban-fire`, load it with `--scene custom/suburban-fire`.

## Install a bundle

Unpack the archive into `data/disasterworld/`. The first suburban fire scene’s manifest will be at `data/disasterworld/scenes/fire/suburban/level_1/manifest.json`. If you unpack it elsewhere, set `dataset.root` in your [mission file](configuration.md#save-a-mission-configuration) to the directory that contains `scenes/`.

To download and unpack a hosted bundle, set `DW_DATASET_URL` to the archive’s HTTPS address and `DW_DATASET_SHA256` to its 64-character lowercase SHA-256 checksum. Run the downloader from the repository root.

```bash
./dw dataset download --url "$DW_DATASET_URL" --sha256 "$DW_DATASET_SHA256"
```

You can also set `dataset.download_url` and `dataset.sha256` in `configs/default.yaml`. Both `./dw setup` and `./dw dataset download` read those settings.

The downloader checks the archive before extracting it. If the transfer stops, rerun the command to resume it. If the destination already contains other scenes, choose an empty directory for `dataset.root`.

## Bundle format

The downloader accepts tar archives with a top-level `scenes/` directory and regular files and directories only. Each map has a `scenes/DISASTER/LOCALITY/level_N/manifest.json` file. Here’s an example with one survivor layout.

```json
{
  "schema_version": 1,
  "units": "meters",
  "world_frame": "world",
  "whole_map": [[-500,-500],[500,-500],[500,500],[-500,500]],
  "affected_area": [[-80,-60],[80,-60],[80,60],[-80,60]],
  "spawn_points": [[0,0,1],[3,0,1],[6,0,1],[9,0,1]],
  "variants": {
    "1": {
      "stage_file": "v1.usda",
      "ground_truth_file": "v1.json"
    }
  },
  "geometry_file": "geometry.usdc",
  "placement_candidates_file": "candidates.json"
}
```

File paths are relative to the manifest. The USD stage loads its layers and textures from the local bundle, so you can run it without a Nucleus server.

| Field | What it contains |
| --- | --- |
| `whole_map`, `affected_area` | Convex polygons in world XY coordinates, in meters. The search area must fit inside `whole_map`. |
| `spawn_points` | World XYZ positions in drone order. The launcher checks that starts are inside the map and at least one meter apart horizontally. It doesn’t check for obstacles above them. |
| `stage_file` | The OpenUSD scene for this layout, in meters with Z up and `/World` as its root. |
| `ground_truth_file` | The [evaluator](evaluation.md) reads `world_frame: world` and a `survivors` array with a unique `id` and an XYZ `position` for each person. |
| `geometry_file`, `placement_candidates_file` | Optional scene geometry without people and a list of possible placements for [resampling survivors](survivors.md). |
