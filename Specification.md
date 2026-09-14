# 🧾 Specification Pattern

![Specification Pattern Diagram](assets/specification-pattern.svg)

## 📌 Intent

The Specification pattern captures a single business rule or query predicate as a reusable object. Instead of copying the same condition across repositories, validators, and workflow services, the pattern turns that rule into a named unit of domain knowledge that can be evaluated in memory, translated into a query, or combined with other rules.

This pattern is useful when an organization needs the same rule in several places:

- a repository must return only records that match a product eligibility policy;
- an application service must validate an incoming request before placing an order;
- the business team wants to express combinations such as "eligible for discount and available for delivery."

The important idea is that the specification becomes a clear expression of domain intent rather than a loose collection of conditionals scattered across the codebase.

## 🍽️ Real-World Scenario: E-Commerce Checkout Eligibility

A digital commerce platform manages customer checkout for a grocery and household goods storefront. The business team needs a reusable way to describe an order line as eligible for promotion, valid for shipment, and safe to create from a persisted product catalog.

The product team maintains several business rules:

- a product is available for the "Kids Essentials" bundle only when the item is marked as child-safe;
- an item can be shipped to a customer only when the warehouse inventory is available;
- a discount rule should apply only when a customer has an active loyalty status and the order total is over a threshold.

Without a specification model, these conditions are likely duplicated in repository filtering code, API validation code, and domain services. That creates an expensive maintenance problem when the policy changes. A specification object named `KidsBundleEligibilitySpecification` or `WarehouseAvailabilitySpecification` makes the rule explicit and reusable.

## 💻 Code Example

The pattern is often implemented with a reusable type and an expression-backed rule model.

```csharp
public abstract class Specification<T>
{
    public abstract Expression<Func<T, bool>> ToExpression();

    public bool IsSatisfiedBy(T item)
    {
        return ToExpression().Compile()(item);
    }

    public Specification<T> And(Specification<T> other)
    {
        return new AndSpecification<T>(this, other);
    }

    public Specification<T> Or(Specification<T> other)
    {
        return new OrSpecification<T>(this, other);
    }

    public Specification<T> Not()
    {
        return new NotSpecification<T>(this);
    }
}

public sealed class InventoryAvailableSpecification : Specification<OrderLine>
{
    public override Expression<Func<OrderLine, bool>> ToExpression()
    {
        return order => order.QuantityOnHand > 0;
    }
}
```

The specification remains a domain concept. The repository can translate the expression into SQL while the service can compile the same expression into a predicate for in-memory validation. That separation allows a single rule to serve more than one execution model.

## 🧭 Practical Explanation

Specifications are best understood as objects that answer a specific question about a domain entity:

- Does this customer qualify for a loyalty discount?
- Is this product eligible for the current catalog selection?
- Does this order match the rules for a no-contact delivery?

This design reduces duplication because the business rule is placed in one class with one clear statement of intent. The repository, service layer, and UI validation can all call the same specification instead of rebuilding the rule in each code path.

The combination operators are an important part of the pattern. The usual operations are:

- `And` for rules that must all be satisfied;
- `Or` for alternatives that may satisfy the rule;
- `Not` for negation and exclusion.

This makes the pattern especially useful for search screens and workflows where a request may combine several conditions such as region, inventory status, product category, and delivery speed.

## 🔗 Related Pattern Context

The Specification pattern is closely connected to the idea of separating business policy from workflow plumbing. It pairs well with validation-focused patterns and pipelines that evaluate rules consistently, such as [Strategy](Strategy), [Command](Command), [Null Object](Null-Object), [Mediator](Mediator), [Observer](Observer), and [Rules Engine](Rules-Engine-Pattern).

The central design objective is not to create a generic rule engine. It is to package a specific domain statement into a strongly typed object that can be reasoned about, tested, and reused without leaking query details or business rules across all layers of the application.
