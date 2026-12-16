# Hindsight memory banks

Enable one Open WebUI MCP connector per chat to save facts with `retain` and retrieve them with `recall`. MCP is stateless. PostgreSQL keeps each bank across chats and restarts. There is no automatic chat ingestion or administrative MCP tool.

The connector URL selects the bank. Open WebUI folders, chats and users do not map to banks automatically. Moving a chat does not move its memories. **The shared tenant key can read and write every routed bank.** Bank names provide no per-user isolation.

## Standalone setup

1. Use the existing external `stacksmith` network and Stacksmith Traefik. Give Hindsight a dedicated private DNS name that Open WebUI can reach over trusted HTTPS on the tailnet.
2. From the repository root, run `cp hindsight/.env.example hindsight/.env`. Protect the file and fill every blank. Run `openssl rand -hex 32` twice, once for the database password and once for the tenant bearer key. Compose checks presence only. Keep the two values independent and use hex so the password is safe in the database URL.
3. Supply a separate local LLM key, model name and OpenAI-compatible base URL ending in `/v1` reachable from the API container. The model must support structured output. The `openai` provider selects the protocol. Embeddings and reranking run locally by default.
4. Validate and start just this bundle.

```sh
docker compose --env-file hindsight/.env -f hindsight/docker-compose.yml config --quiet
docker compose --env-file hindsight/.env -f hindsight/docker-compose.yml up -d
```

## Connect and verify

Use `https://<HINDSIGHT_HOSTNAME>/mcp/folder-<slug>/`. Replace `<slug>` with a stable name, for example `north-iris`. Use lowercase ASCII letters and digits, with single hyphens between words. Keep the trailing slash. The existing `/mcp/personal/` route still works, but you can skip it entirely.

If upgrading from the personal-only route, update the Hindsight stack once. After that, add a connector for each new bank without changing Traefik or redeploying. Hindsight creates the bank on first use.

1. In Open WebUI go to **Settings > Integrations > Tools > Connectors** as an admin. Choose **+ > MCP Streamable HTTP** for each example below. Replace `hindsight.example.com` manually with your configured hostname. Use distinct connector IDs, select Bearer authentication and enter the value of `HINDSIGHT_API_TENANT_API_KEY` for both. Restrict each connector to your account before enabling it and leave it off by default. No plugin or Open WebUI stack change is needed.

   | Connector ID | MCP URL | Fictional test fact |
   | --- | --- | --- |
   | `north-iris` | `https://hindsight.example.com/mcp/folder-north-iris/` | The mascot is a heron. |
   | `north-ash` | `https://hindsight.example.com/mcp/folder-north-ash/` | The mascot is an otter. |

2. Before storing data, try MCP initialization without a bearer and with an incorrect bearer over HTTPS and from a trusted peer at `http://hindsight:8888/mcp/folder-north-iris/` on `stacksmith`. Expect 401 or 403 and stop if either succeeds. With the valid key over HTTPS, verify both connectors expose only `retain` and `recall`. Check that Traefik rejects `/`, `/mcp/`, `/mcp/personal`, `/mcp/other/`, `/mcp/folder-/`, `/mcp/folder-A/`, `/mcp/folder-a--b/`, `/mcp/folder-a/b/` and `/mcp/folder-a`.
3. Start a separate chat for each bank with a tool-capable model. Under **Tools**, enable only that bank’s connector and ask it to retain its test fact. An `accepted` response only queues the write. After processing, open a fresh chat per connector and ask it to recall the mascot without giving the answer. Check the tool results for heron in Iris and otter in Ash. Verify a chat with both connectors off makes no Hindsight call. Repeat recall after restarting the stack.

## Trust and data lifecycle

Neither service publishes ports and there is no dashboard. PostgreSQL stays on the internal network. Shared-network peers can bypass Traefik and contact the API directly, so keep tenant authentication enabled and trust only selected clients. Treat the key as API access beyond the routed paths. A model can invoke enabled tools, including in response to untrusted content. Retained content can reach the configured LLM and recalled facts can reach the chat model. Disabling a connector or deleting a chat does not delete memories, and deleting memories does not erase existing chats or backups.

Before updates, record running versions and image digests, take a protected PostgreSQL backup (for example `pg_dump -Fc` of database `hindsight`) and verify restoration with pgvector. The API follows `latest`. PostgreSQL stays on `pg17` for data-directory compatibility. Plan major upgrades separately. Rolling back an image cannot undo migrations. Restore a compatible backup if needed.

To retire, remove all Hindsight connectors, revoke access and stop the stack with Compose `down`. The named volume `stacksmith_hindsight_data` survives. Remove it only after deciding whether to preserve a backup. Retire dedicated LLM credentials and expire any backups according to your retention needs.

See Hindsight [installation](https://hindsight.ai/oss/developer/installation), [configuration](https://hindsight.ai/oss/developer/configuration), [MCP server](https://hindsight.ai/oss/developer/mcp-server) and [Open WebUI MCP](https://docs.openwebui.com/features/tools/mcp/).
