# LINQ

Language Integrated Query: query and method syntax, the core operators, deferred execution, and IEnumerable vs IQueryable.

Author

Benedict Thekkel

## 1. What LINQ Is

LINQ (Language Integrated Query) is a set of extension methods over sequences, plus a query syntax that compiles to those methods. It arrived in C# 3 together with lambdas, extension methods, anonymous types and `var`. Those features were added largely to make LINQ possible.

Any type that implements `IEnumerable<T>` gets the operators by adding `using System.Linq;`. In .NET 6+ projects, implicit usings import it for you. Arrays, `List<T>`, `Dictionary<TKey, TValue>`, strings and your own iterator methods all qualify.

The examples in this notebook use this data:

``` csharp
public record Product(int Id, string Name, string Category, decimal Price, int Stock);
public record Order(int Id, int ProductId, string Customer, int Quantity);

var products = new List<Product>
{
    new(1, "Keyboard", "Peripherals", 89.00m, 12),
    new(2, "Mouse",    "Peripherals", 35.00m, 0),
    new(3, "Monitor",  "Displays",   329.00m, 4),
    new(4, "Webcam",   "Peripherals", 79.00m, 7),
    new(5, "Laptop",   "Computers", 1899.00m, 2),
};

var orders = new List<Order>
{
    new(100, 1, "alice", 2),
    new(101, 3, "bob",   1),
    new(102, 1, "bob",   1),
    new(103, 5, "alice", 1),
};
```

### Mapping from Python

| Python | LINQ |
|----|----|
| `[p.name for p in ps if p.price < 100]` | `ps.Where(p => p.Price < 100).Select(p => p.Name)` |
| `map(f, xs)` | `xs.Select(f)` |
| `filter(pred, xs)` | `xs.Where(pred)` |
| `sorted(xs, key=k)` | `xs.OrderBy(k)` |
| `itertools.groupby(sorted(xs, key=k), k)` | `xs.GroupBy(k)` (no pre-sort needed) |
| `itertools.chain.from_iterable(xss)` | `xss.SelectMany(x => x)` |
| `itertools.islice(xs, 5)` | `xs.Take(5)` |
| `itertools.takewhile(pred, xs)` | `xs.TakeWhile(pred)` |
| `functools.reduce(f, xs, init)` | `xs.Aggregate(init, f)` |
| `any(pred(x) for x in xs)` | `xs.Any(pred)` |
| `sum(x.qty for x in xs)` | `xs.Sum(x => x.Qty)` |
| `zip(a, b)` | `a.Zip(b)` |
| `itertools.batched(xs, 3)` (3.12) | `xs.Chunk(3)` (.NET 6) |
| `dict((k(x), x) for x in xs)` | `xs.ToDictionary(k)` |
| A generator expression | Any LINQ chain: lazy by default |

The last row is the key point. A LINQ chain behaves like a Python generator pipeline, not like a list comprehension. Section 6 covers this.

------------------------------------------------------------------------

## 2. Query Syntax vs Method Syntax

LINQ has two syntaxes. The compiler translates query syntax into method calls, so both produce the same code.

``` csharp
// Query syntax
var cheapQuery =
    from p in products
    where p.Price < 100m
    orderby p.Price
    select p.Name;

// Method syntax: what the compiler generates from the query above
var cheapMethod = products
    .Where(p => p.Price < 100m)
    .OrderBy(p => p.Price)
    .Select(p => p.Name);

Console.WriteLine(string.Join(", ", cheapMethod));
// Output: Mouse, Webcam, Keyboard
```

### Which to use

Method syntax is the common default in modern code. It covers every operator, while query syntax covers only a subset: `Count`, `First`, `Take`, `Distinct` and others have no keyword. Query syntax reads better in two cases:

- Joins, where `join ... on ... equals ...` is clearer than the four-argument `Join` call.
- Queries that need an intermediate variable, through `let`.

``` csharp
var withTax =
    from p in products
    let gross = p.Price * 1.1m
    where gross > 100m
    select new { p.Name, Gross = gross };

foreach (var x in withTax) Console.WriteLine($"{x.Name}: {x.Gross:0.00}");
// Output:
// Monitor: 361.90
// Laptop: 2088.90
```

