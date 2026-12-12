---
name: debug-integration
description: Use when an ASP.NET Core integration test fails and you need to reproduce it and find its cause.
---

# Debug an integration suite

Applies when the repository provides an integration tier with its own entrypoint, real test database and reset mechanism; take commands and fixture names from the repository. Fixture and authoring rules are `testing-integration`.

1. Read the test instructions and list the supported integration scopes and project paths.
2. Check only the prerequisites the test harness declares, such as Docker for Testcontainers.
3. Reproduce the narrowest failing test or project, keeping the full assertion, server output and stack trace.
4. Read them in that order.
5. Classify the cause: environment startup, fixture or reset ordering, seed state, application behaviour, or the assertion.
6. Fix the cause, keeping the test, its assertion strength and its real dependency.
7. Re-run the exact failure, then its owning integration project; leave broader runs to CI.

Establish first whether the failure predates your change.

## Check

Check that the test, its assertion and real dependency are kept, and the failure and its project pass.
