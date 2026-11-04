---
title: RxJS
tags: [angular, rxjs, typescript, interview]
aliases: [Observables, reactive programming]
---
# RxJS

> [!abstract] Definition (brief)
> RxJS is a library for composing asynchronous and event-based code with **Observables**: lazy streams of values over time that you transform with **operators** and consume by **subscribing**. Angular uses it in `HttpClient`, the router, reactive forms and `async` pipe.

## Core ideas
- **Observable**: a recipe for producing values. Nothing happens until someone subscribes (cold).
- **Observer**: `{ next, error, complete }`.
- **Subscription**: the running execution; call `unsubscribe()` to stop it.
- **Operator**: a pure function that takes an Observable and returns a new one (`pipe`).
- **Subject**: an Observable you can push into (`next`). **Hot**: shared among subscribers.

| Subject type | Behavior |
|---|---|
| `Subject` | Multicasts new values only |
| `BehaviorSubject(initial)` | Holds the current value, replays it to new subscribers |
| `ReplaySubject(n)` | Replays the last n values |
| `AsyncSubject` | Emits only the last value, on complete |

## Operators you must know

| Goal | Operators |
|---|---|
| Transform | `map`, `scan`, `pluck` (deprecated, use `map`) |
| Filter | `filter`, `take`, `takeUntil`, `distinctUntilChanged`, `debounceTime`, `first` |
| Combine | `combineLatest`, `forkJoin`, `merge`, `zip`, `withLatestFrom` |
| Flatten (inner Observable) | `switchMap`, `mergeMap`, `concatMap`, `exhaustMap` |
| Errors | `catchError`, `retry`, `retryWhen` / `retry({ delay })` |
| Side effects / sharing | `tap`, `shareReplay`, `share` |

### Flattening operators: the classic question

| Operator | Behavior | Typical use |
|---|---|---|
| `switchMap` | Cancels the previous inner request when a new value arrives | Typeahead search, route param changes |
| `mergeMap` | Runs all inner Observables in parallel | Independent saves, fire-and-forget |
| `concatMap` | Queues; one at a time, in order | Ordered writes (e.g. sequential updates) |
| `exhaustMap` | Ignores new values while one inner is running | Login or submit button, prevents double submit |

## Example: typeahead

```ts
results$ = this.search.valueChanges.pipe(           // FormControl<string>
  debounceTime(300),
  map(v => v?.trim() ?? ''),
  distinctUntilChanged(),
  switchMap(q =>
    q.length < 2
      ? of([] as Item[])
      : this.http.get<Item[]>('/api/items', { params: { q } }).pipe(
          catchError(() => of([] as Item[])),        // keep the stream alive
        ),
  ),
);
```
```html
@for (r of results$ | async; track r.id) { <li>{{ r.name }}</li> }
```

## Avoiding leaks

```ts
// 1) async pipe: subscribes and unsubscribes for you
// 2) takeUntilDestroyed (inside an injection context)
constructor() {
  this.ticker$.pipe(takeUntilDestroyed()).subscribe(…);
}
// 3) Outside the constructor, pass a DestroyRef
private destroyRef = inject(DestroyRef);
ngOnInit() { this.ticker$.pipe(takeUntilDestroyed(this.destroyRef)).subscribe(…); }
```
`HttpClient` calls complete after one response, so they do not need manual unsubscribe.

## Sharing a cold stream

```ts
config$ = this.http.get<Config>('/api/config').pipe(
  shareReplay({ bufferSize: 1, refCount: true }),   // one request for many subscribers
);
```

## Signals interop

```ts
user = toSignal(this.user$, { initialValue: null });   // Observable → Signal
query$ = toObservable(this.querySignal);                 // Signal → Observable
```

## Interview Q&A

> [!question]- Observable vs Promise?
> Observables are lazy, can emit many values, can be cancelled and have a rich operator set. Promises are eager, resolve once and cannot be cancelled.

> [!question]- Cold vs hot?
> Cold: each subscriber triggers its own execution (`http.get`). Hot: values are produced regardless of subscribers and shared (Subjects, DOM events). `share` / `shareReplay` turn cold into hot.

> [!question]- Why `switchMap` for search but `exhaustMap` for submit?
> Search only cares about the latest query, so stale requests are cancelled. A submit button should ignore extra clicks until the current request finishes.

> [!question]- `combineLatest` vs `forkJoin`?
> `combineLatest` emits whenever any source emits (after each has emitted once). `forkJoin` waits for all sources to **complete** and emits once, like `Promise.all`.

> [!question]- How do you handle errors without killing the stream?
> `catchError` on the **inner** Observable inside `switchMap`, returning a fallback (`of([])`), so the outer stream keeps living.

Related: [[State Management]] · [[Angular 18 to 19]] · [[AJAX in React]]
