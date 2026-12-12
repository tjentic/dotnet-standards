---
name: debug-e2e
description: Use when running or sweeping both end-to-end tiers in order, in a repository with a service and a browser end-to-end tier over one stack.
---

# Sweep the service and browser end-to-end tiers

Applies when both tiers run over one stack; the repository owns the commands, topology, resources and readiness gates.

1. Read both entrypoints and confirm they boot one at a time.
2. Run the service tier first with `debug-e2e-api`.
3. Drive every service-tier failure to green.
4. Then run the browser tier with `debug-e2e-ui` and diagnose the remaining failures.
5. Report each tier's scenario counts and result at one source revision.

Establish first whether a failure predates your change; once both pass, check the exact head remotely.

## Check

Check that the service tier passed before the browser tier ran, and both results are reported at one revision.
