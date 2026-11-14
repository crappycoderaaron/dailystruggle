---
title: Interview Questions
tags: [ups, interview, application]
aliases: [UPS interview prep, UPS likely questions]
---
# Interview Questions for the UPS Next Technical Round

> [!abstract] Definition (brief)
> Likely questions for the round after the L1 technical interview, grouped by topic. Short model answers are written around the UPS job summary (C#, .NET Framework and Core, MVC, Entity Framework, Angular, MS SQL, Web API, Azure DevOps). Each answer ends with where you did it, taken only from `master.md` and [[My Stories]]. These are predictions, not known UPS questions. You did not give notes from the L1: add what they asked there.

## .NET and C#

> [!question]- 1. .NET Framework vs .NET Core (modern .NET): what is the difference, and what have you used?
> Framework is Windows-only, ships with the OS and uses `System.Web`/IIS. Modern .NET is cross-platform, modular, faster, has built-in DI and middleware and runs on Kestrel. Side-by-side deployment and the ability to containerize are the practical wins.
> **Where I did it:** C# on .NET Framework and .NET 8 at NAF; .NET 6 Razor Pages, .NET 8 and a .NET 10 service at TNW.
> **Links:** [[Framework vs Core]] · [[System.Web is gone]] · [[IIS vs Kestrel]]

> [!question]- 2. How does dependency injection work in ASP.NET Core? Explain the lifetimes.
> Register services in the container; the framework injects them through constructors. Transient is new per request for the service, scoped is one per HTTP request, singleton is one for the app. Never inject a scoped service into a singleton.
> **Where I did it:** the .NET 10 notification service and the Razor Pages app used built-in DI; give a concrete service you registered.
> **Links:** [[Dependency Injection]] · [[SOLID]]

> [!question]- 3. async/await: when do you use it and what goes wrong?
> Use it for I/O (database, HTTP) so threads are not blocked; it does not make CPU work faster. Traps: `.Result` or `.Wait()` deadlocks, `async void`, forgetting to await.
> **Where I did it:** the timer-scheduled Email and Telegram notifier at TNW.
> **Links:** [[Async TPL PLINQ]]

## MVC, Web API and the pipeline

> [!question]- 4. Explain the MVC pattern and the request lifecycle in ASP.NET.
> Request, routing, controller action, model binding and validation, action result, view or JSON. In ASP.NET Core, middleware runs first, then filters around the action.
> **Honest framing:** you used Razor Pages (page-focused, same pipeline) at TNW. Say that, and only describe MVC controllers as your own work if you confirm you built them.
> **Links:** [[MVC vs MVVM]] · [[PageModel and SSR]] · [[Middleware Filters Cross-cutting]]

> [!question]- 5. How do you design a REST Web API: verbs, status codes, versioning, errors?
> Resources as nouns, correct verbs, 200/201/204/400/401/403/404/409/500, consistent problem-details errors, versioning in the URL or header, validation at the edge, paging for lists.
> **Where I did it:** you removed redundant API calls at TNW and worked in a microservices-based architecture at NAF.
> **Links:** [[Middleware Filters Cross-cutting]] · [[JWT]] · [[OAuth 2 and OIDC]]

> [!question]- 6. Microservices vs a monolith: trade-offs?
> Independent deploy and scaling versus network calls, distributed data and more operations work. Start with a well-structured monolith unless teams or scale force a split.
> **Where I did it:** contributed to a microservices-based architecture at NAF, improving scalability and maintainability.
> **Links:** [[Clean Architecture]] · [[CQRS]]

## Data: MS SQL and Entity Framework

> [!question]- 7. A query is slow. How do you find and fix it?
> Measure first: actual execution plan, missing indexes, scans vs seeks, row counts, parameter sniffing. Then fix one thing: index, fewer columns, set-based instead of row-by-row, remove duplicate calls. Re-measure.
> **Where I did it:** optimized SQL queries and stored procedures and removed redundant table queries at TNW; optimized Cosmos DB queries on large financial data at NAF. Do not invent numbers.
> **Links:** [[LINQ]] · [[Database Scaling]]

> [!question]- 8. What is Entity Framework? Tracking, N+1, migrations, transactions?
> An ORM that maps tables to classes through a `DbContext`. Change tracking costs memory, so use `AsNoTracking` for reads. N+1 appears when related rows are loaded in a loop; use `Include` or a projection. Migrations version the schema. `SaveChanges` is one transaction; wrap several in an explicit one.
> **Honest framing:** EF is not on your CV. Say your production data access was SQL and stored procedures, and that you understand where EF helps and where it hurts.
> **Links:** [[ORM and EF Core]] · [[LINQ]]

> [!question]- 9. Stored procedure vs ORM query: when would you choose each?
> Stored procedures for heavy set-based or reporting work and tight permission control; ORM for everyday CRUD and fast development. Either way, parameterize to avoid SQL injection.
> **Where I did it:** stored procedures on SQL Server for the wallet system at TNW.
> **Links:** [[ORM and EF Core]]

## Angular and front end

> [!question]- 10. Angular state management and performance: what have you done?
> Keep state in services, signals or a store; avoid duplicate fetching; `OnPush` change detection, `trackBy`/`track`, lazy-loaded routes, smaller bundles.
> **Where I did it:** improved frontend performance through advanced state and store management at NAF. Name the exact library or pattern you used (see [[My Stories]] story 3).
> **Links:** [[State Management]] · [[Angular Performance]] · [[RxJS]] · [[Angular 18 to 19]]

> [!question]- 11. How does an Angular app call a .NET API securely?
> HttpClient with an interceptor that attaches the token, route guards, CORS configured on the API, tokens validated on the server, never trusting client checks.
> **Where I did it:** only describe what you built; the book covers the concepts.
> **Links:** [[JWT]] · [[OAuth 2 and OIDC]] · [[Directives]]

## Azure and delivery

> [!question]- 12. Describe a CI/CD pipeline in Azure DevOps.
> Build on commit (restore, build, test, publish artifact), then deploy stages with approvals, environments and config per stage, secrets outside the repo.
> **Where I did it:** Azure DevOps and Azure Boards at NAF in an Agile team. Say which parts (boards, repos, pipelines) you actually touched.
> **Links:** [[Linux Build and Deploy]]

> [!question]- 13. What are Azure Functions and when would you use one?
> Event-driven serverless code (HTTP, timer, queue triggers) that scales to zero. Good for small scheduled or event jobs.
> **Honest framing:** you have not used them. Compare to the .NET 10 timer-scheduled notifier you built.
> **Links:** [[Async TPL PLINQ]]

## Design and behaviour

> [!question]- 14. SOLID and design patterns: give one example from your code.
> Pick one principle and one real change: for example depending on an abstraction so a service can be swapped or tested.
> **Where I did it:** choose an example from the wallet or notification service; do not invent one.
> **Links:** [[SOLID]] · [[Design Patterns]] · [[Clean Architecture]]

> [!question]- 15. Tell me about a time you owned a feature end to end.
> Use story 1 or 4 in [[My Stories]]: situation, your task, what you built, what changed.
> **Where I did it:** wallet deposit and withdrawal workflows as SME and point of contact (TNW). The STAR scaffolds in [[My Stories]] are still empty, so fill one in with your own words before the round.

> [!question]- 16. You have 4 years and this role asks for 7-10. Why are you a fit?
> Say what you owned: end-to-end features, SME role, mentoring juniors, code reviews, a stack that matches theirs. Do not argue the number.
> **Where I did it:** NAF (08/2022 to 09/2025) and TNW (11/2025 to 08/2026).
