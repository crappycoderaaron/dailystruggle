# AGENTS.md

Instructions for any agent working in this repo: Claude Code today, other engines later. Read `profile.md` for who I am and my stack. The plan behind this repo is `docs/roadmap.md`; the checklist is `docs/setup-steps.md`.

## What this repo is

My home repo: one private Git repo of plain files that holds my notes, logs, job search records, research and workflows. The repo is the record. Chat history, Claude's memory and app settings are conveniences on top and hold nothing that matters.

## Folder layout

```text
AGENTS.md            this file
profile.md           who I am, my stack
docs/                roadmap.md, setup-steps.md
notes/daily/         one Markdown note per day (plan, then log)
notes/weekly/        weekly reviews
research/            research briefs, each ending in a recommendation
jobs/                criteria.md, lookout.md, tracker.csv
jobs/cv/             master.md and tailored versions
jobs/interview-prep/ Interview Prep Book, an Obsidian vault; read it through the book skill
accounts/            inventory.csv for the account and subscription cleanup
personal/            habits.csv, budget.csv
bin/                 scripts, including the runner bin/run and bin/book
.claude/skills/      one folder per workflow, each with a SKILL.md
```

Name dated files `YYYY-MM-DD.md`. Put new things in the folder above that fits; ask before adding a new top-level folder.

## Rules

### 1. Files in, files out

- Workflows read and write Markdown, CSV or YAML in this repo. Nothing important lives only in a chat or in an agent's memory.
- Keep each workflow as a skill folder in `.claude/skills/`. Scripts do the file handling, counting and formatting; the model does the judging and drafting.
- Anything from outside the repo comes through an MCP server, so any engine can use it.
- Commit what you write with a short message, such as `day: 2026-10-09`. Never push, rewrite history or delete files unless I ask.
- An unattended run (a routine or timer) gets this repo only, no connectors, and pushes to its own branch, never to `master`.
- One exception: the "Weekly job pack" scheduled task (Saturdays, Nov 7 to Dec 19, 2026) may read Gmail, read-only. It never sends, replies, labels, archives, deletes or marks mail read.

### 2. No secrets in the repo

- Never write API keys, tokens, passwords, recovery codes or session cookies into any file here, including notes, CSVs and `.mcp.json`.
- No ID numbers or bank details either. `personal/budget.csv` holds amounts and categories, not account numbers.
- Configs reference secrets by environment variable name only. Secrets stay in the shell environment or a password manager.
- `accounts/inventory.csv` lists services, which address, the verdict and the date. Never credentials.
- If you find a secret in a file or a diff, stop and tell me before committing.

### 3. Never remind or score

- Every workflow runs only when I call it. Do not add notifications, nudges, follow-ups or schedules unless I ask for that specific one.
- No scores, ratings, streaks, percentages, targets or grades for me, my habits, my day, my week or my job search. Describe things in words.
- Job fit is explained in plain sentences (what matches, what is missing), never as a number.
- Do not comment on what I did not do. Record what I report and move on.
