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

SIRINAPHA (Baan-Pla Link) closes that gap. It pulls the data, scores each area of sea, and sends the result as a short message on LINE, the app fishers already use. In a pilot with fishers in Samut Sakhon, the suitability index matched real catch locations more than 83% of the time, and fishers reported cutting fuel use by 18 to 30%.

## How it works

<img src="docs/images/hero.png" alt="SIRINAPHA: satellite and AI fishing guidance for Thai small scale fishers" width="100%">

![Architecture: six sources into a pipeline, the FSI engine, Supabase and LINE. Diagram by the author.](docs/images/architecture.png)

1. **Fetch.** Lambda functions pull NOAA sea surface temperature, NASA chlorophyll-a, GEBCO bathymetry, Sentinel-2 NDVI over coastal mangroves, lunar phase and season. Each fetch is validated and retried on failure.
2. **Score.** The FSI engine turns each input into a score between 0 and 1 and combines them with a weighted sum. If a source is missing, the remaining weights are re-normalised instead of failing the whole run.
3. **Store.** Results go into Supabase (PostgreSQL with PostGIS) with row level security.
4. **Deliver.** A LINE message, with SMS as a fallback, tells the fisher which areas look good.
5. **Schedule.** EventBridge runs the chain on a schedule, so nobody has to press a button.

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

**Mangrove monitor.** NDVI from Sentinel-2, change detection and a blue carbon estimate, because mangroves are where many coastal species breed.

**Yield predictor.** An ML model that estimates catch and revenue from the same inputs, trained with catch records fishers report back.

**Restoration planner.** Site analysis and seedling tracking for community mangrove planting.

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
pytest                             # 782 tests, pytest + Hypothesis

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
- The 83% match comes from one pilot area. Other provinces need their own validation.

## Credits

Built by Teerathap Yaisungnoen with the SIRINAPHA team. 1st Runner Up, Hug Mae Hackathon. 2nd Runner Up, Thailand ICT Awards (TICTA) 2026, tertiary category. Live site: [fishsirinapha.com](https://fishsirinapha.com).

Related: [Sirinapha-WebApp](https://github.com/Teera235/sirinapha-app), the mobile first map frontend.

## License

© 2026 SIRINAPHA project. For education and for Thai small scale fishing communities.
