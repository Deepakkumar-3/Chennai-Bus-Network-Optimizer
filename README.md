# Chennai Bus Network Optimizer

## Overview
Data Science project analyzing Chennai MTC's bus network 
using real government data to identify underserved zones 
and recommend route optimizations.

## Key Findings
- 87.2% of Chennai bus stops are underserved (<13 routes)
- Only 21 hubs handle bulk of city's bus traffic
- Daily ridership grew 3x (11.3L → 32.2L) from 2020-2025
- Fleet utilization improved from 40% → 83% post-COVID

## Tech Stack
Python, Pandas, Scikit-learn (KMeans), Matplotlib, Seaborn

## Datasets
- Chennai Bus Route Data (Kaggle)
- MTC Performance Data 2020-2025 (OpenCity)

## Project Structure
- `chennai_bus_optimizer.ipynb` — Main notebook
- `route_patterns.png` — Stop connectivity analysis
- `performance_trends.png` — 5 year MTC trends
- `cluster_analysis.png` — Underserved zone mapping