# Projects and Packages

Solutions and projects, project references, NuGet, Directory.Build.props, namespaces and global usings, and testing with xUnit, compared with uv, pyproject.toml and pytest.

Author

Benedict Thekkel

## 1. Solutions and projects

The unit of build in .NET is the **project**: a `.csproj` file. It is an MSBuild XML file. Each project compiles to one **assembly** (a `.dll` or an executable). A project is the closest thing to a Python package with its own `pyproject.toml`.

A **solution** groups several projects so you can build, test and open them together. The classic format is `.sln`, a text format that is hard to read and merge. .NET 9.0.200 SDK added `.slnx`, a short XML format. Visual Studio, Rider and the `dotnet` CLI all support it.

Modern project files are short, because the **SDK** supplies the defaults. All `.cs` files under the project folder are compiled automatically. There is no file list to maintain.

``` xml
<!-- src/Shop.Api/Shop.Api.csproj -->
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net9.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

</Project>
```

| SDK                        | Use for                                |
|----------------------------|----------------------------------------|
| `Microsoft.NET.Sdk`        | Libraries, console apps, test projects |
| `Microsoft.NET.Sdk.Web`    | ASP.NET Core apps                      |
| `Microsoft.NET.Sdk.Worker` | Background worker services             |
| `Microsoft.NET.Sdk.Razor`  | Razor class libraries                  |

Create a typical layout from the CLI:

``` bash
dotnet new sln -n Shop                          # Shop.sln (or Shop.slnx with --format slnx)
dotnet new webapi  -o src/Shop.Api
dotnet new classlib -o src/Shop.Domain
dotnet new xunit   -o tests/Shop.Domain.Tests

dotnet sln add src/Shop.Api src/Shop.Domain tests/Shop.Domain.Tests

dotnet build      # builds every project in the solution
dotnet run --project src/Shop.Api
```

The resulting tree:

``` text
Shop.sln
src/
  Shop.Api/Shop.Api.csproj
  Shop.Domain/Shop.Domain.csproj
tests/
  Shop.Domain.Tests/Shop.Domain.Tests.csproj
```

Build output goes to `bin/` and intermediate files to `obj/` inside each project. Add both to `.gitignore` (`dotnet new gitignore` writes a complete one).

------------------------------------------------------------------------

## 2. Project references

A project uses another project in the same solution through a **project reference**. MSBuild builds the referenced project first and passes its assembly to the compiler.

``` bash
dotnet add src/Shop.Api reference src/Shop.Domain
dotnet add tests/Shop.Domain.Tests reference src/Shop.Domain
```

This adds an `ItemGroup` to the csproj:

``` xml
<ItemGroup>
  <ProjectReference Include="..\Shop.Domain\Shop.Domain.csproj" />
</ItemGroup>
```

Rules worth knowing:

- References must form a graph with no cycles. The build fails on a cycle. In Python a circular import may work at runtime. In .NET it cannot even compile across projects.
- References are transitive. If `Api` references `Domain` and `Domain` references `Data`, then `Api` can see `Data` types too.
- Only `public` types cross the boundary. `internal` means “visible inside this assembly”. To let a test project see internals, add `[assembly: InternalsVisibleTo("Shop.Domain.Tests")]` or the MSBuild item `<InternalsVisibleTo Include="Shop.Domain.Tests" />`.

Splitting code into projects enforces architecture. If `Shop.Domain` has no reference to `Shop.Infrastructure`, domain code physically cannot call the database layer.

------------------------------------------------------------------------

## 3. NuGet and dotnet add package

**NuGet** is the package manager, and nuget.org is its PyPI. A package is a `.nupkg` zip with assemblies for one or more target frameworks.

``` bash
dotnet add src/Shop.Api package Serilog.AspNetCore
dotnet add src/Shop.Api package Npgsql.EntityFrameworkCore.PostgreSQL --version 9.0.4
dotnet remove src/Shop.Api package Serilog.AspNetCore
dotnet list package --outdated
dotnet list package --vulnerable
```

`dotnet add package` writes a `PackageReference` to the csproj and restores:

``` xml
<ItemGroup>
  <PackageReference Include="Serilog.AspNetCore" Version="9.0.0" />
</ItemGroup>
```

How restore differs from Python:

