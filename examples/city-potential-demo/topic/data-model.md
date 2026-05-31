# City Potential Data Model

## Core Entity

Primary entity: `city`

Seed city IDs:

- `city.cn.chengdu`
- `city.cn.hangzhou`
- `city.cn.wuhan`
- `city.cn.xian`

## Canonical Datasets

```txt
dataset.city_profile
  grain: city
  fields: city_id, city_name, province, admin_level, region

dataset.city_population_yearly
  grain: city-year
  fields: resident_population, hukou_population, population_growth_rate

dataset.city_economy_yearly
  grain: city-year
  fields: gdp, gdp_per_capita, gdp_growth, tertiary_industry_ratio

dataset.city_transport_yearly
  grain: city-year
  fields: metro_km, airport_passengers, high_speed_rail_access

dataset.city_innovation_yearly
  grain: city-year
  fields: universities_count, listed_companies_count, patents_count
```

## Derived Datasets

```txt
dataset.city_potential_scores
  grain: city-year
  fields: economic_momentum_score, population_gravity_score, innovation_capacity_score, livability_pressure_score, city_potential_index
```

## View Datasets

```txt
data/views/city-potential/topic-pack.json
data/views/city-potential/ranking.json
data/views/city-potential/city-profiles.json
data/views/city-potential/citations.json
data/views/city-potential/provenance.json
```

