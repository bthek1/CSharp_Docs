# Structs, Records and Enums

Value types versus reference types, readonly structs, records with value equality and `with` expressions, and enums including `[Flags]`.

Author

Benedict Thekkel

## 1. Value Types vs Reference Types

Python has one kind of object: every variable holds a reference. C# has two kinds of type, and the difference changes how assignment works.

A `class` is a reference type. The variable holds a pointer to an object on the heap, so assignment shares the object. A `struct` is a value type. The variable holds the data itself, so assignment copies every field.

``` csharp
public class PointClass { public int X; }
public struct PointStruct { public int X; }

var c1 = new PointClass { X = 1 };
var c2 = c1;          // copies the reference
c2.X = 99;
Console.WriteLine(c1.X); // Output: 99

var s1 = new PointStruct { X = 1 };
var s2 = s1;          // copies the value
s2.X = 99;
Console.WriteLine(s1.X); // Output: 1
```

|  | `class` | `struct` |
|----|----|----|
| Kind | Reference type | Value type |
| Assignment copies | The reference | All fields |
| Can be `null` | Yes | No (use `Nullable<T>`, written `T?`) |
| Inheritance | Yes | No; can implement interfaces |
| Default `==` | Reference equality | Not defined unless you overload it |
| Default `Equals` | Reference equality | Field-by-field (can be slow; override it) |
| Typical size | Any | Small, ideally 16 bytes or less |

The examples place type declarations next to the code that uses them, for reading. In a real `Program.cs`, top-level statements must come before all type declarations.

`int`, `double`, `bool`, `DateTime`, `decimal` and `Guid` are all structs. That is why they cannot be `null` without `?`.

------------------------------------------------------------------------

## 2. Structs

Use a struct for a small value that is defined by its data and copied freely, such as a coordinate, a money amount or a measurement. Structs avoid a heap allocation per instance, which matters in large arrays and hot loops.

``` csharp
public struct GeoPoint
{
    public double Lat { get; set; }
    public double Lon { get; set; }

    public GeoPoint(double lat, double lon)
    {
        Lat = lat;
        Lon = lon;
    }

    public override string ToString() => $"({Lat}, {Lon})";
}

var sydney = new GeoPoint(-33.87, 151.21);
GeoPoint empty = default;          // all fields zeroed

Console.WriteLine(sydney);         // Output: (-33.87, 151.21)
Console.WriteLine(empty);          // Output: (0, 0)
```

Every struct has a zeroed `default` value, even if you define constructors. Arrays of structs start as zeroed values, not `null`. C# 10 and later allow a parameterless struct constructor and field initializers, but `default(GeoPoint)` and `new GeoPoint[5]` still skip them.

> **WARNING:**
>
> A mutable struct copies silently. Reading a struct from a `List<T>` indexer, a property or a `foreach` variable gives you a copy, so changing it does not change the original. `list[0].Lat = 5;` does not even compile (CS1612). Make structs immutable to avoid the whole problem.

------------------------------------------------------------------------

## 3. readonly struct

