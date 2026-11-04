---
title: Load Balancing
tags: [devops, scaling, nginx, interview]
aliases: [load balancer, round robin, sticky sessions, health checks]
---
# Load Balancing

> [!abstract] Definition (brief)
> **Load balancing** distributes incoming requests across **multiple servers** so no single one is overloaded. It improves **performance**, **scalability** (add instances as traffic grows) and **availability** (if one instance fails, traffic goes to the others).

```mermaid
flowchart TB
    C[Clients] --> CDN[CDN: static Angular build]
    C --> LB[Load balancer / reverse proxy]
    LB --> A1[.NET API #1]
    LB --> A2[.NET API #2]
    LB --> A3[.NET API #3]
    A1 & A2 & A3 --> DB[(Database)]
```

## Layers

| Layer | Sees | Examples |
|---|---|---|
| **L4** (transport) | IP and port (TCP/UDP) | Azure Load Balancer, AWS NLB, HAProxy (tcp mode) |
| **L7** (application) | HTTP: paths, headers, cookies | Nginx, Azure Application Gateway, AWS ALB, Traefik, YARP |

L7 can route `/api` to one pool and `/admin` to another, terminate TLS, and make smarter decisions.

## Algorithms

| Algorithm | Behavior | Good for |
|---|---|---|
| Round robin | Next server in turn | Similar servers and requests |
| Weighted round robin | More traffic to bigger servers | Mixed capacity |
| Least connections | Server with fewest active requests | Long or uneven requests |
| IP hash / sticky | Same client → same server | Server-side state (avoid if you can) |
| Random with health awareness | Spread evenly | Simple, large pools |

## Health checks
The balancer probes each instance (e.g. `GET /health`) and removes unhealthy ones from rotation.

```csharp
builder.Services.AddHealthChecks().AddDbContextCheck<AppDbContext>();
app.MapHealthChecks("/health");
```

## Make the app load-balancer friendly (stateless)
When any instance can serve any request, you must **share** whatever instances would otherwise keep locally:

| State | Problem | Fix |
|---|---|---|
| In-memory session | User lands on another server and loses it | Distributed session (Redis / SQL), or avoid session ([[Session State]]) |
| **Data Protection keys** (cookies, antiforgery tokens) | Cookies encrypted by one instance fail on another | Persist keys in shared storage (Blob, Redis, SQL, file share) |
| In-memory cache | Inconsistent between instances | Redis / `IDistributedCache` ([[Quick Hits]]) |
| Uploaded files on local disk | Other instances can't see them | Blob storage / shared volume |
| Background jobs | Every instance runs the same timer | Single leader, distributed lock, or a dedicated worker ([[Async TPL PLINQ]]) |

**Sticky sessions** (affinity) are a workaround; they reduce balance and break on instance failure.

## Nginx example

```nginx
upstream dotnet_servers {
    least_conn;
    server 10.0.0.1:5000 max_fails=3 fail_timeout=10s;
    server 10.0.0.2:5000;
    server 10.0.0.3:5000 backup;
}
server {
    listen 80;
    location /api/ {
        proxy_pass http://dotnet_servers;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## Azure options

| Service | Level | Use |
|---|---|---|
| Azure Load Balancer | L4 | VMs, internal or public TCP/UDP |
| Application Gateway | L7 | Regional HTTP routing, WAF, TLS |
| Front Door | L7 global | Global entry, CDN, failover |
| App Service / Container Apps | Built-in | Scale-out instances behind a managed front end |

## Rolling out safely
**Blue-green** (switch traffic between two environments), **canary** (small % first), **rolling** (replace instances one at a time, with connection draining).

## Interview Q&A

> [!question]- What is load balancing and why?
> Distributing traffic across servers for scalability, availability and performance, with health checks to avoid failed instances.

> [!question]- L4 vs L7?
> L4 routes by IP and port, very fast but content-blind. L7 understands HTTP and can route by path, header or cookie, and terminate TLS.

> [!question]- What breaks when you scale out an ASP.NET Core app?
> In-memory session and cache, local files, per-instance Data Protection keys, and timers running on every instance.

> [!question]- Sticky sessions: good or bad?
> A stopgap. They unbalance load and lose state if the instance dies. Prefer stateless instances with shared stores.

> [!question]- How do you handle a failing instance?
> Health checks remove it; clients are retried against others; autoscaling or orchestration replaces it.

Related: [[Reverse Proxy]] · [[Database Scaling]] · [[CDN]] · [[Session State]]
