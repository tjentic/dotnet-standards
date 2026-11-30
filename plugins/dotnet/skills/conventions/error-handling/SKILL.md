---
name: error-handling
description: Use when deciding whether a C# failure is an exception or an expected outcome the caller branches on, or where an error may be translated.
---

# .NET error handling

Owns the split between expected failures and exceptions, and what may fail fast. The family beside it covers the carriers (`error-handling-carriers`), the typed error unions (`error-handling-results`) and turning a result into a response (`error-handling-terminals`); those three apply to projects that select Reunion and Dunet.

## Agreed

- An expected failure is part of normal control flow and gives the caller a legitimate branch: not found, invalid input, conflict, unauthenticated, forbidden, payment required, or another named domain outcome. Model it as a returned outcome. Infrastructure faults, violated invariants, programmer errors and cancellation stay exceptions. Why: a caller can act on an expected failure, and can only log or retry on a fault. Source: Tommy's decision, TJ Agents [`dotnet:errors-carriers`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/errors/carriers/SKILL.md).
- Never normalize cancellation into an error outcome or handle it as a response. Propagate the caller's token and keep cancellation semantics. Why: a cancelled operation didn't fail, and callers and hosts rely on the cancellation exception to stop work. Source: Tommy's decision, TJ Agents [`dotnet:errors-terminals`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/errors/terminals/SKILL.md).
- Don't catch broad exceptions and translate them into a domain error. Catch only the dependency exceptions that define the selected policy, so cancellation, programmer errors and unexpected faults still propagate. Why: a catch-all hides the fault and breaks retry and dead-letter behaviour. Source: Tommy's decision, as above and TJ Agents [`dotnet:errors-carriers`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/errors/carriers/SKILL.md).
- An outcome that carries an error carries error data, never the caught exception. Source: Tommy's decision, TJ Agents [`dotnet:errors-carriers`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/errors/carriers/SKILL.md).
- Never publish exception messages, provider detail, SQL, stack traces, secrets or unreviewed identifiers in an error message. Why: they leak internals to callers. Source: Tommy's decision, TJ Agents [`dotnet:errors-results`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/errors/results/SKILL.md).

## Check

For each failure path, check whether the caller has a legitimate branch, and that no catch converts a fault or cancellation into a domain outcome.
