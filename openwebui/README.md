# Open WebUI Stack

Open WebUI is a self-hosted chat interface that works with OpenAI-compatible APIs. In this Stacksmith setup, Open WebUI should usually talk to the shared LiteLLM proxy instead of directly to each model provider.

Official docs:

- [Open WebUI home](https://docs.openwebui.com/)
- [Quick start with Docker](https://docs.openwebui.com/getting-started/quick-start/)
- [Starting with OpenAI-compatible APIs](https://docs.openwebui.com/getting-started/quick-start/starting-with-openai)
- [Environment variable reference](https://docs.openwebui.com/reference/env-configuration/)

## What this stack assumes

- Open WebUI runs in Docker on the `stacksmith` network.
- LiteLLM exposes an OpenAI-compatible API through a Traefik-routed hostname such as `https://llm.example.com/v1`.
- LM Studio, vLLM, hosted APIs, and other model endpoints are configured in LiteLLM.

This keeps Open WebUI provider-neutral: add or change model backends in LiteLLM, not in every UI client.

## Quick start

1. Deploy LiteLLM first if you want the shared proxy pattern.

2. Copy the Open WebUI environment file:

```bash
cp openwebui/.env.example openwebui/.env
```

3. Edit `openwebui/.env`:

```bash
OPEN_WEBUI_HOSTNAME=ai.yourdomain.com
OPENAI_API_BASE_URL=https://llm.yourdomain.com/v1
OPENAI_API_KEY=sk-you...
```

4. Start Open WebUI:

```bash
docker compose --env-file openwebui/.env -f openwebui/docker-compose.yml up -d
```

5. Open the UI through Traefik:

```text
https://ai.yourdomain.com
```

## Optional: Reverie

[Reverie for Open WebUI](https://github.com/memrok-com/reverie-openwebui) adds
memory to opted-in folders. The Linux amd64 overlay pins stock Open WebUI
**0.13.4** and Reverie **v0.1.2** in Git. Use `docker-compose.reverie.yml` as the **additional**
Compose file after `docker-compose.yml`, not as another stack. For Portainer,
add `openwebui/docker-compose.reverie.yml` to that Git stack's additional paths;
keep the existing primary path, project, Traefik route and chat volume.

- Set a dedicated `REVERIE_ADAPTER_TOKEN` in the stack environment, not in Git;
  both services receive it.
- Set `REVERIE_REFLECTION_URL` to the configured LiteLLM chat-completions URL
  (including `/v1/chat/completions`) and `REVERIE_REFLECTION_MODEL` to its model
  alias. Set `REVERIE_REFLECTION_API_KEY` privately if needed, and use
  `REVERIE_REFLECTION_REASONING_EFFORT=none` only if that route supports it.
  The sidecar has no published port, Traefik route, or provider credential.

Render and inspect the composed configuration privately before applying it; it
contains secrets. When using the CLI, pass `-f openwebui/docker-compose.yml`
then `-f openwebui/docker-compose.reverie.yml` to commands for this project. Follow the
adapter's [v0.1.2 installation guide](https://github.com/memrok-com/reverie-openwebui/blob/v0.1.2/docs/install.md)
for the native Functions and preset. Replacing images neither installs nor updates them.

### Deploy and update the pair

The overlay ignores the old `REVERIE_IMAGE` and `STACKSMITH_OPEN_WEBUI_IMAGE`
overrides. Standalone Open WebUI still defaults to `latest` and accepts its own
override. Before first adopting the Git pins, compare them to **both** running
digests on every overlay instance. If they differ, treat adoption as an upgrade
or downgrade, not a settings cleanup; do not merge on a deployment-tracked ref
until those instances are ready.

For subsequent releases, run the adapter repository's
[pair qualification](https://github.com/memrok-com/reverie-openwebui/tree/main/compatibility)
and link the successful `main` run and attempt in one Stacksmith PR changing the
pair (one digest may stay unchanged). Review the exact starting and target digests
and resolve any separate native Function/preset migration before approval. An
installer-only check or a fresh-install pass alone is not upgrade evidence.

Merging to a ref watched by Portainer may deploy immediately. Confirm that Git
polling tracks this Compose file pair, retain the previous image digests, and have
a recoverable checkpoint of **both** data volumes before merging a version change.
After reconciliation, verify both running digests, ordinary chat, and Memorize and
recall in an enabled folder. Revert the pair together if recovery is needed. A Git
revert restores image references, not persisted Functions or migrated databases;
restore the affected data from the pre-upgrade checkpoint when required.

To disable, first follow the adapter's native Function/preset disable steps and
verify an ordinary chat. Set `STACKSMITH_OPEN_WEBUI_IMAGE` to the running UI
digest **before** removing the additional Compose file and adapter environment
entries, so standalone Open WebUI does not fall back to `latest`. Reconcile
the removed `reverie` service in the same project and verify that both
`stacksmith_open_webui_data` and the project's `reverie-data` volume remain.
Never remove volumes to turn Reverie off. This is not a restore procedure.

## Notes

- Open WebUI listens on container port `8080`; Traefik routes to that hard-coded internal port via the Compose label.
- This stack does not publish a host port. Access is expected through Traefik.
- If you skip LiteLLM, `OPENAI_API_BASE_URL` can still point directly at any OpenAI-compatible endpoint reachable from the Open WebUI container.
- If LiteLLM and Open WebUI are deployed from separate Compose invocations, they do not need to share a Docker network as long as Open WebUI can reach the configured LiteLLM hostname.

## Validation pattern

Before blaming the UI, validate LiteLLM from the Open WebUI host:

```bash
curl -fsS https://llm.yourdomain.com/health/liveliness
curl -fsS -H "Authorization: Bearer *** key>" https://llm.yourdomain.com/v1/models
```

If those work from the host, use the same base URL in `OPENAI_API_BASE_URL`.
