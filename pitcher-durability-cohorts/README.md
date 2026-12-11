# How Long Do Workhorse Starters Stay Available? A Cohort Risk Brief

**Roughly 70 to 78% of comparable starting pitchers gave a full season the year after a heavy workload. Only about a third to a half did it three years running. A multi-year extension is a bet on that run, not on next season, so the contract should guarantee three years and tie the rest to innings actually thrown.**

![Historical availability of comparable starters, by cohort](outputs/figures/fig1_availability_by_cohort.png)

## Why it matters

Long contracts for starting pitchers are some of the biggest bets a front office makes, and the usual argument ("he's been durable") looks backward. This illustrative case study asks a better question for a fictional 31-year-old starter, Marcus Steele, coming off three straight 200-inning seasons: how often did pitchers who looked like him keep giving their club a full season, one, two and three years out? It is a base rate for comparable pitchers, not a medical prediction for one.

## Data

- **Source:** MLB starter-seasons 1990-2020 (20+ starts, ages 22-40; 3,460 rows) from the [Lahman Baseball Database](https://sabr.org/lahman-database/) via [cdalzell/Lahman](https://github.com/cdalzell/Lahman), licensed CC BY-SA 3.0 (Sean Lahman); the extract here is shared under the same license. Accessed August 25, 2026.
- **The subject pitcher** is a fictional composite supplied with the original case study (`data/raw/subject_pitcher_history.csv`, six seasons). He is not a real player.
- **Limitations:** innings are the only availability signal, so an injury, a demotion and a retirement look the same. Seasons before the shortened 1994, 1995 and 2020 seasons are left out of the outcomes. Every pitcher in the data already survived to his early thirties as a starter, which leans the rates optimistic about the back years of a deal.

## Method

1. Defined "available" as 150 or more innings the following season (about a full season with a few missed starts, given his 213-inning average).
2. Built four comparison cohorts matched to his profile in different ways: standard (213 seasons), workload history (116), strict (65) and broad (699).
3. Measured the share that reached 150 innings the next season, the next two seasons and the next three.
4. Moved each cohort criterion through its defensible range to see which one moves the rate most, and tested other definitions of "available."

## Key findings

| Cohort | Next season | Next 2 seasons | Next 3 seasons |
|---|---|---|---|
| Standard (ages 29-33, 198-238 IP) | 74% | 53% | 37% |
| Workload history (190+ IP each of last 3) | 78% | 58% | 38% |
| Strict (ages 30-32, 200+ IP two years running) | 78% | 67% | 52% |
| Broad (ages 28-34, 180+ IP) | 70% | 48% | 32% |

- The cohorts agree on next season and separate over two and three years. In every one, the share giving a full season every year falls off quickly.
- The definition of "available" matters more than any cohort choice: in the standard cohort 99% pitched in the majors the next year, 85% threw 100+ innings, and about 60% threw 180+.
- Heavier seasons came with higher availability, not lower (52% for same-age starters with 150-190 innings). That reads as selection, since teams give 220 innings to the pitchers they trust most, not as proof that innings are safe.

Outputs: a two-page risk memo (`memo/decision_memo.pdf`), 1 figure and 6 tables.

## Reproduce

```bash
pip install -r requirements.txt
cd analysis
jupyter nbconvert --to notebook --execute --inplace pitcher_durability.ipynb
```

Runs in a few seconds and uses no randomness. The last cell checks every figure quoted in this README and the memo against what the notebook just computed.

## Files

| Path | What it is |
|---|---|
| `analysis/pitcher_durability.ipynb` | The full analysis, top to bottom |
| `data/raw/pitcher_comparable_seasons.csv` | Lahman starter-seasons with prior- and next-year workload |
| `data/raw/subject_pitcher_history.csv` | The fictional subject's six seasons |
| `data/processed/` | The prepared seasons and each cohort |
| `outputs/tables/`, `outputs/figures/` | Everything the notebook writes |
| `memo/decision_memo.pdf` | The two-page risk brief |

## AI use

I used Claude (Anthropic) to help write the code and draft the memo and this README. Results were verified by re-running the notebook from a clean environment, by its sanity checks (no short outcome seasons, every cohort at least 50 seasons, multi-year rates below one-year rates) and final figure check, and by hand checks in the raw file (the standard cohort is 213 rows, 158 of them with 150+ next-season innings, or 74%).
