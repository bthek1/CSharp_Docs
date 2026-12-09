# Attributes and Reflection

Built-in and custom attributes, reading types at runtime with reflection, its costs and its limits under trimming and Native AOT, and source generators as the compile-time alternative.

Author

Benedict Thekkel

## 1. What attributes are

An **attribute** attaches metadata to code: a class, method, property, parameter, assembly and so on. It goes in square brackets above the target. The compiler stores it in the assembly metadata. It does nothing on its own. Something must read it: the compiler, an analyzer, a source generator, or runtime code using reflection.

``` csharp
[Obsolete("Use CalculateTotalAsync instead")]
public decimal CalculateTotal(Order order) => order.Lines.Sum(l => l.Price);
```

This looks like a Python decorator, but it works very differently:

| Python decorator | C# attribute |
|----|----|
| A function that runs at import time | Passive metadata, no code runs by itself |
| Can wrap or replace the function | Cannot change behaviour directly |
| Arguments can be any expression | Arguments must be compile-time constants, `typeof(...)`, enums or arrays of these |
| Read by calling code | Read by compiler, tools or reflection |

So `[Authorize]` in ASP.NET Core or `[Required]` in data annotations work because the framework looks for them with reflection (or generated code), not because the attribute runs.

Syntax rules:

- The class name ends in `Attribute`. You may drop the suffix when applying it: `[Obsolete]` means `ObsoleteAttribute`.
- Positional arguments map to constructor parameters. Named arguments set public properties: `[Obsolete("msg", DiagnosticId = "APP001")]`.
- Stack several in one bracket or in separate brackets: `[Serializable, DebuggerDisplay("{Name}")]`.
- Use a target prefix when the default target is ambiguous: `[assembly: InternalsVisibleTo("Shop.Tests")]`, `[return: NotNull]`, `[field: NonSerialized]`.

------------------------------------------------------------------------

## 2. Built-in attributes worth knowing

### Obsolete

Marks an API as deprecated. Callers get a compiler warning. Pass `true` as the second argument to make it an error.

``` csharp
public class PaymentGateway
{
    [Obsolete("Use ChargeAsync. Charge will be removed in v3.", error: false)]
    public void Charge(decimal amount) { }

    public Task ChargeAsync(decimal amount) => Task.CompletedTask;
}

new PaymentGateway().Charge(10m);
// warning CS0618: 'PaymentGateway.Charge(decimal)' is obsolete: 'Use ChargeAsync. Charge will be removed in v3.'
```

### Serializable

`[Serializable]` marked a type for the old `BinaryFormatter`. `BinaryFormatter` is removed in .NET 9 because it was a security hole. Modern serializers (`System.Text.Json`, protobuf) ignore `[Serializable]`. You will see it in older code. Do not add it to new code.

### Conditional

`[Conditional("SYMBOL")]` on a `void` method tells the compiler to **remove every call** to it unless the symbol is defined at the call site. The method itself stays. `Debug.WriteLine` and `Debug.Assert` work this way, so they vanish from Release builds.

``` csharp
using System.Diagnostics;

public static class DebugLog
{
    [Conditional("DEBUG")]
    public static void Log(string message) => Console.WriteLine($"[debug] {message}");
}

DebugLog.Log($"Loaded {CountOrders()} orders");
// Debug build: prints the message
// Release build: the whole call is removed, so CountOrders() is not even evaluated
```

### Caller info attributes

These fill optional parameters at compile time with information about the caller. They cost nothing at runtime.

``` csharp
using System.Runtime.CompilerServices;

static void Log(
    string message,
    [CallerMemberName] string member = "",
    [CallerFilePath] string file = "",
    [CallerLineNumber] int line = 0)
{
    Console.WriteLine($"{Path.GetFileName(file)}:{line} {member}: {message}");
}

void SaveOrder() => Log("saving");
SaveOrder();
// Output: Program.cs:14 SaveOrder: saving
```

The classic use is `INotifyPropertyChanged` in UI code, where `[CallerMemberName]` supplies the property name:

``` csharp
private string _status = "";
public string Status
{
    get => _status;
    set { _status = value; OnPropertyChanged(); }   // passes "Status" automatically
}

protected void OnPropertyChanged([CallerMemberName] string? name = null)
    => PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(name));
```

C# 10 added `[CallerArgumentExpression]`. It captures the source text of another argument. Guard helpers use it to name the failing argument:

