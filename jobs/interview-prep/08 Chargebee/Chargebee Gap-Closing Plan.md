---
title: Chargebee Gap-Closing Plan
tags: [chargebee, plan, payments, backend, python]
aliases: [Chargebee prep plan, Chargebee prep, prep plan, payments prep]
---
# Chargebee Gap-Closing Plan: a prep that changes format before you get bored

> [!abstract] Definition (brief)
> A prep for the two Chargebee roles built from **topic cards**. Each card teaches one thing the postings ask for through up to five small pieces in different formats: **Listen** (a narrated story), **Watch** (one video), **Read** (one page), **Do** (a small build in Python) and **Say** (one question answered aloud). You change format every step, so no sitting is all reading.

## How to use it

1. **One card per sitting.** Go down the card: Listen, Watch, Read, Do, Say. Skip any piece that is not there.
2. **Pick by energy, not by order.** Tired: do only Listen and Watch. Normal: add Read. Fresh: Do and Say.
3. **A card is finished when the Say works.** If you can answer its question aloud, without notes, in about a minute, close the card. Reading more after that adds little.
4. **Never two reading pieces in a row.** If a card has a second Read, it is marked *deeper* and is optional.
5. **End on your own work.** Most cards name the story in [[My Stories]] the answer should land on.

> [!tip] Ways to listen
> - The stories are in [[Payments Backend Stories]], written for the ear. Read one aloud, or say "narrate idempotency from my book" in a Claude session.
> - Web articles: Firefox's Reader View has a read-aloud button, so the Read pieces can be Listen pieces too.
> - Then turn it round: "quiz me on Chargebee Interview Questions" makes you the one talking.

> [!warning] About the links
> I found every link by web search on 2026-11-10. This session could not open YouTube or the sites themselves, so video titles are as the search listed them and I have not watched them. If a link is dead, search its title.

## Round 1: your own evidence first

No study here. This is talking, and it is the part of the prep the postings reward most.

Stories 1, 2 and 4 in [[My Stories]] are the ones these roles draw on: the wallet deposit and withdrawal workflows (money movement), removing redundant API calls and queries (production debugging and performance), and the notification service (background jobs, integrations, retries). Say "work on story 4" and the stories skill asks you one question at a time and saves only your words.

Add one more, spoken only: your **AI-assisted engineering** answer. The Payments posting asks for it twice. Yours is this repository: written rules, skills, scripts, reading every diff, no secrets in files.

- **Say:** "How do you use AI tools without lowering quality or leaking anything?"

## Round 2: the payments core

These four cards are the spine of a payments backend interview, and the first three are named in one line of the Payments posting: "handling webhooks, retries, idempotency, and errors".

