---
name: authorization
description: "Use when deciding, writing or reviewing access control in an ASP.NET Core service: permissions, roles, policies, handlers, object-level checks, revocation, or telling clients what a user may do."
---

# Authorization

Owns how a service decides and enforces access.

Applies to ASP.NET Core services. Rules a domain type holds, such as what a role grants, follow `dotnet:domain-ddd`.

## Resolve authority per request

A token carries only the subject. Resolve the subject's authority for the active scope, such as a tenant membership, on every request.

## Check permissions, not roles

Map each role to its bundle of permissions in exactly one place. Endpoints, services and clients ask for a permission; `IsInRole`, `[Authorize(Roles = …)]` and role comparisons in services are defects.

```csharp
[HasPermission(Permission.SettlementTriggerName)]
public Task<SettlementDto> Trigger(Guid concertId, CancellationToken ct) =>
    settlementService.TriggerAsync(concertId, ct);
```

## A closed, typed permission catalogue

Make every permission a member of one closed set with a stable `resource.action` wire name. Parse strings once at the edge so an unknown name fails at parse or startup, and keep policy, scope and audience vocabularies as enums or equally closed types.

```csharp
public sealed record Permission
{
    public const string SettlementTriggerName = "settlement.trigger";
    public static Permission SettlementTrigger { get; } = new(SettlementTriggerName);
    public static IReadOnlySet<Permission> All { get; } = new[] { SettlementTrigger }.ToFrozenSet();
    private Permission(string value) => Value = value;
    public string Value { get; }
}
```

## Deny by default

Set a fallback policy requiring an authenticated user. Every endpoint declares a permission requirement or `[AllowAnonymous]`, enforced by an architecture test. Answer anonymous callers 401 and authenticated callers without the permission 403.

```csharp
services.AddAuthorizationBuilder()
    .SetFallbackPolicy(new AuthorizationPolicyBuilder().RequireAuthenticatedUser().Build());
```

## One enforcement path and one decision point

- Enforce only through ASP.NET Core authorization. Permission endpoints use a requirement, its handler and a policy provider that builds `perm:<name>` policies on demand. Instance checks call `IAuthorizationService.AuthorizeAsync(user, resource, requirement)` or apply a query filter built from the same decision.
- Policy handlers, resource handlers and query filters ask one decision service, which takes the request's subject, an action, a resource and context and returns allow or deny. A separate decision service speaks the OpenID AuthZEN Authorization API, so the engine can change without touching enforcement.

```csharp
public sealed record AccessRequest(Permission Action, ResourceAddress Resource);

public interface IAccessDecision
{
    Task<bool> IsAllowedAsync(AccessRequest request, CancellationToken ct = default);
}
```

## Object-level checks

Pair every function-level check with an object-level one: each operation on an identified resource also verifies the subject's relationship to that instance, by a resource handler or query filter.

## Revoke immediately

Version authority, changing the version on every role or grant change. Reads filter on the current version, and a sensitive write re-verifies authority inside its transaction before commit.

## Test the model exhaustively

Keep the full role-to-permission table as a reviewed snapshot. Give every rule a granting and a denying case, make every permission held by at least one role, and enumerate every endpoint's requirement.

## Clients

Generate client permission types from the server catalogue, failing CI on a stale copy. The server returns the subject's effective permissions for the active scope; a client check decides only what to show.

## Escalation, operators and audit

- A subject grants only authority it holds, and every scope keeps at least one owner. Platform operators authorize through their own policy and principal, separate from tenant roles.
- Log every denial and every role, grant or membership change with subject, scope, permission and resource.
- Add or split a permission only when an actual role needs part of an existing one.

## Check

Check that endpoints ask for permissions, each declares a requirement or `[AllowAnonymous]`, instance operations have an object-level check, and the role-to-permission snapshot is updated.
