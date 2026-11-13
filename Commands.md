# Commands

Most of a match runs on buttons. Slash commands cover stats, fallbacks and staff tools.

## Players

| Command | What it does |
|---|---|
| `/leaderboard` | Top players this season. Players need 10 games to appear |
| `/stats [player]` | Rating, tier, record, awards, scoreboard averages, strikes, captain status and recent changes. Empty means you |
| `/rating history [player]` | A player's recent rating changes |
| `/queue status` | How long the queue is, and your place in it |
| `/link account` | Link your Steam account. Optional. See [[Deadlock API]] |
| `/unlink` | Remove your linked Steam account |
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
| `/match explain` | The audit trail for a match, including awards and scoreboard reads |
| `/match awards` | Set a match's MVP and key players, or `clear` them. See [[Awards]] |
| `/match names` | Match scoreboard names to players. See [[Score OCR]] |
| `/match early_leave` | Void a match because someone left in its first minutes |
| `/rating seed` | Set a player's starting skill band: new, mid or high |
| `/rating adjust` | Change a player's rating, with a reason |
| `/queue kick` | Remove a player from the queue |
| `/queue clear` | Empty the queue |
| `/penalty add` | Put a player on a queue cooldown: dodge, leaver, false report or manual |
| `/penalty revoke` | Lift a player's active cooldown, and its strikes unless `keep_strikes` is set |
| `/penalty strikes` | Add or remove strikes by hand, with a reason |
| `/captain allow` | Let a player captain whatever their games and strikes |
| `/captain bar` | Stop a player from captaining |
| `/captain clear` | Put a player back on the normal captain rule |
| `/ocr mode` | Score OCR `off`, `shadow` or `on` |
| `/ocr status` | Whether score OCR is installed, and how reads have gone |
| `/deadlock settings` | Automatic lobbies, lobby region and result checks |
| `/deadlock status` | The deadlock-api settings, with lobby and check counts |
| `/deadlock check` | Set a match's Deadlock match ID and check it now |
| `/deadlock unlink` | Remove a player's linked Steam account |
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
| `start_season` | Close the open season and start a new one with fresh ratings. `--params` sets its rating values |
| `rating_calibration` | How well ratings predict results. See [[Calibration Dashboard]] |
| `check_ledger` | Verify the rating ledger |
| `rebuild_ratings` | Recreate `player_ratings` from the ledger |
| `bot_healthcheck` | Exit non-zero if the bot's loops have stopped |
| `dev_fill_queue` | Development only. See [[Development]] |
| `dev_autoplay` | Development only. See [[Development]] |
