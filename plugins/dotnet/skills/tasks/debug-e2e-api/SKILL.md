---
name: debug-e2e-api
description: Use when a service-level end-to-end scenario against the full deployed stack fails and you need to reproduce and repair it.
---

# Debug a service end-to-end suite

Reproduce and repair a failing service-level end-to-end scenario through its full-stack harness. It applies when the repository defines a service-level end-to-end tier over its full deployed stack. The repository owns its orchestrator, external test modes, resource names, filters and startup contract. When both the service and the browser tier must be swept, use `debug-e2e`.

Unless a rule names its own source, its source is Tommy's decision, recorded in TJ Agents [`dotnet:debug-e2e-api`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/operation/debug/e2e-api/SKILL.md). A rule that cites a reference also rests on that decision.

## Procedure

1. Read the repository's end-to-end entrypoint and list the available suites or scopes before running anything. The source gives no reason.
2. Run the narrowest requested service scenario, and watch startup through the harness's supported logs. The source gives no reason.
3. Tell apart a synchronous response mismatch, a polling timeout, and a completed flow with an incorrect value. The source gives no reason.
4. For a timeout, map the missing state to the resource that owed it, and read that resource's logs and dependencies. The source gives no reason.
5. Follow an RPC fault to the callee, and an asynchronous fault through the producer, the transport and the consumer. The source gives no reason.
6. Fix the cause. Never widen a wait or suppress a scenario without measured evidence and an owned policy change. The source gives no reason.
7. Re-run the scenario, then the owning service end-to-end scope. The source gives no reason.

Where the failure may predate your change, establish that before fixing it.

```text
Polling timeout -> map the missing state -> inspect its resource logs and dependencies -> re-run the scenario.
```
