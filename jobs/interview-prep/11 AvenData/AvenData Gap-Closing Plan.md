---
title: AvenData Gap-Closing Plan
tags: [avendata, plan, ai, dotnet]
aliases: [AvenData gaps, AvenData learning plan]
---
# Gap-Closing Plan: AvenData AI Full Stack Role

> [!abstract] Definition (brief)
> The one real gap against the alert title: AI work inside a .NET and Angular product. The core stack matches. The full description may add more gaps; revisit after reading it.

## What to learn first

### 1. Calling an LLM from .NET (first, the title names AI)
- Check first: what does the AI part mean? Ask the recruiter before studying.
- If it is LLM features in a .NET app: read the Microsoft Learn overview for the one named (for example Azure OpenAI or Semantic Kernel), and build a small ASP.NET Core endpoint that calls a model (a local Ollama model is enough) and streams the answer to an Angular page.
- Honest line: "My AI work so far is a Python RAG assistant and Claude Code workflows. I haven't used a .NET LLM SDK in production; the flow is the same: server-side call, retrieval, streaming to the UI."

### 2. REST API design by name
- Check first: did you build REST endpoints at TNW or NAF? If yes, write the facts into `My Stories.md` yourself.
- Honest line: "I worked on the API calls and SQL behind them; here is the API I built to practise the design points."

### 3. Angular details
- Be ready to say which Angular version and RxJS patterns you used at NAF; review [[RxJS]] and [[Angular 18 to 19]].

Related: [[AvenData JD Analysis]] · [[My Stories]] · [[Home]]
