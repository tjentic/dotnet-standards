---
name: query-building
description: Use when composing an EF Core query in an injected query builder, or deciding the lifetime of a builder and what it may hold.
---

# EF Core query building

Owns injected EF Core query composition, deferred-execution boundaries and builder dependency lifetimes. It continues the `Order` example in `specification`: the builder reads the clock once, constructs fresh criteria, applies their expression, and adds deterministic ordering with an id tie-breaker.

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

Unless a rule names its own source, its source is Tommy's decision, recorded in TJ Agents [`efcore:query-building`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/efcore/contract/query-building/SKILL.md). A rule that cites a reference also rests on that decision.

## Agreed

- Name the composition-only collaborator `<Subject>QueryBuilder` with a `Build(source, parameters)` method. Reserve [`IQueryProvider`](https://learn.microsoft.com/en-us/dotnet/api/system.linq.iqueryprovider) for LINQ provider infrastructure, and don't put `DI` in the name, which describes how the service is built and not its job. Reuse an existing shared builder interface when the product has one, and add no generic framework. `Where` is the query-application step here; use the selected shared evaluator when that API owns application. Why: it is a house recommendation, because the research found no universally accepted name for this exact DI role.
- The builder's logic is reusable across calls, but each returned `IQueryable` is a new deferred, context-bound expression for that operation. Never keep it, its source, the request, specifications or resolved values in the service's fields. Why: a query is bound to a short-lived, non-thread-safe context. Source: EF Core [how queries work](https://learn.microsoft.com/en-us/ef/core/querying/how-query-works) and [DbContext lifetime](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/).
- Keep the query on the EF provider's path: no `ToList`, `AsEnumerable`, compiled delegates, blocking I/O or terminal async operation inside `Build`. Resolve inputs that need I/O in the owning async operation, with cancellation, before calling the synchronous composition. The source gives no reason.
- The repository supplies its live context's source and materializes the query with cancellation. The application receives rows, and the deferred `IQueryable` stays inside data access (see `persistence`). Keep the operation's tracking, projection and count and paging semantics when you extend the builder. The source gives no reason.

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

### Lifetimes

- Register builders and their dependencies, not leaf specifications, and follow `dotnet:dependency-injection` for registration. A builder can be a singleton when it stores only thread-safe singletons, such as the clock above; a builder that needs a scoped dependency is scoped. `AddDbContext` registers the context as scoped, and the repository shares that scope. Why: the builder above can be a singleton because it stores only the thread-safe singleton clock.
- Never capture a scoped context, a request or tenant accessor, or a context-backed query in a singleton. Passing the source into `Build` doesn't allow keeping it or using the context concurrently. The source gives no reason.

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

`configureDatabase` supplies the application's selected EF provider. Source: Ardalis [specification evaluator](https://specification.ardalis.com/usage/use-specification-repository-pattern.html) for applying criteria without placing service resolution inside them.

## Check

For a query builder, check that nothing deferred is kept in a field, that `Build` has no terminal operation, that I/O inputs are resolved before it, and that its lifetime isn't longer than its dependencies'.
