# Commands

Most of a match runs on buttons. Slash commands cover stats, fallbacks and staff tools.

## Players

| Command | What it does |
|---|---|
| `/leaderboard` | Top players this season |
| `/stats [player]` | A player's Elo, record and recent changes. Empty means you |
| `/rating history [player]` | A player's recent Elo changes |
| `/queue status` | How long the queue is, and your place in it |
| `/submit` | Report a result, if the board's Report button fails |

## Staff

Staff commands need the role given to `/setup`.

| Command | What it does |
|---|---|
| `/setup [staff_role]` | Create the queue, voice, results and archive channels. Safe to run again |
| `/match status` | Where a match is up to |
| `/match void` | Cancel a live match, or void a finished one |
| `/match rescore` | Set or change a match's winner |
| `/match sub` | Replace a player. The substitute takes the result |
| `/match explain` | The audit trail for a match |
| `/rating seed` | Set a player's rating for known skill |
| `/rating adjust` | Change a player's rating, with a reason |
| `/queue kick` | Remove a player from the queue |
| `/queue clear` | Empty the queue |
| `/penalty add` | Put a player on a queue cooldown: dodge, leaver, false report or manual |
| `/penalty revoke` | Lift a player's active cooldown |
| `/mode list` | Available draft modes |
| `/mode activate` | Use this mode for new lobbies |
| `/roster sync` | Compare champions with the Deadlock API and apply the differences |
| `/ledger_check` | Verify the rating ledger |

Anything that rewrites past ratings shows a preview and needs Confirm.

## Management commands

Run these with `python manage.py <command>`, or `docker compose exec bot python manage.py <command>`.

| Command | What it does |
|---|---|
| `runbot` | Start the bot |
| `load_presets` | Load the modes and champions in `presets/` |
| `load_champion_emojis` | Map champions to the custom emojis in `presets/champion_emojis.yaml` |
| `sync_champions` | Pull the champion list from the Deadlock API |
| `check_ledger` | Verify the rating ledger |
| `rebuild_ratings` | Recreate `player_ratings` from the ledger |
| `bot_healthcheck` | Exit non-zero if the bot's loops have stopped |
| `dev_fill_queue` | Development only. See [[Development]] |
| `dev_autoplay` | Development only. See [[Development]] |
