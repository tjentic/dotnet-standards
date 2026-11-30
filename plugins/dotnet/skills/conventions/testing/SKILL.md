---
name: testing
description: Use when naming a .NET test or choosing an assertion library at the unit, integration or end-to-end tier.
---

# .NET testing

Owns test naming and the assertion library for every test tier. The tiers' own authoring rules are `testing-unit`, `testing-integration` and `testing-e2e`.

## Agreed

### Every tier names its tests the same way

- Name a test `Method_Scenario_ExpectedBehaviour` at the unit, integration and end-to-end tiers alike. `Method` names the member (or, for a Gherkin scenario, the behaviour under test), `Scenario` the input state, and `ExpectedBehaviour` the observable outcome. Why: one shape lets a reader find and compare tests across tiers. Source: Tommy's decision, TJ Agents [`dotnet:testing`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/testing/SKILL.md).

```csharp
public void Add_TwoOperands_ReturnsTheirSum(int left, int right, int expected)
```

### Each tier owns one assertion library

| Tier | Library |
|---|---|
| Unit | xUnit `Assert.*` |
| Integration | Shouldly |
| E2E, page state | Playwright `Expect(locator)` (`Microsoft.Playwright.Assertions`) |
| E2E, a value read outside the page | Shouldly |

- Use the one library for the tier and don't mix two. Why: a tier that mixes libraries gets two failure-message formats and two idioms for one check, for no benefit. Enforce the choice in the build rather than in review. Source: Tommy's decision, as above.
- End-to-end is a split, not a mix. Playwright's `Expect` retries until the page matches, so a scenario that checks what the browser renders doesn't race the UI the way a one-shot `TextContentAsync` followed by `ShouldBe` would. Shouldly still owns a value the step reads from outside the page, such as an API response used to seed or verify state. Source: Playwright [auto-retrying assertions](https://playwright.dev/dotnet/docs/test-assertions); Tommy's decision, as above.

## Check

For a new test, check that its name has the three parts and that it uses its tier's assertion library only.
