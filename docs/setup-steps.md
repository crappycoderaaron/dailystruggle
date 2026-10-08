# Setup steps

Seven groups, in order, each a list you tick off. Nothing here runs on a timer or reminds you. Group F can be done at any point, and most of G is optional.

## A. Accounts first

Two accounts carry the whole setup: your Claude login and the GitHub account that owns your repos. They do not need the same email, because you link them by signing in to both. Write your choice in the last column before you start.

| Tool | Account it needs | Your choice |
| --- | --- | --- |
| Claude Code, in the terminal and in Rider | Your Claude Pro login. No API key |  |
| GitHub repos, `gh` and `git push` | The GitHub account that owns your repos |  |
| Cloud sessions and routines (optional) | A link between that GitHub account and your Claude account. No new account |  |
| Gmail and linked-apps cleanup | Each Google account, one at a time |  |
| Gmail or Indeed connector (optional) | Its own sign-in, connected once and removed after |  |
| Continue (optional) | It offers a sign-in. Its docs describe a fully offline setup, so local models should not need one |  |

No account at all: the Rider plugin, which uses the CLI's login, the Microsoft Learn docs server, skills, `AGENTS.md` and the runner script.

- [ ] Fill in the last column.
- [ ] Check which account Claude Code uses with `claude auth status --text`. If it is not your Pro login, run `claude auth login`.
- [ ] Make sure `ANTHROPIC_API_KEY` is not set in your shell. If it is, runs are billed to an API key instead of your plan.
- [ ] Sign the GitHub CLI in to the right account with `gh auth login`, then confirm with `gh auth status`.
- [ ] Set the name and email for commits. Run these inside each repo if you use more than one GitHub account.

```bash
git config user.name "Your Name"
git config user.email "you@example.com"
```

## B. Tools

- [ ] Install Git and the GitHub CLI, and check Claude Code. The second line installs Claude Code only if it is missing.

```bash
sudo dnf install git gh
claude --version || curl -fsSL https://claude.ai/install.sh | bash
```

- [ ] In Rider, install the plugin named Claude Code \[Beta\] from the Marketplace, then restart Rider.
- [ ] Run `claude` in Rider's terminal and ask for a small edit. This step is done when the diff opens in Rider's own viewer.
- [ ] If the plugin cannot find `claude`, set its full path under Settings, Tools, Claude Code \[Beta\]. A Flatpak build of Rider is sandboxed and may not see it; the Toolbox build avoids that.
- [ ] In each project repo, add Microsoft's documentation server for .NET and Azure.

```bash
claude mcp add --transport http --scope project microsoft-learn https://learn.microsoft.com/api/mcp
```

## C. Home repo

- [ ] Create the folders. Use any name in place of `dailystruggle`.

```bash
mkdir -p ~/Doom/dailystruggle/{notes/daily,notes/weekly,research,jobs/cv,accounts,personal,docs,bin,.claude/skills}
cd ~/Doom/dailystruggle && git init
```

- [ ] Save the two files I sent as `docs/roadmap.md` and `docs/setup-steps.md`.
- [ ] Start `claude` in the folder and have it write `AGENTS.md` and `profile.md`: who you are, your stack, the folder layout and three rules. The rules are files in and files out, no secrets in the repo, and never remind or score.
- [ ] Commit, then create the private repo on your GitHub account.

```bash
git add -A && git commit -m "Start home repo"
gh repo create dailystruggle --private --source=. --push
```

## D. Skills

Each skill is a folder under `.claude/skills/` that holds a `SKILL.md`. Ask Claude Code to write each one from its line below, then run it once by name, such as `/shutdown`. Every skill follows this pattern:

```text
---
name: shutdown
description: Close the day from a one-line report. Use when the user says what they did today.
---
1. Open today's file in notes/daily/, creating it if missing.
2. Add a Done section from the report.
3. Draft tomorrow's top three.
4. Commit with the message "day: <date>".
```

In the home repo:

