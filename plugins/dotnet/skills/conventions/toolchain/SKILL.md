---
name: toolchain
description: Use when configuring the .NET build's analyzers, deciding whether a rule belongs in an analyzer or in prose, or banning an API.
---

# .NET toolchain

Owns how the build enforces what a tool can enforce: analyzers at error severity, and banned APIs. The SDK pin, the verification gate and CI are not here, because TJ Agents recorded no rules for them.

Unless a rule names its own source, its source is Tommy's decision, recorded in TJ Agents [`dotnet:libraries-selected`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/libraries/selected/SKILL.md) and, for the build settings, the [`dotnet:scaffold`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/utility/scaffold/SKILL.md) description of a generated project.

## Agreed

- Enforce a rule a machine can enforce at `error` severity, so a violation can't be merged and argued about later. A rule an analyzer can express belongs in the repository's `.editorconfig` or an analyzer, not in prose. The conventions `code-style`, `fields`, `logging` and `multitenancy` rely on this.
- When a standard is expressible as an analyzer rule, move it there and cut the prose to one line plus the diagnostic id. The source gives no reason.
- Enforce analyzer diagnostics in the build: `dotnet build` with `TreatWarningsAsErrors` and `EnforceCodeStyleInBuild`. The source gives no reason.
- Ban an API in `BannedSymbols.txt` with Microsoft.CodeAnalysis.BannedApiAnalyzers, at error severity, and make each entry's message name what to use instead. Why: the message is read at exactly the moment someone reaches for the wrong API, which is the one place documentation always arrives on time.

## Check

For a rule in the change, check whether an analyzer or `.editorconfig` entry can enforce it, and that any banned API has an entry in `BannedSymbols.txt` with a message that names its replacement.
