# Operators and Expressions

Arithmetic, comparison, logical and bitwise operators, the null operators, the conditional operator, indices and ranges, and string interpolation.

Author

Benedict Thekkel

## 1. Arithmetic Operators

C# has the usual `+`, `-`, `*`, `/` and `%`. The result type follows the operand types. That is where most surprises for a Python developer come from.

| Expression | Python              | C#                                          |
|------------|---------------------|---------------------------------------------|
| `7 / 2`    | `3.5`               | `3` (both `int`, so integer division)       |
| `7.0 / 2`  | `3.5`               | `3.5`                                       |
| `-7 / 2`   | `-4` with `//`      | `-3` (truncates toward zero)                |
| `-7 % 3`   | `2`                 | `-1` (sign follows the dividend)            |
| `2 ** 10`  | `1024`              | no `**`; use `Math.Pow(2, 10)` (a `double`) |
| `1 / 0`    | `ZeroDivisionError` | `DivideByZeroException`                     |
| `1.0 / 0`  | `ZeroDivisionError` | `Infinity` (IEEE 754)                       |

``` csharp
int totalItems = 7;
int boxes = 2;

Console.WriteLine(totalItems / boxes);            // integer division
Console.WriteLine((double)totalItems / boxes);    // cast one side first
Console.WriteLine(totalItems % boxes);
Console.WriteLine(-7 % 3);
// Output: 3
// Output: 3.5
// Output: 1
// Output: -1
```

> **WARNING:**
>
> `(double)(totalItems / boxes)` gives `3`, not `3.5`. The division runs first in `int`, then the result is converted. Cast an operand, not the result.

For a Python-style floor modulo (always non-negative for a positive divisor), write `((a % n) + n) % n`. For quotient and remainder together, use `Math.DivRem`, which returns a tuple.

``` csharp
var (hours, minutes) = Math.DivRem(135, 60);
Console.WriteLine($"{hours}h {minutes}m");
// Output: 2h 15m
```

### Increment, decrement and compound assignment

C# has `++` and `--`, which Python lacks. The prefix form returns the new value. The postfix form returns the old value. Compound assignment (`+=`, `-=`, `*=`, `/=`, `%=`, and the bitwise forms) works as in Python.

``` csharp
int retries = 0;
Console.WriteLine(retries++);   // returns 0, then increments
Console.WriteLine(++retries);   // increments, then returns 2
retries *= 10;
Console.WriteLine(retries);
// Output: 0
// Output: 2
// Output: 20
```

------------------------------------------------------------------------

## 2. Comparison and Equality

`==`, `!=`, `<`, `>`, `<=` and `>=` work as expected on numbers. Two rules differ from Python.

First, there is no chained comparison. `0 < x < 10` does not compile, because `0 < x` is a `bool` and you cannot compare a `bool` with `10`. Write `x > 0 && x < 10`, or use a relational pattern: `x is > 0 and < 10`.

Second, `==` on reference types means reference identity by default, like Python’s `is`. Types can override it. `string` does, so `==` compares the text. Records also override it to compare values.

| Type | What `==` compares |
|----|----|
| Numbers, `bool`, `char`, enums | Value |
| `string` | Text (ordinal, case-sensitive) |
| `record` | All property values |
| Ordinary `class` | Reference identity, unless overloaded |
| `struct` | No `==` unless the struct defines it; `Equals` compares fields |

``` csharp
var a = new Customer("Ada");
var b = new Customer("Ada");
Console.WriteLine(a == b);                     // reference identity
Console.WriteLine(a.Name == b.Name);           // string text
Console.WriteLine(object.ReferenceEquals(a.Name, b.Name));
// Output: False
// Output: True
// Output: True   (literals are interned, so both share one string)

class Customer(string name) { public string Name { get; } = name; }
```

The last line uses a C# 12 primary constructor on a class; see [Classes and Objects](classes_and_objects.llms.md).

------------------------------------------------------------------------

## 3. Logical and Bitwise Operators

