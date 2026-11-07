---
title: Home
tags: [home, interview]
aliases: [Interview Prep Book, Start, Index, Contents]
---
# Interview Prep Book

*For Arunbarathi S: a .NET full stack developer who has shipped Angular, React, ASP.NET (Framework, Razor Pages on .NET 6, .NET 8, .NET 10), Azure and fintech systems.*

> [!abstract] How to use this vault
> 1. In Obsidian choose **Open folder as vault** and select the `Interview Prep Book` folder. No plugins and no account are needed.
> 2. Every note starts with a **Definition (brief)**, then how it works, an example, **interview Q&A**, and your own experience.
> 3. Q&A blocks are **collapsed**: click to reveal the answer after you've tried it yourself.
> 4. Callouts: `Your experience` links the topic to your real work; `Your story` / `Fill in` are prompts for you to complete.
> 5. Use search (`Ctrl+Shift+F`), tags (`#interview`) and Graph view to jump between related topics.

> [!tip] Start with [[My Stories]]
> Every technical answer lands better when it ends with where *you* did it. Fill that note in first.

## Contents

### 01 Angular and TypeScript
| Note | In one line |
|---|---|
| [[Angular 18 to 19]] | Angular 18–19 move to standalone components + signals, with built-in control flow and `@defer` |
| [[Directives]] | Classes that add behavior to elements: components, attribute and structural directives |
| [[State Management]] | Sharing state with signals, services and NgRx |
| [[RxJS]] | Composing asynchronous streams with Observables and operators |
| [[MVC vs MVVM]] | Presentation patterns; Angular is closest to MVVM, ASP.NET MVC is controller-driven |
| [[Angular Performance]] | Smaller bundles, cheaper change detection, fewer network calls |

### 02 React
| Note | In one line |
|---|---|
| [[AJAX in React]] | Background HTTP requests with `fetch`, axios and TanStack Query |
| [[React Bindings]] | One-way data flow, controlled inputs, event and `this` binding |

### 03 SSO and Auth
| Note | In one line |
|---|---|
| [[SSO Concepts]] | One login across many apps through an identity provider (OIDC, SAML) |
| [[JWT]] | Signed `header.payload.signature` token carrying claims |
| [[OAuth 2 and OIDC]] | Delegated API access (OAuth 2.0) plus identity and login (OIDC), Authorization Code + PKCE |
| [[PingID]] | Ping Identity: PingFederate for SSO, PingID for MFA |

### 04 .NET (Core and Framework)
| Note | In one line |
|---|---|
| [[Framework vs Core]] | Windows-only .NET Framework vs cross-platform modern .NET; versions and support dates |
| [[LINQ]] | Unified query syntax over collections and databases; deferred execution |
| [[ORM and EF Core]] | Mapping tables to objects; DbContext, tracking, migrations, performance |
| [[Dependency Injection]] | Supplying dependencies from outside; lifetimes and the container |
| [[SOLID]] | Five design principles for changeable, testable code |
| [[Design Patterns]] | Named solutions: Singleton, Factory, Strategy, Decorator, Repository, Builder |
| [[DLL and Assemblies]] | The compiled unit of .NET: IL + metadata; versioning and conflicts |
| [[IIS vs Kestrel]] | Windows web server vs ASP.NET Core's built-in server; hosting models |
| [[CQRS]] | Separating commands (writes) from queries (reads) |
| [[DDD]] | Modeling software around the business domain: entities, value objects, aggregates |
| [[Clean Architecture]] | Layers whose dependencies point inward to the domain |
| [[Async TPL PLINQ]] | async/await for I/O, parallelism for CPU work |
| [[Middleware Filters Cross-cutting]] | The request pipeline and handling cross-cutting concerns |
| [[Quick Hits]] | Boxing, Redis caching, DbContext lifetime and other warm-ups |

### 05 DevOps
| Note | In one line |
|---|---|
| [[Reverse Proxy]] | A server in front of your app that routes, terminates TLS and shields the backend |
| [[Load Balancing]] | Spreading requests across servers for scale and availability |
| [[Database Scaling]] | Vertical vs horizontal, replicas, partitioning and sharding |
| [[CDN]] | Edge servers that cache static content near users |
| [[Linux Build and Deploy]] | `dotnet publish`, systemd, Nginx, Docker on Linux |
| [[rsync]] | Delta file synchronization for deployments and backups |

