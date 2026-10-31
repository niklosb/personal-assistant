---
name: vault-lint
description: Monthly automated hygiene sweep of the vault — finds broken [[wikilinks]], Drive-sync-conflict filenames (stray "(1)"/"(2)" suffixes), notes missing from Wiki/Index.md or Wiki/People.md, and notes missing baseline type:/tags: frontmatter. Use when the user wants a vault health check, or asks to clean up/audit the vault.
---

# Vault health check (lint)

Goal: catch the kind of silent rot found by hand once already in this
vault (broken wikilinks from renamed/misnamed files, a duplicate tracking
file, stray stub notes) before it reaccumulates, especially as capture
volume grows via daily journaling and the Drive backlog sweep.

## Steps

1. **Broken wikilinks.** Extract every `[[wikilink]]` target across
   `vault/Wiki/` and `vault/Projects/` (excluding `Raw/`/`Processed/` and
   `.bak` files) and check each resolves to an actual note filename
   (ignore links inside backticks/code spans — those are often
   historical-record mentions of a now-fixed link, not live references).
   Report any that don't resolve, and who references them.

2. **Drive-sync-conflict filenames.** Look for filenames with a stray
   trailing `(1)`, `(2)`, etc. suffix. If there's no actual duplicate
   (only one file with that base name), that's safe to rename — do it and
   fix any wikilinks that reference the unsuffixed name. If a real
   duplicate exists, flag both files for the user rather than guessing
   which is canonical.

3. **Stray files.** Check for 0-byte or near-empty `.md` files sitting
   outside the normal `Raw/`/`Processed/`/`Wiki/`/`Projects/` structure
   (e.g. at the vault root) — these are usually Obsidian auto-created
   stubs from an unresolved link (see step 1). Safe to delete once the
   underlying broken link is fixed.

4. **Missing from the indexes.** Every note under `Wiki/<domain>/` should
   have a line in `Wiki/Index.md`; every named person with their own page
   under `Wiki/Family/` or `Wiki/Friends/` should have a line in
   `Wiki/People.md`. Report (and, if safe, add) any missing entries.

5. **Missing baseline frontmatter.** Every note should carry at least
   `type:` and `tags:` in its frontmatter (see "Note conventions" in the
   root `CLAUDE.md`). Flag any note missing either — don't guess a `type`
   value silently; propose one based on the domain folder and ask/flag
   rather than inventing a new taxonomy term quietly.

6. **Fix vs. flag.** Steps 1 (where the fix is unambiguous — a rename or
   an obvious link correction), 3, and 4 are safe to fix directly, even
   when running unattended. Step 2 is only safe to fix automatically when
   there's no real duplicate. Step 5 should always be flagged, not
   silently assigned, since the right `type` value is a judgment call.

7. **Report.** Summarize what was found and fixed vs. flagged. If running
   unattended and something needs the user's judgment, append it to
   `vault/Wiki/Open Questions.md` (same file `wiki-reflect` uses) rather
   than inventing a separate tracking file.

## Notes

- Read-only exploration first — gather the full list of issues before
  fixing anything, the same way the Drive-ingestion hygiene pass did it
  by hand.
- This skill doesn't touch Google Drive at all — it's pure vault
  housekeeping, unlike `ingest-drive-frontier`/`refresh-wiki-sources`.
- Keep fixes mechanical and reversible (renames, added index lines) —
  never rewrite a note's actual content as part of a lint pass.
