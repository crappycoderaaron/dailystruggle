---
title: Siveillance Gap-Closing Plan
tags: [siveillance, plan, gaps, testing, xml, csharp]
aliases: [Worc gap plan, Siveillance prep plan]
---
# Siveillance Gap-Closing Plan

> [!abstract] Definition (brief)
> The real gaps against this posting, what to learn first, and how to speak about each one honestly. The core stack (C#, .NET, ASP.NET, SQL Server) is a match, so most of the plan is short. Nothing here is a claim of experience.

## What to learn first

1. **Testing.** The posting asks for "test before delivery" and automated testing, and your files show none. Confirm first whether you wrote tests at NAF or TNW. If not, write xUnit tests for one small C# class (the notification sender is a good one) using a fake for the Email channel. Search Microsoft Learn for "Unit testing C# with xUnit".
2. **Visual Studio.** You use Rider. Install Visual Studio Community (or open the project in Visual Studio) and practise: breakpoints, watch windows, call stack. Posted as required, so be able to say "I debug the same way in Rider and Visual Studio".
3. **XML.** Ten minutes with LINQ to XML (`XDocument`) on a small file; read the SQL Server `xml` type in the docs. See [[LINQ]].
4. **Core dumps (desirable).** Know what it is and the basic Visual Studio flow (open dump, load symbols, read stacks). Search Microsoft Learn for "Debug a dump file in Visual Studio". Do not claim you have done it.
5. **C++ (desirable).** Only know what the role does with it. Ask the recruiter how much it matters before spending time.

## How to talk about each gap honestly

| Gap | What to say |
|---|---|
| Automated testing | If true: describe your tests. If not: "I tested through QA and code review; I am adding unit tests to my own projects now." |
| Visual Studio | "My daily IDE is Rider; the debugger and project model are the same ideas, and I can use Visual Studio." Only if you have really opened it. |
| XML | "I have not used it much; LINQ to XML follows the LINQ style I already use." |
| C++ / VC++ | "Not in my work. It is listed as desirable; I would learn what the team needs." |
| Core dump analysis | "I debug with logs and breakpoints; I would learn dump analysis." |
| .NET certification | "I do not hold one; I learn from production work and docs." |
| Degree is not CS/IT | "My degree is Electrical and Electronics; my four years are all in software." |

Related: [[Siveillance JD Analysis]] · [[Siveillance Interview Questions]] · [[My Stories]] · [[Home]]
