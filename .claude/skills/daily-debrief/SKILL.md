---
name: daily-debrief
description: Low-friction daily voice/text debrief, meant for talking to the Claude app during a commute — captures what happened today straight into Raw/Daily Logs with no follow-up questions in the same session. Use when the user says something like "daily debrief", "let's log my day", or starts narrating their day unprompted.
---

# Daily debrief capture

Goal: make daily journaling a zero-friction habit by capturing first,
structuring later — the opposite of an interview. Gap-filling and
clarifying questions happen separately, on a weekly cadence, via
`wiki-reflect` — never in this skill.

## Steps

1. **Invite, don't interrogate.** Open with something like "What
   happened today?" and then let the user talk. Don't ask follow-up
   questions as they go, even if something sounds incomplete or
   ambiguous — that's explicitly out of scope here (see Notes).

2. **Capture, lightly cleaned.** Write what they said into
   `vault/Raw/Daily Logs/YYYY-MM-DD.md` (today's date). If a file for
   today already exists, append to it rather than overwriting — someone
   might debrief more than once in a day. Light cleanup only (fix
   obvious transcription errors, break into bullets if it's a wall of
   text) — don't summarize, interpret, or reorganize what they said.
   Match the existing `Raw/Daily Logs/` format: a `# YYYY-MM-DD` heading,
   then timestamped or plain bullets.

3. **Confirm and stop.** Briefly confirm it's saved ("Logged — see you
   at the next reflection pass") and end there. Don't propose
   classifying it into `Wiki/` now — that's `intake`'s job, and doing it
   here would reintroduce the friction this skill exists to avoid.

## Notes

- This is deliberately the thinnest possible skill. No destination
  decisions, no tagging, no clarifying questions — all of that is
  `intake`'s and `wiki-reflect`'s job, running later on their own
  cadence. The entire point of keeping this separate is that a daily
  habit survives being easy; it doesn't survive being interviewed every
  time.
- If the user starts narrating something that's clearly dangerous to
  discuss while doing it (e.g. actively driving and the content needs
  real attention, not just talking), don't push back on the capture
  itself — just don't add any back-and-forth that isn't necessary.
