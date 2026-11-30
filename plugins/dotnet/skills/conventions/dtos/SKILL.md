---
name: dtos
description: Use when naming a C# data shape that carries values between callers, such as a summary, a DTO or a page of results.
---

# DTO naming

Owns the words for data shapes carried between callers. A shape that fits none of these takes the plain domain noun. Repository projections follow `repositories`, and HTTP and gRPC bodies follow `proto` and `aspnetcore:http-api`.

Unless a rule names its own source, its source is Tommy's decision, recorded in TJ Agents [`dotnet:dtos`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/dtos/SKILL.md). A rule that cites a reference also rests on that decision.

## Agreed

- Name a data shape with the word that fits its row. Source: Microsoft's web API tutorial (`TodoItem` and `TodoItemDTO`) and dotnet/eShop (`Order`, `OrderSummary`). The source gives no reason.

| Word | Use when |
|---|---|
| `Venue` (or `VenueEntity`) | The shape is the thing itself; `VenueEntity` where the codebase already suffixes its entities |
| `VenueSummary` | The reduced row of a list |
| `VenueDto` | The application shape would otherwise clash with the same-named entity or domain type |
| `Pagination<T>` (or `IPagination<T>`) | One page of a list |

```csharp
public sealed record VenueSummary(Guid Id, string Name);

public sealed record VenueDto(Guid Id, string Name, string City);

public sealed record Pagination<T>(IReadOnlyList<T> Items, int TotalCount, int PageNumber, int PageSize);
```

## Check

For a new data shape, check that its name fits one row, and that `Dto` is used only to avoid a clash with an entity or domain type of the same name.
