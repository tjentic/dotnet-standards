---
name: testing
description: Use when writing, naming or reviewing any .NET test, or choosing an assertion library, at the unit, integration or end-to-end tier.
---

# .NET testing

Owns test naming and the assertion library for every test tier.

Tier authoring rules are `testing-unit`, `testing-integration` and `testing-e2e`.

## Names

Name every test `Method_Scenario_ExpectedBehaviour`: the member (or, for a Gherkin scenario, the behaviour) under test, the input state, the observable outcome. For example, `Add_TwoOperands_ReturnsTheirSum`.

## Assertions

| Tier | Library |
|---|---|
| Unit | xUnit `Assert.*` |
| Integration | Shouldly |
| E2E, page state | Playwright `Expect(locator)` (`Microsoft.Playwright.Assertions`), which retries until the page matches |
| E2E, a value read outside the page, such as an API response | Shouldly |

Use only the tier's library, enforced in the build.

## Check

Check that each test name has the three parts and uses only its tier's assertion library.
