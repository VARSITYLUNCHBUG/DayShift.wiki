# dl-mm-discord

A Discord bot that runs a 6v6 Deadlock inhouse from queue to results: FIFO queue, ready check,
captains, player draft, champion pick/ban, lobby code, screenshot reporting, OpenSkill ratings with
MVP and key-player awards, and optional score OCR and deadlock-api checks.

It is written in Python with Django and Postgres. One image runs as two processes: `bot`
(discord.py) and `web` (the Django admin and the staff calibration dashboard).

## Pages

| Page | What it covers |
|---|---|
| [[Installation]] | Creating the Discord app, `.env`, Docker Compose, `/setup` |
| [[Match Flow]] | Every stage of a match, its clock and its fallback |
| [[Bot in Action]] | One whole match, screen by screen, including the DMs |
| [[Draft Modes]] | The mode format, the shipped presets and how to add one |
| [[Subs]] | Swapping a player in or out of a live match |
| [[Ratings]] | OpenSkill, placement, seeding and the append-only ledger |
| [[Awards]] | MVP and key players: where they come from, and MVP farming |
| [[Captains and Strikes]] | The 5-match captain rule, dodge strikes and early leaves |
| [[Score OCR]] | Reading report screenshots for stats, awards and cross-checks |
| [[Deadlock API]] | Steam links, result checks and automatic lobbies |
| [[Calibration Dashboard]] | Checking how well ratings predict results |
| [[Commands]] | Player and staff slash commands |
| [[Architecture]] | Code layout, tables and the rules that keep it reliable |
| [[Operations]] | Logs, backups, health checks and failed effects |
| [[Development]] | Local setup, tests, linting and playing a match alone |

## At a glance

- Twelve players join the queue. At twelve, the bot opens a private match channel and voice.
- Everyone readies up. Missing players are replaced from the queue.
- Everyone votes for two captains from the players with 5 completed matches. The captains draft
  players, claim a side, then draft champions using the active draft mode.
- A captain posts the lobby code, or deadlock-api's bot hosts the lobby. After the game, a captain
  reports the winner with a screenshot, and optionally the MVP and key players.
- The other captain confirms or disputes, and ratings update. Score OCR and deadlock-api, when
  they're on, add stats and awards and check the result.
- Dodging, leaving and missing the ready check cost strikes, which clean matches work back off.
