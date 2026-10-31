---
name: wiki-reflect
description: Weekly consolidation pass over the vault — runs intake on anything new in Raw/, scans recent notes for inline uncertainty markers and contradictions, and surfaces a small capped batch of clarifying questions instead of letting them sit unresolved. Use when the user wants to run (or schedule) a periodic review of what's accumulated in the vault, or asks to "reflect" on recent captures.
---

# Weekly wiki reflection

Goal: keep the vault's accuracy from decaying as capture volume grows, by
periodically looking back over what accumulated and resolving the handful
of things actually worth asking about — the markdown-vault version of the
"sleep-time compute"/memory-consolidation pattern used by other agent
memory systems. Capture (daily voice journal, calendar, manual drops)
should stay low-friction and immediate; this skill is where the
follow-up/gap-filling happens, on a slower cadence, so the two don't
compete for the user's attention in the same moment.

## Steps

1. **Clear the Raw/ backlog first.** If `vault/Raw/` has anything
   unprocessed, run through it the same way the `intake` skill does
   (propose destination, confirm, write, archive to `Processed/`) — don't
   duplicate that skill's logic here beyond invoking it inline. If `Raw/`
   is already empty, skip to step 2.

2. **Scan for open questions.** Look across `vault/Wiki/` (prioritize
   notes created/updated since the last reflection pass — check
   `Frontier.md` .bak dates or note mtimes as a rough cutoff if there's no
   explicit marker) for:
   - `_Confidence: inferred_` / `_Confidence: ambiguous_` markers and
     informal inline uncertainty ("unclear if...", "not confirmed",
     "???", "flag:", "worth a follow-up").
   - `## Gaps`/`## Gaps in source material` sections.
   - Contradictions between two notes about the same fact (e.g. a date or
     name that doesn't match across notes that reference each other).
   Compile a candidate list — don't filter hard yet.

3. **Cap it.** Rank candidates by how load-bearing the fact is (something
   that would mislead a future agent if left wrong > a minor cosmetic
   gap) and take the top 5. Log anything else found but not asked about —
   don't silently drop it.

4. **Ask or park, depending on how you're running:**
   - **Interactive (user present):** ask the capped batch of questions in
     one batch, not one-by-one. Write answers back into the relevant
     note(s), clearing the uncertainty marker/gap note once resolved.
   - **Unattended (scheduled):** you can't ask — append the capped
     questions to `vault/Wiki/Open Questions.md` (create it if it doesn't
     exist yet, same spirit as `projects/drive-ingestion/pending-decisions.md`)
     under a dated heading. Skip anything already logged there and still
     unanswered — don't re-ask the same question every week.

5. **Summarize.** Report what was cleared from `Raw/`, how many questions
   were asked/answered vs. parked to `Open Questions.md`, and roughly how
   many candidates were found but not surfaced (so nothing silently
   vanishes from view).

## Notes

- This is explicitly the slower-cadence counterpart to daily capture —
  don't ask clarifying questions at capture time (see `daily-debrief`);
  that's what makes daily capture low-friction. Save the interrogation
  for this weekly pass.
- Keep the question cap real — flooding the user with everything
  ambiguous defeats the point. Five sharp questions beats twenty vague
  ones.
- If `vault/Wiki/Open Questions.md` has entries older than a few cycles
  with no answer, don't keep re-surfacing them at the same priority —
  note that they're stale/snoozed in the summary rather than pretending
  they're new.
