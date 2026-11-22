---
title: CSharp Live Coding Booklet
tags: [genworx, csharp, coding, interview, live-coding]
aliases: [C# live coding booklet, live coding booklet, live coding questions, C# coding round, Genworx coding round]
---
# CSharp Live Coding Booklet

> [!abstract] Definition (brief)
> 55 short problems of the kind asked in a **15-minute live coding round** for a .NET developer, each with a model answer you can write by hand: strings, arrays, LINQ, OOP, ASP.NET Core Web API, SQL, MongoDB and spot-the-bug. Built for the Genworx.ai .NET Developer round (C#, ASP.NET Core, Web API, SQL Server, MongoDB, coding without AI tools), but it works for any .NET coding round.

## How to use it

1. Questions marked ★ fit a 15-minute round best. Do those first.
2. Read the question, write your answer in a plain editor (no IntelliSense, no AI), say it out loud, then open the answer.
3. Each answer gives the **approach**, the **code**, and **what to say** to the interviewer.
4. Ask Claude to "quiz me on CSharp Live Coding Booklet" to go through them one at a time.
5. The plain C# and Web API answers (questions 1–39, 51, 52, 54 and 55) were compiled and run on .NET 8, and the SQL was run against test tables. The EF Core, MongoDB and SQL Server-only lines were checked by reading, not by running.

> [!tip] How to run the 15 minutes
> - **Restate and confirm one example** before typing ("so for 'swiss' the answer is 'w'?").
> - **Talk while you code.** A simple loop you explain clearly beats clever code you go quiet on.
> - **Make it work, then make it better.** Say "this is O(n²); a dictionary makes it O(n)" even if there's no time to rewrite.
> - **Stuck? Say what you're thinking.** Interviewers often give a hint, and taking it well counts.
> - **Handle the edge cases out loud:** empty input, null, one element, duplicates.

## Strings

> [!question]- 1. ★ Reverse a string without `Array.Reverse` or LINQ
> **Approach:** strings are immutable in C#, so copy into a `char[]`, swap from both ends inward, and build a new string.
>
> ```csharp
> static string Reverse(string s)
> {
>     char[] chars = s.ToCharArray();
>     int left = 0, right = chars.Length - 1;
>
>     while (left < right)
>     {
>         (chars[left], chars[right]) = (chars[right], chars[left]);   // tuple swap
>         left++;
>         right--;
>     }
>     return new string(chars);
> }
> // Reverse("hello") → "olleh"
> ```
>
> **Say:** O(n) time. You can't change a string in place because strings are immutable, which is why the `char[]` copy is needed.

> [!question]- 2. ★ Reverse the order of words in a sentence ("I love C#" → "C# love I")
> **Approach:** split on spaces, then append the words from last to first.
>
> ```csharp
> static string ReverseWords(string sentence)
> {
>     string[] words = sentence.Split(' ', StringSplitOptions.RemoveEmptyEntries);
>     var sb = new StringBuilder();
>
>     for (int i = words.Length - 1; i >= 0; i--)
>     {
>         sb.Append(words[i]);
>         if (i > 0) sb.Append(' ');
>     }
>     return sb.ToString();
> }
> // ReverseWords("I love C#") → "C# love I"
> ```
>
> **One-line version:** `string.Join(" ", Enumerable.Reverse(sentence.Split(' ', StringSplitOptions.RemoveEmptyEntries)))`
>
> **Say:** `RemoveEmptyEntries` handles double spaces. I call `Enumerable.Reverse(...)` rather than `words.Reverse()` because from C# 14 `words.Reverse()` on an array can pick the in-place `Span` version, which returns nothing.

> [!question]- 3. ★ Check if a string is a palindrome, ignoring case and spaces
> **Approach:** two pointers from both ends. Skip anything that isn't a letter or digit, and compare lowercased characters.
>
> ```csharp
> static bool IsPalindrome(string s)
> {
>     int left = 0, right = s.Length - 1;
>
>     while (left < right)
>     {
>         if (!char.IsLetterOrDigit(s[left]))  { left++;  continue; }
>         if (!char.IsLetterOrDigit(s[right])) { right--; continue; }
>
>         if (char.ToLowerInvariant(s[left]) != char.ToLowerInvariant(s[right]))
>             return false;
>
>         left++;
>         right--;
>     }
>     return true;
> }
> // IsPalindrome("A man, a plan, a canal: Panama") → true
> // IsPalindrome("hello") → false
> ```
>
> **Say:** O(n) time and O(1) extra space. Comparing with a reversed copy also works but builds a second string. It stops at the first mismatch.

> [!question]- 4. Count the vowels and consonants in a string
> **Approach:** loop once. Skip anything that isn't a letter, then check whether it's in "aeiou".
>
> ```csharp
> static (int Vowels, int Consonants) CountLetters(string s)
> {
>     const string vowels = "aeiou";
>     int v = 0, c = 0;
>
>     foreach (char ch in s.ToLowerInvariant())
>     {
>         if (!char.IsLetter(ch)) continue;   // spaces, digits, punctuation
>         if (vowels.Contains(ch)) v++;
>         else c++;
>     }
>     return (v, c);
> }
> // CountLetters("Hello World!") → (3, 7)
> ```
>
> **Say:** returning a named tuple avoids `out` parameters. Lowercasing once up front means I don't have to check "AEIOU" too.

> [!question]- 5. ★ Find the first non-repeating character ("swiss" → 'w')
> **Approach:** two passes. First count every character in a dictionary, then walk the **string** again and return the first character with count 1.
>
> ```csharp
> static char? FirstNonRepeating(string s)
> {
>     var counts = new Dictionary<char, int>();
>     foreach (char c in s)
>         counts[c] = counts.GetValueOrDefault(c) + 1;
>
>     foreach (char c in s)                 // the string keeps the original order
>         if (counts[c] == 1) return c;
>
>     return null;                          // every character repeats
> }
> // FirstNonRepeating("swiss") → 'w'
> // FirstNonRepeating("aabb") → null
> ```
>
> **Say:** O(n). The second loop goes over the string, not the dictionary, because the dictionary doesn't promise any order. `counts.GetValueOrDefault(c) + 1` is the short form of `if (ContainsKey) counts[c]++; else counts[c] = 1;`.

> [!question]- 6. ★ Check whether two strings are anagrams ("listen" / "silent")
> **Approach:** count the characters of the first string, subtract for the second, and fail as soon as a count would go below zero.
>
> ```csharp
> static bool IsAnagram(string a, string b)
> {
>     if (a.Length != b.Length) return false;
>
>     var counts = new Dictionary<char, int>();
>     foreach (char c in a)
>         counts[c] = counts.GetValueOrDefault(c) + 1;
>
>     foreach (char c in b)
>     {
>         if (!counts.TryGetValue(c, out int n) || n == 0) return false;
>         counts[c] = n - 1;
>     }
>     return true;
> }
> // IsAnagram("listen", "silent") → true
> // IsAnagram("rat", "car") → false
> ```
>
> **Shorter but slower:** `a.OrderBy(c => c).SequenceEqual(b.OrderBy(c => c))` is O(n log n) because it sorts.
>
> **Say:** the length check is a free early exit. If the interviewer says "ignore case and spaces", clean both strings first: `new string(s.Where(char.IsLetter).Select(char.ToLowerInvariant).ToArray())`.

> [!question]- 7. Remove duplicate characters, keeping first occurrences ("programming" → "progamin")
> **Approach:** a `HashSet<char>` remembers what you've seen. `Add` returns `false` when the character is already there.
>
> ```csharp
> static string RemoveDuplicateChars(string s)
> {
>     var seen = new HashSet<char>();
>     var sb = new StringBuilder();
>
>     foreach (char c in s)
>         if (seen.Add(c))        // true only the first time
>             sb.Append(c);
>
>     return sb.ToString();
> }
> // RemoveDuplicateChars("programming") → "progamin"
> ```
>
> **Say:** O(n). `new string(s.Distinct().ToArray())` gives the same result in practice, but the documentation doesn't promise `Distinct` keeps order, so the loop is the safe answer.

> [!question]- 8. Find the most frequent character in a string
> **Approach:** count with a dictionary and track the best so far in the same loop.
>
> ```csharp
> static char MostFrequent(string s)
> {
>     if (string.IsNullOrEmpty(s))
>         throw new ArgumentException("Input must not be empty.", nameof(s));
>
>     var counts = new Dictionary<char, int>();
>     char best = s[0];
>
>     foreach (char c in s)
>     {
>         counts[c] = counts.GetValueOrDefault(c) + 1;
>         if (counts[c] > counts[best]) best = c;
>     }
>     return best;
> }
> // MostFrequent("programming") → 'r'  (r, g and m all appear twice; r got there first)
> ```
>
> **LINQ version:** `s.GroupBy(c => c).OrderByDescending(g => g.Count()).First().Key`
>
> **Say:** ask how to break ties. This version returns the character that reached the top count first.

> [!question]- 9. Capitalize the first letter of every word
> **Approach:** walk the characters and uppercase any letter that comes right after a space (or at the start).
>
> ```csharp
> static string CapitalizeWords(string s)
> {
>     char[] chars = s.ToCharArray();
>     bool startOfWord = true;
>
>     for (int i = 0; i < chars.Length; i++)
>     {
>         if (chars[i] == ' ')
>         {
>             startOfWord = true;
>         }
>         else if (startOfWord)
>         {
>             chars[i] = char.ToUpper(chars[i]);
>             startOfWord = false;
>         }
>     }
>     return new string(chars);
> }
> // CapitalizeWords("hello world from chennai") → "Hello World From Chennai"
> ```
>
> **Built-in:** `CultureInfo.CurrentCulture.TextInfo.ToTitleCase(s.ToLower())`. The `ToLower()` matters because `ToTitleCase` leaves all-caps words like "HELLO" unchanged.

> [!question]- 10. Compress a string ("aaabbc" → "a3b2c1")
> **Approach:** count each run of the same character. When the character changes (or the string ends), write the character and its count.
>
> ```csharp
> static string Compress(string s)
> {
>     if (s.Length == 0) return s;
>
>     var sb = new StringBuilder();
>     int count = 1;
>
>     for (int i = 1; i <= s.Length; i++)
>     {
>         if (i < s.Length && s[i] == s[i - 1])
>         {
>             count++;
>         }
>         else
>         {
>             sb.Append(s[i - 1]).Append(count);
>             count = 1;
>         }
>     }
>     return sb.ToString();
> }
> // Compress("aaabbc") → "a3b2c1"
> ```
>
> **Say:** the loop runs to `i <= s.Length` on purpose so the last run gets written without extra code after the loop. A common follow-up: "return the original if the compressed version isn't shorter".

## Arrays and numbers

> [!question]- 11. ★ Find the second-largest number without sorting
> **Approach:** one pass, tracking the largest and second largest. When a new largest arrives, the old largest becomes second.
>
> ```csharp
> static int? SecondLargest(int[] nums)
> {
>     int? first = null, second = null;
>
>     foreach (int n in nums)
>     {
>         if (first == null || n > first)
>         {
>             second = first;
>             first = n;
>         }
>         else if (n != first && (second == null || n > second))
>         {
>             second = n;
>         }
>     }
>     return second;    // null when there are fewer than two distinct values
> }
> // SecondLargest(new[] { 5, 1, 9, 9, 7 }) → 7
> ```
>
> **Say:** O(n) versus O(n log n) for sorting. I use `int?` instead of starting at `int.MinValue`, because `int.MinValue` breaks if the array really contains it. `n != first` stops a duplicate of the maximum from becoming "second".

> [!question]- 12. ★ Find the duplicates in an int array
> **Approach:** a `HashSet` of numbers seen so far. If `Add` fails, it's a duplicate. A second set stops a number being reported twice.
>
> ```csharp
> static List<int> FindDuplicates(int[] nums)
> {
>     var seen = new HashSet<int>();
>     var duplicates = new HashSet<int>();
>
>     foreach (int n in nums)
>         if (!seen.Add(n))
>             duplicates.Add(n);
>
>     return duplicates.ToList();
> }
> // FindDuplicates(new[] { 4, 2, 7, 2, 4, 4 }) → [2, 4]
> ```
>
> **LINQ version:** `nums.GroupBy(n => n).Where(g => g.Count() > 1).Select(g => g.Key).ToList()`
>
> **Say:** O(n) time and O(n) memory. The nested-loop version is O(n²); mention it as the first idea, then improve it.

> [!question]- 13. Find the missing number in an array of 1 to n
> **Approach:** the sum of 1..n is `n × (n + 1) / 2`. Subtract the actual sum; what's left is the missing number.
>
> ```csharp
> static int FindMissing(int[] nums)        // holds 1..n with exactly one missing
> {
>     int n = nums.Length + 1;
>     long expected = (long)n * (n + 1) / 2;
>     long actual = 0;
>
>     foreach (int x in nums)
>         actual += x;
>
>     return (int)(expected - actual);
> }
> // FindMissing(new[] { 1, 2, 4, 5 }) → 3
> ```
>
> **Say:** O(n) time, O(1) space, no sorting needed. I use `long` so the sum can't overflow for large n.

> [!question]- 14. ★ Two-sum: return the indices of two numbers that add up to a target
> **Approach:** for each number, the partner you need is `target - number`. Keep a dictionary of value → index for the numbers already seen.
>
> ```csharp
> static (int, int)? TwoSum(int[] nums, int target)
> {
>     var indexOf = new Dictionary<int, int>();   // value → index
>
>     for (int i = 0; i < nums.Length; i++)
>     {
>         int needed = target - nums[i];
>         if (indexOf.TryGetValue(needed, out int j))
>             return (j, i);
>
>         indexOf[nums[i]] = i;
>     }
>     return null;
> }
> // TwoSum(new[] { 2, 7, 11, 15 }, 9) → (0, 1)
> ```
>
> **Say:** the brute force is two nested loops, O(n²). The dictionary makes it O(n). Checking before inserting stops a number from pairing with itself.

> [!question]- 15. Move all zeros to the end while keeping the order of the rest
> **Approach:** a `write` index packs the non-zero numbers to the front in order, then the rest is filled with zeros.
>
> ```csharp
> static void MoveZeros(int[] nums)
> {
>     int write = 0;
>
>     for (int i = 0; i < nums.Length; i++)
>         if (nums[i] != 0)
>             nums[write++] = nums[i];
>
>     while (write < nums.Length)
>         nums[write++] = 0;
> }
> // [0, 1, 0, 3, 12] → [1, 3, 12, 0, 0]
> ```
>
> **Say:** O(n), done in place with no second array. `write` never gets ahead of `i`, so nothing is overwritten before it's read.

> [!question]- 16. Rotate an array by k positions
> **Approach (easy to explain):** each element moves to `(i + k) % n` in a new array. **In place:** reverse the whole array, then reverse the first k and the rest.
>
> ```csharp
> // With a second array
> static int[] RotateRight(int[] nums, int k)
> {
>     int n = nums.Length;
>     var result = new int[n];
>     for (int i = 0; i < n; i++)
>         result[(i + k) % n] = nums[i];
>     return result;
> }
>
> // In place, using three reversals
> static void RotateRightInPlace(int[] nums, int k)
> {
>     int n = nums.Length;
>     if (n == 0) return;
>     k %= n;                              // rotating by n changes nothing
>
>     Array.Reverse(nums);                 // [1,2,3,4,5] → [5,4,3,2,1]
>     Array.Reverse(nums, 0, k);           // first k     → [4,5,3,2,1]
>     Array.Reverse(nums, k, n - k);       // the rest    → [4,5,1,2,3]
> }
> // k = 2: [1, 2, 3, 4, 5] → [4, 5, 1, 2, 3]
> ```
>
> **Say:** `k %= n` handles k bigger than the array. Both are O(n); the in-place one uses O(1) extra memory.

> [!question]- 17. Merge two sorted arrays into one sorted array
> **Approach:** one pointer per array. Take the smaller front element each time, then copy whatever is left.
>
> ```csharp
> static int[] MergeSorted(int[] a, int[] b)
> {
>     var result = new int[a.Length + b.Length];
>     int i = 0, j = 0, k = 0;
>
>     while (i < a.Length && j < b.Length)
>         result[k++] = a[i] <= b[j] ? a[i++] : b[j++];
>
>     while (i < a.Length) result[k++] = a[i++];   // leftovers from a
>     while (j < b.Length) result[k++] = b[j++];   // leftovers from b
>
>     return result;
> }
> // MergeSorted(new[] { 1, 4, 7 }, new[] { 2, 3, 8, 9 }) → [1, 2, 3, 4, 7, 8, 9]
> ```
>
> **Say:** O(n + m), which beats concatenating and sorting. This is the merge step of merge sort.

> [!question]- 18. FizzBuzz from 1 to 100
> ```csharp
> for (int i = 1; i <= 100; i++)
> {
>     if (i % 15 == 0)      Console.WriteLine("FizzBuzz");
>     else if (i % 3 == 0)  Console.WriteLine("Fizz");
>     else if (i % 5 == 0)  Console.WriteLine("Buzz");
>     else                  Console.WriteLine(i);
> }
> ```
>
> **Say:** check 15 (both) first. If you check 3 first, 15 prints "Fizz" and never reaches "FizzBuzz".

> [!question]- 19. Check whether a number is prime
> **Approach:** if n has a factor, one of them is at most √n, so only test up to √n. After handling 2, test only odd numbers.
>
> ```csharp
> static bool IsPrime(int n)
> {
>     if (n < 2) return false;
>     if (n % 2 == 0) return n == 2;
>
>     for (int i = 3; (long)i * i <= n; i += 2)
>         if (n % i == 0) return false;
>
>     return true;
> }
> // IsPrime(29) → true, IsPrime(21) → false, IsPrime(1) → false
> ```
>
> **Say:** O(√n). `i * i <= n` avoids calling `Math.Sqrt`, and the `long` cast stops `i * i` overflowing near `int.MaxValue`.

> [!question]- 20. Print the Fibonacci series up to n (with a loop and with recursion)
> ```csharp
> // Loop: O(n). Write this one first.
> static void PrintFibonacci(int count)
> {
>     long a = 0, b = 1;
>     for (int i = 0; i < count; i++)
>     {
>         Console.Write(a + " ");
>         (a, b) = (b, a + b);
>     }
> }
> // PrintFibonacci(8) → 0 1 1 2 3 5 8 13
>
> // Recursion: short, but O(2^n) because it recalculates the same values
> static long Fib(int n) => n < 2 ? n : Fib(n - 1) + Fib(n - 2);
> ```
>
> **Say:** ask whether "up to n" means n numbers or values up to n; for the second, loop `while (a <= n)`. If they want recursion to be fast, add memoization: store results in a `Dictionary<int, long>` and check it before recursing.

> [!question]- 21. Factorial using recursion
> ```csharp
> static long Factorial(int n)
> {
>     if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
>     if (n <= 1) return 1;            // base case
>     return n * Factorial(n - 1);     // recursive case
> }
> // Factorial(5) → 120
> ```
>
> **Say:** every recursion needs a base case, or it ends in a `StackOverflowException`. `long` overflows after 20!, so use `System.Numerics.BigInteger` beyond that. A loop does the same job without the call stack.

> [!question]- 22. Swap two numbers without a third variable
> ```csharp
> int a = 5, b = 10;
>
> // Arithmetic
> a = a + b;    // a = 15
> b = a - b;    // b = 5
> a = a - b;    // a = 10
> ```
>
> ```csharp
> int a = 5, b = 10;
>
> // Modern C#: tuple swap (what you'd write in real code)
> (a, b) = (b, a);
> ```
>
> **Say:** the arithmetic trick can overflow for very large values; XOR (`a ^= b; b ^= a; a ^= b;`) avoids that. In real code the tuple swap is clearest.

## LINQ

Every LINQ question uses this data:

```csharp
public record Employee(string Name, string Department, decimal Salary, int DepartmentId);
public record Dept(int Id, string Name);

var employees = new List<Employee>
{
    new("Ravi",  "IT",      65000, 1),
    new("Priya", "IT",      82000, 1),
    new("Kumar", "HR",      45000, 2),
    new("Divya", "Finance", 72000, 3),
    new("Arjun", "Finance", 50000, 3),
};
```

> [!question]- 23. ★ Employees earning over 50,000, sorted by name
> ```csharp
> var wellPaid = employees
>     .Where(e => e.Salary > 50000)
>     .OrderBy(e => e.Name)
>     .ToList();
> // Divya, Priya, Ravi   (Arjun earns exactly 50,000, so he's out)
>
> // Query syntax, same result
> var wellPaid2 = (from e in employees
>                  where e.Salary > 50000
>                  orderby e.Name
>                  select e).ToList();
> ```
>
> **Say:** filter before sorting so there's less to sort. Without `ToList()` the query is deferred and runs again every time it's enumerated (see [[LINQ]]).

> [!question]- 24. ★ Group by department and count the employees in each
> ```csharp
> var counts = employees
>     .GroupBy(e => e.Department)
>     .Select(g => new { Department = g.Key, Count = g.Count() });
>
> foreach (var row in counts)
>     Console.WriteLine($"{row.Department}: {row.Count}");
> // IT: 2
> // HR: 1
> // Finance: 2
> ```
>
> **Say:** `g.Key` is the value you grouped by, and `g` itself is the list of employees in that group. It's the same as SQL `GROUP BY Department` with `COUNT(*)`.

> [!question]- 25. Highest-paid employee in each department
> ```csharp
> var topPaid = employees
>     .GroupBy(e => e.Department)
>     .Select(g => g.OrderByDescending(e => e.Salary).First());
> // Priya (IT), Kumar (HR), Divya (Finance)
>
> // .NET 6 and later
> var topPaid2 = employees
>     .GroupBy(e => e.Department)
>     .Select(g => g.MaxBy(e => e.Salary));
> ```
>
> **Say:** `MaxBy` returns the whole employee, while `Max(e => e.Salary)` returns only the number. If two people tie, both versions return just one, so ask whether ties matter.

> [!question]- 26. Top 3 distinct salaries
> ```csharp
> var top3 = employees
>     .Select(e => e.Salary)
>     .Distinct()
>     .OrderByDescending(s => s)
>     .Take(3)
>     .ToList();
> // 82000, 72000, 65000
> ```
>
> **Say:** `Distinct()` comes before `Take(3)` so two people on the same salary don't take two of the three places. It's the LINQ version of SQL question 41.

> [!question]- 27. Average salary per department, only for departments averaging above a set amount
> ```csharp
> var higherPaying = employees
>     .GroupBy(e => e.Department)
>     .Select(g => new { Department = g.Key, Average = g.Average(e => e.Salary) })
>     .Where(x => x.Average > 60000)
>     .ToList();
> // IT: 73500, Finance: 61000   (HR's 45000 is filtered out)
> ```
>
> **Say:** a `Where` after the `GroupBy` works like SQL `HAVING`; a `Where` before it works like SQL `WHERE`.

> [!question]- 28. Join employees with a departments list to show Name and DepartmentName
> ```csharp
> var departments = new List<Dept> { new(1, "IT"), new(2, "HR"), new(3, "Finance") };
>
> // Method syntax
> var result = employees.Join(
>     departments,
>     e => e.DepartmentId,     // key from the left list
>     d => d.Id,               // key from the right list
>     (e, d) => new { e.Name, DepartmentName = d.Name });
>
> // Query syntax, usually easier to read for joins
> var result2 =
>     from e in employees
>     join d in departments on e.DepartmentId equals d.Id
>     select new { e.Name, DepartmentName = d.Name };
> ```
>
> **Say:** query syntax uses the `equals` keyword, not `==`. `Join` is an inner join: an employee with no matching department disappears. For a left join, use `join ... into` with `DefaultIfEmpty()`.

## OOP and C#

> [!question]- 29. ★ Abstract class `Shape` with `Area()`, implemented by `Circle` and `Rectangle`; print the areas of a mixed list
> ```csharp
> public abstract class Shape
> {
>     public abstract double Area();
>     public override string ToString() => $"{GetType().Name}: {Area():F2}";
> }
>
> public class Circle : Shape
> {
>     public double Radius { get; }
>     public Circle(double radius) => Radius = radius;
>     public override double Area() => Math.PI * Radius * Radius;
> }
>
> public class Rectangle : Shape
> {
>     public double Width { get; }
>     public double Height { get; }
>     public Rectangle(double width, double height) => (Width, Height) = (width, height);
>     public override double Area() => Width * Height;
> }
>
> // Usage
> var shapes = new List<Shape> { new Circle(2), new Rectangle(3, 4) };
> foreach (var shape in shapes)
>     Console.WriteLine(shape);
> // Circle: 12.57
> // Rectangle: 12.00
> ```
>
> **Say:** this shows polymorphism: the loop calls `Area()` without knowing the type, and each class supplies its own version. Adding a `Triangle` needs no change to the loop, which is the open/closed principle ([[SOLID]]). Use an abstract class when the types share code (like `ToString` here), and an interface when they only share a contract.

> [!question]- 30. A `BankAccount` class with `Deposit` and `Withdraw`, including validation
> ```csharp
> public class BankAccount
> {
>     public string AccountNumber { get; }
>     public decimal Balance { get; private set; }     // only this class can change it
>
>     public BankAccount(string accountNumber, decimal openingBalance = 0)
>     {
>         if (openingBalance < 0)
>             throw new ArgumentOutOfRangeException(nameof(openingBalance), "Opening balance cannot be negative.");
>
>         AccountNumber = accountNumber;
>         Balance = openingBalance;
>     }
>
>     public void Deposit(decimal amount)
>     {
>         if (amount <= 0)
>             throw new ArgumentOutOfRangeException(nameof(amount), "Deposit must be positive.");
>         Balance += amount;
>     }
>
>     public void Withdraw(decimal amount)
>     {
>         if (amount <= 0)
>             throw new ArgumentOutOfRangeException(nameof(amount), "Withdrawal must be positive.");
>         if (amount > Balance)
>             throw new InvalidOperationException("Insufficient balance.");
>         Balance -= amount;
>     }
> }
> ```
>
> **Say:** `decimal` for money, never `double`, because `double` can't store 0.1 exactly. `private set` is encapsulation: nobody outside can set the balance directly. If two requests can withdraw at the same time, wrap the check and the subtraction in a `lock` (or let the database guard it).

> [!question]- 31. A custom `InsufficientBalanceException`, thrown from `Withdraw`
> ```csharp
> public class InsufficientBalanceException : Exception
> {
>     public decimal Balance { get; }
>     public decimal Requested { get; }
>
>     public InsufficientBalanceException(decimal balance, decimal requested)
>         : base($"Balance {balance} is less than the requested {requested}.")
>     {
>         Balance = balance;
>         Requested = requested;
>     }
> }
>
> // In BankAccount.Withdraw, replace the InvalidOperationException line:
> if (amount > Balance)
>     throw new InsufficientBalanceException(Balance, amount);
>
> // Caller
> try
> {
>     account.Withdraw(5000);
> }
> catch (InsufficientBalanceException ex)
> {
>     Console.WriteLine($"{ex.Message} Short by {ex.Requested - ex.Balance}.");
> }
> ```
>
> **Say:** inherit from `Exception`, end the name with "Exception", and add properties so the caller gets details without parsing the message. Catch the most specific exception first. In a Web API, an exception-handling middleware can turn this into a 400 response.

> [!question]- 32. A thread-safe Singleton
> ```csharp
> public sealed class AppConfig
> {
>     private static readonly Lazy<AppConfig> _instance = new(() => new AppConfig());
>
>     public static AppConfig Instance => _instance.Value;
>
>     private AppConfig() { }          // nobody else can call new
> }
> // Usage: AppConfig.Instance
> ```
>
> Older double-checked locking version, if they ask for it:
>
> ```csharp
> public sealed class AppConfigLocked
> {
>     private static AppConfigLocked? _instance;
>     private static readonly object _lock = new();
>
>     public static AppConfigLocked Instance
>     {
>         get
>         {
>             if (_instance == null)
>             {
>                 lock (_lock)
>                 {
>                     _instance ??= new AppConfigLocked();
>                 }
>             }
>             return _instance;
>         }
>     }
>
>     private AppConfigLocked() { }
> }
> ```
>
> **Say:** `Lazy<T>` is thread-safe by default and creates the object only on first use. `sealed` and the private constructor stop anyone making a second instance. In ASP.NET Core, prefer `builder.Services.AddSingleton<T>()` over a hand-written singleton, because it's testable and replaceable ([[Design Patterns]]).

> [!question]- 33. An extension method, like `"some text".WordCount()`
> ```csharp
> public static class StringExtensions
> {
>     public static int WordCount(this string text)
>     {
>         if (string.IsNullOrWhiteSpace(text)) return 0;
>         return text.Split(' ', StringSplitOptions.RemoveEmptyEntries).Length;
>     }
> }
> // "Hello   from  Chennai".WordCount() → 3
> ```
>
> **Say:** the rules are a static class, a static method, and `this` before the first parameter. It adds a method to a type you can't edit. LINQ itself is built from extension methods on `IEnumerable<T>`.

> [!question]- 34. An interface with two implementations, and how DI chooses between them
> ```csharp
> public interface INotifier
> {
>     Task SendAsync(string userId, string message);
> }
>
> public class EmailNotifier : INotifier
> {
>     public Task SendAsync(string userId, string message)
>     {
>         Console.WriteLine($"Email to {userId}: {message}");
>         return Task.CompletedTask;
>     }
> }
>
> public class SmsNotifier : INotifier
> {
>     public Task SendAsync(string userId, string message)
>     {
>         Console.WriteLine($"SMS to {userId}: {message}");
>         return Task.CompletedTask;
>     }
> }
>
> // Consumer: never mentions EmailNotifier or SmsNotifier
> public class PaymentService(INotifier notifier)
> {
>     public Task CompleteAsync(string userId) =>
>         notifier.SendAsync(userId, "Payment received");
> }
>
> // Program.cs: this one line decides what every INotifier is
> builder.Services.AddScoped<INotifier, EmailNotifier>();
> builder.Services.AddScoped<PaymentService>();
> ```
>
> **Say:** switching to SMS is a one-line change in `Program.cs`. If both are registered, a constructor asking for `INotifier` gets the **last** one; ask for `IEnumerable<INotifier>` to get all of them. .NET 8 added keyed services: `AddKeyedScoped<INotifier, SmsNotifier>("sms")` and `[FromKeyedServices("sms")] INotifier sms` ([[Dependency Injection]]).

## ASP.NET Core Web API

> [!question]- 35. ★ `ProductsController` with GET all, GET by id, POST, PUT and DELETE on an in-memory list
> ```csharp
> public class Product
> {
>     public int Id { get; set; }
>
>     [Required, StringLength(100)]
>     public string Name { get; set; } = "";
>
>     [Range(0.01, 1_000_000)]
>     public decimal Price { get; set; }
> }
>
> [ApiController]
> [Route("api/[controller]")]
> public class ProductsController : ControllerBase
> {
>     private static readonly List<Product> _products = new()
>     {
>         new Product { Id = 1, Name = "Phone", Price = 15000 },
>         new Product { Id = 2, Name = "Case",  Price = 500 }
>     };
>
>     [HttpGet]                                       // GET api/products
>     public ActionResult<IEnumerable<Product>> GetAll() => Ok(_products);
>
>     [HttpGet("{id:int}")]                           // GET api/products/1
>     public ActionResult<Product> GetById(int id)
>     {
>         var product = _products.FirstOrDefault(p => p.Id == id);
>         return product is null ? NotFound() : Ok(product);
>     }
>
>     [HttpPost]                                      // POST api/products
>     public ActionResult<Product> Create(Product product)
>     {
>         product.Id = _products.Count == 0 ? 1 : _products.Max(p => p.Id) + 1;
>         _products.Add(product);
>         return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
>     }
>
>     [HttpPut("{id:int}")]                           // PUT api/products/1
>     public IActionResult Update(int id, Product product)
>     {
>         var existing = _products.FirstOrDefault(p => p.Id == id);
>         if (existing is null) return NotFound();
>
>         existing.Name = product.Name;
>         existing.Price = product.Price;
>         return NoContent();
>     }
>
>     [HttpDelete("{id:int}")]                        // DELETE api/products/1
>     public IActionResult Delete(int id)
>     {
>         var existing = _products.FirstOrDefault(p => p.Id == id);
>         if (existing is null) return NotFound();
>
>         _products.Remove(existing);
>         return NoContent();
>     }
> }
> ```
>
> **Say:** `[ApiController]` gives automatic 400 responses for invalid models and binds complex types from the body. `{id:int}` is a route constraint. The `static` list is only for the exercise: it isn't thread-safe, and real code would inject a repository or `DbContext`, with async actions (question 40).

> [!question]- 36. Return the right status codes: 200, 201 with `CreatedAtAction`, 400, 404
> | Code | Helper | When |
> |---|---|---|
> | 200 OK | `Ok(data)` | GET succeeded, or an update that returns data |
> | 201 Created | `CreatedAtAction(nameof(GetById), new { id }, item)` | POST created something; adds a `Location` header pointing to the new item |
> | 204 No Content | `NoContent()` | PUT or DELETE succeeded with nothing to return |
> | 400 Bad Request | `BadRequest(...)` | Invalid input (automatic with `[ApiController]`) |
> | 401 / 403 | `Unauthorized()` / `Forbid()` | Not logged in / logged in but not allowed |
> | 404 Not Found | `NotFound()` | The id doesn't exist |
> | 409 Conflict | `Conflict(...)` | Duplicate, or a version clash |
> | 500 | (unhandled exception) | Let exception middleware handle it; don't return it by hand |
>
> ```csharp
> [HttpPost]
> public ActionResult<Product> Create(Product product)
> {
>     if (_products.Any(p => p.Name == product.Name))
>         return Conflict($"A product named {product.Name} already exists.");     // 409
>
>     product.Id = _products.Max(p => p.Id) + 1;
>     _products.Add(product);
>     return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);  // 201
> }
> ```
>
> **Say:** `ActionResult<Product>` lets one method return either a `Product` (200) or a status like `NotFound()`, and Swagger can still show the response type.

> [!question]- 37. Model validation with `[Required]` and `[Range]`
> ```csharp
> public class CreateProductRequest
> {
>     [Required(ErrorMessage = "Name is required")]
>     [StringLength(100, MinimumLength = 2)]
>     public string Name { get; set; } = "";
>
>     [Range(1, 1_000_000, ErrorMessage = "Price must be between 1 and 1,000,000")]
>     public decimal Price { get; set; }
>
>     [EmailAddress]
>     public string? SupplierEmail { get; set; }
> }
>
> [HttpPost]
> public IActionResult Create(CreateProductRequest request)
> {
>     // With [ApiController] an invalid request never reaches this line:
>     // the framework returns 400 with the errors automatically.
>     return Ok();
> }
> ```
>
> What the client gets back for an empty name:
>
> ```json
> {
>   "title": "One or more validation errors occurred.",
>   "status": 400,
>   "errors": {
>     "Name": [
>       "Name is required",
>       "The field Name must be a string with a minimum length of 2 and a maximum length of 100."
>     ]
>   }
> }
> ```
>
> **Say:** an empty name breaks both `[Required]` and `[StringLength]`, so both messages come back. Without `[ApiController]` you check by hand: `if (!ModelState.IsValid) return BadRequest(ModelState);`. `[Required]` on a `decimal` does nothing useful, because a value type is never null (it's 0), so use `[Range]`. For complex rules, FluentValidation is the common choice.

> [!question]- 38. Custom middleware that logs each request's path and how long it took
> ```csharp
> public class RequestTimingMiddleware
> {
>     private readonly RequestDelegate _next;
>     private readonly ILogger<RequestTimingMiddleware> _logger;
>
>     public RequestTimingMiddleware(RequestDelegate next, ILogger<RequestTimingMiddleware> logger)
>     {
>         _next = next;
>         _logger = logger;
>     }
>
>     public async Task InvokeAsync(HttpContext context)
>     {
>         var stopwatch = Stopwatch.StartNew();
>         try
>         {
>             await _next(context);                 // run the rest of the pipeline
>         }
>         finally
>         {
>             stopwatch.Stop();
>             _logger.LogInformation("{Method} {Path} returned {StatusCode} in {Elapsed} ms",
>                 context.Request.Method,
>                 context.Request.Path,
>                 context.Response.StatusCode,
>                 stopwatch.ElapsedMilliseconds);
>         }
>     }
> }
>
> // Program.cs: register early so it times everything after it
> app.UseMiddleware<RequestTimingMiddleware>();
> ```
>
> Quick inline version:
>
> ```csharp
> app.Use(async (context, next) =>
> {
>     var sw = Stopwatch.StartNew();
>     await next();
>     Console.WriteLine($"{context.Request.Path} took {sw.ElapsedMilliseconds} ms");
> });
> ```
>
> **Say:** middleware order matters, because each one wraps everything registered after it. `finally` logs even when an exception is thrown. Middleware is created once, so inject **scoped** services (like a `DbContext`) as parameters of `InvokeAsync`, not the constructor ([[Middleware Filters Cross-cutting]]).

> [!question]- 39. `AddScoped` vs `AddTransient` vs `AddSingleton`, shown in code
> ```csharp
> public class OperationId { public Guid Value { get; } = Guid.NewGuid(); }
> public class TransientOp : OperationId { }
> public class ScopedOp : OperationId { }
> public class SingletonOp : OperationId { }
>
> // Program.cs
> builder.Services.AddTransient<TransientOp>();
> builder.Services.AddScoped<ScopedOp>();
> builder.Services.AddSingleton<SingletonOp>();
>
> [ApiController]
> [Route("api/lifetimes")]
> public class LifetimesController(
>     TransientOp t1, TransientOp t2,
>     ScopedOp s1, ScopedOp s2,
>     SingletonOp g1, SingletonOp g2) : ControllerBase
> {
>     [HttpGet]
>     public IActionResult Get() => Ok(new
>     {
>         TransientSame = t1.Value == t2.Value,   // false: a new object for every injection
>         ScopedSame    = s1.Value == s2.Value,   // true: one object per HTTP request
>         SingletonSame = g1.Value == g2.Value,   // true: one object for the whole app
>         Scoped        = s1.Value,               // different on the next request
>         Singleton     = g1.Value                // the same until the app restarts
>     });
> }
> ```
>
> | Lifetime | Typical use |
> |---|---|
> | Transient | Light, stateless helpers |
> | Scoped | `DbContext`, unit of work, anything per request |
> | Singleton | Config, caches, `HttpClient` handlers, `MongoClient` |
>
> **Say:** the trap is a **captive dependency**: a singleton holding a scoped service (like a `DbContext`) keeps it alive forever. In Development, ASP.NET Core checks for this and throws at startup ([[Dependency Injection]]).

> [!question]- 40. Convert a synchronous EF Core method to `async`/`await`
> ```csharp
> // Before: the thread is blocked while the database works
> public Order? GetOrder(int id)
> {
>     return _db.Orders.FirstOrDefault(o => o.Id == id);
> }
>
> // After: the thread goes back to the pool while it waits
> public async Task<Order?> GetOrderAsync(int id, CancellationToken ct)
> {
>     return await _db.Orders.FirstOrDefaultAsync(o => o.Id == id, ct);
> }
>
> // Controller: async all the way up
> [HttpGet("{id:int}")]
> public async Task<IActionResult> Get(int id, CancellationToken ct)
> {
>     var order = await _orderService.GetOrderAsync(id, ct);
>     return order is null ? NotFound() : Ok(order);
> }
> ```
>
> **Say:** return `Task<T>`, add the `Async` suffix, await every call up the chain, and pass the `CancellationToken` down. Never use `.Result` or `.Wait()`, because they block and can deadlock. One `DbContext` can't run two queries at the same time, so don't `Task.WhenAll` queries on the same context ([[Async TPL PLINQ]], [[ORM and EF Core]]).

## SQL

Tables used: `Employees(Id, Name, Salary, DepartmentId, ManagerId)`, `Departments(Id, Name)`, `Users(Id, Email)`.

> [!question]- 41. ★ Second-highest and Nth-highest salary
> ```sql
> -- Second highest: simple, works everywhere
> SELECT MAX(Salary) AS SecondHighest
> FROM Employees
> WHERE Salary < (SELECT MAX(Salary) FROM Employees);
>
> -- Nth highest (here N = 3), handles ties
> SELECT DISTINCT Salary
> FROM (
>     SELECT Salary,
>            DENSE_RANK() OVER (ORDER BY Salary DESC) AS Rnk
>     FROM Employees
> ) ranked
> WHERE Rnk = 3;
>
> -- Also works on SQL Server 2012 and later
> SELECT DISTINCT Salary
> FROM Employees
> ORDER BY Salary DESC
> OFFSET 2 ROWS FETCH NEXT 1 ROWS ONLY;
> ```
>
> **Say:** for salaries 100, 100, 90: `ROW_NUMBER` gives 1, 2, 3; `RANK` gives 1, 1, 3; `DENSE_RANK` gives 1, 1, 2. "Second highest salary" means 90, so use `DENSE_RANK`.

> [!question]- 42. Employees earning more than their department's average
> ```sql
> -- Correlated subquery
> SELECT e.Name, e.Salary, e.DepartmentId
> FROM Employees e
> WHERE e.Salary > (
>     SELECT AVG(e2.Salary)
>     FROM Employees e2
>     WHERE e2.DepartmentId = e.DepartmentId
> );
>
> -- Window function: reads the table once
> SELECT Name, Salary, DepartmentId
> FROM (
>     SELECT Name, Salary, DepartmentId,
>            AVG(Salary) OVER (PARTITION BY DepartmentId) AS DeptAvg
>     FROM Employees
> ) x
> WHERE Salary > DeptAvg;
> ```
>
> **Say:** the inner query refers to the outer row (`e.DepartmentId`), which is what makes it correlated. On SQL Server, if `Salary` is an `INT` column, `AVG` returns an integer and drops the decimals; use `AVG(CAST(Salary AS DECIMAL(12,2)))` if that matters.

> [!question]- 43. Employee count per department, only for departments with more than 5
> ```sql
> SELECT d.Id, d.Name, COUNT(e.Id) AS EmployeeCount
> FROM Departments d
> JOIN Employees e ON e.DepartmentId = d.Id
> GROUP BY d.Id, d.Name
> HAVING COUNT(e.Id) > 5;
> ```
>
> **Say:** `WHERE` filters rows before grouping; `HAVING` filters groups after. I group by `Id` too, because two departments could share a name.

> [!question]- 44. Find duplicate emails in a Users table
> ```sql
> SELECT Email, COUNT(*) AS Times
> FROM Users
> GROUP BY Email
> HAVING COUNT(*) > 1;
> ```
>
> **Say:** to see the full rows, join back: `SELECT u.* FROM Users u JOIN (the query above) d ON u.Email = d.Email`.

> [!question]- 45. Delete duplicate rows, keeping one of each
> ```sql
> -- SQL Server: number the rows inside each Email group, delete all but the first
> WITH Ranked AS (
>     SELECT Id,
>            ROW_NUMBER() OVER (PARTITION BY Email ORDER BY Id) AS RowNum
>     FROM Users
> )
> DELETE FROM Ranked
> WHERE RowNum > 1;
>
> -- Alternative: keep the lowest Id per Email
> DELETE FROM Users
> WHERE Id NOT IN (SELECT MIN(Id) FROM Users GROUP BY Email);
> ```
>
> **Say:** run it as a `SELECT` first to see what would go, and wrap it in a transaction. Then add a unique index on `Email` so duplicates can't come back.

> [!question]- 46. Departments that have no employees (LEFT JOIN)
> ```sql
> SELECT d.Id, d.Name
> FROM Departments d
> LEFT JOIN Employees e ON e.DepartmentId = d.Id
> WHERE e.Id IS NULL;
>
> -- Same result with NOT EXISTS
> SELECT d.Id, d.Name
> FROM Departments d
> WHERE NOT EXISTS (SELECT 1 FROM Employees e WHERE e.DepartmentId = d.Id);
> ```
>
> **Say:** a `LEFT JOIN` keeps every department and fills the employee columns with `NULL` when there's no match, so `IS NULL` finds the empty ones. Avoid `NOT IN` here: if the subquery returns even one `NULL`, `NOT IN` returns no rows.

> [!question]- 47. Each employee with their manager's name (self-join)
> ```sql
> SELECT e.Name AS Employee,
>        COALESCE(m.Name, 'No manager') AS Manager
> FROM Employees e
> LEFT JOIN Employees m ON e.ManagerId = m.Id;
> ```
>
> **Say:** a self-join is the same table joined twice with two aliases. `LEFT JOIN` keeps the top boss, whose `ManagerId` is `NULL`; an inner join would drop them.

## MongoDB

The C# answers use the official `MongoDB.Driver` NuGet package.

> [!question]- 48. Find documents where age > 25 and city is "Chennai" (shell and C# driver)
> ```js
> // Mongo shell
> db.users.find({ age: { $gt: 25 }, city: "Chennai" })
> ```
>
> ```csharp
> public class User
> {
>     [BsonId]
>     [BsonRepresentation(BsonType.ObjectId)]
>     public string Id { get; set; } = "";
>     public string Name { get; set; } = "";
>     public int Age { get; set; }
>     public string City { get; set; } = "";
> }
>
> // Store C# "Age" as "age" so it matches the shell query
> ConventionRegistry.Register("camelCase",
>     new ConventionPack { new CamelCaseElementNameConvention() }, _ => true);
>
> var client = new MongoClient(connectionString);      // register as a singleton in DI
> var users = client.GetDatabase("ShopDb").GetCollection<User>("users");
>
> // Lambda filter
> var result = await users.Find(u => u.Age > 25 && u.City == "Chennai").ToListAsync();
>
> // Builder filter, same query
> var filter = Builders<User>.Filter.Gt(u => u.Age, 25)
>            & Builders<User>.Filter.Eq(u => u.City, "Chennai");
> var result2 = await users.Find(filter).ToListAsync();
> ```
>
> **Say:** MongoDB stores JSON-like documents, like Cosmos DB. Operators start with `$`: `$gt`, `$lt`, `$in`, `$and`. By default the driver stores the property name exactly ("Age"), so either use the camelCase convention or `[BsonElement("age")]`.

> [!question]- 49. Update one field, and increment a counter
> ```js
> // Mongo shell
> db.users.updateOne({ _id: ObjectId("...") }, { $set: { city: "Coimbatore" } })
> db.products.updateOne({ sku: "PH-01" }, { $inc: { stock: -1 } })
> ```
>
> ```csharp
> // Set one field
> await users.UpdateOneAsync(
>     u => u.Id == userId,
>     Builders<User>.Update.Set(u => u.City, "Coimbatore"));
>
> // Increment (here: decrease stock by 1), using a Product class with Sku and Stock
> await products.UpdateOneAsync(
>     p => p.Sku == "PH-01",
>     Builders<Product>.Update.Inc(p => p.Stock, -1));
> ```
>
> **Say:** `$set` changes only the named field; replacing the whole document would overwrite fields changed by someone else. `$inc` is atomic on the server, so two requests can't both read 10 and both write 9. That's the same reason a wallet balance shouldn't be read, changed in C#, and written back.

> [!question]- 50. Aggregation: total order amount grouped by customer
> ```js
> // Mongo shell
> db.orders.aggregate([
>   { $match: { status: "Paid" } },
>   { $group: { _id: "$customerId", total: { $sum: "$amount" }, orders: { $sum: 1 } } },
>   { $sort: { total: -1 } }
> ])
> ```
>
> ```csharp
> var totals = await orders.Aggregate()
>     .Match(o => o.Status == "Paid")
>     .Group(o => o.CustomerId, g => new
>     {
>         CustomerId = g.Key,
>         Total = g.Sum(o => o.Amount),
>         Orders = g.Count()
>     })
>     .SortByDescending(x => x.Total)
>     .ToListAsync();
> ```
>
> **Say:** a pipeline is a list of stages, each feeding the next, like SQL `WHERE` → `GROUP BY` → `ORDER BY`. Put `$match` first so later stages handle fewer documents and an index can be used.

## Spot the bug

> [!question]- 51. ★ Removing items from a `List` inside a `foreach`
> ```csharp
> var numbers = new List<int> { 1, 2, 3, 4, 5, 6 };
> foreach (var n in numbers)
> {
>     if (n % 2 == 0)
>         numbers.Remove(n);      // InvalidOperationException: Collection was modified
> }
> ```
>
> **Bug:** a `foreach` over a `List` throws as soon as the list changes underneath it.
>
> ```csharp
> // Best: one call
> numbers.RemoveAll(n => n % 2 == 0);
>
> // Or loop backwards with an index
> for (int i = numbers.Count - 1; i >= 0; i--)
>     if (numbers[i] % 2 == 0)
>         numbers.RemoveAt(i);
>
> // Or loop over a copy
> foreach (var n in numbers.ToList())
>     if (n % 2 == 0)
>         numbers.Remove(n);
> ```
>
> **Say:** go backwards because a forward index loop skips the element right after each one you remove.

> [!question]- 52. A `NullReferenceException` on `order.Customer.Address.City`
> ```csharp
> string city = order.Customer.Address.City;   // throws if Customer or Address is null
> ```
>
> **Fix:**
>
> ```csharp
> string city = order?.Customer?.Address?.City ?? "Unknown";
> ```
>
> **Say:** `?.` stops and returns `null` at the first null, and `??` supplies a fallback. Then find out **why** it was null: with EF Core the usual cause is a navigation property that wasn't loaded because `.Include(o => o.Customer).ThenInclude(c => c.Address)` was missing. Nullable reference types (`<Nullable>enable</Nullable>`) catch many of these at compile time.

> [!question]- 53. `async void` and a missing `await`
> ```csharp
> public async void SaveOrder(Order order)         // bug 1: async void
> {
>     _db.Orders.Add(order);
>     _db.SaveChangesAsync();                       // bug 2: not awaited
> }
> ```
>
> **Bugs:** the caller can't await an `async void`, and its exceptions can't be caught by the caller (they can crash the process). The missing `await` means the method returns before the save finishes, so the request can end, the `DbContext` gets disposed mid-save, and any error is lost.
>
> ```csharp
> public async Task SaveOrderAsync(Order order, CancellationToken ct)
> {
>     _db.Orders.Add(order);
>     await _db.SaveChangesAsync(ct);
> }
> ```
>
> **Say:** `async void` is only for event handlers. Everything else returns `Task` or `Task<T>`, and every async call is awaited.

> [!question]- 54. `for (int i = 0; i <= arr.Length; i++)`
> ```csharp
> int[] arr = { 10, 20, 30 };
> for (int i = 0; i <= arr.Length; i++)       // i reaches 3, and arr[3] doesn't exist
>     Console.WriteLine(arr[i]);              // IndexOutOfRangeException
> ```
>
> **Fix:** use `i < arr.Length`, or a `foreach` when you don't need the index.
>
> **Say:** indexes run from 0 to `Length - 1`. For a `List`, the same bug throws `ArgumentOutOfRangeException` instead.

> [!question]- 55. Building a large string with `+=` inside a loop
> ```csharp
> string result = "";
> for (int i = 0; i < 10000; i++)
>     result += i + ",";          // a new string is created on every pass
> ```
>
> **Bug:** strings are immutable, so each `+=` copies everything built so far into a new string. That's O(n²) copying and lots of garbage for the GC.
>
> ```csharp
> var sb = new StringBuilder();
> for (int i = 0; i < 10000; i++)
>     sb.Append(i).Append(',');
> string result = sb.ToString();
>
> // Or, without the trailing comma
> string joined = string.Join(",", Enumerable.Range(0, 10000));
> ```
>
> **Say:** for two or three concatenations `+` or string interpolation is fine. Use `StringBuilder` when you build a string in a loop.

## Your experience

> [!tip] Your experience
> - **Questions 23–28 and 40:** you've written and rewritten LINQ through EF Core against Cosmos DB, and the deferred-execution and in-memory traps in [[LINQ]] are the ones to mention.
> - **Questions 30, 31 and 49:** deposit and withdrawal rules in the NetWallet wallet system at TNW are the real-world version of `BankAccount`, `InsufficientBalanceException` and atomic balance updates.
> - **Questions 48–50:** your document-database experience is Cosmos DB. Say that honestly, then show you know the MongoDB equivalents. Don't claim production MongoDB.

> [!warning] Common traps
> - Starting to type before confirming the input and output.
> - Forgetting empty input, `null`, or a single element.
> - Using `double` for money.
> - `.Result` / `.Wait()` on async code.
> - Going silent while thinking: keep talking.

Related: [[LINQ]] · [[Dependency Injection]] · [[Middleware Filters Cross-cutting]] · [[Async TPL PLINQ]] · [[ORM and EF Core]] · [[Design Patterns]] · [[SOLID]] · [[JavaScript and Coding Refresher]]
