---
name: testing-unit
description: Use when writing, changing or reviewing an xUnit unit test class, its constructor-built system under test or an architecture-guard allowlist, or deciding whether a .NET test belongs at the unit tier.
---

# Unit tests

Owns when a test belongs at the unit tier, plus the xUnit shape and how the system under test is built.

Applies to xUnit tests of deterministic core logic. Naming and assertions are `testing`; `fields` applies as in production code.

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
    public void Receive_PositiveQuantity_IncreasesStock(int initialStock, int quantity, int expected)
    {
        inventory.Receive("sku-1", initialStock);

        inventory.Receive("sku-1", quantity);

        Assert.Equal(expected, inventory.StockOf("sku-1"));
    }

    #endregion
}
```

## Unit tier

- A unit test is a pure in-memory test of substantial deterministic core logic: no database, HTTP, fixtures, `WebApplicationFactory`, `TestServer` or Testcontainers. Candidates: calculations, transformations, validators, decision tables, value objects and domain state transitions. Anything needing infrastructure is `testing-integration`.
- Test application services, handlers, controllers, repositories, dependency injection, adapters and coordinating behaviour at the integration tier.
- Add a unit test only when the isolated logic has enough meaningful cases that an integration test would obscure them. Cover guard clauses, delegation paths, collaborator calls and mock-interaction assertions with an integration test at the nearest real boundary. When in doubt, write the integration test. Test through public behaviour, even when code is private, internal or inconvenient to reach.

## Shape

Make the class `public sealed class XTests` in the test project's root namespace. Use `[Fact]` for one case and `[Theory]` with `[InlineData(...)]` for tabular cases, expected value last. Separate Arrange, Act and Assert with blank lines, without `// Arrange` comments. Assert with xUnit's `Assert.*`.

## System under test

- Declare mocks, collaborators and the system under test as `private readonly` fields without initializers; in the constructor build each dependency explicitly, then the system under test from those fields. The constructor is the per-test reset, replacing any `CreateSut()` or `CreateService()`.
- Use real collaborators where cheap and deterministic (`new Inventory(new StockLevels())`). Use a test double only at a genuine boundary (I/O, time, randomness, an expensive or nondeterministic dependency) and only while the system under test keeps substantial isolated logic. Several mocked collaborators mean an integration test.

## Large classes

Divide a class covering several methods into `#region`s named for the method (`#region Apply`) or for a behaviour cluster (`#region Late capture compensation`). Split by method into files when regions stop being comfortable.

## Architecture-guard allowlists

Give a repository-wide guard's temporary allowlist as a `public static TheoryData<>` feeding a `[Theory]` that asserts each entry still violates the rule, and exclude that same `TheoryData` from the guard `[Fact]`, so a stale entry fails until removed.

## Check

Check that each test has no infrastructure, builds the system under test in the constructor and asserts more than mock calls.
