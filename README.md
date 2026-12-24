# GreenMap

![GreenMap project banner](docs/assets/greenmap-banner.svg)

**A GIS and machine-learning workspace for exploring solar and wind energy suitability across India.**

GreenMap combines geospatial data ingestion, terrain and climate analysis, multi-criteria decision analysis (MCDA), machine-learning experiments, and interactive map-based exploration. It is a decision-support prototype, not a site survey, engineering approval, or investment recommendation.

## Project status

The repository contains a React/TypeScript frontend, a Node.js/Express application server, and a Python/FastAPI geospatial backend. The backend includes GIS processing, Analytical Hierarchy Process (AHP) calculations, ML training/evaluation, asynchronous job endpoints, and PDF report generation.

A working deployment depends on external data services and optional infrastructure such as PostgreSQL/PostGIS and CARTO credentials. A successful frontend build does not confirm that all live data integrations are available.

## Capabilities in the codebase

- **Interactive GIS workspace:** India-focused map exploration using MapLibre GL, region boundaries, and renewable-energy layers.
- **Solar and wind analysis:** separate regional analysis endpoints and suitability results.
- **Geospatial processing:** administrative boundaries, projected area/centroid calculations, terrain elevation and slope, resource grids, infrastructure proximity, and exclusion masks.
- **Data ingestion:** GeoBoundaries, World Resources Institute Global Power Plant Database, NASA POWER climatology, OpenTopoData SRTM elevation, OpenStreetMap Overpass features, and Sentinel-2 STAC metadata.
- **AHP / MCDA:** configurable pairwise-comparison matrices, derived weights, consistency metrics, and saved configurations.
- **Machine-learning workflows:** Random Forest and XGBoost training, spatial GroupKFold evaluation, clustering diagnostics, and SHAP-based feature explanations.
- **Region comparison:** compare two to four region identifiers in one request.
- **PDF reports:** generate a region report from computed GIS results and available AHP/ML summaries.
- **Backend health and job status:** health checks and queued GIS/ML job endpoints.
- **Database flexibility:** local SQLite cache/storage, with optional PostgreSQL and PostGIS integration (including Neon-compatible connection configuration).

## Screens and workflows

The frontend includes Dashboard, GIS Explorer, Solar Analysis, Wind Analysis, AHP Calculator, AI Analytics, Location Comparison, Reports, and Methodology pages.

## Architecture

```mermaid
flowchart TD
    Browser["React + TypeScript UI\nMapLibre GL"] --> API["Node.js / Express server"]
    API -->|"/api/v1 proxy"| FastAPI["Python / FastAPI"]
    API -->|"/api/basemap/*"| CARTO["CARTO basemap proxy"]
    FastAPI --> Ingest["Data ingestion + cache"]
    FastAPI --> GIS["GIS tile pipeline"]
    FastAPI --> AHP["AHP / MCDA engine"]
    FastAPI --> ML["Random Forest + XGBoost + SHAP"]
    FastAPI --> Reports["PDF report generator"]
    GIS --> DB["SQLite cache\nOptional PostgreSQL / PostGIS"]
    AHP --> DB
    ML --> DB
    Ingest --> Sources["GeoBoundaries · WRI · NASA POWER\nSRTM · OSM · Sentinel-2 STAC"]
```

### GIS suitability pipeline

```mermaid
flowchart LR
    A["Select region"] --> B["Resolve boundary + data"]
    B --> C["Build resource / terrain grids"]
    C --> D["Normalize criteria"]
    D --> E["Apply exclusion masks"]
    E --> F["AHP-weighted overlay"]
    F --> G["Suitability classes + summaries"]
    G --> H["Cache / API / map / PDF"]
```

The pipeline uses criteria such as solar irradiation, wind speed, temperature/air-density proxies, slope, land/exclusion masks, grid proximity, and road proximity. Review the GIS pipeline and data-ingestion implementation before using outputs for a real site decision.

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite 8, Tailwind CSS v4 |
| Maps | MapLibre GL |
| Node application server | Node.js 22, Express, tsx |
| API | Python, FastAPI, Pydantic |
| GIS / scientific computing | GeoPandas, Shapely, Rasterio, PyProj, NumPy, SciPy, Pandas |
| ML / explainability | scikit-learn, XGBoost, SHAP |
| Database | SQLite, PostgreSQL, PostGIS, psycopg |
| Reports | ReportLab |
| Container | Docker |

## Run locally

### Prerequisites

- Node.js 22 and npm.
- Python 3.11 recommended.
- Git.
- Optional: PostgreSQL with PostGIS or a compatible Neon database.
- Optional: CARTO API key for authenticated basemap requests.

### 1. Clone and install

```bash
git clone https://github.com/ShreyasKhabale/GreenMap.git
cd GreenMap
npm ci
```

### 2. Configure environment

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

macOS / Linux:

```bash
cp .env.example .env
```

| Variable | Purpose |
|---|---|
| VITE_API_BASE_URL | Optional browser-facing API base URL; leave empty when using the same-origin Express proxy |
| FASTAPI_BASE_URL | Optional external FastAPI URL; if unset, Express targets its local sidecar on port 8001 |
| DATABASE_URL | Optional PostgreSQL/Neon connection URL |
| POSTGIS_HOST, POSTGIS_PORT, POSTGIS_DB, POSTGIS_USER, POSTGIS_PASSWORD | Alternative PostgreSQL/PostGIS connection fields |
| CARTO_API_KEY | Optional server-side CARTO key; never expose as a VITE_ variable |
| GEMINI_API_KEY, APP_URL | Present in the template for AI Studio/runtime integrations; configure only if the relevant runtime feature requires them |

