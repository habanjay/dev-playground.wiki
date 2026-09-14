# 🧩 Prototype Pattern

![Prototype Pattern Diagram](assets/prototype-pattern.svg)

## 📌 Intent

The Prototype pattern is a creational design pattern used to create new objects by copying an existing object, called a prototype. Instead of building an object from scratch, the client asks a prototype to create a clone.

This is useful when:

- Object creation is expensive or configuration-heavy.
- Concrete classes should stay hidden from client code.
- A family of similar objects needs to be created from a template.
- You want to avoid a large factory hierarchy.

## 🏗️ Pattern Structure

The pattern has three main parts:

- Prototype: an abstract base class or interface that declares a clone operation.
- Concrete Prototype: a class that implements the clone operation and returns a copy of itself.
- Client: code that requests a clone from an existing prototype.

## 🍽️ Real-World Scenario: Restaurant Ordering App

A restaurant ordering app allows customers to save favorite food orders as templates. When a customer wants to reorder, the app clones the saved order rather than recreating the whole order object manually.

For example, a customer might save a regular order:

- Customer: Ayesha
- Delivery: true
- Items: Pizza, Coke
- OrderInfo: Order ID 2345

The app can take that saved order and create a new order by copying it. If the customer later changes an ID or order details, the app must decide whether the clone should share nested reference objects or carry a fully independent copy.

## 💻 Example Model

```csharp
public abstract class FoodOrderPrototype
{
    public abstract FoodOrderPrototype ShallowCopy();
    public abstract FoodOrderPrototype DeepCopy();
    public abstract void Debug();
}

public class FoodOrder : FoodOrderPrototype
{
    public string CustomerName { get; set; }
    public bool IsDelivery { get; set; }
    public string[] OrderContents { get; set; }
    public OrderInfo Info { get; set; }

    public FoodOrder(string customerName, bool isDelivery, string[] orderContents, OrderInfo info)
    {
        CustomerName = customerName;
        IsDelivery = isDelivery;
        OrderContents = orderContents;
        Info = info;
    }

    public override FoodOrderPrototype ShallowCopy()
    {
        return (FoodOrderPrototype)this.MemberwiseClone();
    }

    public override FoodOrderPrototype DeepCopy()
    {
        var clone = (FoodOrder)ShallowCopy();
        clone.Info = new OrderInfo(Info.Id);
        return clone;
    }

    public override void Debug()
    {
        Console.WriteLine($"Customer: {CustomerName}");
        Console.WriteLine($"Delivery: {IsDelivery}");
        Console.WriteLine($"Order: {string.Join(", ", OrderContents)}");
        Console.WriteLine($"Order ID: {Info.Id}");
    }
}

public class OrderInfo
{
    public int Id { get; set; }

    public OrderInfo(int id)
    {
        Id = id;
    }
}
```

## 🔁 Shallow Copy vs Deep Copy

A shallow copy duplicates the top-level object fields. Primitive values are copied independently, but reference objects such as nested objects or arrays may still point to the same locations.

A deep copy creates a completely independent copy of the object graph. Nested objects such as `OrderInfo` are copied as new instances so that changes to the original do not affect the clone.

### Example behavior

- Shallow copy: the new order shares the nested `OrderInfo` reference.
- Deep copy: the new order gets a separate `OrderInfo` instance.

## 🗂️ Prototype Manager

A prototype manager keeps a dictionary of named prototypes. Clients can retrieve a prototype by key and then clone it when needed.

```csharp
public class PrototypeManager
{
    private readonly Dictionary<string, FoodOrderPrototype> _prototypeLibrary = new();

    public FoodOrderPrototype this[string key]
    {
        get => _prototypeLibrary[key];
        set => _prototypeLibrary[key] = value;
    }
}
```

This supports scenarios where a system needs many reusable templates, such as saved meals, personal order profiles, or default configuration objects.

## ✅ Use Cases

The Prototype pattern is often useful when:

- You need to create a family of objects without depending on concrete classes.
- You want custom object configuration to be reused as a template.
- You need to avoid factory hierarchies that mirror the product hierarchy.
- Your application uses many similar objects with small state differences.

Typical use cases include:

- Document cloning in editors.
- Reuse of order templates or configuration profiles.
- User interface components such as reusable form sections or control templates.
- Game development objects with shared attributes and variants.

## ⚠️ Consequences

Benefits:

- Hides concrete types from the client.
- Reduces subclassing and factory complexity.
- Makes object creation flexible and dynamic.

Trade-offs:

- Each concrete prototype must implement its own cloning behavior.
- Deep copy logic must be handled carefully for nested references.
- Cloning can hide complexity if object graphs are large.

## 📝 Summary

The Prototype pattern uses an existing object as a template and creates new objects by cloning it. A shallow copy duplicates object shape and primitive values but shares references. A deep copy duplicates nested object graphs as well. In real applications, the pattern is useful for reusable templates, configuration objects, and dynamic object creation.

## 🔗 Related Pages

- [Creational Patterns](Creational-Patterns)
- [Flyweight](Flyweight)
- [Singleton](Singleton)
- [Builder](Builder)
- [Design Patterns](Design-Patterns)
- [Patterns and Architecture](Patterns-Architecture)

