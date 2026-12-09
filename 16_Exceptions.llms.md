# Exceptions

try/catch/finally, the exception hierarchy, filters, custom exceptions, using and IDisposable, and when to use the Try pattern instead.

Author

Benedict Thekkel

## 1. try, catch, finally

C# exceptions work much like Python exceptions. A `try` block runs code. A `catch` block handles a matching exception. A `finally` block always runs, whether or not an exception occurred.

``` csharp
static int ParsePort(string text)
{
    try
    {
        return int.Parse(text);
    }
    catch (FormatException ex)
    {
        Console.WriteLine($"Bad port '{text}': {ex.Message}");
        return 8080;
    }
    finally
    {
        Console.WriteLine("ParsePort done");
    }
}

Console.WriteLine(ParsePort("abc"));
// Output:
// Bad port 'abc': The input string 'abc' was not in a correct format.
// ParsePort done
// 8080
```

Catch blocks are checked in order, top to bottom. The first matching type wins. So put the most specific type first. The compiler rejects a catch that can never run because an earlier catch already covers it.

``` csharp
try
{
    File.ReadAllText("/etc/app/config.json");
}
catch (FileNotFoundException ex)   // specific first
{
    Console.WriteLine($"Missing: {ex.FileName}");
}
catch (IOException ex)             // FileNotFoundException derives from IOException
{
    Console.WriteLine($"IO error: {ex.Message}");
}
```

A bare `catch { }` or `catch (Exception)` catches everything. Use it only at a top-level boundary, such as a request handler or a background worker loop, where you log and carry on.

| Python | C# |
|----|----|
| `try: ... except ValueError as e:` | `try { } catch (FormatException e) { }` |
| `except (A, B):` | `catch (Exception e) when (e is A or B)` |
| `else:` | no direct equivalent; put the code at the end of `try` |
| `finally:` | `finally { }` |
| `raise` | `throw;` |

------------------------------------------------------------------------

## 2. The exception hierarchy

Every exception derives from `System.Exception`. You throw and catch only `Exception` and its subclasses. There is no Python-style `BaseException` split, so `catch (Exception)` also sees things like `OperationCanceledException`.

| Type | Typical cause | Python analogue |
|----|----|----|
| `ArgumentException` | Bad argument value | `ValueError` |
| `ArgumentNullException` | Argument is `null` | `TypeError` on `None` |
| `ArgumentOutOfRangeException` | Index or value out of allowed range | `ValueError` |
| `InvalidOperationException` | Object is in the wrong state for the call | `RuntimeError` |
| `NullReferenceException` | Member access on `null` | `AttributeError` on `None` |
| `IndexOutOfRangeException` | Array index out of bounds | `IndexError` |
| `KeyNotFoundException` | Missing dictionary key | `KeyError` |
| `FormatException` | Parse failure | `ValueError` |
| `NotSupportedException` | Operation not supported by this type | `NotImplementedError` (by design) |
| `NotImplementedException` | Code not written yet | `NotImplementedError` |
| `IOException` | File or stream error | `OSError` |
| `OperationCanceledException` | Cancellation was requested | `asyncio.CancelledError` |

Every exception carries useful properties:

``` csharp
try
{
    var config = new Dictionary<string, string>();
    _ = config["DatabaseUrl"];
}
catch (KeyNotFoundException ex)
{
    Console.WriteLine(ex.GetType().Name);   // KeyNotFoundException
    Console.WriteLine(ex.Message);          // The given key 'DatabaseUrl' was not present in the dictionary.
    Console.WriteLine(ex.StackTrace is not null);  // True
    Console.WriteLine(ex.InnerException is null);  // True
}
```

Guard clauses use static helper methods on the exception types (.NET 6 onwards for `ThrowIfNull`, .NET 8 onwards for most of the others):

``` csharp
static void SendInvoice(string customerEmail, decimal amount)
{
    ArgumentException.ThrowIfNullOrWhiteSpace(customerEmail);
    ArgumentOutOfRangeException.ThrowIfNegativeOrZero(amount);
    // ...
}
```

These helpers use `CallerArgumentExpression`, so the message names the argument for you. See [Attributes and Reflection](attributes_and_reflection.llms.md).

------------------------------------------------------------------------

## 3. throw vs throw ex

Inside a catch block, `throw;` rethrows the current exception and keeps the original stack trace. `throw ex;` throws the same object but resets the stack trace to the current line. You lose the frame where the error really happened.

