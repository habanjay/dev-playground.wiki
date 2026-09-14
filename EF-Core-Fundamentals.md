# 🗄️ EF Core Fundamentals

![C#](https://img.shields.io/badge/C%23-12%2B-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![Category](https://img.shields.io/badge/Category-Data%20and%20Persistence-0B7285)

![EF Core data access flow](assets/ef-core-overview.svg)

## 📌 Intent

Entity Framework Core (EF Core) is a cross-platform object-relational mapper for .NET. It allows application code to work with domain entities and LINQ while a database provider translates those operations into database-specific commands.

The fundamentals are built around four responsibilities:

- **Modeling:** Describe entities, relationships, keys, and constraints.
- **Querying:** Compose LINQ expressions and let EF Core translate them into SQL.
- **Tracking and persistence:** Detect entity changes and write them with `SaveChangesAsync`.
- **Schema evolution:** Capture model changes in migrations and deploy them deliberately.

EF Core reduces repetitive data-access code, but it does not replace database design. Query shape, indexes, transaction boundaries, concurrency, and provider behavior still need explicit engineering decisions.

## 🛒 Real-World Scenario: E-Commerce Checkout

An online retailer needs to process a checkout request that loads a cart, validates inventory and prices, creates an order, and reduces stock. The operation should either complete consistently or leave the cart and inventory unchanged.

An application service can use one scoped `StoreContext` to coordinate this workflow:

- read only the product fields needed for validation;
- create an order and its line items;
- update inventory entities tracked by the context;
- save the changes as one unit of work;
- use an explicit transaction when the workflow spans additional database operations.

The service owns business rules such as promotion eligibility and stock policy. EF Core owns the mapping between the object model and database commands.

## 🧱 Core Building Blocks

- **Entity:** A .NET type with a key that EF Core maps to persistent data.
- **`DbContext`:** A short-lived session that builds the model, tracks entities, and coordinates queries and saves.
- **`DbSet<TEntity>`:** A queryable entry point for an entity type.
- **Provider:** A package that translates EF Core operations for SQL Server, PostgreSQL, SQLite, Cosmos DB, or another supported store.
- **Migrations:** Versioned model changes that can generate SQL scripts or update a database.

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

Conventions recognize common key and relationship names. Use Fluent API configuration when the domain model and database schema need to differ.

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

## 🔗 Relationships and Constraints

EF Core can infer many relationships from navigation properties and foreign-key naming conventions. Configure the relationship explicitly when the database contract, delete behavior, or requiredness matters.

```csharp
public sealed class Order
{
    public int Id { get; set; }
    public int CustomerId { get; set; }
    public Customer Customer { get; set; } = null!;
    public ICollection<OrderLine> Lines { get; set; } = [];
}

public sealed class OrderLine
{
    public int Id { get; set; }
    public int OrderId { get; set; }
    public int ProductId { get; set; }
    public int Quantity { get; set; }
}

protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Order>()
        .HasMany(order => order.Lines)
        .WithOne()
        .HasForeignKey(line => line.OrderId)
        .OnDelete(DeleteBehavior.Cascade);

    modelBuilder.Entity<OrderLine>()
        .Property(line => line.Quantity)
        .IsRequired();
}
```

Use cascade delete only when the dependent rows have no independent business meaning. For shared records such as customers or products, a restricted delete or a soft-delete policy is usually safer.

Register the context through dependency injection and keep the connection string outside the model. A web application commonly uses one context per request:

```csharp
builder.Services.AddDbContext<StoreContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("Store"),
        sql => sql.EnableRetryOnFailure()));
```

## 🔎 Querying with LINQ

LINQ queries remain composable until an execution method such as `ToListAsync`, `SingleAsync`, or `FirstOrDefaultAsync` is called. Values supplied by the application are parameterized by the provider.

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

Use `AsNoTracking` for read-only results. Prefer projection and pagination over loading a complete entity graph when the caller needs only a list view.

Common query operators map naturally to database operations:

```csharp
var order = await context.Orders
    .Include(item => item.Lines)
    .SingleOrDefaultAsync(item => item.Id == orderId, cancellationToken);

var hasAvailableStock = await context.Products
    .AnyAsync(item => item.Id == productId && item.StockQuantity >= quantity,
        cancellationToken);

var totalProducts = await context.Products
    .CountAsync(cancellationToken);
```

`Include` loads related entities into the result graph. Use it when the caller needs those objects; use a projection when the caller needs a smaller response.

## 💾 Tracking and Saving

The change tracker records states such as `Added`, `Modified`, `Deleted`, and `Unchanged`. When `SaveChangesAsync` runs, EF Core generates the corresponding commands, sends them through the provider, and updates generated keys on the in-memory entities.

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

For disconnected applications, attach entities deliberately and set their intended state. Do not use bulk operations such as `ExecuteUpdate` or `ExecuteDelete` on entities that the same context is already tracking; the change tracker will not know about those database changes.

Adding, updating, and deleting follow the same pattern: change the context state, then save once.

```csharp
var product = new Product
{
    Name = "Wireless keyboard",
    Price = 79.99m,
    StockQuantity = 25
};

context.Products.Add(product);
await context.SaveChangesAsync(cancellationToken);

product.Price = 74.99m;
context.Products.Remove(product);
await context.SaveChangesAsync(cancellationToken);
```

The generated key is available on `product` after the first save. In a real workflow, validate the entity before adding it and avoid deleting an entity merely because it is absent from an update payload.

## 🧭 Migrations and Schema Evolution

In a code-first workflow, migrations record the difference between the current model and the previous model. They should be reviewed as source code and treated as deployable database artifacts, especially when a change may remove or transform data.

```bash
dotnet ef migrations add AddProductInventory
dotnet ef migrations script --idempotent
dotnet ef database update
```

Use `database update` for controlled development environments. For production, an idempotent SQL script or an approved deployment process usually provides better visibility and rollback planning. See [Data-Persistence](Data-Persistence) for the broader schema, transaction, and deployment concerns.

Seed stable reference data with `HasData` when the values are part of the schema contract:

```csharp
modelBuilder.Entity<Product>().HasData(
    new Product
    {
        Id = 1,
        Name = "Standard delivery",
        Price = 4.99m,
        StockQuantity = 1_000
    });
```

Seed data becomes part of a migration. Use an application startup task instead when the data depends on runtime services, generated identifiers, or the current environment.

## 🧠 Practical Guidance

- Keep `DbContext` scoped to a unit of work; do not use it as a global cache.
- Prefer asynchronous query and save methods in server applications.
- Inspect generated SQL and query plans for important paths.
- Use explicit projections, filters, and pagination for list endpoints.
- Configure precision, maximum lengths, indexes, relationships, and concurrency tokens intentionally.
- Keep migrations small, reviewable, and compatible with the deployment sequence.
- Enable sensitive-data logging only in controlled development environments.
- Use repositories or query services only when they add a meaningful application boundary; avoid wrapping every `DbSet` with a redundant abstraction.

## ✅ Summary

EF Core connects .NET models to persistent data through `DbContext`, LINQ, a provider, change tracking, and migrations. Conventions make common cases productive, while Fluent API configuration, transactions, raw SQL, interceptors, and provider features support more demanding systems. The most reliable designs keep EF Core inside a deliberate data-access boundary and make query, lifecycle, and schema decisions visible.

## 🔗 Related Pages

- [EF Core Overview](EF-Core-Overview)
- [Data Persistence](Data-Persistence)
- [Data Access Patterns](Data-Access)
- [LINQ in C#](LINQ)
- [ASP.NET Core](ASP.NET-Core)
- [Testing and Quality](Testing-Quality)
- [Performance](Performance)
- [Cloud Deployment](Cloud-Deployment)
