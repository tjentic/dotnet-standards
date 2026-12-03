---
name: microservice-boundaries
description: Use when deciding what a .NET service may depend on, how two services communicate, or which protocol an endpoint or client should use.
---

# Service boundaries and communication

Owns what a .NET service may depend on, how services talk to each other, and the protocol decision table.

Applies to distributed services. The messaging role is `messaging` and the Protobuf conventions are `proto`.

## Two kinds of service

- An adapter service is a shared runtime dependency present in every host, such as identity or payments. Any service may call one synchronously and wait for it at startup, so those waits belong in the shared host helpers.
- A data service owns its own data and audience and never depends on another data service's runtime, including waiting on one at startup. Cross-data-service coupling is published contracts and events only.
- Where a standalone host lacks another data service's events at seed time, the producing service ships a seeding simulator that replays them; run no other data service, and let the simulator's events produce the projected rows (see `seeding-scope`).
- Shared code consumed by every service models the intersection of what its consumers need. A member meaningful for only one audience is resolved by the caller and passed in, or lives in a separate abstraction that only the services with that concept depend on.
- Share no transaction across services. Coordinate with messages through an outbox.

## The consumer chooses the protocol

If you can name who calls an endpoint, the protocol is decided. The default is gRPC; HTTP appears only where something outside your control dictates the wire format.

| Consumer | Protocol | Why |
|---|---|---|
| Your service to your service (sync) | gRPC | Both sides are yours: contract-first `.proto`, HTTP/2 multiplexing, smaller payloads, codegen at both ends |
| Browser, mobile or SPA | HTTP/JSON | A browser can't open a raw gRPC connection |
| Third party calling in (webhooks) | HTTP/JSON | The third party dictates the protocol |
| OIDC and OAuth token endpoints | HTTP/JSON | OAuth is HTTP by specification |
| Event-driven or fire-and-forget | Message bus | If the caller doesn't need an answer now, it is a message |

## Synchronous hops

- Keep one `.proto` per service as the single source of truth, with the client and server generated from it and no hand-written contract on either side. A service's RPC surface mirrors its in-process facade: the same command and query operations.
- Register clients with `AddGrpcClient<T>()` against a logical service name that Aspire's `AddServiceDiscovery()` resolves, so no URL is hard-coded. Authenticate service-to-service calls with a `client_credentials` bearer token in the call metadata, from the platform's token service.
- Frontends reach a service through its HTTP edge, not gRPC-Web.

```csharp
services.AddGrpcClient<Proto.Escrow.EscrowClient>(options => options.Address = new Uri("https://escrow"));
```

## HTTP surfaces

- Write new endpoints, including webhooks and any net-new edge endpoint, as minimal APIs. Existing public APIs keep their controllers; let the two converge over time rather than rewriting working edge endpoints.
- Consume HTTP you don't own through a typed Refit interface (`[Get]` and `[Post]` annotated, registered with `AddRefitClient<T>()`, base address and auth handler attached at registration). Use raw `HttpClient` only where Refit can't model the call, not a hand-rolled `IHttpClientFactory.CreateClient()` with manual `JsonDocument` parsing for a call a typed interface can express.
- Call your own services over gRPC; Refit there means two contract surfaces for one service. The only exception is a temporary transition window before a service has its RPC surface.
- A stateful singleton that injects a typed client captures one `HttpMessageHandler` for the process lifetime, with no handler rotation. Accept that only for a stable, infrequently used internal endpoint; a hot or DNS-volatile client stays scoped or transient so the factory rotates handlers.

## Serving gRPC and HTTP from one host

Kestrel maps both in one app. gRPC needs HTTP/2 end to end: over TLS it negotiates through ALPN, but the production ingress must speak HTTP/2 all the way through. gRPC multiplexes over one long-lived connection, so a naive L4 balancer pins all traffic to one backend; per-call balancing needs a gRPC-aware L7 proxy. Configure auth, error mapping and logging once per protocol; `AddServiceDefaults()` covers most of it for both.

## What Aspire gives

Aspire removes the plumbing, not the protocol decision. `AddServiceDiscovery()` resolves logical names from injected configuration, so `HttpClient` and gRPC channels target `https://payments` rather than an environment-specific URL. `AddServiceDefaults()` applies OpenTelemetry, health checks and `AddStandardResilienceHandler()` to gRPC and HTTP clients. `AddRefitClient<T>()` and `AddGrpcClient<T>()` both point at the logical service name. `.proto` generation, shared contracts, versioning and auth stay yours.

## Check

For a new call between services, name the consumer and check the protocol against the table, that no data service depends on another's runtime, and that no URL is hard-coded.
