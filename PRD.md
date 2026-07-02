# Product Requirements Document: Weather Log

## Problem

Weather forecasts change constantly in the days leading up to an event, but
once the day passes, those earlier forecasts are gone — there's no easy way
to look back and ask "how good was the forecast?" This matters most when
plans depend on the weather: is Saturday actually going to be nice, will
Snoqualmie get powder or rain, is a beach day worth planning around a
forecast made five days out?

Weather Log records forecasts every day for a small set of cities, and lets
the user look back and see, for any given day, the full history of what was
predicted versus what actually happened.

## Goals

- Track daily weather forecasts for a fixed, small list of cities.
- For any given day, show the sequence of forecasts made for that day over
  the preceding N days (N is likely 7 or 10), plus the actual observed
  weather for that day once it has passed.
- Make forecast accuracy/variance visible at a glance, per city and per day.
- Support both general "is this a nice day" questions (temperature,
  precipitation/rain vs. sun) and ski-specific questions (snow totals,
  precip type) for the mountain locations.

## Non-goals

- No forward-looking forecast display (this is not a weather app for
  planning tomorrow).
- No user accounts, multi-user support, or arbitrary city search — the city
  list is fixed and small.
- No mobile app, notifications, or alerting.
- No design doc or implementation in this phase — this PRD defines *what*,
  not *how*.

## Cities

Fixed list, all lowercase-friendly identifiers for reference:

1. Seattle / Green Lake, WA — general weather / weekend plans
2. Snoqualmie Pass, WA — ski conditions
3. Alpine Meadows, CA (Lake Tahoe) — ski conditions
4. Rancho Bernardo, CA (San Diego) — general weather

Ski locations (Snoqualmie Pass, Alpine Meadows) additionally care about snow
totals and precipitation type. General locations (Green Lake, Rancho
Bernardo) care primarily about temperature and rain/sun.

## Data to capture per forecast

For each city, each day a forecast is fetched, and for each future date that
forecast covers, capture:

- Forecast date (the day the forecast was made)
- Target date (the day being forecast)
- Days-out (target date − forecast date; the "lead time")
- Predicted high/low temperature
- Predicted precipitation (probability and/or expected amount)
- Predicted conditions summary (e.g., sunny, rain, snow)
- Predicted snow accumulation (for ski cities)

Once the target date has passed, capture the actual observed values for the
same fields (actual high/low, actual precipitation, actual conditions,
actual snowfall).

## Core feature: forecast history view

For each tracked city, and for a given target day (default: today, or any
past day with enough data), show:

- The actual weather for that day (once known).
- A row/entry for each forecast that was made for that day, from the most
  recent (day-of or day-before) back through N days out (7–10 days),
  showing what was predicted at that lead time.
- This makes it visually obvious whether forecasts for that day were stable
  or volatile as the day approached.

Grouped by city, one section per city, showing the last several days'
worth of these forecast histories (not just a single day).

## Accuracy scoring

For a given target day and city, compute a score describing how well the
forecast matched reality, at two levels:

1. **Day-of accuracy**: how close was the final (or near-final) forecast to
   actual conditions?
2. **Lead-time accuracy**: for each days-out bucket (1 day out, 2 days out,
   ... N days out), how close was the forecast made at that lead time to
   what actually happened?

Scoring should account for the fields that matter most:
- Temperature: difference between predicted and actual high/low.
- Wet vs. dry: did the forecast correctly predict rain/no-rain (binary or
  near-binary correctness matters more than exact precipitation amounts).
- Ski days: did the forecast correctly predict snow vs. rain vs. nothing,
  and how close was predicted snow total to actual — "great powder day"
  forecasts that turn into rain should score poorly.

The exact scoring formula is left open for the design phase, but the PRD
requirement is that some score (even a simple one, like an error value or a
"match/no match" flag per field) is computed and displayed per forecast
and/or per lead-time bucket.

## Webpage requirements

- Simple static/plain HTML display — no visual design polish needed.
- One section per city.
- Within each section, show the past N days, and for each of those days,
  the M forecasts (by lead time) that were made for it, plus the actual
  outcome.
- Accuracy score(s) shown alongside each day/forecast where available.
- No interactivity requirements beyond basic navigation (e.g., picking
  which day to view) — keep it minimal.

## Open questions for design phase

- Which weather data source(s) to use, and how forecast history is
  captured (need to poll/store daily, since providers generally don't
  expose historical forecast archives).
- Exact scoring formula per field and how to combine into a single score.
- Storage format/mechanism for accumulated forecast history.
- How far back "past N days" defaults to, and whether it's configurable.
