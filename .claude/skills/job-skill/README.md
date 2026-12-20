# job-skill — quick reference

Full behavior is defined in `SKILL.md` (read that for details); this is just the commands.

## Commands

- `/job-skill help` — show the skill's usage guide, nothing else.
- `/job-skill search` — run a search sweep now: checks priority + mid-tier company career pages and the usual job boards for fresh (≤14 days), comp-qualifying (50+ LPA), YOE-matching roles, verifies every link is actually live before reporting it, and generates a tailored resume + cover letter for anything that qualifies.
- `/job-skill status` — check application statuses (Gmail-based auto-detection if connected, manual update otherwise).
- `/job-skill automate` — set up a nightly scheduled search (walks through preferred time/frequency, then creates a recurring cron job).

Natural language also works instead of the slash form, e.g. "find me backend jobs" or "any update on the search?" or "try now" to trigger an on-demand sweep.

## Notes on the nightly automation

- Scheduled via the `CronCreate` tool — **session-only**: it lives in this Claude session's memory, not on disk. If the session ends, the schedule is gone and `/job-skill automate` needs to be run again to recreate it.
- Auto-expires after 30 days regardless (fires one last time with a heads-up, then is deleted).
- Say "cancel automation" (or ask to cancel the nightly search) to stop it early.

## Known failure mode: reqs die fast

Job postings at large/mid-tier companies have repeatedly gone dead (404/410, "position filled," or a soft-404 that still returns HTTP 200) within hours to a couple of days of being found — sometimes between one verification check and the next. Each sweep re-verifies links immediately before reporting them for this reason. Don't expect every sweep to surface a live match — a "nothing new found" result is a correct outcome, not a failure.

Application materials (tailored resume/cover letter) only get generated for postings that survive verification. Everything produced lives under `people/shubham-chouksey/applications/[Company]-[RoleShort]/`, tracked in `people/shubham-chouksey/applications/README.md`.
