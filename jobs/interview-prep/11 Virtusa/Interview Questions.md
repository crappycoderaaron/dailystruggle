---
title: Interview Questions
tags: [virtusa, interview, application]
aliases: [Virtusa interview prep, Virtusa likely questions]
---
# Interview Questions for Virtusa .NET Full Stack Developer

> [!abstract] Definition (brief)
> Likely questions grouped by topic, built only from the short mail (.NET Core, Web API and microservices, Angular or React, SQL tuning, DevOps and CI/CD, Azure and AKS). No reported Virtusa questions could be fetched, so these are role-based predictions. Each answer ends with where you did it, taken only from `master.md` and [[My Stories]].

## .NET Core and Web API

> [!question]- 1. .NET Framework vs modern .NET: differences, and what have you used?
> Framework is Windows-only and tied to `System.Web` and IIS. Modern .NET is cross-platform, modular and faster, with built-in DI and middleware, hosted on Kestrel and containerizable.
> **Where I did it:** C# on .NET Framework and .NET 8 at NAF; .NET 6 Razor Pages, .NET 8 and a .NET 10 service at TNW.
> **Links:** [[Framework vs Core]] · [[IIS vs Kestrel]] · [[System.Web is gone]]

> [!question]- 2. Explain the ASP.NET Core pipeline, middleware, filters and DI lifetimes.
> Requests pass through middleware in order, then routing, filters and the endpoint. Services are transient, scoped (per request) or singleton; never inject scoped into singleton.
> **Where I did it:** Razor Pages app on .NET 6 and the .NET 10 notifier at TNW. Name one service you registered.
> **Links:** [[Middleware Filters Cross-cutting]] · [[Dependency Injection]]

> [!question]- 3. How do you design a REST Web API: routes, verbs, status codes, versioning, auth?
> Resource-based routes, correct verbs and status codes, validation, versioning, and token auth (JWT, OAuth 2).
> **Where I did it:** microservices-based architecture at NAF and removing redundant API calls at TNW. Confirm first whether you built API controllers; if not, say you worked on the same pipeline through Razor Pages.
> **Links:** [[JWT]] · [[OAuth 2 and OIDC]] · [[Middleware Filters Cross-cutting]]

> [!question]- 4. What are microservices, and what are the trade-offs against a monolith?
> Small services that deploy and scale on their own, with their own data. Gains: independent scaling and releases. Costs: network calls, data consistency, observability and operations.
> **Where I did it:** contributed to a microservices-based architecture at NAF, improving scalability and maintainability. Do not claim you designed it.
> **Links:** [[Clean Architecture]] · [[CQRS]] · [[DDD]]

> [!question]- 5. async/await: when to use it, and what goes wrong?
> Use it for I/O so threads return to the pool. Traps: `.Result` or `.Wait()` deadlocks, `async void`, missing await.
> **Where I did it:** the timer-scheduled Email and Telegram notifier at TNW.
> **Links:** [[Async TPL PLINQ]]

## Front end: Angular and React

> [!question]- 6. How do you manage state in Angular or React, and what did you change for performance?
> Local state for local concerns, shared state in a service or store, avoid duplicate fetching and needless re-renders.
> **Where I did it:** improved frontend performance through advanced state and store management at NAF. Fill in [[My Stories]] story 3 first and name the exact library.
> **Links:** [[State Management]] · [[Angular Performance]] · [[RxJS]]

> [!question]- 7. Calling an API from the front end: how, and how do you handle loading and errors?
> `HttpClient` in Angular or `fetch` and a query library in React, with loading, error and empty states and cancellation.
> **Where I did it:** Angular and React Js with TypeScript at NAF.
> **Links:** [[AJAX in React]] · [[React Bindings]] · [[RxJS]]

## SQL

> [!question]- 8. A page or API is slow. How do you find and fix it?
> Measure first: network tab, logs, the query plan, row counts. Change one thing (index, fewer columns, fewer calls, caching), then re-measure.
> **Where I did it:** optimized SQL queries and stored procedures and removed redundant API calls and table queries at TNW; Cosmos DB queries at NAF. Do not invent numbers.
> **Links:** [[LINQ]] · [[ORM and EF Core]] · [[Database Scaling]]

> [!question]- 9. Stored procedure vs ORM query: when do you pick which?
> Stored procedures for set-based, hot or reporting paths and tight permission control; an ORM for ordinary CRUD and productivity. Watch parameter sniffing, missing indexes and N+1 calls.
> **Where I did it:** stored procedures and SQL tuning at TNW.
> **Links:** [[ORM and EF Core]] · [[LINQ]]

## DevOps, CI/CD and cloud

> [!question]- 10. Walk me through a CI/CD pipeline for a .NET and Angular app.
> Build, restore, test, publish artifacts, deploy to a staging slot or environment, approval, then production; secrets from a vault, not the repo.
> **Where I did it:** Azure DevOps and Azure Boards in an Agile team at NAF. Say plainly whether you only used the pipelines or also edited them; your files do not say.
> **Links:** [[Linux Build and Deploy]] · [[Quick Hits]]

> [!question]- 11. What is AKS and when would you containerize a .NET app?
> AKS is Azure's managed Kubernetes: you run containers as pods, with deployments, services and scaling handled by the cluster. Containerize when you need repeatable builds, scaling and the same image across environments.
> **Where I did it:** I have not used AKS. I containerized TwentyOne with Docker Compose. Say that, then explain the idea. See the gap plan.
> **Links:** [[Linux Build and Deploy]] · [[Load Balancing]] · [[Reverse Proxy]]

> [!question]- 12. How would you design a cloud-native app on Azure for scale?
> Stateless services behind a load balancer, managed database with the right partitioning, caching, a queue for async work, monitoring, and infrastructure kept in code.
> **Where I did it:** Azure Cloud Services and Cosmos DB at NAF. Name only services you used; your files do not list others.
> **Links:** [[Database Scaling]] · [[Load Balancing]] · [[CDN]]

## Domain, AI and behaviour

> [!question]- 13. Have you worked in healthcare? How would you handle sensitive data?
> Honest answer: no, my domain is fintech. The same care applies: least privilege, encryption in transit and at rest, audit trails, and no sensitive data in logs.
> **Where I did it:** secure deposit and withdrawal workflows at TNW and an audit notification service; large financial data at NAF.
> **Links:** [[SSO Concepts]] · [[JWT]]

> [!question]- 14. How do you use AI in your work?
> As an assistant for speed and debugging, with the output reviewed and tested by me.
> **Where I did it:** applied AI tools for development and debugging at TNW; built the Dailystruggle Claude Code workflow and the TwentyOne offline RAG assistant.

> [!question]- 15. Tell me about owning a feature end to end, and about working with others.
> Use [[My Stories]] stories 1, 5 and 6 once you have filled them in with your own words.
> **Where I did it:** SME and point of contact at TNW; mentoring, code reviews and work with product, QA and UX at NAF.
