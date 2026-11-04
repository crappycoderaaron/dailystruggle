---
name: recruiter-week
description: Weekly recruiter digest. Read the last 7 days of recruiter and job-site mail, judge what fits, write what I need to do and what to send or carry, save the matching postings, and hand each match to the job-prep agent. Use when I say "recruiter week", "go through this week's recruiter mail" or "/recruiter-week".
argument-hint: "[days, default 7]"
disable-model-invocation: true
---
Run this in an Opus session (`claude --model opus`); the job-prep agent it calls runs on Sonnet. It reads Gmail through the claude.ai connector, so it runs only when I call it, never as a routine (AGENTS.md).

## 1. Read what you judge against
- `jobs/criteria.md`, `jobs/cv/master.md`, `jobs/interview-prep/00 Start Here/My Stories.md` (facts and the Do not claim list).
- `jobs/tracker.csv` and `jobs/lookout.md`, so you know what I already applied to or saw.
- Run `python3 bin/jobs week $ARGUMENTS`. It prints the week file path and the date range. If that file exists, update it in place instead of starting over.

## 2. Collect the mail (Gmail connector, read only)
Run these searches with `THREAD_VIEW_SUMMARY`, 50 per page, all pages. N is the number of days (default 7).
1. `from:naukri.com newer_than:Nd -category:promotions`
2. `from:indeed.com newer_than:Nd`
3. `newer_than:Nd -from:naukri.com -from:indeed.com -category:promotions -category:social (hiring OR opening OR opportunity OR interview OR "job description" OR JD OR walk-in OR resume OR CV OR "notice period")`
4. `in:sent newer_than:14d`, only to see which recruiters I already answered.

If a result is too large and lands in a file, sort it with a short script rather than reading it all. Open a thread with `get_thread` in `PLAIN_TEXT` only when the summary is not enough. The Naukri bodies are mostly tracking links: take the facts, not the links.

## 3. Sort every thread into one kind
Recruiter invite, walk-in, direct recruiter mail, interview scheduling, application update (receipt, viewed, rejected), job alert, or noise. Drop noise. From job alerts keep only a listing that is clearly a strong fit, and say it came from an alert.

## 4. Pull the facts from each job thread
Role; company, or "recruiter for an unnamed client"; location and mode; experience asked; key skills; pay if stated; every date (walk-in date, time and venue, reply-by date, interview slot); contact name; how to respond (apply link, reply, phone); and every document or item the mail asks for (resume copies, photo, ID proof, payslips, relieving letter, certificates). Do not add a document the mail does not ask for. Where you think one is usually wise, list it separately as a suggestion.

Skip a job already in `jobs/tracker.csv` unless the mail changes its stage; then note the change.

## 5. Judge fit in words
Label each job Matches, Partly or Not a fit, and write one sentence: what matches, then what is missing. No scores or percentages. A walk-in whose date has passed is "Not a fit: date passed" unless the mail says it repeats.

## 6. Save the postings that fit
For every Matches and Partly job, get a file name with `python3 bin/jobs posting-path '{"date":"<mail date>","company":"<company>","role":"<role>"}'` and write the posting there:
- A header block: source, Gmail thread id, link, contact, dates, documents asked, my fit sentence.
- The job text as the mail gives it, cleaned of tracking links. If the mail holds only a summary, say "Full description is on the site; paste it into this file for a sharper CV."

Add each to the lookout with `python3 bin/jobs lookout-add`, using the thread id as the id, so the lookout stays the running list.

## 7. Write the week file
Sections, in this order:
1. **The week in a few lines**: what came in and what stands out, in words.
2. **To do**: a `- [ ]` checklist ordered by date. Each item: the action, the date it is due by if the mail gives one, the job, what to send or carry, and the link. Examples: reply to a recruiter, apply, attend a walk-in, confirm an interview slot.
3. **Jobs that fit**: a table with Role, Company, Where, Fit (the sentence), Next step, Prep (filled in step 8).
4. **Documents and things to carry**: one checklist across all jobs, each line naming the jobs it is for. Mark suggestions as suggestions.
5. **Reply drafts**: a short draft for each recruiter who asked a question, in plain words, with blanks like `<expected CTC>` for facts only I know. Do not create Gmail drafts unless I ask.
6. **Questions for recruiters**: client name, pay range, notice period, interview rounds, where it is missing.
7. **Skipped**: one line each with the reason.

## 8. Hand matches to job-prep
For each Matches job whose posting file is not yet prepared (`python3 bin/jobs postings` shows the state), use the **job-prep** agent: give it the posting path and the week file path. Run them one at a time and wait for each. Prepare at most 4 per run; list any others under "Not prepared yet" and ask whether to continue. Prepare a Partly job only if I ask.

After each agent returns, put the files it made in that job's Prep cell.

## 9. Finish
- Commit everything with `week: jobs YYYY-Www`. Never push.
- Reply with the To do list and the week file path. Keep it short; the file holds the rest.

## Never
- Never send, reply, apply, mark read, label, archive or delete mail.
- Never log into Naukri or fetch naukri.com pages. Its terms forbid automated access.
- No scores, counts of what I did not do, reminders or targets.
