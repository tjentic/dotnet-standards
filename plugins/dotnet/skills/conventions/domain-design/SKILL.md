---
name: domain-design
description: "Use when deciding where a domain concept belongs and which domain convention applies: entities, values, aggregates, services or events."
---

# Domain design

Owns domain-model design as a whole and sends each part to the convention that owns it. It adds no rule of its own beyond the routing below.

## Agreed

- Route domain work to the convention that owns it: the building blocks of domain-driven design (entities, value objects, aggregates, domain services) are `domain-ddd` when a project selects that architecture; how to build a small value is `domain-values`; raising and dispatching domain events is `domain-events`; and dispatching those events at the EF Core save boundary is `efcore:event-dispatch`. Why: each concern has one owner, and loading only that one keeps the rule from being applied to the wrong job. Source: Tommy's decision, TJ Agents [`dotnet:domain-design`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/domain/design/SKILL.md).

```text
Task: Raise OrderCancelledDomainEvent from Order.Cancel.
Load: domain-events.

Task: Dispatch those events through an EF Core SaveChanges interceptor.
Load: domain-events and efcore:event-dispatch.
```

The first task concerns the domain's announcement, and the second selects the EF Core persistence adapter.

## Check

For a domain change, name the convention that owns each part, and load only those.
