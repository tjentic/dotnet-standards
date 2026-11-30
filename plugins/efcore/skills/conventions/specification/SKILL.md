---
name: specification
description: Use when writing an EF Core specification, composing predicates, or deciding what a specification may capture or how it is evaluated.
---

# EF Core specifications

Owns constructor-bound specification criteria, expression composition and evaluator boundaries in EF Core queries. Specifications are parameter objects, not DI services, and can also be used outside EF Core. The composition around them is `query-building`.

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

The example uses the selected shared `PredicateSpecification<TEntity>` and `IPredicateSpecification<TEntity>` contract, where `ToExpression()` exposes the predicate for query application. `Order` has `Guid Id` and `DateTimeOffset ReadyAt`, and empty ids match no orders.

Unless a rule names its own source, its source is Tommy's decision, recorded in TJ Agents [`efcore:specification`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/efcore/contract/specification/SKILL.md). A rule that cites a reference also rests on that decision.

## Agreed

- Use the existing shared specification contract, and don't add this base, this interface or another specification library to a service. The source gives no reason.
- Construct a specification per operation and pass it to the selected query or evaluator API. It is an ordinary criteria object, never a DI registration. Don't inject `DbContext`, `TimeProvider`, geometry providers, tenant accessors or other services into it: the builder resolves their values before construction. Source: Ardalis [constructor criteria](https://specification.ardalis.com/usage/create-specifications.html) and [stateless evaluation](https://specification.ardalis.com/usage/use-specification-repository-pattern.html). The source gives no reason.
- Copy caller-owned collections in the constructor and capture a concrete instant. Why: changes to the input collection or the clock then can't change this operation's criteria. Mutable geometry needs the same ownership or copying discipline. Keep captured criteria private and get-only.
- Compose predicates with the selected shared `And`, `Or` and `Not` API, which rebinds expression parameters. Don't compile predicates to delegates or add invocation nodes the selected EF provider can't translate. The evaluator applies the description and doesn't resolve request inputs; a library's `SpecificationEvaluator` names this query adapter. The source gives no reason.
- A predicate-only model leaves includes, projection and ordering with the query builder; a selected richer library may describe them in its specification. Keep declared null and empty semantics: an omitted optional filter is either absent or an identity predicate, while the example's empty id set intentionally matches nothing. Count and existence operations reuse the criteria without accidentally applying page limits. The source gives no reason.
- Check provider translation and database behaviour in the selected integration tier (see `dotnet:testing`). Why: LINQ-to-Objects checks alone can't establish EF translation, null semantics or paging behaviour.

## Check

For a specification, check that it takes no services, that it copies its inputs, that predicates compose through the shared API, and that an integration test covers its translation.
