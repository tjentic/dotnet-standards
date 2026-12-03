---
name: comments
description: Use when adding or reviewing a comment or XML documentation on a C# type or member, or deciding whether a member needs documenting.
---

# Comments and XML documentation

Owns the C# mechanics of a comment or XML doc once it has earned its place.

- A why-comment is one `//` line where it can be. The rare comment that needs several lines is one `/* */` block, in place of stacked `//` lines. Put it on its own line above the statement, or inline after it with one space, unpadded to align in a column.
- Add a `<summary>` only for a member a reader would otherwise misuse: real ambiguity, a non-obvious constraint, an ordering or safety subtlety, an API contract.
- Document the interface, not its implementation. The implementing class stays bare unless it has a quirk the interface can't speak to, such as a specific algorithm or a workaround.
- Document a type or member with an XML doc comment (`/// <summary>`), and keep `//` for short notes inside method bodies. Cross-reference with `<see cref="…"/>` and `<see langword="null"/>`, and use `<c>Name</c>` for a type the declaring assembly can't reference.
- Open a summary with what the thing is, in plain words ("A snapshot of the agreement, frozen at acceptance."): name the kind of thing ("a snapshot of X", "a cache of X", "a guard that…") and add only the constraint that matters.

```csharp
// CORRECT: documents the member's non-obvious constraint
/// <summary>
/// The owning tenant. Settable so <c>TenantInterceptor</c> can stamp it at SaveChanges; domain
/// code never sets it directly.
/// </summary>
Guid TenantId { get; set; }

// WRONG: a docstring smuggled in as a line comment on a member
// Settable so the interceptor can stamp it
Guid TenantId { get; set; }
```

## Check

Check that each comment states a reason the code can't, that no interface and implementation both carry a summary, and that a documented member uses `///`.
