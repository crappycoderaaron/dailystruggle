---
title: ORM and EF Core
tags: [dotnet, orm, efcore, sql, interview]
aliases: [ORM, Entity Framework, EF Core, Dapper]
---
# ORM and EF Core

> [!abstract] Definition (brief)
> An **ORM (Object-Relational Mapper)** maps database tables to classes so you read and write data as objects instead of hand-written SQL. **Entity Framework Core** is Microsoft's ORM for .NET: a `DbContext` tracks changes to entities, translates **LINQ** to SQL, and manages schema with **migrations**. Providers exist for SQL Server, PostgreSQL (Npgsql), SQLite and Cosmos DB.

## Choosing a data access tool

| Tool | Level | Use when |
|---|---|---|
| ADO.NET | Raw SQL, readers | Maximum control, legacy code |
| **Dapper** | Micro-ORM: SQL in, objects out | Hot paths, reporting queries, stored procedures |
| **EF Core** | Full ORM: tracking, migrations, LINQ | CRUD-heavy apps, productivity, domain models |
| EF6 | Old full ORM on .NET Framework | Legacy Framework apps |

Mixing is normal: EF Core for writes and simple reads, Dapper for a few heavy queries.

## Core pieces

```csharp
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> o) : base(o) { }
    public DbSet<Wallet> Wallets => Set<Wallet>();
    public DbSet<Transaction> Transactions => Set<Transaction>();

    protected override void OnModelCreating(ModelBuilder b)
    {
        b.Entity<Wallet>().HasMany(w => w.Transactions).WithOne().HasForeignKey(t => t.WalletId);
        b.Entity<Wallet>().Property(w => w.RowVersion).IsRowVersion();       // optimistic concurrency
        b.Entity<Transaction>().HasIndex(t => new { t.WalletId, t.CreatedAt });
    }
}

// Program.cs  (scoped by default: one DbContext per request)
builder.Services.AddDbContext<AppDbContext>(o => o.UseSqlServer(cs));   // or UseNpgsql(cs) for PostgreSQL
```

Migrations: `dotnet ef migrations add AddIndex` → `dotnet ef database update`.

## Loading related data

| Strategy | How | Risk |
|---|---|---|
| Eager | `.Include(w => w.Transactions)` | Cartesian explosion on many collections (use `.AsSplitQuery()`) |
| Explicit | `context.Entry(w).Collection(x => x.Transactions).LoadAsync()` | More code |
| Lazy | Proxies load on access | Hidden N+1 queries |
| **Projection** | `.Select(w => new WalletDto(...))` | Best: only needed columns, no tracking |

## Performance habits

```csharp
// Read-only: no change tracking, project to a DTO
var dto = await db.Wallets.AsNoTracking()
    .Where(w => w.UserId == userId)
    .Select(w => new WalletDto(w.Id, w.Balance))
    .ToListAsync(ct);

// Set-based update without loading entities (EF Core 7+)
await db.Transactions.Where(t => t.Status == "Pending" && t.CreatedAt < cutoff)
    .ExecuteUpdateAsync(s => s.SetProperty(t => t.Status, "Expired"), ct);

// Keyset pagination instead of OFFSET for deep pages
var page = await db.Transactions.Where(t => t.Id > lastId).OrderBy(t => t.Id).Take(50).ToListAsync(ct);
```
- Index columns used in `WHERE` / `JOIN` / `ORDER BY`.
- Avoid N+1; avoid `ToList()` before filtering.
- Use `ToQueryString()` or logging to read the SQL.
- Batch writes: EF batches `SaveChanges`; use bulk libraries or `ExecuteUpdate` for large jobs.

## Transactions and concurrency

```csharp
await using var tx = await db.Database.BeginTransactionAsync(ct);
wallet.Withdraw(amount);                  // domain rule
db.Transactions.Add(new Transaction(...));
await db.SaveChangesAsync(ct);            // throws DbUpdateConcurrencyException if RowVersion changed
await tx.CommitAsync(ct);
```
`SaveChanges` is already one transaction; use an explicit one when combining several `SaveChanges` calls or raw SQL.

## Cosmos DB provider (NoSQL)
- Data is split into **partitions** by a **partition key**; queries that include the key are cheap, **cross-partition** queries cost more.
- Cost is measured in **Request Units (RUs)**; reduce by querying by key, projecting fewer fields, and avoiding scans.
- EF Core's Cosmos provider maps entities to JSON documents (no joins across containers).

## Interview Q&A

> [!question]- What is an ORM and what are the trade-offs?
> It removes boilerplate and maps rows to objects, with migrations and LINQ. The cost is hidden queries and less control, so you must watch the generated SQL.

> [!question]- EF Core vs Dapper?
> EF Core: productivity and features. Dapper: speed and control over SQL. Many apps use both.

> [!question]- What is change tracking?
> The `DbContext` remembers loaded entities and their original values, and `SaveChanges` writes only what changed. `AsNoTracking()` skips it for read-only queries.

> [!question]- What is the N+1 problem?
> One query for the list plus one per row for related data. Fix with `Include`, projection, or a join.

> [!question]- Why is `DbContext` registered as scoped?
> It is not thread-safe and holds tracked entities, so one instance per request keeps data consistent and avoids leaks. See [[Quick Hits]].

> [!question]- How do you handle concurrent edits?
> A concurrency token (`RowVersion`). EF adds it to the `WHERE` clause; a mismatch throws `DbUpdateConcurrencyException`, and you retry or tell the user.

> [!tip] Your experience
> You used SQL Server (queries and stored procedures) at TNW and Cosmos DB on Azure at NAF, and in both removed redundant API calls and table queries. Be ready to explain *how* you spotted them (logs, profiler, network tab, RU charge) and what replaced them.

Related: [[LINQ]] · [[Dependency Injection]] · [[Database Scaling]] · [[PostgreSQL for SQL Server Developers]] · [[Quick Hits]]
