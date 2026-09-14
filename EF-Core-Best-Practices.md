# 🗄️ EF Core Best Practices

![C#](https://img.shields.io/badge/C%23-12%2B-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![Category](https://img.shields.io/badge/Category-Data%20and%20Persistence-0B7285)

![EF Core data access flow](assets/ef-core-overview.svg)

## 📌 Intent

Entity Framework Core (EF Core) is most effective when its responsibilities are explicit. The `DbContext` should coordinate a short-lived unit of work, the domain should express business rules, infrastructure should select and configure the database provider, and deployment should apply schema changes with controlled credentials.

This page collects practical guidance for building EF Core applications that are clean, testable, secure, and measurable. It complements [EF Core Fundamentals](EF-Core-Fundamentals) with architectural and operational decisions for production systems.

## 🛒 Real-World Scenario: E-Commerce Checkout

An online retailer needs to turn a shopping cart into an order. Checkout must validate stock and prices, create order lines, decrement inventory, and publish an order event. A failure at any point must not leave half of the workflow committed.

The application separates these concerns into a small set of projects:

```mermaid
flowchart TD
    Api[Checkout API] --> Domain[Domain services and DbContext]
    Domain --> Shared[Shared contracts]
    Infrastructure[Infrastructure and migrations] --> Domain
    Infrastructure --> Database[(SQL database)]
    Tests[Unit and integration tests] --> Domain
    Api --> Infrastructure
```

- **API:** authentication, request validation, dependency injection, and DTOs.
- **Domain:** entities, business rules, query and command services, and provider-independent model configuration.
- **Infrastructure:** SQL Server configuration, provider-specific mappings, migrations, and deployment adapters.
- **Shared kernel:** small contracts used to invert dependencies when lower-level code needs an infrastructure contribution.

The boundaries are a guide, not a ceremony. EF Core can be used directly as the repository when `DbContext` already provides the collection and unit-of-work behavior the domain needs. Add a repository abstraction when it protects a real boundary, such as a non-EF data source or a domain-specific aggregate contract.

## 🧱 Keep the Context Focused

Use the typed options constructor and keep the provider out of the domain context. Model constraints that are true for every provider belong with the model; SQL Server connection and migration settings belong in infrastructure.

```csharp
public sealed class StoreContext(DbContextOptions<StoreContext> options)
    : DbContext(options)
{
    public DbSet<Product> Products => Set<Product>();
    public DbSet<Order> Orders => Set<Order>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(StoreContext).Assembly);
    }
}

public sealed class ProductConfiguration : IEntityTypeConfiguration<Product>
{
    public void Configure(EntityTypeBuilder<Product> builder)
    {
        builder.HasKey(product => product.Id);
        builder.Property(product => product.Name).HasMaxLength(200).IsRequired();
        builder.Property(product => product.Price).HasPrecision(18, 2);
    }
}
```

Separate configuration classes prevent `OnModelCreating` from becoming a second domain model. If a provider-specific mapping is needed, register an infrastructure configuration through a small interface or an explicit composition step rather than adding a SQL dependency to the domain project.

## 🧭 Use Queries for Reads and Commands for Writes

Queries and commands have different performance and consistency needs:

- **Queries:** project only the fields needed by the caller and use `AsNoTracking` for read-only entity results.
- **Commands:** load the entities that must change, keep the context lifetime short, and let one `SaveChangesAsync` represent the unit of work.
- **Both:** use asynchronous terminal operations, cancellation tokens, pagination, and parameterized LINQ expressions.

```csharp
public sealed record ProductSummary(int Id, string Name, decimal Price);

public async Task<IReadOnlyList<ProductSummary>> FindAvailableProductsAsync(
    StoreContext context,
    CancellationToken cancellationToken)
{
    return await context.Products
        .AsNoTracking()
        .Where(product => product.StockQuantity > 0)
        .OrderBy(product => product.Name)
        .Select(product => new ProductSummary(
            product.Id,
            product.Name,
            product.Price))
        .ToListAsync(cancellationToken);
}
```

Projection avoids loading an entire entity graph and normally avoids change-tracking overhead. For important queries, inspect the generated SQL and the database query plan instead of guessing about performance.

## 🔒 Design for Least Privilege

The running application and the migration process do different jobs and should use different identities:

- The application normally needs data manipulation privileges such as `SELECT`, `INSERT`, `UPDATE`, and `DELETE`.
- Migrations need schema and security privileges such as `CREATE`, `ALTER`, and role management.
- Store development secrets in .NET user secrets and shared-environment secrets in a managed secret store or managed identity.
- Never commit passwords or privileged connection strings to `appsettings.json`.
- Avoid sensitive-data logging in production.

A design-time factory can construct a context for EF tooling without reusing the application's limited runtime credentials:

```csharp
public sealed class StoreContextFactory : IDesignTimeDbContextFactory<StoreContext>
{
    public StoreContext CreateDbContext(string[] args)
    {
        var connectionString = Environment.GetEnvironmentVariable("STORE_ADMIN_CONNECTION")
            ?? throw new InvalidOperationException(
                "STORE_ADMIN_CONNECTION must be set for EF Core tooling.");

        var options = new DbContextOptionsBuilder<StoreContext>()
            .UseSqlServer(connectionString, sql =>
                sql.MigrationsAssembly(typeof(StoreContextFactory).Assembly.FullName))
            .Options;

        return new StoreContext(options);
    }
}
```

## 🧪 Test the Right Boundary

Use the EF Core in-memory provider for fast tests of domain services and LINQ behavior, giving each test a unique database name. It is not a substitute for a relational integration test: SQL translation, constraints, transactions, and provider-specific behavior must also be tested against the real database engine.

```csharp
var options = new DbContextOptionsBuilder<StoreContext>()
    .UseInMemoryDatabase($"checkout-{Guid.NewGuid():N}")
    .Options;

await using var context = new StoreContext(options);
var service = new CheckoutService(context);

var order = await service.PlaceOrderAsync(cartId, cancellationToken);

Assert.NotNull(order);
```

Integration tests should run against an isolated database, commonly provisioned with Docker Compose. Apply the current migrations before the tests and use the application credential for test traffic. This verifies that domain services and persistence configuration work together without sharing state with another environment.

## 🧬 Treat Migrations as Deployable Artifacts

Keep migrations in the infrastructure project when the model and storage concerns are intentionally separated. Review each migration, especially destructive operations, and apply it as a controlled deployment step rather than from application startup.

```bash
dotnet ef migrations add AddInventory
dotnet ef migrations script --idempotent
dotnet ef migrations bundle --self-contained -r linux-x64
```

Migration bundles package the migration executable without requiring source code or the SDK in the target environment. A release pipeline can build the bundle, publish it as a versioned container image, run it with an administrator connection inside the target network, and remove the temporary container after completion.

For schema evolution guidance, see [Data Persistence](Data-Persistence). For the EF Core API and provider model, see [EF Core Overview](EF-Core-Overview).

## ⚙️ Nullability and Entity Design

Enable nullable reference types and let the model communicate which columns are optional. Use nullable properties for optional data and meaningful defaults for required scalar values.

```csharp
public sealed class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string? Description { get; set; }
    public decimal Price { get; set; }
    public int StockQuantity { get; set; }
}
```

For required navigation properties, expose a constructor that establishes the invariant and provide a private constructor for EF Core materialization. Use the null-forgiving operator only when another guarantee is responsible for initialization, such as EF Core creating a `DbSet` or a database constraint enforcing a foreign key.

## 📏 Measure Before Tuning

EF Core performance has three dimensions:

- **Database:** query shape, indexes, joins, and execution plans.
- **Network:** result size, projection, pagination, and round trips.
- **Runtime:** change tracking, model construction, allocation, and serialization.

Use `TagWith` or `TagWithCallSite` to connect a slow SQL statement to its originating query. Enable parameter and sensitive-data logging only in controlled development environments. Then measure the revised query with representative data before keeping the change.

## ✅ Practical Checklist

- Keep `DbContext` scoped to a unit of work; do not use it as a global cache.
- Configure providers and connection strings outside the domain context.
- Isolate entity configurations with `IEntityTypeConfiguration<TEntity>`.
- Prefer projections and `AsNoTracking` for read paths.
- Use one `SaveChangesAsync` for a coherent command and transaction boundary.
- Separate application and migration credentials.
- Test LINQ behavior quickly in memory and persistence behavior against the real provider.
- Review and deploy migrations as versioned artifacts.
- Keep secrets out of source control and production logs.
- Measure generated SQL, plans, latency, and payload size before tuning.

## 📝 Summary

Good EF Core design is less about adding layers and more about assigning each decision to the right place. The domain owns business rules, infrastructure owns provider and schema concerns, the API composes dependencies, and deployment applies migrations with elevated credentials only when required. Query shaping, nullability, focused tests, and measurement then keep the checkout workflow reliable as its data and traffic grow.

## 🔗 Related Pages

- [EF Core Overview](EF-Core-Overview)
- [EF Core Fundamentals](EF-Core-Fundamentals)
- [EF Core Interactions and Performance](EF-Core-10-Interactions-and-Performance)
- [Data Persistence](Data-Persistence)
- [Data Access Patterns](Data-Access)
- [Testing and Quality](Testing-Quality)
- [Security](Security)
- [Cloud Deployment](Cloud-Deployment)
- [DevOps and CI/CD](DevOps-CICD)
- [Specification](Specification)
- [Command](Command)
- [Strategy](Strategy)
