# Feature and integration status

How far each feature and each integration in Alvie has been checked, with dates. The labels:

- **Tested**: run for real, against the real service where there is one. "Daily use" means on a real install every day since 6 Dec 2026, with briefings by Telegram and notifications.
- **Automated tests only**: Alvie's own test suite runs it from start to finish, with a stand-in for any outside service, but it has not yet been run against the real thing.
- **Checked against the docs**: Alvie's requests were compared with the service's published API documentation, but not run against it.
- **Experimental**: built, but unofficial or not yet run with the real thing, so it may change.
- **Not yet tested**.

Every release also passes about 700 automated tests and 30 sets of checks in a real browser. Which computers Alvie has been installed on is in [Supported hardware](hardware.md).

## Features

| Feature | Status | How |
|---|---|---|
| Morning briefing at a set time | Tested, daily use since 6 Dec 2026 | Sent on time every morning. A check of the first week found partial phone totals in early briefings: it now says "not in yet" until the whole night is in, then adds the figure and times and edits the Telegram message in place (13 Dec) |
| Workday and nightly wrap-ups | Tested, daily use since 7 Dec 2026 | Sent on time, with and without a short note from a local model, and journal entries by replying to the nightly wrap-up |
| Morning briefing "when I wake up" | The wake address tested 6 Dec 2026; Home Assistant tested 12 Dec 2026 | Called twice, as a Home Assistant automation or a Shortcut would: the briefing had already gone that morning, so nothing more was sent. With Home Assistant 2026.12.2 in Docker: Alvie watched a switch standing in for a phone charger and sent the briefing when it changed, and not before; a Home Assistant automation calling the wake address sent the next morning's. A phone's finished night as the signal: automated tests only |
| Briefings by notification and Telegram | Tested, daily use since 6 Dec 2026 | |
| Briefings and alerts by outbound webhook | Tested 11 Dec 2026 | A briefing, a test message and a "research ready" alert posted to an address on the home network. This found two faults, both fixed: an address on your own network was refused, and alerts skipped this channel |
| Briefings read aloud through Home Assistant | Tested 12 and 13 Dec 2026 | Home Assistant 2026.12.2 in Docker, with its demo speech engine and speaker: on 12 Dec, a script fetched the morning briefing as speech and handed it to the speaker to play (which found that the speech address needed a sign-in, so there is now an address that takes the briefing trigger secret). On 13 Dec, the push route ran end to end: Alvie's outbound briefing webhook triggered a Home Assistant webhook automation that called `tts.speak` and played the morning briefing on the demo speaker (`media_player.living_room`). Not yet heard on a real smart speaker |
| Free evening suggestion | Seen in daily use from 7 Dec 2026 | Changed on 11 Dec to suggest only what you wished for in your own words: automated tests only since |
| Heads-up before events (card and message) | Automated tests only | |
| Now page cards | Tested 6 Dec 2026 and in daily use | Next event, focus, weather, sleep, key dates, price drop, routines, saved articles and daylight. Frosty start, needs a look, and solar and battery: automated tests only, with a stand-in Home Assistant |
| Overview and tasks | Tested 6 Dec 2026 | Tasks added, completed and removed; a task picked out of a journal entry, and tasks added by Telegram |
| Key dates | Tested 6 and 11 Dec 2026 | Added in Settings and by chat, shown on Now and named in the morning briefing |
| Household routines | Tested 6 Dec 2026 | Added and removed in the app, and in a browser check on Linux and Windows |
| Journal, typed and by message | Tested, daily use since 6 Dec 2026 | Typed entries and replies by Telegram, saved as Markdown in the notes folder |
| Notes, documents and search | Tested 6 Dec 2026 | A real notes folder, about 800 documents and 370 bookmarks searched together; a note made, edited and found on disk. Search by meaning with a local embedding model: tested 10 Dec |
| Saving a link from the share page | Tested 6 Dec 2026 | Signed in and signed out. On Android (13 Dec): Chrome's share sheet only lists PWAs installed as a WebAPK (public manifest, not a private Tailscale hostname or Cloudflare Access-gated shortcut) |
| Chat with tools | Tested 6 Dec 2026 and in daily use | Ollama with streaming replies and five tools (tasks, notes, bookmarks, price watches, features), renaming and deleting threads; the same assistant by Telegram |
| A photo of a list or a page becomes a note | Tested 11 and 13 Dec 2026 | Tested with a computer-made list on 11 Dec and real handwriting photographed on a Pixel phone and sent via Telegram on 13 Dec: read word for word by a local model (Ollama, Gemma 4) into a note with a dated title (`YYYY-MM-DD`) and the picture kept. Photographed to-do or shopping lists offering up to 15 items to add to Tasks with Yes and No buttons: automated tests (13 Dec) |
| A PDF sent by message is filed | Tested 11 Dec 2026 (into notes) | Filed in Documents and readable by chat, passed to Alvie as a Telegram file arrives. Into Paperless-ngx or Papra: automated tests only |
| Deep research | Tested 6 Dec (Gemini) and 11 Dec 2026 (Tavily with a local model) | A cited report saved to Notes, and a run cancelled. Other services: see Integrations |
| Research asked for in chat or by message | Chat: tested 11 Dec 2026. By message: automated tests only | Asked in chat with a local model: the run started, finished in 40 seconds and was saved to Notes |
| Research what I keep coming back to | Tested 11 Dec 2026 | A topic from four days of journal entries was found, researched and announced by webhook. Leaving out health, relationships and money: automated tests only |
| This week's themes | Tested 11 Dec 2026; updated 13 Dec | Two themes from a week of journal entries and a note, with a local model. Themes look for specific recurring subjects across at least two different entries, can be dismissed for 90 days, and **Research this** drafts the question in the Research box (13 Dec changes verified in automated tests) |
| Monthly research limit | Tested 6 Dec 2026 | A run within a $3 limit; asking before a run that could pass it: automated tests only |
| Wellbeing: health data from an Android phone | Tested 6 Dec 2026, daily use since | Health Connect from a Pixel, through to the charts |
| Wellbeing: 14-day calibration and patterns | Automated tests only | The daily-use install has not reached 14 days of data yet |
| Home Assistant sensors and control | Tested 6 Dec 2026 and in daily use | Sensors on Now and in briefings; a switch turned on from chat after approval |
| Price watch | Tested 6 Dec 2026 (a practice shop site) and 11 Dec 2026 (real shops) | 18 big UK shops tried once each: about two in three answered, and price and stock were read correctly from Currys, IKEA and Waterstones product pages. This found that pages over 512 KB were refused (the limit is now 4 MB) and that redirects weren't followed. Shops that turn the check away are now said so plainly and left alone for longer each time. Out-of-stock alerts: automated tests only |
| Draw your own horizon | Tested 6 Dec 2026 | Two scenes drawn by a local model and kept |
| Installing as an app (PWA), offline screen | Tested 6 and 13 Dec 2026 | The app files, phone-width pages and recovery when the API stops. Installed on a Pixel over HTTPS with Web Push working (13 Dec); switched notification badge to a monochrome emblem (`badge-96.png`) so Android doesn't render a solid square |
| Command palette and Settings search | Tested 6 Dec 2026 | |
| Sample data while you explore | Tested 6 Dec 2026 | Changed on 11 Dec, so a briefing not yet sent no longer hides the samples: automated tests |
| US English dates and times | Tested 6 Dec 2026 | |
| Switching features on and off | Tested 6 Dec 2026 | |
| Themes, accent colour and your own CSS | Automated tests only | |
| Sign in with a password | Tested on every install | And a browser check of changing the password and signing out other devices |
| Backup, restore, upgrade and rollback | Tested 6 Dec 2026 (Mac), 7 to 11 Dec (Windows and Linux) | Restore round trip, an upgrade from the release candidate, rolling back, and a lost secret key |
| Daily database snapshot | Tested 11 Dec 2026 (Linux) | |
| Your own Python modules and calendar filters | Automated tests only | |

