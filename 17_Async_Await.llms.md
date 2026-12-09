# Async and Await

Task and `Task<T>`, the async state machine, ValueTask, WhenAll and WhenAny, cancellation, async streams, ConfigureAwait, the classic traps, and how it all compares to Python asyncio.

Author

Benedict Thekkel

## 1. Task and `Task<T>`

A `Task` represents an operation that will finish later. A `Task<T>` is the same, but it also produces a value of type `T`. They are the C# equivalent of a Python awaitable, and closest to an `asyncio.Task` or `Future`.

``` csharp
using System.Net.Http;

static async Task<int> GetPageLengthAsync(HttpClient client, string url)
{
    string html = await client.GetStringAsync(url);
    return html.Length;
}

using var client = new HttpClient();
int length = await GetPageLengthAsync(client, "https://example.com");
Console.WriteLine(length);
// Output: 1256 (exact value depends on the page)
```

Key points:

- The return type is `Task<int>`, but the method body returns an `int`. The compiler wraps it.
- A method that returns nothing is `async Task`, not `async void` (see section 8).
- The `Async` suffix on method names is a convention, not a rule. Follow it in libraries.
- Top-level statements and `static async Task Main()` both allow `await` at the entry point.

One big difference from Python: **a .NET Task is hot**. Calling an async method starts it immediately. It runs synchronously until the first `await` that has to wait, then returns an incomplete task to the caller. A Python coroutine object does nothing until you await it or wrap it in a task.

``` csharp
static async Task<string> FetchUserAsync(int id)
{
    Console.WriteLine($"Start {id}");
    await Task.Delay(100);
    Console.WriteLine($"End {id}");
    return $"user-{id}";
}

Task<string> pending = FetchUserAsync(1);   // prints "Start 1" right now
Console.WriteLine("Caller continues");
string user = await pending;
// Output:
// Start 1
// Caller continues
// End 1
```

| Python asyncio             | C#                                       |
|----------------------------|------------------------------------------|
| `async def f() -> int`     | `async Task<int> F()`                    |
| `async def f() -> None`    | `async Task F()`                         |
| coroutine object (cold)    | `Task` (hot, already running)            |
| `asyncio.create_task(f())` | just call `F()`; it is already running   |
| `asyncio.sleep(0.1)`       | `Task.Delay(100)`                        |
| `asyncio.run(main())`      | `async Task Main()` or top-level `await` |

------------------------------------------------------------------------

## 2. How await works: the state machine

`async` does not create a thread. The compiler rewrites an async method into a **state machine**: a type that implements `IAsyncStateMachine` (a struct in release builds, so it is boxed to the heap only if the method actually suspends). Each `await` becomes a numbered state. Local variables become fields, so they survive across suspensions.

When the code hits `await someTask`:

1.  It asks the awaiter whether `someTask` is already complete (`IsCompleted`).
2.  If it is complete, execution continues synchronously. No suspension, no allocation for the continuation.
3.  If not, the state machine stores its current state and registers a continuation with the task. Then the method returns to its caller.
4.  When the task finishes, the continuation calls `MoveNext()` on the state machine. It jumps to the saved state and resumes after the `await`.

Here is a simplified picture of what the compiler produces for a two-await method:

``` csharp
// Source
static async Task<int> SumTwoAsync()
{
    int a = await GetNumberAsync();
    int b = await GetNumberAsync();
    return a + b;
}

// Roughly what MoveNext() does (simplified, not real generated code)
// state -1: start
//   awaiter1 = GetNumberAsync().GetAwaiter();
//   if (!awaiter1.IsCompleted) { state = 0; register continuation; return; }
// state 0: resume
//   a = awaiter1.GetResult();
//   awaiter2 = GetNumberAsync().GetAwaiter();
//   if (!awaiter2.IsCompleted) { state = 1; register continuation; return; }
// state 1: resume
//   b = awaiter2.GetResult();
//   builder.SetResult(a + b);
```

This is the same idea as a Python coroutine, which is a generator-based state machine. The difference is who drives it:

- In Python, an **event loop** on one thread drives every coroutine. Nothing runs in parallel unless you use threads or processes.
- In .NET, there is no single event loop. Continuations run on the **thread pool** by default, or on a captured `SynchronizationContext` (UI thread, old ASP.NET). Two continuations can run on two threads at the same time.

