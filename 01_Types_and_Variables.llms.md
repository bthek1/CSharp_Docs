# Types and Variables

Value vs reference types, the built-in types, var, const, readonly, literals and conversions.

Author

Benedict Thekkel

## 1. Static Typing in C

Every variable in C# has one type, fixed at compile time. You cannot assign a `string` to an `int` variable. The compiler rejects it before the program runs.

This differs from typed Python. A Python type hint is a note for a checker. A C# type is a rule the compiler enforces, and the runtime also knows it. The JIT uses the types to choose memory layout and machine instructions.

``` csharp
int quantity = 5;
string sku = "CAB-001";

// quantity = "five";   // error CS0029: Cannot implicitly convert type 'string' to 'int'

Console.WriteLine($"{sku} x {quantity}");
// Output: CAB-001 x 5
```

All types derive from `System.Object` (alias `object`). That includes `int`. So any value can be stored as an `object`, and every value has `ToString()`, `Equals()` and `GetHashCode()`.

------------------------------------------------------------------------

## 2. Value Types vs Reference Types

This is the most important split in the C# type system. Python has no equivalent: in Python every variable is a reference to a heap object.

|  | Value type | Reference type |
|----|----|----|
| Examples | `int`, `double`, `bool`, `char`, `decimal`, `DateTime`, any `struct`, any `enum` | `string`, `object`, arrays, any `class`, `record` (class), delegates |
| Variable holds | The data itself | A reference (pointer) to an object on the heap |
| Assignment copies | The whole value | Only the reference |
| Default value | Zero for each field (`0`, `false`) | `null` |
| Can be `null` | Only as `T?` (`int?`) | Yes |
| Allocated | Inline: on the stack, or inside the containing object | On the managed heap |

The practical effect is in assignment and in passing to methods.

``` csharp
// Value type: assignment copies the data.
var start = new Point(1, 2);
var copy = start;
copy.X = 99;
Console.WriteLine(start.X);
// Output: 1

// Reference type: assignment copies the reference.
var original = new Basket { Items = 1 };
var alias = original;
alias.Items = 99;
Console.WriteLine(original.Items);
// Output: 99

struct Point { public int X; public int Y; public Point(int x, int y) { X = x; Y = y; } }
class Basket { public int Items; }
```

Why have both? Value types avoid a heap allocation and a garbage-collector entry for small data. An array of a million `Point` structs is one block of memory. An array of a million class instances is a million separate objects plus an array of pointers. See [Structs, Records and Enums](structs_records_enums.llms.md) and [Memory and Performance](memory_and_performance.llms.md).

### Boxing

When you store a value type in an `object` (or an interface) variable, the runtime copies it into a new heap object. This is “boxing”. Reading it back with a cast is “unboxing”. It costs an allocation, so avoid it in hot loops. Generics (`List<int>`) exist partly to avoid it.

``` csharp
int count = 42;
object boxed = count;      // allocates a box on the heap
int unboxed = (int)boxed;  // copies the value back out
Console.WriteLine(unboxed);
// Output: 42
```

------------------------------------------------------------------------

## 3. Built-in Types

Each C# keyword is an alias for a .NET type in the `System` namespace. `int` and `System.Int32` are the same type.

| Keyword | .NET type | Size | Range or notes |
|----|----|----|----|
| `bool` | `Boolean` | 1 byte | `true`, `false` |
| `byte` / `sbyte` | `Byte` / `SByte` | 1 byte | 0 to 255 / -128 to 127 |
| `short` / `ushort` | `Int16` / `UInt16` | 2 bytes |  |
| `int` / `uint` | `Int32` / `UInt32` | 4 bytes | `int` is the default integer |
| `long` / `ulong` | `Int64` / `UInt64` | 8 bytes |  |
| `nint` / `nuint` | `IntPtr` / `UIntPtr` | 4 or 8 bytes | Native size, for interop |
| `float` | `Single` | 4 bytes | About 7 digits |
| `double` | `Double` | 8 bytes | About 15 to 17 digits; Python’s `float` |
| `decimal` | `Decimal` | 16 bytes | 28 to 29 digits, base 10; use for money |
| `char` | `Char` | 2 bytes | One UTF-16 code unit |
| `string` | `String` | reference | Immutable UTF-16 text |
| `object` | `Object` | reference | Base of all types |

Two differences from Python matter most.

First, integers have a fixed size. Python’s `int` grows without limit. A C# `int` wraps around on overflow by default. Use `long` for big counts, or `System.Numerics.BigInteger` if you need Python behaviour.

Second, `decimal` is a real base-10 type. Python has `decimal.Decimal` in the standard library. In C# it is a built-in with literal syntax, so money code uses it everywhere.

