# 🏭 Abstract Factory Pattern

Related: [Factory](Factory) · [Flyweight](Flyweight) · [Creational Patterns](Creational-Patterns) · [Design Patterns](Design-Patterns)

The abstract factory pattern creates a family of related products through one interface. Instead of selecting just one object, the client asks a factory for a consistent set of objects that belong together.

## 🌍 Real-World Example

In an e-commerce system, a purchase flow may need three related objects together:

- a shipping provider
- an invoice generator
- an order summary generator

Each country or market can provide a different product family that must stay compatible.

![Abstract Factory Diagram](assets/abstract-factory-purchase-family.svg)

```csharp
public interface IShippingProvider
{
    string GenerateShippingLabel(string orderId);
}

public interface IInvoice
{
    byte[] CreateInvoice(Order order);
}

public interface IOrderSummary
{
    string CreateSummary(Order order);
}

public interface IPurchaseProviderFactory
{
    IShippingProvider CreateShippingProvider(Order order);
    IInvoice CreateInvoice(Order order);
    IOrderSummary CreateSummary(Order order);
}
```

```csharp
public class SwedenPurchaseProviderFactory : IPurchaseProviderFactory
{
    public IShippingProvider CreateShippingProvider(Order order)
        => new SwedenShippingProvider();

    public IInvoice CreateInvoice(Order order)
        => new SwedenInvoice();

    public IOrderSummary CreateSummary(Order order)
        => new EmailOrderSummary();
}

public class AustraliaPurchaseProviderFactory : IPurchaseProviderFactory
{
    public IShippingProvider CreateShippingProvider(Order order)
        => new AustraliaShippingProvider();

    public IInvoice CreateInvoice(Order order)
        => new GstInvoice();

    public IOrderSummary CreateSummary(Order order)
        => new CsvOrderSummary();
}
```

The client can depend on the interface and remain independent from the concrete family:

```csharp
public class ShoppingCart
{
    private readonly IPurchaseProviderFactory _factory;

    public ShoppingCart(IPurchaseProviderFactory factory)
    {
        _factory = factory;
    }

    public void FinalizeOrder(Order order)
    {
        var shippingProvider = _factory.CreateShippingProvider(order);
        var invoice = _factory.CreateInvoice(order);
        var summary = _factory.CreateSummary(order);

        shippingProvider.GenerateShippingLabel(order.Id);
        invoice.CreateInvoice(order);
        summary.CreateSummary(order);
    }
}
```

---

## ✨ Why the Pattern Helps

The abstract factory pattern helps by:

- returning a consistent family of related objects
- hiding concrete product families behind one interface
- allowing the application to switch regional or business implementations cleanly
- keeping the client focused on high-level behavior instead of product details

---

## 🧩 Difference from Factory Method

The factory method pattern creates one product through a creator hierarchy.

The abstract factory pattern creates multiple related products through one shared factory contract.

Use an abstract factory when the application must work with a complete product family, not just one object type.

---

## ✅ When to Use It

Use the abstract factory pattern when:

- your code needs several related objects together
- the product family changes by country, market, platform, or environment
- you want to keep families of implementations consistent
- you need to preserve decoupling between consumer code and concrete classes

---

## 📌 Summary

The abstract factory pattern provides a common interface for constructing a family of related objects without binding the client to their concrete classes. This is ideal for e-commerce flows where shipping, invoicing, and order summary generation must work together as a coherent product family.