So in C#, code after an `await` may run on a different thread from the code before it. Shared state needs the same care as any multithreaded code. In Python asyncio you can usually skip locks between awaits. In C# you cannot.

`await` works on anything with a `GetAwaiter()` method that returns a suitable awaiter, not only on `Task`. That is why `ValueTask`, `Task.Yield()` and custom awaitables work.

### I/O bound vs CPU bound

Real async I/O (sockets, files, HTTP, database drivers) uses no thread while waiting. The OS signals completion and a pool thread runs the continuation. For CPU-bound work, `await` alone does not help. Use `Task.Run` to push it to the thread pool so the caller stays responsive.

``` csharp
// CPU-bound: offload to the thread pool
byte[] hash = await Task.Run(() => SHA256.HashData(largeFile));
```

Unlike Python, CPU work in `Task.Run` runs truly in parallel. .NET has no GIL.

------------------------------------------------------------------------

## 3. ValueTask and `ValueTask<T>`

`Task<T>` is a class, so every async call that completes asynchronously allocates one on the heap. If a method often completes synchronously (cache hit, buffered data), that allocation is waste. `ValueTask<T>` is a struct that holds either the result directly or a `Task<T>`.

``` csharp
public sealed class PriceCache(HttpClient client)
{
    private readonly Dictionary<string, decimal> _cache = new();

    public async ValueTask<decimal> GetPriceAsync(string symbol)
    {
        if (_cache.TryGetValue(symbol, out var price))
            return price;   // no allocation on the hot path

        var text = await client.GetStringAsync($"https://prices.example.com/{symbol}");
        price = decimal.Parse(text);
        _cache[symbol] = price;
        return price;
    }
}
```

`ValueTask` has strict rules, because it may wrap a pooled object that is reused:

- Await it **once**. Do not await the same `ValueTask` twice.
- Do not await it concurrently from two places.
- Do not call `.Result` on it before it completes.
- If you need any of the above, call `.AsTask()` once and use the `Task`.

| Use | When |
|----|----|
| `Task` / `Task<T>` | Default. Public APIs, most application code. |
| `ValueTask` / `ValueTask<T>` | Hot paths that usually complete synchronously, after measuring. Also required by `IAsyncDisposable` and `IAsyncEnumerator<T>`. |

------------------------------------------------------------------------

## 4. Task.WhenAll and Task.WhenAny

Because tasks are hot, concurrency is simple. Start several tasks, then await them together.

`Task.WhenAll` waits for every task. It is the equivalent of `asyncio.gather`.

``` csharp
static async Task<string> GetUserAsync(int id)
{
    await Task.Delay(200);
    return $"user-{id}";
}

var sw = System.Diagnostics.Stopwatch.StartNew();

Task<string>[] tasks = [GetUserAsync(1), GetUserAsync(2), GetUserAsync(3)];
string[] users = await Task.WhenAll(tasks);

Console.WriteLine(string.Join(", ", users));
Console.WriteLine($"{sw.ElapsedMilliseconds} ms");
// Output:
// user-1, user-2, user-3
// about 200 ms, not 600 ms
```

Exceptions with `WhenAll`: if one or more tasks fail, `await Task.WhenAll(...)` throws the **first** exception only. The returned task still holds all of them in `task.Exception.InnerExceptions` (an `AggregateException`).

``` csharp
Task all = Task.WhenAll(tasks);
try
{
    await all;
}
catch
{
    foreach (var ex in all.Exception!.InnerExceptions)
        Console.WriteLine(ex.Message);
}
```

`Task.WhenAny` returns as soon as one task finishes. It returns the finished task itself, not its result. Use it for timeouts or “first response wins”. It matches `asyncio.wait(..., return_when=FIRST_COMPLETED)`.

``` csharp
Task<string> primary = FetchFromAsync("https://eu.example.com/data");
Task<string> backup  = FetchFromAsync("https://us.example.com/data");

Task<string> winner = await Task.WhenAny(primary, backup);
string data = await winner;   // await again to get the value or the exception
```

`WhenAny` does not cancel the losers. They keep running. Cancel them with a token (next section).

For a timeout, .NET 6 added `WaitAsync`:

