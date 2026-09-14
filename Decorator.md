# 🎁 Decorator Pattern

![Decorator Pattern Diagram](assets/decorator-pattern.svg)

![C#](https://img.shields.io/badge/C%23-12%2B-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![Category](https://img.shields.io/badge/Category-Structural%20Patterns-0B7285)

## 📌 Intent

The Decorator pattern attaches additional responsibilities to an individual object dynamically. A decorator wraps an object that follows the same contract, forwards calls to it, and adds focused behavior before or after the wrapped call.

It provides a flexible alternative to subclassing when behavior needs to be composed, reordered, enabled, or removed at runtime.

## 🛒 Real-World Scenario: E-Commerce Checkout

An e-commerce platform exposes an `IOrderService` that places orders. The core service should validate the order and persist it, but the checkout workflow also needs authorization, structured logging, metrics, and caching for selected operations.

Adding every concern to `OrderService` creates a feature-loaded class. Instead, the application can compose the service from the outside:

```text
CachingDecorator(
    LoggingDecorator(
        AuthorizationDecorator(
            OrderService)))
```

Each wrapper follows the same `IOrderService` contract. The checkout endpoint depends only on that contract, so it does not need to know which decorators are active.

## 🏗️ Pattern Structure

- **Component**: Defines the contract shared by the concrete component and decorators.
- **Concrete Component**: Provides the core behavior, such as placing an order.
- **Decorator**: Stores a component reference and forwards calls to it.
- **Concrete Decorator**: Adds one focused responsibility before or after forwarding the call.
- **Client**: Uses the component contract and can work with any composed decorator chain.

Decorators can be layered. The outermost decorator receives the client call first, and the concrete component receives it last. The return path then travels back through the same layers, allowing decorators to inspect or transform results.

## 💻 C# Example

```csharp
public sealed record Order(string CustomerId, decimal Total);

public interface IOrderService
{
    Task<string> PlaceOrderAsync(Order order, CancellationToken cancellationToken = default);
}

public sealed class OrderService : IOrderService
{
    public Task<string> PlaceOrderAsync(
        Order order,
        CancellationToken cancellationToken = default)
    {
        return Task.FromResult($"ORD-{Guid.NewGuid():N}");
    }
}

public abstract class OrderServiceDecorator(IOrderService inner) : IOrderService
{
    protected IOrderService Inner { get; } = inner;

    public virtual Task<string> PlaceOrderAsync(
        Order order,
        CancellationToken cancellationToken = default)
        => Inner.PlaceOrderAsync(order, cancellationToken);
}

public sealed class AuthorizationDecorator(
    IOrderService inner,
    IAuthorizationService authorization)
    : OrderServiceDecorator(inner)
{
    public override Task<string> PlaceOrderAsync(
        Order order,
        CancellationToken cancellationToken = default)
    {
        if (!authorization.CanPlaceOrder(order.CustomerId))
        {
            throw new UnauthorizedAccessException("The customer cannot place this order.");
        }

        return base.PlaceOrderAsync(order, cancellationToken);
    }
}

public sealed class LoggingDecorator(
    IOrderService inner,
    ILogger<LoggingDecorator> logger)
    : OrderServiceDecorator(inner)
{
    public override async Task<string> PlaceOrderAsync(
        Order order,
        CancellationToken cancellationToken = default)
    {
        var orderId = await base.PlaceOrderAsync(order, cancellationToken);

        logger.LogInformation(
            "Order {OrderId} placed for customer {CustomerId}",
            orderId,
            order.CustomerId);

        return orderId;
    }
}
```

The decorators can be composed explicitly:

```csharp
IOrderService orderService = new OrderService();
orderService = new AuthorizationDecorator(orderService, authorization);
orderService = new LoggingDecorator(orderService, logger);
```

In an ASP.NET Core application, the same chain can be registered through the dependency-injection container or a decorator library such as Scrutor. The application service still receives `IOrderService`, keeping the client independent of the concrete composition.

## ⚙️ Practical Explanation

Use a decorator when the added behavior belongs around an existing operation and should remain independently composable. Common examples include:

- Logging, tracing, and performance measurement.
- Authorization and validation checks.
- Caching or retry policies for external calls.
- Metrics, audit trails, and notification publishing.
- Serialization, compression, or encryption around streams and messages.

The .NET `Stream` hierarchy demonstrates the same idea. `BufferedStream`, `GZipStream`, and `CryptoStream` wrap another `Stream`, preserve the stream abstraction, and add buffering, compression, or encryption.

## ✅ Benefits and Trade-Offs

Benefits:

- Adds behavior without modifying the wrapped class.
- Favors composition over deep inheritance hierarchies.
- Keeps cross-cutting concerns in focused classes.
- Allows behavior to be enabled, removed, and reordered at composition time.
- Works with any implementation of the shared abstraction.

Trade-offs:

- Many small decorators can make the runtime object graph harder to trace.
- Decorator ordering can change behavior and must be documented.
- Every decorator should preserve the contract and error semantics of the component.
- Debugging requires understanding the full composition chain.

## 🔍 Decorator Compared with Related Patterns

- **Adapter** changes an object's interface so it can work with a client; Decorator preserves the interface and changes responsibilities.
- **Facade** provides one simplified entry point to a subsystem; Decorator wraps one component contract.
- **Proxy** controls access to an object, often for security or lazy loading; Decorator primarily adds responsibilities, although their structures can look similar.
- **Composite** represents part-whole hierarchies; Decorator normally contains one wrapped component.
- **Strategy** changes an object's internal algorithm; Decorator changes the object's outer behavior around an operation.

## 📝 Summary

The Decorator pattern wraps an object with one or more objects that implement the same contract. This makes it possible to layer authorization, logging, caching, and other responsibilities around a core service without modifying that service or creating a subclass for every combination of features.

## 🔗 Related Pages

- [Structural Patterns](Structural-Patterns)
- [Adapter](Adapter)
- [Facade](Facade)
- [Strategy](Strategy)
- [Command](Command)
- [Mediator](Mediator)
- [Singleton](Singleton)
- [Factory](Factory)
- [Abstract Factory](Abstract-Factory)
- [Builder](Builder)
- [Prototype](Prototype)
- [Patterns and Architecture](Patterns-Architecture)
