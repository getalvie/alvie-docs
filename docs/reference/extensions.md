# Extensions

Ways to connect Alvie to other things without changing its code. For Python modules that add new features, see [Building your own modules](building-modules.md).

## Give Alvie's chat new tools (MCP client)

Alvie's chat can use tools from any [Model Context Protocol](https://modelcontextprotocol.io) server you run or trust: a file server, a search server, your own scripts.

1. `Settings -> Advanced -> Your MCP servers`: enter a name, the server URL, the transport (Streamable HTTP, or SSE for older servers) and an optional `Authorization` header (stored encrypted), then **Connect**.
2. **Test connection** shows the server name, number of tools and response time.
3. New tools start **off**. Switch on the ones you want (at most 30 at once).
4. Tools you have not marked **read-only** pause in chat with **Approve / Cancel** before they run, and show you the exact arguments.
5. **Refresh tools** adds new tools (off), removes ones the server dropped, and switches off and back to approval any tool whose description or parameters changed, so a server cannot change what a tool does behind an approval you gave.

Servers on your own machine can be reached at `localhost`, `127.0.0.1` or `host.docker.internal`. Cloud metadata addresses, Alvie's own API and Docker control ports are always refused.

If a server on your machine answers `HTTP 421`, it is checking the `Host` name against a list (the official MCP SDKs do this by default). Add `host.docker.internal` to its allowed hosts, because that is the name Alvie uses to reach it from Docker.

To run a `stdio` MCP server (the `npx` kind), put it in its own container with an HTTP bridge so it never shares Alvie's environment:

```bash
docker run --rm -p 8000:8000 node:22-alpine \
  npx -y supergateway --stdio "npx -y @modelcontextprotocol/server-everything" \
  --outputTransport streamableHttp --port 8000
```

Then add `http://host.docker.internal:8000/mcp`.

## Use Alvie from other AI apps

Alvie is also an MCP server at `https://<your host>/mcp`. `Settings -> Advanced -> Let other apps in` creates an access token (shown once, stored only as a hash; rotate or revoke it at any time). Clients send it as `Authorization: Bearer mcp_...`; it works on `/mcp` only.

Tools available: `get_companion_status`, `list_modules`, `list_tasks`, `add_task`, `complete_task`, `search_notes`, `create_note`, `save_bookmark`, `list_price_watches`, plus any tools from your custom modules.

| Client | Configuration |
|---|---|
| Claude Code | `claude mcp add --transport http alvie https://<host>/mcp --header "Authorization: Bearer mcp_..."` |
| Cursor (`.cursor/mcp.json`) | `{"mcpServers": {"alvie": {"url": "https://<host>/mcp", "headers": {"Authorization": "Bearer mcp_..."}}}}` |
| Claude Desktop | Through the `mcp-remote` bridge: `{"mcpServers": {"alvie": {"command": "npx", "args": ["-y", "mcp-remote", "https://<host>/mcp", "--header", "Authorization:${MCP_AUTH}"], "env": {"MCP_AUTH": "Bearer mcp_..."}}}}` |

An app with your token can read your notes and tasks, add new ones and complete tasks. Treat the token like a password.

Home Assistant `2026.12.2` includes a built-in `mcp` integration (`mcp_client`): at the wire protocol level it works with Alvie's `/mcp` Streamable HTTP endpoint when given a bearer token (listing all tools and running `get_companion_status`), though Home Assistant's manual UI setup only accepts unauthenticated or OAuth 2.0 MCP servers and stops on a static bearer token (`missing_credentials`).

## Webhooks into Alvie

Every webhook lives under `https://<your host>/api/proxy/webhooks/` and needs a secret, sent as `X-Webhook-Secret: <secret>` or `Authorization: Bearer <secret>`. Without a configured secret, a webhook refuses everything.

