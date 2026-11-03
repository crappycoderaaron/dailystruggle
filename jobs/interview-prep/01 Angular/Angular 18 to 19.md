---
title: Angular 18 to 19
tags: [angular, typescript, interview]
aliases: [Angular 18, Angular 19, Angular signals]
---
# Angular 18 → 19

> [!abstract] Definition (brief)
> Angular 18 (May 2024) stabilized built-in control flow and `@defer` and previewed zoneless change detection. Angular 19 (Nov 2024) made components **standalone by default**, promoted signal inputs, outputs, `model()` and queries to stable, and previewed `linkedSignal`, `resource()` and incremental hydration. Together they move Angular from **NgModules + Zone.js** toward **standalone + signals**.

## What changed

| Area | Angular 18 | Angular 19 |
|---|---|---|
| Components | Standalone is opt-in (`standalone: true`) | Standalone is the **default**; NgModule-based ones need `standalone: false` (`ng update` adds it for you) |
| Template syntax | `@if` `@for` `@switch` and `@defer` stable; `@let` arrives in 18.1 as preview | `@let` stable |
| Signals | Signal inputs, `model()`, signal queries in developer preview | `input()`, `output()`, `model()`, `viewChild()` / `contentChildren()` **stable**; `linkedSignal` and `resource()` experimental |
| Change detection | Zoneless is experimental (`provideExperimentalZonelessChangeDetection`) | Zoneless still experimental; `effect()` reworked to run during change detection |
| SSR | Event replay (preview), i18n hydration | Incremental hydration (preview), event replay stable, route-level render mode (prerender / server / client per route) |
| HTTP | `HttpClientModule` deprecated, use `provideHttpClient()` | Same |
| Tooling | Application builder (esbuild + Vite) is the default | HMR for styles and templates, warning for unused standalone imports |

> [!note] Keep current
> Newer releases keep stabilizing more signal APIs. Before an interview, skim the changelog at angular.dev/update-guide for the version the company actually runs.

## A modern component (v19 style)

```ts
import { Component, ChangeDetectionStrategy, input, output } from '@angular/core';
import { CurrencyPipe } from '@angular/common';

interface Tx { id: string; label: string }

@Component({
  selector: 'app-wallet-card',          // no `standalone: true` needed in v19
  imports: [CurrencyPipe],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @let total = balance() + pending();
    <h3>{{ owner() }}</h3>
    @if (total > 0) {
      <p>Available: {{ total | currency }}</p>
    } @else {
      <p>No funds</p>
    }
    <ul>
      @for (tx of recent(); track tx.id) {
        <li>{{ tx.label }}</li>
      } @empty {
        <li>No transactions</li>
      }
    </ul>
    <button (click)="topUp.emit(100)">Top up</button>
  `,
})
export class WalletCardComponent {
  owner   = input.required<string>();   // signal input
  balance = input(0);
  pending = input(0);
  recent  = input<Tx[]>([]);
  topUp   = output<number>();           // replaces @Output() + EventEmitter
}
```

## Deferrable views

```html
@defer (on viewport; prefetch on idle) {
  <app-heavy-chart [data]="data()" />
} @placeholder { <p>Chart loads when visible</p> }
  @loading (minimum 300ms) { <app-spinner /> }
  @error { <p>Could not load chart</p> }
```
Triggers: `on idle`, `on viewport`, `on interaction`, `on hover`, `on timer(2s)`, `when condition`.

## Upgrading

```bash
ng update @angular/core@19 @angular/cli@19
ng generate @angular/core:control-flow            # *ngIf / *ngFor / *ngSwitch → @if / @for / @switch
ng generate @angular/core:signal-input-migration  # @Input() → input()
ng generate @angular/core:output-migration        # @Output() → output()
ng generate @angular/core:signal-queries-migration
```

## Interview Q&A

> [!question]- What does "standalone by default" mean for an existing NgModule app?
> Nothing breaks. `ng update` adds `standalone: false` to components, directives and pipes declared in NgModules. You then migrate gradually, feature by feature, with the standalone schematic.

> [!question]- Why signals when we already have RxJS?
> Signals are synchronous, always hold a value, and let Angular track exactly which views depend on which state. That makes fine-grained updates and zoneless change detection possible. RxJS stays the right tool for async streams (HTTP, events, debounce). `toSignal()` and `toObservable()` bridge the two.

> [!question]- Do I still need Zone.js?
> Today yes by default. In zoneless mode (experimental in 18 and 19) Angular is notified by signals, the `async` pipe, `markForCheck` and event listeners, so state must be signal-based or explicitly marked.

> [!question]- `@for` vs `*ngFor`?
> `@for` needs no import, **requires `track`**, supports `@empty`, and is faster. `*ngFor` still works. A schematic converts old templates.

> [!question]- How do you register HttpClient and interceptors now?
> `provideHttpClient(withInterceptors([authInterceptor]))` in `app.config.ts`, with functional interceptors, instead of importing `HttpClientModule`.

> [!tip] Your experience
> Your NAF role used Angular with TypeScript and improved frontend performance through advanced state and store management. Be ready to name the Angular version(s) you used and what you would do differently on v19 (signals, standalone, `@defer`).

Related: [[Directives]] · [[State Management]] · [[RxJS]] · [[Angular Performance]] · [[MVC vs MVVM]]
