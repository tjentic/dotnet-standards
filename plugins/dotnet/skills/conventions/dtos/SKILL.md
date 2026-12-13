---
name: dtos
description: Use when naming, writing or reviewing a C# type that carries data between callers, such as a summary, a DTO or a page of results.
---

# DTO naming

Owns the words for data shapes carried between callers.

Name a data shape with the word of its row, or the plain domain noun if none fits. Repository projections follow `repositories`; HTTP and gRPC bodies follow `aspnetcore:http-api` and `proto`.

| Word | Use when |
|---|---|
| `Venue` (or `VenueEntity`) | The shape is the thing itself; `VenueEntity` where the codebase already suffixes its entities |
| `VenueSummary` | The reduced row of a list |
| `VenueDto` | The application shape would otherwise clash with the same-named entity or domain type |
| `Pagination<T>` (or `IPagination<T>`) | One page of a list |

```csharp
public sealed record Pagination<T>(IReadOnlyList<T> Items, int TotalCount, int PageNumber, int PageSize);
```

## Check

Check that each new data shape's name fits one row, with `Dto` only to avoid a same-named entity or domain type.
