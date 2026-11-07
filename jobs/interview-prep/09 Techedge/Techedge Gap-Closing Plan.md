---
title: Techedge Gap-Closing Plan
tags: [techedge, plan, messaging, grpc, aws]
aliases: [Techedge gaps, Techedge learning plan]
---
# Gap-Closing Plan: Techedge C# .NET Backend Role

> [!abstract] Definition (brief)
> The real gaps against this posting, what to learn first, and how to talk about each one honestly. The gaps are the integration stack, not the C# and SQL core.

## What to learn first

### 1. REST API in ASP.NET Core (first, because the posting leads with it)
- Check first: did you build or call REST endpoints at TNW or NAF? If yes, write the facts in `My Stories.md` yourself and this gap shrinks.
- If not much: build a small ASP.NET Core Web API with CRUD, validation, correct status codes and paging, backed by SQL Server.
- Honest line: "I worked on API calls and SQL behind them; here is the API I built to practise the design points."

### 2. gRPC
- Add a gRPC service to that project with `Grpc.AspNetCore`: a `.proto` file, one unary call and one server-streaming call, and a small client.
- Honest line: "I haven't used gRPC at work. I understand the contract-first model and have built a small service to learn it." Use it only after doing it.

### 3. Messaging: queues and events
- Learn the concepts once: queue vs topic, ack and retry, dead-letter queue, idempotent consumer, ordering.
- Run RabbitMQ in Docker and publish and consume from a .NET worker. Then read the Kafka basics (topic, partition, offset, consumer group).
- AWS SQS and SNS use the same ideas; read the SQS vs SNS comparison in AWS docs, and use the free local emulator LocalStack if you want to try calls.
- Honest line: "I haven't run Kafka or RabbitMQ in production. The idea is the same as any decoupled worker, and I have built a timer-driven notifier; I've also practised a RabbitMQ producer and consumer." The last part only after you do it.

### 4. Databases beyond SQL Server
- PostgreSQL: read [[PostgreSQL for SQL Server Developers]], then run it in Docker and use EF Core with Npgsql.
- MySQL: same idea, lighter priority.
- DynamoDB: read about partition and sort keys and design from access patterns; compare with your Cosmos DB partitioning.
- Honest line: "My production database is SQL Server and Cosmos DB; I'd map the same indexing and query habits across."

### 5. CI/CD and containers on AWS
- Write a pipeline for the practice project (GitHub Actions or Azure DevOps): build, test, build a Docker image.
- Read what a Jenkinsfile looks like, what Octopus does (release promotion) and what Argo CD does (Git-driven Kubernetes sync). Reading is enough for an interview.
- ECS vs EKS: one paragraph each, learned from AWS docs.
- Honest line: "My pipeline experience is Azure DevOps; Jenkins, Argo and Octopus solve the same problem and I'd learn them on the job."

## How to talk about the gaps
- Lead with the core: C# .NET backend, SQL Server, microservices, code review, ownership.
- Name the gap in one sentence, then the nearest real thing you have done.
- Ask the recruiter how much of the work uses each tool; the list may be broader than the day-to-day job.
- Never claim anything on the Do not claim list in [[My Stories]], and never claim AWS, Kafka, gRPC or pipeline work you have not done.

Related: [[My Stories]] · [[Techedge JD Analysis]] · [[Home]]
