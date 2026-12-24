# Alvie documentation

Alvie is a personal assistant that runs on your own computer. It brings together the calendars, notes, documents, tasks, health data and Home Assistant sensors you already have, sends you a morning briefing, a workday wrap-up and a nightly review, takes your journal by message, and answers questions about everything you have saved. It runs as two containers on hardware you own, with your own AI keys or a local model, and keeps everything in a SQLite database and a folder of Markdown files.

| Page | Read it when you want to |
|---|---|
| [Quick start](quick-start.md) | Install Alvie, finish first-run setup and connect your first sources |
| [Connect your things](connect/README.md) | Add calendars, notes, documents, read-later apps, Home Assistant, health data, weather, AI and messaging |
| [Remote access](remote-access.md) | Reach Alvie from your phone away from home, with HTTPS (Tailscale, Cloudflare, Caddy) |
| [Upgrade and back up](upgrade-and-back-up.md) | Back up, restore, upgrade, read logs and move to a new computer |
| [Troubleshooting](troubleshooting.md) | Fix the common problems, or reset a forgotten password |
| [Reference](reference/README.md) | Every feature and setting, security, what a cloud model receives, hardware, feature and integration status, building your own modules |
| [Licence and support](licence-and-support.md) | Know what your purchase covers and what you may do with Alvie |

## Conventions

- `Settings -> Connections -> Mail` means the **Connections** section of Settings, then its **Mail** page. Search settings finds any of them by name.
- Paths such as `./data/vault` are relative to the folder you installed Alvie in.
- Settings in `.env` take effect after `docker compose up -d` restarts the containers.
- Where a page names another product, it is only to say Alvie works with it.
