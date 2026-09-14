![C#](https://img.shields.io/badge/C%23-12%2B-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![Category](https://img.shields.io/badge/Category-Behavioral%20Patterns-0B7285)

# 🚶 Iterator Pattern

![Iterator Pattern Diagram](assets/iterator-pattern.svg)

## 📌 Intent

The Iterator pattern provides sequential access to the elements of an aggregate object without exposing its internal representation. Traversal logic lives in an iterator, allowing the same collection to support different traversal policies without growing a collection-specific API.

In .NET, `IEnumerable<T>` and `IEnumerator<T>` provide the standard implementation of this idea. A custom iterator is useful when traversal involves domain rules, multiple data sources, lazy loading, or a structure more complex than a list.

## 🏗️ Pattern Structure

- **Aggregate:** Defines a way to create an iterator.
- **Concrete Aggregate:** Owns the collection or data structure being traversed.
- **Iterator:** Defines operations for moving through the aggregate.
- **Concrete Iterator:** Stores traversal state and applies the traversal policy.

## 🍽️ Real-World Scenario: Restaurant Order Queue

A restaurant operations service stores incoming orders by kitchen station. The kitchen display should show orders in preparation order, while a reporting view may need to traverse them by table number or priority. The order queue should not expose its storage structure or force every caller to know how orders are sorted.

An iterator gives each consumer an independent position and keeps the ordering rule outside the queue. A kitchen iterator can return the oldest uncompleted orders first, while another iterator can expose only urgent orders.

## 💻 C# Example

```csharp
public sealed record KitchenOrder(int Number, int Table, bool IsUrgent);

public interface IOrderIterator
{
    KitchenOrder? Current { get; }
    bool IsDone { get; }
    KitchenOrder? First();
    KitchenOrder? Next();
}

public interface IOrderQueue
{
    IOrderIterator CreateIterator();
}

public sealed class OrderQueue : IOrderQueue
{
    private readonly List<KitchenOrder> _orders = [];

    public void Enqueue(KitchenOrder order) => _orders.Add(order);

    public IOrderIterator CreateIterator() => new KitchenOrderIterator(_orders);
}

public sealed class KitchenOrderIterator : IOrderIterator
{
    private readonly List<KitchenOrder> _pendingOrders;
    private int _position = -1;

    public KitchenOrderIterator(IReadOnlyList<KitchenOrder> orders)
    {
        _pendingOrders = orders
            .Where(order => !order.IsUrgent)
            .Concat(orders.Where(order => order.IsUrgent))
            .ToList();
    }

    public KitchenOrder? Current => !IsDone ? _pendingOrders[_position] : null;

    public bool IsDone => _position >= _pendingOrders.Count - 1;

    public KitchenOrder? First()
    {
        _position = 0;
        return Current;
    }

    public KitchenOrder? Next()
    {
        if (!IsDone)
        {
            _position++;
        }

        return Current;
    }
}

var queue = new OrderQueue();
queue.Enqueue(new KitchenOrder(101, 4, false));
queue.Enqueue(new KitchenOrder(102, 2, true));

var iterator = queue.CreateIterator();
for (var order = iterator.First(); order is not null; order = iterator.Next())
{
    Console.WriteLine($"Prepare order {order.Number} for table {order.Table}");
}
```

The queue controls storage and creation of the iterator. The iterator controls the current position and the kitchen-specific traversal policy. Two iterators created from the same queue can advance independently.

## 🔍 Practical Guidance

Use the built-in `foreach` and LINQ APIs for ordinary collection traversal. Introduce a custom iterator when the traversal itself is a meaningful domain operation, such as walking a tree, streaming paged data, filtering a workflow, or applying a stable ordering policy.

Keep iterator state local to the iterator instance. Decide how the iterator behaves if the aggregate changes during traversal, and document whether enumeration is eager, lazy, repeatable, or single-use. For public .NET APIs, implementing `IEnumerable<T>` is usually more idiomatic than exposing `First` and `Next` methods directly.

## ✅ Use Cases

- Traversing trees, graphs, or other nested structures.
- Reading large query results or paged service responses without loading everything at once.
- Providing several views of the same collection, such as priority order and insertion order.
- Encapsulating filtering and navigation rules so they are not duplicated across clients.
- Iterating over document nodes, inventory records, or workflow steps.

## ⚠️ Consequences

Benefits:

- Hides the aggregate's internal representation.
- Keeps traversal responsibilities separate from collection responsibilities.
- Supports multiple independent traversals and traversal policies.
- Makes client code depend on a stable iteration contract.

Trade-offs:

- A custom iterator can be unnecessary for simple lists and arrays.
- Iterator behavior must be defined when the underlying aggregate changes.
- Lazy iterators may hold resources or defer failures until enumeration.
- Complex traversal state can be harder to debug than a direct loop.

## 🔗 Related Pages

- [Behavioral Patterns](Behavioral-Patterns)
- [Strategy](Strategy)
- [Command](Command)
- [Mediator](Mediator)
- [Visitor](Visitor)
- [Memento](Memento)
- [Data Access Patterns](Data-Access)
