# Delegates, Lambdas and Events

Delegate types, Func and Action, lambdas, closures, multicast delegates and events.

Author

Benedict Thekkel

## 1. Delegates: Typed Function References

A delegate is a type that describes a method signature. A delegate instance holds a reference to a method that matches it.

In Python, every function is already an object, and `Callable[[int], str]` is only a hint. C# needs a declared type for “a function from `int` to `string`”. A delegate is that type. The compiler checks every assignment and call against the signature.

``` csharp
public delegate decimal PriceRule(decimal price);

static decimal TenPercentOff(decimal p) => p * 0.9m;

PriceRule rule = TenPercentOff;    // method group conversion
Console.WriteLine(rule(100m));     // Output: 90.0
Console.WriteLine(rule.Invoke(50m)); // Output: 45.0
```

### Instance methods capture their target

A delegate to an instance method stores both the method and the object. The object stays alive as long as the delegate does.

``` csharp
public class TaxCalculator(decimal rate)   // C# 12: primary constructor
{
    public decimal Apply(decimal price) => price * (1 + rate);
}

var gst = new TaxCalculator(0.10m);
PriceRule withTax = gst.Apply;
Console.WriteLine(withTax(200m));        // Output: 220.00
Console.WriteLine(withTax.Target == gst); // Output: True
```

------------------------------------------------------------------------

## 2. Func, Action and Predicate

You rarely declare your own delegate types. The base library provides generic ones that cover almost every signature.

| Type                    | Signature             | Python hint equivalent     |
|-------------------------|-----------------------|----------------------------|
| `Action`                | `() -> void`          | `Callable[[], None]`       |
| `Action<T1, T2>`        | `(T1, T2) -> void`    | `Callable[[T1, T2], None]` |
| `Func<TResult>`         | `() -> TResult`       | `Callable[[], R]`          |
| `Func<T1, T2, TResult>` | `(T1, T2) -> TResult` | `Callable[[T1, T2], R]`    |
| `Predicate<T>`          | `T -> bool`           | `Callable[[T], bool]`      |

The last type argument of `Func` is always the return type. Both families go up to 16 parameters.

``` csharp
Action<string> log = msg => Console.WriteLine($"[log] {msg}");
Func<int, int, int> add = (a, b) => a + b;
Predicate<string> isBlank = string.IsNullOrWhiteSpace;

log($"sum={add(2, 3)}");          // Output: [log] sum=5
Console.WriteLine(isBlank("  ")); // Output: True
```

### When to declare a custom delegate

Declare your own type when you need `ref`, `out` or `in` parameters, which `Func` cannot express. Also declare one when a name documents intent better, as in `PriceRule` above.

``` csharp
public delegate bool TryParser<T>(string text, out T value);

TryParser<int> parse = int.TryParse;
Console.WriteLine(parse("42", out var n) ? n : -1);   // Output: 42
```

> **NOTE:**
>
> `Func<int, bool>` and `Predicate<int>` have the same signature but are different types. You cannot assign one to the other directly. Most modern APIs, including LINQ, use `Func`. Prefer it.

------------------------------------------------------------------------

## 3. Lambda Expressions

A lambda is an anonymous function. The compiler converts it to a delegate (or to an expression tree, see [LINQ](linq.llms.md)).

``` csharp
Func<int, int> square = x => x * x;             // expression body
Func<int, int, int> max = (a, b) => a > b ? a : b;
Action greet = () => Console.WriteLine("Hi");

Func<string, string> slugify = title =>
{
    var lower = title.Trim().ToLowerInvariant();  // statement body
    return lower.Replace(' ', '-');
};

Console.WriteLine(slugify(" Hello World "));     // Output: hello-world
```

Unlike Python’s `lambda`, a C# lambda can hold any number of statements.

### Natural type (C# 10)

Since C# 10, a lambda has a natural type when the compiler can infer one. You can then use `var`.

