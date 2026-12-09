# Pattern Matching

Type, constant, property, relational, logical, list and positional patterns, switch expressions, guards and exhaustiveness.

Author

Benedict Thekkel

## 1. Patterns in C

A pattern tests a value against a shape. If the test passes, the pattern can also extract parts of the value into new variables.

C# added patterns in steps, starting with C# 7. Each version extended the same small grammar, so the pieces compose freely.

| Version | Added |
|----|----|
| C# 7 | Type pattern with declaration (`is Order o`), constant pattern, `case` patterns with `when` |
| C# 8 | Switch expressions, property patterns, positional patterns, tuple patterns |
| C# 9 | Relational (`< 0`), logical (`and`, `or`, `not`), type pattern without a variable |
| C# 10 | Extended property patterns (`{ Address.City: "Perth" }`) |
| C# 11 | List patterns (`[first, .., last]`), `Span<char>` matched against string constants |

Patterns appear in three places:

- `expr is pattern`, which returns `bool`.
- `switch` statements, in `case pattern:` labels.
- `switch` expressions, as `pattern => result` arms.

The examples use these types:

``` csharp
public abstract record Shape;
public record Circle(double Radius) : Shape;
public record Rectangle(double Width, double Height) : Shape;
public record Triangle(double Base, double Height) : Shape;

public record Address(string City, string Country);
public record Customer(string Name, Address Address, bool IsVip);
public record Order(int Id, Customer Customer, decimal Total, string Status);
```

------------------------------------------------------------------------

## 2. Type, Constant and var Patterns

### Type pattern

The type pattern checks the runtime type. With a variable name, it also casts and binds in one step. The variable is definitely assigned only where the test is known to be true.

``` csharp
object payload = new Circle(2.0);

if (payload is Circle c)
    Console.WriteLine($"circle r={c.Radius}");   // Output: circle r=2

if (payload is not Rectangle)
    Console.WriteLine("not a rectangle");          // Output: not a rectangle
```

This replaces the old `as` plus null check idiom. In Python, it is `isinstance(payload, Circle)` followed by using `payload`, except that C# gives you a variable of the narrower type.

A type pattern never matches `null`. `null is Circle` is `false`, even though `null` can be assigned to a `Circle` variable.

### Constant pattern

A constant pattern compares against a compile-time constant: a number, string, `char`, `bool`, enum member or `null`.

``` csharp
static string Describe(object? value) => value switch
{
    null => "missing",
    0 => "zero",
    "" => "empty string",
    true => "yes",
    _ => value.ToString() ?? "",
};

Console.WriteLine(Describe(null));   // Output: missing
Console.WriteLine(Describe(""));     // Output: empty string
```

Prefer `x is null` and `x is not null` over `== null`. A class can overload `==`, but `is null` always checks the reference.

### var pattern and discard

`var name` always matches, including `null`, and binds the value. It is useful inside larger patterns, or to name an intermediate result. The discard `_` also always matches but binds nothing.

``` csharp
static bool IsLargeTotal(Order o) =>
    o.Total * 1.1m is var gross && gross > 1000m;
```

------------------------------------------------------------------------

## 3. Relational and Logical Patterns (C# 9)

Relational patterns compare with `<`, `<=`, `>` or `>=` against a constant. Logical patterns combine patterns with `and`, `or` and `not`. Parentheses group them.

``` csharp
static string Grade(int score) => score switch
{
    < 0 or > 100 => throw new ArgumentOutOfRangeException(nameof(score)),
    >= 85 => "HD",
    >= 75 => "D",
    >= 65 => "C",
    >= 50 => "P",
    _ => "N",
};

Console.WriteLine(Grade(78));   // Output: D
```

Arms are tested from top to bottom, and the first match wins. The ranges above do not overlap with earlier arms, so each `>=` only needs a lower bound.

``` csharp
static bool IsLetter(char ch) => ch is (>= 'a' and <= 'z') or (>= 'A' and <= 'Z');
static bool IsWeekend(DayOfWeek d) => d is DayOfWeek.Saturday or DayOfWeek.Sunday;

Console.WriteLine(IsLetter('q'));                 // Output: True
Console.WriteLine(IsWeekend(DayOfWeek.Monday));   // Output: False
```

`and`, `or` and `not` are pattern combinators, not boolean operators. `x is 1 or 2` means “x is 1, or x is 2”. Writing `x == 1 || 2` would not compile.

> **WARNING:**
>
> `not` binds tighter than `and` and `or`. So `x is not 1 or 2` means `(not 1) or 2`, which is true for every value except 1. You almost always want `x is not (1 or 2)`. Read negated patterns carefully.

------------------------------------------------------------------------

## 4. Property and Positional Patterns

### Property pattern (C# 8)

A property pattern matches properties or fields against nested patterns, inside braces. Each sub-pattern can be any pattern, so the matching nests to any depth. The pattern `{ }` with no members means “not null”.

