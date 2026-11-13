# Subs

Any player can press **Request a sub** on the board from the ready check until a result is reported.

## Flows

| Flow | What happens | Clock and fallback |
|---|---|---|
| Sub out, yourself | Opens the slot straight away | The match pauses until the slot is filled |
| Sub out, a teammate | A captain asks for one of their own players or an undrafted one. Not another captain | The other captain approves within 60 s, or the player stays |
| Sub in, named | The leaving player or their captain picks someone, who gets a DM to accept | 45 s to name someone, 60 s for them to accept |
| Sub in, queue | If nobody is named, or the named person says no, the queue is asked in order | 30 s each, and the queue is retried as people join |

## While a sub is pending

- The phase timer is parked and the board hides the phase's buttons, except the result buttons once
  the game is on.
- The sub takes the leaving player's team, captaincy, lobby-host role and result.
- The timer resumes where it stopped, with at least 15 s left.
- If nobody fills the slot in 3 minutes, the match is cancelled with no rating change, and everyone
  except the leaving player goes back into the queue.
- At most 4 requests can be pending at once.

## Penalties

- Subbing yourself out after the ready check, before the game starts, is a dodge.
- Subbing yourself out once the game is on is a leaver, and marks you as having left early.
- During the ready check, when your captain subs you out, or if you cancel the request before it's
  filled, there's no penalty.

Penalties add strikes, which clean matches work back off. See [[Captains and Strikes]].

If a captain subs out and the sub can't captain under the 5-match rule, the teammate with the most
completed matches takes over.

## Staff override

Staff can replace a player directly with `/match sub`. The substitute takes the result.

All of these timers live in the draft mode's `subs` section. See [[Draft Modes]].
