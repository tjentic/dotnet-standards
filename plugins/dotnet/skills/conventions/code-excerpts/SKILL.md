---
name: code-excerpts
description: Use when quoting C# source in a review, explanation or other written answer.
---

# C# code excerpts

Owns how C# is quoted in an explanation.

Unless a rule names its own source, its source is Tommy's decision, recorded in TJ Agents [`dotnet:explanation`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/explanation/SKILL.md). A rule that cites a reference also rests on that decision.

## Agreed

- Quote each file in its own top-level `csharp` block, never indented inside a list item, under a `path:line` line. Copy the code verbatim and replace usings, namespace wrappers, DI registration and any other line the point doesn't need with `...`. The source gives no reason.

`Infrastructure/Repositories/OrderRepository.cs:42`

```csharp
...
public async Task<Order?> FindAsync(OrderId id, CancellationToken cancellationToken)
{
    return await dbContext.Orders.FindAsync([id.Value], cancellationToken);
}
```

## Check

For an answer with code excerpts, check that each quotes the source verbatim and names its location.