``` csharp
static decimal Discount(Order order) => order switch
{
    { Customer.IsVip: true, Total: >= 500m } => 0.15m,          // C# 10 extended property
    { Customer: { Address.Country: "AU" }, Total: > 200m } => 0.05m,
    { Status: "Cancelled" } => 0m,
    _ => 0m,
};

var perth = new Address("Perth", "AU");
var order = new Order(1, new Customer("Ana", perth, IsVip: false), 250m, "Open");
Console.WriteLine(Discount(order));   // Output: 0.05
```

A property pattern checks for `null` first, so it never throws on a null input. A nested null property simply fails the match.

You can bind the whole matched value or any sub-value with a variable:

``` csharp
if (order is { Customer: { Name: var name, Address.City: "Perth" } } o)
    Console.WriteLine($"{name} in Perth, order {o.Id}");
// Output: Ana in Perth, order 1
```

### Positional pattern (C# 8)

A positional pattern calls `Deconstruct` and matches each out value against a sub-pattern. Records and tuples have `Deconstruct` built in. For other classes, write one.

``` csharp
static double Area(Shape s) => s switch
{
    Circle(var r) => Math.PI * r * r,
    Rectangle(var w, var h) when w == h => w * w,    // square
    Rectangle(var w, var h) => w * h,
    Triangle(var b, var h) => 0.5 * b * h,
    _ => throw new ArgumentException("Unknown shape", nameof(s)),
};

Console.WriteLine(Area(new Rectangle(3, 4)));   // Output: 12
```

### Tuple patterns

Positional patterns work on tuples too. Building a tuple on the fly is a clean way to switch on two values at once.

``` csharp
enum Light { Red, Amber, Green }

static Light Next(Light current, bool pedestrianWaiting) => (current, pedestrianWaiting) switch
{
    (Light.Green, true) => Light.Amber,
    (Light.Green, false) => Light.Green,
    (Light.Amber, _) => Light.Red,
    (Light.Red, _) => Light.Green,
    _ => throw new ArgumentOutOfRangeException(nameof(current)),
};

Console.WriteLine(Next(Light.Green, true));   // Output: Amber
```

Positional patterns depend on parameter order. Property patterns name each member. Prefer property patterns once a type has more than two or three members, because they survive reordering.

------------------------------------------------------------------------

## 5. List Patterns (C# 11)

A list pattern matches a sequence element by element, inside square brackets. It works on any type that is countable (has `Length` or `Count`) and indexable with an `int`. That includes arrays, `List<T>`, strings and spans.

The slice pattern `..` matches zero or more elements. It can appear at most once. To capture the slice into a variable, the type also needs a range indexer or a `Slice` method, which arrays, strings and spans have.

``` csharp
static string Classify(int[] values) => values switch
{
    [] => "empty",
    [var only] => $"one: {only}",
    [var first, var second] => $"pair: {first},{second}",
    [0, ..] => "starts with zero",
    [var first, .., var last] when first == last => $"bookends {first}",
    [_, .. var middle, _] => $"middle has {middle.Length}",
};

Console.WriteLine(Classify([]));               // Output: empty
Console.WriteLine(Classify([7, 3, 7]));        // Output: bookends 7
Console.WriteLine(Classify([1, 2, 3, 4]));     // Output: middle has 2
```

The final arm covers every array with three or more elements, so the compiler accepts the switch as exhaustive. A `null` array would still throw `SwitchExpressionException` at runtime. Nullable analysis warns about that if the parameter is `int[]?`.

### Parsing command arguments

List patterns shine for small parsers and command dispatch, where Python developers would use `match` with sequence patterns.

``` csharp
static string Run(string[] args) => args switch
{
    ["migrate"] => "migrating all apps",
    ["migrate", var app] => $"migrating {app}",
    ["runserver", .. var rest] => $"serving with {rest.Length} options",
    ["help" or "--help" or "-h", ..] => "usage: manage <command>",
    _ => "unknown command",
};

Console.WriteLine(Run(["migrate", "billing"]));   // Output: migrating billing
Console.WriteLine(Run(["-h"]));                   // Output: usage: manage <command>
```

Each element position accepts any pattern, so `"help" or "--help"` and relational patterns such as `> 0` work inside the brackets.

------------------------------------------------------------------------

## 6. Switch Expressions and when Guards

