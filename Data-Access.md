# 🗄️ Data Access Patterns

![Data Access Pattern Diagram](assets/data-access-patterns.svg)

## 📌 Intent

Data access patterns describe how an application isolates persistence concerns behind a clean boundary. In a typical service or web application, the domain model should not need to know whether data comes from a relational database, an object store, or a file-backed adapter. The repository pattern, unit of work pattern, and lazy loading help keep persistence choices consistent, testable, and easier to evolve. [EF Core](EF-Core-Overview) provides the DbContext, change tracking, LINQ translation, and migration capabilities often used behind these boundaries.

The major design goal is to move storage and query behavior behind a stable abstraction. That keeps controllers, services, and domain workflows focused on business intent rather than on the mechanics of every database round-trip.

For EF Core architecture, migrations, least-privilege credentials, testing boundaries, and query performance, see [EF Core Best Practices](EF-Core-Best-Practices).

## 🍽️ Real-World Scenario: E-Commerce Checkout

A regional e-commerce platform needs to process an order in a consistent workflow. During checkout, the application must:

- locate or create a customer record,
- load product inventory and validate price,
- create an order and associated line items,
- update customer contact details when a shipping address changes,
- commit the entire transaction in one unit of work.

If each part of this flow talks directly to the database context, the checkout service becomes harder to test and harder to keep consistent. A repository abstraction can hide the storage mechanics, a unit of work can coordinate the order and customer writes through one shared context, and lazy loading can defer expensive related data such as product details or customer profile data until the workflow truly needs them.

## 🧭 Repository Pattern

Repositories provide a common interface for reading and writing entities. They expose domain-friendly operations such as `Find`, `GetById`, `Add`, `Update`, and `Save`. The application code depends on the repository contract rather than on a concrete database API.

```csharp
public interface IRepository<T> where T : class
{
    T Add(T entity);
    T Update(T entity);
    T GetById(int id);
    IEnumerable<T> Find(Expression<Func<T, bool>> predicate);
    IEnumerable<T> All();
    void SaveChanges();
}
```

This keeps the service layer from knowing whether the data source is Entity Framework, a SQL implementation, or a custom storage adapter.

## 🔄 Unit of Work Pattern

The unit of work pattern coordinates multiple repositories that share the same persistence context. Instead of saving each repository change independently, the application asks the unit of work to commit once. This is especially useful when a workflow needs to update more than one aggregate as part of a single business transaction.

```csharp
public interface IUnitOfWork
{
    IRepository<Customer> Customers { get; }
    IRepository<Order> Orders { get; }
    IRepository<Product> Products { get; }
    void SaveChanges();
}
```

In the e-commerce scenario, the checkout service can place the customer lookup, product lookups, and order creation into the same unit of work and then save the transaction in one operation.

## ⏳ Lazy Loading

Lazy loading is a technique for delaying the retrieval of related data until a consumer requests it. In a large order or customer graph, a product image, customer profile, or line-item details may be expensive to query. Loading those items eagerly across a full object graph creates unnecessary work and slows the first page.

A lazy-loaded model can return an object reference, a proxy, or a value holder that fetches the dependent data only when the property is accessed. This allows the application to preserve a clean object model while keeping the cost of data retrieval proportional to the user’s actual needs.

## 🧠 Practical Explanation

A well-shaped data-access design combines three roles:

- `Repository` keeps storage operations behind a reusable interface.
- `Unit of Work` keeps repositories sharing the same transaction context and commits changes as a single business operation.
- `Lazy loading` prevents the application from pulling in every relationship and field before they are actually needed.

This arrangement improves maintainability because storage-specific behavior is centralized. It improves testability because controllers and services can depend on repository interfaces and fake or mocked implementations. It improves transaction discipline by making it easier to coordinate multiple writes through the same persistence boundary.

## 🧩 Related Concept Map

- Repository pattern: centralizes query and persistence operations.
- Unit of work: groups repository activity and saves in one transaction boundary.
- Lazy loading: postpones expensive object graph expansion until access.

The data-access story in this repository is closely connected to the broader design-pattern family and to the data-persistence and application architecture pages.
For the underlying EF Core workflow, see [EF Core Fundamentals](EF-Core-Fundamentals) and [EF Core 10](EF-Core-10).
For bulk operations, query shaping, raw SQL, tracking, and query diagnostics, see [EF Core Interactions and Performance](EF-Core-10-Interactions-and-Performance).

Related pages: [Strategy](Strategy), [Command](Command), [Observer](Observer), [Mediator](Mediator), [Specification](Specification), [State](State), [Prototype](Prototype), [Factory](Factory), [Singleton](Singleton), [Builder](Builder), [Abstract-Factory](Abstract-Factory).
