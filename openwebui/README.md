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
memory to opted-in folders. The Linux amd64 overlay pins **Open WebUI v0.14.0**
and **Reverie v0.1.3** by digest. This pair passed
[fresh install, retained-state upgrade, and recovery qualification](https://github.com/memrok-com/reverie-openwebui/actions/runs/48259411158/attempts/1).
Use `docker-compose.reverie.yml`
as the **additional** Compose file after `docker-compose.yml`, not as another
stack. In Portainer, add `openwebui/docker-compose.reverie.yml` to that Git
stack's additional paths; keep the primary path, project, Traefik route and
chat volume.

- Set a dedicated `REVERIE_ADAPTER_TOKEN` in the stack environment, not in Git;
  both services receive it.
- Set `REVERIE_REFLECTION_URL` to the configured LiteLLM chat-completions URL
  (including `/v1/chat/completions`) and `REVERIE_REFLECTION_MODEL` to its model
  alias. Set `REVERIE_REFLECTION_API_KEY` privately if needed, and use
  `REVERIE_REFLECTION_REASONING_EFFORT=none` only if that route supports it.
  The sidecar has no published port, Traefik route, or provider credential.

Render and inspect the composed configuration privately before applying it; it
contains secrets. When using the CLI, pass `-f openwebui/docker-compose.yml`
then `-f openwebui/docker-compose.reverie.yml` to commands for this project. For a
fresh Reverie install, use the
[v0.1.3 installation guide](https://github.com/memrok-com/reverie-openwebui/blob/v0.1.3/docs/install.md)
to install the native Functions and preset on the qualified **v0.14.0** host;
do not downgrade to the guide's documented v0.13.4 baseline. Stacksmith's overlay
already adds the sidecar. Replacing images neither installs nor updates the
Functions or preset.

### Deploy and update the pair

The overlay ignores the old `REVERIE_IMAGE` and `STACKSMITH_OPEN_WEBUI_IMAGE`
overrides. Standalone Open WebUI still defaults to `latest` and accepts its own
override. Before first adopting the Git pins, compare them to **both** running
image digests on every overlay instance; matching tags or version labels do not
count. A baseline-recreation pass is sufficient compatibility evidence only
where both running digests already match the pins. If either differs, treat
adoption as a version change and apply the qualification and migration checks
below before merging on a deployment-tracked ref.

For a version change, dispatch the adapter repository's
[pair qualification](https://github.com/memrok-com/reverie-openwebui/tree/main/compatibility#qualify-an-update-for-a-git-managed-stack)
from `main` with `from_ui`, `from_adapter`, `to_ui` and `to_adapter`. If those
inputs are not available on `main`, the qualification workflow must land there
first; the legacy UI-only probe cannot qualify a deployment change. Link the
successful `main` run and attempt in the Stacksmith PR. Verify that both
`baseline` image references in `qualification.json` match the deployed pair
and both `candidate` references match the Compose pins, even if one digest is
unchanged. A fresh-install pass or identical-pair recreation is not evidence
for a version change. Check the installed native Functions and preset separately:
the v0.1.2 → v0.1.3 upgrade leaves them unchanged. Do not rerun the clean
installer for that upgrade. The guide's v0.1.1 → v0.1.2 Memorize replacement is
only for that earlier transition and does not cover older installs.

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
