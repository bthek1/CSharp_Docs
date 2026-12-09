# Classes and Objects

Fields, properties, constructors, primary constructors, static members, access modifiers and object initializers.

Author

Benedict Thekkel

## 1. Anatomy of a Class

A C# class declares its state and behaviour up front. Python adds attributes at run time in `__init__`. C# fixes every member at compile time, so the compiler knows the shape of each object.

``` csharp
public class Invoice
{
    private readonly List<decimal> _lines = [];   // field

    public string Number { get; }                  // property
    public decimal Total => _lines.Sum();          // computed property

    public Invoice(string number)                  // constructor
    {
        Number = number;
    }

    public void AddLine(decimal amount) => _lines.Add(amount); // method
}

var invoice = new Invoice("INV-001");
invoice.AddLine(120m);
invoice.AddLine(30m);
Console.WriteLine($"{invoice.Number}: {invoice.Total}");
// Output: INV-001: 150
```

| Python                       | C#                                   |
|------------------------------|--------------------------------------|
| `class Invoice:`             | `public class Invoice`               |
| `def __init__(self, number)` | `public Invoice(string number)`      |
| `self.number`                | `this.Number`, usually just `Number` |
| `Invoice("INV-001")`         | `new Invoice("INV-001")`             |
| `@property`                  | `public decimal Total => ...;`       |

The examples place type declarations next to the code that uses them, for reading. In a real `Program.cs`, top-level statements must come before all type declarations.

Classes are reference types. Assigning an object to a new variable copies the reference, not the object, exactly as in Python. For value-type alternatives, see [Structs, Records and Enums](structs_records_enums.llms.md).

------------------------------------------------------------------------

## 2. Fields

A field is a variable stored in the object. By convention fields are `private`, named `_camelCase`, and hidden behind properties.

``` csharp
public class RateLimiter
{
    private int _count;                       // defaults to 0
    private readonly int _limit;              // set only in a constructor or initializer
    private const int DefaultLimit = 100;     // compile-time constant, implicitly static

    public RateLimiter(int? limit = null) => _limit = limit ?? DefaultLimit;

    public bool TryAcquire() => ++_count <= _limit;
}

var limiter = new RateLimiter(2);
Console.WriteLine(limiter.TryAcquire()); // Output: True
Console.WriteLine(limiter.TryAcquire()); // Output: True
Console.WriteLine(limiter.TryAcquire()); // Output: False
```

| Modifier | Meaning |
|----|----|
| `readonly` | Assign once, in the declaration or a constructor |
| `const` | Compile-time literal value, baked into callers; implicitly `static` |
| `static readonly` | One value per type, computed at run time |

Fields get default values (`0`, `false`, `null`) automatically. Local variables do not; the compiler rejects reading an unassigned local.

------------------------------------------------------------------------

## 3. Properties

A property looks like a field to the caller but runs accessor methods. It is the C# answer to Python’s `@property`, and it is the default way to expose state.

### Auto-properties

When the accessors have no logic, the compiler generates the backing field for you.

``` csharp
public class Customer
{
    public string Name { get; set; } = "";       // read and write
    public DateTime CreatedAt { get; } = DateTime.UtcNow; // read-only
    public int LoginCount { get; private set; }  // public read, private write

    public void RecordLogin() => LoginCount++;
}
```

### Full properties with logic

Write the accessors yourself to validate or compute. `value` is the implicit parameter of `set`.

``` csharp
public class Thermostat
{
    private double _target;

    public double Target
    {
        get => _target;
        set
        {
            if (value is < 5 or > 30)
                throw new ArgumentOutOfRangeException(nameof(value));
            _target = value;
        }
    }
}
```

C# 13 (preview in .NET 9) adds the `field` keyword, which refers to the generated backing field inside an accessor. It became a full feature in C# 14, so on .NET 8/9 keep writing the explicit field.

### init and required

