---
name: debug-e2e-ui
description: Use when a browser end-to-end scenario fails and you need to reproduce it through the full-stack harness and find its cause.
---

# Debug a browser end-to-end suite

Reproduce and repair a failing browser end-to-end scenario through its full-stack harness. It applies when the repository defines a browser end-to-end tier and supplies its own full-stack entrypoint, scenario filters, resource logs and artifact locations. Scenario authoring is `testing-e2e`.

Unless a rule names its own source, its source is Tommy's decision, recorded in TJ Agents [`dotnet:debug-e2e-ui`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/operation/debug/e2e-ui/SKILL.md). A rule that cites a reference also rests on that decision.

## Procedure

1. Find the repository's supported browser suites, and run the narrowest failing scenario headless. The source gives no reason.
2. Confirm the full stack reached its declared ready state before you interpret a browser timeout. The source gives no reason.
3. Diagnose in this order: HTTP 4xx and 5xx responses, then callee-side RPC and resource logs, then the browser console and visible UI errors. The source gives no reason.
4. Inspect the failure screenshot or trace only after transport and server failures are ruled out. The source gives no reason.
5. Preserve the scenario's behaviour when you change shared fixtures, page objects or fast-forward setup. The source gives no reason.
6. Fix the cause. Don't widen timeouts, suppress builds, or move a failing scenario into an ignore list. The source gives no reason.
7. Re-run the scenario alone, then its owning browser suite. The source gives no reason.

Where the failure may predate your change, establish that before fixing it.

```text
Browser timeout -> confirm stack readiness -> inspect HTTP, RPC and resource logs -> inspect the trace.
```
