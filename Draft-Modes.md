# Draft Modes

Every match runs the same flow: a captain vote, the player draft, a side claim, then the champion
draft with Hidden King banning and picking first. See [[Match Flow]]. The flow itself isn't
configurable. A draft mode sets only the timers, the team size, the player draft order, the
champion ban and pick steps and any excluded champions.

Modes are versioned: saving one always writes a new version, and a live match keeps the version it
started with.

## Shipped presets

They live in `presets/` and load with `manage.py load_presets` (Compose runs it on start).

| Slug | Name | Champion draft |
|---|---|---|
| `bebot_2ban` (default) | 2-ban draft (Bebot flow) | Bebot's 16-step, 2-ban order, 40 s a turn. The reference preset |
| `dcs_s3_2ban` | 2-ban draft (DCS Season 3) | The same 16 steps, 30 s a turn |
| `threeban_1win_2026` | 3-ban draft (1win table; Night Shift candidate) | The 1win 18-step table, 3 bans a team, 30 s a turn |

List them with `/mode list` and switch with `/mode activate slug:<slug>`. New lobbies use the active
mode.

## Format

```yaml
schema_version: 1
slug: bebot_2ban
name: "2-ban draft (Bebot flow)"
provenance:
  source: "Bebot simpleDraft order"
  night_shift_status: not_night_shift   # confirmed | candidate_unconfirmed | not_night_shift
team_size: 6
ready_check: { seconds: 180, backfill: next_in_queue }
captains: { vote_seconds: 45, min_games: 5, max_strikes: 3 }
player_draft: { order: FSSFFSSFFS, seconds: 45, on_timeout: auto_highest_rating }
champion_draft:
  side_seconds: 20               # the side claim, then a coin flip
  seconds: 40                    # a turn; a step can set its own `seconds`
  excluded_champion_ids: []
  steps:
    - { action: ban, team: first }
    - { action: ban, team: second }
    - { action: pick, team: first }
    - { action: pick, team: second, count: 2 }
    # ...
lobby_code: { seconds: 180 }
results: { confirm_window_seconds: 300, reminder_minutes: 45, staff_escalation_minutes: 180 }
```

In the steps, `first` is the Hidden King team and `second` is Archmother. A timed-out ban or pick
takes a random champion, and 🎲 Random is always on the board. Neither is a setting.

`player_draft.on_timeout` is `auto_highest_rating` or `auto_random`. An optional `subs` section
holds the sub timers. See [[Subs]].

`captains.min_games` is how many completed matches a player needs to be voted captain, and
`captains.max_strikes` is the strike level that stops them. `results` can also set
`early_leave_minutes` (5), `early_leave_report_minutes` (20) and `early_leave_answer_seconds` (120).
See [[Captains and Strikes]].

The schema is in `league/domain/mode_schema.py`. Unknown keys are rejected, and a mode that can't
work is refused with a readable error. For example, each team's champion picks must add up to
`team_size`, and the player draft order must give each captain the same number of picks.

Version 1 supports sequential bans and picks, with counts and per-step timers. Simultaneous and
blind steps are rejected until the engine implements them.

## Adding or changing a mode

**Without code.** In the admin, open a mode under Draft mode versions, edit the JSON and save. Then
run `/mode activate slug:<slug>`.

**With the code.** Add a YAML file to `presets/`, using `presets/bebot_2ban.yaml` as the reference,
and run `load_presets`.

## Champions

In the admin, add a row under Champions using the hero ID from the
[Deadlock API](https://api.deadlock-api.com/v1/assets/heroes?only_active=true). Or run
`/roster sync`, which shows the differences and asks before applying them.

Disable champions rather than deleting them. New lobbies use the change; live matches keep the pool
they started with.

## Night Shift's turn order

`threeban_1win_2026` is a labelled candidate. Night Shift's 6v6 play, three bans per team and two
opening ban rounds are confirmed, but its exact turn order is not. If a #62 or #63 VOD shows a
different order, publish a new version and set `night_shift_status: confirmed`. The board drops its
"unconfirmed" note by itself.
