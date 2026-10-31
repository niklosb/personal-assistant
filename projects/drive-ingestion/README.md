# Drive Ingestion

Goal: do a one-time sweep of the user's entire Google Drive (`My Drive`),
turning what's worth keeping into permanent notes in `vault/Wiki/` or
`vault/Projects/`, one Drive folder at a time, without losing track of
what's been looked at.

This is distinct from the `intake` pipeline (`vault/Raw/` → `Wiki/`/
`Projects/`), which processes *new* captures going forward. Drive ingestion
is a *backlog* sweep over content that already exists in Drive and predates
this vault entirely — old house records, tax documents, journals, etc.
Once the backlog is cleared, this project's job is done; ongoing capture
stays with `capture-calendar`/`intake`.

## Workflow

1. **Seed the frontier** — snapshot every top-level folder in the user's
   Drive root into `vault/Projects/Drive Ingestion/Frontier.md`, status
   `pending`. Done once, already complete (see status below).
2. **Process one frontier item at a time** — the `ingest-drive-frontier`
   skill picks the next `pending`/`in-progress` row, explores that Drive
   folder, proposes destination Wiki/Projects notes, confirms with the
   user, writes/updates notes, and marks the row `done`.
3. Repeat until the frontier is empty.

## Frontier schema

Vault location: `vault/Projects/Drive Ingestion/Frontier.md`. A single
living note, not one-per-item — it's a tracking table, not content.

Top-level table: one row per Drive-root folder (`Drive Folder`, its Drive
file ID, `Status` — `pending` / `in-progress` / `done`, proposed
`Destination` Wiki/Projects folder(s), free-text `Notes`).

A folder that turns out to bundle multiple distinct topics (e.g. `Housing`
containing three separate properties) gets a `## <Folder> sub-items` table
immediately below the top-level row, same columns, so the top-level row can
stay `in-progress` while sub-items are tracked individually. Loose files
that don't warrant their own sub-item row can be lumped into one row (e.g.
"Housing root docs — batch A") — don't create a row per file.

Statuses are set by whoever processes that row (a skill run or manual
work) — there's no separate audit log; the frontier table *is* the status.

**Standing automation policy (decided 2026-10-31, broadened same day):**
scheduled/unattended runs **default to processing, not parking.** They make
the destination, granularity and skip decisions themselves and record the
reasoning in the frontier row. Nik's own records (compensation, reviews,
finances, taxes, employment docs) are in scope — summarize, omit
account/ID numbers and contact details. Only the most sensitive material is
parked in `pending-decisions.md`: therapy/mental-health, genetics, abuse or
causes of death; other people's own records (default: leave out and note);
intimate/relationship content (`Love`, `Personal`); and `SecureVault`.
See the skill's Notes section for the full wording. Parking should be rare.
This replaced the earlier default of parking almost everything, which is
why the frontier stalled for weeks on folders that didn't need a decision.

## Staying in sync with the source

The user edits the original Google Docs/Sheets directly (not the vault
notes) — the vault is an AI-reference cache, not the record of truth, and
will drift stale as source docs change. Every note `ingest-drive-frontier`
writes ends with a `## Sources` markdown table in the body (one row per
source doc actually transcribed into the note — columns `Document`, `Link`
as a clickable `[Open in Drive](https://drive.google.com/open?id=<drive_id>)`
link, and `Synced`, that doc's Drive `modifiedTime` at ingestion time). The
`refresh-wiki-sources` skill compares live Drive `modifiedTime` against each
row's `Synced` value (metadata-only, cheap) and, once the user confirms,
re-syncs only the notes/sections that actually drifted. Run it on demand
after editing a source doc, or periodically — it's not automatic.

**Frontmatter stays flat and scalar only** (`type`, `tags`, simple string/
date fields) across every note in this vault, including Drive-ingested
ones — Obsidian's Properties panel can't render a nested list of objects,
so provenance data belongs in the body table above, never in frontmatter.
This was a deliberate correction: `sources:` frontmatter was the original
design and was migrated to the `## Sources` table format 2026-08-16 after
it didn't render cleanly in Obsidian.

**One note per real-world entity, not per source document.** A house, a
person, or a pet gets one consolidated note pulling facts from many Drive
docs — not a note per document. When content is genuinely shared across
multiple entities (a pet-care routine shared by two pets, a tax situation
spanning two properties) rather than belonging to one, use a hub/reference
note (`type: <domain>-reference`) that each entity note links to via
`[[wikilink]]`, instead of duplicating the content or forcing it into one
entity's note. See `vault/Wiki/Pets/Cat Care Routine.md` and
`vault/Wiki/House/Property Tax & Homestead.md`.

## Status

- Drive root frontier seeded 2026-08-16 (~23 top-level folders).
- `Housing` → `12532 Labrador Cv` (current house) processed 2026-08-16 into
  `vault/Wiki/House/`. Housing root docs partially processed (Housing
  History, Property Tax Strategy, Dream Home). `13107 Elysian Fields Cove`
  and `332 Doddridge` (rental properties) still pending → will land in
  `vault/Wiki/Rental Properties/` when processed.
- Everything else in the frontier is untouched.

## Roadmap

- [x] Seed frontier from Drive root.
- [x] Process `Housing` → `12532 Labrador Cv` (current house).
- [ ] `ingest-drive-frontier` skill — pick next frontier item, process it,
      update the frontier. Built 2026-08-16, not yet run end-to-end on a
      fresh item.
- [ ] Work through remaining frontier rows (Rental Properties, Pets,
      Travel, Financial, Taxes, Medical, Family, etc.) over future
      sessions.
