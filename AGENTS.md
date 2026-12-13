# Working on .NET standards

Read [README.md](README.md). Write each convention in full in the skill that
applies it, `plugins/<plugin>/skills/conventions/<name>/SKILL.md`, with its checks
after the rule. A procedure that needs judgement goes in `skills/tasks/<name>/`
beside it. The `dotnet` plugin and each framework plugin live under `plugins/`, and
both of a plugin's manifests list its skill folders. Use the shared
`dev:adopting-conventions` task for changes to a shared rule.

Write each rule as [template:writing](https://github.com/tommystandards/plugin-template/blob/main/plugins/template/skills/conventions/writing/SKILL.md) says.

## Merging

Until TJentic merges pull requests itself, agents merge their own once the required checks pass: merge the exact head that passed (`gh pr merge <number> --merge --match-head-commit <sha>`), and delete the branch only after the pull request shows `MERGED`. The grant itself is `merge = "agents"` in `.tjentic/config.toml`. Remove this section once TJentic reads that file. Source: Tommy, 2026-11-30.
