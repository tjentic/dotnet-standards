---
name: microservice-boundaries
description: Use when deciding what a .NET service or its shared code may depend on, how two services communicate or an endpoint's or client's protocol, adding or changing a distributed service's calls, endpoints, webhooks or HTTP clients, or reviewing these.
---

# Service boundaries and communication

Owns what a .NET service may depend on, how services talk to each other, and the protocol decision table.

Applies to distributed services. Messaging is `messaging`; Protobuf is `proto`.

## Two kinds of service

- An adapter service, such as identity or payments, is a shared runtime dependency in every host. Any service may call one synchronously and wait for it at startup, through the shared host helpers.
- A data service owns its data and audience and depends on no other data service's runtime, including at startup; it couples to others only through published contracts and events.
- Where a standalone host lacks another data service's events at seed time, the producing service ships a seeding simulator that replays them; run no other data service, and let the simulator's events produce the projected rows (see `seeding-scope`).
- Shared code models the intersection of what its consumers need. Pass in a member meaningful to one audience from the caller, or put it in a separate abstraction only services with that concept depend on.
- Coordinate across services with messages through an outbox, each service in its own transaction.

## The consumer chooses the protocol

Default to gRPC; use HTTP only where something outside your control dictates the wire format.

| Consumer | Protocol | Why |
|---|---|---|
| Your service to your service (sync) | gRPC | Contract-first `.proto`, HTTP/2 multiplexing, smaller payloads, codegen at both ends |
| Browser, mobile or SPA | HTTP/JSON | A browser can't open a raw gRPC connection |
| Third party calling in (webhooks) | HTTP/JSON | The third party dictates the protocol |
| OIDC and OAuth token endpoints | HTTP/JSON | OAuth is HTTP by specification |
| Event-driven or fire-and-forget | Message bus | The caller doesn't need an answer now |

## Synchronous hops

- Keep one `.proto` per service as the single contract, generating client and server from it. Its RPC surface mirrors the in-process facade's commands and queries.
- Register clients with `AddGrpcClient<T>()` against a logical service name that `AddServiceDiscovery()` resolves, so no URL is hard-coded. Authenticate service-to-service calls with a `client_credentials` bearer token from the platform's token service in the call metadata.
- Frontends reach a service through its HTTP edge, not gRPC-Web.

```csharp
services.AddGrpcClient<Proto.Escrow.EscrowClient>(options => options.Address = new Uri("https://escrow"));
```

## HTTP surfaces

- Write new endpoints, including webhooks, as minimal APIs. Existing public APIs keep their controllers and converge over time: a new action for a resource an existing controller already serves stays a controller action, and a new resource is a minimal API.
- Consume HTTP you don't own through a typed Refit interface (`[Get]`, `[Post]`, registered with `AddRefitClient<T>()` with base address and auth handler). Use raw `HttpClient` only where Refit can't model the call.
- Call your own services over gRPC, except with Refit during a temporary transition before a service has its RPC surface.
- A typed client injected into a stateful singleton keeps one `HttpMessageHandler` for the process lifetime; allow that only for a stable, infrequently used internal endpoint, and keep hot or DNS-volatile clients scoped or transient.

## One host for gRPC and HTTP

Map both in one Kestrel app. Keep HTTP/2 end to end, including through the production ingress. Balance per call with a gRPC-aware L7 proxy, since gRPC multiplexes over one long-lived connection that an L4 balancer pins to one backend. Configure auth, error mapping and logging once per protocol; `AddServiceDefaults()` covers most of it.

## What Aspire gives

`AddServiceDiscovery()` resolves logical names such as `https://payments` from injected configuration for `HttpClient`, gRPC, `AddRefitClient<T>()` and `AddGrpcClient<T>()`. `AddServiceDefaults()` adds OpenTelemetry, health checks and `AddStandardResilienceHandler()` to both client kinds. The protocol decision, `.proto` generation, shared contracts, versioning and auth stay yours.

## Check

For a new or changed call between services, name the consumer and check the protocol against the table, that no data service depends on another's runtime, and that no URL is hard-coded. Check that a new HTTP endpoint or webhook is a minimal API unless it adds an action for a resource an existing public API's controller already serves, that HTTP you don't own goes through Refit unless Refit can't model the call, and that no stateful singleton holds a typed client unless its endpoint is internal, stable and rarely used.
