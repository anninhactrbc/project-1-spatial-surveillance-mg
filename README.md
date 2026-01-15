# Spatial prioritization for surveillance (Minas Gerais, Brazil)

This repository presents a **decision-oriented spatial epidemiology workflow** developed in R to support **risk-based surveillance and prioritization** by animal and public health authorities.

## Objective
Demonstrate how spatial analytics can be used to:
- detect geographic clustering of surveillance indicators,
- assess spatial dependence,
- and identify priority areas (hotspots, coldspots, outliers) for targeted actions.

## Data
- **Spatial units:** Municipalities of Minas Gerais (public administrative boundaries via `geobr`).
- **Indicator:** Simulated surveillance indicator (privacy-safe placeholder).
  - In applied settings, this can be replaced by incidence, test positivity, vaccination coverage, or composite risk scores.

## Methods (high level)
- Choropleth mapping
- Global spatial autocorrelation (Moran’s I)
- Local Indicators of Spatial Association (LISA)
- Priority ranking for operational planning

## Outputs
- Indicator map
- Global Moran’s I results
- LISA cluster map (hotspots / coldspots / outliers)
- Priority table for surveillance planning
- Decision-oriented recommendations

## Reproducibility
All analyses are fully reproducible using **Quarto** and R.
To render the report locally:
```bash
quarto render analysis.qmd
