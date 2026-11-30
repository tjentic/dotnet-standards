---
name: http-api
description: "Use when writing or changing an ASP.NET Core HTTP API: DTO or Response, a write-input Request record, controller action and route names, idempotency keys, or rate limiting."
---

# HTTP API contracts

Owns the shape of an HTTP contract: when a type is a DTO or a `Response`, write-input `Request` records, route vocabulary, idempotency and rate limiting. It applies to ASP.NET Core HTTP APIs. The words for data shapes (`Dto`, `Summary`, `Pagination<T>`) are `dtos`. The words `Request` and `Response` belong here, and they describe the boundary contract, while the application keeps its domain-shaped payloads.

## Agreed

### Services return DTOs, and only the Api layer speaks HTTP

- Have application services return `Dto` types from the module's application layer, or from its contracts project for cross-module shapes. A service never returns an HTTP-flavoured `Response` type. Why: that keeps it callable from workers, RPC servers, message handlers and other non-HTTP consumers. Source: Tommy's decision, TJ Agents [`dotnet:http-api`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/http-api/SKILL.md).
- Have a controller return either the DTO verbatim, which is the default and right for most endpoints, or a `Response` from the Api layer where the wire shape genuinely differs from the DTO: versioning, role-based shaping, hypermedia, or several endpoints rendering the same DTO differently. Don't shadow every DTO with a `Response` in advance. Why: a `Response` that clones its DTO is a second type to keep in step for no gain. Source: Tommy's decision, as above.
- One bounded exception: a public, anonymous surface may keep a dedicated `XResponse` even while it is a field-for-field clone of the DTO. There the `Response` is the frozen wire contract, and its value is that the internal read DTO can grow server-only fields or change projection shape without breaking public clients. That covers those public reads, not every DTO. Source: Tommy's decision, as above.

### Write inputs are `Request` records

- Make a service's write input a `Request` type in the application layer, never the read DTO. Why: the read DTO carries server-owned fields (`Id`, `UserId`) that a caller must not set. Take identity from the route or the method parameter, not from the body, and declare request properties as `{ get; init; }`. Source: Tommy's decision, as above.
- Where create and update accept the identical writable shape, share one `XRequest` instead of duplicating `CreateXRequest` and `UpdateXRequest`, and split them the moment the contracts diverge. Put one request record in `XRequest.cs`, and several belonging to one resource in `XRequests.cs`. Never use an `XModels.cs`. Why: "model" names no shape, so the file collects every later contract until a read DTO and a write input share a file and then a type. Source: Tommy's decision, as above.

```csharp
public sealed record VenueRequest
{
    public required string Name { get; init; }
    public required int Capacity { get; init; }
}

[HttpPut("api/venue/{venueId:guid}")]
public Task<VenueDto> Update(Guid venueId, VenueRequest request, CancellationToken ct) =>
    venueService.UpdateAsync(venueId, request, ct);
```

- Leave which validator shape a request gets, and whether it is auto-validated or injected, to `validation`. Source: Tommy's decision, as above.
- A `Request` may carry a framework type for binding, such as an upload's `IFormFile`, but a service never receives one. The controller extracts a plain application shape (a stream plus the metadata the operation needs) before it calls the service. Why: a service signature that takes `IFormFile` or any `Microsoft.AspNetCore.*` type can only be called from inside an HTTP request. Source: Tommy's decision, as above.

```csharp
public sealed record Attachment(Stream Content, string FileExtension);

public interface IOrderService
{
    Task<OrderDto> PlaceAsync(OrderRequest request, IReadOnlyList<Attachment> attachments, CancellationToken ct);
}
```

### Action names

- Name a controller's only query action `Get`, because the route and controller already say what it returns. Once a controller has more than one query action, name each for what it returns, and none is `Get`. Source: Tommy's decision, as above.

```text
WarehouseController   Get                       its only query action
OrderController       GetById, GetPending       two query actions, each named for its result
```

### Idempotency is an API-boundary concern

