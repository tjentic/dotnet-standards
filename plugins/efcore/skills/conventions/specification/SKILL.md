---
name: specification
description: Use when writing an EF Core specification, composing predicates, deciding what a specification may capture and how it is evaluated, or reviewing any of these.
---

# EF Core specifications

Owns constructor-bound specification criteria, expression composition and evaluator boundaries in EF Core queries.

A specification is a parameter object, usable outside EF Core. Composition around it is `query-building`.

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

- Use the existing shared specification contract (here `PredicateSpecification<TEntity>` and `IPredicateSpecification<TEntity>`, whose `ToExpression()` exposes the predicate), with no other base, interface or specification library in a service.
- Construct one per operation and pass it to the selected query or evaluator API, without a DI registration. Give it resolved values only, never a `DbContext`, `TimeProvider`, geometry provider, tenant accessor or other service; the builder resolves them first.
- Copy caller-owned collections in the constructor, capture a concrete instant, copy or own mutable geometry, and keep captured criteria private and get-only.
- Compose with the selected shared `And`, `Or` and `Not` API, which rebinds expression parameters. Keep predicates translatable by the selected EF provider, without compiled delegates or invocation nodes.
- The evaluator (a library's `SpecificationEvaluator`) applies the description and resolves no request inputs.
- With a predicate-only model, includes, projection and ordering stay with the query builder; a selected richer library may describe them in the specification.
- Keep declared null and empty semantics: an omitted optional filter is absent or an identity predicate, and an empty id set matches nothing. Count and existence operations reuse the criteria without page limits.
- Test provider translation, null semantics and paging in the selected integration tier (`dotnet:testing`), not LINQ-to-Objects.

## Check

Check that each specification takes no services, copies its inputs, composes through the shared API, and has an integration test of its translation.
