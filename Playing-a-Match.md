# Playing a Match

Every step has a timer, so nobody can stall a match. The timers below are the defaults; staff can
change them.

## 1. Queue

Press **Join** in the queue channel, and **Leave** to drop out. You don't need to be in voice.

When 12 players are in, the bot opens a private text channel such as `match-12`, and a voice
channel called **Match 12 · Lobby**.

**Priority list.** The queue is first come, first served. `/prio` shows your place, only to you:
*"You're #1 of 11 on the priority list, waiting since 22 minutes ago."* If you leave the queue,
your place is held for 3 minutes. Join again before then and you keep it.

## 2. Ready check (3 minutes)

You get a **Ready Up** DM with Join voice, **Ready** and Open match channel. If you're sitting in
the Waiting Room voice channel, you're moved to the lobby voice instead.

- Press **Ready** in the DM or on the board. The DM changes to *"✅ You're ready"*.
- The ping in the match channel only names players who haven't readied yet.
- Miss it and the bot looks for a replacement from the queue: *"Finding new player."* If nobody is
  found in 2 minutes, the match is cancelled and everyone who readied goes back to the front of
  the queue.

Missing a ready check gives you a strike and a short cooldown. See [[Captains and Strikes]].

## 3. Captains (45 seconds)

Everyone votes for up to two captains, themselves included. Only players with 5 completed matches
and fewer than 3 strikes can be voted for. Most votes wins, and rating breaks ties.

Some servers skip the vote and pick captains by experience and rating instead.

## 4. Player draft (45 seconds a pick)

Captains take turns picking players, lower-rated captain first, in the order
`1 2 2 1 1 2 2 1 1 2`. If a captain runs out of time, the highest-rated player left is picked for
them. The last player is assigned.

Once teams are set, each team gets a voice channel such as **Match 12 · Kestrel's Team**. Anyone in
the lobby voice is moved; everyone else gets a **Teams picked** DM with the invite.

## 5. Coinflip (20 seconds)

A coinflip picks one captain, who chooses a side and an order in one press:

| | Pick 1 | Pick 2 |
|---|---|---|
| **Hidden King** | Hidden King · Pick 1 | Hidden King · Pick 2 |
| **Archmother** | Archmother · Pick 1 | Archmother · Pick 2 |

**Pick 1** bans and picks first. No choice in time, and one is made at random.

## 6. Champion draft (40 seconds a turn)

Captains ban and pick heroes in this order, where B is a ban and P a pick:

`B1 B2 B1 B2 P1 P2 P2 P1 P2 P1 B2 B1 P2 P1 P1 P2 P1 P2`

- **🎲 Random** takes a random hero on purpose.
- A turn that runs out takes a random hero, for bans too.
- When the draft is done, the bot posts both teams' heroes, a GIF and GLHF.

## 7. Lobby code (3 minutes)

One captain hosts a custom game in Deadlock and enters its lobby code with **Enter lobby code**. The
code and the lobby settings are posted in the match channel. If the host doesn't enter one in time,
the other captain is asked, and then the match is cancelled.

Some servers have the bot host the lobby itself. Then a captain just presses **Start match**.

## 8. Report the result

After the game, a captain presses the button for the team that won and adds the scoreboard
screenshot. They can also add the Deadlock match ID, the MVP and up to two key players. If the
button fails, `/submit` does the same.

The other captain then has 5 minutes to **Confirm**, **Dispute** or add their own screenshot. No
answer counts as confirmed. A dispute goes to staff, who decide the result.

Results, rating changes and awards are posted in the results channel. The match channel closes a
few minutes later (3 by default).

## The match channel

- Chat freely. The board always stays at the bottom, and moves down once chat settles.
- Choices are buttons. Taken players and heroes stay in place, greyed out, so nothing shifts under
  your click.
- Each team's heading shows its chance to win. It's for information only.

## Direct messages

The bot DMs you when something needs you: **Ready Up**, **Teams picked**, **Can you sub in?** and
**You're subbing in**. If your DMs are closed, you're mentioned in the match channel instead, so
it's worth allowing DMs from server members.

## Scrims

Staff can run a scrim draft in any channel with `/startdraft`. Players press **Become Captain** to
claim a side, and the champion draft runs as above. Scrims aren't rated.
