---
name: fields
description: Use when declaring a C# field, writing a constructor, choosing between a primary constructor and explicit fields, or calling an inherited member.
---

# Fields and member qualification

Owns how a type spells, declares and qualifies its own state and inherited members.

What a field is called is `naming`; this owns its spelling. This house style differs from Microsoft's `_camelCase`, `s_camelCase` and `t_camelCase`; a codebase that follows Microsoft's default drops this convention and keeps `naming`. The `.editorconfig` carries the enforceable half: a private-field `camel_case` naming rule with `dotnet_diagnostic.IDE1006.severity = error`, and `dotnet_style_qualification_for_field = false:error`.

- Private fields carry no underscore prefix, and `this.` appears only where a constructor parameter has the member's name and would shadow it. The build doesn't report a stray `this.` (IDE0003), so review catches it.

```csharp
// CORRECT: "context" shadows the field, so this. disambiguates it
private readonly OrderDbContext context;

public OrderService(OrderDbContext context)
{
    this.context = context;
}

// CORRECT: no parameter shares the field's name, so the assignment stays unqualified
private readonly Inventory inventory;

public InventoryTests()
{
    inventory = new Inventory(new StockLevels());
}

// WRONG
private readonly OrderDbContext _context;
```

- Assigning a differently named parameter to a public auto-property (`Reserve = reserveStockStep;`) stays unqualified.
- State a method or property reads is an explicit `private readonly` field assigned as `this.field = param`: services, repositories, handlers, validators and base classes that read their own dependencies. A constructor that only forwards to `base(...)` and captures nothing may use a primary constructor.
- Call an inherited member through `base.`: `await base.CurrentScope.Where(x => x.IsActive).ToListAsync(ct)`.

## Check

Check that a new or changed constructor has no underscore field, `this.` only where a parameter shadows a field, and captured state in `private readonly` fields.
