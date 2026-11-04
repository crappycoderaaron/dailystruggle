---
title: Async TPL PLINQ
tags: [dotnet, async, concurrency, interview]
aliases: [async await, Task Parallel Library, PLINQ, parallel programming]
---
# Async, TPL and PLINQ

> [!abstract] Definition (brief)
> **`async`/`await`** frees a thread while waiting for I/O (database, HTTP, disk). The **Task Parallel Library (TPL)** (`Task`, `Parallel`) runs work on multiple threads for **CPU-bound** jobs. **PLINQ** (`AsParallel()`) parallelizes LINQ queries. Rule: **I/O-bound → async/await; CPU-bound → parallelism.**

## Which one?

| Workload | Tool | Why |
|---|---|---|
| Waiting on I/O (DB, API, files) | `async` / `await` | No thread blocked while waiting; scales web servers |
| Heavy computation across items | `Parallel.ForEach`, `Task.Run`, PLINQ | Uses multiple cores |
| Run several I/O calls together | `await Task.WhenAll(...)` | Concurrency without extra threads |
| Background periodic work | `BackgroundService` + `PeriodicTimer` | Hosted, cancellable |

## async / await

```csharp
public async Task<Wallet> GetWalletAsync(int id, CancellationToken ct)
{
    var wallet = await _db.Wallets.FirstAsync(w => w.Id == id, ct);   // thread returns to the pool while waiting
    return wallet;
}

```
Run independent calls concurrently with `Task.WhenAll`:
```csharp
var tUser = GetUserAsync(id, ct);
var tWallet = GetWalletAsync(id, ct);
await Task.WhenAll(tUser, tWallet);
var user = await tUser; var wallet = await tWallet;
```

## TPL

```csharp
// CPU-bound loop across cores
Parallel.ForEach(files, f => Resize(f));

// Async loop with a degree-of-parallelism limit (.NET 6+)
await Parallel.ForEachAsync(ids, new ParallelOptions { MaxDegreeOfParallelism = 4, CancellationToken = ct },
    async (id, token) => await SendAsync(id, token));

// Offload CPU work from a UI thread
var result = await Task.Run(() => Compute(data));
```

## PLINQ

```csharp
var primes = numbers.AsParallel().Where(IsPrime).OrderBy(n => n).ToList();   // .AsOrdered() to preserve order
```
Good for CPU-heavy, side-effect-free queries over large in-memory data. Not for database queries or tiny collections (overhead dominates).

## Timer-based background work

```csharp
public class AuditNotifier(IServiceScopeFactory scopes, ILogger<AuditNotifier> log) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromMinutes(10));
        while (await timer.WaitForNextTickAsync(ct))
        {
            try
            {
                using var scope = scopes.CreateScope();
                await scope.ServiceProvider.GetRequiredService<INotifier>().SendPendingAsync(ct);
            }
            catch (Exception ex) when (ex is not OperationCanceledException)
            {
                log.LogError(ex, "Notification run failed");   // keep the loop alive
            }
        }
    }
}
```
Pitfalls to handle: overlapping runs (PeriodicTimer won't overlap in one loop), idempotency (don't send twice after a restart), graceful shutdown (honor the token).

## Pitfalls

| Pitfall | Why it hurts |
|---|---|
| `.Result` / `.Wait()` on a task | Blocks a thread; can **deadlock** under a synchronization context (classic ASP.NET, UI) and starves the thread pool |
| `async void` | Exceptions can't be awaited or caught; use only for event handlers |
| `Task.Run` for I/O in a web app | Wastes thread-pool threads |
| Forgetting `CancellationToken` | Work continues after the client disconnects |
| Shared mutable state in parallel code | Race conditions: use locks, `Interlocked`, `ConcurrentDictionary` |
| `ConfigureAwait(false)` | Useful in libraries; ASP.NET Core has no sync context, so it matters less in app code |

## Interview Q&A

> [!question]- How does async/await work?
> The compiler turns the method into a state machine. At an `await` on an incomplete task it returns control to the caller and frees the thread; when the task completes, the rest of the method resumes (on a pool thread or the original context).

> [!question]- Is async the same as multithreading?
> No. Async is about not blocking while waiting. For I/O there may be no extra thread at all. Multithreading is about running code on several threads at once.

> [!question]- `Task.WhenAll` vs `await` in sequence?
> Sequential awaits run one after another. `WhenAll` starts all tasks first and waits for all, so total time is about the slowest one.

> [!question]- When do you use PLINQ?
> CPU-bound transformations over large in-memory sequences. Measure first; parallelism has overhead.

> [!question]- How do you cancel work?
> Pass a `CancellationToken` through every async call; `HttpContext.RequestAborted` gives you one in ASP.NET Core.

> [!tip] Your experience
> Your .NET 10 timer-scheduled notification service (Email and Telegram) is the perfect story here: how it was scheduled, how it avoided duplicate notifications, what happened on failure, and how it shut down.

Related: [[Dependency Injection]] · [[Middleware Filters Cross-cutting]] · [[Quick Hits]]
