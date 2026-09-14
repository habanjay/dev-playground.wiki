![C#](https://img.shields.io/badge/C%23-12%2B-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![Category](https://img.shields.io/badge/Category-Structural%20Patterns-0B7285)

# 🪶 Flyweight Pattern

![Flyweight Pattern Diagram](assets/flyweight-pattern.svg)

## 📌 Intent

The Flyweight pattern is a structural design pattern that reduces memory usage by sharing common, immutable state between many fine-grained objects. Data that is independent of a particular use is stored as **intrinsic state** in a shared flyweight. Context-specific data is supplied as **extrinsic state** when the flyweight is used.

The pattern is a good fit when:

- An application creates a very large number of similar objects.
- Most of each object's data can be shared.
- Object identity is less important than the data and behavior being represented.
- Lookup and extrinsic-state coordination cost less than storing every object independently.

## 🛒 Real-World Scenario: E-Commerce Product Catalog

An e-commerce catalog may display millions of product listings, but many listings reuse the same product definition. A product definition can contain immutable data such as the SKU, display name, brand, category, and image key. The listing itself supplies extrinsic data such as seller, warehouse, price, stock level, and promotional state.

Instead of embedding the full product definition in every listing, a `ProductFlyweightFactory` stores one shared flyweight per SKU. Each listing keeps a reference to that shared object and passes its own pricing and availability context when it is rendered. A catalog with many listings for the same product therefore reuses the expensive, unchanged metadata without making price or inventory state global.

## 🧱 Pattern Structure

- **Flyweight**: Defines the operation that accepts extrinsic state.
- **Concrete Flyweight**: Stores immutable intrinsic state and implements the flyweight operation.
- **Flyweight Factory**: Creates, caches, and returns shared flyweights by a stable key.
- **Client**: Stores or computes extrinsic state and coordinates each use of a flyweight.
- **Unshared Concrete Flyweight**: Optionally implements the same contract when an object has context-specific state that cannot be shared.

## 💻 C# Example

```csharp
public sealed record ProductDefinition(
    string Sku,
    string Name,
    string Brand,
    string ImageKey);

public interface IProductFlyweight
{
    ProductDefinition Definition { get; }
    void Render(ProductListingContext context);
}

public sealed class ProductFlyweight(ProductDefinition definition) : IProductFlyweight
{
    public ProductDefinition Definition { get; } = definition;

    public void Render(ProductListingContext context)
    {
        Console.WriteLine(
            $"{Definition.Name} | {context.Currency}{context.Price:0.00} | " +
            $"{context.StockQuantity} in stock | seller: {context.Seller}");
    }
}

public sealed record ProductListingContext(
    string Seller,
    decimal Price,
    string Currency,
    int StockQuantity);

public sealed class ProductFlyweightFactory
{
    private readonly Dictionary<string, IProductFlyweight> _cache = new();

    public IProductFlyweight Get(string sku)
    {
        if (_cache.TryGetValue(sku, out var flyweight))
        {
            return flyweight;
        }

        var definition = ProductCatalog.GetDefinition(sku);
        flyweight = new ProductFlyweight(definition);
        _cache.Add(sku, flyweight);
        return flyweight;
    }
}
```

The factory owns the cache, so client code does not need to know whether a product definition is newly created or reused. The listing context remains outside the flyweight because price, seller, and stock can differ for every listing and can change over time.

## 🔄 Intrinsic and Extrinsic State

| State | Example | Ownership | Sharing rule |
| --- | --- | --- | --- |
| Intrinsic | SKU, name, brand, image key | Flyweight | Immutable and shared |
| Extrinsic | Seller, price, currency, stock | Client or listing | Supplied per use |

Do not place mutable listing data on `ProductFlyweight`. A shared flyweight may be used by several requests at the same time, so mutating it for one listing would leak that listing's state into every other use.

## 🧩 Unshared Flyweights

The flyweight contract does not require every implementation to be shared. An unshared implementation can represent a larger object that owns unique context while composing shared flyweights. For example, a `ProductCollection` could own a category position and a list of product flyweights, then delegate rendering to those products. This preserves a common client-facing contract while sharing only the state that is actually reusable.

Use this variation carefully: unshared objects do not provide the memory savings of cached concrete flyweights themselves.

## ✅ Practical Guidance

Use the Flyweight pattern when repeated immutable data dominates the memory footprint. A dictionary or concurrent cache is usually the natural factory implementation, depending on whether the factory is accessed by multiple threads.

Consider these trade-offs before introducing it:

- **Memory**: Shared intrinsic state can significantly reduce allocation and duplication.
- **CPU and lookup cost**: Clients must find a flyweight and supply extrinsic state on each use.
- **Concurrency**: Shared instances must be immutable or safely synchronized.
- **Identity**: Two requests may receive the same reference, so reference identity must not represent a unique business entity.
- **Complexity**: Separating intrinsic and extrinsic state adds a coordination boundary to the model.

The pattern is commonly useful for document characters, game-world assets, product metadata, parsed tokens, and cached media descriptors. It is usually unnecessary for a small object graph or when every instance has mostly unique mutable state.

## 📝 Summary

The Flyweight pattern stores reusable intrinsic state once and receives extrinsic state from the client at the point of use. A factory manages the shared instances, while clients retain context-specific data. This can reduce memory pressure in large collections, provided the shared state is immutable and object identity is not a requirement.

## 🔗 Related Pages

- [Structural Patterns](Structural-Patterns)
- [Factory](Factory)
- [Prototype](Prototype)
- [Strategy](Strategy)
- [Command](Command)
- [Observer](Observer)
- [Mediator](Mediator)
- [Design Patterns](Design-Patterns)
- [Patterns and Architecture](Patterns-Architecture)