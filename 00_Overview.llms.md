# C# and .NET Overview

What C# is, how .NET runs it, and how to build and run your first program.

Author

Benedict Thekkel

## 1. What C# Is

C# is a statically typed, garbage-collected, object-oriented language from Microsoft. It first shipped in 2002 with .NET Framework 1.0. It now also has strong functional features: lambdas, LINQ, records, pattern matching and immutable data.

The compiler (Roslyn) checks every type at build time. Python checks types only if you run mypy or pyright. In C#, a type error stops the build.

C# versions ship with .NET versions. Each SDK sets a default language version from the target framework.

| C# version | .NET version | Released | Notable features |
|----|----|----|----|
| C# 10 | .NET 6 (LTS) | Nov 2021 | Global usings, file-scoped namespaces |
| C# 11 | .NET 7 | Nov 2022 | Raw string literals, `required` members, list patterns |
| C# 12 | .NET 8 (LTS) | Nov 2023 | Primary constructors, collection expressions |
| C# 13 | .NET 9 | Nov 2024 | `params` collections, new `Lock` type |
| C# 14 | .NET 10 (LTS) | Nov 2025 | Extension members, `field` keyword |

LTS (Long Term Support) releases get three years of patches. The odd releases are STS (Standard Term Support). These notebooks target C# 12 and 13 on .NET 8 and 9.

``` csharp
// A small taste: a record, a collection expression and LINQ.
List<Order> orders = [new("Ada", 120m), new("Linus", 45m), new("Ada", 30m)];

var totals = orders
    .GroupBy(o => o.Customer)
    .Select(g => $"{g.Key}: {g.Sum(o => o.Total)}");

Console.WriteLine(string.Join(", ", totals));
// Output: Ada: 150, Linus: 45

record Order(string Customer, decimal Total);
```

------------------------------------------------------------------------

## 2. .NET Runtimes

“Running C#” means running .NET IL (see section 3) on some runtime. Several runtimes exist. You will meet their names in docs and Stack Overflow answers, so it helps to know which is which.

| Runtime | Platforms | Status | Where you meet it |
|----|----|----|----|
| .NET Framework 4.x | Windows only | Maintained, no new features | Legacy ASP.NET, WinForms, WPF apps |
| Modern .NET (5, 6, 7, 8, 9, 10) | Windows, Linux, macOS | Active | New servers, CLIs, cloud, containers |
| Mono | Many, incl. mobile and WebAssembly | Merged into the modern .NET repo | Older Xamarin apps, Unity’s Mono backend |
| Unity IL2CPP | iOS, consoles, WebGL, others | Active (Unity) | Unity games that cannot JIT |
| NativeAOT | Windows, Linux, macOS | Active (.NET 7+) | Small, fast-start CLIs and services |

Modern .NET was called “.NET Core” until version 3.1. Microsoft dropped “Core” at .NET 5 to mark it as the single future platform. If an article says “.NET Core”, read it as modern .NET.

Unity IL2CPP takes the compiled IL, converts it to C++, then compiles that with a native toolchain. It exists because iOS and consoles forbid generating machine code at runtime. Unity also lags the newest C# version, so check Unity’s docs for what it supports.

NativeAOT compiles your app to one native executable at publish time. It has no JIT, so startup is fast and memory is low. The cost is that reflection and runtime code generation are limited. Some libraries do not work with it.

``` csharp
// The same code runs on any of these runtimes.
// RuntimeInformation tells you which one you are on.
using System.Runtime.InteropServices;

Console.WriteLine(RuntimeInformation.FrameworkDescription);
Console.WriteLine(RuntimeInformation.OSDescription);
// Output (example): .NET 9.0.0
// Output (example): Ubuntu 24.04 LTS
```

------------------------------------------------------------------------

## 3. IL and the JIT

The C# compiler does not produce machine code. It produces IL (Intermediate Language, also called CIL or MSIL) inside a `.dll` file. That file is an “assembly”. It also holds metadata: every type, method and attribute, which is what reflection reads.

