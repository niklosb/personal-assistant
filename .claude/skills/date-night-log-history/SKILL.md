---
name: date-night-log-history
description: Import past date nights from Google Calendar into the Obsidian vault as individual notes, with the user categorizing and confirming each candidate event. Use when the user wants to build or backfill their date night history/log.
---

# Log date night history

Goal: find past date nights on the user's Google Calendar and turn confirmed
ones into notes in `vault/Wiki/Date Nights/`, per the schema in
`projects/date-nights/README.md`. Read that file first if you haven't
already — it defines the frontmatter fields and tag taxonomy to use.

## Steps

1. **Get the date range.** Ask the user what range to search (e.g. "last 12
   months", or specific dates) unless they already gave one.

2. **Pull candidate events.** Use the Google Calendar MCP tools
   (`search_events` / `list_events`) over that range. Cast a wide net — look
   for evening/weekend two-person events, restaurant/venue-sounding titles
   or locations, recurring patterns that look like a standing date night.
   Don't try to be clever/certain here; the goal is a candidate list, not a
   final answer — over-include rather than filter silently.

3. **Categorize and confirm with the user.** Present candidates in
   reasonably sized batches (not one giant wall, not one-by-one if there are
   many). For each, get:
   - Confirm: is this actually a date night? (skip if no / not sure and the
     user says skip)
   - Tags: propose tags from the taxonomy in
     `projects/date-nights/README.md` based on the title/location, let the
     user correct/add.
   - Venue/neighborhood/cost if it's obvious from the event details;
     otherwise leave blank rather than guessing.
   Batch the back-and-forth efficiently — don't make the user confirm every
   single field of every single event turn by turn if a bulk "yes to all of
   these, here are tag corrections" flow is faster for them.

4. **Write notes.** For each confirmed event, create
   `vault/Wiki/Date Nights/YYYY-MM-DD - <short title>.md` using the schema from
   `projects/date-nights/README.md`. Always set `rating: null` — ratings are
   filled in by the user afterward, not part of this skill. If a note for
   that date/title already exists, skip it and mention the skip rather than
   overwriting. Add/update each new note's one-line entry in
   `vault/Wiki/Index.md` in the same pass.

5. **Summarize.** Report how many notes were created and how many
   candidates were skipped/declined.

## Notes

- This is inherently interactive — don't try to silently auto-import
  everything that looks like a match. Calendar titles alone are not a
  reliable signal for "this was a date night."
- Ratings are explicitly out of scope here (see roadmap in
  `projects/date-nights/README.md`) — don't ask the user to rate events
  during this flow, just log them.
