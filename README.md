# Weather Log

Weather Log tracks how weather forecasts change over time and compares them
against what actually happened. Instead of showing the forecast for the
future, it looks backward: for a given day, it shows every forecast that was
made for that day over the past N days, alongside the actual observed
weather.

This makes forecast accuracy visible. Was Saturday's "sunny" forecast stable
all week, or did it flip back and forth? Did the powder day at Snoqualmie
actually deliver, or did the snow turn to rain?

## Cities tracked

- Seattle / Green Lake, WA
- Alpine Meadows, CA
- Snoqualmie Pass, WA
- Rancho Bernardo (San Diego), CA

## Status

Early planning stage. See [PRD.md](PRD.md) for the product requirements
and [DESIGN.md](DESIGN.md) for the architecture sketch. No implementation
yet.

## Development workflow

`main` should always be solid. Work happens on a feature branch and only
gets merged into `main` once it's in good shape — don't push
work-in-progress directly to `main`.
