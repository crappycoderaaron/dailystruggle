---
title: MSC Technology Interview Questions
tags: [msc-technology, interview, angular, dotnet, sql, cosmosdb]
aliases: [MSC questions, MSC Technology interview, senior dot net interview questions]
---
# MSC Technology Interview Questions

> [!abstract] Definition (brief)
> Likely questions for the Senior Dot Net Software Developer (full stack) role, grouped by topic, each with a short model answer. Every answer ends with **where you did it**, taken only from [[My Stories]] and your CV. Where your files hold nothing, it says so. No interview reviews were readable for this company, so the questions come from the listing's own requirements. Try each aloud first.

## About you and the role

> [!question]- Walk me through your four years as a full stack developer.
> Two jobs. At New American Funding, C# on .NET Framework and .NET 8 with Angular and React in TypeScript, Azure and Azure DevOps, Cosmos DB, in a microservices-based architecture, Associate Developer then Developer. At TNW, a wallet platform on .NET 6 Razor Pages and SQL Server, plus a .NET 10 timer-scheduled notification service. Owned features end to end.
> **Where you did it:** NAF 08/2022 to 09/2025; TNW 11/2025 to 08/2026.

> [!question]- This is a senior role. Why do you see yourself at that level with four years?
> Point to ownership and mentoring: SME and point of contact for product at TNW, features delivered independently, code reviews, and juniors mentored at NAF. Be honest that you are at the lower end of the range and say what you are growing into.
> **Where you did it:** TNW (SME, point of contact); NAF (mentoring, code reviews). The size of the team and juniors is not in your files: do not state a number.

> [!question]- How do you learn something new quickly?
> Pick a small real task, build it, then read the docs to check. Use the phrase "I haven't used X in production, but I've done Y, which is the same idea."
> **Where you did it:** Claude Code and MCP workflows in Dailystruggle; TwentyOne (local LLMs, RAG, Docker).

## Angular and TypeScript

> [!question]- How do components, services and modules fit together in Angular?
> A component owns a view and its logic; a service holds shared logic and state and is injected; modules (or standalone components in newer Angular) group what is declared and imported. Keep components thin and move data access to services.
> **Where you did it:** Angular at NAF. Your files do not describe module structure, so use a feature you built. See [[Directives]], [[Angular 18 to 19]], [[Dependency Injection]].

> [!question]- How did you manage state in Angular and keep performance up?
> Centralise shared state in a store or services, avoid duplicate fetching, use `OnPush` change detection and `trackBy`, and unsubscribe or use the `async` pipe.
> **Where you did it:** Frontend performance through advanced state and store management at NAF. Story 3 in [[My Stories]] is still to fill: name the store or pattern you used. See [[State Management]], [[Angular Performance]], [[RxJS]].

> [!question]- Explain Observables against Promises, and name operators you use.
> A Promise is one value, eager. An Observable is a stream of values over time, lazy, cancellable. `map`, `switchMap` (cancel the previous request), `debounceTime`, `combineLatest`, `catchError`.
> **Where you did it:** Not described in your files; use an example from NAF. See [[RxJS]].

> [!question]- How do you unit test an Angular component or service?
> With Jasmine and Karma (or Jest): configure `TestBed`, mock the service with a spy or `HttpTestingController`, test inputs, outputs and rendered DOM, and keep tests independent. Test a service by asserting the HTTP request and the mapped result.
> **Where you did it:** Not in your files: front-end unit testing is a gap. Say so, say you know the approach, and see [[MSC Technology Gap-Closing Plan]].

> [!question]- What is Sass, and why use it over plain CSS?
> Sass adds variables, nesting, mixins and partials to CSS and compiles to it. Modern CSS has custom properties and nesting too, so the gain is mixins, functions and file structure.
> **Where you did it:** Not in your files. Be honest, then show the plan.

## C#, design patterns and ASP.NET Core

