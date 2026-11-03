---
title: AJAX in React
tags: [react, javascript, http, interview]
aliases: [AJAX, fetch, axios, data fetching]
---
# AJAX in React

> [!abstract] Definition (brief)
> AJAX (Asynchronous JavaScript and XML) means the page requests data from a server in the background without a full reload. In modern React it is done with **`fetch`** or **axios**, usually inside `useEffect`, an event handler, or a data library such as **TanStack Query**; the response is stored in state, which re-renders the UI.

## Tools

| Tool | Notes |
|---|---|
| `XMLHttpRequest` | Original AJAX API; callback-based, rarely used directly |
| `fetch` | Built in, promise-based. **Does not reject on HTTP 4xx/5xx**: check `res.ok` |
| axios | Library: JSON by default, interceptors, request cancellation, rejects on non-2xx |
| TanStack Query | Caching, retries, refetch, loading and error states handled for you |
| React 19 `use` + Suspense, Actions | Read a promise during render; handle form submits as async actions |

## Basic pattern with `fetch`

```jsx
function Wallets() {
  const [state, setState] = useState({ data: null, error: null, loading: true });

  useEffect(() => {
    const ctrl = new AbortController();
    (async () => {
      try {
        const res = await fetch('/api/wallets', { signal: ctrl.signal });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        setState({ data: await res.json(), error: null, loading: false });
      } catch (e) {
        if (e.name !== 'AbortError') setState({ data: null, error: e, loading: false });
      }
    })();
    return () => ctrl.abort();          // cleanup: cancel on unmount or re-run
  }, []);

  if (state.loading) return <p>Loading…</p>;
  if (state.error)   return <p>Failed: {state.error.message}</p>;
  return <ul>{state.data.map(w => <li key={w.id}>{w.name}</li>)}</ul>;
}
```

## Posting data from an event handler

```jsx
async function onSubmit(e) {
  e.preventDefault();
  const res = await fetch('/api/transfers', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ amount }),
  });
  if (!res.ok) { setError(await res.text()); return; }
  setDone(true);
}
```

## With TanStack Query (v5)

```jsx
const { data, isPending, error } = useQuery({
  queryKey: ['wallets'],
  queryFn: async () => {
    const res = await fetch('/api/wallets');
    if (!res.ok) throw new Error('Failed');
    return res.json();
  },
});
```

## Pitfalls
- **Race conditions**: a slow earlier request overwrites a newer one. Cancel with `AbortController` or ignore stale responses.
- **StrictMode (dev)** runs effects twice. That is intentional; clean up properly.
- **Missing dependency array** causes request loops.
- **CORS**: browser blocks cross-origin calls unless the server sends the right headers (or you use a dev proxy / reverse proxy). See [[Reverse Proxy]].
- **Auth**: send a token in `Authorization: Bearer …` or rely on cookies with `credentials: 'include'`. See [[JWT]].

## Angular comparison

| Concern | Angular | React |
|---|---|---|
| HTTP client | `HttpClient` (returns Observable) | `fetch` / axios (Promise) |
| Interceptors | `provideHttpClient(withInterceptors([...]))` | axios interceptors, or a wrapper function |
| Cancellation | `switchMap`, unsubscribe | `AbortController` |
| Caching | `shareReplay`, interceptors | TanStack Query |

## Interview Q&A

> [!question]- Why does `fetch` not throw on 404 or 500?
> It only rejects on network failure. HTTP errors are valid responses, so check `res.ok` or `res.status`.

> [!question]- Where should you fetch data in React?
> In an effect for "load on mount", in event handlers for user actions, or in a data library. Never directly in the render body.

> [!question]- How do you avoid state updates after unmount or stale responses?
> Abort the request in the effect cleanup, or use a flag, or let TanStack Query handle it.

> [!question]- `fetch` vs axios?
> `fetch` is native and has no dependency. axios adds interceptors, automatic JSON, timeouts and error handling on non-2xx at the cost of a dependency.

> [!tip] Your experience
> You have React JS experience from NAF alongside Angular. If asked about React depth, be honest that Angular is your primary front-end framework, then show you understand the equivalents (see the table above and [[React Bindings]]).

Related: [[React Bindings]] · [[RxJS]] · [[Reverse Proxy]] · [[JWT]]
