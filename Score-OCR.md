# Score OCR

`scoreocr/` reads a Deadlock post-match scoreboard screenshot: the winner, the Deadlock match ID,
the date and duration, and each player's name, hero, K/D/A, souls, damage, healing and badge.

The bot can read every report screenshot with it. It's optional, because its dependencies are
large. With it off, everything else still works: ratings, awards from the report form and from
deadlock-api, and result checks.

## In the bot

Build the image with OCR:

```bash
INSTALL_OCR=true docker compose up -d --build
```

Then choose a mode in Discord with `/ocr mode`. `/ocr status` shows whether it's installed and how
reads have gone.

| Mode | What a read does |
|---|---|
| `off` (default) | Nothing is read |
| `shadow` | Stores the stats and shows them on the results post. Changes nothing else |
| `on` | Also sets the MVP and key players, fills in a Deadlock match ID the captain left blank, and disputes the report if the scoreboard shows the other team won |

`/ocr mode on` and `shadow` are refused when the image was built without OCR.

The read runs after the report, off the board's path, so it never slows a click. A read that fails,
or isn't a scoreboard, is recorded and the result stands without it.

![Player match stats in the admin: each scoreboard row matched to its player, with hero, badge, K/D/A and damage](images/admin/03-match-stats.jpg)

### Matching names

The scoreboard shows in-game names, not Discord names. Each team's six rows are matched to its six
players by name similarity, using:

- the player's Discord name
- their linked Steam name, if they have one (see [[Deadlock API]])
- in-game names a captain or staff has confirmed before, which match exactly

When the match isn't clear-cut, those rows stay unmatched and the match channel gets a
**Match names** button for the captains. Staff can do it later with `/match names`. Every answer is
remembered for next time.

![The Match names notice in the match channel](images/features/05-match-names.png)

### Awards from the scoreboard

In `on` mode, the scoreboard's MVP and two key players become the match's awards when all three
badges read cleanly and each is matched to a player. They replace a captain's picks, but not
deadlock-api's or staff's. See [[Awards]].

## On its own

Its dependencies are in a separate group:

```bash
uv sync --group ocr
```

The text recognizer is the PP-OCRv4 mobile model from PaddleOCR, converted to ONNX (Apache-2.0). See
`scoreocr/assets/NOTICE.txt`.

Survey a folder first, to see what it contains:

```bash
uv run python -m scoreocr survey <folder>
```

Then read every scoreboard in it:

```bash
uv run python -m scoreocr run <folder> --workers 4
```

| Option | What it does |
|---|---|
| `--out <folder>` | Where results go. Defaults to `scoreocr_out` |
| `--workers N` | Parallel processes |
| `--limit N` | Stop after N images |
| `--verify` | Read assists, damage and healing twice and flag disagreements. Slower |
| `--reports all\|flagged\|none` | Which per-image reports to write |

`run` skips images it has already read, by SHA-256, so a large run can stop and restart.

### Output

```
progress.md                 Start here: totals per phase, and which images to open
results.jsonl, players.csv  All data
survey.txt, survey.csv      What `survey` found
images/<name>_<hash>/       Per image: progress.md, overlay.webp and result.json
```

### Rebuilding templates

`glyphs.npz` and `icons.npz` are built from `tests/fixtures/scoreboard_sample.webp`:

```bash
uv run python -m scoreocr.build_templates
```
