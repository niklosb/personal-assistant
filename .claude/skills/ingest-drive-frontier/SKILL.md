---
name: ingest-drive-frontier
description: Process the next pending item from the Drive ingestion frontier (vault/Projects/Drive Ingestion/Frontier.md) — explore that Google Drive folder, propose destination Wiki/Projects notes, confirm with the user, write the notes, and mark the frontier row done. Use when the user wants to continue the one-time Google Drive → vault ingestion sweep (see projects/drive-ingestion/README.md).
---

# Ingest next Drive frontier item

Goal: work through `vault/Projects/Drive Ingestion/Frontier.md` one row at a
time, turning a Google Drive folder into permanent notes in `vault/Wiki/`
or `vault/Projects/`, same spirit as the `intake` skill but sourced from
Drive instead of `vault/Raw/`.

Read `projects/drive-ingestion/README.md` first if you haven't already —
it explains why this exists and how it differs from `intake`.


## Vault path (local vs. scheduled/remote sessions)

`vault/` is a symlink to a Mac-only absolute path, so it is **dangling in
remote/scheduled sessions**. There, the vault is the connected Google Drive
folder mounted at `$HOME/mnt/GoogleDrive-niklosb@gmail.com/My Drive/Knowledge`
(read/write; deletes not permitted). Wherever this skill says `vault/`, use
`vault/` if it resolves, otherwise that mount. Check with `ls vault/Wiki`
first. The scheduled task must have the `GoogleDrive-…` folder connected.

## Steps

1. **Read the frontier.** Open
   `vault/Projects/Drive Ingestion/Frontier.md`. Find the next row with
   status `pending` or `in-progress` (top-level table first; if a
   top-level row is `in-progress`, check its sub-items table for the next
   `pending` sub-item). If several are pending, ask the user which one to
   do next rather than guessing priority — unless they already named one.

2. **Explore that Drive folder.** Use the Google Drive MCP tools
   (`search_files` with `parentId = '<folder ID>'`, paginating via
   `next_page_token`; `read_file_content` for docs/sheets; `get_file_metadata`
   if needed). Recurse into subfolders. If the folder is large or bundles
   several distinct topics (e.g. multiple properties, multiple people),
   treat each as its own sub-item rather than forcing one giant note —
   mirrors how `Housing` was split into `12532 Labrador Cv` /
   `13107 Elysian Fields Cove` / `332 Doddridge`.

3. **Check existing Wiki/Projects structure first.** Read whatever's
   already in the proposed destination folder (e.g. `vault/Wiki/House/` as
   an example of note granularity/frontmatter conventions) so new notes
   match established structure instead of inventing a new shape each time.

4. **Propose destination note(s) to the user**, batched, before writing:
   - Which `Wiki/<domain>/` or `Projects/<name>/` folder.
   - New note(s) vs. updating an existing note. Default to **one note per
     real-world entity** (a house, a person, a pet), not one note per
     source document — consolidate facts from many Drive docs into that
     entity's note. Only split into multiple notes when a folder actually
     bundles distinct entities (e.g. `Housing` → 3 separate properties).
   - When content is genuinely shared across multiple entities rather than
     belonging to one (e.g. a care routine shared by two pets, a tax
     situation spanning two properties), propose a **hub/reference note**
     (`type: <domain>-reference`) that the entity notes link to via
     `[[wikilink]]`, instead of duplicating the shared content into each
     entity note or forcing it into just one of them. See
     `Cat Care Routine.md` and `Property Tax & Homestead.md` for the
     pattern.
   - For content that's clearly stale/low-value (old bids, superseded
     paperwork, form-letter boilerplate), say so and propose leaving it
     out of the note body — cite it as a source document, don't
     transcribe it wholesale. Don't silently decide this without saying so.
   - Anything genuinely ambiguous in scope (spans multiple domains, unclear
     if evergreen vs. time-bound) — ask rather than guess.

