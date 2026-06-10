# Spec: Test Baseline

## Problem

There are currently no tests in either the frontend or backend package of web-sikyon. Any change to the codebase — routing, data loading, map rendering, table filtering — can break silently. The constitution requires 75% coverage and a CI test gate before new features are added. Neither condition is met.

## Who it helps

- Establishes a safety net before the codebase grows.
- Makes the CI test gate (which exists in CI config but is currently blocked by `continue-on-error`) actually enforced.

## Scope

- Set up Vitest + Testing Library in the frontend package.
- Set up Jest + Supertest in the backend package.
- Write a minimal set of tests sufficient to reach 75% coverage thresholds on existing code.
- Configure coverage thresholds in both test configs.
- Remove `continue-on-error: true` from CI test steps.

## Out of scope

- Achieving 100% coverage.
- Testing the interactive map rendering in detail (Leaflet/MapLibre-GL require heavy browser mocking; cover the data layer and component mounting instead).
- Rewriting existing code to be more testable (unless a specific piece is genuinely untestable as-is).

## Acceptance criteria

1. `yarn workspace frontend test:ci` runs with Vitest, produces a coverage report, and exits non-zero if thresholds are not met.
2. `yarn workspace backend test:ci` runs with Jest + Supertest, produces a coverage report, and exits non-zero if thresholds are not met.
3. Coverage thresholds set to 75% (branches, functions, lines, statements) in both configs.
4. `continue-on-error: true` removed from CI test steps; a test failure blocks the Docker build.
5. At minimum: one test per backend route (happy path + missing param), one test per frontend page component (renders without crashing), one test for the data loading/filtering logic.
