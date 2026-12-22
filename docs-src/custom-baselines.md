# Add a baseline

Start with the [ROS 2 baseline template](https://github.com/DisasterWorld/DisasterWorld/tree/main/templates/baseline). Its example node reads public task bounds and odometry and sends a waypoint to MIGHTY. Replace that goal selection with your search policy and connect a perception system to produce detections.

## Register the AirStack module

1. Copy `templates/baseline/` to a new module directory. Rename the module and ROS package, then update their manifests, dependencies and entry points.
2. From the managed AirStack checkout, register the module using `./airstack.sh module add /absolute/path/to/module --no-hooks`.
3. Implement your policy in the new package. Declare additional dependencies in the module manifest or its container layer.
4. Run `./dw build` from the DisasterWorld checkout to rebuild the workspace.

## Read observations and publish goals

The environment variable `ROBOT_NAME` identifies the current drone. Use its entry in `/task/policy_task.json` to read the assigned boundary and spawn in world coordinates. The example translates world XY coordinates into the local map by subtracting the spawn offset.

Subscribe to `/robot_N/odometry_conversion/odometry` and the [sensor topics](modules.md#aircraft-and-observations) that your policy needs. Publish a nonempty `nav_msgs/Path` on `/robot_N/global_plan` for MIGHTY. Keep the trajectory within the assigned region and altitude limits.

## Report discoveries

Publish `disasterworld_msgs/msg/DetectionReport` on `/robot_N/disasterworld/reports` when perception produces a survivor location.

| Field | Value |
| --- | --- |
| `header.stamp` | Simulation timestamp of the source observation |
| `header.frame_id` | `map`, `robot_N/map` or `world` |
| `robot_name` | Name of the reporting robot |
| `report_id` | Stable identifier used to ignore duplicate reports |
| `position` | Estimated 3D survivor location in the declared frame |
| `confidence` | Finite confidence value from the detector |

The task server adds the spawn offset to local map coordinates and passes world coordinates through unchanged. It records reception time for [scoring](evaluation.md) and retains the original observation timestamp.

## Connect the timed runner

Register the policy name in `BASELINES` and its inference requirements in `inference_plan` in [`src/disasterworld/config.py`](https://github.com/DisasterWorld/DisasterWorld/blob/main/src/disasterworld/config.py). Add the launch command to [the task server](https://github.com/DisasterWorld/DisasterWorld/blob/main/modules/asm_disasterworld_ros/dw_runtime/dw_runtime/task_server.py). Preserve the shared start, deadline and report recording. Check the new baseline with `./dw run --dry-run` and a mission configuration that selects it.

A different aircraft or robot can use the same USD stage, public bounds and report format with its own simulation and controller adapter.
