---
name: http-api
description: "Use when writing, changing or reviewing an ASP.NET Core HTTP API, its endpoints, controllers or the application services behind them: DTO or Response types, Request records, action and route names, idempotency keys or rate limiting."
---

# HTTP API contracts

Owns the shape of an HTTP contract: when a type is a DTO or a `Response`, write-input `Request` records, route vocabulary, idempotency and rate limiting.

Applies to ASP.NET Core HTTP APIs. Data-shape words (`Dto`, `Summary`, `Pagination<T>`) are `dotnet:dtos`. `Request` and `Response` name the boundary contract; the application keeps domain-shaped payloads.

## Services return DTOs; only the Api layer speaks HTTP

- Application services return DTOs, named by `dotnet:dtos`, from the module's application layer, or its contracts project for cross-module shapes, so workers, RPC servers and message handlers can call them. A `Response` stays in the Api layer.
- A controller returns the DTO verbatim by default. Add a `Response` in the Api layer when the wire shape genuinely differs: versioning, role-based shaping, hypermedia, or several endpoints rendering one DTO differently.
- A public, anonymous read may keep a dedicated `XResponse` even as a field-for-field clone of the DTO, as the frozen wire contract, so the internal DTO can grow server-only fields or change projection.

## Write inputs are `Request` records

- A service's write input is a `Request` in the application layer, separate from the read DTO, which carries server-owned fields such as `Id` and `UserId`.
- Take identity from the route or method parameter, and declare request properties `{ get; init; }`.
- Share one `XRequest` while create and update accept the identical writable shape; split them when they diverge.
- Name a request file only `XRequest.cs` for one record or `XRequests.cs` for several of one resource, keeping read DTOs and write inputs in separate files.
- Validator shape and invocation are `dotnet:validation`.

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

- A `Request` may carry a binding type such as `IFormFile`. The controller extracts a stream plus the metadata the operation needs, so service signatures take only plain application shapes, with no `Microsoft.AspNetCore.*` type.

```csharp
public sealed record Attachment(Stream Content, string FileExtension);

Task<OrderDto> PlaceAsync(OrderRequest request, IReadOnlyList<Attachment> attachments, CancellationToken ct);
```

## Action names

Name a controller's only query action `Get`. With more than one, name each for what it returns (`GetById`, `GetPending`), none `Get`.

## Idempotency at the API boundary

- Use the IETF [`Idempotency-Key` draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/) vocabulary.
- The client sends an `Idempotency-Key` header carrying a UUID. The server stores an `IdempotencyKey` (key, `IdempotencyHash`, outcome), with no `Record`, `Receipt` or `Command` noun. The server computes the hash as SHA-256 over the fields that define one operation.
- Answer a missing required key `400`, the same key with a different hash `422`, a retry while the original is processing `409`, and replay the stored outcome for a completed operation with an equal hash. Domain and application operations take no idempotency key.

## Translate vocabulary once, at the boundary

- Where the product's public term differs from the domain's, translate once in the Api layer: explicit lowercase route templates and product vocabulary in HTTP models and actions. Application services, repositories, entities and columns keep the one domain term.
- Place a controller in the resource's domain module, not in a wrapper named after a shared route prefix. Omit from route and query a scope selector that a header or token already supplies. Model a zero-or-one relationship as a singleton sub-resource (`/api/organization/venue`), not an invented collection or user resource, and keep the canonical entity addressable by its own id at `/api/venue/{venueId}`.

## Name the resource segment once

When a resource's routes span prefixes or a sibling controller nests under it, the owning controller declares its segment as `RouteSegment`, and every other route on the resource, including an absolute per-action override, interpolates it.

```csharp
[Route($"api/{RouteSegment}")]
internal sealed class WarehouseController : ControllerBase
{
    internal const string RouteSegment = "warehouse";

    [HttpGet($"/api/organization/{RouteSegment}")]
    public Task<WarehouseDto> GetCurrent(CancellationToken ct) => warehouseService.GetCurrentAsync(ct);
}

[Route($"api/{WarehouseController.RouteSegment}/{{warehouseId:guid}}/reviews")]
internal sealed class WarehouseReviewController : ControllerBase;
```

## Rate limiting

- Throttle an endpoint only on the trust or cost axis. Trust: an anonymous or pre-authentication surface (public browse, sign-in, sign-up, password reset, inbound webhook), partitioned on client IP. Cost: an expensive authenticated call (multi-source read, bulk export, image processing, notification fan-out) or a destructive, irreversible one (bulk delete, payment), partitioned on the authenticated subject, falling back to client IP. Leave every other endpoint unthrottled: authentication, admin gating and a low call rate aren't reasons, so a destructive admin operation is throttled and ordinary admin CRUD isn't.
- Declare one named policy per surface and opt each endpoint in with `[EnableRateLimiting(RateLimitPolicies.SignIn)]`, with no global limiter. Each policy is a fixed window whose permit limit and window bind from configuration, rejecting with `429`, and a destructive or expensive policy stays tight enough that legitimate use never approaches it. Key a per-user policy on the subject, not the IP.

```csharp
services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    options.AddPolicy(RateLimitPolicies.BulkExport, context =>
        RateLimitPartition.GetFixedWindowLimiter(
            context.User.FindFirstValue(ClaimTypes.NameIdentifier) ?? ClientAddress(context),
            _ => bulkExportWindow));
});
```

## Check

Check that services return DTOs, write inputs are `Request` records, services take no ASP.NET Core type, route segments come from one constant, and each rate-limit policy is justified by trust or cost.
