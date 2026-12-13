---
name: project-layout
description: Use when creating or renaming a .NET project, laying out a .NET repository or service, deciding which layout convention applies, or reviewing any of these.
---

# .NET project layout

Owns which layout convention applies to a repository, and the project names every layout shares.

Apply the layout of the selected architecture: `project-layout-single-service` for a single-service repository, `project-layout-modules` for a modular service or a layered shared library.

Call a module's endpoint layer `<Module>.Api` and the process host that serves the whole web API `<Name>.Web`.

## Check

Check that the selected architecture's convention was applied ([single service](../project-layout-single-service/SKILL.md) or [modules](../project-layout-modules/SKILL.md)), and that no endpoint layer is called `Web` or process host `Api`.
