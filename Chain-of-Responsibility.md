![C#](https://img.shields.io/badge/C%23-12%2B-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![Category](https://img.shields.io/badge/Category-Behavioral%20Patterns-0B7285)

# ⛓️ Chain of Responsibility Pattern

![Chain of Responsibility Pattern Diagram](assets/chain-of-responsibility-pattern.svg)

## 📌 Intent

The Chain of Responsibility pattern passes a request through a chain of handlers. Each handler decides whether it can act on the request, optionally transforms it, and then passes the request to the next handler. The sender does not need to know which concrete handler will ultimately process the request.

This pattern is useful when:

- More than one object may understand the same request.
- The handler should be selected dynamically at runtime.
- A validation or approval workflow has multiple independent steps.
- You want to keep business rules separate and individually testable.

## 🍽️ Real-World Scenario: E-Commerce Checkout

A digital commerce team operates an order validation pipeline for a checkout service. When an order is submitted, the request enters a workflow that checks multiple conditions before the order is accepted.

The first handler validates that the order includes a customer identity and a valid delivery destination. The next handler checks the order against inventory and reserved stock. A third handler verifies that a payment method is present and that the transaction can be authorized. A final handler confirms the business rules for fulfillment and notifies the order service that the workflow is complete.

This is a natural fit for the Chain of Responsibility pattern because each component represents a single responsibility in the order pipeline. If the inventory check fails, the workflow stops early and the request never reaches payment or shipping. If the inventory check passes, the request continues to the next handler in the chain.

## 🏗️ Pattern Structure

The pattern typically contains three roles:

- Client: creates the request and starts the chain.
- Handler: defines a contract for processing a request and links to the next handler.
- Concrete Handler: performs its validation or business action and then forwards the request when appropriate.

A common implementation uses a generic interface such as `IHandler<T>` and a `SetSuccessor` or `SetNext` method. This keeps each handler focused on one rule and avoids a large conditional statement in the caller.

## 💻 Example Model

```csharp
public interface IHandler<T>
{
    IHandler<T> SetSuccessor(IHandler<T> successor);
    void Handle(T request);
}

public abstract class BaseHandler<T> : IHandler<T>
{
    private IHandler<T>? _successor;

    public IHandler<T> SetSuccessor(IHandler<T> successor)
    {
        _successor = successor;
        return successor;
    }

    public virtual void Handle(T request)
    {
        _successor?.Handle(request);
    }
}

public class InventoryHandler : BaseHandler<Order>
{
    public override void Handle(Order order)
    {
        if (!order.Items.Any(item => item.Stock > 0))
        {
            throw new ValidationException("Inventory is not available.");
        }

        base.Handle(order);
    }
}
```

The same idea can be used with a `PaymentHandler`, `AddressValidationHandler`, or `RiskScoringHandler`. One handler may stop the chain by throwing an exception. Another may forward the request without doing work. This makes the order service flexible and easy to extend with new business rules.

## 🧭 Practical Explanation

The main benefit of this pattern is that it moves branching logic out of a single workflow method. Instead of a nested sequence of `if`, `else if`, and `else` decisions, the code expresses a small set of independent handlers with clear responsibilities.

That produces several advantages:

- The sender remains decoupled from the receiver.
- Each handler can be tested in isolation.
- Handlers can be inserted, reordered, or removed without rewriting the workflow entry point.
- The request can be inspected and optionally redirected through different validation paths.

There is also a tradeoff. A chain can become difficult to debug when handlers silently pass a request without acting. A broken successor link can terminate the workflow without a clear signal. The pattern therefore works best when each handler has a well-defined rule and the chain is intentionally organized.

## 🔗 Related Pages

Related behavioral pages: [Strategy](Strategy), [Command](Command), [Observer](Observer), [Mediator](Mediator), [Null Object](Null-Object), [Specification](Specification), [State](State), and [Visitor](Visitor).

Related creational pages: [Singleton](Singleton), [Factory](Factory), [Abstract-Factory](Abstract-Factory), [Builder](Builder), and [Prototype](Prototype).
