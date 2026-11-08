# Architecture

One codebase and one Docker image, running as two processes:

- **`bot`**: discord.py. Handles clicks, modals and slash commands, runs the deadline poller and the
  outbox worker.
- **`web`**: Django admin only, served by gunicorn.

Both talk to the same Postgres database.

## Code layout

```
league/domain/    Pure rules, no Django or Discord: elo, mode schema, draft plan, engine
league/models/    The tables
league/services/  Transactions: queue, lobby, draft, results, ratings, corrections, deadlines
league/admin/     Django admin
bot/handlers/     Clicks and modals: validate, call a service, acknowledge
bot/commands/     Slash commands
bot/renderers/    State to Discord components, with no I/O
bot/effects/      Runs Discord side effects from the outbox, with retries
config/           Django settings, URLs and logging
presets/          Draft modes, champions, emojis and draft GIFs
scoreocr/         Standalone scoreboard screenshot reader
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
  Discord call never leaves the database half-changed.

## Tables

| Group | Tables |
|---|---|
| Players and ratings | `players`, `seasons`, `player_ratings`, `rating_runs`, `rating_events` |
| Champions and config | `champions`, `draft_mode_versions`, `communities` |
| Queue | `queue_entries` |
| Matches | `matches`, `match_participants`, `match_resources`, `match_transitions`, `draft_actions`, `captain_handoffs`, `sub_requests`, `sub_offers` |
| Results | `result_submissions`, `match_results` |
| Operations | `penalties`, `outbox_effects` |

## Analytics

Start at `result_submissions`.

- Screenshots are in the archive channel. Use `archive_message_id` and `attachment_id` with the
  Discord API, because CDN URLs expire.
- Join `draft_actions` for picks and bans, and `rating_events` for Elo.
- `deadlock_match_id`, when given, works with
  `GET https://api.deadlock-api.com/v1/matches/{id}/metadata`.

## Discord limits worth knowing

- A bot can only move members who are already in voice, so the bot moves whoever is in the Waiting
  Room and DMs everyone else an invite.
- Modals exist only as replies to a click, so prompts are mentions plus a button in the match channel.
  DMs are a backup.
- From 16 November 2026, Discord hides channels from bots that lack `VIEW_CHANNEL`. Every channel the
  bot creates grants the bot its own `VIEW_CHANNEL`.
