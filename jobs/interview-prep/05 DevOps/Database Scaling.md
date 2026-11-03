---
title: Database Scaling
tags: [devops, database, scaling, interview]
aliases: [read replicas, sharding, partitioning, vertical scaling, horizontal scaling]
---
# Database Scaling

> [!abstract] Definition (brief)
> **Database scaling** is increasing a database's capacity to handle more data, queries and users. **Vertical** scaling gives one server more CPU/RAM/IOPS. **Horizontal** scaling spreads load across servers using **replication** (copies for reads) and **partitioning / sharding** (splitting data for writes and size).

## The ladder (do the cheap things first)

1. **Fix queries**: indexes, execution plans, remove N+1 and redundant queries ([[ORM and EF Core]]).
2. **Cache** hot reads (Redis, in-memory) ([[Quick Hits]]).
3. **Connection pooling** so the app doesn't open a connection per request.
4. **Scale up** (bigger instance): simple, has a ceiling.
5. **Read replicas**: send reads to copies, writes to the primary.
6. **Partition tables** (by date or key) to keep working sets small.
7. **Shard** across databases when one primary can't take the write load.
8. **Separate workloads**: reporting database, search index, CQRS read model ([[CQRS]]).

## Vertical vs horizontal

| | Vertical (scale up) | Horizontal (scale out) |
|---|---|---|
| How | Bigger machine | More machines |
| Complexity | Low | High |
| Limit | Hardware ceiling, downtime to resize | Mostly application and data-model design |
| Failure | Single point of failure | Redundancy possible |

## Replication

| Mode | Behavior | Trade-off |
|---|---|---|
| Synchronous | Primary waits for replica to confirm | No data loss, higher write latency |
| Asynchronous | Primary doesn't wait | Fast writes, **replication lag**: replicas can serve slightly stale reads |

Read-your-writes problem: after writing, a read from a lagging replica may miss the change. Route that user's next reads to the primary, or use session consistency.

## Partitioning vs sharding
- **Partitioning**: split one table into pieces inside **one** database (by range, list or hash), e.g. transactions by month. Helps pruning, maintenance and archiving.
- **Sharding**: split data across **multiple databases/servers** by a **shard key** (e.g. user id). Scales writes and size; makes cross-shard queries and transactions hard. A poor shard key creates **hot spots**.

## By engine

| Engine | Scaling tools |
|---|---|
| **SQL Server** | Always On availability groups with readable secondaries, table partitioning, columnstore for analytics, Elastic Pool / Hyperscale on Azure SQL |
| **PostgreSQL** | Streaming replicas (read replicas), declarative partitioning, `pgBouncer` for pooling, logical replication, Citus for sharding ([[PostgreSQL for SQL Server Developers]]) |
| **Azure Cosmos DB** | Automatic horizontal **partitioning by partition key**, throughput in **RUs** (manual or autoscale), multi-region replication; choose a key with high cardinality that spreads load and appears in most queries |

## CAP and consistency (one paragraph)
In a partitioned distributed system you choose between **consistency** and **availability** during a network partition. Relational primaries favor consistency; many NoSQL stores let you tune it (Cosmos DB offers five consistency levels from strong to eventual).

## Interview Q&A

> [!question]- How would you scale a read-heavy database?
> Optimize queries and indexes, add caching, then add read replicas and route read-only traffic there, watching replication lag.

> [!question]- How would you scale a write-heavy one?
> Reduce write amplification and indexes, batch writes, partition, then shard by a well-chosen key; consider queues to smooth spikes.

> [!question]- What is a good Cosmos DB partition key?
> High cardinality, evenly distributed writes and reads, and present in your most common query filters so queries stay single-partition.

> [!question]- Partitioning vs sharding?
> Partitioning splits within one database; sharding splits across servers.

> [!question]- Why not just scale up?
> It's the simplest first step, but it has a ceiling, costs rise steeply, and it remains a single point of failure.

> [!tip] Your experience
> You optimized Cosmos DB queries over large-scale financial data (NAF) and SQL queries and stored procedures (TNW). Frame scaling answers from there: "first I'd look at the queries and access pattern, as I did when I removed redundant table queries".

Related: [[ORM and EF Core]] · [[Load Balancing]] · [[CQRS]] · [[PostgreSQL for SQL Server Developers]]
