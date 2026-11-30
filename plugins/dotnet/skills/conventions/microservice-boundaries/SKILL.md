---
name: microservice-boundaries
description: Use when deciding what a .NET service may depend on, how two services communicate, or which protocol an endpoint or client should use.
---

# Service boundaries and communication

Owns what a .NET service may depend on, how services talk to each other, and the protocol decision table. It applies to distributed services. The messaging role is `messaging` and the Protobuf conventions are `proto`.

## Agreed

### Two kinds of service

- An adapter service is a shared runtime dependency present in every host, such as identity or payments. Any service may call one synchronously and may wait for it at startup, so those waits belong in the shared host helpers and apply everywhere. Source: Tommy's decision, TJ Agents [`dotnet:microservice-boundaries`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/microservice/boundaries/SKILL.md).
- A data service owns its own data and audience, and must never depend on another data service's runtime. Cross-data-service coupling is published contracts and events only. A data service waiting on another at startup is the bug never to introduce. Why: it recreates the monolith's deployment coupling while keeping the cost of separate services. Source: Tommy's decision, as above.
- Where a standalone host lacks another data service's events at seed time, the producing service ships a seeding simulator that replays them. Never run the other data service to fix it, and never write the projected rows directly (see `seeding-scope`). Source: Tommy's decision, as above.
- Shared code consumed by every service models the intersection of what its consumers need, never the union. A member populated or meaningful for only one audience doesn't belong on a shared type; either the caller resolves it and passes it in, or it lives in a separate abstraction that only the services with that concept depend on. Source: Tommy's decision, as above.
- Never share a transaction across services. Coordinate with messages through an outbox. Why: a transaction can't span independently deployed databases. Source: Tommy's decision, as above.

### The consumer chooses the protocol

If you can name who calls an endpoint, the protocol is decided. The default is gRPC, and HTTP appears only at the boundaries where something outside your control dictates the wire format. Source: Tommy's decision, as above.

| Consumer | Protocol | Why |
|---|---|---|
| Your service to your service (sync) | gRPC | Both sides are yours: contract-first `.proto`, HTTP/2 multiplexing, smaller payloads, codegen at both ends |
| Browser, mobile or SPA | HTTP/JSON | A browser can't open a raw gRPC connection |
| Third party calling in (webhooks) | HTTP/JSON | The third party dictates the protocol |
| OIDC and OAuth token endpoints | HTTP/JSON | OAuth is HTTP by specification |
| Event-driven or fire-and-forget | Message bus | If the caller doesn't need an answer now, it is a message |

### Synchronous hops

- Keep one `.proto` per service as the single source of truth, and generate the client and server from it, with no hand-written contract on either side. A service's RPC surface mirrors its in-process facade: the same command and query operations. Why: generated code can't drift from the contract. Source: Tommy's decision, as above.
- Register clients with `AddGrpcClient<T>()` against a logical service name that Aspire's `AddServiceDiscovery()` resolves, never a hard-coded URL. Authenticate service-to-service calls with a `client_credentials` bearer token in the call metadata, from the same token service the rest of the platform uses. Source: Tommy's decision, as above.
- Don't use gRPC-Web to reach a service from a browser; frontends go through that service's HTTP edge. Source: Tommy's decision, as above.

```csharp
services.AddGrpcClient<Proto.Escrow.EscrowClient>(options => options.Address = new Uri("https://escrow"));
```

### HTTP surfaces

- Write new endpoints, including webhooks and any net-new edge endpoint, as minimal APIs. Existing public APIs keep their controllers; don't rewrite working edge endpoints for protocol consistency, and let the two converge over time. Source: Tommy's decision, as above.
- Consume HTTP you don't own through a typed Refit interface: a `[Get]` and `[Post]` annotated contract registered with `AddRefitClient<T>()`, with the base address and any auth handler attached at registration. Don't hand-roll `IHttpClientFactory.CreateClient()` with manual `JsonDocument` parsing for a call a typed interface can express, and use raw `HttpClient` only where Refit can't model the call. Source: Tommy's decision, as above.
- Don't consume your own HTTP internally: if both ends are yours the call is gRPC, because Refit there means two contract surfaces for one service. The only acceptable case is a temporary transition window before a service has its RPC surface. Source: Tommy's decision, as above.
- A stateful singleton that injects a typed client captures one `HttpMessageHandler` for the process lifetime, with no handler rotation. Accept that only for a stable, infrequently used internal endpoint, and never copy the shape onto a hot or DNS-volatile client; those stay scoped or transient so the factory rotates handlers. Source: Microsoft [`IHttpClientFactory` guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/httpclient-factory); Tommy's decision, as above.

### Serving gRPC and HTTP from one host

- Kestrel maps both in one app, and the risks are operational. gRPC needs HTTP/2 end to end: over TLS it negotiates through ALPN, but the production ingress must speak HTTP/2 all the way through or calls never reach the service. gRPC multiplexes over one long-lived connection, so a naive L4 balancer pins all traffic to one backend, and per-call balancing needs a gRPC-aware L7 proxy. Auth, error mapping and logging are configured once per protocol, and `AddServiceDefaults()` covers most of it for both. Source: Microsoft [gRPC on ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/grpc/); Tommy's decision, as above.

### What Aspire gives and doesn't give

- Aspire removes the plumbing, not the protocol decision. `AddServiceDiscovery()` resolves logical names from injected configuration, so `HttpClient` and gRPC channels target `http://payments` and not an environment-specific URL. `AddServiceDefaults()` applies OpenTelemetry, health checks and `AddStandardResilienceHandler()` uniformly to gRPC and HTTP clients. `AddRefitClient<T>()` and `AddGrpcClient<T>()` both point at the logical service name. Aspire doesn't generate `.proto`, share contracts, version anything or handle auth; those stay yours. Why: people assume it does. Source: Microsoft [.NET Aspire service discovery](https://learn.microsoft.com/en-us/dotnet/aspire/service-discovery/overview); Tommy's decision, as above.

## Check

For a new call between services, name the consumer and check the protocol against the table, that no data service depends on another's runtime, and that no URL is hard-coded.
