---
title: Chargebee Interview Questions
tags: [chargebee, interview, payments, backend]
aliases: [Chargebee questions, Chargebee likely questions, payments interview questions]
---
# Chargebee Interview Questions

> [!abstract] Definition (brief)
> The questions the two Chargebee postings point to, grouped by topic, each with a short model answer. Every answer ends with **where you did it**, taken only from [[My Stories]] and your CV. Where your files hold nothing, the ending says so and gives an honest way to speak about it. Try each aloud before opening it, or say "quiz me on Chargebee Interview Questions".

The reasoning behind each answer is told as a story in [[Payments Backend Stories]]. What the postings ask for is in [[Chargebee JD Analysis]].

## About you and this role

> [!question]- Your background is C# and .NET. Why a Python backend role?
> The posting itself says it cares most about backend fundamentals and welcomes a comparable language. What carries over is the work, not the syntax: APIs, SQL, background jobs, integrations and production debugging. And Python is not new to me: I built two services in it on my own time.
> **Where you did it:** TwentyOne, a FastAPI service running local models with a ChromaDB store, in Docker; Docky, a Flask-SocketIO dashboard. Four years of C# and .NET in production at New American Funding and TNW.

> [!question]- You have four years. This role asks for more. Why should we talk?
> The posting says "impact, not just tenure". Describe ownership rather than years: features taken from requirements to release, being the person stakeholders came to, and performance work on real financial data.
> **Where you did it:** SME and point of contact for product stakeholders at TNW; owned features end to end; mentored junior developers and delivered independently at NAF.

> [!question]- Why payments, and why Chargebee?
> Money systems have a property I like working with: correctness is not optional, and every edge case is a real customer's money. I have worked in fintech for four years and want to go deeper into how payments operate at scale. Add one specific thing you learned about Chargebee, for example dunning or its webhook model.
> **Where you did it:** Wallet deposit and withdrawal workflows at TNW; mortgage lending systems at NAF.

## APIs and integrations

> [!question]- A client times out on a charge request and retries. How do you stop a double charge?
> With an idempotency key. The client creates one key per intended operation and sends it on every attempt. The server inserts the key into a table with a unique constraint before doing any work: a successful insert means first time, so do the work and store the response; a conflict means retry, so return the stored response. Same key with a different body is rejected. The database constraint is the guard, not an application-level check.
> **Where you did it:** Not in your files as a key-based design. Story 1 in [[My Stories]] asks how you protected deposits and withdrawals from a double submit; once that is in your words, it is your example. Until then: "I have not built key-based idempotency in production; here is how I would, and here is how we guarded money movement in the wallet."

> [!question]- How do you build a webhook receiver you can trust?
> Verify the signature over the raw body with the shared secret and reject stale timestamps. Save the event and return a 2xx fast, then process it from a queue. Deduplicate on the event id with a unique constraint. Never rely on arrival order: use the event's timestamp or fetch current state. Poll the provider's event list now and then to catch what never arrived.
> **Where you did it:** Not in your files. Say so, then give the nearest thing: you integrated outside services (Email and Telegram) in the .NET 10 notification service.

> [!question]- Which failures do you retry, and how?
> Retry what could be temporary: timeouts, connection errors, 5xx and 429. Do not retry 4xx validation errors. Only retry operations that are safe to repeat. Use exponential backoff with a cap and jitter, limit the attempts, and retry in one layer only.
> **Where you did it:** Story 4 in [[My Stories]] asks what the notification service did when a send failed and how it avoided sending twice. That is the place this answer lands once you have told it.

> [!question]- How do you design an API error response a client can act on?
> A stable machine-readable code, a human message, the right HTTP status, and whether the call is safe to retry. Validation errors name the field. Never leak internals. Log the full detail on the server under a request id that is also returned to the client.
> **Where you did it:** Not stated in your files; speak from the APIs you worked with at NAF and TNW in your own words.

## Data

> [!question]- A query that was fine has become slow as the table grew. What do you do, in order?
> Reproduce it and read the execution plan. Look for a full scan where an index should be used, a missing or unusable index, a function wrapped around an indexed column, or too many rows fetched and filtered in the application. Fix the query or add the index, then measure again. Then check whether the same query is being called more often than it needs to be.
> **Where you did it:** Optimized SQL queries and stored procedures and removed redundant table queries at TNW; optimized Cosmos DB queries on large financial data at NAF. See [[ORM and EF Core]].

> [!question]- How do you keep a money transfer correct when two requests touch the same balance?
> Do the read and the write in one transaction, and make the conflict visible: a row lock, or optimistic concurrency with a version column that fails the second writer. Keep transactions short and never hold one open across a call to an outside service.
> **Where you did it:** Secure deposit and withdrawal workflows at TNW with SQL Server. The detail belongs in story 1.

> [!question]- Relational or non-relational: how do you choose?
> Relational when the data has relationships and needs transactions and ad hoc queries, which money usually does. A document store when the access pattern is known, the shape varies, and you need to scale reads and writes horizontally. In a document store the partition key decides both cost and speed.
> **Where you did it:** SQL Server at TNW; Cosmos DB at NAF. See [[Database Scaling]].

## Background jobs and queues

> [!question]- You run a scheduled job. How do you stop it overlapping itself or doing the work twice after a restart?
> One loop that waits for the previous run to finish, or a lock that only one instance can hold. Record what has been done, keyed by something unique, so a restart skips finished work. Honour cancellation so a shutdown stops cleanly.
> **Where you did it:** The .NET 10 timer-scheduled notification service at TNW (Email and Telegram audit alerts). See [[Async TPL PLINQ]].

