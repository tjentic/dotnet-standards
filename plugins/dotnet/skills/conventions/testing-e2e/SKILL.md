---
name: testing-e2e
description: Use when writing, changing or reviewing a browser end-to-end scenario with Reqnroll and Playwright, its setup steps or readiness gate.
---

# End-to-end scenarios

Owns browser end-to-end scenario authoring: fast-forward setup, headless runs and readiness gates.

Applies to every Gherkin UI suite using Reqnroll and Playwright; a suite adds only its own fast-forward mechanics and seed-state shape. Naming and assertions are `testing`.

```gherkin
Scenario Outline: Elapsed_PastStart_ReturnsDuration
  Given a clock already started at "<start>"
  When the clock advances to "<now>"
  Then the elapsed time reads "<expected>"

  Examples:
    | start    | now      | expected |
    | 09:00:00 | 09:30:00 | 00:30:00 |
```

```csharp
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

Use that shape: a `Method_Scenario_ExpectedBehaviour` outline title with `expected` as the last `Examples` column; `IPage` and fixture as `private readonly` fields assigned with `this.`; unqualified members inside steps; one `#region` per behaviour; a `Given` that only reads seeded ids; a `When` that drives only the titled behaviour; a `Then` using Playwright's auto-retrying `Expect`.

## Scenario scope

Start each scenario at the nearest verified state and drive only its own behaviour and assertion: if a happy path covers `create → book`, a scenario acting on a booking fast-forwards to "booked". Make any setup step that another scenario already covers a fast-forward `Given`, not a `When` or `And`.

## Fast-forward

- A setup `Given` reads pre-seeded data off the fixture and puts the id on scenario state, without navigation or clicks. Add seeded state and a `Given` when the starting state is missing. Where `seeding-scope` rules out seeding that lifecycle row (an invitation, say), create it through its real production API or handler from a non-UI `Given`.
- A seeder writes only what production writes directly, so state that a real external provider must create can't be seeded. Split such a scenario: the state-transition assertion starts from seeded state, and an assertion needing a genuine provider object (a refund reversing a real charge) stays on a flow that actually paid.

## Runs

Run Playwright headless; run headed only when a person is watching. When a suite dies at fixture startup, check the environment, such as an unhealthy container, before application code.

## Another service's state

Read another service's tables through a small `XDb` class in that service's E2E helpers, which the suite depends on explicitly, keeping SQL for those tables out of the suite's fixture and the service-agnostic shared harness.

## Readiness gates

- Gate on what the tests consume: the identities the suite transacts as and every field it depends on, not a row count. A payout owner with its payee account provisioned but not its payer side is not ready.
- Always gate at boot. Gate after a reset too when the resetter truncates the provisioning tables, so the first test doesn't race re-registration; skip it when the resetter excludes them. Check the resetter's exclusion list.

## Check

Check that no setup step replays UI another scenario covers, each `Then` uses `Expect`, and each readiness gate checks the identities and fields the suite uses.
