---
title: Interview Questions
tags: [fmcg-client, interview, application]
aliases: [FMCG client interview prep, Software Engineer III likely questions]
---
# Interview Questions for the FMCG client Software Engineer III

> [!abstract] Definition (brief)
> Likely questions grouped by topic, built only from the short job description (C#, ASP.NET Core, Angular or React, concept to deployment, troubleshooting). The client is unnamed, so these are role-based predictions, not known questions. Each answer ends with where you did it, taken only from `master.md` and [[My Stories]].

## C# and ASP.NET Core

> [!question]- 1. .NET Framework vs modern .NET: differences, and what have you used?
> Framework is Windows-only and tied to `System.Web` and IIS. Modern .NET is cross-platform, modular and faster, with built-in DI and middleware, hosted on Kestrel and containerizable.
> **Where I did it:** C# on .NET Framework and .NET 8 at NAF; .NET 6 Razor Pages, .NET 8 and a .NET 10 service at TNW.
> **Links:** [[Framework vs Core]] · [[IIS vs Kestrel]] · [[System.Web is gone]]

> [!question]- 2. Explain the ASP.NET Core request pipeline, middleware and DI lifetimes.
> Requests pass through middleware in order, then routing, filters and the endpoint. Services are transient, scoped (per request) or singleton; never inject scoped into singleton.
> **Where I did it:** Razor Pages app on .NET 6 and the .NET 10 notifier at TNW. Name one service you registered.
> **Links:** [[Middleware Filters Cross-cutting]] · [[Dependency Injection]] · [[PageModel and SSR]]

> [!question]- 3. async/await: when to use it, and what goes wrong?
> Use it for I/O so threads return to the pool. Traps: `.Result`/`.Wait()` deadlocks, `async void`, missing await.
> **Where I did it:** the timer-scheduled Email and Telegram notifier at TNW.
> **Links:** [[Async TPL PLINQ]]

> [!question]- 4. Which design principles and patterns do you apply to keep code to standard?
> SOLID, dependency injection, small focused classes, repository or service layers where they help, and code review as the check.
> **Where I did it:** code reviews at TNW and NAF. Name one pattern you really used before you cite it.
> **Links:** [[SOLID]] · [[Design Patterns]] · [[Clean Architecture]]

## Front end: Angular and React

> [!question]- 5. How do you manage state in an Angular or React app, and what did you change for performance?
> Local state for local concerns, shared state in a service or store, avoid duplicate fetching and needless re-renders.
> **Where I did it:** improved frontend performance through advanced state and store management at NAF. Fill in [[My Stories]] story 3 first and name the exact library.
> **Links:** [[State Management]] · [[Angular Performance]] · [[RxJS]]

> [!question]- 6. Angular vs AngularJS: what changed?
> AngularJS (1.x) is JavaScript, scope and controller based, with two-way binding and digest cycles. Angular (2+) is TypeScript, component based, with a compiled template and change detection through zones or signals.
> **Where I did it:** I have used modern Angular with TypeScript at NAF, not AngularJS 1.x. Say so plainly.
> **Links:** [[Angular 18 to 19]] · [[Directives]] · [[MVC vs MVVM]]

> [!question]- 7. Calling an API from the front end: how, and how do you handle loading and errors?
> `HttpClient` in Angular or `fetch` and a query library in React, with loading, error and empty states and cancellation.
> **Where I did it:** Angular and React Js with TypeScript at NAF.
> **Links:** [[AJAX in React]] · [[React Bindings]] · [[RxJS]]

## SQL, debugging and delivery

> [!question]- 8. A page or API is slow. How do you find and fix it?
> Measure first: network tab, logs, the query plan, row counts. Change one thing (index, fewer columns, fewer calls, caching), then re-measure.
> **Where I did it:** optimized SQL queries and stored procedures and removed redundant API calls and table queries at TNW; Cosmos DB queries at NAF. Do not invent numbers.
> **Links:** [[LINQ]] · [[ORM and EF Core]] · [[Database Scaling]]

> [!question]- 9. How do you test your code before it ships?
> Unit tests for logic, integration tests for the API and database, a manual pass against the acceptance criteria, and code review.
> **Where I did it:** QA worked with me at NAF and I took part in code reviews. Your files name no test framework, so do not name one unless you used it.
> **Links:** [[Quick Hits]]

> [!question]- 10. How did you take a project from concept to deployment?
> Clarify requirements, break the work down, build and review, test with QA, release through the pipeline, then watch and fix.
> **Where I did it:** the wallet workflows at TNW as SME and point of contact; Azure DevOps and Azure Boards at NAF. Fill in [[My Stories]] story 1 first.
> **Links:** [[Linux Build and Deploy]]

## Behavioural

> [!question]- 11. How do you work with cross-functional teams, and how have you mentored?
> Clarify early, show risk early, review code kindly.
> **Where I did it:** NAF (mentored junior developers, code reviews, worked with product, QA and UX). Fill in [[My Stories]] stories 5 and 6 first.