`new { p.Name, Gross = gross }` creates an anonymous type. It is a compiler-generated, immutable class with value equality. It is handy inside a method. You cannot return it with a useful static type, so use a record when the result leaves the method.

------------------------------------------------------------------------

## 3. Filtering, Projection and Ordering

### `Where` and `Select`

`Where` filters. `Select` maps each element to a new value. Both have an overload that also passes the index.

``` csharp
var inStock = products.Where(p => p.Stock > 0);
var labels  = products.Select((p, i) => $"{i + 1}. {p.Name}");

Console.WriteLine(labels.First());   // Output: 1. Keyboard
```

### `SelectMany`: flatten

`SelectMany` maps each element to a sequence, then concatenates all the sequences into one. Use it for nested collections and for cross products.

``` csharp
var categoriesWithTags = new Dictionary<string, string[]>
{
    ["Peripherals"] = ["usb", "input"],      // C# 12 collection expressions
    ["Displays"]    = ["hdmi", "4k"],
};

var allTags = categoriesWithTags.SelectMany(kv => kv.Value);
Console.WriteLine(string.Join(",", allTags));   // Output: usb,input,hdmi,4k

// The overload with a result selector keeps the parent
var pairs = categoriesWithTags.SelectMany(
    kv => kv.Value,
    (kv, tag) => $"{kv.Key}:{tag}");
Console.WriteLine(pairs.First());               // Output: Peripherals:usb
```

In query syntax, two `from` clauses compile to `SelectMany`, exactly like a nested comprehension `[(a, b) for a in xs for b in ys]`.

### `OrderBy`, `ThenBy` and `Order`

`OrderBy` sorts by a key. Add more keys with `ThenBy`, not a second `OrderBy`. A second `OrderBy` re-sorts the whole sequence and discards the first order.

``` csharp
var sorted = products
    .OrderBy(p => p.Category)
    .ThenByDescending(p => p.Price)
    .Select(p => $"{p.Category}/{p.Name}");

Console.WriteLine(string.Join(" ", sorted));
// Output: Computers/Laptop Displays/Monitor Peripherals/Keyboard Peripherals/Webcam Peripherals/Mouse

var numbers = new[] { 5, 2, 9 }.Order();   // .NET 7: sort by the element itself
```

LINQ sorting is **stable**: equal keys keep their input order, like Python’s `sorted`.

------------------------------------------------------------------------

## 4. Grouping, Joining and Aggregating

### `GroupBy`

`GroupBy` returns a sequence of `IGrouping<TKey, TElement>`. Each grouping has a `Key` and is itself a sequence of elements.

Unlike `itertools.groupby`, it groups all matching keys together. You do not need to sort first.

``` csharp
var byCategory = products
    .GroupBy(p => p.Category)
    .Select(g => new
    {
        Category = g.Key,
        Count = g.Count(),
        Value = g.Sum(p => p.Price * p.Stock),
    });

foreach (var g in byCategory)
    Console.WriteLine($"{g.Category}: {g.Count} items, stock value {g.Value}");
// Output:
// Peripherals: 3 items, stock value 1621.00
// Displays: 1 items, stock value 1316.00
// Computers: 1 items, stock value 3798.00
```

Groups come out in the order their first element appeared. .NET 9 adds `CountBy` and `AggregateBy` for the common “count per key” case without building groups.

``` csharp
foreach (var (category, count) in products.CountBy(p => p.Category))   // .NET 9
    Console.WriteLine($"{category}={count}");
// Output:
// Peripherals=3
// Displays=1
// Computers=1
```

### `ToLookup`

`ToLookup` is the eager version of `GroupBy`. It builds a read-only multi-map at once. Indexing a missing key returns an empty sequence, not an exception.

``` csharp
var lookup = orders.ToLookup(o => o.Customer);
Console.WriteLine(lookup["alice"].Count());   // Output: 2
Console.WriteLine(lookup["carol"].Count());   // Output: 0
```

### `Join` and `GroupJoin`

`Join` is an inner join on equal keys. It builds a hash table from the inner sequence, so it runs in roughly O(n + m), not O(n \* m).

