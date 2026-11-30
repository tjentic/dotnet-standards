---
name: logging
description: Use when adding or changing logging in a .NET project that uses Microsoft.Extensions.Logging, including a temporary debugging probe.
---

# Logging

Owns the project's `Log.cs`, its source-generated `[LoggerMessage]` methods, and the observability rule. It applies to projects that use Microsoft.Extensions.Logging.

## Agreed

- Every log message is a source-generated `[LoggerMessage]` method. Don't write inline `logger.LogInformation`, `LogWarning` or `LogError` calls. Each project owns one `Log.cs`, an `internal static partial class Log`, with one method per message, called as `logger.PublishedOrderEvents(count)`. Why: the generator checks `IsEnabled(level)` so a switched-off level costs nothing, and it checks the template against its arguments at compile time. Source: Microsoft [compile-time logging source generation](https://learn.microsoft.com/en-us/dotnet/core/extensions/logger-message-generator); Tommy's decision, TJ Agents [`dotnet:logging`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/logging/SKILL.md).

```csharp
[LoggerMessage(Level = LogLevel.Information, Message = "Published {Count} order events")]
internal static partial void PublishedOrderEvents(this ILogger logger, int count);
```

- Set `CA1848` to `error` in `.editorconfig`. Why: the inline form then fails the build instead of depending on someone remembering, which is why the debugging rule below has no exception. Source: Microsoft [CA1848](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca1848); Tommy's decision, as above.
- `Log.cs` is the one file where `#region` is right: it gathers one member shape, so grouping is the only way to navigate it. Give it one region per emitting class, named for that class. Source: Tommy's decision, as above.
- Keep the `this ILogger` receiver in a `[LoggerMessage]` declaration, because the generator requires it. It is the one exception to the `mapping` convention's `extension()` blocks. Source: Tommy's decision, as above.
- When a problem is hard to trace, inject `ILogger<T>` into the relevant class and log the key state, rather than relying on exceptions or test output alone. Those loggers stay in production code. Why: they make the system observable and aren't debug-only scaffolding. Source: Tommy's decision, as above.
- A one-off investigation probe takes the same route: add its `[LoggerMessage]` method to `Log.cs`, use it, and delete that entry once the bug is fixed. An inline `logger.Log*` call for a quick probe doesn't compile. Source: Tommy's decision, as above.

## Check

For a change that logs, check that every message is a `[LoggerMessage]` method in `Log.cs` and that `CA1848` is an error.
