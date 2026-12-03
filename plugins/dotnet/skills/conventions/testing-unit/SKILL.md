---
name: testing-unit
description: Use when deciding whether a .NET test belongs at the unit tier, or writing an xUnit test class, its constructor-built system under test, or an architecture-guard allowlist.
---

# Unit tests

Owns when a test belongs at the unit tier, plus the xUnit shape and how the system under test is built.

Applies to projects that use xUnit for deterministic core logic. Naming and the assertion library are `testing`, and the field rules in `fields` apply as in production code.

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

The example shows the whole shape: `Method_Scenario_ExpectedBehaviour` naming, a constructor-built `private readonly` field, Arrange, Act and Assert separated by blank lines, xUnit's `Assert.*`, a `[Theory]` with the expected value last, and a `#region` per method under test. The constructor assigns `inventory` unqualified because nothing shadows the field.

## What belongs at the unit tier

- A unit test is a pure in-memory test of substantial, deterministic core logic, with no database, HTTP, fixtures, `WebApplicationFactory` or `TestServer` host, and no Testcontainers container (the type names a reader searches for and a build gate can match). Good candidates are calculations, transformations, validators, decision tables, value objects and domain state transitions whose cases are clearer exercised directly. A test that needs infrastructure is an integration test (see `testing-integration`).
- Default to an integration test for application services, handlers, controllers, repositories, dependency injection, adapters and behaviour that coordinates collaborators; those types exist to connect real boundaries.
- Add a unit test only when the isolated logic has enough meaningful cases to justify direct coverage and an integration test would obscure it. A guard clause, a delegation path, or whether a collaborator was called is covered by the integration test at the nearest real application boundary, as is a test whose main assertion is mock interaction. If in doubt, write the integration test. Private, internal or inconvenient code isn't by itself a reason for a unit test; test through public behaviour.

## Framework and shape

Use xUnit: `[Fact]` for one case and `[Theory]` with `[InlineData(...)]` for tabular cases, with the expected value as the last argument. Make the class `public sealed class XTests` in the test project's root namespace. Separate Arrange, Act and Assert with blank lines and no `// Arrange` comments.

## System-under-test construction

- Declare mocks, collaborators and the system under test as `private readonly` fields without initializers, construct each dependency explicitly in the constructor, then construct the system under test from those fields. xUnit creates a fresh instance per test, so the constructor is the per-test reset.
- Put what a per-test `CreateSut()` or `CreateService()` method would do in the constructor.
- Prefer real collaborators where they are cheap and deterministic: `new Inventory(new StockLevels())`, not mocked stock levels. Use a test double only at a genuine boundary (I/O, time, randomness, or an expensive or nondeterministic dependency) and only when the system under test still owns substantial isolated logic. Several mocked collaborators signal an integration-tier test.

## Grouping a large test class

Where one class covers several methods, divide it into `#region`s named for the method under test (`#region Apply`), or for the behaviour when a cluster isn't one method (`#region Late capture compensation`). When a class outgrows comfortable regioning, split it by method into separate files.

## An architecture-guard allowlist verifies itself

When a repository-wide guard (an architecture test that scans every source file) needs a temporary allowlist for files mid-migration, express it as a `public static TheoryData<>` feeding a `[Theory]` that asserts each allowlisted item still violates the rule. The guard `[Fact]` excludes that same `TheoryData`, so there is one source of truth and a stale entry fails and forces its own removal.

## Check

Check that a new test has no infrastructure, builds the system under test in the constructor, has no `CreateSut()`, and isn't only asserting mock calls.
