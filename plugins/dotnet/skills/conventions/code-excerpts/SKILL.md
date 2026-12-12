---
name: code-excerpts
description: Use when quoting C# code in a review, explanation, chat reply, pull request, issue or other written text.
---

# C# code excerpts

Owns how C# is quoted in an explanation.

Quote each file in its own top-level `csharp` block (outside any list item), under a `path:line` line. Copy the code verbatim, replacing usings, namespace wrappers, DI registration and any other line the point doesn't need with `...`.

`Infrastructure/Repositories/OrderRepository.cs:42`

```csharp
...
public async Task<Order?> FindAsync(OrderId id, CancellationToken cancellationToken)
{
    return await dbContext.Orders.FindAsync([id.Value], cancellationToken);
}
```

## Check

Check that each excerpt is verbatim and names its location.
