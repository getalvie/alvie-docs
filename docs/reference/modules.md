# Modules

Every feature in Alvie is a **module**: a named unit with an on/off switch, an icon, a place in the navigation and, optionally, its own API routes and MCP tools. You manage them in `Settings -> Advanced -> Features and add-ons`.

## Built-in modules

| Module | ID | Category | Page | Can be switched off |
|---|---|---|---|---|
| Now | `briefing` | core | Now (`/`) | No |
| Chat | `chat` | daily | `/chat` | Yes |
| Tasks | `tasks` | daily | Now and Overview | Yes |
| Calendars | `calendar` | daily | Now and Overview | Yes |
| Journal | `journal` | daily | `/journal` | Yes |
| Price watch | `watch` | daily | `/watch` | Yes |
| Notes | `notes` | knowledge | `/notes` | Yes |
| Research | `research` | knowledge | `/research` | Yes |
| Wellbeing | `wellbeing` | integrations | `/biometrics` | Yes |
| Home and weather | `environment` | integrations | Now and Overview | Yes |
| Local voice (Whisper and Piper) | `voice` | addon | Settings | Yes, off by default |
| WhatsApp bridge (Baileys sidecar) | `whatsapp_baileys` | addon | Settings | Yes, off by default |

## What switching a module off does

- Its page disappears from the navigation (sidebar and the mobile menu).
- Chat stops offering its tools (for example, with Tasks off, chat can no longer add tasks).
- Your data is kept. Switch it back on and everything is where you left it.

The switch tidies Alvie to what you use; it is not an access control. A page you have switched off still opens if you type its address, and Now still shows cards whose data exists. Custom modules can make their endpoints refuse requests while switched off ([Building your own modules](building-modules.md#respect-the-onoff-switch)).

## Add-on modules

Two modules are backed by optional containers, started with a Compose profile. Switching **Local voice** on makes Alvie transcribe voice notes with the add-on instead of a cloud provider; the WhatsApp bridge is used once its address and token are saved in `Settings -> Messages -> WhatsApp`.

| Module | Profile | Notes |
|---|---|---|
| Local voice (Whisper and Piper) | `voice` | Speech-to-text and text-to-speech on your own hardware |
| WhatsApp bridge (Baileys sidecar) | `whatsapp` | Use a dedicated number and set `WHATSAPP_ALLOWED_NUMBERS` |

## Custom modules

With `ALLOW_CUSTOM_MODULES=true`, Alvie loads every `.py` file in `data/custom_modules/` (files starting with `_` are skipped) and calls its `register_module(registry)` function at start-up. A custom module can:

- appear in `Settings -> Advanced -> Features and add-ons` with its own on/off switch,
- add API endpoints under `/api/...` (signed-in users only, like every Alvie endpoint),
- keep data in its own tables in Alvie's database,
- add MCP tools to Alvie's `/mcp` endpoint, so Claude Desktop, Cursor and other clients can use them.

A custom module cannot add pages to the web app (the app is a compiled build). It can be used through its API, its MCP tools, or an external front end you build.

A module that fails to load is skipped, the rest of Alvie starts normally, and the error is listed in Settings.

**Custom modules run inside the API with the same access as Alvie itself**, including the database and stored keys. Only install modules whose code you have read or whose author you trust.

The full guide, with a working example, is [Building your own modules](building-modules.md).

## Other ways to extend Alvie

Not everything needs a Python module. See [Extensions](extensions.md) for:

- MCP servers you connect to Alvie's chat,
- using Alvie from other AI apps over MCP,
- inbound and outbound webhooks,
- Home Assistant automations,
- custom CSS themes,
- a Python calendar filter.
