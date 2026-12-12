---
name: comments
description: Use when adding, editing or reviewing a comment or XML documentation on a C# type or member, or deciding whether a member needs one.
---

# Comments and XML documentation

Owns the C# mechanics of a comment or XML doc once it has earned its place.

- Write a why-comment as one `//` line where possible, and a longer one as a single `/* */` block rather than stacked `//` lines. Put it on its own line above the statement, or inline after it with one space and no column alignment.
- Add a `<summary>` only for a member a reader would otherwise misuse: real ambiguity, a non-obvious constraint, an ordering or safety subtlety, an API contract.
- Document the interface and leave its implementation bare, unless the implementation has a quirk the interface can't speak to, such as a specific algorithm or workaround.
- Document a type or member with `/// <summary>`, keeping `//` for short notes inside method bodies. Cross-reference with `<see cref="…"/>` and `<see langword="null"/>`, and use `<c>Name</c>` for a type the declaring assembly can't reference.
- Open a summary with what the thing is, naming its kind ("A snapshot of the agreement, frozen at acceptance.", "a cache of X", "a guard that…"), and add only the constraint that matters.

```csharp
/// <summary>
/// The owning tenant. Settable so <c>TenantInterceptor</c> can stamp it at SaveChanges; domain
/// code never sets it directly.
/// </summary>
Guid TenantId { get; set; }
```

## Check

Check that each comment states a reason the code can't, no interface and implementation both carry a summary, and documented members use `///`.