> [!question]- Which design patterns have you used, and when?
> Name only ones you can tell a story about. Common ones: Repository (hide data access), Factory (create by type), Strategy (swap behaviour, for example different notification channels), Decorator, Singleton (with DI lifetimes instead of static state).
> **Where you did it:** Not named in your files. The notification service (Email and Telegram) fits Strategy if that is how you built it: say it only if true. See [[Design Patterns]], [[SOLID]], [[Dependency Injection]].

> [!question]- How do you build a REST API in ASP.NET Core?
> A controller (or minimal API endpoint) with attribute routing, model binding and validation, a service layer behind an interface registered in DI, correct status codes (200, 201, 400, 404), and DTOs instead of entities. Add authentication and filters in the pipeline.
> **Where you did it:** .NET 8 at NAF and TNW; microservices contribution; removed redundant API calls at TNW. Web API controllers are not named in your files: confirm what you built. See [[Middleware Filters Cross-cutting]].

> [!question]- Explain dependency injection lifetimes.
> Transient: new each time. Scoped: one per request. Singleton: one for the app. Do not inject a scoped service into a singleton.
> **Where you did it:** Not a story in your files. See [[Dependency Injection]].

> [!question]- `async` and `await`: what does it do and what goes wrong?
> It frees the thread while waiting for I/O. Pitfalls: `.Result` or `.Wait()` deadlocks, `async void`, forgetting to await.
> **Where you did it:** The .NET 10 notification service is where this fits (Story 4, still to fill). See [[Async TPL PLINQ]].

> [!question]- What is LINQ deferred execution?
> A query is built when you write it and runs when you enumerate it (`ToList`, `foreach`). Over EF Core it becomes SQL, so avoid pulling a whole table then filtering in memory.
> **Where you did it:** Not in your files. See [[LINQ]], [[ORM and EF Core]].

## Databases

> [!question]- How do you find and fix a slow SQL query?
> Read the execution plan, look for scans and key lookups, check indexes and statistics, remove unneeded columns and joins, avoid row-by-row logic, then measure again. Change one thing at a time.
> **Where you did it:** Optimized SQL queries and stored procedures at TNW, and removed redundant API calls and table queries (Story 2 in [[My Stories]], still to fill: do not invent numbers).

> [!question]- Cosmos DB: how did you choose partition keys and keep cost down?
> A good partition key spreads data and requests evenly and appears in your common queries; avoid cross-partition queries; read the request unit (RU) charge of each query; project only what you need.
> **Where you did it:** Cosmos DB on Azure at NAF; optimized queries on large financial data. Your files do not say which partition key or API; fill in from memory before the interview.

> [!question]- Stored procedure or ORM?
> ORM (EF Core) for ordinary CRUD and productivity; stored procedures for heavy set-based work or when the database team owns logic. Parameterise either way.
> **Where you did it:** Stored procedures at TNW. See [[ORM and EF Core]].

## Security

> [!question]- How do you secure a web application and its API?
> Authenticate (OIDC or JWT bearer), authorise with roles or policies, validate every input, parameterise SQL, use HTTPS, keep secrets out of code, protect against XSS and CSRF, and log without sensitive data.
> **Where you did it:** Secure deposit and withdrawal workflows at TNW. The exact measures are not in your files, so describe only what you did. Do not claim PingID or SSO. See [[JWT]], [[OAuth 2 and OIDC]].

## Azure and teamwork

> [!question]- How did you use Azure DevOps?
> Boards for work items in Agile, Repos and pull requests for code review, and pipelines for build and release.
> **Where you did it:** Azure DevOps and Agile at NAF. Whether you authored pipelines is not in your files: say only what you did.

> [!question]- Tell me about a disagreement or unclear requirement with product or QA.
> Use Story 6 in [[My Stories]] once filled: how you clarified, what you delivered, how you communicated risk.
> **Where you did it:** Worked with product, QA and UX at NAF; point of contact at TNW. The story itself is still to be filled in your words.

Next: [[MSC Technology JD Analysis]] · [[MSC Technology Gap-Closing Plan]] · [[Home]]
