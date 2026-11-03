---
title: Design Patterns
tags: [dotnet, design-patterns, interview]
aliases: [GoF patterns, Singleton, Factory, Repository, Strategy, Builder, Decorator]
---
# Design Patterns

> [!abstract] Definition (brief)
> A **design pattern** is a named, reusable solution to a common design problem. They fall into **creational** (how objects are made), **structural** (how objects are composed) and **behavioral** (how objects communicate). In .NET several are built in: DI container, `IEnumerable`/iterator, `event`/Observer, middleware/chain of responsibility.

## Quick map

| Pattern | Type | Intent | .NET example |
|---|---|---|---|
| Singleton | Creational | One instance | `AddSingleton<T>()` |
| Factory | Creational | Hide creation logic | `IHttpClientFactory`, payment factory |
| Builder | Creational | Build complex objects step by step | `WebApplication.CreateBuilder`, `StringBuilder` |
| Adapter | Structural | Make an incompatible API fit | Wrapping a third-party SDK |
| Decorator | Structural | Add behavior by wrapping | Logging or caching around a service |
| Facade | Structural | Simple front for a subsystem | Application service over many calls |
| Strategy | Behavioral | Swap algorithms | Fee rules, payment methods |
| Observer | Behavioral | Notify subscribers | C# events, `IObservable<T>` |
| Mediator | Behavioral | Decouple senders from handlers | MediatR-style handlers |
| Repository | Enterprise | Collection-like data access | `IWalletRepository` |
| Unit of Work | Enterprise | Commit changes together | `DbContext.SaveChanges()` |

## Singleton: let DI own it

```csharp
// Classic (thread-safe) version
public sealed class Config
{
    private static readonly Lazy<Config> _i = new(() => new Config());
    public static Config Instance => _i.Value;
    private Config() { }
}
// In ASP.NET Core prefer: services.AddSingleton<IConfigCache, ConfigCache>();  (testable)
```
Use for logging, configuration, caches. Singletons must be thread-safe.

## Factory

```csharp
public interface IPaymentMethod { Task PayAsync(decimal amount); }

public class PaymentFactory
{
    private readonly IServiceProvider _sp;
    public PaymentFactory(IServiceProvider sp) => _sp = sp;
    public IPaymentMethod Create(string type) => type switch
    {
        "card" => _sp.GetRequiredService<CardPayment>(),
        "upi"  => _sp.GetRequiredService<UpiPayment>(),
        _ => throw new ArgumentOutOfRangeException(nameof(type)),
    };
}
```

## Strategy

```csharp
public interface IFeeStrategy { decimal Calculate(decimal amount); }
public class FlatFee : IFeeStrategy { public decimal Calculate(decimal a) => 2m; }
public class PercentFee : IFeeStrategy { public decimal Calculate(decimal a) => a * 0.01m; }

public class Checkout(IFeeStrategy fee) { public decimal Total(decimal a) => a + fee.Calculate(a); }
```

## Decorator (with DI)

```csharp
public class LoggingWalletService(IWalletService inner, ILogger<LoggingWalletService> log) : IWalletService
{
    public async Task<Wallet> GetAsync(int id)
    {
        log.LogInformation("Loading wallet {Id}", id);
        return await inner.GetAsync(id);
    }
}
// registration (manual or with Scrutor's Decorate<>)
```

## Repository and Unit of Work

```csharp
public interface IWalletRepository
{
    Task<Wallet?> GetAsync(int id, CancellationToken ct);
    Task AddAsync(Wallet w, CancellationToken ct);
}

public class WalletRepository(AppDbContext db) : IWalletRepository
{
    public Task<Wallet?> GetAsync(int id, CancellationToken ct) =>
        db.Wallets.Include(w => w.Transactions).FirstOrDefaultAsync(w => w.Id == id, ct);
    public async Task AddAsync(Wallet w, CancellationToken ct) => await db.Wallets.AddAsync(w, ct);
}
// Unit of Work = DbContext.SaveChangesAsync() commits everything in one transaction
```
Benefits: swap storage, test with fakes, keep queries in one place. Debate: `DbContext` already *is* a repository and unit of work, so a thin generic repository over it often adds little; a repository per aggregate with real domain queries does.

## Builder

```csharp
var report = new ReportBuilder()
    .ForWallet(42).Between(from, to).IncludeFees().AsPdf()
    .Build();
```

## Interview Q&A

> [!question]- Which patterns have you actually used?
> Name two or three honestly: Repository (data access), Strategy (rules or payment methods), Factory, and the DI container itself. Describe the problem each solved.

> [!question]- Singleton pitfalls?
> Hidden global state, thread-safety, hard to test. Registering as a DI singleton keeps it replaceable.

> [!question]- Strategy vs Factory?
> Factory decides **which object to create**. Strategy lets you **swap behavior** at runtime. They are often used together: a factory returns the right strategy.

> [!question]- Repository: still worth it with EF Core?
> For simple CRUD, using `DbContext` directly is fine. A repository helps when you want domain-specific queries, a seam for tests, or to hide the ORM behind aggregates ([[DDD]]).

> [!question]- Decorator vs middleware?
> Same idea (wrap and delegate) at different levels: decorator wraps a service, middleware wraps the HTTP request pipeline. See [[Middleware Filters Cross-cutting]].

Related: [[SOLID]] · [[Dependency Injection]] · [[CQRS]] · [[Clean Architecture]]
