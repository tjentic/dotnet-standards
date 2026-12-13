---
name: testing-integration
description: Use when writing, changing or reviewing an ASP.NET Core integration test, its fixture, shared test setup, scoped-service access or test-class layout.
---

# Integration tests

Owns the ASP.NET Core integration-test fixture, its shared setup and the shape of a test class.

Applies to suites using xUnit, Testcontainers and Respawn against a real database reset between tests. Naming and assertions are `testing`; seeding is `seeding-scope` and `seeding-state`.

```csharp
[Collection(IntegrationCollection.Name)]
public sealed class CalculatorApiTests
{
    private readonly ApiFixture fixture;

    public CalculatorApiTests(ApiFixture fixture)
    {
        this.fixture = fixture;
    }

    #region Add

    [Theory]
    [InlineData(2, 3, 5)]
    public async Task Add_TwoOperands_ReturnsTheirSum(int left, int right, int expected)
    {
        var client = fixture.CreateClient(fixture.SeedState.StandardUser);

        var response = await client.PostAsJsonAsync("/api/calculator/add", new { left, right });

        response.StatusCode.ShouldBe(HttpStatusCode.OK);
        var result = await response.Content.ReadFromJsonAsync<CalculationResult>();
        result!.Total.ShouldBe(expected);
    }

    #endregion
}
```

Use that shape: a `<Resource>ApiTests` class; a `private readonly` fixture field assigned with `this.` in a constructor, not a primary-constructor capture; unqualified members inside test methods; `Method_Scenario_ExpectedBehaviour` names; blank lines between Arrange, Act and Assert; Shouldly; a `[Theory]` with the expected value last; a `#region` per operation.

## Scope

Boot the real `Program` through `WebApplicationFactory<Program>` (`Microsoft.AspNetCore.Mvc.Testing`) and exercise it over HTTP against a real database. A project referencing `WebApplicationFactory<Program>` is an integration test project, whatever its name. In-memory tests are `testing-unit`; browser scenarios are `testing-e2e`.

## Structure

- Each service owns an `<Service>.IntegrationTests.Fixtures` project with its `ApiFixture : WebApplicationFactory<Program>`, in its own namespace so a test project imports only its own. Service-agnostic pieces live in a shared testing library every fixture references: the SQL container and reset fixture, the test auth handler, shared mocks and setup extensions.
- Start a fresh SQL container per run with Testcontainers; clear data between tests with Respawn, without re-running migrations.
- Authenticate through a test scheme registered as the default, driven by headers carrying the subject and an optional email, with no token and no role claim unless the test sets one.
- Simulate webhooks by dispatching provider events to the registered handlers in a new scope, bypassing HTTP.

## Cleanup

Reset the database through Respawn, keeping the connection and `Respawner` together behind one reset abstraction, never a hand-written `DELETE`, `TRUNCATE` or `DBCC CHECKIDENT` batch. A fixture with several catalogues gives each its own reset object and resets all of them.

## Shared setup

Put anything common to two or more suites in the shared testing library as extension methods and constants, lifting a step as soon as a second fixture needs it. Typical members:

- environment names and checks as extension members on `Environments` and `IHostEnvironment`, not raw strings;
- `AddTestAuthentication()`, making the test handler the default scheme;
- a logging extension routing host logs to the current test's output;
- an extension replacing the bus transport with a no-op, omitted when the service has no bus;
- a database initializer that migrates messaging tables, then migrates and runs every registered test seeder.

Keep only service-specific wiring in the service's fixture: an identity provider's UI stack, in-process dependencies, provider fakes, per-service mocks and seeders.

## Adding a test

Create the class in the module's integration-test project with the shared `[Collection]`, inject the fixture through the constructor, and get an authenticated client from it. Reset the database in `InitializeAsync()`, not the constructor. Derive expectations from the fixture's canonical seed catalogue.

## Scoped services

- A test is a scope root: resolve `IScoped<T>` from the fixture and use `RunAsync` for one scoped `DbContext`, repository, service or handler collection. Use `CreateScope()` or `CreateAsyncScope()` only to coordinate several services in one scope when no narrower scope-root aggregate exists.
- Dispatch integration events through `IScoped<IEnumerable<IIntegrationEventHandler<TEvent>>>`, invoking every handler in that one scope.
- Code already inside a request or fixture-provided scope resolves from that ambient scope, sharing its `DbContext` and transaction.

## Test classes

- Group a project by the public resource its API exposes. Every operation on one resource lives in one `<Resource><Qualifier>ApiTests` class: resource or controller first, then any qualifier, then `ApiTests`, never `Endpoints` or `Controller` (`ShipmentCourierApiTests`, not `CourierShipmentApiTests`).
- Use a `#region` per operation, or per behaviour cluster that isn't one operation (`#region Cancel from payment failure`), in place of `// ---- X ----` dividers.
- Put a single-test operation in its resource's class under its own region. Add a class only for a distinct resource, public boundary or fixture, or one coherent process read end to end; keep variants (deal type, status, request shape) in the resource's class.

## Endpoint tests

- Each test owns a real scenario for one operation: arrange the state or dependency response that matters, call the endpoint, assert the observable result (returned contract, persisted effect, published event). A success status is one assertion among them. Share setup and assertion helpers where they remove repetition without hiding the scenario.
- Keep any "these routes all return OK" sweep as one explicitly named smoke test beside the per-operation tests.

## Module boundary

- A module test drives its module's public API and asserts what the module owns: its contract, its persistence and its published events. It may read a seeded identity from the shared seed state; it arranges and asserts without another module's `DbContext` or domain behaviour.
- A cross-module journey goes in the process integration tier: its own suite, driving the real host, observing each module through HTTP or a deliberate Contracts surface, referencing no module's Domain or Infrastructure assembly.

## Fixture helpers

Put helpers that force a deterministic failure, take or hold a lock, or change test-only state in the fixture project, not on a production `DbContext`, repository or service.

## Check

Check that each test boots the real `Program`, resets in `InitializeAsync()`, uses `IScoped<T>`, asserts a real contract and lives in its resource's class.
