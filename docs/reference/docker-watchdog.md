# Docker watchdog (optional, advanced)

Alvie can tell you when one of your other containers crashes and does not come back: a message by push, Telegram or WhatsApp (the channels you chose for briefings), and a diagnostic report you can copy into a coding agent such as Claude Code, Codex or Cursor to work out what went wrong. It is off unless you set it up.

## Read this first: it is a security risk

**Giving any container access to Docker is a real security risk.** The Docker socket controls every container on your computer, and through them the computer itself. Anything that can use it freely can start a container with full access to your files. Mounting the socket "read-only" (`:ro`) does **not** make it safe: that only stops the file being replaced, not the commands sent through it.

Alvie's watchdog is built to keep that risk small, but not to remove it:

- **Use the `watchdog` profile** (below). It runs a small proxy (`tecnativa/docker-socket-proxy`) that holds the socket and passes on only requests that **read** container lists, container details and logs. Starting, stopping, deleting, running commands in containers, images, networks and volumes are all refused. Only Alvie's API container can reach the proxy; Alvie's web container and the WhatsApp bridge cannot. Checked on 30 Nov 2026: reading the list returned 200; a stop request and a system information request were both refused with 403.
- **Container details include other containers' settings**, such as their environment variables, which often hold passwords and API keys. Alvie never copies them into a report, but the proxy does let Alvie read them, so anyone who took over Alvie's API container could too.
- **Logs can contain secrets.** Alvie hides values that look like passwords, tokens and keys in the report, but cannot catch everything. Read a report before you paste it anywhere.
- Alvie never restarts, stops or changes a container, and never hands a report to a coding agent by itself. You decide what to do.

If you are not comfortable with this, leave it off. Nothing else in Alvie needs it.

## Turning it on

1. In your `.env` file, add:

   ```
   DOCKER_WATCHDOG_URL=http://docker-proxy:2375
   ```

2. Start Alvie with the profile (add it to the profiles you already use):

   ```bash
   docker compose --profile watchdog up -d
   ```

   The proxy image is downloaded from Docker Hub the first time.

3. In Alvie, open **Settings, Advanced, Container watchdog**, read the warning, and turn it on. The card says whether Alvie can reach Docker. You can list the containers to watch; leave the list empty to watch them all.

To leave one container out, give it the label `alvie.watchdog=off`.

**Without the proxy** (not recommended): mount the socket into the API container (`- /var/run/docker.sock:/var/run/docker.sock:ro` under `api` `volumes`), give the container the socket's group (`group_add`), and set `DOCKER_WATCHDOG_URL=unix:///var/run/docker.sock`. Alvie still only reads, but nothing then stops a compromised API container from doing more.

## What counts as a crash

Every two minutes Alvie looks at each container. One that has:

- exited with an error (any exit code except 0, a clean finish, and 143, which is what `docker stop` leaves),
- been stopped for running out of memory,
- kept restarting, or
- been running but reporting itself unhealthy

and is still like that **three minutes later** gets one alert. When it is back up, the incident closes, and a later crash alerts again. Containers you stopped yourself and one-off jobs that finished are left alone.

## The diagnostic report

Settings shows each open incident with a **Copy report** button. The report has the container's name, image, compose project and service, status, exit code, whether it ran out of memory, its restart policy and count, when it started and stopped, its last health checks, and its last 60 log lines. Paste it into your coding agent with a line such as "this container keeps failing, what is wrong?".
