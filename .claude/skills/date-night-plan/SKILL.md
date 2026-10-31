---
name: date-night-plan
description: Suggest a date night based on rating history, tag/venue variety and recency, and what's currently happening in the city (via web search). Use when the user wants help planning or deciding on a date night.
---

# Plan a date night

Goal: surface specific, good options instead of starting from scratch —
weighing what's historically rated well, what hasn't been done recently
(variety), and what's actually available/happening right now. See
`projects/date-nights/README.md` for the schema and tag taxonomy this
reads from — read it first if you haven't already.

Needs real rating history to be useful — if most logged nights still have
`rating: null`, suggest running `date-night-rate` first rather than
planning on thin data.

## Steps

1. **Read history.** Scan `vault/Wiki/Date Nights/` for rated nights.
   Note: which tags/venues/neighborhoods correlate with high ratings;
   what's been done recently (last ~4-6 weeks) that variety should steer
   away from repeating immediately; any standout low ratings to avoid
   repeating the same mistake.

2. **Ask constraints.** Get anything not inferable: budget range,
   weeknight vs. weekend, how far ahead this is for, any specific
   craving/mood, whether trying something new vs. repeating a known
   favorite is preferred this time.

3. **Check what's happening.** Use a web search for current
   events/openings/limited-time things in the user's city for the
   relevant date range — this is the "uniqueness/opportunity" angle the
   ratings history alone can't give. Keep the search scoped (don't
   enumerate every restaurant in the city) — a handful of genuinely
   timely options (a touring show, a seasonal pop-up, a new opening) plus
   the history-informed fallback options.

4. **Propose a short list**, not one rigid answer — 2-4 options spanning
   a "known favorite" and a "something new," each with why it fits
   (rating history, variety, or timely opportunity), venue/cost if known.
   Let the user pick, combine, or reject all and ask for different
   angles.

5. **Don't write a note yet.** This skill only plans — the actual
   `Wiki/Date Nights/` note gets created after the fact (by `intake`,
   `date-night-log-history`, or the daily debrief → weekly reflection
   pipeline), same as how it works today. Planning here isn't the same
   event as logging it happened.

## Notes

- This explicitly depends on `date-night-rate` having real data to work
  with — thin/all-null rating history means weak recommendations. Say so
  rather than pretending the history-based reasoning is solid when it
  isn't.
- The city-opportunity search is a web search, not a vault lookup — don't
  confuse the two data sources in the proposal (make clear which
  suggestions come from history vs. from what's currently happening).
