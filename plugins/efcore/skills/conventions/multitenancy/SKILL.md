---
name: multitenancy
description: "Use when adding or changing EF Core tenant visibility: global query filters, a tenant-bound or tenant-independent read context, or IgnoreQueryFilters."
---

# EF Core multitenancy

Owns multi-tenant EF Core visibility: composed stances, stance separation and filter declarations. It applies to multi-tenant projects that use EF Core. A product's concrete stance classes, their registration and its repository qualifier vocabulary belong to that product's standards.

## Agreed

### Visibility is composed, never subtracted

- Get visibility from what a context is built from, not from disabling rules afterwards. Ban per-query `IgnoreQueryFilters`, and enforce it mechanically: add `IgnoreQueryFilters` to a `BannedSymbols.txt` with `BannedApiAnalyzers` and `RS0030 = error`, so the codebase can't accumulate exceptions. Why: "add a global rule, then remove it for half the callers" hides the stance at every call site and can't be audited. Source: [EF Core global query filters](https://learn.microsoft.com/en-us/ef/core/querying/filters); Tommy's decision, TJ Agents [`efcore:multitenancy`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/efcore/contract/multitenancy/SKILL.md).
- Give each query class one data-access stance. Why: mixing stances in one class is a Liskov violation, because a caller can't know which contract a method honours. Source: Tommy's decision, as above.

### Filters are declared per entity

- Declare filters per entity, and never derive them from a tenant marker interface. The marker means "carries the owner id", not "is filtered"; whether a marked entity is filtered is a per-entity product decision. Source: Tommy's decision, as above.
- Filter an entity only when its reads are tenant-private. If the entity's core flow reads it across tenants, leave it unfiltered and let a write-side interceptor that stamps the tenant guard the writes. A public listing read by anonymous visitors, or a counterparty's terms read by the party responding to them, are unfiltered by design. Filter owner-private reads, and split any public browse off to a tenant-independent read context. Why: filtering an entity read across tenants fails those reads closed, silently. Source: Tommy's decision, as above.
- Write the filter against the current context's tenant, not a tenant id frozen into a shared model. The private-read context exposes its tenant value, its established context-capability model composition applies this per-entity configuration, and `OnModelCreating` stays with the owning base. A separate public-read context uses its own tenant-independent map, rather than subtracting this private filter per query. Source: Tommy's decision, as above.

```csharp
public sealed class PrivateOrderConfiguration : IEntityTypeConfiguration<PrivateOrder>
{
    private readonly PrivateReadDbContext context;

    public PrivateOrderConfiguration(PrivateReadDbContext context)
    {
        this.context = context;
    }

    public void Configure(EntityTypeBuilder<PrivateOrder> builder) =>
        builder.HasQueryFilter(order => order.TenantId == context.TenantId);
}
```

## Check

For a tenant-visibility change, check that no query calls `IgnoreQueryFilters`, that each filter is declared for a tenant-private entity, and that the filter reads the current context's tenant.
