---
name: naming
description: Use when naming or renaming a C# type, member, field, parameter, local or pattern class such as a Factory, Provider or Resolver.
---

# C# naming

Owns every naming rule that holds for a C# identifier whatever its concern. A concern's own words live in that concern's skill: `dtos` for data shapes, `repositories` for repository verbs, `domain-events` for event names, `efcore:persistence` for table and schema names.

## Agreed

### Variables, casing and affixes

- Name a field, parameter or local that holds a collaborator for its subject and role, without the `I`: `private readonly IUserService userService;`. Name a value for its meaning, not its type: `recipientEmail`. Why: the name should say what the variable is for, which its type already says. Source: Microsoft [naming parameters](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/naming-parameters).
- Follow Microsoft's [identifier names](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/identifier-names): PascalCase for types, namespaces, public members, methods, positional record parameters and every constant; camelCase for parameters and locals. Interfaces take `I`, type parameters a descriptive `T` name (`TEntity`), attributes `Attribute`, asynchronous methods `Async`, and a class bound through the [options pattern](https://learn.microsoft.com/en-us/dotnet/core/extensions/options) `Options`. A non-flags enum is singular and a flags enum plural. Spell words out except universally known abbreviations. A file is named for its one top-level type. Why: the ecosystem's tools and readers expect these shapes. Source: Microsoft, as linked. Private field spelling is the `fields` convention.

### Types are nouns, methods are verbs

- Use noun phrases for types and verb phrases for methods. An interface and its implementation share a subject and role: `IOrderRepository` and `OrderRepository`. Why: the call then reads as the subject doing its job. Source: Microsoft [names of classes, structs and interfaces](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/names-of-classes-structs-and-interfaces).
- Name a role type with the agent noun of the one operation it performs: `TaxCalculator.Calculate`, `ConnectionFactory.Create`, `OrderExporter.Export`. A type whose job takes two verbs to describe is two types. A one-operation type is not a `Service`, which orchestrates a use case over repositories and owns its unit of work, and not a `Factory`, whose `Create` builds a valid instance and guards its invariants: `OrderExporter`, never `OrderExportService`. Why: the suffix promises a job the type doesn't do. Source: Tommy's decision, TJ Agents [`dotnet:naming`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/naming/SKILL.md).
- Name a type for what it holds. A collective noun that stands in for that (`Catalog`, `Model`, `Manager`, `Helper`, `Data`, `Info`) is padding, and a type whose members need different nouns is several types. Why: a word that says nothing new hides the missing concept. Source: Tommy's decision, as above.
- Name a capability interface for the capability (`IDisposable`, `IPausable`) and its implementation for its own subject and job (`HostPauser`). Qualify an implementation only when callers choose between real alternatives. Source: Tommy's decision, as above.

```text
OrderExporter.Export          not OrderExportService.Export or OrderExportFactory.Create
PermissionSet                 not PermissionCatalog, PermissionManager or PermissionHelper
```

### Pattern words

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
| `Checker` | Is injected to answer one boolean question, often by reading I/O, through an affirmative `Has…`, `Is…` or `Can…` method that returns `bool` and never throws |

- A class that fits no row takes the agent noun of what it does. Why: each word then means one thing across the codebase. Source: .NET's own use of the words (`IHttpClientFactory`, `WebApplicationBuilder`, `TimeProvider`, `IHttpContextAccessor`, `IJsonTypeInfoResolver`, `AuthorizationPolicy`, `HttpContext`) and Polly's `ResiliencePipelineRegistry`; Tommy's decision, TJ Agents [`dotnet:naming`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/naming/SKILL.md).
- Keep a `Checker` apart from its look-alikes. A `Guard` throws on a failed precondition. A `Validator` returns field-keyed diagnostics for a boundary. A `Specification` is a pure in-memory predicate over a candidate already in hand. A `Policy` or `Evaluator` returns a graded or structured result. Prefer a `bool` method on the repository or read model that owns the data; a standalone `Checker` earns its place only when it fans in across sources, needs a test seam or is swapped at the composition root. Why: a name that blurs these hides whether the call throws, reads I/O or returns diagnostics. Source: Tommy's decision, as above.

### One word per concept

- Reuse the established word for a concept within its bounded context, with its exact plurality, across every sibling: `OrderResolver` beside `IOrderRepository`. A different word means a different meaning or contract. Read the declaration, implementation and callers together, and settle a new type's responsibility before naming it. A rename never changes the architecture: a repository capability, transaction or registration keeps its semantics. Why: a reader who sees two words assumes two concepts. Source: Tommy's decision, as above.

### Names in their namespace

- Read a proposed type name together with its namespace and the type that already owns the responsibility. Add a subject or qualifier only when it names a domain concept, a responsibility, a contract or a real difference from a sibling, never how a value was produced. The namespace already supplies module, layer and product, so `Billing.IntegrationTests.ApiFixture` needs no `BillingApiFixture`, while `OrderRepository` still names its subject and role. Apply the same rule to fixtures, test types and names in code or plan snippets. Keep framework-defined and published contract names, and keep qualifiers that tell real strategies or capabilities apart. Why: repeating what the namespace says adds length and no meaning. Source: Tommy's decision, as above.
- A name collision never chooses or rejects a name. When two suitable simple names collide at a rare call site, qualify the reference or add a local `using` alias there. Why: the better name is worth one alias. Source: Tommy's decision, as above.

```text
PermissionSet, although System.Security.PermissionSet exists: alias the legacy type where both meet.
Not EffectivePermissions: "effective" says how the roles were merged, not what distinguishes the type.
```

### Read the name in context

- Follow Microsoft's [general naming guidance](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/general-naming-conventions): prefer readable, meaningful names. Read an identifier with its receiver, parameters and return type. Include distinctions the caller needs (scope, locking, units, revision) and leave out what the context already supplies. A name claims no more than its type holds: a lone hash is a `Hash`, not a `Fingerprint`, `Revision`, `Record` or `Receipt`. Source: Microsoft, as linked.
- Qualify an operation by a meaningful returned shape (`GetSummaryAsync`) or a distinguishing input key (`GetByCustomerIdAsync`). Never restate a scope the caller already fixes: `GetSummaryAsync`, not `GetOwnSummaryAsync`. Why: the extra word promises a distinction that doesn't exist. Source: Tommy's decision, as above.
- Boolean members and questions use `Is`, `Has` or `Can`. `Try…` is only the BCL shape: a `bool` with an `out` value, such as `TryGetMembership(tenantId, out var membership)`. A shared implementation step may use `Core` when a wrapper gives that step a different contract. Source: Microsoft's general naming guidance; Tommy's decision, as above.
- A bare verb is self-describing only on a narrow type whose name carries the subject (`OrderExporter.Export`). On a broad surface such as a module facade or a wide service, the method carries the subject: `IOrderModule.ExportRecordsAsync`, not `IOrderModule.ExportAsync`. Why: the caller reads the method name, not the type's whole contents. Source: Tommy's decision, as above.

## Check

For a new or renamed identifier, read it with its namespace and receiver. Check that a pattern word fits its row, that a collective noun isn't padding, and that siblings use one word for one concept.
