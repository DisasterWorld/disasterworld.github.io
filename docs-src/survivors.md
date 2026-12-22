# Resample survivors

Use `survivors generate` to create another search task on a fixed benchmark environment that includes **people-free geometry and verified placement candidates**. The command samples eligible locations and poses without rebuilding roads, buildings or debris. To create positions from new geometry, use the [scene builder](scene-builder.md).

## Generate a task

This example selects five locations on a suburban fire map. Use a new directory under `dataset.root` for each generated task.

```bash
./dw survivors generate --scene fire/suburban/level_1 \
  --seed 7 --count 5 --output data/disasterworld/generated/fire-task-7
```

Sampling is deterministic for a fixed input bundle and seed. Each location can have several poses and can be selected only once. The requested count must be positive. The sampler reads each benchmark scene’s placement bank directly. It respects pose and location conflicts, so the number of compatible survivors can be lower than the number of candidate poses. If the requested set cannot be placed, reduce the count or try a different seed.

The generator writes `scene.usda`, `ground_truth.json` and `generated_task.json`. The USD references the original geometry and selected assets, so keep the dataset directory structure intact.

## Run the task

Supply the same source scene and a task path **relative to the dataset root**.

```bash
./dw run --scene fire/suburban/level_1 \
  --generated-task generated/fire-task-7/generated_task.json \
  --robots 4 --baseline frontier
```

The runtime checks the scene identifier and the geometry checksum. It records the task as synthetic for evaluation. The five fixed benchmark variants stay unchanged.

## Supply your own candidates

For an independently prepared bundle, you can supply a candidate list instead of a benchmark placement bank. A compatible [scene manifest](dataset.md#bundle-format) includes `geometry_file` and `placement_candidates_file`. The candidate file contains `geometry_sha256`, the lowercase SHA-256 digest of the people-free root layer, and a `candidates` array. A single entry looks like this.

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

Use a unique identifier per location. Give each posed asset a valid default prim and an origin compatible with the candidate's translation. Verify the full body at the proposed position and yaw, and check that different locations can coexist without overlap. Mark a candidate and pose verified only after those checks.

The sampler trusts the recorded collision checks. Freeze referenced geometry and assets alongside the root layer because its checksum covers only that file.
