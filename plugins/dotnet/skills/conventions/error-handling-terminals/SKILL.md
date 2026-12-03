---
name: error-handling-terminals
description: Use when turning a Reunion Result or Option into an HTTP, worker or RPC response at a controller, endpoint or handler.
---

# Result terminals

Owns turning a Result or Option into a response at the one boundary that ends it.

Applies to ASP.NET Core, worker and RPC edges that use Reunion carriers. The carriers are `error-handling-carriers`, and the RPC reverse mapping is `proto`.

## Where to map

A Result is in-process vocabulary; map it to a response only at the controller, endpoint, worker or RPC-server boundary that ends it.

## HTTP

- Use `Reunion.AspNetCore` directly, importing exactly one adapter namespace per source file: `Reunion.AspNetCore.HttpResults` for `TypedResults` and `Results<T1, T2>`, or `Reunion.AspNetCore.Mvc` for `ActionResult<T>` and `ActionResult`. The terminal method names are identical and intentionally ambiguous between the two.

| Terminal | For |
|---|---|
| `ToOkOrProblem` | value Results |
| `ToNoContentOrProblem` | unit Results |
| `ToCreatedOrProblem` | a Result whose normal success is Created |
| `ToCreatedAtActionOrProblem` | Created where MVC route generation owns the location |
| `ToActionResult` / `ToResults` | custom success mapping (MVC / typed HTTP results) |
| `ToOkOr` | an Option whose absence maps to a caller-supplied result |
| `ToOkOrNotFound` / `ToOkOrNoContent` | an Option where HTTP owns that absence policy |

- Use a terminal's projecting overload instead of a `Map` immediately before it. Pass controller result methods directly where no extra state is needed.

```csharp
return user.ToOkOr(Unauthorized);
return artist.ToOkOr(value => value.ToDetailsResponse(), NotFound);
return artistResult.ToOkOrProblem(value => value.ToDetailsResponse());
```

- For a `TError : IError`, omit the problem mapper. Reunion maps `Invalid`, `NotFound`, `Conflict`, `Unauthenticated`, `Forbidden` and `PaymentRequired` to 400, 404, 409, 401, 403 and 402, includes the stable code, and keeps a validation error as field-indexed `ValidationProblemDetails`. A string-error Result takes an explicit safe problem mapper with an explicit status. Both programming models use `IProblemDetailsService`, keeping writers, content negotiation, request instance, trace identifiers and customization consistent. An expected Result failure is carried by the Result, not a thrown HTTP exception.

## Exceptions, cancellation and workers

- An infrastructure adapter may normalize a known provider unavailability or deadline fault into `DependencyUnavailableException` or `DependencyTimeoutException`, keeping the provider exception as the inner exception. HTTP maps only those types to safe 503 and 504 responses; broad `HttpRequestException`, `RpcException`, `TimeoutException`, database exceptions and unknown faults stay safe 500s.
- At a worker or RPC-server terminal, match expected typed failures by the operation's policy and leave dependency exceptions on the exception path, so retry and dead-letter behaviour works. Cancellation and broad exceptions follow `error-handling`.

## Tests

In proportion to the operation, a Result-based change tests: every success, failure, `Some` and `None` branch; the exact definition contract of every error case; validation accumulation and field preservation; branches that must look identical to a caller (an unknown account and a bad credential); exception and cancellation propagation; HTTP status, code, ProblemDetails customization and validation fields at the terminal; RPC reverse-map completeness, duplicate codes, mismatches and cancellation precedence; architecture rules that keep another carrier from returning; and exact package versions with no mixed carrier-package graph.

Build and test a service against its standalone package closure, not only the source graph it sits in. A change to a published contract follows a publish-then-consume cut-over.

## Check

Check that each mapping is at the boundary, one adapter namespace is imported, no HTTP exception carries an expected failure, and cancellation propagates.