`readonly struct` (C# 7.2) forces every field to be `readonly`, so the value can never change after construction. The compiler can then pass it by reference without defensive copies.

``` csharp
public readonly struct Money
{
    public decimal Amount { get; }
    public string Currency { get; }

    public Money(decimal amount, string currency)
    {
        Amount = amount;
        Currency = currency;
    }

    public Money Add(Money other) =>
        other.Currency == Currency
            ? new Money(Amount + other.Amount, Currency)
            : throw new InvalidOperationException("Currency mismatch");

    public override string ToString() => $"{Amount:F2} {Currency}";
}

var total = new Money(10m, "AUD").Add(new Money(5.5m, "AUD"));
Console.WriteLine(total); // Output: 15.50 AUD
```

“Changes” return a new value, like Python’s frozen dataclass with `dataclasses.replace`. In practice, a `readonly record struct` (section 5) is usually shorter.

------------------------------------------------------------------------

## 4. Records

A `record` (C# 9) is a class built for data. From a one-line declaration, the compiler generates:

- public `init` properties from the positional parameters,
- a constructor and a `Deconstruct` method,
- value-based `Equals`, `GetHashCode`, `==` and `!=`,
- a readable `ToString`,
- support for `with` expressions.

It is the C# answer to `@dataclass(frozen=True)`.

``` csharp
public record Customer(string Email, string Name);

var a = new Customer("ada@example.com", "Ada");
var b = new Customer("ada@example.com", "Ada");

Console.WriteLine(a);                     // Output: Customer { Email = ada@example.com, Name = Ada }
Console.WriteLine(a == b);                // Output: True  (value equality)
Console.WriteLine(object.ReferenceEquals(a, b)); // Output: False

var (email, name) = a;                    // positional deconstruction
Console.WriteLine(name);                  // Output: Ada
```

Records can have a body with extra members, validation and computed properties. They can inherit from other records, but not from classes.

``` csharp
public record Order(string Id, decimal Subtotal)
{
    public decimal Gst => Subtotal * 0.10m;
    public decimal Total => Subtotal + Gst;
}

public record PriorityOrder(string Id, decimal Subtotal, int Level) : Order(Id, Subtotal);

Console.WriteLine(new Order("o1", 100m).Total); // Output: 110.00
```

| Feature | `class` | `record` (class) |
|----|----|----|
| Kind | Reference | Reference |
| `==` | Same object | Same type and same property values |
| `ToString` | Type name | `Name { Prop = value, ... }` |
| Positional syntax | C# 12 primary ctor, no properties | Generates public properties |
| `with` | No | Yes |

------------------------------------------------------------------------

## 5. record struct

`record struct` (C# 10) applies the record features to a value type. Plain `record struct` positional properties are mutable (`get; set;`). Add `readonly` to make them `init` only. `readonly record struct` is a good default for small immutable values.

``` csharp
public readonly record struct Coordinate(double X, double Y)
{
    public double Length => Math.Sqrt(X * X + Y * Y);
}

var p = new Coordinate(3, 4);
Console.WriteLine(p);         // Output: Coordinate { X = 3, Y = 4 }
Console.WriteLine(p.Length);  // Output: 5
Console.WriteLine(p == new Coordinate(3, 4)); // Output: True

public record struct Counter(string Name, int Value);

var c = new Counter("hits", 1);
c.Value++;                    // allowed: plain record struct is mutable
Console.WriteLine(c.Value);   // Output: 2
```

| Declaration               | Kind      | Positional properties |
|---------------------------|-----------|-----------------------|
| `record` / `record class` | Reference | `get; init;`          |
| `record struct`           | Value     | `get; set;`           |
| `readonly record struct`  | Value     | `get; init;`          |

------------------------------------------------------------------------

## 6. Value Equality and with Expressions

Record equality compares the runtime type and every field. For a field that holds a reference type, it uses that type’s own `Equals`. That catch matters for collections.

``` csharp
public record Team(string Name, List<string> Members);

var t1 = new Team("ops", ["ada"]);
var t2 = new Team("ops", ["ada"]);
Console.WriteLine(t1 == t2); // Output: False  (two different List objects)
```

`List<T>` uses reference equality, so two equal-looking teams are not equal. Use an immutable collection with value semantics you control, or override `Equals` in the record. Records are also only shallowly immutable: `t1.Members.Add("bob")` still works.

### with expressions

A `with` expression makes a copy with some properties changed. The original stays untouched. It is Python’s `dataclasses.replace`.

``` csharp
public record Config(string Env, int Workers, bool Debug);

var prod = new Config("prod", 8, false);
var staging = prod with { Env = "staging", Debug = true };

Console.WriteLine(staging); // Output: Config { Env = staging, Workers = 8, Debug = True }
Console.WriteLine(prod.Env); // Output: prod
```

`with` makes a shallow copy. Both records share any referenced objects such as lists. It works on records, structs and anonymous types (C# 10).

> **TIP:**
>
> Use records for DTOs, API payloads, events, messages and configuration snapshots. Use classes for entities with identity and behaviour, for example an EF Core entity whose identity is its primary key, not its field values.

------------------------------------------------------------------------

## 7. Enums

An `enum` is a named set of integer constants. The underlying type is `int` by default. Unlike Python’s `Enum`, C# enum values are plain numbers at run time, with no methods or extra data attached.

``` csharp
public enum OrderStatus
{
    Pending,        // 0
    Paid,           // 1
    Shipped = 10,
    Cancelled,      // 11
}

var status = OrderStatus.Paid;
Console.WriteLine(status);                    // Output: Paid
Console.WriteLine((int)status);               // Output: 1
Console.WriteLine((OrderStatus)10);           // Output: Shipped

var parsed = Enum.Parse<OrderStatus>("Cancelled");
bool ok = Enum.TryParse("Refunded", out OrderStatus missing);
Console.WriteLine(ok);                        // Output: False

foreach (var s in Enum.GetValues<OrderStatus>())
    Console.Write($"{s} ");
// Output: Pending Paid Shipped Cancelled

string label = status switch
{
    OrderStatus.Pending => "Awaiting payment",
    OrderStatus.Paid => "Preparing",
    _ => "Other",
};
```

> **WARNING:**
>
> Any integer can be cast to an enum, even one with no named member: `(OrderStatus)42` is legal and prints `42`. Validate input with `Enum.IsDefined`, and always give a `switch` over an enum a `_` default arm.

To attach data or behaviour to each case, use a `switch` expression, an extension method, or a small class hierarchy instead. See [Pattern Matching](pattern_matching.llms.md).

------------------------------------------------------------------------

## 8. \[Flags\] Enums

A `[Flags]` enum represents a set of options packed into one integer. Give each member a distinct power of two, then combine them with bitwise operators. It matches Python’s `enum.Flag`.

``` csharp
[Flags]
public enum Permission
{
    None    = 0,
    Read    = 1 << 0,   // 1
    Write   = 1 << 1,   // 2
    Delete  = 1 << 2,   // 4
    Admin   = Read | Write | Delete,
}

var perms = Permission.Read | Permission.Write;
Console.WriteLine(perms);                              // Output: Read, Write
Console.WriteLine(perms.HasFlag(Permission.Write));    // Output: True
Console.WriteLine((perms & Permission.Delete) != 0);   // Output: False

perms |= Permission.Delete;    // add
perms &= ~Permission.Write;    // remove
Console.WriteLine(perms);      // Output: Read, Delete
Console.WriteLine(Permission.Admin); // Output: Admin
```

The `[Flags]` attribute mainly changes `ToString` and `Parse`, so combined values print as a comma list. The bitwise logic works without it, but the attribute documents intent. Always define `None = 0`, because `default` is `0`.

------------------------------------------------------------------------

## 9. Choosing a Type

| Need | Use |
|----|----|
| Entity with identity, behaviour, mutable state | `class` |
| Immutable data compared by value (DTO, event) | `record` |
| Small immutable value, many instances | `readonly record struct` |
| Small value with custom layout or hand-written members | `readonly struct` |
| Fixed set of named choices | `enum` |
| Combinable options | `[Flags] enum` |

------------------------------------------------------------------------

## 10. Summary

| Concept | Syntax |
|----|----|
| Struct | `public struct GeoPoint { ... }` |
| Immutable struct | `public readonly struct Money { ... }` |
| Default value | `default`, `default(GeoPoint)` |
| Record (C# 9) | `public record Customer(string Email, string Name);` |
| Record struct (C# 10) | `public readonly record struct Coordinate(double X, double Y);` |
| Value equality | `a == b` on records |
| Copy with changes | `prod with { Env = "staging" }` |
| Deconstruct | `var (email, name) = customer;` |
| Enum | `public enum OrderStatus { Pending, Paid }` |
| Enum to int / back | `(int)status`, `(OrderStatus)10` |
| Parse | `Enum.Parse<OrderStatus>("Paid")`, `Enum.TryParse` |
| Flags | `[Flags]`, bitwise OR to combine, `HasFlag`, `&= ~x` |

------------------------------------------------------------------------

Back to top
