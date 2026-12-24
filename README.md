<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/alvie-lockup-dark.svg">
  <img alt="Alvie" src="assets/brand/alvie-lockup-light.svg" width="140">
</picture>

**A private, self-hosted daily assistant in two Docker containers, with a hard spend cap.**

Alvie connects the tools you already keep (calendars, tasks, Markdown notes, Paperless-ngx, read-later libraries, IMAP mail headers, weather, price watches, and optional allowlisted Home Assistant controls) and turns them into short briefings, capture, and chat in Telegram, WhatsApp, Web Push, or the web app.

It has **no shell access**, no developer-hosted cloud or relay, and stops cloud AI calls at a daily spending limit (`$1.50` by default, plus a `$0.25` limit for background jobs). Spend is worked out from token counts, so it is an estimate rather than your provider's bill. Works with Claude, OpenAI-compatible APIs, Gemini, local Ollama, or no AI at all.

> **What this repository is:** public documentation, deployment files, security details, and pre-sale inspection material for [getalvie.com](https://getalvie.com). Alvie is source-available, not open source: application source code is delivered in full to buyers on purchase under the [Alvie Personal Software Licence v1](LICENSE).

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
