# 🏛️ Facade Pattern

![Facade Pattern Diagram](assets/facade-pattern.svg)

![C#](https://img.shields.io/badge/C%23-12%2B-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![Category](https://img.shields.io/badge/Category-Structural%20Patterns-0B7285)

## 📌 Intent

The Facade pattern provides a focused, higher-level interface to a complex subsystem. The facade coordinates several lower-level operations so callers can complete a meaningful workflow without knowing which services are involved or which order they must run in.

It is especially useful when:

- A client depends on many classes from the same subsystem.
- Several operations must be performed in a specific sequence.
- A legacy or difficult-to-change subsystem needs a clearer application-facing contract.
- The application needs one stable entry point while the underlying services evolve.

## 🛒 Real-World Scenario: E-Commerce Checkout

An e-commerce checkout may need to validate inventory, authorize payment, calculate shipping, and create an order. Exposing every service to a controller makes the controller responsible for orchestration and couples it to implementation details.

An `ICheckoutFacade` gives the application one operation, `PlaceOrder`. The facade coordinates the subsystem services and returns a checkout result. A payment failure can stop the workflow before an order is created, while the caller remains unaware of the individual service calls.

## 🏗️ Pattern Structure

- **Facade**: Defines the simplified interface used by the client.
- **Concrete Facade**: Coordinates calls to the subsystem services.
- **Subsystem classes**: Implement focused responsibilities and do not need to know about the facade.
- **Client**: Uses the facade for a complete workflow instead of calling subsystem classes directly.

The facade is an entry point, not a replacement for every subsystem API. Advanced clients may still use subsystem services directly when they genuinely need lower-level control.

## 💻 C# Example

```csharp
public sealed record CheckoutRequest(
	string CustomerId,
	string ProductId,
	int Quantity,
	string PaymentToken);

public sealed record CheckoutResult(string OrderId, decimal ShippingCost);

public interface IInventoryService
{
	bool Reserve(string productId, int quantity);
}

public interface IPaymentService
{
	bool Authorize(string paymentToken, decimal amount);
}

public interface IShippingService
{
	decimal Calculate(string customerId, string productId, int quantity);
}

public interface IOrderService
{
	string Create(string customerId, string productId, int quantity);
}

public interface ICheckoutFacade
{
	CheckoutResult PlaceOrder(CheckoutRequest request, decimal itemTotal);
}

public sealed class CheckoutFacade(
	IInventoryService inventory,
	IPaymentService payment,
	IShippingService shipping,
	IOrderService orders) : ICheckoutFacade
{
	public CheckoutResult PlaceOrder(CheckoutRequest request, decimal itemTotal)
	{
		if (!inventory.Reserve(request.ProductId, request.Quantity))
		{
			throw new InvalidOperationException("The requested product is unavailable.");
		}

		var shippingCost = shipping.Calculate(
			request.CustomerId,
			request.ProductId,
			request.Quantity);

		if (!payment.Authorize(request.PaymentToken, itemTotal + shippingCost))
		{
			throw new InvalidOperationException("Payment authorization failed.");
		}

		var orderId = orders.Create(
			request.CustomerId,
			request.ProductId,
			request.Quantity);

		return new CheckoutResult(orderId, shippingCost);
	}
}
```

The checkout endpoint depends on `ICheckoutFacade` rather than four subsystem interfaces:

```csharp
var result = checkout.PlaceOrder(request, itemTotal);
return Results.Ok(result);
```

Constructor injection keeps the facade testable and lets the application replace individual services without changing the client contract.

## ⚙️ Practical Explanation

The facade owns workflow orchestration, while each subsystem owns one focused responsibility. This creates a boundary between application code and the implementation details of checkout. The same approach can simplify payment processing, media playback, legacy integrations, onboarding workflows, and document publishing.

A facade works best when its operation represents a meaningful use case. It should not become a second large class that contains every business rule. Keep domain decisions in the appropriate subsystem and keep the facade focused on coordination, translation, and sequencing.

## ✅ Benefits and Trade-Offs

Benefits:

- Reduces the number of dependencies held by clients.
- Hides subsystem sequencing and implementation details.
- Provides a stable contract around legacy or changing services.
- Gives workflow orchestration a focused place to test.

Trade-offs:

- A facade can become too large if unrelated workflows are added to it.
- Important subsystem capabilities may be hidden when callers need advanced control.
- The facade coordinates calls but does not automatically solve distributed transaction or rollback concerns.

## 🔍 Facade Compared with Related Patterns

- **Adapter** changes an existing interface so one object can work with another. Facade defines a simpler interface for an entire subsystem.
- **Mediator** coordinates communication between collaborating objects. Facade primarily shields clients from subsystem complexity.
- **Proxy** controls access to one subject, often for caching, security, or lazy loading; see [Proxy](Proxy). Facade groups operations across multiple services.
- [Abstract Factory](Abstract-Factory) can create compatible subsystem objects, while Facade provides a convenient way to use them.

## 📝 Summary

The Facade pattern gives clients one clear entry point into a complex subsystem. In the checkout example, the facade validates inventory, calculates shipping, authorizes payment, and creates the order while keeping those details out of the endpoint. Use it to simplify stable application workflows without erasing the focused responsibilities of the underlying services.

## 🔗 Related Pages

- [Structural Patterns](Structural-Patterns)
- [Adapter](Adapter)
- [Decorator](Decorator)
- [Mediator](Mediator)
- [Abstract Factory](Abstract-Factory)
- [Strategy](Strategy)
- [Command](Command)
- [Patterns and Architecture](Patterns-Architecture)