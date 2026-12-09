# Control Flow

if, the switch statement and switch expression, loops, foreach, break, continue and goto.

Author

Benedict Thekkel

## 1. Blocks and Conditions

C# uses braces for blocks and parentheses around conditions. Indentation means nothing to the compiler. A condition must be a `bool`. There is no truthiness: an empty list, `0`, `""` and `null` are not `false`.

| Python             | C#                                |
|--------------------|-----------------------------------|
| `if items:`        | `if (items.Count > 0)`            |
| `if not name:`     | `if (string.IsNullOrEmpty(name))` |
| `if user is None:` | `if (user is null)`               |
| `if count:`        | `if (count != 0)`                 |

This rule is deliberate. It removes a class of bugs where `0` or an empty string is treated as “missing” by accident.

------------------------------------------------------------------------

## 2. if, else if, else

``` csharp
decimal orderTotal = 180m;
string tier;

if (orderTotal >= 500m)
{
    tier = "gold";
}
else if (orderTotal >= 100m)
{
    tier = "silver";
}
else
{
    tier = "standard";
}

Console.WriteLine(tier);
// Output: silver
```

Braces are optional for a single statement: `if (x > 0) return x;`. Many style guides require them anyway, because adding a second line later without braces is a classic bug.

Note how `tier` is declared without a value and assigned in every branch. The compiler checks that every path assigns it before the `Console.WriteLine`. If you delete the `else`, the build fails with “use of unassigned local variable”.

### Pattern tests in if

`is` combines a type test, a null test and a new variable in one condition. The variable is in scope only where the test is known to be true.

``` csharp
object message = 404;

if (message is int code && code >= 400)
{
    Console.WriteLine($"HTTP error {code}");
}
// Output: HTTP error 404
```

See [Pattern Matching](pattern_matching.llms.md) for the full pattern language.

------------------------------------------------------------------------

## 3. The switch Statement

The switch statement picks one section by matching a value against `case` labels. It differs from C and Java in one key way: **no implicit fall-through**. Each non-empty section must end with `break`, `return`, `throw`, `continue` or `goto`. The compiler enforces this.

``` csharp
PrintShipping("express");
PrintShipping("pickup");

static void PrintShipping(string method)
{
    switch (method)
    {
        case "standard":
            Console.WriteLine("3 to 5 days");
            break;
        case "express":
        case "overnight":              // stacked labels share one section
            Console.WriteLine("Next day");
            break;
        default:
            Console.WriteLine("No shipping");
            break;
    }
}
// Output: Next day
// Output: No shipping
```

Stacking empty labels is allowed, because there is no code between them to fall through. To run one section and then another on purpose, write `goto case "standard";`. It is rare.

Since C# 7, case labels take patterns, with an optional `when` guard:

``` csharp
Describe(3);
Describe(-1);
Describe("ten");

static void Describe(object value)
{
    switch (value)
    {
        case int n when n < 0:
            Console.WriteLine("negative int");
            break;
        case int n:
            Console.WriteLine($"int {n}");
            break;
        case string s:
            Console.WriteLine($"string of length {s.Length}");
            break;
        case null:
            Console.WriteLine("null");
            break;
    }
}
// Output: int 3
// Output: negative int
// Output: string of length 3
```

Cases are checked top to bottom. The compiler reports an error if an earlier case makes a later one unreachable.

------------------------------------------------------------------------

## 4. The switch Expression

C# 8 added the switch expression. It is an expression, so it produces a value. Use it whenever each branch only computes a result. It is shorter than the statement form and closer to Python 3.10’s `match`, which C# patterns resemble.

``` csharp
Console.WriteLine(ShippingCost("express", 2.5m));
Console.WriteLine(ShippingCost("standard", 12m));
// Output: 25.0
// Output: 0

static decimal ShippingCost(string method, decimal weightKg) => method switch
{
    "express" => 10m * weightKg,
    "standard" when weightKg > 10m => 0m,   // free for heavy standard orders
    "standard" => 5m,
    _ => throw new ArgumentException($"Unknown method {method}", nameof(method)),
};
```

