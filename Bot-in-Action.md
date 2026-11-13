# Bot in Action

One whole match, screen by screen, from the queue to the results post. Every screen is real bot
output from a test server. The lobby is twelve fake players from the [[Development]] tools, on the
default `bebot_2ban` mode. The scoreboard is a placeholder image.

For every clock and fallback in one table, see [[Match Flow]].

> These screens were taken before the switch from Elo to OpenSkill, so the ratings show Elo
> numbers, and the captain vote has no 5-match lock. The newer screens are on [[Ratings]],
> [[Awards]], [[Captains and Strikes]], [[Score OCR]] and [[Deadlock API]].

| # | Stage | Clock | If nobody acts |
|---|---|---|---|
| 1 | [Queue](#1-queue) | None | The queue waits for twelve |
| 2 | [Ready check](#2-ready-check) | 180 s | The next in queue replaces anyone missing |
| 3 | [Captain vote](#3-captain-vote) | 45 s | Votes so far count; rating fills the gap |
| 4 | [Player draft](#4-player-draft) | 45 s a pick | The highest-rated player left |
| 5 | [Side claim](#5-side-claim) | 20 s | Coin flip |
| 6 | [Champion draft](#6-champion-draft) | 40 s a turn | A random champion, for bans too |
| 7 | [Draft summary and lobby code](#7-draft-summary-and-lobby-code) | 3 min | The other captain, then cancel |
| 8 | [Game on](#8-game-on) | 3 h | Staff are pinged |
| 9 | [Report and confirm](#9-report-and-confirm) | 5 min to confirm | Silence confirms |
| 10 | [Results](#10-results) | None | None |
| 11 | [Direct messages](#11-direct-messages) | None | None |

## 1. Queue

Players press **Join** in the queue channel. It's first in, first out, and the twelfth player
pops a lobby. Anyone waiting in the Waiting Room voice channel is moved into the lobby
automatically. Voice isn't required to queue.

![The queue at 11 of 12, with Join and Leave](images/bot-in-action/01-queue.png)

## 2. Ready check

The pop opens a private match channel and a lobby voice channel. Everyone presses **Ready** on the
board, or in their DM if they weren't in the Waiting Room. **Request a sub** is open from here
until a result is reported.

![Ready check, 11 of 12 ready, one player still pending](images/bot-in-action/02-ready-check.png)

## 3. Captain vote

Everyone votes for up to two captains, themselves included. Voting again replaces your votes. The
vote closes the moment all twelve have voted. Most votes wins, and rating breaks ties and fills
any gap. Only players with 5 completed matches can be voted for. See [[Captains and Strikes]].

![Captain vote at 6 of 12, with the vote dropdown](images/bot-in-action/04-captain-vote.png)

## 4. Player draft

The vote result is announced, and the captains draft in snake order `FSSFFSSFFS`, lower-rated
captain first. Every player is a button. Drafted players stay in place, greyed out, so nothing
shifts under a click, and the last player is assigned automatically.

![Player draft at the start: two captains, ten players to pick](images/bot-in-action/05-player-draft.png)

![Player draft part-way: drafted players greyed out in place](images/bot-in-action/06-player-draft-mid.png)

## 5. Side claim

With the teams set, each team gets its own voice channel. A captain presses **Become Hidden King
captain** or **Become Archmother captain**, and the first press decides both sides. Hidden King
bans and picks first. Here nobody claimed in time, so a coin flip decided.

![Choose sides, with both rosters and the two claim buttons](images/bot-in-action/07-side-claim.png)

## 6. Champion draft

The board shows the teams, bans, picks and whose turn it is. The champion grid has two messages
of its own directly below it, so it reads as one grid, and ends in 🎲 **Random**. Red buttons ban
and green buttons pick. Taken champions stay in place, greyed out. The grid is posted fresh each
turn rather than edited, so no "(edited)" tag splits it.

![Champion draft, turn 1: Hidden King bans first](images/bot-in-action/08-champion-draft.png)

![Champion draft at pick 6 of 12: 🎲 marks a champion taken with Random](images/bot-in-action/09-champion-draft-mid.png)

## 7. Draft summary and lobby code

The draft gets a name, then both rosters with their champions, the bans, a GIF and GLHF. A random
captain hosts. They create the custom lobby with the settings shown and press **Enter lobby
code**, which opens a short form for the code.

![Draft summary named Noble Stag, with rosters, champions, bans, a GIF and GLHF](images/bot-in-action/10-draft-summary.png)

## 8. Game on

The code is posted for everyone and set as each team voice channel's status. When the game ends, a
captain presses the team that won.

![Game on, with the lobby code and one button per team](images/bot-in-action/11-game-on.png)

![Team voice channels showing the lobby code as their status](images/bot-in-action/12-voice-status.png)

## 9. Report and confirm

The winner button opens a form that needs the scoreboard screenshot. The Deadlock match ID, the
MVP and the key players are optional, and `/submit` is the fallback if the upload fails. The board then waits on the other
captain: **Confirm**, **Add my screenshot** or **Dispute**. Silence confirms after 5 minutes, and
a dispute goes to staff with no rating change.

![Confirm the result, with Confirm, Add my screenshot and Dispute](images/bot-in-action/13-confirm.png)

![Finished: the winning team and its rating change](images/bot-in-action/14-finished.png)

## 10. Results

The results channel gets the winner, the expected chance, each player's rating change and new
rating, both teams' champions, the bans and the first scoreboard screenshot. Every screenshot is
also archived. The current post also marks 🏅 MVP and ⭐ key players, with each player's
scoreboard stats. See [[Ratings]] and [[Awards]].

![Results post with the rating table, champions, bans and the scoreboard](images/bot-in-action/15-results.png)

## 11. Direct messages

Players who aren't in the right voice channel get a DM with a voice invite and a link back to the
match channel. If DMs are closed, the bot mentions them in the match channel instead.

**Match ready.** Sent when the lobby pops, with Ready right in the DM:

![Your match is ready DM, with Join voice, Ready and Open match channel](images/bot-in-action/03-dm-ready.png)

**Teams set.** Sent when the player draft ends, with an invite to their team's voice channel:

![Teams are set DM, with Join team voice and Open match channel](images/bot-in-action/16-dm-teams.png)

**Sub offer.** Sent to someone outside the match when a spot opens. A captain or the leaving
player names them, or the queue is asked in order. Once answered, the DM changes to "You're in"
or "No problem", so its buttons can't be pressed twice. See [[Subs]].

![Can you sub in DM, with I'll sub in and Can't right now](images/bot-in-action/17-dm-sub-offer.png)

**Subbing in.** Sent to a sub who accepted, with an invite to their new team's voice channel:

![You're subbing in DM, with Join voice and Open match channel](images/bot-in-action/18-dm-subbing-in.png)
