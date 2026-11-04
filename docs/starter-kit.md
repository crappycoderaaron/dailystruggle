# Starter kit v2: recruiter week, job prep, assisted development

Added on top of the home repo. Follows AGENTS.md: files in and out, no secrets, nothing runs unless I call it, fit in words only.

## The two workflows

**Recruiter week** (run in this repo, on Opus)

```bash
cd ~/Doom/dailystruggle && claude --model opus
/recruiter-week            # last 7 days
/recruiter-week 10         # a wider window
```

Opus reads the last 7 days of recruiter mail (Naukri, Indeed, direct recruiters), judges fit, and writes `jobs/weekly/YYYY-Www.md`: a dated to-do list, the jobs that fit, the documents to send or carry, reply drafts and questions for recruiters. It saves each matching posting to `jobs/postings/` and hands up to four of them to the **job-prep** agent (Sonnet), which writes the tailored CV, a Word copy, screening answer drafts, an interview prep folder and a checklist. Say "prepare the rest" for more.

**Assisted development** (run in any project repo, on Opus)

```bash
cd ~/path/to/TwentyOne && claude --model opus
/dev requirement: add a /health endpoint that reports Ollama and Chroma status
/dev check: why does the ingest test fail on a fresh clone?
```

Opus finds the build and test commands, plans, builds small changes itself or hands larger ones to the **dev-worker** agent (Sonnet), runs the build and tests, reads the diff, and summarises. Changes stay uncommitted for review in Rider. The summary is also saved to `notes/dev/` here.

If `--model opus` is not available on the plan, start `claude` without it. The workflows still run, and both agents stay on Sonnet.

## What is in it

| Path | What it does |
| --- | --- |
| `.claude/skills/recruiter-week/` | The weekly digest described above |
| `.claude/agents/job-prep.md` | Sonnet agent: prepares one saved posting end to end |
| `.claude/user/skills/dev/` | The `/dev` skill, linked into `~/.claude/skills` by the installer |
| `.claude/user/agents/dev-worker.md` | Sonnet agent for larger builds, linked into `~/.claude/agents` |
| `bin/install-claude-user` | Links `.claude/user/` into `~/.claude`; `--dry-run` shows what it would do |
| `.claude/skills/lookout/` | Quick check of recent Naukri invites and walk-ins into `jobs/lookout.md` |
| `.claude/skills/job-log/` | One line, or a sync from Naukri receipts, into `jobs/tracker.csv` |
| `.claude/skills/tailor/` | Fit check, truthful tailored CV, screening answers |
| `.claude/skills/prep/` | A company folder in the Interview Prep Book |
| `.claude/skills/stories/` | Fills the STAR stories in `My Stories.md`, my words only |
| `.claude/skills/sweep/` | Busiest newsletter senders into `accounts/inventory.csv` |
| `bin/jobs` | File handling for the job skills (Python standard library) |
| `bin/kernel-check` | Read-only check that the NVIDIA module is built and signed for the newest kernel |
| `jobs/criteria.md` | What I am looking for; edit it |
| `jobs/weekly/`, `jobs/postings/`, `notes/dev/` | Where the workflows write |

## Install

Paste the prompt in `docs/setup-prompt.md` into Claude Code started in this repo. It copies the files without overwriting my edited ones, links the user-level pieces, checks the connectors and commits.

## Usage and limits

Opus and the agents draw on the same Pro limits as the Claude app. A weekly run with four preparations is the heaviest thing here; `/status` shows what is left.
