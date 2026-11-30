---
name: debug-e2e
description: Use when a repository has both a service end-to-end tier and a browser end-to-end tier over one stack and both need sweeping in order.
---

# Sweep the service and browser end-to-end tiers

Run a repository's service and browser end-to-end tiers together, in dependency order. It applies only when the repository exposes both tiers over the same stack. The consuming repository owns the commands, topology, resources and readiness gates.

## Procedure

1. Read both repository-owned entrypoints, and confirm whether they can boot at the same time. Why: both tiers start the same stack, so running them together can break both.
2. Run the service tier first with `debug-e2e-api`. Why: it isolates backend and asynchronous behaviour without browser noise.
3. Drive every service-tier failure to green before starting the browser tier.
4. Run the browser tier with `debug-e2e-ui`, and diagnose only the failures that remain.
5. Report each tier's scenario counts and terminal result against the same source revision. Why: results from different revisions can't be compared.

Where a failure may predate your change, establish that first, and check the exact head remotely once the tiers pass.

```text
Service tier -> repair every failure -> browser tier -> report both results at one source revision.
```

Source: Tommy's decision, TJ Agents [`dotnet:debug-e2e`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/operation/debug/e2e/SKILL.md).
