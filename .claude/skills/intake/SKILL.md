---
name: intake
description: Process everything sitting in the vault's Raw/ inbox (daily logs, raw calendar captures, manual drops) into permanent notes under Wiki/ or Projects/, with the user confirming classification, then archive the raw source to Processed/. Use when the user wants to clear out or process their raw capture inbox.
---

# Intake: process Raw/ into Wiki/ or Projects/

Goal: turn unprocessed captures in `vault/Raw/` into permanent, organized
notes, with the user confirming classification decisions — then move the
raw source into `vault/Processed/` so it's never reprocessed.

Read `vault/Wiki/` and `vault/Projects/` first to see what domain folders
and active projects already exist, so proposals are grounded in the real
structure rather than invented.

## Steps

1. **Scan `vault/Raw/`** (all of `Daily Logs/`, `Calendar/`, `Inbox/`,
   recursively) for files. Presence in `Raw/` means "not yet processed" —
   there's no separate status flag.

2. **Propose a destination for each item**, batched for the user rather
   than one-by-one:
   - An existing `Wiki/<domain>/` folder (e.g. a calendar event about a
     doctor visit → `Wiki/Medical/`).
   - A new `Wiki/<domain>/` folder, if nothing existing fits and this looks
     like the start of an evergreen topic area.
   - `Projects/<name>/`, if it's clearly tied to a time-bound initiative
     with an end state rather than ongoing/evergreen knowledge.
   - Whether it should become a **new note** or **update an existing
     note** (e.g. a calendar event that's just one more instance of a
     recurring thing already tracked).
   - A domain-specific skill instead, when one exists and fits better
     (e.g. a date-night-shaped calendar event might be better handled by
     `date-night-log-history`'s own schema/taxonomy — flag it and ask
     rather than freelancing a competing format in `Wiki/Date Nights/`).
   Propose tags/frontmatter fitting whatever convention that destination
   folder already uses (check existing notes there — e.g.
   `projects/date-nights/README.md` documents the Date Nights schema).

3. **Confirm with the user.** Let them approve in bulk, correct individual
   items, or say "skip" for anything not worth keeping (skipped raw items
   still move to `Processed/` — declining to keep something is still a
   processed decision, not a reason to leave it sitting in Raw/ forever).

4. **Write/update destination notes**, then move each processed raw file
   from `Raw/...` into `Processed/`, keeping its original filename. If a
   note lands in `Wiki/` (new or renamed), add/update its one-line entry in
   `vault/Wiki/Index.md` in the same pass. If it names a person without
   their own page yet, give them one and add them to `vault/Wiki/People.md`.

5. **Summarize.** Report how many notes were created/updated, how many raw
   items were skipped-but-archived, and what's left unprocessed in `Raw/`
   (if the user stopped partway through).

## Notes

- Don't silently auto-file anything — raw captures are too ambiguous
  (a calendar event alone doesn't say which domain it belongs to).
  Confirmation is the point of this skill.
- Never delete a raw file outright; it always moves to `Processed/` so
  there's an audit trail of what became what.
- If `Raw/` is empty, say so and stop — nothing to do.
