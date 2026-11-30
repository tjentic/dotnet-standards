---
name: error-handling-terminals
description: Use when turning a Reunion Result or Option into an HTTP, worker or RPC response at a controller, endpoint or handler.
---

# Result terminals

Owns turning a Result or Option into a response at the one boundary that ends it. It applies to ASP.NET Core, worker and RPC edges that use Reunion carriers. The carriers are `error-handling-carriers`, and the RPC reverse mapping is `proto`.

## Agreed

### Where to map

- A Result is in-process vocabulary, and a terminal is the one place it becomes a response. Map only at the controller, endpoint, worker or RPC-server boundary, never halfway down the call stack. Why: lower layers then stay independent of any transport. Source: Tommy's decision, TJ Agents [`dotnet:errors-terminals`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/errors/terminals/SKILL.md).

### HTTP

- Use `Reunion.AspNetCore` directly, and import exactly one adapter namespace per source file: `Reunion.AspNetCore.HttpResults` for `TypedResults` and `Results<T1, T2>`, or `Reunion.AspNetCore.Mvc` for `ActionResult<T>` and `ActionResult`. Never import both. Why: the two programming models share terminal method names, so importing both is ambiguous. Source: Tommy's decision, as above.

| Terminal | For |
|---|---|
| `ToOkOrProblem` | value Results |
| `ToNoContentOrProblem` | unit Results |
| `ToCreatedOrProblem` | a Result whose normal success is Created |
| `ToCreatedAtActionOrProblem` | Created where MVC route generation owns the location |
| `ToActionResult` / `ToResults` | custom success mapping (MVC / typed HTTP results) |
| `ToOkOr` | an Option whose absence maps to a caller-supplied result |
| `ToOkOrNotFound` / `ToOkOrNoContent` | an Option where HTTP owns that absence policy |

- Use a terminal's projecting overload rather than a `Map` immediately before it: the terminal does the projection itself. Pass controller result methods directly where no extra state is needed. Source: Tommy's decision, as above.

```csharp
return user.ToOkOr(Unauthorized);
return artist.ToOkOr(value => value.ToDetailsResponse(), NotFound);
return artistResult.ToOkOrProblem(value => value.ToDetailsResponse());
```

- For a `TError : IError`, omit the problem mapper. Reunion maps `Invalid`, `NotFound`, `Conflict`, `Unauthenticated`, `Forbidden` and `PaymentRequired` to 400, 404, 409, 401, 403 and 402, includes the stable code, and keeps a validation error as field-indexed `ValidationProblemDetails`. A string-error Result always needs an explicit safe problem mapper with an explicit status. Both programming models use `IProblemDetailsService`, so registered writers, content negotiation, the request instance, trace identifiers and configured customization stay consistent. Never throw an HTTP exception to carry an expected Result failure. Why: one mapping keeps every endpoint's errors consistent, and an exception turns a branch into a fault. Source: Tommy's decision, as above.

### Exceptions, cancellation and workers

- An infrastructure adapter may normalize a known provider unavailability or deadline fault into `DependencyUnavailableException` or `DependencyTimeoutException`, keeping the provider exception as the inner exception. HTTP maps only those explicit types to safe 503 and 504 responses. Broad `HttpRequestException`, `RpcException`, `TimeoutException`, database exceptions and unknown faults stay safe 500s. Why: only a known condition is safe to describe to the caller. Source: Tommy's decision, as above.
- Cancellation is never turned into an error Result or an HTTP response; propagate the caller's token. At a worker or RPC-server terminal, match expected typed failures by the operation's policy and leave dependency exceptions on the exception path so retry and dead-letter behaviour still works. Don't catch broad exceptions and translate them into a generic domain error. Source: Tommy's decision, as above.

### What a Result-based change owes its tests

- In proportion to the operation, test: every success, failure, `Some` and `None` branch; the exact definition contract of every error case; validation accumulation and field preservation; branches that must look identical to a caller, such as an unknown account and a bad credential; exception and cancellation propagation; HTTP status, code, ProblemDetails customization and validation fields at the terminal; RPC reverse-map completeness, duplicate codes, mismatches and cancellation precedence; architecture rules that keep another carrier from returning; and exact package versions with no mixed carrier-package graph. Source: Tommy's decision, as above.
- Build and test a service against its standalone package closure, not only the source graph it sits in. A change to a published contract follows a publish-then-consume cut-over. Why: a source graph can hide a missing or mismatched package. Source: Tommy's decision, as above.

## Check

For each terminal, check that the mapping is at the boundary, that one adapter namespace is imported, that no HTTP exception carries an expected failure, and that cancellation propagates.