``` csharp
// Query syntax
var lines =
    from o in orders
    join p in products on o.ProductId equals p.Id
    select $"{o.Customer} bought {o.Quantity} x {p.Name}";

// Method syntax
var lines2 = orders.Join(
    products,
    o => o.ProductId,          // outer key
    p => p.Id,                 // inner key
    (o, p) => $"{o.Customer} bought {o.Quantity} x {p.Name}");

Console.WriteLine(lines.First());   // Output: alice bought 2 x Keyboard
```

For a left outer join, use `GroupJoin` with `DefaultIfEmpty`, or `LeftJoin` on .NET 10. `GroupJoin` pairs each outer element with the sequence of its matches.

``` csharp
var orderCounts = products.GroupJoin(
    orders,
    p => p.Id,
    o => o.ProductId,
    (p, matches) => new { p.Name, Orders = matches.Count() });

Console.WriteLine(string.Join(", ", orderCounts.Select(x => $"{x.Name}={x.Orders}")));
// Output: Keyboard=2, Mouse=0, Monitor=1, Webcam=0, Laptop=1
```

### Aggregates and `Aggregate`

Built-in aggregates: `Count`, `Sum`, `Min`, `Max`, `Average`, `MinBy`, `MaxBy` (.NET 6). For anything else, `Aggregate` is a fold, like `functools.reduce`.

``` csharp
Console.WriteLine(products.Sum(p => p.Stock));            // Output: 25
Console.WriteLine(products.MaxBy(p => p.Price)!.Name);    // Output: Laptop

string csv = products.Aggregate(
    seed: "",
    func: (acc, p) => acc.Length == 0 ? p.Name : $"{acc};{p.Name}");
Console.WriteLine(csv);   // Output: Keyboard;Mouse;Monitor;Webcam;Laptop
```

`Average`, `Min` and `Max` without a seed throw `InvalidOperationException` on an empty sequence of non-nullable values. `Sum` returns 0.

------------------------------------------------------------------------

## 5. Element Operators and Quantifiers

### `Any`, `All`, `Contains`

These short-circuit. `Any` stops at the first match. `All` stops at the first failure.

``` csharp
Console.WriteLine(products.Any(p => p.Stock == 0));     // Output: True
Console.WriteLine(products.All(p => p.Price > 10m));    // Output: True
Console.WriteLine(new int[0].All(x => x > 100));        // Output: True (vacuous, like Python's all([]))
```

Use `Any()` to test for emptiness, not `Count() > 0`. On a lazy sequence, `Count()` walks every element. On a database query, `Any()` becomes `EXISTS`, which stops early.

### `First` vs `Single` and their `OrDefault` forms

These four operators look similar but state different expectations. Pick the one that matches what you know about the data.

| Operator | 0 matches | 1 match | 2+ matches | Use when |
|----|----|----|----|----|
| `First` | Throws | Returns it | Returns the first | At least one must exist |
| `FirstOrDefault` | `default` | Returns it | Returns the first | Zero is valid, take any one |
| `Single` | Throws | Returns it | Throws | Exactly one must exist |
| `SingleOrDefault` | `default` | Returns it | Throws | Zero or one, never more |
| `Last` / `LastOrDefault` | Like `First` |  | Returns the last | Rare, often means a missing sort |
| `ElementAt(i)` | Throws if out of range |  |  | Index into a sequence |

``` csharp
var laptop = products.Single(p => p.Id == 5);           // primary key: exactly one
var firstCheap = products.First(p => p.Price < 50m);    // Mouse
var missing = products.FirstOrDefault(p => p.Id == 99); // null

// .NET 6: choose your own default
var fallback = products.FirstOrDefault(p => p.Id == 99, products[0]);

Console.WriteLine(missing is null);   // Output: True
```

`Single` checks for a second match, so it reads past the first one. That cost is the point: it turns a data integrity bug into a loud exception. In Django terms, `Single` is `Model.objects.get()` (raises on none or many), and `FirstOrDefault` is `.filter().first()`.

