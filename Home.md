# dl-mm-discord

A Discord bot that runs a 6v6 Deadlock inhouse from queue to results: FIFO queue, ready check,
captains, player draft, champion pick/ban, lobby code, screenshot reporting and Elo.

It is written in Python with Django and Postgres. One image runs as two processes: `bot`
(discord.py) and `web` (the Django admin).

## Pages

| Page | What it covers |
|---|---|
| [[Installation]] | Creating the Discord app, `.env`, Docker Compose, `/setup` |
| [[Match Flow]] | Every stage of a match, its clock and its fallback |
| [[Bot in Action]] | One whole match, screen by screen, including the DMs |
| [[Draft Modes]] | The mode format, the shipped presets and how to add one |
| [[Subs]] | Swapping a player in or out of a live match |
| [[Elo and Ratings]] | The rating formula and the append-only ledger |
| [[Commands]] | Player and staff slash commands |
| [[Architecture]] | Code layout, tables and the rules that keep it reliable |
| [[Operations]] | Logs, backups, health checks and failed effects |
| [[Development]] | Local setup, tests, linting and playing a match alone |
| [[Score OCR]] | The standalone scoreboard screenshot reader |

## At a glance

- Twelve players join the queue. At twelve, the bot opens a private match channel and voice.
- Everyone readies up. Missing players are replaced from the queue.
- Everyone votes for two captains, who draft players, claim a side, then draft champions using the
  active draft mode.
- A captain posts the lobby code. After the game, a captain reports the winner with a screenshot.
- The other captain confirms or disputes, and ratings update.
