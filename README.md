# Urban Mobility and Economic Productivity in Latin American Cities
> Analyzing the relationship between traffic congestion and GDP per capita across 15 Latin American cities to guide infrastructure investment decisions.

---

## Table of Contents
1. [Executive Summary](#executive-summary)
2. [Business Storytelling (SCQA)](#business-storytelling-scqa)
3. [Project Objectives](#project-objectives)
4. [Tech Stack](#tech-stack)
5. [Dataset](#dataset)
6. [Project Workflow](#project-workflow)
7. [Repository Structure](#repository-structure)
8. [Key Visualizations](#key-visualizations)
9. [Key Insights (C→F→I)](#key-insights-cfi)
10. [Business Recommendations](#business-recommendations)
11. [How to Reproduce](#how-to-reproduce)
12. [Future Improvements](#future-improvements)
13. [Lessons Learned](#lessons-learned)
14. [Author](#author)

---

## Executive Summary
Acting as a Data Analyst for the American Development Bank (ADB), this project evaluates how urban mobility relates to economic productivity across 15 major Latin American cities, combining two independent public data sources: the TomTom Traffic Index and the OECD City Economy database.

The goal is to help the bank identify which cities would benefit most from transportation infrastructure investment. The analysis consolidates over one million real-time traffic records into city-level 2024 averages, joins them against annual GDP per capita, unemployment, and population indicators, and surfaces a pattern that isn't fully explained by economic strength alone: several high-GDP cities suffer from disproportionately severe congestion, revealing infrastructure gaps that pure income metrics would miss.

---

## Business Storytelling (SCQA)
- **S (Situation):** The ADB needs to understand how urban mobility — congestion levels, delays, travel times — relates to economic productivity across its portfolio of Latin American cities, in order to prioritize transportation infrastructure investment.
- **C (Complication):** GDP per capita alone does not reliably predict congestion. Several economically strong cities (Mexico City, São Paulo, Bogotá) show severe traffic delays that outpace what their income level would suggest, pointing to underlying infrastructure bottlenecks.
- **Q (Question):** Which cities combine high congestion with weaker productivity and require intervention, which cities already show an efficient mobility–economy balance, and which variable relationships are strong enough to guide investment prioritization?
- **A (Answer):** Mexico City recorded the highest average congestion delay in the sample — roughly 56 times higher than Montevideo — despite ranking near the top in GDP per capita. Montevideo, by contrast, combines the lowest congestion delay with the highest GDP per capita in the region, making it a useful benchmark case. Outside of three clear outlier metros, congestion delay tends to decrease as GDP per capita increases, a pattern that can inform which cities merit deeper investigation before capital is allocated.

---

## Project Objectives

### General Objective
Analyze the relationship between urban mobility indicators and economic productivity across major Latin American cities to support infrastructure investment prioritization for the American Development Bank.

### Specific Objectives
- Consolidate and clean two independent public datasets (TomTom Traffic Index and OECD City Economy) into a single, unified, analysis-ready table.
- Standardize column names, correct data types, and validate both sources before combining them.
- Calculate city-level aggregated mobility metrics (average congestion delay, jam length, travel time) for the 2024 period.
- Identify cities with a combined high-congestion / low-productivity profile versus cities with efficient mobility and strong economic indicators.
- Visualize and interpret the relationship between traffic congestion and GDP per capita to inform investment decisions.

---

## Tech Stack
- Python
- Jupyter Notebook
- pandas
- NumPy
- Seaborn
- Matplotlib
- Git
- GitHub

---

## Dataset

| Attribute   | Description |
|-------------|-------------|
| Source      | TomTom Traffic Index (real-time traffic data) and OECD Cities database (urban economic indicators) |
| Records     | ~1,004,464 raw traffic observations (all cities, multiple timestamps), aggregated to 15 cities × 2024; 30 city-year economic records |
| Features    | 12 traffic variables (congestion delay, traffic index, jam count/length, travel times) and 7 economic variables (GDP per capita, unemployment %, PM2.5, population) |
| Time Period | Traffic: high-frequency intraday readings throughout 2024–2025. Economy: annual data, 2023–2024 |
| Granularity | Raw traffic data at the individual-reading level, aggregated to one row per city per year; economic data already at one row per city per year |

---

## Project Workflow

```text
Business Understanding → Data Loading & Exploration → Data Cleaning & Standardization
→ Year Extraction & Filtering (2024) → City-Level Aggregation → Dataset Merge
→ Exploratory Visualization → Business Insights → Recommendations
```

---

## Repository Structure

```text
estudio-movilidad-urbana-y-productividad-economica/
├── data/
│   ├── raw/
│   │   ├── oecd_city_economy.csv
│   │   └── tomtom_traffic.csv
│   └── processed/
│       └── ladb_mobility_economy_2024_clean.xlsx
├── images/
│   ├── e1-boxplot-jams-delay-por-pais.png
│   ├── e2-boxplot-jams-delay-por-ciudad.png
│   ├── e3-histograma-PIB-per-capita-por-ciudad.png
│   └── e4-grafico-de-barras-jams-delay-vs-PIB-per-capita-por-ciudad.png
├── estudio-movilidad-urbana-y-productividad-economica.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Key Visualizations
> This project is built entirely in Python (pandas, Seaborn, Matplotlib), so visualizations are generated and embedded directly from the notebook.

### Congestion Delay Distribution by Country

![Boxplot of jams delay by country](images/e1-boxplot-jams-delay-por-pais.png)

*Distribution of average congestion delay (minutes) across the seven countries in the sample.*

---

### Congestion Delay Distribution by City

![Boxplot of jams delay by city](images/e2-boxplot-jams-delay-por-ciudad.png)

*City-level view highlighting Mexico City and São Paulo as clear outliers in congestion delay.*

---

### GDP per Capita Distribution

![Histogram of GDP per capita by city](images/e3-histograma-PIB-per-capita-por-ciudad.png)

*Most cities in the sample cluster between $10,000–$15,000 USD in GDP per capita.*

---

### Congestion Delay vs. GDP per Capita by City

![Bar chart comparing jams delay and GDP per capita by city](images/e4-grafico-de-barras-jams-delay-vs-PIB-per-capita-por-ciudad.png)

*Dual-axis comparison showing that congestion delay does not track cleanly with GDP per capita — Mexico City, São Paulo, Bogotá, Lima, and Santiago all show disproportionately high delay relative to their economic position.*

---

## Key Insights (C→F→I)
> Each insight follows the **Cause → Finding → Impact/Action** chain — not a list of isolated observations, but a narrative connecting data with business decisions.

### Insight 1 — Mexico City's congestion outpaces its economic position
- **Cause:** Rapid urban growth and vehicle ownership have outpaced transit infrastructure investment in Mexico City.
- **Finding:** Mexico City recorded the highest average congestion delay in the entire sample (~2,833 minutes), roughly 56 times higher than Montevideo, despite ranking near the top of the sample in GDP per capita.
- **Impact / Recommended Action:** Prioritize Mexico City for a dedicated infrastructure diagnostic (BRT/metro capacity, road network density) ahead of broader capital allocation decisions.

### Insight 2 — Congestion generally declines as GDP per capita rises, with three clear exceptions
- **Cause:** Higher-income cities typically have more developed road and public transit networks, which reduces congestion relative to lower-income peers.
- **Finding:** Excluding three outlier metros (Mexico City, São Paulo, Bogotá), congestion delay trends downward as GDP per capita increases across the remaining cities in the sample.
- **Impact / Recommended Action:** Use the GDP–congestion relationship as a first-pass screening variable for infrastructure investment prioritization, while treating the three outlier cities as separate, higher-urgency cases rather than averaging them into the general trend.

### Insight 3 — Montevideo as a regional benchmark
- **Cause:** A smaller urban footprint combined with lower population density and the highest GDP per capita in the sample.
- **Finding:** Montevideo recorded the lowest average congestion delay in the study while simultaneously ranking first in GDP per capita among the Latin American cities analyzed.
- **Impact / Recommended Action:** Document Montevideo's transit and urban planning practices as a reference case study to inform recommendations for other ADB-funded cities.

---

## Business Recommendations
- Prioritize deeper infrastructure diagnostics for Mexico City, São Paulo, and Bogotá, where congestion is disproportionately high relative to economic output.
- Commission a mode-of-transport breakdown (public transit vs. private vehicle usage) for the outlier cities to identify the specific bottleneck driving delay.
- Use Montevideo's transit and urban planning model as a benchmark reference when evaluating investment proposals from other cities.
- Extend the dataset to a multi-year panel to test whether the observed relationship reflects a stable trend or a point-in-time snapshot, before using it to justify capital allocation.

---

## How to Reproduce
1. Clone the repository.
2. Install the dependencies: `pip install -r requirements.txt`.
3. Open `estudio-movilidad-urbana-y-productividad-economica.ipynb` in Jupyter Notebook.
4. Run the cells sequentially — raw data is read from `data/raw/`.
5. The cleaned, merged dataset is exported to `data/processed/`.

---

## Future Improvements
- Expand the analysis to a multi-year panel dataset to test causality rather than a single-year correlation.
- Add a mode-of-transport breakdown (public transit, private vehicle, ride-hailing) for the outlier cities.
- Apply a formal statistical test (correlation coefficient, regression) to complement the visual analysis with a quantified relationship.
- Build an interactive dashboard (Power BI or Tableau) for stakeholders to explore the city-level data directly.

---

## Lessons Learned
- **Technical:** Reinforced the importance of standardizing column names and correcting locale-specific numeric formats (thousands separators, decimal commas) before any aggregation or join.
- **Business:** A single economic indicator (GDP per capita) is not sufficient to explain urban mobility outcomes — outlier cities carry more decision-relevant signal than the overall trend line.
- **Professional:** Practiced structuring an end-to-end analysis — from raw multi-source ingestion to an executive-ready narrative — in a way that a non-technical stakeholder (a bank's infrastructure committee) could act on directly.

---

## Author

**Jacobo Galindo Ortiz**
Data Analyst Portfolio

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/jacobo-galindo-ortiz)
[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=flat&logo=github)](https://github.com/JacoboGO)
[![Tableau](https://img.shields.io/badge/Tableau-Public_Profile-E97627?style=flat&logo=tableau)](https://public.tableau.com/app/profile/jacobo.galindo.ortiz/vizzes)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=flat&logo=gmail)](mailto:jacobo.galindo.ortiz@hotmail.com)

---

> *"Language is a window into the mind."*
> — Noam Chomsky

<div align="center">

If this project was useful to you, consider leaving a star
on the repository — it helps a lot and is greatly appreciated.

</div>

---

## Usage Notice

This repository is provided for portfolio and educational review purposes.

The project may be viewed to evaluate the analytical approach,
methodology, and implementation. It is not intended for redistribution,
commercial use, or incorporation into other projects without prior
written permission from the author.

If you would like to reference or discuss any part of this work,
please contact the author.
