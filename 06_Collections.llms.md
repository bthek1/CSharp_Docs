# Collections

Arrays, `List<T>`, dictionaries, sets, queues and stacks, plus collection expressions, ranges and immutable collections.

Author

Benedict Thekkel

## 1. The Collection Landscape

C# splits collections by what they promise. Python gives you `list`, `dict`, `set` and `collections.deque`, all dynamically typed. C# gives you typed generic classes in `System.Collections.Generic`, and the element type is fixed at compile time.

| Python | C# | Notes |
|----|----|----|
| `list` | `List<T>` | Growable array, O(1) index |
| fixed-size `array` / numpy | `T[]` | Fixed length, fastest access |
| `dict` | `Dictionary<TKey, TValue>` | Hash map |
| `set` | `HashSet<T>` | Hash set |
| `collections.deque` | `Queue<T>`, `Stack<T>`, `LinkedList<T>` | FIFO, LIFO, linked list |
| `tuple` / `frozenset` | `ImmutableArray<T>`, `FrozenSet<T>` | Never change after creation |
| `sorted(dict)` | `SortedDictionary<TKey, TValue>` | Ordered by key |

The old non-generic types (`ArrayList`, `Hashtable`) still exist. They store `object`, so they box value types and lose type safety. Do not use them in new code.

``` csharp
using System.Collections.Generic;

List<string> names = ["Ada", "Grace"];
Dictionary<string, int> ages = new() { ["Ada"] = 36, ["Grace"] = 85 };
HashSet<int> seen = [1, 2, 3];

Console.WriteLine($"{names.Count} {ages.Count} {seen.Count}");
// Output: 2 2 3
```

------------------------------------------------------------------------

## 2. Arrays

An array `T[]` has a fixed length set at creation. It is a reference type, even when `T` is a value type. Elements start at their default value (`0`, `false`, `null`).

``` csharp
int[] scores = new int[3];           // [0, 0, 0]
int[] primes = { 2, 3, 5, 7 };       // array initializer
string[] days = ["Mon", "Tue"];      // C# 12 collection expression

scores[0] = 90;
Console.WriteLine(primes.Length);    // Output: 4
Console.WriteLine(scores[0]);        // Output: 90

Array.Sort(primes);
Console.WriteLine(Array.IndexOf(primes, 5)); // Output: 2
```

Out-of-range access throws `IndexOutOfRangeException`. There is no negative indexing with plain integers. Use the `^` index operator instead (section 7).

### Multi-dimensional arrays

A rectangular array `T[,]` is one block of memory with a fixed size in each dimension. Every row has the same length.

``` csharp
double[,] grid = new double[2, 3];
grid[1, 2] = 4.5;

int[,] matrix = { { 1, 2, 3 }, { 4, 5, 6 } };
Console.WriteLine(matrix.GetLength(0)); // Output: 2 (rows)
Console.WriteLine(matrix.GetLength(1)); // Output: 3 (columns)
Console.WriteLine(matrix[1, 0]);        // Output: 4
```

### Jagged arrays

A jagged array `T[][]` is an array of arrays. Each inner array can have its own length. This matches a Python list of lists more closely.

``` csharp
int[][] triangle = new int[3][];
triangle[0] = [1];
triangle[1] = [1, 1];
triangle[2] = [1, 2, 1];

foreach (int[] row in triangle)
    Console.WriteLine(string.Join(" ", row));
// Output:
// 1
// 1 1
// 1 2 1
```

| Form        | Syntax    | Shape                 | Access    |
|-------------|-----------|-----------------------|-----------|
| Single      | `int[]`   | 1D                    | `a[i]`    |
| Rectangular | `int[,]`  | Every row same length | `a[i, j]` |
| Jagged      | `int[][]` | Rows can differ       | `a[i][j]` |

------------------------------------------------------------------------

## 3. `List<T>`

`List<T>` is the default growable collection. It wraps an array and doubles its capacity when it fills up, so `Add` is amortised O(1).

``` csharp
var orders = new List<string> { "A100", "A101" };
orders.Add("A102");
orders.AddRange(["A103", "A104"]);
orders.Insert(0, "A099");
orders.Remove("A101");      // removes first match, returns bool
orders.RemoveAt(0);

Console.WriteLine(orders.Count);           // Output: 4
Console.WriteLine(orders.Contains("A103")); // Output: True
Console.WriteLine(orders.IndexOf("A104"));  // Output: 3

orders.Sort();
orders.RemoveAll(o => o.EndsWith('3'));
Console.WriteLine(string.Join(", ", orders)); // Output: A100, A102, A104
```

Use `Count` on collections and `Length` on arrays and strings. If you know the final size, pass it to the constructor (`new List<int>(10_000)`) to skip the regrowth copies.

> **WARNING:**
>
> Changing a `List<T>` inside a `foreach` over that same list throws `InvalidOperationException` (“Collection was modified”). Python lets this through and silently skips items. In C#, loop over a copy, use a `for` loop backwards, or call `RemoveAll` with a predicate.

