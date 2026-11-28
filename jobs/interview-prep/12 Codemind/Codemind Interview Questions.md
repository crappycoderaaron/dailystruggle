---
title: Codemind Interview Questions
tags: [codemind, interview, dotnet, sql]
aliases: [Codemind questions, Codemind likely questions]
---
# Codemind Interview Questions

> [!abstract] Definition (brief)
> Likely questions for a .NET developer role at a staffing firm's client, guessed from a one-line summary, each with a short model answer. Every answer ends with **where you did it**, taken only from [[My Stories]] and your CV. See [[Codemind JD Analysis]] for what is unknown.

## About you and the process

> [!question]- Tell me about yourself and what you are looking for.
> Four years in fintech in .NET: mortgage lending, then a wallet platform. I own features from requirements to release, and I use AI tools to move faster. I want a permanent .NET role where I keep doing that.
> **Where you did it:** NAF (08/2022 – 09/2025) and TNW (11/2025 – 08/2026).

> [!question]- What are your current and expected pay, and your notice period?
> Answer in your own words; my files hold none of these. The posted range is ₹5 to 9 lakh.
> **Where you did it:** Not recorded in my files.

> [!question]- Why did you leave TNW?
> Answer in your own words; my files hold no reason.
> **Where you did it:** Not recorded in my files.

> [!question]- Are you fine working from the office in Chennai?
> Answer honestly once you have decided; ask how many days.
> **Where you did it:** Not recorded in my files.

## .NET and C#

> [!question]- Explain dependency injection lifetimes and a bug from picking the wrong one.
> Transient, scoped and singleton. A scoped service such as a DbContext injected into a singleton or background service is the classic bug; create a scope per unit of work. See [[Dependency Injection]].
> **Where you did it:** The .NET 10 timer-scheduled notification service at TNW (story 4 to fill in).

> [!question]- Framework or Core: what changes moving between them?
> Hosting, pipeline, configuration and no `System.Web`. See [[Framework vs Core]] and [[Middleware Filters Cross-cutting]].
> **Where you did it:** C# on .NET Framework and .NET 8 at NAF; .NET 6 Razor Pages at TNW.

> [!question]- When do you use async/await, and what goes wrong with it?
> For I/O-bound work so threads are not blocked. Problems: blocking on `.Result`, forgetting to await, fire-and-forget errors. See [[Async TPL PLINQ]].
> **Where you did it:** Not specifically recorded; speak only from work you truly did.

> [!question]- How does LINQ deferred execution bite you?
> The query runs at enumeration, so repeated enumeration repeats the database call. See [[LINQ]] and [[ORM and EF Core]].
> **Where you did it:** Removed redundant table queries at TNW. Whether you used EF Core is not in my files; say what you actually used.

## SQL

> [!question]- How do you tune a slow SQL query?
> Read the plan, check indexes, remove redundant calls and queries, change one thing at a time. Never invent numbers; say "noticeably faster" if that is all you have.
> **Where you did it:** Optimized SQL queries and stored procedures at TNW (story 2 to fill in).

## AI-assisted workflows

> [!question]- How do you use AI tools in development, and how do you check what they produce?
> Use them to speed up drafting and debugging, then read, run and review the result yourself; keep work in files and Git so every change is visible. Say plainly where you would not trust the output.
> **Where you did it:** "Applied AI tools to speed up development and debugging" at TNW; Dailystruggle (Claude Code skills and a sub-agent over a Git-backed notebook), TwentyOne and Docky as AI-assisted projects.

## Front end and teamwork

> [!question]- How did you keep Angular state manageable?
> See [[State Management]] and [[Angular Performance]]: one store, fewer duplicate fetches, simpler components.
> **Where you did it:** Frontend state and store management at NAF (story 3 to fill in; name the library you used).

> [!question]- Tell me about mentoring or reviewing someone else's code.
> Give one real example: what you said, what changed.
> **Where you did it:** Mentored junior developers and did code reviews at NAF and TNW (story 5 to fill in).

Related: [[Codemind JD Analysis]] · [[My Stories]] · [[Home]]
