# 🗄️ Entity Framework Core 10

![C#](https://img.shields.io/badge/C%23-14%2B-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-10%2B-512BD4?logo=dotnet&logoColor=white)
![Category](https://img.shields.io/badge/Category-Data%20and%20Persistence-0B7285)

![EF Core data access flow](assets/ef-core-overview.svg)

## 📌 Intent

Entity Framework Core 10 (EF Core) is a cross-platform object-relational mapper for .NET. It maps application entities to persistent data, translates LINQ expressions into provider-specific queries, tracks changes, and manages schema evolution through migrations.

The goal is not to hide database behavior. EF Core provides a productive boundary around the database while leaving important decisions visible: query shape, transaction boundaries, indexes, concurrency, connection lifetime, and deployment strategy.

For a broad framework overview, see [EF Core Overview](EF-Core-Overview). This page focuses on the practical workflow used in a .NET 10 application.

## 🛒 Real-World Scenario: E-Commerce Checkout

An online retailer needs to process a checkout request that loads a cart, validates prices and inventory, creates an order, and reduces stock. The operation must be consistent: an order should not be created if the requested inventory cannot be reserved.

A checkout service can use one scoped `StoreContext` to:

- query only the product data needed for validation;
- create an order and its line items;
- modify tracked inventory entities;
- save the changes as one unit of work;
- use an explicit transaction when other database operations must participate.

Business rules such as promotion eligibility and stock policy belong to the application. EF Core handles the translation between the object model and database operations.

## 🧱 Core Building Blocks

- **Entity:** A .NET type with a key that represents persistent data.
- **`DbContext`:** A short-lived session that builds the model, tracks entities, and coordinates queries and saves.
- **`DbSet<TEntity>`:** A queryable entry point for an entity type.
- **Provider:** A package that translates EF Core operations for SQL Server, PostgreSQL, SQLite, Cosmos DB, or another supported store.
- **Migration:** A versioned model change that can produce SQL or update a database.

The normal flow is:

```mermaid
flowchart LR
    App[Application service] -->|LINQ and entities| Context[DbContext]
    Context -->|Translate and execute| Provider[Database provider]
    Provider --> Database[(Database)]
    Context -->|Track changes| Tracker[Change tracker]
    Tracker -->|SaveChangesAsync| Provider
```

## 💻 Model and Context

Conventions recognize common key and relationship names. Use the Fluent API when the domain model and database schema need to differ.

```csharp
public sealed class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int StockQuantity { get; set; }
    public bool IsDiscontinued { get; set; }
}

public sealed class Order
{
    public int Id { get; set; }
    public DateTime CreatedUtc { get; set; }
    public ICollection<OrderLine> Lines { get; set; } = [];
}

public sealed class OrderLine
{
    public int ProductId { get; set; }
    public int Quantity { get; set; }
}

public sealed record ProductSummary(int Id, string Name, decimal Price);

public sealed class StoreContext(DbContextOptions<StoreContext> options)
    : DbContext(options)
{
    public DbSet<Product> Products => Set<Product>();
    public DbSet<Order> Orders => Set<Order>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Product>()
            .Property(product => product.Name)
            .HasMaxLength(200);

        modelBuilder.Entity<Product>()
            .Property(product => product.Price)
            .HasPrecision(18, 2);
    }
}
```

Register the context through dependency injection and keep connection details outside the model. A web application commonly uses one context per request:

```csharp
builder.Services.AddDbContext<StoreContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("Store"),
        sql => sql.EnableRetryOnFailure()));
```

Use environment variables, managed configuration, or user secrets for credentials. Do not commit passwords or production connection strings to source control.

## 🔎 Querying with LINQ

LINQ queries remain composable until an execution method such as `ToListAsync`, `SingleAsync`, or `FirstOrDefaultAsync` is called. The provider translates the expression tree and parameterizes values supplied by the application.

```csharp
var availableProducts = await context.Products
    .AsNoTracking()
    .Where(product => product.StockQuantity > 0)
    .OrderBy(product => product.Name)
    .Select(product => new ProductSummary(
        product.Id,
        product.Name,
        product.Price))
    .Skip(page * pageSize)
    .Take(pageSize)
    .ToListAsync(cancellationToken);
```

Prefer projection and pagination over loading a complete entity graph for list views. Use `AnyAsync` for existence checks and `CountAsync` for counts so the database can perform the operation without transferring unnecessary rows.

When a related entity is required in the result, use `Include` deliberately. A filter can use a relationship without loading the related objects:

```csharp
var orders = await context.Orders
    .Where(order => order.Lines.Any(line => line.ProductId == productId))
    .AsNoTracking()
    .ToListAsync(cancellationToken);
```

For feeds that grow continuously, keyset pagination avoids the increasing cost of skipping a large number of rows:

```csharp
var nextPage = await context.Products
    .AsNoTracking()
    .Where(product => product.Id > lastSeenProductId)
    .OrderBy(product => product.Id)
    .Take(pageSize)
    .Select(product => new ProductSummary(
        product.Id,
        product.Name,
        product.Price))
    .ToListAsync(cancellationToken);
```

Use offset pagination with `Skip` and `Take` when users need numbered pages. Use keyset pagination for stable next and previous navigation over large or frequently changing tables.

For maintenance operations that do not need tracked entities, EF Core 10 can execute a set-based update directly in the database:

```csharp
await context.Products
    .Where(product => product.StockQuantity == 0)
    .ExecuteUpdateAsync(setters => setters
        .SetProperty(product => product.IsDiscontinued, true),
        cancellationToken);
```

`ExecuteUpdateAsync` bypasses the change tracker. Do not use it for rows that the same context expects to keep current unless the context is cleared or discarded afterward.

## 💾 Tracking and Saving Changes

The change tracker records states such as `Added`, `Modified`, `Deleted`, and `Unchanged`. Loading an entity through a context normally tracks it; changing a tracked property and calling `SaveChangesAsync` produces the update command.

```csharp
var product = await context.Products
    .SingleAsync(item => item.Id == productId, cancellationToken);

if (product.StockQuantity < quantity)
{
    throw new InvalidOperationException("The requested quantity is unavailable.");
}

product.StockQuantity -= quantity;
context.Orders.Add(new Order
{
    CreatedUtc = DateTime.UtcNow,
    Lines = [new OrderLine { ProductId = product.Id, Quantity = quantity }]
});

await context.SaveChangesAsync(cancellationToken);
```

Use `AsNoTracking` for read-only results. For disconnected updates, load the current entity and apply approved fields, or attach an entity and set its intended state explicitly. Do not treat `DbContext` as a global cache; keep its lifetime aligned with a unit of work.

## 🔐 Transactions and Concurrency

`SaveChangesAsync` is transactional for the commands it sends in a single call when the provider supports transactions. Use an explicit transaction when checkout also includes multiple saves or another database operation that must commit with the order.

```csharp
await using var transaction = await context.Database
    .BeginTransactionAsync(cancellationToken);

try
{
    await ReserveInventoryAsync(context, cart, cancellationToken);
    context.Orders.Add(CreateOrder(cart));
    await context.SaveChangesAsync(cancellationToken);
    await transaction.CommitAsync(cancellationToken);
}
catch
{
    await transaction.RollbackAsync(cancellationToken);
    throw;
}
```

For concurrent edits, add a provider-supported concurrency token such as SQL Server's `rowversion`:

```csharp
public sealed class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public byte[] Version { get; set; } = [];
}

protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Product>()
        .Property(product => product.Version)
        .IsRowVersion();
}
```

If another request changes the same row first, EF Core can throw `DbUpdateConcurrencyException`. The application should decide whether to reload, merge, or ask the user to retry.

## 🧭 Migrations and Schema Evolution

Migrations capture the difference between the current model and the previous model. They should be reviewed as source code and treated as deployable database artifacts, particularly when a change can remove or transform data.

```bash
dotnet tool install --global dotnet-ef
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet ef migrations add AddProductInventory
dotnet ef migrations script --idempotent
dotnet ef database update
```

Use `database update` for controlled development environments. For production, an idempotent SQL script, migration bundle, or approved deployment process gives the team better visibility and change control.

`EnsureCreated` is useful for throwaway databases and some tests, but it bypasses migration history. Do not combine it with a production migration workflow.

Review generated SQL before applying a migration that renames, drops, or narrows a column. A migration that looks harmless in the model may require a data-copy step or a staged deployment:

```bash
dotnet ef migrations script PreviousMigration AddProductInventory \
    --output deploy.sql
```

Keep the application compatible with both the old and new schema while a rolling deployment is in progress.

For schema, deployment, and transaction concerns, see [Data Persistence](Data-Persistence). When the database boundary is isolated behind repositories or a unit of work, see [Data Access Patterns](Data-Access).

## 🧪 Integration Testing

The EF Core provider used in tests should match the behavior that matters in production. The in-memory provider is convenient for simple tests, but it does not reproduce relational constraints, SQL translation, transactions, or provider-specific behavior.

For checkout workflows, a disposable SQL Server or PostgreSQL container can provide a realistic database for integration tests:

```csharp
public sealed class StoreFixture : IAsyncLifetime
{
    private readonly MsSqlContainer _database = new MsSqlBuilder()
        .Build();

    public StoreContext CreateContext()
    {
        var options = new DbContextOptionsBuilder<StoreContext>()
            .UseSqlServer(_database.GetConnectionString())
            .Options;

        return new StoreContext(options);
    }

    public async Task InitializeAsync() => await _database.StartAsync();

    public async Task DisposeAsync() => await _database.DisposeAsync();
}
```

Apply the schema when the fixture starts, isolate test data, and assert through the same API or application service boundary that production uses. See [Testing and Quality](Testing-Quality) for the wider testing strategy.

An integration test should verify behavior and persistence together:

```csharp
[Fact]
public async Task Checkout_reduces_inventory_and_creates_order()
{
    await using var context = fixture.CreateContext();
    var service = new CheckoutService(context);

    await service.PlaceOrderAsync(productId: 1, quantity: 2, CancellationToken.None);

    var product = await context.Products.SingleAsync(product => product.Id == 1);
    var orderCount = await context.Orders.CountAsync();

    Assert.Equal(8, product.StockQuantity);
    Assert.Equal(1, orderCount);
}
```

## 🧠 Practical Guidance

- Keep `DbContext` scoped to a unit of work and avoid sharing it across threads.
- Prefer asynchronous query and save methods in server applications.
- Inspect generated SQL and query plans for important paths.
- Use explicit projections, filters, and pagination for list endpoints.
- Configure precision, maximum lengths, indexes, relationships, and concurrency tokens intentionally.
- Keep migrations small, reviewable, and compatible with the deployment sequence.
- Enable sensitive-data logging only in controlled development environments.
- Use repositories or query services only when they add a meaningful application boundary; avoid wrapping every `DbSet` with a redundant abstraction.

## ✅ Summary

EF Core 10 connects .NET 10 models to persistent data through `DbContext`, LINQ, a provider, change tracking, and migrations. The most reliable applications keep EF Core inside a deliberate data-access boundary, make query and lifecycle decisions explicit, and validate important database behavior with a production-like provider.

## 🔗 Related Pages

- [EF Core Overview](EF-Core-Overview)
- [EF Core Fundamentals](EF-Core-Fundamentals)
- [Data Persistence](Data-Persistence)
- [Data Access Patterns](Data-Access)
- [LINQ in C#](LINQ)
- [ASP.NET Core](ASP.NET-Core)
- [Testing and Quality](Testing-Quality)
- [Performance](Performance)
- [Cloud Deployment](Cloud-Deployment)
- [Strategy](Strategy)
- [Command](Command)
- [Mediator](Mediator)
