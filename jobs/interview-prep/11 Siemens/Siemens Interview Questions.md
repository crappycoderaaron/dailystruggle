---
title: Siemens Interview Questions
tags: [siemens, interview, dotnet, csharp, sql, debugging]
aliases: [Siemens questions, Siveillance interview questions, C# debugging interview]
---
# Siemens Interview Questions

> [!abstract] Definition (brief)
> Likely questions for the C# / .NET developer role, grouped by topic, each with a short model answer. Every answer ends with **where you did it**, taken only from [[My Stories]] and your CV. Where your files hold nothing, it says so. No interview reviews were read, so the questions come from the listing. Try each aloud first.

## About you

> [!question]- Walk me through your four years in C# and .NET.
> Two jobs. At New American Funding, C# on .NET Framework and .NET 8 with Angular and React, Azure DevOps, Cosmos DB, microservices-based architecture. At TNW, a wallet platform on .NET 6 Razor Pages and SQL Server stored procedures, plus a .NET 10 timer-scheduled notifier. Features owned end to end.
> **Where you did it:** NAF 08/2022 to 09/2025; TNW 11/2025 to 08/2026.

> [!question]- You come from fintech. How would you handle moving to security software?
> Say what carries over: secure money-movement flows, careful defect fixing, working with QA. Be honest that you would learn the product first and ask for a code walkthrough.
> **Where you did it:** TNW secure deposit and withdrawal workflows. Your files hold no security product work.

> [!question]- How do you use AI tools in development?
> To speed up first drafts, explain unfamiliar code and help narrow a bug, then verify the result by reading and running it. Name the limits: you own the code you commit.
> **Where you did it:** AI tools for development and debugging at TNW; Claude Code and MCP in Dailystruggle.

## C# and OOP

> [!question]- Explain the four OOP principles with a C# example.
> Encapsulation (private state, public methods), inheritance (reuse a base class), polymorphism (virtual or interface methods called through the base type), abstraction (interfaces and abstract classes that hide detail).
> **Where you did it:** Not described in your files; use a feature you built. See [[SOLID]], [[Design Patterns]].

> [!question]- Abstract class or interface?
> An interface is a contract with no state; a class can implement many. An abstract class shares state and partial code in one inheritance line. Prefer interfaces for dependencies so they can be mocked in tests.
> **Where you did it:** Not named in your files. See [[Dependency Injection]].

> [!question]- What is the difference between .NET Framework and .NET Core?
> Framework is Windows-only and ships with the OS; modern .NET is cross-platform, faster to release and side by side. Many older products stay on Framework, so you need both.
> **Where you did it:** C# on .NET Framework and .NET 8 at NAF; .NET 6 and .NET 10 at TNW. See [[Framework vs Core]].

> [!question]- How do async and await work, and when do you use them?
> They free the thread while waiting on I/O such as database or HTTP calls; the method resumes when the work completes. Use async for I/O, parallelism for CPU work. Avoid `.Result` and `.Wait()` which can deadlock.
> **Where you did it:** The .NET 10 notifier at TNW (story 4 in My Stories is still to fill). See [[Async TPL PLINQ]].

## SQL Server

> [!question]- A query is slow. How do you investigate?
> Look at the execution plan, check for missing indexes, scans, and key lookups, and check how many rows are returned. Change one thing at a time and measure.
> **Where you did it:** Optimized SQL queries and stored procedures and removed redundant table queries at TNW. No numbers in your files, so give none. See [[ORM and EF Core]].

> [!question]- Stored procedure or inline query?
> Stored procedures keep logic near the data, allow permission control and plan reuse; inline parameterized queries are easier to version with the code. Always parameterize against SQL injection.
> **Where you did it:** Stored procedures at TNW.

> [!question]- Inner join against left join; and what is an index?
> Inner join keeps matching rows only; left join keeps all left rows with nulls where no match. An index is a sorted structure that speeds reads and costs writes and space.
> **Where you did it:** SQL queries at TNW; details are not in your files.

## Debugging and quality

> [!question]- Describe how you debug a defect you cannot reproduce.
> Gather the exact steps, version and data from the reporter, add logging, compare environments, then reproduce locally under the debugger and fix with a test that fails first.
> **Where you did it:** Bug fixes at NAF; no specific story in your files. Fill in one real case before the interview.

> [!question]- What is a core dump and how would you analyse one?
> A snapshot of a process's memory at a crash or hang. In Visual Studio you open the `.dmp` file and load symbols, then look at the call stack, threads and exceptions. For managed code that shows the exception and the stack of each thread.
> **Where you did it:** Not in your files: a gap. Say so and point to the plan in [[Siemens Gap-Closing Plan]].

> [!question]- How do you unit test C# code?
> Test one behaviour at a time with arrange, act, assert; mock the dependencies behind interfaces; name tests by behaviour; run them before delivery.
> **Where you did it:** Not in your files: unit testing is a gap by name. Do not claim a framework.

> [!question]- What is XML and how do you read it in C#?
> A text format of nested elements and attributes. In C# use `XDocument` with LINQ to XML, or `XmlSerializer` to map to classes.
> **Where you did it:** Not in your files: a gap.

## Teamwork

> [!question]- How have you worked with QA and product in an Agile team?
> Clarify the requirement early, agree what done means, hand QA a testable build, fix defects fast, and say early when a risk appears.
> **Where you did it:** Collaborated with product, QA and UX at NAF in Agile with Azure DevOps; SME and point of contact at TNW. Story 6 in [[My Stories]] is still to fill.

> [!question]- Tell me about a time you mentored or reviewed code.
> Use one real case. Say what you saw, what you said, and what changed.
> **Where you did it:** Code reviews at TNW and NAF, juniors mentored at NAF. Story 5 is unfilled; do not invent a case.

## Questions to ask them

- Which Siveillance product, and which .NET version?
- How does the team test and debug: unit tests, dumps, field defects?
- How are global Agile teams split across time zones?

Next: [[Siemens JD Analysis]] · [[Siemens Gap-Closing Plan]] · [[Home]]
