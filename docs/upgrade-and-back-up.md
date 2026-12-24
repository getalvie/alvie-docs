# Upgrade and back up

## Backups

Three things make up an Alvie install:

| What | Where | How to back it up |
|---|---|---|
| Settings and secrets | `.env` | Copy it somewhere safe and separate. Without `SECRET_KEY` your stored keys cannot be decrypted |
| Your files | `data/` (vault, documents, config, custom modules, backups) | Any file backup (rsync, restic, Time Machine, your NAS's snapshots) |
| The database | Docker volume `companion_db` | Alvie puts a checked snapshot in `data/backups/` every day, so backing up `data/` covers it. Take one yourself before anything risky |

Take a consistent database snapshot while Alvie is running:

```bash
docker compose exec api alvie-backup
```

It saves `data/backups/manual-<date and time>.db`, checks it, and prints the name. Give a name of your own if you like: `docker compose exec api alvie-backup before-upgrade.db`.

Alvie also snapshots the database into `data/backups/` by itself: once a day (as `alvie-daily-<date and time>.db`, the first ten minutes after it starts) and before every upgrade that changes the database's structure. It keeps the newest three of each and removes older ones, so they never fill the disk. Snapshots you take yourself are never removed. To keep more or fewer daily ones, set `AUTO_BACKUP_KEEP` in `.env` (`0` turns them off). If the disk is nearly full, it skips that day's snapshot and says so in `docker compose logs api`.

## Restoring

1. Stop Alvie: `docker compose down`.
2. Put back `.env` and `data/`.
3. Put the snapshot back as the database (use a file name from `data/backups/`):

```bash
docker compose run --rm --no-deps --entrypoint alvie-restore api manual-2026-12-01T080000Z.db
```

It checks the snapshot first and changes nothing if the file is damaged or is not an Alvie database. Before restoring, it keeps your current database as `data/backups/pre-restore-<date and time>.db`, so you can undo a wrong choice the same way.

4. Start Alvie: `docker compose up -d`.

## Upgrading

1. Take a snapshot: `docker compose exec api alvie-backup before-upgrade.db`.
2. Download the new `alvie-<version>.zip` and images file from Polar (check them with `sha256sum -c SHA256SUMS` in your downloads folder if you want to verify the download). The zip holds one folder, `alvie-<version>`. Unzip it next to your Alvie folder, then copy what is inside it into your Alvie folder. Your `.env` and `data/` are not in the zip, so they stay as they are. From your Alvie folder (on Windows, use Git Bash):

```bash
unzip -q ~/Downloads/alvie-<version>.zip -d ..
```

```bash
cp -R ../alvie-<version>/. .
```

Put the new images file in your Alvie folder too. `setup.sh` loads the one that matches the new version. You can then delete `../alvie-<version>` and the old images file.

3. Load the new images and start:

```bash
./setup.sh
```

```bash
docker compose up -d
```

Re-running `./setup.sh` keeps your existing `.env` (including `SECRET_KEY`), checks there is enough free disk space (about three times the archive size), loads the new images, and updates `IMAGE_TAG` in `.env` to match `VERSION`.

- If you use Tailscale, Cloudflare Tunnel or Caddy, check `.env` has `COMPOSE_PROFILES` (such as `COMPOSE_PROFILES=tailscale,cloudflare`; see [Remote access](remote-access.md)). Without it, `docker compose up -d` restarts Alvie but not those containers, and the Tailscale one is left cut off.
- Database changes are applied automatically on start, after a snapshot.
- Settings shows the version that is running, under its list of sections. `./setup.sh --check` says it too, and tells you if the old version is still running because Alvie was not restarted.
- Read the release notes first; they list anything you need to change in `.env`.
- If you run Alvie from the source zip instead of the image archives, copy the new source files over your folder (keeping `.env` and `data/`) and rebuild with `docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d --build`.
- To go back, set `IMAGE_TAG` in `.env` to the previous version, restore the snapshot taken before the upgrade (`docker compose down`, then `docker compose run --rm --no-deps --entrypoint alvie-restore api before-upgrade.db`), and start again with `docker compose up -d`.

## Logs and health

```bash
docker compose logs -f api web
```

```bash
docker compose ps
```

The API reports healthy at `/api/health` inside the network, and Compose shows it in `docker compose ps`. `./setup.sh --check` looks over the whole install and says what to fix, without changing anything.

Each container keeps at most three log files of 10 MB, so logs can't fill the disk. Routine lines (each passing health check, each scheduled job that ran normally) are not logged; failures always are. `Settings -> Connections` shows when each integration last synced and any error, in plain words.

## Moving to a new computer

Install Docker, copy the Alvie folder (including `.env` and `data/`), restore the database snapshot as above, and start. Keep the same `SECRET_KEY`.

Something not working? See [Troubleshooting](troubleshooting.md).
