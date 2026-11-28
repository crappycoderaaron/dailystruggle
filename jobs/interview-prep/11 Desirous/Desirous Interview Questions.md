---
title: Desirous Interview Questions
tags: [desirous, interview, dotnet, sql]
aliases: [Desirous questions, Desirous likely questions]
---
# Desirous Interview Questions

> [!abstract] Definition (brief)
> Likely questions for a .NET and SQL developer role, guessed from a one-line summary, each with a short model answer. Every answer ends with **where you did it**, taken only from [[My Stories]] and your CV. Company facts are not covered because none could be confirmed; see [[Desirous JD Analysis]].

## About you and this role

> [!question]- Tell me about yourself and why this role.
> Four years in fintech in .NET: first mortgage lending, then a wallet platform. I own features from requirements to release, and I like working close to the data. A hybrid .NET role in Chennai fits that.
> **Where you did it:** NAF (08/2022 – 09/2025) and TNW (11/2025 – 08/2026).

> [!question]- You have four years. This is a senior role. Why you?
> Talk about ownership, not years: features taken from requirements to release, being the point of contact for stakeholders, mentoring juniors, and query optimization. Be honest about what you have not yet led.
> **Where you did it:** SME and point of contact at TNW; mentored junior developers and delivered features independently at NAF.

> [!question]- Why did you leave TNW, and what is your notice period?
> Answer in your own words; my files hold no reason and no notice period.
> **Where you did it:** Not recorded in my files.

## .NET and C#

> [!question]- Explain dependency injection lifetimes and a bug from picking the wrong one.
> Transient, scoped and singleton. A scoped service such as a DbContext injected into a singleton or background service is the classic bug; create a scope per unit of work. See [[Dependency Injection]].
> **Where you did it:** The .NET 10 timer-scheduled notification service at TNW (story 4 to fill in).

> [!question]- When do you use async/await, and what goes wrong with it?
> For I/O-bound work so threads are not blocked. Problems: blocking on `.Result`, forgetting to await, fire-and-forget errors. See [[Async TPL PLINQ]].
> **Where you did it:** Not specifically recorded; speak only from work you truly did.

> [!question]- How does LINQ deferred execution bite you, and how do you keep EF Core queries fast?
> Deferred execution runs the query at enumeration, so repeated enumeration repeats the database call. Project only needed columns, avoid N+1, use no-tracking for reads. See [[LINQ]] and [[ORM and EF Core]].
> **Where you did it:** Removed redundant table queries at TNW. Whether you used EF Core is not in my files; say what you actually used.

> [!question]- Framework or Core: what changes moving between them?
> Hosting, pipeline, configuration and no `System.Web`. See [[Framework vs Core]] and [[Middleware Filters Cross-cutting]].
> **Where you did it:** C# on .NET Framework and .NET 8 at NAF; .NET 6 Razor Pages at TNW.

> [!question]- How do you structure code so it stays testable?
> Layers with dependencies pointing inward, small interfaces, DI at the composition root. See [[SOLID]] and [[Clean Architecture]].
> **Where you did it:** Contributed to a microservices-based architecture at NAF. Unit testing is not in my files; do not claim it.

## SQL

> [!question]- How do you tune a slow SQL query?
> Read the plan, check indexes, remove redundant calls and queries, move heavy logic to a stored procedure where sensible, change one thing at a time. Never invent numbers; say "noticeably faster" if that is all you have.
> **Where you did it:** Optimized SQL queries and stored procedures at TNW (story 2 to fill in).

> [!question]- Stored procedure or inline query: when each?
> Stored procedures for reused, set-based or permission-bound logic; inline or ORM for simple CRUD. State the trade-off.
> **Where you did it:** Stored procedures at TNW on SQL Server.

> [!question]- Write a query: second highest value, or duplicates in a table.
> Practise with `DENSE_RANK()` and `GROUP BY ... HAVING COUNT(*) > 1`. The SQL section of [[CSharp Live Coding Booklet]] has similar problems.
> **Where you did it:** Daily SQL work at TNW.

## Front end

> [!question]- How did you keep Angular state manageable?
> See [[State Management]] and [[Angular Performance]]: one store, fewer duplicate fetches, simpler components.
> **Where you did it:** Frontend state and store management at NAF (story 3 to fill in; name the library you used).

Related: [[Desirous JD Analysis]] · [[My Stories]] · [[Home]]
