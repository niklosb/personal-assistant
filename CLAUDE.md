# Personal Assistant

This repo is the automation layer for a personal AI assistant that spans many
life-domain projects over time (date nights, and more to come). It holds
*how* the assistant acts — skills and per-project context. It does not hold
personal knowledge itself.

## Where knowledge lives

Personal/domain knowledge (history, preferences, facts about people and
places) lives in an Obsidian vault, not in this repo and not in Claude's
built-in cross-session memory:

- **Obsidian vault**: `/Users/nbosnyak/Library/CloudStorage/GoogleDrive-niklosb@gmail.com/My Drive/Knowledge`
  Symlinked here as `./vault`. The symlink is an absolute path tied to this
  machine — if the vault moves, recreate it with `ln -s <new-path> vault`.
  The same vault is also directly accessible via a Google Drive connector
  (no local filesystem access needed) as the **"Knowledge"** folder in the
  user's Google Drive — useful for agents that only have Drive access, not
  a local dev environment.
- **Claude's built-in memory** (`~/.claude/projects/.../memory/`) stays
  reserved for how-to-collaborate feedback (this harness's own memory
  system) — not domain knowledge. Don't duplicate vault content there.

### Vault layout (intake pipeline)

```
vault/
├── Raw/            # unprocessed captures — dumb by design, nothing filtered/renamed on the way in
│   ├── Daily Logs/ # daily notes
│   ├── Calendar/   # raw calendar pulls, one file per event
│   └── Inbox/      # manual/misc captures
├── Processed/      # flat archive: raw items already ingested, moved here verbatim (dedup + audit trail)
├── Wiki/           # permanent, evergreen knowledge — one top-level folder per life domain
│   ├── Index.md    # one-line-per-note orientation index, grouped by domain
│   ├── People.md   # every named person in the vault, with a link to their page
│   ├── Nik.md      # the vault owner's own hub — links only, no restated content
│   ├── Open Questions.md  # knowledge-gap backlog, maintained by wiki-reflect
│   ├── Family/  Friends/  Career/  House/  Medical/  Finances/
│   ├── Rental Properties/  Taxes/  Travel/  Date Nights/
│   └── Hobbies/  Events/  Vehicles/
└── Projects/       # active, time-bound initiatives with an end state (distinct from Wiki's evergreen domains)
```

Flow: capture lands untouched in `Raw/` → an intake skill classifies it and
writes/updates a note in `Wiki/` (or `Projects/`) → the raw source moves to
`Processed/` so it's never reprocessed. Reach for:
- `capture-calendar` to pull calendar events into `Raw/Calendar/`.
- `intake` to process anything sitting in `Raw/` into `Wiki/`/`Projects/`.
- A domain-specific skill (e.g. `date-night-log-history`) when a project
  needs its own tailored capture+categorize+write flow instead of the
  general pipeline.

Note the naming collision: vault `Projects/<name>/` holds a project's
*content notes*; this repo's `projects/<name>/README.md` holds its
*automation spec* (schema, roadmap, skill docs). Different things, same
word.

### Note conventions

Every note in `Wiki/`/`Projects/` carries YAML frontmatter with at least
`type:` (the note's role within its domain, e.g. `house`, `house-reference`,
`trip`, `pet`, `friend`) and `tags:` (an array). Beyond that, domain-specific
fields (`status`, `address`, `start_date`/`end_date`, `purchased`, etc.)
follow whatever convention that domain's existing notes already use —
check before inventing a new field name for something an existing note
already tracks differently.

**Frontmatter stays flat and scalar only** — no nested lists/objects,
since Obsidian's Properties panel can't render them. Source provenance for
Drive-ingested notes instead lives in a `## Sources` markdown table at the
end of the note body (`Document`, `Link`, `Synced` columns), never in
frontmatter — see `ingest-drive-frontier`/`refresh-wiki-sources` for how
that table is written and kept in sync.

**Confidence.** When a fact is inferred or uncertain rather than directly
stated in a source, flag it inline in prose (existing practice — e.g. "an
inference, not stated in the sheet") rather than presenting it with false
confidence. A trailing `_Confidence: inferred_` or `_Confidence: ambiguous_`
marker is fine for a claim that would otherwise read as a plain fact.

**Orientation.** `vault/Wiki/Index.md` lists every Wiki note with a
one-line description, grouped by domain — check it before walking folders
to find something. Any skill that writes or moves a note in `Wiki/` should
update its line there in the same pass. `vault/Wiki/People.md` does the
same for named individuals — one page per person (in `Wiki/Family/` or
`Wiki/Friends/`), linked from every note that mentions them where that's
easy to do. Any skill that introduces a new named person should add them
there and give them a page, even a short one, rather than letting them
exist only as a mention inside someone else's note.

## How automation is built

Each capability is a **Claude Code Skill** under `.claude/skills/<name>/`,
invoked as a slash command. Skills read/write notes in `./vault`.

## Project index

| Project     | Vault folder           | Skills                                       | Status                                    |
|-------------|-------------------------|-----------------------------------------------|--------------------------------------------|
| Date Nights | `vault/Wiki/Date Nights/` | `date-night-log-history`, `date-night-rate`, `date-night-plan` | History import, rating pass, and planning skill all built. See `projects/date-nights/README.md`. |
| Estate Planning | `vault/Projects/Estate Planning/` | none (manual to-do tracker) | Reactivated 2026-10-31, high priority — Living Will unsigned, no trust/wills/LLCs set up yet despite the 2022 plan. See `projects/estate-planning/README.md`. |
| — (intake pipeline, not a life-domain project) | `vault/Raw/`, `vault/Processed/`, `vault/Projects/` | `capture-calendar`, `intake`, `daily-debrief`, `wiki-reflect`, `vault-lint` | General capture/processing pipeline, shared across all projects. `daily-debrief` is a low-friction daily capture ritual (talk to the Claude app, lands in `Raw/Daily Logs/`); `wiki-reflect` (weekly) and `vault-lint` (monthly) are scheduled cloud routines that consolidate/clean up afterward — see `~/.claude/plans/evaluate-this-project-ultimately-snuggly-lerdorf.md` for the roadmap these came from. |
| Drive Ingestion (one-time backlog sweep, not a life-domain project) | `vault/Projects/Drive Ingestion/`, writes into `vault/Wiki/*`/`vault/Projects/*` | `ingest-drive-frontier`, `refresh-wiki-sources` | Frontier seeded from Drive root; most top-level folders processed as of 2026-10-31 (Housing, Pets, Travel, Financial, Taxes, Medical, Family, Military, Professional, Career Development, Cyr Wheel, Projects - Events, ScannerPro). `Love`, `Personal`, `SecureVault` intentionally parked (see `pending-decisions.md`); School, Projects - Code, Vehicles, Moja Tu, Saved from Chrome still pending. Notes carry a `## Sources` table (Drive file ID + modifiedTime) so `refresh-wiki-sources` can detect drift when the user edits source docs directly. See `projects/drive-ingestion/README.md`. |

## Adding a new project

1. Add a folder in `vault/Wiki/` for it (matching the existing domain
   convention), or `vault/Projects/<name>/` if it's time-bound rather than
   evergreen.
2. Add `projects/<name>/README.md` describing goals, any note schema, and
   roadmap.
3. Add skills under `.claude/skills/` as needed — or rely on the general
   `capture-calendar`/`intake` pipeline if the project doesn't need
   bespoke capture logic.
4. Add a row to the project index above.
