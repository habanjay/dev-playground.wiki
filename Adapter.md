# 🔌 Adapter Pattern

![Adapter Pattern Diagram](assets/adapter-pattern.svg)

![C#](https://img.shields.io/badge/C%23-12%2B-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![Category](https://img.shields.io/badge/Category-Structural%20Patterns-0B7285)

## 📌 Intent

The Adapter pattern converts the interface of an existing class into the interface a client expects. It allows otherwise incompatible components to work together without changing the client or the external class.

An adapter is also called a wrapper. It is especially useful at boundaries around legacy code, third-party libraries, external APIs, and infrastructure services.

## 🛒 Real-World Scenario: E-Commerce Payments

An e-commerce checkout service wants to depend on a small, stable contract:

```csharp
public interface IPaymentGateway
{
    Task<PaymentResult> AuthorizeAsync(
        PaymentRequest request,
        CancellationToken cancellationToken = default);
}
```

The first payment provider already exists, but its API uses a different vocabulary and request model. It exposes `ChargeAsync`, expects an amount in cents, and returns a provider-specific response. The checkout service should not learn those details or branch on the selected provider.

The adapter translates the application request into the provider request, delegates the operation, and maps the provider response back to the application's result type.

## 🏗️ Pattern Structure

- **Client**: Uses the target contract and remains independent of the external implementation.
- **Target**: Defines the interface the client expects, such as `IPaymentGateway`.
- **Adapter**: Implements the target and translates calls to the adaptee.
- **Adaptee**: Provides the existing, incompatible interface, such as a payment SDK.

The most common form in C# is the **object adapter**, which uses composition. A class adapter based on multiple inheritance is not available for classes in C#, so composition is usually clearer and more flexible.

## 💻 C# Example

```csharp
public sealed record PaymentRequest(
    string OrderId,
    decimal Amount,
    string Currency,
    string PaymentToken);

public sealed record PaymentResult(
    bool Succeeded,
    string? TransactionId,
    string? FailureReason = null);

// Target: the contract used by the checkout application.
public interface IPaymentGateway
{
    Task<PaymentResult> AuthorizeAsync(
        PaymentRequest request,
        CancellationToken cancellationToken = default);
}

// Adaptee: an external SDK with a different request and response model.
public sealed class LegacyPaymentsClient
{
    public Task<LegacyChargeResponse> ChargeAsync(
        int amountInCents,
        string currencyCode,
        string token,
        CancellationToken cancellationToken = default)
    {
        return Task.FromResult(new LegacyChargeResponse(
            IsApproved: true,
            Reference: "txn-2048",
            ErrorCode: null));
    }
}

// Adapter: translates the application contract to the provider API.
public sealed class LegacyPaymentGatewayAdapter(
    LegacyPaymentsClient client) : IPaymentGateway
{
    public async Task<PaymentResult> AuthorizeAsync(
        PaymentRequest request,
        CancellationToken cancellationToken = default)
    {
        var amountInCents = checked((int)(request.Amount * 100));

        var response = await client.ChargeAsync(
            amountInCents,
            request.Currency,
            request.PaymentToken,
            cancellationToken);

        return new PaymentResult(
            response.IsApproved,
            response.Reference,
            response.ErrorCode);
    }
}

public sealed record LegacyChargeResponse(
    bool IsApproved,
    string? Reference,
    string? ErrorCode);
```

The checkout workflow receives `IPaymentGateway`, not `LegacyPaymentsClient`:

```csharp
public sealed class CheckoutService(IPaymentGateway payments)
{
    public Task<PaymentResult> AuthorizePaymentAsync(
        PaymentRequest request,
        CancellationToken cancellationToken = default)
        => payments.AuthorizeAsync(request, cancellationToken);
}
```

Dependency injection can select the adapter at the composition root:

```csharp
services.AddSingleton<LegacyPaymentsClient>();
services.AddScoped<IPaymentGateway, LegacyPaymentGatewayAdapter>();
```

The client remains unchanged if the application later adds an adapter for a different provider.

## ⚙️ Practical Explanation

Use an adapter when a useful component already exists but its interface does not match the boundary your application needs. Keep translation logic inside the adapter so the rest of the codebase uses domain-oriented names and types.

Adapters commonly help with:

- Third-party SDKs and payment, shipping, or messaging providers.
- Legacy services that cannot be modified safely.
- External APIs whose schemas differ from application models.
- Infrastructure abstractions that make unit tests independent of external systems.
- Result conversion, such as mapping a provider response into a domain result.

Prefer a small target interface. If the client needs only one operation, do not expose an entire vendor client through the application boundary. Validate units, nullability, error semantics, and cancellation behavior while translating values.

## ✅ Benefits and Trade-Offs

Benefits:

- Isolates third-party and legacy interfaces at a clear boundary.
- Keeps client code stable as providers change or are replaced.
- Supports dependency injection and focused unit tests.
- Follows composition over inheritance and the open/closed principle.

Trade-offs:

- Adds a type and a translation layer to the object graph.
- Mapping rules can become difficult to maintain when provider models change frequently.
- The adapter must define how provider errors, retries, timeouts, and partial results map to application behavior.
- An adapter should not quietly grow into a full orchestration service or facade.

## 🔍 Adapter Compared with Related Patterns

- **Decorator** preserves an object's interface and adds responsibilities; [Decorator](Decorator) is useful for logging, authorization, caching, and metrics around an operation.
- **Facade** presents a simpler interface over several subsystem services; [Facade](Facade) focuses on workflow coordination rather than translating one incompatible interface.
- **Proxy** controls access to an object while usually preserving its interface; see [Proxy](Proxy).
- **Bridge** separates an abstraction from its implementation so both can vary independently.
- **Strategy** selects interchangeable behavior; [Strategy](Strategy) may be used with an adapter when the application chooses among several adapted providers.

## 📝 Summary

The Adapter pattern makes incompatible interfaces compatible through a focused translation object. In C#, object adapters based on composition are the usual choice: define the application-facing target interface, wrap the adaptee, translate requests and responses, and keep provider-specific details at the integration boundary.

## 🔗 Related Pages

- [Structural Patterns](Structural-Patterns)
- [Decorator](Decorator)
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