Syntax points:

- The value comes first, then `switch`, then arms in braces.
- Each arm is `pattern => result`, separated by commas. A trailing comma is allowed.
- `_` is the discard pattern: it matches anything, like `case _:` in Python.
- `when` adds a guard, as in the statement form.

Relational and logical patterns (C# 9) make range checks clean:

``` csharp
static string Grade(int score) => score switch
{
    >= 90 => "A",
    >= 75 and < 90 => "B",
    >= 50 => "C",
    _ => "F",
};

Console.WriteLine(Grade(82));
// Output: B
```

> **WARNING:**
>
> If no arm matches, a switch expression throws `SwitchExpressionException` at runtime. The compiler warns (CS8509) when it can prove the arms do not cover every input. Treat that warning as an error, and end with a `_` arm when the input is open-ended, such as a `string`.

| Use | When |
|----|----|
| `if` / `else if` | Two or three conditions, or conditions on different values |
| switch statement | Each branch runs several statements or has side effects |
| switch expression | Each branch produces a value |

------------------------------------------------------------------------

## 5. while and do-while

`while` checks the condition before each pass. `do`-`while` checks after, so the body runs at least once. Python has no `do`-`while`; the usual workaround is `while True` with a `break`.

``` csharp
int attempt = 0;
bool connected = false;

while (!connected && attempt < 3)
{
    attempt++;
    connected = attempt == 2;      // pretend the second try succeeds
}
Console.WriteLine($"Connected after {attempt} attempts");
// Output: Connected after 2 attempts

int pagesRead = 0;
do
{
    pagesRead++;
} while (pagesRead < 0);           // false at once, but the body ran once
Console.WriteLine(pagesRead);
// Output: 1
```

------------------------------------------------------------------------

## 6. for Loops

The C-style `for` loop has three parts: initialiser, condition and iterator. Use it when you need the index or a non-unit step. Python’s `range` has no direct twin in the language, so this loop does its job.

| Python                       | C#                                    |
|------------------------------|---------------------------------------|
| `for i in range(5):`         | `for (int i = 0; i < 5; i++)`         |
| `for i in range(10, 0, -2):` | `for (int i = 10; i > 0; i -= 2)`     |
| `for i in range(len(xs)):`   | `for (int i = 0; i < xs.Length; i++)` |

``` csharp
string[] warehouses = ["Brisbane", "Sydney", "Perth"];

for (int i = 0; i < warehouses.Length; i++)
{
    Console.WriteLine($"{i + 1}. {warehouses[i]}");
}
// Output: 1. Brisbane
// Output: 2. Sydney
// Output: 3. Perth

for (int countdown = 10; countdown > 0; countdown -= 4)
{
    Console.Write($"{countdown} ");
}
// Output: 10 6 2
```

Arrays and strings use `.Length`. Lists and other collections use `.Count`. That split is historical, and you get used to it.

`Enumerable.Range(start, count)` gives a sequence like `range` for use with `foreach` and LINQ. Note that its second argument is a count, not an end value.

------------------------------------------------------------------------

## 7. foreach

`foreach` iterates any type that implements `IEnumerable<T>` (or has a suitable `GetEnumerator` method). It is the C# equivalent of Python’s `for x in xs`.

``` csharp
var stock = new Dictionary<string, int>
{
    ["cable"] = 40,
    ["hub"] = 0,
    ["dock"] = 7,
};

foreach (var (item, count) in stock)          // KeyValuePair deconstructs
{
    Console.WriteLine($"{item}: {count}");
}
// Output: cable: 40
// Output: hub: 0
// Output: dock: 7
```

The loop variable is read-only. Assigning to `item` is a compile error. For a list of structs, that also means you cannot change a field through the loop variable.

### enumerate and zip

| Python | C# |
|----|----|
| `for i, x in enumerate(xs):` | `foreach (var (i, x) in xs.Index())` (.NET 9) |
| same, before .NET 9 | `foreach (var (x, i) in xs.Select((x, i) => (x, i)))` |
| `for a, b in zip(xs, ys):` | `foreach (var (a, b) in xs.Zip(ys))` |
| `for x in reversed(xs):` | `foreach (var x in Enumerable.Reverse(xs))` or `for` counting down |

``` csharp
string[] carriers = ["DHL", "FedEx", "Toll"];
int[] etaDays = [2, 3, 4];

foreach (var (index, carrier) in carriers.Index())
{
    Console.WriteLine($"{index}: {carrier}");
}
// Output: 0: DHL
// Output: 1: FedEx
// Output: 2: Toll

foreach (var (carrier, days) in carriers.Zip(etaDays))
{
    Console.WriteLine($"{carrier} in {days} days");
}
// Output: DHL in 2 days
// Output: FedEx in 3 days
// Output: Toll in 4 days
```

> **WARNING:**
>
> Do not add or remove items from a `List<T>` inside a `foreach` over it. The enumerator detects the change and throws `InvalidOperationException` on the next step. Adding to a `Dictionary<TKey, TValue>` during a `foreach` throws the same way. Iterate over a copy (`list.ToList()`), loop backwards with `for`, or use `list.RemoveAll(predicate)`.

------------------------------------------------------------------------

## 8. break, continue, goto and return

`break` exits the innermost loop or switch. `continue` skips to the next iteration. Both work as in Python.

C# has no `for`-`else` and no labelled `break`. To leave nested loops, put them in a method and `return`, or set a flag. `goto` with a label also works, but a method is clearer.

``` csharp
int[][] shelves = [[3, 8, 1], [9, 0, 4], [5, 6, 2]];

Console.WriteLine(FindEmpty(shelves));
// Output: (1, 1)

static (int Shelf, int Slot)? FindEmpty(int[][] grid)
{
    for (int shelf = 0; shelf < grid.Length; shelf++)
    {
        for (int slot = 0; slot < grid[shelf].Length; slot++)
        {
            if (grid[shelf][slot] == 0)
                return (shelf, slot);      // leaves both loops
        }
    }
    return null;                           // the Python for-else case
}
```

`continue` and `break` in a filtering loop:

``` csharp
int[] orderIds = [101, -1, 102, 0, 103, 999, 104];

foreach (var id in orderIds)
{
    if (id <= 0) continue;     // skip invalid ids
    if (id == 999) break;      // sentinel: stop
    Console.Write($"{id} ");
}
// Output: 101 102 103
```

Inside a `switch` that sits inside a loop, `break` exits the switch, not the loop. Use `continue` or `return` to affect the loop from there.

------------------------------------------------------------------------

## 9. Summary

| Concept | Syntax |
|----|----|
| Condition | `if (count > 0) { ... } else if (...) { ... } else { ... }` |
| Type test in if | `if (obj is string s && s.Length > 0)` |
| Switch statement | `switch (x) { case 1: ...; break; default: ...; break; }` |
| Shared case | `case "a": case "b": ...; break;` |
| Case guard | `case int n when n < 0:` |
| Switch expression (C# 8) | `var y = x switch { 1 => "one", _ => "other" };` |
| Relational pattern (C# 9) | `>= 90 => "A"`, `>= 50 and < 90 => "B"` |
| While / do-while | `while (cond) { }` / `do { } while (cond);` |
| Counted loop | `for (int i = 0; i < n; i++)` |
| Iterate | `foreach (var item in items)` |
| Dictionary loop | `foreach (var (key, value) in dict)` |
| Index and value (.NET 9) | `foreach (var (i, x) in xs.Index())` |
| Zip | `foreach (var (a, b) in xs.Zip(ys))` |
| Loop exits | `break`, `continue`, `return` (no labelled break) |

------------------------------------------------------------------------

Back to top
