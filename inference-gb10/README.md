# GB10 inference

One active OpenAI-compatible inference service for NVIDIA DGX Spark (ARM64/GB10). Keep the stack, private Traefik hostname and client alias stable when replacing the recipe. The current recipe is **Qwen4-35B-A3B NVFP4 on SGLang**, with its built-in NEXTN draft head, a 131,072-token context limit and one in-flight request. Do not run another large model server on the same Spark.

## Prepare and start

1. On the Spark, verify `nvidia-smi` works and Docker has NVIDIA GPU support. The external `stacksmith` network and the Stacksmith Traefik private entrypoint must already exist. Pull the pinned ARM64 image before stopping an existing service.
2. As the non-root host account that will own the mounts, create private checkpoint and cache directories and stage the pinned checkpoint using the Hugging Face CLI. Use the paths from [`.env.example`](.env.example) if their parents are writable by that account; otherwise choose writable absolute paths and use those same paths in the stack configuration.

   ```sh
   INFERENCE_MODEL_DIR=/srv/inference-gb10/models/qwen4-35b-a3b-nvfp4
   INFERENCE_CACHE_DIR=/srv/inference-gb10/cache/qwen4-35b-a3b-nvfp4
   mkdir -p -m 700 "$INFERENCE_MODEL_DIR" "$INFERENCE_CACHE_DIR" &&
   hf download RadixArk/Qwen4-35B-A3B-NVFP4 \
     --revision b5e5f103d0413640b83981af5b9cb932fd0e6d53 \
     --local-dir "$INFERENCE_MODEL_DIR"
   ```

   Budget roughly 47 GB for the checkpoint. It includes the tokenizer and model code loaded with `--trust-remote-code`; keep the pinned snapshot intact and read-only in the container. The service runs with Hugging Face offline mode enabled. Keep the writable cache on local storage and use a separate cache for a different recipe.
3. Set the values in [`.env.example`](.env.example) in Portainer, or in a private `.env` for direct Compose use. Use the existing service hostname, a strong backend Bearer token and the actual absolute model/cache paths. Set `INFERENCE_UID` and `INFERENCE_GID` to the mount owner's numeric `id -u` and `id -g`, not root. The cache and checkpoint must already exist on the Docker host. Never commit the token or the live env file.
4. From this directory run `docker compose config -q`, then `docker compose up -d` after stopping any incumbent on this GPU. First startup can take around ten minutes while weights load and FlashInfer tunes. Wait for healthy status; `curl -fsS https://inference.example.com/health` should then return HTTP 200. With the backend Bearer token, verify `/v1/models` lists `qwen4-35b-a3b-nvfp4` and that a real `/v1/chat/completions` request succeeds.

The image is pinned to the tested ARM64 digest because the model's Qwen4 kernels and parsers require a specialized SGLang build. Advance the image and checkpoint as a tested pair rather than tracking a moving tag.

## Migrate or roll back

- Before changing anything, record the incumbent's exact image, recipe/env settings, restart policy and existing proxy mapping in the operator's private records. Stop the incumbent and ensure it cannot restart unexpectedly via automatic redeploy or host reboot. Leave its container, weights and cache intact. Never run two live Traefik routers for the same inference hostname.
- The isolated model canary did not exercise the authenticated Compose launch. Before switching the proxy, verify authenticated generation with the configured numeric UID/GID and security settings. After the first successful start, recreate the service once with the same image, checkpoint and cache bind (direct Compose: `docker compose up -d --force-recreate inference`). Verify that FlashInfer and Triton wrote their caches to the host cache directory, that startup reuses them rather than rebuilding from scratch, and that authenticated generation still works.
- Point the proxy at `https://inference.example.com/v1` (substitute your actual stable hostname), with `openai/qwen4-35b-a3b-nvfp4` and the backend token. In LiteLLM, preserve the client-facing alias and update its deployment rather than creating a second `default` route. Match the deployed window and leave room for output; do not carry over model-specific request parameters without checking them. Verify authenticated client generation, streamed reasoning separation, a complete tool call/result round trip and vision before calling the switch complete.
- If integration fails, stop the new service before restarting the incumbent, restore the previous restart policy and proxy mapping, and verify real generation through the client alias. Do not delete the incumbent's configuration, weights or cache before the replacement and rollback are confirmed. Future recipe changes belong in this stack's Compose file, with the last known-good version retained in Git.

Upstream: [SGLang Qwen4 cookbook](https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B) · [Pinned NVFP4 checkpoint](https://huggingface.co/RadixArk/Qwen4-35B-A3B-NVFP4/tree/b5e5f103d0413640b83981af5b9cb932fd0e6d53).