``` csharp
int max = int.MaxValue;
int wrapped = max + 1;               // unchecked by default: wraps
Console.WriteLine(wrapped);
// Output: -2147483648

double d = 0.1 + 0.2;
decimal m = 0.1m + 0.2m;
Console.WriteLine(d == 0.3);
Console.WriteLine(m == 0.3m);
// Output: False
// Output: True
```

To make overflow throw instead of wrap, use a `checked` block or set `<CheckForOverflowUnderflow>true</CheckForOverflowUnderflow>` in the `.csproj`.

``` csharp
int stock = int.MaxValue;
try
{
    int next = checked(stock + 1);
}
catch (OverflowException)
{
    Console.WriteLine("Overflow caught");
}
// Output: Overflow caught
```

------------------------------------------------------------------------

## 4. Declaring Variables and var

A local variable must be assigned before it is read. The compiler tracks this (“definite assignment”). Python raises `NameError` at runtime; C# fails the build.

`var` lets the compiler infer the type from the right-hand side. The variable is still statically typed. `var` is not `dynamic` and not Python’s untyped name.

``` csharp
var invoiceCount = 12;            // int
var unitPrice = 19.99m;           // decimal
var customer = "Grace";           // string
var lines = new List<string>();   // List<string>

// invoiceCount = "twelve";       // error: the type is fixed as int
Console.WriteLine(unitPrice.GetType().Name);
// Output: Decimal
```

Rules for `var`:

- Only for locals (and `for`, `foreach`, `using` variables). Not for fields, parameters or return types.
- It needs an initialiser. `var total;` does not compile.
- `var x = null;` does not compile: there is no type to infer.

### Target-typed new (C# 9)

The opposite of `var`: write the type on the left and let `new()` infer it. Useful for fields, where `var` is not allowed.

``` csharp
Dictionary<string, int> stockLevels = new();
stockLevels["CAB-001"] = 40;
Console.WriteLine(stockLevels.Count);
// Output: 1
```

> **TIP:**
>
> Common style: use `var` when the type is obvious from the right side (`new`, a cast, a literal). Write the type when it is not obvious, for example the result of a method call whose name does not reveal it.

------------------------------------------------------------------------

## 5. const and readonly

Python has no enforced constants; `UPPER_CASE` is a convention. C# has two real mechanisms.

|  | `const` | `readonly` field |
|----|----|----|
| Value fixed | At compile time | At construction time |
| Allowed types | Numbers, `bool`, `char`, `string`, enums, `null` | Any type |
| Where set | In the declaration only | Declaration or constructor |
| Static | Always (implicitly) | Instance by default; add `static` for one per type |
| Stored | Copied into each caller’s IL | Read from the field at runtime |

``` csharp
var config = new RetryPolicy(maxAttempts: 5);
Console.WriteLine($"{RetryPolicy.DefaultTimeoutSeconds}s, {config.MaxAttempts} tries, from {RetryPolicy.StartedAt:yyyy}");
// Output (example): 30s, 5 tries, from 2026

class RetryPolicy
{
    public const int DefaultTimeoutSeconds = 30;
    public static readonly DateTime StartedAt = DateTime.UtcNow;   // not a compile-time value
    public readonly int MaxAttempts;

    public RetryPolicy(int maxAttempts)
    {
        MaxAttempts = maxAttempts;   // allowed only here
    }
}
```

> **WARNING:**
>
> A public `const` is baked into every assembly that uses it. If library A changes `const int Limit = 10` to `20`, library B still sees `10` until B is recompiled. Use `static readonly` for public values that may change between versions.

`readonly` makes the field reference fixed, not the object it points to. A `readonly List<string>` field can still have items added. This matches Python, where a “constant” list can still be mutated.

Locals can be `const` too: `const int pageSize = 50;`. There is no `readonly` local.

------------------------------------------------------------------------

## 6. Literals

