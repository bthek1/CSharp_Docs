# Methods

Declaring methods, parameter passing with ref, out and in, optional and named arguments, params, overloading, local functions and expression-bodied members.

Author

Benedict Thekkel

## 1. Declaring a Method

C# has no free functions. Every method belongs to a type: a class, struct, record or interface. The only exceptions are local functions inside another method, and top-level statements, whose functions the compiler moves into a generated class.

A method declaration has modifiers, a return type, a name and a typed parameter list.

``` csharp
Console.WriteLine(PriceCalculator.WithTax(100m));
// Output: 110.00

public static class PriceCalculator
{
    private const decimal TaxRate = 0.10m;

    public static decimal WithTax(decimal net)
    {
        return net * (1 + TaxRate);
    }
}
```

| Part | Meaning |
|----|----|
| `public` | Access modifier: who can call it. Default for members is `private`. |
| `static` | Belongs to the type, not an instance. Like a `@staticmethod`. |
| `decimal` | Return type. `void` means nothing is returned. |
| `WithTax` | Name. Methods use `PascalCase`. |
| `(decimal net)` | Parameters, each with a type. Parameters use `camelCase`. |

An instance method (no `static`) has an implicit `this`, like Python’s explicit `self`. You do not list it as a parameter. Classes and access modifiers are covered in [Classes and Objects](classes_and_objects.llms.md).

A method with a non-`void` return type must return a value on every path. The compiler checks this. Python silently returns `None` if you forget.

### Returning several values

Return a tuple. Name its elements so callers get readable fields. This replaces Python’s `return a, b`.

``` csharp
var (min, max) = MinMax([4, 9, 1, 7]);
Console.WriteLine($"{min}..{max}");
// Output: 1..9

static (int Min, int Max) MinMax(int[] values) => (values.Min(), values.Max());
```

------------------------------------------------------------------------

## 2. How Arguments Are Passed

By default, every argument is passed by value: the method gets a copy of the variable. What gets copied depends on the type.

| Argument type | What the method receives | Can it change the caller’s object? | Can it rebind the caller’s variable? |
|----|----|----|----|
| Value type (`int`, `struct`) | A copy of the data | No | No |
| Reference type (`class`, array) | A copy of the reference | Yes, through the reference | No |
| `ref` / `out` parameter | An alias to the caller’s variable | Yes | Yes |

For reference types this is exactly Python’s model. Mutating the object is visible to the caller. Assigning a new object to the parameter is not.

``` csharp
var cart = new List<string> { "cable" };
int quantity = 1;

Modify(cart, quantity);
Console.WriteLine($"{cart.Count} items, quantity {quantity}");
// Output: 2 items, quantity 1

static void Modify(List<string> items, int qty)
{
    items.Add("hub");          // visible to the caller: same list object
    items = new List<string>(); // not visible: rebinds the local copy only
    qty = 99;                  // not visible: int was copied
}
```

------------------------------------------------------------------------

## 3. ref, out and in

These modifiers pass the variable itself instead of a copy. Python has no equivalent. They exist for two reasons: returning extra values without allocating, and avoiding copies of large structs.

