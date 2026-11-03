---
title: Interview Questions
tags: [helm, interview, application]
aliases: [Helm interview prep, likely questions]
---
# Interview Questions for the Helm Role

> [!abstract] Definition (brief)
> The 8 questions most likely for this Full Stack Developer role, with talking points drawn only from your real experience, plus a prepared answer for the Vue/PostgreSQL gap. Where a point says **prepare**, choose a real example first.

> [!question]- 1. Walk me through the wallet system you built.
> **Real facts:** .NET 6 Razor Pages (C#) and SQL Server with secure deposit and withdrawal workflows; you were SME and point of contact for product stakeholders; a .NET 10 timer-scheduled notification service (Email and Telegram).
> **Prepare:** how you kept money movements consistent (transactions, double-submit protection), what "secure" meant in practice, and how the notification service avoided duplicates.
> **Links:** [[PageModel and SSR]] · [[Async TPL PLINQ]] · [[ORM and EF Core]]

> [!question]- 2. How do you find and fix slow queries or API calls?
> **Real facts:** you removed redundant API calls and table queries, optimized SQL and stored procedures (TNW) and Cosmos DB queries (NAF).
> **Process to state:** measure first (execution plan, RU charge, network tab), reduce round trips, project fewer columns, add the right index, re-measure. Mention `EXPLAIN ANALYZE` as the PostgreSQL equivalent.
> **Prepare:** one concrete before → after, even without numbers.
> **Links:** [[LINQ]] · [[Database Scaling]] · [[PostgreSQL for SQL Server Developers]]

> [!question]- 3. .NET Framework vs .NET 6/8/10: what have you actually used?
> **Real facts:** Framework (NAF), .NET 6 Razor Pages (TNW), .NET 8 (NAF and NetWallet), .NET 10 service (NetWallet).
> **Say:** `System.Web` is gone, session is opt-in, DI and middleware are built in, Kestrel and cross-platform.
> **Links:** [[Framework vs Core]] · [[System.Web is gone]] · [[Migration Interview Script]]

> [!question]- 4. You know Angular and React. How would you approach Vue?
> **Real facts:** component-based front ends, state and store management at NAF.
> **Say:** props/events, reactivity, routing and a store (Pinia) map onto what you know; you'd read the docs, build the demo, and ask senior engineers about their conventions.
> **Links:** [[Vue for Angular Developers]] · [[State Management]] · [[Angular 18 to 19]]

> [!question]- 5. How do you do code reviews?
> **Real facts:** you did them at both companies and mentored junior developers.
> **Say:** correctness and edge cases, readability, tests, security, performance; small PRs; kind and specific feedback; separate "must fix" from "nit"; learn from reviews of your own code.
> **Prepare:** one time a review caught a real problem.

> [!question]- 6. How do you work with PMs and QA, across time zones?
> **Real facts:** point of contact for product stakeholders; collaborated with product, QA and UX; Azure Boards for tracking; you're comfortable with evening/night IST overlap.
> **Say:** written updates, clear questions early, agreed overlap hours, async handoffs, raising risks before deadlines. Jira/Slack: "Not Jira, but Azure Boards: same ideas."

> [!question]- 7. Tell me about a bug you debugged across front end and back end.
> **Prepare** a real story: symptom → isolate (network tab, API logs, database) → root cause → fix → prevention (test, validation, monitoring).
> **Links:** [[My Stories]] · [[Middleware Filters Cross-cutting]]

> [!question]- 8. Why Helm, and why this role?
> **Say:** software that keeps real maritime operations running, a lean team with ownership and trust, growth within the Constellation group, and a remote role that matches your timezone flexibility. Connect it to your fintech reliability background.

## Prepared answer: "You haven't used Vue or PostgreSQL."

> "Right, not in production. What I do have is four years of component-based front ends in Angular and React, including state management, and I've optimized SQL Server and Cosmos DB queries. Vue's components and reactivity map onto what I already do, and PostgreSQL differs from SQL Server mostly in syntax and tooling: `EXPLAIN ANALYZE` instead of execution plans, `jsonb`, `RETURNING`. I've started a small Vue 3 + .NET 8 + PostgreSQL project to get hands-on, and I'm happy to walk you through it."

> [!warning] Say "I've started" only once you have.

## Questions to ask them
- What does a typical feature look like from idea to release? How big is the team?
- Which Vue version (2 or 3) and which .NET version are in production? Any plans to move to .NET 10?
- What are the core hours, and how often are meetings outside overlap?
- How are code reviews and releases handled? What does onboarding look like?
- How is pay delivered for India-based developers?

Related: [[JD Analysis]] · [[Gap-Closing Plan]] · [[My Stories]]
