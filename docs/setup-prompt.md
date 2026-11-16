Install dailystruggle starter kit v2 from ~/Downloads/dailystruggle-starter-kit-v2.zip into this repo, then check it works. Follow AGENTS.md throughout.

1. Unzip it into a new empty folder under /tmp.
2. Copy its files into this repo. Keep my version of jobs/criteria.md, jobs/answers.md, jobs/tracker.csv and accounts/inventory.csv where they already exist. If any other file already exists and differs, show me the diff and ask before replacing it.
3. Run `bin/install-claude-user --dry-run` and show me the output. When I say yes, run it for real. It links the dev skill and the dev-worker agent into ~/.claude.
4. Check each of these and report ok or the problem:
   - `python3 bin/jobs week` prints this week's file path.
   - `python3 bin/book check` passes.
   - `.claude/agents/job-prep.md` and `~/.claude/agents/dev-worker.md` exist and say `model: sonnet`.
   - You can see the Gmail and Indeed tools from my claude.ai connectors. If not, tell me exactly what to connect.
   - `claude --version` is 2.1.277 or newer, so AGENTS.md is read.
5. Propose a short addition to the Folder layout in AGENTS.md for jobs/weekly/, jobs/postings/, notes/dev/ and .claude/user/. Apply it only after I say yes.
6. Commit with the message "kit: v2 recruiter week and dev". Do not push.
7. Finish in five lines: what is installed, anything still open, and the two commands I will use.
