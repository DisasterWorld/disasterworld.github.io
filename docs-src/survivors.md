# Resample survivors

Use `./dw survivors generate` to move survivors around a benchmark scene while keeping the buildings, roads and debris fixed. For a scene you built yourself, change `survivor_seed` in the [scene configuration](scene-builder.md) and rebuild it.

## Generate a task

This example places five survivors in a suburban fire scene.

```bash
./dw survivors generate --scene fire/suburban/level_1 \
  --seed 7 --count 5 --output data/disasterworld/generated/fire-task-7
```

The command reads the scene's placement bank, a set of locations and poses checked against that scene's geometry. The same seed and count give you the same placements. Change `--seed` to draw a new set and give it a fresh output directory under `dataset.root`.

Some poses share a location or would overlap if used together. If you see `Only … compatible placements`, try a lower `--count` or another seed. The command saves a task only when it can place everyone you requested.

## Run the task

Use the same `--scene` as before. Pass the path to `generated_task.json` **relative to the dataset root**. With the default configuration, that means dropping the `data/disasterworld/` prefix from the path.

```bash
./dw run --scene fire/suburban/level_1 \
  --generated-task generated/fire-task-7/generated_task.json \
  --robots 4 --baseline frontier
```

The output directory from the generation step contains three files.

| File | Contents |
| --- | --- |
| `generated_task.json` | Source scene, geometry checksum, seed and paths to the other two files. |
| `scene.usda` | USD layer that combines the existing geometry with the selected survivors. Its references depend on the original dataset files. |
| `ground_truth.json` | Survivor IDs and world positions used by the [evaluator](evaluation.md). |

The runtime checks that the scene and geometry match the generated task. To return to one of the five fixed layouts, omit `--generated-task` and select `--survivor-variant 1` through `5`.

## Supply your own candidates

If you are assembling a [scene bundle](dataset.md#bundle-format), you can provide a list of locations and posed USD assets. In the scene manifest, point `geometry_file` to the USD layer without people and `placement_candidates_file` to a JSON file with two fields.

- `geometry_sha256` is the lowercase SHA-256 checksum of the root geometry file.
- `candidates` is a list of locations. Each location has a unique ID, an XYZ position in meters and one or more poses.

Here is one entry in `candidates`.

```json
{
  "id": "candidate_01",
  "position": [10, 20, 0.5],
  "verified_static_collision": true,
  "poses": [{
    "asset_file": "survivor_assets/lying.usda",
    "pose_label": "lying",
    "yaw_degrees": 45,
    "verified_static_collision": true
  }]
}
```

The sampler picks each location at most once and selects one pose there. It resolves `asset_file` relative to the scene directory, places the asset's default prim at `position` and rotates it around Z. Check that the body fits at that position and yaw and that nearby locations can be occupied together. The sampler reads the collision flags on the location and pose without running another collision test.
