# Draft Modes

A draft mode holds every timer, the captain rules, the player draft order and the champion pick/ban
steps. Modes are versioned: saving one always writes a new version, and a live match keeps the
version it started with.

## Shipped presets

They live in `presets/` and load with `manage.py load_presets` (Compose runs it on start).

| Slug | Name | Notes |
|---|---|---|
| `threeban_1win_2026` | 3-ban draft (1win table; Night Shift candidate) | 18 steps, coin flip for first pick. The reference preset |
| `dcs_s3_2ban` | 2-ban draft (DCS Season 3) | 16 steps, coin flip for first pick |
| `bebot_2ban` | 2-ban draft (Bebot flow) | Captain vote, side claim, Hidden King first, Random button |

List them with `/mode list` and switch with `/mode activate slug:<slug>`. New lobbies use the active
mode.

## Format

```yaml
schema_version: 1
slug: threeban_1win_2026
name: "3-ban draft (1win table; Night Shift candidate)"
provenance:
  source: "1win rulebook s6.5.5"
  night_shift_status: candidate_unconfirmed   # confirmed | candidate_unconfirmed | not_night_shift
team_size: 6
ready_check: { seconds: 180, backfill: next_in_queue }
captains:
  selection: top_rating          # top_rating | random | vote
  min_games: 0
  first_pick: lower_rated_captain  # lower_rated_captain | higher_rated_captain | coin_flip
  phase_seconds: 20
  handoff: { requests_per_captain: 2, accept_seconds: 30 }
player_draft: { order: FSSFFSSFFS, seconds: 45, on_timeout: auto_highest_rating }
champion_draft:
  priority: coin_flip            # coin_flip | hidden_king_first
  seconds: 30
  excluded_champion_ids: []
  on_timeout: { ban: skip, pick: auto_random }
  steps:
    - { action: ban, team: first }
    - { action: pick, team: second, count: 2 }
    # ...
lobby_code: { seconds: 180 }
results: { confirm_window_seconds: 300, reminder_minutes: 45, staff_escalation_minutes: 180 }
```

The schema is in `league/domain/mode_schema.py`. Unknown keys are rejected, and a mode that can't
work is refused with a readable error. For example, each team's champion picks must add up to
`team_size`, the player draft order must give each captain the same number of picks, and a voted
captain mode can't allow hand-offs.

Version 1 supports sequential bans and picks, with counts and per-step timers. Simultaneous and
blind steps are rejected until the engine implements them.

## Adding or changing a mode

**Without code.** In the admin, open a mode under Draft mode versions, edit the JSON and save. Then
run `/mode activate slug:<slug>`.

**With the code.** Add a YAML file to `presets/`, using `presets/threeban_1win_2026.yaml` as the
reference, and run `load_presets`.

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
