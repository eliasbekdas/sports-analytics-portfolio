# Rebuilding an NFL Fourth-Down Decision Chart

**A conservative fourth-down chart punts and kicks in short-yardage spots where going for it wins more often. Rebuilt from four seasons of NFL play-by-play, the new chart changes the call on 36% of fourth downs, and following the old one costs an estimated 0.45 to 0.75 wins a season.**

![The rebuilt fourth-down chart](outputs/figures/fig1_fourth_down_chart.png)

## Why it matters

Many staffs still carry a one-page chart for fourth down that was set years ago, when going for it was treated as a gamble. This piece is an illustrative case study: a head coach and ownership want to know whether their legacy chart is still right and, if not, what it has been costing. A coach has seconds to make the call, so the answer has to be a single page they can read on the sideline, plus a number the owner can weigh.

## Data

- **Source:** NFL play-by-play for the 2022-2025 seasons, regular season and playoffs, from the [nflverse-data](https://github.com/nflverse/nflverse-data) releases (CC-BY 4.0), accessed August 25, 2026. 155,579 plays with valid expected-points and win-probability fields, including 16,287 fourth downs. Stored as six compressed parts, `data/raw/nfl_fourth_down_pbp_2022_2025_part1.csv.gz` to `part6`, which the notebook reads and stacks in order (split only to keep each file small; no rows were changed).
- **The legacy chart** is a hypothetical conservative baseline (it goes for it only on 4th and 1 from midfield in). Its rules are written out in the notebook's Section 8.
- **Limitations:** league-average kicker, punter and offense; win probability comes from a model fitted to nflverse's own `wp` column, so it inherits that model's assumptions; very long field goals (64+ yards) and some long-yardage cells have thin samples.

## Method

1. Estimated three inputs from the data: conversion rate by yards to go (69% on 4th and 1, 59% on 4th and 2), field-goal make rate by distance, and where the opponent starts after a punt from each spot. Thin cells are blended with a smooth curve.
2. Fit a win-probability value for every first-down state, then computed the expected win probability of going, kicking and punting at every field position and distance. The chart is set at a tied game early in the second quarter.
3. Grouped the 1,380 states into 59 chart cells and marked 15 as "close" where the options are within about one point of win probability or a 200-game bootstrap can't separate them.
4. Rebuilt the chart under 12 alternative assumptions (other scores and times, expected points instead of win probability, weaker kicking, shorter punts, only the last two seasons). No firm cell changed.
5. Priced every regular-season fourth down from 2022-2025 under both charts at that play's real score and time to estimate the legacy chart's cost.

## Key findings

- The legacy chart says go on 6% of fourth downs; NFL teams actually went on 21%; the new chart says go on 37%.
- The charts disagree on 36% of fourth downs, and 85% of those changes are toward going for it on short yardage.
- Following the legacy chart every time costs an estimated **0.45 to 0.75 expected wins a season** (best single figure 0.58). That assumes the coach always follows it; a staff that already overrides it pays less.

Outputs: the one-page chart (`chart/fourth_down_chart.pdf`), a two-page memo (`memo/decision_memo.pdf`), a workbook with live formulas (`workbook/fourth_down_workbook.xlsx`), 4 figures and 17 tables.

## Reproduce

```bash
pip install -r requirements.txt
cd analysis
jupyter nbconvert --to notebook --execute --inplace fourth_down_chart.ipynb
```

Runs in about a minute. The bootstrap uses a fixed seed (8560), so a fresh run gives the same numbers. The last cell checks every figure quoted in this README and the memo against what the notebook just computed, and ends with "All memo figures verified."

## Files

| Path | What it is |
|---|---|
| `analysis/fourth_down_chart.ipynb` | The full analysis, top to bottom |
| `data/raw/` | The play-by-play extract in six parts (unchanged rows) |
| `data/processed/governed_fourth_downs_priced.csv` | Every fourth down the chart governs, priced under both charts |
| `outputs/tables/`, `outputs/figures/` | Everything the notebook writes |
| `chart/`, `memo/`, `workbook/` | The deliverables |

## AI use

I used Claude (Anthropic) to help write the code and draft the memo, the chart layout and this README. Results were verified by re-running the notebook from a clean environment, by the notebook's sanity checks and final figure check, and by hand checks against the raw data (for example, 839 conversions on 1,207 fourth-and-1 attempts, 69%).
