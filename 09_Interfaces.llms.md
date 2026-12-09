# Interfaces

Interface contracts, default interface methods, explicit implementation, static abstract members and the common BCL interfaces.

Author

Benedict Thekkel

## 1. Interfaces as Contracts

An interface lists members that a type promises to provide. It holds no instance state. A class can implement many interfaces but extend only one class, so interfaces are how C# composes behaviour.

The closest Python equivalent is `typing.Protocol`, but with one big difference. A Python protocol is structural: any object with the right methods matches. A C# interface is nominal: the type must declare `: IInterface` explicitly, or it does not match.

``` csharp
public interface IPaymentGateway
{
    string Name { get; }
    bool Charge(string customerId, decimal amount);
}

public class StripeGateway : IPaymentGateway
{
    public string Name => "Stripe";
    public bool Charge(string customerId, decimal amount) => amount > 0;
}

public class CheckoutService(IPaymentGateway gateway)
{
    public string Pay(string customer, decimal amount) =>
        gateway.Charge(customer, amount) ? $"Paid via {gateway.Name}" : "Declined";
}

var checkout = new CheckoutService(new StripeGateway());
Console.WriteLine(checkout.Pay("cus_42", 19.99m)); // Output: Paid via Stripe
```

The examples place type declarations next to the code that uses them, for reading. In a real `Program.cs`, top-level statements must come before all type declarations.

Interface members are `public` by default. Names start with `I` by convention. Code that depends on `IPaymentGateway` rather than `StripeGateway` is easy to test with a fake, which is why ASP.NET Core dependency injection is built around interfaces.

| Python                         | C#                                        |
|--------------------------------|-------------------------------------------|
| `class Gateway(Protocol): ...` | `interface IPaymentGateway { ... }`       |
| Structural match               | Nominal: must declare `: IPaymentGateway` |
| `ABC` with abstract methods    | Abstract class, or an interface           |
| Multiple inheritance           | One base class plus many interfaces       |

------------------------------------------------------------------------

## 2. Implementing Several Interfaces

A type lists its base class first, then any number of interfaces. Interfaces can also extend other interfaces.

``` csharp
public interface IReadable { string Read(); }
public interface IWritable { void Write(string text); }
public interface IStorage : IReadable, IWritable { }

public class MemoryStorage : IStorage
{
    private string _data = "";
    public string Read() => _data;
    public void Write(string text) => _data += text;
}

IStorage store = new MemoryStorage();
store.Write("hello ");
store.Write("world");

IReadable reader = store;
Console.WriteLine(reader.Read()); // Output: hello world
```

Accepting the narrowest interface a method needs (`IReadable` instead of `MemoryStorage`) keeps callers flexible. This is the same advice as typing a Python parameter as `Iterable` rather than `list`.

------------------------------------------------------------------------

## 3. Default Interface Methods (C# 8)

Since C# 8, an interface member can have a body. The main purpose is to add a member to a published interface without breaking every existing implementation.

``` csharp
public interface IGreeter
{
    string Name { get; }
    string Greet() => $"Hello, {Name}";   // default implementation
}

public class FormalGreeter : IGreeter
{
    public string Name => "Dr Smith";
    public string Greet() => $"Good morning, {Name}";
}

public class CasualGreeter : IGreeter
{
    public string Name => "Sam";
}

IGreeter[] greeters = [new FormalGreeter(), new CasualGreeter()];
foreach (var g in greeters)
    Console.WriteLine(g.Greet());
// Output:
// Good morning, Dr Smith
// Hello, Sam
```

> **WARNING:**
>
> A default method is only reachable through the interface type. `new CasualGreeter().Greet()` does not compile, because `CasualGreeter` itself has no `Greet` member. Cast to `IGreeter` first. Default methods are not a mixin mechanism, and they cannot access instance fields because interfaces have none.

------------------------------------------------------------------------

## 4. Explicit Implementation

Sometimes two interfaces declare the same member, or a member should be hidden from the class’s public surface. Explicit implementation prefixes the member with the interface name. Such members have no access modifier and are callable only through the interface.

``` csharp
public interface IMetricExport { string Export(); }
public interface ICsvExport { string Export(); }

public class SalesReport : IMetricExport, ICsvExport
{
    string IMetricExport.Export() => "sales_total 1200";
    string ICsvExport.Export() => "region,total\nAU,1200";
}

var report = new SalesReport();
// report.Export();                      // error CS1061: no public Export
Console.WriteLine(((IMetricExport)report).Export()); // Output: sales_total 1200

ICsvExport csv = report;
Console.WriteLine(csv.Export().Split('\n')[0]);       // Output: region,total
```

The BCL uses this a lot. For example, `List<T>` implements the non-generic `IList.Add(object)` explicitly, so you only see the typed `Add(T)` in normal use.

------------------------------------------------------------------------

## 5. Static Abstract Members (C# 11)

C# 11 lets an interface require static members, including operators. A generic method can then call those static members on its type parameter. This powers .NET 7+ generic math (`INumber<T>`), where one `Sum` works for `int`, `double` and `decimal`.

``` csharp
public interface ITextParsable<TSelf> where TSelf : ITextParsable<TSelf>
{
    static abstract TSelf Parse(string text);
}

public readonly record struct Celsius(double Value) : ITextParsable<Celsius>
{
    public static Celsius Parse(string text) => new(double.Parse(text.TrimEnd('C')));
}

static T ParseAll<T>(string raw) where T : ITextParsable<T> => T.Parse(raw);

Console.WriteLine(ParseAll<Celsius>("21.5C")); // Output: Celsius { Value = 21.5 }
```

