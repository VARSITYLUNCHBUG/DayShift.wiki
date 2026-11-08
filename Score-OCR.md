# Score OCR

`scoreocr/` reads Deadlock post-match scoreboard screenshots into structured data: match ID, date,
duration, winner, and each player's name, hero, badge and stats. It is standalone. The bot doesn't
call it yet.

## Install

Its dependencies are in a separate group:

```bash
uv sync --group ocr
```

The text recognizer is the PP-OCRv4 mobile model from PaddleOCR, converted to ONNX (Apache-2.0). See
`scoreocr/assets/NOTICE.txt`.

## Use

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

## Output

```
progress.md                 Start here: totals per phase, and which images to open
results.jsonl, players.csv  All data
survey.txt, survey.csv      What `survey` found
images/<name>_<hash>/       Per image: progress.md, overlay.webp and result.json
```

## Rebuilding templates

`glyphs.npz` and `icons.npz` are built from `tests/fixtures/scoreboard_sample.webp`:

```bash
uv run python -m scoreocr.build_templates
```
