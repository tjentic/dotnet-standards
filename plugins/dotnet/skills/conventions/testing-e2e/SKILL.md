---
name: testing-e2e
description: Use when writing or changing a browser end-to-end scenario with Reqnroll and Playwright, its setup steps, baseline, or readiness gate.
---

# End-to-end scenarios

Owns browser end-to-end scenario authoring: fast-forward setup, baseline discipline and readiness gates. It applies to browser suites that use Gherkin with Reqnroll and Playwright. Naming and the assertion library are `testing`. These rules are the same for every UI suite in a solution, so a suite adds only its own fast-forward mechanics, the shape of its seed state.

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

The example shows the shape. The Scenario Outline title has the `Method_Scenario_ExpectedBehaviour` form, and its `Examples` table keeps `expected` as the last column, like a `[Theory]`'s last parameter. `ClockSteps` takes its `IPage` and fixture as constructor-assigned `private readonly` fields with `this.` (both parameters shadow their fields), uses no `this.` inside a step, and groups its `Given`, `When` and `Then` steps under one `#region` per behaviour. The `Given` fast-forwards by reading the seeded clock's id off the fixture, with no navigation or clicks. Only the `When` drives the browser, for the behaviour the title names. The `Then` asserts page state with Playwright's auto-retrying `Expect`.

## Agreed

### One behaviour, starting at the nearest verified state

- A scenario never re-drives earlier stages through the browser to reach its starting line. If a happy path already covers `create → book`, a scenario that acts on a booking fast-forwards to "booked" and drives only its own behaviour and assertion. Before writing a setup `When` or `And`, ask whether it proves the behaviour in the scenario title or only gets to the starting line; if only the latter and another scenario covers it, make it a fast-forward `Given`. Why: replaying earlier stages makes every scenario slow and fail for reasons it doesn't test. Source: Tommy's decision, TJ Agents [`dotnet:testing-e2e`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/testing/e2e/SKILL.md).

### Fast-forward without UI replay

- By default a setup `Given` reads pre-seeded data off the suite's fixture and puts the id on scenario state, with no navigation or clicks. Where the starting state doesn't exist yet, add the seeded state and a `Given`. Where `seeding-scope` forbids seeding that lifecycle row (an invitation, say), create the prerequisite through its real production API or handler from a non-UI `Given`. Never replay browser UI to build setup, and never insert the row directly. Source: Tommy's decision, as above.
- A scenario that needs real external-provider state can't be pure-seed fast-forwarded. A seeder writes only what production writes directly, and a payment provider emits only on live webhooks, so no seeder creates a real charge. A scenario whose assertion needs a genuine provider object (a refund reversing a real charge) must run the real paying flow. Split it: the cheap state-transition assertion starts from seeded state, and the provider-dependent assertion stays on a flow that actually paid. Source: Tommy's decision, as above.

### Baseline discipline

- Where the suite trusts a checked-in baseline of passing and failing scenarios, move a scenario between the passing and failing blocks when it crosses the line, and fix both counts and the summary table, because the parser fails on a mismatch. Adding an assertion to an already-green scenario can turn it red while the baseline still lists it as passing, since the name didn't change but the body now fails. A name in the passing list isn't proof the current body passes; re-run and reconcile. Source: Tommy's decision, as above.

### Headless by default

- Run Playwright headless, and use headed mode only when a person is watching, because it changes nothing that is asserted. Treat a suite that died at fixture startup as an environment problem, such as an unhealthy container, before debugging application code. Source: Tommy's decision, as above.

### Another service's state

- Never inline a SQL string against another service's tables, in a fixture or especially in the shared harness, which is service-agnostic and would have to move the moment it named one service's table. Put the read in a small `XDb` class in that service's E2E helpers, and make the suite depend on it explicitly. Source: Tommy's decision, as above.

### Readiness gates

- A readiness gate asserts what the tests consume, not a row count. A count can be satisfied by records the tests never touch, and a row can exist while the half a test needs is missing: a payout owner with its payee account provisioned but not its payer side reads as ready and then fails the first charge. Gate on the identities the suite transacts as and on every field it depends on. Source: Tommy's decision, as above.
- Whether the gate also belongs after a reset depends on whether the resetter clears those rows. A resetter that excludes the provisioning tables leaves them intact, so a post-reset gate polls for a condition already true; one that truncates them re-drives the registration chain, and the first test after each reset races that window. Check the resetter's exclusion list. Either way the gate at boot isn't optional: without it the suite fails its first test and passes the same call later, which looks like flakiness and isn't. Source: Tommy's decision, as above.

## Check

For a new scenario, check that no setup step replays UI that another scenario covers, that the `Then` uses `Expect`, and that any readiness gate checks the identities and fields the suite uses.
