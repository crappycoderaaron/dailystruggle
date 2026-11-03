---
title: System.Web is gone
tags: [dotnet, migration, razor-pages, aspnetcore, interview]
aliases: [System.Web, HttpContext.Current, .NET Framework to .NET 6, Global.asax]
---
# `System.Web` is gone

> [!abstract] Definition (brief)
> `System.Web` is the ASP.NET Framework library (`HttpContext.Current`, `HttpRequest`, `Page`, HttpModules, `Global.asax`) that is tied to **IIS** and Windows. **ASP.NET Core on .NET 6+ does not include it**: the web stack was rebuilt as small, modular middleware on `Microsoft.AspNetCore.Http`. That is why a Framework web project can't simply be retargeted: `using System.Web;` stops compiling and every dependency on it must be replaced.

> [!note] Precisely
> Only the ASP.NET parts are gone. A few utilities such as `System.Web.HttpUtility` still exist in modern .NET, but `HttpContext`, `HttpRequest`, `HttpResponse`, `Page`, modules and handlers do not.

## Replacement map

| Framework (`System.Web`) | ASP.NET Core / .NET 6+ |
|---|---|
| `HttpContext.Current` | Inject `IHttpContextAccessor`, or use the `HttpContext` property on a `PageModel` / controller |
| `Server.MapPath("~/x")` | `IWebHostEnvironment.WebRootPath` / `ContentRootPath` |
| `ConfigurationManager.AppSettings["k"]`, `Web.config` | `IConfiguration["k"]` or the options pattern with `appsettings.json` |
| `Web.config` transforms | `appsettings.{Environment}.json`, environment variables |
| `Global.asax` `Application_Start` | `Program.cs` |
| `Application_Error` | `UseExceptionHandler` / `IExceptionHandler` |
| HttpModule / HttpHandler | **Middleware** / endpoints |
| `Session["k"]` | `HttpContext.Session` (**opt-in**, see [[Session State]]) |
| `Request.QueryString["id"]` | `Request.Query["id"]` or model binding |
| `Response.Redirect(...)` | `Redirect(...)` / `RedirectToPage(...)` |
| `HttpPostedFileBase` | `IFormFile` |
| `HttpRuntime.Cache` | `IMemoryCache` / `IDistributedCache` |
| `FormsAuthentication`, Membership | Cookie authentication + ASP.NET Core Identity |
| `System.Web.Mvc` | `Microsoft.AspNetCore.Mvc` |
| Bundling and minification | npm + a bundler (Vite/webpack) or LibMan |
| OWIN / Katana | Built-in middleware pipeline |
| `HttpUtility.HtmlEncode` | `System.Net.WebUtility.HtmlEncode` / `HtmlEncoder` |

## Before and after

```csharp
// .NET Framework
public class Helper
{
    public string CurrentUser() => HttpContext.Current.User.Identity.Name;          // static, untestable
    public string ConnString()  => ConfigurationManager.ConnectionStrings["Db"].ConnectionString;
}

// .NET 6+ : explicit dependencies through DI
public class Helper(IHttpContextAccessor accessor, IConfiguration config)
{
    public string? CurrentUser() => accessor.HttpContext?.User.Identity?.Name;
    public string? ConnString()  => config.GetConnectionString("Db");
}
// Program.cs
builder.Services.AddHttpContextAccessor();
```
Prefer passing the values you need (user id, culture) into your services instead of reaching into `HttpContext` from deep layers: that is the first step toward [[Clean Architecture]].

## Why it changed
- `System.Web` was monolithic, Windows/IIS-bound, and slow because every request paid for features it didn't use.
- ASP.NET Core is **modular** (add only the middleware you need), runs on **Kestrel**, is cross-platform, uses built-in **DI** and `appsettings.json`.

## Migration approach (what you'd say in an interview)
1. **Inventory**: list `System.Web` usages, NuGet packages without .NET 6 support, Web Forms/WCF/Windows-only parts.
2. **Upgrade libraries first**: move shared class libraries to SDK-style projects targeting .NET Standard 2.0 or `net6.0`+.
3. **Replace `System.Web` usage** with abstractions (see table) and pull `HttpContext` access out of business code.
4. **Move config** to `appsettings.json` and options classes; move startup to `Program.cs`; convert modules to middleware.
5. **Port the web layer** (controllers/views or Razor Pages), then auth, then session or state.
6. **Test** thoroughly; run side by side.
7. **Incremental option**: put **YARP** in front, migrate route by route (the "strangler fig" pattern), and use `Microsoft.AspNetCore.SystemWebAdapters` to share code that still touches `System.Web` types during the transition. Microsoft's upgrade tooling changes over time, so check the current docs.

## Interview Q&A

> [!question]- Why can't you just change the target framework to .NET 6?
> The web project depends on `System.Web`, IIS integration, `Web.config` and old packages that don't exist or behave differently in ASP.NET Core. They must be replaced, not retargeted.

> [!question]- What replaced `HttpContext.Current`?
> `IHttpContextAccessor` (or the `HttpContext` property in controllers and page models). Better still: pass the needed values in as parameters.

> [!question]- What replaced HttpModules and Global.asax?
> Middleware in the pipeline and `Program.cs` startup code.

> [!question]- What replaced `Web.config`?
> `appsettings.json` (+ environment overrides), environment variables, user secrets and a vault, bound via `IConfiguration` and the options pattern. (IIS may still use a tiny generated `web.config` for hosting.)

> [!question]- Big-bang rewrite or incremental?
> Incremental when the app is large or must stay live (YARP + System.Web adapters). Big-bang for small apps.

> [!tip] Your experience
> You have worked on .NET Framework (NAF) **and** on a .NET 6 Razor Pages app (TNW). Tell it as a comparison: "I know what I couldn't carry over — `System.Web`, session, `Web.config` — and what I used instead". Only say "I migrated X" if you did.

Related: [[Session State]] · [[PageModel and SSR]] · [[Framework vs Core]] · [[Middleware Filters Cross-cutting]] · [[Migration Interview Script]]