The real BCL already has `IParsable<TSelf>` and `INumber<TSelf>`. The example defines its own interface only to show the shape. Constraints and generic math are covered in [Generics](generics.llms.md).

------------------------------------------------------------------------

## 6. `IEnumerable<T>`

`IEnumerable<T>` is the contract for “can be iterated”. It is Python’s iterable protocol (`__iter__`). `foreach` and all of LINQ work on it. The easy way to implement it is an iterator method with `yield return`, the twin of a Python generator.

``` csharp
public class Countdown(int start) : IEnumerable<int>
{
    public IEnumerator<int> GetEnumerator()
    {
        for (int i = start; i > 0; i--)
            yield return i;
    }

    System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator()
        => GetEnumerator();   // explicit non-generic version, required by the interface
}

foreach (var n in new Countdown(3))
    Console.Write($"{n} ");
// Output: 3 2 1
```

Notice the explicit implementation from section 4. `IEnumerable<T>` extends the old non-generic `IEnumerable`, so you implement both and forward one to the other. Like a Python generator, the iterator runs lazily, one step per `MoveNext`. See [LINQ](linq.llms.md) for querying sequences.

------------------------------------------------------------------------

## 7. IDisposable

`IDisposable` has one method, `Dispose()`, which releases resources such as file handles, sockets and database connections. The `using` statement calls it for you, even when an exception is thrown. It is the C# version of a Python `with` block.

``` csharp
public sealed class TempFile : IDisposable
{
    public string Path { get; } = System.IO.Path.GetTempFileName();

    public void Dispose()
    {
        File.Delete(Path);
        Console.WriteLine("deleted");
    }
}

using (var tmp = new TempFile())
{
    File.WriteAllText(tmp.Path, "data");
    Console.WriteLine(File.Exists(tmp.Path)); // Output: True
}
// Output: deleted

using var log = new StreamWriter("app.log");  // C# 8: disposed at end of scope
log.WriteLine("started");
```

| Python                   | C#                                     |
|--------------------------|----------------------------------------|
| `with open(p) as f:`     | `using (var f = File.OpenRead(p)) { }` |
| `__enter__` / `__exit__` | constructor / `Dispose()`              |
| `async with`             | `await using` with `IAsyncDisposable`  |

The garbage collector frees memory but does not call `Dispose`. Forgetting `using` leaks the handle until a finalizer runs, if one exists at all.

------------------------------------------------------------------------

## 8. `IComparable<T>` and `IEquatable<T>`

`IComparable<T>` defines a natural sort order through `CompareTo`. It returns a negative number, zero, or a positive number. `List<T>.Sort()`, `Array.Sort` and `SortedSet<T>` use it. It plays the role of Python’s `__lt__`.

`IEquatable<T>` defines typed equality through `Equals(T)`. Collections such as `Dictionary<TKey, TValue>` and `HashSet<T>` prefer it because it avoids boxing for structs. Implement it together with `Equals(object)` and `GetHashCode`.

``` csharp
public sealed class Version3(int major, int minor, int patch)
    : IComparable<Version3>, IEquatable<Version3>
{
    public int Major { get; } = major;
    public int Minor { get; } = minor;
    public int Patch { get; } = patch;

    public int CompareTo(Version3? other)
    {
        if (other is null) return 1;
        return (Major, Minor, Patch).CompareTo((other.Major, other.Minor, other.Patch));
    }

    public bool Equals(Version3? other) => other is not null && CompareTo(other) == 0;
    public override bool Equals(object? obj) => Equals(obj as Version3);
    public override int GetHashCode() => HashCode.Combine(Major, Minor, Patch);
    public override string ToString() => $"{Major}.{Minor}.{Patch}";
}

List<Version3> versions = [new(1, 10, 0), new(1, 2, 3), new(0, 9, 9)];
versions.Sort();
Console.WriteLine(string.Join(" ", versions));            // Output: 0.9.9 1.2.3 1.10.0
Console.WriteLine(new Version3(1, 2, 3).Equals(new Version3(1, 2, 3))); // Output: True
```

> **TIP:**
>
> Comparing tuples, as `CompareTo` does above, is a short way to get lexicographic ordering. For one-off sorts, skip `IComparable<T>` and pass a key to LINQ’s `OrderBy`, or a `Comparison<T>` lambda to `Sort`. Records give you `IEquatable<T>` for free (see [Structs, Records and Enums](structs_records_enums.llms.md)).

------------------------------------------------------------------------

## 9. Summary

| Concept | Syntax |
|----|----|
| Declare | `public interface IPaymentGateway { bool Charge(...); }` |
| Implement | `class StripeGateway : IPaymentGateway` |
| Several | `class X : BaseClass, IReadable, IWritable` |
| Default method (C# 8) | `string Greet() => $"Hello, {Name}";` in the interface |
| Explicit impl | `string ICsvExport.Export() => ...;` |
| Static abstract (C# 11) | `static abstract TSelf Parse(string s);` |
| Iterable | `IEnumerable<T>` + `yield return` |
| Cleanup | `IDisposable` + `using` |
| Ordering | `IComparable<T>.CompareTo` |
| Typed equality | `IEquatable<T>.Equals` + `GetHashCode` |

------------------------------------------------------------------------

Back to top
