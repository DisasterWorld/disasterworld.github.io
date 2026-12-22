# AirStack integration

[Setup](installation.md) installs the AirStack and Pegasus revisions in [the release lock](https://github.com/DisasterWorld/DisasterWorld/blob/main/configs/release.lock.yaml). It registers modules in `modules.repos` and uses the AirStack module CLI to generate the ROS 2 and simulator overlays. The Blender builder runs separately and hands off a static scene through the [dataset manifest](dataset.md#bundle-format).

## Components

| Component | Responsibility |
| --- | --- |
| `asm_disasterworld_sim` | Load the local USD stage and aircraft in Isaac Sim, configure sensors and attach runtime fire effects. |
| `asm_disasterworld_ros` | Run search policies, coordinate the `SurvivorSearch` action and record reports and trajectories. |
| `asm_mighty` | Plan and follow motion goals within the configured navigation limits. |
| `asm_offboard` | Serve the local detector, BLIP and the optional local VLM. |
| `asm_rayfronts` | Supply the semantic mapping service for RAVEN. |

The CoNavGPT and RAVEN policies adapt [Co-NavGPT2](https://github.com/ybgdgh/Co-NavGPT2) and [RAVEN](https://github.com/castacks/RAVEN). See the [source notices](https://github.com/DisasterWorld/DisasterWorld/blob/main/NOTICE.md) for attribution and the [RayFronts repository](https://github.com/RayFronts/RayFronts) for mapper details.

## Aircraft and observations

Each simulated aircraft uses PX4, MAVROS, ROS 2, MIGHTY and LiDAR mapping. A single 480 × 300 RGB camera provides color, metric planar depth and camera calibration. The Ouster LiDAR supplies range data independently of the camera.

AirStack retains the `sensors/front_stereo` topic namespace for compatibility. The standard policies use the left camera topics. RAVEN uses the right camera topics for RayFronts. Each aircraft publishes one camera view. Sensor delivery in wall time depends on simulator speed and system load.

## Task interface

Each drone has its own ROS domain. The runtime bridges selected observation and planning topics into the team domain for cooperative policies. The controller waits for odometry, arms each drone, takes off and starts the search on a common simulation clock.

Policies receive public boundaries, spawn coordinates and observations. They publish paths on `/robot_N/global_plan` and detections on `/robot_N/disasterworld/reports`. The dataset and evaluator annotations stay outside the policy containers. The [baseline guide](custom-baselines.md) describes how to add a policy.

## Development checkouts

Use `./dw setup --airstack-dir /path/to/AirStack` to select an existing clean checkout at the pinned revision. To develop local modules, use `--module-dir` with the parent directory of the module folders. Setup checks for `module.yaml` and records local checkouts in the version information.

For upstream packaging and module conventions, see the [AirStack documentation](https://docs.theairlab.org/).
