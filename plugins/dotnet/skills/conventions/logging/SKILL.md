---
name: logging
description: Use when adding or changing logging in a .NET project that uses Microsoft.Extensions.Logging, including a temporary debugging probe.
---

# Logging

Owns the project's `Log.cs`, its source-generated `[LoggerMessage]` methods, and the observability rule.

- Every log message is a source-generated `[LoggerMessage]` method, in place of inline `logger.LogInformation`, `LogWarning` or `LogError` calls. Each project owns one `Log.cs`, an `internal static partial class Log`, with one method per message, called as `logger.PublishedOrderEvents(count)`.

```csharp
[LoggerMessage(Level = LogLevel.Information, Message = "Published {Count} order events")]
internal static partial void PublishedOrderEvents(this ILogger logger, int count);
```

- Set `CA1848` to `error` in `.editorconfig`.
- `Log.cs` takes one `#region` per emitting class, named for that class.
- Keep the classic `this ILogger` receiver in a `[LoggerMessage]` declaration; it is the one exception to the `mapping` convention's `extension()` blocks, because the method must be `partial`.
- For a hard-to-trace problem, inject `ILogger<T>` into the relevant class and log the key state. Those loggers stay in production code.
- A one-off investigation probe adds its `[LoggerMessage]` method to `Log.cs`, uses it, and deletes the entry once the bug is fixed.

## Check

Check that every message is a `[LoggerMessage]` method in `Log.cs` and that `CA1848` is an error.
