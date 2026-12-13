---
name: multitenancy
description: "Use when adding, changing or reviewing EF Core tenant visibility: global query filters, a tenant-bound or tenant-independent read context, or IgnoreQueryFilters."
---

# EF Core multitenancy

Owns multi-tenant EF Core visibility: composed stances, stance separation and filter declarations.

A product's concrete stance classes, their registration and its repository qualifier vocabulary belong to its standards.

## Composed visibility

- Derive visibility from what a context is built from. Ban per-query `IgnoreQueryFilters` in `BannedSymbols.txt` with `BannedApiAnalyzers` and `RS0030 = error`.
- Give each query class one data-access stance.

## Filters

- Declare filters per entity, independent of any tenant marker interface, which means only "carries the owner id".
- Filter an entity only when its reads are tenant-private. Leave one read across tenants by its core flow (a public listing for anonymous visitors, a counterparty's terms read by the responder) unfiltered, with a tenant-stamping write interceptor guarding its writes. Filter owner-private reads and move any public browse to a tenant-independent read context.
- Filter on the current context's tenant, not a tenant id frozen into a shared model. The private-read context exposes its tenant value, its established context-capability model composition applies the per-entity configuration, and `OnModelCreating` stays with the owning base. A public-read context uses its own tenant-independent map.

```csharp
public void Configure(EntityTypeBuilder<PrivateOrder> builder) =>
    builder.HasQueryFilter(order => order.TenantId == context.TenantId); // context: the injected PrivateReadDbContext
```

## Check

Check that no query calls `IgnoreQueryFilters`, each filter is on a tenant-private entity, and it reads the current context's tenant.
