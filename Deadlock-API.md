# Deadlock API

[deadlock-api.com](https://deadlock-api.com) is a community-run API for Deadlock match data. It's
unofficial, so everything on this page falls back to the manual flow when it fails.

The client is `league/integrations/deadlock_api.py`. `DEADLOCK_API_KEY` is optional and raises its
limits. Staff manage it with `/deadlock settings` and `/deadlock status`.

## Steam links (optional)

Linking lets the bot check results against the game's own data and match scoreboard names to
players.

| Command | What it does |
|---|---|
| `/link account` | Link a Steam profile link, SteamID64 or friend code. Shows the Steam name to confirm |
| `/unlink` | Remove your link |
| `/deadlock unlink @player` | Staff: remove anyone's link |

- Custom profile links (`steamcommunity.com/id/name`) need `STEAM_WEB_API_KEY`.
- One Steam account per player, and one player per account.
- A link becomes verified the first time deadlock-api shows that account on the player's own team.

![Players in the admin, with their Steam account, Steam name and when the link was verified](images/admin/05-players-steam.jpg)

## Result checks

On by default. When a match has a Deadlock match ID, from the bot's lobby, a captain's report or
the scoreboard, the bot fetches its metadata once a result is reported. deadlock-api only has a
custom match after someone's game client sends it in, so a miss is retried for about four hours.

| deadlock-api shows | What happens |
|---|---|
| The other team won | An unconfirmed result goes to disputed; a confirmed one pings staff |
| A linked player on the other team, or none of the linked players | Staff are pinged |
| Everything agrees | Links are verified, and the game's MVP and key players become the awards when all three are linked players |

Nothing is overturned automatically.

- `/deadlock check match_id deadlock_match_id` sets or corrects a match's Deadlock ID and checks it at
  once.
- Awards from deadlock-api replace a captain's picks and the scoreboard's, but never staff's. See
  [[Awards]].
- When there was no scoreboard read, the results post shows each linked player's hero, K/D/A and
  damage from the API.

![API match checks in the admin: the Deadlock match ID, attempt, status and the API's winner](images/admin/04-api-checks.jpg)

## Automatic lobbies

Off by default. Turn them on with:

```
/deadlock settings auto_lobby:true region:<region>
```

When the champion draft ends, deadlock-api's bot creates the custom lobby and the bot posts the
code. Players join and sit on their side, then a captain presses **Start match** on the board.

![The board with a bot-hosted lobby code and the Start match button](images/features/03-bot-lobby.png)

- The bot leaves the lobby 15 minutes after creating it, whatever the lobby is doing, so start
  within that window.
- If the lobby can't be made, the host gets the usual prompt to create one and enter the code.
- Once the match starts, its Deadlock match ID is fetched, so the result can be checked without
  anyone typing it.
- Without an API key, deadlock-api allows 10 lobbies an hour from one IP.

## Before relying on it

The lobby start uses the party ID from creation as the lobby ID. Confirm this with one real lobby,
and check that the bot's lobby can be joined and started as described.
