# ECO346 Assignment 3 — Data Visualization Techniques for Economists

**Registration Number:** FA24-BED-087  
**Focus Country:** Hungary (HUN)

## Project Overview
This project analyzes global solar energy share and presents geographical visualizations using Python.

## Data Sources
- Countries dataset: `countries.csv`
- Solar energy dataset: `external/owid_energy_solar.csv`
- World geographical data: `geo/world_ne110.gpkg`

Source repository: [DVTE GitHub Repository](https://github.com/rafi-amiruddin/DVTE)

## Methodology
- Data loading and cleaning
- Country identification using registration number
- Geographical data joining using ISO country codes
- Choropleth mapping
- Comparison of map projections
- Calculation of changes in solar energy share from 2013 to 2023

## Figures
1. Q1: Solar share map using Equal Earth projection.
2. Q2: Comparison of Web Mercator and Equal Earth projections.
3. Q3: Change in solar share from 2013 to 2023.

## Tools
- Python
- Pandas
- GeoPandas
- Matplotlib

## Repository Structure
- `code/` — Python source code
- `figures/` — Generated SVG visualizations
- `README.md` — Project documentation
