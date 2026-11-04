---
title: SOLID
tags: [dotnet, design, solid, interview]
aliases: [SOLID principles, SRP, OCP, LSP, ISP, DIP]
---
# SOLID

> [!abstract] Definition (brief)
> **SOLID** is five object-oriented design principles that keep code easy to change and test: **S**ingle Responsibility, **O**pen/Closed, **L**iskov Substitution, **I**nterface Segregation, **D**ependency Inversion. They are guidelines for managing change, not rules to apply everywhere.

## S: Single Responsibility
*A class should have one reason to change.*

```csharp
// Bad: validates, saves and emails
class WithdrawalService { void Process(Withdrawal w) { /* validate */ /* SQL */ /* send email */ } }

// Good: one job each
class WithdrawalValidator { public Result Validate(Withdrawal w) => …; }
class WithdrawalRepository { public Task SaveAsync(Withdrawal w) => …; }
class WithdrawalNotifier { public Task NotifyAsync(Withdrawal w) => …; }
class WithdrawalService  { /* orchestrates the three */ }
```

## O: Open/Closed
*Open for extension, closed for modification.* Add behavior by adding code, not editing tested code.

```csharp
public interface IFeeRule { bool Applies(Payment p); decimal Fee(Payment p); }
public class CardFee : IFeeRule { … }
public class BankTransferFee : IFeeRule { … }      // new rule = new class, no edits elsewhere

public decimal TotalFee(Payment p, IEnumerable<IFeeRule> rules) =>
    rules.Where(r => r.Applies(p)).Sum(r => r.Fee(p));
```
(Strategy pattern is the usual way to achieve OCP.)

## L: Liskov Substitution
*A subtype must work wherever its base type is expected.*

```csharp
// Violation: Square changes the contract of Rectangle
class Rectangle { public virtual int W { get; set; } public virtual int H { get; set; } }
class Square : Rectangle { public override int W { set { base.W = base.H = value; } } }   // surprises callers

// Fix: don't force the hierarchy; use separate types or an IShape { Area() }
```
Signs of a violation: overrides that throw `NotSupportedException`, strengthen preconditions, or return something surprising.

## I: Interface Segregation
*Clients shouldn't depend on methods they don't use.*

```csharp
// Bad
interface IWalletOps { Deposit(); Withdraw(); ExportPdf(); SendStatement(); }
// Good
interface IWalletReader { … }   interface IWalletWriter { … }   interface IStatementExporter { … }
```

## D: Dependency Inversion
*High-level modules depend on abstractions, not on low-level details.*

```csharp
class TransferService
{
    private readonly IClock _clock;                // abstraction, easy to fake in tests
    private readonly IWalletRepository _repo;
    public TransferService(IClock clock, IWalletRepository repo) { _clock = clock; _repo = repo; }
}
```
DI containers supply the concrete types: see [[Dependency Injection]].

## Cheat sheet

| Principle | One line | Smell it fixes |
|---|---|---|
| SRP | One reason to change | "God" classes |
| OCP | Extend, don't edit | Long `if/else` or `switch` on type |
| LSP | Subtypes are substitutable | Overrides that throw or break callers |
| ISP | Small focused interfaces | Empty or throwing method implementations |
| DIP | Depend on abstractions | `new` everywhere, untestable code |

## Interview Q&A

> [!question]- Give a real example of SRP in your work.
> Pick one: separating validation, persistence and notification so each can change and be tested independently. Use an actual case from the wallet or mortgage work, and don't make one up.

> [!question]- How does OCP relate to Strategy?
> Strategy puts each algorithm behind an interface so new ones are added as new classes.

> [!question]- DIP vs DI vs IoC?
> DIP is the principle. IoC is the idea that a framework controls object creation and flow. DI is the technique used to supply dependencies.

> [!question]- When is SOLID overkill?
> Tiny scripts and throwaway code. Over-abstracting small apps with an interface per class adds noise. Apply it where change is likely.

Related: [[Design Patterns]] · [[Dependency Injection]] · [[Clean Architecture]] · [[DDD]]