| Literal | Type | Example |
|----|----|----|
| Integer | `int` (or larger if it does not fit) | `42` |
| With `L` | `long` | `42L` |
| With `U` / `UL` | `uint` / `ulong` | `42U`, `42UL` |
| Hex | integer | `0xFF` |
| Binary (C# 7) | integer | `0b1010_0001` |
| Digit separator (C# 7) | any number | `1_000_000` |
| Real | `double` | `3.14` |
| With `f` | `float` | `3.14f` |
| With `m` | `decimal` | `3.14m` |
| Char | `char` | `'A'`, `'\n'`, `'\u00E9'` |
| String | `string` | `"text"`, see [Strings](strings.llms.md) |
| Boolean | `bool` | `true`, `false` |
| Null | any reference or `T?` | `null` |
| Default | the target type’s default | `default` |

Note the `m` suffix. `decimal price = 9.99;` does not compile, because `9.99` is a `double` and there is no implicit conversion. Write `9.99m`.

``` csharp
decimal price = 9.99m;
long bytesPerTerabyte = 1_099_511_627_776L;
byte flags = 0b0000_0101;
char initial = 'G';
int missing = default;      // 0

Console.WriteLine($"{price} {bytesPerTerabyte} {flags} {initial} {missing}");
// Output: 9.99 1099511627776 5 G 0
```

`char` uses single quotes and `string` uses double quotes. Python makes no such distinction.

------------------------------------------------------------------------

## 7. Nullable Value Types

A value type cannot be `null`. Add `?` to make a nullable version: `int?` is short for `Nullable<int>`. It stores the value plus a “has value” flag.

``` csharp
int? discountPercent = null;
Console.WriteLine(discountPercent.HasValue);
// Output: False

discountPercent = 15;
int applied = discountPercent ?? 0;          // fallback when null
Console.WriteLine(discountPercent.Value + applied);
// Output: 30
```

Reading `.Value` when it is `null` throws `InvalidOperationException`. Prefer `??` or `GetValueOrDefault()`. The same `?` on a reference type (`string?`) means something different: a compile-time annotation. That is covered in [Nullable Reference Types](nullable_reference_types.llms.md).

------------------------------------------------------------------------

## 8. Casting and Conversion

C# converts implicitly only when no data can be lost. Anything that may lose data needs an explicit cast.

| From | To | Kind | Notes |
|----|----|----|----|
| `int` | `long`, `double`, `decimal` | Implicit | Widening, safe |
| `long` | `int` | Explicit `(int)` | May overflow (wraps) |
| `double` | `int` | Explicit `(int)` | Truncates toward zero |
| `double` | `decimal` | Explicit `(decimal)` | Throws if out of range |
| `int` | `string` | `ToString()` | Never implicit |
| `string` | `int` | `int.Parse` / `int.TryParse` | Never a cast |
| `object` | `string` | Cast or `as` | Checked at runtime |

``` csharp
int units = 7;
double ratio = units;                // implicit
int truncated = (int)3.99;           // explicit, truncates
long bigCount = 5_000_000_000;
int squashed = (int)bigCount;        // wraps silently

Console.WriteLine($"{ratio} {truncated} {squashed}");
// Output: 7 3 705032704
```

### Parsing strings

`int("42")` in Python becomes `int.Parse("42")`. It throws `FormatException` on bad input. For user input, use `TryParse`. It returns a `bool` and writes the result to an `out` variable, so there is no exception cost.

``` csharp
string input = "128";
if (int.TryParse(input, out int quantity))
{
    Console.WriteLine(quantity * 2);
}
// Output: 256

Console.WriteLine(int.TryParse("12x", out _));
// Output: False
```

### Convert class

`Convert.ToInt32` and friends round instead of truncating, and treat `null` as zero. The rounding is banker’s rounding (round half to even), the same as Python’s `round()`.

``` csharp
Console.WriteLine((int)2.5);
Console.WriteLine(Convert.ToInt32(2.5));
Console.WriteLine(Convert.ToInt32(3.5));
// Output: 2
// Output: 2
// Output: 4
```

### Reference conversions: is and as

For reference types, a cast `(string)obj` throws `InvalidCastException` if the object has the wrong type. `as` returns `null` instead. The `is` pattern tests and converts in one step, and is usually the best choice.

``` csharp
object payload = "order-17";

if (payload is string orderId)
{
    Console.WriteLine(orderId.ToUpper());
}
// Output: ORDER-17

var asNumber = payload as int?;
Console.WriteLine(asNumber is null);
// Output: True
```

Pattern matching goes much further than this; see [Pattern Matching](pattern_matching.llms.md).

------------------------------------------------------------------------

## 9. Summary

| Concept                 | Syntax                                        |
|-------------------------|-----------------------------------------------|
| Typed declaration       | `int count = 5;`                              |
| Inferred local          | `var total = 0m;`                             |
| Target-typed new (C# 9) | `List<string> names = new();`                 |
| Compile-time constant   | `const int MaxRetries = 3;`                   |
| Set-once field          | `readonly int _limit;` / `static readonly`    |
| Nullable value type     | `int? x = null;` then `x ?? 0`                |
| Money                   | `decimal price = 9.99m;`                      |
| Number literals         | `42L`, `3.14f`, `0xFF`, `0b1010`, `1_000_000` |
| Default value           | `default` or `default(int)`                   |
| Explicit cast           | `(int)3.9` (truncates to 3)                   |
| Overflow check          | `checked(a + b)`                              |
| Parse safely            | `int.TryParse(s, out int n)`                  |
| Type test and convert   | `if (obj is string s)`                        |
| Safe reference cast     | `obj as string` (null on failure)             |

------------------------------------------------------------------------

Back to top