For a value type sequence, `FirstOrDefault` returns `0` or a zeroed struct on no match. That is ambiguous if `0` is a valid value. Project to a nullable type first, as in `.Select(x => (int?)x).FirstOrDefault()`, or use the overload with an explicit default.

------------------------------------------------------------------------

## 6. Deferred vs Immediate Execution

Most LINQ operators do not run when you call them. They return an object that describes the query. The work happens when something enumerates it: a `foreach`, or an operator that needs results.

This is the same model as Python generators. `Where` and `Select` are built with `yield return`, the C# equivalent of `yield`.

``` csharp
var nums = new List<int> { 1, 2, 3 };

var query = nums.Where(n =>
{
    Console.WriteLine($"checking {n}");
    return n > 1;
});

Console.WriteLine("query built");
nums.Add(4);                       // the query has not run yet, so it sees this

foreach (var n in query) Console.WriteLine($"got {n}");
// Output:
// query built
// checking 1
// checking 2
// got 2
// checking 3
// got 3
// checking 4
// got 4
```

The output interleaves. Each element flows through the whole pipeline before the next element starts. Nothing builds intermediate lists.

### Which operators run immediately

| Category | Operators | Execution |
|----|----|----|
| Streaming | `Where`, `Select`, `SelectMany`, `Take`, `Skip`, `Concat`, `Zip`, `Distinct` | Deferred, one element at a time |
| Buffering | `OrderBy`, `GroupBy`, `Reverse`, `Join` (inner side) | Deferred, but reads the whole source on first `MoveNext` |
| Scalar | `Count`, `Sum`, `Any`, `First`, `Single`, `Aggregate`, `Max` | Immediate |
| Materialising | `ToList`, `ToArray`, `ToDictionary`, `ToHashSet`, `ToLookup` | Immediate, returns a snapshot |

### Writing your own operator

An extension method with `yield return` is a lazy LINQ operator. Python developers will recognise it as a generator function.

``` csharp
public static class SequenceExtensions
{
    public static IEnumerable<T> EveryNth<T>(this IEnumerable<T> source, int n)
    {
        int i = 0;
        foreach (var item in source)
            if (i++ % n == 0) yield return item;
    }
}

var picks = Enumerable.Range(1, 10).EveryNth(3);
Console.WriteLine(string.Join(",", picks));   // Output: 1,4,7,10
```

------------------------------------------------------------------------

## 7. The Multiple Enumeration Trap

A deferred query runs again every time you enumerate it. Each `foreach`, `Count()`, `Any()` or `First()` restarts it from the source.

Python generators are single-use: the second loop over an exhausted generator yields nothing. A LINQ query does the opposite. It silently does all the work again. That is safe but slow, and wrong when the source changes or has side effects.

``` csharp
int calls = 0;
var inStock = products.Where(p =>
{
    calls++;                        // stands in for an HTTP call or a DB hit
    return p.Stock > 0;
});

if (inStock.Any())                                            // stops at the 1st match
    Console.WriteLine($"max {inStock.Max(p => p.Price)}");    // runs all 5 again
Console.WriteLine($"count {inStock.Count()}");                // runs all 5 again
Console.WriteLine($"calls = {calls}");
// Output:
// max 1899.00
// count 4
// calls = 11
```

The fix is to materialise once with `ToList()` or `ToArray()`, then reuse the list.

``` csharp
calls = 0;
var cached = products.Where(p => { calls++; return p.Stock > 0; }).ToList();
_ = cached.Any(); _ = cached.Max(p => p.Price); _ = cached.Count;
Console.WriteLine($"calls = {calls}");   // Output: calls = 5
```

> **WARNING:**
>
> Some sources cannot be enumerated twice at all: a forward-only database reader or a network stream. Others give different results each time, such as a query that calls `Random` or `DateTime.Now`. Materialise with `ToList()` when you will use the result more than once. Do not call `ToList()` in the middle of a long chain just in case: it costs a full copy and kills streaming.

### Method signatures that help

Accepting `IEnumerable<T>` and enumerating it twice inside a method is a hidden trap for callers. If the method needs the count or needs two passes, accept `IReadOnlyCollection<T>` or `IReadOnlyList<T>` instead. The signature then tells the caller that it expects a materialised collection. ReSharper and Rider flag this as “possible multiple enumeration”.

