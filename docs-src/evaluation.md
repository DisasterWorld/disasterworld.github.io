# Evaluate saved episodes

Run the evaluator on a completed [benchmark episode](configuration.md). This example uses a two-meter matching radius for the `results/fire-frontier` run. Choose a radius for your experiment in advance and use it consistently across policies.

```bash
./dw evaluate --run results/fire-frontier --matching-radius 2.0
```

The evaluator writes `metrics.json` in the run directory and prints the same results. It needs a complete episode from every drone and at least one ground-truth survivor. Keep the dataset accessible at the path recorded in `evaluation.json`.

## How reports are matched

The evaluator processes reports in order of arrival at the task server. Time is measured in simulation seconds from the common mission start, so processing and communication delay count. The observation timestamp is stored separately.

Each report can identify one survivor. The nearest survivor in 3D world coordinates receives credit if the distance is within the matching radius. Repeated reports of the same survivor receive no additional credit. Reports outside the mission budget receive no credit.

## Interpret the metrics

| Field | Meaning |
| --- | --- |
| `found`, `survivors` | Distinct discoveries and the total number of ground-truth survivors. |
| `Progress` | Fraction of all survivors found by the deadline. |
| `TIP` | Time-integrated progress, which rewards earlier discoveries. |
| `team_path_length_m` | Sum of the distances traveled by all drones during the mission. |
| `PPL` | Progress weighted by path length when a matching reference route is available. |
| `first_report_times` | First credited report time for each discovered survivor. |

For a mission lasting `T` seconds with `N` survivors, a first discovery at time `t` contributes `(1 − t/T) / N` to TIP. For example, finding one of two survivors halfway through the mission and missing the other gives **Progress = 0.5** and **TIP = 0.25**.

## Reference routes

PPL uses the minimum collision-free route length for the exact discovery subset, robot count and mission-start positions after takeoff. The evaluator multiplies Progress by the reference length divided by the larger of the reference and actual team path lengths.

Without a matching validated route, `PPL` is `null` and `PPL_status` explains why. A run with no discoveries receives zero PPL. Progress and TIP remain available in both cases.

To supply a reference route in the ground-truth file, include an entry in `reference_routes` with `survivor_ids`, `distance_m`, `validated_collision_free: true`, `robot_count` and `start_positions` in robot order. Validate the minimum route against the damaged geometry before including it.

For comparisons, record the scene and survivor variant, mission budget, fleet size, policy, simulator settings and matching radius. Report generated tasks separately from the fixed benchmark.
