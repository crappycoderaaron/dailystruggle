---
title: Genspark Interview Questions
tags: [genspark, krones, interview, dotnet, sql, mongodb]
aliases: [Genspark questions, Krones questions, Pyramid interview questions, .NET Web API questions]
---
# Genspark Interview Questions

> [!abstract] Definition (brief)
> Likely questions for the .NET Developer role, grouped by topic, each with a short model answer. Every answer ends with **where you did it**, taken only from [[My Stories]] and your CV. Where your files hold nothing, it says so and gives an honest way to speak. No interview reviews were found for this role, so these come from the JD's own list. Hands-on problems are in [[Genspark Live Coding Practice]]. Try each aloud first.

## About you and the role

> [!question]- The mail says ServiceNow / UI, the JD says .NET. Which role are you here for?
> Say you applied for the .NET Developer role (C#, ASP.NET Core, Web API) and that the JD you were sent describes that. Ask which team and client work the role actually covers. Do not claim ServiceNow.
> **Where you did it:** Not in your files: no ServiceNow work. Four years of C# and .NET.

> [!question]- Walk me through your four years in .NET.
> Two jobs. At New American Funding, C# on .NET Framework and .NET 8 with Angular and React, Azure and Azure DevOps, in a microservices-based architecture. At TNW, a wallet platform on .NET 6 Razor Pages and SQL Server, plus a .NET 10 timer-scheduled notification service. Owned features end to end.
> **Where you did it:** NAF 08/2022 to 09/2025 and TNW 11/2025 to 08/2026.

> [!question]- How do you use AI tools, and are you comfortable coding without them?
> I use Claude Code daily to speed up development and debugging, and I review what it writes. The core skills are mine: I can write, explain and debug C# and SQL on my own, and I practise that without the tools on.
> **Where you did it:** AI tools for development and debugging at TNW; Dailystruggle's skills and sub-agent; TwentyOne and Docky built with AI help. Practice without AI: [[Genspark Live Coding Practice]].

> [!question]- Are you comfortable working client-facing, five days in the office, 12 PM to 9 PM?
> Answer from your real situation (see Confirm with me on the CV). The client-facing part: you were the point of contact for product stakeholders at TNW.
> **Where you did it:** SME and point of contact at TNW; worked with product, QA and UX at NAF.

## C# and OOP

> [!question]- Explain the four pillars of OOP with C# examples.
> **Encapsulation**: private fields, public members that guard rules (an account that cannot go negative). **Abstraction**: interfaces and abstract classes expose what, hide how. **Inheritance**: a derived class reuses and extends a base. **Polymorphism**: the same call behaves per type (`virtual` and `override`, or interface implementations). Prefer composition and interfaces over deep inheritance.
> **Where you did it:** Your files do not describe OOP work separately. Use the wallet or notification service as the example, in your words. See [[SOLID]].

> [!question]- Abstract class or interface?
> An interface is a contract with no state (and optionally default members); a class can implement many. An abstract class shares code and state for a family and allows one base only. Choose the interface when unrelated types share a capability; the abstract class when related types share an implementation.
> **Where you did it:** Not in your files as a specific story. See [[Design Patterns]].

> [!question]- `class` versus `struct`, and what is a `record`?
> A class is a reference type on the heap; a struct is a value type, copied on assignment, good for small immutable values. A `record` gives a class (or `record struct`) value-based equality, `with` copies and a short syntax: useful for DTOs.
> **Where you did it:** Not in your files. Know it cold; see [[Quick Hits]].

> [!question]- What do `virtual`, `override`, `new` and `sealed` do?
> `virtual` allows a member to be overridden; `override` replaces it in a derived class; `new` hides the base member (no polymorphism: the static type decides); `sealed` stops further inheritance or override.
> **Where you did it:** Not in your files.

> [!question]- Explain SOLID with one example each.
> Single responsibility: a class with one reason to change. Open/closed: add behaviour by adding a class (a new discount strategy) without editing old code. Liskov: a subtype works wherever the base does. Interface segregation: small interfaces. Dependency inversion: depend on abstractions, injected from outside.
> **Where you did it:** Story 4 in [[My Stories]] (notification service) is where timer, channel and logging can be told as separate responsibilities once you have filled it in. See [[SOLID]] and [[Dependency Injection]].

> [!question]- What is the difference between `IEnumerable`, `IQueryable`, `List` and `IList`?
> `IEnumerable<T>` iterates in memory; `IQueryable<T>` builds an expression tree the provider (EF Core) translates to SQL, so filters run in the database. `List<T>` is the concrete resizable array; `IList<T>` is its interface. Materialize with `ToListAsync` at the end, not early.
> **Where you did it:** SQL optimization at TNW; see [[LINQ]] and [[ORM and EF Core]].

> [!question]- How does `async`/`await` work, and what goes wrong with `.Result`?
> `await` releases the thread while I/O completes and resumes after. Calling `.Result` or `.Wait()` blocks a thread and can deadlock when there is a synchronization context. Make it async all the way, pass a `CancellationToken`, and never use `async void` except for event handlers.
> **Where you did it:** The .NET 10 notification service (story 4). See [[Async TPL PLINQ]].

## ASP.NET Core and Web API

> [!question]- Walk me through the request pipeline in ASP.NET Core.
> The request passes through middleware in the order registered (exception handling, HTTPS, routing, authentication, authorization, endpoints), and the response flows back. At the endpoint, filters wrap the controller action. `app.Use...` order matters.
> **Where you did it:** .NET 6, 8 and 10 work at TNW and NAF. See [[Middleware Filters Cross-cutting]].

> [!question]- How do you design a REST endpoint properly?
> Resource-based nouns, correct verbs (`GET` safe, `PUT` replace, `PATCH` partial, `POST` create, `DELETE`), correct status codes (200, 201 with `Location`, 204, 400, 401, 403, 404, 409), DTOs not entities, validation, pagination for lists, async, versioning when it will change.
> **Where you did it:** Your files mention removing redundant API calls and microservices at NAF; they do not describe designing endpoints. Say what you did build (confirm on the CV) rather than more.

> [!question]- Lifetimes in the DI container: transient, scoped, singleton?
> Transient: new each time. Scoped: one per request. Singleton: one for the app. A singleton must not depend on a scoped service (captive dependency). `DbContext` is scoped.
> **Where you did it:** DI in .NET 6 and 8 work. See [[Dependency Injection]].

> [!question]- What does `[ApiController]` give you?
> Automatic 400 responses on invalid model state, binding source inference (`[FromBody]` for complex types), and problem-details error responses.
> **Where you did it:** Not in your files by name.

> [!question]- How do you handle errors and logging across the API?
> Exception-handling middleware (or `IExceptionHandler`) that returns a problem-details response and logs once, with a correlation id. No stack traces to clients.
> **Where you did it:** Not stated in your files. The notification service (story 4) has logging to tell once you fill it in.

> [!question]- How do you secure an API?
> HTTPS, authenticate with JWT bearer tokens or an identity provider, authorize with policies or roles, validate input, never trust the client, keep secrets in environment variables or a secret store.
> **Where you did it:** Secure deposit and withdrawal workflows at TNW. Do not claim SSO or PingID. See [[JWT]].

> [!question]- Your API is slow. What do you check first?
> Measure: find the slow endpoint, look at the SQL it runs (duplicates, missing indexes, N+1), network calls, then caching and async. Change one thing at a time and measure again.
> **Where you did it:** Removed redundant API calls and table queries and optimized stored procedures at TNW (story 2); optimized Cosmos DB queries at NAF. Add your own numbers only if you have them.

## SQL Server

> [!question]- INNER, LEFT, RIGHT and FULL joins?
> INNER keeps matches only; LEFT keeps all left rows and nulls for no match; RIGHT is the mirror; FULL keeps all of both.
> **Where you did it:** SQL queries and stored procedures at TNW.

> [!question]- Clustered versus non-clustered index? When does an index hurt?
> A clustered index is the table's physical order (one per table); non-clustered indexes are separate structures pointing back. Indexes speed reads and slow writes and cost space; too many or the wrong column order do not help.
> **Where you did it:** SQL optimization at TNW. Say which indexes or plan changes you made only if you did.

> [!question]- Stored procedure or inline query from the app?
> Stored procedures keep set-based logic near the data and allow permissions on the procedure; parameterized queries or EF Core are easier to test and version. Either way: parameters, never string concatenation (SQL injection).
> **Where you did it:** Stored procedures at TNW.

> [!question]- `WHERE` versus `HAVING`, `DELETE` versus `TRUNCATE`, `UNION` versus `UNION ALL`?
> `WHERE` filters rows before grouping, `HAVING` filters groups. `DELETE` logs per row and can have a `WHERE`; `TRUNCATE` removes all rows quickly. `UNION` removes duplicates, `UNION ALL` does not and is faster.
> **Where you did it:** Everyday SQL at TNW.

> [!question]- What is a transaction, and the isolation levels?
> A unit of work that is atomic, consistent, isolated and durable. Isolation ranges from read uncommitted to serializable; the default `READ COMMITTED` avoids dirty reads; snapshot isolation avoids blocking readers.
> **Where you did it:** Wallet deposit and withdrawal workflows at TNW (story 1) is where this lands, once told in your words.

More SQL problems to type out are in [[Genspark Live Coding Practice]].

## MongoDB (a gap)

> [!question]- Have you used MongoDB?
> "Not in production. I've used Cosmos DB at New American Funding and SQL Server day to day, so the ideas of documents, partitions and indexes are familiar. I have started learning MongoDB." Say the last sentence only if you have started ([[Genspark Gap-Closing Plan]]).
> **Where you did it:** Cosmos DB at NAF. Not MongoDB.

> [!question]- When would you pick MongoDB over SQL Server?
> When data is read and written as one document and its shape varies. For relational, transactional data such as wallet balances I keep SQL Server. See [[MongoDB for SQL Server Developers]].
> **Where you did it:** Not applicable; a reasoned view, not experience.

> [!question]- Embed or reference?
> Embed what is read together and bounded; reference what is shared or grows. See the table in [[MongoDB for SQL Server Developers]].
> **Where you did it:** Not applicable.

## CI/CD and deployment

> [!question]- What is CI/CD, and what pipeline have you worked with?
> CI builds and tests each commit; CD delivers the build to environments through stages and approvals. A typical .NET pipeline: restore, build, test, publish, deploy.
> **Where you did it:** Azure DevOps at NAF in an Agile team; owned features through deployment at TNW. Whether you wrote the pipelines is not in your files: only say what you did.

> [!question]- Describe how you release a .NET app.
> `dotnet publish`, configuration per environment through settings and environment variables, deploy (IIS, Azure App Service or a container), smoke test, and a way back. See [[Linux Build and Deploy]] and [[IIS vs Kestrel]].
> **Where you did it:** TNW (owned delivery through deployment). Name only the targets you used.

## Debugging and behavioural

> [!question]- Tell me about a hard bug you debugged.
> Use a real one. Structure: symptom, how you narrowed it (logs, breakpoint, reproducing), root cause, fix, what you changed so it cannot return.
> **Where you did it:** Candidate stories: redundant queries at TNW (story 2) or the Cosmos DB query work at NAF. Fill in [[My Stories]] first.

> [!question]- How do you work with code reviews and juniors?
> Review for correctness, readability and tests; explain the why; ask questions before dictating.
> **Where you did it:** Code reviews and mentoring junior developers at NAF; code reviews at TNW (story 5).

Related: [[Genspark JD Analysis]] · [[Genspark Live Coding Practice]] · [[Genspark Gap-Closing Plan]] · [[My Stories]]