C# uses symbols where Python uses words.

| Meaning | Python | C# |
|----|----|----|
| And (short-circuit) | `and` | `&&` |
| Or (short-circuit) | `or` | two pipe characters |
| Not | `not` | `!` |
| Exclusive or on `bool` | `!=` | `^` |
| Bitwise and, or, xor, not | `&`, pipe, `^`, `~` | `&`, pipe, `^`, `~` |
| Shifts | `<<`, `>>` | `<<`, `>>`, `>>>` (C# 11, unsigned shift) |

The C# “or” operator is `||`, and the bitwise “or” is `|`.

Logical operators accept only `bool`. There is no truthiness. `if (items.Count)` does not compile; write `if (items.Count > 0)`. Also, Python’s `a or b` returns one of the operands. C#’s `||` always returns a `bool`. For “first non-null value”, use `??` (section 4).

`&` and `|` on `bool` values evaluate both sides. Use them only when you need the side effects of both.

``` csharp
var stock = new List<string> { "cable" };
string? sku = null;

bool canShip = stock.Count > 0 && sku is not null;
bool needsReview = sku is null || stock.Count == 0;

Console.WriteLine($"{canShip} {needsReview}");
// Output: False True

const int Read = 0b001, Write = 0b010, Execute = 0b100;
int permissions = Read | Write;
Console.WriteLine((permissions & Write) != 0);
Console.WriteLine(Convert.ToString(permissions, 2));
// Output: True
// Output: 11
```

For named flag sets, use a `[Flags]` enum instead of raw integers; see [Structs, Records and Enums](structs_records_enums.llms.md).

------------------------------------------------------------------------

## 4. Null Operators

These operators exist because `null` is common in C# APIs. They replace chains of `if (x != null)` checks. Python has no direct equivalent; the nearest are `x and x.y` and `x if x is not None else y`.

| Operator | Name | Meaning |
|----|----|----|
| `a?.B` | Null-conditional member access | `null` if `a` is `null`, else `a.B` |
| `a?[i]` | Null-conditional index | `null` if `a` is `null`, else `a[i]` |
| `a ?? b` | Null-coalescing | `a` if not `null`, else `b` |
| `a ??= b` | Null-coalescing assignment (C# 8) | Assign `b` to `a` only if `a` is `null` |
| `a!` | Null-forgiving | Tells the compiler “not null here”; no runtime effect |

``` csharp
Order? order = FindOrder(42);

// ?. stops the chain at the first null and the whole expression becomes null.
string? city = order?.Shipping?.City;
Console.WriteLine(city ?? "(no city)");
// Output: (no city)

// ?. on a value-type member gives a nullable result: int? here.
int? lineCount = order?.Lines.Count;
Console.WriteLine(lineCount ?? 0);
// Output: 0

// ??= for lazy initialisation.
List<string>? tags = null;
tags ??= [];
tags.Add("priority");
Console.WriteLine(tags.Count);
// Output: 1

static Order? FindOrder(int id) => null;

record Address(string City);
record Order(Address? Shipping, List<string> Lines);
```

`??` is right-associative and binds loosely, so `a ?? b ?? c` returns the first non-null value. Combine it with `throw` to fail fast on a missing value:

``` csharp
string? apiKey = Environment.GetEnvironmentVariable("INVENTORY_API_KEY");
string key = apiKey ?? throw new InvalidOperationException("INVENTORY_API_KEY is not set");
```

`?.` also works on method calls. `logger?.Log("x")` calls `Log` only when `logger` is not `null`. The `!` operator and nullable reference types are covered in [Nullable Reference Types](nullable_reference_types.llms.md).

------------------------------------------------------------------------

## 5. The Conditional Operator

`condition ? whenTrue : whenFalse` is C#’s inline conditional. Python writes it as `whenTrue if condition else whenFalse`. Both branches must have a compatible type.

``` csharp
int stockLevel = 3;
string status = stockLevel == 0 ? "out of stock"
              : stockLevel < 5  ? "low"
              : "ok";
Console.WriteLine(status);
// Output: low
```

Nested conditionals read badly past two levels. A switch expression is clearer there; see [Control Flow](control_flow.llms.md).

Since C# 9, the two branches can have different types if the target type is known. Before that, `int? x = flag ? 1 : null;` did not compile.

``` csharp
bool hasDiscount = false;
int? discount = hasDiscount ? 10 : null;   // C# 9: target-typed conditional
Console.WriteLine(discount is null);
// Output: True
```

------------------------------------------------------------------------

## 6. Indices and Ranges

C# 8 added `^` (index from end) and `..` (range). They work on arrays, strings and spans. `List<T>` supports `^` indices but not ranges; use `GetRange` there. They map closely to Python slicing, with one difference: `^1` is the last element, where Python uses `-1`.

| Python    | C#         | Meaning                          |
|-----------|------------|----------------------------------|
| `xs[-1]`  | `xs[^1]`   | Last element                     |
| `xs[1:3]` | `xs[1..3]` | Elements 1 and 2 (end exclusive) |
| `xs[:3]`  | `xs[..3]`  | First three                      |
| `xs[2:]`  | `xs[2..]`  | From index 2 to the end          |
| `xs[-2:]` | `xs[^2..]` | Last two                         |
| `xs[::2]` | none       | No step in ranges; use LINQ      |

``` csharp
int[] readings = [10, 20, 30, 40, 50];

Console.WriteLine(readings[^1]);
Console.WriteLine(string.Join(",", readings[1..3]));
Console.WriteLine(string.Join(",", readings[^2..]));
// Output: 50
// Output: 20,30
// Output: 40,50
```

A range on an array creates a new array (a copy). A range on a `Span<T>` creates a view with no copy. See [Memory and Performance](memory_and_performance.llms.md).

------------------------------------------------------------------------

## 7. String Interpolation

`$"..."` is C#’s f-string. Any expression goes inside the braces. A format specifier follows a colon, and an alignment width follows a comma.

| Python f-string      | C# interpolated string | Result                      |
|----------------------|------------------------|-----------------------------|
| `f"{total:.2f}"`     | `$"{total:F2}"`        | `1234.50`                   |
| `f"{count:,}"`       | `$"{count:N0}"`        | `1,234` (culture-dependent) |
| `f"{ratio:.1%}"`     | `$"{ratio:P1}"`        | `12.5%` (culture-dependent) |
| `f"{n:05d}"`         | `$"{n:D5}"`            | `00042`                     |
| `f"{n:x}"`           | `$"{n:x}"`             | `2a`                        |
| `f"{name:<10}"`      | `$"{name,-10}"`        | left-aligned in 10 chars    |
| `f"{name:>10}"`      | `$"{name,10}"`         | right-aligned in 10 chars   |
| `f"{when:%Y-%m-%d}"` | `$"{when:yyyy-MM-dd}"` | `2026-12-05`                |
| `f"{x=}"`            | none                   | No self-documenting form    |

``` csharp
string product = "USB hub";
decimal price = 1234.5m;
int quantity = 3;

Console.WriteLine($"{product,-10}|{quantity,3}|{price:F2}");
Console.WriteLine($"Total: {price * quantity:F2}");
Console.WriteLine($"{(quantity > 1 ? "items" : "item")}");
// Output: USB hub   |  3|1234.50
// Output: Total: 3703.50
// Output: items
```

A conditional inside the braces needs parentheses, because the `:` would otherwise start a format specifier. Literal braces are doubled: `$"{{id}}"` prints the text with single braces.

Formats like `N0`, `C` and `P1` use the current culture. Server code that writes logs or files should usually format with the invariant culture. More detail, raw strings and performance are in [Strings](strings.llms.md).

------------------------------------------------------------------------

## 8. Other Operators Worth Knowing

| Operator | Meaning | Example |
|----|----|----|
| `nameof(x)` | Name of a symbol as a string, checked at compile time | `nameof(order.Total)` gives `"Total"` |
| `typeof(T)` | The `System.Type` object for a type | `typeof(List<int>)` |
| `x.GetType()` | The runtime type of a value | `"a".GetType().Name` gives `"String"` |
| `sizeof(T)` | Size in bytes of an unmanaged type | `sizeof(long)` gives `8` |
| `default(T)` | Default value of a type | `default(int)` gives `0` |
| `is` | Type or pattern test | `x is int n` |
| `as` | Reference conversion or `null` | `obj as string` |
| `=>` | Lambda or expression body | `x => x * 2` |
| `checked(...)` | Throw on integer overflow | `checked(a * b)` |

`nameof` is worth adopting early. It keeps names in exception messages and logs correct after a rename, because the compiler checks them.

``` csharp
static decimal ApplyDiscount(decimal price, decimal percent)
{
    if (percent is < 0 or > 100)
        throw new ArgumentOutOfRangeException(nameof(percent), percent, "Must be 0 to 100");
    return price * (1 - percent / 100);
}

Console.WriteLine(ApplyDiscount(200m, 15m));
// Output: 170.00
```

Assignment is an expression in C#, so `a = b = 0;` sets both. Python 3.8 needs the walrus operator `:=` for this. Inside an `if`, C# rejects `if (x = 5)` because `x = 5` is an `int`, not a `bool`. That stops the classic C typo.

------------------------------------------------------------------------

## 9. Precedence

Most precedence matches Python and C. The rules that catch people:

| Order (high to low) | Operators |
|----|----|
| Primary | `x.y`, `x?.y`, `f(x)`, `a[i]`, `x++`, `new`, `typeof`, `nameof` |
| Unary | `+x`, `-x`, `!x`, `~x`, `++x`, `(T)x`, `^x` |
| Range | `x..y` |
| Multiplicative | `*`, `/`, `%` |
| Additive | `+`, `-` |
| Shift | `<<`, `>>`, `>>>` |
| Relational and type tests | `<`, `>`, `<=`, `>=`, `is`, `as` |
| Equality | `==`, `!=` |
| Bitwise | `&`, then `^`, then the single pipe |
| Conditional and, or | `&&`, then the double pipe |
| Null-coalescing | `??` |
| Conditional | `?:` |
| Assignment and lambda | `=`, `+=`, `??=`, `=>` |

Because `??` is near the bottom, `count ?? 0 + 1` means `count ?? (0 + 1)`. Write `(count ?? 0) + 1` when you mean that. When in doubt, add parentheses.

``` csharp
int? count = 4;
Console.WriteLine(count ?? 0 + 1);
Console.WriteLine((count ?? 0) + 1);
// Output: 4
// Output: 5
```

------------------------------------------------------------------------

## 10. Summary

| Concept               | Syntax                                            |
|-----------------------|---------------------------------------------------|
| Integer division      | `7 / 2` gives `3`; cast first for `3.5`           |
| Remainder sign        | `-7 % 3` gives `-1`                               |
| Power                 | `Math.Pow(2, 10)`                                 |
| Increment             | `i++` (old value), `++i` (new value)              |
| Logical and, not      | `&&`, `!` (bool only, no truthiness)              |
| Range test            | `x is > 0 and < 10`                               |
| Null-safe access      | `order?.Shipping?.City`                           |
| Fallback              | `value ?? fallback`                               |
| Assign if null (C# 8) | `cache ??= new();`                                |
| Throw if null         | `x ?? throw new ArgumentNullException(nameof(x))` |
| Inline conditional    | `ok ? "yes" : "no"`                               |
| Last element (C# 8)   | `items[^1]`                                       |
| Slice (C# 8)          | `items[1..3]`, `items[..3]`, `items[^2..]`        |
| Interpolation         | `$"{name,-10}{price:F2}"`                         |
| Symbol name           | `nameof(parameter)`                               |

------------------------------------------------------------------------

Back to top
