---
name: multitenancy
description: "Use when adding or changing EF Core tenant visibility: global query filters, a tenant-bound or tenant-independent read context, or IgnoreQueryFilters."
---

# EF Core multitenancy

Owns multi-tenant EF Core visibility: composed stances, stance separation and filter declarations.

A product's concrete stance classes, their registration and its repository qualifier vocabulary belong to that product's standards.

## Visibility is composed

- Get visibility from what a context is built from. Ban per-query `IgnoreQueryFilters` mechanically: list it in `BannedSymbols.txt` with `BannedApiAnalyzers` and `RS0030 = error`.
- Give each query class one data-access stance.

## Filters are declared per entity

- Declare filters per entity, independent of any tenant marker interface: the marker means "carries the owner id", and whether the entity is filtered is a per-entity decision.
- Filter an entity only when its reads are tenant-private. If its core flow reads it across tenants (a public listing read by anonymous visitors, a counterparty's terms read by the responding party), leave it unfiltered and let a write-side interceptor that stamps the tenant guard the writes. Filter owner-private reads, and split any public browse off to a tenant-independent read context.
- Write the filter against the current context's tenant, not a tenant id frozen into a shared model. The private-read context exposes its tenant value, its established context-capability model composition applies this per-entity configuration, and `OnModelCreating` stays with the owning base. A public-read context uses its own tenant-independent map.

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

Check that no query calls `IgnoreQueryFilters`, each filter is declared for a tenant-private entity, and the filter reads the current context's tenant.
