# What Is an NFL Draft Pick Worth? Pricing Two Trade Offers

**The classic draft trade chart says dropping from pick #15 to #26 gives up a third of the pick's value. Sixteen draft classes of finished careers say it's about 14%. Built on that gap, a trade-down offer that looks even on the old chart is worth about 18% more than holding the pick.**

![Legacy trade chart vs. the empirical pick-value curve](outputs/figures/fig4_legacy_vs_curve.png)

## Why it matters

Draft-day trades are priced in minutes, and many teams still price them off the "Jimmy Johnson" chart from the early 1990s. That chart makes top picks look far more valuable than they turn out to be. In this illustrative case study, a fictional club (the Aviators) holds #15 and has two offers:

| Option | Give | Get |
|---|---|---|
| Hold | | keep #15 |
| Offer 1: trade down | #15 | #26 + next year's 2nd-rounder (est. #55) |
| Offer 2: trade up | #15 + #79 + next year's 4th (est. #115) | #9 |

## Data

- **Source:** NFL draft picks 2000-2020 with career outcomes, from the [nflverse-data](https://github.com/nflverse/nflverse-data) `draft_picks` release (CC-BY 4.0), which mirrors Pro-Football-Reference draft data; accessed August 25, 2026. Value measure: Pro-Football-Reference weighted career Approximate Value (AV).
- **Legacy chart:** the published Jimmy Johnson point values for picks 1-130, typed in by hand (source in the file header). Used only to show how counterparties likely price.
- **Limitations:** AV is a rough, position-blind summary of a career. The 2016-2020 classes are still mid-career, so the curve uses the 16 finished classes (2000-2015, 4,068 picks). Never-played picks count as 0. Expected values are averages over many drafts, not a forecast for one player.

## Method

1. Fit a smooth pick-value curve (exponential decay with a floor) to the 4,068 mature picks, and compared it with a moving-window average and other forms.
2. Valued each pick in both offers off the curve and discounted next year's picks 45% (a contending team with a two-to-three-year window).
3. Found the break-evens: the discount rate, future-pick slot and scouting conviction that would flip the answer.
4. Re-ran the comparison with other curves, value measures and data windows, and refit the curve on 1,000 bootstrap resamples of the draft classes.

## Key findings

- **Trade down: about +8 AV over holding (18%).** Offer 1 is worth about 53 AV against 45 for keeping #15.
- **Trade up: about −23 AV.** #15 and #79 alone are worth more than #9.
- The trade-down wins at any discount rate below 75% a year, and still wins if next year's second-rounder falls as late as #127.
- Trade down came out ahead in all 1,000 bootstrap resamples, and the ranking (trade down, hold, trade up) held under every alternative curve, value measure and data window.
- The case for holding is scouting, not math: it only wins if the best player available at #15 is rated like a top-4 pick.

Outputs: a one-page decision memo (`memo/decision_memo.pdf`), 4 figures and 14 tables.

## Reproduce

```bash
pip install -r requirements.txt
cd analysis
jupyter nbconvert --to notebook --execute --inplace draft_pick_value.ipynb
```

Runs in a few seconds. The bootstrap uses a fixed seed (6560). The last cell checks every figure quoted in this README and the memo against what the notebook just computed.

## Files

| Path | What it is |
|---|---|
| `analysis/draft_pick_value.ipynb` | The full analysis, top to bottom |
| `data/raw/historical_draft_outcomes.csv` | 21 draft classes with career outcomes |
| `data/raw/legacy_chart_jimmy_johnson.csv` | The legacy chart's point values |
| `data/processed/draft_outcomes_av_filled.csv` | The cleaned data the curve is fit on |
| `outputs/tables/`, `outputs/figures/` | Everything the notebook writes |
| `memo/decision_memo.pdf` | The one-page recommendation |

## AI use

I used Claude (Anthropic) to help write the code and draft the memo and this README. Results were verified by re-running the notebook from a clean environment, by the notebook's sanity checks (the full curve adds up to a real draft class) and final figure check, and by hand checks (for example, 50.07 × e^(−0.01625 × 14) + 5.51 = 45.4 AV for pick #15).
