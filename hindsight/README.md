# Hindsight personal memory

Turn on the native Open WebUI MCP connector in individual chats to let the model save facts with `retain` and retrieve them with `recall`. The MCP transport is stateless. PostgreSQL keeps one shared `personal` bank across chats and restarts. Anyone with connector access can read and write the same memories. There is no per-user isolation, automatic chat ingestion or administrative MCP tool.

The connector selects the bank by URL, not by chat or folder. Moving a chat does not move its memories. Separate banks can use the same Hindsight instance, but need their own allowed paths and connector configuration. Bank names are not access controls.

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

1. In Open WebUI go to **Settings > Integrations**. In the admin **Tools > Connectors** section choose **+ > MCP Streamable HTTP**. Use `https://<HINDSIGHT_HOSTNAME>/mcp/personal/` including the trailing slash. Select Bearer authentication and enter `HINDSIGHT_API_TENANT_API_KEY`'s value. Restrict access to your account alone before enabling it. Leave it off by default. No plugin or Open WebUI stack change is needed.
2. Before storing data, try MCP initialization with no bearer and then an incorrect bearer. Expect 401 or 403 both through HTTPS and directly from a trusted peer on `stacksmith` at `http://hindsight:8888/mcp/personal/`. Stop if either succeeds. With the valid key over HTTPS, verify that only `retain` and `recall` appear. Check that Traefik rejects `/`, `/mcp/`, `/mcp/personal` and `/mcp/other/`.
3. In a new chat A, choose a tool-capable model, enable Hindsight under chat **Tools** and ask it to retain a unique harmless test fact. An `accepted` response only queues the write. After processing, open a fresh chat B, enable Hindsight and ask it to recall the fact without supplying the answer. Check the tool result. In a separate chat C leave Hindsight off and verify there is no Hindsight call. Repeat recall in another enabled chat after restarting the stack.

## Trust and data lifecycle

Only the exact bank path is routed. Neither service publishes ports and there is no dashboard. PostgreSQL stays on the internal network. Shared-network peers can bypass Traefik and contact the API directly, so keep tenant authentication enabled and trust only selected clients. Treat the key as API access beyond the routed path. A model can invoke enabled tools, including in response to untrusted content. Retained content can reach the configured LLM and recalled facts can reach the chat model. Deleting a chat does not delete memories, and deleting memories does not erase existing chats or backups.

Before updates, record running versions and image digests, take a protected PostgreSQL backup (for example `pg_dump -Fc` of database `hindsight`) and verify restoration with pgvector. The API follows `latest`. PostgreSQL stays on `pg17` for data-directory compatibility. Plan major upgrades separately. Rolling back an image cannot undo migrations. Restore a compatible backup if needed.

To retire, remove the connector, revoke access and stop the stack with Compose `down`. The named volume `stacksmith_hindsight_data` survives. Remove it only after deciding whether to preserve a backup. Retire dedicated LLM credentials and expire any backups according to your retention needs.

See Hindsight [installation](https://hindsight.ai/oss/developer/installation), [configuration](https://hindsight.ai/oss/developer/configuration), [MCP server](https://hindsight.ai/oss/developer/mcp-server) and [Open WebUI MCP](https://docs.openwebui.com/features/tools/mcp/).
