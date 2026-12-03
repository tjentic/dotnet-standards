---
name: debug-e2e-ui
description: Use when a browser end-to-end scenario fails and you need to reproduce it through the full-stack harness and find its cause.
---

# Debug a browser end-to-end suite

Applies when the repository defines a browser end-to-end tier and supplies its full-stack entrypoint, scenario filters, resource logs and artifact locations. Scenario authoring is `testing-e2e`.

1. Find the repository's supported browser suites, and run the narrowest failing scenario headless.
2. Confirm the full stack reached its declared ready state before interpreting a browser timeout.
3. Diagnose in this order: HTTP 4xx and 5xx responses, callee-side RPC and resource logs, then the browser console and visible UI errors.
4. Inspect the failure screenshot or trace only after transport and server failures are ruled out.
5. Preserve the scenario's behaviour when you change shared fixtures, page objects or fast-forward setup.
6. Fix the cause. Keep timeouts as they are, builds unsuppressed, and failing scenarios out of any ignore list.
7. Re-run the scenario alone, then its owning browser suite.

Where the failure may predate your change, establish that before fixing it.

```text
Browser timeout -> confirm stack readiness -> inspect HTTP, RPC and resource logs -> inspect the trace.
```

## Check

Check that the stack was ready before a timeout was read, that the cause was fixed with timeouts and ignore lists unchanged, and that the scenario and then its owning browser suite pass.
