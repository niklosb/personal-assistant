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
  Symlinked here as `./vault`. It's the canonical, human-browsable knowledge
  graph — organized as one top-level folder per life domain (`Family/`,
  `Friends/`, `Date Nights/`, ...), plus daily notes at the root.
  The symlink is an absolute path tied to this machine — if the vault moves,
  recreate it with `ln -s <new-path> vault`.
- **Claude's built-in memory** (`~/.claude/projects/.../memory/`) stays
  reserved for how-to-collaborate feedback (this harness's own memory
  system) — not domain knowledge. Don't duplicate vault content there.

## How automation is built

Each capability is a **Claude Code Skill** under `.claude/skills/<name>/`,
invoked as a slash command. Skills read/write notes in `./vault`.

## Project index

| Project     | Vault folder      | Skills                                              | Status                                    |
|-------------|--------------------|------------------------------------------------------|--------------------------------------------|
| Date Nights | `vault/Date Nights/` | `date-night-log-history` | History import built; ratings + planning skill are next. See `projects/date-nights/README.md`. |

## Adding a new project

1. Add a folder in the vault for it (top-level, matching the existing
   `Family/`/`Friends/`/`Date Nights/` convention).
2. Add `projects/<name>/README.md` describing goals, any note schema, and
   roadmap.
3. Add skills under `.claude/skills/` as needed.
4. Add a row to the project index above.
