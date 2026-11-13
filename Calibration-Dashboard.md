# Calibration Dashboard

The rating values are judgement, not measured. The dashboard shows how well they predict results,
so they can be checked and tuned.

It's at `/admin/calibration/`, behind the Django staff login. The admin header's **View site** link
goes there.

![The calibration dashboard: rated matches, Brier score, log loss, side and favourite win rates, and the calibration chart](images/admin/01-calibration.jpg)

## What it shows

For each season:

- **Brier score and log loss**, against always saying 50%. Lower is better.
- **A calibration chart**: predicted chance against how often it came true, in 10% bands, with 95%
  intervals. Dots near the dashed diagonal mean the predictions are honest.
- **The favourite's and Hidden King's win rates.** A Hidden King rate near 50% means no side bias.
- **Placement**: how many players are still in it, and the spread of uncertainty (sigma).
- **Whether awards mean anything**: how award holders do in their next 5 matches against the
  prediction, next to everyone else. See [[Awards]].
- **Whose award share is frozen** for MVP farming, and how many players left a game early.
- **Awards by source, the most MVPs, score OCR reads and deadlock-api checks.**

With few games the numbers are noisy. At 200 matches a side check is good to about ±7 points, so
act only on large, consistent differences.

## Comparing parameters

Paste candidate parameters as JSON, such as `{"beta": 3.5}`, and press **Show** to see what they
would have done. Every number is replayed in memory, so nothing is written.

## From the command line

The same report, in the terminal:

```bash
uv run python manage.py rating_calibration
```

Compare candidate parameters without writing anything:

```bash
uv run python manage.py rating_calibration --params '{"beta": 3.5}'
```

Run a synthetic league of 300 matches, averaged over `--seeds` runs (6 by default):

```bash
uv run python manage.py rating_calibration --simulate 300
```

`--season <id>` picks a season other than the open one.
