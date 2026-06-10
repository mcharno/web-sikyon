# Tasks: Test Baseline

## Backend setup

- [ ] Add `jest`, `supertest`, `@jest/globals` to `devDependencies` in `backend/package.json`
- [ ] Add `"test": "jest --coverage"` and `"test:ci": "jest --coverage --ci"` to `backend/package.json` scripts
- [ ] Create `backend/jest.config.js` — Node environment, collect from `src/**/*.js`, exclude `src/index.js`, threshold 75% branches/functions/lines/statements

## Backend tests

- [ ] Create `backend/src/__tests__/services/coordinateTransform.test.js` — test `transformToWGS84` with a known EPSG:2100 coordinate pair; test `transformGeoJSON` maps a FeatureCollection; test already-WGS84 coordinates pass through unchanged
- [ ] Create `backend/src/__tests__/services/data.service.test.js` — mock `fs.promises`; test `getAvailableLayers` with a fixture GeoJSON; test `filterLayerData` (matching filter, non-matching filter); test `getFeatureById` (found, not found); test fallback to sample data when data dir missing
- [ ] Create `backend/src/__tests__/routes/data.routes.test.js` — mock `dataService`; Supertest tests for: `GET /api/layers` (200 + array), `GET /api/layer/:id` (200, 404), `POST /api/filter` (200, 400 missing body), `GET /api/feature/:layerId/:featureId` (200, 404)
- [ ] Run `yarn workspace sikyon-backend test:ci` and confirm thresholds pass

## Frontend migration (react-scripts → Vite)

- [ ] Remove `react-scripts` from `frontend/package.json`
- [ ] Add `vite`, `@vitejs/plugin-react` to `devDependencies`
- [ ] Update `frontend/package.json` scripts: `"start": "vite --port 3100"`, `"build": "vite build"`, `"test": "vitest"`, `"test:ci": "vitest run --coverage"`; remove `eject`
- [ ] Add `vitest`, `@vitest/coverage-v8`, `@testing-library/react`, `@testing-library/jest-dom`, `jsdom` to `devDependencies`
- [ ] Create `frontend/vite.config.js` — React plugin; `server.proxy` for `/api → http://localhost:3180`; Vitest config with jsdom, setupFiles, coverage thresholds 75%, MapLibre GL alias
- [ ] Create `frontend/src/__mocks__/maplibre-gl.js` — stub `Map` class with no-op constructor and methods (`addLayer`, `on`, `remove`, etc.)
- [ ] Create `frontend/src/setupTests.js` — import `@testing-library/jest-dom`

## Frontend tests

- [ ] Create `frontend/src/__tests__/services/api.test.js` — mock axios; verify `getLayers()`, `getLayerData(id)`, `filterData(id, filters)`, `getFeatureDetails(id, featureId)` call correct endpoints
- [ ] Create `frontend/src/__tests__/components/Header.test.jsx` — renders nav links, active state
- [ ] Create `frontend/src/__tests__/pages/LandingPage.test.jsx` — renders without crashing, shows heading
- [ ] Create `frontend/src/__tests__/pages/MapPage.test.jsx` — mock MapView; renders without crashing
- [ ] Create `frontend/src/__tests__/pages/DatabaseView.test.jsx` — mock api; renders table structure
- [ ] Create `frontend/src/__tests__/pages/BibliographyPage.test.jsx` — renders without crashing
- [ ] Create `frontend/src/__tests__/pages/DataPage.test.jsx` — renders without crashing
- [ ] Run `yarn workspace sikyon-frontend test:ci` and confirm thresholds pass

## CI

- [ ] Add `test` job to `.github/workflows/build-backend.yml`: checkout → Node 20 → `yarn install --immutable` → `yarn workspace sikyon-backend test:ci`
- [ ] Add `needs: test` to `build-and-push` job in `build-backend.yml`
- [ ] Add `test` job to `.github/workflows/build-frontend.yml`: same pattern with `yarn workspace sikyon-frontend test:ci`
- [ ] Add `needs: test` to `build-and-push` job in `build-frontend.yml`
- [ ] Update `build-frontend.yml` build step: replace `react-scripts build` with `vite build` (if hardcoded)
- [ ] Commit and push; confirm both workflows pass on GitHub Actions
- [ ] Verify gate: confirm a broken test blocks the Docker push

## Follow-up (out of scope for this spec)

- Tests for `Sidebar.js`, `FeatureModal.js`, `MapView.js` (requires heavier MapLibre mocking)
- Tests for `mockDatabase.js` and `App.js`
- PostGIS integration (separate spec)
- ESLint config for backend (separate spec)
