# Installation

The `dw` launcher manages the AirStack runtime and the Blender builder independently. Use the combined setup to generate scenes and fly missions on the same machine.

## Prerequisites

- **Both workflows** use Git and Python 3.10 or later with `venv` or `uv`. The launcher creates a virtual environment on first use.
- **Benchmark** runs on Linux x86-64 with Docker Engine, Docker Compose 2.30 or later, a compatible NVIDIA GPU and driver, and the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html). Check [Isaac Sim hardware requirements](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/requirements.html), `nvidia-smi` and Docker GPU access before installation.
- **Scene builder** uses Docker with Blender in a separate image. A [native installation](scene-builder.md#native-blender) can use Blender 4.5 LTS and Python 3.11 or later. Creating a scene does not require Isaac Sim, ROS or a running mission.

Allow space for container images, downloaded models, the data you use and the generated scenes. The first build needs internet access. A single GPU can run both simulation and inference if it has enough memory for the chosen policy and fleet.

## Install both workflows

```bash
git clone https://github.com/DisasterWorld/DisasterWorld.git disasterworld && cd disasterworld && ./dw setup --with-builder
```

Setup checks the host, installs the versions listed in `configs/release.lock.yaml` under `.runtime/`, registers the AirStack modules and builds the simulation images and ROS 2 Jazzy workspace. The `--with-builder` flag also builds the Blender image. No manual edits to AirStack are required.

You can skip optional AirLab sign-in at the prompt or pass `--public-only`. Keep the managed checkouts clean so setup can select the pinned revisions.

## Install one workflow

From the root of a DisasterWorld checkout, use either command independently.

| Command | Installs |
| --- | --- |
| `./dw setup` | AirStack, Isaac Sim integration, MIGHTY and search policies |
| `./dw scene image` | Blender and its scene generation dependencies |

To inspect module registration before building the runtime, run `./dw setup --skip-build`, then `./dw build` when ready. The builder also creates its image automatically on the first full build.

## Add your data

**For benchmark runs**, install the [scene bundle](dataset.md) under `data/disasterworld/`. For example, the first suburban fire scene should have a manifest at `data/disasterworld/scenes/fire/suburban/level_1/manifest.json`. If you have a bundle URL and checksum, the [download command](dataset.md#install-a-bundle) handles verification and extraction.

**For new scenes**, unpack the [asset library](scene-builder.md#asset-library) into `data/assets/`. The library contains reusable components. You can build a custom environment without installing the benchmark scene bundle.

## Check your installation

With the corresponding data installed, try one of these checks from the repository root.

```bash
./dw run --scene fire/suburban/level_1 --robots 4 --baseline frontier --dry-run
```

This validates the [mission configuration](configuration.md) and writes a launch plan and assignment preview without starting containers.

```bash
./dw scene build --plan-only --output results/preview
```

This writes a [scene plan](scene-builder.md) without starting Blender. A successful plan verifies the layout inputs. Assembly also requires the Blender packs and any survivor assets used by the scene.
