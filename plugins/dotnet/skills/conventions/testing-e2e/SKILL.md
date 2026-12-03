---
name: testing-e2e
description: Use when writing or changing a browser end-to-end scenario with Reqnroll and Playwright, its setup steps or readiness gate.
---

# End-to-end scenarios

Owns browser end-to-end scenario authoring: fast-forward setup, headless runs and readiness gates.

Applies to browser suites that use Gherkin with Reqnroll and Playwright. Naming and the assertion library are `testing`. These rules hold for every UI suite in a solution; a suite adds only its own fast-forward mechanics and the shape of its seed state.

```gherkin
Feature: Clock

  Scenario Outline: Elapsed_PastStart_ReturnsDuration
    Given a clock already started at "<start>"
    When the clock advances to "<now>"
    Then the elapsed time reads "<expected>"

    Examples:
      | start    | now      | expected |
      | 09:00:00 | 09:30:00 | 00:30:00 |
      | 09:00:00 | 09:00:00 | 00:00:00 |
```

```csharp
using static Microsoft.Playwright.Assertions;

[Binding]
public sealed class ClockSteps
{
    private readonly IPage page;
    private readonly ClockFixture fixture;
    private Guid clockId;

    public ClockSteps(IPage page, ClockFixture fixture)
    {
        this.page = page;
        this.fixture = fixture;
    }

    #region Elapsed

    [Given(@"a clock already started at ""(.*)""")]
    public void GivenAClockAlreadyStartedAt(string start)
    {
        clockId = fixture.SeedState.Clocks[start].Id;
    }

    [When(@"the clock advances to ""(.*)""")]
    public async Task WhenTheClockAdvancesTo(string now)
    {
        await page.GotoAsync($"/clocks/{clockId}").ConfigureAwait(false);
        await page.FillAsync("#now", now).ConfigureAwait(false);
        await page.ClickAsync("#advance").ConfigureAwait(false);
    }

    [Then(@"the elapsed time reads ""(.*)""")]
    public async Task ThenTheElapsedTimeReads(string expected)
    {
        await Expect(page.Locator("#elapsed")).ToHaveTextAsync(expected).ConfigureAwait(false);
    }

    #endregion
}
```

The example shows the shape. The Scenario Outline title has the `Method_Scenario_ExpectedBehaviour` form, and its `Examples` table keeps `expected` as the last column, like a `[Theory]`'s last parameter. `ClockSteps` takes its `IPage` and fixture as constructor-assigned `private readonly` fields with `this.` (both parameters shadow their fields), uses unqualified members inside a step, and groups its `Given`, `When` and `Then` steps under one `#region` per behaviour. The `Given` fast-forwards by reading the seeded clock's id off the fixture, with no navigation or clicks. Only the `When` drives the browser, for the behaviour the title names. The `Then` asserts page state with Playwright's auto-retrying `Expect`.

## One behaviour, starting at the nearest verified state

A scenario starts at the nearest verified state and drives only its own behaviour and assertion. If a happy path already covers `create → book`, a scenario that acts on a booking fast-forwards to "booked". Before writing a setup `When` or `And`, ask whether it proves the behaviour in the scenario title or only gets to the starting line; if only the latter and another scenario covers it, make it a fast-forward `Given`.

## Fast-forward without UI replay

- A setup `Given` reads pre-seeded data off the suite's fixture and puts the id on scenario state, with no navigation or clicks. Where the starting state doesn't exist yet, add the seeded state and a `Given`. Where `seeding-scope` forbids seeding that lifecycle row (an invitation, say), create the prerequisite through its real production API or handler from a non-UI `Given`.
- A scenario that needs real external-provider state can't be pure-seed fast-forwarded (a seeder writes only what production writes directly, and a payment provider emits only on live webhooks). A scenario whose assertion needs a genuine provider object (a refund reversing a real charge) runs the real paying flow. Split it: the cheap state-transition assertion starts from seeded state, and the provider-dependent assertion stays on a flow that actually paid.

## Headless by default

Run Playwright headless, and headed only when a person is watching. Treat a suite that died at fixture startup as an environment problem, such as an unhealthy container, before debugging application code.

## Another service's state

Never inline a SQL string against another service's tables, in a fixture or in the shared harness (which is service-agnostic and would have to move the moment it named one service's table). Put the read in a small `XDb` class in that service's E2E helpers, and make the suite depend on it explicitly.

## Readiness gates

- A readiness gate asserts what the tests consume: the identities the suite transacts as and every field it depends on. A row count can be satisfied by records the tests never touch, and a payout owner with its payee account provisioned but not its payer side reads as ready and then fails the first charge.
- Whether the gate also belongs after a reset depends on whether the resetter clears those rows: if it excludes the provisioning tables, a post-reset gate polls a condition already true; if it truncates them, it re-drives the registration chain and the first test after each reset races that window. Check the resetter's exclusion list. The gate at boot is always required, or the suite fails its first test and passes the same call later, which looks like flakiness.

## Check

Check that no setup step replays UI another scenario covers, the `Then` uses `Expect`, and any readiness gate checks the identities and fields the suite uses.
