# Spatial vulnerability & clustering (Minas Gerais, Brazil)

This project demonstrates a decision-oriented spatial epidemiology workflow in **R** for public health / animal health surveillance.

## Goal
Identify spatial clustering patterns and produce clear, decision-ready outputs (maps + summary) that can inform **risk-based surveillance** and resource allocation.

## Data
- Municipality boundaries: public administrative boundaries from `geobr`.
- Outcome indicator: a simulated risk indicator (placeholder) to keep this repository public and privacy-safe.

## Methods (high level)
- Global spatial autocorrelation (Moran’s I)
- Local indicators of spatial association (LISA) for hotspot/coldspot mapping

## Outputs
- Choropleth map of the indicator
- Global Moran’s I result
- LISA cluster map with short interpretation

## How to run
Render the report:
```bash
quarto render analysis.qmd
