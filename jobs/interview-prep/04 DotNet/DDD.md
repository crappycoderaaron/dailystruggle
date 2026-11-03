---
title: DDD
tags: [dotnet, architecture, ddd, interview]
aliases: [Domain-Driven Design, aggregate, bounded context, value object]
---
# DDD (Domain-Driven Design)

> [!abstract] Definition (brief)
> **Domain-Driven Design** is an approach where the software model mirrors the business domain. Developers and domain experts share a **ubiquitous language**, split the system into **bounded contexts**, and put business rules inside the model (**entities, value objects, aggregates**) instead of scattered across services and controllers.

## Strategic design (the big picture)
- **Ubiquitous language**: one vocabulary used by the business and the code (`Wallet`, `Withdrawal`, `Settlement`).
- **Bounded context**: a boundary in which a model and its terms have one meaning. "Customer" in Billing differs from "Customer" in Support.
- **Context map**: how contexts relate (shared kernel, customer/supplier, anti-corruption layer).

## Tactical building blocks

| Block | What it is | Example |
|---|---|---|
| **Entity** | Has identity that persists over time | `Wallet` (Id) |
| **Value object** | Defined by its values, immutable, no identity | `Money(100, "INR")`, `Address` |
| **Aggregate** | A cluster of objects treated as one consistency unit | `Wallet` + its `Transactions` |
| **Aggregate root** | The only entry point into the aggregate | `Wallet` |
| **Repository** | Loads and saves aggregates | `IWalletRepository` |
| **Domain service** | Rule that doesn't belong to one entity | `TransferService` |
| **Domain event** | Something that happened, in past tense | `FundsWithdrawn` |
| **Factory** | Complex creation logic | `Wallet.Open(owner)` |

## A rich model (illustrative, not your code)

```csharp
public readonly record struct Money(decimal Amount, string Currency)
{
    public static Money operator -(Money a, Money b) =>
        a.Currency == b.Currency ? new(a.Amount - b.Amount, a.Currency)
                                 : throw new DomainException("Currency mismatch");
}

public class Wallet                                        // aggregate root
{
    private readonly List<WalletTransaction> _transactions = new();
    private readonly List<IDomainEvent> _events = new();

    public Guid Id { get; private set; }
    public Money Balance { get; private set; }
    public IReadOnlyList<WalletTransaction> Transactions => _transactions;
    public IReadOnlyList<IDomainEvent> Events => _events;

    public void Withdraw(Money amount)
    {
        if (amount.Amount <= 0)            throw new DomainException("Amount must be positive");
        if (Balance.Amount < amount.Amount) throw new DomainException("Insufficient funds");   // invariant

        Balance -= amount;
        _transactions.Add(WalletTransaction.Withdrawal(amount));
        _events.Add(new FundsWithdrawn(Id, amount));          // raised, handled after commit
    }
}
```
**Anemic model** (smell): entities are just property bags and all rules live in services. In a rich model the invariants live *in the aggregate*, so they can't be bypassed.

## Rules of thumb for aggregates
- Keep them small; reference other aggregates **by id**, not by object.
- One transaction changes **one** aggregate; use domain events for the rest.
- Enforce invariants inside the root; expose behavior, not setters.

## Where DDD sits
Domain layer in [[Clean Architecture]]; commands/queries in [[CQRS]]; persistence via [[ORM and EF Core]] (EF Core can map private setters, value objects as owned types, and collections as backing fields).

## How to answer "What is DDD?" (from your old prep, shortened)
> "Domain-Driven Design is an approach where we model the software closely around the core business domain. It uses entities, value objects, aggregates and bounded contexts to put real business rules into the code, and developers work with domain experts on a shared language so the software evolves with the business."

## Interview Q&A

> [!question]- Entity vs value object?
> Entities are tracked by identity (two wallets with the same balance are different). Value objects are equal when their values are equal and are immutable (`Money`).

> [!question]- What is an aggregate and why?
> A boundary that protects invariants and defines the transaction scope. Always go through the root.

> [!question]- What is a bounded context?
> A boundary where terms and models have a single clear meaning; different contexts may model the same real-world thing differently.

> [!question]- Do you use DDD for every project?
> No. It pays off in complex domains (finance, logistics). For simple CRUD it adds overhead.

> [!question]- Anemic vs rich domain model?
> Anemic: data only, logic elsewhere. Rich: data and behavior together, invariants enforced by the model.

> [!tip] Your experience
> Fintech (wallets, deposits, withdrawals, mortgage lending) is a classic DDD domain. You can use it as an example of *why* invariants like "no overdraft" belong in the model, but only describe what your code actually did. If you didn't apply DDD formally, say you followed layered design and kept rules out of controllers.

Related: [[Clean Architecture]] · [[CQRS]] · [[SOLID]] · [[Design Patterns]]