For filtering, mapping and grouping, use LINQ (see [LINQ](linq.llms.md)). It plays the role of Python comprehensions.

------------------------------------------------------------------------

## 4. `Dictionary<TKey, TValue>`

`Dictionary<TKey, TValue>` is a hash map. Keys must be unique and must have a stable `GetHashCode` and `Equals`.

``` csharp
var stock = new Dictionary<string, int>
{
    ["apple"] = 10,
    ["pear"] = 4,
};

stock["kiwi"] = 7;          // add or overwrite
stock.Add("plum", 2);       // throws if the key already exists

Console.WriteLine(stock["apple"]); // Output: 10

if (stock.TryGetValue("mango", out int count))
    Console.WriteLine(count);
else
    Console.WriteLine("no mango"); // Output: no mango

int pears = stock.GetValueOrDefault("pear", 0);
stock.Remove("plum");

foreach (var (fruit, qty) in stock)
    Console.WriteLine($"{fruit}: {qty}");
```

Reading a missing key with the indexer throws `KeyNotFoundException`, just like Python’s `d[key]` raises `KeyError`. `TryGetValue` is the idiomatic check. It does one lookup instead of two (`ContainsKey` then the indexer).

| Python               | C#                                |
|----------------------|-----------------------------------|
| `d[k]`               | `d[k]` (throws if missing)        |
| `d.get(k, default)`  | `d.GetValueOrDefault(k, default)` |
| `k in d`             | `d.ContainsKey(k)`                |
| `d.setdefault(k, v)` | `d.TryAdd(k, v)` then `d[k]`      |
| `d.items()`          | `foreach (var (k, v) in d)`       |

Enumeration order of `Dictionary` is not guaranteed. In practice it often follows insertion order until you remove items, but do not rely on it. Use `SortedDictionary<TKey, TValue>` for key order. .NET 9 adds `OrderedDictionary<TKey, TValue>` for insertion order.

For string keys, pass a comparer to make lookups case-insensitive:

``` csharp
var headers = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase)
{
    ["Content-Type"] = "application/json",
};
Console.WriteLine(headers["content-type"]); // Output: application/json
```

------------------------------------------------------------------------

## 5. `HashSet<T>`

`HashSet<T>` stores unique items with O(1) membership tests. It has the usual set algebra, but the methods change the set in place.

``` csharp
var admins = new HashSet<string> { "ada", "grace" };
var online = new HashSet<string> { "grace", "linus" };

Console.WriteLine(admins.Add("ada"));      // Output: False (already present)
Console.WriteLine(admins.Contains("ada")); // Output: True

var both = new HashSet<string>(admins);
both.IntersectWith(online);
Console.WriteLine(string.Join(",", both)); // Output: grace
```

| Python                             | C# (mutates the set)       |
|------------------------------------|----------------------------|
| `a.update(b)`                      | `a.UnionWith(b)`           |
| `a.intersection_update(b)`         | `a.IntersectWith(b)`       |
| `a.difference_update(b)`           | `a.ExceptWith(b)`          |
| `a.symmetric_difference_update(b)` | `a.SymmetricExceptWith(b)` |
| `a <= b`                           | `a.IsSubsetOf(b)`          |

Copy the set first if you need to keep the original. LINQ’s `Union`, `Intersect` and `Except` return new sequences instead. `SortedSet<T>` keeps items in order.

------------------------------------------------------------------------

## 6. `Queue<T>`, `Stack<T>` and `PriorityQueue`

`Queue<T>` is first in, first out. `Stack<T>` is last in, first out. Both throw `InvalidOperationException` when you remove from an empty collection, so use the `Try` variants when empty is normal.

``` csharp
var jobs = new Queue<string>();
jobs.Enqueue("resize");
jobs.Enqueue("upload");
Console.WriteLine(jobs.Dequeue()); // Output: resize
Console.WriteLine(jobs.Peek());    // Output: upload

var undo = new Stack<string>();
undo.Push("type a");
undo.Push("type b");
Console.WriteLine(undo.Pop());     // Output: type b

while (jobs.TryDequeue(out var job))
    Console.WriteLine($"run {job}"); // Output: run upload
```

`PriorityQueue<TElement, TPriority>` (.NET 6+) is a min-heap, like Python’s `heapq`. The lowest priority value comes out first.

``` csharp
var tasks = new PriorityQueue<string, int>();
tasks.Enqueue("low", 5);
tasks.Enqueue("urgent", 1);
tasks.Enqueue("normal", 3);
Console.WriteLine(tasks.Dequeue()); // Output: urgent
```

For thread-safe versions (`ConcurrentQueue<T>`, `ConcurrentDictionary<TKey, TValue>`), look in `System.Collections.Concurrent`.

------------------------------------------------------------------------

## 7. Collection Expressions, Ranges and Indices

