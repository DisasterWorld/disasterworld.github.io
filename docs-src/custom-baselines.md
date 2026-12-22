# Add a baseline

The [baseline template](https://github.com/DisasterWorld/DisasterWorld/tree/main/templates/baseline) gives you a ROS 2 node that reads odometry and sends a waypoint to MIGHTY once a second. The steps below register the example as `--baseline example`. To change where the drone flies, edit `select_goal()`.

## Register the AirStack module

After [setup](installation.md), run these commands from the DisasterWorld checkout. They copy the template and register it with the managed AirStack installation.

```bash
cp -R templates/baseline modules/asm_dw_example
(
  source .venv/bin/activate
  cd .runtime/AirStack
  ./airstack.sh module add ../../modules/asm_dw_example --no-hooks
)
```

The example uses the module name `asm_dw_example`, ROS package `dw_example` and executable `example`. Its node lives in `modules/asm_dw_example/ros_packages/dw_example/dw_example/example.py`.

## Read observations and publish goals

Look up `ROBOT_NAME` in the `robots` section of `/task/policy_task.json`. The drone's entry contains its spawn position, assigned boundary and altitude limits. The boundary is in world coordinates. To get a local goal, subtract the spawn's X and Y coordinates from the world goal's X and Y coordinates.

The example subscribes to `/robot_N/odometry_conversion/odometry`. Add subscriptions to the [camera or LiDAR topics](modules.md#aircraft-and-observations) you need. Return a local XYZ goal from `select_goal()`. The existing `tick()` method turns it into a one-waypoint `nav_msgs/msg/Path` and publishes it to `/robot_N/global_plan`.

## Report discoveries

The template creates a publisher at `self.reports`. When your detector estimates a survivor's position, publish a `disasterworld_msgs/msg/DetectionReport` on `/robot_N/disasterworld/reports`.

| Field | What to send |
| --- | --- |
| `header.stamp` | Simulation timestamp of the observation. |
| `header.frame_id` | `map`, `robot_N/map` or `world`. |
| `robot_name` | The value of `ROBOT_NAME`. |
| `report_id` | An ID for this report. Reuse it when retransmitting the same report. |
| `position` | Estimated XYZ position in the declared frame. |
| `confidence` | A finite confidence value from the detector. |

The task server adds the spawn offset to local coordinates. If your detector already outputs world coordinates, use `world`. Check `reports/robot_N/detections.jsonl` in the run directory for accepted reports and their [arrival times](evaluation.md#how-reports-are-matched).

## Connect the timed runner

1. Add `"example"` to `BASELINES` in [`src/disasterworld/config.py`](https://github.com/DisasterWorld/DisasterWorld/blob/main/src/disasterworld/config.py). In `inference_plan()`, select the services your policy needs. The default starts the local detector.
2. In [the task server](https://github.com/DisasterWorld/DisasterWorld/blob/main/modules/asm_disasterworld_ros/dw_runtime/dw_runtime/task_server.py), add this branch after the RAVEN case and before the fallback that launches `search_baselines`.

```python
elif request.baseline == "example":
    args = ["ros2", "run", "dw_example", "example",
            "--ros-args", "-p", "use_sim_time:=true"]
```

The task server starts the node on each drone and stops it at the mission deadline. Rebuild the workspace, check the launch configuration, then start a one-drone mission.

```bash
./dw build
./dw run --scene fire/suburban/level_1 --robots 1 --baseline example --dry-run
./dw run --scene fire/suburban/level_1 --robots 1 --baseline example
```

The unmodified example heads toward the center of its assigned area. It produces no detections until you connect your detector. If the node exits early, check `reports/robot_1/policy.log` in the run directory.
