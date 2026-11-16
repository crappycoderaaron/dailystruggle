---
title: Access Modifiers
tags: [dotnet, csharp, oop, interview]
aliases: [Access Specifiers, Accessibility Levels, public private protected internal, protected internal, private protected]
---
# Access Modifiers

> [!abstract] Definition (brief)
> **Access modifiers** are C# keywords that decide who can use a type or a member: `public`, `private`, `protected`, `internal`, and the two combinations `protected internal` and `private protected`. They are how C# enforces encapsulation (see [[OOP Basics]]). Reach is judged on two axes: the **assembly** (the compiled `.dll` or `.exe`, see [[DLL and Assemblies]]) and **inheritance** (a derived class).

## In brief
- **`public`**: no restriction. Code in any assembly can use it.
- **`private`**: only the declaring type (its own class or struct). Derived classes cannot use it, and neither can outside code through an instance.
- **`protected`**: the declaring class and classes derived from it, in any assembly. Not an unrelated class that holds an instance.
- **`internal`**: any code in the same assembly, derived or not, through an instance or not. Nothing outside the assembly.
- **`protected internal`**: `protected` **or** `internal`: the same assembly, plus derived classes in other assemblies.
- **`private protected`** *(C# 7.2, added here, not in the original table)*: `protected` **and** `internal`: the declaring class and its derived classes, but only inside the same assembly.

The declaring class can always use all of its own members. The table is about everyone else.

## Where each one can be reached

| Access modifier | Inside assembly, with inheritance | Inside assembly, with type | Outside assembly, with inheritance | Outside assembly, with type |
|---|:-:|:-:|:-:|:-:|
| `public` | ✓ | ✓ | ✓ | ✓ |
| `private` | ✗ | ✗ | ✗ | ✗ |
| `protected` | ✓ | ✗ | ✓ | ✗ |
| `internal` | ✓ | ✓ | ✗ | ✗ |
| `protected internal` | ✓ | ✓ | ✓ | ✗ |
| `private protected` *(added)* | ✓ | ✗ | ✗ | ✗ |

*With inheritance* means code inside a class derived from the declaring class. *With type* means code in an unrelated class that uses an object (instance) of the declaring type, such as `wallet.Reset()`.

**Memory hook:** `protected internal` is the wider one (either door opens it). `private protected` is the narrower one (both conditions must hold).

## Example: one class, two assemblies

```csharp
// Library.dll
public class Wallet
{
    public decimal Balance { get; private set; }   // anyone can read, only Wallet can write
    private decimal _dailyLimit = 500m;            // Wallet only
    protected void Audit(string note) { }          // Wallet and its subclasses, any assembly
    internal void Reconcile() { }                  // anything inside Library.dll
    protected internal void Reset() { }            // Library.dll, or a subclass anywhere
    private protected void Freeze() { }            // Wallet and subclasses inside Library.dll only
}
```

```csharp
// App.exe references Library.dll
public class SavingsWallet : Wallet                // derived class in another assembly
{
    void Demo()
    {
        Audit("ok");            // OK: protected
        Reset();                // OK: protected internal, reached through inheritance
        // Reconcile();         // Error: internal is invisible outside Library.dll
        // Freeze();            // Error: private protected needs the same assembly
        // _dailyLimit = 0;     // Error: private
    }
}

class Report                                       // unrelated class in another assembly
{
    void Show(Wallet w)
    {
        var b = w.Balance;      // OK: public getter
        // w.Audit("x");        // Error: protected needs a derived class
    }
}
```

## Defaults when you write no modifier

| Declaration | Default |
|---|---|
| Top-level class, struct, interface, enum or delegate | `internal` (only `public` or `internal` is allowed) |
| Member of a class or struct (fields, methods, nested types) | `private` |
| Member of an interface | `public` |
| Member of an enum | `public` (no modifier allowed) |

Pick the narrowest level that works and widen only when needed: `private`, then `internal`, then `protected`, then `public`. Keep fields `private` and expose behavior through methods and properties.

## Rules and traps

> [!warning] Common traps
> - A `protected` member is reached in a derived class **through the derived type**, not through a base-class reference. Inside `SavingsWallet`, `this.Audit()` works but `new Wallet().Audit()` is error CS1540.
> - A derived class cannot be more accessible than its base: `public class B : A` fails when `A` is `internal`.
> - A member cannot expose a less accessible type: a `public` method that returns an `internal` type does not compile.
> - Structs cannot declare `protected`, `protected internal` or `private protected` members, because structs do not inherit.
> - A property accessor can be narrower than its property (`public string Name { get; private set; }`), never wider.
> - `private` is per type, not per object: one `Wallet` can read another `Wallet`'s private field. A nested class can also read its container's private members.
> - `[assembly: InternalsVisibleTo("MyApp.Tests")]` lets a named assembly, usually a test project, see your `internal` members.

## Interview Q&A

> [!question]- `protected` vs `internal`?
> `protected` is about inheritance: the class and its derived classes, even in other assemblies. `internal` is about the assembly: any class in the same project, derived or not, and nothing outside it.

> [!question]- Is `protected internal` "and" or "or"?
> **Or**: the same assembly, or a derived class anywhere. `private protected` is **and**: a derived class, and only inside the same assembly.

> [!question]- Can a derived class see a base class's `private` member?
> No. Only the declaring type can, which includes other instances of the same type and nested types. Use `protected` (or a `protected` property) if subclasses need it.

> [!question]- What is the default access for a class and for its members?
> A top-level class is `internal`. Its members are `private`.

> [!question]- Why make fields `private` and expose properties?
> Encapsulation: the class controls how its state changes (validation, invariants), and its internals can change without breaking callers. A `private set` gives read-only access from outside. See [[OOP Basics]].

> [!question]- How can a unit-test project test `internal` types?
> Add `[assembly: InternalsVisibleTo("MyApp.Tests")]` to the production assembly.

> [!question]- Is `private` a security boundary?
> No. It is compile-time encapsulation. Reflection can still reach private members.

> [!todo] Fill in
> Where did you choose `internal`, `protected` or `private set` on purpose in code you wrote? Add one real example in your own words.

Related: [[OOP Basics]] · [[DLL and Assemblies]] · [[SOLID]] · [[Clean Architecture]]