``` csharp
string body = await client.GetStringAsync(url).WaitAsync(TimeSpan.FromSeconds(5));
// throws TimeoutException after 5 s
```

To process results as they arrive, .NET 9 added `Task.WhenEach`:

``` csharp
await foreach (Task<string> done in Task.WhenEach(tasks))
    Console.WriteLine(await done);
```

For bounded parallelism over many items (like a semaphore around `gather`), use `Parallel.ForEachAsync` (.NET 6):

``` csharp
await Parallel.ForEachAsync(
    orderIds,
    new ParallelOptions { MaxDegreeOfParallelism = 8 },
    async (id, ct) => await ProcessOrderAsync(id, ct));
```

------------------------------------------------------------------------

## 5. Cancellation tokens

.NET cancellation is cooperative and explicit. A `CancellationTokenSource` (CTS) owns the “cancel” button. It hands out `CancellationToken` values, which are read-only views. You pass the token down every async call.

Python cancels by injecting `CancelledError` into the coroutine at its current `await`. .NET never does that. Code must check the token, or pass it to an API that checks it.

``` csharp
static async Task DownloadReportsAsync(
    HttpClient client, IEnumerable<string> urls, CancellationToken cancellationToken)
{
    foreach (var url in urls)
    {
        cancellationToken.ThrowIfCancellationRequested();
        var body = await client.GetStringAsync(url, cancellationToken);
        Console.WriteLine($"{url}: {body.Length} chars");
    }
}

using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(10));   // auto-cancel after 10 s
try
{
    await DownloadReportsAsync(client, reportUrls, cts.Token);
}
catch (OperationCanceledException)
{
    Console.WriteLine("Cancelled");
}
```

Conventions:

- The parameter is named `cancellationToken` and goes last.
- Give it a default in public APIs: `CancellationToken cancellationToken = default`. `default` is `CancellationToken.None`, which never cancels.
- Cancellation surfaces as `OperationCanceledException` (or its subclass `TaskCanceledException`). Catch the base type.
- Dispose the CTS. It may hold a timer.

Link tokens to cancel on either of two conditions, for example a request abort or your own timeout:

``` csharp
public async Task<Order> GetOrderAsync(int id, CancellationToken requestAborted)
{
    using var timeout = CancellationTokenSource.CreateLinkedTokenSource(requestAborted);
    timeout.CancelAfter(TimeSpan.FromSeconds(3));
    return await _repository.LoadAsync(id, timeout.Token);
}
```

In ASP.NET Core, add a `CancellationToken` parameter to a controller action or minimal API handler. The framework binds it to `HttpContext.RequestAborted`, so it fires when the client disconnects.

------------------------------------------------------------------------

## 6. IAsyncEnumerable and await foreach

C# 8 added async streams. An `async` method that returns `IAsyncEnumerable<T>` can both `await` and `yield return`. It is the equivalent of a Python async generator. Consume it with `await foreach`, like `async for`.

``` csharp
using System.Runtime.CompilerServices;

static async IAsyncEnumerable<string> ReadLogLinesAsync(
    string path,
    [EnumeratorCancellation] CancellationToken cancellationToken = default)
{
    using var reader = new StreamReader(path);
    while (await reader.ReadLineAsync(cancellationToken) is { } line)
    {
        yield return line;
    }
}

await foreach (var line in ReadLogLinesAsync("app.log"))
{
    if (line.Contains("ERROR"))
        Console.WriteLine(line);
}
```

The stream is lazy and pulls one item at a time. Memory stays flat no matter how large the source is. EF Core’s `AsAsyncEnumerable()` and ASP.NET Core response streaming use the same interface.

The `[EnumeratorCancellation]` attribute lets a consumer pass a token through `WithCancellation`, even though the consumer did not call the method with one:

``` csharp
await foreach (var line in ReadLogLinesAsync("app.log").WithCancellation(cts.Token))
    Console.WriteLine(line);
```

`IAsyncEnumerable<T>` has LINQ operators in the `System.Linq.Async` package, and they are built into `System.Linq` from .NET 10. See [LINQ](linq.llms.md).

| Python | C# |
|----|----|
| `async def gen(): yield x` | `async IAsyncEnumerable<T> Gen() { yield return x; }` |
| `async for x in gen():` | `await foreach (var x in Gen())` |
| `AsyncIterator[T]` | `IAsyncEnumerable<T>` |