- There is no virtual environment. Packages download once to a global cache (`~/.nuget/packages`). Each project points at the exact versions it needs. Two projects can use different versions side by side.
- `Version="9.0.0"` means **at least** 9.0.0. NuGet picks the lowest version that satisfies every constraint. It does not pick the newest, as pip does. So builds are fairly stable even without a lock file.
- For a real lock file, set `<RestorePackagesWithLockFile>true</RestorePackagesWithLockFile>`. Restore writes `packages.lock.json`, the equivalent of `uv.lock`. Use `dotnet restore --locked-mode` in CI.
- `dotnet build`, `dotnet run` and `dotnet test` restore automatically. You rarely run `dotnet restore` by hand.

### Central Package Management

In a solution with many projects, keep versions in one place. Create `Directory.Packages.props` at the root:

``` xml
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
  </PropertyGroup>
  <ItemGroup>
    <PackageVersion Include="Serilog.AspNetCore" Version="9.0.0" />
    <PackageVersion Include="xunit" Version="2.9.3" />
  </ItemGroup>
</Project>
```

Project files then list packages without versions: `<PackageReference Include="Serilog.AspNetCore" />`.

------------------------------------------------------------------------

## 4. Directory.Build.props

MSBuild looks for a file named `Directory.Build.props` in the project folder and every parent folder. It imports the first one it finds into each project, before the project’s own content. Put shared settings there once, instead of copying them into every csproj.

``` xml
<!-- Directory.Build.props at the repository root -->
<Project>
  <PropertyGroup>
    <TargetFramework>net9.0</TargetFramework>
    <LangVersion>latest</LangVersion>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <AnalysisLevel>latest-recommended</AnalysisLevel>
    <Authors>Shop Team</Authors>
  </PropertyGroup>
</Project>
```

Now each csproj only needs what is unique to it. A project can still override any property.

| File | Purpose |
|----|----|
| `Directory.Build.props` | Shared properties, imported early |
| `Directory.Build.targets` | Shared targets and items, imported late (after the project) |
| `Directory.Packages.props` | Central package versions |
| `global.json` | Pins the .NET SDK version, like `.python-version` |
| `.editorconfig` | Code style and analyzer severity, read by the compiler |
| `nuget.config` | Package sources, for example a private feed |

> **TIP:**
>
> Only the nearest `Directory.Build.props` is imported. If a subfolder has its own, the root file is ignored for that subtree unless the inner file imports it explicitly with `<Import Project="$([MSBuild]::GetPathOfFileAbove('Directory.Build.props', '$(MSBuildThisFileDirectory)../'))" />`.

------------------------------------------------------------------------

## 5. Namespaces and file-scoped namespaces

A **namespace** groups types and prevents name clashes. It is a logical name only. Unlike Python, a namespace is not tied to a file or folder, and an assembly can hold many namespaces. By convention the namespace mirrors the project and folder: `src/Shop.Domain/Orders/Order.cs` declares `Shop.Domain.Orders`.

C# 10 added the **file-scoped namespace**. It applies to the whole file and removes one level of indentation. Use it in all new code.

``` csharp
// Old: block-scoped
namespace Shop.Domain.Orders
{
    public class Order { }
}

// C# 10: file-scoped
namespace Shop.Domain.Orders;

public class Order
{
    public required string Number { get; init; }
}
```

`using` brings a namespace into scope, like `from shop.domain.orders import *`, but only for type names, and with no runtime cost. It never runs code.

``` csharp
using Shop.Domain.Orders;                       // import a namespace
using static System.Math;                       // import static members: Sqrt, PI
using OrderMap = System.Collections.Generic.Dictionary<string, Shop.Domain.Orders.Order>;  // alias

double hyp = Sqrt(3 * 3 + 4 * 4);   // 5
var byNumber = new OrderMap();
```

C# 12 lets an alias name any type, including tuples and arrays: `using Point = (int X, int Y);`.

| Python                  | C#                              |
|-------------------------|---------------------------------|
| package / module path   | namespace (logical only)        |
| `import shop.orders`    | `using Shop.Orders;`            |
| `from math import sqrt` | `using static System.Math;`     |
| `import numpy as np`    | `using Np = SomeNamespace;`     |
| `__init__.py` exports   | `public` types in the namespace |

------------------------------------------------------------------------

## 6. global using and implicit usings

C# 10 added **global using**. A `global using` directive applies to every file in the project. Put them in one file, usually `GlobalUsings.cs`:

