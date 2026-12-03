---
name: debug-e2e-api
description: Use when a service-level end-to-end scenario against the full deployed stack fails and you need to reproduce and repair it.
---

# Debug a service end-to-end suite

Applies when the repository defines a service-level end-to-end tier over its full deployed stack; the repository owns its orchestrator, test modes, resource names, filters and startup contract. To sweep both the service and browser tiers, use `debug-e2e`.

1. Read the repository's end-to-end entrypoint and list the available suites or scopes before running anything.
2. Run the narrowest requested service scenario, and watch startup through the harness's supported logs.
3. Tell apart a synchronous response mismatch, a polling timeout, and a completed flow with an incorrect value.
4. For a timeout, map the missing state to the resource that owed it, and read that resource's logs and dependencies.
5. Follow an RPC fault to the callee, and an asynchronous fault through the producer, the transport and the consumer.
6. Fix the cause. Widen a wait or suppress a scenario only with measured evidence and an owned policy change.
7. Re-run the scenario, then the owning service end-to-end scope.

Where the failure may predate your change, establish that before fixing it.

```text
Polling timeout -> map the missing state -> inspect its resource logs and dependencies -> re-run the scenario.
```

## Check

Check that the cause was fixed rather than a wait widened or a scenario suppressed, and that the scenario and then its owning service scope pass.