------------------------------------------------------------------------

## 7. ConfigureAwait

By default, `await` captures the current `SynchronizationContext` (or `TaskScheduler`) and resumes the method on it. In a WPF or WinForms app, that means “back on the UI thread”, which is what UI code wants.

`ConfigureAwait(false)` says “I do not need the original context, resume anywhere”.

``` csharp
public async Task<Invoice> LoadInvoiceAsync(int id)
{
    var json = await _http.GetStringAsync($"/invoices/{id}").ConfigureAwait(false);
    return JsonSerializer.Deserialize<Invoice>(json)!;
}
```

When to use it:

| Code | Recommendation |
|----|----|
| General-purpose library (NuGet package) | Use `ConfigureAwait(false)` on every await. Callers may have a UI context. |
| ASP.NET Core app code | Not needed. ASP.NET Core has no `SynchronizationContext`. |
| Console app, worker service | Not needed. No context. |
| UI app code that touches controls after the await | Do not use it. You need to return to the UI thread. |

.NET 8 added `ConfigureAwaitOptions` for finer control, for example `ConfigureAwait(ConfigureAwaitOptions.SuppressThrowing)` to await a task without rethrowing its exception.

Python has no equivalent, because asyncio always resumes on the event loop’s thread.

------------------------------------------------------------------------

## 8. Common traps

### Blocking on async code: .Result and .Wait()

`.Result`, `.Wait()` and `.GetAwaiter().GetResult()` block the calling thread until the task completes. In a context with a single-threaded `SynchronizationContext` this deadlocks:

1.  The UI thread calls `LoadAsync().Result` and blocks.
2.  Inside `LoadAsync`, an `await` finishes and tries to resume on the UI thread.
3.  The UI thread is blocked waiting for `LoadAsync`. Neither side can proceed.

``` csharp
// UI event handler or legacy ASP.NET: DEADLOCK
private void RefreshButton_Click(object sender, EventArgs e)
{
    var data = LoadDataAsync().Result;   // blocks UI thread forever
    grid.DataSource = data;
}

// Fix: async all the way up
private async void RefreshButton_Click(object sender, EventArgs e)
{
    var data = await LoadDataAsync();
    grid.DataSource = data;
}
```

ASP.NET Core has no context, so it does not deadlock the same way. But blocking still wastes a pool thread per request. Under load this causes **thread pool starvation**: requests queue up while threads sit blocked. Throughput collapses.

> **WARNING:**
>
> Async is “all the way down” and “all the way up”. Once a call chain goes async, every caller should `await`. Do not call `.Result` or `.Wait()` on a task that is not already complete. This is the most common source of production async bugs in .NET.

### async void

An `async void` method returns nothing awaitable. The caller cannot wait for it or catch its exceptions. An exception thrown inside it is raised on the `SynchronizationContext`, or on the thread pool if there is none. On the thread pool, it **crashes the process**.

``` csharp
// Bad: caller cannot await, exception may crash the process
async void SaveAuditEntry(string message) => await _db.InsertAsync(message);

// Good
async Task SaveAuditEntryAsync(string message) => await _db.InsertAsync(message);
```

Use `async void` only for event handlers, where the signature is fixed, as in the button example above. Wrap the body in `try`/`catch`.

### Sync over async and async over sync

- **Sync over async**: a synchronous method that blocks on an async one (`.Result`). Avoid it, as above. If you truly must (for example, a constructor or a legacy interface), `Task.Run(() => FooAsync()).GetAwaiter().GetResult()` avoids the context deadlock, but it still blocks a thread.
- **Async over sync**: an “async” method that just wraps blocking code in `Task.Run`. Libraries should not do this. It hides the cost and uses a pool thread. Expose the sync method and let the caller decide to offload.

### Fire and forget

Calling an async method without awaiting it starts it and drops the task. Exceptions are lost silently. The compiler warns (CS4014). If you really want background work, hand it to a proper owner, such as a `BackgroundService` or a `Channel<T>` consumer.

``` csharp
SendWelcomeEmailAsync(user);        // warning CS4014, exceptions vanish
_ = SendWelcomeEmailAsync(user);    // explicit discard, still lost; at least it is visible
```

### Forgetting to return the task

