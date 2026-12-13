---
name: query-building
description: Use when composing an EF Core query in an injected query builder, deciding a builder's lifetime and what it may hold, or reviewing any of these.
---

# EF Core query building

Owns injected EF Core query composition, deferred-execution boundaries and builder dependency lifetimes.

Continues the `Order` example in `specification`:

```csharp
public sealed class OrderQueryBuilder
{
    private readonly TimeProvider timeProvider;

    public OrderQueryBuilder(TimeProvider timeProvider)
    {
        this.timeProvider = timeProvider;
    }

    public IQueryable<Order> Build(IQueryable<Order> source, ReadyOrdersParameters parameters)
    {
        var asOf = timeProvider.GetUtcNow();
        IPredicateSpecification<Order> specification = new ReadyOrdersSpecification(parameters.Ids, asOf);

        return source.Where(specification.ToExpression())
            .OrderBy(order => order.ReadyAt)
            .ThenBy(order => order.Id);
    }
}
```

- Name the composition-only collaborator `<Subject>QueryBuilder` with `Build(source, parameters)`, naming the job; leave `IQueryProvider` to LINQ provider infrastructure. Reuse the product's shared builder interface where one exists, without adding a generic framework. Apply criteria with `Where`, or with the selected shared evaluator when that API owns application.
- Read the clock once, build fresh criteria per call, and order deterministically with an id tie-breaker.
- Each returned `IQueryable` is a new deferred expression bound to a short-lived, non-thread-safe context, so keep it, its source, the request, specifications and resolved values out of the builder's fields.
- Keep `Build` on the EF provider's path, free of `ToList`, `AsEnumerable`, compiled delegates, blocking I/O and terminal async operations. Resolve inputs needing I/O beforehand in the owning async operation, with cancellation.
- The repository supplies its live context's source and materializes with cancellation, so only rows leave data access (`persistence`). Extending a builder keeps the operation's tracking, projection, and count and paging semantics.

```csharp
public async Task<IReadOnlyList<Order>> GetReadyAsync(
    ReadyOrdersParameters parameters, CancellationToken ct = default) =>
    await queryBuilder.Build(context.Orders.AsNoTracking(), parameters)
        .ToListAsync(ct).ConfigureAwait(false);
```

## Lifetimes

- Register builders and their dependencies, not leaf specifications, under `dotnet:dependency-injection`. Make a builder holding only thread-safe singletons, such as the clock, a singleton; one needing a scoped dependency is scoped. `AddDbContext` registers the context scoped, and the repository shares that scope.
- Keep scoped contexts, request or tenant accessors and context-backed queries out of a singleton. A source passed into `Build` is used for that call only, never kept or used concurrently.

```csharp
services.AddSingleton(TimeProvider.System);
services.AddSingleton<OrderQueryBuilder>();
services.AddDbContext<OrderDbContext>(configureDatabase); // the selected EF provider
services.AddScoped<OrderRepository>();
```

## Check

Check that no field holds anything deferred, `Build` has no terminal operation, I/O inputs are resolved before it, and no builder outlives its dependencies.
