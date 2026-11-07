---
title: Siemens Interview Questions
tags: [siemens, interview, application]
aliases: [Siemens interview prep, Siemens likely questions]
---
# Interview Questions for the Siemens C#/.NET Role

> [!abstract] Definition (brief)
> Likely questions for a C#/.NET and SQL Server developer role on Siemens' Siveillance security software, with short model answers. Each answer ends with **Where I did it**, taken only from `master.md` and [[My Stories]]. Where my files have nothing, the line says so; do not invent an example.

## C# and object-oriented design

> [!question]- 1. What are the four pillars of OOP, and how do they show up in your C# code?
> Encapsulation (hide state behind members), abstraction (interfaces and abstract classes), inheritance (reuse, but prefer composition) and polymorphism (one interface, many implementations, resolved at runtime). In C#, interfaces plus dependency injection give you most of the benefit and make code testable.
> **Where I did it:** daily C# work at TNW and NAF. Pick one real class or service you wrote and be ready to describe it. Nothing more specific is in my files yet.
> **Links:** [[SOLID]] · [[Design Patterns]] · [[Dependency Injection]]

> [!question]- 2. Explain SOLID with one example you have used.
> Single responsibility, open/closed, Liskov substitution, interface segregation, dependency inversion. Example shape: a service depends on an interface, not a concrete class, so you can swap an implementation or fake it in a test.
> **Where I did it:** the .NET 10 notification service (timer-scheduled, Email and Telegram) is a natural example of separate responsibilities per channel. Describe only the structure you really built.
> **Links:** [[SOLID]] · [[Dependency Injection]]

> [!question]- 3. Interface vs abstract class? Struct vs class? Value vs reference types?
> Interface: a contract with no state, a class can implement many. Abstract class: shared base behaviour and state, single inheritance. Struct: value type, copied on assignment, good for small immutable data; class: reference type on the heap. Boxing happens when a value type is treated as `object`.
> **Where I did it:** general C# knowledge; no specific story in my files.
> **Links:** [[Quick Hits]]

> [!question]- 4. async/await: what does it do, and what goes wrong with it?
> It frees the thread while waiting on I/O and resumes afterwards; it does not make CPU work faster. Common traps: blocking on `.Result` or `.Wait()` (deadlocks in sync-context apps), `async void`, forgetting to await, not passing a cancellation token.
> **Where I did it:** API and database calls in .NET work at TNW and NAF; the timer-scheduled service at NetWallet.
> **Links:** [[Async TPL PLINQ]]

> [!question]- 5. LINQ: deferred execution, and `IEnumerable` vs `IQueryable`?
> A LINQ query runs when you enumerate it (`ToList`, `foreach`), not when you write it. `IQueryable` builds an expression tree translated to SQL; `IEnumerable` runs in memory, so calling `AsEnumerable` or `ToList` too early pulls too many rows.
> **Where I did it:** query optimization at TNW (SQL) and NAF (Cosmos DB). Say which queries you rewrote.
> **Links:** [[LINQ]] · [[ORM and EF Core]]

## .NET versions and platform

> [!question]- 6. .NET Framework vs modern .NET: what did you use and what changes?
> Framework is Windows-only and in maintenance; modern .NET is cross-platform with built-in DI, middleware and Kestrel. `System.Web` is gone, configuration and hosting differ.
> **Where I did it:** .NET Framework and .NET 8 at NAF; .NET 6 Razor Pages at TNW; .NET 8 and a .NET 10 service at NetWallet. I did not personally perform a Framework migration (see the Do not claim list in [[My Stories]]); the Razor Pages migration notes are study material only.
> **Links:** [[Framework vs Core]] · [[DLL and Assemblies]]

> [!question]- 7. Explain dependency injection and the service lifetimes.
> The container supplies dependencies. Transient: new each time. Scoped: one per request or scope. Singleton: one for the app. Trap: a singleton holding a scoped service.
> **Where I did it:** built-in DI in the .NET 6 and later work at TNW and NetWallet.
> **Links:** [[Dependency Injection]]

## SQL Server

> [!question]- 8. A query is slow. How do you find out why?
> Measure first: actual execution plan, look for table or index scans, key lookups, missing indexes and bad row estimates; check `SET STATISTICS IO`. Then change one thing at a time: add or fix an index, select fewer columns, remove row-by-row loops, avoid functions on indexed columns in `WHERE`, update statistics. Re-measure.
> **Where I did it:** optimized SQL queries and stored procedures at TNW, and removed redundant API calls and table queries. Do not quote numbers; none are in my files.
> **Links:** [[ORM and EF Core]]

