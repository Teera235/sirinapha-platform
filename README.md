<p align="center">
  <img src="docs/images/coast.jpg" alt="The Samut Sakhon coast and the Gulf of Thailand from Sentinel-2, January 2025" width="100%">
</p>
<p align="center"><sub>Where the pilot runs: the Samut Sakhon coast from a real Sentinel-2 image, with river sediment spreading into the Gulf of Thailand.</sub></p>

<p align="center">
  <img alt="Python 3.11" src="https://img.shields.io/badge/python-3.11-222222?style=flat-square">
  <img alt="Next.js 15" src="https://img.shields.io/badge/next.js-15-222222?style=flat-square">
  <img alt="Tests" src="https://img.shields.io/badge/tests-782%20py%20%2B%2080%20ts-222222?style=flat-square">
  <img alt="TICTA 2026" src="https://img.shields.io/badge/TICTA%202026-2nd%20runner%20up-222222?style=flat-square">
</p>

<p align="center">
  <b>Satellite and ocean data turned into one fishing suitability score, delivered on LINE.</b><br>
  แพลตฟอร์มเชื่อมข้อมูลดาวเทียมกับชุมชนประมงพื้นบ้าน บอกว่าควรออกเรือที่ไหน เมื่อไร
</p>

---

## Why this exists

Small scale fishers in the Gulf of Thailand decide where to go from experience, weather talk and fuel they can afford to burn. Good public data on sea temperature, chlorophyll, depth and the moon already exists, but it arrives as global grids that nobody on a longtail boat will open.

SIRINAPHA (Baan-Pla Link) closes that gap. It pulls the data, scores each area of sea, and sends the result as a short message on LINE, the app fishers already use. In a pilot with fishers in Samut Sakhon (4 boats, 12 trips), the suitability index matched real catch locations more than 83% of the time, and fishers reported cutting fuel use by 18 to 30%.

## How it works

<img src="docs/images/hero.png" alt="SIRINAPHA: satellite and AI fishing guidance for Thai small scale fishers" width="100%">

![Architecture: six sources into a pipeline, the FSI engine, Supabase and LINE. Diagram by the author.](docs/images/architecture.png)

1. **Fetch.** Lambda functions pull NOAA sea surface temperature, NASA chlorophyll-a, GEBCO bathymetry, Sentinel-2 NDVI over coastal mangroves, lunar phase and season. Each fetch is validated and retried on failure.
2. **Score.** The FSI engine turns each input into a score between 0 and 1 and combines them with a weighted sum. If a source is missing, the remaining weights are re-normalised instead of failing the whole run.
3. **Store.** Results go into Supabase (PostgreSQL with PostGIS) with row level security.
4. **Deliver.** A LINE message, with SMS as a fallback, tells the fisher which areas look good.
5. **Schedule.** EventBridge runs the chain on a schedule, so nobody has to press a button.

![Daily schedule from backup at 02:00 to the LINE push at 08:00. Diagram by the author.](docs/images/schedule.png)

Sentinel-2 NDVI runs on its own five day cycle, because the satellites do not pass often enough to make a daily fetch useful.

### Data sources

| Input | Source | Resolution | Refresh |
|---|---|---|---|
| Sea surface temperature | NOAA OISST v2, through ERDDAP | 0.25° (about 28 km) | daily |
| Chlorophyll-a | NASA MODIS Aqua L3, through `earthaccess` | 4 km | daily |
| Mangrove NDVI | Sentinel-2 L2A, bands 4 and 8 | 10 m | every 5 days |
| Depth | GEBCO grid | 15 arc seconds | static |
| Moon phase | computed with `ephem` | | on demand |
| Season | month and monsoon flag | | on demand |

A failed fetch is retried three times, five minutes apart, and then raises an admin alert. The two pilot regions are Mahachai (13.4 to 13.6 N, 100.2 to 100.5 E) and Ranong (9.8 to 10.1 N, 98.4 to 98.7 E).

## Features

**Fishery Suitability Index (FSI).** Six inputs, each mapped to a score by a simple, testable function, then weighted.

![Score functions for SST and chlorophyll-a, and the raw FSI weights. Diagram by the author.](docs/images/fsi_scores.png)

| Input | Full score when | Raw weight |
|---|---|---|
| Sea surface temperature | 27 to 30 °C | 0.25 |
| Chlorophyll-a | 0.5 to 5 mg/m³ | 0.25 |
| Mangrove NDVI | rescaled linearly from [-1, 1] to [0, 1] | 0.25 |
| Depth | 5 to 50 m (small boats) | 0.15 |
| Lunar phase | new moon (falls to 0.3 at full moon) | 0.10 |
| Season | dry season months, 30% penalty in active monsoon | 0.10 |

Areas above 0.7 are green, 0.4 to 0.7 yellow, and below 0.4 red.

The raw weights add up to 1.10, so the engine always divides by the sum of the weights it actually used. The same line of code handles missing data: when cloud hides the chlorophyll, the other five weights grow to fill the gap, and the result lists which sources were missing.

![The same example inputs scored with all six sources, without chlorophyll, and in the July monsoon. Diagram by the author.](docs/images/fsi_example.png)