``` csharp
static void LoadOrders()
{
    try
    {
        Repository.Fetch();   // the real failure is deep in here
    }
    catch (Exception ex)
    {
        Logger.Log(ex);
        throw;        // correct: stack trace still points into Repository.Fetch
        // throw ex;  // wrong: stack trace now starts at this line
    }
}
```

> **WARNING:**
>
> Never write `throw ex;` to rethrow. Use `throw;`. Analyzers flag `throw ex;` as CA2200. Python’s bare `raise` is the same as `throw;`.

To add context, wrap the exception and pass the original as the inner exception. This matches Python’s `raise NewError(...) from e`.

``` csharp
try
{
    var json = File.ReadAllText(path);
}
catch (IOException ex)
{
    throw new ConfigurationException($"Could not read config at {path}", ex);
}
```

Since C# 7, `throw` is also an expression. You can use it in `??`, `?:` and expression-bodied members:

``` csharp
public string Name { get; } = name ?? throw new ArgumentNullException(nameof(name));
```

------------------------------------------------------------------------

## 4. Exception filters with when

A filter adds a condition to a catch clause. The catch runs only when the type matches and the condition is `true`.

``` csharp
try
{
    await httpClient.GetStringAsync("https://api.example.com/orders");
}
catch (HttpRequestException ex) when (ex.StatusCode == HttpStatusCode.NotFound)
{
    Console.WriteLine("No orders yet");
}
catch (HttpRequestException ex) when (ex.StatusCode is >= HttpStatusCode.InternalServerError)
{
    Console.WriteLine("Server error, retry later");
}
```

Filters are better than catching and rethrowing. The filter runs before the stack unwinds. If the filter returns `false`, the exception keeps going as if the catch did not exist. The stack trace and any debugger break point stay at the original throw site.

A common trick uses a filter with a side effect to log without catching:

``` csharp
static bool LogAndContinue(Exception ex)
{
    Logger.Log(ex);
    return false;   // do not catch
}

try
{
    ProcessPayment();
}
catch (Exception ex) when (LogAndContinue(ex))
{
    // never runs
}
```

------------------------------------------------------------------------

## 5. Custom exceptions

Write a custom exception when callers need to catch your error specifically. Derive from `Exception` (not from the old `ApplicationException`). Name it with the `Exception` suffix. Provide the three standard constructors.

``` csharp
public class InsufficientFundsException : Exception
{
    public decimal Balance { get; }
    public decimal Requested { get; }

    public InsufficientFundsException() { }

    public InsufficientFundsException(string message) : base(message) { }

    public InsufficientFundsException(string message, Exception inner) : base(message, inner) { }

    public InsufficientFundsException(decimal balance, decimal requested)
        : base($"Balance {balance} is less than requested {requested}")
    {
        Balance = balance;
        Requested = requested;
    }
}

try
{
    throw new InsufficientFundsException(balance: 40m, requested: 100m);
}
catch (InsufficientFundsException ex)
{
    Console.WriteLine($"{ex.Message} (short by {ex.Requested - ex.Balance})");
}
// Output: Balance 40 is less than requested 100 (short by 60)
```

Guidelines:

- Reuse a built-in type when one fits. `ArgumentException` and `InvalidOperationException` cover most input and state errors.
- Add properties for the data a handler needs, as above. Do not make the handler parse the message.
- Older guidance said to add `[Serializable]` and a serialization constructor. That is obsolete in .NET 8 (binary serialization is removed), so skip it.

------------------------------------------------------------------------

## 6. using statement and using declaration

Python closes resources with `with`. C# uses `using`. It calls `Dispose()` on the object when the block ends, even if an exception is thrown. It compiles to a `try`/`finally`.

``` csharp
using (var reader = new StreamReader("orders.csv"))
{
    Console.WriteLine(reader.ReadLine());
}   // reader.Dispose() runs here
```

C# 8 added the **using declaration**. It has no braces. The object is disposed at the end of the enclosing scope, usually the method. This removes nesting.

``` csharp
static int CountLines(string path)
{
    using var reader = new StreamReader(path);
    int count = 0;
    while (reader.ReadLine() is not null)
        count++;
    return count;
}   // reader.Dispose() runs here
```

Multiple using declarations are disposed in reverse order, like a stack. This matches `contextlib.ExitStack` in Python.

``` csharp
using var connection = new SqlConnection(connectionString);
using var command = connection.CreateCommand();
// command is disposed first, then connection
```

| Python                   | C#                                |
|--------------------------|-----------------------------------|
| `with open(p) as f:`     | `using var f = File.OpenText(p);` |
| `__enter__` / `__exit__` | constructor / `Dispose()`         |
| `async with`             | `await using`                     |
| `ExitStack`              | several using declarations        |