> [!question]- Your queue is growing faster than it drains. What do you do?
> Look at queue depth and the age of the oldest message, and at what changed: more traffic, slower workers, or one bad message being retried. Options: add workers, move poison messages to a dead-letter queue, cap the queue and push back on producers, give urgent work priority, and isolate a noisy tenant.
> **Where you did it:** Not in your files. Speak from the concept, and from the scheduled service if it ever fell behind.

## Multi-tenant systems

> [!question]- How do you make sure one tenant never sees another tenant's data?
> Pick the isolation model on purpose: database per tenant, schema per tenant, or shared tables with a tenant id. In the shared model, take the tenant from the authenticated identity, never from the request, and enforce the filter in one place or in the database with row-level security. Add tests that try to cross the boundary.
> **Where you did it:** Not in your files. This is a named gap; say you have not run a multi-tenant system and then explain the design.

> [!question]- One tenant is slowing everyone down. What stops that?
> Per-tenant rate limits, per-tenant queues or a spillover queue for the excess, limits on batch sizes, and metrics labelled by tenant so you can see who it is.
> **Where you did it:** Not in your files.

## Production and observability

> [!question]- Tell me about one thing you debugged and solved.
> Tell one story in order: the symptom, how you narrowed it down, the cause, the fix, and how you checked it stayed fixed. This exact question is reported by a recent Chargebee candidate.
> **Where you did it:** Removing redundant API calls and table queries at TNW. This is story 2 in [[My Stories]].

> [!question]- Payments are failing for some customers. You are on call. Where do you start?
> What changed, and how wide is it: all tenants or one, all providers or one. Use metrics to find when it began, then follow one failing request by its id through the API, the queue, the worker and the provider call. Fix or mitigate first, then write up the cause.
> **Where you did it:** Point of contact at TNW; debugging across pages, APIs and SQL. Application Insights and Serilog are on your Do not claim list, so name only tools you used.

## Payments domain

> [!question]- What is the difference between authorization, capture and settlement?
> Authorization is the issuer approving and holding the amount. Capture is the merchant confirming it wants the money. Settlement is the money actually moving, later and in batches.
> **Where you did it:** Not in your files as card processing. Your wallet work is money movement inside a platform; say which parts you built.

> [!question]- What is reconciliation and why does a payments team need it?
> Comparing your own records with the provider's or bank's report to find differences: a payment they have and you do not, one you have and they do not, or amounts that differ. It catches what retries, keys and webhooks missed.
> **Where you did it:** Not in your files. The nearest fact is the audit notification service at TNW; say what it audited in your own words.

> [!question]- What is dunning?
> Retrying a failed subscription payment on a schedule and telling the customer, before the subscription is cancelled. Chargebee sells this as a product feature.
> **Where you did it:** Not in your files; it is product knowledge about Chargebee.

## AI-assisted engineering

> [!question]- How do you use AI tools without lowering quality or leaking anything?
> The tool drafts; I decide. I state the task and the acceptance checks first, read every diff before it is committed, and run the tests. Secrets never go into a prompt or a file: configuration refers to them by environment variable name. Rules live in the repository so every session follows them.
> **Where you did it:** Dailystruggle, a Git-backed notebook driven by Claude Code with written rules, skills and scripts; TwentyOne and Docky, built with AI assistance.

> [!question]- Give an example of work you automated.
> Describe one repeated manual task, the script or workflow that replaced it, and how you made it safe to run again.
> **Where you did it:** The cron-based audit notification service at TNW; the custom commands for daily logs and job tracking in Dailystruggle.

## System design and coding

> [!question]- Design a wallet top-up from the tap to the updated balance.
> Client sends the request with an idempotency key. The API validates, records a pending transaction, and calls the provider with a timeout. The provider's webhook, verified and deduplicated, moves the transaction to succeeded and writes the ledger entries in one database transaction. A daily reconciliation compares the ledger with the provider's report. Name what you watch: success rate, latency, queue age.
> **Where you did it:** Deposit and withdrawal workflows at TNW are the closest real system; design from there.

> [!question]- Build a sliding-window rate limiter.
> Keep, per client, the timestamps of recent requests. On each request drop the ones older than the window, then allow the request only if fewer than the limit remain. Talk about memory per client, what happens across several servers (a shared store such as Redis), and the cheaper fixed-window and token-bucket alternatives. A recent Chargebee candidate reports this question.
> **Where you did it:** Not in your files; practise it once in Python. Redis caching is covered in [[Quick Hits]].

## Platform role only

> [!question]- How does dependency injection in Spring compare with what you know?
> The same idea as the .NET container: classes declare what they need and the framework supplies it. Spring calls the objects beans, registers them by annotation or configuration, and has scopes that map to lifetimes: singleton by default, plus request and prototype.
> **Where you did it:** .NET dependency injection in your work; no Spring. See [[Dependency Injection]] and [[Middleware Filters Cross-cutting]].

> [!question]- What is Kafka and when would you use it?
> A distributed log of events. Producers append to topics, topics are split into partitions, and consumers read at their own pace and remember their position. Use it when several systems need the same stream of events, or to decouple a fast producer from slower consumers.
> **Where you did it:** Not in your files.

## Working with people

> [!question]- Your manager rejects your design. What do you do?
> Ask what concern is behind the no and restate it to be sure. Bring evidence if you have it, offer a smaller version that tests the idea, and once the decision is made, carry it out fully. A senior Chargebee candidate reports this question.
> **Where you did it:** Story 6 in [[My Stories]] is the place for a real example.

> [!question]- Tell me about mentoring someone.
> One person, one problem, what you did, and what they did differently afterwards.
> **Where you did it:** Mentored junior developers and did code reviews at NAF; code reviews at TNW. Story 5 in [[My Stories]].

Related: [[Chargebee JD Analysis]] · [[Chargebee Gap-Closing Plan]] · [[Payments Backend Stories]] · [[My Stories]] · [[Home]]
