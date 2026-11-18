# Outdoor building materials: city climate wear drivers and lifespan estimates

How the climate of 25 US cities wears down decks and fences: the climate drivers behind weathering (UV, heat, rain days, freeze–thaw, humidity, the Scheffer decay index) from NOAA and NASA, and model estimates of how long a cedar deck, pressure-treated deck, composite deck, wood fence and vinyl fence last in each city.

Maintained by **[How It Weathers (howitweathers.com)](https://howitweathers.com/)**. The files are the same numbers the site shows, and a GitHub Action copies them here from the site every week.

## Files

### `data/climate.csv` — climate wear drivers, one row per city

Live version: <https://howitweathers.com/data/climate.csv> · method: <https://howitweathers.com/methodology/>

| Column | Meaning |
|---|---|
| `slug`, `city`, `state`, `lat`, `lon` | City |
| `noaa_station_id`, `noaa_station_name`, `station_distance_km` | NOAA station used for the normals |
| `tavg_f_annual`, `prcp_in_annual`, `prcp_days_annual` | Mean temperature (°F), precipitation (in) and days with precipitation |
| `frost_days_annual`, `freeze_thaw_days`, `hot_days_90f` | Days below freezing, freeze–thaw days, days above 90 °F |
| `scheffer_index` | Scheffer climate index for wood decay |
| `rh_mean_pct`, `solar_kwh_m2_day`, `uv_index_mean` | Relative humidity, solar irradiance and UV index (NASA POWER) |
| `tavg_f_m01`…`m12`, `prcp_days_m01`…`m12` | Monthly mean temperature and days with precipitation |

### `data/material-lifespan.csv` — model life estimates, one row per material × city

Live version: <https://howitweathers.com/data/material-lifespan.csv>

| Column | Meaning |
|---|---|
| `material`, `material_name` | cedar-deck, pressure-treated-deck, composite-deck, wood-fence, vinyl-fence |
| `city_slug`, `city`, `state` | City |
| `life_low_years`, `life_high_years` | Model estimate of service life in the stated `condition` (e.g. untreated, washed yearly) |
| `life_low_years_sealed`, `life_high_years_sealed` | Wood only: estimate if sealed on schedule |
| `main_threat` | The climate factor the model finds most damaging there |
| `national_typical_life` | Published national typical range the model is calibrated to |
| `page` | Page on howitweathers.com with the simulation for this material and city |

## Notes

- Climate: NOAA NCEI U.S. Climate Normals 1991–2020 and NASA POWER (2001–2020). Both are public domain.
- Lifespans are **model estimates**, not measurements or warranties: a heuristic wear model calibrated so national results fall inside published typical ranges. Real life depends on installation, shade, maintenance and product.

## License and attribution

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to use, share and adapt, including commercially, with attribution:

> Source: How It Weathers (howitweathers.com) — https://howitweathers.com/methodology/

Spotted a wrong value? Open an issue.
