# Agent Context: web-sikyon

## What This Is

A read-only archaeological data visualisation platform for the **Sikyon Survey Project**. Displays GeoJSON survey data on an interactive MapLibre GL map and provides a queryable table view. Dataset originates from Zenodo record 1054450. Not a CMS — the app does not collect data, only presents it.

**Current state: no tests exist.** The test baseline is the immediate priority before any new features are added (see spec 001).

## Repository Layout

```
web-sikyon/
├── backend/
│   ├── src/
│   │   ├── controllers/data.controller.js   # getLayers, getLayerData, filterData, getFeatureById
│   │   ├── routes/data.routes.js            # GET /api/layers, /api/layer/:id, POST /api/filter, GET /api/feature/:layerId/:featureId
│   │   ├── services/
│   │   │   ├── data.service.js              # Reads GeoJSON from disk; falls back to sample data
│   │   │   └── coordinateTransform.service.js  # proj4: EPSG:2100 (Greek Grid) → WGS84
│   │   ├── config/layerConfig.js            # Layer order, visibility defaults, excluded layers
│   │   └── middleware/metrics.js            # Prometheus metrics
│   ├── public/data/                         # GeoJSON files (not in repo — load via scripts/)
│   ├── scripts/convert-shapefile.js         # Converts shapefiles from Zenodo to GeoJSON
│   └── package.json                         # No test script yet — spec 001 adds it
├── frontend/
│   ├── src/
│   │   ├── pages/           # LandingPage, MapPage, DatabaseView, DataPage, BibliographyPage
│   │   ├── components/      # MapView (MapLibre GL), Sidebar, Header, FeatureModal
│   │   ├── services/api.js  # Axios calls to backend
│   │   └── App.js           # React Router v6 routing
│   ├── package.json         # react-scripts (CRA) — migrating to Vite in spec 001
│   └── Dockerfile           # nginx:alpine, non-root
├── infra/k8s/base/           # Kubernetes manifests (image tags managed by CI)
├── .github/workflows/        # build-backend.yml, build-frontend.yml (no test gate yet)
└── .specify/                 # Spec-driven development
```

## Tech Stack

| Layer | Tech |
|-------|------|
| Backend | Node 20, Express 4, proj4 (coordinate transforms), prom-client |
| Frontend | React 18, react-scripts (CRA — deprecated, migrating to Vite), MapLibre GL 3, react-map-gl, React Router v6 |
| Testing | None yet — Jest (backend) + Vitest (frontend) planned in spec 001 |
| Deploy | arm64 Docker → GHCR → infra-k8s (ArgoCD) |

## Key URLs

| Environment | URL |
|-------------|-----|
| External | ssp.charno.net (external only — no local LAN ingress) |
| Health check | ssp.charno.net/api/health |
| Cluster backend | ClusterIP :3180, `burnside` namespace |
| Cluster frontend | ClusterIP :8080, `burnside` namespace |

## How to Run

```bash
yarn dev                          # starts both (frontend :3100, backend :3180)
yarn workspace sikyon-backend dev # backend only
# Data files needed in backend/public/data/ — see docs/DATA_LOADING_GUIDE.md
```

## Data Notes

- GeoJSON files go in `backend/public/data/*.geojson`
- Source data is Greek Grid projection (EPSG:2100); the backend transforms to WGS84 on load
- Without data files, the backend serves sample data with approximate Sikyon coordinates (37.99°N, 22.72°E)
- Load data via `node backend/scripts/convert-shapefile.js` — see `docs/DATA_LOADING_GUIDE.md`

## Deployment Flow

Push to `main` on `backend/**` or `frontend/**` → separate GitHub Actions workflows → arm64 Docker image → GHCR → updated image tag committed to `infra/k8s/base/` → ArgoCD deploys. No test gate yet — adding one is part of spec 001.

## Current State

| Area | Status |
|------|--------|
| Tests | None at all |
| CI test gate | Missing |
| Frontend build | react-scripts (CRA, deprecated) — migrating to Vite in spec 001 |
| Backend ESLint | Not configured |

## Governing Principles

See `.specify/memory/constitution.md` in this repo (extends [infra-k8s primary constitution](https://github.com/mcharno/infra-k8s/blob/main/.specify/memory/constitution.md)).

Key rules specific to this repo:
- Map interactions are the core UX — changes affecting map behaviour must be manually verified
- CORS is restricted to `https://ssp.charno.net` in production — do not widen without documented reason
- Coordinate transformation is a correctness concern — `coordinateTransform.service.js` must have tests (silent errors produce plausible-looking wrong map positions)
- Data is static and file-based — no database for the current dataset

## Active Specs

| Spec | Status |
|------|--------|
| [001-test-baseline](.specify/specs/001-test-baseline/) | Not started — plan and tasks written, ready to implement |

## Common Issues

| Issue | Fix |
|-------|-----|
| Map shows no data / wrong position | Check if GeoJSON files exist in `backend/public/data/`; sample data loads if missing |
| Frontend CORS error | Backend CORS set to `ssp.charno.net` only — in dev, use the proxy via `http://localhost:3180` |
| MapLibre GL fails in test | Mock `maplibre-gl` module — it requires WebGL which jsdom doesn't provide |
