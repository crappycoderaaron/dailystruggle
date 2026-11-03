---
title: Session State
tags: [dotnet, razor-pages, session, aspnetcore, interview]
aliases: [session is not available, ISession, AddSession, TempData]
---
# Session State: "session is not available" in ASP.NET Core

> [!abstract] Definition (brief)
> In ASP.NET Framework, `Session["key"]` just worked (in-process by default). In **ASP.NET Core, session is opt-in middleware**: until you register it, `HttpContext.Session` throws *"Session has not been configured for this application or request."* Session data is kept server-side (in a distributed cache) and linked to the browser by a session-id cookie.

## Framework vs Core

| | ASP.NET Framework | ASP.NET Core |
|---|---|---|
| Availability | Built in, always on | Must add services **and** middleware |
| Storage | InProc (default), StateServer, SQLServer, custom | `IDistributedCache`: memory, Redis, SQL Server |
| Types | Any serializable object | `byte[]`, `string`, `int` (extension methods); **serialize objects yourself** |
| Events | `Session_Start` / `Session_End` in `Global.asax` | None |
| Config | `<sessionState>` in `Web.config` | `AddSession(options)` |

## Enabling it (Razor Pages)

```csharp
// Program.cs
builder.Services.AddRazorPages();
builder.Services.AddDistributedMemoryCache();        // swap for Redis / SQL Server when scaled out
builder.Services.AddSession(o =>
{
    o.IdleTimeout = TimeSpan.FromMinutes(20);
    o.Cookie.HttpOnly = true;
    o.Cookie.IsEssential = true;                      // required if you use a cookie-consent policy
    o.Cookie.SecurePolicy = CookieSecurePolicy.Always;
});

var app = builder.Build();
app.UseStaticFiles();
app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();
app.UseSession();                                     // after routing/auth, BEFORE MapRazorPages
app.MapRazorPages();
app.Run();
```
Order matters: `UseSession` must run before the endpoint; if you use CORS, call `UseCors` before `UseSession`.

## Using it

```csharp
public class CartModel : PageModel
{
    public void OnPost(int itemId)
    {
        HttpContext.Session.SetInt32("lastItem", itemId);
        HttpContext.Session.SetString("cart", JsonSerializer.Serialize(new CartDto(...)));   // objects → JSON string
    }

    public IActionResult OnGet()
    {
        var json = HttpContext.Session.GetString("cart");
        var cart = json is null ? new CartDto() : JsonSerializer.Deserialize<CartDto>(json)!;
        return Page();
    }
}
```
Wrap the serialize/deserialize in small `SetObject<T>` / `GetObject<T>` extension methods.

## Common errors

| Error | Cause |
|---|---|
| "Session has not been configured…" | Missing `AddSession()` or `UseSession()`, or `UseSession` placed after the endpoint |
| Session empty on every request | Cookie blocked (consent policy, `SameSite`, non-HTTPS), or `IsEssential` not set |
| Works locally, lost in production | Multiple instances each with their own in-memory cache; use Redis / SQL Server |
| Data lost on app restart | `DistributedMemoryCache` is in-process; persist in Redis / SQL |

## Think twice before using session
- It couples a user to server-side state; scaling out needs a shared store ([[Load Balancing]]).
- Don't keep authoritative or money-critical state in it. Keep the source of truth in the database.
- Alternatives:
  - **Identity**: cookie authentication with **claims**, instead of storing user info in session.
  - **Flash messages**: `TempData` (cookie- or session-based).
  - **Form flow**: hidden fields, query strings, or a draft row in the database.
  - **Per-request data**: `HttpContext.Items`.
  - **Caching**: `IMemoryCache` / `IDistributedCache` keyed by user or entity id.

## Interview Q&A

> [!question]- Why is `Session` not available in a new ASP.NET Core project?
> It's no longer built into the runtime. You must register `AddSession` (plus a distributed cache) and add `UseSession` in the pipeline.

> [!question]- Where is session data stored?
> In the configured `IDistributedCache` (memory, Redis, SQL Server). The browser only holds a session-id cookie.

> [!question]- Can you store an object in session?
> Not directly. Only byte arrays, strings and ints. Serialize objects to JSON.

> [!question]- How does session behave behind a load balancer?
> It must use a shared store (Redis/SQL) or the user loses data when they hit another instance. Sticky sessions are a stopgap.

> [!question]- How would you design a wallet or checkout flow without relying on session?
> Authenticate with cookie auth and claims, persist the in-progress operation (pending transaction) in the database with an idempotency key, and read it back by id.

Related: [[System.Web is gone]] · [[PageModel and SSR]] · [[Load Balancing]] · [[Middleware Filters Cross-cutting]] · [[Quick Hits]]
