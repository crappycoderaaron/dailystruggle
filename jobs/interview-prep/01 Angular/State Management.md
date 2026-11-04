---
title: State Management
tags: [angular, typescript, state, interview]
aliases: [Angular state, NgRx, signals store]
---
# State Management (Angular)

> [!abstract] Definition (brief)
> State management is how an app stores, updates and shares data that several components care about (user, cart, filters, server data). In Angular the options run from **component signals** → **a service holding signals or a `BehaviorSubject`** → **NgRx** (Store, SignalStore, ComponentStore). Pick the lightest tool that keeps data flow predictable.

## Choosing

| Situation | Use |
|---|---|
| State used by one component | `signal()` inside the component |
| Shared by a few components or one feature | Injectable service with signals (or `BehaviorSubject`) |
| Shared app-wide, many writers, needs time-travel debugging or strict audit trail | NgRx Store |
| Feature-level store with less ceremony | NgRx SignalStore |
| Server data with caching, refetch, loading states | A query layer (e.g. TanStack Query adapter) or `resource()` (experimental in v19) |

## 1. Service with signals (modern default)

```ts
@Injectable({ providedIn: 'root' })
export class CartStore {
  private readonly _items = signal<CartItem[]>([]);
  readonly items = this._items.asReadonly();                       // read-only to consumers
  readonly total = computed(() => this._items().reduce((s, i) => s + i.price * i.qty, 0));

  add(item: CartItem) { this._items.update(list => [...list, item]); }
  clear()             { this._items.set([]); }
}
```

## 2. Service with BehaviorSubject (classic RxJS)

```ts
@Injectable({ providedIn: 'root' })
export class UserStore {
  private readonly _user$ = new BehaviorSubject<User | null>(null);
  readonly user$ = this._user$.asObservable();
  setUser(u: User | null) { this._user$.next(u); }
}
```
Consume with the `async` pipe, or `toSignal(store.user$)`.

## 3. NgRx Store (actions → reducer → selectors, effects for side effects)

```ts
export const loadWallet   = createAction('[Wallet] Load',   props<{ id: string }>());
export const walletLoaded = createAction('[Wallet] Loaded', props<{ wallet: Wallet }>());

export const walletReducer = createReducer(
  initialState,
  on(walletLoaded, (state, { wallet }) => ({ ...state, wallet })),   // never mutate
);

export const selectBalance = createSelector(selectWalletState, s => s.wallet?.balance ?? 0);

export const loadWallet$ = createEffect(
  (actions$ = inject(Actions), api = inject(WalletApi)) =>
    actions$.pipe(
      ofType(loadWallet),
      switchMap(({ id }) => api.get(id).pipe(map(wallet => walletLoaded({ wallet })))),
    ),
  { functional: true },
);
```
Component: `store.dispatch(loadWallet({ id }))` and `balance = this.store.selectSignal(selectBalance)`.

## 4. NgRx SignalStore

```ts
export const WalletStore = signalStore(
  { providedIn: 'root' },
  withState({ balance: 0, loading: false }),
  withComputed(({ balance }) => ({ hasFunds: computed(() => balance() > 0) })),
  withMethods(store => ({ setBalance: (balance: number) => patchState(store, { balance }) })),
);
```

## Rules of thumb
- One source of truth per piece of state. Derive the rest with `computed()` or selectors.
- Immutable updates (`[...list, x]`, `{ ...s, a }`) so change detection and memoization work.
- Keep server cache and UI state separate.
- Expose read-only state; mutate only through methods or actions.
- Don't put everything in a global store. Form state and local toggles belong in the component.

## Interview Q&A

> [!question]- When would you reach for NgRx instead of a service?
> When many parts of the app read and write the same data, you need predictable, traceable updates (devtools, replay), or the team is large enough that conventions matter. For small and medium features a signal service is less code.

> [!question]- Why must reducers be pure?
> Same inputs must give the same output with no side effects, so state changes are predictable and testable. Side effects (HTTP) go in effects.

> [!question]- `BehaviorSubject` vs `Subject` vs `ReplaySubject`?
> `BehaviorSubject` needs an initial value and replays the latest to new subscribers. `Subject` replays nothing. `ReplaySubject(n)` replays the last n values.

> [!question]- How do signals and RxJS work together?
> `toSignal(obs$, { initialValue })` for templates and computed state; `toObservable(sig)` when you need operators like `debounceTime`.

> [!tip] Your experience
> Your resume says you improved frontend performance at NAF through "advanced state and store management". Before the interview, decide exactly what that was (NgRx Store? services with RxJS? selectors and memoization? fewer store updates?) and prepare one concrete **before → after** in plain words, for example fewer re-renders or fewer duplicate API calls. Don't claim a tool you didn't use.

Related: [[RxJS]] · [[Angular 18 to 19]] · [[Angular Performance]]
