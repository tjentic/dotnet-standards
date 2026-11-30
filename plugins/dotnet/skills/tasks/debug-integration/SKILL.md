---
name: debug-integration
description: Use when an ASP.NET Core integration test fails and you need to reproduce it and find its cause.
---

# Debug an integration suite

Reproduce and repair a failing ASP.NET Core integration test down to its cause. It applies when the repository provides an integration tier with its own supported entrypoint, real test database and reset mechanism. Read the commands and fixture names from the consuming repository; this task supplies no product harness. Fixture and authoring rules are `testing-integration`.

Unless a rule names its own source, its source is Tommy's decision, recorded in TJ Agents [`dotnet:debug-integration`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/operation/debug/integration/SKILL.md). A rule that cites a reference also rests on that decision.

## Procedure

1. Read the repository's test instructions and list the supported integration scopes. Never guess a project path. The source gives no reason.
2. Check only the prerequisites the harness declares, such as Docker for Testcontainers. The source gives no reason.
3. Reproduce the narrowest failing test or project, and keep its full assertion, the server output and the stack trace. The source gives no reason.
4. Read the failure in this order: the assertion or exception, the server output for the request, then the stack trace. The source gives no reason.
5. Decide which of these it is: environment startup, fixture or reset ordering, seed state, application behaviour, or the assertion itself. The source gives no reason.
6. Fix the cause. Don't skip the test, weaken the assertion, or replace a real dependency with an in-memory substitute. The source gives no reason.
7. Re-run the exact failure, then its owning integration project. Broader CI stays the remote check. The source gives no reason.

Where the failure may predate your change, establish that before fixing it.

```text
Failing test -> read its assertion, server output and stack trace -> re-run the exact failure.
```
