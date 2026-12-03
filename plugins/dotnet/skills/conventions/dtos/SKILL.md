---
name: dtos
description: Use when naming a C# data shape that carries values between callers, such as a summary, a DTO or a page of results.
---

# DTO naming

Owns the words for data shapes carried between callers.

Name a data shape with the word that fits its row; a shape that fits none takes the plain domain noun. Repository projections follow `repositories`, and HTTP and gRPC bodies follow `proto` and `aspnetcore:http-api`.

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

Check that a new data shape's name fits one row, and that `Dto` appears only to avoid a clash with an entity or domain type of the same name.
