# Installation

Install the AirStack runtime to fly missions, the Blender scene builder to create environments, or both. You can preview a scene layout with Python alone.

## Prerequisites

Install Git and Python 3.10 or later with `venv` or `uv`. The first time you run `./dw`, it creates a virtual environment in `.venv/` and installs the Python dependencies.

| Task | Additional requirements |
| --- | --- |
| Fly in Isaac Sim | Linux x86-64, Docker Engine, Docker Compose 2.30 or later, an [NVIDIA GPU and driver supported by Isaac Sim](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/requirements.html) and the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html) |
| Build a scene in Docker | Docker Engine. The image includes Blender. |
| Build a scene with [native Blender](scene-builder.md#native-blender) | Blender 4.5 LTS and Python 3.11 or later |

## Install both tools

```bash
git clone https://github.com/DisasterWorld/DisasterWorld.git disasterworld && cd disasterworld && ./dw setup --with-builder
```

Setup downloads the versions in [`configs/release.lock.yaml`](https://github.com/DisasterWorld/DisasterWorld/blob/main/configs/release.lock.yaml) into `.runtime/`, registers the [AirStack modules](modules.md) and builds the simulation images and ROS 2 Jazzy workspace. The `--with-builder` flag also builds the Blender image.

At the optional AirLab sign-in prompt, press Enter to skip it. To skip the prompt entirely, add `--public-only` to the setup command.

## Install one tool

Clone the repository and open its directory.

```bash
git clone https://github.com/DisasterWorld/DisasterWorld.git disasterworld
cd disasterworld
```

- **AirStack runtime** — Run `./dw setup`. To register the modules now and build the images later, run `./dw setup --skip-build` followed by `./dw build` when you’re ready.
- **Scene builder** — Run `./dw scene image` to build the Docker image now, or let `./dw scene build` create it on first use.

## Add your data

| Task | What to unpack | Default location |
| --- | --- | --- |
| Run a benchmark | [Scene bundle](dataset.md#install-a-bundle) | `data/disasterworld/scenes/` holds the maps. |
| Build a new scene | [Asset library](scene-builder.md#asset-library) | `data/assets/` holds the building and survivor assets. |

You can [register your own scene](scene-builder.md#fly-in-your-scene) and fly in it without downloading the benchmark maps.

## Check your installation

Run the examples from the repository root after installing the data for that task.

### Preview a mission

```bash
./dw run --scene fire/suburban/level_1 --robots 4 --baseline frontier --dry-run
```

The launcher checks the scene and container configuration, then prints the path to `assignments.svg`. Open it to see the four starting positions and search areas. Remove `--dry-run` to [launch the mission](configuration.md).

### Preview a scene

```bash
./dw scene build --plan-only --output results/preview
```

Open the `.plan.json` file in `results/preview/` to see the layout. This step uses the planning data from the asset library. The [full build](scene-builder.md#preview-and-export) loads the Blender files as well.
