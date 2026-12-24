# Quick start

## What you need

- A computer that runs Docker with Docker Compose: a mini PC, a small private server running Linux ([On Linux](#on-linux)), or a Mac or Windows 11 computer with Docker Desktop. Tested on Mac (Apple silicon), Windows 11 (x86-64 with Git Bash and Docker Desktop), Arm64 Linux (`docker.io`, Docker Engine, rootless Docker, Snap Docker, Podman), and x86-64 Linux (WSL2 Ubuntu 24.04). Images are built for x86-64 and 64-bit ARM, so a NAS that runs Docker or a 64-bit Raspberry Pi (4 or newer) should work too, though neither has been tested yet ([Hardware](reference/hardware.md)).
- About 300 MB of memory for Alvie's two containers (measured on 30 Nov 2026: 175 MB for the API and 110 MB for the web server, idle and under load), plus whatever your AI model needs if you run local AI on the same machine, and the voice add-on if you use it.
- Optional: an AI provider key (Anthropic, OpenAI or compatible, Google Gemini), or a local AI app with a model downloaded for a fully local setup: [Ollama](https://ollama.com), or another app with an OpenAI-compatible server (see [Running AI on your own computer](reference/ai-and-spending.md#running-ai-on-your-own-computer)).
- Optional, for phone notifications and the microphone away from home: HTTPS through Tailscale, Cloudflare Tunnel or Caddy ([Networking guide](remote-access.md)).

## 1. Get the files

After purchase, download two files from Polar:

- `alvie-<version>.zip`: the folder you run Alvie from.
- The images for your computer: `alvie-images-<version>-amd64.tar.gz` for Intel or AMD computers (most mini PCs and NAS), or `alvie-images-<version>-arm64.tar.gz` for Apple silicon Macs, Raspberry Pi 4 and 5, and Arm-based NAS.

Unzip the folder somewhere sensible, for example `~/alvie`, and put the images file inside it. You don't need an account anywhere else, and nothing is downloaded from a registry.

## 2. Run the setup script

```bash
./setup.sh
```

It asks four questions and writes `.env`:

| Question | Default | Notes |
|---|---|---|
| Web interface port | `3000` | The port you will open in a browser |
| How you will reach Alvie | Through Tailscale, Cloudflare Tunnel or Caddy | Binds to `127.0.0.1`. Choose the home network option to bind to all interfaces instead |
| Data directory | `./data` | Your vault, documents, settings and backups |
| Notes folder | blank | The full path of an existing Obsidian or Logseq vault to use it directly. Blank keeps notes in the data directory's `vault` folder |

It also generates `SECRET_KEY` (encrypts your stored keys) and `INTERNAL_API_TOKEN` (authenticates the web container to the API), copies a welcome note into your vault, and loads the images into Docker. Use `./setup.sh --non-interactive` to accept every default. Running it again later keeps your `.env`.

Setup checks Docker before it changes anything. If Docker is missing, stopped, or your user may not use it, it says what to do and stops. Any time later, `./setup.sh --check` looks over the install (Docker, the images, the containers, the port, your notes folder, free space, the latest backup) and says what to fix. It changes nothing.

Keep `.env` safe: without `SECRET_KEY` the stored integration keys cannot be decrypted.

### On Windows

Tested on Windows 11 (x86-64) with Docker Desktop and Git Bash. `setup.sh` is a Bash script, so Windows needs a Bash to run it in:

1. Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) (it uses WSL 2) and [Git for Windows](https://git-scm.com/download/win), which includes **Git Bash**.
2. Unzip Alvie inside your own user folder, for example an `alvie` folder in `%USERPROFILE%`, and put the `amd64` images file in it (almost every Windows computer is Intel or AMD).
3. Open Git Bash in that folder and run `./setup.sh`, then `docker compose up -d`.

A WSL Linux distribution such as Ubuntu works too, but Docker Desktop's own `docker-desktop` distribution is not one you can use. Windows does not apply the Unix file permissions `setup.sh` sets, so `.env` and your data are private because your user folder is: keep the Alvie folder there, not in a shared place such as `C:\alvie`.

### On Linux

Tested on Ubuntu 24.04 on 11 Dec 2026, on Arm64 and on an Intel mini PC. Other Linux distributions that Docker supports work the same way, with their own package commands.

1. Install Docker Engine with its Compose plugin, from Docker's own packages: follow [Install Docker Engine](https://docs.docker.com/engine/install/) for your distribution (on Ubuntu, "Install using the apt repository"). Ubuntu's and Debian's own `docker.io` package works too, but needs Compose added: `sudo apt install docker.io docker-compose-v2`. Without it, `docker compose up -d` fails with "unknown shorthand flag: 'd'".
2. Let your user run Docker, then log out and back in:

```bash
sudo usermod -aG docker $USER
```

Membership of the `docker` group amounts to full control of the computer, so add only yourself. [Rootless Docker](#other-ways-to-run-containers) avoids that.

3. Check the downloads and unzip them. Ubuntu Server may not have `unzip` yet:

```bash
sudo apt install unzip
```

```bash
cd ~/Downloads && sha256sum -c SHA256SUMS
```

```bash
unzip -q alvie-<version>.zip -d ~ && mv alvie-images-<version>-*.tar.gz ~/alvie-<version>/
```

4. Run setup as yourself, then start Alvie:

```bash
cd ~/alvie-<version> && ./setup.sh
```

```bash
docker compose up -d
```

Docker starts with the computer on Ubuntu and Debian, and Alvie starts with it. Elsewhere, turn that on with `sudo systemctl enable --now docker`. If you run setup with `sudo`, `.env` and the data folder are still given to you, but there is no need to.

**Firewall.** With the default answer to "How will you access Alvie?", Alvie listens only on `127.0.0.1`, so nothing is open to your network. If you choose the home network option instead, Docker opens the port itself, and [ufw rules do not apply to it](https://docs.docker.com/engine/network/packet-filtering-firewalls/#docker-and-ufw): keep the port closed at your router, or reach Alvie through [Tailscale](remote-access.md) instead.

**Local AI on the same computer.** Ollama on Linux listens only on `127.0.0.1` by default, which Alvie's container can't reach. See [Running AI on your own computer](reference/ai-and-spending.md#running-ai-on-your-own-computer) for the setting, and for ufw.

#### Other ways to run containers

| What you run | Works? | What to know |
|---|---|---|
| Docker Engine from Docker's packages | Yes (tested) | The steps above |
| Ubuntu's or Debian's `docker.io` | Yes (tested) | Add `docker-compose-v2` |
| [Rootless Docker](https://docs.docker.com/engine/security/rootless/) | Yes (tested) | Setup notices it and sets `PUID` and `PGID` to `0`, which inside the container means you. Run `sudo loginctl enable-linger $USER` so Alvie keeps running when you log out and starts with the computer. For local AI, use your computer's address on your network (`hostname -I` shows it), as in `http://<that address>:11434`, not `host.docker.internal` |
| Podman, as yourself | Yes (4.9 tested) | Install `podman`, `podman-docker` (so the `docker` command works) and a Compose (`docker-compose-v2` on Ubuntu), then run `systemctl --user enable --now podman.socket`. So that Alvie starts with the computer: `systemctl --user enable podman-restart.service` and `sudo loginctl enable-linger $USER`. Setup sets `PUID` and `PGID` to `0`, as for rootless Docker |
| Docker from the Snap Store (Ubuntu Server's installer offers it) | Yes (tested), with two limits | It reaches only folders in `/home`, `/mnt` and `/media`, so keep Alvie and your notes there (not in `/srv` or `/opt`). It will not start containers that use the "no-new-privileges" safeguard ([a known snap bug](https://bugs.launchpad.net/apparmor/+bug/1908448)), so setup turns that one off in `.env` for this Docker. It makes no `docker` group; setup gives the commands, which end with `sudo snap disable docker` and `sudo snap enable docker`. If you can choose, Docker's own packages have neither limit |
| A NAS app (Synology, QNAP, Unraid, TrueNAS) | Not tested | Needs Docker Compose and a terminal to run `setup.sh` |

`./setup.sh --check` says what any of these still needs, including anything that would stop Alvie coming back after the computer restarts.

## 3. Start Alvie

```bash
docker compose up -d
```

Open `http://localhost:3000` (or `http://<this computer's address>:3000` if you chose the home network option).

## 4. First-run setup

1. Find the one-time setup code in `./data/config/bootstrap_code.txt` (it is also in `docker compose logs api`).
2. On the `/setup` page enter the code, choose a username and a password of at least 8 characters, confirm your timezone, and optionally your home location (search for your town, city or postcode) and AI keys.
3. Choose whether to **Show sample data while I explore**. Sample data is never saved and disappears from each screen as soon as you add your own.

Setup can only be completed once; the code is deleted afterwards and `/setup` locks.

## 5. Connect your first sources

The **Connect Alvie** checklist on Now (the first page) links to each of these:

1. **Home location** for daylight and weather: `Settings -> You -> Location and weather`.
2. **A calendar**: `Settings -> Connections -> Calendars`.
3. **Notifications on this device**: `Settings -> Messages -> Notifications` (needs HTTPS away from `localhost`).
4. **An AI provider** or local AI: `Settings -> AI -> AI providers`. For Ollama on the same machine use `http://host.docker.internal:11434`; for another local AI app, see [Running AI on your own computer](reference/ai-and-spending.md#running-ai-on-your-own-computer).
5. **Home Assistant** (optional): its address and a long-lived access token in the same keys list.

## 6. Install it on your phone

Open Alvie in your phone's browser over HTTPS:

- **iPhone and iPad (Safari):** Share, then **Add to Home Screen**. Open it from the Home Screen before turning on notifications.
- **Android (Chrome):** use the install prompt, or the menu, then **Install app**. To appear in Android's share sheet for saving links, Chrome must install Alvie as a WebAPK, which needs a publicly reachable manifest (a private Tailscale hostname or a Cloudflare Access login page produces a basic shortcut without share-sheet support).

## Optional add-ons

Add-ons run as separate containers so the core stays small. Start them with a Compose profile:

```bash
docker compose --profile voice up -d
```

| Profile | What it adds |
|---|---|
| `voice` | Local speech-to-text and text-to-speech, so voice notes never leave your network. Then switch on **Local voice** in Settings, Advanced, Features and add-ons. The image is about 2.2 GB; on first start Alvie fetches its two models, about 580 MB |
| `whatsapp` | A WhatsApp bridge for a dedicated number (see [Extensions](reference/extensions.md#messaging-bridges)) |
| `tailscale` | A Tailscale sidecar to reach Alvie privately from anywhere |
| `cloudflare` | A Cloudflare Tunnel |
| `caddy` | Caddy for HTTPS on your own domain |

## Running without Docker (for development)

```bash
cd services/api && uv sync && uv run uvicorn app.main:app --port 8766
```

```bash
cd apps/web && corepack pnpm install && corepack pnpm dev
```

Set the same variables as `.env` in each shell (`INTERNAL_API_URL=http://127.0.0.1:8766` for the web app). Docker is the supported way to run Alvie day to day.

## Next steps

- [Configuration](reference/configuration.md) for every setting.
- [Security](reference/security.md) before exposing Alvie beyond your own computer.
- [Operations](upgrade-and-back-up.md) for backups and upgrades.
