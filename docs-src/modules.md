# AirStack integration

`./dw setup` installs AirStack and Pegasus at the revisions in [`configs/release.lock.yaml`](https://github.com/DisasterWorld/DisasterWorld/blob/main/configs/release.lock.yaml). It registers the modules in AirStack’s `modules.repos` and runs the AirStack module CLI to configure the simulator and ROS 2 workspace.

## Components

| Module | What it does |
| --- | --- |
| `asm_disasterworld_sim` | Loads the USD scene and drones in Isaac Sim, configures sensors and adds fire effects. |
| `asm_disasterworld_ros` | Runs the search policies, handles the `SurvivorSearch` action and records detections and trajectories. |
| `asm_mighty` | Builds the map from LiDAR scans and plans motion to each goal. |
| `asm_offboard` | Runs the [inference servers](inference.md) shared by the drones. |
| `asm_rayfronts` | Builds a semantic map for each drone running RAVEN. |

## Aircraft and observations

Each drone runs PX4, MAVROS, ROS 2 and MIGHTY. Isaac Sim provides one 480 × 300 camera view with RGB and metric depth, plus an Ouster LiDAR point cloud.

Use these topics to read observations from the first drone in its ROS domain. For another drone, replace `robot_1` with its name.

| Observation | ROS 2 topic |
| --- | --- |
| Color image | `/robot_1/sensors/front_stereo/left/image_rect` |
| Planar depth in meters | `/robot_1/sensors/front_stereo/left/depth_ground_truth` |
| Camera calibration | `/robot_1/sensors/front_stereo/left/camera_info` |
| LiDAR point cloud | `/robot_1/sensors/ouster/point_cloud` |
| Odometry | `/robot_1/odometry_conversion/odometry` |

The camera topics retain AirStack’s `front_stereo` name. RAVEN uses `right` in place of `left` for RayFronts. Each drone publishes just one view.

## Task interface

The [mission launcher](configuration.md) assigns each drone its own ROS domain and forwards selected topics to domain 0 for team planning. After takeoff, the controller starts all drones on a common simulation clock.

Read each drone’s spawn position and search boundary from `/task/policy_task.json` in the robot container. Publish a path to `/robot_N/global_plan` and detections to `/robot_N/disasterworld/reports`. The [baseline guide](custom-baselines.md) shows the message fields and how to register a policy.

## Development checkouts

To use an existing AirStack checkout and local modules, give `setup` their paths.

```bash
./dw setup --airstack-dir /path/to/AirStack --module-dir /path/to/modules
```

Both flags are optional. Setup checks out the AirStack revision in the release file. If switching revisions would affect tracked changes, setup stops. Under `--module-dir`, it looks for directories such as `asm_mighty/` with a `module.yaml` file. It downloads the pinned version of any missing module.

See the [AirStack documentation](https://docs.theairlab.org/) for module packaging and the [source notices](https://github.com/DisasterWorld/DisasterWorld/blob/main/NOTICE.md) for the upstream implementations.
