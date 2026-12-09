# Memory and Performance

The garbage collector, stack vs heap, boxing, `Span<T>` and `Memory<T>`, stackalloc, ArrayPool, struct copies with `in`, and measuring with BenchmarkDotNet.

Author

Benedict Thekkel

## 1. Stack vs heap

.NET has two places to put data. The **stack** holds method locals and arguments. It is freed automatically when the method returns, at almost no cost. The **managed heap** holds objects. The garbage collector (GC) frees them later.

Where a value lives depends on its type, not on how you write it:

| Kind | Examples | Where the data lives |
|----|----|----|
| Reference type (`class`, `record`, arrays, `string`, delegates) | `List<int>`, `Customer`, `int[]` | Always on the heap. The variable holds a reference. |
| Value type (`struct`, `record struct`, `enum`, primitives) | `int`, `DateTime`, `Guid`, `decimal` | Inline: on the stack as a local, or inside the containing object or array. |

``` csharp
public readonly record struct Point(double X, double Y);
public sealed class Polygon(Point[] vertices)
{
    public Point[] Vertices { get; } = vertices;
}

void Draw()
{
    var origin = new Point(0, 0);          // on the stack: 16 bytes inline
    var square = new Polygon([             // Polygon object on the heap
        new(0, 0), new(1, 0), new(1, 1), new(0, 1)
    ]);                                    // the array is on the heap, the 4 Points are inline in it
}
```

In Python every value is a heap object, even an `int`. In C#, an array of a million `Point` structs is one contiguous block of 16 MB. A Python list of a million tuples is a million separate objects plus a pointer array. This layout is the main reason value types matter for performance. See [Structs, Records, Enums](structs_records_enums.llms.md).

The JIT can also keep locals in CPU registers. And recent JITs (.NET 9, expanded in .NET 10) can sometimes allocate small objects on the stack when it proves they do not escape the method (escape analysis). Treat that as a bonus, not something to rely on.

------------------------------------------------------------------------

## 2. The garbage collector: generations and the LOH

The .NET GC is a **tracing, generational, compacting** collector. Python uses reference counting plus a cycle collector, so objects die the moment the last reference goes. .NET does not count references. It periodically finds all live objects from roots (stack slots, statics, registers) and reclaims the rest. Finalization is not deterministic. That is why `IDisposable` exists. See [Exceptions](exceptions.llms.md).

The heap is split into generations, based on the observation that most objects die young:

| Generation | Holds | Collected |
|----|----|----|
| Gen 0 | New small objects | Very often, very cheap (sub-millisecond) |
| Gen 1 | Objects that survived one gen 0 collection | Often; a buffer between 0 and 2 |
| Gen 2 | Long-lived objects (caches, singletons) | Rarely; a full collection, more expensive |
| LOH (Large Object Heap) | Objects of 85,000 bytes or more | Only with gen 2; not compacted by default |
| POH (Pinned Object Heap) | Objects allocated as pinned (.NET 5) | Only with gen 2 |

A gen 0 allocation is a pointer bump: very fast. The cost comes later, when survivors are copied (compacted) into the next generation. So the rule is simple. Short-lived garbage is cheap. Medium-lived garbage that survives into gen 2 is expensive.

``` csharp
var orders = new List<int>();
Console.WriteLine(GC.GetGeneration(orders));   // 0

GC.Collect();
Console.WriteLine(GC.GetGeneration(orders));   // 1 (survived, promoted)

var buffer = new byte[100_000];
Console.WriteLine(GC.GetGeneration(buffer));   // 2 (LOH objects report as gen 2)

Console.WriteLine(GC.GetTotalAllocatedBytes()); // total bytes allocated by this process so far
```

LOH traps:

- Large arrays go straight to the LOH and are only freed by a gen 2 collection.
- The LOH is not compacted by default, so it can fragment.
- Repeatedly allocating big temporary buffers is a common cause of gen 2 pressure. Rent them from `ArrayPool<T>` instead (section 6).

GC modes, set in the project file or `runtimeconfig.json`:

