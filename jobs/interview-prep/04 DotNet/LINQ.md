---
title: LINQ
tags: [dotnet, csharp, linq, interview]
aliases: [Language Integrated Query]
---
# LINQ

> [!abstract] Definition (brief)
> **LINQ (Language Integrated Query)** is a set of C# features and methods for querying and transforming data (collections, XML, databases) with one consistent syntax. Over in-memory collections it runs as code (`IEnumerable<T>`); over a database with EF Core it is translated to SQL (`IQueryable<T>`).

## Two syntaxes, same result

```csharp
// Method syntax (most common)
var topSpenders = transactions
    .Where(t => t.Type == TxType.Withdrawal && t.CreatedAt >= from)
    .GroupBy(t => t.WalletId)
    .Select(g => new { WalletId = g.Key, Total = g.Sum(x => x.Amount), Count = g.Count() })
    .OrderByDescending(x => x.Total)
    .Take(10)
    .ToList();

// Query syntax
var q = from t in transactions
        where t.Type == TxType.Withdrawal && t.CreatedAt >= from
        group t by t.WalletId into g
        orderby g.Sum(x => x.Amount) descending
        select new { WalletId = g.Key, Total = g.Sum(x => x.Amount) };
```

## Operators you should be able to write blind

| Category | Operators |
|---|---|
| Filter / project | `Where`, `Select`, `SelectMany`, `OfType` |
| Order / page | `OrderBy`, `ThenBy`, `Skip`, `Take` |
| Group / join | `GroupBy`, `Join`, `GroupJoin` |
| Aggregate | `Count`, `Sum`, `Min`, `Max`, `Average`, `Aggregate` |
| Quantifiers | `Any`, `All`, `Contains` |
| Elements | `First`, `FirstOrDefault`, `Single`, `SingleOrDefault`, `Last` |
| Sets | `Distinct`, `Union`, `Intersect`, `Except` |
| Newer | `DistinctBy`, `MaxBy`, `MinBy`, `Chunk` (.NET 6); `CountBy`, `AggregateBy`, `Index` (.NET 9) |

```csharp
// Join
var rows = from w in wallets
           join u in users on w.UserId equals u.Id
           select new { u.Name, w.Balance };

// SelectMany flattens
var allTx = wallets.SelectMany(w => w.Transactions);
```

## Deferred vs immediate execution
A query is **not run** when you write it, only when you enumerate it (`foreach`, `ToList()`, `Count()`, `First()`).

```csharp
var q = list.Where(x => x > 5);   // nothing runs yet
list.Add(10);                      // affects the result
var result = q.ToList();           // runs now, includes 10
```

## `IEnumerable<T>` vs `IQueryable<T>`

| | `IEnumerable<T>` | `IQueryable<T>` |
|---|---|---|
| Runs | In memory, in your process | Translated to SQL (or other) by the provider |
| Lambdas | Delegates (`Func<>`) | Expression trees (`Expression<Func<>>`) |
| Use | LINQ to Objects | EF Core queries |

> [!warning] Classic mistake
> Calling `.ToList()` or `.AsEnumerable()` **before** `Where` pulls the whole table into memory and filters there. Filter, sort and page **before** materializing.

## Pitfalls
- **Multiple enumeration**: enumerating the same deferred query twice runs it twice (in EF, two SQL queries).
- **N+1**: looping over entities and touching a navigation property triggers a query per row. Use `Include` or project with `Select`.
- Using methods EF can't translate in `Where` (it throws or evaluates on the client).
- `Single` throws on 0 or 2+ results; `First` throws on 0; `...OrDefault` returns `null`/default.

## Interview Q&A

> [!question]- What is deferred execution?
> The query is just a description until you enumerate it. Benefits: composition and lazy evaluation. Risk: surprises when data changes or when it runs twice.

> [!question]- `Select` vs `SelectMany`?
> `Select` maps one-to-one. `SelectMany` maps each item to a collection and flattens the results.

> [!question]- `First` vs `FirstOrDefault` vs `Single`?
> `First` needs at least one. `FirstOrDefault` returns default when empty. `Single` requires exactly one.

> [!question]- How do you see the SQL EF generated?
> `query.ToQueryString()`, EF logging (`LogTo` or `ILogger`), or SQL Profiler / `pg_stat_statements`.

> [!question]- How do you speed up a slow LINQ-to-SQL query?
> Project only needed columns, `AsNoTracking()`, filter early, add indexes, avoid N+1, and page with keyset pagination for large sets.

> [!tip] Your experience
> You optimized SQL queries and removed redundant table queries at TNW. A good LINQ story is the same: "I found the same data being loaded repeatedly, then cut it down to one projected query."

Related: [[ORM and EF Core]] · [[Quick Hits]] · [[PostgreSQL for SQL Server Developers]]
