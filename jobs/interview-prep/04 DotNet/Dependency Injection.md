---
title: Dependency Injection
tags: [dotnet, di, ioc, interview]
aliases: [DI, IoC, Inversion of Control, service lifetimes]
---
# Dependency Injection (DI)

> [!abstract] Definition (brief)
> **Dependency Injection** is a technique where a class receives the objects it depends on (usually through its constructor) instead of creating them. An **IoC container** builds and wires those objects and controls their **lifetime**. Result: loose coupling, easy testing and swappable implementations. ASP.NET Core has a built-in container.

## Without vs with DI

```csharp
// Tight coupling: hard to test or replace
public class TransferService { private readonly SmtpEmailSender _email = new(); }

// DI: depends on an abstraction, receives it
public interface IEmailSender { Task SendAsync(string to, string body); }

public class TransferService
{
    private readonly IEmailSender _email;
    public TransferService(IEmailSender email) => _email = email;
}

// Program.cs
builder.Services.AddScoped<IEmailSender, SmtpEmailSender>();
builder.Services.AddScoped<TransferService>();
```

## Lifetimes

| Lifetime | Created | Use for |
|---|---|---|
| **Transient** | Every time it is requested | Light, stateless services |
| **Scoped** | Once per scope (per HTTP request) | `DbContext`, unit-of-work style services |
| **Singleton** | Once for the app's life | Caches, configuration, thread-safe stateless services |

> [!warning] Captive dependency
> A **singleton must not depend on a scoped service**: the scoped instance gets captured and lives forever (e.g. a stale `DbContext`). In development ASP.NET Core validates scopes and throws. Resolve scoped services inside a created scope instead.

## Background work needs its own scope

```csharp
public class ReminderWorker : BackgroundService          // a singleton
{
    private readonly IServiceScopeFactory _scopes;
    public ReminderWorker(IServiceScopeFactory scopes) => _scopes = scopes;

    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromMinutes(5));
        while (await timer.WaitForNextTickAsync(ct))
        {
            using var scope = _scopes.CreateScope();     // fresh scoped services per tick
            var notifier = scope.ServiceProvider.GetRequiredService<INotificationService>();
            await notifier.SendDueAlertsAsync(ct);
        }
    }
}
// builder.Services.AddHostedService<ReminderWorker>();
```

## More features
- **Options pattern**: `services.Configure<EmailOptions>(config.GetSection("Email"))` then inject `IOptions<EmailOptions>`.
- **Keyed services** (.NET 8): `AddKeyedScoped<IPayment, Card>("card")` + `[FromKeyedServices("card")]`.
- **Multiple implementations**: inject `IEnumerable<IValidator>` to get them all.
- **Decorators**: wrap a service for logging or caching (Scrutor or manual registration).
- **Factory registration**: `AddScoped<IClient>(sp => new Client(sp.GetRequiredService<IOptions<X>>().Value))`.

## .NET Framework equivalent
Framework MVC had no built-in container: Unity, Autofac, Ninject or manual factories were common, and Web Forms and Razor views on Framework were awkward to inject into. ASP.NET Core injects into controllers, Razor `PageModel`s, middleware, filters and views. See [[PageModel and SSR]].

## Interview Q&A

> [!question]- What problem does DI solve?
> It removes hard-coded dependencies, so classes are easier to test (inject a fake), to change (swap an implementation) and to reason about.

> [!question]- Explain Transient, Scoped, Singleton with an example.
> Transient: a new object per use (a small mapper). Scoped: one per request (`DbContext`). Singleton: one for the app (an in-memory cache).

> [!question]- What is a captive dependency?
> A longer-lived service holding a shorter-lived one, such as a singleton holding a scoped `DbContext`. It causes stale state and thread-safety bugs.

> [!question]- Constructor vs property vs method injection?
> Constructor injection is the default and makes dependencies explicit and required. The built-in container doesn't do property injection.

> [!question]- Is DI the same as the Dependency Inversion Principle?
> No. DIP is a design principle (depend on abstractions); DI is a technique to supply those dependencies. See [[SOLID]].

> [!tip] Your experience
> Your .NET 10 timer-scheduled notification service is a natural fit for the worker pattern above (a hosted service creating a scope per run). Be ready to explain how your service was triggered, how it got its dependencies, and how it handled failures.

Related: [[SOLID]] · [[ORM and EF Core]] · [[Middleware Filters Cross-cutting]] · [[Clean Architecture]]
