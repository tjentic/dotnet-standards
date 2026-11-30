---
name: domain-ddd
description: "Use when modelling a domain with domain-driven design: deciding entity or value object, drawing an aggregate boundary, or placing a rule in a domain service."
---

# Domain-driven design building blocks

Owns the building-block vocabulary of domain-driven design: the entity and value split, the aggregate boundary, and domain services. It applies to domain models designed with those building blocks, and a project selects that architecture; installing the standards doesn't select it.

## Agreed

### An entity has identity, a value object has none

- Compare and track an entity by an id that outlives every change to its other fields; two entities with identical fields and different ids are different entities. An entity owns its behaviour: a domain method changes its own state, not a public setter another layer drives from outside. Source: Tommy's decision, TJ Agents [`dotnet:domain-ddd`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/domain/ddd/SKILL.md); Evans, *Domain-Driven Design*.
- A value object is equal by its fields alone, has no independent lifecycle, and is replaced, not mutated. Deciding that something is a value (an amount, a range, a version, a coordinate) is this convention's call; how to build it is `domain-values`. Source: Tommy's decision, as above.

### An aggregate is the transactional consistency boundary

- An aggregate is one root entity plus the entities and value objects that only make sense attached to it. The root is the only member another aggregate, module or caller may hold a reference to; everything inside the boundary is reached through the root and never loaded or saved on its own. Source: Tommy's decision, as above.
- Reference another aggregate by its primitive id, never a navigation property, even inside the same module. A save that spans two aggregates in one transaction is usually two aggregates that should be one, or a domain event that should carry the second half of the work. Why: a navigation property pulls the other aggregate into this one's boundary. Source: Tommy's decision, as above.
- Put an invariant on the aggregate that owns every field it constrains. Why: a rule that reads two aggregates' state to validate one has no single owner and drifts as soon as either changes on its own. Source: Tommy's decision, as above.

```csharp
public sealed class Order
{
    public Guid Id { get; }
    public Guid CustomerId { get; }
    public OrderStatus Status { get; private set; }

    public void Cancel()
    {
        if (Status == OrderStatus.Shipped)
            throw new InvalidOperationException("A shipped order cannot be cancelled.");
        Status = OrderStatus.Cancelled;
    }
}
```

### Domain services

- A domain service expresses a business operation that belongs to neither an entity nor a value object. Its inputs and result use the domain language, and its behaviour is a cohesive business rule. An application service coordinates the use case: it obtains inputs, invokes the domain model, and arranges persistence and external effects. The entity or value keeps the rules for its own valid state. Source: Tommy's decision, as above.
- `Order.Cancel` owns the order's state transition, while a pricing rule over independent domain inputs can belong to `PricingService.Quote`. A domain service can assess a cross-aggregate rule, but the operation still needs an explicit consistency mechanism when concurrent changes could invalidate that decision; the service's name supplies no transaction guarantee. Name a domain service for the business operation it performs. Source: Tommy's decision, as above.

### Domain events

- An aggregate that changes state something else needs to react to raises an event, and doesn't call out to publish one itself. Raising, dispatching and translating it is `domain-events`. Source: Tommy's decision, as above.

### Anti-patterns

- An anemic domain model: public getters and setters with no domain methods push every rule into an application service, which can then build any state the entity's own methods would reject. The service becomes the real domain layer and the entity a data bag.
- A God aggregate: pulling every related entity into one aggregate because they are all related produces a boundary nothing can save or lock cheaply. Split until each aggregate has one reason to change and one invariant it alone enforces.
- Reaching across an aggregate boundary to validate: fetching a second aggregate inside a method on the first, to check a rule that belongs to neither alone, means the invariant has no owner. Model it as a domain service, or accept it as an eventually consistent rule enforced by a domain event handler.

Why: each leaves a rule without a single place to live. Source: Tommy's decision, as above.

## Check

For a domain model change, check that each rule sits on the aggregate that owns its fields, that aggregates reference each other by id, and that no entity is only getters and setters.