Never commit real credentials. The database layer initializes local SQLite storage and can connect to PostgreSQL/PostGIS when configured. If PostgreSQL is configured but unavailable, the health endpoint reports the database problem; do not assume it silently falls back to SQLite.

### 3. Install Python dependencies

Windows PowerShell:

```powershell
py -3.11 -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
python -m pip install --upgrade pip
pip install -r backend/requirements.txt
```

macOS / Linux:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r backend/requirements.txt
```

For backend tests, also install:

```bash
pip install -r backend/requirements-dev.txt
```

### 4. Start the application

The development script starts Express, serves Vite middleware, and proxies /api/v1 requests to FastAPI. By default, the sidecar target is http://127.0.0.1:8001.

```bash
npm run dev
```

Open http://localhost:3000.

If the FastAPI sidecar does not start automatically, start it separately from the repository root in another terminal with the virtual environment activated:

```bash
python -m uvicorn backend.app.main:app --host 127.0.0.1 --port 8001
```

FastAPI docs are available at http://127.0.0.1:8001/api/v1/docs when the backend is running.

### 5. Build and checks

```bash
npm run lint
npm run build
pytest backend/tests -q
```

### Docker

A production Dockerfile is included:

```bash
docker build -t greenmap .
docker run --rm -p 8080:8080 --env-file .env greenmap
```

The container health check targets /healthz. Configure required external credentials and data access through environment variables. A successful image build does not guarantee third-party data services, database credentials, or CARTO access are valid at runtime.

## API overview

FastAPI is mounted under /api/v1. Interactive OpenAPI documentation is exposed at /api/v1/docs.

| Endpoint | Method | Purpose |
|---|---|---|
| /health | GET | Backend and database health |
| /regions | GET | State/region summaries |
| /regions/geojson | GET | Administrative boundary GeoJSON |
| /districts | GET | District summaries |
| /datasets | GET | Dataset catalog |
| /installations | GET | Solar/wind installation GeoJSON |
| /gis/tile | POST | Run configurable GIS tile analysis |
| /solar/analyze | GET | Regional solar analysis |
| /wind/analyze | GET | Regional wind analysis |
| /ahp/compute | POST | Calculate AHP weights and consistency |
| /ahp/defaults | GET | Default solar/wind AHP configurations |
| /ml/train | POST | Train/evaluate ML models |
| /ml/summary | GET | Retrieve or create ML summary |
| /ml/explain/{region_id} | GET | Regional ML explanation |
| /compare | POST | Compare two to four regions |
| /reports/{region_id}/pdf | GET | Download regional PDF report |
| /jobs/* | GET / POST | Submit and inspect asynchronous jobs |

The Express server also exposes /livez, /healthz, and /api/basemap/status, and proxies CARTO map assets.

## Data interpretation and responsible use

Suitability scores depend on datasets, preprocessing, model assumptions, chosen AHP weights, spatial resolution, exclusion criteria, and data freshness.

- A mapped suitable area is not a land-ownership, permitting, grid-connection, environmental-clearance, or engineering assessment.
- ML outputs are model estimates based on the training dataset and labels/features; they are not proof that a site is viable.
- NASA POWER climatology and terrain/resource products are not substitutes for on-site measurement campaigns.
- External datasets and geospatial providers may change or become unavailable.
- Verify source licensing, attribution, data dates, and methodology before external or commercial use.

## Current limitations

- External data retrieval can take time and may fail due to provider availability, rate limits, or network conditions.
- Some analyses require first-run data downloads and local cache creation.
- PostgreSQL/PostGIS and CARTO features require valid external configuration.
- The test suite does not constitute independent validation of geospatial accuracy or ML generalization.
- Outputs should be reviewed by GIS, renewable-energy, environmental, and grid-infrastructure specialists before operational use.

## Repository structure

```text
.
├── docs/assets/           # Project banner artwork
├── backend/
│   ├── app/
│   │   ├── db/                 # SQLite / PostgreSQL + PostGIS persistence
│   │   ├── services/           # Data ingestion, GIS, AHP, ML, jobs, PDF
│   │   ├── config.py
│   │   └── main.py             # FastAPI routes
│   ├── tests/
│   └── requirements.txt
├── src/
│   ├── components/             # Layout, maps, reusable UI
│   ├── data/                   # Renewable-energy reference data
│   ├── db/                     # Database schema utilities
│   ├── lib/                    # API client and Firebase helpers
│   └── pages/                  # Dashboard and analysis screens
├── server.ts                   # Express server, API and basemap proxy
├── Dockerfile
├── package.json
└── vite.config.ts
```

## Visual assets and demo captures

The banner above is an original project illustration, not a live map result or dashboard screenshot. No verified production dashboard capture or recorded demo is currently included in this repository. Add genuine screenshots only after the frontend and GIS API are running together with the required data services configured.

## License

No license file is currently included. Contact the repository owner before reusing or redistributing this project.
