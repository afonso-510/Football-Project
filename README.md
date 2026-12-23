# Bayer Leverkusen 2023/24: how to win the Bundesliga without losing

An analysis of Bayer Leverkusen's unbeaten 2023/24 Bundesliga season using StatsBomb event data.

**Question:** what explains the unbeaten season? Shot volume, chance quality or finishing?

## Key findings

- **Dominant and consistent.** Leverkusen took 18.3 shots per match and allowed 8.6, and created more xG than the opponent in 29 of 34 matches.
- **Stronger at home, still clear away.** xG difference of +1.60 per match at home and +1.04 away, with identical records (14W 3D 0L) in both.
- **Good chances, everywhere.** 0.117 xG per shot both home and away; opponents were kept to low-quality shots.
- **Finishing above expectation.** 89 goals from 72.7 xG (about +13 excluding own goals), spread across the squad: 16 different players scored.
- **Solid defence and late goals.** 24 goals conceded from 27.8 xG, 16 clean sheets, and 22 goals from the 75th minute onwards.

![Goals vs xG, home and away](figures/team_goals_vs_xg.png)

![Shot volume vs shot quality](figures/players_volume_vs_quality.png)

## Contents

The notebook [`leverkusen23_24.ipynb`](leverkusen23_24.ipynb) is organised as follows:

1. **Setup**
2. **Data:** Leverkusen's 34 league matches and all their events
3. **Helper functions:** minutes played from lineup data (substitutions, positional changes, red cards)
4. **The team:** home, away and home vs away (shots, xG, results, draws and key matches)
5. **The players:** goals vs xG and per-90 metrics
6. **Conclusions**
7. **Limitations**

## Data

[StatsBomb Open Data](https://github.com/statsbomb/open-data), accessed with [`statsbombpy`](https://github.com/statsbomb/statsbombpy). The open data includes only Leverkusen's 34 league matches from 2023/24, not the full Bundesliga.

Data provided by StatsBomb.
<img src="figures/HudlStatsbomb_Python.svg" alt="Hudl StatsBomb" width="200">

## How to run

```bash
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt   # Windows
```

Then open the notebook, select the `.venv` kernel and run all cells. Loading the events of all 34 matches takes about a minute.

## Limitations

- Only Leverkusen's matches are available, so comparisons with the rest of the league are not possible.
- xG values are StatsBomb's model and include penalties.
- One season is a small sample for individual finishing; goals minus xG should not be read as a stable skill measure.
- The analysis covers shooting only; chance creation (passes, xA) and defensive actions are not included.

## Author

Afonso Silva
