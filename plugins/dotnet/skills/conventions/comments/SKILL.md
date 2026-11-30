---
name: comments
description: Use when adding or reviewing a comment or XML documentation on a C# type or member, or deciding whether a member needs documenting.
---

# Comments and XML documentation

Owns the C# mechanics of a comment or XML doc once it has earned its place. The policy that a comment is rare, and that the reason for a change lives in its commit message, is general and not owned here.

## Agreed

- A why-comment is one `//` line where it can be. The rare comment that needs several lines is one `/* */` block, never stacked `//` lines. Put it on its own line above the statement, or inline after it with one space, and never pad with spaces to align comments in a column. Why: stacked lines and columns break when the code is edited. Source: Tommy's decision, TJ Agents [`dotnet:comments`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/comments/SKILL.md).
- Add a `<summary>` only for a member a reader would otherwise misuse: real ambiguity, a non-obvious constraint, an ordering or safety subtlety, an API contract. A summary that restates the member's name earns its deletion. Why: a summary nobody needs still has to be kept true. Source: Tommy's decision, as above.
- Document the interface and never its implementation. The contract lives on the interface; the implementing class stays bare unless the implementation itself has a quirk the interface can't speak to, such as a specific algorithm or a workaround. Why: two summaries saying the same thing drift apart. Source: Tommy's decision, as above.
- Where a type or member is documented, use an XML doc comment (`/// <summary>`), not a `//` line, and keep `//` for short notes inside method bodies. Cross-reference with `<see cref="…"/>` and `<see langword="null"/>`, and use `<c>Name</c>` for a type the declaring assembly can't reference, which avoids an unresolved-cref warning. Source: Microsoft [XML documentation comments](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/xmldoc/); Tommy's decision, as above.
- Open a summary with what the thing is, in plain words: "A snapshot of the agreement, frozen at acceptance." beats terse jargon about columns being copies. Name the kind of thing ("a snapshot of X", "a cache of X", "a guard that…") and add only the constraint that matters. Why: the opener usually carries the whole summary. Source: Tommy's decision, as above.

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

For each comment in the change, check that it states a reason the code can't, that no interface and implementation both carry a summary, and that a documented member uses `///`.
