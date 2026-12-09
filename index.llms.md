# C# Docs

The C# language and its syntax, from types and control flow to generics, LINQ, pattern matching and async, written for a Python engineer.

Author

Benedict Thekkel

## Core Language

The syntax every C# file uses: how to build and run code, the type system, expressions, control flow, methods, strings and collections.

| Page | Covers |
|----|----|
| [Overview](overview.llms.md) | What C# is, the .NET runtimes, IL and JIT, the `dotnet` CLI, `.csproj` files, top-level statements and `Main` |
| [Types and Variables](types_and_variables.llms.md) | Value and reference types, the built-in types, `var`, `const`, `readonly`, literals, casting and conversion |
| [Operators and Expressions](operators_and_expressions.llms.md) | Arithmetic and logical operators, the null operators `?.`, `??` and `??=`, the ternary operator and string interpolation |
| [Control Flow](control_flow.llms.md) | `if`, the `switch` statement and `switch` expression, loops, `foreach`, `break` and `continue` |
| [Methods](methods.llms.md) | Parameters, `ref`, `out` and `in`, optional and named arguments, `params`, overloading, local functions and expression-bodied members |
| [Strings](strings.llms.md) | Immutability, interpolation, raw string literals, `StringBuilder`, formatting and `Span<char>` basics |
| [Collections](collections.llms.md) | Arrays, `List<T>`, `Dictionary<TKey, TValue>`, `HashSet<T>`, queues and stacks, collection expressions, ranges and indices |

------------------------------------------------------------------------

## Object-Oriented Programming

How C# models data and behaviour: classes, inheritance, interfaces, and the value-like types (structs, records and enums).

| Page | Covers |
|----|----|
| [Classes and Objects](classes_and_objects.llms.md) | Fields, properties with `get`, `set` and `init`, constructors, primary constructors, `static` and access modifiers |
| [Inheritance and Polymorphism](inheritance_and_polymorphism.llms.md) | `virtual` and `override`, `abstract`, `sealed`, `base`, and casting with `is` and `as` |
| [Interfaces](interfaces.llms.md) | Interface contracts, default interface methods, explicit implementation and the common interfaces such as `IEnumerable`, `IDisposable` and `IComparable` |
| [Structs, Records and Enums](structs_records_enums.llms.md) | `struct` against `class`, `record` and `record struct`, value equality, `with` expressions, enums and flags |

------------------------------------------------------------------------

## Functional and Generic Features

The features that make C# expressive: generics, delegates and lambdas, LINQ queries, pattern matching and null safety. LINQ and pattern matching have no direct Python equivalent, so those two pages go deepest.

| Page | Covers |
|----|----|
| [Generics](generics.llms.md) | Generic classes and methods, constraints with `where T :`, covariance and contravariance |
| [Delegates, Lambdas and Events](delegates_lambdas_events.llms.md) | `Func` and `Action`, lambdas, closures, events and the observer pattern |
| [LINQ](linq.llms.md) | Query and method syntax, `Where`, `Select`, `GroupBy` and `Join`, and deferred execution |
| [Pattern Matching](pattern_matching.llms.md) | Type, property, relational, list and positional patterns, and `switch` expressions with patterns |
| [Nullable Reference Types](nullable_reference_types.llms.md) | `string?` against `string`, the nullable context, compiler warnings and the `!` operator |

------------------------------------------------------------------------

## Runtime and Ecosystem

What happens around the code: errors, asynchronous work, memory, metadata, and how projects and packages fit together.

| Page | Covers |
|----|----|
| [Exceptions](exceptions.llms.md) | `try`, `catch` and `finally`, exception filters, custom exceptions, `using` and `IDisposable` |
| [Async and Await](async_await.llms.md) | `Task`, `async` and `await`, `ValueTask`, cancellation tokens, `IAsyncEnumerable` and the common deadlock traps |
| [Memory and Performance](memory_and_performance.llms.md) | The garbage collector, stack and heap, boxing, `Span<T>` and `Memory<T>`, and `stackalloc` |
| [Attributes and Reflection](attributes_and_reflection.llms.md) | Built-in and custom attributes, reflection and source generators |
| [Projects and Packages](projects_and_packages.llms.md) | Solutions, NuGet, namespaces, `global using` and testing with xUnit |

------------------------------------------------------------------------

## Not Covered Yet

- **No frameworks.** ASP.NET Core, Entity Framework Core, Blazor, .NET MAUI and Unity are out of scope. These pages cover the language only.
- **No runnable notebooks.** The examples are not executed on the site. To run them, use `dotnet run` in a console project.
- **No concurrency beyond async.** Threads, locks, `Parallel.For`, channels and the concurrent collections are not covered.
- **No interop.** Calling native code with P/Invoke and calling C# from Python are not covered.

------------------------------------------------------------------------

Back to top