`init` (C# 9) allows assignment only during object creation. `required` (C# 11) forces the caller to set the member. Together they give you immutable objects with named arguments, without a long constructor.

``` csharp
public class SmtpSettings
{
    public required string Host { get; init; }
    public int Port { get; init; } = 587;
    public bool UseTls { get; init; } = true;
}

var smtp = new SmtpSettings { Host = "smtp.example.com", Port = 465 };
// smtp.Port = 25;                  // error CS8852: init-only property
// var bad = new SmtpSettings();    // error CS9035: required member 'Host' not set
Console.WriteLine($"{smtp.Host}:{smtp.Port}"); // Output: smtp.example.com:465
```

| Accessor | Who can assign | When |
|----|----|----|
| `get;` only | Constructor | During construction |
| `get; set;` | Anyone | Any time |
| `get; private set;` | The class itself | Any time |
| `get; init;` | Anyone | Only in an object initializer or constructor |
| `required ... get; init;` | Caller must | Object initializer |

------------------------------------------------------------------------

## 4. Constructors

A constructor has the class name and no return type. You can overload constructors and chain them with `this(...)`.

``` csharp
public class Connection
{
    public string Host { get; }
    public int Port { get; }

    public Connection(string host, int port)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(host);
        Host = host;
        Port = port;
    }

    public Connection(string host) : this(host, 5432) { }
}

var db = new Connection("localhost");
Console.WriteLine($"{db.Host}:{db.Port}"); // Output: localhost:5432
```

If you write no constructor, the compiler adds a public parameterless one. As soon as you write any constructor, that default one disappears.

Field initializers run before the constructor body, in declaration order. A `static` constructor runs once per type, before first use.

``` csharp
public class Registry
{
    public static readonly DateTime LoadedAt;
    static Registry() => LoadedAt = DateTime.UtcNow;
}
```

Optional parameters (`int port = 5432`) often replace a chain of overloads. Python users will find that style familiar. See [Methods](methods.llms.md).

------------------------------------------------------------------------

## 5. Primary Constructors (C# 12)

C# 12 lets any class declare constructor parameters on the class line. The parameters are in scope across the whole class body. This removes the “assign every argument to a field” boilerplate, which is common with dependency injection.

``` csharp
public class OrderService(IOrderRepository repo, ILogger<OrderService> logger)
{
    public Order Get(int id)
    {
        logger.LogInformation("Loading order {Id}", id);
        return repo.Find(id) ?? throw new KeyNotFoundException($"Order {id}");
    }
}
```

The parameters are not properties and not fields you declared. The compiler captures them in hidden fields only when a member uses them. To expose one, assign it to a property:

``` csharp
public class Product(string sku, decimal price)
{
    public string Sku { get; } = sku;
    public decimal Price { get; } = price;

    public Product(string sku) : this(sku, 0m) { }   // other constructors must call the primary one
}

var p = new Product("SKU-1", 9.95m);
Console.WriteLine($"{p.Sku} {p.Price}"); // Output: SKU-1 9.95
```

> **WARNING:**
>
> Primary constructor parameters in a class are mutable and are not `readonly`. A method can reassign `repo` by mistake. Also, if you both copy a parameter into a property and use the parameter elsewhere, you get two separate copies of the state. The compiler warns about this (CS9124). Records behave differently: their primary constructor generates public properties, see [Structs, Records and Enums](structs_records_enums.llms.md).

------------------------------------------------------------------------

## 6. Static Members and Static Classes

A `static` member belongs to the type, not to an instance. Python’s `@staticmethod`, `@classmethod` and class attributes all map to `static`.

``` csharp
public class Temperature
{
    public static int InstancesCreated { get; private set; }
    public double Celsius { get; }

    private Temperature(double celsius)
    {
        Celsius = celsius;
        InstancesCreated++;
    }

    public static Temperature FromFahrenheit(double f) => new((f - 32) * 5 / 9);
}

var t = Temperature.FromFahrenheit(212);
Console.WriteLine(t.Celsius);                     // Output: 100
Console.WriteLine(Temperature.InstancesCreated);  // Output: 1
```

A `static class` cannot be instantiated and holds only static members. Use it for helpers and extension methods. It replaces a Python module of free functions, because C# has no top-level functions outside the entry file.

``` csharp
public static class Slug
{
    public static string From(string title) =>
        title.Trim().ToLowerInvariant().Replace(' ', '-');
}

Console.WriteLine(Slug.From(" Hello World ")); // Output: hello-world
```

Static state is shared by every thread. Treat mutable static fields with the same care as module-level globals in Python.

------------------------------------------------------------------------

## 7. Access Modifiers

Python has naming conventions (`_private`). C# enforces access at compile time.

| Modifier | Visible to |
|----|----|
| `public` | Everyone |
| `private` | The containing type only (default for members) |
| `protected` | The type and its subclasses |
| `internal` | Code in the same assembly (project); default for top-level types |
| `protected internal` | Same assembly, or subclasses anywhere |
| `private protected` | Subclasses in the same assembly |
| `file` (C# 11) | The same source file (types only) |

``` csharp
public class Account
{
    public string Id { get; } = Guid.NewGuid().ToString();
    internal decimal Balance { get; private set; }
    private readonly List<string> _audit = [];

    public void Deposit(decimal amount)
    {
        Balance += amount;
        Log($"deposit {amount}");
    }

    private void Log(string entry) => _audit.Add(entry);
}
```

Start with the narrowest access that works. `internal` is the useful middle ground: it is public inside your project but hidden from other projects that reference it. See [Projects and Packages](projects_and_packages.llms.md).

------------------------------------------------------------------------

## 8. Object Initializers

An object initializer sets accessible properties right after the constructor runs, in one expression. It is how you set `init` and `required` properties.

``` csharp
public class EmailMessage
{
    public required string To { get; init; }
    public string Subject { get; init; } = "";
    public List<string> Cc { get; } = [];
}

var msg = new EmailMessage
{
    To = "ops@example.com",
    Subject = "Disk alert",
    Cc = { "oncall@example.com" },   // calls Add on the existing list
};

Console.WriteLine($"{msg.To} {msg.Cc.Count}"); // Output: ops@example.com 1
```

The target-typed `new()` (C# 9) drops the repeated type name when the type is already known.

``` csharp
EmailMessage alert = new() { To = "dev@example.com" };
Dictionary<string, int> counts = new();
```

> **TIP:**
>
> Prefer `required` + `init` with an object initializer for data-heavy types such as settings and DTOs. Prefer a constructor (or primary constructor) when the object must check invariants across several values, or needs services injected.

------------------------------------------------------------------------

## 9. Summary

| Concept | Syntax |
|----|----|
| Class | `public class Invoice { ... }` |
| Private field | `private readonly int _limit;` |
| Auto-property | `public string Name { get; set; }` |
| Computed property | `public decimal Total => _lines.Sum();` |
| Init-only / required | `public required string Host { get; init; }` |
| Constructor chain | `public Connection(string h) : this(h, 5432) { }` |
| Primary constructor (C# 12) | `public class OrderService(IRepo repo) { ... }` |
| Static member | `public static Temperature FromFahrenheit(double f)` |
| Static class | `public static class Slug { ... }` |
| Access | `public`, `private`, `protected`, `internal`, `file` |
| Object initializer | `new EmailMessage { To = "a@b.c" }` |
| Target-typed new | `EmailMessage m = new() { ... };` |

------------------------------------------------------------------------

Back to top