A switch expression (C# 8) is an expression, so it produces a value. Compare it with the `switch` statement:

| Aspect | `switch` statement | `switch` expression |
|----|----|----|
| Produces a value | No | Yes |
| Syntax | `case p: ... break;` | `p => value,` |
| Fall-through | Not allowed (except empty cases) | Not applicable |
| Default arm | `default:` | `_ =>` |
| No arm matches | Nothing happens | Throws `SwitchExpressionException` |
| Exhaustiveness warning | No | Yes (CS8509) |

### when guards

A `when` clause adds a boolean condition that patterns cannot express, such as a comparison between two bound variables or a method call. The arm matches only if the pattern matches and the guard is true.

``` csharp
static string ShippingBand(Order o) => o switch
{
    { Status: "Cancelled" } => "none",
    { Customer.Address.Country: not "AU" } => "international",
    { Total: var t } when t >= FreeShippingThreshold() => "free",
    { Customer.IsVip: true } => "priority",
    _ => "standard",
};

static decimal FreeShippingThreshold() => 150m;
```

Prefer pure patterns where possible. The compiler can reason about patterns for exhaustiveness and for unreachable arms. It treats a `when` guard as opaque, so it cannot.

### switch statements with patterns

The statement form takes the same patterns. It suits cases with side effects or several statements per branch.

``` csharp
void Handle(Shape shape)
{
    switch (shape)
    {
        case Circle { Radius: <= 0 }:
            throw new ArgumentException("Radius must be positive");
        case Circle c:
            Console.WriteLine($"circle {c.Radius}");
            break;
        case Rectangle { Width: var w, Height: var h } when w == h:
            Console.WriteLine($"square {w}");
            break;
        default:
            Console.WriteLine("other");
            break;
    }
}
```

### Order and subsumption

Arms run from top to bottom. If an earlier arm already covers every value a later arm could match, the compiler reports error CS8510 for that later arm. This catches the classic bug of a general case placed before a specific one.

``` csharp
// static string Bad(object o) => o switch
// {
//     Shape => "shape",
//     Circle => "circle",   // error CS8510: already handled by a previous arm
//     _ => "other",
// };
```

------------------------------------------------------------------------

## 7. Exhaustiveness

The compiler checks whether a switch expression covers every possible input. If it cannot prove that, it warns with CS8509 and shows an example of an unmatched value. At runtime, an unmatched input throws `SwitchExpressionException`.

``` csharp
enum PaymentStatus { Pending, Paid, Refunded }

static string Label(PaymentStatus s) => s switch
{
    PaymentStatus.Pending => "Awaiting payment",
    PaymentStatus.Paid => "Paid",
    PaymentStatus.Refunded => "Refunded",
    // warning CS8524: (PaymentStatus)3 is not covered
};
```

Covering every named enum member is not enough. A C# enum is an integer underneath, and `(PaymentStatus)3` is a legal value. The compiler therefore still warns, with CS8524 rather than CS8509. Add a `_ => throw new UnreachableException()` arm (.NET 7) to state the intent.

### Closed hierarchies

C# has no sealed union types yet. A switch over an abstract base record, such as `Shape`, always needs a `_` arm, even if you handle every subclass you wrote. Other assemblies could add more subclasses. This is the main gap compared with F#, Rust or Kotlin sealed classes.

> **TIP:**
>
> Turn on `<TreatWarningsAsErrors>` for at least CS8509 and CS8524 (or use `<WarningsAsErrors>CS8509;CS8524</WarningsAsErrors>`). Adding a new enum member then breaks the build at every switch that forgot it, which is exactly the safety net you want.

------------------------------------------------------------------------

## 8. Comparison with Python match

Python 3.10 `match` and C# patterns share many ideas. The syntax and some rules differ in ways that trip people up.

| Concept | Python | C# |
|----|----|----|
| Statement or expression | Statement only | Both (`switch` expression, `is`) |
| Literal | `case 0:` | `0 =>` |
| Capture | `case x:` (bare name captures) | `var x =>` |
| Named constant | `case Color.RED:` (dotted name required) | `Color.Red =>` or any `const` |
| Alternatives | `case 1 \| 2:` | `1 or 2 =>` |
| Negation | Not available | `not null`, `not (1 or 2)` |
| Ranges | Guard only: `case x if x > 0:` | `> 0 =>` |
| Guard | `if cond` | `when cond` |
| Class pattern | `case Point(x=0, y=y):` | `Point { X: 0, Y: var y }` |
| Positional class pattern | `__match_args__` | `Deconstruct` method |
| Sequence | `case [first, *rest]:` | `[var first, .. var rest]` |
| Mapping | `case {"type": "click"}:` | No dictionary pattern |
| Wildcard | `case _:` | `_ =>` |
| Exhaustiveness check | None at runtime; pyright with `assert_never` | Compiler warning CS8509 |
| No match | Silently does nothing | Expression throws `SwitchExpressionException` |

The biggest trap runs in the Python direction. In Python, `case MAX_SIZE:` captures into a new variable called `MAX_SIZE` and always matches. In C#, `MAX_SIZE =>` compares against the constant. C# never captures without an explicit `var` or a type.

------------------------------------------------------------------------

## 9. Summary

| Pattern | Example |
|----|----|
| Type / declaration | `x is Circle c` |
| Constant | `x is null`, `0 =>`, `"admin" =>` |
| Relational (C# 9) | `> 0`, `<= 100` |
| Logical (C# 9) | `>= 0 and < 10`, `'a' or 'b'`, `not null` |
| Property (C# 8) | `{ Status: "Open", Total: > 100m }` |
| Extended property (C# 10) | `{ Customer.Address.City: "Perth" }` |
| Positional (C# 8) | `Rectangle(var w, var h)`, `(true, _)` |
| List (C# 11) | `[]`, `[var head, ..]`, `[_, .. var mid, _]` |
| var / discard | `var x`, `_` |
| Switch expression | `x switch { p => a, _ => b }` |
| Guard | `p when cond => a` |
| Not covered | CS8509 warning, `SwitchExpressionException` at runtime |

------------------------------------------------------------------------

Back to top
