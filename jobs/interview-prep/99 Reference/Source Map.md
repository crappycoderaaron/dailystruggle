---
title: Source Map
tags: [reference, meta]
aliases: [where things came from, old prep document]
---
# Source Map: how your old prep document became this book

> [!abstract] Definition (brief)
> A map of where each section of your earlier **Interview_Preps.docx** now lives in this vault, and what was deliberately changed. The old document was a collection of notes, ChatGPT answers and sample answers written for a different profile; this book keeps the technical content and re-grounds it in **your** resume.

## Where the old sections went

| Old section | New note |
|---|---|
| Clean Architecture layers (Presentation / Application / Domain / Infrastructure) | [[Clean Architecture]] |
| TPL, async/await, PLINQ | [[Async TPL PLINQ]] |
| Cross-cutting concerns: middleware, filters, DI + decorators, AOP | [[Middleware Filters Cross-cutting]] |
| Middleware `Use`, `Run`, `Map` | [[Middleware Filters Cross-cutting]] |
| Design patterns: Singleton, Factory, Repository, DI, Strategy, Builder | [[Design Patterns]] |
| Boxing / unboxing, Redis, `DbContext` lifetimes | [[Quick Hits]] |
| DDD explanation | [[DDD]] |
| SOLID | [[SOLID]] |
| Angular performance (build, lazy loading, OnPush, budgets) | [[Angular Performance]] |
| JavaScript `var`/`let`/`const` and core JS topics, coding questions | [[JavaScript and Coding Refresher]] |
| CDN | [[CDN]] |
| Reverse proxy, Angular `proxy.conf.json` and CORS | [[Reverse Proxy]] |
| Load balancing and Nginx upstream | [[Load Balancing]] |
| NuGet / dependency conflict scenario | [[DLL and Assemblies]] |
| .NET 4.8 → .NET 6 Razor Pages | [[Framework vs Core]], [[System.Web is gone]], [[Session State]], [[PageModel and SSR]], [[Migration Interview Script]] |
| Full-stack, SQL and EF Core questions | [[ORM and EF Core]], [[LINQ]], [[Interview Questions]] |
| Angular binding, state, CLI answers | [[State Management]], [[Directives]], [[MVC vs MVVM]] |
| JWT, OAuth, SSO answers | [[JWT]], [[OAuth 2 and OIDC]], [[SSO Concepts]], [[PingID]] |

## What I changed on purpose
- **Sample answers about experience were not copied.** The old document included lines such as microservices with Azure Service Bus, Key Vault, Azure Functions, Serilog, Application Insights, NgRx and an EY-style "3 years" profile. Those aren't on your resume, so they appear here only as *technical explanations*, never as "I did this". Your real experience is in [[My Stories]].
- **Fixed and updated technical details:** Angular 18 to 19 features, current .NET support dates, `IExceptionHandler`, `PeriodicTimer`, `HttpClient` functional interceptors, PKCE-first OAuth.
- **Added what you asked for:** Angular directives, state, RxJS and MVC/MVVM with examples; React AJAX and bindings; SSO with JWT, OAuth 2 and Ping; LINQ, ORM, DI, SOLID, patterns, DLLs, IIS/Kestrel, CQRS, DDD; reverse proxy, load balancing, database scaling, CDN, Linux build and deploy, rsync; and the .NET 6 Razor Pages notes.
- **Added for the Helm job:** [[JD Analysis]], [[Gap-Closing Plan]], [[Vue for Angular Developers]], [[PostgreSQL for SQL Server Developers]].

## Keeping this vault
- Notes are plain Markdown, so they sync cleanly with Git. A `.gitignore` for Obsidian's workspace files is included at the vault root.
- Add new topics as new notes and link them from [[Home]].
- Re-read the callouts marked **Your experience** and **Your story** before each interview and replace the prompts with your own words.

Related: [[Home]]
