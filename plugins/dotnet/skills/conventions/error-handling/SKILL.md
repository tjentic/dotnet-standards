---
name: error-handling
description: Use when deciding whether a C# failure is an exception or an expected outcome the caller branches on, what an error may say, or where a catch may translate an exception.
---

# .NET error handling

Owns the split between expected failures and exceptions, what may fail fast, and what an error may say.

Carriers are `error-handling-carriers`, typed error unions `error-handling-results` and turning a result into a response `error-handling-terminals`; those three apply to projects that select Reunion and Dunet.

- An expected failure gives the caller a legitimate branch: not found, invalid input, conflict, unauthenticated, forbidden, payment required, or another named domain outcome. Return it as an outcome. Infrastructure faults, violated invariants, programmer errors and cancellation stay exceptions.
- Propagate the caller's token and let cancellation propagate as cancellation.
- Catch only the dependency exceptions that define the selected policy, so cancellation, programmer errors and unexpected faults still propagate.
- An outcome carries error data.
- An error message carries no exception message, provider detail, SQL, stack trace, secret or unreviewed identifier.

## Check

Check that each failure path has a legitimate caller branch, no catch converts a fault or cancellation into a domain outcome, and no message carries exception or provider detail.
