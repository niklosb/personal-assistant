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
│   ├── Family/  Friends/  Career/  House/  Medical/
│   └── Rental Properties/  Taxes/  Travel/  Date Nights/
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

## How automation is built

Each capability is a **Claude Code Skill** under `.claude/skills/<name>/`,
invoked as a slash command. Skills read/write notes in `./vault`.

## Project index

| Project     | Vault folder           | Skills                                       | Status                                    |
|-------------|-------------------------|-----------------------------------------------|--------------------------------------------|
| Date Nights | `vault/Wiki/Date Nights/` | `date-night-log-history` | History import built; ratings + planning skill are next. See `projects/date-nights/README.md`. |
| — (intake pipeline, not a life-domain project) | `vault/Raw/`, `vault/Processed/`, `vault/Projects/` | `capture-calendar`, `intake` | General capture/processing pipeline, shared across all projects. |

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
