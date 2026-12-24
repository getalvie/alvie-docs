# Configuration

Alvie is configured in two places:

- **`.env`** (read when the containers start) for things that must be fixed before the app runs: ports, secrets, sign-in mode, spending defaults.
- **Settings** in the app for everything else: integrations, keys, schedules, modules and appearance. Keys you enter there are encrypted at rest.

## `.env` reference

Run `docker compose up -d` after changing `.env`. Every variable can also be written with the `ALVIE_` prefix (for example `ALVIE_DEMO_MODE`), which wins if both are set.

### Basics

| Variable | Default | Meaning |
|---|---|---|
| `WEB_PORT` | `3000` | Port the web app is published on |
| `BIND_HOST` | `127.0.0.1` | Interface the web port is published on. `0.0.0.0` makes it reachable from your network |
| `DATA_DIR` | `./data` | Vault, documents, settings, backups and custom modules |
| `PUID`, `PGID` | yours | User and group Alvie runs as, and that own the files it writes. `setup.sh` sets them to yours (with `sudo`, to the person who ran it), or to `0` with rootless Docker or Podman, where `0` inside the container is you. To use a notes folder that belongs to someone else, set them to that folder's owner. With rootless Docker or Podman that is not possible: the notes folder has to be yours, and `./setup.sh --check` says how |
| `VAULT_PATH` | blank | Full path to an existing Obsidian or Logseq vault to use as the notes folder. Notes are read from it and journal entries are written into it; nothing is moved or renamed, and its files keep their owner. Blank keeps notes in `DATA_DIR/vault`. Set `PUID` and `PGID` to the vault owner. |
| `NO_NEW_PRIVILEGES` | `true` | The "no-new-privileges" safeguard on every container. `setup.sh` sets it to `false` only when your Docker refuses to start containers with it (Docker from the Snap Store does), and back to `true` when it accepts it |
| `TZ` | `UTC` | Default timezone until you set yours in the app |
| `DEMO_MODE` | `true` | Show sample data until real data exists. Can also be changed in Settings |
| `IMAGE_REGISTRY`, `IMAGE_TAG` | release values | Where images are pulled from and which version |

### Secrets (written by `setup.sh`)

| Variable | Meaning |
|---|---|
| `SECRET_KEY` | Master key material for encrypting stored integration keys. Back it up; changing it makes stored keys unreadable |
| `INTERNAL_API_TOKEN` | Shared between the web and API containers. Every API request must carry it |
| `BOOTSTRAP_CODE` | Optional fixed setup code instead of a generated one |

### Sign-in

