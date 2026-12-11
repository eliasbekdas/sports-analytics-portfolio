# Sports Analytics Portfolio · Elias Bekdas

I'm a graduate student at Fairfield University working on decision-focused sports analytics: taking a question a coach, general manager or front office actually faces, answering it from public data, and saying plainly how much to trust the answer. This repository holds four case studies across the NFL, the Premier League and MLB. Each one is a full analytical package: a notebook that reruns from scratch, the data or a clear pointer to it, the outputs, and the short decision memo a stakeholder would read.

## Showcase pieces

| Piece | The question | What it shows |
|---|---|---|
| [Fourth-down decision chart](fourth-down-decision-chart/) | Is a conservative fourth-down chart still right, and what does it cost? | Win-probability modeling on 155,579 NFL plays, a one-page sideline chart, and a cost estimate of 0.45 to 0.75 wins a season with its uncertainty broken out |
| [Draft pick trade value](draft-pick-trade-value/) | Should a team hold pick #15, trade down or trade up? | A pick-value curve fitted to 16 draft classes, break-even analysis, and why the classic trade chart overprices top picks |
| [Premier League season simulation](premier-league-season-simulation/) | At the halfway point, what are Manchester United's top-four chances? | A Monte Carlo simulator of the remaining 171 fixtures with convergence evidence and a sensitivity analysis on every major assumption |
| [Pitcher durability cohorts](pitcher-durability-cohorts/) | How long do workhorse starters stay available, and what does that mean for an extension? | Cohort base rates from MLB history, survivorship reasoning, and contract terms built from the results |

<p>
<img src="fourth-down-decision-chart/outputs/figures/fig1_fourth_down_chart.png" width="49%">
<img src="premier-league-season-simulation/outputs/figures/fig1_finishing_distribution.png" width="49%">
</p>

## How each folder is laid out

```
<piece>/
├── README.md          what it addresses, data, method, findings, how to reproduce
├── requirements.txt   pinned Python packages
├── analysis/          the notebook (runs top to bottom from a clean start)
├── data/raw/          the input data, as extracted
├── data/processed/    intermediate files the notebook writes
├── outputs/           tables and figures the notebook writes
└── memo/              the decision memo written for the stakeholder
```

## Running a piece

Each piece runs on its own with Python 3.11+:

```bash
cd fourth-down-decision-chart          # or any other piece
pip install -r requirements.txt
cd analysis
jupyter nbconvert --to notebook --execute --inplace *.ipynb
```

Every notebook uses relative paths and a fixed random seed where randomness touches the output. Its last cell checks every number quoted in that piece's README and memo against what the code just produced, so a clean run ends with "All memo figures verified."

## Data and licensing

All data here is public and republished under its license:

| Piece | Source | License |
|---|---|---|
| Fourth-down chart, draft pick value | [nflverse-data](https://github.com/nflverse/nflverse-data) play-by-play and draft picks (draft values mirror Pro-Football-Reference) | CC-BY 4.0 |
| Premier League simulation | [footballcsv/england](https://github.com/footballcsv/england) | CC0 (public domain) |
| Pitcher durability | [Lahman Baseball Database](https://sabr.org/lahman-database/) | CC BY-SA 3.0 |

The clubs' decision scenarios (the Aviators' draft offers, the Marcus Steele extension, the coach's legacy chart) are illustrative case studies. The Aviators and Marcus Steele are fictional.

## AI use

I used Claude (Anthropic) throughout this work: to help write the code, draft the memos and READMEs, and format the documents. Every piece was verified by rerunning it from a clean environment, by the sanity checks built into each notebook, by a final cell that checks every reported number, and by hand checks against the raw data, which are listed in each piece's README.
