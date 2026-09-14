# 🧠 Rules Engine Pattern

![Rules Engine pattern diagram](assets/rules-engine-pattern.svg)

![C#](https://img.shields.io/badge/C%23-12%2B-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![Category](https://img.shields.io/badge/Category-Behavioral%20Patterns-0B7285)

## 📌 Intent

The Rules Engine pattern separates a growing set of business conditions into small, independently testable rule objects. A rules engine evaluates those rules against a context and combines their results according to an explicit policy.

This pattern is useful when a method is accumulating conditional branches for promotions, eligibility, scoring, validation, or workflow decisions. It supports the Open/Closed Principle by allowing a new rule to be added as a class instead of extending one increasingly fragile method.

## 🛒 Real-World Scenario: E-Commerce Checkout Discounts

An online retailer applies several checkout discounts. A first order receives 15%, a loyalty membership receives 5%, and a weekend promotion receives 10%. Some promotions can be combined, while a campaign may also impose a maximum discount.

Keeping every condition in `CheckoutDiscountCalculator` makes the method harder to review and test as campaigns change. Each business policy can instead become a rule with one responsibility. The engine evaluates all rules and applies the checkout policy, such as summing contributions and capping the final result at 25%.

## 💻 Code Example

```csharp
public sealed record CheckoutContext(
    bool IsFirstOrder,
    bool HasLoyaltyMembership,
    bool IsWeekend,
    decimal OrderTotal);

public interface IDiscountRule
{
    decimal Evaluate(CheckoutContext context);
}

public sealed class FirstOrderRule : IDiscountRule
{
    public decimal Evaluate(CheckoutContext context)
        => context.IsFirstOrder ? 0.15m : 0m;
}

public sealed class LoyaltyRule : IDiscountRule
{
    public decimal Evaluate(CheckoutContext context)
        => context.HasLoyaltyMembership && context.OrderTotal >= 50m
            ? 0.05m
            : 0m;
}

public sealed class WeekendPromotionRule : IDiscountRule
{
    public decimal Evaluate(CheckoutContext context)
        => context.IsWeekend ? 0.10m : 0m;
}

public sealed class DiscountEngine(IEnumerable<IDiscountRule> rules)
{
    public decimal Calculate(CheckoutContext context)
    {
        var discount = rules.Sum(rule => rule.Evaluate(context));
        return Math.Min(discount, 0.25m);
    }
}
```

The application composes the rules through dependency injection:

```csharp
services.AddScoped<IDiscountRule, FirstOrderRule>();
services.AddScoped<IDiscountRule, LoyaltyRule>();
services.AddScoped<IDiscountRule, WeekendPromotionRule>();
services.AddScoped<DiscountEngine>();
```

## 🧭 Practical Explanation

The pattern has three collaborators:

- **Context:** the facts needed to evaluate a decision, such as the checkout request.
- **Rule:** a focused object that evaluates one condition and returns a result.
- **Engine:** the coordinator that evaluates the rule collection and applies the aggregation policy.

The aggregation policy is part of the design, not an implementation detail. Common choices include:

- evaluate every rule and sum, merge, or otherwise aggregate the results;
- select the maximum or minimum result;
- stop after the first matching rule;
- evaluate rules in priority order and allow an override rule to short-circuit processing.

Rules should generally be stateless and free of side effects. If a rule changes the context, later rules may depend on execution order and the engine must document or enforce that order. For rules that answer a reusable boolean question, the [Specification](Specification) pattern may be a better fit. [Strategy](Strategy) is a useful alternative when the application selects one complete algorithm rather than evaluates a collection of policies.

## ✅ Benefits

- Keeps individual business rules small and independently testable.
- Makes new conditions additive instead of requiring edits to a large conditional method.
- Makes rule composition and aggregation explicit.
- Works naturally with dependency injection and feature-specific rule sets.

## ⚠️ Tradeoffs

- Adds types and registration overhead for simple logic.
- Requires a clear policy for conflicts, ordering, and aggregation.
- Reflection-based discovery can obscure dependencies and complicate startup failures.
- Rules that have side effects can create difficult-to-debug ordering dependencies.

## 🔗 Related Pages

- [Behavioral Patterns](Behavioral-Patterns)
- [Specification](Specification)
- [Strategy](Strategy)
- [Command](Command)
- [Mediator](Mediator)
- [Chain of Responsibility](Chain-of-Responsibility)
- [State](State)

## 📝 Summary

The Rules Engine pattern turns conditional business logic into a collection of focused rule objects and gives a dedicated engine responsibility for evaluating and combining them. It is a practical choice for changing policy-heavy workflows where the rule set is expected to grow and each rule can remain independently understandable.