| Variable | Default | Meaning |
|---|---|---|
| `AUTH_MODE` | `native` | `native` (password), `tailscale_serve` or `cloudflare_access` |
| `TAILSCALE_ALLOWED_USERS` | empty | Tailscale logins allowed in `tailscale_serve` mode. Empty admits nobody |
| `CF_ACCESS_TEAM_DOMAIN`, `CF_ACCESS_AUD` | empty | Your Cloudflare Access team domain and application audience |
| `TRUSTED_PROXY_IPS` | `127.0.0.1/32,::1/128` | Addresses allowed to assert identity headers directly to the API |
| `TRUST_FORWARDED_HEADERS` | `false` | Set `true` only behind your own reverse proxy (Caddy, Nginx, Traefik) |
| `ALLOW_TAILSCALE_HEADER` | unset | Trust the Tailscale header from any peer. Avoid unless Tailscale Serve is the only way in |
| `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `OIDC_REDIRECT_URI` | empty | Single sign-on with your identity provider |
| `OIDC_PROVIDER_NAME` | `single sign-on` | Button label: "Sign in with ..." |
| `OIDC_SCOPES` | `openid email profile` | Scopes asked for at sign-in |
| `OIDC_ALLOWED_EMAILS`, `OIDC_ALLOWED_SUBJECTS` | empty | Who may sign in with single sign-on. Both empty admits nobody |
| `OIDC_REQUIRE_VERIFIED_EMAIL` | `true` | Accept an email only when the provider marks it verified |
| `OIDC_DISABLE_PASSWORD_LOGIN` | `false` | Hide the password form once single sign-on works |

Details and provider notes: [Networking, HTTPS and sign-in](../remote-access.md).

### AI spending

| Variable | Default | Meaning |
|---|---|---|
| `LLM_DAILY_BUDGET_USD` | `1.50` | Starting daily limit for cloud AI (editable in Settings) |
| `LLM_CRON_DAILY_BUDGET_USD` | `0.25` | Limit for scheduled background work such as briefings |
| `AUTO_BACKUP_KEEP` | `3` | How many daily database snapshots to keep in `data/backups/`. `0` turns them off ([Backups](../upgrade-and-back-up.md#backups)) |

### Extensions

| Variable | Default | Meaning |
|---|---|---|
| `ALLOW_CUSTOM_MODULES` | `false` | Load Python modules from `DATA_DIR/custom_modules` ([Building modules](building-modules.md)) |
| `ALLOWED_MCP_HOSTS`, `ALLOWED_MCP_ORIGINS` | local names | Extra host names and origins accepted by the API's own MCP endpoint |
| `VOICE_ADDON_URL` | unset | Address of the local voice add-on if it is not the bundled one |
| `VOICE_STT_MODEL` | `Systran/faster-whisper-small` | The speech-to-text model the voice add-on uses (downloaded the first time) |
| `VOICE_TTS_MODEL` | `speaches-ai/Kokoro-82M-v1.0-ONNX-int8` | The text-to-speech model the voice add-on uses (downloaded the first time) |

### Add-on containers

| Variable | Used by |
|---|---|
| `WHATSAPP_BRIDGE_TOKEN`, `WHATSAPP_ALLOWED_NUMBERS` | `whatsapp` profile |
| `TS_AUTHKEY`, `TS_HOSTNAME`, `TS_EXTRA_ARGS` | `tailscale` profile (serve settings in `deploy/tailscale/serve.json`) |
| `CADDY_SITE`, `CADDY_TLS`, `CADDY_HTTP_PORT`, `CADDY_HTTPS_PORT` | `caddy` profile (`deploy/caddy/Caddyfile`) |
| `CLOUDFLARE_TUNNEL_TOKEN` | `cloudflare` profile |
| `TAILSCALE_IMAGE`, `CLOUDFLARED_IMAGE`, `CADDY_IMAGE`, `VOICE_IMAGE` | Pin add-on images to a release or digest |

## Settings in the app

Settings has six sections. On a wide screen they are in a sidebar, and the section you are in lists its parts; on a phone, Settings opens as a list. **Search settings** at the top finds any setting by name, for example `imap` or `bins`. Each service's keys are entered on that service's own panel, and are encrypted at rest.

| Section | What is there |
|---|---|
| **You** | Name and timezone, sample data on or off, reading suggestions; home location by town, city or postcode, and where weather comes from; About you (the short profile Alvie writes from); appearance; password and sign-in |
| **Your day** | Briefings (morning, workday wrap-up, nightly wrap-up, where they are sent, send one now); the heads-up before events with a place; the briefing when you wake up (a Home Assistant sensor, an iPhone Shortcut or sleep data); household routines; key dates |
| **Messages** | Telegram; WhatsApp (choose the Cloud API or the bridge add-on, and see only its fields); notifications on this device and no emoji; where photos and PDFs you send are filed; voice notes (local add-on, Groq, OpenAI or Gemini) and spoken replies |
| **AI** | AI provider keys; who does what (the AI line-up); models for each provider, with a check; spending limits, today's spend and one-day boosts |
| **Connections** | A list showing what is connected, then a page each for Calendars, Tasks, Mail, Home Assistant, Health and wearables, Web search, Notes and journal, Read-later and Documents; sync status |
| **Advanced** | Features and add-ons (modules), your MCP servers, letting other apps in (inbound MCP), the container watchdog, webhooks |

## Integration keys

Entered under `Settings -> AI -> AI providers & URLs`. Each is encrypted with `SECRET_KEY`; the list shows only a masked hint.

| Area | Keys |
|---|---|
| AI | `anthropic_api_key`, `openai_api_key`, `openai_base_url` (any OpenAI-compatible endpoint), `gemini_api_key`, `ollama_base_url`, `local_ai_url` and `local_ai_key` (another local AI app's OpenAI-compatible address, and its key if it needs one) |
| Research | `brave_api_key`, `tavily_api_key`, `searxng_url` |
| Notes and documents | `notion_token`, `joplin_url`, `joplin_token`, `outline_url`, `outline_token`, `outline_public_url`, `paperless_url`, `paperless_token`, `paperless_public_url`, `papra_url`, `papra_api_key` (a `_public_url` is the **Address for your browser** that Open in links use) |
| Read later | `karakeep_url`, `karakeep_api_key`, `karakeep_public_url`, `linkwarden_url`, `linkwarden_token`, `wallabag_url` with `wallabag_client_id`, `wallabag_client_secret`, `wallabag_username` and `wallabag_password` (or a short-lived `wallabag_token`), `readwise_token`, `raindrop_token` |
| Calendars, tasks, mail (the Google client is optional) | `google_client_id`, `google_client_secret`, `todoist_token`, `imap_host`, `imap_user`, `imap_password`, `imap_folder` |
| Home and health | `home_assistant_url`, `home_assistant_token`, `oura_token`, `biometrics_webhook_secret` |
| Weather | `openweathermap_api_key`, `weatherapi_api_key`, `pirate_weather_api_key` |
| Messaging | `telegram_bot_token`, `telegram_chat_id`, `whatsapp_cloud_token`, `whatsapp_phone_number_id`, `whatsapp_recipient`, `whatsapp_verify_token`, `whatsapp_app_secret`, `whatsapp_bridge_url`, `whatsapp_bridge_token`, `push_contact` |
| Webhooks | `inbound_webhook_secret` (shared fallback), `telegram_webhook_secret`, `briefing_webhook_secret`, `reminders_webhook_secret`, `paperless_webhook_secret`, `outbound_webhook_url` |
| Voice | `voice_addon_url` (local voice add-on), `groq_api_key` (speech-to-text) |

## Files in the data directory

| Path | Contents |
|---|---|
| `data/vault/` | Your Markdown notes (point it at an existing vault if you like) |
| `data/documents/` | PDFs to index into Notes and library |
| `data/config/` | Setup code, master key file (if `SECRET_KEY` is empty), instance name. Private to the API container |
| `data/config/themes/custom-themes.css` | Your CSS overrides, the only part of `config` the web container can read |
| `data/custom_modules/` | Your Python modules (loaded only with `ALLOW_CUSTOM_MODULES=true`) |
| `data/backups/` | Database snapshots taken before every upgrade |
| Docker volume `companion_db` | The SQLite database (`/data/db/alvie.db` inside the API container) |
