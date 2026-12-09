# Campus Opportunity Finder — MLH GHW CHALLENGE 1: Build a Mini App with Grok Build

## What was built
A single-file web app (`index.html`, 18,630 bytes, zero external dependencies) that helps
university students browse campus opportunities — internships, competitions, club events
and workshops — with live text search, category filter buttons, sort-by-deadline, automatic
highlighting of deadlines within 7 days, and a dark-mode toggle. It ships with 10 sample
opportunities, thematically aligned with the user's campus-agent project (campus scene).

## Submission text (the required two sentences)
Grok Build scaffolded the entire Campus Opportunity Finder from a single prompt — a complete
single-file HTML app with search, category filters, deadline sorting and urgent-deadline
highlighting for campus internships, competitions and events. In a second pass, Grok Build
iterated on the app and added a working dark-mode toggle while keeping every existing
feature intact.

## How it was built (Grok Build CLI, model grok-4.7)
1. `grok -p "<build prompt>" --always-approve` — Grok Build created `index.html` from scratch
   (full output in `grok-session.log`).
2. `grok -p "<add dark mode toggle>" --always-approve` — iteration pass; the edit was applied
   (file grew 16,924 → 18,630 bytes, `#theme-toggle` button present) although the run's final
   verification turn hit the max-turns limit (see note appended in `grok-session.log`).

## Run verification (2026-12-09)
- Served locally with `python3 -m http.server`: **HTTP 200, 18,630 bytes**.
- Embedded JavaScript extracted and checked with `node --check`: **syntax OK**.
- Data check: 10 opportunities parsed; deadline logic verified against 2026-12-09 —
  4 items fall within 7 days (2026-12-10, 12-12, 12-15, 12-16) and would be highlighted.
- A screenshot could not be produced inside this VM (the system Chromium is policy-locked
  to the Hatch browser); open `index.html` in any browser to view it running.

## Files
- `index.html` — the app
- `grok-session.log` — Grok Build's own output for both runs (evidence)
- `grok-session-iteration.log` — raw output of the iteration run
