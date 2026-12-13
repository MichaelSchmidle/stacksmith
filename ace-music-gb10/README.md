# ACE Music v1 Flash on DGX Spark

Run [ACE Music](https://acemusic.ai) for one music session at a time. The UI has **no login**. ACE runs without a container network or published ports. A private Unix socket connects its loopback listener to your SSH client. Do not add a Traefik route.

## Prepare the Spark once

Use Linux ARM64 with a CUDA 13-compatible NVIDIA driver, NVIDIA Container Toolkit, Docker with BuildKit, Compose 2.30+ and the Hugging Face `hf` CLI. Use a non-root account with Docker access. OpenSSH must allow forwarding to remote Unix sockets.

Run from `ace-music-gb10/` on the target Docker host. This is a local build rather than `latest`: the [v0.1.2 CLI](https://github.com/ACE-Music/ACE-Music-V1-Flash/tree/v0.1.2) needs an ARM64 build with matching Python workers. The image uses the upstream lockfiles and contains no model weights.

```sh
docker build --platform linux/arm64 -t stacksmith_ace_music_gb10:0.1.2-1 - < Dockerfile
cp -n .env.example .env
id -u
id -g
```

Set `ACE_UID` and `ACE_GID` in `.env` to those numbers. Have an administrator create three separate directories owned by that account (mode `0700`). Adjust the paths in `.env` and the examples below together. Use a local filesystem that supports Unix sockets and executable compiler caches.

Read the [model license](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash/blob/24af681c6be59f85cca8213a898de2e0b854ea04/LICENSE) before downloading. As the SSH account, fetch just the INT4 language model and audio components (about 8.6 GB):

```sh
hf download ACE-Music/ACE-Music-V1-Flash \
  --revision 24af681c6be59f85cca8213a898de2e0b854ea04 \
  --local-dir /srv/ace-music-gb10/models \
  --include 'LICENSE' --include 'config.json' --include 'lm-int4/*' \
  --include 'dit/*' --include 'decoder/*'
docker compose config -q
```

The models mount read-only. The explicit `lm-int4` target and low-memory settings avoid relying on automatic VRAM detection on the GB10. The service cannot download missing files at runtime.

## Start a session

Check `free -h` and `vmstat 1` first. The GPU shares system memory. The 26 GiB container limit and disabled container swap **do not** guarantee enough CUDA memory or protect other workloads. Avoid simultaneous heavy inference. Stop ACE if available memory falls below 12 GiB or swap-out begins; the stack does not monitor host pressure for you.

```sh
docker compose up -d
docker compose ps
docker compose logs --tail 30 ace-music
```

Wait for `healthy` before generating. First startup can take several minutes while kernels compile. A visible UI alone does not mean the models loaded: the health check requires `/api/info` to report `ready`. If warm-up fails, check the three model subdirectories, their permissions and free memory before restarting.

**Before opening the tunnel**, use a trusted workstation and close unrelated sites in all browsers and profiles. Local processes can reach the forwarded port. Depending on browser protections, a web page could start a generation, change settings or stop ACE without being able to read the response. Close the tunnel before resuming other browsing.

On your workstation, replace the SSH destination and keep this command running:

```sh
ssh -NT -o ExitOnForwardFailure=yes -L 127.0.0.1:23765:/srv/ace-music-gb10/data/ace.sock user@spark.example.com
```

Open <http://127.0.0.1:23765>, enter a description under **Compose**, select **Audio** or **Score + audio**, then **Generate**.

## Stop and retain your work

Close the tunnel with Ctrl+C, then run `docker compose stop` on the Spark to free memory. Closing SSH alone leaves ACE running. Use `docker compose start` for the next session. `docker compose down` removes the container but keeps the bind mounts.

- `ACE_DATA_DIR`: private library, songs and service state. Back this up while stopped, excluding `ace.sock`.
- `ACE_CACHE_DIR`: disposable compilation caches. Clear only when stopped.
- `ACE_MODELS_DIR`: separately downloaded weights. Keep the matching revision for rollback.

For Portainer, use the same prebuilt local tag, `ace-music-gb10/docker-compose.yml` and the template variables on a standalone Docker endpoint. Disable automatic updates and image pulls: deploying or reconciling the stack can start it despite `restart: "no"`. Use either Portainer or Compose, not both.

Before upgrading, save the current image ID, tag, configuration and a recoverable data backup. Build updates under a new tag. To roll back, stop the stack, restore the matching configuration, image, weights and data if needed, then recreate the container.
