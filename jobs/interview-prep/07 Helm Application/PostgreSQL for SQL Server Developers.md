---
title: PostgreSQL for SQL Server Developers
tags: [helm, postgresql, sql, cheatsheet]
aliases: [Postgres cheat sheet, SQL Server vs PostgreSQL, Npgsql]
---
# PostgreSQL for SQL Server Developers

> [!abstract] Definition (brief)
> **PostgreSQL** is an open-source, standards-oriented relational database known for rich types (`jsonb`, arrays), strong SQL features and extensibility. If you know **SQL Server / T-SQL**, most concepts transfer; the differences are in syntax, identifiers, types, tooling and how concurrency and maintenance work (**MVCC and VACUUM**).

## Syntax differences you'll hit first

| Task | SQL Server (T-SQL) | PostgreSQL |
|---|---|---|
| Limit rows | `SELECT TOP 10 …` / `OFFSET … FETCH` | `LIMIT 10 OFFSET 20` |
| Auto id | `IDENTITY(1,1)` | `GENERATED ALWAYS AS IDENTITY` (or `SERIAL`) |
| Current time | `GETDATE()`, `SYSDATETIME()` | `NOW()`, `CURRENT_TIMESTAMP` |
| String concat | `+` or `CONCAT` | `\|\|` or `CONCAT` |
| Null default | `ISNULL(a, b)` | `COALESCE(a, b)` |
| Return inserted row | `OUTPUT inserted.*` | `RETURNING *` |
| Upsert | `MERGE` | `INSERT … ON CONFLICT (key) DO UPDATE …` |
| Case-insensitive match | collation (often CI by default) | `ILIKE`, or `citext`; **comparisons are case-sensitive** |
| Boolean | `bit` | `boolean` (`true/false`) |
| Big text | `nvarchar(max)` | `text` |
| GUID | `uniqueidentifier` | `uuid` |
| Date/time | `datetime2`, `datetimeoffset` | `timestamp`, **`timestamptz`** (prefer) |
| JSON | `nvarchar` + `JSON_VALUE` | native **`jsonb`** with operators (`->`, `->>`) and indexes |
| Stored code | Stored procedures, T-SQL | Functions (PL/pgSQL), procedures (`CREATE PROCEDURE`, PG 11+) |
| Temp tables | `#temp` | `CREATE TEMP TABLE` |
| Identifiers | `[Name]`, case-insensitive | `"Name"`; unquoted names fold to **lowercase** (use snake_case) |

```sql
-- Insert and get the id back
INSERT INTO voyages (vessel_id, origin, destination, departure)
VALUES (1, 'Vancouver', 'Nanaimo', now())
RETURNING id;

-- Upsert
INSERT INTO vessels (imo, name) VALUES ('9321483', 'MV Example')
ON CONFLICT (imo) DO UPDATE SET name = EXCLUDED.name;

-- jsonb
SELECT payload->>'status' FROM events WHERE payload @> '{"type":"departure"}';
```

## How it works differently
- **MVCC**: updates create new row versions; old ones are cleaned by **VACUUM** (autovacuum runs automatically). Heavily updated tables can bloat; watch `pg_stat_user_tables`.
- **Default isolation** is `READ COMMITTED`. `SERIALIZABLE` uses snapshot-based predicate locking and can fail with serialization errors you must retry.
- **No query hints** like SQL Server; tune with indexes, statistics (`ANALYZE`) and query shape.
- **Connections are processes**: use a pool (Npgsql pooling, `pgBouncer`) rather than hundreds of direct connections.
- **Schemas** are namespaces (`public` by default).

## Indexes

| Type | Use |
|---|---|
| **B-tree** (default) | Equality, ranges, sorting |
| **GIN** | `jsonb`, arrays, full-text search |
| **GiST** | Geometric/range types |
| **BRIN** | Huge append-only tables (e.g. time series) |
| **Partial** | `CREATE INDEX … WHERE status = 'active'` |
| **Covering** | `INCLUDE (col)` |

## Reading a plan

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM voyages WHERE status = 'active' ORDER BY departure DESC LIMIT 50;
```
Look for `Seq Scan` on large tables (missing index), big gaps between estimated and actual rows (stale statistics), and `Buffers` read counts. This is PostgreSQL's equivalent of the SQL Server execution plan.

## .NET with PostgreSQL (Npgsql + EF Core)

```csharp
builder.Services.AddDbContext<AppDbContext>(o =>
    o.UseNpgsql(builder.Configuration.GetConnectionString("Default"))
     .UseSnakeCaseNamingConvention());          // package: EFCore.NamingConventions
```
- `DateTime` ↔ `timestamptz` requires **UTC** values (`DateTime.UtcNow` / `DateTimeOffset`); local kinds throw.
- Enums, arrays, `jsonb` (`HasColumnType("jsonb")`) are supported.
- Migrations work the same: `dotnet ef migrations add …`.
- Raw: `NpgsqlDataSource` and Dapper for hot queries.

## Interview Q&A

> [!question]- Biggest differences between SQL Server and PostgreSQL?
> Syntax details (`LIMIT`, `RETURNING`, `ON CONFLICT`), lowercase identifier folding and case-sensitive comparisons, richer types (`jsonb`, arrays), MVCC with VACUUM, and tooling (`EXPLAIN ANALYZE`, `psql`).

> [!question]- How do you optimize a slow PostgreSQL query?
> `EXPLAIN (ANALYZE, BUFFERS)`, check for sequential scans and bad estimates, add or adjust indexes (partial, composite), `ANALYZE` for stats, rewrite the query, and check connection pooling.

> [!question]- What is VACUUM and why does it exist?
> MVCC leaves dead row versions after updates and deletes. VACUUM reclaims them and updates visibility info; autovacuum does it automatically.

> [!question]- When would you use `jsonb`?
> For semi-structured attributes or event payloads that you still want to query and index (GIN); keep core relational data in columns.

> [!question]- How does EF Core map time for PostgreSQL?
> `timestamptz` ↔ UTC `DateTime`/`DateTimeOffset`. Always store UTC.

> [!tip] Your experience
> Your SQL Server work (queries, stored procedures, optimization) carries straight over. Say that honestly, then show you know the specific differences above.

Related: [[Gap-Closing Plan]] · [[ORM and EF Core]] · [[Database Scaling]] · [[LINQ]]
