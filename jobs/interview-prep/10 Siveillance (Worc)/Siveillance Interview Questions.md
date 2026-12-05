---
title: Siveillance Interview Questions
tags: [siveillance, siemens, interview, csharp, dotnet, sql]
aliases: [Siveillance questions, Worc interview questions, Siveillance likely questions]
---
# Siveillance Interview Questions

> [!abstract] Definition (brief)
> Likely questions for the Worc Consultancy Software Developer role (Siveillance security portfolio), grouped by topic, each with a short model answer. Every answer ends with **where you did it**, taken only from [[My Stories]] and your CV. Where the files hold nothing, the ending says so. What the role asks for is in [[Siveillance JD Analysis]].

## About you and this role

> [!question]- Walk me through your background.
> Four years of C# and .NET in fintech: a mortgage lender (NAF) then a wallet platform startup (TNW). Backend in C# with SQL Server and Azure DevOps, plus Angular and React on the front end. I own features from requirements to release, and I use AI tools to move faster.
> **Where you did it:** NAF 08/2022 to 09/2025 and TNW 11/2025 to 08/2026 (CV).

> [!question]- Why a security software product?
> Security software has to be correct and dependable, because people rely on it when something goes wrong. I like work where quality matters more than speed. Add one thing you learned about the Siveillance products after the recruiter names the team.
> **Where you did it:** Wallet deposit and withdrawal workflows at TNW, where correctness mattered (story 1 in [[My Stories]], once told).

> [!question]- This team is global. How do you work with people in other countries?
> Clear written updates, small pull requests, agreed overlap hours, and asking early when a requirement is unclear.
> **Where you did it:** Not stated in your files for international teams. You worked with product, QA and UX at NAF; say that, and do not claim more.

## C# and OOP

> [!question]- Explain SOLID with one example from your code.
> Single responsibility: one class one reason to change. Open/closed: extend by adding types, not editing old ones. Liskov: a subtype works wherever its base does. Interface segregation: small interfaces. Dependency inversion: depend on abstractions, injected. Give one concrete case, such as a notification sender behind an interface.
> **Where you did it:** The .NET 10 notification service with Email and Telegram channels (story 4 in [[My Stories]]). See [[SOLID]] and [[Dependency Injection]].

> [!question]- When would you choose an abstract class over an interface?
> An interface is a contract with no state; use it for capabilities and for testing with fakes. An abstract class shares code and state among closely related types. Prefer interfaces and composition by default.
> **Where you did it:** Not stated in your files; answer from your C# work at NAF. See [[Design Patterns]].

> [!question]- How do async and await work, and what goes wrong with them?
> `await` frees the thread while I/O completes and resumes after. Problems: blocking on `.Result` or `.Wait()` can deadlock or starve threads, `async void` loses exceptions, and forgetting to pass a cancellation token.
> **Where you did it:** C# services at NAF and TNW. See [[Async TPL PLINQ]].

> [!question]- What changed between .NET Framework and modern .NET?
> Modern .NET is cross-platform, faster, modular, has built-in dependency injection and hosting, and is released yearly. .NET Framework is Windows-only and in maintenance. A security product may still have Framework code, so migration steps matter.
> **Where you did it:** C# on .NET Framework and .NET 8 at NAF. See [[Framework vs Core]] and [[DLL and Assemblies]]. Do not claim a migration you did not perform.

## SQL Server

> [!question]- A query that was fine has become slow. What do you do?
> Reproduce it, read the execution plan, look for scans where a seek should be, missing indexes, functions around indexed columns and too many rows fetched. Fix, then measure. Then check whether it is called more than it needs to be.
> **Where you did it:** Optimized SQL queries and stored procedures and removed redundant table queries at TNW (story 2 in [[My Stories]]). See [[ORM and EF Core]].

> [!question]- Stored procedure or ORM query?
> Stored procedures for set-based, performance-critical work and shared database logic; an ORM for ordinary CRUD and faster development. Mixed use is common. Whichever you choose, parameterize every query.
> **Where you did it:** Stored procedures at TNW; EF Core idea in [[ORM and EF Core]].

> [!question]- What is XML, and how would you read it in C#?
> A tagged text format for structured data. In C#, `XDocument` with LINQ to XML for reading and querying, or `XmlSerializer` for mapping to classes. SQL Server has an `xml` type and XQuery.
> **Where you did it:** Not in your files. Say so: "I have not used XML heavily; I know JSON and LINQ, and LINQ to XML follows the same query style." See [[LINQ]].

## Testing, quality and debugging

> [!question]- How do you make sure code works before you hand it over?
> Run it against the acceptance cases, write unit tests for logic, test the edges and errors, review the diff, and run the pipeline. For database changes, test the script on a copy first.
> **Where you did it:** Code reviews at both companies and QA collaboration (CV). Automated tests are not in your files; confirm before claiming any framework.

> [!question]- Tell me about a bug you debugged.
> Pick the redundant API calls and table queries at TNW: how you noticed it, how you traced the duplicates, what you changed, and what improved. No invented numbers.
> **Where you did it:** Story 2 in [[My Stories]]; it is still a `[!todo]`, so fill it in with your own words first.

> [!question]- What is a core dump and how would you look at one?
> A snapshot of a process's memory taken at a crash. In Visual Studio you open the dump file, load symbols, and look at the call stacks, threads and exception. WinDbg is the deeper tool.
> **Where you did it:** Not in your files. Say: "I have not analysed dumps; I debug with logs, breakpoints and reproducing the problem, and I would learn dump analysis."

## DevOps and teamwork

> [!question]- What does a CI/CD pipeline do for a team?
> On every change it builds, runs tests, and produces a deployable package; later stages deploy it with approvals. It catches breaks early and makes releases repeatable.
> **Where you did it:** Azure DevOps at NAF in an Agile environment. Whether you wrote pipelines is not in your files; say what you did.

> [!question]- How do you use AI tools in development, and where do you not trust them?
> For drafting, explaining code, and debugging ideas; I read and test everything. I do not trust them for secrets, security-sensitive logic or anything I cannot verify. The posting lists this as desirable, so give a real example.
> **Where you did it:** Claude Code daily; AI tools at TNW; Dailystruggle, TwentyOne (CV).

> [!question]- Tell me about a time you helped a junior developer.
> One concrete case: what blocked them, what you showed or changed, and what they did next.
> **Where you did it:** Mentored junior developers and did code reviews at NAF; story 5 in [[My Stories]] is still a `[!todo]`.

## Questions to ask them
- Which product and which release cycle? Is the team on .NET Framework, modern .NET, or both?
- How is quality handled: what automated testing and pipeline stages exist?
- How is the work split with the international teams?

Related: [[Siveillance JD Analysis]] · [[Siveillance Gap-Closing Plan]] · [[My Stories]] · [[Home]]