------------------------------------------------------------------------

## 8. `IEnumerable<T>` vs `IQueryable<T>` (EF Core)

The same LINQ code can run in two very different places.

- On `IEnumerable<T>`, the operators are methods in `System.Linq.Enumerable`. They take delegates (`Func<T, bool>`) and run in your process.
- On `IQueryable<T>`, the operators are methods in `System.Linq.Queryable`. They take **expression trees** (`Expression<Func<T, bool>>`). A provider such as EF Core reads the tree and translates it to SQL.

The compiler picks based on the static type of the source. For the same lambda text, it emits either a compiled delegate or a data structure that describes the code. This is the C# feature that makes LINQ to SQL possible, and Python has no direct equivalent. Django’s ORM achieves a similar effect with `Q` objects and `F` expressions, but those are explicit APIs, not ordinary code.

``` csharp
// EF Core, with a DbContext that has DbSet<Product> Products
IQueryable<Product> q = db.Products
    .Where(p => p.Category == "Peripherals" && p.Stock > 0)
    .OrderBy(p => p.Price)
    .Take(10);

string sql = q.ToQueryString();   // inspect the generated SQL
var page = await q.ToListAsync(); // one SQL query runs here
```

The SQL is roughly `SELECT ... WHERE Category = 'Peripherals' AND Stock > 0 ORDER BY Price LIMIT 10`. Filtering, sorting and paging all run in the database.

### The `AsEnumerable` boundary

Once a query becomes `IEnumerable<T>`, every later operator runs in memory. That boundary can be invisible in the code.

``` csharp
// Bad: AsEnumerable switches to LINQ to Objects, so every row is loaded
var bad = db.Products.AsEnumerable().Where(p => p.Price > 100m).ToList();

// Bad: the parameter type forces Func, not Expression
IEnumerable<Product> Filter(IEnumerable<Product> source) => source.Where(p => p.Price > 100m);

// Good: stays IQueryable, filter runs in SQL
var good = await db.Products.Where(p => p.Price > 100m).ToListAsync();
```

| Aspect | `IEnumerable<T>` | `IQueryable<T>` |
|----|----|----|
| Lambda compiles to | Delegate (`Func<T, bool>`) | Expression tree |
| Runs in | Your process | The provider (SQL database) |
| Any C# method allowed in lambdas | Yes | Only what the provider can translate (the final `Select` may run client side) |
| Untranslatable code | Not applicable | Throws at runtime (EF Core 3+) |
| Django analogue | A Python list | A lazy `QuerySet` |

EF Core 3 and later throw when they cannot translate a filter, sort or join, instead of silently running it in memory. That is deliberate: the old silent client evaluation caused many surprise full-table loads.

> **TIP:**
>
> The Django `QuerySet` rules carry over well. Queries are lazy. Iterating runs them. `len(qs)` and `qs.count()` differ the same way `ToList().Count` and `CountAsync()` differ. Use `Include` where you would use `select_related` or `prefetch_related`.

------------------------------------------------------------------------

## 9. Summary

| Syntax | Meaning |
|----|----|
| `from x in xs where ... select ...` | Query syntax, compiles to method calls |
| `Where(pred)` / `Select(map)` | Filter / project |
| `SelectMany(x => x.Children)` | Flatten |
| `OrderBy(k).ThenBy(k2)` | Stable multi-key sort |
| `GroupBy(k)` / `ToLookup(k)` | Group lazily / eagerly |
| `Join(inner, ok, ik, result)` | Inner hash join |
| `Aggregate(seed, func)` | Fold, like `reduce` |
| `Any()` / `All(pred)` | Short-circuit quantifiers |
| `First` / `Single` (`OrDefault`) | At least one / exactly one (or none) |
| `ToList()` / `ToArray()` | Materialise once, stop re-running |
| `IEnumerable<T>` | LINQ to Objects, delegates, in memory |
| `IQueryable<T>` | Expression trees, translated by a provider |
| `yield return` | Write your own lazy operator |

------------------------------------------------------------------------

Back to top
