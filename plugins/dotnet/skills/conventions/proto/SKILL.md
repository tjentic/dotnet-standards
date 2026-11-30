---
name: proto
description: "Use when writing or changing a gRPC service or client with Protobuf: message naming, mappers, what crosses the wire, call credentials, or mapping an RpcException to an error."
---

# gRPC and Protobuf

Owns proto and C# naming, mapper ownership, what may cross the wire, and client error mapping. It applies to a service that owns or consumes a `.proto`. Whether a hop is gRPC at all is `microservice-boundaries`.

Unless a rule names its own source, its source is Tommy's decision, recorded in TJ Agents [`dotnet:proto`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/proto/SKILL.md). A rule that cites a reference also rests on that decision.

## Agreed

### Proto names are wire vocabulary

- A `.proto` message keeps the native RPC `*Request` and `*Response` names. They are generated, wire-only, and never the application payload type. The application's C# payload follows `dtos`. The source gives no reason.

```csharp
// CORRECT: proto keeps RPC vocabulary; the C# payload is named for what it is
Task<Result<Shipment, DispatchError>> DispatchAsync(...);

// WRONG: wire naming leaking into the application signature
Task<Result<ShipmentResponse, DispatchError>> DispatchAsync(...);
```

### Each side owns its mappers

- Convert between proto and domain types as `mapping` says, with the client and server sides each owning their own mappers and never sharing one. The source gives no reason.

```csharp
internal static class ShipmentMappers
{
    extension(Proto.ShipmentResponse response)
    {
        public Shipment ToShipment() => ...;
    }

    extension(Proto.ShipmentStatusType status)
    {
        public ShipmentStatus ToShipmentStatus() => ...;
    }
}
```

### What crosses the wire

- The wire carries an open string code, a published message and a semantic kind. It never carries a discriminated-union type or a Result. Why: those are in-process constructs.
- A client maps an application-error `RpcException` back to its operation-owned error with a total `ToXError()` extension, using a private `FrozenDictionary<string, XError>` of reconstructible case instances keyed by code. Validate code, message and kind. An unknown code, or a known code whose message or kind changed, throws an operation-specific contract-mismatch exception that carries the original `RpcException`, and never degrades into a domain `Unknown` case. Why: that hides a deployment skew as a business outcome.

```csharp
private static readonly FrozenDictionary<string, OrderError> errors =
    new OrderError[]
    {
        new OrderError.CustomerNotFound(),
        new OrderError.AddressRejected()
    }
    .ToFrozenDictionary(error => error.Definition.Code);
```

- Put only reconstructible cases in the map. A case with a payload needs structured wire detail and an explicit mapper that rebuilds the payload; if the transport doesn't carry that data, the case stays in-process. Never discard a payload to force a case through code-only lookup. The source gives no reason.

### Credentials belong to the client registration

- Register each generated client with `AddGrpcClient<T>` and attach the token in an `AddCallCredentials` callback. The callback runs per call and resolves from the container then, so a token that expires mid-process is refreshed by the token service and not frozen into the channel. The scope string belongs to the client registration, because it describes what that stub may do, not the individual call.

```csharp
services.AddGrpcClient<Proto.Escrow.EscrowClient>(o => o.Address = new Uri(address))
    .AddCallCredentials(async (_, metadata, sp) =>
    {
        var token = await sp.GetRequiredService<ITokenService>().GetTokenAsync("payments:write").ConfigureAwait(false);
        metadata.Add("Authorization", $"Bearer {token}");
    });
```

- Send call credentials only over TLS: use an `https` address for a client that has `AddCallCredentials`. gRPC applies `CallCredentials` only to a channel secured with TLS, and sending authentication headers over an insecure connection shouldn't be done in production. If a development environment must send them over `http`, set `UnsafeUseInsecureChannelCallCredentials` on the channel explicitly and only there. Why: authentication headers over an insecure connection have security implications. Source: Microsoft [authentication and authorization in gRPC](https://learn.microsoft.com/en-us/aspnet/core/grpc/authn-and-authz).

- Don't build `Metadata` in the calling code and pass it to every stub method, which puts an auth concern in every call site and lets one be forgotten. Don't capture a token when the client is registered, which pins the process to the first token it got. When several stubs point at one service with the same scope, factor the callback into one extension; a scope typo in one pasted copy is a runtime 403 in one code path only.

### Cancellation precedes error mapping

- Catch caller cancellation before application errors and rethrow `OperationCanceledException` with the caller's token. Leave unrelated availability, network and protocol failures as their original `RpcException`, so retry and dead-letter behaviour still works. Put the reusable cancellation predicate and operation-detail extraction in a shared gRPC utility library, and keep the case map and the mismatch exception in the owning client. The source gives no reason for catching cancellation first or for the library split.

### Enforcement

- Make duplicate codes fail a mapper contract test. Don't expose a public `TryToXError`, nullable parsers, parser-precedence chains or runtime assembly discovery; the total mapper is the only entry point. Publish and deploy updated contracts and clients before a server emits a new code. The source gives no reason.

## Check

For a gRPC client or server change, check the mapper is total, that duplicate codes fail a test, that credentials come from `AddCallCredentials`, and that cancellation is caught before error mapping.
