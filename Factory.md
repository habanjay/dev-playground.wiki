# 🏭 Factory Pattern

Related: [Abstract Factory](Abstract-Factory) · [Flyweight](Flyweight) · [Creational Patterns](Creational-Patterns) · [Design Patterns](Design-Patterns)

The factory pattern is a creational pattern that moves object creation into a separate creator so a client can depend on an abstraction instead of a concrete implementation.

## 🌍 Real-World Example

Consider an e-commerce checkout flow. A `ShoppingCart` needs a shipping strategy for an order, but it should not know the internal setup required for each shipping provider.

Instead of placing country and provider-specific creation code inside the cart, the application asks a factory to return a `ShippingProvider`.

![Shipping Factory Diagram](assets/factory-pattern-shipping.svg)

```csharp
public interface IShippingProvider
{
    string GenerateShippingLabel(string orderId);
}

public class SwedenShippingProvider : IShippingProvider
{
    public string GenerateShippingLabel(string orderId) => $"SE-{orderId}";
}

public class AustraliaShippingProvider : IShippingProvider
{
    public string GenerateShippingLabel(string orderId) => $"AU-{orderId}";
}

public class GlobalExpressShippingProvider : IShippingProvider
{
    public string GenerateShippingLabel(string orderId) => $"EXPRESS-{orderId}";
}
```

A simple factory can select the correct provider:

```csharp
public static class ShippingProviderFactory
{
    public static IShippingProvider CreateShippingProvider(string country)
    {
        return country switch
        {
            "SE" => new SwedenShippingProvider(),
            "AU" => new AustraliaShippingProvider(),
            _ => new GlobalExpressShippingProvider()
        };
    }
}
```

The `ShoppingCart` now works with the interface and delegates creation:

```csharp
var provider = ShippingProviderFactory.CreateShippingProvider(order.SenderCountry);
var label = provider.GenerateShippingLabel(order.Id);
```

This keeps the cart focused on order completion while the factory hides the country-specific shipping rules.

---

## ✨ Why the Pattern Helps

The factory pattern helps by:

- separating the calling code from object construction details
- removing duplicated conditional logic for choosing implementations
- making the system easier to extend when adding more providers
- producing cleaner, more testable software designs

---

## 🧩 Variants

### ⚙️ Simple Factory

A single factory class decides which product to return based on input.

### 🏗️ Factory Method

An abstract creator exposes a factory method. Concrete creators decide which product to build.

## ✅ When to Use It

Use the factory pattern when:

- the client should not know the concrete object type
- object creation is repeated across many locations
- product selection depends on country, rules, configuration, or environment
- you want to add new implementations without changing consumer code

---

## 📌 Summary

The factory pattern separates object creation from the code that consumes the object. In a real application, that means a checkout process can request a shipping provider through a factory instead of wiring in all country-specific implementation details directly.

That separation makes the system more reusable, maintainable, and extensible.
