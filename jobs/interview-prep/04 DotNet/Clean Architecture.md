---
title: Clean Architecture
tags: [dotnet, architecture, interview]
aliases: [layered architecture, onion architecture, hexagonal, ports and adapters]
---
# Clean Architecture

> [!abstract] Definition (brief)
> **Clean Architecture** organizes code in concentric layers so that **business rules do not depend on frameworks, databases or UI**. Dependencies point **inward**: Presentation and Infrastructure depend on Application, which depends on Domain. The Domain knows about nothing else.

```mermaid
flowchart TB
    P[Presentation: API, Razor Pages, Angular] --> A[Application: use cases, interfaces, DTOs]
    A --> D[Domain: entities, value objects, rules]
    I[Infrastructure: EF Core, Cosmos, email, files] --> A
    I --> D
```

## Layers (from your earlier notes)

| Layer | Purpose | Knows about | Doesn't know about |
|---|---|---|---|
| **Presentation** | Handles UI/API requests and responses | Application | Domain details, Infrastructure |
| **Application** | Use cases and workflows; defines interfaces | Domain | Infrastructure, Presentation |
| **Domain** | Core business logic and rules | Nothing else | Everything else |
| **Infrastructure** | Implements external concerns (DB, email, queues) | Application, Domain | Presentation |

## Typical solution layout

```
MyApp.sln
├── MyApp.Domain            // entities, value objects, domain events, interfaces for domain services
├── MyApp.Application       // use cases (commands/queries), DTOs, IWalletRepository, validators
├── MyApp.Infrastructure    // EF Core DbContext, repositories, email/SMS, Cosmos client
└── MyApp.Web               // Razor Pages / API controllers, DI wiring (Program.cs)
```

## How a request flows

```csharp
// Presentation: thin, only maps request ↔ response
[ApiController, Route("api/[controller]")]
public class OrdersController(IGetOrderDetails useCase) : ControllerBase
{
    [HttpGet("{id}")]
    public async Task<IActionResult> Get(int id, CancellationToken ct)
        => (await useCase.ExecuteAsync(id, ct)) is { } dto ? Ok(dto) : NotFound();
}

// Application: orchestrates, depends on abstractions
public class GetOrderDetails(IOrderRepository repo) : IGetOrderDetails
{
    public async Task<OrderDto?> ExecuteAsync(int id, CancellationToken ct)
        => (await repo.GetByIdAsync(id, ct))?.ToDto();
}
public interface IOrderRepository { Task<Order?> GetByIdAsync(int id, CancellationToken ct); }   // defined here

// Infrastructure: implements it
public class OrderRepository(AppDbContext db) : IOrderRepository
{
    public Task<Order?> GetByIdAsync(int id, CancellationToken ct) =>
        db.Orders.Include(o => o.Items).FirstOrDefaultAsync(o => o.Id == id, ct);
}

// Wiring (Presentation / composition root)
builder.Services.AddScoped<IOrderRepository, OrderRepository>();
builder.Services.AddScoped<IGetOrderDetails, GetOrderDetails>();
```

## Benefits and costs
- **Testable**: domain and use cases run without a database or web server.
- **Replaceable**: swap SQL Server for PostgreSQL or Cosmos by changing Infrastructure.
- **Maintainable**: clear place for each kind of code; slim controllers and page models.
- **Cost**: more projects and mapping code; unnecessary for tiny apps.

## Relationship to other topics
- [[DDD]] fills the Domain layer; [[CQRS]] shapes the Application layer.
- [[Dependency Injection]] wires inward-pointing dependencies at the composition root.
- Razor Pages and MVC both fit as the Presentation layer: see [[PageModel and SSR]].

## Interview Q&A

> [!question]- What is the dependency rule?
> Source-code dependencies point inward only. Inner layers define interfaces; outer layers implement them.

> [!question]- Where do interfaces like `IOrderRepository` live and why?
> In Application (or Domain). Infrastructure implements them, so the core never references EF Core or SQL.

> [!question]- Clean Architecture vs a classic 3-tier (UI / BLL / DAL)?
> In 3-tier the business layer depends on the data layer. In Clean Architecture it's inverted: data access depends on the application core.

> [!question]- How do you keep controllers clean?
> They bind input, call one use case, map the result to an HTTP response. No business rules, no data access.

> [!question]- Is it too much for a small project?
> Possibly. Start with a simple layered structure and introduce boundaries as complexity grows.

> [!tip] Your experience
> Your Razor Pages work on .NET 6 and the microservices-based architecture at NAF are both places to connect this: where did the business rules live, and what did you move out of controllers or code-behind?

Related: [[DDD]] · [[CQRS]] · [[SOLID]] · [[Dependency Injection]] · [[PageModel and SSR]]