``` csharp
// GlobalUsings.cs
global using System.Text.Json;
global using Shop.Domain.Orders;
global using static Shop.Domain.Guard;
```

**Implicit usings** go one step further. With `<ImplicitUsings>enable</ImplicitUsings>`, the SDK generates a hidden global-usings file for you, based on the project SDK. That is why a new console app compiles `Console.WriteLine` and `List<int>` with no `using` lines at all.

| SDK | Main namespaces added implicitly |
|----|----|
| `Microsoft.NET.Sdk` | `System`, `System.Collections.Generic`, `System.IO`, `System.Linq`, `System.Net.Http`, `System.Threading`, `System.Threading.Tasks` |
| `Microsoft.NET.Sdk.Web` | The above plus `System.Net.Http.Json`, `Microsoft.AspNetCore.Builder`, `Microsoft.AspNetCore.Hosting`, `Microsoft.AspNetCore.Http`, `Microsoft.AspNetCore.Routing`, `Microsoft.Extensions.Configuration`, `Microsoft.Extensions.DependencyInjection`, `Microsoft.Extensions.Hosting`, `Microsoft.Extensions.Logging` |

You can add or remove entries in the csproj. The generated file is in `obj/` if you want to see it.

``` xml
<ItemGroup>
  <Using Include="Shop.Domain.Orders" />
  <Using Remove="System.Net.Http" />
  <Using Include="Xunit" />
</ItemGroup>
```

------------------------------------------------------------------------

## 7. Testing with xUnit

xUnit is the most common test framework in modern .NET. It is the one the .NET team uses. NUnit and MSTest are alternatives with similar features. A test project is a normal project that references the code under test plus three packages: `Microsoft.NET.Test.Sdk`, `xunit`, and `xunit.runner.visualstudio`. The `dotnet new xunit` template adds them.

The code under test:

``` csharp
namespace Shop.Domain;

public static class Pricing
{
    public static decimal ApplyDiscount(decimal price, int percent)
    {
        ArgumentOutOfRangeException.ThrowIfNegative(percent);
        ArgumentOutOfRangeException.ThrowIfGreaterThan(percent, 100);
        return price * (100 - percent) / 100;
    }
}
```

### Fact and Theory

A `[Fact]` is a test with no parameters. A `[Theory]` is a parameterised test. Each `[InlineData]` row runs as a separate test case, like `@pytest.mark.parametrize`.

``` csharp
using Shop.Domain;

namespace Shop.Domain.Tests;

public class PricingTests
{
    [Fact]
    public void ApplyDiscount_ZeroPercent_ReturnsOriginalPrice()
    {
        decimal result = Pricing.ApplyDiscount(80m, 0);
        Assert.Equal(80m, result);
    }

    [Theory]
    [InlineData(100, 10, 90)]
    [InlineData(100, 50, 50)]
    [InlineData(80, 25, 60)]
    public void ApplyDiscount_ReturnsExpectedPrice(int price, int percent, int expected)
    {
        Assert.Equal(expected, Pricing.ApplyDiscount(price, percent));
    }

    [Fact]
    public void ApplyDiscount_Over100_Throws()
    {
        Assert.Throws<ArgumentOutOfRangeException>(() => Pricing.ApplyDiscount(10m, 150));
    }
}
```

`[InlineData]` arguments must be compile-time constants (an attribute rule, see [Attributes and Reflection](attributes_and_reflection.llms.md)). That is why the theory takes `int` and not `decimal`. For complex data, use `[MemberData(nameof(Cases))]` pointing at a static property that returns rows.

### Setup, teardown and fixtures

xUnit creates a **new instance of the test class for every test**. So the constructor is the setup, and `IDisposable.Dispose` (or `IAsyncLifetime`) is the teardown. There are no `[SetUp]` methods.

| pytest | xUnit |
|----|----|
| `def test_x():` | `[Fact] public void X()` |
| `@pytest.mark.parametrize` | `[Theory]` + `[InlineData]` |
| function-scoped fixture | test class constructor + `Dispose` |
| class or module fixture | `IClassFixture<T>` |
| session fixture | `ICollectionFixture<T>` |
| `assert a == b` | `Assert.Equal(expected, actual)` |
| `pytest.raises(E)` | `Assert.Throws<E>(...)`, `await Assert.ThrowsAsync<E>(...)` |
| `@pytest.mark.skip` | `[Fact(Skip = "reason")]` |
| `async def test_x()` | `public async Task X()` |

