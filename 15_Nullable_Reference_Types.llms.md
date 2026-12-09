# Nullable Reference Types

Nullable value types, nullable reference types, the nullable context, flow analysis, the ! operator and nullability attributes.

Author

Benedict Thekkel

## 1. Two Kinds of Nullable

C# has two features that share the `?` syntax but work in completely different ways.

|  | Nullable value types | Nullable reference types (NRT) |
|----|----|----|
| Example | `int?`, `DateTime?` | `string?`, `Customer?` |
| Since | C# 2 | C# 8 |
| What `?` does | Changes the type to `Nullable<T>` | Adds a compile-time annotation only |
| Runtime effect | Different type, extra `HasValue` flag | None, `string?` and `string` are the same type |
| Enforced by | The type system | Compiler warnings from static analysis |
| Python analogue | Not applicable | `Optional[str]` / `str \| None` under mypy |

A value type such as `int` can never be null, so a separate wrapper type is needed. A reference type could always hold `null`. C# 8 did not change that runtime fact. It added annotations and a flow analyser that warns when you might dereference `null`. This is close to how mypy treats `str | None`: a static check over code that would otherwise run unchanged.

------------------------------------------------------------------------

## 2. Nullable Value Types

`int?` is shorthand for `Nullable<int>`, a struct with two fields: a `bool` flag and the value.

``` csharp
int? quantity = null;

Console.WriteLine(quantity.HasValue);             // Output: False
Console.WriteLine(quantity.GetValueOrDefault());  // Output: 0
Console.WriteLine(quantity ?? 1);                 // Output: 1

quantity = 5;
int q = quantity.Value;    // throws InvalidOperationException if null
int q2 = (int)quantity;    // same as .Value
```

### Lifted operators

Arithmetic and comparison operators work on nullable value types. If either operand is `null`, the result of arithmetic is `null`. Comparisons with `<` or `>` return `false`.

``` csharp
int? a = 10, b = null;
Console.WriteLine(a + b is null);   // Output: True
Console.WriteLine(a > b);           // Output: False
Console.WriteLine(a < b);           // Output: False
Console.WriteLine(b == null);       // Output: True
```

This is SQL-like `NULL` behaviour, but only for arithmetic. Equality treats two nulls as equal, unlike SQL.

Boxing respects the null state. A `null` `int?` boxes to a null reference, not to a box holding a `Nullable<int>`. A non-null `int?` boxes to a plain boxed `int`.

------------------------------------------------------------------------

## 3. The Nullable Context

NRT analysis runs only inside an enabled nullable context. New projects from .NET 6 onward enable it in the project file:

``` xml
<PropertyGroup>
  <Nullable>enable</Nullable>
</PropertyGroup>
```

The setting has four values, because it controls two separate things: whether `?` annotations mean anything, and whether the compiler warns.

| Value | Annotations | Warnings | Use |
|----|----|----|----|
| `disable` | Off: every reference is “oblivious” | Off | Legacy code, pre-C# 8 behaviour |
| `enable` | On | On | All new code |
| `warnings` | Off | On | Migration step: find null bugs before annotating |
| `annotations` | On | Off | Library authors annotating APIs first |

You can override the project setting for a file or a region with a directive:

``` csharp
#nullable enable
public string Greeting(string? name) => $"Hello {name ?? "there"}";
#nullable restore    // back to the project setting

#nullable disable warnings   // switch just one half off
```

Inside an enabled context, a reference type without `?` means “never null”. With `?`, it means “may be null”. In a disabled context, a reference type is **oblivious**: the compiler does not know, and does not warn either way.

------------------------------------------------------------------------

## 4. Warnings and Flow Analysis

The compiler tracks a null state for each variable at each point in the method: “not null” or “maybe null”. It updates the state as it reads checks, assignments and calls.

``` csharp
public record Customer(string Name, string? Email);

static string Contact(Customer customer)
{
    // customer.Email.Length;          // warning CS8602: dereference of a possibly null reference

    if (customer.Email is null)
        return customer.Name;

    return customer.Email.ToLowerInvariant();   // no warning: state is "not null" here
}
```

### What the analyser understands

| Code | Effect on null state |
|----|----|
| `if (x is null) return;` | `x` is not null after the `if` |
| `if (x is not null) { ... }` / `x != null` | `x` is not null inside the block |
| `x ??= new()` | `x` is not null afterwards |
| `var y = x ?? fallback;` | `y` is not null |
| `x?.Length` | Result is `int?`, no warning |
| `ArgumentNullException.ThrowIfNull(x);` | `x` is not null afterwards (.NET 6) |
| `if (string.IsNullOrEmpty(s)) return;` | `s` is not null afterwards |
| `x is { Length: > 0 }` | `x` is not null where the pattern is true |

