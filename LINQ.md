# LINQ in C# ✨

<p align="center">
  <img src="assets/linq.svg"/>
</p>

> 📘 LINQ is a language-integrated way to query collections of data.

LINQ, or Language Integrated Query, is a set of .NET APIs that let you query collections and other data sources with a consistent syntax. It is available through the `System.Linq` namespace and works well with arrays, lists, dictionaries, XML, and database-backed queries.

LINQ removes much of the manual looping code that developers normally write when searching, ordering, projecting, grouping, or summarizing data.

## 🔍 Why use LINQ?

LINQ gives you a single programming model for working with data:

- It reduces repetitive loops and if-checks.
- It works with collections that implement `IEnumerable<T>`.
- It supports both query syntax and method syntax.
- It improves readability when the intent of a collection operation is clear.

## 🧩 Common LINQ patterns

The major operations in LINQ include:

- `Where` to filter a collection.
- `Select` to project data into a new shape.
- `OrderBy` and `OrderByDescending` to sort results.
- `First`, `FirstOrDefault`, `Single`, and `SingleOrDefault` to retrieve a specific item.
- `Take`, `Skip`, and `Distinct` to partition or remove duplicates.
- `GroupBy` to organize records into buckets.
- `Aggregate` operations such as `Count`, `Min`, `Max`, `Sum`, and `Average`.

## ⚙️ Query syntax and method syntax

LINQ supports two common styles.

Query syntax reads more like a SQL statement:

```csharp
var products = new List<Product>();

var result = from product in products
              where product.IsActive
              orderby product.Name
              select product;
```

Method syntax uses chained extension methods:

```csharp
var result = products
    .Where(product => product.IsActive)
    .OrderBy(product => product.Name)
    .ToList();
```

Both styles eventually become method calls and both are supported by the same LINQ library.

## 📊 Real-world scenario

A product team wants an internal report of active products that are near the end of a seasonal sale cycle. The goal is to identify products that are still in stock and have a high enough margin for a promotion.

```csharp
using System.Linq;

var products = new List<Product>
{
    new() { Id = 1, Name = "Trail Runner", Category = "Outdoor", Price = 140, Cost = 80, Stock = 14, IsActive = true },
    new() { Id = 2, Name = "City Pack", Category = "Outdoor", Price = 125, Cost = 75, Stock = 5, IsActive = true },
    new() { Id = 3, Name = "Desk Lamp", Category = "Home", Price = 40, Cost = 15, Stock = 2, IsActive = true },
    new() { Id = 4, Name = "Desk Chair", Category = "Office", Price = 180, Cost = 90, Stock = 0, IsActive = true }
};

var promotionCandidates = products
    .Where(p => p.IsActive && p.Stock > 0)
    .Where(p => p.Price - p.Cost > 40)
    .OrderBy(p => p.Name)
    .Select(p => new
    {
        p.Id,
        p.Name,
        p.Category,
        p.Price,
        p.Stock,
        Margin = p.Price - p.Cost
    })
    .ToList();
```

This query filters the product collection to active products with stock, removes products that do not have enough margin, orders by name, and projects the data into a simplified model for reporting.

## 🎯 Example with `FirstOrDefault`

When you need a single matching record, `FirstOrDefault` is often useful because it safely returns a default value instead of throwing an exception when nothing matches.

```csharp
var product = products
    .Where(p => p.Category == "Outdoor")
    .FirstOrDefault(p => p.Name == "Trail Runner");
```

If the product is not found, `FirstOrDefault` returns `null` for reference types or an appropriate default value for value types.

## 🧪 Microsoft try-samples reference

The Microsoft repository at <https://github.com/dotnet/try-samples/tree/main/101-linq-samples/src> organizes LINQ samples by operation area:

- `Restrictions.cs` — filtering with `Where`, `OfType`, and related predicates
- `Projections.cs` — shaping data with `Select` and `SelectMany`
- `Orderings.cs` — `OrderBy`, `OrderByDescending`, `ThenBy`, and `Reverse`
- `Groupings.cs` — `GroupBy` and grouping shape examples
- `JoinOperations.cs` — `Join`, `GroupJoin`, and related relationships
- `AggregateOperators.cs` — `Count`, `Min`, `Max`, `Sum`, and `Average`
- `ElementOperations.cs` — `First`, `Single`, `Last`, `ElementAt`, and `DefaultIfEmpty`
- `Partitions.cs` — `Take`, `Skip`, and `Chunk`
- `Quantifiers.cs` — `Any`, `All`, `Contains`
- `SetOperations.cs` — `Distinct`, `Union`, `Intersect`, and `Except`
- `SequenceOperations.cs` — `Concat`, `Zip`, and related sequence building

A small catalog of LINQ examples inspired by that structure:

```csharp
using System.Linq;

var products = new List<Product>
{
    new() { Id = 1, Name = "Trail Runner", Category = "Outdoor", Price = 140, Cost = 80, Stock = 14, Active = true },
    new() { Id = 2, Name = "City Pack", Category = "Outdoor", Price = 125, Cost = 75, Stock = 5, Active = true },
    new() { Id = 3, Name = "Desk Lamp", Category = "Home", Price = 40, Cost = 15, Stock = 2, Active = true },
    new() { Id = 4, Name = "Desk Chair", Category = "Office", Price = 180, Cost = 90, Stock = 0, Active = true }
};

var activeOutdoorProducts = products
    .Where(p => p.Active && p.Category == "Outdoor")
    .OrderBy(p => p.Price)
    .Select(p => new { p.Id, p.Name, p.Price })
    .ToList();

var highestPricedProduct = products
    .OrderByDescending(p => p.Price)
    .FirstOrDefault();

var productGroups = products
    .GroupBy(p => p.Category)
    .Select(g => new { Category = g.Key, Count = g.Count() })
    .ToList();

var productNames = products
    .Select(p => p.Name)
    .Distinct()
    .OrderBy(name => name)
    .ToList();
```

These examples mirror the categories used in the reference repository: restrictions, projections, ordering, grouping, element selection, and simple set-style operations.

## 📝 Notes

LINQ is most useful when data is stored in memory as collections, but it also works well with relational data sources through providers such as Entity Framework Core. In practice, LINQ keeps query logic close to the business rule and reduces the need for custom loops.