``` csharp
static void Require(bool condition,
    [CallerArgumentExpression(nameof(condition))] string? expression = null)
{
    if (!condition) throw new ArgumentException($"Requirement failed: {expression}");
}

int quantity = -3;
Require(quantity > 0);
// ArgumentException: Requirement failed: quantity > 0
```

### Others you will meet

| Attribute | Purpose |
|----|----|
| `[Flags]` | Enum values are bit flags; changes `ToString()` output |
| `[DebuggerDisplay("{Name} ({Id})")]` | Text the debugger shows for an object |
| `[NotNullWhen(true)]`, `[MaybeNull]` | Nullable analysis hints. See [Nullable Reference Types](nullable_reference_types.llms.md) |
| `[JsonPropertyName("first_name")]` | `System.Text.Json` property name |
| `[Required]`, `[MaxLength(50)]` | Data annotation validation, used by ASP.NET Core and EF Core |
| `[Fact]`, `[Theory]` | xUnit tests. See [Projects and Packages](projects_and_packages.llms.md) |
| `[MethodImpl(MethodImplOptions.AggressiveInlining)]` | JIT hint |
| `[Experimental("ID")]` (C# 12) | Callers get an error unless they opt in |

------------------------------------------------------------------------

## 3. Custom attributes and AttributeUsage

A custom attribute is a class that derives from `System.Attribute`. `[AttributeUsage]` on it says where it may be applied, whether it can repeat, and whether subclasses inherit it.

``` csharp
[AttributeUsage(AttributeTargets.Property, AllowMultiple = false, Inherited = true)]
public sealed class CsvColumnAttribute(string name) : Attribute
{
    public string Name { get; } = name;
    public int Order { get; init; }
}

public class Customer
{
    [CsvColumn("customer_id", Order = 0)]
    public int Id { get; set; }

    [CsvColumn("full_name", Order = 1)]
    public string Name { get; set; } = "";

    public string InternalNotes { get; set; } = "";   // no attribute: not exported
}
```

| `AttributeUsage` option | Meaning |
|----|----|
| `AttributeTargets` (first argument) | Where it may appear: `Class`, `Method`, `Property`, `Parameter`, `Assembly`; combine them with bitwise OR |
| `AllowMultiple` | May appear more than once on the same target (default `false`) |
| `Inherited` | Visible on derived classes or overriding members (default `true`) |

C# 11 allows **generic attributes**. They replace the old `[Something(typeof(T))]` pattern with a type-safe argument:

``` csharp
[AttributeUsage(AttributeTargets.Class)]
public sealed class ValidatorAttribute<TValidator> : Attribute where TValidator : class { }

[Validator<CustomerValidator>]
public class Customer { }
```

Seal attribute classes. It makes lookup slightly faster and there is rarely a reason to inherit from one.

------------------------------------------------------------------------

## 4. Reflection basics: Type and members

**Reflection** inspects and uses types at runtime. The entry point is `System.Type`. You get one with `typeof(T)` at compile time or `obj.GetType()` at runtime. It is the C# equivalent of Python’s `type()`, `inspect`, `getattr` and `__annotations__`, but with full static type information.

``` csharp
Type type = typeof(Customer);

Console.WriteLine(type.FullName);          // Customer (namespace-qualified if it has one)
Console.WriteLine(type.IsClass);           // True
Console.WriteLine(type.BaseType?.Name);    // Object

foreach (var prop in type.GetProperties())
    Console.WriteLine($"{prop.Name}: {prop.PropertyType.Name}");
// Output:
// Id: Int32
// Name: String
// InternalNotes: String
```

By default, `GetProperties()` returns public instance and static properties. Pass `BindingFlags` to change that:

``` csharp
using System.Reflection;

var privateFields = type.GetFields(BindingFlags.NonPublic | BindingFlags.Instance);
```

Read and write values, and call methods, through the member objects:

``` csharp
var customer = new Customer { Id = 7, Name = "Ada" };

PropertyInfo nameProp = typeof(Customer).GetProperty(nameof(Customer.Name))!;
Console.WriteLine(nameProp.GetValue(customer));   // Ada
nameProp.SetValue(customer, "Ada Lovelace");

MethodInfo toUpper = typeof(string).GetMethod(nameof(string.ToUpper), Type.EmptyTypes)!;
Console.WriteLine(toUpper.Invoke("hello", null)); // HELLO
```

Read attributes with `GetCustomAttribute<T>()`. This is how the CSV example from section 3 becomes a working exporter:

``` csharp
static string ToCsvHeader<T>()
{
    var columns = typeof(T).GetProperties()
        .Select(p => p.GetCustomAttribute<CsvColumnAttribute>())
        .OfType<CsvColumnAttribute>()
        .OrderBy(a => a.Order)
        .Select(a => a.Name);
    return string.Join(",", columns);
}

Console.WriteLine(ToCsvHeader<Customer>());
// Output: customer_id,full_name
```

Generic types are visible too: `typeof(List<>)` is the open generic type, and `MakeGenericType` closes it at runtime.

``` csharp
Type openList = typeof(List<>);
Type intList = openList.MakeGenericType(typeof(int));
Console.WriteLine(intList);   // System.Collections.Generic.List`1[System.Int32]
```

------------------------------------------------------------------------

## 5. Creating objects: Activator

`Activator.CreateInstance` builds an object from a `Type` at runtime. Plugin loaders and older DI containers use it.

``` csharp
public interface IExporter { string Export(); }
public sealed class JsonExporter : IExporter { public string Export() => "{}"; }
public sealed class CsvExporter : IExporter { public string Export() => "a,b"; }

string configured = "CsvExporter";   // e.g. from config
Type exporterType = typeof(IExporter).Assembly.GetTypes()
    .Single(t => t.Name == configured && typeof(IExporter).IsAssignableFrom(t));

var exporter = (IExporter)Activator.CreateInstance(exporterType)!;
Console.WriteLine(exporter.Export());
// Output: a,b
```

With constructor arguments, use `Activator.CreateInstance(type, arg1, arg2)`. With a generic type parameter and a `new()` constraint, `new T()` is simpler and type-safe. See [Generics](generics.llms.md).

In application code, prefer dependency injection over `Activator`. Register the implementations in `IServiceCollection` and let the container build them. `ActivatorUtilities.CreateInstance` in `Microsoft.Extensions.DependencyInjection` mixes both: it fills constructor parameters from the container.

------------------------------------------------------------------------

## 6. Costs, trimming and AOT limits

### Runtime cost

Reflection is much slower than direct code. Looking up a member by name searches metadata. `MethodInfo.Invoke` boxes arguments into an `object[]`, checks types, and catches and wraps exceptions in `TargetInvocationException`.

Mitigations:

- Look up `PropertyInfo` and `MethodInfo` once and cache them, for example in a static field or a `ConcurrentDictionary<Type, ...>`.
- Turn a `MethodInfo` into a typed delegate with `CreateDelegate`. After that, calls cost the same as a normal delegate call.
- .NET 8 added `MethodInvoker` and `ConstructorInvoker`, which are faster than `Invoke` for repeated calls.

``` csharp
MethodInfo method = typeof(Order).GetMethod(nameof(Order.Total))!;
var total = method.CreateDelegate<Func<Order, decimal>>();   // one-time cost
decimal value = total(order);                               // fast from here on
```

### Trimming and Native AOT

Python always has the full interpreter and every module available at runtime. .NET can **trim** an app: the linker removes types and members that static analysis says are never used. **Native AOT** (ahead-of-time compilation, .NET 7 onwards) goes further. It compiles to a single native binary with no JIT. Both give smaller, faster-starting apps. That matters for containers, CLI tools and serverless.

Reflection breaks the analysis. If code finds a type by a string name, the trimmer cannot know it is needed and may remove it. At runtime you get `null` or `MissingMethodException`. Native AOT also cannot create new generic instantiations or emit code at runtime, so `MakeGenericType` on value types and `System.Reflection.Emit` may fail.

The toolchain warns you. Enable the analyzers in the project file:

``` xml
<PropertyGroup>
  <PublishAot>true</PublishAot>          <!-- also turns on trim and AOT analyzers -->
</PropertyGroup>
```

Annotate APIs so callers know what they need:

``` csharp
using System.Diagnostics.CodeAnalysis;

// Tells the trimmer to keep public properties on whatever type is passed in
static void PrintProperties(
    [DynamicallyAccessedMembers(DynamicallyAccessedMemberTypes.PublicProperties)] Type type)
{
    foreach (var p in type.GetProperties())
        Console.WriteLine(p.Name);
}

// Marks a method as unsafe for trimming; callers get warning IL2026
[RequiresUnreferencedCode("Loads exporter types by name")]
static IExporter LoadExporter(string typeName) => /* ... */ null!;
```

> **WARNING:**
>
> A trimmed or AOT app can pass every test in Debug and then fail in production, because the test run used the untrimmed JIT build. Treat trim and AOT warnings (IL2xxx, IL3xxx) as errors, and test the published binary.

------------------------------------------------------------------------

## 7. Source generators: the modern alternative

A **source generator** is a compiler plugin. It runs during the build, inspects your code (including attributes), and adds new C# source files to the compilation. The generated code is plain C#. It needs no reflection at runtime, so it is fast, trim-safe and AOT-safe. You can step into it in the debugger.

The usual pattern: you put an attribute on your code, and a generator writes the code that reflection would otherwise have done at runtime.

`System.Text.Json` is the standard example. With reflection, the serializer inspects your type on first use. With the generator, the inspection happens at compile time:

``` csharp
using System.Text.Json;
using System.Text.Json.Serialization;

public record Invoice(int Number, string Customer, decimal Total);

[JsonSerializable(typeof(Invoice))]
internal partial class AppJsonContext : JsonSerializerContext { }

var invoice = new Invoice(1001, "Contoso", 250.00m);
string json = JsonSerializer.Serialize(invoice, AppJsonContext.Default.Invoice);
Console.WriteLine(json);
// Output: {"Number":1001,"Customer":"Contoso","Total":250.00}
```

The class is `partial`. The generator writes the other half of `AppJsonContext` with hand-tuned serialization code for `Invoice`.

Other built-in generators:

| Attribute | Generates | Replaces |
|----|----|----|
| `[JsonSerializable]` | JSON serialization code | Reflection-based `JsonSerializer` |
| `[LoggerMessage]` | High-performance logging methods | `logger.LogInformation` with boxing |
| `[GeneratedRegex]` (.NET 7) | A compiled regex as C# source | `new Regex(..., RegexOptions.Compiled)` at startup |
| `[LibraryImport]` (.NET 7) | P/Invoke marshalling code | `[DllImport]` runtime marshalling |
| Options validation, configuration binding (.NET 8) | Binding code for `IOptions<T>` | Reflection-based binder |

``` csharp
using System.Text.RegularExpressions;

public static partial class Validators
{
    [GeneratedRegex(@"^[A-Z]{3}-\d{4}$")]
    public static partial Regex OrderCode();
}

Console.WriteLine(Validators.OrderCode().IsMatch("ABC-1234"));
// Output: True
```

C# 13 extends `partial` to properties, which generators use the same way.

Writing your own generator means a separate project that references `Microsoft.CodeAnalysis.CSharp` and implements `IIncrementalGenerator`. It is a bigger topic than this notebook. Reach for it when you would otherwise write reflection that runs on a hot path or must work under AOT.

> **TIP:**
>
> Choose in this order: plain code or generics first, then a source generator, then reflection. Reflection is still fine for one-off tooling, tests, and startup-only code that never needs trimming.

------------------------------------------------------------------------

## 8. Summary

| Syntax | Meaning |
|----|----|
| `[Name(args, Prop = value)]` | Apply an attribute |
| `[assembly: ...]`, `[return: ...]` | Attribute target prefix |
| `[Obsolete("msg", true)]` | Deprecation warning or error |
| `[Conditional("DEBUG")]` | Remove calls unless symbol defined |
| `[CallerMemberName]`, `[CallerLineNumber]` | Caller info, filled at compile time |
| `[CallerArgumentExpression(nameof(x))]` | C# 10: source text of an argument |
| `class XAttribute : Attribute` | Custom attribute |
| `[AttributeUsage(AttributeTargets.Property)]` | Restrict attribute targets |
| `class XAttribute<T> : Attribute` | C# 11: generic attribute |
| `typeof(T)`, `obj.GetType()` | Get a `Type` |
| `type.GetProperties()`, `GetMethod(name)` | Inspect members |
| `prop.GetValue(obj)`, `method.Invoke(obj, args)` | Use members dynamically |
| `member.GetCustomAttribute<T>()` | Read an attribute |
| `Activator.CreateInstance(type)` | Create an object from a `Type` |
| `method.CreateDelegate<TDelegate>()` | Cache reflection as a fast delegate |
| `[DynamicallyAccessedMembers]`, `[RequiresUnreferencedCode]` | Trimming annotations |
| `<PublishAot>true</PublishAot>` | Native AOT publish |
| `[JsonSerializable]`, `[GeneratedRegex]`, `[LoggerMessage]` | Source-generator attributes |

------------------------------------------------------------------------

Back to top
