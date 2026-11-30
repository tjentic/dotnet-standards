---
name: testing-unit
description: Use when deciding whether a .NET test belongs at the unit tier, or writing an xUnit test class, its constructor-built system under test, or an architecture-guard allowlist.
---

# Unit tests

Owns when a test belongs at the unit tier, plus the xUnit shape and how the system under test is built. It applies to projects that use xUnit for deterministic core logic. Naming and the assertion library are `testing`, and the field rules in `fields` apply here as in production code.

```csharp
public sealed class InventoryTests
{
    private readonly Inventory inventory;

    public InventoryTests()
    {
        inventory = new Inventory(new StockLevels());
    }

    #region Receive

    [Theory]
    [InlineData(5, 3, 8)]
    [InlineData(0, 4, 4)]
    public void Receive_PositiveQuantity_IncreasesStock(int initialStock, int quantity, int expected)
    {
        inventory.Receive("sku-1", initialStock);

        inventory.Receive("sku-1", quantity);

        Assert.Equal(expected, inventory.StockOf("sku-1"));
    }

    #endregion
}
```

The example shows the whole shape: `Method_Scenario_ExpectedBehaviour` naming, a constructor-built `private readonly` field, Arrange, Act and Assert separated by blank lines, xUnit's `Assert.*`, a `[Theory]` with the expected value last, and a `#region` per method under test. Its parameterless constructor assigns `inventory` unqualified, because nothing shadows the field.

## Agreed

### What belongs at the unit tier

- A unit test is a pure in-memory test of substantial, deterministic core logic, with no database, HTTP, fixtures, `WebApplicationFactory` or `TestServer` host, and no Testcontainers container. Good candidates are calculations, transformations, validators, decision tables, value objects and domain state transitions whose cases are clearer when exercised directly. A test that needs infrastructure is an integration test (see `testing-integration`). Those type names are the point: a reader can search for them and a build gate can match on them, while "a host factory" can't be enforced by anything. Source: Tommy's decision, TJ Agents [`dotnet:testing-unit`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/testing/unit/SKILL.md).
- Default to an integration test for application services, handlers, controllers, repositories, dependency injection, adapters and behaviour that coordinates collaborators. Why: those types exist to connect real boundaries, and mocking every boundary proves the test's setup rather than the application. Source: Tommy's decision, as above.
- Don't add a unit test only to cover a guard clause, a delegation path, or whether a collaborator was called. A test whose main assertion is mock interaction is normally an integration test at the nearest real application boundary. Use a unit test only when the isolated logic has enough meaningful cases to justify direct coverage and an integration test would obscure it. If in doubt, write the integration test. Code that is private, internal or inconvenient to reach isn't by itself a reason for a unit test; test through public behaviour unless direct coverage clearly improves the core logic's cases. Source: Tommy's decision, as above.

### Framework and shape

- Use xUnit: `[Fact]` for one case and `[Theory]` with `[InlineData(...)]` for tabular cases, with the expected value as the last argument. Make the class `public sealed class XTests` in the test project's root namespace. Separate Arrange, Act and Assert with blank lines and no `// Arrange` comments. Source: Tommy's decision, as above.

### System-under-test construction

- xUnit creates a fresh test-class instance for every test, so the constructor is the per-test reset. Declare mocks, collaborators and the system under test as `private readonly` fields without initializers, construct each dependency explicitly in the constructor, then construct the system under test from those fields. Source: xUnit [shared context](https://xunit.net/docs/shared-context); Tommy's decision, as above.
- Never write a per-test `CreateSut()` or `CreateService()` method. A private method rebuilt on every call is the constructor's job in disguise, and it shows mocks being re-declared as locals per test instead of living as constructor-built fields. Put its body in the constructor. Source: Tommy's decision, as above.
- Prefer real collaborators over mocks where they are cheap and deterministic: `new Inventory(new StockLevels())`, not mocked stock levels. Use a test double only at a genuine boundary (I/O, time, randomness, or an expensive or nondeterministic dependency) and only when the system under test still owns substantial isolated logic. Several mocked collaborators are a strong sign the test belongs in the integration tier. Source: Tommy's decision, as above.

### Grouping a large test class

- Where one class covers several methods, divide it into `#region`s named for the method under test (`#region Apply`), or for the behaviour when a cluster isn't one method (`#region Late capture compensation`). Regions are for navigation and not a licence to sprawl: when a class outgrows comfortable regioning, split it by method into separate files. Source: Tommy's decision, as above.

### An architecture-guard allowlist verifies itself

- When a repository-wide guard, an architecture test that scans every source file, needs a temporary allowlist for files mid-migration, express the allowlist as a `public static TheoryData<>` that feeds a `[Theory]` asserting each allowlisted item still violates the rule. The guard `[Fact]` excludes that same `TheoryData`, so there is one source of truth. Never use a silently suppressing exclusion list. Why: a stale entry then fails the theory and forces its own removal, while a silent list rots the moment its first item is fixed. Source: Tommy's decision, as above.

## Check

For a new test, check that it has no infrastructure, that the system under test is built in the constructor, that no `CreateSut()` exists, and that it isn't only asserting mock calls.
