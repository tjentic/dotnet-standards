---
name: debug
description: Use when asked to check a running Aspire application, inspect resource health or logs, or investigate local startup and synchronization.
---

# Debug an Aspire application

Inspect a running Aspire application through its CLI or available MCP tools, find the failing dependency, and show that the requested behaviour works.

## Procedure

### Choose the interface

1. Use the Aspire CLI or the available Aspire MCP tools as the normal route. Use the dashboard only for a requested visual demonstration or a capability those interfaces lack, and explain the gap before switching to browser or desktop control. Why: the CLI and MCP give text a script or agent can read, and the dashboard needs a person at a screen. Source: Aspire [`aspire describe`](https://aspire.dev/reference/cli/commands/aspire-describe/), [`aspire logs`](https://aspire.dev/reference/cli/commands/aspire-logs/); Tommy's decision, TJ Agents [`aspire:debug`](https://github.com/tj-agents/aspire/blob/17fbb2ed7d6324bf0a57c3e08c824bc44cd8e045/.agents/aspire/utility/debug/SKILL.md).
2. Check the installed CLI's help and the MCP tool schemas before choosing commands, because capabilities vary by version. Resolve the real executable on the current OS, including `aspire.cmd` where that is the Windows entry point. CLI inspection can connect to an AppHost launched with `dotnet run`, and registering MCP isn't a prerequisite. Source: Tommy's decision, as above.
3. If you need an MCP integration, use the supported CLI-hosted server (`aspire agent mcp`) and the host's native registration path. Read the current documentation rather than assuming a dashboard URL is an MCP endpoint, keep the integration scoped to the intended workspace, and check AppHost discovery after connecting. Don't open a network listener or expose the dashboard to get local diagnostics. These interfaces still need access to the runtime environment, so avoiding desktop control doesn't make a workstation's application reachable from an unrelated remote agent. Source: Aspire [MCP server](https://aspire.dev/get-started/aspire-mcp-server/); Tommy's decision, as above.

```text
aspire ps
aspire describe --apphost <owning-AppHost.csproj> --format Json --non-interactive --nologo
aspire logs --help
# Select the affected resource and a bounded log tail using the installed command's options.
```

### Select the existing application

4. Find the owning checkout and AppHost from the task and the repository's instructions, list the running applications, and select the exact AppHost. Don't start a second stack to inspect one already running. If none is running, use the project's documented launch path within the authorized task. Why: a second stack changes what you are inspecting. Source: Tommy's decision, as above.

### Follow the failing dependency

5. Start with resource state and dependencies. For a waiting web host, read the failed prerequisite's startup and console logs before exercising its routes. Tell image or feed authentication, migrations and dependency readiness apart from defects in a running service. Use the project's selected credential workflow for a package denial; it isn't evidence of broken event handling. Why: a request handler can't be diagnosed from an endpoint that hasn't started. Source: Tommy's decision, as above.

```text
Observation: web is Waiting; auth-migrations is FailedToStart.
Next evidence: auth-migrations startup/container logs and dependency state.
If the image pull is denied: resolve package access, then recheck startup.
Do not diagnose the web request handler from an endpoint that has not started.
```

6. Read bounded console or structured logs for the affected resources, and follow a request across services by its trace ID where telemetry exists. If telemetry is absent, say so and go to the next supported source of evidence. Restart, stop and other resource commands change the application, so use them only when the task calls for that change, never as a prerequisite for inspection. Source: Tommy's decision, as above.

### Prove the requested behaviour

7. Report the selected AppHost, the affected resources, and the relevant log or trace evidence. Healthy resources prove readiness, not that a business request succeeded, so capture the actual request status and useful response evidence. For asynchronous synchronization, match the producer, the consumer and the resulting persisted state, applying the application's own data-ownership and seeding rules. Source: Tommy's decision, as above.
8. Use supported database or configuration inspection when the question needs a database identity or persisted state, because resource names and health prove neither. Keep secret values out of reports. Name each unverified link in the chain instead of treating missing evidence as success. For a test suite, follow the repository's test lifecycle and don't start an extra diagnostic stack. Source: Tommy's decision, as above.
