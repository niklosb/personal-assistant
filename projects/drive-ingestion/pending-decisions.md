# Drive ingestion — decisions waiting on Nik

Consolidated 2026-10-31, then resolved in two rounds the same day via
direct Q&A. Supersedes the previous version of this file.

## Resolved

- **Financial folder** (resolved before this file existed in this form) —
  Austin Oral Surgery collections note written to `Wiki/Medical/`
  (→ [[Austin Oral Surgery Bill (Collections)]]), row `done`.

- **Standing automation policy** — **Decided: yes.** Scheduled/unattended
  runs may write notes for folders with no real ambiguity on their own;
  only genuinely sensitive/ambiguous items get parked here. Recorded in
  `.claude/skills/ingest-drive-frontier/SKILL.md` and this project's
  README.

- **Medical folder** — anchor note, Therapy/Genetics (cite-only), and
  the End of Life ↔ Emergency Prep merge all decided and written. See
  [[Nik - Medical History]] and
  [[Advance Directives & Emergency Preparedness]]. Note: the Medical
  History sheet also had a `Family`/`Family Medical History`/`Genetic
  Predisposit`/`Ancestry` set of tabs with sensitive third-party
  information about relatives — **not captured**, flagged in the note
  itself. Revisit only with its own explicit scope decision.

- **Travel — Rewards/Loyalty sheet** — **Decided: capture everything,
  split by topic.** Cards + subscriptions → [[Credit Cards & Subscriptions]]
  (new `Wiki/Finances/` domain). Loyalty/membership numbers, including
  Known Traveler/Global Entry → [[Travel & Loyalty Numbers]] (`Wiki/Travel/`),
  kept per Nik's explicit request for easy reference. Flight-credit
  redemption/confirmation codes still left out of both notes.

- **Travel — two small skip calls** — **Decided: skip both.**
  Ochoa-NZ-Itinerary.numbers and Boarding Ad.key/Capsule Wardrobe.key
  marked `skipped` in `Frontier.md`.

- **Taxes — raw per-year forms + Archived** — **Decided: cite-only for
  2023–2025, skip Archived entirely.** No per-year summary notes written;
  `Archived` (2012–2019) marked `skipped`.

- **Professional / Career Development — destination** — **Decided:
  `Wiki/Career/` for both, confirmed.** Still `pending` (not yet explored/
  written) — both folders turned out larger than their row suggested
  (nested subfolders, resume/references, reading material, paginated
  beyond what was previewed), so actual ingestion is left for a dedicated
  pass rather than rushed through here. The standing policy means an
  unattended run can now pick these up without needing to ask about
  destination.

## Open

### Heads-up, no action needed yet
Several top-level folders are still fully unexplored and have
sensitive-sounding names: **Love**, **Personal**, **SecureVault**. Given
what turned up in Medical (a sheet whose name didn't hint at its most
sensitive content), there's real precedent for these containing more
than their folder name suggests. When their turn comes up in the
frontier, want them flagged for your manual review instead of automatic
exploration/summarization? No decision needed until the frontier
actually reaches them.

## What runs next
Travel, Taxes, and Medical are now fully `done`. Housing, Pets, and
Financial were already `done`. Remaining top-level rows — Family,
Military, Professional, Career Development, Cyr Wheel, Love, Personal,
ScannerPro ×2, SecureVault, Projects - Events, School, Projects - Code,
Vehicles, Moja Tu, Saved from Chrome — are `pending`/unexplored. Per the
standing policy, the scheduled run may now explore and write these on its
own where there's no real ambiguity, parking only genuinely sensitive/
ambiguous findings here (as it did for Medical).

## Scheduled run 2026-10-31 (later pass) — blocked on vault write access
- Could not update `vault/Projects/Drive Ingestion/Frontier.md`: the `vault` symlink
  doesn't resolve in the cloud/VM session (only the Drive connector reaches the vault,
  and it has no content-edit tool). No notes written, no frontier rows changed.
- Explored **Career Development** (`1-HOrUciyhBQPTjhCsX3_4tRsHKig_dxA`): holds only two
  third-party reading files — an academic PDF ("Most effective management style for
  modern workplace", IJEMS 2018) and the epub "FYI For Your Improvement". No personal
  records. Recommended disposition: mark `skipped` (reading material, cite-only; not
  worth a Wiki/Career note). Apply this row update when run with local vault access.
- `Professional` (large, nested) and `Family`/`Military`/etc. remain pending.

## Update 2026-10-31 (later) — vault now reachable
Drive folder is mounted for scheduled runs; `Frontier.md` updated; Career Development marked `skipped`.
**Professional** → [[Nik - Career History]] written; rest parked, see
`proposals/2026-10-31-professional.md` (compensation sheets, Apple performance
reviews/resignation, Aditi's interview notes, recommendation letters, books/code, business plan).

## Update 2026-10-31 (end of day) — Professional done
Applied the broadened policy: compensation, Apple reviews/resignation/interview prep processed into
`Wiki/Career/` (Career History, Performance Reviews, Compensation History). Aditi's interview notes,
books, sample scripts, business plan skipped. Nothing from Professional remains parked.

## Update 2026-10-31 (scheduled run) — Love parked
**Love** (`1-2BA-GewJz-6-Us_-KyN01CEqUJxfwJd`): intimate/relationship category under the standing policy, so only listed, not opened. Contents seen: two 2022 MP3s ("Finally Found Ja", "mix1") and at least one further page of files. Decide whether to ingest, skip entirely, or leave cite-only. **Personal** and **SecureVault** fall under the same park-only rule and are still `pending` in the frontier.

## Update 2026-10-31 (scheduled run, later) — Personal, SecureVault, premarital agreement parked
- **Personal** (`0B1Qu1LN0S5wzY2U3MDRiYzgtYzAxMC00YTE4LTgxMzgtOTg1M2JiNDFhOTYy`): listed only. Holds `Credentials`, `Personality Profile`, `Archive`, `Past` subfolders and a `Body Sizes and Measurements` sheet (more files on a further page). Decide scope; the body-measurements sheet and `Archive`/`Past` might be fine to ingest separately.
- **SecureVault** (`1cz53kt8q4MoOmnmElH__y7-xopHALeEb`): a Cryptomator-encrypted vault — contents aren't readable anyway. Suggest marking `skipped`.
- **Executed Premarital Agreement 021921.pdf** (in `Projects - Events/Wedding`): not opened; relationship/legal content. Say if you want it summarized.

## Moja Tu (`1cXWti1tHEYIEqJmRazX0nclHJAN99Pey`) — 2026-10-31
Listing only, no files opened. Subfolders Irene, Peter, Audrey: personal letters and journal-style docs addressed to/about individuals (2019–2024, one titled "Never Sent"), plus another person's school report. Default: skip (relationship content + other people's records). Suggest skip unless Nik wants a short index note.

## Resolved 2026-10-31 (review with Nik)
- **Love** — Decided: cite-only. Row marked `done`; no note written.
- **Personal** — Decided with Nik: skip Credentials and Lawsuit Scenarios; write Body Sizes, Financial Planning 2022, 35th invite list (counts only) and Past partners (under Friends). **Open:** Personality Profile reports are Aditi's results, not Nik's — awaiting confirmation before summarizing.
