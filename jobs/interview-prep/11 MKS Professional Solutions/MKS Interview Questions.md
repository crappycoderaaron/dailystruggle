---
title: MKS Interview Questions
tags: [mks, interview, csharp, dotnet, sql, azure, fintech]
aliases: [MKS questions, MKS likely questions]
---
# MKS Interview Questions

> [!abstract] Definition (brief)
> Likely questions for the .NET Engineer role (C#, SQL, Azure, fintech), grouped by topic, each with a short model answer ending in **where you did it**, taken only from [[My Stories]] and your CV. The posting is only a summary, so these are the general questions for these skills. See [[MKS JD Analysis]].

## About you and this role

> [!question]- Walk me through your background.
> Four years of C# and .NET in fintech: a mortgage lender (NAF), then a wallet platform startup (TNW). C# with SQL and Azure on the backend, Angular and React on the front end. I own features from requirements to release.
> **Where you did it:** NAF 08/2022 to 09/2025 and TNW 11/2025 to 08/2026 (CV).

> [!question]- Why fintech?
> Money movement has to be correct and auditable, and I like work where that matters. Both my jobs were about it.
> **Where you did it:** Deposit and withdrawal workflows at TNW; financial data at NAF (CV, [[My Stories]]).

> [!question]- Are you ready for a senior role?
> Be honest: four years. Point to owning features as SME, working alone on deliveries and mentoring juniors, and say what you want to grow into.
> **Where you did it:** SME at TNW; mentoring and independent delivery at NAF (CV).

## C# and .NET

> [!question]- Explain SOLID with one example from your code.
> Single responsibility, open/closed, Liskov, interface segregation, dependency inversion. One concrete case: a notification sender behind an interface with Email and Telegram implementations.
> **Where you did it:** The .NET 10 notification service (story 4 in [[My Stories]], once told). See [[SOLID]] and [[Dependency Injection]].

> [!question]- What changed between .NET Framework and .NET Core, and which have you used?
> Core is cross-platform, modular and faster, with built-in dependency injection and Kestrel. Framework is Windows only and in maintenance mode.
> **Where you did it:** C# on .NET Framework and .NET 8 at NAF; .NET 6 at TNW. See [[Framework vs Core]].

> [!question]- How do async and await work, and when do you avoid blocking calls?
> Await frees the thread while I/O runs and resumes when it completes; blocking with .Result can deadlock and wastes threads.
> **Where you did it:** Not stated in your files as a specific story. Link it to the notification service only if true. See [[Async TPL PLINQ]].

> [!question]- When do you use LINQ and when raw SQL or a micro-ORM?
> LINQ for readable queries over small sets; SQL or stored procedures for hot paths and reporting.
> **Where you did it:** Stored procedures and query optimization at TNW. See [[LINQ]] and [[ORM and EF Core]].

## SQL

> [!question]- How do you find and fix a slow query?
> Measure first: execution plan, row counts, missing indexes, repeated calls from the app. Change one thing at a time and measure again.
> **Where you did it:** Optimized SQL queries and removed redundant API calls and table queries at TNW (story 2 in [[My Stories]], once told).

> [!question]- Why use a stored procedure?
> Reuse, a controlled permission surface, fewer round trips, and plans that are cached. The cost is logic split between code and database.
> **Where you did it:** Stored procedures at TNW (CV).

## Azure and fintech

> [!question]- What did you use on Azure?
> Azure Cloud Services, Azure DevOps and Azure Boards, with Cosmos DB for data. Name only these.
> **Where you did it:** NAF (CV). Do not mention Service Bus, Key Vault or Functions (see the Do not claim list in [[My Stories]]).

> [!question]- How do you make a deposit or withdrawal safe?
> Validate input, keep the update atomic in a transaction, protect against a double submit, log for audit and handle errors without losing state.
> **Where you did it:** Deposit and withdrawal workflows at TNW (story 1 in [[My Stories]], once told).

> [!question]- Tell me about a microservices system you worked on.
> Say you contributed to a microservices-based architecture at NAF, and describe only the part you touched.
> **Where you did it:** NAF (CV). See [[Clean Architecture]].

## Working with people

> [!question]- Tell me about mentoring or code review.
> One concrete case: what the junior was stuck on, what you changed, what they did differently afterwards.
> **Where you did it:** Mentoring and code reviews at NAF and TNW (story 5 in [[My Stories]], once told).

> [!question]- What do you ask us?
> Who is the client, is the role permanent, what is the team and the tech stack, how many rounds.
> **Where you did it:** Not applicable.

Related: [[MKS JD Analysis]] · [[MKS Gap-Closing Plan]] · [[My Stories]] · [[Home]]
