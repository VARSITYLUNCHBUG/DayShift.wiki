# Captains and Strikes

Two rules from the community: newcomers can't be voted captain as a troll pick, and dodging costs
more each time but can be played off.

## Captains need 5 completed matches

Only players with 5 completed matches in this server, across seasons, can be voted captain.
Voided matches and matches you subbed out of don't count. A player carrying 3 or more strikes can't
captain either.

![Captain vote: players under 5 matches show 🔒 and their count, and only eligible players are in the dropdown](images/features/01-captain-vote-locked.png)

- Players who can't captain show 🔒 and their count, and can't be voted for.
- With two or fewer eligible players in a lobby, the vote is skipped. Those players captain, and any
  gap is filled by whoever has the most completed matches.
- If a captain subs out and the sub can't captain, the teammate with the most completed matches
  takes over. The sub joins as a normal player.
- `/stats` shows whether a player can captain, or how many matches they still need.

Staff can override the rule for anyone:

| Command | What it does |
|---|---|
| `/captain allow @player reason` | Can captain whatever their games and strikes |
| `/captain bar @player reason` | Can't captain |
| `/captain clear @player reason` | Back on the normal rule |

Both numbers are in the draft mode's `captains` section:

```yaml
captains: { vote_seconds: 45, min_games: 5, max_strikes: 3 }
```

## Strikes

Each offence adds strikes, and the cooldown comes from the kind's ladder: one rung higher for every
strike the player already carries, from any kind.

| Kind | Strikes | Cooldown by rung, in minutes |
|---|---|---|
| Missed ready check | 1 | 5, 15, 60, 180, 720 |
| Dodge | 2 | 60, 360, 1440, 4320, 10080 |
| Leaver | 3 | 120, 720, 2880, 10080 |
| False report | 3 | 1440, 4320, 10080 |

Strikes come off in two ways:

- every 3 clean completed matches
- every 14 days without an offence

The player is told when a strike comes off. The queue's refusal and `/stats` say how far they are
from the next one.

![The queue's refusal: the cooldown, the strike count and what removes the next one](images/features/08-dodge-refusal.png)

### What counts as a dodge

| Situation | Penalty |
|---|---|
| Subbing yourself out during the ready check | None |
| Subbing yourself out after the ready check, before the game starts | Dodge |
| Your captain subs you out | None |
| Cancelling your sub request before it's filled | None |
| Subbing yourself out once the game is on | Leaver |

### Worked out from the facts

Strikes aren't a stored counter. They are worked out each time from penalties, completed matches
and staff changes, so voiding a match also takes back the clean game it counted for.

- `/penalty add` gives a cooldown by hand. Leave `minutes` empty to use the ladder.
- `/penalty revoke` lifts a cooldown and removes its strikes, unless `keep_strikes` is set.
- `/penalty strikes @player delta reason` adds or removes strikes by hand.

![Penalties in the admin: a dodge whose strikes were kept, and a leaver penalty whose strikes were waived](images/admin/07-penalties.jpg)

All the numbers are in each server's `penalty_policy`, editable in the admin. They are starting
judgements.

## Early leaves

While the game is on, a captain can press **Someone left in the first 5 min** and pick who.

![The board after a captain reports an early leave, with Agree: void and Disagree for the other captain](images/features/06-early-leave.png)

- If the other captain agrees, the match is voided with no rating change. The leaver gets a leaver
  penalty and stays out of the queue, and everyone else goes back in.
- A disagreement, or no answer in 2 minutes, goes to staff, who can void it with
  `/match early_leave`.
- Reports are open for 20 minutes after the lobby code is posted, or after the bot's lobby starts.

![Early leaves in the admin: who reported, who left and how it was settled](images/admin/08-early-leaves.jpg)

These timers are in the draft mode's `results` section: `early_leave_minutes` (5),
`early_leave_report_minutes` (20) and `early_leave_answer_seconds` (120).

## Left early

**Left early** is marked on a player's match record when they:

- sub out once the game is on
- leave early, as above
- show as abandoning in deadlock-api's match data

An abandon inside the first 5 minutes is put to staff.

![A voided match's roster in the admin, with the leaver marked Left early](images/admin/09-match-roster.jpg)
