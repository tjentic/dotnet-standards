---
name: testing-integration
description: Use when writing or changing an ASP.NET Core integration test, its fixture, shared test setup, scoped-service access or test-class layout.
---

# Integration tests

Owns the ASP.NET Core integration-test fixture, its shared setup and the shape of a test class. It applies to ASP.NET Core integration suites with a real database that is reset between tests, using xUnit, Testcontainers and Respawn. Naming and the assertion library are `testing`. Seeding is `seeding-scope` and `seeding-state`.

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
    [InlineData(-1, 1, 0)]
    public async Task Add_TwoOperands_ReturnsTheirSum(int left, int right, int expected)
    {
        var client = fixture.CreateClient(fixture.SeedState.StandardUser);

        var response = await client.PostAsJsonAsync("/api/calculator/add", new { left, right });

        response.StatusCode.ShouldBe(HttpStatusCode.OK);
        var result = await response.Content.ReadFromJsonAsync<CalculationResult>();
        result!.Total.ShouldBe(expected);
    }

    #endregion

    #region Clear

    [Fact]
    public async Task Clear_AfterAnOperation_ResetsTheRunningTotal()
    {
        var client = fixture.CreateClient(fixture.SeedState.StandardUser);
        await client.PostAsJsonAsync("/api/calculator/add", new { left = 4, right = 6 });

        var response = await client.PostAsync("/api/calculator/clear", null);

        response.StatusCode.ShouldBe(HttpStatusCode.OK);
        var total = await fixture.Scoped<ICalculatorReadDbContext>()
            .RunAsync(db => db.RunningTotals.SingleAsync(item => item.UserId == fixture.SeedState.StandardUser.Id));
        total.Value.ShouldBe(0m);
    }

    #endregion
}
```

The example shows the shape: a `<Resource>ApiTests` class name, a constructor-built `private readonly` fixture field assigned with `this.` and not a primary-constructor capture, no `this.` inside a test method, `Method_Scenario_ExpectedBehaviour` naming, Arrange, Act and Assert separated by blank lines, Shouldly throughout, a `[Theory]` with the expected value last, and a `#region` per operation.

## Agreed

### What an integration test is

- Boot the service's real `Program` through `WebApplicationFactory<Program>` (`Microsoft.AspNetCore.Mvc.Testing`) and exercise it over HTTP against a real database. `WebApplicationFactory<Program>` is also the mechanical line between the tiers: a project that references it is an integration test project, whatever its name says. Pure in-memory tests are `testing-unit` and browser scenarios are `testing-e2e`. Source: Microsoft [integration tests in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/test/integration-tests); Tommy's decision, TJ Agents [`dotnet:testing-integration`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/testing/integration/SKILL.md).

### Structure

- Each service owns an `<Service>.IntegrationTests.Fixtures` project holding its `ApiFixture`, which derives from `WebApplicationFactory<Program>`. The fixtures share a name but live in their own namespaces, so a test project imports only its own. The service-agnostic pieces live in a shared testing library that every fixture references: the SQL container and database-reset fixture, the test auth handler, the shared mocks and the setup extensions. Source: Tommy's decision, as above.
- Start a fresh SQL container per test run with Testcontainers, and clear data between tests with Respawn without re-running migrations. Name the libraries: "a container and a reset tool" isn't something a reader can act on. Authenticate through a test scheme registered as the default, driven by request headers that carry the subject and an optional email, with no token and no role claim unless the test says so. Simulate webhooks by dispatching provider events directly to the registered handlers in a new scope, bypassing HTTP. Source: Tommy's decision, as above.

### Respawn owns cleanup

- Reset the database between tests through Respawn, never a hand-written blanket `DELETE`, `TRUNCATE` or `DBCC CHECKIDENT` batch. Keep the connection and the `Respawner` together behind one reset abstraction. When a specialized fixture creates several database catalogues, give each catalogue one such encapsulated reset object and reset each of them, instead of spreading a catalogue's connection and `Respawner` across the parent fixture. Why: a manual batch duplicates Respawn's dependency ordering and identity reseeding, then misses tables as the schema grows. Source: Tommy's decision, as above.

### Share setup in one library

- Anything common to two or more suites goes in the shared testing library and is composed through extension methods and constants, never copied per fixture. When you catch yourself copying a setup step into a second fixture, lift it. Typical members: environment names and checks as extension members on `Environments` and `IHostEnvironment` (never a raw environment string), an `AddTestAuthentication()` that makes the test handler the default scheme, a logging extension that routes host logs to the current test's output, an extension that removes the real bus transport and swaps in a no-op (omitted in a service with no bus), and a shared database initializer that migrates messaging tables and then migrates and runs every registered test seeder. Only service-specific wiring (an identity provider's UI stack, an in-process dependency, provider fakes, per-service mocks and seeders) stays in the service's own fixture. Why: a setup step copied into a second fixture drifts. Source: Tommy's decision, as above.

