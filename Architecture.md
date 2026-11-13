# Architecture

One codebase and one Docker image, running as two processes:

- **`bot`**: discord.py. Handles clicks, modals and slash commands, runs the deadline poller and the
  outbox worker.
- **`web`**: the Django admin and the staff calibration dashboard, served by gunicorn.

Both talk to the same Postgres database.

## Code layout

```
league/domain/    Pure rules, no Django or Discord: ratings (openskill_v1), strikes and
                  captain eligibility (standing), Steam IDs, mode schema, draft plan, engine
league/models/    The tables
league/services/  Transactions: queue, lobby, draft, results, ratings, corrections, awards,
                  standing, penalties, ocr, steam, api_results, calibration, deadlines
league/integrations/  The deadlock-api client. Network only, no database
league/web/       The staff calibration dashboard
league/admin/     Django admin
league/db_guards.py   Installs the append-only triggers after every migrate
bot/handlers/     Clicks and modals: validate, call a service, acknowledge
bot/commands/     Slash commands
bot/renderers/    State to Discord components, with no I/O
bot/effects/      Runs Discord side effects from the outbox, with retries
config/           Django settings, URLs and logging
presets/          Draft modes, champions, emojis and draft GIFs
scoreocr/         Scoreboard screenshot reader, used through league/services/ocr.py when installed
```

## Rules that keep it reliable

- **Handlers are stateless.** A button's `custom_id` holds the action, match and step, and the rest
  comes from the database. Old buttons survive a restart, and a stale click gets a polite refusal.
- **Races end in the database.** Row locks, `version` and `step_index` checks, and unique keys decide
  who wins when two people click at once.
- **Timers are rows.** A poller applies timeouts through the same path as a click. After downtime,
  past-due deadlines get 60 s of grace.
- **Discord calls happen after commit.** A state change writes `outbox_effects` in the same
  transaction, and a worker runs them in order per match, retrying on server errors. A failed
  Discord call never leaves the database half-changed. Score OCR reads and deadlock-api calls run
  the same way, off the thread that handles clicks.
- **Derived numbers are folds over facts.** Results, awards, penalties and staff overrides are
  stored as facts. Ratings, strike levels, captain eligibility and award freezes are worked out from
  them, so a void or correction fixes everything downstream by itself.

## Tables

| Group | Tables |
|---|---|
| Players and ratings | `players`, `seasons`, `player_ratings`, `rating_runs`, `rating_events` |
| Champions and config | `champions`, `draft_mode_versions`, `communities` |
| Queue | `queue_entries` |
| Matches | `matches`, `match_participants`, `match_resources`, `match_transitions`, `draft_actions`, `captain_votes`, `sub_requests`, `sub_offers`, `early_leaves` |
| Results | `result_submissions`, `match_results`, `match_awards`, `scoreboard_reads`, `player_match_stats`, `player_aliases`, `api_match_checks` |
| Operations | `penalties`, `strike_adjustments`, `captain_overrides`, `outbox_effects` |

## Analytics

Start at `result_submissions`.

- Screenshots are in the archive channel. Use `archive_message_id` and `attachment_id` with the
  Discord API, because CDN URLs expire.
- Join `draft_actions` for picks and bans, `rating_events` for ratings, `match_awards` for MVP
  and key players, and `player_match_stats` for scoreboard stats.
- `deadlock_match_id`, when known, works with
  `GET https://api.deadlock-api.com/v1/matches/{id}/metadata`. `api_match_checks` keeps what the
  bot found there.

## Discord limits worth knowing

- A bot can only move members who are already in voice, so the bot moves whoever is in the Waiting
  Room and DMs everyone else an invite.
- Modals exist only as replies to a click, so prompts are mentions plus a button in the match channel.
  DMs are a backup.
- From 16 November 2026, Discord hides channels from bots that lack `VIEW_CHANNEL`. Every channel the
  bot creates grants the bot its own `VIEW_CHANNEL`.
