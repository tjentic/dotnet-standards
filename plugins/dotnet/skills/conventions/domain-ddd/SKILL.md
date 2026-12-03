---
name: domain-ddd
description: "Use when modelling a domain with domain-driven design: deciding entity or value object, drawing an aggregate boundary, or placing a rule in a domain service."
---

# Domain-driven design building blocks

Owns the building-block vocabulary of domain-driven design: the entity and value split, the aggregate boundary, and domain services.

Applies to domain models designed with these building blocks; a project selects that architecture, and installing the standards doesn't.

## Entity and value object

- Compare and track an entity by an id that outlives every change to its other fields; two entities with identical fields and different ids are different. An entity owns its behaviour: a domain method changes its own state, not a public setter another layer drives.
- A value object is equal by its fields alone, has no independent lifecycle, and is replaced, not mutated. Deciding that something is a value (an amount, a range, a version, a coordinate) is made here; how to build it is `domain-values`.

## Aggregates

- An aggregate is one root entity plus the entities and value objects that only make sense attached to it. Only the root may be referenced by another aggregate, module or caller; everything inside is reached through the root and loaded or saved with it.
- Reference another aggregate by its primitive id, with no navigation property even inside the same module. A save spanning two aggregates in one transaction is usually two aggregates that should be one, or a domain event that should carry the second half of the work.
- Put an invariant on the aggregate that owns every field it constrains.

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

## Domain services

- A domain service expresses a business operation that belongs to neither an entity nor a value object, with inputs and result in the domain language and a cohesive business rule, named for the business operation it performs. An application service coordinates the use case: it obtains inputs, invokes the domain model, and arranges persistence and external effects. The entity or value keeps the rules for its own valid state.
- `Order.Cancel` owns the order's state transition, while a pricing rule over independent domain inputs can belong to `PricingService.Quote`. A domain service can assess a cross-aggregate rule, but the operation needs an explicit consistency mechanism when concurrent changes could invalidate the decision; the service's name supplies no transaction guarantee.

## Domain events

An aggregate that changes state something else must react to raises an event and doesn't publish one itself. Raising, dispatching and translating it is `domain-events`.

## Anti-patterns

- Anemic domain model: public getters and setters with no domain methods push every rule into an application service, which can build any state the entity's methods would reject.
- God aggregate: one aggregate for every related entity can't be saved or locked cheaply. Split until each aggregate has one reason to change and one invariant it alone enforces.
- Reaching across a boundary to validate: fetching a second aggregate inside a method on the first means the invariant has no owner. Model it as a domain service, or as an eventually consistent rule enforced by a domain event handler.

## Check

Check that each rule sits on the aggregate that owns its fields, aggregates reference each other by id, and no entity is only getters and setters.
