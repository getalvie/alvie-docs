<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/alvie-lockup-dark.svg">
  <img alt="Alvie" src="assets/brand/alvie-lockup-light.svg" width="140">
</picture>

I built Alvie because I grew sick and tired of acting as unpaid middleware between my own apps and data. Flicking between Gmail, Google Calendar, Obsidian, Karakeep, Paperless-ngx, Home Assistant, WhatsApp, and Health Connect just to work out what needed my attention was exhausting. And as much as I enjoyed the depth of conversation you can have with an LLM on the web, there was a growing unease about handing my whole life to a company that, at best, uses those chats to build a stickier engagement loop, and at worst, uses deceptively intimate conversations to target ads. Those chats couldn't talk to my data anyway (not that I'd have let them), so I decided to build my own.

Armed with an API key and a dream, I quickly hacked together early prototypes, and before long the project had ballooned into a fragile, bloated mess that became a second job to maintain. I added financial tracking, project tools, media management, and more, trying to build a digital multitool to oversee every part of my life. It ended up taking up more headspace than it freed up. So I stripped it right back to the essentials: a thin middle layer of intelligence that pulls my data together, presents it when I need it, and gets out of the way when I don't. Everything lives on my machine, my data stays mine, and when I need a frontier LLM, it runs through an API key opted out of training. Now I wake up every morning to a WhatsApp briefing for the day ahead, and if I want to search or question my own data, it's a message away. Best of all, it's finally given me a low-friction place to brain dump, turning journalling into a habit that actually sticks and puts those notes to work.

That's what Alvie is. It isn't trying to be everything for everyone. It's refined and constrained by design, built to do its job well while staying out of the way of the specialist tools you rely on every day.

Tom Inniss ([on the blog](https://getalvie.com/blog/))

---

Alvie connects the tools you already keep (calendars, tasks, Markdown notes, Paperless-ngx, read-later libraries, IMAP mail headers, weather, price watches, and optional allowlisted Home Assistant controls) and turns them into short briefings, capture, and chat in Telegram, WhatsApp, Web Push, or the web app.

It has **no shell access**, no developer-hosted cloud or relay, and stops cloud AI calls at a daily spending limit (`$1.50` by default, plus a `$0.25` limit for background jobs). Spend is worked out from token counts, so it is an estimate rather than your provider's bill. Works with Claude, OpenAI-compatible APIs, Gemini, local Ollama, or no AI at all.

> **What this repository is:** public documentation, deployment files, security details, and pre-sale inspection material for [getalvie.com](https://getalvie.com). Alvie is source-available, not open source: application source code is delivered in full to buyers on purchase under the [Alvie Personal Software Licence v1.1](LICENSE).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/home-dark.jpg">
  <img alt="Alvie home view showing morning briefing, tasks, and schedule (Demo Mode sample data)" src="assets/screens/home-light.jpg" width="100%">
</picture>

---

## Screenshots

All screenshots are captured from Alvie's built-in read-only Demo Mode and switch automatically with your GitHub theme.

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Now view</strong><br>
      Next event, leave-by time, focus task, weather, and optional home sensors.
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/screens/now-dark.jpg">
        <img alt="Alvie Now view" src="assets/screens/now-light.jpg" width="100%">
      </picture>
    </td>
    <td width="50%" valign="top">
      <strong>Notes and library</strong><br>
      Plain Markdown folders, Paperless-ngx, read-later libraries, and hybrid search.
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/screens/notes-dark.jpg">
        <img alt="Alvie Notes and Library view" src="assets/screens/notes-light.jpg" width="100%">
      </picture>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>Journal</strong><br>
      Markdown journalling by app or message, with optional day summaries and task capture.
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/screens/journal-dark.jpg">
        <img alt="Alvie Journal view" src="assets/screens/journal-light.jpg" width="100%">
      </picture>
    </td>
    <td width="50%" valign="top">
      <strong>Overview and wellbeing</strong><br>
      Trends and 14-day calibrated correlations (never diagnostic, no scores).
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/screens/wellbeing-dark.jpg">
        <img alt="Alvie Wellbeing view" src="assets/screens/wellbeing-light.jpg" width="100%">
      </picture>
    </td>
  </tr>
</table>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screens/phone-dark.jpg">
    <img alt="Alvie mobile web app view" src="assets/screens/phone-light.jpg" width="280">
  </picture>
</p>

---

## Inspect before you buy

Everything you need to check what Alvie exposes, stores, and sends before deciding:

| File | What you can verify |
| :--- | :--- |
| [docker-compose.yml](docker-compose.yml) | Two core containers (`web` and `api`), volume mounts, port bindings (`127.0.0.1` only by default), optional sidecars, and capability drops. |
| [.env.example](.env.example) | Every environment variable used to configure an instance. |
| [docs/reference/security.md](docs/reference/security.md) | Auth modes (Argon2id, OIDC/PKCE, Tailscale, Cloudflare Access), Fernet secret vault, SSRF pinning, MCP tool controls, and prompt-injection wrapping. |
| [docs/reference/what-a-cloud-model-receives.md](docs/reference/what-a-cloud-model-receives.md) | Feature-by-feature table of what leaves your machine when you configure a cloud AI key, and each provider's API retention terms. |
| [docs/security-audit-2026-11.md](docs/security-audit-2026-11.md) | Pre-release audit record: 2 high, 5 medium, 8 low, and 4 informational findings, with fixes. |
| [docs/reference/architecture.md](docs/reference/architecture.md) | How the SQLite database, Markdown vault, scheduler, and containers fit together. |
| [docs/reference/hardware.md](docs/reference/hardware.md) | Measured memory footprint (`~300 MB` RAM on Apple silicon) and honest notes on untested x86-64, Raspberry Pi, and NAS hardware. |
| [LICENSE](LICENSE) and [SUPPORT.md](SUPPORT.md) | Exact personal/household licence terms and solo-maker support boundaries. |

---

## Setup and integration guides

- [Quick start](docs/quick-start.md)
- [Remote access and HTTPS](docs/remote-access.md) (Tailscale, Cloudflare Tunnel, Caddy, OIDC)
- [Upgrade and back up](docs/upgrade-and-back-up.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Integration status](docs/reference/integration-status.md)
- Connect guides: [Calendars, notes and bookmarks](docs/connect/notes-bookmarks-and-calendars.md), [Tasks](docs/connect/tasks.md), [Mail (IMAP headers)](docs/connect/mail.md), [Messaging](docs/connect/messaging.md), [Home Assistant](docs/connect/home-assistant.md), [Health data](docs/connect/health-data.md), [Weather](docs/connect/weather.md)

## Reporting a bug or asking a question

- Pre-sale technical questions and bug reports: open an issue here (once Issues are enabled) or email `support@getalvie.com`.
- Security issues: report privately to `support@getalvie.com` rather than in a public issue.
- Product site: [getalvie.com](https://getalvie.com)