``` csharp
var parse = (string s) => int.Parse(s);   // Func<string, int>
var check = bool (int x) => x > 0;        // explicit return type
```

### Recent lambda features

| Feature | Version | Example |
|----|----|----|
| Discard parameters | C# 9 | `(_, _) => 0` |
| `static` lambda (no capture allowed) | C# 9 | `static x => x * 2` |
| Natural type, explicit return type | C# 10 | `var f = int (string s) => s.Length;` |
| Attributes on lambdas | C# 10 | `[Obsolete] () => 1` |
| Default parameter values | C# 12 | `var inc = (int x, int by = 1) => x + by;` |

A `static` lambda guarantees no capture, so no closure object gets allocated. Use it in hot paths.

------------------------------------------------------------------------

## 4. Closures and the Loop Capture Trap

A lambda can read and write local variables from the enclosing method. The lambda captures the **variable**, not its current value.

The compiler implements this by moving captured locals into a hidden class (a “display class”). The method and the lambda then share one instance of that class.

``` csharp
int counter = 0;
Action increment = () => counter++;

increment();
increment();
Console.WriteLine(counter);   // Output: 2
```

Python closures behave the same for reads. To write, Python needs `nonlocal`. C# does not.

### The trap: one variable, many lambdas

A `for` loop declares its variable once, outside the loop body. Every lambda captures that same variable.

``` csharp
var actions = new List<Action>();
for (int i = 0; i < 3; i++)
    actions.Add(() => Console.Write(i));

foreach (var a in actions) a();
// Output: 333
```

The fix is to copy the value into a variable declared inside the body. Each iteration then gets a fresh variable.

``` csharp
var fixedActions = new List<Action>();
for (int i = 0; i < 3; i++)
{
    int copy = i;
    fixedActions.Add(() => Console.Write(copy));
}

foreach (var a in fixedActions) a();
// Output: 012
```

> **WARNING:**
>
> `foreach` changed in C# 5. Its loop variable is now fresh on each iteration, so `foreach (var x in items) list.Add(() => x);` is safe. The `for` loop did not change and still captures one shared variable. Python has the same trap with `[lambda: i for i in range(3)]`, fixed with `lambda i=i: i`.

### Closures cost an allocation

Capture allocates a display class object and a delegate. In a hot loop, this adds GC pressure. Pass state through parameters, or use a `static` lambda, when it matters.

------------------------------------------------------------------------

## 5. Multicast Delegates

Every delegate type in C# is multicast. A delegate instance holds an invocation list. `+` and `+=` append to it, `-` and `-=` remove from it.

``` csharp
Action<string> notify = s => Console.WriteLine($"email: {s}");
notify += s => Console.WriteLine($"sms: {s}");
notify += s => Console.WriteLine($"push: {s}");

notify("Order shipped");
// Output:
// email: Order shipped
// sms: Order shipped
// push: Order shipped

Console.WriteLine(notify.GetInvocationList().Length);   // Output: 3
```

Delegates are immutable. `+=` creates a new delegate and assigns it back. This makes them safe to read from another thread without locks.

### Rules worth knowing

| Behaviour | Detail |
|----|----|
| Order | Handlers run in the order added, synchronously |
| Return value | Only the last handler’s return value is kept |
| Exceptions | One throwing handler stops the rest |
| Removal | `-=` removes the last matching entry; a new lambda never matches an old one |
| Empty list | Removing the last handler gives `null` |

The removal rule matters. Two identical lambda expressions are two different delegates, so `notify -= s => ...` removes nothing. Keep a reference if you plan to unsubscribe.

------------------------------------------------------------------------

## 6. Events and the Observer Pattern

An event is a delegate field with restricted access. Outside the declaring class, code can only `+=` and `-=`. Only the owner can raise the event or replace the list.

This is the reason events exist. With a public delegate field, any subscriber could write `OnChanged = null` and remove every other subscriber, or call it directly.

