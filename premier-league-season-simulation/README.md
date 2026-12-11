# Simulating the Rest of a Premier League Season

**At the January 2019 halfway point, Manchester United sat 6th, six points off the top four. Simulating the remaining 171 fixtures 20,000 times puts their top-four chance at about 1 in 40, with 6th the most likely finish. That figure depends mostly on one judgment call: how much to trust the recent run of form.**

![Chance of each final position for Manchester United](outputs/figures/fig1_finishing_distribution.png)

## Why it matters

Mid-season is when clubs decide whether to spend in the January window, and "can we still make the top four?" is the question that drives it. A single confident number is easy to give and easy to be wrong about. This illustrative case study gives a sporting director a probability, a range, and the assumptions that move it, without telling them what to spend.

## Data

- **Source:** 2018-19 Premier League results from the [footballcsv/england](https://github.com/footballcsv/england) archive (public domain, CC0): 209 matches played on or before January 2, 2019, and the 171 fixtures left. Final scores of the remaining matches are deliberately left out.
- **Limitations:** the model only knows goals. It doesn't see injuries, January signings, the December managerial change, fixture congestion, or clubs with nothing left to play for. Every club's strength is held constant until May.

## Method

1. Rated every club's attack and defense from goals scored and conceded per match, plus a home-advantage factor.
2. Checked the match model against the played results: independent Poisson predicts about 21% draws and the league produced 20%, so no draw correction was needed (a Dixon-Coles version is a sensitivity check).
3. Drew a Poisson scoreline for every remaining fixture, kept played results fixed, and ranked the table by points, goal difference, then goals scored. Repeated 20,000 times with seed 6560.
4. Showed convergence: doubling to 40,000 seasons moves the top-four estimate by less than a tenth of a point, and six different seeds agree within a quarter point.
5. Varied each assumption that could plausibly move the answer, with the same seed, so the differences come from the assumption rather than the dice.

## Key findings

- **Top four: about 2.5% (1 in 40).** Relegation: effectively zero; not one simulated season ended in the bottom three under any assumption.
- **Most likely finish: 6th (about 69%)**, and 5th to 7th in 95% of seasons, on about 66 points (usually 60 to 73).
- **The answer is a range, not a number.** Weighting recent matches more raises top four to about 10%; using only the last 10 matches (four straight wins after the managerial change) raises it to about 33%. Home advantage, schedule strength, promoted clubs and the draw model each move it by less than half a point.

Outputs: a two-page memo (`memo/decision_memo.pdf`), 3 figures and 11 tables, including the full finishing-position matrix for all 20 clubs.

## Reproduce

```bash
pip install -r requirements.txt
cd analysis
jupyter nbconvert --to notebook --execute --inplace season_simulation.ipynb
```

Runs in under a minute. Every simulation uses seed 6560, so a fresh run reproduces these numbers exactly. The last cell asserts every figure quoted in this README and the memo.

## Files

| Path | What it is |
|---|---|
| `analysis/season_simulation.ipynb` | The full analysis, top to bottom |
| `data/raw/epl_played.csv`, `data/raw/epl_remaining.csv` | Played results and remaining fixtures at the freeze |
| `data/processed/` | Team strengths and the first 1,000 simulated final tables |
| `outputs/tables/`, `outputs/figures/` | Everything the notebook writes |
| `memo/decision_memo.pdf` | The two-page memo |

## AI use

I used Claude (Anthropic) to help write the code and draft the memo and this README. Results were verified by re-running the notebook from a clean environment, by its sanity checks (every club's finishing probabilities sum to 100%, every position is filled once per season) and final assertion cell, and by hand checks against the raw files (United 6th on 38 points, Chelsea 4th on 44).