Eliding `async`/`await` with `return SomeAsync();` is slightly faster. But it changes behaviour: exceptions thrown before the first await escape synchronously, and `using` blocks end before the task completes. Keep `async`/`await` unless the method is a trivial pass-through.

``` csharp
// Bug: client is disposed before the request finishes
Task<string> GetAsync(string url)
{
    using var client = new HttpClient();
    return client.GetStringAsync(url);
}
```

### Lock and await

You cannot `await` inside a `lock` block. The compiler rejects it, because the continuation may run on another thread, and a `Monitor` lock is thread-affine. Use `SemaphoreSlim` as an async lock:

``` csharp
private readonly SemaphoreSlim _gate = new(1, 1);

public async Task UpdateBalanceAsync(decimal delta)
{
    await _gate.WaitAsync();
    try
    {
        var balance = await _store.LoadAsync();
        await _store.SaveAsync(balance + delta);
    }
    finally
    {
        _gate.Release();
    }
}
```

`SemaphoreSlim` is the C# version of `asyncio.Lock` or `asyncio.Semaphore`.

------------------------------------------------------------------------

## 9. Comparison to Python asyncio

| Concept | Python asyncio | C# / .NET |
|----|----|----|
| Awaitable unit | coroutine, `Task`, `Future` | `Task`, `Task<T>`, `ValueTask<T>` |
| Start of execution | lazy until awaited or scheduled | eager (hot) on call |
| Scheduler | single-threaded event loop | thread pool plus optional `SynchronizationContext` |
| Parallel CPU work | no (GIL); needs processes | yes, `Task.Run` and `Parallel` |
| Run many, wait all | `asyncio.gather` | `Task.WhenAll` |
| First to finish | `asyncio.wait(FIRST_COMPLETED)` | `Task.WhenAny` |
| As completed | `asyncio.as_completed` | `Task.WhenEach` (.NET 9) |
| Timeout | `asyncio.timeout()` / `wait_for` | `WaitAsync(timeout)` or `CancelAfter` |
| Cancellation | `task.cancel()` raises `CancelledError` at await | `CancellationToken`, cooperative, passed explicitly |
| Async generator | `async def` with `yield` | `async IAsyncEnumerable<T>` with `yield return` |
| Async iteration | `async for` | `await foreach` |
| Async context manager | `async with` | `await using` |
| Lock | `asyncio.Lock` | `SemaphoreSlim(1, 1)` |
| Producer and consumer queue | `asyncio.Queue` | `System.Threading.Channels.Channel<T>` |
| Calling async from sync | `asyncio.run()` | avoid; `await` all the way up |
| Calling sync blocking code | `loop.run_in_executor` / `asyncio.to_thread` | `Task.Run` |

> **NOTE:**
>
> Two habits to unlearn from asyncio. First, a .NET task starts on call, so you do not need `create_task` to get concurrency. Second, code after an `await` may run on another thread, so shared mutable state needs real synchronization.

------------------------------------------------------------------------

## 10. Summary

| Syntax | Meaning |
|----|----|
| `async Task F()` | Async method with no result |
| `async Task<T> F()` | Async method returning `T` |
| `await task` | Suspend until the task completes; unwraps result or rethrows |
| `ValueTask<T>` | Allocation-free result for often-synchronous paths; await once |
| `Task.WhenAll(tasks)` | Wait for all; throws the first exception |
| `Task.WhenAny(tasks)` | Return the first finished task |
| `Task.WhenEach(tasks)` | .NET 9: async stream of tasks as they finish |
| `task.WaitAsync(timeout)` | Await with a timeout |
| `Task.Run(() => work)` | Run CPU-bound work on the thread pool |
| `CancellationTokenSource` / `CancellationToken` | Cooperative cancellation |
| `token.ThrowIfCancellationRequested()` | Check and throw `OperationCanceledException` |
| `async IAsyncEnumerable<T>` + `yield return` | Async stream |
| `await foreach (var x in stream)` | Consume an async stream |
| `await using var r = ...;` | Async dispose |
| `.ConfigureAwait(false)` | Do not resume on captured context (libraries) |
| `SemaphoreSlim.WaitAsync()` | Async-friendly lock |
| Avoid `.Result`, `.Wait()`, `async void` | Deadlocks, starvation, lost exceptions |

------------------------------------------------------------------------

Back to top
