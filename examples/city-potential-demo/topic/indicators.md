# City Potential Indicators

## `indicator.city_potential_index`

Purpose: compare city potential across economic momentum, population gravity, innovation capacity, and livability pressure.

Initial status: draft.

## Draft Components

```txt
economic_momentum_score
  inputs: gdp_growth, gdp_per_capita, tertiary_industry_ratio
  direction: higher_better

population_gravity_score
  inputs: resident_population_growth, population_net_inflow_proxy
  direction: higher_better

innovation_capacity_score
  inputs: universities_count, patents_count, listed_companies_count
  direction: higher_better

livability_pressure_score
  inputs: housing_affordability_proxy, transit_supply_proxy
  direction: mixed
```

## Rules

- Formula versions must be explicit.
- Scoring must happen under `data/derived/`, not inside the web app.
- Missing data policy must be documented before publishing.
- Every public score must trace back to source IDs.

