# ⚽ Big-5 European Leagues — Shot & Goal Creating Actions Analysis

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-150458?logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-Interactive-3F4F75?logo=plotly&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

A data science project analysing **Shot-Creating Actions (SCA)** and **Goal-Creating Actions (GCA)** for ~1,800 players across the 5 top European football leagues in the 2023/24 season — scraped live from [FBref.com](https://fbref.com).

---

## 📋 Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Key Findings](#key-findings)
- [Technologies Used](#technologies-used)
- [References](#references)

---

## Overview

This project explores which players, positions, ages, and leagues contribute most to attacking play using two advanced football metrics:

- **SCA (Shot-Creating Actions)** — any two actions directly leading to a shot
- **GCA (Goal-Creating Actions)** — any two actions directly leading to a goal

The full pipeline covers **data collection → cleaning → visualisation → analysis**.

---

## Dataset

| Attribute     | Details                                                   |
|---------------|-----------------------------------------------------------|
| **Source**    | [FBref Big-5 European Leagues Stats](https://fbref.com/en/comps/Big5/gca/players/Big-5-European-Leagues-Stats#stats_gca) |
| **Season**    | 2023/24                                                   |
| **Players**   | ~1,797 (raw) → ~1,700 (after cleaning)                   |
| **Leagues**   | Premier League, La Liga, Bundesliga, Serie A, Ligue 1     |
| **Key columns** | Player, Age, Position, Nation, Squad, SCA, GCA, SCA90, GCA90, and action-type breakdowns |

---

## Project Structure

```
📦 football-analytics/
 ┣ 📓 Project_final_version.ipynb   # Main notebook (data → cleaning → analysis)
 ┣ 📄 README.md                     # This file
 ┗ 📄 Football_Analytics_Report.pdf # Full project report
```

---

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/football-analytics.git
   cd football-analytics
   ```

2. **Install dependencies**
   ```bash
   pip install pandas numpy matplotlib seaborn plotly scikit-learn
   ```

3. **Open the notebook**
   ```bash
   jupyter notebook Project_final_version.ipynb
   ```

> ⚠️ The notebook fetches data live from FBref — an internet connection is required on first run.

---

## Usage

Run all cells in `Project_final_version.ipynb` from top to bottom:

| Section             | What it does                                              |
|---------------------|-----------------------------------------------------------|
| **Data Collection** | Scrapes the FBref stats table with `pd.read_html()`      |
| **Data Cleaning**   | Flattens columns, fixes types, fills NaN, removes duplicates |
| **Visualization**   | Age histogram, correlation heatmap, SCA/GCA bar charts, top-10 rankings |
| **Basic Analysis**  | Descriptive stats, age vs performance scatter, position & league breakdowns |
| **Report**          | Conclusions and recommendations                           |

---

## Key Findings

- 📈 **SCA and GCA are highly correlated (~0.93)** — volume creators consistently generate both shots and goals
- 🧑 **Age doesn't significantly impact performance** until the mid-30s
- 🎯 **Forwards and midfielders** dominate chance creation; defenders contribute far less
- 🏴󠁧󠁢󠁥󠁮󠁧󠁿 **The Premier League** shows the highest average SCA per player, reflecting its high-tempo style
- 🎁 **Live-ball passes** are the #1 source of both SCAs and GCAs across all leagues
- ⭐ A small group of elite creators sits multiple standard deviations above the average

---

## Technologies Used

| Library       | Purpose                        |
|---------------|--------------------------------|
| `pandas`      | Data scraping, cleaning, manipulation |
| `numpy`       | Numerical operations           |
| `matplotlib`  | Static plots (histograms, scatter) |
| `seaborn`     | Statistical visualisations     |
| `plotly`      | Interactive bar charts & heatmaps |
| `scikit-learn`| StandardScaler for preprocessing |
| `tkinter`     | Desktop analytics app UI       |

---

## References

- FBref — Big 5 European Leagues Goal and Shot Creation Statistics: https://fbref.com
- pandas documentation: https://pandas.pydata.org
- Plotly documentation: https://plotly.com/python

---

## License

This project is open-source and available under the [MIT License](LICENSE).
