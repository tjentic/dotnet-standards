---
name: http-api
description: "Use when writing or changing an ASP.NET Core HTTP API: DTO or Response, a write-input Request record, controller action and route names, idempotency keys, or rate limiting."
---

# HTTP API contracts

Owns the shape of an HTTP contract: when a type is a DTO or a `Response`, write-input `Request` records, route vocabulary, idempotency and rate limiting.

Applies to ASP.NET Core HTTP APIs. The words for data shapes (`Dto`, `Summary`, `Pagination<T>`) are `dotnet:dtos`. `Request` and `Response` describe the boundary contract, while the application keeps its domain-shaped payloads.

## Services return DTOs, and only the Api layer speaks HTTP

- Application services return `Dto` types from the module's application layer, or from its contracts project for cross-module shapes, so they stay callable from workers, RPC servers, message handlers and other non-HTTP consumers. An HTTP-flavoured `Response` stays in the Api layer.
- A controller returns the DTO verbatim (the default, right for most endpoints), or a `Response` from the Api layer where the wire shape genuinely differs from the DTO: versioning, role-based shaping, hypermedia, or several endpoints rendering the same DTO differently. Add a `Response` when that need arises.
- A public, anonymous surface may keep a dedicated `XResponse` even while it is a field-for-field clone of the DTO: there the `Response` is the frozen wire contract, so the internal read DTO can grow server-only fields or change projection shape without breaking public clients. This covers those public reads only.

## Write inputs are `Request` records

- A service's write input is a `Request` type in the application layer, separate from the read DTO (which carries server-owned fields such as `Id` and `UserId` a caller must not set).
- Take identity from the route or the method parameter, and declare request properties as `{ get; init; }`.
- Where create and update accept the identical writable shape, share one `XRequest`, and split them the moment the contracts diverge.
- Put one request record in `XRequest.cs`, and several belonging to one resource in `XRequests.cs`, so a read DTO and a write input never share a file as they would in an `XModels.cs`.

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

- Which validator shape a request gets, and how it is invoked, is `dotnet:validation`.
- A `Request` may carry a framework type for binding, such as an upload's `IFormFile`, but a service receives only plain application shapes: the controller extracts a stream plus the metadata the operation needs before it calls the service, so no service signature takes `IFormFile` or any `Microsoft.AspNetCore.*` type.

```csharp
public sealed record Attachment(Stream Content, string FileExtension);

public interface IOrderService
{
    Task<OrderDto> PlaceAsync(OrderRequest request, IReadOnlyList<Attachment> attachments, CancellationToken ct);
}
```

## Action names

A controller's only query action is `Get`. Once a controller has more than one query action, name each for what it returns, and none is `Get`.

```text
WarehouseController   Get                       its only query action
OrderController       GetById, GetPending       two query actions, each named for its result
```

## Idempotency is an API-boundary concern

- Use the vocabulary of the IETF [`Idempotency-Key` draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/), the de facto industry term (Stripe's idempotent requests use the same model).
- The client sends an `Idempotency-Key` header carrying a UUID. The server stores the `IdempotencyKey` itself (key, `IdempotencyHash`, outcome), named with no `Record`, `Receipt` or `Command` noun. The hash is a SHA-256 the server computes over the fields that define one operation; the client sends none.
- A missing key on an endpoint that requires one gets `400`, the same key with a different hash `422`, a retry while the original is still processing `409`, and a completed operation with an equal hash replays its stored outcome. The key stays at the API boundary: domain and application operations take no idempotency-key concept.

## Translate vocabulary once, at the boundary

- Where the product's public term differs from the domain's term, translate exactly once in the Api layer: explicit lowercase route templates and product vocabulary in HTTP models and actions, while application services, repositories, entities and database columns keep the domain term throughout, with one name per concept below the HTTP boundary.
- Controller ownership follows the resource's domain module; a shared route prefix alone doesn't justify a wrapper controller named after the prefix. Where a request header or token already selects a scope, the route and query string omit that selector. A zero-or-one relationship is a singleton sub-resource (`/api/organization/venue`), not an invented multi-item collection or a human-user resource, and a canonical entity stays addressable by its own id at `/api/venue/{venueId}`.

## Name the resource segment once

When a resource's routes span more than one prefix, or a sibling controller nests under it, the owning controller declares its segment once as `RouteSegment`, and every other route on the resource interpolates that constant, including an absolute per-action override, so a rename can't leave a sibling silently unmatched.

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

## Rate limiting

- An endpoint gets a rate-limit policy only when it is exposed on the trust axis or the cost axis. Trust: an anonymous or pre-authentication surface (public browse, sign-in, sign-up, password reset, an inbound webhook), partitioned on the client IP. Cost: one authenticated call is expensive (a multi-source read, bulk export, image processing, notification fan-out) or destructive and irreversible (a bulk delete, a payment), partitioned on the authenticated subject, falling back to the client IP when it is absent. Every other endpoint is unthrottled; authentication, admin gating and a naturally low call rate aren't reasons to throttle, so a destructive admin operation is throttled while ordinary admin CRUD isn't.
- Declare one named policy per surface and opt an endpoint in explicitly with `[EnableRateLimiting(RateLimitPolicies.SignIn)]`, with no global limiter (it taxes every request and hides which surfaces are defended). Each policy is a fixed window whose permit limit and window bind from configuration, a rejection answers `429`, and a destructive or expensive policy is tight enough that legitimate use never approaches it. Key a per-user policy on the subject, since IP keying lets one user behind a shared NAT throttle another and lets one user spread across many IPs slip the cap.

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

Check that services return DTOs and never a `Response`, a write input is a `Request` and not the read DTO, no `IFormFile` reaches a service, route segments come from one constant, and any rate-limit policy is justified by trust or cost.
