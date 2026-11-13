# Installation

You need Docker with Compose and a Discord server where you can add bots.

## 1. Create the Discord application

1. Open the [Discord Developer Portal](https://discord.com/developers/applications) and create an
   application with a bot user. No privileged intents are needed.
2. Copy the bot token.
3. Invite the bot, replacing `YOUR_APP_ID`:

   ```
   https://discord.com/oauth2/authorize?client_id=YOUR_APP_ID&scope=bot+applications.commands&permissions=281475298741265
   ```

## 2. Configure

Copy `.env.example` to `.env` and fill it in. Never commit `.env`.

| Variable | Required | Notes |
|---|---|---|
| `DISCORD_TOKEN` | Yes | The bot token |
| `DISCORD_GUILD_ID` | Yes | The server the commands are registered in |
| `DJANGO_SECRET_KEY` | Yes | Generate one with the command below |
| `POSTGRES_PASSWORD` | Yes | Use the same password in `DATABASE_URL` |
| `DATABASE_URL` | Yes | Compose overrides the host for its own containers |
| `DEBUG` | No | `false` in production |
| `ALLOWED_HOSTS` | No | Defaults to `localhost,127.0.0.1` |
| `CSRF_TRUSTED_ORIGINS` | Behind a proxy | For example `https://admin.example.com` |
| `BEHIND_TLS_PROXY` | Behind a proxy | `true` when a TLS proxy terminates HTTPS |
| `SECURE_COOKIES` | No | `true` behind TLS, `false` without it |
| `LOG_LEVEL` | No | Defaults to `INFO` |
| `DEADLOCK_API_BASE` | No | Defaults to `https://api.deadlock-api.com` |
| `DEADLOCK_API_KEY` | No | Raises deadlock-api's limits, such as bot-hosted lobbies from 10 an hour per IP. See [[Deadlock API]] |
| `STEAM_WEB_API_KEY` | No | Only for `/link` with a custom profile link (`steamcommunity.com/id/name`) |
| `DEV_FAKE_PLAYERS` | No | Local testing only. See [[Development]] |

```bash
uv run python -c "import secrets; print(secrets.token_urlsafe(50))"
```

## 3. Start it

This builds the image, runs migrations and loads the presets:

```bash
docker compose up -d --build
```

To read report screenshots with [[Score OCR]], build with it instead:

```bash
INSTALL_OCR=true docker compose up -d --build
```

Compose starts four services:

| Service | Role |
|---|---|
| `db` | Postgres 17, bound to `127.0.0.1:55432` |
| `migrate` | Runs `migrate` and `load_presets`, then exits |
| `web` | Django admin and the calibration dashboard on `127.0.0.1:8000` |
| `bot` | The Discord bot |

## 4. Set up the server

In Discord, run `/setup`, optionally with `staff_role:@YourStaffRole`. It creates the queue, Waiting
Room, results and archive channels. It is safe to run again.

## 5. Create an admin login

```bash
docker compose exec web python manage.py createsuperuser
```

Then open `http://127.0.0.1:8000/admin/`. The [[Calibration Dashboard]] is at
`http://127.0.0.1:8000/admin/calibration/`.

## 6. Optional features

All of these are off until staff turn them on, and the bot works without them:

| Feature | Turn it on with | Page |
|---|---|---|
| Score OCR | `INSTALL_OCR=true` at build, then `/ocr mode shadow` or `on` | [[Score OCR]] |
| Automatic lobbies | `/deadlock settings auto_lobby:true` | [[Deadlock API]] |
| Result checks | On by default. `/deadlock settings check_results:false` turns them off | [[Deadlock API]] |
| Steam links | Players run `/link` | [[Deadlock API]] |

## Exposing the admin

The admin binds to localhost only. To reach it from elsewhere, put a TLS reverse proxy in front of
it and set `BEHIND_TLS_PROXY=true`, `SECURE_COOKIES=true` and `CSRF_TRUSTED_ORIGINS`.

## Custom champion emojis

The Bebot hero emojis are listed in `presets/champion_emojis.yaml`. The bot must be in the server
that owns them. Load them with:

```bash
docker compose exec bot python manage.py load_champion_emojis
```