At runtime the JIT (Just-In-Time compiler, called RyuJIT) turns each method’s IL into machine code the first time it runs. This is the main difference from CPython, which interprets bytecode in a loop.

Modern .NET uses tiered compilation:

1.  Tier 0 compiles a method fast with few optimisations, so startup is quick.
2.  The runtime counts calls. A hot method gets recompiled at tier 1 with full optimisations.
3.  Dynamic PGO (Profile-Guided Optimisation, on by default since .NET 8) uses data collected while running, such as which types really reach a virtual call, to optimise further.

| Step | Python (CPython) | C# (.NET) |
|----|----|----|
| Source to intermediate form | `.py` to `.pyc` bytecode | `.cs` to IL in a `.dll` |
| When | On import | At build time (`dotnet build`) |
| Execution | Bytecode interpreter | JIT to native code, per method |
| Ahead-of-time option | None in CPython | ReadyToRun, NativeAOT |

``` csharp
// The JIT makes hot loops run at native speed.
// This loop compiles to a tight machine-code loop after tiering up.
long Sum(int[] values)
{
    long total = 0;
    foreach (var v in values) total += v;
    return total;
}

var data = Enumerable.Range(1, 1_000_000).ToArray();
Console.WriteLine(Sum(data));
// Output: 500000500000
```

------------------------------------------------------------------------

## 4. The dotnet CLI

The `dotnet` command is the single entry point for the SDK. It plays the role that `uv`, `python` and `pytest` play together in a Python project.

| Task | Command | Python equivalent |
|----|----|----|
| Create a console app | `dotnet new console -n Inventory` | `uv init inventory` |
| List templates | `dotnet new list` | none |
| Restore packages | `dotnet restore` (runs automatically) | `uv sync` |
| Build | `dotnet build` | none (no build step) |
| Run | `dotnet run` | `uv run python main.py` |
| Test | `dotnet test` | `uv run pytest` |
| Add a package | `dotnet add package Serilog` | `uv add structlog` |
| Publish for deploy | `dotnet publish -c Release` | build a wheel or image |
| Show SDKs | `dotnet --list-sdks` | `uv python list` |

A typical first session looks like this:

``` bash
dotnet new console -n Inventory
cd Inventory
dotnet add package Humanizer
dotnet run
```

`dotnet run` restores packages, builds, then runs. The build output goes to `bin/Debug/net9.0/`. Intermediate files go to `obj/`. Add both folders to `.gitignore` (`dotnet new gitignore` writes a full one).

`dotnet test` needs a test project. Create one with `dotnet new xunit -n Inventory.Tests`. Solutions, test projects and NuGet are covered in [Projects and Packages](projects_and_packages.llms.md).

``` csharp
// After `dotnet add package Humanizer`, the package is usable at once.
using Humanizer;

Console.WriteLine("order_line_item".Humanize());
Console.WriteLine(TimeSpan.FromMinutes(90).Humanize());
// Output: Order line item
// Output: 1 hour
```

------------------------------------------------------------------------

## 5. Project Files (.csproj)

Every C# project has one `.csproj` file. It is MSBuild XML. It plays the role of `pyproject.toml`: target runtime, compiler settings and dependencies.

Modern projects are “SDK-style”. They are short because the SDK supplies the defaults. Every `.cs` file under the project folder compiles automatically. You do not list source files.

``` xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net9.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Humanizer" Version="2.14.1" />
  </ItemGroup>

</Project>
```

