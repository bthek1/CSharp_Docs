# Strings

Immutability, literals, interpolation, raw string literals, comparison, StringBuilder, formatting and `Span<char>` basics.

Author

Benedict Thekkel

## 1. Strings Are Immutable UTF-16

`string` is an alias for `System.String`. It is a reference type, but it behaves like a value in most code: `==` compares the text, and no operation changes a string in place. Every “modifying” method returns a new string. Python’s `str` works the same way.

``` csharp
string status = "pending";
status.ToUpper();                 // result discarded: status is unchanged
Console.WriteLine(status);
// Output: pending

string shouted = status.ToUpper();
Console.WriteLine(shouted);
// Output: PENDING
```

Immutability is what makes strings safe as dictionary keys and safe to share across threads without locks.

The internal encoding is UTF-16. A `char` is one 16-bit UTF-16 code unit, not one Unicode character. Characters outside the Basic Multilingual Plane, such as most emoji, take two `char` values (a surrogate pair). So `Length` counts code units. Python 3’s `len()` counts code points, so the two disagree for such text.

``` csharp
string rocket = "\U0001F680";                 // one emoji
Console.WriteLine(rocket.Length);
Console.WriteLine(rocket.EnumerateRunes().Count());
// Output: 2
// Output: 1
```

`Rune` represents one Unicode code point. For user-visible characters (grapheme clusters, such as a letter plus a combining accent), use `System.Globalization.StringInfo`.

### null vs empty

A `string` variable can be `null`, which is not the same as `""`. Use the static helpers to test for both.

| Check                          | True for                     |
|--------------------------------|------------------------------|
| `s is null`                    | `null` only                  |
| `s.Length == 0`                | `""` only (throws on `null`) |
| `string.IsNullOrEmpty(s)`      | `null`, `""`                 |
| `string.IsNullOrWhiteSpace(s)` | `null`, `""`, `" "`          |

------------------------------------------------------------------------

## 2. Literals and Escapes

