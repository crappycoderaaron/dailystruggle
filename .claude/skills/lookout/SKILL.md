---
name: lookout
description: Gather job leads that fit my criteria from Naukri recruiter invites and walk-ins in Gmail, plus Indeed, into jobs/lookout.md. Use when I say "lookout", "any new jobs", "check Naukri" or "what came in".
---
Runs only when I call it. It reads Gmail and Indeed through the claude.ai connectors, so it is not for routines (AGENTS.md rule 1: unattended runs get no connectors).

## Steps
1. Read `jobs/criteria.md`. If it is missing, say so and stop.
2. Pick the window: the days I name, or else 14 days.
3. Search Gmail with the Gmail connector: `from:naukri.com newer_than:<N>d -category:promotions`. Keep only threads whose subject starts with "Job |" or "Walk-in interview |" after the envelope emoji. These are recruiter invites and walk-ins. Skip job alerts, "You applied" receipts, tips and offers.
4. For each kept thread, run `python3 bin/jobs lookout-seen <thread id>`. Skip it when it prints "seen".
5. Read each new thread with `get_thread` in `PLAIN_TEXT`. The body is mostly tracking links; take only the role, company, location, experience, key skills, walk-in date and venue if any, and the job link.
6. If I ask for Indeed too, run the Indeed connector's `search_jobs` with the role words and city from my criteria (country `IN`). Use the job key as the id.
7. Judge each lead against `jobs/criteria.md`, `jobs/cv/master.md` and the Do not claim list in `jobs/interview-prep/00 Start Here/My Stories.md`. Drop the ones my criteria rule out (wrong stack, wrong city, a company to skip).
8. For each lead that fits, write one sentence: what matches, then what is missing. Words only, no score or percentage. A walk-in whose date has passed is still added, with "date passed" in the sentence.
9. Add each with `python3 bin/jobs lookout-add '<json>'`, keys: id (thread id or Indeed key), found (today), role, company, where, kind (invite, walk-in or Indeed), fit (the sentence), link (the job link; else the thread's viewUrl).
10. Commit with the message `lookout: YYYY-MM-DD`.
11. Reply with the new leads as a short list: role, company, the fit sentence, the link. If nothing new fits, say so in one line.

## Never
- Never apply, reply, mark mail read, label, archive or delete. The lookout only reads.
- Never log into Naukri or open naukri.com pages to scrape them. Naukri's terms forbid automated access.
- No reminders, counts of what I did not do, or advice about how much to apply.
