# DisasterWorld

**DisasterWorld v1.1 · Public release coming soon.** The [paper](https://arxiv.org/abs/2612.06219) reports results from **v1.0**, which remains private.

Run a team of drones in Isaac Sim or build a disaster scene in Blender. The [installation guide](installation.md) covers both tools, and you can install either one on its own.

```{container} workflows
- [Run a benchmark](configuration.md)

  Pick a scene, a search policy and the number of drones. Preview each drone’s search area, launch the mission and score the run.

- [Build a scene](scene-builder.md)

  Set the disaster, terrain, damage level and survivor count in a JSON file. Open the result in Blender or fly in the exported OpenUSD scene.
```

## Find the files you need

- **Missions** use [`configs/default.yaml`](configuration.md#save-a-mission-configuration) and load the [scene bundle](dataset.md) from `data/disasterworld/`.
- **The scene builder** reads [`configs/scene.json`](scene-builder.md#choose-the-environment) and loads the [asset library](scene-builder.md#asset-library) from `data/assets/`.

## More guides

- [Score a run](evaluation.md) and read the metrics in `metrics.json`.
- [Change survivor locations](survivors.md) without rebuilding the scene.
- [Add a search policy](custom-baselines.md) with the ROS 2 example.
- [Share an inference server](inference.md) across drones or connect your own model.
- [Find camera topics and other AirStack interfaces](modules.md).
- [Troubleshoot setup, scene generation and flight](troubleshooting.md).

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
inference
troubleshooting
```