``` csharp
public class Thermostat
{
    public event Action<double>? TemperatureChanged;

    private double _current;

    public double Current
    {
        get => _current;
        set
        {
            if (value == _current) return;
            _current = value;
            TemperatureChanged?.Invoke(value);   // null when nobody subscribed
        }
    }
}

var t = new Thermostat();
t.TemperatureChanged += temp => Console.WriteLine($"Display: {temp}C");
t.TemperatureChanged += temp => { if (temp > 30) Console.WriteLine("Alarm"); };

t.Current = 31.5;
// Output:
// Display: 31.5C
// Alarm

// t.TemperatureChanged = null;    // error CS0070: only += and -= allowed outside the class
// t.TemperatureChanged(20);       // error: cannot invoke from outside
```

The `?.Invoke` pattern reads the field once. That avoids a race where the last subscriber unsubscribes between the null check and the call.

| Python analogue                              | C#                          |
|----------------------------------------------|-----------------------------|
| Django signals: `post_save.connect(handler)` | `obj.Saved += handler`      |
| `signal.send(sender, **kwargs)`              | `Saved?.Invoke(this, args)` |
| `disconnect(handler)`                        | `obj.Saved -= handler`      |

------------------------------------------------------------------------

## 7. `EventHandler<TEventArgs>` and the Standard Pattern

.NET has a standard event shape. Library and framework code follows it, so your events should too.

- The delegate type is `EventHandler` or `EventHandler<TEventArgs>`.
- The signature is `(object? sender, TEventArgs e)`.
- The data type derives from `EventArgs` (no longer required since .NET Core, but still the convention).
- A `protected virtual void OnXxx(...)` method raises the event, so subclasses can hook in.

``` csharp
public class OrderPlacedEventArgs(int orderId, decimal total) : EventArgs
{
    public int OrderId { get; } = orderId;
    public decimal Total { get; } = total;
}

public class OrderService
{
    public event EventHandler<OrderPlacedEventArgs>? OrderPlaced;

    public void Place(int id, decimal total)
    {
        // save to database here
        OnOrderPlaced(new OrderPlacedEventArgs(id, total));
    }

    protected virtual void OnOrderPlaced(OrderPlacedEventArgs e) =>
        OrderPlaced?.Invoke(this, e);
}

var service = new OrderService();
EventHandler<OrderPlacedEventArgs> audit =
    (sender, e) => Console.WriteLine($"Order {e.OrderId}: {e.Total:C}");

service.OrderPlaced += audit;
service.Place(1001, 59.90m);   // Output: Order 1001: $59.90 (format depends on culture)
service.OrderPlaced -= audit;  // works because we kept the reference
```

### Memory leaks through events

The publisher holds a reference to every subscriber’s delegate, and each delegate holds its target object. A long-lived publisher therefore keeps short-lived subscribers alive. Unsubscribe in `Dispose` when the subscriber has a shorter lifetime than the publisher.

> **TIP:**
>
> For async work, events are a poor fit: handlers return `void`, so you cannot await them or catch their exceptions. Use a `Func<T, Task>` callback, a channel, or a message bus instead. See [Async and Await](async_await.llms.md).

------------------------------------------------------------------------

## 8. Summary

| Syntax | Meaning |
|----|----|
| `delegate R Name(T x);` | Declare a delegate type |
| `Action<T>` / `Func<T, R>` / `Predicate<T>` | Built-in delegate types |
| `x => x * 2` | Expression lambda |
| `(a, b) => { ...; return r; }` | Statement lambda |
| `static x => x + 1` | Lambda that cannot capture (C# 9) |
| `var f = (int x) => x;` | Natural type (C# 10) |
| `d += handler` / `d -= handler` | Multicast add / remove |
| `d?.Invoke(args)` | Safe call when the list may be empty |
| `public event EventHandler<TArgs>? Name;` | Standard event declaration |
| `(object? sender, TArgs e)` | Standard handler signature |
| `int copy = i;` inside a `for` body | Fix for the loop capture trap |

------------------------------------------------------------------------

Back to top
