---
name: debug-integration
description: Use when an ASP.NET Core integration test fails and you need to reproduce it and find its cause.
---

# Debug an integration suite

Applies when the repository provides an integration tier with its own entrypoint, real test database and reset mechanism; read the commands and fixture names from the repository. Fixture and authoring rules are `testing-integration`.

1. Read the repository's test instructions and list the supported integration scopes; take the project path from them.
2. Check only the prerequisites the harness declares, such as Docker for Testcontainers.
3. Reproduce the narrowest failing test or project, and keep its full assertion, the server output and the stack trace.
4. Read the failure in this order: the assertion or exception, the server output for the request, then the stack trace.
5. Decide which it is: environment startup, fixture or reset ordering, seed state, application behaviour, or the assertion itself.
6. Fix the cause. Keep the test, its assertion strength and its real dependency.
7. Re-run the exact failure, then its owning integration project. Broader CI stays the remote check.

Where the failure may predate your change, establish that before fixing it.

```text
Failing test -> read its assertion, server output and stack trace -> re-run the exact failure.
```

## Check

Check that the cause was fixed with the test, its assertion and its real dependency kept, and that the exact failure and then its owning integration project pass.
