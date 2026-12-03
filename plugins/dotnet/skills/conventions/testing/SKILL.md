---
name: testing
description: Use when naming a .NET test or choosing an assertion library at the unit, integration or end-to-end tier.
---

# .NET testing

Owns test naming and the assertion library for every test tier.

Tier authoring rules are `testing-unit`, `testing-integration` and `testing-e2e`.

## Names

Name a test `Method_Scenario_ExpectedBehaviour` at every tier. `Method` names the member (or, for a Gherkin scenario, the behaviour under test), `Scenario` the input state, `ExpectedBehaviour` the observable outcome.

```csharp
public void Add_TwoOperands_ReturnsTheirSum(int left, int right, int expected)
```

## Assertions

| Tier | Library |
|---|---|
| Unit | xUnit `Assert.*` |
| Integration | Shouldly |
| E2E, page state | Playwright `Expect(locator)` (`Microsoft.Playwright.Assertions`) |
| E2E, a value read outside the page | Shouldly |

Use only the tier's library, and enforce that in the build rather than in review. Playwright's `Expect` retries until the page matches, so end-to-end page checks use it rather than a one-shot `TextContentAsync` with `ShouldBe`; Shouldly owns a value read outside the page, such as an API response.

## Check

Check that a new test's name has the three parts and that it uses only its tier's assertion library.
