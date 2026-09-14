# 🗄️ Entity Framework Core

![C#](https://img.shields.io/badge/C%23-12%2B-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![Category](https://img.shields.io/badge/Category-Data%20and%20Persistence-0B7285)

![EF Core data access flow](assets/ef-core-overview.svg)

## 📌 Intent

Entity Framework Core (EF Core) is Microsoft's cross-platform object-relational mapper (ORM) for .NET. It lets application code work with entities and LINQ while a database provider translates those operations into database-specific commands.

EF Core is a strong default for business applications that need relational persistence, change tracking, migrations, and transactional writes. It does not remove the need to understand databases: query shape, indexes, transactions, concurrency, and provider behavior still matter.

For a practical introduction to modeling, querying, tracking, and migrations, see [EF Core Fundamentals](EF-Core-Fundamentals).
For a .NET 10 checkout-focused workflow, see [EF Core 10](EF-Core-10).
For set-based operations, query shaping, transactions, concurrency, raw SQL, and diagnostics, see [EF Core Interactions and Performance](EF-Core-10-Interactions-and-Performance).
For architecture, security boundaries, testing strategy, migration delivery, and production guidance, see [EF Core Best Practices](EF-Core-Best-Practices).

## 🧱 Core Building Blocks

- **Entity:** A .NET class representing data that EF Core maps to a table or another provider-specific representation.
- **`DbContext`:** The unit of work and identity map that exposes sets, builds the model, tracks entities, and saves changes.
- **`DbSet<TEntity>`:** A queryable entry point for an entity type, commonly mapped to a table.
- **Provider:** A NuGet package that translates EF Core operations for SQL Server, PostgreSQL, SQLite, Cosmos DB, or another supported database.
- **Migrations:** Versioned model changes that can generate or apply schema updates.

The normal flow is:

```mermaid
flowchart LR
    App[Application services] -->|LINQ and entities| Context[DbContext]
    Context -->|Translate and execute| Provider[Database provider]
    Provider --> Database[(Database)]
    Context -->|Track changes| Tracker[Change tracker]
    Tracker -->|SaveChanges| Provider
```

## 🛒 Real-World Scenario: E-Commerce Checkout

An online retailer must load a customer's cart, verify product prices and inventory, create an order, and reduce stock. The checkout operation should either complete as one consistent database transaction or leave the cart and inventory unchanged.

EF Core supports this workflow by allowing the service to:

- query products with LINQ and project only the fields needed for validation;
- track the new order and modified inventory entities in one context;
- persist the changes with `SaveChangesAsync`;
- use a database transaction when the workflow spans multiple persistence operations;
- apply schema changes through migrations as checkout requirements evolve.

The application still owns business decisions such as promotion rules and stock policy. EF Core owns the translation between those decisions and database operations.

## 💻 Model and Context

Conventions map `Id` to a primary key and common relationships to foreign keys. Use the Fluent API when a domain model and database schema need to differ.

```csharp
public sealed class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int StockQuantity { get; set; }
}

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

## 🔎 Querying with LINQ

LINQ queries remain composable until an execution method such as `ToListAsync`, `SingleAsync`, or `FirstOrDefaultAsync` is called. EF Core translates the expression tree into SQL and parameterizes values supplied by the application.

```csharp
var availableProducts = await context.Products
    .AsNoTracking()
    .Where(product => product.StockQuantity > 0)
    .OrderBy(product => product.Name)
    .Select(product => new ProductSummary(
        product.Id,
        product.Name,
        product.Price))
    .ToListAsync(cancellationToken);
```

Use `AsNoTracking` for read-only projections when the result does not need to be updated through the same context. Prefer projection over loading an entire entity graph when the caller needs only a small view of the data.

## 💾 Change Tracking and Persistence

The change tracker records entity state such as `Added`, `Modified`, `Deleted`, or `Unchanged`. When `SaveChangesAsync` runs, EF Core generates the corresponding commands, sends them through the provider, and updates generated keys on the in-memory entities.

```csharp
var product = await context.Products
    .SingleAsync(item => item.Id == productId, cancellationToken);

if (product.StockQuantity < quantity)
{
    throw new InvalidOperationException("The requested quantity is unavailable.");
}

product.StockQuantity -= quantity;
context.Orders.Add(new Order(product.Id, quantity));

await context.SaveChangesAsync(cancellationToken);
```

For disconnected applications, attach entities deliberately and set their intended state. Avoid treating a context as a long-lived global cache; in ASP.NET Core, the usual scoped lifetime gives each request its own context.

## 🧭 Code-First and Database-First

### Code-first

The .NET model drives the schema. Migrations capture model changes and can be reviewed as code, converted to SQL scripts, or applied by a deployment process.

```bash
dotnet ef migrations add AddProductInventory
dotnet ef migrations script --idempotent
dotnet ef database update
```

### Database-first

An existing database drives the initial model. Scaffolding generates a context and entity types that can then be customized with partial classes and separate configuration files. This workflow is useful when the database is shared, managed by another team, or already integrated with several systems.

## ⚙️ Configuration and Production Practices

- Register the context with dependency injection and configure its provider from application configuration.
- Keep the context scoped to a unit of work, commonly one HTTP request.
- Use asynchronous query and save methods in server applications.
- Inspect generated SQL and query plans for important paths; an ORM abstraction does not replace database tuning.
- Use explicit projections and pagination for list endpoints.
- Enable provider-supported connection resiliency for transient cloud failures.
- Treat migrations as deployable artifacts and review destructive schema changes.
- Use optimistic concurrency tokens when multiple users can update the same row.
- Avoid enabling sensitive-data logging in production unless the security impact is understood.

```csharp
builder.Services.AddDbContext<StoreContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("Store"),
        sql => sql.EnableRetryOnFailure()));
```

## ⚖️ Choosing the Right Data Access Tool

EF Core is a good fit when the application benefits from entity modeling, change tracking, migrations, relationships, and maintainable LINQ queries. A micro-ORM such as Dapper can be a better fit for small, SQL-centric read paths where the team needs direct control over every query. ADO.NET remains appropriate for specialized low-level integrations.

These approaches can coexist. An application can use EF Core for transactional business workflows and a targeted SQL or micro-ORM path for a reporting query, provided the boundary and transaction behavior are explicit.

## ✅ Summary

EF Core connects .NET domain models to databases through `DbContext`, LINQ, a provider, change tracking, and migrations. Its conventions make common cases productive, while Fluent API configuration, raw SQL, transactions, interceptors, and provider features support more demanding systems. The best results come from treating EF Core as a persistence tool within a deliberate application architecture, not as a substitute for database design.

## 🔗 Related Pages

- [Data-Persistence](Data-Persistence)
- [Data Access Patterns](Data-Access)
- [LINQ in C#](LINQ)
- [ASP.NET Core](ASP.NET-Core)
- [Performance](Performance)
- [Cloud Deployment](Cloud-Deployment)
- [Strategy](Strategy)
- [Command](Command)
- [Mediator](Mediator)
- [Factory](Factory)
- [Builder](Builder)
- [Prototype](Prototype)
