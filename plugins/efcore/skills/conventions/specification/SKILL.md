---
name: specification
description: Use when writing an EF Core specification, composing predicates, or deciding what a specification may capture or how it is evaluated.
---

# EF Core specifications

Owns constructor-bound specification criteria, expression composition and evaluator boundaries in EF Core queries.

Specifications are parameter objects, not DI services, and can be used outside EF Core. Composition around them is `query-building`.

```csharp
public sealed class ReadyOrdersSpecification : PredicateSpecification<Order>
{
    private readonly Guid[] ids;
    private readonly DateTimeOffset asOf;

    public ReadyOrdersSpecification(IEnumerable<Guid> ids, DateTimeOffset asOf)
    {
        this.ids = ids.ToArray();
        this.asOf = asOf;
    }

    protected override Expression<Func<Order, bool>> Predicate =>
        order => ids.Contains(order.Id) && order.ReadyAt <= asOf;
}
```

The example uses the selected shared `PredicateSpecification<TEntity>` and `IPredicateSpecification<TEntity>` contract, where `ToExpression()` exposes the predicate. `Order` has `Guid Id` and `DateTimeOffset ReadyAt`, and empty ids match no orders.

- Use the existing shared specification contract; add no other base, interface or specification library to a service.
- Construct a specification per operation and pass it to the selected query or evaluator API. It is a criteria object, not a DI registration, and takes no `DbContext`, `TimeProvider`, geometry provider, tenant accessor or other service: the builder resolves their values before construction.
- Copy caller-owned collections in the constructor, capture a concrete instant, copy or own mutable geometry, and keep captured criteria private and get-only.
- Compose predicates with the selected shared `And`, `Or` and `Not` API, which rebinds expression parameters. Keep predicates as expressions the selected EF provider can translate (no compiled delegates or invocation nodes). The evaluator applies the description and resolves no request inputs; a library's `SpecificationEvaluator` names this query adapter.
- A predicate-only model leaves includes, projection and ordering with the query builder; a selected richer library may describe them in its specification. Keep declared null and empty semantics: an omitted optional filter is absent or an identity predicate, while the example's empty id set matches nothing. Count and existence operations reuse the criteria without applying page limits.
- Check provider translation and database behaviour in the selected integration tier (see `dotnet:testing`), since LINQ-to-Objects can't establish EF translation, null semantics or paging.

## Check

Check that a specification takes no services, copies its inputs, composes predicates through the shared API, and has an integration test covering its translation.
