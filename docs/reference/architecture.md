# Architecture

## Two containers

```
  browser / phone app                MCP clients (Claude Desktop, Cursor)
          |                                      |
          v                                      v
  +---------------------------- web (Next.js) ----------------------------+
  |  pages, /api/proxy/*, /api/auth/*, /mcp (token)                       |
  |  adds the internal token, the session and the real client address    |
  +-----------------------------------+-----------------------------------+
                                      | private Docker network only
                                      v
  +---------------------------- api (FastAPI) ----------------------------+
  |  /api/* routers, /mcp, scheduler, module registry, LLM gateway        |
  |  SQLite (WAL) + Markdown vault + documents                            |
  +-----------------------------------------------------------------------+
            |  outbound only, through the SSRF-safe HTTP client
            v
  AI providers, calendars, Home Assistant, notes services, messaging
```

- **web** (`apps/web`, Next.js) serves the app and is the only container with a published port. It never talks to the outside world for you; it forwards to the API.
- **api** (`services/api`, Python, FastAPI) holds all data and logic. It is reachable only on the private Docker network and refuses any request without the internal token.
- Optional add-on containers (voice, WhatsApp bridge, Tailscale, Cloudflare Tunnel, Caddy) are started with Compose profiles.

## How a request flows

1. Your browser calls `/api/proxy/tasks` on the web container.
2. The web proxy checks the request is same-origin, limits its size, and forwards an allow-listed set of headers plus the internal token, your session token and your real client address.
3. The API's security middleware checks the internal token, then your session (or verified Tailscale, Cloudflare Access or single sign-on identity).
4. The router reads or writes SQLite and returns JSON.

Sign-in, sign-out, setup and password changes go through dedicated `/api/auth/*` routes on the web container so they can set the session cookie.

## Where data lives

| Data | Where | Format |
|---|---|---|
| Tasks, journal, calendar cache, chat, health days, settings, usage ledger | SQLite in the `companion_db` volume | WAL mode, schema version in `PRAGMA user_version` |
| Integration keys and secrets | The same database, encrypted | Fernet with a key derived from `SECRET_KEY` (HKDF-SHA256) |
| Notes | `data/vault/` | Plain Markdown with YAML front matter |
| Documents | `data/documents/` | PDFs and Word files, indexed into the database |
| Search index | SQLite | FTS5 full text, optional vectors for semantic search |
| Backups | `data/backups/` | SQLite snapshots before each schema upgrade |

Schema upgrades are numbered migrations in `services/api/app/migrations/`. Before applying any, the API takes an online backup.

## Inside the API

| Part | Where | Role |
|---|---|---|
| Module registry | `app/core/modules.py` | Lists every feature, its on/off state and custom modules |
| Routers | `app/routers/` | One file per area (tasks, calendar, notes, chat, ...) |
| Services | `app/services/` | Integrations and logic (briefings, calendar sync, LLM gateway, MCP client, weather, health ingest, ...) |
| LLM gateway | `app/services/llm_gateway.py` | One interface over Anthropic, OpenAI and compatible servers, Gemini, Ollama and other local AI apps, with the spending limit and tool loop |
| MCP server | `app/mcp_server.py` | Alvie's own tools at `/mcp` |
| Scheduler | `app/main.py` | Briefings every minute, price watches every 30 minutes, integration sync hourly, research polling |
| Security | `app/core/security.py`, `app/core/ssrf.py` | Sessions, secrets, rate limits, webhook checks, outbound request pinning |
| Sample data | `app/core/demo_overlay.py` | Fills empty screens at request time; never written to the database |

## Inside the web app

| Part | Where |
|---|---|
| Pages | `apps/web/app/` (Now, Overview, Chat, Journal, Notes, Research, Watch, Wellbeing, Share, Settings, Setup, Login) |
| API proxy and auth routes | `apps/web/app/api/`, `apps/web/lib/server-proxy.ts` |
| Inbound MCP route | `apps/web/app/mcp/route.ts` |
| Page security policy | `apps/web/proxy.ts` (per-request script nonce) |
| Design tokens and themes | `apps/web/app/globals.css` |

## Brand configuration

`brand.config.json` holds the product name, slug, environment prefix and default ports. Both containers read it, so the name in the app, the manifest and the `ALVIE_` prefix all come from one file. See the [licence guide](../licence-and-support.md) for what renaming does and does not allow.
