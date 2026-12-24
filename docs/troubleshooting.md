# Troubleshooting

Start with the check, which looks over the install and says what to fix, without changing anything:

```bash
./setup.sh --check
```

Then the logs and the state of the containers:

```bash
docker compose ps
docker compose logs -f api web
```

Settings shows which version you are running, under its list of sections. Give it when you report a problem.

Settings, Connections shows when each integration last synced and any error, in plain words. Settings also has **Check your AI providers**, which sends one tiny request to each provider you have set up and says whether it works.

## First start

- **The page does not load after `setup.sh`**: check `BIND_HOST` in `.env` (`127.0.0.1` means this computer only; `0.0.0.0` makes it reachable on your home network) and `WEB_PORT`, then `docker compose ps`.
- **Lost the setup code**: it is in `data/config/bootstrap_code.txt`, or in `docker compose logs api`, until setup is complete. After that the file is deleted and `/setup` locks.
- **Notifications or the microphone button are missing**: browsers only allow them over HTTPS away from `localhost`. See [Remote access](remote-access.md). On iPhone, open Alvie from the Home Screen.

## Common problems

| Problem | What to check |
|---|---|
| The page does not load | `docker compose ps`; `BIND_HOST` in `.env` (`127.0.0.1` means this computer only) and `WEB_PORT` |
| `setup.sh` says "No image download found", or starting says "pull access denied" or "error getting credentials" | The images were not loaded. Put the `alvie-images-<version>-<amd64 or arm64>.tar.gz` file for your computer in the Alvie folder and run `./setup.sh` again. Alvie never downloads its images from a registry |
| `setup.sh` says Docker is not installed, not running, or that you are not allowed to use it, or that its Compose plugin is missing | Do what it says, then run it again. It changes nothing until Docker works. On Linux, see [On Linux](quick-start.md#on-linux) |
| Every container restarts, and `docker compose logs api` says "exec /entrypoint.sh: operation not permitted" | Docker from the Snap Store, which refuses the "no-new-privileges" safeguard. Run `./setup.sh` again: it tests for this and sets `NO_NEW_PRIVILEGES=false` in `.env`. Then `docker compose up -d` |
| Starting says "error while creating mount source path ... read-only file system" | Docker cannot reach that folder. Docker from the Snap Store reaches only `/home`, `/mnt` and `/media`: move Alvie or your notes folder there and change `DATA_DIR` or `VAULT_PATH` in `.env` to match. `./setup.sh --check` names the folder |
| `sh setup.sh` stops at "Illegal option -o pipefail" | An older `setup.sh` run with `sh`, which on Debian and Ubuntu is not Bash. Run `./setup.sh` or `bash setup.sh` |
| "open .env: permission denied" when starting | An older `setup.sh` was run with `sudo` and left `.env` to root. Give it back with `sudo chown $USER: .env`, then start again |
| Alvie did not come back after the computer restarted | `./setup.sh --check` says what is missing: Docker turned off at start-up, or for rootless Docker or Podman, "linger" or Podman's restart service |
| The Notes page says items in your notes folder "could not be read", or `docker compose logs api` says your notes folder belongs to another user | On Linux, Alvie runs as `PUID` and `PGID` from `.env`, and the folder belongs to someone else. Find its owner with `stat -c '%u %g' /path/to/your/vault`, set `PUID` and `PGID` to those two numbers, then run `docker compose up -d`. Alvie never changes the owner of your own vault |
| "port is already allocated" when starting | Another program already uses that port. Set `WEB_PORT` in `.env` to a free one (for example `3300`), then run `docker compose up -d` again and open the new address |
| WhatsApp (linked-device bridge) does not answer | `docker compose logs whatsapp`. A QR code means it needs pairing (see [Messaging](connect/messaging.md#whatsapp-two-routes)); "Ignored a WhatsApp message" gives the reason a message was not passed on; check `WHATSAPP_ALLOWED_NUMBERS` and `WHATSAPP_BRIDGE_TOKEN` in `.env` match **Your number** and **Bridge token** in Settings |
| Settings says saved keys "can't be read" | `SECRET_KEY` in `.env` changed (a reinstall writes a new `.env`). Put the old `SECRET_KEY` back from your copy of `.env` and run `docker compose up -d`, or enter the marked keys again and add marked calendars again |
| Lost the setup code | `data/config/bootstrap_code.txt`, or `docker compose logs api`. Only exists until setup is complete |
| Forgot the password | Use single sign-on if you set it up. Otherwise see [Resetting a forgotten password](#resetting-a-forgotten-password) |
| "Too many failed sign-in attempts" | Wait five minutes. A device you have signed in from before is not blocked by failures elsewhere |
| Notifications or microphone unavailable | They need HTTPS away from `localhost`. See the [Networking guide](remote-access.md). On iPhone, open Alvie from the Home Screen |
| No AI writing in briefings | Add an AI key or local AI; check today's spend in the **Instance & spend** card |
| "Daily AI spend guardrail reached" | Raise or boost the limit in `Settings -> AI -> Spending limits`, or add local AI as a fallback |
| A calendar shows an error | `Settings -> Connections -> Calendars` shows the reason; check the address and password, and that the server is reachable from the API container |
| A custom module does not appear | `ALLOW_CUSTOM_MODULES=true`, the file is in `data/custom_modules/`, and the error list in `Settings -> Advanced -> Features and add-ons` |
| Ollama is not reachable | Use `http://host.docker.internal:11434`, and make sure Ollama listens on more than `127.0.0.1` (`OLLAMA_HOST=0.0.0.0`). If Alvie says it "did not answer at all", a firewall is in the way. Linux details are in [Running AI on your own computer](reference/ai-and-spending.md#running-ai-on-your-own-computer) |
| Chat says local AI has no model | Download a model that supports tool calling in your local AI app (for Ollama, `ollama pull gemma4:e4b-it-qat`); see [Running AI on your own computer](reference/ai-and-spending.md#running-ai-on-your-own-computer) |

## Resetting a forgotten password

Anyone with access to the computer running Alvie can do this, which is why that computer must be yours. It keeps all your data.

1. Mark setup as unfinished and sign out every session:

```bash
docker compose exec api python -c "import sqlite3; c=sqlite3.connect('/data/db/alvie.db'); c.execute('UPDATE auth_admin SET bootstrap_completed = 0 WHERE id = 1'); c.execute('DELETE FROM auth_sessions'); c.commit()"
```

2. Restart the API so it creates a new setup code:

```bash
docker compose restart api
```

3. Read the code from `data/config/bootstrap_code.txt`, open `/setup`, and choose a new username and password. Setup also re-applies the timezone and sample-data choice you make on that page.

Still stuck? See [Licence and support](licence-and-support.md) for what is covered.
