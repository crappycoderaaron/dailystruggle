---
title: Netrix Interview Questions
tags: [netrix, interview, application]
aliases: [Netrix interview prep, Netrix likely questions]
---
# Interview Questions for the Netrix Global Full-Stack Role

> [!abstract] Definition (brief)
> Likely questions for a client-facing C#/.NET full-stack role on Azure, with short model answers. Each answer ends with **Where I did it**, taken only from `master.md` and [[My Stories]]. Where my files have nothing, the line says so.

## C# and .NET

> [!question]- 1. Walk me through your .NET experience.
> Lead with the stack and ownership: .NET Framework, .NET 6 Razor, .NET 8 and a .NET 10 service; SQL Server stored procedures; features owned end to end.
> **Where I did it:** wallet system at TNW; C# on .NET Framework and .NET 8 at NAF; the .NET 10 Email/Telegram notifier.
> **Links:** [[Framework vs Core]]

> [!question]- 2. Explain dependency injection and service lifetimes.
> The container supplies dependencies. Transient: new each time. Scoped: one per request. Singleton: one per app. Trap: a singleton holding a scoped service.
> **Where I did it:** built-in DI in the later .NET work at TNW.
> **Links:** [[Dependency Injection]] · [[SOLID]]

> [!question]- 3. Explain async/await.
> It frees the thread while waiting on I/O; it does not speed up CPU work. Traps: `.Result`, `async void`, missing await.
> **Where I did it:** API and database calls at TNW and NAF; the timer-scheduled notifier. Describe one real call.
> **Links:** [[Async TPL PLINQ]]

## Backend APIs and security

> [!question]- 4. How do you design a backend API?
> Resources as nouns, correct verbs and status codes, validation, paging, versioning, consistent errors, authentication on every route.
> **Where I did it:** removed redundant API calls at TNW. Whether I built the endpoints myself is not in my files; confirm before claiming it.
> **Links:** [[Middleware Filters Cross-cutting]] · [[Clean Architecture]]

> [!question]- 5. How do you keep a web app secure?
> Authenticate and authorize every route, validate input, protect against double submit on money actions, keep secrets out of code, least privilege. Know JWT and OAuth 2 / OIDC at concept level.
> **Where I did it:** secure deposit and withdrawal workflows at TNW. Hands-on SSO is on the Do not claim list.
> **Links:** [[JWT]] · [[OAuth 2 and OIDC]]

## Front end

> [!question]- 6. How did you improve front-end performance?
> Name the pattern, what was slow, what changed: fewer re-renders, less duplicate fetching, simpler components. Do not invent numbers.
> **Where I did it:** advanced state and store management at NAF (fill the details into My Stories scaffold 3 yourself).
> **Links:** [[State Management]] · [[Angular Performance]]

## Azure and data

> [!question]- 7. What have you built or run on Azure?
> Say what is true: Azure Cloud Services and Azure DevOps with Azure Boards at NAF; Cosmos DB on Azure.
> **Where I did it:** NAF. Functions, Service Bus, Key Vault and App Insights are on the Do not claim list; say "I haven't used X in production, but I've done Y".

> [!question]- 8. How did you optimize database queries?
> Measure first, find duplicates, change one thing at a time.
> **Where I did it:** SQL Server stored procedures and redundant table queries at TNW; Cosmos DB queries on large financial data at NAF.
> **Links:** [[ORM and EF Core]]

## Client-facing and teamwork

> [!question]- 9. Tell me about working with a client or stakeholder whose requirements were unclear.
> Clarify in writing, deliver a small slice, show it, communicate risk early.
> **Where I did it:** SME and point of contact for product stakeholders at TNW. External client work is not in my files; say "internal stakeholders" unless that changes.

> [!question]- 10. How do you explain a technical problem to a non-technical person?
> Start with the effect on them, then the cause in one sentence, then the options and your recommendation.
> **Where I did it:** product, QA and UX collaboration at NAF; stakeholders at TNW. Add one real example to My Stories scaffold 6 yourself.

> [!question]- 11. Tell me about mentoring or code review.
> One concrete case: what the junior was stuck on, what you changed.
> **Where I did it:** mentored junior developers and took part in code reviews at NAF and TNW. No specific story is saved yet (My Stories scaffold 5).

> [!question]- 12. How do you use AI tools at work?
> As a speed-up for development and debugging, with review of every change.
> **Where I did it:** AI tools at TNW; Claude Code in the Dailystruggle project.

Related: [[Netrix JD Analysis]] · [[Netrix Gap-Closing Plan]] · [[Home]]