- [ ] `plan`: reads yesterday's note; writes today's note with a top three.
- [ ] `shutdown`: turns a one-line report into the day's log and commits it.
- [ ] `week`: sums up the week's notes into `notes/weekly/`. No scores.
- [ ] `research`: takes one question; saves a brief with sources and a recommendation in `research/`.

In the assistant and app dock repos:

- [ ] `AGENTS.md`: build, test and run commands, the layout and your conventions.
- [ ] `review`: checks the current diff against `AGENTS.md`; lists problems by severity.
- [ ] `add-tests`: writes tests for the changed code and runs them.
- [ ] `release-notes`: sums up the commits since the last tag.
- [ ] Try the loop on one feature: start with `claude --permission-mode plan`, agree the plan, let it build and test, run `/review`, read the diff in Rider, then commit.

## E. Job lookout

Everything here runs only when you call it. Nothing notifies you.

- [ ] `jobs/criteria.md`: role, stack, locations, remote or not, pay floor, companies to watch and companies to skip.
- [ ] `jobs/cv/master.md`: your CV in Markdown, the one source for every version.
- [ ] `lookout` skill: searches the web and the career pages named in your criteria; writes matches to `jobs/lookout.md` with company, role, link, date found and why it fits.
- [ ] `jobs/tracker.csv` with the columns company, role, link, stage, date, next step and notes.
- [ ] `job-log` skill: turns one line from you into a tracker row.
- [ ] `fit`, `tailor` and `prep` skills: check a posting against your CV, write a truthful CV version for it, and brief you on the company with likely questions.

Job boards block much automated reading, so treat the lookout as a starting list beside the alerts you already use.

## F. Cleanup

- [ ] In Gmail, open More, then Manage subscriptions, and unsubscribe from the top down. Repeat in the second inbox.
- [ ] On each Google Account's linked apps page, remove the sign-in links and app access you no longer use.
- [ ] Start `accounts/inventory.csv` with the columns service, address, keep or move or delete, and date done.
- [ ] For three weeks, unsubscribe from or log anything new that arrives.

## G. Portability and extras

- [ ] In each skill, move file handling into a script in its folder and keep the judging in the prompt.
- [ ] Add the runner as `bin/run` and make it executable. It is the one line that picks the engine.

```bash
#!/usr/bin/env bash
# usage: bin/run <skill> [text]
cd "$(dirname "$0")/.." || exit 1
claude -p "/$1 ${*:2}" --allowedTools "Read,Edit,Write,WebSearch,WebFetch,Bash(git add *),Bash(git commit *)"
```

- [ ] Run one skill with `--model haiku` added to that line. A skill that still works there is ready for a small local model.
- [ ] Only if you want cloud sessions or routines: link GitHub by installing the Claude GitHub App on the repos you choose, or by running `/web-setup` in Claude Code.
- [ ] Optional quiet trigger: use `/schedule` to add a weekly routine that runs `lookout` or `week` on the home repo, with every connector removed.
- [ ] Optional Continue: install its plugin in Rider, run `ollama pull qwen2.5-coder:1.5b`, and give that model the `autocomplete` role in Continue's `config.yaml`.
- [ ] Add `personal/habits.csv` and `personal/budget.csv`, and fill them when you choose.
- [ ] When your server exists, run `git remote add server <url>` and then `git push server --all`.
- [ ] Audit: keep, change or drop each system. After that come the assistant and the app dock.

Commands were checked against the Claude Code [quickstart](https://code.claude.com/docs/en/quickstart), [CLI reference](https://code.claude.com/docs/en/cli-reference), [JetBrains](https://code.claude.com/docs/en/jetbrains), [MCP](https://code.claude.com/docs/en/mcp), [skills](https://code.claude.com/docs/en/skills) and [scripted runs](https://code.claude.com/docs/en/headless) pages, Microsoft's [Learn MCP Server](https://learn.microsoft.com/en-us/training/support/mcp) page, and Continue's [autocomplete](https://docs.continue.dev/customize/deep-dives/autocomplete) and [offline](https://docs.continue.dev/guides/running-continue-without-internet) guides.