| Example input | Value | Score |
|---|---|---|
| SST | 31.5 °C | 0.85 |
| Chlorophyll-a | 8.0 mg/m³ | 0.80 |
| NDVI | 0.55 | 0.775 |
| Depth | 12 m | 1.00 |
| Moon | 40% of the way to full | 0.72 |
| Season | February, dry | 0.80 |
| **FSI** | | **0.83, green** |

The example also shows a weakness. Losing chlorophyll barely moves the score (0.826 to 0.833), and a July monsoon only brings it down to 0.78, which is still green. The FSI says where fish are likely to be. It does not say whether the sea is safe, so wind and wave information has to come first.

**Mangrove monitor.** NDVI from Sentinel-2, compared with the average of the previous six months. A drop of more than 20% raises a warning and more than 40% a critical alert. Mangroves are where many coastal species breed, so a loss there shows up later in the catch.

The blue carbon estimate starts from 7.0 tCO₂ per rai per year at full canopy and splits any revenue 63% private partner, 20% community cooperative, 10% government and 7% measurement service.

![The Blue Carbon report page, filled with sample data](docs/images/carbon_page.jpg)

<sub>The report page running locally. The areas and tonnages on it are sample data, not measured credits.</sub>

**Yield predictor.** Takes 30 days of history and returns 7 and 30 day forecasts with confidence intervals, plus revenue at a default 120 THB per kg. The model sits behind a SageMaker endpoint and is meant to be retrained with the catch records fishers report back.

**Restoration planner.** Checks a planting site against soil pH, salinity and tide range (ideal tide 0.5 to 3 m), estimates seedling survival between 45% and 85%, and compares later NDVI against an expected growth curve.

**Delivery that falls back.** The service tries LINE first. If the push fails, or the fisher prefers it, the same Thai text goes out by SMS. Every attempt is written to `delivery_logs`.

## Data model and privacy

Fifteen tables in Supabase cover four groups:

| Group | Tables |
|---|---|
| People and places | `users`, `fishing_areas`, `user_fishing_areas` |
| Satellite inputs | `satellite_raw_data`, `sst_records`, `chl_a_records`, `ndvi_records` |
| Results | `fsi_results`, `fsi_component_scores`, `mangrove_alerts`, `carbon_reports`, `yield_predictions`, `restoration_sites` |
| Field feedback | `catch_reports`, `delivery_logs` |

Row level security limits who can read a row, and sensitive columns are encrypted with `pgcrypto`. The design keeps five years of data in the database and moves older records to S3 Glacier.

## Tests

| Suite | Result | Tools |
|---|---|---|
| Backend | 782 passed | pytest |
| Frontend | 80 passed | Vitest |

Both suites were run again on 27 December 2026. They cover the score functions at and around their edges, the FSI with one or more sources missing, retry and validation in the fetchers, and the switch from LINE to SMS. External services are mocked, so the tests need no keys. Hypothesis and fast-check are listed as dependencies but no property based test is written yet.

## Quickstart

```bash
# frontend
cd frontend
npm install
cp .env.local.example .env.local   # Supabase, Mapbox and LINE keys
npm run dev                        # http://localhost:3000

# backend
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r lambda/requirements.txt
pytest                             # 782 tests

# database
supabase start && supabase db push
```

`docker-compose.full.yml` brings up the whole stack locally.

## Repository layout

```
frontend/              Next.js 15, React 19, Tailwind, Mapbox GL
backend/lambda/
  data_pipeline/       NOAA, NASA, Sentinel-2, GEBCO and lunar fetchers
  fsi_engine/          score functions, weighted FSI, map and serializers
  mangrove_monitor/    NDVI, change detection, blue carbon
  yield_predictor/     catch and revenue model
  restoration_planner/ site analysis, seedling tracking
  orchestration/       EventBridge schedule, pipeline orchestrator
  data_management/     backup and archival
supabase/migrations/   PostGIS schema and RLS policies
documents/             architecture notes and research write up
.github/workflows/     backend and frontend CI
```

## Limitations and next steps

- The weights are expert set, not learned. They should be fitted against more catch records as the pilot grows.
- Chlorophyll and SST come from satellites that cannot see through cloud, so coverage drops in the wet season.
- The 83% match comes from one pilot area, 4 boats and 12 trips. That is enough to justify a bigger pilot, not enough to call the index proven.
- NDVI is rescaled from [-1, 1] to [0, 1], so bare ground still scores 0.5, and the moon never scores below 0.3. The index therefore has a high floor and needs recalibrating before the zone colours carry much meaning.
- SST at 28 km is coarse next to the area a small boat covers in a day.
- CI is manual at the moment (`workflow_dispatch`). It does not run on each push.

## Credits

Built by Teerathap Yaisungnoen with the SIRINAPHA team. 1st Runner Up, Hug Mae Hackathon. 2nd Runner Up, Thailand ICT Awards (TICTA) 2026, tertiary category. Live site: [fishsirinapha.com](https://fishsirinapha.com).

Related: [Sirinapha-WebApp](https://github.com/Teera235/sirinapha-app), the mobile first map frontend.

## License

© 2026 SIRINAPHA project. For education and for Thai small scale fishing communities.
