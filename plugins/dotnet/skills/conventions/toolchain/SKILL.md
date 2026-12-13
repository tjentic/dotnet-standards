---
name: toolchain
description: Use when configuring the .NET build's analyzers or their severities, banning an API, deciding whether a rule belongs in an analyzer or in prose, or reviewing any of these.
---

# .NET toolchain

Owns how the build enforces what a tool can enforce: analyzers at error severity, and banned APIs.

- Enforce each machine-checkable rule at `error` severity in `.editorconfig` or an analyzer, and cut its prose to one line plus the diagnostic id. `code-style`, `fields`, `logging` and `multitenancy` rely on this.
- Build with `TreatWarningsAsErrors` and `EnforceCodeStyleInBuild` so analyzer diagnostics fail `dotnet build`.
- Ban an API in `BannedSymbols.txt` with Microsoft.CodeAnalysis.BannedApiAnalyzers at error severity, each entry's message naming the replacement.

## Check

Check whether an analyzer or `.editorconfig` entry can enforce each rule in the change, and that each banned API has an entry whose message names its replacement.
