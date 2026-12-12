---
name: debug
description: Use when checking a running Aspire application, inspecting resource health or logs, or investigating local startup and synchronization problems.
---

# Debug an Aspire application

Inspect a running Aspire application through its CLI or MCP tools, find the failing dependency, and show that the requested behaviour works.

## Interface

1. Use the Aspire CLI or the available Aspire MCP tools. Use the dashboard only for a requested visual demonstration or a capability they lack, and explain the gap before switching to browser or desktop control.
2. Read the installed CLI's help and the MCP tool schemas before choosing commands, and resolve the real executable for the OS (`aspire.cmd` on Windows). The CLI can inspect an AppHost launched with `dotnet run`, without MCP registered.
3. For MCP, use the CLI-hosted server (`aspire agent mcp`) through the host's native registration, scoped to the intended workspace, and check AppHost discovery after connecting. Take endpoints from current documentation; a dashboard URL is not an MCP endpoint. Keep diagnostics local, with no network listener or exposed dashboard; a workstation's application is reachable only from an agent with access to its runtime.

```text
aspire ps
aspire describe --apphost <owning-AppHost.csproj> --format Json --non-interactive --nologo
aspire logs --help
```

## Application

4. Find the owning checkout and AppHost from the task and repository instructions, list the running applications and select the exact AppHost. Inspect the one already running; start a stack only when none runs, through the project's documented launch path within the authorized task.

## Failing dependency

5. Start with resource state and dependencies. For a waiting web host, read the failed prerequisite's startup and console logs before exercising routes; diagnose a request handler only once its endpoint has started. Separate image or feed authentication, migrations and dependency readiness from defects in a running service; resolve a package denial with the project's selected credential workflow.
6. Read bounded console or structured logs for the affected resources, and follow a request across services by trace ID where telemetry exists; where it doesn't, say so and use the next supported evidence. Restart, stop or run other resource commands only when the task calls for that change.

## Proof

7. Report the selected AppHost, the affected resources, the relevant log or trace evidence, and the actual request status with useful response evidence. For asynchronous synchronization, match producer, consumer and resulting persisted state under the application's data-ownership and seeding rules. Healthy resources prove readiness, not a successful business request.
8. Inspect a database identity or persisted state through supported database or configuration inspection. Keep secret values out of reports and name each unverified link. For a test suite, follow the repository's test lifecycle without an extra diagnostic stack.

## Check

Check that the report names the AppHost, the affected resources and their evidence, the request's actual status, and each unverified link.
