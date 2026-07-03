# IPL-player-analytics
# IPL Player Performance Analytics

Analysis of 17 seasons of IPL data (2008–2024) covering 1,095 matches and 260,000+ deliveries, exploring batting, strike rate, and bowling performance trends.

## Dataset
Source: [IPL Complete Dataset 2008-2024](https://www.kaggle.com/datasets/patrickb1912/ipl-complete-dataset-20082020) (Kaggle)
- `matches.csv` — 1,095 matches, match-level summary
- `deliveries.csv` — 260,920 rows, ball-by-ball detail

## Key Steps
- Cleaned inconsistent team names across seasons (e.g. Delhi Daredevils → Delhi Capitals)
- Computed batting strike rate (excluding wides from balls faced)
- Segmented bowling performance by match phase (Powerplay / Middle / Death overs)

## Key Insights
1. Virat Kohli leads all-time run scoring (8,014 runs), ~1,200 ahead of second place.
2. None of the top 10 all-time run scorers rank in the top 10 strike rates — signaling a shift toward power-hitters in recent seasons.
3. Spin bowlers (Narine, Kumble, Ashwin, Muralitharan) dominate death-over economy, contrary to the assumption that pace bowlers control the death overs.

## Charts
![Top Run Scorers](images/top_run_scorers.png)
![Strike Rate Leaders](images/top_strike_rates.png)
![Death Over Economy](images/death_over_economy.png)

## Tools Used
Python, Pandas, Seaborn, Matplotlib, Jupyter Notebook

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook ipl_analysis.ipynb
```