| Path | Secret key | What it does |
|---|---|---|
| `biometrics` | `biometrics_webhook_secret` | Health data in Alvie's own format ([Health data guide](../connect/health-data.md)) |
| `health-connect`, `apple-health` | `biometrics_webhook_secret` | Health data from Android and iPhone forwarding apps |
| `briefing/trigger` | `briefing_webhook_secret` | Generate (and deliver) a briefing now: `{"window": "morning", "source": "ha_wake", "deliver": true, "force": false}` |
| `reminders` | `reminders_webhook_secret` | Add or update tasks: `{"items": [{"id": "1", "title": "Buy milk", "notes": "", "completed": false, "dueDate": "2026-12-01"}]}` |
| `paperless` | `paperless_webhook_secret` | Index a document: `{"id": 42, "title": "Invoice", "content": "..."}` |
| `telegram` | `telegram_webhook_secret` (or the header Telegram sends) | For Telegram webhook mode. Alvie also polls Telegram, so this is optional |
| `whatsapp-cloud` | `whatsapp_app_secret` (Meta's signature) | WhatsApp Cloud API messages |
| `inbound` | `inbound_webhook_secret` | A test hook: replies with the keys it received |

`inbound_webhook_secret` is a shared fallback: an endpoint without its own secret accepts it. Give each endpoint its own secret so one leaked secret only opens one door.

If Alvie is behind Cloudflare Access, add a bypass policy for `/api/proxy/webhooks/*` so services can reach these paths; each webhook still checks its own secret.

## Webhooks out of Alvie

Set `outbound_webhook_url` and choose **Outbound webhook** as a briefing channel. Each briefing is posted as JSON:

```json
{
  "event": "briefing",
  "window": "morning",
  "localDate": "2026-12-01",
  "triggerSource": "scheduled",
  "summary": "Your day...",
  "plainSpeech": "Your day..."
}
```

Alerts go to the same address when it is one of your briefing channels: a heads-up before an event, a research report that is ready, a provider problem. They are posted as:

```json
{
  "event": "alert",
  "title": "Research ready: raised beds",
  "message": "The report is in Notes, under Research."
}
```

The address can be on your home network (n8n, Node-RED or a Home Assistant webhook on `192.168.x.x`). Alvie's own containers and cloud metadata addresses are refused. Use it to send briefings to another app, a smart speaker or anything with an HTTP endpoint.

## Home Assistant

- **Read sensors** into named slots (rooms, presence, wearables): `Settings -> Connections -> Home Assistant`.
- **Speak the briefing** through a media player, or trigger it on wake with the `briefing/trigger` webhook.
- **Weather** from your Home Assistant weather entity.

Full guide: [Home Assistant](../connect/home-assistant.md).

## Messaging bridges

- **Telegram:** create a bot, add `telegram_bot_token` and your `telegram_chat_id`. Alvie polls Telegram, so no open ports are needed.
- **WhatsApp Cloud API:** the official route; add the Cloud API token, phone number ID, verify token and app secret.
- **WhatsApp bridge** (`--profile whatsapp`, experimental): pairs with a WhatsApp account through a linked device. Use a dedicated number, set `WHATSAPP_ALLOWED_NUMBERS`, and set the same `WHATSAPP_BRIDGE_TOKEN` in `.env` and in Settings; the pairing steps are in [Telegram and WhatsApp](../connect/messaging.md).

Only allowed chats and numbers can talk to Alvie; everything else is ignored. Setup, security and buttons: [Telegram and WhatsApp](../connect/messaging.md).

## Custom themes

Put CSS variable overrides in `data/config/themes/custom-themes.css`. It loads last, so it wins, and needs no rebuild:

```css
[data-theme="dusk-observatory"] {
  --theme-accent: #7dd3fc;
}
```

The variables are listed at the top of `apps/web/app/globals.css`.

## Calendar filters

Visual rules in `Settings -> Connections -> Calendars` cover most needs. For anything else, a Python `filter_event` function: see [Building your own modules](building-modules.md#9-a-calendar-filter-the-simplest-hook).

## Your own AI endpoint

`openai_base_url` accepts any OpenAI-compatible server elsewhere (OpenRouter, vLLM on another machine, a corporate gateway), billed like OpenAI. A model server on your own computer goes in **Other local AI app address** (`local_ai_url`) instead, so Alvie treats it as local: LM Studio, llama.cpp's server, Docker Model Runner and others ([Running AI on your own computer](ai-and-spending.md#running-ai-on-your-own-computer)). Ollama has its own key, `ollama_base_url`. Pick a model per provider from its own list in `Settings -> AI -> Models`.
