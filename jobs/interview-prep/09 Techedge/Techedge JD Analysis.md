---
title: Techedge JD Analysis
tags: [techedge, job-search, application]
aliases: [Techedge job description, Techedge match and gap]
---
# JD Analysis: Dot Net Developer, Techedge Inout Solution

> [!abstract] Definition (brief)
> A Chennai hybrid C# .NET backend role, 4 to 7 years, pay stated as 8.5 to 18.5 LPA in one invite and 7 to 17 LPA in the other. Work: C# .NET services, REST and gRPC, several databases, messaging on AWS and Kafka/RabbitMQ, CI/CD, containers on AWS. Posted as Naukri recruiter invites by **Techedge Inout Solution**. The posting does not name an end client.

Posting file: `jobs/postings/2026-11-06-techedge-dot-net-developer.md`. No tracker row exists for this job yet.

## What the company does
- **Techedge Inout Solution (India) Private Limited** appears in public registries as a Tamil Nadu company, incorporated in 2021 (the registration number encodes TN and 2021), with a computer-related business code. Source: Zauba Corp listing (found in search; the page itself would not open, so this is from the search result only).
- An IndiaMART listing under the same name describes it as a provider of system and server administrators, based in Chennai. Source: indiamart.com listing (search result only, undated).
- A company page exists on LinkedIn under "Techedge Solution". I could not open it. A job aggregator also lists the company hiring for an AI/ML role.
- **Not found:** what products it builds, its customers, its size, its own tech stack, and any interview reviews. It may be a staffing or IT services firm hiring for a client, but nothing I found confirms that. Treat everything above as unconfirmed, and ask the recruiter who the end client is.
- The tool list (AWS SQS/SNS/ECS/EKS, Kafka, RabbitMQ, DynamoDB, Bitbucket, Jenkins/Argo/Octopus) reads like a platform with several services and legacy parts. That is an inference from the JD, not a fact.

## The role in plain words
Build and maintain C# .NET backend services. Expose and consume REST APIs and gRPC services. Work with SQL Server, PostgreSQL, MySQL and DynamoDB. Publish and consume events through AWS SQS/SNS, RabbitMQ and Kafka. Ship through Bitbucket and a Jenkins, Argo or Octopus pipeline. Support Docker workloads on AWS ECS/EKS. Watch performance, debug, review code and support production. Own the work and help modernize older code.

## Requirements vs your evidence

| Requirement | Your evidence | Strength |
|---|---|---|
| 4 to 7 years of experience | 4 years (08/2022 on), at the lower end of the band | Strong |
| C# .NET backend development | C# on .NET Framework, .NET 6 Razor Pages, .NET 8; a .NET 10 service (master, My Stories) | Strong |
| ASP.NET / ASP.NET Core, OOP | .NET 6 Razor Pages, .NET 8, .NET Framework; the book has [[SOLID]] and [[Design Patterns]] | Strong |
| REST APIs (develop and integrate) | "Removed redundant API calls" at TNW; no file names REST or Web API work | Partial |
| gRPC services | None | Gap |
| SQL Server | Stored procedures and query optimization at TNW | Strong |
| PostgreSQL, MySQL | None (PostgreSQL is on the Do not claim list) | Gap |
| DynamoDB | None; Cosmos DB at NAF is a different product but the same kind of key-value/document store | Gap |
| AWS SQS, SNS | None; I used Azure, not AWS | Gap |
| RabbitMQ, Kafka | None (Azure Service Bus is on the Do not claim list) | Gap |
| Microservices | Contributed to a microservices-based architecture at NAF | Strong |
| Bitbucket | Git and GitHub, Azure DevOps; Bitbucket not named | Partial |
| CI/CD with Jenkins, Argo or Octopus | Azure DevOps at NAF; no pipeline work stated | Partial |
| Docker | Docker Compose in TwentyOne and Docky; no work use stated | Partial |
| AWS ECS/EKS | None | Gap |
| Monitor performance, production issues, production support | Optimized slow SQL and API calls, bug fixes; no on-call or monitoring named | Partial |
| Code reviews, debugging | Code reviews at both jobs; debugging and optimization work | Strong |
| Legacy code and modernization | Worked on .NET Framework next to .NET 8 at NAF; I did not personally perform a Framework migration | Partial |
| Ownership, work with Product and Engineering | SME and point of contact at TNW; delivered features independently; product, QA and UX at NAF | Strong |

## Fit in words
The core of the role (C# .NET backend, SQL Server, microservices, code review, debugging, ownership) is what I do. The gaps are the integration stack: gRPC, AWS messaging and containers, Kafka or RabbitMQ, PostgreSQL/MySQL/DynamoDB and the named CI/CD tools. These are learnable because Azure DevOps, Cosmos DB and Docker are close cousins, but there are many of them, so the question is how central they are to the day-to-day job.

## Things to confirm with the recruiter
- Who is the end client, and is the role on Techedge's payroll or a client's?
- How much of the day is AWS, messaging (Kafka/RabbitMQ) and gRPC, versus C# APIs and SQL Server?
- Which of the databases are used by the team I would join?
- How many office days a week in Chennai under hybrid?
- Which pay range applies: 8.5 to 18.5 LPA or 7 to 17 LPA?
- Interview process: rounds, who runs them, any coding test.
- Notice period and expected CTC they will ask for (have these ready).

Related: [[My Stories]] · [[Framework vs Core]] · [[Home]]