------------------------------------------------------------------------

## 7. IDisposable and IAsyncDisposable

`IDisposable` has one method, `void Dispose()`. Implement it when your class owns an unmanaged resource or another disposable object. The garbage collector frees memory, but it does not close files, sockets or database connections on time. `Dispose` does that deterministically. See [Memory and Performance](memory_and_performance.llms.md) for the GC.

``` csharp
public sealed class ReportWriter : IDisposable
{
    private readonly StreamWriter _writer;
    private bool _disposed;

    public ReportWriter(string path) => _writer = new StreamWriter(path);

    public void WriteLine(string line)
    {
        ObjectDisposedException.ThrowIf(_disposed, this);
        _writer.WriteLine(line);
    }

    public void Dispose()
    {
        if (_disposed) return;
        _writer.Dispose();
        _disposed = true;
    }
}

using var report = new ReportWriter("report.txt");
report.WriteLine("Total: 42");
```

For a `sealed` class that only wraps other managed disposables, this short form is enough. The full “dispose pattern” with `Dispose(bool disposing)` and a finalizer is needed only when you hold a raw OS handle directly. In modern code, wrap such handles in a `SafeHandle` instead.

`IAsyncDisposable` has `ValueTask DisposeAsync()`. Use it when cleanup must do I/O, such as flushing a network stream. Consume it with `await using`. See [Async and Await](async_await.llms.md).

``` csharp
public sealed class AuditLog : IAsyncDisposable
{
    private readonly FileStream _stream = new("audit.log", FileMode.Append);

    public async ValueTask DisposeAsync()
    {
        await _stream.FlushAsync();
        await _stream.DisposeAsync();
    }
}

await using var log = new AuditLog();
```

> **TIP:**
>
> Dispose is idempotent by convention. Calling it twice must be safe. Calling any other member after dispose should throw `ObjectDisposedException`.

------------------------------------------------------------------------

## 8. Exceptions vs the Try pattern

Exceptions in .NET are expensive. A throw captures a stack trace and unwinds frames. That costs microseconds, not nanoseconds. Python leans on “easier to ask forgiveness than permission” (EAFP). C# culture is the opposite for expected failures: check first, or use a `Try` method.

A `Try` method returns `bool` for success and gives the result through an `out` parameter.

``` csharp
string[] inputs = ["8080", "http", "443"];

foreach (var input in inputs)
{
    if (int.TryParse(input, out int port))
        Console.WriteLine($"Port {port}");
    else
        Console.WriteLine($"Skipping '{input}'");
}
// Output:
// Port 8080
// Skipping 'http'
// Port 443
```

The framework uses this pattern widely: `int.TryParse`, `Dictionary.TryGetValue`, `ConcurrentQueue.TryDequeue`. You can write your own. The `[NotNullWhen(true)]` attribute tells the nullable analysis that the out value is set when the method returns `true`.

``` csharp
using System.Diagnostics.CodeAnalysis;

public bool TryFindCustomer(int id, [NotNullWhen(true)] out Customer? customer)
{
    customer = _customers.FirstOrDefault(c => c.Id == id);
    return customer is not null;
}
```

Rules of thumb:

| Situation | Use |
|----|----|
| Failure is normal and frequent (user input, cache miss, lookup) | `Try` method or nullable return |
| Failure is a bug (null argument, broken invariant) | Throw `ArgumentException` or `InvalidOperationException` |
| Failure is rare and the caller cannot fix it locally (disk full, network down) | Throw and let it propagate |
| Control flow in a hot loop | Never exceptions |

------------------------------------------------------------------------

## 9. Summary

| Syntax | Meaning |
|----|----|
| `try { } catch (T ex) { } finally { }` | Handle and clean up |
| `catch (T ex) when (cond)` | Exception filter; does not unwind if `false` |
| `throw;` | Rethrow, keep stack trace |
| `throw ex;` | Avoid: resets stack trace |
| `throw new X("msg", ex)` | Wrap with inner exception |
| `x ?? throw new ...` | Throw expression |
| `ArgumentNullException.ThrowIfNull(x)` | Guard clause helper |
| `class MyException : Exception` | Custom exception, three constructors |
| `using (var r = ...) { }` | Dispose at end of block |
| `using var r = ...;` | C# 8: dispose at end of scope |
| `await using var r = ...;` | Async dispose |
| `IDisposable.Dispose()` | Deterministic cleanup |
| `IAsyncDisposable.DisposeAsync()` | Async cleanup, returns `ValueTask` |
| `bool TryX(..., out T result)` | Try pattern for expected failures |

------------------------------------------------------------------------

Back to top
