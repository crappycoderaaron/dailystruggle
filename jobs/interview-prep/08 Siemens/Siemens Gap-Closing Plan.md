---
title: Siemens Gap-Closing Plan
tags: [siemens, plan, testing, debugging]
aliases: [Siemens gaps, Siemens learning plan]
---
# Gap-Closing Plan: Siemens C#/.NET Role

> [!abstract] Definition (brief)
> The real gaps against this posting, what to learn first, and how to talk about each one honestly. Unit testing and CI/CD are the ones the posting treats as part of the job; C++, XML, core dumps and certifications are listed as good-to-haves.

## What to learn first

### 1. Unit testing in C# (do this first)
The responsibilities say unit testing, automated testing and CI/CD. My files show no testing work.
- Check first: have you written tests at TNW or NAF? If yes, write the facts in `My Stories.md` yourself and this gap shrinks to nothing.
- If no: add xUnit tests to a small .NET project you already have (the notification service is a natural fit), using Moq or NSubstitute for fakes. Cover one service class with a few tests, including a failure path.
- Run the tests from the command line with `dotnet test`, then run them in an Azure DevOps or GitHub Actions pipeline so you can say what a test stage does.
- Honest line: "I haven't had testing as a formal part of my past roles, so I've started adding xUnit tests to my own project to build the habit." Use it only if it becomes true.

### 2. Visual Studio debugging
Profile says JetBrains Rider. The posting names Visual Studio or VS Code.
- Install Visual Studio Community or VS Code with the C# Dev Kit and debug the same small project: breakpoints, conditional breakpoints, watch, call stack, exception settings.
- Honest line: "My daily editor is Rider; the debugging concepts are the same and I can work in Visual Studio."

### 3. Core dump analysis (good to have)
- Learn the idea: a dump is a snapshot of a crashed or hung process. In Visual Studio you open the `.dmp`, load symbols, and read the call stack and exception.
- Practice: make a small console app that throws, capture a dump (Task Manager, `dotnet-dump`), and open it in Visual Studio. One evening is enough to speak about it honestly.
- Honest line: "I haven't analyzed production dumps, but I know the workflow and have opened one in a practice project." Use it only after doing the practice.

### 4. XML (good to have)
- Revise `System.Xml.Linq` (`XDocument`), XPath, XSD validation and XML serialization in C#.
- Honest line: "I haven't built XML-heavy features; I'd read and write it with `XDocument` and validate against a schema."

### 5. C++/VC++ (good to have)
- Do not try to learn this before the interview. Be ready to say you have not used it and are willing to pick up the parts the role needs. Ask the recruiter how much C++ the day-to-day work involves.

### 6. .NET certification (good to have)
- Optional. A relevant Microsoft Learn path (for example Azure Developer fundamentals) could be started, but do not claim a certification you do not hold.

## How to talk about the gaps
- Lead with the core: C#, .NET, SQL Server, debugging, ownership. The gaps are small next to it.
- Name the gap in one sentence, then the nearest real thing you have done.
- Never claim a skill from the Do not claim list in [[My Stories]], and never claim tests, pipelines or certifications you have not done.

Related: [[My Stories]] · [[Home]]
