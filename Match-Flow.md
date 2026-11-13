# Match Flow

Every stage has a clock and a defined outcome, so no single player can stall a match. Every match
runs the same flow, the one the server used with Bebot and NeatQueue. The timers and the ban and
pick order come from the active [[Draft Modes|draft mode]]. The values below are the defaults in
the shipped presets. They are starting judgements, not published standards.

To see each stage as players see it, screen by screen, see [[Bot in Action]].

## Stages

| Step | What happens | Clock and fallback |
|---|---|---|
| Queue | Join and Leave buttons, FIFO. Voice isn't required | Blocked by a cooldown or a live match |
| Pop at 12 | Creates a private text channel and lobby voice channel | Queue waits at `max_concurrent_matches` |
| Gather | In the Waiting Room: moved. Anywhere else: DM with invite and Ready button. DMs closed: mention in the lobby channel | Joining the Waiting Room later moves them |
| Ready | Ready button on the board and in the DM | 180 s. A miss brings in the next in queue. No replacement: cancel and requeue |
| Captain vote | Everyone votes for up to two captains, themselves included, from players with 5 completed matches. Most votes wins; rating breaks ties and fills any gap. Two or fewer eligible: no vote | 45 s, or closes early once everyone has voted |
| Player draft | `FSSFFSSFFS`, lower-rated captain first. Last player is assigned | 45 s, then highest rated |
| Team voice | Creates team channels and moves anyone in the lobby voice. Everyone else gets a DM invite | Never blocks the draft |
| Sides | A captain presses Become Hidden King captain or Become Archmother captain. The first press decides both sides | 20 s, then a coin flip |
| Champion draft | The mode's ban and pick order. Hidden King bans and picks first. 🎲 Random takes a champion on purpose | 40 s a turn. A timeout takes a random champion, for bans too |
| Draft summary | Named like "Crimson Wolf", with a GIF from `presets/draft_gifs.json` and GLHF, above the lobby code prompt | |
| Lobby code | A random captain enters it; it's posted with the settings checklist. With automatic lobbies, deadlock-api's bot creates it and a captain presses Start match | 3 min, then the other captain, then cancel |
| Report | Press the team that won, then add the screenshot, and optionally the Deadlock match ID, MVP and key players. With score OCR on, the screenshot is read | 3 h without a report goes to staff |
| Confirm | The other captain confirms, disputes or adds a screenshot | 5 min. Silence confirms |
| Results | First screenshot, the rating table, 🏅 MVP and ⭐ key players, and scoreboard stats go to the results channel. Every screenshot goes to the archive | Effects retry |

The champion draft clock is the default `bebot_2ban` mode's. `dcs_s3_2ban` and
`threeban_1win_2026` run the same flow at 30 s a turn, with their own ban and pick order. See
[[Draft Modes]].

## The match channel

Players can chat freely, and the board stays at the bottom.

- **Pings** sit just above the board. A status change deletes the earlier ones, and so does a new
  lobby host or a repeat staff request. Chat is never deleted.
- **A state change** edits the board if it's the last message. Otherwise a new board is posted at the
  bottom and the old one is deleted.
- **Chat** moves the board once three messages sit below it and chat has been quiet for 5 s, or 20 s
  after the third message if chat doesn't stop. A board that moved mid-click could cost a captain a
  wrong ban, so it doesn't move on every message. The `BOARD_MOVE_*` values in
  `league/services/effects.py` control this.
- **Choices are buttons**, so everything is visible at once. Drafted players and taken champions stay
  in place, greyed out, so nothing shifts under a click. The champion grid has messages of its own
  directly below the board, split evenly over two because Discord allows 40 components per message,
  with Random at the end. They are posted afresh each turn rather than edited, so no "(edited)" tag
  splits the grid. A roster above 55 falls back to dropdowns.

The bot only learns that a message was sent. It doesn't have the Message Content intent, so it
can't read chat.

## Reporting a result

A captain presses the button for the team that won, then attaches the scoreboard screenshot and,
optionally, the Deadlock match ID, the MVP and up to two key players. If the upload in the form
fails, `/submit` does the same thing.

The other captain then has the confirm window to confirm, dispute or add their own screenshot.
Silence confirms, so a losing captain can't stall the result. A dispute goes to staff, who settle it
with `/match rescore` or `/match void`.

Once a result is reported, [[Score OCR]] reads the screenshot and [[deadlock-api|Deadlock API]]
checks the match, when they're on. Either can dispute a result that disagrees, and either can set
the awards. See [[Awards]].

## Leaving early

While the game is on, a captain can report that someone left in the first 5 minutes. If the other
captain agrees, the match is voided with no rating change and the leaver gets a penalty. See
[[Captains and Strikes]].
