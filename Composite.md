# 🌳 Composite Pattern

![Composite Pattern Diagram](assets/composite-pattern.svg)

![C#](https://img.shields.io/badge/C%23-12%2B-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![Category](https://img.shields.io/badge/Category-Structural%20Patterns-0B7285)

## 📌 Intent

The Composite pattern composes objects into tree structures that represent part-whole hierarchies. It lets a client work with an individual object or a composition of objects through the same abstraction.

The pattern is a good fit when:

- Data naturally forms a hierarchy of parent and child objects.
- A leaf and a container should expose the same primary operation.
- Aggregated behavior can be calculated by delegating work to child components.
- Clients should not need to know how deeply a structure is nested.

## 🛒 Real-World Scenario: E-Commerce Categories

An e-commerce catalog can contain a root category such as **Home**, child categories such as **Furniture** and **Lighting**, and nested categories such as **Living Room**. A category may contain products directly, other categories, or both.

The catalog service should be able to calculate the number of products under a single product, a leaf category, or the entire catalog without branching on the concrete type. A product is a leaf; a category is a composite that delegates the count to its children.

## 🏗️ Pattern Structure

- **Component**: Defines the operation shared by leaves and composites.
- **Leaf**: Represents an individual object with no children.
- **Composite**: Stores child components and combines their results.
- **Client**: Uses the component abstraction without depending on the concrete node type.

Child-management methods usually belong on the composite rather than the component. This keeps invalid operations such as adding a child to a product out of the leaf's public API.

## 💻 C# Example

```csharp
public abstract class CatalogNode(string name)
{
    public string Name { get; } = name;

    public abstract int CountProducts();
}

public sealed class Product(string name) : CatalogNode(name)
{
    public override int CountProducts() => 1;
}

public sealed class Category(string name) : CatalogNode(name)
{
    private readonly List<CatalogNode> _children = [];

    public void Add(CatalogNode child) => _children.Add(child);

    public bool Remove(CatalogNode child) => _children.Remove(child);

    public override int CountProducts()
        => _children.Sum(child => child.CountProducts());
}

var home = new Category("Home");
var furniture = new Category("Furniture");
var livingRoom = new Category("Living Room");

livingRoom.Add(new Product("Sofa"));
livingRoom.Add(new Product("Coffee Table"));
furniture.Add(livingRoom);
furniture.Add(new Product("Bookshelf"));
home.Add(furniture);
home.Add(new Product("Desk Lamp"));

Console.WriteLine(home.CountProducts()); // 4
Console.WriteLine(livingRoom.CountProducts()); // 2
```

The client invokes `CountProducts` on any node. The category implementation recursively asks each child for its count, so nested categories require no special handling in the client code.

## ⚙️ Practical Explanation

The recursive operation is the key part of the pattern. A leaf returns its own value, while a composite combines the values returned by its children. The same design works for totals, validation results, permissions, rendering, storage size, or any other operation that can be aggregated across a hierarchy.

Keep the component contract focused on operations that make sense for every node. If a leaf must implement `Add` and `Remove` only to throw `NotSupportedException`, the hierarchy is exposing an operation that is not truly common. Put those methods on the composite unless uniform child management is more important than compile-time clarity.

For large trees, traversal can be recursive when depth is controlled. An explicit stack or queue is a better choice when input depth is untrusted or when breadth-first and iterative processing are required. The [Iterator](Iterator) pattern can provide a reusable traversal boundary, while [Visitor](Visitor) can keep several operations outside the node classes.

## ✅ Use Cases

- Product catalogs and nested categories.
- File systems containing directories and files.
- UI controls containing panels and child controls.
- Drawing applications containing groups and primitive shapes.
- XML, JSON, or expression trees.
- Organization charts and nested departments.

## ⚖️ Benefits and Trade-Offs

Benefits:

- Simplifies clients by hiding the difference between leaves and composites.
- Supports arbitrary nesting without changing client code.
- Makes it straightforward to add new component types.
- Keeps aggregate operations close to the structure that owns them.

Trade-offs:

- A broad component abstraction can make invalid combinations easier to create.
- Composite operations can become expensive when a large subtree is recalculated repeatedly.
- Parent references, cycles, ordering, and duplicate children require explicit policies.
- Recursive implementations need a depth limit or an iterative alternative when data is untrusted.

## 🔍 Related Patterns

- [Iterator](Iterator) traverses a composite without exposing its internal collection.
- [Visitor](Visitor) adds operations over a stable object structure.
- [Decorator](Decorator) wraps one component to add behavior; Composite manages many child components.
- [Builder](Builder) can make a complex hierarchy easier to construct.
- [Interpreter](Interpreter) commonly represents expressions as a tree of leaf and composite nodes.
- [Strategy](Strategy) can select how a composite aggregates or evaluates its children.
- [Command](Command) and [Mediator](Mediator) can coordinate operations performed on a composite structure.
- [Observer](Observer) can notify consumers when a catalog or other hierarchy changes.
- [Singleton](Singleton), [Factory](Factory), [Abstract Factory](Abstract-Factory), and [Prototype](Prototype) address creation and lifecycle concerns rather than tree composition.

## 📝 Summary

The Composite pattern models part-whole hierarchies and gives clients one consistent way to work with individual objects and nested compositions. Use a focused component abstraction, keep child management on composites when possible, and choose recursive or iterative traversal based on the expected tree depth.

## 🔗 Related Pages

- [Structural Patterns](Structural-Patterns)
- [Design Patterns](Design-Patterns)
- [Iterator](Iterator)
- [Visitor](Visitor)
- [Builder](Builder)
- [Interpreter](Interpreter)
- [Strategy](Strategy)
- [Command](Command)
- [Mediator](Mediator)
- [Observer](Observer)
