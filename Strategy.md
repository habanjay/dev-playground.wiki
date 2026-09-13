# 🧭 Strategy Pattern

![Strategy pattern order export flow](assets/strategy-pattern-order-export.svg)

The Strategy pattern defines a family of interchangeable algorithms behind one interface. The context object depends on the abstraction, while the concrete strategy is selected independently by the caller or by an application service.

## 🛒 Real-World Scenario

Consider an e-commerce order processing system that exports an order in multiple formats. The same order can be delivered as CSV, JSON, or XML.

Instead of putting conditional export logic directly inside the `Order` type, the system can define a common strategy contract:

```csharp
public interface IExportService
{
    void Export(Order order);
}
```

Each export format becomes a different implementation:

```csharp
public class CsvExportService : IExportService
{
    public void Export(Order order)
    {
        // Write order data as CSV
    }
}

public class JsonExportService : IExportService
{
    public void Export(Order order)
    {
        // Write order data as JSON
    }
}

public class XmlExportService : IExportService
{
    public void Export(Order order)
    {
        // Write order data as XML
    }
}
```

The context object, the order itself, needs only to depend on the interface:

```csharp
public class Order
{
    public IExportService ExportService { get; set; }

    public void Export()
    {
        if (ExportService == null)
            throw new InvalidOperationException("No export strategy selected.");

        ExportService.Export(this);
    }
}
```

The client chooses the algorithm at runtime:

```csharp
var order = new Order();
order.ExportService = new JsonExportService();
order.Export();

order.ExportService = new CsvExportService();
order.Export();
```

Related behavioral reference: [Null Object](Null-Object) demonstrates how a default, contract-safe implementation can remove repeated null checks from client workflows.

## ⚙️ Why This Pattern Helps

The Strategy pattern is useful when:

- a context object needs to support several related algorithms;
- those algorithms should be swapped at runtime;
- the algorithm details should stay out of the main object;
- you want to remove long conditional branches from business code.

The design keeps the `Order` class independent from the concrete code that writes the file. It also makes testing easier because the export behavior can be replaced with a fake or mock implementation. Related behavioral references include [Mediator](Mediator) for centralizing object interaction and [Observer](Observer) for pushing state changes through subscribers. The [Visitor](Visitor) pattern complements this family by separating operations from the objects they traverse.

## ✅ Benefits

- open for extension with new export formats;
- easier to test individual algorithms;
- cleaner context object with less branching;
- loose coupling between the context and algorithm implementations.

## ⚠️ Tradeoffs

- more classes and interfaces to maintain;
- clients may need to know which strategy is appropriate;
- small problems may not justify the extra abstraction.

## 🔗 Common .NET Example

A typical .NET pattern usage is to pass an `IComparer<T>` or another interface to a method or class. This allows the caller to provide the comparison algorithm instead of hard-coding one in the object.

## 📌 Summary

The Strategy pattern separates a context object from the algorithm it needs to use. In the real-world order example, the order can be exported to CSV, JSON, or XML without the order class knowing the details of each export implementation. The result is a cleaner model, runtime flexibility, and a more maintainable design.
