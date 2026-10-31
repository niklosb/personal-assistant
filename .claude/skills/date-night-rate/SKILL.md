---
name: date-night-rate
description: Prompt the user to rate logged-but-unrated date nights (rating:null in Wiki/Date Nights/), filling in rating and notes per the schema in projects/date-nights/README.md. Use when the user wants to catch up on rating past date nights, or periodically to keep rating history current for future planning.
---

# Rate logged date nights

Goal: fill in `rating`/`notes` on date-night notes that were logged but
never rated, since the future `date-night-plan` skill needs real rating
history to learn from. See `projects/date-nights/README.md` for the full
schema — read it first if you haven't already.

## Steps

1. **Find unrated nights.** Scan `vault/Wiki/Date Nights/` for notes with
   `rating: null` (or missing a rating field entirely).

2. **Ask, batched.** Present them to the user in one batch (oldest first
   is usually least memorable — consider asking the most recent ones
   first since they're freshest), not one-by-one. For each: ask for a
   1-5 rating and optionally a short note on what worked/didn't. Let the
   user skip one if they genuinely don't remember — leave `rating: null`
   rather than guessing, and don't ask again next time this skill runs
   unless they ask to revisit it.

3. **Write.** Update each confirmed note's `rating` and `notes`
   frontmatter fields in place — no other changes to the note.

4. **Summarize.** Report how many were rated, how many were skipped (and
   left `null` by the user's choice), and how many unrated nights remain
   if the user stopped partway through.

## Notes

- This is interactive by nature — don't guess a rating. A `null` left by
  explicit user choice ("I don't remember") is different from one that's
  just never been asked about; if you want to track that distinction,
  say so in the note's body rather than inventing a new frontmatter
  field (keep frontmatter flat/scalar — see "Note conventions" in the
  root `CLAUDE.md`).
- Natural to run this right after `date-night-log-history` imports new
  history, or on its own periodically (e.g. from the weekly debrief
  ritual — "how was the date night this week?").
