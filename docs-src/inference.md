# Inference servers

An inference server loads a model once and handles requests from the whole fleet. For example, four drones can send camera frames to the same detector. Each drone gets back the boxes and masks for its own frame.

## Run the built-in servers

`./dw run` starts the servers your policy needs and waits for them to respond before launching the mission. To check which services the default mission uses, run the following command.

```bash
./dw config check
```

Look under `inference.local_services`. The default mission lists just `dw-detector`. To check a [mission file](configuration.md#save-a-mission-configuration) of your own, add `--config` and the path to the file.

## Call a server from a robot

The `urls` section lists all configured addresses, including services that are idle. From a robot container, send an HTTP POST request to the endpoint for your task.

- **Object detection** — Send a camera frame to `http://dw-detector:8200/detect`. YOLO-World finds objects and MobileSAM produces their masks.
- **Image scoring** — Send images and a text prompt to `http://dw-blip:8100/score`. BLIP-2 returns a match score for each image.
- **Chat** — Send a prompt and images to `http://dw-vlm:8000/v1/chat/completions`. The local server runs Qwen2.5-VL.

To check whether a server is ready, send `GET /health` to its host and port. For example, the detector’s health check is `http://dw-detector:8200/health`.

## Choose a GPU

By default, Isaac Sim and the local servers share GPU 0. On a machine with two GPUs, add these settings to your mission YAML to run inference on GPU 1.

```yaml
simulation:
  gpu: 0
inference:
  gpu: 1
```

The first run downloads the model weights. Later runs reuse the files in `.cache/models/`.

## Connect your own model

You can run any model behind an API that your [policy](custom-baselines.md) knows how to call. For example, a terrain classifier might take a patch of the elevation map and return a terrain label.

1. Start your model server on the host or another machine. Use an address the robot containers can reach.
2. In your ROS 2 node, read the observations the model needs and send them in the format its API expects.
3. Read the response in your policy. For the terrain classifier, that might mean using the returned label to choose the next waypoint.

To share the model, point each drone’s client at the same server. If you already have a compatible chat service, you can [set its address in the mission file](configuration.md#connect-a-chat-endpoint) without changing the client.
