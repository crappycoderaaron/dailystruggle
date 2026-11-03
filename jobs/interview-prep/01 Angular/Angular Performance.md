---
title: Angular Performance
tags: [angular, performance, interview]
aliases: [Angular optimization, OnPush, lazy loading]
---
# Angular Performance

> [!abstract] Definition (brief)
> Angular performance work reduces **bundle size** (what the browser downloads), **change detection cost** (how often and how much Angular re-checks) and **rendering and network work** (DOM updates and API calls). Measure first, then fix the biggest cost.

## Checklist

| Area | Technique |
|---|---|
| Build | Production build (`ng build`) with AOT, tree-shaking, minification; keep **budgets** in `angular.json` so size regressions fail CI |
| Loading | Lazy-load routes (`loadComponent`, `loadChildren`); `@defer` for heavy widgets |
| Change detection | `ChangeDetectionStrategy.OnPush`, signals, avoid calling functions in templates, pure pipes instead |
| Lists | `@for (x of xs; track x.id)` (or `trackBy` with `*ngFor`), CDK virtual scroll for long lists |
| State | Immutable updates, `computed()` / memoized selectors, avoid duplicate subscriptions (`shareReplay`) |
| Network | Cache GET responses, cancel stale requests with `switchMap`, batch or remove redundant calls, HTTP interceptors for caching |
| Assets | `NgOptimizedImage`, compress images, CDN for static files, long-cache hashed filenames |
| Dependencies | Remove unused modules and libraries, import only what you use, check bundle with `source-map-explorer` |
| SSR | Server-side rendering + hydration for first paint and SEO; incremental hydration (preview in v19) |
| Runtime | Zoneless (experimental), event coalescing, web workers for heavy computation |

## OnPush in one picture
With `OnPush`, a component re-checks only when an `input()` reference changes, an event fires in it, an `async` pipe or signal it reads emits, or `markForCheck()` is called. That is why immutable updates matter.

```ts
@Component({
  selector: 'app-row',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `{{ name() }}`,
})
export class RowComponent { name = input.required<string>(); }
```

## Lazy loading

```ts
export const routes: Routes = [
  { path: 'reports', loadComponent: () => import('./reports/reports.component').then(m => m.ReportsComponent) },
  { path: 'admin',   loadChildren:  () => import('./admin/admin.routes').then(m => m.ADMIN_ROUTES) },
];
```

## Budgets

```json
"budgets": [
  { "type": "initial", "maximumWarning": "500kB", "maximumError": "1MB" },
  { "type": "anyComponentStyle", "maximumWarning": "4kB", "maximumError": "8kB" }
]
```

## How to find the problem
1. Chrome DevTools → Performance and Network; Lighthouse for Core Web Vitals.
2. Angular DevTools profiler to see which components re-render and how often.
3. `source-map-explorer dist/**/*.js` to see what is in the bundle.
4. Fix the top offender, re-measure.

## Interview Q&A

> [!question]- How do you make an Angular app faster?
> "First I measure with Lighthouse and Angular DevTools. Then the usual wins: lazy-load routes, OnPush with immutable data, `track` in lists, `@defer` for heavy parts, production build with budgets, and removing duplicate API calls."

> [!question]- What does OnPush change?
> Angular skips the component (and its subtree) unless an input reference changed, an event fired inside it, an `async` pipe or signal it uses emitted, or it was marked dirty.

> [!question]- Why avoid method calls in templates?
> They run on every change-detection pass. Use `computed()`, a pure pipe, or precompute in the class.

> [!question]- Lazy loading vs `@defer`?
> Lazy loading splits by **route**; `@defer` splits by **template block** with triggers such as viewport or idle.

> [!tip] Your experience
> At NAF you improved frontend performance through advanced state and store management, and at both companies you removed redundant API calls and table queries. Tell it as: *symptom → how I measured → what I changed → what got better*.

Related: [[State Management]] · [[Angular 18 to 19]] · [[CDN]]