| Setting | Effect |
|----|----|
| Workstation GC | Default for console and desktop apps. One heap, low latency. |
| Server GC (`<ServerGarbageCollection>true</ServerGarbageCollection>`) | Default for ASP.NET Core. One heap per core, higher throughput, more memory. |
| Concurrent / background GC | On by default. Gen 2 runs mostly alongside your threads. |
| DATAS (.NET 8 opt-in, .NET 9 default for Server GC) | Adapts the heap count to the load, which cuts memory in containers. |

> **WARNING:**
>
> Do not call `GC.Collect()` in production code. It forces a full blocking collection and promotes survivors, which usually makes later collections worse. It is fine in tests and in diagnostics like the example above.

------------------------------------------------------------------------

## 3. Boxing

**Boxing** converts a value type to `object` (or to an interface). The runtime allocates a heap object and copies the value into it. **Unboxing** copies it back out. Both cost time, and boxing adds GC pressure.

``` csharp
int quantity = 42;
object boxed = quantity;          // boxing: heap allocation
int unboxed = (int)boxed;         // unboxing: type check + copy

IComparable comparable = quantity; // boxing too: interface on a struct
```

Where boxing hides:

| Code | Boxes? | Fix |
|----|----|----|
| `ArrayList.Add(5)` | Yes | Use `List<int>` |
| `string.Format("{0}", count)` on older runtimes | Yes | Use interpolated strings; C# 10 handlers avoid it |
| `IComparable c = myStruct` | Yes | Use a generic constraint `where T : IComparable<T>` |
| `Dictionary<MyStruct, V>` without `IEquatable<MyStruct>` | Yes, on every lookup | Implement `IEquatable<T>`, or use a `record struct` |
| `enum.HasFlag(flag)` | No since .NET Core 2.1 (JIT intrinsic) | Nothing needed |

Generics are the main defence. `List<int>` stores `int` values directly. The JIT generates specialised code for each value type argument, so no boxing happens. Python has no equivalent problem because everything is already an object. See [Generics](generics.llms.md).

------------------------------------------------------------------------

## 4. `Span<T>` and `ReadOnlySpan<T>`

`Span<T>` is a view over a contiguous block of memory: part of an array, a `stackalloc` buffer, or native memory. It holds a reference and a length. Slicing it creates a new view without copying. It is like a Python `memoryview`, but typed and usable for any element type.

``` csharp
int[] readings = [10, 20, 30, 40, 50, 60];

Span<int> middle = readings.AsSpan(1, 4);   // view of 20, 30, 40, 50
middle[0] = 99;                             // writes through to the array

Console.WriteLine(string.Join(", ", readings));
// Output: 10, 99, 30, 40, 50, 60
```

`ReadOnlySpan<char>` is the key tool for allocation-free string parsing. `string.Substring` allocates a new string. Slicing a span does not.

``` csharp
static (int Year, int Month, int Day) ParseIsoDate(ReadOnlySpan<char> text)
{
    int year  = int.Parse(text[..4]);
    int month = int.Parse(text[5..7]);
    int day   = int.Parse(text[8..10]);
    return (year, month, day);
}

Console.WriteLine(ParseIsoDate("2026-12-05"));
// Output: (2026, 12, 5)
```

Most modern BCL APIs accept spans: `int.Parse`, `Encoding.UTF8.GetBytes`, `Stream.Read`, `string.Create`, and many more.

`Span<T>` is a `ref struct`. That means it can live only on the stack. The compiler enforces these limits:

- It cannot be a field of a class or a normal struct.
- It cannot be boxed or captured by a lambda.
- It cannot be used across an `await` or a `yield` in the same scope. (C# 13 relaxes this: a `ref struct` local is allowed in an async method or iterator as long as it is not alive across an `await` or `yield`.)

These rules guarantee that a span never outlives the memory it points to.

------------------------------------------------------------------------

## 5. `Memory<T>` and stackalloc

### `Memory<T>`

`Memory<T>` is the heap-safe partner of `Span<T>`. It is a normal struct, so you can store it in a field and keep it across an `await`. When you need to work on the data, call `.Span`.

``` csharp
public sealed class PacketReader(Stream stream)
{
    private readonly Memory<byte> _buffer = new byte[4096];

    public async Task<int> ReadHeaderAsync(CancellationToken ct)
    {
        int read = await stream.ReadAsync(_buffer, ct);   // Memory<byte> crosses the await
        ReadOnlySpan<byte> header = _buffer.Span[..Math.Min(read, 8)];
        return header.Length;
    }
}
```

| Type | Lives | Across await? | Use for |
|----|----|----|----|
| `Span<T>` | Stack only (`ref struct`) | No | Synchronous hot code |
| `ReadOnlySpan<T>` | Stack only | No | Read-only parsing, string slices |
| `Memory<T>` | Anywhere | Yes | Async APIs, fields |
| `ReadOnlyMemory<T>` | Anywhere | Yes | Read-only async buffers |

### stackalloc

`stackalloc` allocates a buffer on the stack. It is freed when the method returns. No GC is involved. Assign it to a `Span<T>` and no `unsafe` code is needed.

``` csharp
static string ToHex(ReadOnlySpan<byte> bytes)
{
    Span<char> chars = bytes.Length <= 128
        ? stackalloc char[bytes.Length * 2]
        : new char[bytes.Length * 2];        // fall back to the heap for big inputs

    for (int i = 0; i < bytes.Length; i++)
        bytes[i].TryFormat(chars[(i * 2)..], out _, "x2");

    return new string(chars);
}

Console.WriteLine(ToHex([0xDE, 0xAD, 0xBE, 0xEF]));
// Output: deadbeef
```

> **WARNING:**
>
> The stack is small (1 MB by default on Windows for the main thread, often 8 MB on Linux, less for some thread pool threads). Never `stackalloc` a size that comes from user input without a cap. A common limit is a few hundred bytes to 1 KB, with a heap fallback as above. Overflowing the stack kills the process; it cannot be caught.

------------------------------------------------------------------------

## 6. ArrayPool

`ArrayPool<T>.Shared` lends arrays and takes them back. It avoids allocating a new large buffer for every request, which keeps big temporary arrays off the LOH.

``` csharp
using System.Buffers;

static async Task<long> CountBytesAsync(Stream input, CancellationToken ct)
{
    byte[] buffer = ArrayPool<byte>.Shared.Rent(81_920);
    try
    {
        long total = 0;
        int read;
        while ((read = await input.ReadAsync(buffer.AsMemory(), ct)) > 0)
            total += read;
        return total;
    }
    finally
    {
        ArrayPool<byte>.Shared.Return(buffer);
    }
}
```

Rules:

- `Rent(n)` returns an array of **at least** `n` elements. It may be larger. Track the real length yourself.
- The array may contain old data from a previous renter. Do not assume zeros. Pass `clearArray: true` to `Return` if it held secrets.
- Always return in a `finally`. Never use the array after returning it.
- `MemoryPool<T>` is the same idea for `Memory<T>`, and `ObjectPool<T>` (in `Microsoft.Extensions.ObjectPool`) pools whole objects such as `StringBuilder`.

------------------------------------------------------------------------

## 7. Struct copies and the in modifier

Assigning a struct copies all its bytes. So does passing it to a method or returning it. For small structs (16 bytes or less) this is cheaper than a heap reference. For large structs, copies add up.

C# has three ways to pass by reference:

| Modifier | Caller writes | Callee can | Notes |
|----|----|----|----|
| `ref` | `ref x` | read and write | Variable must be assigned first |
| `out` | `out x` | must write | Used by the Try pattern |
| `in` | `x` or `in x` | read only | Avoids the copy for large structs |
| `ref readonly` (C# 12) | `ref x` or `in x` | read only | Like `in`, but signals the caller should pass a variable |

``` csharp
public readonly struct Matrix4x4d
{
    public readonly double M11, M12, M13, M14,
                           M21, M22, M23, M24,
                           M31, M32, M33, M34,
                           M41, M42, M43, M44;   // 128 bytes
    // constructor omitted
}

static double Trace(in Matrix4x4d m) => m.M11 + m.M22 + m.M33 + m.M44;   // no 128-byte copy
```

The **defensive copy** trap: if you pass a non-`readonly` struct as `in` (or read it from a `readonly` field) and call a method on it, the compiler cannot prove the method does not mutate the struct. So it silently copies the struct first. That cancels the benefit of `in`.

``` csharp
public struct Counter            // not readonly
{
    public int Value;
    public int Peek() => Value;  // compiler does not know this is read-only
}

static int Read(in Counter c) => c.Peek();   // hidden copy of c before calling Peek
```

Fix it by marking the struct `readonly struct`, or marking individual members `readonly` (C# 8). Then the compiler knows no copy is needed. Default to `readonly struct` for value types.

`ref` returns and `ref` locals (C# 7) go further. They let you hand out a reference into an array without copying the element:

``` csharp
Point[] points = [new(1, 2), new(3, 4)];
ref Point first = ref points[0];
first = new Point(10, 20);
Console.WriteLine(points[0]);
// Output: Point { X = 10, Y = 20 }
```

------------------------------------------------------------------------

## 8. Measuring with BenchmarkDotNet

Do not time code with a `Stopwatch` loop. The JIT warms up in tiers, the GC runs at random points, and the CPU changes clock speed. BenchmarkDotNet handles all of that: warm-up, many iterations, statistics and outlier removal. It is the .NET standard, like `pyperf` or `pytest-benchmark` in Python but more rigorous.

Set it up in a separate console project:

``` bash
dotnet new console -n Parsing.Benchmarks
cd Parsing.Benchmarks
dotnet add package BenchmarkDotNet
```

``` csharp
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Running;

BenchmarkRunner.Run<DateParsingBenchmarks>();

[MemoryDiagnoser]   // adds allocation columns
public class DateParsingBenchmarks
{
    private const string Input = "2026-12-05";

    [Benchmark(Baseline = true)]
    public int WithSubstring()
        => int.Parse(Input.Substring(0, 4)) + int.Parse(Input.Substring(5, 2));

    [Benchmark]
    public int WithSpan()
    {
        ReadOnlySpan<char> s = Input;
        return int.Parse(s[..4]) + int.Parse(s[5..7]);
    }
}
```

Always run benchmarks in Release mode:

``` bash
dotnet run -c Release
```

The output is a table with columns such as `Mean`, `Error`, `StdDev`, `Ratio`, `Gen0` and `Allocated`. In this example you would expect the span version to show 0 B allocated and the substring version to show two small string allocations. Read the `Allocated` column first. Allocation is often the real cost in .NET code.

> **TIP:**
>
> Measure before you optimise. Most application code is bound by I/O, not by allocations. Reach for spans, pools and `in` only on paths a profiler or benchmark shows to be hot. Use `dotnet-counters` to watch live GC and allocation rates in a running app, and `dotnet-trace` to find where the allocations come from.

------------------------------------------------------------------------

## 9. Summary

| Syntax / tool | Meaning |
|----|----|
| `class` vs `struct` | Heap reference vs inline value |
| Gen 0 / 1 / 2, LOH | GC generations; 85,000 bytes or more goes to LOH |
| `GC.GetGeneration(obj)` | Which generation an object is in |
| `<ServerGarbageCollection>` | Server GC, default in ASP.NET Core |
| `object o = 42;` | Boxing: heap allocation |
| `Span<T>`, `ReadOnlySpan<T>` | Stack-only view over memory, zero-copy slicing |
| `Memory<T>` | Heap-safe view, survives `await` |
| `arr.AsSpan(start, length)`, `span[a..b]` | Create and slice spans |
| `Span<byte> b = stackalloc byte[n];` | Stack buffer, cap the size |
| `ArrayPool<T>.Shared.Rent(n)` / `.Return(a)` | Reuse large buffers |
| `readonly struct` | Immutable struct, no defensive copies |
| `in T x` | Pass large struct by read-only reference |
| `ref T x`, `ref` locals and returns | Pass or hold a writable reference |
| `[MemoryDiagnoser]`, `[Benchmark]` | BenchmarkDotNet attributes |
| `dotnet run -c Release` | Always benchmark in Release |

------------------------------------------------------------------------

Back to top