## Integrations

| Integration | Status | How |
|---|---|---|
| CalDAV (Radicale, Nextcloud, Fastmail and others) | Tested 30 Nov 2026 | Radicale 3.5, with a password, repeating events and a wrong password |
| Google Calendar | Tested 30 Nov, 11 Dec and 16 Dec 2026 | A real account with several calendars. On 16 Dec, release 1.0.1 with Alvie's own sign-in, now reviewed by Google: Connect with nothing set up first and no "unverified app" warning, a sign-in with the calendar box left unticked, syncing again after a restart, and Disconnect, which also ends Alvie's access in the Google Account |
| Google Tasks | Tested 11 Dec and 16 Dec 2026 | Open tasks imported; on 11 Dec a task ticked off in Alvie was completed in Google Tasks, and a task added in Alvie was created there |
| Home Assistant (sensors, calendars, weather, to-do lists, wake trigger) | Tested 6 Dec 2026, daily use since | A real home: sensors on Now, weather, a switch turned on from chat after approval, and to-do items added and completed. The wake address was called directly, as an automation would call it |
| Paperless-ngx | Tested 6 Dec 2026 | A real library of about 800 documents: sync, search and opening originals |
| Papra | Tested 30 Nov 2026 | |
| Outline | Tested 30 Nov 2026 | Outline 0.82 with a test sign-in provider |
| Karakeep | Tested 6 Dec 2026 | A real library of about 370 bookmarks: sync and reading picks on Now |
| Linkwarden | Tested 30 Nov 2026 | Linkwarden 2.9 |
| Wallabag | Tested 30 Nov 2026 | Wallabag 2.6 |
| Raindrop.io | Tested 11 Dec 2026 | Bookmarks added in Raindrop synced, with their title and excerpt, and came top in search |
| Readwise Reader | Tested 11 Dec 2026 | Articles saved to Reader synced, with their text, and came top in search. Highlights stay in Reader |
| Notion | Tested 6 Dec 2026 | A real integration with a shared page: synced and searchable in Notes |
| Joplin | Tested 11 Dec 2026 (Joplin 3.7, Mac) | Notes read and searched, edits picked up, Open in Joplin. Needs the desktop app open. Not on Linux: Joplin's Web Clipper only answers on `127.0.0.1` |
| Todoist | Tested 6 Dec 2026 | A real account: tasks sync in and their status shows in Settings |
| Apple Reminders (by Shortcut) | Automated tests only | Sample payloads |
| Email (IMAP) | Tested 6 Dec 2026, daily use since | Gmail and a Dovecot server, over IMAPS: first and later syncs, parcel offers and search from chat. Messages stay unread |
| Calendar links (ICS) | Tested 6 Dec 2026 | A public holiday feed, with a filter rule |
| Weather: Open-Meteo, Home Assistant | Tested 6 Dec 2026, daily use since | |
| Weather: OpenWeatherMap, WeatherAPI.com, Pirate Weather | Automated tests only | With sample replies in each service's format |
| Anthropic (Claude) | Tested 6 Dec 2026 | The provider check and chat with a real key. Use **Check your AI providers** in Settings to confirm yours |
| Google Gemini | Tested 6 Dec 2026 | The provider check, chat and the daily spending limit |
| OpenAI | Checked against the docs, 30 Nov 2026 | As above. OpenAI-compatible servers depend on how closely they follow OpenAI |
| Ollama | Tested 6 and 10 Dec 2026, daily use since | From inside Alvie's container: streamed chat with tool calls, tools from your own MCP server, and landmark scenes; on 10 Dec, five everyday jobs with several models ([results](ai-and-spending.md#running-ai-on-your-own-computer)) |
| Other local AI apps (OpenAI-compatible) | Tested 10 Dec 2026 (Docker Model Runner), 11 Dec 2026 (llama.cpp) and 12 Dec 2026 (LM Studio) | Docker Desktop's Model Runner on a Mac: the same five jobs, and search by meaning with its embedding model. llama.cpp's own server (release b13171) with the same Gemma 4 model: 5 of 5 in each of three runs. The first run found that, with no mailbox connected, the model searched mail and then gave up on finding the note; Alvie now leaves the mail tools out until a mailbox is saved. LM Studio 0.4.31 with the same model: 29 of 30 over six runs, the one miss the model naming the wrong weekday for Christmas. Jan uses the same kind of server but has not been run with Alvie |
| Deep research with Gemini | Tested 6 Dec 2026 | A full report with sources, and cancelling a run; full multi-section reports preserved across steps (13 Dec, automated tests) |
| Deep research with Tavily | Tested 11 Dec 2026 | Three cited reports with a local model, each in under a minute |
| Deep research with your own SearXNG | Tested 11 Dec 2026 | SearXNG's own Docker image with JSON allowed: a cited report with three sources in 23 seconds, with a local model. This found that a SearXNG on another computer at home was refused, and that its default (JSON off) gave a bare error; both fixed |
| Deep research (OpenAI, Claude with web search, Brave) | Checked against the docs, 30 Nov 2026 | |
| Telegram | Tested 6 Dec 2026, daily use since | A real bot: linking, replies, remembered facts, adding tasks and approving actions, journal entries by replying to the nightly wrap-up, briefings sent by hand and on schedule, and voice notes answered in writing and with a spoken reply |
| Gemini voice notes and spoken replies | Tested 7 Dec 2026 (Telegram) | A voice note transcribed and answered, with the written reply and a spoken one |
| Local voice add-on | Tested 11 Dec 2026 (its own Docker image, on a Mac) | A spoken note transcribed in 4 to 6 seconds and a spoken reply made as a voice note in about 4, with the models downloaded on first use. This found that every voice note failed: Alvie asked for a 3 GB model the add-on hadn't downloaded, and a voice-note format it can't produce. Both fixed. Not yet through Telegram on a real install |
| Groq transcription | Tested 12 Dec 2026 | Alvie's own transcription code against Groq's whisper-large-v3-turbo: Telegram, web app and iPhone voice notes, each back in about a fifth of a second. The test found that Groq refused every Telegram voice note, because Telegram names them `.oga`; Alvie now sends them as `.ogg`, which OpenAI's transcription also needs. It also found that a failing service lost the note while another was set up: Alvie now tries the next one (`local voice add-on -> Groq -> OpenAI -> Gemini`) and logs which engine transcribed each note (13 Dec). Then a real Telegram voice note on an install with Groq and Gemini set up: transcribed and saved as that evening's review |
| Web Push notifications | Tested 6 Dec 2026 (desktop Chrome) and 13 Dec 2026 (Android Pixel) | Chrome on a Mac and installed on a Pixel over HTTPS: the test message and briefings, with a monochrome notification badge (`badge-96.png`) |
| WhatsApp Cloud API | Checked against the docs | Meta's terms have barred general-purpose AI assistants from it since 15 January 2026: see [Telegram and WhatsApp](../connect/messaging.md#whatsapp-two-routes) |
| WhatsApp linked-device bridge | Experimental | Unofficial and not yet tested live on Alvie: WhatsApp may ban a number that uses it. Use a spare number. On 10 Dec 2026 it was compared line by line with a bridge on the same library in daily use, and started as Alvie runs it, up to the pairing QR code |
| Phone health data (Shortcuts, Health Connect) | Tested 6 Dec 2026 (Android phone; iPhone by sample payloads) | Health Connect from a Pixel with the Health Connect Webhook app, through to the charts: steps, sleep with its stages, HRV. iPhone Shortcuts and export apps by sample payloads only, not yet from a real iPhone |
| Oura | Experimental | Built to Oura's published sign-in steps; not tested with a real ring |
| MCP: your own servers, and other apps using Alvie | Tested 6 Dec 2026 (general MCP) and 13 Dec 2026 (Home Assistant MCP) | A server on the same computer reached from Docker, with tool approval; Alvie's own MCP server with a client, and revoking its token. With Home Assistant 2026.12.2 (13 Dec): Alvie's `/mcp` Streamable HTTP server works with Home Assistant's `mcp_client` when given a bearer token (listing all 9 tools and running `get_companion_status`), though Home Assistant's manual UI setup only accepts unauthenticated or OAuth 2.0 MCP servers and aborts on a static bearer token (`missing_credentials`) |
| Tailscale | Tested 10 Dec 2026 | The sidecar on a real tailnet: HTTPS through Tailscale Serve, signed in by tailnet identity, with device approval on |
| Cloudflare Tunnel and Access | Tested 10 Dec 2026 | A tunnel managed in Cloudflare's dashboard, run by the `cloudflare` add-on, with Cloudflare Access in front |
| Caddy (HTTPS) | Tested 30 Nov 2026 | In Docker: HTTPS, first-run setup and sign-in through Caddy |
| Single sign-on (OpenID Connect) | Tested 11 and 12 Dec 2026 with Keycloak 26.8.2, Pocket ID 3.0.0, Authentik 2026.11.0 and Authelia 4.39.28 | Each in Docker on a Mac, Alvie run from source: sign-in through the provider with PKCE, then the app and API work; a user outside the allowlist is refused with a clear message; a sign-in carried to another browser is refused; the password form stays hidden. This found that Authentik could never sign in (its issuer ends in a slash, and Alvie compared tokens against a trimmed copy); fixed. Pocket ID and Authentik mark emails as not verified, so the account is allowed by subject, which Alvie now logs on a refused sign-in. Authelia leaves the email out of the ID token, so no one could be allowed by email; Alvie now reads it from the provider's userinfo, as the standard has it. A stand-in provider runs in the automated browser tests |
| Docker watchdog proxy | Tested 30 Nov 2026 | Reads allowed, stop and system requests refused |

This page is updated as each one is checked.
