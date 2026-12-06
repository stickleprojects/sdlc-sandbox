# Spec: Health check with a query string returns 404 (bug)

Bug: ./bug.md

## Requirements

- R1. `GET /health` answers `200` with `{"status":"ok"}` when the URL has a query string.
- R2. `GET /` serves the home page when the URL has a query string.

## Acceptance criteria

- AC1 (R1): the test `GET /health with a query string reports ok` fails before the fix and passes after.
- AC2 (R2): the test `GET / with a query string serves the home page` fails before the fix and passes after.