### Collection expressions (C# 12)

C# 12 added one literal syntax for most collection types: `[a, b, c]`. The target type decides what gets built. The spread element `..` inlines another collection, like Python’s `*`.

``` csharp
int[] small = [1, 2, 3];
List<int> more = [0, .. small, 4];
HashSet<string> tags = ["db", "api"];
Span<byte> buffer = [0x01, 0x02];
IEnumerable<int> view = [5, 6];
int[] empty = [];

Console.WriteLine(string.Join(",", more)); // Output: 0,1,2,3,4
```

Collection expressions need a target type. `var x = [1, 2];` does not compile because the compiler cannot pick a type. Dictionaries do not support this syntax yet, so keep using the indexer initializer.

### Indices and ranges (C# 8)

`^n` means “n from the end”, and `a..b` is a half-open range, like a Python slice. Ranges work on arrays, strings and spans. The `^` index also works on any type with `Count` or `Length` and an `int` indexer, so `list[^1]` works on `List<T>`.

``` csharp
int[] data = [10, 20, 30, 40, 50];

Console.WriteLine(data[^1]);                      // Output: 50
Console.WriteLine(string.Join(",", data[1..3]));  // Output: 20,30
Console.WriteLine(string.Join(",", data[..2]));   // Output: 10,20
Console.WriteLine(string.Join(",", data[^2..]));  // Output: 40,50

Index last = ^1;
Range middle = 1..^1;
Console.WriteLine(string.Join(",", data[middle])); // Output: 20,30,40
```

| Python   | C#                                 |
|----------|------------------------------------|
| `a[-1]`  | `a[^1]`                            |
| `a[1:3]` | `a[1..3]`                          |
| `a[:2]`  | `a[..2]`                           |
| `a[-2:]` | `a[^2..]`                          |
| `a[::2]` | no step syntax; use LINQ or a loop |

> **NOTE:**
>
> A range on an array allocates a new array. To slice without copying, take a `Span<T>` or `ArraySegment<T>` view: `data.AsSpan(1..3)`. See [Memory and Performance](memory_and_performance.llms.md).

------------------------------------------------------------------------

## 8. Read-only and Immutable Collections

C# separates three ideas that Python blurs.

| Kind | Example | Can the owner change it? | Can you change it? |
|----|----|----|----|
| Read-only interface | `IReadOnlyList<T>` | Yes | No (through this reference) |
| Read-only wrapper | `ReadOnlyCollection<T>` from `list.AsReadOnly()` | Yes, and you see the change | No |
| Immutable | `ImmutableList<T>`, `ImmutableArray<T>` | No | No; “changes” return a new copy |
| Frozen (.NET 8) | `FrozenDictionary<TKey, TValue>`, `FrozenSet<T>` | No | No; tuned for fast reads |

Expose read-only interfaces from public APIs so callers cannot mutate your internal state.

``` csharp
using System.Collections.Immutable;
using System.Collections.Frozen;

public class Cart
{
    private readonly List<string> _items = [];
    public IReadOnlyList<string> Items => _items;
    public void Add(string sku) => _items.Add(sku);
}

ImmutableList<int> v1 = [1, 2];
ImmutableList<int> v2 = v1.Add(3);
Console.WriteLine($"{v1.Count} {v2.Count}"); // Output: 2 3

FrozenSet<string> countries = new[] { "AU", "NZ" }.ToFrozenSet();
Console.WriteLine(countries.Contains("AU")); // Output: True
```

> **TIP:**
>
> A caller can still cast `IReadOnlyList<T>` back to `List<T>` and mutate it. If that matters, return `AsReadOnly()` or an immutable copy.

------------------------------------------------------------------------

## 9. Summary

| Need | Type | Key syntax |
|----|----|----|
| Fixed-size sequence | `T[]` | `new int[3]`, `[1, 2, 3]`, `a.Length` |
| Grid | `T[,]` / `T[][]` | `a[i, j]` / `a[i][j]` |
| Growable list | `List<T>` | `Add`, `Remove`, `Count`, `Sort` |
| Key to value | `Dictionary<TKey, TValue>` | `d[k] = v`, `TryGetValue`, `GetValueOrDefault` |
| Unique items | `HashSet<T>` | `Add`, `Contains`, `UnionWith` |
| FIFO / LIFO | `Queue<T>` / `Stack<T>` | `Enqueue`/`Dequeue`, `Push`/`Pop` |
| Min-heap | `PriorityQueue<TElement, TPriority>` | `Enqueue(item, priority)` |
| Literal (C# 12) | any target type | `[a, .. other, b]` |
| Index / slice | arrays, strings, spans | `a[^1]`, `a[1..3]` |
| Read-only view | `IReadOnlyList<T>` | `list.AsReadOnly()` |
| Immutable | `ImmutableList<T>`, `FrozenSet<T>` | `v1.Add(x)` returns a new list |

------------------------------------------------------------------------

Back to top