### 06 Razor Pages Migration (.NET Framework → .NET 6)
| Note | In one line |
|---|---|
| [[System.Web is gone]] | Why `System.Web` doesn't exist in ASP.NET Core and what replaces it |
| [[Session State]] | Session is opt-in in ASP.NET Core: configure, serialize, scale |
| [[PageModel and SSR]] | Page-focused handlers, server-side rendering and clean, thin controllers |
| [[Migration Interview Script]] | Short spoken answers built on what you really did |

### 07 Helm Application (Full Stack Developer, remote India)
| Note | In one line |
|---|---|
| [[JD Analysis]] | What the job needs vs what you have |
| [[Gap-Closing Plan]] | 7-day Vue 3 + .NET 8 + PostgreSQL project |
| [[Interview Questions]] | The 8 likely questions and the Vue/Postgres answer |
| [[Vue for Angular Developers]] | Concept map, examples, Vue 2 vs 3 |
| [[PostgreSQL for SQL Server Developers]] | Syntax and behavior differences, EF Core with Npgsql |
| [[Outreach Message]] | Recruiter note, before and after the demo project |
| [[Change Log]] | How the resume was tailored and what's still open |

### 08 Siemens Application (Software Developer C#/.NET, Chennai hybrid)
| Note | In one line |
|---|---|
| [[Siemens JD Analysis]] | What the Siveillance role needs vs what you have, and what to ask the recruiter |
| [[Siemens Interview Questions]] | Likely C#, SQL Server, testing and debugging questions with answers from your real work |
| [[Siemens Gap-Closing Plan]] | Unit testing, Visual Studio debugging, core dumps, XML: what to learn and how to say it honestly |

### 09 Techedge Application (Dot Net Developer, Chennai hybrid)
| Note | In one line |
|---|---|
| [[Techedge JD Analysis]] | What the backend role needs vs what you have, and what to ask the recruiter |
| [[Techedge Interview Questions]] | Likely C# backend, REST, gRPC, database, messaging and CI/CD questions with answers from your real work |
| [[Techedge Gap-Closing Plan]] | REST API, gRPC, queues, other databases, pipelines: what to learn and how to say it honestly |

### 10 Netrix Global Application (Full-Stack Developer, remote)
| Note | In one line |
|---|---|
| [[Netrix JD Analysis]] | What the client-facing C#/.NET full-stack role needs vs what you have, and what to ask the recruiter |
| [[Netrix Interview Questions]] | Likely C#, API, security, Azure and client-facing questions with answers from your real work |
| [[Netrix Gap-Closing Plan]] | API design, client-facing work, wider Microsoft stack: what to learn and how to say it honestly |

### 11 AvenData Application (AI Full Stack Developer, remote)
| Note | In one line |
|---|---|
| [[AvenData JD Analysis]] | What the .NET + Angular + AI role needs vs what you have, and what to ask the recruiter |
| [[AvenData Interview Questions]] | Likely .NET, Angular, RAG and LLM questions with answers from your real work |
| [[AvenData Gap-Closing Plan]] | Calling an LLM from .NET, REST API design: what to learn and how to say it honestly |

### 99 Reference
| Note | In one line |
|---|---|
| [[JavaScript and Coding Refresher]] | var/let/const, closures, event loop, classic coding problems |
| [[Source Map]] | Where your old Interview_Preps.docx content went |

## Suggested 5-day study path
| Day | Focus |
|---|---|
| 1 | [[Framework vs Core]] → [[Dependency Injection]] → [[ORM and EF Core]] → [[LINQ]] → [[SOLID]] |
| 2 | [[Angular 18 to 19]] → [[State Management]] → [[RxJS]] → [[Directives]] → [[Angular Performance]] |
| 3 | [[SSO Concepts]] → [[JWT]] → [[OAuth 2 and OIDC]] → [[PingID]] → [[AJAX in React]] → [[React Bindings]] |
| 4 | [[Reverse Proxy]] → [[Load Balancing]] → [[Database Scaling]] → [[CDN]] → [[Linux Build and Deploy]] → [[rsync]] |
| 5 | Razor Pages notes → [[Clean Architecture]] → [[DDD]] → [[CQRS]] → [[My Stories]] → [[Interview Questions]] |

## Legend
- `> [!abstract]` definition · `> [!question]-` collapsed Q&A · `> [!tip]` your experience · `> [!todo]` fill in · `> [!warning]` common trap
