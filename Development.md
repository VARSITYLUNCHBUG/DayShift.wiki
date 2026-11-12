# Development

System Python isn't needed: [uv](https://docs.astral.sh/uv/) manages Python 3.13 and the
dependencies. Postgres runs in Docker on port 55432.

## Setup

```bash
uv sync
```

```bash
docker compose up -d db
```

## Checks

```bash
DEBUG=true uv run pytest
```

```bash
uv run ruff check bot league config tests manage.py
```

```bash
uv run ruff format --check bot league config tests manage.py
```

```bash
DEBUG=true uv run mypy bot league config
```

The tests use pytest-django and Hypothesis, including stateful tests of the match engine and
concurrency tests of the database locks.

## Running the bot locally

Without building an image:

```bash
DEBUG=true uv run python manage.py migrate
```

```bash
DEBUG=true uv run python manage.py load_presets
```

```bash
DEBUG=true uv run python manage.py runbot
```

## Testing alone

With `DEBUG=true` and `DEV_FAKE_PLAYERS=true`, this fills the queue with fake players. They ready up
by themselves, and Discord calls for them are skipped:

```bash
DEBUG=true DEV_FAKE_PLAYERS=true uv run python manage.py dev_fill_queue --count 11
```

Join the queue yourself as the twelfth. Fake players don't vote, so to be a captain, vote for
yourself or give yourself the top rating with `/rating seed`: the vote times out and Elo fills the
gap. Fake captains' turns and side claims time out on the normal clocks, so a match still reaches
you. The bot process needs `DEV_FAKE_PLAYERS=true` too. It's refused outside `DEBUG`.

## Watching a whole match

Run this alongside the bot. It puts every real player who has played into the lobby, holds at each
stage for screenshots, and reuses an archived scoreboard, so one match must already have been
reported by hand:

```bash
DEBUG=true DEV_FAKE_PLAYERS=true uv run python manage.py dev_autoplay --pause 20 --step 2
```

It stands in for the people clicking, so it doesn't test the buttons themselves.

## Conventions

- Business rules go in `league/domain` (pure) or `league/services` (transactions), never in handlers.
- Renderers don't do I/O. Discord calls go through the outbox.
- Migrations are excluded from ruff and mypy.