5. **Write/update the notes** once confirmed. Keep frontmatter **flat and
   scalar only** — `type`, `tags`, and simple string/date fields (matching
   how every other note in this vault does frontmatter, e.g.
   `Doug Moore.md`) — Obsidian's Properties panel can't render nested
   lists of objects, so never put structured/multi-field data in
   frontmatter. Instead, end the note body with a `## Sources` section:
   a markdown table with one row per source doc actually transcribed/
   summarized into the note — columns `Document` (title), `Link`
   (`[Open in Drive](https://drive.google.com/open?id=<drive_id>)`), and
   `Synced` (that doc's Drive `modifiedTime` at the moment you read it —
   get it from `get_file_metadata` or the `search_files`/listing result,
   don't guess). This is what lets `refresh-wiki-sources` later detect
   drift when the user edits the source doc directly in Drive — the vault
   note is a synced cache, not the source of record. Don't add a row for
   documents you only cite by name without pulling facts from (e.g. legal
   PDFs referenced but not transcribed — see below). Prefer
   summarizing/structuring over verbatim transcription, especially for
   scanned legal documents (deeds, disclosures) — capture the facts that
   matter (dates, amounts, parties, account numbers) and name the source
   document rather than reproducing full boilerplate. Flag inferred/
   uncertain facts inline rather than stating them as given — see "Note
   conventions" in the root `CLAUDE.md`.

6. **Update `vault/Wiki/Index.md`** with a one-line entry for each note
   written/renamed this pass (skip this for `Projects/` notes — the index
   only covers `Wiki/`). If a note names a person who doesn't already have
   their own page in `Wiki/Family/` or `Wiki/Friends/`, give them one
   (even a short stub) and add them to `vault/Wiki/People.md` — don't
   leave them as just a mention inside someone else's note.

7. **Update the frontier.** Mark the row (or sub-item) `done`. If the
   folder turned out to bundle multiple topics, replace the single row
   with a `## <Folder> sub-items` table (see `Housing sub-items` in
   `Frontier.md` for the pattern) so partial progress is trackable. Note
   anything explicitly skipped/deferred and why, same as `intake` does for
   declined Raw/ items.

8. **Summarize.** Report which notes were created/updated, what got marked
   done in the frontier, and what (if anything) was reviewed but left
   pending for a later pass.

## Notes

- **Standing policy (decided 2026-10-31, broadened same day):** when running
  unattended (scheduled), **default to processing, not parking.** Make the
  call yourself on destination, granularity, what's stale/low-value, and
  what to skip (boilerplate, duplicates, copyrighted books/articles,
  proprietary code, blank templates, non-extractable files) and record the
  reasoning in the frontier row. Nik's own records — compensation and offer
  sheets, performance reviews, resignation/interview prep, recommendation
  letters, finances, tax and employment documents — are **in scope**:
  summarize them (keep figures that matter; leave out account/ID/
  confirmation numbers, passwords, phone/address/email) and flag
  inferences inline. Unsure about scope or destination: pick the most
  sensible option, say so in the note and frontier row, and move on.
  **Park only** (append to `projects/drive-ingestion/pending-decisions.md`)
  for the most sensitive material: (1) mental-health/therapy content,
  genetics, abuse, or causes of death; (2) another person's own records
  or history (spouse's forms/interviews, relatives' medical or family
  history) — default is to leave them out and note that, not to ask;
  (3) intimate/relationship content (e.g. `Love`, `Personal`) and
  `SecureVault` credentials/keys/IDs. For these, don't open files beyond
  the listing; park with a short note on what exists. Parking should be
  rare — if a run parks more than one or two items, re-read this policy.
  When running interactively with the user present, keep confirming as
  before.
- When a human is driving it interactively (not scheduled), like `intake`
  — don't silently write notes without confirming scope/destination first
  in that mode. Drive folders mix genuinely valuable records with stale
  drafts and form-letter boilerplate; judgment calls about what's worth
  keeping should be surfaced to the user, not made silently.
- Before writing anything from a sheet/doc with multiple tabs or
  sections, check whether any part of it is about someone other than the
  user (a spouse's own form, a family member's medical/abuse/mental-
  health history). Leave that part out and note that it was left out —
  the rest of the file is processed normally. The user's own records are
  not held to this bar.
- Don't delete or modify anything in Google Drive — this skill only reads
  from Drive and writes to the vault. The frontier row is what tracks
  "processed," not any change to the Drive file itself.
- If the frontier file doesn't exist yet, that means the frontier hasn't
  been seeded — stop and tell the user, don't invent one from a partial
  Drive listing.
