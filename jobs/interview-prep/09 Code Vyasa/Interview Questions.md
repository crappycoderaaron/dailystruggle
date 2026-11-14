---
title: Interview Questions
tags: [code-vyasa, interview, application]
aliases: [Code Vyasa interview prep, Code Vyasa likely questions]
---
# Interview Questions for Code Vyasa Senior Full Stack Developer

> [!abstract] Definition (brief)
> Likely questions grouped by topic, built from the posting's must-have list (.NET Core, React, JavaScript/HTML/CSS, SQL, Azure, REST). Each answer ends with where you did it, taken only from `master.md` and [[My Stories]]. These are predictions, not known questions. Public reviews mention a machine coding round, so practise [[JavaScript and Coding Refresher]].

## .NET Core and ASP.NET Core

> [!question]- 1. .NET Framework vs .NET Core: differences, and what have you used?
> Framework is Windows-only and tied to `System.Web` and IIS. Modern .NET is cross-platform, modular, faster, with built-in DI and middleware, hosted on Kestrel and containerizable.
> **Where I did it:** C# on .NET Framework and .NET 8 at NAF; .NET 6 Razor Pages, .NET 8 and a .NET 10 service at TNW.
> **Links:** [[Framework vs Core]] · [[IIS vs Kestrel]] · [[System.Web is gone]]

> [!question]- 2. Explain the ASP.NET Core request pipeline, middleware and dependency injection lifetimes.
> Requests pass through middleware in order, then routing, filters and the endpoint. Services are registered in the container as transient, scoped (per request) or singleton; never inject scoped into singleton.
> **Where I did it:** Razor Pages app on .NET 6 and the .NET 10 notifier at TNW. Name one service you registered.
> **Links:** [[Middleware Filters Cross-cutting]] · [[Dependency Injection]] · [[PageModel and SSR]]

> [!question]- 3. async/await in a web API: when, and what goes wrong?
> Use it for I/O so threads return to the pool. Traps: `.Result`/`.Wait()` deadlocks, `async void`, missing await.
> **Where I did it:** the timer-scheduled Email and Telegram notifier at TNW.
> **Links:** [[Async TPL PLINQ]]

## REST APIs and security

> [!question]- 4. How do you design a REST API: verbs, status codes, versioning, errors?
> Nouns for resources, correct verbs, 200/201/204/400/401/403/404/409/500, consistent problem-details errors, versioning, validation at the edge, paging.
> **Where I did it:** removed redundant API calls at TNW; microservices-based architecture at NAF. Say whether you wrote the controllers only if you confirm it.
> **Links:** [[Middleware Filters Cross-cutting]] · [[JWT]] · [[OAuth 2 and OIDC]]

> [!question]- 5. How do you secure an API and money-moving workflows?
> Authenticate with tokens, authorize per resource, validate input, use parameterized queries, protect against double submit with idempotency and transactions, keep secrets out of code, log without sensitive data.
> **Where I did it:** secure deposit and withdrawal workflows at TNW. Do not claim specific controls (such as Key Vault) unless you used them.
> **Links:** [[JWT]] · [[OAuth 2 and OIDC]]

> [!question]- 6. Microservices vs monolith?
> Independent deploys and scaling against network calls, distributed data and operations cost. Start with a well-structured monolith unless scale or teams force a split.
> **Where I did it:** contributed to a microservices-based architecture at NAF, improving scalability and maintainability.
> **Links:** [[Clean Architecture]] · [[CQRS]]

## SQL

> [!question]- 7. A query is slow. How do you find and fix it?
> Measure first: actual execution plan, scans vs seeks, missing indexes, row counts, parameter sniffing. Change one thing: index, fewer columns, set-based logic, fewer calls. Re-measure.
> **Where I did it:** optimized SQL queries and stored procedures and removed redundant table queries at TNW; Cosmos DB queries at NAF. Do not invent numbers.
> **Links:** [[LINQ]] · [[Database Scaling]]

> [!question]- 8. Joins, and stored procedures vs inline queries or an ORM?
> Inner returns matches, left keeps all left rows, and so on. Stored procedures keep logic and plans on the server and allow permissions control; an ORM speeds development but can hide N+1 and tracking cost.
> **Where I did it:** stored procedures on SQL Server at TNW. Say whether you used EF only if you confirm it.
> **Links:** [[ORM and EF Core]] · [[LINQ]]

## React and front end

> [!question]- 9. How do you manage state in a React or Angular app, and what did you change for performance?
> Local state for local concerns, shared state in a store or context, avoid duplicate fetching and needless re-renders, memoize carefully.
> **Where I did it:** improved frontend performance through advanced state and store management at NAF. Fill in [[My Stories]] story 3 first and name the exact library.
> **Links:** [[State Management]] · [[Angular Performance]]

> [!question]- 10. Calling an API from React: how, and how do you handle loading and errors?
> `fetch` or axios inside an effect or a query library, with loading, error and empty states, cancellation on unmount, and no state set after unmount.
> **Where I did it:** React Js with TypeScript at NAF.
> **Links:** [[AJAX in React]] · [[React Bindings]]

> [!question]- 11. Closures, the event loop, `var`/`let`/`const`, and a small coding task.
> Be ready to code on a shared screen: array and string problems, debounce, flatten. Explain as you go.
> **Where I did it:** TypeScript daily at NAF. Revise the refresher first.
> **Links:** [[JavaScript and Coding Refresher]]

## Azure and delivery

> [!question]- 12. What have you done on Azure?
> Describe deployment through Azure DevOps, boards for tracking work, and a data store on Cosmos DB.
> **Where I did it:** Azure Cloud Services, Azure DevOps, Azure Boards and Cosmos DB at NAF. Do not name Functions, Service Bus or Key Vault (not on your resume).
> **Links:** [[Linux Build and Deploy]]

## Behavioural

> [!question]- 13. Tell me about a feature you owned end to end.
> Use the wallet deposit and withdrawal workflow: need, your role as SME and point of contact, what you built, the result in words.
> **Where I did it:** TNW. Fill in [[My Stories]] story 1 first.

> [!question]- 14. How do you work with product, QA and UX, and how have you mentored?
> Clarify early, show risk early, review code kindly.
> **Where I did it:** NAF (mentored junior developers, code reviews, worked with product, QA and UX). Fill in [[My Stories]] stories 5 and 6 first.