### Adding a test

- Create the class in the relevant module's integration-test project, annotate it with the shared `[Collection]`, inject the fixture through the constructor, and get an authenticated client from the fixture rather than building one. Reset the database in `InitializeAsync()`, not in the constructor. Why: xUnit runs the constructor before the async lifetime hook, so a reset in the constructor runs at the wrong time and silently leaves prior data in place. Derive expectations from the canonical seed catalogue the fixture exposes, never from invented literals. Source: Tommy's decision, as above.

### Scoped services and event handlers

- An integration test is a scope root. Resolve an `IScoped<T>` abstraction from the fixture's services and use its `RunAsync` whenever the test needs one scoped `DbContext`, repository, service or handler collection. Don't hand-write `CreateScope()` or `CreateAsyncScope()` for those cases; reserve a manual scope for a test that must coordinate several distinct services in one scoped lifetime with no narrower scope-root aggregate. Dispatch integration events through `IScoped<IEnumerable<IIntegrationEventHandler<TEvent>>>` and invoke every registered handler inside that one scope, matching the in-process message pipeline. Source: Tommy's decision, as above.
- Don't use `IScoped<T>` from code already running inside a request or a fixture-provided scope. Resolve the dependency from the ambient scope, so its `DbContext` and transaction stay shared. Source: Tommy's decision, as above.

### Group tests by the public resource

- Organize a service or module integration project by the public resource its API exposes. Every operation on one resource lives in one `<Resource><Qualifier>ApiTests` class: resource or controller first, then any qualifier, then the fixed `ApiTests` suffix, which is never dropped. A courier slice of a Shipment controller is `ShipmentCourierApiTests`, never `CourierShipmentApiTests`. Use `Api` and not `Endpoints` or `Controller`, because these tests drive the real HTTP surface through the Api assembly, not a controller class in isolation. Source: Tommy's decision, as above.
- Group a resource's substantial set of operations with a `#region` per operation, or per behaviour cluster where that isn't one operation (`#region Cancel from payment failure`), and never with `// ---- X ----` dividers. Source: Tommy's decision, as above.
- A new class needs its own reason. One operation having a single test is not one: it goes in its resource's class under its own region, and that class absorbs the next operation without a rename. Split only for a distinct resource, public boundary or fixture, or one coherent process worth reading end to end. Why: a class per variant (per deal type, status or request shape) scatters one resource's contract across a directory and hides which operations are covered. Source: Tommy's decision, as above.

### Each endpoint test proves its own contract

- Every test owns a real scenario for one operation: arrange the state or dependency response that matters, call the endpoint, and assert the observable result (the returned contract, the persisted effect, the published event). A successful status is one assertion inside that, never the whole test. Share setup and assertion helpers wherever that removes repetition without hiding the scenario. Source: Tommy's decision, as above.
- A parameterized "these routes all return OK" test isn't endpoint coverage: it proves routing and authorization wiring and says nothing about behaviour while looking as if the endpoints were covered. Keep such a sweep, if at all, as one explicitly named smoke test beside the real per-operation tests. Source: Tommy's decision, as above.

### A module test stays at its owning boundary

- A module integration test drives that module's own public API and asserts only what the module owns: its returned contract, its own persistence and the events it publishes. Reading a seeded identity off the shared seed state to address its own API is not a boundary crossing; querying another module's `DbContext`, or invoking another module's domain behaviour to arrange or assert, is. Source: Tommy's decision, as above.
- A journey that crosses modules belongs in the process integration tier: its own suite, driving the real host and observing each module through HTTP or a deliberate Contracts surface, and referencing no module's Domain or Infrastructure assembly. Why: pushing a cross-module journey into one module's suite forces that suite to reach into persistence it doesn't own. Source: Tommy's decision, as above.

### A fixture helper stays fixture infrastructure

- A helper that forces a deterministic failure, takes or holds a lock, or changes state that exists only for a test belongs to the fixture project. Never add it as a member on a production `DbContext`, repository or service. Why: production would then carry an API no production caller has, and the compiler could no longer tell the two apart. Source: Tommy's decision, as above.

## Check

For a new integration test, check that it boots the real `Program`, resets the database in `InitializeAsync()`, uses `IScoped<T>` for scoped services, asserts a real contract, and lives in its resource's class.
