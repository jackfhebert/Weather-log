# Design Sketch: Weather Log

This is an early architecture sketch, not a final design. It captures the
stack decisions made so far so implementation can start from something
concrete.

## Components

1. **Cities config** — static file checked into the repo, listing the
   cities to track and how to locate them in the data source.
2. **Fetch job** — a Cloud Run Job, run once a day, that pulls forecast
   data per city from NWS and writes it to Firestore.
3. **Cloud Scheduler** — triggers the fetch job daily at 5:30am PST.
4. **Web service** — a Cloud Run service serving the report page. On each
   request it queries Firestore live for the past 10 days of forecast
   history per city.
5. **Firestore** — stores forecast and actual-observation records.

```
Cloud Scheduler (cron, 5:30am PST)
        |
        v
Cloud Run Job (fetch) -----> NWS API (api.weather.gov)
        |
        v
    Firestore
        ^
        |
Cloud Run Service (web) <---- user visits home page
```

## Cities config

A static JSON (or YAML) file, one entry per tracked city:

```json
[
  {
    "slug": "green-lake",
    "name": "Seattle / Green Lake, WA",
    "category": "general",
    "lat": 47.6807,
    "lon": -122.3284,
    "nws": { "office": "SEW", "gridX": 124, "gridY": 67 }
  }
]
```

`category` (`general` | `ski`) drives which fields the report page
emphasizes (snow totals for ski cities, rain/sun for general ones).

The `nws` block (office/gridX/gridY) is what NWS actually needs to fetch a
forecast, and is resolved from `lat`/`lon` via a one-time call to
`GET /points/{lat},{lon}`. Since a city's grid location never changes, we
resolve it once (e.g. with a small setup script) and commit the result into
the config, rather than calling `/points` on every fetch.

## Data source: National Weather Service (api.weather.gov)

- Free, no API key. Requires a descriptive `User-Agent` header (app name +
  contact email) per NWS's usage policy.
- Forecast data: `GET /gridpoints/{office}/{gridX},{gridY}/forecast` for
  human-readable day/night periods (temperature, short forecast text,
  precipitation probability), or the raw
  `GET /gridpoints/{office}/{gridX},{gridY}` endpoint for numeric time
  series (`maxTemperature`, `minTemperature`, `quantitativePrecipitation`,
  `snowfallAmount`, etc.) — the raw endpoint is the better fit since we
  want structured numbers, not prose.
- **Forecast horizon is ~7 days**, not 10. That's within the PRD's "7–10
  days" range (7 was the accepted floor), so this just means M will be 7
  in practice.
- **Open gap: "actual" observed weather isn't part of the forecast
  endpoints.** NWS exposes raw station observations
  (`GET /stations/{stationId}/observations`), which are hourly, not daily
  summaries. Getting an "actual daily high/low/precip/snow" means picking
  a representative station per city and aggregating its hourly
  observations ourselves. This needs a decision before the fetch job can
  be built (which station per city, and how to roll up snow/precip
  safely e.g. handling missing hours).

## Fetch job (Cloud Run Job)

- Triggered daily by Cloud Scheduler at 5:30am PST
  (`cron: 30 5 * * *`, timezone `America/Los_Angeles`).
- Cloud Scheduler can invoke a Cloud Run Job execution directly via the
  Cloud Run Admin API (HTTP target, OAuth token) — no separate cron
  service needed beyond Scheduler + Run.
- Per run, for each configured city:
  - Fetch the current forecast grid data and write one Firestore document
    per (city, target date) covered by the forecast.
  - Fetch/aggregate the prior day's station observations and write (or
    update) that day's "actuals" document.

## Storage: Firestore

Two top-level collections:

**`forecasts`** — one document per (city, target date, forecast date):
- doc ID: `{citySlug}_{targetDate}_{forecastDate}`
- fields: `citySlug`, `targetDate`, `forecastDate`, `daysOut`, `highF`,
  `lowF`, `precipProbability`, `precipIn`, `snowIn`, `conditions`,
  `fetchedAt`

**`actuals`** — one document per (city, date):
- doc ID: `{citySlug}_{date}`
- fields: `citySlug`, `date`, `highF`, `lowF`, `precipIn`, `snowIn`,
  `conditions`, `stationId`

Deterministic doc IDs make the daily write idempotent (safe to re-run the
fetch job without creating duplicates).

## Serving the report page

- No caching layer — the web service queries Firestore directly on every
  request: for each configured city, fetch `forecasts` where
  `citySlug == X` and `targetDate` is within the past 10 days, plus the
  matching `actuals` docs, then group/render server-side.
- This is not the efficient approach (it re-queries Firestore per visit
  for the same data), but it's the simplest to iterate on, and traffic is
  expected to be a single user checking occasionally — acceptable for now.
- Output is plain server-rendered HTML, one section per city, per the PRD.

## Open questions before implementation

- Actuals: which station per city, and how to aggregate hourly
  observations into daily high/low/precip/snow.
- Firestore composite index needed for the `citySlug` + `targetDate`
  range query.
- Exact IAM setup for Cloud Scheduler → Cloud Run Job invocation.
- NWS `User-Agent` contact string to use.
