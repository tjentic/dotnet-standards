---
name: domain-ddd
description: "Use when modelling a domain in a C# project that uses domain-driven design: deciding entity or value object, an aggregate boundary or where a domain rule goes, or writing, changing or reviewing those types."
---

# Domain-driven design building blocks

Owns the building-block vocabulary of domain-driven design: the entity and value split, the aggregate boundary, and domain services.

Applies to domain models whose project selects this architecture.

## Entity and value object

- Compare and track an entity by an id that outlives every change to its other fields; identical fields with different ids are different entities. An entity changes its own state through domain methods, not public setters another layer drives.
- A value object is equal by its fields alone, has no independent lifecycle, and is replaced, not mutated. Decide here that something is a value (an amount, a range, a version, a coordinate); build it as `domain-values` says.

## Aggregates

- An aggregate is one root entity plus the entities and values that only make sense attached to it. Other aggregates, modules and callers reference only the root; everything inside is reached through it and loaded and saved with it.
- Reference another aggregate by its primitive id, with no navigation property, even within a module. Make a save spanning two aggregates in one transaction one aggregate, or carry its second half in a domain event.
- Put each invariant on the aggregate that owns every field it constrains, and split aggregates until each has one reason to change and one invariant it alone enforces.

```csharp
public sealed class Order
{
    public OrderStatus Status { get; private set; }

    public UnitResult<CancelOrderError> Cancel()
    {
        if (Status == OrderStatus.Shipped)
            return new CancelOrderError.AlreadyShipped();
        Status = OrderStatus.Cancelled;
        return new Success();
    }
}
```

## Domain services

- Put a business operation that belongs to neither an entity nor a value in a domain service named for that operation, with inputs and result in the domain language: `Order.Cancel` owns the order's transition, while a pricing rule over independent inputs can be `PricingService.Quote`. Entities and values keep the rules for their own valid state.
- An application service coordinates the use case: it obtains inputs, invokes the domain model, and arranges persistence and external effects.
- Enforce a rule that spans aggregates in a domain service, or eventually through a domain event handler, never by fetching a second aggregate inside the first's method. Give it an explicit consistency mechanism when concurrent changes could invalidate the decision.
- An aggregate whose change others react to raises a domain event and doesn't publish it; see `domain-events`.

## Check

Check that each rule sits on the aggregate that owns its fields, aggregates reference each other by id, and no entity is only getters and setters.
