---
name: fields
description: Use when declaring a C# field, writing a constructor, choosing between a primary constructor and explicit fields, calling an inherited member, or reviewing any of these.
---

# Fields and member qualification

Owns how a type spells, declares and qualifies its own state and inherited members.

`naming` owns what a field is called. This house style replaces Microsoft's `_camelCase`, `s_camelCase` and `t_camelCase`; a codebase that keeps Microsoft's default drops this convention and keeps `naming`. The `.editorconfig` enforces a private-field `camel_case` naming rule with `dotnet_diagnostic.IDE1006.severity = error`, and `dotnet_style_qualification_for_field = false:error`.

- Name private fields in plain camelCase. Write `this.` only where a constructor parameter shares the member's name; review catches a stray one, since IDE0003 doesn't fail the build.

```csharp
private readonly OrderDbContext context;

public OrderService(OrderDbContext context)
{
    this.context = context;           // parameter shadows the field
}

public InventoryTests()
{
    inventory = new Inventory(new StockLevels());   // nothing shadows it
}
```

- Assign a differently named parameter to a public auto-property unqualified (`Reserve = reserveStockStep;`).
- Hold state a method or property reads in an explicit `private readonly` field assigned as `this.field = param`: services, repositories, handlers, validators and base classes that read their own dependencies. Use a primary constructor only where it forwards to `base(...)` and captures nothing.
- Call an inherited member through `base.`: `await base.CurrentScope.Where(x => x.IsActive).ToListAsync(ct)`.

## Check

Check that a new or changed constructor has no underscore field, `this.` only where a parameter shadows a field, and captured state in `private readonly` fields.
