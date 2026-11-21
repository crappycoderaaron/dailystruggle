---
title: Siemens Gap-Closing Plan
tags: [siemens, plan, unit-testing, xml, debugging]
aliases: [Siemens prep plan, core dump plan, C# unit testing plan]
---
# Siemens Gap-Closing Plan

> [!abstract] Definition (brief)
> Four things from the listing that your files do not show: **C# unit testing**, **XML**, **debugging with Visual Studio and dumps**, and **C++ awareness**. You attempt first, then check. Nothing here is a claim about your experience.

## Gap 1: C# unit testing

**Honest position until you have done it:** "I haven't written C# unit tests in production. I know the approach and I'm practising it."

| Step | What to do | Done when |
|---|---|---|
| 1 | Create an xUnit test project beside a small C# class library. | `dotnet test` runs. |
| 2 | Test a method with arrange, act, assert, including one failing case. | The test fails first, then passes. |
| 3 | Put a dependency behind an interface and replace it with a hand-written fake. | You can say why. |

Only after step 3 can the CV mention unit testing, and only if you confirm.

## Gap 2: XML

**Honest position:** "I haven't worked with XML in production. I can read and write it in C#."

| Step | What to do | Done when |
|---|---|---|
| 1 | Load a small XML file with `XDocument` and query it with LINQ to XML. | You printed three values. |
| 2 | Serialize a class to XML and back with `XmlSerializer`. | Round trip matches. |

## Gap 3: Debugging with Visual Studio and dumps

**Honest position:** "I haven't analysed core dumps. I debug with breakpoints and logs and I'm learning dump analysis."

| Step | What to do | Done when |
|---|---|---|
| 1 | Install Visual Studio Community on a machine that can run it. Open a small project and use breakpoints, watch windows and conditional breakpoints. | You can explain each. |
| 2 | Write a console app that throws an unhandled exception, capture a dump, and open it in Visual Studio. | You see the call stack. |
| 3 | Read the Microsoft Learn page on dump files in Visual Studio. | You can say it in 30 seconds. |

## Gap 4: C++ awareness

**Honest position:** "I haven't worked in C++. I can read simple code, and I would learn what the team needs." Ask the recruiter how much native code the role touches before spending any time here.

## Saying the gaps honestly

- Lead with the required skills that match: C#, .NET Framework and Core, SQL Server, Agile with QA.
- Use "I haven't used X in production, but I've done Y, which is the same idea."
- Do not claim Visual Studio, unit testing, XML or C++ until the steps above are done and you confirm.

Next: [[Siemens JD Analysis]] · [[Siemens Interview Questions]] · [[Home]]