| Property | Meaning |
|----|----|
| `Sdk="Microsoft.NET.Sdk"` | Plain SDK. Web apps use `Microsoft.NET.Sdk.Web`. |
| `OutputType` | `Exe` for an app, `Library` (the default) for a `.dll`. |
| `TargetFramework` | Which .NET to build for: `net8.0`, `net9.0`. Sets the default C# version. |
| `ImplicitUsings` | Adds common `using` lines for you (C# 10). |
| `Nullable` | Turns on nullable reference type warnings. See [Nullable Reference Types](nullable_reference_types.llms.md). |
| `PackageReference` | A NuGet dependency, added by `dotnet add package`. |
| `LangVersion` | Overrides the C# version. Rarely needed. |

With `ImplicitUsings` on, a console app gets `System`, `System.IO`, `System.Collections.Generic`, `System.Linq`, `System.Net.Http`, `System.Threading` and `System.Threading.Tasks` without writing them. That is why the examples here rarely start with `using` lines.

``` csharp
// No `using System.Linq;` needed: ImplicitUsings supplies it.
int[] scores = [72, 88, 95];
Console.WriteLine(scores.Average());
// Output: 85
```

------------------------------------------------------------------------

## 6. Top-Level Statements vs Main

Before C# 9, every program needed a class with a static `Main` method. That is still the real entry point. C# 9 added top-level statements: you write code at the top of one file, and the compiler wraps it in a generated class and `Main` method for you.

The classic form:

``` csharp
namespace Inventory;

public static class Program
{
    public static int Main(string[] args)
    {
        Console.WriteLine($"Got {args.Length} arguments");
        return 0; // exit code
    }
}
```

The same program with top-level statements:

``` csharp
Console.WriteLine($"Got {args.Length} arguments");
return 0;
```

Rules for top-level statements:

- Only one file in a project may have them. It is the entry point.
- `args` is available as an implicit `string[]`.
- `return` with an `int` sets the exit code.
- `await` works directly; the compiler makes `Main` async for you.
- Types (classes, records) must come after the statements in that file.

`Main` can have these shapes. Pick by need, not habit.

| Signature                                    | Use when                |
|----------------------------------------------|-------------------------|
| `static void Main()`                         | No args, no exit code   |
| `static int Main(string[] args)`             | You return an exit code |
| `static async Task Main(string[] args)`      | You `await` at the top  |
| `static async Task<int> Main(string[] args)` | Both                    |

> **TIP:**
>
> Use top-level statements for apps and scripts. In a library there is no entry point, so neither form applies. The ASP.NET Core templates also use top-level statements in `Program.cs`.

------------------------------------------------------------------------

## 7. Hello World Walk-Through

Create the project:

``` bash
dotnet new console -n Greeter
cd Greeter
```

The template writes `Greeter.csproj` (as in section 5) and a one-line `Program.cs`:

``` csharp
Console.WriteLine("Hello, World!");
// Output: Hello, World!
```

`Console` is the class `System.Console`. `WriteLine` is a static method on it. The `System` namespace comes from implicit usings.

Now grow it into something with input, a method and a type:

``` csharp
// Program.cs
var name = args.Length > 0 ? args[0] : "World";
var greeting = BuildGreeting(name, DateTime.Now.Hour);
Console.WriteLine(greeting);

static string BuildGreeting(string name, int hour)
{
    var period = hour < 12 ? "morning" : "afternoon";
    return $"Good {period}, {name}!";
}
```

Run it with an argument. Arguments after `--` go to your program, not to `dotnet`:

``` bash
dotnet run -- Ada
# Output (before noon): Good morning, Ada!
```

Line by line:

1.  `var name = ...` declares a local. The compiler infers `string` from the right side.
2.  `args[0]` reads the first command-line argument.
3.  `BuildGreeting` is a local function declared after the statements. `static` means it cannot capture locals by accident.
4.  `$"..."` is an interpolated string, like a Python f-string.

------------------------------------------------------------------------

## 8. Running C# Snippets

C# has no built-in REPL as central as Python’s. You have four practical options.

| Option | Command | Best for |
|----|----|----|
| A console project | `dotnet new console` then `dotnet run` | Anything real |
| File-based app (.NET 10) | `dotnet run app.cs` | A single-file script |
| dotnet-script | `dotnet script app.csx` | Scripts on .NET 8 and 9 |
| C# REPL | `csharprepl` (community tool) | Quick experiments |

### File-based apps (.NET 10)

From the .NET 10 SDK, `dotnet run` takes a single `.cs` file. No `.csproj` is needed. Directives at the top of the file add packages and settings:

``` csharp
// app.cs, run with: dotnet run app.cs
#:package Humanizer@2.14.1

using Humanizer;

Console.WriteLine(DateTime.UtcNow.AddHours(-3).Humanize());
// Output: 3 hours ago
```

The SDK builds a hidden project behind the scenes and caches it, so a second run is fast. You can convert the file into a full project later with `dotnet project convert app.cs`.

### dotnet-script

On .NET 8 or 9, install the community tool once:

``` bash
dotnet tool install -g dotnet-script
dotnet script hello.csx
```

``` csharp
// hello.csx
#r "nuget: Humanizer, 2.14.1"
using Humanizer;

Console.WriteLine(5.ToWords());
// Output: five
```

> **NOTE:**
>
> The examples in these notebooks are top-level statements. Paste them into `Program.cs` of a console project, or into a `.cs` file for `dotnet run app.cs` on .NET 10.

------------------------------------------------------------------------

## 9. Python vs C# at a Glance

| Topic | Python | C# |
|----|----|----|
| Typing | Dynamic; hints are optional | Static; checked at compile time |
| Execution | Interpreted bytecode | IL compiled by a JIT, or AOT |
| Blocks | Indentation | Braces and semicolons |
| Naming | `snake_case` functions | `PascalCase` methods and properties, `camelCase` locals |
| No value | `None` | `null` |
| Package index | PyPI | NuGet |
| Tooling | `uv`, `pytest` | `dotnet` CLI, xUnit or NUnit |
| Project file | `pyproject.toml` | `.csproj` |
| List | `list[int]` | `List<int>` |
| Dict | `dict[str, int]` | `Dictionary<string, int>` |
| Formatting | `f"{x:.2f}"` | `$"{x:F2}"` |
| Comprehension | `[x * 2 for x in xs]` | `xs.Select(x => x * 2)` |
| Threads | GIL limits CPU parallelism (free-threaded build aside) | Real parallel threads |
| Async | `asyncio`, `async def` | `Task`, `async`/`await` |
| Interfaces | `Protocol`, ABCs | `interface` |
| Data classes | `@dataclass` | `record` |

The biggest mental shift is the compile step. In Python, a typo in a rarely used branch fails at runtime. In C#, the build fails before anything runs. Lean on the compiler and the IDE: they know every type.

``` csharp
// Python: total = sum(p["price"] for p in products if p["in_stock"])
List<Product> products = [new("Cable", 9.5m, true), new("Hub", 30m, false)];
var total = products.Where(p => p.InStock).Sum(p => p.Price);
Console.WriteLine(total);
// Output: 9.5

record Product(string Name, decimal Price, bool InStock);
```

------------------------------------------------------------------------

## 10. Summary

| Concept | Syntax or command |
|----|----|
| New console app | `dotnet new console -n Name` |
| Build, run, test | `dotnet build`, `dotnet run`, `dotnet test` |
| Pass args to app | `dotnet run -- arg1 arg2` |
| Add a package | `dotnet add package Name` |
| Target framework | `<TargetFramework>net9.0</TargetFramework>` in `.csproj` |
| Entry point (classic) | `static int Main(string[] args)` |
| Entry point (C# 9+) | Top-level statements in one file |
| Print | `Console.WriteLine($"Total: {total}");` |
| Single-file run (.NET 10) | `dotnet run app.cs` with `#:package Name@Version` |
| Script (.NET 8/9) | `dotnet script app.csx` |
| Native executable | `<PublishAot>true</PublishAot>` then `dotnet publish` |

------------------------------------------------------------------------

Back to top
