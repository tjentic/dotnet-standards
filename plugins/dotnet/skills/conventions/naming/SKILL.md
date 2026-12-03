---
name: naming
description: Use when naming or renaming a C# type, member, field, parameter, local or pattern class such as a Factory, Provider or Resolver.
---

# C# naming

Owns every naming rule that holds for a C# identifier whatever its concern.

Covers every naming rule that holds for a C# identifier whatever its concern. A concern's own words live in its skill: `dtos` for data shapes, `repositories` for repository verbs, `domain-events` for event names, `efcore:persistence` for table and schema names.

## Variables, casing and affixes

- Name a field, parameter or local that holds a collaborator for its subject and role, without the `I`: `private readonly IUserService userService;`. Name a value for its meaning, not its type: `recipientEmail`.
- Follow Microsoft's [identifier names](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/identifier-names): PascalCase for types, namespaces, public members, methods, positional record parameters and every constant; camelCase for parameters and locals. Interfaces take `I`, type parameters a descriptive `T` name (`TEntity`), attributes `Attribute`, asynchronous methods `Async`, and a class bound through the options pattern `Options`. A non-flags enum is singular and a flags enum plural. Spell words out except universally known abbreviations. A file is named for its one top-level type. Private field spelling is `fields`.

## Types are nouns, methods are verbs

- Use noun phrases for types and verb phrases for methods. An interface and its implementation share a subject and role: `IOrderRepository` and `OrderRepository`.
- Name a role type with the agent noun of the one operation it performs: `TaxCalculator.Calculate`, `ConnectionFactory.Create`, `OrderExporter.Export`. A type whose job takes two verbs to describe is two types. A one-operation type is not a `Service` (which orchestrates a use case over repositories and owns its unit of work) and not a `Factory` (whose `Create` builds a valid instance and guards its invariants): `OrderExporter`, not `OrderExportService`.
- Name a type for what it holds. A collective noun standing in for that (`Catalog`, `Model`, `Manager`, `Helper`, `Data`, `Info`) is padding, and a type whose members need different nouns is several types.
- Name a capability interface for the capability (`IDisposable`, `IPausable`) and its implementation for its own subject and job (`HostPauser`). Qualify an implementation only when callers choose between real alternatives.

```text
OrderExporter.Export          not OrderExportService.Export or OrderExportFactory.Create
PermissionSet                 not PermissionCatalog, PermissionManager or PermissionHelper
```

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

- A class that fits no row takes the agent noun of what it does, as .NET does (`IHttpClientFactory`, `WebApplicationBuilder`, `TimeProvider`, `IHttpContextAccessor`, `AuthorizationPolicy`, `HttpContext`).
- Keep a `Checker` apart from its look-alikes: a `Guard` throws on a failed precondition; a `Validator` returns field-keyed diagnostics for a boundary; a `Specification` is a pure in-memory predicate over a candidate already in hand; a `Policy` or `Evaluator` returns a graded or structured result. Prefer a `bool` method on the repository or read model that owns the data; a standalone `Checker` earns its place only when it fans in across sources, needs a test seam or is swapped at the composition root.

## One word per concept

Reuse the established word for a concept within its bounded context, with its exact plurality, across every sibling: `OrderResolver` beside `IOrderRepository`. A different word means a different meaning or contract. Read the declaration, implementation and callers together, and settle a new type's responsibility before naming it. A rename keeps the architecture: a repository capability, transaction or registration keeps its semantics.

## Names in their namespace

- Read a proposed type name together with its namespace and the type that already owns the responsibility. Add a subject or qualifier only when it names a domain concept, a responsibility, a contract or a real difference from a sibling, not how a value was produced. The namespace already supplies module, layer and product, so `Billing.IntegrationTests.ApiFixture` needs no `BillingApiFixture`, while `OrderRepository` still names its subject and role. This holds for fixtures, test types and names in code or plan snippets. Keep framework-defined and published contract names, and qualifiers that tell real strategies or capabilities apart.
- Choose the name the concept deserves even when it collides with another type: at a rare call site, qualify the reference or add a local `using` alias.

```text
PermissionSet, although System.Security.PermissionSet exists: alias the legacy type where both meet.
Not EffectivePermissions: "effective" says how the roles were merged, not what distinguishes the type.
```

## Read the name in context

- Follow Microsoft's [general naming guidance](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/general-naming-conventions): readable, meaningful names, read with the receiver, parameters and return type. Include distinctions the caller needs (scope, locking, units, revision) and leave out what the context supplies. A name claims no more than its type holds: a lone hash is a `Hash`, not a `Fingerprint`, `Revision`, `Record` or `Receipt`.
- Qualify an operation by a meaningful returned shape (`GetSummaryAsync`) or a distinguishing input key (`GetByCustomerIdAsync`), leaving out any scope the caller fixes: `GetSummaryAsync`, not `GetOwnSummaryAsync`.
- Boolean members and questions use `Is`, `Has` or `Can`. `Try…` is only the BCL shape: a `bool` with an `out` value, such as `TryGetMembership(tenantId, out var membership)`. A shared implementation step may use `Core` when a wrapper gives that step a different contract.
- A bare verb suffices only on a narrow type whose name carries the subject (`OrderExporter.Export`). On a broad surface such as a module facade or a wide service, the method carries the subject: `IOrderModule.ExportRecordsAsync`, not `IOrderModule.ExportAsync`.

## Check

Read each new or renamed identifier with its namespace and receiver. Check that a pattern word fits its row, a collective noun isn't padding, and siblings use one word per concept.
