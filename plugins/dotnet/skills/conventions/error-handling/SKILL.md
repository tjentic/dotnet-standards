---
name: error-handling
description: "Use when writing, reviewing or deciding how C# fails: throwing or catching an exception, returning an expected failure the caller branches on, or writing an error message."
---

# .NET error handling

Owns the split between expected failures and exceptions, what may fail fast, and what an error may say.

Carriers are `error-handling-carriers`, typed error unions `error-handling-results` and turning a result into a response `error-handling-terminals`; those three apply to projects that select Reunion and Dunet.

- Return an expected failure, one that gives the caller a legitimate branch (not found, invalid input, conflict, unauthenticated, forbidden, payment required or another named domain outcome), as an outcome carrying its error data. Throw infrastructure faults, violated invariants and programmer errors, and let cancellation propagate as cancellation with the caller's token.
- Catch only the dependency exceptions that define the selected policy.
- Keep error messages free of exception messages, provider detail, SQL, stack traces, secrets and unreviewed identifiers.

## Check

Check that each failure path has a legitimate caller branch, no catch converts a fault or cancellation into a domain outcome, and no message carries exception or provider detail.
