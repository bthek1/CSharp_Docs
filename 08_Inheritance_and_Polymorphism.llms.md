# Inheritance and Polymorphism

Single inheritance, virtual and override, abstract and sealed classes, base calls, method hiding, type tests and the object base class.

Author

Benedict Thekkel

## 1. Single Inheritance

A C# class inherits from exactly one base class, written after a colon. Python allows multiple inheritance with an MRO. C# does not. It covers the “mix in several contracts” case with interfaces instead (see [Interfaces](interfaces.llms.md)).

``` csharp
public class Vehicle
{
    public string Registration { get; }
    public Vehicle(string registration) => Registration = registration;
    public string Describe() => $"Vehicle {Registration}";
}

public class Truck : Vehicle
{
    public double PayloadTonnes { get; }

    public Truck(string registration, double payload) : base(registration)
        => PayloadTonnes = payload;
}

var truck = new Truck("ABC-123", 12.5);
Console.WriteLine(truck.Describe()); // Output: Vehicle ABC-123
Vehicle v = truck;                    // implicit upcast, always safe
```

The examples place type declarations next to the code that uses them, for reading. In a real `Program.cs`, top-level statements must come before all type declarations.

Constructors are not inherited. Each derived class declares its own and chains to a base constructor with `: base(...)`. If you omit it, the compiler calls the base parameterless constructor, and fails if there is none.

| Python                  | C#                               |
|-------------------------|----------------------------------|
| `class Truck(Vehicle):` | `class Truck : Vehicle`          |
| `super().__init__(reg)` | `: base(reg)` on the constructor |
| `super().describe()`    | `base.Describe()`                |
| multiple bases          | one base class, many interfaces  |

------------------------------------------------------------------------

## 2. virtual and override

In Python every method can be overridden. In C# methods are non-virtual by default. The base class must opt in with `virtual`, and the derived class must say `override`. This makes the extension points explicit and lets the runtime skip a virtual dispatch for ordinary calls.

``` csharp
public class Notifier
{
    public virtual string Send(string message) => $"LOG: {message}";
}

public class EmailNotifier : Notifier
{
    public override string Send(string message) => $"EMAIL: {message}";
}

public class SmsNotifier : Notifier
{
    public override string Send(string message) => $"SMS: {message[..Math.Min(20, message.Length)]}";
}

List<Notifier> channels = [new Notifier(), new EmailNotifier(), new SmsNotifier()];
foreach (var channel in channels)
    Console.WriteLine(channel.Send("Server restarted"));
// Output:
// LOG: Server restarted
// EMAIL: Server restarted
// SMS: Server restarted
```

The call `channel.Send` picks the method from the runtime type of the object, not the declared type `Notifier`. That is polymorphism, and it only happens for `virtual` members.

Properties, indexers and events can also be `virtual`. An `override` keeps the same signature and access level. C# 9 allows a covariant return type: an override can return a more derived type than the base method.

------------------------------------------------------------------------

## 3. Calling the Base Implementation

Use `base.Member(...)` to extend rather than replace the parent behaviour.

``` csharp
public class AuditedNotifier : EmailNotifier
{
    public List<string> Sent { get; } = [];

    public override string Send(string message)
    {
        var result = base.Send(message);   // runs EmailNotifier.Send
        Sent.Add(result);
        return result;
    }
}

var n = new AuditedNotifier();
Console.WriteLine(n.Send("hi"));   // Output: EMAIL: hi
Console.WriteLine(n.Sent.Count);   // Output: 1
```

`base` always means the direct parent. There is no MRO walk, so the target is fixed at compile time.

------------------------------------------------------------------------

## 4. Abstract Classes

An `abstract` class cannot be instantiated. An `abstract` member has no body, and every non-abstract subclass must override it. It is Python’s `ABC` plus `@abstractmethod`, enforced by the compiler instead of at instantiation time.

``` csharp
public abstract class Shape
{
    public abstract double Area();                     // must override
    public virtual string Name => GetType().Name;      // may override
    public override string ToString() => $"{Name} area={Area():F2}";
}

public class Circle(double radius) : Shape
{
    public override double Area() => Math.PI * radius * radius;
}

public class Rectangle(double width, double height) : Shape
{
    public override double Area() => width * height;
    public override string Name => "Rect";
}

Shape[] shapes = [new Circle(1), new Rectangle(2, 3)];
foreach (var s in shapes)
    Console.WriteLine(s);
// Output:
// Circle area=3.14
// Rect area=6.00
```

Choose an abstract class when subclasses share state or code. Choose an interface when unrelated types only share a contract. A class can extend one abstract class but implement many interfaces.

> **WARNING:**
>
> Do not call a virtual or abstract member from a base constructor. The base constructor runs first, so the override executes before the derived constructor has set its fields. You get default values (`0`, `null`) and subtle bugs. C# allows it without a compiler error.

------------------------------------------------------------------------

## 5. sealed

`sealed` stops further inheritance. On a class it blocks subclassing. On an `override` it stops deeper classes from overriding that member again.

``` csharp
public sealed class Money
{
    public decimal Amount { get; }
    public Money(decimal amount) => Amount = amount;
}

// public class Cash : Money { }  // error CS0509: cannot derive from sealed type

public class PushNotifier : Notifier
{
    public sealed override string Send(string message) => $"PUSH: {message}";
}
```

