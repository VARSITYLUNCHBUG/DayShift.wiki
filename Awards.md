# Awards

Deadlock's scoreboard marks one MVP and two key players. The bot gives them a slightly bigger share
of their team's rating change, after placement and within a cap. See [[Ratings]].

## Where awards come from

There are four sources. A later one replaces an earlier one only if it ranks at least as high:

| Rank | Source | When it applies |
|---|---|---|
| 1 | **The report form** | Optional MVP and Key players pickers. The confirming captain's picks replace the reporter's |
| 2 | **[[Score OCR]]** | When it reads all three badges cleanly and has matched each to a player |
| 3 | **[[Deadlock API]]** | From the game's own MVP ranking (`mvp_rank` 1 to 3), when all three are linked players |
| 4 | **Staff** | `/match awards`. Nothing replaces a staff decision except staff |

Awards never cause a dispute.

Before the result is final, awards are only recorded, and the result is rated with them. After,
they go through the same refold as a rescore, and the results post is edited in place.

![Results post: rating changes, 🏅 MVP, ⭐ key players, and each player's hero, K/D/A and damage](images/features/04-results-awards.png)

`/match awards match_id mvp key1 key2` sets them by hand, with a preview and Confirm. `clear`
removes them.

## MVP farming

A player whose MVP rate, over 20 or more rated matches, is more than twice what chance gives
(1 in 12) keeps playing normally but gets no award share until the rate drops back. Staff are
pinged the first time.

The freeze is worked out from the same history on every replay, so a later award correction can
lift one or add one. The values are `farming_min_games`, `farming_ratio` and `mvp_expected` in the
season's parameters.

## Do awards mean anything?

The [[Calibration Dashboard]] and `rating_calibration` compare how award holders do in their next 5
matches against the rating's own prediction, next to everyone else.

- If award holders keep beating the prediction, awards carry skill the rating hasn't caught yet,
  and the share could grow a little.
- If the interval spans zero, there's no evidence either way. Keep the share small, or set the
  multipliers to 1 to turn awards off.

![The dashboard's award check, frozen award shares, awards by source and the most MVPs](images/admin/02-calibration-awards.jpg)
