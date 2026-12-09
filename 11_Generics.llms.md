# Generics

Generic classes and methods, constraints, generic math, variance, and how .NET generics differ from Java and Python.

Author

Benedict Thekkel

## 1. Why Generics Exist

A generic type takes type parameters. You write the code once and the compiler checks it for each concrete type.

Before generics (C# 1), collections such as `ArrayList` stored `object`. Every read needed a cast. Every `int` was boxed onto the heap. Generics (C# 2) fixed both problems: you get compile-time type safety and no boxing for value types.

``` csharp
using System.Collections;

var old = new ArrayList { 1, 2, 3 };
int first = (int)old[0]!;      // cast needed, boxing on every Add

var modern = new List<int> { 1, 2, 3 };
int head = modern[0];          // no cast, no boxing
```

In Python, `list[int]` is a hint for the type checker. In C#, `List<int>` is a real, distinct runtime type. That difference drives most of this notebook.

------------------------------------------------------------------------

## 2. Generic Classes and Interfaces

Declare type parameters in angle brackets after the type name. By convention, a single parameter is `T`. Multiple parameters get descriptive names with a `T` prefix, such as `TKey` and `TValue`.

``` csharp
public class Result<T>
{
    public bool IsSuccess { get; }
    public T? Value { get; }
    public string? Error { get; }

    private Result(bool ok, T? value, string? error) =>
        (IsSuccess, Value, Error) = (ok, value, error);

    public static Result<T> Ok(T value) => new(true, value, null);
    public static Result<T> Fail(string error) => new(false, default, error);
}

public interface IRepository<TEntity, TKey>
{
    TEntity? Find(TKey id);
    void Add(TEntity entity);
}

var r = Result<int>.Ok(42);
Console.WriteLine(r.Value);   // Output: 42
```

### `default` and `default(T)`

`default` gives the zero value for any type: `null` for reference types, `0` for `int`, all fields zeroed for a struct. You need it because the compiler cannot know which of these `T` is.

``` csharp
T FirstOrDefault<T>(IList<T> items) => items.Count > 0 ? items[0] : default!;
```

### Static members are per closed type

Each closed type, such as `Cache<int>` and `Cache<string>`, gets its own copy of static fields. This is a common trick for per-type caches.

``` csharp
public static class TypeName<T>
{
    public static readonly string Value = typeof(T).Name;
}

Console.WriteLine(TypeName<int>.Value);     // Output: Int32
Console.WriteLine(TypeName<string>.Value);  // Output: String
```

------------------------------------------------------------------------

## 3. Generic Methods and Type Inference

A method can have its own type parameters, inside a generic or non-generic class.

``` csharp
public static class Util
{
    public static void Swap<T>(ref T a, ref T b) => (a, b) = (b, a);

    public static TOut[] MapAll<TIn, TOut>(TIn[] items, Func<TIn, TOut> map)
    {
        var result = new TOut[items.Length];
        for (int i = 0; i < items.Length; i++) result[i] = map(items[i]);
        return result;
    }
}

int x = 1, y = 2;
Util.Swap(ref x, ref y);                       // T inferred as int
string[] labels = Util.MapAll(new[] { 1, 2 }, n => $"#{n}");
Console.WriteLine(string.Join(",", labels));   // Output: #1,#2
```

### What inference can and cannot do

The compiler infers type arguments from the method arguments only. It never infers from the return type or from the variable you assign to.

| Situation | Inferred? |
|----|----|
| `Swap(ref x, ref y)` with `int` args | Yes |
| `MapAll(ints, n => n.ToString())` | Yes, `TOut` comes from the lambda body |
| `T Parse<T>(string s)` called as `int n = Parse("1")` | No, write `Parse<int>("1")` |
| Some parameters inferable, some not | No partial inference, give all or none |

``` csharp
static T Parse<T>(string s) where T : IParsable<T> => T.Parse(s, null);

int n = Parse<int>("123");   // explicit type argument required
```

------------------------------------------------------------------------

## 4. Constraints

Without constraints, the compiler only lets you treat `T` as `object`. A `where` clause promises more about `T`, which unlocks members and operations.

| Constraint | Meaning | Unlocks |
|----|----|----|
| `where T : class` | Reference type (non-nullable in a nullable context) | `null` comparisons, `as` |
| `where T : class?` | Reference type, nullable allowed | Same |
| `where T : struct` | Non-nullable value type | `T?` means `Nullable<T>` |
| `where T : notnull` | Any non-nullable type | Safe as a dictionary key |
| `where T : unmanaged` | Struct with no reference fields, recursively | Pointers, `sizeof(T)`, `stackalloc` |
| `where T : new()` | Has a public parameterless constructor | `new T()` |
| `where T : BaseClass` | Is or derives from `BaseClass` | Base class members |
| `where T : IComparable<T>` | Implements the interface | Interface members |
| `where T : U` | `T` is or derives from another parameter `U` | Conversions to `U` |
| `allows ref struct` (C# 13) | `T` may be a ref struct such as `Span<T>` | Generic code over spans |

Combine constraints with commas. Order matters. At most one primary constraint comes first: `class`, `struct`, `notnull`, `unmanaged` or a base class. Interfaces come next. `new()` comes last.

``` csharp
public abstract class Entity
{
    public int Id { get; set; }
}

public class Customer : Entity
{
    public string Name { get; set; } = "";
}

public class InMemoryRepo<T> where T : Entity, new()
{
    private readonly Dictionary<int, T> _rows = new();

    public T Create(int id)
    {
        var entity = new T { Id = id };   // new() and Entity both used here
        _rows[id] = entity;
        return entity;
    }
}

var repo = new InMemoryRepo<Customer>();
Console.WriteLine(repo.Create(7).Id);     // Output: 7
```

### A constraint with an interface

``` csharp
static T Max<T>(IEnumerable<T> items) where T : IComparable<T>
{
    using var e = items.GetEnumerator();
    if (!e.MoveNext()) throw new InvalidOperationException("Empty");
    T best = e.Current;
    while (e.MoveNext())
        if (e.Current.CompareTo(best) > 0) best = e.Current;
    return best;
}

Console.WriteLine(Max(new[] { 3, 9, 4 }));         // Output: 9
Console.WriteLine(Max(new[] { "pear", "apple" })); // Output: pear
```

The closest Python equivalent is `TypeVar("T", bound=SupportsLessThan)`. The difference: Python checks the bound only in mypy or pyright. C# rejects a bad call at compile time, always.

------------------------------------------------------------------------

## 5. Generic Math (C# 11 / .NET 7)

C# 11 added static abstract members in interfaces. .NET 7 used them to put operators on interfaces such as `INumber<T>`. You can now write one numeric algorithm for `int`, `double`, `decimal` and others.

``` csharp
using System.Numerics;

static T Sum<T>(IEnumerable<T> values) where T : INumber<T>
{
    T total = T.Zero;
    foreach (var v in values) total += v;
    return total;
}

Console.WriteLine(Sum(new[] { 1, 2, 3 }));         // Output: 6
Console.WriteLine(Sum(new[] { 1.5m, 2.25m }));     // Output: 3.75
```

`T.Zero` is a static member called on a type parameter. That only works because `INumber<T>` declares it as `static abstract`. Smaller interfaces exist too, such as `IAdditionOperators<TSelf, TOther, TResult>`, if you need only one operator.

------------------------------------------------------------------------

## 6. Covariance and Contravariance

Variance answers one question: if `Dog` derives from `Animal`, can you use a `Thing<Dog>` where a `Thing<Animal>` is expected, or the other way round?

C# allows variance only on interface and delegate type parameters. You mark it with `out` or `in`.

| Keyword | Name | Rule | Allowed direction | Example |
|----|----|----|----|----|
| `out T` | Covariant | `T` only comes out (return values) | `I<Dog>` to `I<Animal>` | `IEnumerable<out T>`, `Func<out TResult>` |
| `in T` | Contravariant | `T` only goes in (parameters) | `I<Animal>` to `I<Dog>` | `IComparer<in T>`, `Action<in T>` |
| none | Invariant | `T` goes both ways | Exact match only | `List<T>`, `IList<T>` |

``` csharp
public class Animal { public string Name { get; init; } = ""; }
public class Dog : Animal { }

IEnumerable<Dog> dogs = new List<Dog> { new() { Name = "Rex" } };
IEnumerable<Animal> animals = dogs;   // covariance: read-only, so safe

Action<Animal> printAnimal = a => Console.WriteLine(a.Name);
Action<Dog> printDog = printAnimal;   // contravariance: it accepts any Animal, so any Dog is fine
printDog(new Dog { Name = "Fido" });  // Output: Fido

// List<Animal> list = new List<Dog>();   // error: List<T> is invariant
```

### Why `List<T>` must be invariant

If `List<Dog>` converted to `List<Animal>`, you could call `Add(new Cat())` on it. The underlying list would then hold a cat. `IEnumerable<T>` has no `Add`, so `T` only flows out and covariance is safe.

### Declaring your own variant interface

``` csharp
public interface IProducer<out T> { T Produce(); }
public interface IConsumer<in T> { void Consume(T item); }
```

The compiler checks the positions. Using an `out T` as a method parameter is a compile error.

> **WARNING:**
>
> Arrays are covariant for historical reasons: `object[] items = new string[1];` compiles. Then `items[0] = 42;` throws `ArrayTypeMismatchException` at runtime. Prefer `IReadOnlyList<T>` or `IEnumerable<T>` when you want a safe covariant view.

Variance applies only to reference types. `IEnumerable<int>` does not convert to `IEnumerable<object>`, because that would need boxing of each element.

------------------------------------------------------------------------

## 7. Reified Generics: .NET vs Java vs Python

.NET generics are **reified**. The runtime knows the real type arguments. Java uses **type erasure**: `List<String>` becomes plain `List` after compiling. Python type hints are ignored at runtime unless a library inspects them.

| Feature | C# / .NET | Java | Python typing |
|----|----|----|----|
| Type args at runtime | Yes, `typeof(T)` works | No, erased | Only as annotation objects |
| `List<int>` with primitives | Yes, no boxing | No, needs `List<Integer>` | Not applicable |
| `new T()` | Yes, with `new()` constraint | No | `cls()` if you pass the class |
| `x is List<string>` | Yes, exact check | No, only `List` | `isinstance(x, list[str])` raises `TypeError` |
| Overload on `Foo<A>` vs `Foo<B>` | Yes | No, same erasure | Not applicable |
| Enforcement | Compiler and runtime | Compiler only | Static checker only |

``` csharp
static string Describe<T>() => typeof(T).Name;

object data = new List<string>();
Console.WriteLine(data is List<string>);   // Output: True
Console.WriteLine(data is List<int>);      // Output: False
Console.WriteLine(Describe<DateTime>());   // Output: DateTime
```

### How the JIT handles it

For value type arguments, the JIT compiles a specialised copy of the code for each one. `List<int>` and `List<double>` each get their own native code, so there is no boxing. For reference type arguments, the JIT shares one copy, because all references have the same size. This gives C++ template speed for structs without template code bloat for classes.

> **TIP:**
>
> Reification is why generic code over structs is fast in .NET. A `Dictionary<int, int>` stores raw integers. The Python and Java equivalents store a pointer to a boxed object per entry.

------------------------------------------------------------------------

## 8. Summary

| Syntax                       | Meaning                                     |
|------------------------------|---------------------------------------------|
| `class Box<T>`               | Generic class                               |
| `T Get<T>(...)`              | Generic method                              |
| `Get<int>(...)`              | Explicit type argument                      |
| `default` / `default(T)`     | Zero value of `T`                           |
| `where T : class` / `struct` | Reference / value type constraint           |
| `where T : notnull`          | Non-nullable type                           |
| `where T : unmanaged`        | Blittable struct                            |
| `where T : new()`            | Parameterless constructor, allows `new T()` |
| `where T : Base, IFoo`       | Base class and interface constraints        |
| `where T : INumber<T>`       | Generic math (C# 11)                        |
| `interface I<out T>`         | Covariant: `I<Derived>` to `I<Base>`        |
| `interface I<in T>`          | Contravariant: `I<Base>` to `I<Derived>`    |
| `typeof(T)`                  | Runtime type of the argument (reified)      |

Next: [Delegates, Lambdas and Events](delegates_lambdas_events.llms.md).

------------------------------------------------------------------------

Back to top
