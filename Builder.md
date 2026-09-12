![C#](https://img.shields.io/badge/C%23-12%2B-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![Pattern](https://img.shields.io/badge/Pattern-Builder-0B7285)

The Builder pattern separates the construction of a complex object from its representation so that the same construction process can create different representations.

---

## ✅ When to Use

- A product is assembled from many parts or sections.
- You want to avoid a constructor that takes too many arguments.
- You need different representations of the same object-building process.
- You want to control the sequence of object creation clearly.

## ⚠️ When Not to Use

- The object is simple and can be created directly.
- A factory or dependency injection strategy is a better fit.
- The extra builder, director, and product classes add unnecessary complexity.

---

## 🧱 Pattern Structure

```text
Director --> Builder Interface --> Concrete Builder --> Product
```

- `Builder` defines the build steps.
- `ConcreteBuilder` assembles the object.
- `Director` controls the order of the steps.
- `Product` is the final complex object.

## 💻 C# Example

```csharp
public class Order
{
    public string Customer { get; set; } = string.Empty;
    public string ShippingAddress { get; set; } = string.Empty;
    public decimal Total { get; set; }
    public List<string> Items { get; set; } = new();
}

public interface IOrderBuilder
{
    IOrderBuilder AddCustomer(string customer);
    IOrderBuilder AddShippingAddress(string address);
    IOrderBuilder AddItem(string item);
    IOrderBuilder AddTotal(decimal total);
    Order Build();
}

public class OnlineOrderBuilder : IOrderBuilder
{
    private readonly Order _order = new();

    public IOrderBuilder AddCustomer(string customer)
    {
        _order.Customer = customer;
        return this;
    }

    public IOrderBuilder AddShippingAddress(string address)
    {
        _order.ShippingAddress = address;
        return this;
    }

    public IOrderBuilder AddItem(string item)
    {
        _order.Items.Add(item);
        return this;
    }

    public IOrderBuilder AddTotal(decimal total)
    {
        _order.Total = total;
        return this;
    }

    public Order Build()
    {
        return _order;
    }
}
```

## 🌍 Real-World Scenario

A commerce application needs to create an order confirmation object for different channels:

- A web order created in a browser
- A mobile order created from an app
- A support agent order created inside an internal admin system

Each channel supplies the same order data, but the order object must be assembled in a controlled sequence: customer, shipping address, line items, and final total.

The Builder pattern keeps that construction sequence separate from the final `Order` object and allows the same build process to produce different product representations safely.

## 🗺️ Class Diagram

```mermaid
classDiagram
class Order {
    +string Customer
    +string ShippingAddress
    +decimal Total
    +List<string> Items
}

class IOrderBuilder {
    <<interface>>
    +AddCustomer(string)
    +AddShippingAddress(string)
    +AddItem(string)
    +AddTotal(decimal)
    +Build() Order
}

class OnlineOrderBuilder {
    +AddCustomer(string)
    +AddShippingAddress(string)
    +AddItem(string)
    +AddTotal(decimal)
    +Build() Order
}

IOrderBuilder <|.. OnlineOrderBuilder
OnlineOrderBuilder --> Order
```

## 📌 Key Points

- The Builder pattern promotes separation of concerns.
- Construction logic stays in the concrete builder instead of the domain object.
- The director or caller decides the order of the build steps.
- Different builders can produce different object representations without changing the creation process.

## 🔗 Related Patterns

- **Factory Method**: chooses which family of objects to produce.
- **Abstract Factory**: creates related objects as a group.
- **Prototype**: clones an existing object rather than building one step by step.
