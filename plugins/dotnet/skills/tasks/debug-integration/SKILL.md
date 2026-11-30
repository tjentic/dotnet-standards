---
name: debug-integration
description: Use when an ASP.NET Core integration test fails and you need to reproduce it and find its cause.
---

# Debug an integration suite

Reproduce and repair a failing ASP.NET Core integration test down to its cause. It applies when the repository provides an integration tier with its own supported entrypoint, real test database and reset mechanism. Read the commands and fixture names from the consuming repository; this task supplies no product harness. Fixture and authoring rules are `testing-integration`.

## Procedure

1. Read the repository's test instructions and list the supported integration scopes. Never guess a project path. Why: a guessed path runs the wrong project or none.
2. Check only the prerequisites the harness declares, such as Docker for Testcontainers.
3. Reproduce the narrowest failing test or project, and keep its full assertion, the server output and the stack trace.
4. Read the failure in this order: the assertion or exception, the server output for the request, then the stack trace. Why: the assertion says what was wrong and the server output says why, before the stack trace points at where.
5. Decide which of these it is: environment startup, fixture or reset ordering, seed state, application behaviour, or the assertion itself.
6. Fix the cause. Don't skip the test, weaken the assertion, or replace a real dependency with an in-memory substitute. Why: each hides the fault the test exists to catch.
7. Re-run the exact failure, then its owning integration project. Broader CI stays the remote check.

Where the failure may predate your change, establish that before fixing it.

```text
Failing test -> read its assertion, server output and stack trace -> re-run the exact failure.
```

Source: Tommy's decision, TJ Agents [`dotnet:debug-integration`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/operation/debug/integration/SKILL.md).
