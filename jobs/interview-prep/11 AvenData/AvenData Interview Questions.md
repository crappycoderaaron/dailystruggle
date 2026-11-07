---
title: AvenData Interview Questions
tags: [avendata, interview, application]
aliases: [AvenData interview prep, AvenData likely questions]
---
# Interview Questions for the AvenData AI Full Stack Role

> [!abstract] Definition (brief)
> Likely questions for a .NET + Angular + AI full-stack role, with short model answers. Each answer ends with **Where I did it**, taken only from `master.md` and [[My Stories]]. Where my files have nothing, the line says so.

## .NET

> [!question]- 1. Walk me through your .NET experience.
> Lead with the stack and ownership: .NET Framework, .NET 6 Razor, .NET 8 and a .NET 10 service; SQL Server stored procedures; features owned end to end.
> **Where I did it:** wallet system at TNW; C# on .NET Framework and .NET 8 at NAF; the .NET 10 Email/Telegram notifier.
> **Links:** [[Framework vs Core]]

> [!question]- 2. Explain dependency injection and service lifetimes.
> The container supplies dependencies. Transient: new each time. Scoped: one per request. Singleton: one per app. Trap: a singleton holding a scoped service.
> **Where I did it:** built-in DI in the later .NET work at TNW.
> **Links:** [[Dependency Injection]] · [[SOLID]]

> [!question]- 3. Explain async/await.
> It frees the thread while waiting on I/O; it does not speed up CPU work. Traps: `.Result`, `async void`, missing await. This matters for any AI feature, since model calls are slow I/O.
> **Where I did it:** API and database calls at TNW and NAF; the timer-scheduled notifier. Describe one real call.
> **Links:** [[Async TPL PLINQ]]

> [!question]- 4. How would you design a backend API?
> Resources as nouns, correct verbs and status codes, validation, paging, versioning, consistent errors, authentication on every route.
> **Where I did it:** removed redundant API calls at TNW. Whether I built the endpoints myself is not in my files; confirm before claiming it.
> **Links:** [[Middleware Filters Cross-cutting]] · [[Clean Architecture]]

## Angular

> [!question]- 5. How did you improve front-end performance?
> Name the pattern, what was slow, what changed: fewer re-renders, less duplicate fetching, simpler components. Do not invent numbers.
> **Where I did it:** advanced state and store management at NAF (fill the details into My Stories scaffold 3 yourself).
> **Links:** [[State Management]] · [[Angular Performance]]

> [!question]- 6. How do you handle async data and streams in Angular?
> Observables with RxJS operators, cancelling stale requests with `switchMap`, unsubscribing or using the async pipe; signals for local state.
> **Where I did it:** Angular with TypeScript at NAF. Which RxJS patterns I used is not in my files; add them yourself.
> **Links:** [[RxJS]] · [[Angular 18 to 19]]

## AI

> [!question]- 7. What is RAG and how does it work?
> Split documents into chunks, embed them, store the vectors, then at question time embed the question, fetch the closest chunks and give them to the model as context so it answers from your data.
> **Where I did it:** TwentyOne, an offline RAG assistant: PDF ingestion into ChromaDB, local LLMs for chat and embeddings, a FastAPI service.

> [!question]- 8. How would you add an LLM feature to a .NET and Angular app?
> Keep the model call on the server behind an API (never the key in the browser), stream the response to the UI, add timeouts and error handling, and log prompts carefully. Say it as a design, not as something you shipped.
> **Where I did it:** not in my files for .NET. The closest is the FastAPI service in TwentyOne. Say "I haven't used a .NET LLM SDK in production, but I've built the same flow in Python".

> [!question]- 9. How do you use AI tools in your daily development?
> As a speed-up for development and debugging, with review of every change, and stored context so sessions start informed.
> **Where I did it:** AI tools at TNW; Claude Code and the Git-backed notebook in Dailystruggle.

> [!question]- 10. How do you deal with an LLM giving wrong or made-up answers?
> Ground answers in retrieved data, show sources, keep a human review step for important output, and test with known questions.
> **Where I did it:** retrieval over PDFs in TwentyOne. Evaluation work is not in my files.

## Data, teamwork

> [!question]- 11. How did you optimize database queries?
> Measure first, find duplicates, change one thing at a time.
> **Where I did it:** SQL Server stored procedures and redundant table queries at TNW; Cosmos DB queries on large financial data at NAF.
> **Links:** [[ORM and EF Core]]

> [!question]- 12. Tell me about owning a feature end to end, or mentoring.
> One concrete case: requirement, build, release; or what a junior was stuck on and what you changed.
> **Where I did it:** SME and point of contact at TNW; mentored junior developers and did code reviews at NAF. No specific story is saved yet (My Stories scaffolds 1 and 5).

Related: [[AvenData JD Analysis]] · [[AvenData Gap-Closing Plan]] · [[Home]]