The last two rows work because of nullability attributes on those methods and on patterns. Section 7 shows how to add the same behaviour to your own methods.

### The common warnings

| Code | Meaning |
|----|----|
| CS8600 | Converting a null literal or possible null value to a non-nullable type |
| CS8602 | Dereference of a possibly null reference |
| CS8603 | Possible null reference return |
| CS8604 | Possible null reference argument |
| CS8618 | Non-nullable member is not initialised when the constructor exits |
| CS8625 | Cannot convert a null literal to a non-nullable reference type |

### Fields and properties: CS8618

A non-nullable field or property must hold a value when every constructor finishes. Choose one of these fixes, in rough order of preference:

``` csharp
public class Invoice
{
    public string Number { get; }                  // 1. set in the constructor
    public required string CustomerName { get; init; }   // 2. C# 11 required member
    public string Notes { get; set; } = "";        // 3. a sensible default
    public string? PoReference { get; set; }       // 4. it really is optional

    public Invoice(string number) => Number = number;
}

var inv = new Invoice("INV-001") { CustomerName = "Acme" };   // omit CustomerName: compile error
```

`required` (C# 11) makes the object initializer responsible for the value. The compiler errors if a caller forgets it. This is the closest match to a Python dataclass field without a default.

------------------------------------------------------------------------

## 5. The ! Null-Forgiving Operator

The postfix `!` tells the compiler “I know this is not null”. It silences the warning and changes the null state. It does nothing at runtime: no check, no exception at that point.

``` csharp
static string FirstWord(string? text)
{
    // We validated text upstream, the compiler cannot see that.
    return text!.Split(' ')[0];
}

public class OrderTests
{
    private Customer _customer = null!;   // assigned in a test setup method
}
```

`null!` is a common idiom for fields that a framework fills in after construction, such as EF Core navigation properties or test fixtures.

> **WARNING:**
>
> `!` is a cast for null state. It is not a check. If you are wrong, you still get a `NullReferenceException`, later and further from the cause. Use it only when you can name the reason the value is not null. Prefer a real check, `ArgumentNullException.ThrowIfNull`, or an attribute (section 7) that teaches the compiler the rule.

Treat each `!` like a `# type: ignore` comment in Python. A few are fine. Many mean the annotations do not fit the code.

------------------------------------------------------------------------

## 6. Generics, Arrays and Known Holes

### Nullable generics

In a generic method, `T?` means different things depending on the constraint.

| Declaration | `T?` means |
|----|----|
| `where T : struct` | `Nullable<T>`, a real wrapper type |
| `where T : class` | A nullable reference annotation |
| Unconstrained `T` (C# 9) | “May be `default(T)`”: null for references, zero for value types |
| `where T : notnull` | The constraint only forbids nullable type arguments for `T` |

``` csharp
static T? FindFirst<T>(IEnumerable<T> items, Func<T, bool> match)
{
    foreach (var item in items)
        if (match(item)) return item;
    return default;
}

int missingNumber = FindFirst(new[] { 1, 2, 3 }, n => n > 5);            // 0, not null
string? missingName = FindFirst(new[] { "ann", "bo" }, s => s.Length > 5); // null
```

For the `int` call, `T?` is just `int`, not `int?`. That surprises people, and it is why the unconstrained case is described as “maybe default”.

### Arrays and collections

The position of `?` matters.

| Type            | Meaning                               |
|-----------------|---------------------------------------|
| `string[]`      | Non-null array of non-null strings    |
| `string?[]`     | Non-null array that may contain nulls |
| `string[]?`     | The array itself may be null          |
| `List<string?>` | List whose elements may be null       |

### Where the analysis cannot help

NRT is a static, best-effort check. Some paths put `null` into a non-nullable reference without any warning:

- `new string[10]` creates ten null elements typed as `string`.
- `default(SomeStruct)` leaves its non-nullable string fields null.
- Deserialisers, reflection and ORMs write fields directly. `System.Text.Json` ignores annotations by default. .NET 9 adds `JsonSerializerOptions.RespectNullableAnnotations` to enforce them.
- Code in a disabled context, or older libraries without annotations, returns oblivious values.

So keep runtime guards at trust boundaries: public API parameters, deserialised input and database reads.

------------------------------------------------------------------------

## 7. Nullability Attributes

Annotations on types cannot express every contract. “This returns true only if the out value is not null” is a contract on a method, not on a type. The attributes in `System.Diagnostics.CodeAnalysis` describe these contracts to the analyser.

| Attribute | Applies to | Tells the compiler |
|----|----|----|
| `[NotNullWhen(true)]` | Parameter | Not null if the method returns `true` |
| `[MaybeNullWhen(false)]` | Out parameter | May be null if the method returns `false` |
| `[NotNull]` | Parameter | Not null after the call returns (else it threw) |
| `[MaybeNull]` | Return, out | May be null even though the type says otherwise |
| `[AllowNull]` | Parameter, property setter | Accepts null even though the type is non-nullable |
| `[DisallowNull]` | Parameter, property setter | Rejects null even though the type is nullable |
| `[NotNullIfNotNull("p")]` | Return | Not null when parameter `p` is not null |
| `[MemberNotNull(nameof(F))]` | Method | Field `F` is not null after this method runs |
| `[DoesNotReturn]` | Method | Never returns, so code after the call is unreachable |

### `[NotNullWhen]`: the Try pattern

``` csharp
using System.Diagnostics.CodeAnalysis;

public class CustomerCache
{
    private readonly Dictionary<string, Customer> _byEmail = new();

    public bool TryGet(string email, [NotNullWhen(true)] out Customer? customer) =>
        _byEmail.TryGetValue(email, out customer);
}

var cache = new CustomerCache();
if (cache.TryGet("ana@example.com", out var found))
    Console.WriteLine(found.Name);   // no warning: true implies not null
```

`string.IsNullOrEmpty` uses `[NotNullWhen(false)]` on its parameter. That is why the analyser knows the string is not null after a `false` result.

### `[MemberNotNull]`: initialising in a helper

``` csharp
public class ReportBuilder
{
    private StringBuilder _buffer;

    public ReportBuilder() => Reset();   // no CS8618: Reset is annotated

    [MemberNotNull(nameof(_buffer))]
    public void Reset() => _buffer = new StringBuilder();
}
```

### `[NotNull]` and `[DoesNotReturn]`: guard helpers

``` csharp
static class Guard
{
    public static void NotNull([NotNull] object? value, string name)
    {
        if (value is null) Fail(name);
    }

    [DoesNotReturn]
    private static void Fail(string name) => throw new ArgumentNullException(name);
}
```

In new code, prefer the built-in `ArgumentNullException.ThrowIfNull(value)`. It already carries `[NotNull]`, and it captures the argument name automatically through `[CallerArgumentExpression]`.

------------------------------------------------------------------------

## 8. Migrating an Existing Codebase

Turning on `<Nullable>enable</Nullable>` in a large legacy project can produce thousands of warnings. Migrate in steps, so each step leaves the build green.

1.  Set `<Nullable>warnings</Nullable>` first. You get warnings for real dereference risks without annotating anything yet.
2.  Enable annotations file by file with `#nullable enable` at the top. Start with leaf code that has few dependencies: models, DTOs and utilities.
3.  Annotate public APIs first. Callers depend on these, so they give the most value.
4.  Add `?` where null is genuinely valid. Fix the logic where it is not. Do not scatter `!` to silence warnings.
5.  Use `required` members and constructors to fix CS8618, not `= null!`.
6.  Once a project is clean, switch it to `<Nullable>enable</Nullable>` and remove the per-file directives.
7.  Lock in progress with `<WarningsAsErrors>Nullable</WarningsAsErrors>`. The `Nullable` group covers every nullable warning.

> **NOTE:**
>
> EF Core reads NRT annotations. With nullable enabled, a `string` property maps to a `NOT NULL` column and `string?` maps to a nullable column. Enabling NRT on an existing model can therefore generate a migration that changes column nullability. Review the migration before you apply it.

A good progress metric is the count of nullable warnings per project. It should only go down. Nullable warnings use codes in the CS86xx and CS87xx range, so a CI step can count them in the build log.

------------------------------------------------------------------------

## 9. Summary

| Syntax | Meaning |
|----|----|
| `int?` / `Nullable<int>` | Nullable value type, real wrapper |
| `.HasValue` / `.Value` / `.GetValueOrDefault()` | Nullable value type members |
| `string?` | May be null (annotation only) |
| `string` | Never null in an enabled context |
| `<Nullable>enable</Nullable>` | Turn on NRT for the project |
| `#nullable enable` / `restore` | Per-file or per-region override |
| `x is null` / `x is not null` | Null checks the analyser understands |
| `x ?? y`, `x ??= y`, `x?.Member` | Null-coalescing and null-conditional operators |
| `x!` | Null-forgiving: silences the warning, no runtime check |
| `required` (C# 11) | Member must be set at construction |
| `[NotNullWhen(true)]` | Try pattern contract |
| `[MemberNotNull(nameof(F))]` | Helper initialises a field |
| `ArgumentNullException.ThrowIfNull(x)` | Runtime guard that also updates the null state |
| `<WarningsAsErrors>Nullable</WarningsAsErrors>` | Make every nullable warning an error |

------------------------------------------------------------------------

Back to top
