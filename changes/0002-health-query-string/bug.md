# Bug: Health check with a query string returns 404

<!-- block: header -->
Found by: release trial (claude-sdlc v0.23.0)
Product owner: Kieron
Came from: none
<!-- /block: header -->

## What happens

`GET /health?probe=1` returns `404` with `{"error":"not found"}`. Uptime probes that add a cache-busting query string report the service as down.

## What should happen

`GET /health` answers `200` with `{"status":"ok"}` whatever query string follows it. The same goes for `GET /`.

## Steps to reproduce

1. `npm start`
2. `curl -i 'http://localhost:3000/health?probe=1'`
3. The response is `404`. It happens every time.

## Where seen

`main` at the trial sync; Node 22; no data needed.
