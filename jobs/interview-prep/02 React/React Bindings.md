---
title: React Bindings
tags: [react, javascript, interview]
aliases: [Types of bindings, data binding in React, this binding]
---
# React Bindings

> [!abstract] Definition (brief)
> "Binding" in React means connecting data and behavior to the UI. React has **one-way data flow** (state and props flow down, events flow up). Common kinds: **expression binding** in JSX, **prop/attribute binding**, **event binding**, **controlled inputs** (two-way by hand), **style/class binding**, and in class components **`this` binding** of handlers.

## The types

### 1. One-way data binding (the default)
State → UI. The UI never writes back by itself; an event handler calls `setState`.

### 2. Expression binding in JSX
```jsx
<h3>Hello, {user.name.toUpperCase()}</h3>
<p>{balance > 0 ? 'Funds available' : 'No funds'}</p>
```

### 3. Attribute and prop binding
```jsx
<img src={avatarUrl} alt={user.name} />
<WalletCard owner={user.name} balance={balance} onTopUp={handleTopUp} />   {/* props down */}
```

### 4. Event binding
```jsx
<button onClick={() => save(id)}>Save</button>   {/* camelCase, pass a function */}
<form onSubmit={handleSubmit}>…</form>
```
Pass a **function**, not its result: `onClick={save}` not `onClick={save()}`.

### 5. Controlled components (two-way, by hand)
```jsx
const [name, setName] = useState('');
<input value={name} onChange={e => setName(e.target.value)} />
```
State is the single source of truth. **Uncontrolled** inputs keep their own DOM value and are read with a `ref`:
```jsx
const ref = useRef(null);
<input defaultValue="x" ref={ref} />   // read ref.current.value on submit
```

### 6. Class and style binding
```jsx
<div className={active ? 'card active' : 'card'} style={{ color: 'red', fontSize: 14 }} />
```

### 7. Conditional and list binding
```jsx
{items.map(i => <Row key={i.id} item={i} />)}   {/* key must be stable and unique */}
{loading && <Spinner />}
```

### 8. `this` binding (class components only)
```jsx
class Counter extends React.Component {
  state = { n: 0 };
  handleA = () => this.setState(s => ({ n: s.n + 1 }));        // class field arrow (recommended)
  constructor(p) { super(p); this.handleB = this.handleB.bind(this); }
  handleB() { this.setState(s => ({ n: s.n + 1 })); }          // bind in constructor
  render() { return <button onClick={() => this.handleB()}>{this.state.n}</button>; } // inline arrow
}
```
Function components and hooks make `this` binding unnecessary.

## Angular ↔ React cheat table

| Angular | React |
|---|---|
| `{{ value }}` interpolation | `{value}` |
| `[prop]="value"` property binding | `prop={value}` |
| `(click)="fn()"` event binding | `onClick={fn}` |
| `[(ngModel)]="x"` two-way | `value={x}` + `onChange` (controlled) |
| `[class.active]="on"` | `className={on ? 'active' : ''}` |
| `[style.color]="c"` | `style={{ color: c }}` |
| `@if` / `*ngIf` | `{cond && …}` or ternary |
| `@for … track x.id` | `.map()` with `key` |
| `@Input()` / `input()` | props |
| `@Output()` / `output()` | callback props (`onSomething`) |
| Services + DI | Context, custom hooks |

## Interview Q&A

> [!question]- Does React have two-way binding?
> Not built in. Data flows one way. A controlled input emulates two-way binding: `value` from state plus `onChange` that updates state.

> [!question]- Controlled vs uncontrolled?
> Controlled: React state owns the value. Uncontrolled: the DOM owns it, read via `ref`. Controlled is better for validation and instant feedback; uncontrolled is fine for simple forms and file inputs.

> [!question]- Why are `key`s needed?
> They give React a stable identity for list items, so it updates, moves or removes the right DOM nodes.

> [!question]- Why does `onClick={handle()}` run immediately?
> Because `handle()` is called during render and its return value is passed. Pass `handle` or `() => handle(x)`.

> [!question]- How do child components talk to parents?
> Parents pass callback props; children call them. For distant components use Context or a state library.

Related: [[AJAX in React]] · [[State Management]] · [[Directives]]
