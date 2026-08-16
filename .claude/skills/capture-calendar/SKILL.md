---
name: capture-calendar
description: Pull Google Calendar events into the vault's Raw/Calendar/ inbox as unprocessed capture notes, one per event. Mechanical only — no categorization or filtering. Use when the user wants to refresh raw calendar captures for the intake pipeline to process later.
---

# Capture calendar events

Goal: mechanically dump calendar events into `vault/Raw/Calendar/` as raw
capture notes. This is capture only — no judgment, no filtering, no
categorization. That happens later, in the `intake` skill.

## Steps

1. **Get the date range.** Default to "since the last capture" — check
   `vault/Raw/Calendar/` for the most recent event date already captured
   and start from there. If `vault/Raw/Calendar/` is empty, default to the
   last 7 days. Ask the user if they want a different range.

2. **Pull events.** Use the Google Calendar MCP tools (`list_events` /
   `search_events`) over that range.

3. **Write one raw file per event** to
   `vault/Raw/Calendar/<event-id>.md`, keyed by the calendar event ID so
   re-running this skill is idempotent — skip any event ID that already
   has a file rather than overwriting it.

   ```yaml
   ---
   source: google-calendar
   event_id: "<calendar event id>"
   date: 2026-06-14
   title: "<event title, verbatim>"
   attendees: []
   ---
   <raw event description/location, verbatim, unedited>
   ```

4. **Summarize.** Report how many new raw files were written and how many
   were already present (skipped).

## Notes

- Do not decide what an event *is* here (date night, appointment,
  whatever) — that classification is the `intake` skill's job, working off
  what lands in `Raw/Calendar/`. This skill's only responsibility is
  getting calendar data into the vault verbatim.
- Don't delete or move anything out of `Raw/Calendar/` — that only happens
  when `intake` processes an item into `Processed/`.
