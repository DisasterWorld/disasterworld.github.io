# DisasterWorld

DisasterWorld is a benchmark for survivor search in the immediate aftermath of a disaster. Run a search policy in Isaac Sim with AirStack, or use Blender to build a new environment and export it to OpenUSD.

```{container} workflows
- [Run a benchmark](configuration.md)

  Select a scene, survivor layout, search policy and fleet size. Inspect the search areas before launching, then score the team's reports.

- [Build a scene](scene-builder.md)

  Choose a disaster, terrain and damage level. Place survivors, inspect the editable Blender scene and run the exported USD with a planner.
```

## Get started

Follow the [installation guide](installation.md) for the runtime, the builder or both. The two workflows use separate inputs.

| Workflow | Configuration | Data |
| --- | --- | --- |
| Benchmark | `configs/default.yaml` | [Scene bundle](dataset.md) under `data/disasterworld/` |
| Scene builder | `configs/scene.json` | [Asset library](scene-builder.md#asset-library) under `data/assets/` |

The benchmark spans **120 tasks** across 24 damaged environments. Each environment has five survivor layouts. To compare policies, hold the environment, survivor layout, fleet size and mission budget fixed. Use [additional survivor placements](survivors.md) or a new build for separate experiments.

## Extend the benchmark

- [Add a ROS 2 search policy](custom-baselines.md) using the example AirStack module.
- [Connect a vision-language model](vlm-api.md) to the cooperative planner.
- [Evaluate saved episodes](evaluation.md) with the same matching rule for every policy.

[Source code](https://github.com/DisasterWorld/DisasterWorld) · [Paper](https://arxiv.org/abs/2612.06219) · [Project video](https://disasterworld.github.io/video/)

```{toctree}
:hidden:
:caption: Getting started
:maxdepth: 1

installation
```

```{toctree}
:hidden:
:caption: Benchmark
:maxdepth: 1

configuration
dataset
evaluation
```

```{toctree}
:hidden:
:caption: Scene generation
:maxdepth: 1

scene-builder
survivors
```

```{toctree}
:hidden:
:caption: Integration and reference
:maxdepth: 1

custom-baselines
modules
vlm-api
troubleshooting
```
