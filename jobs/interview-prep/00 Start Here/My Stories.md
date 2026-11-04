---
title: My Stories
tags: [interview, stories, personal]
aliases: [STAR stories, my experience, talking points]
---
# My Stories (your real experience, ready to speak)

> [!abstract] Definition (brief)
> The facts you can truthfully say about your work, the things you must **not** claim, and fill-in **STAR** scaffolds (Situation, Task, Action, Result) so every technical answer in this book can end with "and here's where I did that".

## Facts you can say (from your resume and your answers)

| Where | What |
|---|---|
| **TNW Optimal Innovation** (11/2025 – 08/2026) | Wallet management platform (fintech startup). **.NET 6 Razor Pages** (C#), Laravel and **SQL Server** (stored procedures). Secure deposit and withdrawal workflows. A **.NET 10** timer-scheduled notification service (Email and Telegram audit alerts). Owned features end to end as SME and point of contact for product stakeholders. Optimized SQL and removed redundant API calls and table queries. Code reviews. Tracked work in a Google-based board. |
| **NetWallet** | Your product at TNW (the wallet management platform): **.NET 8** (Core) work plus the **.NET 10** Email/Telegram audit notifier |
| **New American Funding** (08/2022 – 09/2025) | Direct mortgage lender. Associate Developer, then Developer. **C# on .NET Framework and .NET 8**, **Angular** and **React JS** with TypeScript, **Azure Cloud Services**, **Azure DevOps / Azure Boards**, **Cosmos DB** on Azure. Microservices-based architecture contributions. Frontend performance through advanced state and store management. Optimized Cosmos DB queries on large financial data. Code reviews, mentored junior developers, worked with product, QA and UX. |
| **Projects** | TwentyOne (offline RAG assistant: Python, FastAPI, ChromaDB, Docker), Docky (Windows hardware dashboard: Flask-SocketIO, pywebview), Dailystruggle (Git-backed Claude notebook). |

## Do not claim (not on your resume or answers)
- Vue.js, PostgreSQL, Jira, Slack, Less.
- Ping Identity / PingID or SSO hands-on, unless you actually did it ([[PingID]]).
- Azure Service Bus, Key Vault, Functions, Serilog, Application Insights, NgRx: these appeared as sample answers in your old prep document, but aren't on your resume. Only mention them if you truly used them.
- A framework migration you didn't personally perform ([[Migration Interview Script]]).

## STAR scaffolds: fill these in

### 1. Wallet deposit and withdrawal workflows
> [!todo] Fill in
> - **S**: What was the business need and the risk (money movement, partner sites)?
> - **T**: What were you responsible for (SME, point of contact)?
> - **A**: Design choices: validation, transactions, double-submit protection, error handling, security. Which .NET 6 Razor Pages pieces did you build?
> - **R**: Outcome: reliability, stakeholder feedback, no incidents, faster delivery.

### 2. Removing redundant API calls and table queries
> [!todo] Fill in
> - **S**: Where was it slow or noisy (page, report, service)?
> - **T**: What were you asked to improve?
> - **A**: How you found the duplicates (logs, profiler, network tab, RU charge), what you changed (one query, caching, fewer calls).
> - **R**: What improved, even if you only have "noticeably faster" and fewer DB calls. Don't invent numbers.

### 3. Frontend state and store management at NAF
> [!todo] Fill in
> - **S**: What was slow or hard to maintain?
> - **A**: Exactly what you used (name the store/library or pattern) and what you changed.
> - **R**: Fewer re-renders, less duplicate fetching, simpler components.
> See [[State Management]], [[Angular Performance]].

### 4. The .NET 10 notification service
> [!todo] Fill in
> - **S**: What had to be notified, to whom, how often?
> - **A**: Timer scheduling, Email and Telegram integration, retry and duplicate prevention, configuration and secrets, logging.
> - **R**: What it gave the business (faster audits, less manual checking).
> See [[Async TPL PLINQ]], [[Dependency Injection]].

### 5. Mentoring and code reviews
> [!todo] Fill in
> - One time you helped a junior unblock, or a review caught a real bug. What did you say or change? What did they do differently afterwards?

### 6. Working with product, QA and UX
> [!todo] Fill in
> - A time requirements were unclear or changed: how you clarified, what you delivered, how you communicated risk.

## Phrase bank
- "I owned it end to end: requirements, build, release."
- "I measured first, then changed one thing at a time."
- "I haven't used X in production, but I've done Y, which is the same idea."
- "Here's the trade-off I made and why."
- "Looking back, I'd do ___ differently."

Related: [[Interview Questions]] · [[Change Log]] · [[Home]]
