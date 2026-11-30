---
name: fields
description: Use when declaring a C# field, writing a constructor, choosing between a primary constructor and explicit fields, or calling an inherited member.
---

# Fields and member qualification

Owns how a type spells, declares and qualifies its own state and inherited members. What a field is called is the `naming` convention's; this one owns only its spelling.

This is Tommy's house style, not Microsoft's default, which spells private fields `_camelCase`, `s_camelCase` and `t_camelCase`. A codebase that follows Microsoft's default drops this convention and keeps `naming`. The repository's `.editorconfig` carries the enforceable half: a private-field `camel_case` naming rule with `dotnet_diagnostic.IDE1006.severity = error`, and `dotnet_style_qualification_for_field = false:error`.

Unless a rule names its own source, its source is Tommy's decision, recorded in TJ Agents [`dotnet:fields`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/fields/SKILL.md). A rule that cites a reference also rests on that decision.

## Agreed

- Private fields carry no underscore prefix, and `this.` appears only where a constructor parameter has the member's name and would shadow it. Why: where a parameter shadows the field, `context = context;` is the self-assignment bug `this.` prevents. The build doesn't report a stray `this.` (IDE0003 isn't a build diagnostic), so review catches it.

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

- Assigning a differently named parameter to a public auto-property (`Reserve = reserveStockStep;`) also stays unqualified. The source gives no reason.
- State a method or property reads is an explicit `private readonly` field assigned as `this.field = param`: services, repositories, handlers, validators and base classes that read their own dependencies. A constructor that only forwards to `base(...)` and captures nothing may use a primary constructor, because there is no field to make `readonly`. The source gives no reason.
- Call an inherited member through `base.`: `await base.CurrentScope.Where(x => x.IsActive).ToListAsync(ct)`, not `CurrentScope.Where(...)`. Why: it tells the reader the member lives on the base, so they don't hunt for a definition that isn't in this file.

## Check

For a new or changed constructor, check that no field has an underscore, that `this.` is present only where a parameter shadows a field, and that captured state is a `private readonly` field.
