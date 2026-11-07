---
title: Techedge Interview Questions
tags: [techedge, interview, application]
aliases: [Techedge interview prep, Techedge likely questions]
---
# Interview Questions for the Techedge C# .NET Backend Role

> [!abstract] Definition (brief)
> Likely questions for a C# .NET backend role with REST, gRPC, several databases, messaging and AWS, with short model answers. Each answer ends with **Where I did it**, taken only from `master.md` and [[My Stories]]. Where my files have nothing, the line says so; do not invent an example.

## C# and backend fundamentals

> [!question]- 1. Walk me through your backend experience in C# .NET.
> Lead with the stack and the ownership: .NET Framework, .NET 6, .NET 8 and a .NET 10 service; SQL Server stored procedures; microservices; features owned end to end.
> **Where I did it:** wallet system at TNW (.NET 6 Razor, SQL Server, deposit and withdrawal workflows); C# on .NET Framework and .NET 8 with Cosmos DB and microservices at NAF; the .NET 10 Email/Telegram notifier.
> **Links:** [[My Stories]] · [[Framework vs Core]]

> [!question]- 2. Explain async/await and what goes wrong with it.
> It frees the thread while waiting on I/O and resumes afterwards; it does not speed up CPU work. Traps: blocking on `.Result` or `.Wait()`, `async void`, forgetting to await, no cancellation token.
> **Where I did it:** API and database calls in .NET work at TNW and NAF; the timer-scheduled notifier. Describe one real call you made.
> **Links:** [[Async TPL PLINQ]]

> [!question]- 3. Explain dependency injection and the service lifetimes.
> The container supplies dependencies. Transient: new each time. Scoped: one per request. Singleton: one per app. Trap: a singleton holding a scoped service.
> **Where I did it:** built-in DI in the .NET 6 and later work at TNW and NetWallet.
> **Links:** [[Dependency Injection]] · [[SOLID]]

> [!question]- 4. How do you handle legacy code you did not write?
> Read and run it first, add tests around the behaviour you must not break, change in small steps, refactor behind an interface, and replace pieces gradually rather than rewriting in one go.
> **Where I did it:** .NET Framework code beside .NET 8 at NAF. I did not personally perform a Framework migration, so say "I worked in it and around it", not "I migrated it" (see [[Migration Interview Script]] as study material only).
> **Links:** [[Framework vs Core]] · [[Clean Architecture]]

## REST and gRPC

> [!question]- 5. How do you design a REST API?
> Resources as nouns, correct verbs, meaningful status codes (201 with a location, 400 vs 404 vs 409), idempotent PUT and DELETE, an idempotency key for risky POSTs, paging and filtering, versioning, consistent error bodies, authentication on every route.
> **Where I did it:** removed redundant API calls at TNW and secured money-movement workflows. Whether you built the REST endpoints yourself is not in my files; confirm before claiming it.
> **Links:** [[JWT]] · [[OAuth 2 and OIDC]] · [[Middleware Filters Cross-cutting]]

> [!question]- 6. What is gRPC and when would you pick it over REST?
> gRPC uses HTTP/2 and Protocol Buffers with a `.proto` contract, generated clients and servers, streaming (server, client, bidirectional) and deadlines. Pick it for internal service-to-service calls where speed and a strict contract matter; keep REST for public or browser-facing APIs. In .NET it is `Grpc.AspNetCore`.
> **Where I did it:** not in my files. Say so, then describe the REST and microservice work as the nearest thing (see the Gap-Closing Plan).
> **Links:** [[Quick Hits]]

## Databases

> [!question]- 7. A query is slow. How do you find out why?
> Measure first: actual execution plan, scans, key lookups, missing indexes, bad row estimates, `SET STATISTICS IO`. Change one thing at a time, then re-measure.
> **Where I did it:** optimized SQL queries and stored procedures and removed redundant API calls and table queries at TNW. Do not quote numbers; none are in my files.
> **Links:** [[ORM and EF Core]]

> [!question]- 8. You know SQL Server. How would you approach PostgreSQL, MySQL or DynamoDB?
> PostgreSQL and MySQL are relational, so the SQL, indexes, transactions and plans carry over; the differences are syntax, types, and tooling. DynamoDB is key-value/document: design from access patterns, choose the partition key to spread load, and avoid scans.
> **Where I did it:** SQL Server at TNW; Cosmos DB at NAF, where partition keys and query cost on large data are the same kind of thinking as DynamoDB. I have not used PostgreSQL, MySQL or DynamoDB.
> **Links:** [[PostgreSQL for SQL Server Developers]] · [[Database Scaling]]