> [!question]- 9. Stored procedure vs inline query vs ORM? Clustered vs non-clustered index? Transactions and isolation levels?
> Stored procedures keep logic and permissions in the database and reuse plans; ORMs speed up development but can generate heavy queries. A clustered index defines the physical order (one per table); non-clustered indexes are separate lookups. Transactions give atomicity; higher isolation levels reduce anomalies but add locking, and `READ COMMITTED SNAPSHOT` reduces blocking.
> **Where I did it:** SQL Server stored procedures behind the wallet's deposit and withdrawal workflows at TNW. Be ready to say how you kept money movements consistent; that STAR story in [[My Stories]] is still empty.
> **Links:** [[ORM and EF Core]]

## Testing, quality and CI/CD

> [!question]- 10. How do you unit test C# code? What makes code hard to test?
> Arrange, act, assert with xUnit, NUnit or MSTest; fake dependencies with Moq or NSubstitute; one behaviour per test; fast and independent. Hard to test: static state, `new` inside methods, hidden dependencies, time and file access without an abstraction. Dependency injection fixes most of that.
> **Where I did it:** **not in my files.** Before the interview, decide honestly whether you have written unit tests. If yes, add the facts to `My Stories.md` yourself. If not, say so and describe how you would start (see the Gap-Closing Plan).
> **Links:** [[Dependency Injection]] · [[SOLID]]

> [!question]- 11. What does a CI/CD pipeline do for a team like this?
> Builds on every commit, runs the tests, produces versioned artifacts and deploys through stages with checks. For a product with releases it protects quality: a broken build or failing test is caught before merge.
> **Where I did it:** Azure DevOps and Agile delivery at NAF. Whether I authored pipelines is not in my files; say what you did and nothing more.
> **Links:** [[Linux Build and Deploy]]

> [!question]- 12. What makes code maintainable, and how do you review someone else's?
> Clear names, small methods, tests, no duplicated logic, documented decisions. In review: correctness first, then edge cases, readability, tests, and security; give reasons, not orders.
> **Where I did it:** code reviews at TNW and NAF; mentored junior developers at NAF. The mentoring story is a blank scaffold in [[My Stories]].

## Debugging and the good-to-haves

> [!question]- 13. Walk me through how you debug a bug you cannot reproduce on your machine.
> Get the exact inputs, version and environment; read logs; add targeted logging; reproduce with the same data; bisect recent changes; for crashes, capture a dump. Fix the cause, add a test so it stays fixed.
> **Where I did it:** bug fixes at NAF; AI-assisted debugging at TNW; finding redundant API calls and table queries. Be ready with one concrete bug.

> [!question]- 14. Have you done core dump analysis, or used C++ or XML?
> Honest answer: not professionally. Say what you do know: a dump is a snapshot of process memory; in Visual Studio you open the `.dmp`, load symbols, and look at the call stacks, exception and threads. I have worked with C# and SQL; I am comfortable picking up C++ interop and XML when the job needs it.
> **Where I did it:** none of the three is in my files. Use the phrase "I haven't used X in production, but I've done Y" only with a true Y.
> **Links:** see Gap-Closing Plan

> [!question]- 15. How do you use AI-assisted development tools?
> As an accelerator, not a replacement: generate boilerplate and tests, explain unfamiliar code, help debug; I read and verify every change, and keep secrets and customer data out of prompts. For a security product that last point matters.
> **Where I did it:** AI tools for development and debugging at TNW; Claude Code; Dailystruggle, TwentyOne and Docky were built AI-assisted.

## Working style

> [!question]- 16. Tell me about a time you owned a feature end to end.
> Frame it as STAR: requirement, your decisions, release, result. No invented numbers.
> **Where I did it:** the wallet deposit and withdrawal workflows at TNW, where I was SME and point of contact for product stakeholders. The STAR scaffold in [[My Stories]] is empty; fill it first.

> [!question]- 17. How do you work with global, Agile teams?
> Written updates that stand on their own, clear handoffs across time zones, early flags on risk, small increments reviewed often.
> **Where I did it:** Agile with product, QA and UX at NAF. Whether I worked with teams outside India is not in my files; say only what is true.

> [!question]- 18. Why Siemens, and why this role?
> Security software has to be correct and dependable; I like quality-focused C#/.NET and SQL Server work, and my fintech experience is also about correctness under risk. Mention the Siveillance products only at the level you read about them.
> **Where I did it:** reliability work on money movement at TNW and large-scale financial data at NAF.

## Questions to ask them
- Which Siveillance product and team, and how large is the Chennai team?
- How is the work split between new features and maintenance?
- What does the test and CI pipeline look like today?
- How is the hybrid week arranged, and how do the global teams overlap in hours?
- What does success look like in the first six months?

Related: [[My Stories]] · [[Home]]
