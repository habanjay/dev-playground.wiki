# 🌉 Bridge Pattern

![Bridge Pattern Diagram](assets/bridge-pattern.svg)

![C#](https://img.shields.io/badge/C%23-12%2B-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![Category](https://img.shields.io/badge/Category-Structural%20Patterns-0B7285)

## 📌 Intent

The Bridge pattern separates an abstraction from its implementation so both can evolve independently. It replaces a class hierarchy that combines multiple dimensions of variation with two smaller hierarchies connected through composition.

In practical terms, the abstraction owns a reference to an implementor. Clients work with the abstraction, while the implementor supplies the variable details. This keeps the number of types closer to addition than multiplication as the system grows.

## 🍽️ Real-World Scenario: Restaurant Ordering

A restaurant ordering platform supports several menu types, such as standard, vegetarian, and seasonal menus. It also supports pricing policies such as no discount, a loyalty discount, and a promotion for employees.

A naive inheritance model would create a class for every combination: `VegetarianLoyaltyMenu`, `SeasonalEmployeeMenu`, and so on. Adding another menu or discount would multiply the number of classes and duplicate pricing rules.

The Bridge pattern keeps the two dimensions separate:

- **Abstraction**: a menu calculates the price of an order.
- **Refined abstractions**: concrete menu types provide their base prices.
- **Implementor**: a pricing policy supplies a discount.
- **Concrete implementors**: loyalty, employee, and standard pricing policies implement that contract.

The same menu can use a different pricing policy at runtime without creating another menu subclass.

## 🏗️ Pattern Structure

- **Abstraction**: Defines the high-level operation and stores an implementor.
- **Refined Abstraction**: Extends the abstraction for a particular domain variation.
- **Implementor**: Defines the lower-level contract used by the abstraction.
- **Concrete Implementor**: Provides one implementation of that contract.

## 💻 C# Example

```csharp
public interface IPricingPolicy
{
    decimal ApplyDiscount(decimal basePrice);
}

public sealed class StandardPricing : IPricingPolicy
{
    public decimal ApplyDiscount(decimal basePrice) => basePrice;
}

public sealed class LoyaltyPricing : IPricingPolicy
{
    public decimal ApplyDiscount(decimal basePrice) => basePrice * 0.9m;
}

public abstract class RestaurantMenu
{
    private readonly IPricingPolicy pricingPolicy;

    protected RestaurantMenu(IPricingPolicy pricingPolicy)
    {
        this.pricingPolicy = pricingPolicy;
    }

    public decimal CalculatePrice(decimal quantity)
        => pricingPolicy.ApplyDiscount(GetBasePrice(quantity));

    protected abstract decimal GetBasePrice(decimal quantity);
}

public sealed class StandardMenu : RestaurantMenu
{
    public StandardMenu(IPricingPolicy pricingPolicy)
        : base(pricingPolicy)
    {
    }

    protected override decimal GetBasePrice(decimal quantity)
        => quantity * 12.50m;
}

public sealed class SeasonalMenu : RestaurantMenu
{
    public SeasonalMenu(IPricingPolicy pricingPolicy)
        : base(pricingPolicy)
    {
    }

    protected override decimal GetBasePrice(decimal quantity)
        => quantity * 16.00m;
}

var menu = new SeasonalMenu(new LoyaltyPricing());
var total = menu.CalculatePrice(quantity: 2);
```

`RestaurantMenu` is the abstraction and `IPricingPolicy` is the implementor. New menus and new pricing policies can be introduced independently. A dependency-injection container can select the policy at the application composition root or the order workflow can choose it from the current customer context.

## ⚙️ Practical Explanation

Use Bridge when a type has two or more independent dimensions that are likely to change. Common examples include:

- Notification workflows separated from email, SMS, or push delivery mechanisms.
- Remote-control commands separated from televisions, audio devices, or streaming devices.
- Document operations separated from PDF, HTML, or plain-text renderers.
- Payment workflows separated from card, bank-transfer, or wallet providers.

Bridge is particularly useful when both sides need to be extended by subclassing or when the implementation must be selected at runtime. Prefer composition when a simple strategy object or interface is enough; Bridge is most valuable when the two independent hierarchies are substantial and both need room to evolve.

## ✅ Benefits

- Prevents combinatorial growth in class hierarchies.
- Allows abstractions and implementations to evolve independently.
- Hides implementation details from client code.
- Supports runtime selection of implementations.
- Encourages focused responsibilities and loose coupling.

## ⚠️ Trade-offs

- Adds an indirection that can be unnecessary for a stable, single-variation type.
- Requires careful naming so the abstraction and implementor responsibilities remain clear.
- May introduce more types than a direct implementation for small domains.

## 🔗 Related Pages

- [Structural Patterns](Structural-Patterns)
- [Adapter](Adapter)
- [Decorator](Decorator)
- [Facade](Facade)
- [Strategy](Strategy)
- [Command](Command)
- [Mediator](Mediator)
- [Factory](Factory)
- [Abstract Factory](Abstract-Factory)
- [Builder](Builder)
- [Prototype](Prototype)
- [Design Patterns](Design-Patterns)
- [Patterns and Architecture](Patterns-Architecture)