> [!question]- 9. Stored procedure vs ORM? Clustered vs non-clustered index? Isolation levels?
> Stored procedures keep logic in the database; ORMs speed development but can generate heavy queries. Clustered index defines physical order (one per table); non-clustered are separate lookups. Higher isolation reduces anomalies but adds locking; `READ COMMITTED SNAPSHOT` reduces blocking.
> **Where I did it:** SQL Server stored procedures behind the wallet workflows at TNW. The STAR story on keeping money movements consistent is still empty in [[My Stories]].
> **Links:** [[ORM and EF Core]]

## Messaging and event-driven systems

> [!question]- 10. Why use a message queue, and how do SQS and SNS differ?
> It decouples services, absorbs spikes and lets work retry. SQS is a queue: one consumer group pulls each message, with visibility timeout and dead-letter queue. SNS is publish/subscribe: one message fans out to many subscribers. A common pattern is SNS to several SQS queues.
> **Where I did it:** not in my files. Nearest: the timer-scheduled notification service (Email and Telegram) at NetWallet, which sends events out but is not a queue. Do not claim Azure Service Bus.
> **Links:** [[CQRS]] · [[Async TPL PLINQ]]

> [!question]- 11. Kafka vs RabbitMQ? How do you avoid processing a message twice?
> Kafka is a distributed log: topics split into partitions, ordered within a partition, consumers track offsets in consumer groups, and messages stay for a retention period. RabbitMQ is a broker: exchanges route to queues, consumers ack, and messages are removed once consumed. Delivery is usually at-least-once, so consumers must be idempotent: store a message id, or make the operation safe to repeat.
> **Where I did it:** not in my files. The duplicate-prevention thinking links to the notification service, if you built retry or duplicate protection there (fill story 4 in [[My Stories]] yourself).
> **Links:** [[Database Scaling]]

> [!question]- 12. How do services talk to each other in microservices, and what breaks?
> Synchronous calls (REST, gRPC) are simple but couple availability; asynchronous events decouple but need idempotency and ordering care. Add timeouts, retries with backoff, circuit breakers (Polly in .NET), and a database per service where possible.
> **Where I did it:** contributed to a microservices-based architecture at NAF, improving scalability and maintainability. Say which service or part you touched.
> **Links:** [[Design Patterns]] · [[Clean Architecture]] · [[Load Balancing]]

## CI/CD, containers and production

> [!question]- 13. Describe a CI/CD pipeline. What have you used?
> Build on each commit, run tests, produce a versioned artifact, deploy through stages with checks. Jenkins uses a Jenkinsfile and agents; Octopus handles release and deployment promotion; Argo CD syncs Kubernetes from Git.
> **Where I did it:** Azure DevOps at NAF in an Agile team. Pipeline authoring is not stated in my files; confirm what you touched before describing it. I have not used Jenkins, Argo or Octopus.
> **Links:** [[Linux Build and Deploy]]

> [!question]- 14. What do Docker, ECS and EKS give you?
> Docker packages the app and its dependencies. ECS is AWS's own container scheduler; EKS is managed Kubernetes. Both run containers, restart failed ones and scale them.
> **Where I did it:** Docker Compose in TwentyOne and Docky (personal projects). I have not run containers on AWS.
> **Links:** [[Reverse Proxy]] · [[Linux Build and Deploy]]

> [!question]- 15. A production issue is reported. What do you do?
> Reproduce or confirm impact, check recent changes, read logs and metrics, find the failing request, fix or roll back, then write down the cause. Keep the user informed.
> **Where I did it:** bug fixes at NAF and performance fixes at TNW. Specific on-call or monitoring tooling is not in my files; do not name tools I did not use.
> **Links:** [[Quick Hits]]

## Working style

> [!question]- 16. Tell me about a code review or mentoring moment.
> Pick one real case: what the issue was, what you said, what changed afterwards.
> **Where I did it:** code reviews at TNW and NAF; mentored junior developers at NAF. The STAR story (5) in [[My Stories]] is still empty; fill it with your own words first.
> **Links:** [[My Stories]]

> [!question]- 17. Tell me about a time you owned a feature end to end.
> Requirements, design, build, release, follow-up with stakeholders.
> **Where I did it:** deposit and withdrawal workflows at TNW as SME and point of contact. Story 1 in [[My Stories]] is still empty.
> **Links:** [[My Stories]]

Related: [[Techedge JD Analysis]] · [[Techedge Gap-Closing Plan]] · [[Home]]
