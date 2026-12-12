---
name: logging
description: Use when adding, changing or reviewing logging in .NET code that uses ILogger or Microsoft.Extensions.Logging, including a temporary debugging probe.
---

# Logging

Owns the project's `Log.cs`, its source-generated `[LoggerMessage]` methods, and the observability rule.

- Write every log message as a source-generated `[LoggerMessage]` method, not an inline `logger.LogInformation`, `LogWarning` or `LogError` call, in the project's one `Log.cs` (`internal static partial class Log`), one method per message, called as `logger.PublishedOrderEvents(count)`.

```csharp
[LoggerMessage(Level = LogLevel.Information, Message = "Published {Count} order events")]
internal static partial void PublishedOrderEvents(this ILogger logger, int count);
```

- Set `CA1848` to `error` in `.editorconfig`.
- Give `Log.cs` one `#region` per emitting class, named for that class.
- Keep the classic `this ILogger` receiver on a `[LoggerMessage]` method, which must be `partial`: the one exception to `mapping`'s `extension()` blocks.
- For a hard-to-trace problem, inject `ILogger<T>` into the relevant class and log the key state; those loggers stay in production code. Add a one-off probe's `[LoggerMessage]` method to `Log.cs` and delete it once the bug is fixed.

## Check

Check that every message is a `[LoggerMessage]` method in `Log.cs` and that `CA1848` is an error.
