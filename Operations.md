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

`backups/` is gitignored, so dumps can be kept there.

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

`check_ledger` checks the shown rating, mu and sigma. `rebuild_ratings` recreates
`player_ratings` from the ledger. It never writes to the ledger itself.

## Checking the ratings

The rating values are judgement. Look at the [[Calibration Dashboard]] at `/admin/calibration/` once
a season has a few dozen matches, or run:

```bash
docker compose exec bot python manage.py rating_calibration
```

To start a new season with fresh ratings:

```bash
docker compose exec bot python manage.py start_season
```

## Score OCR and deadlock-api

- `/ocr status` shows whether OCR is installed and how reads have gone. Failed reads are in the
  admin under Scoreboard reads.
- `/deadlock status` shows the lobby and result-check settings and counts. Each check is in the
  admin under Api match checks.
- deadlock-api is unofficial and rate limited. When it's down, lobbies fall back to the host's
  prompt and result checks are retried, so matches carry on.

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

The `migrate` service runs migrations and reloads the presets before `bot` and `web` start. It
also reinstalls the append-only triggers. Live matches keep the draft mode version they started
with.

## Before launch

- Rating convergence. In simulation, a strong player seeded as new takes 29 to 81 games to reach
  mu 30. Seeding known players with `/rating seed` helps most. A higher starting `sigma` helps a
  little but keeps shown ratings at 0 for longer. Try it with
  `rating_calibration --simulate 300 --params '{"sigma": 12}'`.
- deadlock-api's lobby start uses the party ID from creation as the lobby ID. Confirm it with one
  real lobby. See [[Deadlock API]].
- Confirm Night Shift's real turn order from a #62 or #63 VOD. See [[Draft Modes]].
- Test voice invite links and modal screenshot upload on desktop, mobile and web.
- Check the current custom-lobby steps against the host checklist text in `bot/renderers/board.py`.
- Watch behaviour after Discord's 16 November 2026 channel change.