Sealing is a good default for classes not designed for inheritance. It documents intent, and the JIT can turn virtual calls on a sealed type into direct calls. `string` and many BCL types are sealed. Records and structs are covered in [Structs, Records and Enums](structs_records_enums.llms.md).

------------------------------------------------------------------------

## 6. new vs override

If a derived class declares a member with the same signature as a non-virtual base member, it hides that member. Mark the intent with `new` to silence warning CS0108. Hiding is not polymorphism: the declared type of the variable picks the method.

``` csharp
public class Report
{
    public string Title() => "Report";
    public virtual string Format() => "plain";
}

public class SalesReport : Report
{
    public new string Title() => "Sales Report";       // hides
    public override string Format() => "table";         // overrides
}

SalesReport sales = new();
Report asBase = sales;

Console.WriteLine(sales.Title());   // Output: Sales Report
Console.WriteLine(asBase.Title());  // Output: Report      (static type wins)
Console.WriteLine(sales.Format());  // Output: table
Console.WriteLine(asBase.Format()); // Output: table       (runtime type wins)
```

| Keyword | Dispatch decided by | Typical use |
|----|----|----|
| `override` | Runtime type of the object | Normal polymorphism |
| `new` | Compile-time type of the variable | Rare; shadowing a base member you cannot change |

> **NOTE:**
>
> If you see warning CS0108 or CS0114, you probably meant `override` and forgot `virtual` on the base, or the reverse. Reach for `new` only on purpose.

------------------------------------------------------------------------

## 7. Casting with is and as

An upcast (derived to base) is implicit. A downcast needs a check. C# gives three options.

``` csharp
Notifier channel = new EmailNotifier();

// 1. Type pattern: test and bind in one step (preferred)
if (channel is EmailNotifier email)
    Console.WriteLine(email.Send("x"));   // Output: EMAIL: x

// 2. as: returns null instead of throwing (reference and nullable types only)
SmsNotifier? sms = channel as SmsNotifier;
Console.WriteLine(sms is null);            // Output: True

// 3. Direct cast: throws InvalidCastException on failure
try
{
    var bad = (SmsNotifier)channel;
}
catch (InvalidCastException)
{
    Console.WriteLine("not an SMS notifier"); // Output: not an SMS notifier
}
```

| Form       | On failure              | Python equivalent        |
|------------|-------------------------|--------------------------|
| `x is T t` | `false`, `t` unassigned | `isinstance(x, T)`       |
| `x as T`   | `null`                  | none                     |
| `(T)x`     | `InvalidCastException`  | none; Python never casts |

`is` checks the runtime type, including subclasses, just like `isinstance`. To match the exact type, compare `x.GetType() == typeof(T)`. For `switch` on types and property patterns, see [Pattern Matching](pattern_matching.llms.md).

------------------------------------------------------------------------

## 8. The object Base Class

Every type derives from `System.Object` (alias `object`), directly or indirectly. Value types reach it through `System.ValueType`. It provides a few virtual methods that you can override.

| Member                  | Default for classes        | Python counterpart     |
|-------------------------|----------------------------|------------------------|
| `ToString()`            | Type name                  | `__str__` / `__repr__` |
| `Equals(object?)`       | Reference equality         | `__eq__`               |
| `GetHashCode()`         | Based on identity          | `__hash__`             |
| `GetType()`             | Runtime type (not virtual) | `type(x)`              |
| `ReferenceEquals(a, b)` | Static, identity test      | `a is b`               |

``` csharp
public class Sku(string code)
{
    public string Code { get; } = code;

    public override string ToString() => $"SKU({Code})";
    public override bool Equals(object? obj) => obj is Sku other && other.Code == Code;
    public override int GetHashCode() => Code.GetHashCode();
}

var a = new Sku("A1");
var b = new Sku("A1");
Console.WriteLine(a);                         // Output: SKU(A1)
Console.WriteLine(a.Equals(b));               // Output: True
Console.WriteLine(object.ReferenceEquals(a, b)); // Output: False
Console.WriteLine(a == b);                    // Output: False
```

The last line surprises Python users. `==` on a class compares references unless the class overloads the `==` operator. Overriding `Equals` does not change `==`. Always override `GetHashCode` with `Equals`, or dictionaries and sets will misbehave. Records generate all of this for you (see [Structs, Records and Enums](structs_records_enums.llms.md)).

------------------------------------------------------------------------

## 9. Summary

| Concept | Syntax |
|----|----|
| Inherit | `class Truck : Vehicle` |
| Chain constructor | `public Truck(string r) : base(r) { }` |
| Opt in to overriding | `public virtual string Send(...)` |
| Override | `public override string Send(...)` |
| Call parent | `base.Send(message)` |
| Must override | `public abstract double Area();` in an `abstract class` |
| Block inheritance | `sealed class`, `sealed override` |
| Hide (not polymorphic) | `public new string Title()` |
| Safe downcast | `if (x is EmailNotifier e)` |
| Null on failure | `x as SmsNotifier` |
| Throwing cast | `(SmsNotifier)x` |
| Root type | `object`: `ToString`, `Equals`, `GetHashCode`, `GetType` |

------------------------------------------------------------------------

Back to top
