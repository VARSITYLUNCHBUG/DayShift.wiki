# Match Flow

Every stage has a clock and a defined outcome, so no single player can stall a match. All timers and
the draft order come from the active [[Draft Modes|draft mode]]. The values below are the defaults
in the shipped presets. They are starting judgements, not published standards.

## Stages

| Step | What happens | Clock and fallback |
|---|---|---|
| Queue | Join and Leave buttons, FIFO. Voice isn't required | Blocked by a cooldown or a live match |
| Pop at 12 | Creates a private text channel and lobby voice channel | Queue waits at `max_concurrent_matches` |
| Gather | In the Waiting Room: moved. Anywhere else: DM with invite and Ready button. DMs closed: mention in the lobby channel | Joining the Waiting Room later moves them |
| Ready | Ready button on the board and in the DM | 180 s. A miss brings in the next in queue. No replacement: cancel and requeue |
| Captains | Two highest Elo. Keep or Hand off | 20 s, then the originals stand |
| Hand-off | Up to 2 requests per team. The replacement must accept in 30 s | A decline or timeout uses a request |
| Player draft | `FSSFFSSFFS`, lower-rated captain first. Last player is assigned | 45 s, then highest rated |
| Team voice | Creates team channels and moves anyone in the lobby voice. Everyone else gets a DM invite | Never blocks the draft |
| Champion draft | Coin flip for first pick, random sides, then the mode's steps | 30 s. A ban skips, a pick is random |
| Lobby code | A random captain enters it; it's posted with the settings checklist | 3 min, then the other captain, then cancel |
| Report | Press the team that won, then add the screenshot and optional Deadlock match ID | 3 h without a report goes to staff |
| Confirm | The other captain confirms, disputes or adds a screenshot | 5 min. Silence confirms |
| Results | First screenshot and the Elo table go to the results channel. Every screenshot goes to the archive | Effects retry |

## The Bebot flow

The `bebot_2ban` mode keeps the flow the server used with Bebot and NeatQueue. Turn it on with
`/mode activate slug:bebot_2ban`.

| Step | What changes |
|---|---|
| Captains | Once all 12 are ready, everyone votes for up to two captains, themselves included. Most votes wins; Elo breaks ties and fills any gap. 45 s, closing early once everyone has voted. No hand-offs |
| Sides | After the player draft, a captain presses Become Hidden King captain or Become Archmother captain. The first press decides both sides. 20 s, then a coin flip |
| Champion draft | Bebot's 16-step, 2-ban order. Hidden King bans and picks first. 40 s a turn, and a timeout takes a random champion for bans too. 🎲 Random takes one on purpose |
| Draft summary | Named like "Crimson Wolf", with a GIF from `presets/draft_gifs.json` and GLHF, above the lobby code prompt |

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
  in place, greyed out, so nothing shifts under a click. The champion grid takes 25 buttons on the
  board and up to 30 in a second message, because Discord allows 40 components per message. A
  roster above 55 falls back to dropdowns.

The bot only learns that a message was sent. It doesn't have the Message Content intent, so it
can't read chat.

## Reporting a result

A captain presses the button for the team that won, then attaches the scoreboard screenshot and,
optionally, the Deadlock match ID. If the upload in the form fails, `/submit` does the same thing.

The other captain then has the confirm window to confirm, dispute or add their own screenshot.
Silence confirms, so a losing captain can't stall the result. A dispute goes to staff, who settle it
with `/match rescore` or `/match void`.