- Use the vocabulary of the IETF [`Idempotency-Key` draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/), which has expired but is the de facto industry term; [Stripe's idempotent requests](https://docs.stripe.com/api/idempotent_requests) use the same model. The client sends an `Idempotency-Key` header that carries a UUID. The server stores the `IdempotencyKey` itself (key, `IdempotencyHash`, outcome) with no `Record`, `Receipt` or `Command` noun. The hash is a SHA-256 the server computes over the fields that define one operation, and the client never sends it. Source: IETF draft, as linked; Tommy's decision, as above.
- Answer a missing key on an endpoint that requires one with `400`, the same key with a different hash with `422`, a retry while the original is still processing with `409`, and a completed operation with an equal hash by replaying its stored outcome. Keep the key at the API boundary: domain and application operations never take it as a concept of their own. Why: it describes a request, not a business operation. Source: Tommy's decision, as above.

### Translate vocabulary once, at the boundary

- Where the product's public term differs from the domain's term, translate exactly once in the Api layer: explicit lowercase route templates and product vocabulary in HTTP models and actions, while application services, repositories, entities and database columns keep the domain term throughout. Never introduce an alias identifier for the same concept below the HTTP boundary. Why: that is two names for one thing in the layer least able to absorb it. Source: Tommy's decision, as above.
- Let controller ownership follow the resource's domain module; a shared route prefix alone doesn't justify a wrapper controller named after the prefix. Where a request header or token already selects a scope, don't repeat that selector in a route or query string. A zero-or-one relationship is a singleton sub-resource (`/api/organization/venue`), not an invented multi-item collection and not a human-user resource, and a canonical entity stays addressable by its own id at `/api/venue/{venueId}`. Source: Tommy's decision, as above.

### Name the resource segment once

- When a resource's routes span more than one prefix, or a sibling controller nests under it, have the owning controller declare its segment once as `RouteSegment`, and interpolate that constant in every other route on the resource, including an absolute per-action override. Why: two literal spellings of one resource drift on the first rename, and the compiler can't catch a route that silently stopped matching its sibling. Source: Tommy's decision, as above.

```csharp
[ApiController]
[Route($"api/{RouteSegment}")]
internal sealed class WarehouseController : ControllerBase
{
    internal const string RouteSegment = "warehouse";

    private readonly IWarehouseService warehouseService;

    public WarehouseController(IWarehouseService warehouseService)
    {
        this.warehouseService = warehouseService;
    }

    [HttpGet($"/api/organization/{RouteSegment}")]
    public Task<WarehouseDto> GetCurrent(CancellationToken ct) => warehouseService.GetCurrentAsync(ct);
}

[ApiController]
[Route($"api/{WarehouseController.RouteSegment}/{{warehouseId:guid}}/reviews")]
internal sealed class WarehouseReviewController : ControllerBase;
```

### Rate limiting

- Give an endpoint a rate-limit policy only when it is exposed on the trust axis or the cost axis. Trust: an anonymous or pre-authentication surface (public browse, sign-in, sign-up, password reset, an inbound webhook) is reachable by callers nobody can identify, so partition on the client IP. Cost: one authenticated call is expensive (a multi-source read, bulk export, image processing, notification fan-out) or destructive and irreversible (a bulk delete, a payment), so partition on the authenticated subject, falling back to the client IP when it is absent. Every other endpoint stays unthrottled. Authentication, admin gating and a naturally low call rate aren't reasons to throttle, so a destructive admin operation is throttled while ordinary admin CRUD isn't. Source: Tommy's decision, as above.
- Install no global limiter. Declare one named policy per surface, and opt an endpoint in explicitly with `[EnableRateLimiting(RateLimitPolicies.SignIn)]`. Make each policy a fixed window whose permit limit and window bind from configuration, answer a rejection with `429`, and set a destructive or expensive policy tight enough that legitimate use never approaches it. Why: a blanket limiter taxes every request and hides which surfaces are defended, and keying a per-user policy on IP lets one user behind a shared NAT throttle another and lets one user spread across many IPs slip the cap. Source: Microsoft [ASP.NET Core rate limiting](https://learn.microsoft.com/aspnet/core/performance/rate-limit); Tommy's decision, as above.

```csharp
services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    options.AddPolicy(RateLimitPolicies.SignIn, context =>
        RateLimitPartition.GetFixedWindowLimiter(ClientAddress(context), _ => signInWindow));
    options.AddPolicy(RateLimitPolicies.BulkExport, context =>
        RateLimitPartition.GetFixedWindowLimiter(
            context.User.FindFirstValue(ClaimTypes.NameIdentifier) ?? ClientAddress(context),
            _ => bulkExportWindow));
});
```

## Check

For an HTTP endpoint change, check that services return DTOs and never a `Response`, that a write input is a `Request` and not the read DTO, that no `IFormFile` reaches a service, that route segments come from one constant, and that any rate-limit policy is justified by trust or cost.
