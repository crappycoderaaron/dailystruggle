---
name: job-log
description: Record a job application or a change in its stage in jobs/tracker.csv. Use when I say I applied somewhere, report an interview, rejection or offer, or say "sync my applications".
---
All file handling goes through `python3 bin/jobs`. Stages are words: applied, invited, screening, interview, offer, closed.

## One line from me (the default)
1. Read the company, role and anything else from my line: link, source (naukri, indeed, linkedin, referral, company site), next step, notes.
2. If it is a new application, run `python3 bin/jobs log-add '<json>'` with stage `applied` and today's date, unless I give another.
3. If it changes an existing one ("Siemens called, interview on the 12th"), find it with `python3 bin/jobs log-list`, then run `python3 bin/jobs log-update '<company> / <role>' '<json>'` with the new stage and next step. Put a date I give into next_step as YYYY-MM-DD.
4. Commit with the message `job-log: <company>`.
5. Reply in one line saying what was recorded.

## Sync from Naukri receipts
1. Run `python3 bin/jobs last-sync naukri-mail` for the newest date already logged this way.
2. Search Gmail: `from:info@naukri.com subject:"You applied for" after:<that date>` (no date: `newer_than:30d`).
3. Read each receipt with `get_thread` in `PLAIN_TEXT`. Under "Applied on <date>" it names the job and company. Naukri names only the first job of a multi-job day, so log what it names.
4. Add each with `log-add`, source `naukri-mail`, the apply date, and the job link from the mail.
5. Commit with `job-log: sync naukri`, then reply with what was added. Where a receipt said "N jobs" but named one, say that once; I can add the others by line if I want.

## Never
- No counts, rates or targets about my applications. Do not comment on gaps.
- Never delete a row. If I say a job is over, set the stage to `closed`.
