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
and **Reverie adapter v0.2.0** (engine v0.4.0) by digest. This pair passed
[fresh install, migration from adapter v0.1.3, and recovery](https://github.com/memrok-com/reverie-openwebui/actions/runs/49482642118/attempts/1).
**Already running Reverie?** [Upgrade the five Functions too](#upgrade-from-adapter-v013).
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
[v0.2.0 installation guide](https://github.com/memrok-com/reverie-openwebui/blob/v0.2.0/docs/install.md)
to install the native Functions and preset on the qualified **v0.14.0** host;
do not downgrade to the guide's documented v0.13.4 baseline. Stacksmith's overlay
already adds the sidecar. Replacing images neither installs nor updates the
Functions or preset.

### Upgrade from adapter v0.1.3

1. **Before merging**, check for local Function edits. Replacement removes them,
   including any custom toolbar icons and labels. Restrict player access at the
   route or network so the block survives a Portainer redeploy on the next poll.
   Drain saves and stop both services without removing the containers. Keep the
   old image pins and take an encrypted checkpoint of both volumes, any external
   UI database and Open WebUI's session-signing secret. With this stack's defaults,
   the UI generates `/app/backend/.webui_secret_key` **outside** the data volume;
   capture it before removing or recreating the UI container.
2. Keep the same UI digest. Follow the [v0.2.0 upgrade steps](https://github.com/memrok-com/reverie-openwebui/blob/v0.2.0/docs/install.md#upgrade-to-adapter-v020)
   with access restricted: replace all five Function sources in place, not via
   the clean installer. Preserve the preset, grants, action bindings and flags.
   Even inspection upgrades an opened database to schema 4. To roll back, stop
   both services and restore the old pins **and both stores** together.
3. Check a saved cutoff without resaving, then test Memorize and recall in a new
   private folder and ordinary chat outside it before reopening access.
   [Review existing folders before the first save](https://github.com/memrok-com/reverie-openwebui/blob/v0.2.0/docs/install.md#before-the-first-save-in-an-existing-folder):
   earlier scenes may be sent to the provider again, incur charges and change later memories.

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
for a version change. For the v0.1.3 → v0.2.0 transition above, set `migration`
to `function-migration-0.1.3-to-0.2.0` and require that exact `kind` plus
`recovery: pass` in the receipt. The default image-only check deliberately
rejects changed Functions. Check the installed Functions and preset separately.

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
