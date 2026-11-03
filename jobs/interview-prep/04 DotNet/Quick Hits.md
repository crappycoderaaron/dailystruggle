---
title: Quick Hits
tags: [dotnet, csharp, interview]
aliases: [boxing, unboxing, Redis, DbContext lifetime, C# basics]
---
# Quick Hits (short answers you should have ready)

> [!abstract] Definition (brief)
> A grab-bag of small .NET and C# topics that interviewers love for warm-ups: boxing, value vs reference types, caching with Redis, and why `DbContext` is scoped.

## Boxing and unboxing
**Boxing** converts a value type (`int`, `struct`, `bool`) to `object`, allocating a copy on the heap. **Unboxing** casts it back and needs the **exact** type.

```csharp
int n = 10;
object o = n;         // boxing: heap allocation + copy
int m = (int)o;       // unboxing
double d = (double)o; // InvalidCastException: unbox as int first, then convert
```
Frequent boxing is slow and creates garbage; **generics** (`List<int>`) were introduced to avoid it.

## Value vs reference types

| | Value type (`int`, `struct`, `enum`) | Reference type (`class`, `string`, arrays, delegates) |
|---|---|---|
| Stored | Inline (stack or inside the containing object) | Heap, variable holds a reference |
| Copy | Copies the value | Copies the reference |
| Default | `0` / zeroed | `null` |

`string` is an immutable reference type; use `StringBuilder` for many concatenations.

## Caching with Redis (`IDistributedCache`)
Redis is an in-memory key-value store: sub-millisecond reads, shared across servers. Used for caching, session storage, pub/sub and distributed locks.

```csharp
// dotnet add package Microsoft.Extensions.Caching.StackExchangeRedis
builder.Services.AddStackExchangeRedisCache(o =>
{
    o.Configuration = builder.Configuration.GetConnectionString("Redis");
    o.InstanceName = "wallet:";
});

public async Task<RateDto> GetRateAsync(string pair, IDistributedCache cache, CancellationToken ct)
{
    var json = await cache.GetStringAsync($"rate:{pair}", ct);
    if (json is not null) return JsonSerializer.Deserialize<RateDto>(json)!;     // cache hit

    var rate = await _api.FetchAsync(pair, ct);                                   // cache miss
    await cache.SetStringAsync($"rate:{pair}", JsonSerializer.Serialize(rate),
        new DistributedCacheEntryOptions { AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5) }, ct);
    return rate;
}
```
`IMemoryCache` is per process (fast, not shared). **HybridCache** (`Microsoft.Extensions.Caching.Hybrid`) layers memory + distributed and adds stampede protection. Think about **invalidation** and **TTL** before caching anything financial.

## `DbContext` lifetime

| Registration | Verdict | Why |
|---|---|---|
| `AddDbContext` (scoped) | ✅ Default | One per HTTP request; consistent tracking, one unit of work |
| Transient | ⚠️ Rare | New context on every injection, several contexts in one request |
| Singleton | ❌ Dangerous | Not thread-safe, entities pile up (memory leak), stale data |

In background services create a scope (or use `IDbContextFactory<T>`) per unit of work: see [[Dependency Injection]].

## Other short ones

> [!question]- `const` vs `readonly`?
> `const` is a compile-time constant, inlined at build. `readonly` is assigned at declaration or in a constructor, evaluated at runtime.

> [!question]- `struct` vs `class`?
> Structs are value types, good for small immutable data; classes are reference types with identity and inheritance.

> [!question]- `record`?
> A reference (or `record struct` value) type with value-based equality, `with` copies and concise syntax. Ideal for DTOs and commands.

> [!question]- `IEnumerable` vs `ICollection` vs `IList`?
> `IEnumerable`: iterate only. `ICollection`: adds count and add/remove. `IList`: adds index access.

> [!question]- `==` vs `Equals` vs `ReferenceEquals`?
> `==` is overloaded (strings compare by value), `Equals` is virtual value equality, `ReferenceEquals` compares identity.

> [!question]- What is garbage collection?
> The CLR frees unreachable heap objects automatically, using generations (0, 1, 2) so short-lived objects are cheap to collect. Dispose unmanaged resources with `IDisposable`/`using`.

> [!question]- `Dispose` vs finalizer?
> `Dispose` is deterministic cleanup you call (or `using`). A finalizer runs non-deterministically as a safety net.

> [!question]- Nullable reference types?
> Compiler annotations (`string?`) that warn about possible null dereferences; enabled with `<Nullable>enable</Nullable>`.

Related: [[ORM and EF Core]] · [[LINQ]] · [[Async TPL PLINQ]] · [[Database Scaling]]
