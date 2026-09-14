# 🎯 Command Pattern

![Command Pattern Diagram](assets/command-pattern.svg)

## 📌 Intent

The Command pattern is a behavioral design pattern that turns an action into an object. Instead of placing business logic directly in a UI button, controller, or workflow step, the code creates a command object that carries the request details and lets an invoker execute it.

This is useful when:

- You need to decouple the sender of a request from the receiver that performs it.
- You want to support undo, redo, logging, queueing, or replaying actions.
- You want to parameterize clients with different operations.
- You need to keep UI event handlers thin and separate from application services.

## 🏗️ Pattern Structure

The pattern has four main parts:

- Client: creates the concrete command and configures the receiver.
- Command: an interface or base class that declares an operation such as `Execute()` and optionally `Undo()`.
- Receiver: the object that actually performs the work.
- Invoker: the object that triggers the command and may keep a command history.

## 🍽️ Real-World Scenario: Restaurant Ordering App

A restaurant ordering UI lets a customer press a "Place Order" button. Instead of having the button directly call the kitchen service, the client creates a `PlaceOrderCommand` object that stores the order data and the target receiver (`KitchenService`). The command is then executed by an `OrderCommandManager`.

For example, an order command may carry:

- Customer: Ayesha
- Table: 12
- Items: Pizza, Coke, Salad
- Delivery: false

The command object can later be recorded, queued, replayed, or undone. That makes it easier to support consistent business workflows and audit-friendly operations. A [Memento](Memento) snapshot can complement the command history by storing state safely for a restore point.

## 💻 Example Model

```csharp
public interface ICommand
{
    void Execute();
    void Undo();
}

public class PlaceOrderCommand : ICommand
{
    private readonly KitchenService _kitchenService;
    private readonly Order _order;

    public PlaceOrderCommand(KitchenService kitchenService, Order order)
    {
        _kitchenService = kitchenService;
        _order = order;
    }

    public void Execute()
    {
        _kitchenService.PlaceOrder(_order);
    }

    public void Undo()
    {
        _kitchenService.CancelOrder(_order.Id);
    }
}

public class KitchenService
{
    public void PlaceOrder(Order order)
    {
        Console.WriteLine($"Order {order.Id} sent to kitchen.");
    }

    public void CancelOrder(int orderId)
    {
        Console.WriteLine($"Order {orderId} cancelled.");
    }
}
```

Related behavioral reference: [Null Object](Null-Object) provides a fallback implementation that satisfies the same contract as a real object without forcing null checks in every command path. The [Mediator](Mediator) page explains how a single coordinator can reduce direct object-to-object coupling, and the [Observer](Observer) page shows the relationship between event notification and dependent receivers. The [Visitor](Visitor) page explains how an operation can be evaluated over an object structure without embedding behavior directly in the elements.

public class OrderCommandManager
{
    private readonly Stack<ICommand> _history = new();

    public void Invoke(ICommand command)
    {
        command.Execute();
        _history.Push(command);
    }

    public void Undo()
    {
        if (_history.Count == 0)
            return;

        var command = _history.Pop();
        command.Undo();
    }
}
```

## 🔁 Why the Pattern Helps

The command object becomes a reusable, named unit of work. That means the UI can stay simple, the receiver is decoupled from the caller, and the system can log, queue, or undo the request later.

## 🗂️ Command Manager

A command manager keeps track of executed commands. It can provide a single place to run, undo, redo, or replay commands.

```csharp
public class CommandManager
{
    private readonly Stack<ICommand> _history = new();

    public void Execute(ICommand command)
    {
        command.Execute();
        _history.Push(command);
    }

    public void Undo()
    {
        if (_history.Count == 0)
            return;

        var last = _history.Pop();
        last.Undo();
    }
}
```

## ✅ Use Cases

The Command pattern is often useful when:

- UI actions must be decoupled from business services.
- Requests need to be stored, logged, queued, or replayed.
- You need support for undo and redo in an application.
- You want to keep the caller independent from concrete service implementations.

Typical use cases include:

- Buttons and menu actions in desktop or web UI.
- Order workflows in restaurant or e-commerce applications.
- Financial transaction processing with rollback support.
- Workflow engines that need to execute steps dynamically.
- Macro recording and playback in productivity tools.

## ⚠️ Consequences

Benefits:

- Decouples request sender from request receiver.
- Supports undo, redo, queueing, logging, and replay.
- Makes new commands easy to add without changing the invoker.

Trade-offs:

- Adds an extra layer of indirection.
- Commands may become numerous and require careful naming.
- Undo support can become complex if the command must restore deep object state.

## 📝 Summary

The Command pattern wraps a request as an object, allowing a client to create a command that describes the action and a receiver that knows how to perform it. The invoker triggers the command, and the command can later be stored in history, replayed, or undone.

## 🔗 Related Pages

- [Behavioral Patterns](Behavioral-Patterns)
- [Flyweight](Flyweight)
- [Creational Patterns](Creational-Patterns)
- [Prototype](Prototype)
- [Strategy](Strategy)
- [Design Patterns](Design-Patterns)
- [Patterns and Architecture](Patterns-Architecture)

![Restaurant Ordering Sample](assets/command-pattern-sample.svg)