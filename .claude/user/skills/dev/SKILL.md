---
name: dev
description: Assisted development in the current repo. I give a requirement (build or change something) or a check (investigate, change nothing); you plan it, get it built and tested, review the result and summarise. Use when I type /dev followed by "requirement:" or "check:".
argument-hint: "requirement: <what to build> | check: <what to look into>"
disable-model-invocation: true
---
Run this in an Opus session (`claude --model opus`). You plan and review; the **dev-worker** agent (Sonnet) does larger builds. Task: $ARGUMENTS

## 1. Get your bearings
1. Read the repo's `CLAUDE.md` or `AGENTS.md` and `README`, and follow them over anything here.
2. Run `git status`. If there are uncommitted changes, say so and ask whether to continue on top of them. Never stash, reset or discard my work.
3. Find how the project builds, tests and runs: instruction files first, then the project files (`*.sln` or `*.csproj` → `dotnet build` and `dotnet test`; `package.json` → its scripts; `pyproject.toml` or `requirements*.txt` → `pytest`; `docker-compose*.yml` or `compose*.yaml` → the dev service). Note the exact commands.

## 2. Pin the task
- Mode: **check** if I wrote "check:" or the task asks a question; otherwise **requirement**.
- Restate the task in two or three lines, plus the acceptance checks: how we both will know it is done.
- If a real ambiguity would change the design, ask me one question and wait. Otherwise make the reasonable choice and say which one you made.

## 3a. Check mode (no edits)
Read the code, run read-only commands, the build and the tests. Report the findings with `file:line`, the likely cause, a suggested fix and its risk. Do not edit files.

## 3b. Requirement mode
1. Plan: the files to touch, the steps, and the tests to add or change.
2. Small (about three files or fewer, no new dependency): do it yourself. Larger: hand the **dev-worker** agent the plan, the acceptance checks and the build and test commands, then wait for its report.
3. Verify it yourself; do not trust a report. Run the build and the tests. Read the whole `git diff`. Check it against the acceptance checks and the repo's conventions. Fix what is wrong, or send it back to dev-worker once with exact notes.

## 4. Summarise
Reply with:
- **Task**: one line.
- **Result**: done, partly done, or the check's answer.
- **Changed**: each file and why (requirement mode).
- **Checked**: the commands you ran and what they showed.
- **Open**: risks, things not done, follow-ups.
- **Commit message**: a suggested one-liner.

Save the same summary to `${DAILYSTRUGGLE_HOME:-$HOME/Doom/dailystruggle}/notes/dev/YYYY-MM-DD-<repo>-<short-slug>.md` and commit only that file there with `git -C <that repo> commit -m "dev: <repo> <short-slug>"`. If that folder does not exist, skip saving and say so.

## Never
- Never commit or push in the project repo. I review the diff in Rider and commit myself.
- Never run destructive commands: `git reset --hard`, `git clean`, force pushes, branch deletion, `rm -rf` outside build output folders, dropping or truncating databases.
- Never touch secrets, `.env` files, CI settings or deployment config unless the task names them.
- Do not add a dependency or change a framework version without saying so in the plan first.
