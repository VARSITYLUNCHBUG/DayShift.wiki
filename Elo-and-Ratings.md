# Elo and Ratings

## The formula

`elo_v1`, in `league/domain/elo.py`, uses team-average Elo with one shared integer delta:

```
E_A = 1 / (1 + 10^((avg_B - avg_A) / 400))
d   = floor(K * (S_A - E_A) + 0.5)
Team A += d, Team B -= d
```

Every player on a team moves by the same amount, and the two teams move by equal and opposite
amounts, so the system is exactly zero-sum.

| Setting | Default | Notes |
|---|---|---|
| Starting rating | 1000 | Set per season |
| K | 32 | Set per season. A judgement: review it after about 200 matches |

Use `/rating seed` for players of known skill, so the first matches aren't decided by a wall of
1000s.

## The ledger

Ratings are a ledger, not a column.

- `rating_events` is append-only. Database triggers refuse updates and deletes.
- `player_ratings` is a projection that can be rebuilt from the ledger at any time.
- A correction, such as a rescore or a void, appends differences. It never rewrites history.
- Anything that rewrites past ratings shows a preview and needs Confirm.

`/match explain` shows the full trail for a match. `/ledger_check` (or `manage.py check_ledger`)
verifies that the projection matches the ledger. `manage.py rebuild_ratings` recreates
`player_ratings` from the ledger and never writes to the ledger itself.

## Cooldowns

`/penalty add` puts a player on a queue cooldown for a dodge, leaver, false report or a manual
reason. Leave `minutes` empty to use the escalating ladder for that kind. `/penalty revoke` lifts
it. Cooldowns don't change ratings.
