---
name: proto
description: "Use when writing, changing or reviewing a .proto file or a gRPC service or client: message names, mappers, what crosses the wire, call credentials, or mapping an RpcException to an error."
---

# gRPC and Protobuf

Owns proto and C# naming, mapper ownership, what may cross the wire, and client error mapping.

Applies to a service that owns or consumes a `.proto`. Whether a hop is gRPC at all is `microservice-boundaries`.

## Proto names are wire vocabulary

Keep the native RPC `*Request` and `*Response` names on `.proto` messages, generated and wire-only. Name the application's C# payload by `dtos`: `Task<Result<Shipment, DispatchError>>`, not `Result<ShipmentResponse, …>`.

## Each side owns its mappers

Convert between proto and domain types as `mapping` says, with client and server each owning their mappers.

```csharp
internal static class ShipmentMappers
{
    extension(Proto.ShipmentResponse response)
    {
        public Shipment ToShipment() => ...;
    }
}
```

## What crosses the wire

- Send an open string code, a published message and a semantic kind; keep discriminated unions and Results in-process.
- A client maps an application-error `RpcException` to its operation-owned error with a total `ToXError()` extension over a private `FrozenDictionary<string, XError>` of reconstructible case instances keyed by code, validating code, message and kind. An unknown code, or a known code whose message or kind changed, throws an operation-specific contract-mismatch exception carrying the original `RpcException`, so deployment skew surfaces as a mismatch, not a business `Unknown`.

```csharp
private static readonly FrozenDictionary<string, OrderError> errors =
    new OrderError[] { new OrderError.CustomerNotFound(), new OrderError.AddressRejected() }
        .ToFrozenDictionary(error => error.Definition.Code);
```

- Put only reconstructible cases in the map. A case with a payload needs structured wire detail and an explicit mapper that rebuilds it; without that transport data, the case stays in-process.

## Credentials belong to the client registration

- Register each generated client with `AddGrpcClient<T>` and attach the token in an `AddCallCredentials` callback, which runs per call and resolves from the container then, so the token service refreshes an expiring token. The scope string belongs to the registration.

```csharp
services.AddGrpcClient<Proto.Escrow.EscrowClient>(o => o.Address = new Uri(address))
    .AddCallCredentials(async (_, metadata, sp) =>
    {
        var token = await sp.GetRequiredService<ITokenService>().GetTokenAsync("payments:write").ConfigureAwait(false);
        metadata.Add("Authorization", $"Bearer {token}");
    });
```

- Give a client with `AddCallCredentials` an `https` address: gRPC applies `CallCredentials` only over TLS. Where a development environment must use `http`, set `UnsafeUseInsecureChannelCallCredentials` explicitly on that channel only.
- Attach auth only in that callback: not as `Metadata` built at call sites, nor as a token captured at registration. Factor the callback into one extension when several stubs share a service and scope.

## Cancellation precedes error mapping

Catch caller cancellation before application errors and rethrow `OperationCanceledException` with the caller's token. Leave unrelated availability, network and protocol failures as their original `RpcException`, so retry and dead-letter behaviour works. Put the reusable cancellation predicate and operation-detail extraction in a shared gRPC utility library, and the case map and mismatch exception in the owning client.

## Enforcement

A mapper contract test fails duplicate codes. The total mapper is the only entry point, with no public `TryToXError`, nullable parsers, parser-precedence chains or runtime assembly discovery. Publish and deploy updated contracts and clients before a server emits a new code.

## Check

Check that the mapper is total, duplicate codes fail a test, credentials come from `AddCallCredentials`, and cancellation is caught before error mapping.
