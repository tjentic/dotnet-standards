---
name: debug-e2e-api
description: Use when a service-level end-to-end scenario against the full deployed stack fails and you need to reproduce and repair it.
---

# Debug a service end-to-end suite

Applies when the repository defines a service-level end-to-end tier over its full deployed stack and owns its orchestrator, test modes, resource names, filters and startup contract. To sweep both tiers, use `debug-e2e`.

1. Read the end-to-end entrypoint and list its suites or scopes before running anything.
2. Run the narrowest requested scenario, watching startup through the E2E harness's supported logs.
3. Classify the failure: a synchronous response mismatch, a polling timeout, or a completed flow with a wrong value.
4. For a timeout, map the missing state to the resource that owed it, then read its logs and dependencies.
5. Follow an RPC fault to the callee, and an asynchronous fault through producer, transport and consumer.
6. Fix the cause. Widen a wait or suppress a scenario only with measured evidence and an owned policy change.
7. Re-run the scenario, then its owning service scope.

Establish first whether the failure predates your change.

## Check

Check that the cause was fixed, not a wait widened or scenario suppressed, and the scenario and its scope pass.