### Card 1: How money moves
- **Listen:** [[Payments Backend Stories#How a card payment moves]]
- **Watch:** [How a credit card transaction works (full payment flow)](https://www.youtube.com/watch?v=K6ZvZIItie0), or [How Payment Processing Works (And Who Gets Your Money)](https://www.youtube.com/watch?v=_LCo4OCDt98)
- **Read:** ByteByteGo's [Payment System](https://bytebytego.com/guides/payment-system/) diagram
- **Read (deeper):** Stripe's [How disputes work](https://docs.stripe.com/disputes/how-disputes-work); Chargebee's own [dunning docs](https://www.chargebee.com/docs/2.0/dunning.html), because that is their product
- **Say:** "What is the difference between authorization, capture and settlement?"

### Card 2: Idempotency
- **Listen:** [[Payments Backend Stories#Idempotency]]
- **Watch:** [Idempotency in APIs: How to Handle Retries Safely (Python Example)](https://www.youtube.com/watch?v=yJUKwWl7klQ), or the short [How Idempotency Works](https://roadmap.sh/videos/how-idempotency-prevents-duplicate-payments) on roadmap.sh
- **Read:** Stripe's [Designing robust and predictable APIs with idempotency](https://stripe.com/blog/idempotency), then Chargebee's own [idempotency page](https://apidocs.eu.chargebee.com/docs/api/idempotency)
- **Read (deeper):** Brandur's [Implementing Stripe-like Idempotency Keys in Postgres](https://brandur.org/idempotency-keys)
- **Do:** In a FastAPI app, write `POST /topups` that takes an `Idempotency-Key` header. Store the key under a unique constraint, return the stored response on a repeat, and reject the same key with a different amount. Call it twice and watch one top-up happen.
- **Say:** "A client times out on a charge and retries. What does your server do?"
- **Lands on:** story 1.

### Card 3: Webhooks
- **Listen:** [[Payments Backend Stories#Webhooks]]
- **Watch:** [Webhooks Explained: Ditch Polling, Trigger Events Instantly](https://www.youtube.com/watch?v=K562xHxSqqY)
- **Read:** Chargebee's [events and webhooks page](https://apidocs.chargebee.com/docs/api/events): how long they retry, duplicates, ordering. It is the company's own answer to this interview question.
- **Read (deeper):** webhooks.fyi on [consuming webhooks](https://webhooks.fyi/best-practices/webhook-consumers) and [HMAC signatures](https://webhooks.fyi/security/hmac); Stripe's [signature verification](https://docs.stripe.com/webhooks/signature)
- **Do:** Add `POST /webhooks/provider` to the same app. Verify an HMAC over the raw body, refuse a timestamp older than five minutes, store the event id under a unique constraint, return 200, and only then process. Send the same event twice.
- **Say:** "How do you make a webhook receiver safe against forged, duplicate and out-of-order events?"

### Card 4: Retries, timeouts and backoff
- **Listen:** [[Payments Backend Stories#Retries, timeouts and backoff]]
- **Watch:** [Building Robust Payment APIs](https://www.youtube.com/watch?v=vor-UzLc-NY)
- **Read:** the Amazon Builders' Library article [Timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter)
- **Read (deeper):** the AWS post [Exponential Backoff and Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- **Do:** Write one Python function that calls something with a timeout, retries only on timeouts and 5xx, waits a random time up to a doubling cap, and gives up after a few tries.
- **Say:** "Which errors do you retry, which do you not, and how do you stop retries from making an outage worse?"
- **Lands on:** story 4.

## Round 3: the backend around it

### Card 5: SQL that stays fast
- **Watch:** [SQL Indexes (Visually Explained)](https://www.youtube.com/watch?v=BxAj3bl00-o), or [SQL indexing best practices](https://www.youtube.com/watch?v=BIlFTFrEFOI)
- **Read:** the first chapter of [Use The Index, Luke](https://use-the-index-luke.com/), a free guide to indexing written for developers
- **Book:** [[ORM and EF Core]] (the "Transactions and concurrency" and "Performance habits" parts), [[Database Scaling]], and [[PostgreSQL for SQL Server Developers]] since the Platform posting names MySQL and PostgreSQL
- **Do:** Start PostgreSQL in Docker, fill a table with a few hundred thousand rows, run `EXPLAIN ANALYZE` on a filtered query, add an index, run it again.
- **Say:** "A query got slow as the table grew. What do you check, in order?"
- **Lands on:** story 2.

### Card 6: Queues and backpressure
- **Listen:** [[Payments Backend Stories#Queues and backpressure]]
- **Watch:** [Dead Letter Queues (DLQ) Explained: Stop Poison Messages from Breaking Your System](https://www.youtube.com/watch?v=xPd3DnI_sPI)
- **Read:** the Amazon Builders' Library article [Avoiding insurmountable queue backlogs](https://aws.amazon.com/builders-library/avoiding-insurmountable-queue-backlogs)
- **Book:** [[Async TPL PLINQ]], the "Timer-based background work" and "Pitfalls" parts
- **Do:** Give the app a worker reading from an `asyncio.Queue` with a small `maxsize`. Feed it faster than it works and return 429 when it is full. Send one job that always fails and move it to a dead-letter list after three tries.
- **Say:** "Your queue is growing faster than it drains. What do you look at and what are your options?"
- **Lands on:** story 4.

### Card 7: Multi-tenant isolation
- **Listen:** [[Payments Backend Stories#Multi-tenant isolation]]
- **Watch:** [Tenant Isolation & Data Partitioning](https://www.youtube.com/watch?v=7MRugm27CJo)
- **Read:** Microsoft's [Tenancy models for a multitenant solution](https://learn.microsoft.com/azure/architecture/guide/multitenant/considerations/tenancy-models), in the Azure vocabulary you already know
- **Read (deeper):** Crunchy Data's [Row Level Security for Tenants in Postgres](https://crunchydata.com/blog/row-level-security-for-tenants-in-postgres); the PostgreSQL manual on [Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- **Do:** In the same PostgreSQL, make a table with a `tenant_id`, add a row-level security policy tied to a connection setting, connect as a non-owner role, and try to read the other tenant's rows.
- **Say:** "How do you guarantee tenant A never reads tenant B's rows?"

### Card 8: Seeing production
- **Listen:** [[Payments Backend Stories#Observability]]
- **Watch:** [Observability Crash Course: Logs, Metrics, Traces Explained](https://www.youtube.com/watch?v=umm-MyCl3Q4)
- **Read:** the "four golden signals" part of Google's [Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- **Read (deeper):** the OpenTelemetry [Observability primer](https://opentelemetry.io/docs/concepts/observability-primer)
- **Do:** Give every request in the app an id, pass it into the queued job, and print it on every log line as key and value. Follow one request from the API line to the worker line.
- **Say:** "Payments are failing for some customers and you are on call. What do you look at first?"
- **Lands on:** story 2.

### Card 9: Ledgers and reconciliation
- **Listen:** [[Payments Backend Stories#Ledger and reconciliation]]
- **Read:** Modern Treasury's [What is transaction reconciliation](https://www.moderntreasury.com/learn/what-is-transaction-reconciliation); ByteByteGo's [How to avoid double payment](https://bytebytego.com/guides/how-to-avoid-double-payment/)
- **Say:** "Your records say a payment succeeded and the provider's report does not list it. What happened and what do you do?"

## Round 4: the interview formats

People who interviewed at Chargebee report an online assessment with coding and SQL, technical rounds with system design and questions on past work, and a final culture round. The reports are anonymous and mixed, so prepare the formats without counting on the order.

### Card 10: The system design round
- **Watch:** [Beginner System Design Interview: Design Bitly w/ a Ex-Meta Staff Engineer](https://www.youtube.com/watch?v=iUU4O1sWtJA) for how such a round runs, then [Design a Payment System - System Design Interview](https://www.youtube.com/watch?v=olfaBgJrUBI)
- **Read:** Hello Interview's [payment system breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/payment-system) (part of it may be paid); ByteByteGo's [payment and fintech collection](https://bytebytego.com/guides/payment-and-fintech/)
- **Say:** Design a wallet top-up aloud, from the tap to the updated balance, with a pen and paper. It is the closest design to what you have built, and every card above is one box in it.

### Card 11: The coding round
- **Do:** Build a **sliding-window rate limiter** in Python. One recent Chargebee candidate reports being asked exactly this.
- **Read:** the [NeetCode roadmap](https://neetcode.io/roadmap): pick a topic, do one problem, stop. Arrays and hashing, two pointers and sliding window come first.
- **Book:** [[JavaScript and Coding Refresher]]
- **Say:** Explain your rate limiter's memory use and what changes when there are several servers.

## Round 5: Python and AWS words

### Card 12: Python as your backend language
The Do pieces above are already this card: by the end they are one small FastAPI project with idempotent top-ups, a webhook receiver, retries, a worker, tenant isolation and request ids. Keep it in its own repository. In an interview call it what it is: a practice project you built to learn the payments patterns in Python.

- **Read:** the official [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/), only the pages a Do piece needs
- **Watch:** [FastAPI Tutorial - Building RESTful APIs with Python](https://www.youtube.com/watch?v=GN6ICac3OXY) if you want a guided start
- **Say:** Walk through TwentyOne's request path from memory: route, model call, vector store, response. It is the Python you already wrote.

### Card 13: AWS names for things you know in Azure
- **Read:** Microsoft's [AWS to Azure services comparison](https://learn.microsoft.com/azure/architecture/aws-professional/services). Read it backwards: find each Azure service you have used and note its AWS name.
- **Say:** "Describe how you would deploy this service on AWS", using those names and saying plainly that your hands-on cloud work is on Azure.

## Only for the Platform role

Do these only if that is the role you are interviewed for. Its first requirement is Java and Spring Boot.

### Card P1: Java and Spring Boot through what you know
- **Book:** [[Dependency Injection]] and [[Middleware Filters Cross-cutting]]. Spring is a dependency-injection container with a request pipeline; these two notes are your bridge.
- **Watch:** [Spring Boot Tutorial - Crash Course](https://www.youtube.com/watch?v=QuvS_VLbGko), a build-along of roughly an hour
- **Do:** the official guide [Building a RESTful Web Service](https://spring.io/guides/gs/rest-service/)
- **Say:** "How does dependency injection in Spring compare with .NET?"

### Card P2: Kafka and event-driven systems
- **Watch:** [Kafka in 100 Seconds](https://www.youtube.com/watch?v=uvb00oaa3k8), then Martin Fowler's keynote [The Many Meanings of Event-Driven Architecture](https://www.youtube.com/watch?v=STKCRSUsyP0) on a walk; it is a talk, so it works as audio
- **Read:** Fowler's short article [What do you mean by "Event-Driven"?](https://www.martinfowler.com/articles/201701-event-driven.html)
- **Read (deeper):** Confluent's free [Apache Kafka 101](https://developer.confluent.io/courses/apache-kafka/) course
- **Book:** [[CQRS]]
- **Say:** "What is Kafka and when would you choose it over a simple queue?"

### Card P3: Docker and Kubernetes
- **Watch:** [Docker in 100 Seconds](https://www.youtube.com/watch?v=Gjnup-PuquQ) and [Kubernetes Explained in 100 Seconds](https://www.youtube.com/watch?v=PziYflu8cB8); then, if the role is live, [Kubernetes Crash Course for Absolute Beginners](https://www.youtube.com/watch?v=s_o8dwzRlu4), a little over an hour
- **Book:** [[Linux Build and Deploy]]
- **Say:** Explain how you containerized TwentyOne with Docker Compose, then what Kubernetes would add.

## What to leave closed in the book

`01 Angular` and `06 Razor Pages Migration` do nothing for either role. `02 React` matters only for the Platform role. In `07 Helm Application` only [[PostgreSQL for SQL Server Developers]] carries over.

## How to speak about each gap

> [!tip] Your experience
> The pattern is the same each time: say plainly that you have not done it in production, name the nearest thing you did, then explain how you would build it.

| Gap | An honest line |
|---|---|
| Python in production | "My production years are C# and .NET. I have built two services in Python on my own." Once the Do pieces exist, add: "and I built the payments patterns in it as practice." |
| AWS | "My cloud work is on Azure. The services map closely; here is how I would deploy this on AWS." |
| Webhooks and idempotency keys | "I have not built these in production. I have integrated outside services and built money-movement workflows, and here is the design I would use." |
| Multi-tenant SaaS | "I have not run a multi-tenant system. Here are the isolation models and the one I would pick for this." |
| Years of experience | "Four years, and in that time I owned features from requirements to release and was the point of contact for stakeholders." |
| Java and Spring Boot (Platform role) | "I have not worked in Java. The ideas are the ones I use in .NET every day, and here is how each maps." |

Related: [[Chargebee JD Analysis]] · [[Chargebee Interview Questions]] · [[Payments Backend Stories]] · [[My Stories]] · [[Home]]
