---
name: naming
description: Use when naming, renaming or reviewing the name of any C# type, member, field, parameter or local, including while writing new code, or a pattern class such as a Factory, Provider or Resolver.
---

# C# naming

Owns every naming rule that holds for a C# identifier whatever its concern.

A concern's own words live in its skill: `dtos` for data shapes, `repositories` for repository verbs, `domain-events` for event names, `efcore:persistence` for table and schema names.

## Variables, casing and affixes

- Name a collaborator field, parameter or local for its subject and role, without the `I`: `private readonly IUserService userService;`. Name a value for its meaning, not its type: `recipientEmail`.
- Follow Microsoft's [identifier names](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/identifier-names): PascalCase for types, namespaces, public members, methods, positional record parameters and every constant; camelCase for parameters and locals. Prefix interfaces with `I`, give type parameters a descriptive `T` name (`TEntity`), and suffix attributes with `Attribute`, asynchronous methods with `Async` and options-pattern classes with `Options`. Make a non-flags enum singular and a flags enum plural. Spell words out except universally known abbreviations. Name a file for its one top-level type. Private field spelling is `fields`.

## Types are nouns, methods are verbs

- Use noun phrases for types and verb phrases for methods. An interface and its implementation share subject and role: `IOrderRepository`, `OrderRepository`.
- Name a role type with the agent noun of its one operation: `TaxCalculator.Calculate`, `ConnectionFactory.Create`, `OrderExporter.Export`. Split a type whose job takes two verbs. Reserve `Service` for orchestrating a use case over repositories with its unit of work, and `Factory` for a `Create` that builds a valid instance and guards its invariants: `OrderExporter`, not `OrderExportService`.
- Name a type for what it holds, not a padding collective noun (`Catalog`, `Model`, `Manager`, `Helper`, `Data`, `Info`): `PermissionSet`, not `PermissionCatalog`. Split a type whose members need different nouns.
- Name a capability interface for the capability (`IDisposable`, `IPausable`) and its implementation for its own subject and job (`HostPauser`). Qualify an implementation only when callers choose between real alternatives.

## Pattern words

Use a pattern word only for a class that fits its row.

| Word | Use when the class |
|---|---|
| `Factory` | Returns a new, ready instance from one call |
| `Builder` | Is configured across several calls, then produces its result once |
| `Provider` | Is one pluggable implementation supplying a value or capability, with no selection of its own |
| `Accessor` | Exposes a value another component stored |
| `Resolver` | Turns a reference (a name, key or type) into the thing it denotes by rules; finding nothing is a valid answer |
| `Registry` | Holds a keyed collection filled at startup and looked up by key |
| `Policy` | Is a side-effect-free rule a mechanism consults |
| `Context` | Holds the ambient state of the current request or operation for consumers to read, and does no I/O |
| `Checker` | Is injected to answer one boolean question, often by reading I/O, through an affirmative `Has…`, `Is…` or `Can…` method that returns `bool` and always returns normally |

- Name a class that fits no row with the agent noun of what it does, as .NET does (`IHttpClientFactory`, `WebApplicationBuilder`, `TimeProvider`, `IHttpContextAccessor`, `AuthorizationPolicy`, `HttpContext`).
- A `Guard` throws on a failed precondition; a `Validator` returns field-keyed diagnostics for a boundary; a `Specification` is a pure in-memory predicate over a candidate in hand; a `Policy` or `Evaluator` returns a graded or structured result. Prefer a `bool` method on the repository or read model that owns the data; add a standalone `Checker` only when it fans in across sources, needs a test seam or is swapped at the composition root.

## One word per concept

Reuse the established word for a concept within its bounded context, with its exact plurality, across every sibling: `OrderResolver` beside `IOrderRepository`. A different word means a different meaning or contract. Read the declaration, implementation and callers together, and settle a new type's responsibility before naming it. A rename keeps the architecture: a repository capability, transaction or registration keeps its semantics.

## Names in their namespace

- Read a proposed type name with its namespace and the type that already owns the responsibility. Add a subject or qualifier only for a domain concept, responsibility, contract or real difference from a sibling, not for how a value was produced. The namespace supplies module, layer and product: `Billing.IntegrationTests.ApiFixture`, not `BillingApiFixture`, while `OrderRepository` still names subject and role. This holds for fixtures, test types and names in code or plan snippets. Keep framework-defined and published contract names, and qualifiers that tell real strategies or capabilities apart.
- Choose the name the concept deserves even when it collides with another type, and qualify the reference or add a local `using` alias at the rare call site where both meet (`PermissionSet` despite `System.Security.PermissionSet`; not `EffectivePermissions`, since "effective" says how roles were merged).

## Read the name in context

- Follow Microsoft's [general naming guidance](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/general-naming-conventions), reading a name with its receiver, parameters and return type. Include distinctions the caller needs (scope, locking, units, revision) and leave out what the context supplies. Claim no more than the type holds: a lone hash is a `Hash`, not a `Fingerprint`, `Revision`, `Record` or `Receipt`.
- Qualify an operation by a meaningful returned shape (`GetSummaryAsync`) or distinguishing input key (`GetByCustomerIdAsync`), leaving out scope the caller fixes: `GetSummaryAsync`, not `GetOwnSummaryAsync`.
- Prefix boolean members and questions with `Is`, `Has` or `Can`. Use `Try…` only in the BCL shape, a `bool` with an `out` value (`TryGetMembership(tenantId, out var membership)`). Use `Core` for a shared implementation step when a wrapper gives it a different contract.
- Use a bare verb only on a narrow type whose name carries the subject (`OrderExporter.Export`). On a broad surface such as a module facade or wide service, the method carries the subject: `IOrderModule.ExportRecordsAsync`, not `ExportAsync`.

## Check

Read each new or renamed identifier with its namespace and receiver, checking pattern words against their rows, no padding nouns, and one word per concept across siblings.
