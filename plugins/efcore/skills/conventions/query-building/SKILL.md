---
name: query-building
description: Use when composing an EF Core query in an injected query builder, or deciding the lifetime of a builder and what it may hold.
---

# EF Core query building

Owns injected EF Core query composition, deferred-execution boundaries and builder dependency lifetimes.

Continues the `Order` example in `specification`: the builder reads the clock once, constructs fresh criteria, applies their expression, and adds deterministic ordering with an id tie-breaker.

```csharp
public sealed record ReadyOrdersParameters(IReadOnlyCollection<Guid> Ids);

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

- Name the composition-only collaborator `<Subject>QueryBuilder` with a `Build(source, parameters)` method. `IQueryProvider` is reserved for LINQ provider infrastructure, and the name describes the job, not how the service is built. Reuse an existing shared builder interface when the product has one, with no generic framework added. `Where` is the query-application step here; use the selected shared evaluator when that API owns application.
- The builder's logic is reusable across calls, but each returned `IQueryable` is a new deferred, context-bound expression for that operation, so the service's fields hold none of it, its source, the request, specifications or resolved values (a query is bound to a short-lived, non-thread-safe context).
- Keep the query on the EF provider's path inside `Build`: no `ToList`, `AsEnumerable`, compiled delegates, blocking I/O or terminal async operation. Resolve inputs that need I/O in the owning async operation, with cancellation, before calling the synchronous composition.
- The repository supplies its live context's source and materializes the query with cancellation. The application receives rows, and the deferred `IQueryable` stays inside data access (see `persistence`). Extending the builder keeps the operation's tracking, projection and count and paging semantics.

```csharp
public sealed class OrderRepository
{
    private readonly OrderDbContext context;
    private readonly OrderQueryBuilder queryBuilder;

    public OrderRepository(OrderDbContext context, OrderQueryBuilder queryBuilder)
    {
        this.context = context;
        this.queryBuilder = queryBuilder;
    }

    public async Task<IReadOnlyList<Order>> GetReadyAsync(
        ReadyOrdersParameters parameters, CancellationToken ct = default) =>
        await queryBuilder.Build(context.Orders.AsNoTracking(), parameters)
            .ToListAsync(ct).ConfigureAwait(false);
}
```

## Lifetimes

- Register builders and their dependencies, not leaf specifications, following `dotnet:dependency-injection`. A builder is a singleton when it stores only thread-safe singletons, such as the clock above; a builder that needs a scoped dependency is scoped. `AddDbContext` registers the context as scoped, and the repository shares that scope.
- A singleton captures no scoped context, request or tenant accessor, or context-backed query. Passing the source into `Build` doesn't allow keeping it or using the context concurrently.

```csharp
public static class OrderServices
{
    public static IServiceCollection AddOrderQueries(
        this IServiceCollection services, Action<DbContextOptionsBuilder> configureDatabase)
    {
        services.AddSingleton(TimeProvider.System);
        services.AddSingleton<OrderQueryBuilder>();
        services.AddDbContext<OrderDbContext>(configureDatabase);
        services.AddScoped<OrderRepository>();
        return services;
    }
}
```

`configureDatabase` supplies the application's selected EF provider.

## Check

Check that nothing deferred is kept in a field, `Build` has no terminal operation, I/O inputs are resolved before it, and its lifetime isn't longer than its dependencies'.
