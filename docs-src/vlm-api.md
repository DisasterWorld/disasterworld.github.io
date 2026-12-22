# Configure the vision-language model

CoNavGPT uses a local vision-language model (VLM) by default. You can connect it to an existing vision API while keeping the detector on the local machine.

## Local inference

Leave `inference.vlm_url` set to `null`. DisasterWorld starts the pinned `Qwen/Qwen2.5-VL-3B-Instruct` model on `inference.gpu`. The local service needs no API key.

## Use an existing endpoint

Create `configs/my-vlm.yaml` in the DisasterWorld checkout. Replace the example URL and model name with the ones provided by your service.

```yaml
inference:
  vlm_url: https://provider.example/v1
  vlm_model: provider/vision-model
  vlm_api_key_env: DW_VLM_API_KEY
```

Supply the API **base address**. The client appends `/chat/completions`. A remote service receives the images and prompts submitted by the planner. Use the local model for experiments that must keep observations on the host.

For an authenticated service, read the key into the environment without writing it into the configuration or shell history. In Bash, run the following from the repository root.

```bash
read -rs -p 'VLM API key ' DW_VLM_API_KEY
export DW_VLM_API_KEY
./dw run --config configs/my-vlm.yaml --robots 4 --baseline conavgpt
unset DW_VLM_API_KEY
```

For an unauthenticated service, run just the `./dw run` command. You can change the key's environment variable name with `vlm_api_key_env`. The run configuration records the endpoint and model name. Include those details when comparing results.

## Endpoint requirements

The endpoint must support the OpenAI-compatible Chat Completions request format, `image_url` content with base64 images and JSON-object responses through `response_format: {"type": "json_object"}`. The client accepts model aliases and does not require a `/models` catalog.

Use an address reachable from the robot containers. For a VLM on the host, the container's loopback address points to the wrong machine. See [troubleshooting](troubleshooting.md#mission-execution).
