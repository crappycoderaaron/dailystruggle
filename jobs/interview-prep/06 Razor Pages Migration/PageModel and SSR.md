---
title: PageModel and SSR
tags: [dotnet, razor-pages, ssr, clean-architecture, interview]
aliases: [PageModel, Razor Pages, server-side rendering, slim controllers, clean controllers]
---
# PageModel, Server-Side Rendering and Clean Controllers

> [!abstract] Definition (brief)
> **Razor Pages** is the page-focused ASP.NET Core UI model: each page is a `.cshtml` view plus a `PageModel` class (`.cshtml.cs`) with **handler methods** (`OnGet`, `OnPostAsync`). The server renders HTML (**server-side rendering, SSR**), so pages load fully formed, work without heavy JavaScript and are SEO-friendly. Keeping the `PageModel` thin and moving rules into an application layer gives **clean, effective handlers** instead of bloated controllers.

## The pieces

```
Pages/
  Withdraw.cshtml        ← view (@page, @model)
  Withdraw.cshtml.cs     ← PageModel: handlers + bound properties
```

```cshtml
@page
@model WithdrawModel
<form method="post">                                      @* anti-forgery token added automatically *@
  <input asp-for="Input.Amount" class="form-control" />
  <span asp-validation-for="Input.Amount"></span>
  @if (Model.Error is not null) { <div class="alert">@Model.Error</div> }
  <button type="submit">Withdraw</button>
</form>
```

```csharp
public class WithdrawModel : PageModel
{
    private readonly IWithdrawFunds _withdraw;               // application-layer use case, injected
    public WithdrawModel(IWithdrawFunds withdraw) => _withdraw = withdraw;

    [BindProperty] public WithdrawInput Input { get; set; } = new();
    public string? Error { get; private set; }

    public void OnGet() { }

    public async Task<IActionResult> OnPostAsync(CancellationToken ct)
    {
        if (!ModelState.IsValid) return Page();             // re-render with validation messages

        var userId = User.FindFirst(ClaimTypes.NameIdentifier)!.Value;
        var result = await _withdraw.ExecuteAsync(userId, Input.Amount, ct);
        if (!result.Succeeded) { Error = result.Message; return Page(); }

        return RedirectToPage("Confirmation", new { id = result.TransactionId });   // Post-Redirect-Get
    }
}

public class WithdrawInput { [Range(1, 100000)] public decimal Amount { get; set; } }
```

## Why PageModel is useful for SSR
- **Cohesion**: markup and logic for one page live together; no jumping between Controller / View / ViewModel folders.
- **Handlers map to HTTP verbs**: `OnGet`, `OnPost`, plus named handlers (`OnPostWithdrawAsync` with `asp-page-handler="Withdraw"`).
- **Model binding + validation** with `[BindProperty]` and data annotations; `ModelState` drives the error UI.
- **Built-in anti-forgery** on form posts; encoding of output by default (XSS protection).
- **DI** straight into the constructor.
- **Testable**: instantiate the `PageModel`, call a handler, assert on the result.
- **Fast first paint, no SPA required**: ideal for forms, back-office pages and content sites.

## Clean architecture and clean controllers
Keep presentation code (PageModel or controller) down to: **bind input → call one use case → turn the result into a response.**

| Belongs in the PageModel / controller | Does **not** belong there |
|---|---|
| Binding and validating input | Business rules (limits, fees, overdraft) |
| Choosing the response (`Page()`, redirect, status code) | SQL, `DbContext` queries |
| Reading the user from claims | Sending emails, calling third-party APIs directly |

```
Presentation (Razor Pages / API)  →  Application (use cases, interfaces)  →  Domain (entities, rules)
                                         ↑ implemented by
                                   Infrastructure (EF Core, email, queues)
```
Full picture in [[Clean Architecture]]. Further ways to keep handlers clean:
- Put cross-cutting behavior in **middleware** and **page filters**, not in every handler ([[Middleware Filters Cross-cutting]]).
- Use **FluentValidation** or data annotations rather than inline `if` chains.
- Return **`Result`** objects from use cases instead of throwing for expected failures.
- Extract repeated UI into **partials**, **view components** and **tag helpers**.
- Use a global exception handler and `ProblemDetails` for APIs.

## Razor Pages vs MVC vs SPA

| | Razor Pages | MVC controllers + views | SPA (Angular/React) + API |
|---|---|---|---|
| Unit | A page | A controller with many actions | Components + REST endpoints |
| Best for | Page-oriented apps, forms, admin | Apps with many related actions per resource, APIs | Rich interactive UIs |
| Rendering | Server (SSR) | Server (SSR) | Client (CSR), optional SSR |
| Pairing | Can add API endpoints alongside | Same | Needs a separate API |

They can live in the same project. Use controllers or minimal APIs for JSON endpoints and Razor Pages for pages.

## Interview Q&A

> [!question]- What is a PageModel?
> The class behind a Razor Page that holds its handlers (`OnGet`, `OnPost`), bound properties and dependencies. It plays the roles of controller and view model for one page.

> [!question]- Why Razor Pages over MVC?
> Less ceremony for page-focused work, logic grouped with its view, and smaller classes instead of controllers that accumulate unrelated actions.

> [!question]- What does server-side rendering give you?
> Fast first load, SEO, works with little or no JavaScript, simpler state (the server renders from the database), and fewer moving parts than a SPA.

> [!question]- How do you stop a handler from becoming a dumping ground?
> Delegate to application services, keep validation declarative, use filters and middleware for cross-cutting behavior, and return result objects.

> [!question]- What is Post-Redirect-Get and why use it?
> After a successful POST, redirect to a GET page so a refresh doesn't resubmit the form (important for payments and withdrawals).

> [!tip] Your experience
> You built a wallet system on **.NET 6 Razor Pages** (secure deposit and withdrawal workflows). Use that as your concrete example: what was in the `PageModel`, what you moved into services, and how you handled validation and double-submits.

Related: [[System.Web is gone]] · [[Session State]] · [[Clean Architecture]] · [[MVC vs MVVM]] · [[Dependency Injection]]
