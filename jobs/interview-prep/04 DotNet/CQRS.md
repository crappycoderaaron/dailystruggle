---
title: CQRS
tags: [dotnet, architecture, cqrs, interview]
aliases: [Command Query Responsibility Segregation, commands and queries]
---
# CQRS

> [!abstract] Definition (brief)
> **Command Query Responsibility Segregation** separates operations that **change state (commands)** from operations that **read state (queries)**, using different models and often different handlers. Commands express intent (`WithdrawFunds`) and return little; queries return data and never change anything.

```mermaid
flowchart LR
    UI[UI / API] -->|Command| CH[Command handler] --> W[(Write model / DB)]
    W -. events / sync .-> R[(Read model / DB)]
    UI -->|Query| QH[Query handler] --> R
```

## Levels of CQRS

| Level | What you do | Complexity |
|---|---|---|
| 1. Logical | Separate command and query classes/handlers, same database | Low, big readability win |
| 2. Separate read model | Same DB, but queries use optimized projections / views / Dapper | Medium |
| 3. Separate stores | Write DB + read DB (or search index), synced via events | High: eventual consistency |
| + Event sourcing | Store events as the source of truth | Highest; only when auditing and history are core |

## Level 1 without any library

```csharp
// Command
public record WithdrawFundsCommand(Guid WalletId, decimal Amount);

public interface ICommandHandler<TCommand, TResult> { Task<TResult> HandleAsync(TCommand cmd, CancellationToken ct); }

public class WithdrawFundsHandler(AppDbContext db) : ICommandHandler<WithdrawFundsCommand, Result>
{
    public async Task<Result> HandleAsync(WithdrawFundsCommand c, CancellationToken ct)
    {
        var wallet = await db.Wallets.FindAsync([c.WalletId], ct);
        if (wallet is null) return Result.NotFound();
        wallet.Withdraw(c.Amount);                 // domain rule lives in the entity
        await db.SaveChangesAsync(ct);
        return Result.Ok();
    }
}

// Query: read-only projection, no tracking
public record GetBalanceQuery(Guid WalletId);
public class GetBalanceHandler(AppDbContext db)
{
    public Task<decimal?> HandleAsync(GetBalanceQuery q, CancellationToken ct) =>
        db.Wallets.AsNoTracking().Where(w => w.Id == q.WalletId).Select(w => (decimal?)w.Balance).FirstOrDefaultAsync(ct);
}

// Endpoint
app.MapPost("/wallets/{id}/withdraw", (Guid id, WithdrawDto dto, ICommandHandler<WithdrawFundsCommand, Result> h, CancellationToken ct)
    => h.HandleAsync(new(id, dto.Amount), ct));
```

> [!note] MediatR
> Many projects use the **MediatR** library to dispatch commands and queries. Newer versions moved to a commercial license, so check the current terms or use a source-generated mediator, Wolverine, or plain handlers like above.

## Benefits
- Small, focused handlers (fits [[SOLID]]); easy to test.
- Reads can be optimized independently (indexes, views, caches, replicas).
- Cross-cutting behaviors (validation, logging, transactions) can wrap handlers like a pipeline.

## Costs
- More classes and ceremony than simple CRUD.
- With separate stores you get **eventual consistency** and must handle sync failures.
- Overkill for small apps.

## Interview Q&A

> [!question]- When would you use CQRS?
> When reads and writes have very different shapes or scale (e.g. rich domain rules on write, fast denormalized views on read), or when you want clear use-case boundaries. Not for plain CRUD.

> [!question]- Does CQRS require event sourcing or two databases?
> No. Those are optional extensions. You can start with separate handlers on one database.

> [!question]- How do you keep read and write sides consistent?
> Same database: transactions. Separate stores: publish domain events after commit (outbox pattern) and update the read model; accept eventual consistency.

> [!question]- CQRS vs the Repository pattern?
> Different concerns. Repository abstracts persistence; CQRS organizes operations by intent. They can coexist: commands often use repositories, queries often skip them and project directly.

> [!question]- Can a command return data?
> Strictly it returns only success/failure or an id. In practice returning the created id or a result object is common.

Related: [[DDD]] · [[Clean Architecture]] · [[Design Patterns]] · [[ORM and EF Core]]
