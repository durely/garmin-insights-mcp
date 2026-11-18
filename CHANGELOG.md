# Changelog

All notable changes to this project. Versions follow [semantic versioning](https://semver.org).

## Unreleased

- **Fix:** `garmin_analyze_activity` calculated TSS from elapsed time, so a ride with a long pause (a trainer ride left paused, a long coffee stop) got a far too high TSS: an hour of riding, a two hour pause and another hour of riding at intensity factor 0.8 gave 256 instead of 128. TSS now uses the moving time (the device timer of the analysed session), and the analysis reports it as `moving_s` next to `duration_s`. Intensity factor and normalized power were not affected. Activities without pauses give the same TSS as before.

## 0.5.2

- **MCP Registry:** listed as `app.durely/garmin-insights-mcp`, with the npm package and the Docker image (both run locally). Published by the release workflow.
- **Fix:** an empty setting (e.g. `GARMIN_MCP_TIMEZONE=""`) now counts as unset instead of stopping the server. Clients that install from the registry can pass fields you leave empty this way.

## 0.5.1

Documentation only; the server is unchanged.
- **README:** install with `npx -y @durely/garmin-insights-mcp` or the `ghcr.io/durely/garmin-insights-mcp` image instead of cloning and building. Building from source moved to [How it works](docs/how-it-works.md#running-from-source).
- **README:** clearer key setup: run `auth` in your own terminal; the key stays out of your client config.

## 0.5.0

First public release.
- **21 tools** for activities, laps, second-by-second streams, training load and fitness, recovery, sleep, HRV, intraday data, body composition, nutrition and women's health, plus read-only SQL over the cache.
- **Local cache:** syncs your full history into SQLite once and keeps it up to date; the last 150 days also keep intraday detail.
- **FIT files:** laps, swim lengths and time series come from each activity's original file.
- **Analysis:** time in zones, aerobic decoupling, best efforts, fitness/fatigue/form and comparisons of similar sessions.
- **`auth` command:** checks your Personal API key with Garmin and saves it (`auth --check` only checks it).
- **Docker image** for running without Node.js.
