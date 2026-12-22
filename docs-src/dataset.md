# Scene bundles

The benchmark pairs each damaged environment with five survivor layouts. The four disaster types, two localities and three damage levels give 24 environments and **120 search tasks**. Each benchmark environment covers 1 km × 1 km.

| Selector | Values |
| --- | --- |
| Disaster | `earthquake`, `fire`, `hurricane`, `tornado` |
| Locality | `urban`, `suburban` |
| Damage level | `level_1` (light), `level_2` (moderate), `level_3` (major) |
| Survivor variant | `1` through `5` |

For example, this command selects a major urban earthquake and the second survivor layout.

```bash
./dw run --scene earthquake/urban/level_3 --survivor-variant 2 \
  --robots 4 --baseline frontier
```

[Custom environments](scene-builder.md) use the separate `custom/NAME` namespace. Keep their results separate from benchmark comparisons.

## Install a bundle

Unpack the scene bundle so that `scenes/` sits directly under `dataset.root`. The default is `data/disasterworld/` in the repository. Preserve relative paths when moving a bundle. The benchmark uses local USD references and does not need a Nucleus server.

For a hosted archive, set `DW_DATASET_URL` to the archive's HTTPS URL and `DW_DATASET_SHA256` to its 64-character lowercase SHA-256 checksum. Supply both to the downloader.

```bash
./dw dataset download --url "$DW_DATASET_URL" --sha256 "$DW_DATASET_SHA256"
```

Alternatively set `dataset.download_url` and `dataset.sha256` in your mission YAML, then use `./dw dataset download --config configs/default.yaml` for the default file. Setup also downloads the archive when those fields are configured.

The downloader verifies the digest before extraction and refuses to replace a nonempty dataset directory. Rerun the same command to resume an interrupted transfer. Install the benchmark archive before registering custom scenes in the same root, or use separate roots.

## Bundle format

The archive must contain `scenes/` at its root. Include regular files and directories only. Each benchmark environment has one manifest at `scenes/DISASTER/LOCALITY/level_N/manifest.json`. The following abbreviated example shows a single variant.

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
      "stage_file": "variants/1/scene.usda",
      "ground_truth_file": "variants/1/ground_truth.json"
    }
  },
  "geometry_file": "geometry/scene.usda",
  "placement_candidates_file": "placement_candidates.json"
}
```

Paths in this manifest are relative to the directory containing it. Each variant pairs an OpenUSD stage with its own ground truth. The optional `geometry_file` and `placement_candidates_file` support [survivor resampling](survivors.md).

- **Geometry.** Use meters, Z-up, a `/World` root and portable references. Include every referenced layer and texture. Test the stage in Isaac Sim after moving it to its destination.
- **Search areas.** Supply convex XY polygons in world coordinates. The selected search region must fit inside `whole_map`.
- **Spawns.** Supply ordered world XYZ positions. Check ground height, aircraft clearance and takeoff paths. The runtime checks finite coordinates, map containment and at least one meter of horizontal separation. These checks alone cannot establish collision safety.
- **Ground truth.** Set `world_frame` to `world` and include a `survivors` array. Each entry needs a unique `id` and an XYZ `position`. Keep this file out of policy inputs. See [evaluation](evaluation.md) for reference routes.
