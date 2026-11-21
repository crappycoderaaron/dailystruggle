---
title: Trinity MNC Interview Questions
tags: [trinity, interview, dotnet, csharp, sql, debugging, rest, support]
aliases: [Trinity questions, development support interview questions, bug fixing interview questions]
---
# Trinity MNC Interview Questions

> [!abstract] Definition (brief)
> Likely questions for a .NET development support role, grouped by topic, each with a short model answer. Every answer ends with **where you did it**, taken only from [[My Stories]] and your CV. Where your files hold nothing, it says so. The client is unnamed and no interview reviews exist for it, so the questions come from the listing. Try each aloud first.

## About you

> [!question]- Walk me through your four years in C# and .NET.
> Two jobs. At New American Funding, C# on .NET Framework and .NET 8 with Angular and React, Azure DevOps, Cosmos DB, microservices-based architecture. At TNW, a wallet platform on .NET 6 Razor Pages and SQL Server stored procedures, plus a .NET 10 timer-scheduled notifier. Features owned end to end.
> **Where you did it:** NAF 08/2022 to 09/2025; TNW 11/2025 to 08/2026.

> [!question]- This role is mostly support and bug fixing. Why does it interest you?
> Be honest: you enjoy finding the cause of a defect and making a system more reliable, and you have done bug fixes and query clean-up. Say you would like to learn the client's system deeply.
> **Where you did it:** Bug fixes and enhancements across modules at NAF; optimized queries and removed redundant API calls and table queries at TNW.

## C# and .NET

> [!question]- What is the difference between .NET Framework and .NET Core?
> Framework is Windows-only and ships with the OS; modern .NET is cross-platform and side by side. Many client systems stay on Framework, so support work needs both.
> **Where you did it:** .NET Framework and .NET 8 at NAF; .NET 6 and .NET 10 at TNW. See [[Framework vs Core]].

> [!question]- How does dependency injection work in ASP.NET Core?
> Services are registered in `Program.cs` with a lifetime (transient, scoped, singleton) and the container supplies them through constructors. Wrong lifetimes are a common source of bugs.
> **Where you did it:** Not described in your files; use a feature you built. See [[Dependency Injection]].

> [!question]- How do async and await work, and what goes wrong?
> They free the thread while waiting on I/O. Common defects: blocking with `.Result` or `.Wait()` causing deadlocks, and forgetting to await so exceptions are lost.
> **Where you did it:** The .NET 10 notifier at TNW (story 4 in My Stories is still to fill). See [[Async TPL PLINQ]].

> [!question]- Explain the ASP.NET Core request pipeline.
> A request passes through middleware in the order registered (exception handling, auth, routing, endpoints) and back out. Order matters, which is why a misplaced middleware causes odd defects.
> **Where you did it:** Not described in your files. See [[Middleware Filters Cross-cutting]].

## Web API and REST

> [!question]- What makes an API RESTful? Which status codes do you use?
> Resources identified by URLs, HTTP verbs for actions (GET read, POST create, PUT/PATCH update, DELETE remove), stateless calls. 200, 201, 204 for success; 400 for bad input, 401 and 403 for auth, 404 for missing, 500 for server faults.
> **Where you did it:** Not named in your files. Say what API calls you removed or integrated at TNW and do not claim endpoint authoring unless you confirm it.

> [!question]- A client says an API call returns 500. How do you find the cause?
> Get the request, time and environment. Check the logs for the exception and stack trace, reproduce the same request with Postman or curl, then step through in the debugger. Fix, and add a test or a guard so it does not return.
> **Where you did it:** Bug fixing at NAF; no specific case in your files. Fill in one real case. Postman is not in your files.

> [!question]- How do you test an API without a front end?
> Send requests with a client such as Postman, curl or Swagger UI, check status, headers and body, and save the requests as a collection for repeat use.
> **Where you did it:** Not in your files: a gap. See [[Trinity MNC Gap-Closing Plan]].

## SQL Server

> [!question]- A query is slow. How do you investigate?
> Look at the execution plan, check for missing indexes, scans and key lookups, and how many rows are returned. Change one thing at a time and measure.
> **Where you did it:** Optimized SQL queries and stored procedures and removed redundant table queries at TNW. No numbers in your files, so give none. See [[ORM and EF Core]].

> [!question]- A report shows wrong numbers. How do you track it down?
> Compare the query result to the source rows, check joins that duplicate or drop rows, and nulls and date boundaries. Reproduce with a small data set.
> **Where you did it:** SQL queries at TNW; no specific case in your files.

> [!question]- Stored procedure or inline query?
> Stored procedures keep logic near the data and allow permission control; parameterized inline queries are easier to version. Always parameterize against SQL injection.
> **Where you did it:** Stored procedures at TNW.

## Debugging and support

> [!question]- Describe how you debug a defect you cannot reproduce.
> Gather the exact steps, version and data from the reporter, add logging, compare environments, reproduce under the debugger and fix with a test that fails first.
> **Where you did it:** Bug fixes at NAF. Fill in one real case before the interview.

> [!question]- How do you prioritise several support issues at once?
> Impact and users affected first, then workaround available, then effort. Tell the reporter what you will do and when, and escalate early when blocked.
> **Where you did it:** SME and point of contact for product stakeholders at TNW. Production support is not in your files; do not claim it.

> [!question]- You deploy a fix and it breaks something else. What do you do?
> Roll back or hotfix depending on impact, tell stakeholders, then find why the change was not caught and add the missing check.
> **Where you did it:** Deployment steps are not described in your files; Azure DevOps was your pipeline at NAF.

## Git and deployment

> [!question]- How do you handle a bug fix across branches?
> Branch from the release line, fix, open a pull request for review, merge, and cherry-pick or merge to the other branches as the process requires.
> **Where you did it:** Git and GitHub on your CV; code reviews at TNW and NAF. Branching strategy is not described.

> [!question]- What is the difference between IIS and Kestrel?
> Kestrel is ASP.NET Core's built-in server, often behind a reverse proxy; IIS is the Windows server that can host Framework apps and proxy to Core.
> **Where you did it:** Not in your files. See [[IIS vs Kestrel]].

## Teamwork

> [!question]- Tell me about a time you worked with QA or product on a defect.
> Use one real case: what was reported, how you clarified it, what you changed, how you confirmed it.
> **Where you did it:** Product, QA and UX at NAF in Agile; SME at TNW. Story 6 in [[My Stories]] is still to fill. Do not invent a case.

## Questions to ask them

- Who is the client, and which application would I support?
- How is the work split between new development and support, and what are the shifts?
- How are incidents tracked and escalated?

Next: [[Trinity MNC JD Analysis]] · [[Trinity MNC Gap-Closing Plan]] · [[Home]]
