---
title: Genspark Gap-Closing Plan
tags: [genspark, plan, mongodb, live-coding]
aliases: [Genspark prep plan, Krones prep plan, MongoDB gap plan]
---
# Genspark Gap-Closing Plan

> [!abstract] Definition (brief)
> Two things to close before a Genspark / Krones interview: **MongoDB** (named in the JD; not in your files) and **live coding without AI** (the JD says it is mandatory). You attempt first, then check. Nothing here is a claim about your experience.

## Gap 1: MongoDB

**Honest position until you have done it:** "I haven't used MongoDB in production. I have used Cosmos DB, another document database, to optimize queries on large financial data at NAF, and I know SQL Server well. I've started learning MongoDB and can already model a document, write queries and explain when I'd choose it over SQL."

Only say the last sentence after you have done the steps below.

| Step | What to do | Done when |
|---|---|---|
| 1 | Read [[MongoDB for SQL Server Developers]]. | You can say, in one minute, what a document, collection and index are against a row, table and index. |
| 2 | Install MongoDB Community (or run it in Docker, which you already know) and open `mongosh`. Insert 5 orders, query them with a filter, a projection and a sort. | You typed the commands yourself. |
| 3 | Build a tiny ASP.NET Core Web API with the official `MongoDB.Driver` package: `GET`, `POST` and `DELETE` for one collection. | It runs and you can explain each line. |
| 4 | Answer the MongoDB questions in [[Genspark Interview Questions]] aloud. | You can do each in about a minute. |

If you finish step 3, the CV can name it and you can add a story to [[My Stories]] in your own words. Until then the CV stays silent on MongoDB.

## Gap 2: live coding without AI

Rules for practice, so the round feels familiar:

1. **No AI, no autocomplete help beyond the basics.** Plain editor or Rider with AI features off. Docs allowed only in the last step, to check.
2. **Set a timer** of 30 to 40 minutes per problem. Talk out loud while you type: the JD says you must "write, explain and debug".
3. **Attempt first, then open the answer.** Every problem in [[Genspark Live Coding Practice]] is posed first with its answer collapsed.
4. **Run it.** Code that compiles and prints the right output beats code that looks neat.
5. **Re-do what you missed** the next day, from a blank file.

Suggested order (one sitting each): C# and OOP, then LINQ and collections, then SQL, then the Web API build, then the debugging exercises, then MongoDB.

## Revise from the book

- [[SOLID]] and [[Design Patterns]] for the OOP questions.
- [[Dependency Injection]] and [[Middleware Filters Cross-cutting]] for the Web API questions.
- [[LINQ]] and [[Async TPL PLINQ]] for collections and async.
- [[ORM and EF Core]] for the SQL and data access questions.
- [[Quick Hits]] for the short fundamentals.

Back to [[Genspark JD Analysis]].
