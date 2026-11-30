---
name: debug-e2e-api
description: Use when a service-level end-to-end scenario against the full deployed stack fails and you need to reproduce and repair it.
---

# Debug a service end-to-end suite

Reproduce and repair a failing service-level end-to-end scenario through its full-stack harness. It applies when the repository defines a service-level end-to-end tier over its full deployed stack. The repository owns its orchestrator, external test modes, resource names, filters and startup contract. When both the service and the browser tier must be swept, use `debug-e2e`.

## Procedure

1. Read the repository's end-to-end entrypoint and list the available suites or scopes before running anything.
2. Run the narrowest requested service scenario, and watch startup through the harness's supported logs.
3. Tell apart a synchronous response mismatch, a polling timeout, and a completed flow with an incorrect value.
4. For a timeout, map the missing state to the resource that owed it, and read that resource's logs and dependencies.
5. Follow an RPC fault to the callee, and an asynchronous fault through the producer, the transport and the consumer.
6. Fix the cause. Never widen a wait or suppress a scenario without measured evidence and an owned policy change. Why: a longer wait or a suppression hides the fault and leaves the cause in place.
7. Re-run the scenario, then the owning service end-to-end scope.

Where the failure may predate your change, establish that before fixing it.

```text
Polling timeout -> map the missing state -> inspect its resource logs and dependencies -> re-run the scenario.
```

Source: Tommy's decision, TJ Agents [`dotnet:debug-e2e-api`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/operation/debug/e2e-api/SKILL.md).
