---
name: prep
description: Build an interview prep folder for one company and role inside my Interview Prep Book. Use when I say I have an interview, or ask to "prep", "brief me on <company>" or "likely questions for <role>".
---
The book is the Obsidian vault in `jobs/interview-prep/`. Follow the book skill's rules: the same note template and frontmatter (`title`, `tags`, `aliases`), never rename a note, and `My Stories.md` only gets words I give.

1. Get the posting the same way the tailor skill does: a file in `jobs/postings/`, the Indeed connector, a Gmail thread, a link, or text I paste. Read `jobs/tracker.csv` for what I already logged about this job.
2. Research the company on the web: what it builds, its customers, its tech stack if public, size, and interview reviews where they exist. Prefer the company's own pages; note each source's date. Mark anything uncertain. If a recruiting firm posted the job, say so and that the client may run the interview.
3. Pick the folder number: one more than the highest number below 90 in `jobs/interview-prep/`. Create `NN <Company>/` with:
   - `JD Analysis.md`: what the company does, the role, then requirement | my evidence | Strong, Partial or Gap, then things to confirm with the recruiter.
   - `Interview Questions.md`: likely questions grouped by topic, each as a `> [!question]` block with a short model answer. End each answer with where I did it, taken only from `My Stories.md` and `master.md`. Link existing book notes with `[[Note name]]`; check each exists with `python3 bin/book find`.
   - `Gap-Closing Plan.md`: only when there are real gaps. What to learn first and how I can talk about the gap honestly.
4. Add a row for the folder to the Contents table in `00 Start Here/Home.md`. Run `python3 bin/book check` and fix any unresolved link.
5. If my tracker row is not at `interview` yet, ask before changing it.
6. Commit with `prep: <company>`. Reply with the folder name and the three things most worth revising first.
