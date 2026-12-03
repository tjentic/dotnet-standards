---
name: debug
description: Use when asked to check a running Aspire application, inspect resource health or logs, or investigate local startup and synchronization.
---

# Debug an Aspire application

Inspect a running Aspire application through its CLI or available MCP tools, find the failing dependency, and show that the requested behaviour works.

## Choose the interface

1. Use the Aspire CLI or the available Aspire MCP tools. Use the dashboard only for a requested visual demonstration or a capability those interfaces lack, and explain the gap before switching to browser or desktop control.
2. Check the installed CLI's help and the MCP tool schemas before choosing commands, and resolve the real executable on the current OS (`aspire.cmd` where that is the Windows entry point). CLI inspection can connect to an AppHost launched with `dotnet run`; registering MCP isn't a prerequisite.
3. For an MCP integration, use the CLI-hosted server (`aspire agent mcp`) and the host's native registration path, scoped to the intended workspace, and check AppHost discovery after connecting. Read the current documentation rather than assuming a dashboard URL is an MCP endpoint. Open no network listener and expose no dashboard for local diagnostics. These interfaces still need access to the runtime environment, so a workstation's application isn't reachable from an unrelated remote agent.

```text
aspire ps
aspire describe --apphost <owning-AppHost.csproj> --format Json --non-interactive --nologo
aspire logs --help
# Select the affected resource and a bounded log tail using the installed command's options.
```

## Select the existing application

4. Find the owning checkout and AppHost from the task and the repository's instructions, list the running applications, and select the exact AppHost. Inspect the one already running; start another stack only if none is running, through the project's documented launch path within the authorized task.

## Follow the failing dependency

5. Start with resource state and dependencies. For a waiting web host, read the failed prerequisite's startup and console logs before exercising its routes. Tell image or feed authentication, migrations and dependency readiness apart from defects in a running service, and use the project's selected credential workflow for a package denial.

```text
Observation: web is Waiting; auth-migrations is FailedToStart.
Next evidence: auth-migrations startup/container logs and dependency state.
If the image pull is denied: resolve package access, then recheck startup.
Diagnose the web request handler only once its endpoint has started.
```

6. Read bounded console or structured logs for the affected resources, and follow a request across services by trace ID where telemetry exists; where it is absent, say so and move to the next supported evidence. Restart, stop and other resource commands are for a task that calls for that change, and inspection proceeds without them.

## Prove the requested behaviour

7. Report the selected AppHost, the affected resources, and the relevant log or trace evidence, with the actual request status and useful response evidence. For asynchronous synchronization, match the producer, the consumer and the resulting persisted state, applying the application's data-ownership and seeding rules. Healthy resources prove readiness, not that a business request succeeded.
8. Use supported database or configuration inspection when the question needs a database identity or persisted state. Keep secret values out of reports, and name each unverified link in the chain. For a test suite, follow the repository's test lifecycle and start no extra diagnostic stack.

## Check

Check that the report names the selected AppHost, the affected resources and their log or trace evidence, that the requested behaviour was shown with its actual request status, and that each unverified link is named.
