# ACE Music v1 Flash on DGX Spark

Run [ACE Music](https://acemusic.ai) on demand. Start the stack, open your HTTPS bookmark over Tailscale, then stop the stack when finished.

**No application login.** Anyone who can reach the Spark's Tailscale HTTPS port can use the API and access the library. Restrict that port to trusted clients before deployment. Do not expose it publicly.

**Upgrading from the SSH setup?** Stop the old stack and close the tunnel. If `ace.sock` remains in `ACE_DATA_DIR`, confirm it is an unused Unix socket before removing it. Configure the hostname and access below, then redeploy (not just restart). The existing image, paths and library carry over.

## Prepare the Spark once

Use Linux ARM64 with a CUDA 13-compatible NVIDIA driver, NVIDIA Container Toolkit, Docker with BuildKit, Compose 2.30+ and the Hugging Face `hf` CLI. Use a non-root account with Docker access.

Run [Stacksmith Traefik](../traefik/) on the same host. Point a DNS name such as `music.example.com` at the Spark's Tailscale IPv4 address. Set `ACE_HOSTNAME` to that name without a scheme, port or path. The `websecure-tailscale` entrypoint and `stacksmith` certificate resolver handle HTTPS.

ACE uses its own internal Docker network with no published ports. Traefik reaches ACE directly from the host. Local users, host processes and host-network containers can use the same path to bypass Traefik's browser checks. Run ACE only on a trusted host and keep other containers off the ACE network.

Run from `ace-music-gb10/` on the target Docker host. This is a local build rather than `latest`: the [v0.1.2 CLI](https://github.com/ACE-Music/ACE-Music-V1-Flash/tree/v0.1.2) needs an ARM64 build with matching Python workers. The image uses the upstream lockfiles and contains no model weights.

```sh
docker build --platform linux/arm64 -t stacksmith_ace_music_gb10:0.1.2-1 - < Dockerfile
cp -n .env.example .env
id -u
id -g
```

Set `ACE_HOSTNAME`, `ACE_UID` and `ACE_GID` in `.env` using the name and IDs above. Have an administrator create three separate directories owned by that account (mode `0700`). Adjust the paths in `.env` and the examples below together. Use a local filesystem that supports executable compiler caches.

Read the [model license](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash/blob/24af681c6be59f85cca8213a898de2e0b854ea04/LICENSE) before downloading. As the directory owner, fetch just the INT4 language model and audio components (about 8.6 GB):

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

Wait for `healthy`. First startup can take several minutes while kernels compile. Traefik may return 404 until `/api/info` reports `ready` through the container's forwarder. If warm-up fails, check the model directories, permissions and free memory before restarting.

Type `https://music.example.com` (using your hostname) in a modern browser or use a bookmark. Under **Compose**, enter a description, select **Audio** or **Score + audio**, then **Generate**.

Traefik checks `Sec-Fetch-Site` to accept direct navigation and same-origin requests. Links from other sites and clients missing this header can return 404. This protects against unwanted browser requests, not untrusted devices: non-browser clients can set the header themselves.

## Stop and retain your work

Run `docker compose stop` on the Spark to free memory. Closing the browser leaves ACE running. Use `docker compose start` for the next session. `docker compose down` removes the container but keeps the bind mounts.

- `ACE_DATA_DIR`: private library, songs and service state. Back this up while stopped.
- `ACE_CACHE_DIR`: disposable compilation caches. Clear only when stopped.
- `ACE_MODELS_DIR`: separately downloaded weights. Keep the matching revision for rollback.

For Portainer, use the same prebuilt local tag, `ace-music-gb10/docker-compose.yml` and the template variables on a standalone Docker endpoint. Keep image pulls off for the local tag. Use **Start** and **Stop** on the stack, not just the container.

Choose an update policy that fits your sessions. In [Portainer CE 2.45.5](https://github.com/portainer/portainer/blob/2.45.5/api/stacks/deployments/deploy.go#L38-L60), Git polling skips stacks marked inactive, but a stack webhook can start a stopped stack and expose ACE without a login. Git updates can also recreate a running container despite `restart: "no"`.

Before upgrading, save the current image ID, tag, configuration and a recoverable data backup. Build updates under a new tag. To roll back, stop the stack, restore the matching configuration, image, weights and data if needed, then recreate the container.
