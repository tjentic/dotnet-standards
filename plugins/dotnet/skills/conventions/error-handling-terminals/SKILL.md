---
name: error-handling-terminals
description: Use when turning a Reunion Result or Option into an HTTP, worker or RPC response at a controller, endpoint or handler.
---

# Result terminals

Owns turning a Result or Option into a response at the one boundary that ends it. It applies to ASP.NET Core, worker and RPC edges that use Reunion carriers. The carriers are `error-handling-carriers`, and the RPC reverse mapping is `proto`.

Unless a rule names its own source, its source is Tommy's decision, recorded in TJ Agents [`dotnet:errors-terminals`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/errors/terminals/SKILL.md). A rule that cites a reference also rests on that decision.

## Agreed

### Where to map

- A Result is in-process vocabulary, and a terminal is the one place it becomes a response. Map only at the controller, endpoint, worker or RPC-server boundary, never halfway down the call stack. The source gives no reason.

### HTTP

- Use `Reunion.AspNetCore` directly, and import exactly one adapter namespace per source file: `Reunion.AspNetCore.HttpResults` for `TypedResults` and `Results<T1, T2>`, or `Reunion.AspNetCore.Mvc` for `ActionResult<T>` and `ActionResult`. Never import both. Why: the identical terminal method names are intentionally ambiguous between the two programming models.

| Terminal | For |
|---|---|
| `ToOkOrProblem` | value Results |
| `ToNoContentOrProblem` | unit Results |
| `ToCreatedOrProblem` | a Result whose normal success is Created |
| `ToCreatedAtActionOrProblem` | Created where MVC route generation owns the location |
| `ToActionResult` / `ToResults` | custom success mapping (MVC / typed HTTP results) |
| `ToOkOr` | an Option whose absence maps to a caller-supplied result |
| `ToOkOrNotFound` / `ToOkOrNoContent` | an Option where HTTP owns that absence policy |

- Use a terminal's projecting overload rather than a `Map` immediately before it: the terminal does the projection itself. Pass controller result methods directly where no extra state is needed. The source gives no reason.

```csharp
return user.ToOkOr(Unauthorized);
return artist.ToOkOr(value => value.ToDetailsResponse(), NotFound);
return artistResult.ToOkOrProblem(value => value.ToDetailsResponse());
```

- For a `TError : IError`, omit the problem mapper. Reunion maps `Invalid`, `NotFound`, `Conflict`, `Unauthenticated`, `Forbidden` and `PaymentRequired` to 400, 404, 409, 401, 403 and 402, includes the stable code, and keeps a validation error as field-indexed `ValidationProblemDetails`. A string-error Result always needs an explicit safe problem mapper with an explicit status. Both programming models use `IProblemDetailsService`, so registered writers, content negotiation, the request instance, trace identifiers and configured customization stay consistent. Never throw an HTTP exception to carry an expected Result failure. The source gives no reason.

### Exceptions, cancellation and workers

- An infrastructure adapter may normalize a known provider unavailability or deadline fault into `DependencyUnavailableException` or `DependencyTimeoutException`, keeping the provider exception as the inner exception. HTTP maps only those explicit types to safe 503 and 504 responses. Broad `HttpRequestException`, `RpcException`, `TimeoutException`, database exceptions and unknown faults stay safe 500s. The source gives no reason.
- At a worker or RPC-server terminal, match expected typed failures by the operation's policy and leave dependency exceptions on the exception path, so retry and dead-letter behaviour still works. Cancellation and broad exceptions follow `error-handling`. The source gives no reason.

### What a Result-based change owes its tests

- In proportion to the operation, test: every success, failure, `Some` and `None` branch; the exact definition contract of every error case; validation accumulation and field preservation; branches that must look identical to a caller, such as an unknown account and a bad credential; exception and cancellation propagation; HTTP status, code, ProblemDetails customization and validation fields at the terminal; RPC reverse-map completeness, duplicate codes, mismatches and cancellation precedence; architecture rules that keep another carrier from returning; and exact package versions with no mixed carrier-package graph. The source gives no reason.
- Build and test a service against its standalone package closure, not only the source graph it sits in. A change to a published contract follows a publish-then-consume cut-over. The source gives no reason.

## Check

For each terminal, check that the mapping is at the boundary, that one adapter namespace is imported, that no HTTP exception carries an expected failure, and that cancellation propagates.
