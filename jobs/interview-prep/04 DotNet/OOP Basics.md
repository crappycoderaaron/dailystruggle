---
title: OOP Basics
tags: [dotnet, csharp, oop, interview]
aliases: [OOP, OOPS, Object-Oriented Programming, Four pillars of OOP, Encapsulation, Abstraction, Inheritance, Polymorphism]
---
# OOP Basics

> [!abstract] Definition (brief)
> **Object-oriented programming** organizes code into **objects**: bundles of data (fields, properties) and behavior (methods) created from **classes**. Four ideas hold it together: **encapsulation** (hide state behind a safe surface), **abstraction** (show what, hide how), **inheritance** (reuse and specialize), **polymorphism** (one call, different behavior). Each snippet below stands alone.

## Class and object

```csharp
public class Account                                   // class: the blueprint
{
    public string Owner { get; }
    public decimal Balance { get; private set; }

    public Account(string owner) => Owner = owner;     // constructor: builds a valid object

    public void Deposit(decimal amount) => Balance += amount;   // behavior
}

var acc = new Account("Sam");                          // object: one instance made from the blueprint
acc.Deposit(100m);
```

## 1. Encapsulation: hide state, expose a safe surface

```csharp
public class Account
{
    private decimal _balance;                          // hidden state
    public decimal Balance => _balance;                // read-only view

    public void Deposit(decimal amount)
    {
        if (amount <= 0) throw new ArgumentOutOfRangeException(nameof(amount));
        _balance += amount;                            // only valid changes get in
    }
}
// acc.Balance = 999;   // Error: no setter. The only way in is Deposit.
```
Invariants live in one place, and the internals can change without breaking callers. The keywords that make it work are in [[Access Modifiers]].

## 2. Abstraction: show what, hide how

```csharp
public interface INotifier
{
    Task SendAsync(string to, string message);         // what: "send a message"
}

public class EmailNotifier : INotifier
{
    public Task SendAsync(string to, string message)
        => /* SMTP details are hidden here */ Task.CompletedTask;
}
```
Callers depend on `INotifier`, not on SMTP. Interfaces and abstract classes are the two tools (compared below).

## 3. Inheritance: reuse and specialize ("is-a")

```csharp
public abstract class BankAccount                      // abstract: cannot be created directly
{
    public decimal Balance { get; protected set; }     // subclasses may change it
    public abstract decimal MonthlyFee();              // every subclass must supply this
    public virtual string Describe() => $"Balance {Balance}";   // subclasses may override this
}

public class SavingsAccount : BankAccount              // a SavingsAccount IS a BankAccount
{
    public override decimal MonthlyFee() => 0m;
}

public class CurrentAccount : BankAccount
{
    public override decimal MonthlyFee() => 5m;
    public override string Describe() => "Current: " + base.Describe();   // extend, don't replace
}
```
A class has **one** base class but can implement **many** interfaces. Constructors are not inherited (a derived class calls `base(...)`). `sealed` stops further inheritance.

## 4. Polymorphism: one call, different behavior

**Run time (overriding).** The real type of the object picks the method.
```csharp
BankAccount[] accounts = { new SavingsAccount(), new CurrentAccount() };
foreach (var a in accounts)
    Console.WriteLine(a.MonthlyFee());                 // each object answers with its own override
```

**Compile time (overloading).** The argument types pick the method.
```csharp
public class Printer
{
    public void Print(int n)    => Console.WriteLine($"int {n}");
    public void Print(string s) => Console.WriteLine($"string {s}");   // same name, different parameters
}
```

**Through an interface.** Unrelated types, one call.
```csharp
public class TelegramNotifier : INotifier
{
    public Task SendAsync(string to, string message) => Task.CompletedTask;   // Telegram details hidden here
}

INotifier[] channels = { new EmailNotifier(), new TelegramNotifier() };
foreach (var n in channels)
    await n.SendAsync("ops", "report ready");          // same call, each channel does its own thing
```

## Abstract class vs interface

| | Abstract class | Interface |
|---|---|---|
| Models | "is-a" with shared state and code | "can-do" contract |
| Instance fields | Yes | No |
| Constructors | Yes | No |
| Inheritance | A class inherits one | A class implements many |
| Default code | Yes | Yes, since C# 8 (default interface methods) |
| Create with `new` | No | No |
| Members default to | `private` | `public` |

## Composition over inheritance ("has-a")

```csharp
public class ReportJob                                 // HAS a notifier instead of BEING one
{
    private readonly INotifier _notifier;
    public ReportJob(INotifier notifier) => _notifier = notifier;   // swap Email for Telegram, no subclassing
    public Task RunAsync() => _notifier.SendAsync("ops", "report ready");
}
```
Looser coupling and easy to test. This is the idea behind [[Dependency Injection]] and the "D" in [[SOLID]].

## Cheat sheet

| Pillar | One line | C# tools |
|---|---|---|
| Encapsulation | Hide state, expose a safe surface | `private` fields, properties, `private set` |
| Abstraction | Show what it does, hide how | `interface`, `abstract class` |
| Inheritance | Reuse and specialize ("is-a") | `: BaseClass`, `base`, `protected`, `sealed` |
| Polymorphism | One call, different behavior | `virtual` and `override`, interfaces, overloads |

## Interview Q&A

> [!question]- Explain the four pillars in one breath.
> Encapsulation keeps state private and exposes a safe surface. Abstraction shows what an object does and hides how. Inheritance lets a type reuse and specialize another ("is-a"). Polymorphism lets one call run different behavior depending on the real type of the object.

> [!question]- Encapsulation vs abstraction?
> Encapsulation protects state (private fields, controlled access). Abstraction simplifies the view (an interface or abstract class that says what, not how). One guards the inside, the other shapes the outside.

> [!question]- Overloading vs overriding?
> Overloading: the same method name with different parameters, chosen at compile time. Overriding: a derived class replaces a `virtual` or `abstract` base method, chosen at run time from the object's real type.

> [!question]- What is the difference between `override` and `new`?
> `override` takes part in polymorphism. `new` only hides the base member, so a base-typed reference still calls the base version.
> ```csharp
> class A { public virtual string Who() => "A"; }
> class B : A { public override string Who() => "B"; }
> class C : A { public new string Who() => "C"; }
> A x = new B(); x.Who();   // "B"  (overridden)
> A y = new C(); y.Who();   // "A"  (hidden, not overridden)
> ```

> [!question]- Abstract class or interface?
> Use an interface for a capability or contract that unrelated types can share ("can-do"). Use an abstract class when closely related types share state or code ("is-a"). A class can implement many interfaces but inherit from only one class. Default to interfaces and composition.

> [!question]- Why prefer composition over inheritance?
> Inheritance ties a subclass to its base class's internals, so a change in the base can break every subclass, and a class gets only one base. Composition (holding another object behind an interface) keeps coupling low and lets you swap behavior. See [[Dependency Injection]].

> [!question]- Can a struct inherit from a class?
> No. Structs cannot derive from classes or other structs, but they can implement interfaces.

> [!todo] Fill in
> Where in code you wrote did you rely on one of these ideas (a base class, an interface, a `private set`)? Add one real example in your own words.

Related: [[Access Modifiers]] · [[SOLID]] · [[Design Patterns]] · [[Dependency Injection]] · [[Clean Architecture]]
