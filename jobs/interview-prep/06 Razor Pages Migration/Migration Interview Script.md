---
title: Migration Interview Script
tags: [dotnet, migration, interview, speaking]
aliases: [Framework to .NET 6 talk track, how to position]
---
# Interview Script: .NET Framework → .NET 6 Razor Pages

> [!abstract] Definition (brief)
> A set of short, spoken answers (30 to 60 seconds each) for explaining the differences between your .NET Framework work and your .NET 6 Razor Pages work, built on your real experience: **NAF used .NET Framework (and .NET 8)**; **TNW used .NET 6 Razor Pages**. It is written as *comparison*, so you never claim a migration you didn't perform.

> [!warning] Say only what's true
> If you did **not** personally port a Framework app, don't say "I migrated". Say "I've worked on both and I know the migration path". If you *did* port something, use the fill-in block at the bottom.

## 1. The 30-second overview
> "I've worked in both worlds. At New American Funding I worked on .NET Framework code, and at TNW I built a wallet system on .NET 6 Razor Pages. The big differences: ASP.NET Core dropped `System.Web` and IIS dependency for a lightweight middleware pipeline on Kestrel, configuration moved from `Web.config` to `appsettings.json`, dependency injection is built in, and it runs cross-platform and in containers. I also use .NET 8 and a .NET 10 background service, so I'm comfortable with the modern stack."

## 2. "System.Web isn't available. What did you do?"
> "`HttpContext.Current` and the other `System.Web` types don't exist in ASP.NET Core, so I use `IHttpContextAccessor` or the `HttpContext` on the page model, and where I can I pass the values a service needs as parameters so business code doesn't depend on the web layer. Config comes from `IConfiguration`, and what HttpModules did is done by middleware."

## 3. "Session isn't available either."
> "Right: in ASP.NET Core session is opt-in. You add a distributed cache and `AddSession`, then `UseSession` in the pipeline, and you serialize objects yourself because it stores strings and bytes. For anything important I avoid session: identity lives in cookie authentication claims, and in-progress operations like a withdrawal are stored in the database. That also makes scaling out easier."

## 4. "Why use PageModel?"
> "For server-rendered pages the page model keeps the handler and the view together: `OnGet` and `OnPost`, bound properties, validation through `ModelState`, DI in the constructor. It avoids big controllers. I keep it thin: bind and validate input, call an application service, then return a page or redirect."

## 5. "How did you keep controllers or handlers clean?"
> "Business rules go in the application and domain layers, data access in repositories or EF Core behind interfaces, cross-cutting concerns in middleware or filters. The handler just maps input to a use case and the result to a response."

## 6. "How would you migrate a Framework web app?"
> "Inventory the `System.Web` usage and packages without .NET 6 support, move shared libraries to SDK-style projects, replace `System.Web` with abstractions and DI, move config to `appsettings`, convert modules to middleware, port the web layer, then auth and state. For a big live app I'd go incrementally: YARP in front, move routes one by one, and use the System.Web adapters for shared code during the transition."

## 7. "What's the benefit of .NET 6+ over Framework?"
> "Performance and memory, cross-platform and Docker support, side-by-side runtimes and self-contained deployment, a cleaner pipeline and built-in DI, and active support. Framework is in maintenance mode."

## 8. "What would you do differently now?"
Pick one real lesson, e.g. "keep `HttpContext` out of business code from day one", "avoid session for critical state", "start with an application layer so the page models stay small".

## Fill-in block (only if you actually ported something)
> [!todo] Your migration story
> - **What** did you port (app/module, size)?
> - **Why** (cost, performance, Windows/IIS lock-in, support)?
> - **What broke** (System.Web calls, session, packages, auth)?
> - **How** did you test and release (side by side, feature flags)?
> - **Result** (even a qualitative one: easier deployments, faster builds, fewer bugs)?

## Old interview lines worth keeping (from your earlier notes)
- ".NET 6 decouples the runtime from Windows and enables cross-platform hosting with Kestrel."
- "ASP.NET Core eliminates `System.Web` overhead, resulting in better throughput and lower latency."
- ".NET 6 is part of the unified .NET platform that consolidates .NET Core and Framework into a single runtime."
- "I worked on legacy ASP.NET applications and understand the migration path to ASP.NET Core: configuration modernization, DI and performance."

Related: [[System.Web is gone]] · [[Session State]] · [[PageModel and SSR]] · [[Framework vs Core]] · [[My Stories]]