``` csharp
public sealed class DatabaseFixture : IAsyncLifetime
{
    public string ConnectionString { get; private set; } = "";
    public Task InitializeAsync() { ConnectionString = "Host=localhost;Database=shop_test"; return Task.CompletedTask; }
    public Task DisposeAsync() => Task.CompletedTask;
}

public class OrderRepositoryTests(DatabaseFixture db) : IClassFixture<DatabaseFixture>
{
    [Fact]
    public void Fixture_IsShared() => Assert.NotEmpty(db.ConnectionString);
}
```

The example uses the xUnit v2 signatures. In xUnit v3 (`xunit.v3` package), the `IAsyncLifetime` methods return `ValueTask` instead of `Task`.

### Running tests

``` bash
dotnet test                                   # all test projects in the solution
dotnet test tests/Shop.Domain.Tests           # one project
dotnet test --filter "FullyQualifiedName~Pricing"   # like pytest -k
dotnet test --logger "console;verbosity=normal"
dotnet test --collect:"XPlat Code Coverage"   # coverage via coverlet (in the xunit template)
```

Test classes run in parallel with each other by default. Tests inside one class run one at a time. That default suits tests that share fixtures.

------------------------------------------------------------------------

## 8. Comparison to uv, pyproject.toml and pytest

| Task | Python (uv) | .NET |
|----|----|----|
| Project manifest | `pyproject.toml` | `*.csproj` |
| Workspace of projects | uv workspace | solution (`.sln` / `.slnx`) |
| Shared settings | `[tool.*]` tables, workspace root | `Directory.Build.props` |
| Runtime version pin | `.python-version`, `requires-python` | `global.json` (SDK), `<TargetFramework>` |
| Package index | PyPI | nuget.org |
| Add dependency | `uv add httpx` | `dotnet add package Microsoft.Extensions.Http` |
| Remove dependency | `uv remove httpx` | `dotnet remove package ...` |
| Local package dependency | `[tool.uv.sources]` path / workspace member | `ProjectReference` |
| Lock file | `uv.lock` | `packages.lock.json` (opt-in) |
| Install / sync | `uv sync` | `dotnet restore` (automatic) |
| Isolation | `.venv` per project | global package cache, versions per project |
| Run | `uv run python -m app` | `dotnet run --project src/App` |
| Dev-only deps | `[dependency-groups] dev` | separate test project, or `PrivateAssets="all"` |
| Build a distributable | `uv build` (wheel) | `dotnet pack` (nupkg), `dotnet publish` (app) |
| Test runner | `pytest` | `dotnet test` with xUnit |
| Linter / formatter | ruff | Roslyn analyzers, `dotnet format` |

> **NOTE:**
>
> The biggest mental shift: there is no environment to activate. The csproj and the SDK fully describe the build, and every `dotnet` command reads them directly. Delete `bin/` and `obj/` and you are back to a clean state.

------------------------------------------------------------------------

## 9. Summary

| Syntax / command | Meaning |
|----|----|
| `dotnet new sln`, `dotnet sln add <proj>` | Create a solution, add projects |
| `dotnet new classlib / webapi / xunit -o <dir>` | Create a project from a template |
| `<Project Sdk="Microsoft.NET.Sdk">` | SDK-style project file |
| `dotnet add <proj> reference <other>` | Project reference |
| `dotnet add package <Name> --version <v>` | NuGet package reference |
| `dotnet list package --outdated` | Check for updates |
| `Directory.Build.props` | Shared MSBuild properties |
| `Directory.Packages.props` | Central package versions |
| `global.json` | Pin SDK version |
| `namespace Shop.Domain;` | C# 10: file-scoped namespace |
| `using static X;`, `using Alias = X;` | Static import, alias |
| `global using X;` | C# 10: project-wide using |
| `<ImplicitUsings>enable</ImplicitUsings>` | SDK-provided global usings |
| `[Fact]`, `[Theory]`, `[InlineData(...)]` | xUnit tests and parameterised tests |
| `IClassFixture<T>`, `IAsyncLifetime` | Shared fixtures and async setup |
| `Assert.Equal`, `Assert.Throws<T>` | Assertions |
| `dotnet test --filter "..."` | Run tests, filtered |

------------------------------------------------------------------------

Back to top
