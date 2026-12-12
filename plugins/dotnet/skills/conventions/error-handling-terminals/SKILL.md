---
name: error-handling-terminals
description: Use when turning a Reunion Result or Option into an HTTP, worker or RPC response in a controller, endpoint or handler, or reviewing that code.
---

# Result terminals

Owns turning a Result or Option into a response at the one boundary that ends it.

Applies to ASP.NET Core, worker and RPC edges that use Reunion carriers. The carriers are `error-handling-carriers`, and the RPC reverse mapping is `proto`.

Map a Result to a response only at the controller, endpoint, worker or RPC-server boundary that ends it.

## HTTP

- Use `Reunion.AspNetCore` directly, importing exactly one adapter namespace per source file, since the terminal names are identical in both: `Reunion.AspNetCore.HttpResults` for `TypedResults` and `Results<T1, T2>`, or `Reunion.AspNetCore.Mvc` for `ActionResult<T>` and `ActionResult`.

| Terminal | For |
|---|---|
| `ToOkOrProblem` | value Results |
| `ToNoContentOrProblem` | unit Results |
| `ToCreatedOrProblem` | a Result whose normal success is Created |
| `ToCreatedAtActionOrProblem` | Created where MVC route generation owns the location |
| `ToActionResult` / `ToResults` | custom success mapping (MVC / typed HTTP results) |
| `ToOkOr` | an Option whose absence maps to a caller-supplied result |
| `ToOkOrNotFound` / `ToOkOrNoContent` | an Option where HTTP owns that absence policy |

- Use a terminal's projecting overload instead of a `Map` just before it, and pass controller result methods directly where no extra state is needed.

```csharp
return artist.ToOkOr(value => value.ToDetailsResponse(), NotFound);
```

- For a `TError : IError`, omit the problem mapper: Reunion maps `Invalid`, `NotFound`, `Conflict`, `Unauthenticated`, `Forbidden` and `PaymentRequired` to 400, 404, 409, 401, 403 and 402 with the stable code, and a validation error to field-indexed `ValidationProblemDetails`. Give a string-error Result an explicit safe problem mapper and status. Both programming models use `IProblemDetailsService`, keeping writers, content negotiation, request instance, trace identifiers and customization consistent. Carry an expected failure in the Result, not a thrown HTTP exception.

## Exceptions, cancellation and workers

- An infrastructure adapter may normalize a known provider unavailability or deadline fault into `DependencyUnavailableException` or `DependencyTimeoutException`, keeping the provider exception as inner. HTTP maps only those to safe 503 and 504; broad `HttpRequestException`, `RpcException`, `TimeoutException`, database exceptions and unknown faults stay safe 500s.
- At a worker or RPC-server terminal, match expected typed failures by the operation's policy and leave dependency exceptions on the exception path, so retry and dead-letter behaviour works. Cancellation and broad exceptions follow `error-handling`.

## Tests

In proportion to the operation, test a Result-based change for: every success, failure, `Some` and `None` branch; every error case's exact definition contract; validation accumulation and field preservation; branches that must look identical to a caller (unknown account and bad credential); exception and cancellation propagation; HTTP status, code, ProblemDetails customization and validation fields at the terminal; RPC reverse-map completeness, duplicate codes, mismatches and cancellation precedence; architecture rules keeping out other carriers; and exact package versions with no mixed carrier-package graph.

Build and test a service against its standalone package closure, not only its source graph. Cut over a published contract change publish-then-consume.

## Check

Check that each mapping is at the boundary, one adapter namespace is imported, no HTTP exception carries an expected failure, and cancellation propagates.
