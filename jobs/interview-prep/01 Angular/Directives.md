---
title: Directives
tags: [angular, typescript, interview]
aliases: [Angular directives, structural directive, attribute directive]
---
# Directives

> [!abstract] Definition (brief)
> A directive is a class that adds behavior to an element in a template. Angular has three kinds: **components** (a directive with a template), **attribute directives** (change look or behavior of an element, e.g. `NgClass`) and **structural directives** (add or remove elements, e.g. `*ngIf`). Since v17 the built-in structural ones are replaced by **control flow blocks** (`@if`, `@for`, `@switch`).

## The three kinds

| Kind | Changes | Examples |
|---|---|---|
| Component | Renders its own template | `<app-wallet-card>` |
| Attribute | Appearance or behavior of the host element | `NgClass`, `NgStyle`, `NgModel`, custom `appHighlight` |
| Structural | The DOM layout (adds or removes nodes) | `*ngIf`, `*ngFor`, `*ngSwitch`, custom `*appHasRole` |

## Attribute directive

```ts
@Directive({
  selector: '[appHighlight]',
  host: { '(mouseenter)': 'on()', '(mouseleave)': 'off()' },
})
export class HighlightDirective {
  color = input('yellow', { alias: 'appHighlight' });
  private el = inject(ElementRef<HTMLElement>);
  on()  { this.el.nativeElement.style.background = this.color(); }
  off() { this.el.nativeElement.style.background = ''; }
}
```
```html
<p appHighlight="lightblue">Hover me</p>
```

## Structural directive (permission check)

```ts
@Directive({ selector: '[appHasRole]' })
export class HasRoleDirective {
  private tpl  = inject(TemplateRef<unknown>);
  private vcr  = inject(ViewContainerRef);
  private auth = inject(AuthService);          // exposes roles() signal
  appHasRole = input.required<string>();

  constructor() {
    effect(() => {
      this.vcr.clear();
      if (this.auth.roles().includes(this.appHasRole())) {
        this.vcr.createEmbeddedView(this.tpl);
      }
    });
  }
}
```
```html
<button *appHasRole="'admin'">Approve withdrawal</button>
```
The `*` is sugar for `<ng-template [appHasRole]="'admin'">…</ng-template>`.

## Control flow vs old structural directives

```html
<!-- old -->
<li *ngFor="let t of items; trackBy: trackById">{{ t.name }}</li>
<div *ngIf="loaded; else loading">…</div>

<!-- new (v17+, stable v18) -->
@for (t of items; track t.id) { <li>{{ t.name }}</li> }
@if (loaded) { <div>…</div> } @else { <p>Loading…</p> }
```

## Composing: host directives

```ts
@Component({
  selector: 'app-fancy-button',
  hostDirectives: [{ directive: HighlightDirective, inputs: ['appHighlight: color'] }],
  template: `<ng-content />`,
})
export class FancyButtonComponent {}
```

## Interview Q&A

> [!question]- Component vs directive?
> A component is a directive with a template and its own view. Directives have no template; they decorate an existing element.

> [!question]- Attribute vs structural?
> Attribute directives change an element in place. Structural directives decide whether elements exist at all, via `TemplateRef` and `ViewContainerRef`.

> [!question]- Why does `@for` require `track`?
> Angular needs an identity to reuse DOM nodes when the list changes. A stable id avoids destroying and recreating rows.

> [!question]- `ngClass` / `ngStyle` or class and style bindings?
> Prefer `[class.active]="isActive"` and `[style.width.px]="w"` for single values. They are simpler and faster. Use `ngClass` for object or array maps.

> [!question]- Can two structural directives sit on one element?
> No. Wrap one in `<ng-container>`. With control flow blocks the problem disappears.

> [!question]- Are directives standalone in v19?
> Yes, by default. Import them in the component's `imports` array or use `hostDirectives`.

Related: [[Angular 18 to 19]] · [[Angular Performance]]
