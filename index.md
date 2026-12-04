---
layout: default
title: "Chris, Xu Zihan | Data Science Portfolio"
---

# Chris, Xu Zihan

**Student ID:** UC328364

I use Python and charts to explore questions about football.

## Technical Skills

- **Programming & Analysis**: Python, Pandas, Jupyter Notebook
- **Visualization**: Matplotlib, exploratory and explanatory chart design (Alberto Cairo's design principles)
- **Workflow**: Data auditing, reproducible notebooks, Git & GitHub Pages

---

## Featured Project: Shot Efficiency and Home Advantage in the English Premier League

**Project Status:** Completed

### Research Questions
Using 1,140 completed Premier League matches across the 2023–24, 2024–25, and 2025–26 seasons:
1. How far apart were home and away win percentages in each season (with draws included in the denominator)?
2. How did a team's full-time goal count vary with its shots on target in the same match?

### Key Visualizations & Findings

#### 1. Home and Away Win Percentages
![Grouped bar chart comparing home and away win percentages across three Premier League seasons](figures/01_home_away_win_rates.png)

Home teams won more often in all three seasons. The home win-rate lead was **13.7 percentage points** in 2023–24 (46.1% vs. 32.4%), narrowed to **6.1 percentage points** in 2024–25 (40.8% vs. 34.7%), and rose again to **12.6 percentage points** in 2025–26 (42.6% vs. 30.0%).

| Season | Home Wins | Away Wins | Draws | Home–Away Gap (pp) |
| --- | ---: | ---: | ---: | ---: |
| 2023–24 | 46.1% | 32.4% | 21.6% | +13.7 |
| 2024–25 | 40.8% | 34.7% | 24.5% | +6.1 |
| 2025–26 | 42.6% | 30.0% | 27.4% | +12.6 |

#### 2. Shots on Target and Full-Time Goals
![Bubble scatter plot showing full-time goals by shots on target across 2,280 team appearances](figures/02_shots_on_target_and_goals.png)

Across 2,280 team appearances, full-time goals increased moderately with shots on target (Pearson *r* = 0.593). Circle area encodes how many appearances share each integer count. At five shots on target, 323 team appearances ranged from 0 to 5 goals (including 47 scoreless performances), showing wide match-level variation around the average trend.

### Limitation
The datasets record full-time match totals rather than individual shot events, so shot location, chance quality (xG), and goalkeeper performance are outside the scope of these files.

### Links
- [GitHub Project Repository (Notebook, Codebook & Reproduction Guide)](https://github.com/ChrisXuUM/data-science-project)
- [Standalone Results Page](results.html)
- [Data Source: Football-Data.co.uk](https://www.football-data.co.uk/englandm.php)
