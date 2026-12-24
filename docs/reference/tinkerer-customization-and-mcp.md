# Customisation, MCP and add-ons

## 1. Rebranding the whole app

Edit `brand.config.json` (in the download) (`name`, `slug`, `envPrefix`, `haAccessLabel`, `tagline`, `defaultWebPort`, `defaultApiPort`) and run:

```bash
npm run sync:brand
```

The Next.js build and FastAPI startup automatically pick up the updated name, manifest, storage keys, and Home Assistant label prefix.

## 2. Your own CSS themes (no rebuild)

Drop any CSS variable overrides into `./data/config/themes/custom-themes.css` (gitignored). It is loaded last in `<head>` via `/api/custom-theme`:

```css
[data-theme="obsidian-moss"] {
  --theme-accent: #7dd3fc;
  --theme-base: #05080d;
}
```

## 3. Your own Python modules and calendar filters

Set `ALLOW_CUSTOM_MODULES=true` in `.env` and place `.py` files inside `./data/custom_modules/`. The full guide, with a tested example module, is [Building your own modules](building-modules.md).
- Define `register_module(registry)` to add a module to Settings with its own API routes and MCP tools.
- Place `filter_event(event_dict)` inside `./data/custom_modules/calendar_filters.py` to transform or hide calendar events programmatically.

## 4. Your own MCP servers (`Settings -> Advanced -> Features and add-ons`)

- Add external MCP servers over **Streamable HTTP** (current) or **SSE** (older servers), with an optional `Authorization` header stored encrypted. Every URL is SSRF-checked; `localhost`, `127.0.0.1` and `host.docker.internal` are allowed for servers you run yourself.
- The client performs the full MCP handshake (initialise, session header, initialised notification) and understands both JSON and event-stream responses, so stateful servers work.
- Newly discovered tools start **off** (at most 30 active). Tools you have not marked **read-only** pause in chat for an explicit **Approve / Cancel**.
- **Test connection** shows the server name, tool count and response time. **Refresh tools** picks up new tools (off by default) and removes tools the server no longer offers. Unchanged tools keep your on/off and read-only choices; a tool whose description or parameters changed is switched off and needs approval again.
- **For `stdio` / `npx` MCP servers**: run them in their own container with `supergateway` so third-party packages never share the API's environment or secrets:

```bash
docker run --rm -p 8000:8000 node:22-alpine \
  npx -y supergateway --stdio "npx -y @modelcontextprotocol/server-everything" \
  --outputTransport streamableHttp --port 8000
```

Then add `http://host.docker.internal:8000/mcp` in Settings.

### Inbound MCP: use Alvie from Claude Desktop, Cursor or Claude Code

`Settings -> Advanced -> Features and add-ons -> Use Alvie from other AI apps` shows your address (`https://<your host>/mcp`) and creates an **access token** (shown once; only a hash is stored). Clients send it as `Authorization: Bearer mcp_...`. The token works on `/mcp` only, never on the rest of the API, and can be rotated or revoked at any time. Cross-origin browser requests to `/mcp` are refused.

- **Cursor** (`.cursor/mcp.json`): `{"mcpServers": {"alvie": {"url": "https://<host>/mcp", "headers": {"Authorization": "Bearer mcp_..."}}}}`
- **Claude Code**: `claude mcp add --transport http alvie https://<host>/mcp --header "Authorization: Bearer mcp_..."`
- **Claude Desktop** (`claude_desktop_config.json`, via the `mcp-remote` bridge): `{"mcpServers": {"alvie": {"command": "npx", "args": ["-y", "mcp-remote", "https://<host>/mcp", "--header", "Authorization:${MCP_AUTH}"], "env": {"MCP_AUTH": "Bearer mcp_..."}}}}`

Use HTTPS (Tailscale, Cloudflare Tunnel or Caddy, see [Remote access](../remote-access.md)) when the client runs on another device.

## 5. Optional Docker profiles (`--profile voice`, `--profile whatsapp`)

- **Local voice (`--profile voice`)**: runs [speaches](https://github.com/speaches-ai/speaches), an OpenAI-compatible speech server, in its own container so the core image stays small. Alvie uses Whisper small (`Systran/faster-whisper-small`) to transcribe and Kokoro (`speaches-ai/Kokoro-82M-v1.0-ONNX-int8`) to speak, both suited to an ordinary processor, and downloads them the first time. Set `VOICE_STT_MODEL` or `VOICE_TTS_MODEL` in `.env` to use others from its list, such as `Systran/faster-whisper-medium` for better accuracy at about twice the time.
- **WhatsApp bridge (`--profile whatsapp`)**: opt-in Baileys sidecar (`services/whatsapp-bridge`). Always use a **dedicated secondary SIM/eSIM** and keep `WHATSAPP_ALLOWED_NUMBERS` populated (fail-closed by default). For official zero-ban-risk messaging, prefer **PWA Web Push**, **Telegram Bot**, or **WhatsApp Cloud API**.
