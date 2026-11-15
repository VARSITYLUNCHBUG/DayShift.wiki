# Captains and Strikes

## Who can captain

You can be voted captain once you have **5 completed matches** in this server and fewer than
**3 strikes**. Voided matches, and matches you subbed out of, don't count.

- Players who can't captain yet show 🔒 and their match count in the vote.
- If two or fewer players in a lobby can captain, there's no vote: they captain, and anyone missing
  is filled by most completed matches.
- If a captain subs out and their sub can't captain, the teammate with the most completed matches
  takes over.
- `/stats` shows whether you can captain, or how many matches you still need.

## Strikes and cooldowns

Missing a ready check, dodging, leaving or a false report gives you strikes and a queue cooldown.
The more strikes you already carry, the longer the cooldown.

| Offence | Strikes | Cooldown: first, then each step up |
|---|---|---|
| Missed ready check | 1 | 5 min, 15 min, 1 h, 3 h, 12 h |
| Dodge | 2 | 1 h, 6 h, 1 day, 3 days, 7 days |
| Leaver | 3 | 2 h, 12 h, 2 days, 7 days |
| False report | 3 | 1 day, 3 days, 7 days |

A strike comes off for every **3 clean completed matches**, and for every **14 days** without an
offence. The bot tells you when one comes off. If you try to join while on cooldown, the queue tells
you how long is left and what removes your next strike. `/stats` shows the same.

For what counts as a dodge or a leave when you sub out, see [[Subs]].

## Someone left early

If a player leaves in the **first 5 minutes** of the game, a captain can press
**Someone left in the first 5 min** and pick who. This is open for 20 minutes after the lobby code
is posted.

- If the other captain agrees, the match is voided with no rating change. The leaver gets a leaver
  penalty, and everyone else goes back in the queue.
- If they disagree, or don't answer in 2 minutes, staff decide.