| Modifier | Caller must initialise? | Method must assign? | Method may modify? | Call site |
|----|----|----|----|----|
| `ref` | Yes | No | Yes | `ref x` |
| `out` | No | Yes, before returning | Yes | `out x` or `out var x` |
| `in` | Yes | No | No (read-only) | `x` or `in x` |
| `ref readonly` (C# 12) | Yes | No | No (read-only) | `ref x` or `in x` |

The modifier appears at both the declaration and the call site for `ref` and `out`. That is deliberate: a reader sees at the call that the variable may change.

### ref

``` csharp
int stock = 10;
Reserve(ref stock, 3);
Console.WriteLine(stock);
// Output: 7

int first = 1, second = 2;
Swap(ref first, ref second);
Console.WriteLine($"{first} {second}");
// Output: 2 1

static void Reserve(ref int available, int amount) => available -= amount;
static void Swap(ref int a, ref int b) => (a, b) = (b, a);
```

### out

`out` is the “try” pattern used across .NET: return a `bool` for success and put the result in an `out` parameter. You can declare the variable inline with `out var`, and ignore a value with `out _`.

``` csharp
if (TryParseSku("CAB-0042", out var prefix, out int number))
{
    Console.WriteLine($"{prefix} / {number}");
}
// Output: CAB / 42

static bool TryParseSku(string sku, out string prefix, out int number)
{
    var parts = sku.Split('-');
    if (parts.Length == 2 && int.TryParse(parts[1], out number))
    {
        prefix = parts[0];
        return true;
    }
    prefix = "";
    number = 0;
    return false;
}
```

For new APIs, a nullable return or a tuple is often cleaner than `out`. The try pattern stays common because it costs no allocation and reads well inside an `if`.

### in and ref readonly

`in` passes a read-only reference. Use it for large structs, where copying 64 or more bytes on every call costs time. For small types like `int` it gains nothing.

``` csharp
var bounds = new BoundingBox(0, 0, 0, 10, 10, 10);
Console.WriteLine(Volume(in bounds));
// Output: 1000

static double Volume(in BoundingBox box)
{
    // box.MinX = 5;  // error: box is read-only here
    return (box.MaxX - box.MinX) * (box.MaxY - box.MinY) * (box.MaxZ - box.MinZ);
}

readonly record struct BoundingBox(double MinX, double MinY, double MinZ, double MaxX, double MaxY, double MaxZ);
```

C# 12 added `ref readonly` parameters. They mean the same as `in` but require the caller to pass a variable, not a temporary value. They are mainly for library authors. See [Memory and Performance](memory_and_performance.llms.md).

> **WARNING:**
>
> Async methods and iterators (`yield return`) cannot have `ref`, `out` or `in` parameters. The method’s state lives on the heap between awaits, and a reference to a caller’s stack variable cannot safely live there. Return a tuple instead.

------------------------------------------------------------------------

## 4. Optional and Named Arguments

A parameter with a default value is optional. Optional parameters must come after required ones.

``` csharp
Console.WriteLine(FormatPrice(1234.5m));
Console.WriteLine(FormatPrice(1234.5m, "EUR"));
Console.WriteLine(FormatPrice(1234.5m, decimals: 0));
Console.WriteLine(FormatPrice(decimals: 1, currency: "GBP", amount: 9.99m));
// Output: AUD 1234.50
// Output: EUR 1234.50
// Output: AUD 1235
// Output: GBP 10.0

static string FormatPrice(decimal amount, string currency = "AUD", int decimals = 2)
    => $"{currency} {amount.ToString($"F{decimals}")}";
```

Named arguments look like Python keyword arguments. You can reorder them, and you can skip earlier optional parameters by naming a later one. Since C# 7.2, a named argument may also appear before positional ones if it is in its correct position.

Differences from Python:

| Python | C# |
|----|----|
| Default can be any expression, evaluated once at definition | Default must be a compile-time constant, `default`, or `new()` for a struct |
| Mutable default trap (`def f(x=[])`) | Impossible: a list is not a constant |
| Keyword-only args after `*` | No equivalent; any parameter can be named or positional |
| `**kwargs` | No equivalent; use an options object or a `Dictionary` |

For a “default to a new list” case, use a nullable parameter and `??=`:

``` csharp
static List<string> Tag(string item, List<string>? tags = null)
{
    tags ??= [];
    tags.Add(item);
    return tags;
}

Console.WriteLine(Tag("urgent").Count);
Console.WriteLine(Tag("urgent").Count);
// Output: 1
// Output: 1
```

> **NOTE:**
>
> Default values are compiled into the caller, like `const`. If a library changes a default, callers keep the old value until they are recompiled. For public APIs, adding an overload is safer than changing a default.

------------------------------------------------------------------------

## 5. params

`params` lets a method take a variable number of arguments, like Python’s `*args`. It must be the last parameter. The caller can pass separate values, a collection, or nothing.

``` csharp
Console.WriteLine(Sum(1, 2, 3));
Console.WriteLine(Sum());
int[] batch = [10, 20];
Console.WriteLine(Sum(batch));
// Output: 6
// Output: 0
// Output: 30

static int Sum(params int[] values)
{
    int total = 0;
    foreach (var v in values) total += v;
    return total;
}
```

Before C# 13, `params` required an array, so each call allocated one. C# 13 allows `params` on any collection type that supports collection expressions, such as `ReadOnlySpan<T>`, `Span<T>`, `IEnumerable<T>` and `List<T>`. With `params ReadOnlySpan<T>`, the compiler can place the arguments on the stack and avoid the heap allocation.

``` csharp
Log("startup", "db=ok", "cache=ok");
// Output: [startup] db=ok, cache=ok

// C# 13: params with a span, no array allocation per call
static void Log(string category, params ReadOnlySpan<string> details)
{
    Console.WriteLine($"[{category}] {string.Join(", ", details)}");
}
```

------------------------------------------------------------------------

## 6. Overloading

Several methods in one type can share a name if their parameter lists differ in number, type, or `ref`/`out`/`in` kind. The compiler picks the best match at compile time from the argument types. Python has no overloading at runtime; `typing.overload` only describes it for the checker.

``` csharp
Console.WriteLine(Geometry.Area(3.0));
Console.WriteLine(Geometry.Area(3.0, 4.0));
Console.WriteLine(Geometry.Area(2));
// Output: 28.274333882308138
// Output: 12
// Output: 4

public static class Geometry
{
    public static double Area(double radius) => Math.PI * radius * radius;      // circle
    public static double Area(double width, double height) => width * height;  // rectangle
    public static int Area(int side) => side * side;                           // square
}
```

Overloads must be members of a type. Local functions cannot be overloaded.

Rules:

- The return type does not count. Two methods that differ only in return type do not compile.
- A parameter that differs only by `ref` versus `out` does not count either.
- The compiler prefers the most specific match. `Geometry.Area(2)` picks the `int` overload, not the `double` one, because an exact match beats a conversion.
- If two overloads match equally well, the call is ambiguous and fails to compile.

Overloads and optional parameters overlap. Prefer optional parameters when the logic is the same and only defaults differ. Prefer overloads when the parameter types differ.

------------------------------------------------------------------------

## 7. Local Functions

A local function is declared inside another method. It is visible only there. It can be declared after the code that calls it, so helpers can sit at the bottom. It can call itself recursively.

A local function can capture the enclosing method’s locals, like a Python closure. Marking it `static` (C# 8) forbids capture. That makes data flow explicit and avoids a hidden allocation for the captured state.

``` csharp
Console.WriteLine(ValidateOrder(quantity: 5, unitPrice: 20m));
Console.WriteLine(ValidateOrder(quantity: 0, unitPrice: 20m));
// Output: OK: 100
// Output: Invalid quantity: 0

static string ValidateOrder(int quantity, decimal unitPrice)
{
    if (!IsPositive(quantity))
        return $"Invalid quantity: {quantity}";

    return $"OK: {Total()}";

    // Captures quantity and unitPrice from the enclosing method.
    decimal Total() => quantity * unitPrice;

    // static: cannot capture, so it takes everything as parameters.
    static bool IsPositive(int value) => value > 0;
}
```

| Option | Can capture locals | Allocation | Use for |
|----|----|----|----|
| `static` local function | No | None | Pure helpers |
| Local function | Yes | Usually none | Helpers that need context |
| Lambda | Yes | A delegate object (often cached when it captures nothing) | Passing behaviour to another method |

Lambdas are covered in [Delegates, Lambdas and Events](delegates_lambdas_events.llms.md).

------------------------------------------------------------------------

## 8. Expression-Bodied Members

When a member is a single expression, replace the braces and `return` with `=>`. This works for methods (C# 6), read-only properties (C# 6), and constructors, setters and finalisers (C# 7).

``` csharp
var item = new LineItem("Hub", 2, 30m);
Console.WriteLine(item.Total);
Console.WriteLine(item.Describe());
// Output: 60
// Output: 2 x Hub = 60

public class LineItem
{
    public LineItem(string name, int quantity, decimal price) =>
        (Name, Quantity, Price) = (name, quantity, price);

    public string Name { get; }
    public int Quantity { get; }
    public decimal Price { get; }

    public decimal Total => Quantity * Price;               // computed property

    public string Describe() => $"{Quantity} x {Name} = {Total}";
}
```

The `=>` here is not a lambda. It is the same token used in a different place. A good rule: use it when the body fits on one or two lines. Switch to braces when you need statements.

------------------------------------------------------------------------

## 9. Summary

| Concept | Syntax |
|----|----|
| Static method | `public static decimal WithTax(decimal net) { ... }` |
| Multiple return values | `static (int Min, int Max) MinMax(...)` then `var (lo, hi) = MinMax(...)` |
| By reference | `void Reserve(ref int stock)`, call `Reserve(ref stock)` |
| Output parameter | `bool TryX(string s, out int n)`, call `TryX(s, out var n)` |
| Discard an out | `int.TryParse(s, out _)` |
| Read-only reference | `double Volume(in BoundingBox box)` |
| Optional parameter | `string Format(decimal x, string currency = "AUD")` |
| Named argument | `Format(1m, currency: "EUR")` |
| Variable arguments | `int Sum(params int[] values)` |
| Span params (C# 13) | `void Log(params ReadOnlySpan<string> parts)` |
| Overload | Same name, different parameter types or count |
| Local function | `decimal Total() => qty * price;` inside a method |
| Non-capturing local (C# 8) | `static bool IsPositive(int v) => v > 0;` |
| Expression body | `public decimal Total => Quantity * Price;` |

------------------------------------------------------------------------

Back to top
