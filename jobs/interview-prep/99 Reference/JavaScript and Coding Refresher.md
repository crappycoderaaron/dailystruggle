---
title: JavaScript and Coding Refresher
tags: [javascript, csharp, coding, interview]
aliases: [var let const, hoisting, closures, event loop, coding questions]
---
# JavaScript and Coding Refresher

> [!abstract] Definition (brief)
> Fast review of the **JavaScript fundamentals** that front-end interviews probe (scope, hoisting, closures, `this`, the event loop, promises) plus a few classic **C# coding problems** (duplicates, quick sort, two-sum). Kept from your earlier prep notes and tightened.

## `var` vs `let` vs `const`

| | `var` | `let` | `const` |
|---|---|---|---|
| Scope | Function | Block | Block |
| Redeclare | Yes | No | No |
| Reassign | Yes | Yes | No (binding is fixed) |
| Hoisting | Hoisted, initialized as `undefined` | Hoisted but in the **temporal dead zone** (error before declaration) | Same as `let` |

```js
console.log(a); var a = 1;    // undefined
console.log(b); let b = 1;    // ReferenceError (TDZ)
const user = { name: 'A' };
user.name = 'B';              // allowed: the object is mutable
user = {};                    // TypeError: the binding is const
```
Quick answer: *"Use `const` by default, `let` when you must reassign, avoid `var`."*

## Core topics

| Topic | One-liner |
|---|---|
| **Closure** | A function that remembers variables from the scope where it was created, even after that scope has finished |
| **`this`** | Set by **how** a function is called (method → object, plain call → `undefined` in strict mode); arrow functions use the enclosing `this` |
| **Prototype** | Objects inherit from other objects through the prototype chain; `class` is syntax sugar over it |
| **`==` vs `===`** | `==` coerces types; `===` doesn't. Prefer `===` |
| **`null` vs `undefined`** | `undefined`: not assigned. `null`: intentionally empty |
| **Event loop** | Single thread; call stack runs sync code, then **microtasks** (promises) run, then the next **macrotask** (timers, I/O) |
| **Promise** | Represents a future value; `then/catch/finally`, `Promise.all`, `allSettled`, `race` |
| **async/await** | Syntax over promises; `await` pauses the function, not the thread |
| **Debounce vs throttle** | Debounce: run after calls stop. Throttle: run at most once per interval |
| **ES6+** | Destructuring, spread/rest, template literals, modules, optional chaining `?.`, nullish `??`, `Map`/`Set` |

```js
// Closure
function counter() { let n = 0; return () => ++n; }
const c = counter(); c(); c();      // 2

// Event loop order
console.log('1');
setTimeout(() => console.log('4'), 0);
Promise.resolve().then(() => console.log('3'));
console.log('2');                    // 1, 2, 3, 4

// Debounce
const debounce = (fn, ms) => { let t; return (...a) => { clearTimeout(t); t = setTimeout(() => fn(...a), ms); }; };
```

## C# coding problems

### Find duplicates
```csharp
static List<int> Duplicates(IEnumerable<int> xs)
{
    var seen = new HashSet<int>();
    var dups = new HashSet<int>();
    foreach (var x in xs) if (!seen.Add(x)) dups.Add(x);       // O(n)
    return dups.ToList();
}
// LINQ: xs.GroupBy(x => x).Where(g => g.Count() > 1).Select(g => g.Key)
```

### Two-sum (indices)
```csharp
static (int, int)? TwoSum(int[] nums, int target)
{
    var map = new Dictionary<int, int>();                      // value → index
    for (int i = 0; i < nums.Length; i++)
    {
        if (map.TryGetValue(target - nums[i], out var j)) return (j, i);
        map[nums[i]] = i;
    }
    return null;                                               // O(n) time, O(n) space
}
```

### Quick sort
```csharp
static void QuickSort(int[] a, int lo, int hi)
{
    if (lo >= hi) return;
    int p = a[(lo + hi) / 2], i = lo, j = hi;
    while (i <= j)
    {
        while (a[i] < p) i++;
        while (a[j] > p) j--;
        if (i <= j) { (a[i], a[j]) = (a[j], a[i]); i++; j--; }
    }
    QuickSort(a, lo, j);
    QuickSort(a, i, hi);
}
// Average O(n log n); worst case O(n²) with bad pivots; in place
```

### Reverse words / palindrome
```csharp
string ReverseWords(string s) => string.Join(' ', s.Split(' ', StringSplitOptions.RemoveEmptyEntries).Reverse());
bool IsPalindrome(string s)
{
    var t = new string(s.Where(char.IsLetterOrDigit).Select(char.ToLower).ToArray());
    return t.SequenceEqual(t.Reverse());
}
```

## How to talk while coding
1. Restate the problem and ask about edge cases (empty, duplicates, negative).
2. Give the simple solution and its complexity, then improve.
3. Write clean code with meaningful names; test with an example out loud.
4. State time and space complexity at the end.

## Interview Q&A

> [!question]- What is hoisting?
> Declarations are processed before code runs. `var` is hoisted and initialized to `undefined`; `let`/`const` are hoisted but not accessible until declared (TDZ); function declarations are fully hoisted.

> [!question]- What is a closure used for?
> Private state, factories, callbacks that remember context, memoization.

> [!question]- Why does `setTimeout(fn, 0)` run after a resolved promise's `then`?
> Promise callbacks are microtasks and run before the next macrotask (timer).

> [!question]- How do you check for duplicates efficiently?
> A `HashSet`: one pass, O(n) time.

Related: [[React Bindings]] · [[AJAX in React]] · [[RxJS]] · [[LINQ]]
