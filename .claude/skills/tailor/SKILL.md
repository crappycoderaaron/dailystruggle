---
name: tailor
description: Check a job posting against my CV and write a truthful tailored CV for it, plus screening answers. Use when I share a job link or description and say "tailor", "fit", "check this job", or "answer these questions".
---
## Get the posting
- A file in `jobs/postings/`: read it. It was saved by the recruiter-week skill.
- Indeed link: take the `jk` value from the URL and use the Indeed connector's `get_job_details`. Do not web-fetch Indeed; it blocks fetches.
- Naukri invite or walk-in: find the Gmail thread and read it with `get_thread` in `PLAIN_TEXT`.
- Any other link: WebFetch it. If that fails, ask me to paste the text. Never guess a posting.

## Read the facts
- `jobs/cv/master.md`: the only source of my experience, titles and dates.
- `jobs/interview-prep/00 Start Here/My Stories.md`: the facts I can say and the Do not claim list.
- `jobs/answers.md`: answers I already approved for screening questions.

## Fit (always first; stop here when I say "fit only")
1. A table: requirement | my evidence from the files | Strong, Partial or Gap.
2. Two or three sentences: what matches, what is missing, and whether the gaps are learnable or hard requirements. No overall score or percentage.

## Tailored CV
1. Write `jobs/cv/YYYY-MM-DD-<company>-<role-slug>.md` with the same sections as `master.md`.
2. Keep every employer, title and date exactly as in `master.md`. Keep my honest title line, aimed at the role.
3. Rewrite the summary in 3 or 4 lines toward the posting. Reorder skills by relevance. Reword bullets toward its keywords only where my files support it.
4. Never add a skill, tool, number, team size or outcome that is not in my files. Nothing from the Do not claim list. Keep my real skill name when the posting asks for a similar one (C#, not Java).
5. One page when rendered: single column, standard headings, no tables or icons.
6. End the file with two sections. "Changes from master": what moved and why. "Confirm with me": facts that would honestly strengthen the fit if true. Add those only after I confirm them.
7. If `pandoc` is installed, also run `pandoc <file>.md -o <file>.docx` for an upload-ready Word file.

## Screening questions (when the posting or I give some)
1. Reuse an answer from `jobs/answers.md` when the question is the same; adapt its wording only.
2. Draft new answers from my files: plain, no invented numbers. After I approve one, add it to `jobs/answers.md` under the question.

## Finish
Commit with `tailor: <company>`. Reply with the fit sentences, the file names and the Confirm with me list. Do not paste the whole CV into the chat.
