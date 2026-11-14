---
title: Gap-Closing Plan
tags: [ups, plan, entity-framework, mvc]
aliases: [UPS gaps, UPS gap plan]
---
# Gap-Closing Plan: UPS .NET full stack

> [!abstract] Definition (brief)
> The real gaps against the UPS job summary, what to read first, and an honest sentence for each. None of these should be claimed as experience unless you have actually done them.

## 1. Entity Framework (not on your CV)
- **Learn first:** [[ORM and EF Core]] (DbContext, tracking vs `AsNoTracking`, migrations, N+1 and `Include`). Write one small console or Web API sample against SQL Server to see it work.
- **Say honestly:** "My production data work has been SQL and stored procedures on SQL Server and Cosmos DB queries. I haven't owned EF in production, but I know how it maps to the same queries and where it goes wrong, such as N+1 and tracking cost."

## 2. MVC and Web API controllers
- **Learn first:** [[MVC vs MVVM]], [[Middleware Filters Cross-cutting]], [[PageModel and SSR]]. Map controller, action and model binding onto the Razor Pages handlers you used.
- **Say honestly:** "At TNW I used Razor Pages on .NET 6, which sits on the same ASP.NET Core pipeline as MVC: routing, model binding, filters, DI. MVC is the controller-based version of that."
- Confirm first whether you built MVC or Web API controllers at NAF; if yes, use that instead.

## 3. Azure Functions and Graph API
- **Learn first:** the Microsoft Learn Azure Functions overview (triggers and bindings) and the Graph API overview. Compare Azure Functions to the .NET 10 timer-scheduled notifier you built ([[Async TPL PLINQ]]).
- **Say honestly:** "I haven't used Azure Functions or Graph API. I built a timer-scheduled notification service, which is the same idea as a timer trigger, and I'd start there."

## 4. Test automation (Selenium)
- Good to have only. **Say:** "I haven't used Selenium. I work with QA and I'd pick it up quickly." Do not claim unit-testing experience unless you confirm it.

## 5. Years of experience
- You have 4 years, the posting asks 7-10. UPS has already interviewed you; if asked, say what you owned (end-to-end features, SME, mentoring) rather than defending the number.
