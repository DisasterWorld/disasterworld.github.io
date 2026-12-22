# Evaluate saved episodes

Pass the directory from [your run](configuration.md) to `dw evaluate`. This command counts a detection when it lands within two meters of a survivor.

```bash
./dw evaluate --run results/fire-frontier --matching-radius 2.0
```

The command prints the scores and saves them to `results/fire-frontier/metrics.json`. You can change the radius and rerun the command without starting the simulator. Each run of the evaluator replaces `metrics.json`.

If you get an incomplete episode error, check `reports/robot_N/episode.json` for each drone. All drones need a status of `complete`. The evaluator also needs the ground-truth file listed in `evaluation.json` and at least one survivor in that file.

## How reports are matched

The evaluator reads each drone's `detections.jsonl` and sorts the reports by the time they reached the task server. For each report, it finds the nearest survivor in 3D world coordinates. If that survivor is within the matching radius, the team's first report earns credit. Later reports for the same person count as duplicates, even if another survivor is also within range.

Report times are measured in simulated seconds from the start of the search. If a drone observes someone at 10 seconds and the report reaches the server at 12 seconds, the discovery time is 12 seconds.

## Interpret the metrics

| Field | What it tells you |
| --- | --- |
| `found`, `survivors` | How many people the team found and how many were in the scene. |
| `Progress` | Fraction of survivors found by the deadline. |
| `TIP` | Time-integrated progress. Earlier discoveries contribute more to the score. |
| `first_report_times` | When the team first found each survivor, keyed by survivor ID. |
| `uncredited_reports` | Number of saved reports that were duplicates, fell outside the time budget or missed the matching radius. |
| `team_path_length_m` | Total distance flown by all drones during the search, in meters. |
| `PPL`, `PPL_status` | Progress weighted by path length and an explanation of how the score was determined. |

For example, suppose a 600-second mission has two survivors. The team finds one at 300 seconds and misses the other. **Progress is 0.5** because the team found half the survivors. **TIP is 0.25** because the team had that much progress for half the mission. In general, each discovery at time `t` contributes `(1 − t/T) / N` to TIP, where `T` is the mission duration and `N` is the total number of survivors.

## Reference routes

If `PPL` is `null`, check `PPL_status`. The evaluator looks for a collision-free reference route that visits exactly the survivors the team found. The drone count and each drone's position at the start of the search, after takeoff, must also match.

For a matching route, the evaluator multiplies Progress by `reference distance / max(reference distance, team distance)`. With no discoveries, PPL is zero.

To add a route to a scene, include its `survivor_ids`, minimum `distance_m`, `robot_count` and `start_positions` in a `reference_routes` entry in the ground-truth file. List starting positions in robot order. The evaluator uses entries marked `validated_collision_free: true`.
