# Operations

## Logs

```bash
docker compose logs -f bot
```

```bash
docker compose logs -f web
```

## Backups

The database volume is the only copy of match history and ratings. Back it up daily:

```bash
docker compose exec db pg_dump -U draftbot draftbot > backup.sql
```

Restore into an empty database with:

```bash
docker compose exec -T db psql -U draftbot draftbot < backup.sql
```

## Health checks

| Service | Check |
|---|---|
| `db` | `pg_isready` |
| `web` | `GET /healthz` |
| `bot` | `manage.py bot_healthcheck`, which fails if the bot's loops stop updating the heartbeat file |

## Checking the ledger

```bash
docker compose exec bot python manage.py check_ledger
```

`rebuild_ratings` recreates `player_ratings` from the ledger. It never writes to the ledger itself.

## When channels aren't created or cleaned up

Open the admin, go to Outbox effects and filter to `failed`. Each row shows the Discord call, the
error and the number of attempts. Fix the cause, usually a missing permission, and the worker will
pick up new effects. Server errors are retried on their own.

## Upgrading

```bash
git pull
```

```bash
docker compose up -d --build
```

The `migrate` service runs migrations and reloads the presets before `bot` and `web` start. Live
matches keep the draft mode version they started with.

## Before launch

- Confirm Night Shift's real turn order from a #62 or #63 VOD. See [[Draft Modes]].
- Test voice invite links and modal screenshot upload on desktop, mobile and web.
- Check the current custom-lobby steps against the host checklist text in `bot/renderers/board.py`.
- Watch behaviour after Discord's 16 November 2026 channel change.
