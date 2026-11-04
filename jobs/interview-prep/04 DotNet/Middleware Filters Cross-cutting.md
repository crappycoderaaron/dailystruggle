---
title: Middleware Filters Cross-cutting
tags: [dotnet, aspnetcore, middleware, filters, interview]
aliases: [middleware, filters, cross-cutting concerns, AOP, request pipeline]
---
# Middleware, Filters and Cross-cutting Concerns

> [!abstract] Definition (brief)
> **Middleware** are components chained in the ASP.NET Core **request pipeline**; each can handle the request, pass it on (`next`), and act again on the way back. **Filters** run around **MVC / Razor Pages actions and handlers**. Both handle **cross-cutting concerns** (logging, auth, error handling, caching, validation) so business code stays clean.

## The pipeline

```mermaid
flowchart LR
    R[Request] --> M1[Exception handler] --> M2[HTTPS, static files] --> M3[Routing] --> M4[CORS, AuthN, AuthZ, Session] --> E[Endpoint: controller or page]
```
The response travels back through the same components in **reverse order**.

Typical order in `Program.cs`:

```csharp
app.UseExceptionHandler("/error");   // first: catches everything below
app.UseHsts();
app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();
app.UseCors();
app.UseAuthentication();             // who are you
app.UseAuthorization();              // what may you do
app.UseSession();                    // only if you added AddSession
app.MapRazorPages(); app.MapControllers();
```
**Order matters.** Authentication must come before Authorization; CORS and Session before endpoints.

## Use, Run, Map

```csharp
app.Use(async (ctx, next) =>                 // can continue the pipeline
{
    var sw = Stopwatch.StartNew();
    ctx.Response.OnStarting(() =>            // headers must be set before the response starts
    {
        ctx.Response.Headers["X-Elapsed-ms"] = sw.ElapsedMilliseconds.ToString();
        return Task.CompletedTask;
    });
    await next();                            // run the rest of the pipeline
});

app.Run(async ctx => await ctx.Response.WriteAsync("End of the line"));   // terminal: nothing after it runs

app.Map("/health", branch => branch.Run(async ctx => await ctx.Response.WriteAsync("OK")));   // branch by path
```
> [!warning] Headers after `next()`
> Once the response has started streaming, headers can't be changed. Use `ctx.Response.OnStarting(() => …)` to add headers safely.

## Custom middleware class

```csharp
public class CorrelationIdMiddleware(RequestDelegate next, ILogger<CorrelationIdMiddleware> log)
{
    public async Task InvokeAsync(HttpContext ctx)
    {
        var id = ctx.Request.Headers["X-Correlation-Id"].FirstOrDefault() ?? Guid.NewGuid().ToString();
        ctx.Response.OnStarting(() => { ctx.Response.Headers["X-Correlation-Id"] = id; return Task.CompletedTask; });

        using (log.BeginScope(new Dictionary<string, object> { ["CorrelationId"] = id }))
        {
            await next(ctx);                 // every log line below this point carries the id
        }
    }
}
app.UseMiddleware<CorrelationIdMiddleware>();
```
Middleware is constructed once, so constructor dependencies must be singletons. Inject **scoped** services as extra parameters of `InvokeAsync`.

## Filters (MVC and Razor Pages)

| Filter | Runs | Use for |
|---|---|---|
| **Authorization** | First | Custom auth checks (`[Authorize]` is one) |
| **Resource** | Before model binding, after authz | Caching, short-circuiting |
| **Action** | Around action execution | Logging, validating arguments, timing |
| **Exception** | On unhandled action exceptions | MVC-specific error handling |
| **Result** | Around result execution | Modify the response (headers, wrapping) |

```csharp
public class AuditFilter(IAuditLog audit) : IAsyncActionFilter
{
    public async Task OnActionExecutionAsync(ActionExecutingContext ctx, ActionExecutionDelegate next)
    {
        await audit.WriteAsync($"Start {ctx.ActionDescriptor.DisplayName}");
        var executed = await next();
        await audit.WriteAsync($"End {ctx.ActionDescriptor.DisplayName} ok={executed.Exception is null}");
    }
}
builder.Services.AddControllers(o => o.Filters.AddService<AuditFilter>());   // global
// or per action: [ServiceFilter(typeof(AuditFilter))]
```
Razor Pages use `IPageFilter` / `IAsyncPageFilter` for the same purpose.

## Middleware vs filters

| | Middleware | Filters |
|---|---|---|
| Scope | Every request (static files, APIs, SignalR…) | Only MVC / Razor Pages endpoints |
| Knows about | `HttpContext` only | Action, model state, results, `ModelState` |
| Use for | Global concerns: errors, CORS, auth, compression, rate limiting | Endpoint-specific logic: audit, validation, response shaping |

## Global error handling (modern)

```csharp
builder.Services.AddProblemDetails();
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();   // IExceptionHandler (.NET 8)
app.UseExceptionHandler();

public class GlobalExceptionHandler(ILogger<GlobalExceptionHandler> log) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(HttpContext ctx, Exception ex, CancellationToken ct)
    {
        log.LogError(ex, "Unhandled");
        ctx.Response.StatusCode = StatusCodes.Status500InternalServerError;
        await ctx.Response.WriteAsJsonAsync(new ProblemDetails { Title = "Something went wrong", Status = 500 }, ct);
        return true;
    }
}
```

## Other ways to handle cross-cutting concerns
- **DI + decorators**: wrap services with logging or caching (see [[Design Patterns]]).
- **Pipeline behaviors** around CQRS handlers (validation, transactions) ([[CQRS]]).
- **AOP** (e.g. PostSharp, Castle DynamicProxy): attributes weave behavior into methods. Powerful but adds "magic".
- Built-ins: `AddRateLimiter` (.NET 7+), response compression, output caching, health checks, `ILogger` scopes.

## Interview Q&A

> [!question]- What is middleware?
> A function in the request pipeline that can inspect or change the request and response, call the next component, or short-circuit.

> [!question]- Why does the order of middleware matter?
> Each component only sees what the earlier ones passed on. Exception handling must be first to catch errors, and authentication must precede authorization.

> [!question]- Use vs Run vs Map?
> `Use` adds a component that can continue; `Run` is terminal; `Map` branches the pipeline by path.

> [!question]- Middleware or filter for logging?
> Middleware for request-level logging across the app; a filter when you need action details, model state or result data.

> [!question]- How would you log every request with a correlation id?
> Middleware that reads or creates the id, adds it to the log scope and the response header.

> [!tip] Your experience
> In .NET Framework, HttpModules and `Global.asax` did this job; in ASP.NET Core it's middleware. See [[System.Web is gone]].

Related: [[JWT]] · [[Session State]] · [[Dependency Injection]] · [[Reverse Proxy]]
