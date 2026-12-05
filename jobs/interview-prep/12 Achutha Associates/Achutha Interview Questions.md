---
title: Achutha Interview Questions
tags: [achutha, interview, csharp, dotnet, sql, freelance, remote]
aliases: [Achutha questions, Achutha likely questions]
---
# Achutha Interview Questions

> [!abstract] Definition (brief)
> Likely questions for a remote Freelance .NET Developer role (C#, .NET Core, SQL Server), grouped by topic, each with a short model answer ending in **where you did it**, taken only from [[My Stories]] and your CV. The posting is only a summary, so these are the general questions for these skills. See [[Achutha JD Analysis]].

## About you and this role

> [!question]- Walk me through your background.
> Four years of C# and .NET in fintech: a mortgage lender (NAF), then a wallet platform startup (TNW). C# with SQL on the backend, Angular and React on the front end. I own features from requirements to release.
> **Where you did it:** NAF 08/2022 to 09/2025 and TNW 11/2025 to 08/2026 (CV).

> [!question]- Have you done freelance or contract work?
> Be honest: not as a freelancer. Point to working independently: delivering features alone at NAF and owning features as the point of contact at TNW.
> **Where you did it:** NAF and TNW (CV). Do not claim freelance clients.

> [!question]- How do you work remotely and stay in touch with a client?
> Say what is true: written updates, clear scope, raising risks early. Add remote experience only if you have it.
> **Where you did it:** Working with product stakeholders as point of contact at TNW (CV). Not stated as remote work in your files.

## C# and .NET Core

> [!question]- What changed between .NET Framework and .NET Core, and which have you used?
> Core is cross-platform, modular and faster, with built-in dependency injection and Kestrel. Framework is Windows only and in maintenance mode.
> **Where you did it:** C# on .NET Framework and .NET 8 at NAF; .NET 6 at TNW. See [[Framework vs Core]].

> [!question]- How does dependency injection work in .NET Core?
> Services are registered with a lifetime (transient, scoped, singleton) in the container and injected through constructors.
> **Where you did it:** C# .NET Core work at NAF and TNW (CV). See [[Dependency Injection]].

> [!question]- Explain SOLID with one example from your code.
> Single responsibility, open/closed, Liskov, interface segregation, dependency inversion. One case: a notification sender behind an interface with Email and Telegram implementations.
> **Where you did it:** The .NET 10 notification service (story 4 in [[My Stories]], once told). See [[SOLID]].

> [!question]- How do async and await work?
> Await frees the thread while I/O runs and resumes when it completes; blocking with .Result can deadlock.
> **Where you did it:** Not stated as a specific story in your files. See [[Async TPL PLINQ]].

> [!question]- When do you use LINQ, EF Core or raw SQL?
> LINQ and EF Core for readable queries; SQL or stored procedures for hot paths and reporting.
> **Where you did it:** Stored procedures and query optimization at TNW (CV). See [[LINQ]] and [[ORM and EF Core]].

## SQL Server

> [!question]- How do you find and fix a slow query?
> Measure first: execution plan, row counts, missing indexes, repeated calls from the app. Change one thing at a time and measure again.
> **Where you did it:** Optimized SQL queries and removed redundant API calls and table queries at TNW (story 2 in [[My Stories]], once told).

> [!question]- Why use a stored procedure?
> Reuse, a controlled permission surface, fewer round trips and cached plans. The cost is logic split between code and database.
> **Where you did it:** Stored procedures at TNW (CV).

## Delivery

> [!question]- How do you make a deposit or withdrawal safe?
> Validate input, keep the update atomic in a transaction, protect against a double submit, log for audit, handle errors without losing state.
> **Where you did it:** Deposit and withdrawal workflows at TNW (story 1 in [[My Stories]], once told).

> [!question]- What do you ask us?
> What the project is, how long, how pay works, hours and overlap, who reviews the work, the stack.
> **Where you did it:** Not applicable.

Related: [[Achutha JD Analysis]] · [[Achutha Gap-Closing Plan]] · [[My Stories]] · [[Home]]
