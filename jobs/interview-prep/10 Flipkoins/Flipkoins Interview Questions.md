---
title: Flipkoins Interview Questions
tags: [flipkoins, interview, dotnet, azure, fintech]
aliases: [Flipkoins questions, Flipkoins likely questions]
---
# Flipkoins Interview Questions

> [!abstract] Definition (brief)
> Likely questions for a senior .NET and Azure fintech role, guessed from a one-line summary, each with a short model answer. Every answer ends with **where you did it**, taken only from [[My Stories]] and your CV. Where your files hold nothing, the ending says so. Company facts are not covered because none could be confirmed; see [[Flipkoins JD Analysis]].

## About you and this role

> [!question]- Tell me about yourself and why this role.
> Four years in fintech in .NET and Azure: first mortgage lending, then a wallet platform. I like work where correctness matters and I own features from requirements to release. A remote senior role in fintech continues that.
> **Where you did it:** NAF (08/2022 – 09/2025) and TNW (11/2025 – 08/2026).

> [!question]- You have four years. This is a senior role. Why you?
> Talk about ownership, not years: features taken from requirements to release, being the point of contact for stakeholders, mentoring juniors, and performance work. Be honest about what you have not yet led.
> **Where you did it:** SME and point of contact at TNW; mentored junior developers and delivered features independently at NAF.

> [!question]- How do you work remotely and stay in step with a team?
> Written updates, clear tickets, short reviews and asking early when a requirement is unclear. Use a real example only from [[My Stories]] story 6, which is not filled in yet.
> **Where you did it:** Not recorded in my files; fill in story 6 before this question.

## .NET and C#

> [!question]- Explain dependency injection lifetimes and a bug from picking the wrong one.
> Transient, scoped and singleton. A scoped service such as a DbContext injected into a singleton or a background service is the classic bug; create a scope per unit of work. See [[Dependency Injection]] and [[Quick Hits]].
> **Where you did it:** The .NET 10 timer-scheduled notification service at TNW is a background service (story 4 to fill in).

> [!question]- When do you use async/await, and what goes wrong with it?
> For I/O-bound work so threads are not blocked. Problems: blocking on `.Result`, forgetting to await, fire-and-forget errors. CPU work belongs to parallelism. See [[Async TPL PLINQ]].
> **Where you did it:** Not specifically recorded; speak from the notification service and API calls only if true.

> [!question]- How does LINQ deferred execution bite you, and how do you keep EF Core queries fast?
> Deferred execution means the query runs at enumeration, so repeated enumeration repeats the database call. Project only needed columns, avoid N+1, use no-tracking for reads. See [[LINQ]] and [[ORM and EF Core]].
> **Where you did it:** Optimized SQL queries and removed redundant table queries at TNW; Cosmos DB query optimization at NAF. Whether you used EF Core is not in my files; say what you actually used.

> [!question]- Framework or Core: what changes moving between them?
> See [[Framework vs Core]] and [[Middleware Filters Cross-cutting]]: hosting, pipeline, configuration, no `System.Web`.
> **Where you did it:** C# on .NET Framework and .NET 8 at NAF; .NET 6 Razor Pages at TNW.

## Design

> [!question]- How do you structure a service so it stays testable?
> Layers with dependencies pointing inward, small interfaces, DI at the composition root. See [[SOLID]], [[Clean Architecture]] and [[Design Patterns]].
> **Where you did it:** Contributed to a microservices-based architecture at NAF. Unit testing is not in my files; do not claim it unless you did it.

> [!question]- How do you protect money movement from double submits and partial failures?
> Idempotency keys with a unique constraint, a transaction around the balance change, and a clear state for each request. 
> **Where you did it:** Deposit and withdrawal workflows at TNW (story 1 to fill in). Which of these you built is for you to say; the files do not list them.

## Azure and data

> [!question]- Which Azure services have you used and how did you deploy?
> Name only what you used: Azure Cloud Services and Azure DevOps at NAF, with Cosmos DB for data. Do not add Key Vault, Service Bus, Functions or Application Insights: they are on the Do not claim list.
> **Where you did it:** NAF (Azure Cloud Services, Azure DevOps / Boards, Cosmos DB).

> [!question]- How do you tune a slow SQL query?
> Look at the plan and indexes, remove redundant calls and queries, move heavy logic to a stored procedure where sensible, change one thing at a time. See [[Database Scaling]] for the scale side.
> **Where you did it:** Optimized SQL queries and stored procedures at TNW.

## Front end (the summary says full stack)

> [!question]- How do you keep an Angular app fast and its state manageable?
> Fewer network calls, cheaper change detection, a clear store pattern. See [[Angular Performance]] and [[State Management]].
> **Where you did it:** Frontend performance through state and store management at NAF (story 3 to fill in; name the library you used).

## Revise first

1. [[My Stories]] stories 1, 3 and 4: the money workflow, the store work and the notifier, since most answers end there.
2. [[Dependency Injection]] and [[Async TPL PLINQ]].
3. [[ORM and EF Core]] and your SQL tuning story.
