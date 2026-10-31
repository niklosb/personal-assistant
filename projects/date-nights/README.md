# Date Nights

Goal: consistently plan good date nights by learning from history instead of
starting from scratch each time.

## Workflow

1. **Log history** — import past date nights from the calendar into the
   vault (`date-night-log-history` skill). Ratings start blank.
2. **Rate** — the user rates each logged date night after the fact.
3. **Plan** — a skill surfaces specific options based on:
   - **Preference** — learned from rating history.
   - **Variety** — what's been done recently vs. not, from tag recency.
   - **Uniqueness/opportunity** — what's currently happening in the city.

All three steps are built: `date-night-log-history` (import), `date-night-rate`
(fill in `rating`/`notes` on logged nights), `date-night-plan` (preference +
variety + a web-search step for city opportunities). `date-night-plan`'s
suggestions are only as good as the rating history behind them — thin
history still means weak recommendations, so keep running `date-night-rate`
periodically.

## Note schema

Vault location: `vault/Wiki/Date Nights/`. One note per date night, filename
`YYYY-MM-DD - <short title>.md`.

```yaml
---
type: date-night
date: 2026-06-14
tags: [date-night, dinner, japanese]   # drives variety/recency reasoning later
venue: "Nobu"
neighborhood: ""
cost: ""
rating: null        # 1-5, filled in by the user after the fact
notes: ""
---
```

Free-text body of the note can hold anything extra worth remembering
(what worked, what didn't, follow-up ideas).

## Tag taxonomy (starter — extend freely, not a fixed enum)

Always include `date-night` plus 1+ descriptive tags, e.g.:

- `dinner`, `brunch`, `drinks`
- `movie`, `live-music`, `show`, `comedy`
- `activity/outdoor`, `activity/indoor`, `game-night`
- `weekend-trip`, `at-home`
- cuisine/genre tags as useful: `japanese`, `italian`, `jazz`, ...

## Roadmap

- [x] `date-night-log-history` skill — extract calendar events, categorize
      and confirm with the user, write notes.
- [x] `date-night-rate` skill (built 2026-10-31) — prompt to fill in
      `rating`/`notes` on logged nights that are missing them.
- [x] `date-night-plan` skill (built 2026-10-31) — preference + variety +
      city-opportunity based suggestions, using a web search step for
      "what's happening in the city."
