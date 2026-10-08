# Daily Life System Roadmap

Oct 8, 2026 · @Aaron

## The short version

Keep everything as plain files in one private Git repo, let Claude work on it through open formats, and treat Claude as an engine your own AI assistant can replace later. Nothing gets connected or installed until you approve this plan.

Three calls shape everything else:

1. **Git is the home.** Notes, logs, workflows and configs live in one repo on your disk. GitHub is the remote today, and your own server can be a second remote later. No Google or Notion account is needed.
2. **Workflows are files, not Claude settings.** Each workflow is a skill folder in an open format, tools are MCP servers, and one script picks the engine. Your assistant can run the same files once it can load them.
3. **Claude Code does the coding automation.** It runs in your Fedora terminal and inside Rider, and Pro covers it. Continue is worth adding for local models only, because Claude inside Continue needs a separate paid API key.

You told me you are job-hunting full time and running that search yourself, so the system only adds a quiet job lookout you open when you want. Nothing in it reminds or scores you, and gaming stays free time. The environment comes first; your assistant and the app dock follow it. Five decisions near the end are still open.

## What shapes the design

Your projects can stay on GitHub, Rider is supported, Pro covers Claude Code but not API keys, and the formats that make workflows portable are open standards. Ten checks stand behind that.

| Fact | What it means here |
| --- | --- |
| No GitHub account is linked to your Claude account yet. [Cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web) link through the Claude GitHub App or the `/web-setup` command, and private repositories work. | Nothing needs transferring. GitHub stays your source of truth, and local Claude Code works on your clone either way. |
| The same page says cloud sessions clone and push only with GitHub. A repository on another host can be sent as a one-way bundle. | When your own Git server exists, keep GitHub as a mirror for cloud work. Local tools do not care which remote they use. |
| The [Claude Code plugin for JetBrains](https://code.claude.com/docs/en/jetbrains) needs the CLI and no API key. Its [Marketplace listing](https://plugins.jetbrains.com/plugin/27310-claude-code-beta-) includes Rider among compatible IDEs. | Coding automation runs inside Rider on Fedora: diffs in the IDE viewer, your selection as context, inspection errors shared. |
| [Continue](https://docs.continue.dev/) is an open-source assistant for VS Code and JetBrains. [Claude models in it need an Anthropic Console API key](https://docs.continue.dev/customize/model-providers/top-level/anthropic), and [Pro does not include API usage](https://support.claude.com/en/articles/8325606-what-is-the-pro-plan). | Use Continue for local models through Ollama, where it costs nothing. Use Claude Code for Claude. |
| The [desktop app's Linux beta](https://code.claude.com/docs/en/desktop-linux) covers Ubuntu and Debian, not Fedora yet. | On Fedora you work in the terminal, Rider, the web and the phone app. That set runs on every system, which fits your cross-platform goal. |
| [Agent Skills](https://agentskills.io) is an open format that Anthropic started. Its site lists Claude Code, GitHub Copilot, Codex, Gemini CLI, JetBrains Junie and several open-source personal agents as supporting it. | A workflow written as a skill folder is not tied to Claude. Your assistant can load the same folder. |
| [Claude Code reads `AGENTS.md`](https://code.claude.com/docs/en/memory) as project instructions when a repository has no `CLAUDE.md`. | One instructions file serves Claude now and other agents later. |
| The [official C# SDK for MCP](https://github.com/modelcontextprotocol/csharp-sdk) is maintained with Microsoft and builds both servers and clients. | Tools can be MCP servers written in your own stack. Claude Code, Continue and your assistant can all call them. |
| [`claude -p`](https://code.claude.com/docs/en/headless) runs a prompt without a chat window and [draws on your subscription limits](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan). The docs say a stricter mode that needs an API key will become its default. | Scripted runs work on Pro today. The trigger stays a thin piece that is easy to replace. |
| [Routines](https://code.claude.com/docs/en/routines) run a saved prompt in the cloud on a schedule against a GitHub repository, using skills committed to it. They are a research preview, available on Pro. | A routine can be the trigger while your machine is off. The logic stays in the repo. |

## The systems

Eight systems make up the environment. Each keeps its records as files in the home repo and runs only when you call it.

```text
Engines (replaceable):  Claude Code | Claude app | Continue + Ollama (optional) | your AI assistant (later)
        |  work through
        v
Open formats:           AGENTS.md | skill folders | MCP servers | runner script
        |  saved in
        v
Home:                   one private Git repo of plain files
                        (GitHub today, your own server as a second remote later)
```

Read it top down: whichever engine you use works through the same four formats, and everything it produces lands in the repo. The last engine in the list is the one you are building.

| System | Its job | Claude does | You do | Working when |
| --- | --- | --- | --- | --- |
| 1 Home repo | Everything you keep lives in one private Git repo of plain files | Sets up the folder layout; writes and commits through Claude Code | Own the repo; review what gets committed | Every record below opens without Claude |
| 2 Daily rhythm | Each day starts with a plan and ends with a log | Runs the plan and shutdown skills; writes the daily note; drafts a weekly review when asked | Pick the top three; report the day in one line | The plan and shutdown skills work whenever you run them |
| 3 Coding workflow | The routine parts of coding are automated in Rider and the terminal | Plans, edits, runs tests and reviews diffs, following `AGENTS.md` and your skills | Set the scope; read every diff before it merges | A feature goes from plan to merged branch with tests |
| 4 Job lookout | Openings and your applications stay easy to see, with no reminders | Gathers matching openings into one file when you ask; logs an application from one line; checks fit, tailors a CV or preps an interview on request | Search and apply your own way; open the lookout when you want | The lookout fills when you run it; the tracker takes one line to update |
| 5 Skill growth | A four-year .NET, Angular and Azure developer keeps getting sharper | Sets problems and design questions; reviews after you attempt; logs errors | Attempt first; explain answers aloud | The error log shrinks over time |
| 6 Research engine | New ideas get tested, not just collected | Runs a research brief when you ask; saves it to the repo with a recommendation | Pick the question; make the decision | Each brief ends in a decision |
| 7 Account untangling | Fewer accounts, fewer mailing lists, a way out of Google | Builds the account inventory; drafts the move plan | Unsubscribe; delete accounts; choose what moves | Both inboxes quiet; every account has a verdict |
| 8 Personal baseline | Sleep, movement, money and admin do not slide | Keeps the habit log and budget as CSV files | Choose three daily basics; do them | The log is there when you want it |

Nothing here reminds, scores or nags: every workflow runs when you call it. Gaming is free time and gets no system.

### How a workflow stays portable

Every workflow follows five rules, so your assistant can take it over without a rewrite.

1. **One folder per workflow.** A `SKILL.md` with a name, a description and plain steps, plus any scripts it needs.
2. **Scripts do the work; the model does the judging.** Reading files, counting and formatting are code. Summarising, sorting and drafting are the model's part, which keeps the job small enough for a local model.
3. **Tools are MCP servers.** Anything a workflow needs from outside the repo goes through a server that any engine can call.
4. **Files in, files out.** A workflow reads and writes Markdown, CSV or YAML in the repo. Nothing important lives only in a chat or in Claude's memory.
5. **The trigger is one line.** A command, a timer or a routine says which skill to run. Swapping the engine changes that line and nothing else.

Claude's memory, projects and scheduled tasks stay as conveniences on top. The repo is the record.

### After the environment: your assistant

Your assistant and the app dock come after the environment. When you return to it, the assistant gets a concrete target: load a skill folder, call one MCP tool, and run the shutdown workflow on a local model. The [Agent Skills site](https://agentskills.io) lists open-source personal agents that already load skills, such as nanobot and OpenClaw. Their loaders are worth reading before you design your own.

## Coding setup and tools

Start with Claude Code in the terminal and Rider, one instructions file per repo, and three skills. Add Continue with a local model only if you want autocomplete that costs nothing.

### Coding setup

| Piece | What it does | Cost on Pro | Portable |
| --- | --- | --- | --- |
| Claude Code CLI | Plans, edits, runs builds and tests, commits; works with any Git remote | Included | It is the engine; nothing is stored in it |
| Claude Code plugin for Rider | Diffs in Rider's viewer, your selection as context, inspection errors shared | Included, no API key | Same |
| `AGENTS.md` in each repo | Build, test and style rules that every session reads | Free | Yes, other agents read it too |
| Skill folders in each repo | Repeatable procedures: review a diff, add tests, write release notes | Free | Yes, open format |
| `.mcp.json` in each repo | Tool servers, such as Microsoft's documentation server for .NET and Azure | Free | Yes, open protocol |
| Cloud sessions and routines | Long tasks and scheduled chores that run while your machine is off | Included, shares your usage | Trigger only; needs GitHub |
| Continue with Ollama | Local autocomplete and chat in Rider on your own GPU | Free with local models | Yes, one `config.yaml` |

Three things I would leave out: Claude models inside Continue, a second AI subscription, and two coding agents editing the same repo at once.

### Where each record lives

| Record | Format | Place |
| --- | --- | --- |
| Standing context about you | `AGENTS.md` and `profile.md` | Home repo |
| Workflows | Skill folders | Home repo |
| Daily notes, weekly reviews, research briefs | Markdown | Home repo |
| Job criteria, lookout list, application tracker, CV | Markdown and CSV | Home repo |
| Habit log, budget, account inventory, practice errors | CSV | Home repo |
| Tool servers | `.mcp.json` and server code | Home repo, or a repo of their own |
| Schedules | One line that names a skill | A timer file in the repo, or a routine in Claude |

### Apps and plugins

No app connection is needed to start. Gmail is connected only if you choose the assisted cleanup below, and comes off afterwards. Of the plugins listed earlier, only Engineering stays as a one-week trial; the career and productivity ones are dropped.

Whether each tool needs an account, and which one, is listed at the top of Setup steps.

## Clearing unwanted subscriptions

Two Google pages do most of the work, and one file in the repo keeps it done. Allow about an hour per inbox.

1. **Unsubscribe in bulk.** In Gmail, open More, then [Manage subscriptions](https://support.google.com/mail/answer/15621070?hl=en&co=GENIE.Platform%3DDesktop). It lists each sender with how often they write. Work from the top down. Senders can take a few days to stop, and Google is still rolling the page out, so it may not show on every account.
2. **Cut app connections.** Open your Google Account's [linked apps page](https://support.google.com/accounts/answer/13533235?hl=en) and remove the Sign in with Google links and app access you no longer use. This does not delete your data inside those apps, so close the account at the service first where you want it gone.
3. **Write the inventory.** One CSV in the home repo: service, which address, keep, move or delete, and the date done.
4. **Sweep for three weeks.** Anything new that arrives is unsubscribed or added to the inventory. After that both inboxes should be quiet.
5. **Stop it growing back.** Pick one address for sign-ups from now on.

If you want help with step 3, connect Gmail once and I will list every sender by volume and draft the inventory. You still press unsubscribe yourself, and the connection comes off afterwards.

The inventory doubles as the checklist for leaving Google, because each row already says what moves. When that time comes, move your email to a domain you own first: every other account hangs on the address.

## A working day and week

A suggested shape for a day, not a schedule: nothing here is tracked or reminded. It comes to under four focused hours beside your job search.

| Block | Length | What happens | System |
| --- | --- | --- | --- |
| Morning plan | 10 min | Run the plan skill; pick the top three | 2 |
| Job search | Your call | Yours; the lookout and tracker are there when you open them | 4 |
| Build block | 120 min | Setting up the environment; later the assistant or the app dock | 1, 3 |
| Practice block | 60 min | One problem or design question, attempted first | 5 |
| Flex block | 45 min | Research brief, account cleanup, admin | 6, 7, 8 |
| Movement | 30 min | Your choice | 8 |
| Shutdown | 10 min | One-line report; the skill writes the log and commits it | 2 |

A week can add a research brief and a short review when you want them. Nothing is scheduled unless you schedule it.

## Phased roadmap

Setup is done by Oct 11, 2026, the home repo and coding workflow are checked on Oct 25, 2026, and the whole system gets an audit on Dec 14, 2026. These dates assume you approve this week; they shift with your start day.

| Phase | Dates in 2026 |
| --- | --- |
| 0 Decide and set up | by Oct 11 |
| 1 Home repo and coding | Oct 12 to Oct 25 |
| 2 Job lookout and cleanup | Oct 19 to Nov 15 |
| 3 Portable workflows | Nov 2 to Nov 29 |
| 4 Baseline and migration | Nov 16 to Dec 13 |
| System audit | Dec 14 |

Phases overlap on purpose: the next one starts once the previous routine is running, not once it is perfect.

| Phase | What gets set up | Check before moving on |
| --- | --- | --- |
| 0 Decide and set up | Accounts matched to tools; Claude Code and the Rider plugin installed; the home repo created; this roadmap saved in it as Markdown | Claude Code opens a diff inside Rider on Fedora |
| 1 Home repo and coding | `AGENTS.md` in each repo; three coding skills; the plan, shutdown and week skills | Each skill runs when you call it; one feature merged through the workflow |
| 2 Job lookout and cleanup | Criteria file, lookout skill, tracker, master CV, and the fit, tailor and prep skills; the subscription cleanup and account inventory | The lookout fills when you run it; both inboxes swept once |
| 3 Portable workflows | Research skill; scripts split from prompts; the runner script; an optional quiet trigger; Continue with a local model if you want it | The same skill runs by hand, through the runner, and on Claude's smallest model as a stand-in for a local one |
| 4 Baseline and migration | Habit log and budget files; practice error log; a second Git remote ready for your server; the inventory marked with what moves | Each system needs under 15 minutes of upkeep a week, or it is dropped |
| System audit | Keep, change or drop each system | Every system has a verdict |

Your assistant and the app dock start after the audit. By then the workflows are already in a shape the assistant can load.

## Decisions for you

Your answers settled nine choices, and five are open. Tell me the numbers you want changed; the rest take my default.

### Settled

| Topic | Your answer | What changed in the plan |
| --- | --- | --- |
| Priority | The environment first; the assistant and the app dock after | The assistant phase moved behind the audit |
| Job search | Full time, run by you, with easy lookouts and no pressure | A quiet job lookout: files and skills you call, with no reminders or targets |
| Reminders | None, anywhere | Every workflow runs only when called; any routine is optional and silent |
| Experience | Four years: .NET Core and Framework, Angular, TypeScript and Azure, with some React and PHP | Practice aims at design and depth for a mid-level developer |
| Accounts | They differ from tool to tool, starting with GitHub | Setup begins by matching an account to each tool |
| Working system | Fedora, with tools that run anywhere | Terminal, Rider, Git and plain files only |
| Plan | Claude Pro | Claude Code is covered; nothing that needs a Claude API key |
| Records | Local, or easy to migrate, such as Git | One home repo replaces Google Sheets, Drive and Notion |
| Gaming | Free time, not a goal | Removed as a system |

### Open

| # | Decision | Options | My default |
| --- | --- | --- | --- |
| 1 | How to link GitHub, if you want cloud sessions | The Claude GitHub App on chosen repos, or `/web-setup` with your `gh` login | The GitHub App on the repos you choose, installed while signed in to the GitHub account that owns them. It gives the narrower access |
| 2 | Continue with a local model | Add it in Phase 3, or skip it | Add it in Phase 3, local models only |
| 3 | Subscription cleanup | By hand with Google's two pages, or connect Gmail once for an audit | By hand first |
| 4 | What triggers unattended workflows | Nothing, a quiet cloud routine, or a local timer | Nothing at first. Add one quiet routine only if you miss it |
| 5 | Where the lookout searches | The web and the career pages you list, or also the Indeed connector | The web and your listed pages. Indeed needs its own sign-in |

## Risks and guardrails

The main risk is an environment that never feels finished. Each risk below has a rule that stops it.

| Risk | Guardrail |
| --- | --- |
| The environment never feels finished | The audit closes setup. After it, a change needs the same gap seen twice |
| Workflows that only Claude can run | Scripts do the work. Every skill is tried on Claude's smallest model before it counts as portable |
| Lock-in creeps back | The repo is the record. Memory, projects and routines hold nothing that is not also a file |
| An unattended run does damage | A routine gets the home repo only and no connectors. It pushes to a branch, never to main |
| The wrong account gets linked | Each tool's account is written down first. Check `gh auth status` and `claude auth status` before linking anything |
| Code you cannot explain | You read every diff. Each project keeps a design note in your own words |
| Usage runs out mid-week | Long coding sessions and research briefs go on different days. Routines use a lighter model and get cut first |
| Private data ends up in the wrong place | No ID numbers, bank details or passwords in the repo, chats or memory. Secrets stay out of Git |

## Sources

Your GitHub link, connectors, plugins and skills were checked against your account on 8 October 2026.

**Claude**

- [What is the Pro plan?](https://support.claude.com/en/articles/8325606-what-is-the-pro-plan)
- [Use the Claude Agent SDK with your Claude plan](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan)
- [Use Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web)
- [Claude Code docs: JetBrains IDEs](https://code.claude.com/docs/en/jetbrains)
- [Claude Code plugin on JetBrains Marketplace](https://plugins.jetbrains.com/plugin/27310-claude-code-beta-)
- [Claude Desktop on Linux (beta)](https://code.claude.com/docs/en/desktop-linux)
- [Run Claude Code programmatically](https://code.claude.com/docs/en/headless)
- [Automate work with routines](https://code.claude.com/docs/en/routines)
- [How Claude remembers your project](https://code.claude.com/docs/en/memory)
- [Claude Code docs: skills](https://code.claude.com/docs/en/skills)
- [Claude Code docs: MCP](https://code.claude.com/docs/en/mcp)

**Open formats and tools**

- [Agent Skills](https://agentskills.io)
- [MCP C# SDK](https://github.com/modelcontextprotocol/csharp-sdk)
- [Continue documentation](https://docs.continue.dev/)
- [Continue: Anthropic model provider](https://docs.continue.dev/customize/model-providers/top-level/anthropic)
- [Continue: autocomplete setup](https://docs.continue.dev/customize/deep-dives/autocomplete)
- [Continue: config.yaml reference](https://docs.continue.dev/reference)
- [Continue plugin on JetBrains Marketplace](https://plugins.jetbrains.com/plugin/22707-continue)

**Google**

- [Manage your subscriptions in Gmail](https://support.google.com/mail/answer/15621070?hl=en&co=GENIE.Platform%3DDesktop)
- [Manage connections between your Google Account and third parties](https://support.google.com/accounts/answer/13533235?hl=en)
