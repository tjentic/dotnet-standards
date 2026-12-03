---
name: proto
description: "Use when writing or changing a gRPC service or client with Protobuf: message naming, mappers, what crosses the wire, call credentials, or mapping an RpcException to an error."
---

# gRPC and Protobuf

Owns proto and C# naming, mapper ownership, what may cross the wire, and client error mapping.

Applies to a service that owns or consumes a `.proto`. Whether a hop is gRPC at all is `microservice-boundaries`.

## Proto names are wire vocabulary

A `.proto` message keeps the native RPC `*Request` and `*Response` names: generated and wire-only. The application's C# payload follows `dtos`.

```csharp
// CORRECT: proto keeps RPC vocabulary; the C# payload is named for what it is
Task<Result<Shipment, DispatchError>> DispatchAsync(...);

// WRONG: wire naming leaking into the application signature
Task<Result<ShipmentResponse, DispatchError>> DispatchAsync(...);
```

## Each side owns its mappers

Convert between proto and domain types as `mapping` says, with the client and server sides each owning their own mappers.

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

## What crosses the wire

- The wire carries an open string code, a published message and a semantic kind; discriminated unions and Results stay in-process.
- A client maps an application-error `RpcException` back to its operation-owned error with a total `ToXError()` extension, using a private `FrozenDictionary<string, XError>` of reconstructible case instances keyed by code. Validate code, message and kind. An unknown code, or a known code whose message or kind changed, throws an operation-specific contract-mismatch exception carrying the original `RpcException`, so a deployment skew surfaces as a mismatch rather than a business `Unknown` case.

```csharp
private static readonly FrozenDictionary<string, OrderError> errors =
    new OrderError[]
    {
        new OrderError.CustomerNotFound(),
        new OrderError.AddressRejected()
    }
    .ToFrozenDictionary(error => error.Definition.Code);
```

- Put only reconstructible cases in the map. A case with a payload needs structured wire detail and an explicit mapper that rebuilds the payload; if the transport doesn't carry that data, the case stays in-process.

## Credentials belong to the client registration

- Register each generated client with `AddGrpcClient<T>` and attach the token in an `AddCallCredentials` callback. It runs per call and resolves from the container then, so the token service refreshes an expiring token. The scope string belongs to the client registration, since it describes what that stub may do.

```csharp
services.AddGrpcClient<Proto.Escrow.EscrowClient>(o => o.Address = new Uri(address))
    .AddCallCredentials(async (_, metadata, sp) =>
    {
        var token = await sp.GetRequiredService<ITokenService>().GetTokenAsync("payments:write").ConfigureAwait(false);
        metadata.Add("Authorization", $"Bearer {token}");
    });
```

- Send call credentials only over TLS: use an `https` address for a client that has `AddCallCredentials`, since gRPC applies `CallCredentials` only to a TLS channel. If a development environment must send them over `http`, set `UnsafeUseInsecureChannelCallCredentials` on the channel explicitly and only there.
- Keep auth out of call sites (no `Metadata` built by callers and passed to each stub method) and out of registration time (no token captured when the client is registered). When several stubs point at one service with the same scope, factor the callback into one extension.

## Cancellation precedes error mapping

Catch caller cancellation before application errors and rethrow `OperationCanceledException` with the caller's token. Leave unrelated availability, network and protocol failures as their original `RpcException`, so retry and dead-letter behaviour works. Put the reusable cancellation predicate and operation-detail extraction in a shared gRPC utility library, and keep the case map and mismatch exception in the owning client.

## Enforcement

Duplicate codes fail a mapper contract test. The total mapper is the only entry point (no public `TryToXError`, nullable parsers, parser-precedence chains or runtime assembly discovery). Publish and deploy updated contracts and clients before a server emits a new code.

## Check

Check that the mapper is total, duplicate codes fail a test, credentials come from `AddCallCredentials`, and cancellation is caught before error mapping.
