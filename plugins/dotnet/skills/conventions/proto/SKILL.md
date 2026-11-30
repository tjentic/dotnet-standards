---
name: proto
description: "Use when writing or changing a gRPC service or client with Protobuf: message naming, mappers, what crosses the wire, call credentials, or mapping an RpcException to an error."
---

# gRPC and Protobuf

Owns proto and C# naming, mapper ownership, what may cross the wire, and client error mapping. It applies to a service that owns or consumes a `.proto`. Whether a hop is gRPC at all is `microservice-boundaries`.

## Agreed

### Proto names are wire vocabulary

- A `.proto` message keeps the native RPC `*Request` and `*Response` names. They are generated, wire-only, and never the application payload type. The application's C# payload follows `dtos`. Why: wire naming in an application signature ties callers to the transport. Source: Tommy's decision, TJ Agents [`dotnet:proto`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/proto/SKILL.md).

```csharp
// CORRECT: proto keeps RPC vocabulary; the C# payload is named for what it is
Task<Result<Shipment, DispatchError>> DispatchAsync(...);

// WRONG: wire naming leaking into the application signature
Task<Result<ShipmentResponse, DispatchError>> DispatchAsync(...);
```

### Each side owns its mappers

- Convert between proto and domain types as `mapping` says, with the client and server sides each owning their own mappers and never sharing one. Why: each side changes for its own reasons. Source: Tommy's decision, as above.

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

- The wire carries an open string code, a published message and a semantic kind. It never carries a discriminated-union type or a Result, which are in-process constructs. Source: Tommy's decision, as above.
- A client maps an application-error `RpcException` back to its operation-owned error with a total `ToXError()` extension, using a private `FrozenDictionary<string, XError>` of reconstructible case instances keyed by code. Validate code, message and kind. An unknown code, or a known code whose message or kind changed, throws an operation-specific contract-mismatch exception that carries the original `RpcException`, and never degrades into a domain `Unknown` case. Why: that would hide a deployment mismatch as a business outcome. Source: Tommy's decision, as above.

```csharp
private static readonly FrozenDictionary<string, OrderError> errors =
    new OrderError[]
    {
        new OrderError.CustomerNotFound(),
        new OrderError.AddressRejected()
    }
    .ToFrozenDictionary(error => error.Definition.Code);
```

- Put only reconstructible cases in the map. A case with a payload needs structured wire detail and an explicit mapper that rebuilds the payload; if the transport doesn't carry that data, the case stays in-process. Never discard a payload to force a case through code-only lookup. Source: Tommy's decision, as above.

### Credentials belong to the client registration

- Register each generated client with `AddGrpcClient<T>` and attach the token in an `AddCallCredentials` callback. The callback runs per call and resolves from the container then, so a token that expires mid-process is refreshed by the token service and not frozen into the channel. The scope string belongs to the client registration, because it describes what that stub may do, not the individual call. Source: Microsoft [call credentials in gRPC for .NET](https://learn.microsoft.com/en-us/aspnet/core/grpc/authn-and-authz); Tommy's decision, as above.

```csharp
services.AddGrpcClient<Proto.Escrow.EscrowClient>(o => o.Address = new Uri(address))
    .AddCallCredentials(async (_, metadata, sp) =>
    {
        var token = await sp.GetRequiredService<ITokenService>().GetTokenAsync("payments:write").ConfigureAwait(false);
        metadata.Add("Authorization", $"Bearer {token}");
    });
```

- Don't build `Metadata` in the calling code and pass it to every stub method, which puts an auth concern in every call site and lets one be forgotten. Don't capture a token when the client is registered, which pins the process to the first token it got. When several stubs point at one service with the same scope, factor the callback into one extension; a scope typo in one pasted copy is a runtime 403 in one code path only. Source: Tommy's decision, as above.

### Cancellation precedes error mapping

- Catch caller cancellation before application errors and rethrow `OperationCanceledException` with the caller's token. Leave unrelated availability, network and protocol failures as their original `RpcException`, so retry and dead-letter behaviour still works. Put the reusable cancellation predicate and operation-detail extraction in a shared gRPC utility library, and keep the case map and the mismatch exception in the owning client. Source: Tommy's decision, as above.

### Enforcement

- Make duplicate codes fail a mapper contract test. Don't expose a public `TryToXError`, nullable parsers, parser-precedence chains or runtime assembly discovery; the total mapper is the only entry point. Publish and deploy updated contracts and clients before a server emits a new code. Why: an older client otherwise meets a code it can't map. Source: Tommy's decision, as above.

## Check

For a gRPC client or server change, check the mapper is total, that duplicate codes fail a test, that credentials come from `AddCallCredentials`, and that cancellation is caught before error mapping.
