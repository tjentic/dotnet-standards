---
name: debug-e2e
description: Use when a repository has both a service end-to-end tier and a browser end-to-end tier over one stack and both need sweeping in order.
---

# Sweep the service and browser end-to-end tiers

Applies when the repository exposes both tiers over the same stack; it owns the commands, topology, resources and readiness gates.

1. Read both entrypoints and confirm they boot one at a time.
2. Run the service tier first with `debug-e2e-api`, to isolate backend and asynchronous behaviour without browser noise.
3. Drive every service-tier failure to green before starting the browser tier.
4. Run the browser tier with `debug-e2e-ui`, and diagnose only the failures that remain.
5. Report each tier's scenario counts and terminal result against the same source revision.

Where a failure may predate your change, establish that first, and check the exact head remotely once the tiers pass.

```text
Service tier -> repair every failure -> browser tier -> report both results at one source revision.
```

## Check

Check that the service tier passed before the browser tier ran, and that both tiers' counts and results are reported against one source revision.
