---
name: authorization
description: "Use when deciding or enforcing access in an ASP.NET Core service: permissions and roles, policies and handlers, object-level checks, revocation, or how clients learn what a user may do."
---

# Authorization

Owns how a service decides and enforces access. It applies to ASP.NET Core services. Rules a domain type holds, such as what a role grants, follow `domain-ddd`.

## Agreed

### Authority is resolved per request

- Have a token carry the subject and nothing about what it may do, and have the service resolve the subject's authority for the active scope (such as a tenant membership) on every request. Why: role and permission claims stay valid until the token expires and can't vary by tenant or resource. Source: [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html); Tommy's decision, TJ Agents [`dotnet:authorization`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/authorization/SKILL.md).

### Check permissions, never roles

- Treat a role as a named bundle of permissions mapped in exactly one place, and have endpoints, services and clients ask for a permission. `IsInRole`, `[Authorize(Roles = …)]` and role comparisons in services are defects. Why: changing what a role may do must be one edit to its mapping, never a search through every check. Source: [NIST role-based access control (INCITS 359)](https://csrc.nist.gov/projects/role-based-access-control); Tommy's decision, as above.

```csharp
[HasPermission(Permission.SettlementTriggerName)]
public Task<SettlementDto> Trigger(Guid concertId, CancellationToken ct) =>
    settlementService.TriggerAsync(concertId, ct);
```

### The permission catalogue is closed and typed

- Make every permission a member of one closed set with a stable `resource.action` wire name. Parse strings once at the edge so an unknown name fails at parse or startup, and keep policy, scope and audience vocabularies as enums or equally closed types, never compared strings. Why: a misspelt string permission is a silent denial or a silent grant. Source: Tommy's decision, as above.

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

### Deny by default

- Set a fallback policy that requires an authenticated user. Have every endpoint declare a permission requirement or `[AllowAnonymous]`, and have an architecture test fail an endpoint that declares neither. Answer anonymous callers with 401 and authenticated callers without the permission with 403. Why: an endpoint added without a check is otherwise open to every signed-in user. Source: Microsoft [require authenticated users](https://learn.microsoft.com/aspnet/core/security/authorization/secure-data#require-authenticated-users); Tommy's decision, as above.

```csharp
services.AddAuthorizationBuilder()
    .SetFallbackPolicy(new AuthorizationPolicyBuilder().RequireAuthenticatedUser().Build());
```

### One enforcement path and one decision point

- Make ASP.NET Core authorization the only enforcement path. Permission endpoints use a requirement, its handler and a policy provider that builds `perm:<name>` policies on demand. Instance checks call `IAuthorizationService.AuthorizeAsync(user, resource, requirement)` or apply a query filter built from the same decision. Services don't hand-roll checks beside this pipeline. Why: one pipeline gives one place to audit, test and change enforcement. Source: Microsoft [policy-based](https://learn.microsoft.com/aspnet/core/security/authorization/policies) and [resource-based](https://learn.microsoft.com/aspnet/core/security/authorization/resourcebased) authorization; Tommy's decision, as above.
- Have policy handlers, resource handlers and query filters ask one decision service. The subject comes from the request, and the decision takes an action, a resource and context and returns allow or deny. When decisions move to a separate service, have it speak the OpenID AuthZEN Authorization API, so the engine behind it can change without touching enforcement. Why: several "may I" entry points drift apart, and swapping an engine mustn't reach every caller. Source: [OpenID AuthZEN Authorization API 1.0](https://openid.net/authorization-api-1-0-final-specification-approved/); Tommy's decision, as above.

```csharp
public sealed record AccessRequest(Permission Action, ResourceAddress Resource);

public interface IAccessDecision
{
    Task<bool> IsAllowedAsync(AccessRequest request, CancellationToken ct = default);
}
```

### Object-level checks

- Give every function-level check an object-level check. A permission on an endpoint never implies access to the instance it names, so each operation on an identified resource also verifies the subject's relationship to that instance, by a resource handler or a query filter. Why: broken object-level and function-level authorization are the first and fifth OWASP API risks. Source: OWASP [API1:2023](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) and [API5:2023](https://owasp.org/API-Security/editions/2023/en/0xa5-broken-function-level-authorization/); Tommy's decision, as above.

### Revocation takes effect immediately

- Give authority a version that changes on every role or grant change. Have reads filter on the current version, and have a sensitive write re-verify authority inside its transaction before commit. Why: authority checked only at the start of a request can be stale by the time the write commits. Source: [CWE-367, time-of-check time-of-use](https://cwe.mitre.org/data/definitions/367.html); Tommy's decision, as above.

### Test the model exhaustively

- Keep the full role-to-permission table as a reviewed snapshot. Give every rule a case that grants and a case that must not, make sure every permission is held by at least one role, and enumerate every endpoint's requirement. Why: an authorization change should show up as a reviewable diff, not a spot check that still passes. Source: [OpenFGA model testing](https://openfga.dev/docs/modeling/testing); Tommy's decision, as above.

### Clients

- Generate client permission types from the server catalogue and fail CI on a stale copy. Have the server return the subject's effective permissions for the active scope, and let a client check decide only what to show. Why: a hand-copied catalogue drifts, and a client check isn't enforcement. Source: [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html); Tommy's decision, as above.

### Escalation, operators and audit

- Don't let a subject grant authority it doesn't hold, and keep at least one owner in every scope. Have platform operators authorize through their own policy and principal, never through a tenant role. Why: role management is itself a privileged operation, and operator access mustn't be grantable by a tenant. Source: [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html); Tommy's decision, as above.
- Log every denial and every role, grant or membership change with the subject, scope, permission and resource. Why: access incidents are investigated from these records. Source: [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html); Tommy's decision, as above.
- Add or split a permission only when an actual role needs part of an existing one, not for symmetry with CRUD verbs. Why: unused granularity is catalogue, UI and test surface with no user. Source: Tommy's decision, as above.

## Check

For an access change, check that endpoints ask for permissions and not roles, that each declares a requirement or `[AllowAnonymous]`, that instance operations have an object-level check, and that the role-to-permission snapshot test is updated.
