# Supported hardware

Alvie runs anywhere Docker runs: a Linux server or mini PC, a Mac or Windows computer with Docker Desktop, or a NAS that runs Docker containers. You need Docker with Compose v2 or later (or Podman with a Compose: see [Other ways to run containers](../quick-start.md#other-ways-to-run-containers)) and about 1 GB of free disk for the images, plus room for your notes and database. On Windows, run the setup script in Git Bash: see [Quick start](../quick-start.md#on-windows).

Images are built for both kinds of processor: x86-64 (Intel and AMD) and Arm64 (Apple silicon, Raspberry Pi 4 and 5 with a 64-bit system, many NAS boxes).

## What has been measured

| Computer | What was checked | Result |
|---|---|---|
| Mac Studio (Apple silicon), Docker Desktop | Clean install from the download files, backup, restore, upgrade and rollback (30 Nov 2026) | Works. About 175 MB memory for the API and 110 MB for the web app, idle and under chat and briefing load: about 300 MB in all |
| Ubuntu 24.04 Server (Arm64, in a virtual machine with 4 GB of memory) | Clean install by the [Linux steps](../quick-start.md#on-linux) with Docker's own packages, Ubuntu's `docker.io`, rootless Docker and Podman 4.9; upgrade, backup and restore by the docs; restart of the computer (11 Dec 2026) | Works. About 230 MB memory for the API (with a 2,555-note vault) and 105 MB for the web app, idle: about 335 MB in all |
| Intel mini PC (x86-64), Ubuntu 24.04 with Docker's own packages (under WSL2 on the same computer) | Clean install by the [Linux steps](../quick-start.md#on-linux), first-run setup and the everyday screens in a browser, backup and restore by the docs, restart of the Linux system (11 Dec 2026) | Works. About 135 MB memory for the API and 75 MB for the web app, idle: about 210 MB in all |
| Intel mini PC (x86-64), Windows 11, Docker Desktop and Git Bash | Clean install from the download files, first-run setup, upgrade and rollback (7 Dec 2026) | Works. About 115 MB memory for the API and 45 MB for the web app, idle after setup: about 160 MB in all |

Only what has been measured is listed. A Raspberry Pi and a NAS have not been tested.

## Rough sizing (estimates, not measured)

- **Alvie itself**: about 300 MB of memory. Anything with 2 GB of memory or more has room.
- **A local model** (with Ollama or another local AI app) needs far more: a small model (2 to 4 billion parameters) wants about 4 to 6 GB of memory, an 8 billion parameter model about 8 to 10 GB. Run it on the same computer only if it has the memory to spare; otherwise use a cloud key, or local AI on another computer on your network.
- **The local voice add-on** (`--profile voice`) adds about 2 GB of memory while it is working (measured on 11 Dec 2026 on a Mac with Apple silicon: 2.1 GB with both models loaded; it unloads them after five idle minutes). A voice note took 4 to 6 seconds to transcribe and a spoken reply about 4 seconds.
