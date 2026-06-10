# Plan: Test Baseline

## Approach

Add Jest + Supertest to the backend and migrate the frontend from react-scripts to Vite + Vitest. Write a minimal test suite that covers existing code to 75% thresholds. Wire both into CI with a `needs: test` gate.

## Trade-offs considered

- **Vitest vs react-scripts test:** CRA/react-scripts is deprecated and archived. Continuing with it means accumulating tech debt with no upstream fixes. Vitest with `@vitest/coverage-v8` is the natural pairing for a Vite frontend and matches what web-app uses. The migration cost is a new config file and a `vite.config.js` — no code changes required in component files.
- **MapLibre GL in tests:** MapLibre GL requires a WebGL canvas, which jsdom does not provide. Strategy: mock `maplibre-gl` at module level in tests; test only props, state, and callbacks on components that use the map, not the map itself. The coordinate transform service (proj4) is pure and testable without mocking.
- **Backend: `shpjs` and `fs.promises`:** The data service reads from disk and calls shpjs. Mock `fs.promises` at module level with `jest.spyOn` or `jest.mock` to inject fixture GeoJSON without needing real files on disk.

## Files changed

### Backend

| File | Change |
|------|--------|
| `backend/package.json` | Add `jest`, `supertest`, `@jest/globals` to `devDependencies`; add `test` and `test:ci` scripts |
| `backend/jest.config.js` | New — Node environment, coverage from `src/**`, exclude `src/index.js`, threshold 75% |
| `backend/src/__tests__/routes/data.routes.test.js` | New — Supertest tests for all 4 routes |
| `backend/src/__tests__/services/coordinateTransform.test.js` | New — unit tests for transform functions |
| `backend/src/__tests__/services/data.service.test.js` | New — mocked `fs.promises`, tests for `getAvailableLayers`, `filterLayerData`, `getFeatureById` |

### Frontend

| File | Change |
|------|--------|
| `frontend/package.json` | Remove `react-scripts`; add `vite`, `@vitejs/plugin-react`, `vitest`, `@vitest/coverage-v8`, `@testing-library/react`, `@testing-library/jest-dom`, `jsdom`; update scripts |
| `frontend/vite.config.js` | New — React plugin + Vitest config with jsdom, coverage thresholds, MapLibre GL mock |
| `frontend/src/setupTests.js` | New — `@testing-library/jest-dom` import |
| `frontend/src/__tests__/pages/LandingPage.test.jsx` | New |
| `frontend/src/__tests__/pages/MapPage.test.jsx` | New (mocks MapView) |
| `frontend/src/__tests__/pages/DatabaseView.test.jsx` | New |
| `frontend/src/__tests__/pages/BibliographyPage.test.jsx` | New |
| `frontend/src/__tests__/pages/DataPage.test.jsx` | New |
| `frontend/src/__tests__/components/Header.test.jsx` | New |
| `frontend/src/__tests__/services/api.test.js` | New — axios mocked |

### CI

| File | Change |
|------|--------|
| `.github/workflows/build-backend.yml` | Add `test` job; add `needs: test` to `build-and-push` |
| `.github/workflows/build-frontend.yml` | Add `test` job; add `needs: test` to `build-and-push`; update build step to use `vite build` |

## Backend test strategy

**Routes (`data.routes.test.js`):** Supertest against the Express app. Mock `dataService` module so no disk reads happen.

```js
jest.mock('../../services/data.service');
const dataService = require('../../services/data.service');

it('GET /api/layers returns layer list', async () => {
  dataService.getAvailableLayers.mockResolvedValue([{ id: 'pottery', name: 'Pottery' }]);
  const res = await request(app).get('/api/layers');
  expect(res.status).toBe(200);
  expect(res.body[0].id).toBe('pottery');
});
```

**Coordinate transform:** Pure functions — no mocking needed. Test `transformToWGS84` with known EPSG:2100 coordinates and verify output is within ~0.001° of the expected WGS84 value.

**Data service:** Mock `fs.promises.readFile` and `fs.promises.readdir` to return fixture GeoJSON. Test `getAvailableLayers`, `filterLayerData` (matching + non-matching filters), and `getFeatureById` (found and not found).

## Frontend test strategy

**MapLibre GL mock** in `vite.config.js` aliases:

```js
resolve: {
  alias: {
    'maplibre-gl': path.resolve(__dirname, 'src/__mocks__/maplibre-gl.js'),
  },
}
```

`src/__mocks__/maplibre-gl.js` exports an empty `Map` class with no-op methods.

**Page tests:** Render each page with `MemoryRouter` and a mocked API. Assert the component mounts without throwing and renders its primary landmark (heading, role="main", etc.).

**API service tests:** Mock axios; verify each function calls the correct endpoint and returns the response data.

## CI job template

```yaml
test:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-node@v4
      with:
        node-version: '20'
        cache: 'yarn'
    - run: yarn install --immutable
    - run: yarn workspace sikyon-backend test:ci   # or sikyon-frontend
```

`build-and-push` gains `needs: test`.

## Vite migration note

The frontend `public/` directory and all component/page files require no changes — Vite's React plugin handles JSX identically to CRA. The only impact is removing the CRA-specific `react-scripts` dependency and updating the `scripts` block. The `proxy` field in `package.json` moves to `vite.config.js` as `server.proxy`.
