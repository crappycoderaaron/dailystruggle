---
title: Genspark Live Coding Practice
tags: [genspark, krones, coding, practice, csharp, sql, mongodb, dotnet]
aliases: [live coding practice, Genspark coding round, C# practice problems, Web API practice, SQL practice]
---
# Genspark Live Coding Practice

> [!abstract] Definition (brief)
> Practice problems in the style of a live, hands-on .NET coding round with **no AI tools**. Each problem is set first; the answer is collapsed. **Attempt it on a blank file with a timer, talking aloud, before you open the answer.** Then compare and note what you missed. These are practice-style problems, not leaked questions: nobody has told me what the real round asks.

> [!tip] How to practise
> - Plain Rider or an editor with AI features off. Create a console project (`dotnet new console`) for C# problems, a web project (`dotnet new web` or `webapi`) for the API ones.
> - 20 to 40 minutes each. Run it; show the output.
> - Say what you are doing and why. The JD says you must "write, explain and debug".
> - If you get stuck, say what you would try next. Silence is worse than a wrong idea said aloud.

Order: A (OOP) → B (collections and LINQ) → C (debug) → D (Web API) → E (SQL) → F (MongoDB).

---

## A. C# and OOP

### A1. Shapes

> [!todo] Problem
> Write an abstract `Shape` with `Name` and an abstract `Area()`. Add `Circle` and `Rectangle`. Put a few in a `List<Shape>`, print each name and area (2 decimals), and the total area. Adding a `Triangle` must not need changes to the printing code.

> [!question]- Answer
> ```csharp
> abstract class Shape
> {
>     public abstract string Name { get; }
>     public abstract double Area();
> }
>
> class Circle(double radius) : Shape
> {
>     public override string Name => "Circle";
>     public override double Area() => Math.PI * radius * radius;
> }
>
> class Rectangle(double width, double height) : Shape
> {
>     public override string Name => "Rectangle";
>     public override double Area() => width * height;
> }
>
> var shapes = new List<Shape> { new Circle(2), new Rectangle(3, 4) };
> foreach (var s in shapes) Console.WriteLine($"{s.Name}: {s.Area():F2}");
> Console.WriteLine($"Total: {shapes.Sum(s => s.Area()):F2}");
> ```
> Say: polymorphism (the loop calls `Area()` on the base type), open/closed (a new shape is a new class). Primary constructors need C# 12; use ordinary constructors and fields if your target is older.

### A2. Swap a rule without editing the class

> [!todo] Problem
> An `OrderService` applies a discount. Regular customers get 0%, members 10%, staff 25%. Add a new type later without touching `OrderService`. Use an interface and constructor injection. Show two calls.

> [!question]- Answer
> ```csharp
> interface IDiscount { decimal Apply(decimal amount); }
>
> class NoDiscount : IDiscount     { public decimal Apply(decimal a) => a; }
> class MemberDiscount : IDiscount { public decimal Apply(decimal a) => a * 0.90m; }
> class StaffDiscount : IDiscount  { public decimal Apply(decimal a) => a * 0.75m; }
>
> class OrderService(IDiscount discount)
> {
>     public decimal Total(decimal amount) => Math.Round(discount.Apply(amount), 2);
> }
>
> Console.WriteLine(new OrderService(new MemberDiscount()).Total(200m)); // 180.00
> Console.WriteLine(new OrderService(new StaffDiscount()).Total(200m));  // 150.00
> ```
> Say: strategy pattern, dependency inversion, `decimal` for money (never `double`). In ASP.NET Core you register the chosen implementation in DI. See [[SOLID]], [[Design Patterns]] and [[Dependency Injection]].

### A3. Protect an account

> [!todo] Problem
> Write `Account` with a private balance, `Deposit(decimal)`, `Withdraw(decimal)` and a read-only `Balance`. Reject amounts of zero or less, and withdrawals larger than the balance, with exceptions. Write two quick checks.

> [!question]- Answer
> ```csharp
> class Account
> {
>     public decimal Balance { get; private set; }
>
>     public void Deposit(decimal amount)
>     {
>         if (amount <= 0) throw new ArgumentOutOfRangeException(nameof(amount), "Amount must be positive.");
>         Balance += amount;
>     }
>
>     public void Withdraw(decimal amount)
>     {
>         if (amount <= 0) throw new ArgumentOutOfRangeException(nameof(amount), "Amount must be positive.");
>         if (amount > Balance) throw new InvalidOperationException("Insufficient funds.");
>         Balance -= amount;
>     }
> }
>
> var a = new Account();
> a.Deposit(100m);
> a.Withdraw(30m);
> Console.WriteLine(a.Balance); // 70
> try { a.Withdraw(500m); } catch (InvalidOperationException e) { Console.WriteLine(e.Message); }
> ```
> Say: encapsulation (the setter is private so the rules cannot be bypassed). For concurrent callers this needs a lock or a database transaction; mention it, do not build it unless asked. Do not claim this is how the TNW wallet worked unless you tell your own story from [[My Stories]].

### A4. Quick-fire (answer aloud in 30 seconds each)

> [!question]- Answers
> - `==` versus `Equals` versus `ReferenceEquals` on a string and on two class instances.
> - What does `using` do? What is `IDisposable`?
> - `string` versus `StringBuilder`: when does it matter?
> - `ref`, `out` and `in`?
> - `const` versus `readonly` versus `static readonly`?
> - What is boxing? ([[Quick Hits]])
> - What are generics and a generic constraint (`where T : class, new()`)?
> - What does `yield return` do?
> - Extension methods: what are they and where would you use one?
> - `Task` versus `ValueTask`; `Task.WhenAll`.
>
> Check yourself in the book: [[Quick Hits]], [[Async TPL PLINQ]], [[LINQ]].

---

## B. Collections and LINQ

### B1. Word frequency

> [!todo] Problem
> Given `"the cat and the hat and the bat"`, print each word with its count, most frequent first, ties alphabetical. Do it once with a `Dictionary` and once with LINQ.

> [!question]- Answer
> ```csharp
> var text = "the cat and the hat and the bat";
> var words = text.Split(' ', StringSplitOptions.RemoveEmptyEntries);
>
> // Dictionary version
> var counts = new Dictionary<string, int>();
> foreach (var w in words)
>     counts[w] = counts.GetValueOrDefault(w) + 1;
> foreach (var kv in counts.OrderByDescending(k => k.Value).ThenBy(k => k.Key))
>     Console.WriteLine($"{kv.Key}: {kv.Value}");
>
> // LINQ version
> foreach (var g in words.GroupBy(w => w).OrderByDescending(g => g.Count()).ThenBy(g => g.Key))
>     Console.WriteLine($"{g.Key}: {g.Count()}");
> ```
> Output: `the: 3`, `and: 2`, `bat: 1`, `cat: 1`, `hat: 1`. Say: O(n) for the dictionary, then a sort. Add `StringComparer.OrdinalIgnoreCase` if case should not matter.

### B2. Top customers

> [!todo] Problem
> `record Order(int Id, string Customer, decimal Amount);` Given a list of orders, print the top 2 customers by total spend with their order counts.

> [!question]- Answer
> ```csharp
> record Order(int Id, string Customer, decimal Amount);
>
> var orders = new List<Order>
> {
>     new(1, "Asha", 120m), new(2, "Ravi", 80m), new(3, "Asha", 40m),
>     new(4, "Meena", 300m), new(5, "Ravi", 100m)
> };
>
> var top = orders
>     .GroupBy(o => o.Customer)
>     .Select(g => new { Customer = g.Key, Total = g.Sum(o => o.Amount), Count = g.Count() })
>     .OrderByDescending(x => x.Total)
>     .Take(2);
>
> foreach (var t in top) Console.WriteLine($"{t.Customer}: {t.Total} ({t.Count} orders)");
> // Meena: 300 (1 orders)
> // Ravi: 180 (2 orders)
> ```
> Check by hand: Meena 300, Ravi 180, Asha 160, so the top 2 are **Meena** and **Ravi**. Always verify output against a hand count. Say: LINQ is deferred; `ToList()` forces it. See [[LINQ]].

### B3. Two sum

> [!todo] Problem
> Return the indexes of two numbers in an array that add up to a target, or `null`. Make it O(n).

> [!question]- Answer
> ```csharp
> static (int, int)? TwoSum(int[] nums, int target)
> {
>     var seen = new Dictionary<int, int>(); // value -> index
>     for (int i = 0; i < nums.Length; i++)
>     {
>         if (seen.TryGetValue(target - nums[i], out var j)) return (j, i);
>         seen[nums[i]] = i;
>     }
>     return null;
> }
>
> Console.WriteLine(TwoSum([2, 7, 11, 15], 9)); // (0, 1)
> ```

### B4. Palindrome and first non-repeating character

> [!todo] Problem
> (a) Is a string a palindrome, ignoring case and non-letters? (b) Return the first character that occurs once.

> [!question]- Answer
> ```csharp
> static bool IsPalindrome(string s)
> {
>     var cleaned = s.Where(char.IsLetterOrDigit).Select(char.ToLowerInvariant).ToArray();
>     for (int i = 0, j = cleaned.Length - 1; i < j; i++, j--)
>         if (cleaned[i] != cleaned[j]) return false;
>     return true;
> }
>
> static char? FirstUnique(string s) =>
>     s.GroupBy(c => c).Where(g => g.Count() == 1).Select(g => (char?)g.Key).FirstOrDefault();
>
> Console.WriteLine(IsPalindrome("A man, a plan, a canal: Panama")); // True
> Console.WriteLine(FirstUnique("swiss"));                           // w
> ```
> `GroupBy` keeps first-appearance order, which is why `FirstUnique` works.

---

## C. Debugging

### C1. Find five bugs

> [!todo] Problem
> This compiles. List what is wrong and fix it. It should print the average of the even numbers and remove names shorter than 3 letters.
> ```csharp
> var nums = new List<int> { 1, 2, 3, 4, 5, 6 };
> int sum = 0, count = 0;
> foreach (var n in nums)
>     if (n % 2 == 0) { sum += n; count++; }
> Console.WriteLine("Average: " + sum / count);
>
> var names = new List<string> { "Jo", "Ravi", "Al", "Meena" };
> foreach (var name in names)
>     if (name.Length < 3) names.Remove(name);
>
> string s = null;
> Console.WriteLine(s.Length);
>
> async void Save() { await Task.Delay(100); throw new Exception("x"); }
> Save();
> ```

> [!question]- Answer
> 1. `sum / count` is **integer division**: 12 / 3 = 4 here, but with other data it truncates. Cast: `(double)sum / count`.
> 2. `count` can be **zero** (no even numbers): divide by zero. Guard it.
> 3. **Modifying a list inside `foreach`** throws `InvalidOperationException` ("Collection was modified"). Use `names.RemoveAll(n => n.Length < 3);`.
> 4. `s.Length` on a null string is a **NullReferenceException**. Check `s?.Length ?? 0`, or do not make it null.
> 5. `async void` cannot be awaited and its exception **crashes the process** instead of reaching the caller. Return `Task` and `await Save();`.
>
> Say each reason as well as the fix. A bug found and explained scores better than a silent fix.

### C2. A slow, leaking API method

> [!todo] Problem
> What is wrong with this controller action, and how would you fix it?
> ```csharp
> [HttpGet("{id}")]
> public Product Get(int id)
> {
>     var db = new AppDbContext();
>     var all = db.Products.ToList();
>     var p = all.FirstOrDefault(x => x.Id == id);
>     return p;
> }
> ```

> [!question]- Answer
> - The **whole table is loaded** and filtered in memory. Filter in the database: `FirstOrDefaultAsync(x => x.Id == id)`.
> - A **new `DbContext` is created and never disposed**. Inject it (scoped) through the constructor.
> - It is **synchronous** I/O in a web action. Make it `async Task<ActionResult<ProductDto>>` and await.
> - It returns **`null` as 200 OK** and the **entity**. Return `NotFound()` and a DTO.
> - Consider `AsNoTracking()` for a read.
>
> ```csharp
> [HttpGet("{id:int}")]
> public async Task<ActionResult<ProductDto>> Get(int id, CancellationToken ct)
> {
>     var p = await _db.Products.AsNoTracking()
>         .Where(x => x.Id == id)
>         .Select(x => new ProductDto(x.Id, x.Name, x.Price))
>         .FirstOrDefaultAsync(ct);
>     return p is null ? NotFound() : Ok(p);
> }
> ```
> See [[ORM and EF Core]] and [[Dependency Injection]].

---

## D. ASP.NET Core Web API

### D1. A small Products API

> [!todo] Problem
> Build a Web API for products: `GET /api/products`, `GET /api/products/{id}`, `POST /api/products`, `DELETE /api/products/{id}`. A product has `Id`, `Name` (required, up to 100 characters) and `Price` (greater than 0). Keep data in memory behind an interface, registered with DI. Return correct status codes. Time: 30 minutes.

> [!question]- Answer
> ```csharp
> // Models
> public record Product(int Id, string Name, decimal Price);
>
> public record CreateProductRequest(
>     [property: System.ComponentModel.DataAnnotations.Required,
>                System.ComponentModel.DataAnnotations.StringLength(100)] string Name,
>     [property: System.ComponentModel.DataAnnotations.Range(0.01, 1_000_000)] decimal Price);
>
> // Service
> public interface IProductStore
> {
>     IReadOnlyList<Product> GetAll();
>     Product? Get(int id);
>     Product Add(string name, decimal price);
>     bool Remove(int id);
> }
>
> public class InMemoryProductStore : IProductStore
> {
>     private readonly System.Collections.Concurrent.ConcurrentDictionary<int, Product> _items = new();
>     private int _nextId;
>
>     public IReadOnlyList<Product> GetAll() => _items.Values.OrderBy(p => p.Id).ToList();
>     public Product? Get(int id) => _items.TryGetValue(id, out var p) ? p : null;
>     public Product Add(string name, decimal price)
>     {
>         var p = new Product(Interlocked.Increment(ref _nextId), name, price);
>         _items[p.Id] = p;
>         return p;
>     }
>     public bool Remove(int id) => _items.TryRemove(id, out _);
> }
>
> // Controller
> [ApiController]
> [Route("api/[controller]")]
> public class ProductsController(IProductStore store) : ControllerBase
> {
>     [HttpGet]
>     public ActionResult<IEnumerable<Product>> GetAll() => Ok(store.GetAll());
>
>     [HttpGet("{id:int}")]
>     public ActionResult<Product> Get(int id) =>
>         store.Get(id) is { } p ? Ok(p) : NotFound();
>
>     [HttpPost]
>     public ActionResult<Product> Create(CreateProductRequest request)
>     {
>         var p = store.Add(request.Name, request.Price);
>         return CreatedAtAction(nameof(Get), new { id = p.Id }, p);   // 201 + Location header
>     }
>
>     [HttpDelete("{id:int}")]
>     public IActionResult Delete(int id) => store.Remove(id) ? NoContent() : NotFound();
> }
>
> // Program.cs
> var builder = WebApplication.CreateBuilder(args);
> builder.Services.AddControllers();
> builder.Services.AddSingleton<IProductStore, InMemoryProductStore>(); // singleton because the data lives in the object
> var app = builder.Build();
> app.MapControllers();
> app.Run();
> ```
> Say out loud: `[ApiController]` returns 400 on invalid input automatically; 201 with `Location` on create; 204 on delete; 404 when missing; the interface lets you swap in EF Core later (then register it **scoped**). If asked for async, change the interface to `Task<...>` and pass a `CancellationToken`. Test with `curl` or a `.http` file.

### D2. A timing middleware

> [!todo] Problem
> Write middleware that logs the method, path, status code and elapsed milliseconds for every request.

> [!question]- Answer
> ```csharp
> public class TimingMiddleware(RequestDelegate next, ILogger<TimingMiddleware> logger)
> {
>     public async Task InvokeAsync(HttpContext context)
>     {
>         var sw = System.Diagnostics.Stopwatch.StartNew();
>         try
>         {
>             await next(context);
>         }
>         finally
>         {
>             sw.Stop();
>             logger.LogInformation("{Method} {Path} -> {Status} in {Elapsed} ms",
>                 context.Request.Method, context.Request.Path, context.Response.StatusCode, sw.ElapsedMilliseconds);
>         }
>     }
> }
>
> // Program.cs: register early so it times everything after it
> app.UseMiddleware<TimingMiddleware>();
> ```
> Say: order matters; `next` calls the rest of the pipeline; structured logging uses named placeholders, not string interpolation. See [[Middleware Filters Cross-cutting]].

### D3. Say aloud

> [!question]- Short answers to be ready for
> - Controller versus minimal API: when each? (Minimal APIs are lighter; controllers give filters and conventions.)
> - Model binding sources: `[FromRoute]`, `[FromQuery]`, `[FromBody]`, `[FromHeader]`.
> - `IActionResult` versus `ActionResult<T>`.
> - How would you add pagination to `GET /api/products`? (`page`, `pageSize`, cap `pageSize`, `Skip`/`Take` after a stable `OrderBy`, return total in a header or wrapper.)
> - Where do you keep connection strings and secrets? (Configuration from environment variables or a secret store; never in source.)
> - How do you unit-test the controller? (Construct it with a fake `IProductStore`; call the method; assert the result type.)

---

## E. SQL Server

Use this schema in any SQL Server (a free Developer edition, or Docker). Write the queries before opening the answers.

```sql
CREATE TABLE Departments (Id INT PRIMARY KEY, Name NVARCHAR(50));
CREATE TABLE Employees   (Id INT PRIMARY KEY, Name NVARCHAR(50), Email NVARCHAR(100),
                          DepartmentId INT NULL, Salary DECIMAL(10,2));
INSERT INTO Departments VALUES (1,'IT'),(2,'HR'),(3,'Finance');
INSERT INTO Employees VALUES
 (1,'Asha','a@x.com',1,90000),(2,'Ravi','r@x.com',1,70000),(3,'Meena','m@x.com',2,60000),
 (4,'John','a@x.com',1,70000),(5,'Priya','p@x.com',2,85000);
```

> [!todo] E1. Second highest salary (distinct).
> > [!question]- Answer
> > ```sql
> > SELECT MAX(Salary) AS SecondHighest
> > FROM Employees
> > WHERE Salary < (SELECT MAX(Salary) FROM Employees);
> > -- 85000. Alternative with DENSE_RANK: handles "Nth highest".
> > SELECT DISTINCT Salary FROM (
> >   SELECT Salary, DENSE_RANK() OVER (ORDER BY Salary DESC) AS rk FROM Employees
> > ) t WHERE rk = 2;
> > ```

> [!todo] E2. Highest-paid employee in each department.
> > [!question]- Answer
> > ```sql
> > SELECT d.Name AS Department, e.Name, e.Salary
> > FROM (
> >   SELECT *, ROW_NUMBER() OVER (PARTITION BY DepartmentId ORDER BY Salary DESC) AS rn
> >   FROM Employees
> > ) e
> > JOIN Departments d ON d.Id = e.DepartmentId
> > WHERE e.rn = 1;
> > -- IT: Asha 90000, HR: Priya 85000. Use RANK or DENSE_RANK if ties must all show.
> > ```

> [!todo] E3. Departments with no employees.
> > [!question]- Answer
> > ```sql
> > SELECT d.Name
> > FROM Departments d
> > LEFT JOIN Employees e ON e.DepartmentId = d.Id
> > WHERE e.Id IS NULL;
> > -- Finance. NOT EXISTS gives the same result and is often clearer.
> > ```

> [!todo] E4. Emails used more than once.
> > [!question]- Answer
> > ```sql
> > SELECT Email, COUNT(*) AS Uses
> > FROM Employees
> > GROUP BY Email
> > HAVING COUNT(*) > 1;
> > -- a@x.com, 2
> > ```

> [!todo] E5. Average salary per department, only where the average is above 70000.
> > [!question]- Answer
> > ```sql
> > SELECT d.Name, AVG(e.Salary) AS AvgSalary
> > FROM Employees e
> > JOIN Departments d ON d.Id = e.DepartmentId
> > GROUP BY d.Name
> > HAVING AVG(e.Salary) > 70000;
> > -- IT: 76666.67, HR: 72500. Say why HAVING and not WHERE.
> > ```

> [!todo] E6. Delete the later duplicate of each email, keeping the lowest `Id`.
> > [!question]- Answer
> > ```sql
> > WITH d AS (
> >   SELECT *, ROW_NUMBER() OVER (PARTITION BY Email ORDER BY Id) AS rn FROM Employees
> > )
> > DELETE FROM d WHERE rn > 1;
> > -- Run the SELECT version first, and do it inside a transaction when practising.
> > ```

> [!question]- Say aloud
> - Why is `SELECT *` a poor habit in application code?
> - What is an index seek versus a scan, and how do you see it? (the execution plan)
> - How do you stop SQL injection? (parameters)
> - What is the N+1 problem in EF Core and how do you fix it? (`Include`, or a projection with `Select`)
>
> See [[ORM and EF Core]] and [[Database Scaling]]. Where you did SQL work: [[My Stories]] story 2.

---

## F. MongoDB (a gap: learn, never claim)

> [!todo] F1. Translate the query
> A collection `orders` has documents `{ customerId, status, total }`. Write in `mongosh`: (a) all paid orders over 1000, highest first; (b) total spend per customer for paid orders, biggest first; (c) the index that serves (a).

> [!question]- Answer
> ```javascript
> // (a)
> db.orders.find({ status: "paid", total: { $gt: 1000 } }).sort({ total: -1 })
>
> // (b)
> db.orders.aggregate([
>   { $match: { status: "paid" } },
>   { $group: { _id: "$customerId", spend: { $sum: "$total" } } },
>   { $sort: { spend: -1 } }
> ])
>
> // (c) equality field first, then the range/sort field
> db.orders.createIndex({ status: 1, total: -1 })
> ```
> Then check `explain("executionStats")` for an index scan. See [[MongoDB for SQL Server Developers]].

> [!todo] F2. The same in C#
> With the `MongoDB.Driver` package, write the (a) query for an `Order` class.

> [!question]- Answer
> ```csharp
> var results = await orders
>     .Find(o => o.Status == "paid" && o.Total > 1000m)
>     .SortByDescending(o => o.Total)
>     .ToListAsync();
> ```
> The collection comes from `new MongoClient(connectionString).GetDatabase("shop").GetCollection<Order>("orders")`. Read the connection string from configuration. If asked whether you have used it: "Not in production; I'm learning it" ([[Genspark Gap-Closing Plan]]).

---

## After each session

Write down, in words, what you stumbled on. Do the stumbles again from a blank file the next day. Related: [[Genspark Interview Questions]] · [[Genspark Gap-Closing Plan]] · [[JavaScript and Coding Refresher]] · [[Home]]
