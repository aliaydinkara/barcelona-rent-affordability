# Housing Affordability in Barcelona

**Where have rents outpaced incomes, and what can neighborhood-level data tell us about the housing crisis?**

Ali Aydin Karamustafa · December 2026 · R

This applied urban economics study examines 70 Barcelona neighborhoods using a panel spanning 2013–2024, with 2025 rents for forecast evaluation. Originally developed at the Barcelona School of Economics, it has been independently revised and extended.

[**Read the full research report (PDF)**](barcelona-housing-affordability.pdf)

## Rents have outpaced incomes

![Population-weighted neighborhood rents and per-capita incomes compared with Spain-wide consumer prices, indexed to 2015](figures/rents-income-prices.png)

Between 2015 and 2023, rents on new contracts rose faster than per-capita incomes in **64 of 70 neighborhoods**. Across the population-weighted neighborhood averages, rents increased by 52%, compared with 36% for incomes.

## Affordability has deteriorated unevenly

![Changes in rent-to-income affordability by neighborhood income quintile, 2015–2023](figures/affordability-by-income.png)

The rent-to-income proxy increased most in the second and third income quintiles, by **8–9 percentage points**, compared with just 1.7 points in the wealthiest quintile. This contrast persists after excluding thin rental markets.

## What can the data explain and predict?

Several explanatory relationships weaken after robustness checks. More elaborate forecasting models do not consistently improve on simple benchmarks. The analysis is descriptive and predictive, not causal; the affordability proxy does not measure individual households' rent burdens.

## Data and code

The processed [neighborhood panel](data_processed/panel.csv) is provided for use with scripts 02–06, without rebuilding the dataset from raw sources. Data sources and methods are documented in the report.
