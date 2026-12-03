---
name: authorization
description: "Use when deciding or enforcing access in an ASP.NET Core service: permissions and roles, policies and handlers, object-level checks, revocation, or how clients learn what a user may do."
---

# Authorization

Owns how a service decides and enforces access.

Applies to ASP.NET Core services. Rules a domain type holds, such as what a role grants, follow `dotnet:domain-ddd`.

## Authority is resolved per request

A token carries the subject and nothing about what it may do; the service resolves the subject's authority for the active scope (such as a tenant membership) on every request.

## Check permissions, not roles

A role is a named bundle of permissions mapped in exactly one place; endpoints, services and clients ask for a permission. `IsInRole`, `[Authorize(Roles = …)]` and role comparisons in services are defects.

```csharp
[HasPermission(Permission.SettlementTriggerName)]
public Task<SettlementDto> Trigger(Guid concertId, CancellationToken ct) =>
    settlementService.TriggerAsync(concertId, ct);
```

## The permission catalogue is closed and typed

Every permission is a member of one closed set with a stable `resource.action` wire name. Parse strings once at the edge so an unknown name fails at parse or startup, and keep policy, scope and audience vocabularies as enums or equally closed types.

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

Set a fallback policy that requires an authenticated user. Every endpoint declares a permission requirement or `[AllowAnonymous]`, and an architecture test fails an endpoint that declares neither. Anonymous callers get 401 and authenticated callers without the permission get 403.

```csharp
services.AddAuthorizationBuilder()
    .SetFallbackPolicy(new AuthorizationPolicyBuilder().RequireAuthenticatedUser().Build());
```

## One enforcement path and one decision point

- ASP.NET Core authorization is the only enforcement path. Permission endpoints use a requirement, its handler and a policy provider that builds `perm:<name>` policies on demand. Instance checks call `IAuthorizationService.AuthorizeAsync(user, resource, requirement)` or apply a query filter built from the same decision, with no hand-rolled checks beside the pipeline.
- Policy handlers, resource handlers and query filters ask one decision service. The subject comes from the request, and the decision takes an action, a resource and context and returns allow or deny. When decisions move to a separate service, it speaks the OpenID AuthZEN Authorization API, so the engine can change without touching enforcement.

```csharp
public sealed record AccessRequest(Permission Action, ResourceAddress Resource);

public interface IAccessDecision
{
    Task<bool> IsAllowedAsync(AccessRequest request, CancellationToken ct = default);
}
```

## Object-level checks

Every function-level check has an object-level check. A permission on an endpoint doesn't imply access to the instance it names, so each operation on an identified resource also verifies the subject's relationship to that instance, by a resource handler or a query filter.

## Revocation takes effect immediately

Authority carries a version that changes on every role or grant change. Reads filter on the current version, and a sensitive write re-verifies authority inside its transaction before commit.

## Test the model exhaustively

Keep the full role-to-permission table as a reviewed snapshot. Give every rule a case that grants and a case that must not, make every permission held by at least one role, and enumerate every endpoint's requirement, so an authorization change shows up as a reviewable diff.

## Clients

Generate client permission types from the server catalogue and fail CI on a stale copy. The server returns the subject's effective permissions for the active scope, and a client check decides only what to show.

## Escalation, operators and audit

- A subject grants only authority it holds, and every scope keeps at least one owner. Platform operators authorize through their own policy and principal, separate from any tenant role.
- Log every denial and every role, grant or membership change with the subject, scope, permission and resource.
- Add or split a permission only when an actual role needs part of an existing one, not for symmetry with CRUD verbs.

## Check

Check that endpoints ask for permissions, each declares a requirement or `[AllowAnonymous]`, instance operations have an object-level check, and the role-to-permission snapshot test is updated.