| Form | Example | Notes |
|----|----|----|
| Regular | `"Line 1\nLine 2"` | Backslash escapes are processed |
| Verbatim | `@"C:\logs\app.log"` | No escapes; `""` inserts one quote; can span lines |
| Interpolated | `$"Total: {total}"` | Expressions in braces |
| Interpolated verbatim | `$@"{dir}\app.log"` | Both; `@$` order also works |
| Raw (C# 11) | `"""He said "hi"."""` | No escapes at all; see section 4 |
| UTF-8 (C# 11) | `"OK"u8` | A `ReadOnlySpan<byte>` of UTF-8 bytes, not a `string` |
| Char | `'A'` | Single quotes, one `char` |

Common escapes: `\n`, `\r`, `\t`, `\\`, `\"`, `\0`, `\u00E9` (4 hex digits), `\U0001F680` (8 hex digits). C# 13 added `\e` for the ESC character, used in terminal colour codes.

``` csharp
string logPath = @"C:\logs\app.log";
string quoted = @"She said ""ship it""";
string tabbed = "SKU\tQty";

Console.WriteLine(logPath);
Console.WriteLine(quoted);
Console.WriteLine(tabbed);
// Output: C:\logs\app.log
// Output: She said "ship it"
// Output: SKU, a tab, then Qty
```

Python’s `r"..."` is the nearest match to `@"..."`. The difference is quotes: Python raw strings still treat `\"` specially, while verbatim strings use `""`.

------------------------------------------------------------------------

## 3. Interpolation

`$"..."` is the C# f-string. Format specifiers and alignment are covered in [Operators and Expressions](operators_and_expressions.llms.md). This section covers what is specific to strings.

``` csharp
string customer = "Grace";
int orders = 3;
decimal spent = 412.5m;

string summary = $"{customer} placed {orders} order{(orders == 1 ? "" : "s")} totalling {spent:F2}";
Console.WriteLine(summary);
// Output: Grace placed 3 orders totalling 412.50
```

Since C# 10, the compiler turns interpolation into calls on an interpolated string handler. It writes the parts straight into a pooled buffer, with no boxing of value types. So `$"..."` is usually as fast as manual concatenation. Logging libraries use the same mechanism to skip formatting entirely when a log level is disabled.

Since C# 11, an interpolation hole may contain newlines. This helps with long expressions such as a switch expression inside the braces.

`string.Format` is the older form with numbered placeholders, like Python’s `str.format`. You still see it in resource files and older code.

``` csharp
string template = "Order {0} ships in {1} days";
Console.WriteLine(string.Format(template, "A-17", 3));
// Output: Order A-17 ships in 3 days
```

------------------------------------------------------------------------

## 4. Raw String Literals (C# 11)

A raw string starts and ends with three or more double quotes. Nothing inside is an escape, so JSON, regex, SQL and Windows paths go in as-is. This is the C# answer to Python’s triple-quoted strings, with better indentation handling.

``` csharp
var query = """
    SELECT id, name
    FROM products
    WHERE price > 100
      AND name LIKE "%hub%"
    """;
Console.WriteLine(query);
// Output: SELECT id, name
// Output: FROM products
// Output: WHERE price > 100
// Output:   AND name LIKE "%hub%"
```

Rules for multi-line raw strings:

1.  The opening `"""` must be followed by a newline. Content starts on the next line.
2.  The closing `"""` must be on its own line.
3.  The whitespace before the closing `"""` is removed from every line. Here that strips the four spaces of code indentation, and keeps the extra two before `AND`.
4.  Every content line must start with at least that whitespace. Otherwise the build fails.

Python needs `textwrap.dedent` for the same result.

To include `"""` in the content, open and close with four quotes instead.

### Interpolated raw strings

Prefix `$` to interpolate. The number of `$` signs sets how many braces open a hole. With `$$`, a single `{` is literal text and `{expr}` is a hole. That makes JSON templates readable.

``` csharp
string sku = "CAB-001";
int quantity = 40;

var json = $$"""
    {
      "sku": "{{sku}}",
      "quantity": {{quantity}}
    }
    """;
Console.WriteLine(json);
// Output: {
// Output:   "sku": "CAB-001",
// Output:   "quantity": 40
// Output: }
```

> **TIP:**
>
> Do not build JSON by hand in real code. Use `System.Text.Json.JsonSerializer`, which escapes values correctly. Raw strings are best for test fixtures, SQL text and regex patterns.

------------------------------------------------------------------------

## 5. Common String Methods

Most Python methods have a direct C# equivalent with a `PascalCase` name.

| Python | C# | Notes |
|----|----|----|
| `len(s)` | `s.Length` | A property, not a method |
| `s.upper()`, `s.lower()` | `s.ToUpperInvariant()`, `s.ToLowerInvariant()` | Plain `ToUpper()` uses the current culture |
| `s.strip()` | `s.Trim()` | Also `TrimStart()`, `TrimEnd()`, `Trim('/')` |
| `s.split(",")` | `s.Split(',')` | Options below |
| `",".join(xs)` | `string.Join(",", xs)` | Static method on `string` |
| `"hub" in s` | `s.Contains("hub")` |  |
| `s.startswith("A")` | `s.StartsWith("A", StringComparison.Ordinal)` | See section 6 |
| `s.replace("a", "b")` | `s.Replace("a", "b")` |  |
| `s.find("x")` | `s.IndexOf('x')` | Returns -1 when absent; no `index()` that throws |
| `s[2:5]` | `s[2..5]` or `s.Substring(2, 3)` | `Substring` takes a length, not an end |
| `s.zfill(5)` | `s.PadLeft(5, '0')` | Also `PadRight` |
| `"-" * 20` | `new string('-', 20)` | For a char; repeat a string with `string.Concat(Enumerable.Repeat(s, n))` |
| `s.isdigit()` | `s.All(char.IsDigit)` | LINQ over the chars |
| `s.count("a")` | `s.Count(c => c == 'a')` | LINQ, for a single char |
| `not s.strip()` | `string.IsNullOrWhiteSpace(s)` | Also handles `null` |

``` csharp
string raw = "  cable, hub,,dock ,  ";

string[] parts = raw.Split(',', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries);
Console.WriteLine(string.Join("|", parts));
// Output: cable|hub|dock

string sku = "CAB-0042";
Console.WriteLine(sku[..3]);
Console.WriteLine(sku.Substring(4, 4));
Console.WriteLine(sku.IndexOf('-'));
// Output: CAB
// Output: 0042
// Output: 3
```

`StringSplitOptions.TrimEntries` (.NET 5) trims each part. Combined with `RemoveEmptyEntries`, it gives what most people expect from Python’s `[p.strip() for p in s.split(",") if p.strip()]`.

------------------------------------------------------------------------

## 6. Comparison and Culture

`==` and `string.Equals(a, b)` compare ordinally: the exact UTF-16 code units, case-sensitive. That is the same as Python’s `==`.

Some other methods use the current culture by default. Culture-aware comparison applies language rules, such as treating certain letter sequences as equal, or the Turkish dotted and dotless “i”. That is right for sorting names in a UI and wrong for identifiers, file paths, protocol tokens and keys.

| Method | Default comparison |
|----|----|
| `==`, `Equals`, `Contains`, `Replace` | Ordinal |
| `StartsWith(string)`, `EndsWith(string)`, `IndexOf(string)` | Current culture |
| `CompareTo`, `string.Compare`, `List<string>.Sort()` | Current culture |
| `ToUpper()`, `ToLower()` | Current culture |

> **WARNING:**
>
> Pass a `StringComparison` explicitly for anything that is not user-facing text: `StringComparison.Ordinal` or `StringComparison.OrdinalIgnoreCase`. The code analysers (CA1307, CA1309, CA1310) flag calls that rely on the culture default.

``` csharp
string header = "Content-Type";

Console.WriteLine(header.Equals("content-type", StringComparison.OrdinalIgnoreCase));
Console.WriteLine(header.StartsWith("content", StringComparison.OrdinalIgnoreCase));
// Output: True
// Output: True

// Case-insensitive dictionary keys, like HTTP headers.
var headers = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase)
{
    ["Content-Type"] = "application/json",
};
Console.WriteLine(headers["content-type"]);
// Output: application/json
```

`StringComparer` is the object form of `StringComparison`. Pass it to dictionaries, sets and sort methods. Python has no equivalent; you would normalise keys with `.lower()` yourself.

------------------------------------------------------------------------

## 7. StringBuilder

Because strings are immutable, `s += x` in a loop copies the whole string each time. For n appends that is O(n^2) work. CPython has an in-place optimisation for this case; .NET does not. `System.Text.StringBuilder` is a growable buffer that avoids the copies.

``` csharp
using System.Text;

var lines = new[] { ("cable", 40), ("hub", 0), ("dock", 7) };

var report = new StringBuilder();
report.AppendLine("Item   Qty");
foreach (var (item, qty) in lines)
{
    report.Append(item.PadRight(7)).Append(qty).AppendLine();
}
report.Append($"Total: {lines.Sum(l => l.Item2)}");   // interpolation appends directly

Console.WriteLine(report.ToString());
// Output: Item   Qty
// Output: cable  40
// Output: hub    0
// Output: dock   7
// Output: Total: 47
```

| Situation | Use |
|----|----|
| A few pieces, known up front | `$"..."` or `+` |
| Joining a collection with a separator | `string.Join` |
| Many appends in a loop or across methods | `StringBuilder` |
| Hot path, fixed maximum size | `string.Create` or a `Span<char>` buffer |

`Append` returns the builder, so calls chain. Since .NET 6, `Append($"...")` with an interpolated string writes into the builder directly, with no temporary string.

------------------------------------------------------------------------

## 8. Formatting Numbers and Dates

`ToString(format)` and format specifiers in interpolation share one system. Standard formats are a letter plus an optional precision. Custom formats use pattern characters.

| Format | Value | Result (invariant culture) |
|----|----|----|
| `F2` | `1234.567` | `1234.57` |
| `N2` | `1234.567` | `1,234.57` |
| `N0` | `1234567` | `1,234,567` |
| `C2` | `9.5m` | culture currency symbol and format |
| `P1` | `0.125` | `12.5 %` |
| `D6` | `42` | `000042` |
| `X4` | `255` | `00FF` |
| `E2` | `1234.5` | `1.23E+003` |
| `0.00` | `3.14159` | `3.14` |
| `#,##0.0` | `12345.67` | `12,345.7` |
| `yyyy-MM-dd` | a `DateTime` | `2026-12-05` |
| `HH:mm:ss` | a `DateTime` | `14:30:00` (24-hour) |
| `O` | a `DateTimeOffset` | ISO 8601 round-trip, e.g. `2026-12-05T14:30:00.0000000+00:00` |

Date pattern letters are case-sensitive. `MM` is month and `mm` is minutes. `HH` is 24-hour and `hh` is 12-hour.

Every format uses the current culture unless you pass one. A server in Germany prints `1.234,57` for `N2`. For logs, files, APIs and anything a program reads back, use `CultureInfo.InvariantCulture`.

``` csharp
using System.Globalization;

decimal amount = 1234.567m;
var german = CultureInfo.GetCultureInfo("de-DE");

Console.WriteLine(amount.ToString("N2", german));
Console.WriteLine(amount.ToString("N2", CultureInfo.InvariantCulture));
// Output: 1.234,57
// Output: 1,234.57

var shippedAt = new DateTime(2026, 12, 5, 14, 30, 0);
Console.WriteLine(string.Create(CultureInfo.InvariantCulture, $"Shipped {shippedAt:yyyy-MM-dd HH:mm}, value {amount:F2}"));
// Output: Shipped 2026-12-05 14:30, value 1234.57
```

`string.Create(provider, $"...")` (.NET 6) formats a whole interpolated string with one culture. `FormattableString.Invariant($"...")` does the same in older code.

Parsing takes a culture too: `decimal.Parse("1234.57", CultureInfo.InvariantCulture)`. Without it, a German machine reads that text as 123457.

------------------------------------------------------------------------

## 9. `Span<char>` Basics

`ReadOnlySpan<char>` is a view over a run of characters: a pointer plus a length. Slicing a span creates a new view. It does not copy or allocate. Slicing a `string` with `Substring` or `s[2..5]` always allocates a new string.

This matters when you parse a lot of text, for example a large CSV or log file. Python has `memoryview` for bytes, but nothing similar for `str`.

``` csharp
using System.Globalization;

ReadOnlySpan<char> line = "CAB-0042,USB cable,9.50";

int firstComma = line.IndexOf(',');
ReadOnlySpan<char> sku = line[..firstComma];             // a view, no allocation
ReadOnlySpan<char> rest = line[(firstComma + 1)..];
int secondComma = rest.IndexOf(',');
ReadOnlySpan<char> priceText = rest[(secondComma + 1)..];

int skuNumber = int.Parse(sku[4..]);                     // parses directly from the span
decimal price = decimal.Parse(priceText, CultureInfo.InvariantCulture);

Console.WriteLine($"{skuNumber} {price}");
// Output: 42 9.50
```

A string converts to `ReadOnlySpan<char>` implicitly, or with `AsSpan()`. Most parsing APIs (`int.Parse`, `decimal.Parse`, `DateTime.Parse`) and many string-like methods (`IndexOf`, `StartsWith`, `Trim`, `SequenceEqual`) have span overloads. Call `ToString()` on a span only when you need a real `string`.

.NET 8 added `Split` on spans. It writes the boundaries into a `Span<Range>` you provide, so splitting allocates nothing:

``` csharp
ReadOnlySpan<char> csv = "cable,hub,dock";
Span<Range> fields = stackalloc Range[3];
int count = csv.Split(fields, ',');

for (int i = 0; i < count; i++)
{
    Console.WriteLine(csv[fields[i]].ToString());
}
// Output: cable
// Output: hub
// Output: dock
```

Spans are `ref struct` types, so the compiler keeps them on the stack. That buys safety and speed, with limits: a span cannot be a field of a class, cannot be captured by a lambda, and cannot be held across an `await`. Use `ReadOnlyMemory<char>` when you need to store a slice. The full story is in [Memory and Performance](memory_and_performance.llms.md).

------------------------------------------------------------------------

## 10. Summary

| Concept | Syntax |
|----|----|
| Length in UTF-16 units | `s.Length` |
| Empty or blank check | `string.IsNullOrWhiteSpace(s)` |
| Verbatim (paths) | `@"C:\logs\app.log"` |
| Interpolation | `$"{name} owes {amount:F2}"` |
| Raw string (C# 11) | `"""` on its own lines; closing quotes set the indent |
| Interpolated raw (C# 11) | `$$"""` with `{expr}` holes |
| UTF-8 bytes (C# 11) | `"OK"u8` |
| Split and clean | `s.Split(',', options)` with `RemoveEmptyEntries` and `TrimEntries` |
| Join | `string.Join(", ", items)` |
| Slice | `s[2..5]` or `s.Substring(2, 3)` |
| Ordinal compare | `a.Equals(b, StringComparison.OrdinalIgnoreCase)` |
| Case-insensitive keys | `new Dictionary<string, T>(StringComparer.OrdinalIgnoreCase)` |
| Many appends | `var sb = new StringBuilder(); sb.Append(x); sb.ToString()` |
| Invariant formatting | `x.ToString("N2", CultureInfo.InvariantCulture)` |
| Invariant interpolation | `string.Create(CultureInfo.InvariantCulture, $"...")` |
| Zero-copy view | `ReadOnlySpan<char> part = text.AsSpan()[..5];` |

------------------------------------------------------------------------

Back to top
