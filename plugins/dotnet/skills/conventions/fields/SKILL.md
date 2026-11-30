---
name: fields
description: Use when declaring a C# field, writing a constructor, choosing between a primary constructor and explicit fields, or calling an inherited member.
---

# Fields and member qualification

Owns how a type spells, declares and qualifies its own state and inherited members. What a field is called is the `naming` convention's; this one owns only its spelling.

This is Tommy's house style, not Microsoft's default, which spells private fields `_camelCase`, `s_camelCase` and `t_camelCase`. A codebase that follows Microsoft's default drops this convention and keeps `naming`. The repository's `.editorconfig` carries the enforceable half: a private-field `camel_case` naming rule with `dotnet_diagnostic.IDE1006.severity = error`, and `dotnet_style_qualification_for_field = false:error`.

## Agreed

- Private fields carry no underscore prefix, and `this.` appears only where a constructor parameter has the member's name and would shadow it. Why: `context = context;` is the self-assignment bug `this.` prevents; where nothing shadows, a qualifier is noise. The build doesn't report a stray `this.` (IDE0003 isn't a build diagnostic), so review catches it. Source: Tommy's decision, TJ Agents [`dotnet:fields`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/fields/SKILL.md).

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

- Assigning a differently named parameter to a public auto-property (`Reserve = reserveStockStep;`) also stays unqualified. Source: Tommy's decision, as above.
- State a method or property reads is an explicit `private readonly` field assigned as `this.field = param`: services, repositories, handlers, validators and base classes that read their own dependencies. A constructor that only forwards to `base(...)` and captures nothing may use a primary constructor, because there is no field to make `readonly`. Why: a primary-constructor capture is a mutable field the compiler creates, and it can't be made `readonly`. Source: Tommy's decision, as above.
- Call an inherited member through `base.`: `await base.CurrentScope.Where(x => x.IsActive).ToListAsync(ct)`, not `CurrentScope.Where(...)`. Why: it tells the reader the member lives on the base, so they don't search this file for a definition that isn't there. Source: Tommy's decision, as above.

## Check

For a new or changed constructor, check that no field has an underscore, that `this.` is present only where a parameter shadows a field, and that captured state is a `private readonly` field.
