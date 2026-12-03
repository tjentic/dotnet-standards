---
name: debug-e2e-ui
description: Use when a browser end-to-end scenario fails and you need to reproduce it through the full-stack harness and find its cause.
---

# Debug a browser end-to-end suite

Applies when the repository defines a browser end-to-end tier with its full-stack entrypoint, scenario filters, resource logs and artifact locations. Scenario authoring is `testing-e2e`.

1. Find the supported browser suites and run the narrowest failing scenario headless.
2. Confirm the stack reached its declared ready state before reading a browser timeout.
3. Diagnose in order: HTTP 4xx and 5xx responses, callee-side RPC and resource logs, then the browser console and visible UI errors.
4. Inspect the screenshot or trace only once transport and server failures are ruled out.
5. Keep each scenario's behaviour when changing shared fixtures, page objects or fast-forward setup.
6. Fix the cause, with timeouts unchanged, builds unsuppressed and failing scenarios out of any ignore list.
7. Re-run the scenario alone, then its owning browser suite.

Establish first whether the failure predates your change.

## Check

Check that the stack was ready before a timeout was read, timeouts and ignore lists are unchanged, and the scenario and its suite pass.
