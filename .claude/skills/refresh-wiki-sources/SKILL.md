---
name: refresh-wiki-sources
description: Check whether vault notes are stale relative to their Google Drive source documents (compares each note's `## Sources` table against live Drive modifiedTime) and refresh any that have drifted. Use when the user has edited a source document in Drive directly and wants the corresponding wiki note updated, or wants a periodic staleness check across notes.
---
# Refresh Wiki Notes From Drive Sources

Goal: notes created by `ingest-drive-frontier` end with a `## Sources`
table — a point-in-time snapshot of Google Docs/Sheets the user edits
directly in Drive. This skill detects drift (a source doc changed since the
note's last sync) and, once confirmed, re-syncs only the affected note(s).
The vault note is a cache of the Drive source, not the record of truth — the
user edits Drive directly, so never treat a hand-edit to the vault note as
authoritative over a newer Drive change.

Frontmatter is never used for this — it stays flat/scalar only across this
vault (Obsidian's Properties panel can't render structured data), so source
provenance always lives in the body's `## Sources` table instead.

## Steps

1. **Scope the check.** If the user named a note, domain (e.g. "check my
   house notes"), or property, scope to that. Otherwise scan `vault/Wiki/`
   and `vault/Projects/` for notes containing a `## Sources` heading.

2. **Compare modified times.** For each row in a note's `## Sources` table,
   extract the Drive ID from its `Link` column
   (`https://drive.google.com/open?id=<drive_id>`) and call
   `mcp__claude_ai_Google_Drive__get_file_metadata` on it (metadata only —
   cheap, no content fetch). Compare the returned `modifiedTime` to the
   row's `Synced` column. Flag any where Drive's timestamp is newer. If
   the lookup fails (file deleted/moved/permission changed), flag that too
   rather than silently skipping it.

3. **Report drift before touching anything.** List which notes/sources are
   stale. If nothing is stale, say so and stop — don't proceed to refresh.

4. **Confirm before refreshing.** Ask which stale sources to refresh (batch
   is fine) — same interactive, confirm-before-write spirit as `intake` and
   `ingest-drive-frontier`. Don't silently rewrite a note just because its
   source changed.

5. **Re-fetch and propose an update.** Read the current Drive content for
   each confirmed-stale source and propose specific edits to the section(s)
   of the note that came from it — not a full rewrite of the whole note
   when only one section's source changed. Show what's changing before
   writing.

6. **Write the update** once confirmed, and bump that row's `Synced` value
   in the `## Sources` table to the new Drive `modifiedTime`.

7. **Summarize.** Report which notes were refreshed, which were checked and
   already current, and which stale ones were reviewed but declined/
   deferred.

## Notes

- Read-only against Drive — never writes, moves, or renames anything there.
  Same hard constraint as `ingest-drive-frontier`.
- Cheap by design: step 2 only fetches metadata, so checking freshness
  across many notes is fast. Only fetch full content for sources confirmed
  stale in step 2.
- User-invoked, on demand — don't run this automatically as a side effect
  of other skills or every session; the user knows when they've edited a
  Drive doc and can ask.
- A note with no `## Sources` section wasn't Drive-ingested (hand-written,
  or predates this schema) — skip it, don't retroactively add tracking
  without asking first.
- If a note only cites a document by name/location without transcribing
  facts from it (see `ingest-drive-frontier` step 5), that document has no
  `## Sources` row and isn't checked here — that's expected, not a gap.
