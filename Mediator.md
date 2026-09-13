# 🤝 Mediator Pattern

![Mediator Pattern Diagram](assets/mediator-pattern.svg)

## 📌 Intent

The Mediator pattern centralizes and coordinates communication between a set of related objects. Instead of allowing every colleague to hold references to every other colleague, a single mediator receives messages and routes them through a defined interaction point.

This is useful when:

- A number of objects must coordinate a workflow.
- Direct object-to-object dependencies are difficult to maintain.
- Behavior should be reusable without forcing every colleague to know every other system.
- You want to reduce the number of explicit dependency links in your object graph.

## 🍽️ Real-World Scenario: Restaurant Ordering Workflow

Consider a restaurant ordering workflow that coordinates a customer ordering service, a kitchen service, an inventory service, a payment gateway, and a delivery scheduler. A new order enters the system through the customer-facing channel. The kitchen needs to know what food was requested, the inventory service needs to verify ingredients, the payment service needs to confirm that the card charge is valid, and the delivery service needs to create a handoff once the order is complete.

Without a mediator, every service would need to know about the others. The kitchen service would need to know how to talk to payment, inventory, and delivery. The order service would need to coordinate all the receiving services itself. That turns a simple workflow into a tightly bound object graph.

A `RestaurantOrderMediator` can simplify that coordination. It registers the team of colleagues and becomes the central channel for messages. When a new order is received, the mediator routes status and decisions to the right services and keeps the workflow consistent.

## 🏗️ Pattern Structure

The pattern generally contains four roles:

- **Mediator**: an interface or abstraction that declares the communication contract.
- **Concrete Mediator**: the coordinator that stores and manages colleagues and routes messages.
- **Colleague**: an object that depends on the mediator instead of talking directly to other colleagues.
- **Concrete Colleague**: the specific participant, such as a kitchen service, inventory service, or payment service.

The important design idea is that the colleagues talk to the mediator, and the mediator decides how to broadcast or route the message. In a workflow that needs a rollback history, the mediator may coordinate a [Memento](Memento) caretaker as well as the colleague services.

## 💻 Example Model

```csharp
public interface IOrderMediator
{
    void Register(OrderParticipant participant);
    void Send(string message, OrderParticipant source);
}

public abstract class OrderParticipant
{
    protected IOrderMediator Mediator { get; private set; }

    public void SetMediator(IOrderMediator mediator)
    {
        Mediator = mediator;
    }

    public void Send(string message)
    {
        Mediator.Send(message, this);
    }

    public abstract void Receive(string message);
}

public class KitchenService : OrderParticipant
{
    public override void Receive(string message)
    {
        Console.WriteLine($"Kitchen receives: {message}");
    }
}

public class PaymentService : OrderParticipant
{
    public override void Receive(string message)
    {
        Console.WriteLine($"Payment receives: {message}");
    }
}

public class RestaurantOrderMediator : IOrderMediator
{
    private readonly List<OrderParticipant> _participants = new();

    public void Register(OrderParticipant participant)
    {
        participant.SetMediator(this);
        _participants.Add(participant);
    }

    public void Send(string message, OrderParticipant source)
    {
        foreach (var participant in _participants.Where(p => !ReferenceEquals(p, source)))
        {
            participant.Receive(message);
        }
    }
}
```

This example shows the essential intent of the pattern: a colleague sends a message to the mediator, and the mediator distributes the message to the other registered participants.

## ⚙️ Practical Explanation

The mediator pattern improves cohesion and reduces coupling by moving the collaboration rules into one place. A colleague does not need to know anything about the other colleagues that may participate in the same workflow. It only needs to know the mediator contract and the message shape.

That has a few practical advantages:

- The routing logic can be changed in one mediator instead of scattered across many classes.
- Colleagues can be reused in other workflows more easily because they no longer carry direct references to neighbors.
- The system becomes easier to extend when new participants must join the coordination ring.

The main tradeoff is that the mediator can become a central point of complexity. If workflows become too broad, the mediator may need to hold a lot of policy and routing knowledge. That is the tradeoff for the loose coupling achieved across the colleagues.

## 🔗 Related Pages

Related behavioral pages: [Strategy](Strategy), [Command](Command), [Observer](Observer), [Mediator](Mediator), [Null Object](Null-Object), [Specification](Specification), and [State](State).

A related creational page is [Prototype](Prototype), which demonstrates how cloning can produce alternate object instances without forcing every caller to know how to construct the copy itself.
