---
name: logging
description: Use when adding or changing logging in a .NET project that uses Microsoft.Extensions.Logging, including a temporary debugging probe.
---

# Logging

Owns the project's `Log.cs`, its source-generated `[LoggerMessage]` methods, and the observability rule. It applies to projects that use Microsoft.Extensions.Logging.

Unless a rule names its own source, its source is Tommy's decision, recorded in TJ Agents [`dotnet:logging`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/logging/SKILL.md). A rule that cites a reference also rests on that decision.

## Agreed

- Every log message is a source-generated `[LoggerMessage]` method. Don't write inline `logger.LogInformation`, `LogWarning` or `LogError` calls. Each project owns one `Log.cs`, an `internal static partial class Log`, with one method per message, called as `logger.PublishedOrderEvents(count)`. Why: the generator checks `IsEnabled(level)` so a switched-off level costs nothing, and it checks the template against its arguments at compile time.

```csharp
[LoggerMessage(Level = LogLevel.Information, Message = "Published {Count} order events")]
internal static partial void PublishedOrderEvents(this ILogger logger, int count);
```

- Set `CA1848` to `error` in `.editorconfig`. Why: the inline form then fails the build instead of depending on someone remembering, which is why the debugging rule below has no exception.
- `Log.cs` is the one file where `#region` is right: it gathers one member shape, so grouping is the only way to navigate it. Give it one region per emitting class, named for that class.
- Keep the classic `this ILogger` receiver in a `[LoggerMessage]` declaration, and don't move it into an `extension()` block. A `[LoggerMessage]` method must be `partial` ([logging source generation](https://learn.microsoft.com/en-us/dotnet/core/extensions/logging/source-generation)), and Microsoft's [extension member documentation](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/extension) lists methods, properties, indexers and operators as the members of an `extension` block and mentions no partial members. It is the one exception to the `mapping` convention's `extension()` blocks.
- When a problem is hard to trace, inject `ILogger<T>` into the relevant class and log the key state, rather than relying on exceptions or test output alone. Those loggers stay in production code. Why: they make the system observable and aren't debug-only scaffolding.
- A one-off investigation probe takes the same route: add its `[LoggerMessage]` method to `Log.cs`, use it, and delete that entry once the bug is fixed. An inline `logger.Log*` call for a quick probe doesn't compile. The source gives no reason.

## Check

For a change that logs, check that every message is a `[LoggerMessage]` method in `Log.cs` and that `CA1848` is an error.
