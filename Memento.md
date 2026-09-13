# 🧠 Memento Pattern

![Memento Pattern Diagram](assets/memento-pattern.svg)

![C#](https://img.shields.io/badge/C%23-12%2B-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![Category](https://img.shields.io/badge/Category-Behavioral%20Patterns-0B7285)

The Memento pattern captures and externalizes an object’s private state so that the object can be restored later without exposing its internal structure. It is a natural fit for command history, recovery workflows, undo or redo flows, and other state review scenarios.

## 📌 Intent

The Memento pattern is useful when:

- an object needs to restore a previous internal state;
- a workflow needs an undo or rollback history;
- the originator must keep private state hidden from a caretaker;
- the object should stay focused on business behavior instead of history storage.

The three roles in the pattern are:

- **Originator**: creates and restores snapshots of its own state.
- **Memento**: stores a snapshot in a simple, narrow form.
- **Caretaker**: holds and manages the collection of mementos.

## 🍽️ Real-World Scenario: E-Commerce Checkout Flow

Consider an e-commerce checkout service that lets a shopper adjust a cart before placing an order. A customer may update the shipping method, apply a promotion, or change quantities before committing to the purchase. A checkout workflow often needs a clean undo trail so that a customer can safely revise a choice without rebuilding the whole cart.

In that scenario, the `CheckoutCart` object is the **originator** because it owns the cart’s current lines, selected shipping method, discount state, and total. A `CheckoutMemento` object is a simple snapshot of the cart. A `CheckoutHistory` object acts as the **caretaker** and stores the checkpoints in a stack until the user chooses to restore an earlier version.

This separation preserves the originator’s encapsulation. The checkout cart remains responsible for business rules, while the history object remains responsible for keeping a sequence of snapshots.

## 🏗️ Pattern Structure

A Memento design usually includes:

- an **Originator** that creates a snapshot and restores a previous one;
- a **Memento** that carries the saved state; and
- a **Caretaker** that owns the collection of mementos.

The goal is not to expose the internal fields of the originator. Instead, the originator creates the memento and decides how to restore from it. That is what lets the history container stay simple and lets the object remain encapsulated.

## 💻 Example Model

```csharp
public sealed class CheckoutMemento
{
    public IReadOnlyList<OrderLine> Lines { get; }
    public string ShippingMethod { get; }
    public decimal Discount { get; }

    public CheckoutMemento(
        IReadOnlyList<OrderLine> lines,
        string shippingMethod,
        decimal discount)
    {
        Lines = lines.ToList();
        ShippingMethod = shippingMethod;
        Discount = discount;
    }
}

public class CheckoutCart
{
    private List<OrderLine> _lines = new();
    private string _shippingMethod = "Standard";
    private decimal _discount = 0m;

    public CheckoutMemento CreateMemento()
    {
        return new CheckoutMemento(_lines, _shippingMethod, _discount);
    }

    public void RestoreMemento(CheckoutMemento memento)
    {
        _lines = memento.Lines.ToList();
        _shippingMethod = memento.ShippingMethod;
        _discount = memento.Discount;
    }
}

public class CheckoutHistory
{
    private readonly Stack<CheckoutMemento> _undo = new();

    public void Save(CheckoutCart cart)
    {
        _undo.Push(cart.CreateMemento());
    }

    public void Undo(CheckoutCart cart)
    {
        if (_undo.Count == 0) return;

        var snapshot = _undo.Pop();
        cart.RestoreMemento(snapshot);
    }
}
```

## 🛠️ Practical Explanation

Memento keeps state handling separate from business behavior. The originator remains responsible for the rules that mutate the order. The caretaker becomes responsible for remembering which snapshots are active. The snapshot type should stay compact and data-oriented so that it remains a simple value carrier rather than a place for business logic.

That shape is useful when the object graph is too complex to reproduce through a public property API. Rather than exposing private state to another class, the originator creates a narrow snapshot that can be restored later. This also supports a clean way to implement undo and redo by using a pair of stacks, where the current state is pushed to the undo stack and is restored from the previous snapshot.

The tradeoff is that full snapshots may consume memory when the object’s state becomes large. If the data is large or many snapshots are kept, alternative approaches such as command reversal or difference-based storage may be more economical.

## 🔗 Related Patterns

The Memento pattern is closely related to:

- [Command](Command): command history often depends on a rollback or restoration strategy.
- [State](State): both patterns manage transitions through an object’s evolving state.
- [Mediator](Mediator): a mediator may coordinate several workflow services while snapshots remain held by a separate history object.
- [Strategy](Strategy): both patterns isolate policy decisions from the object that performs the workflow.

## ✅ Takeaways

Memento is a behavioral pattern used when a system needs to save object state safely for later restoration. It is an elegant fit for undo, replay, and workflow checkpoint scenarios because it protects encapsulation while handing the history responsibility to a separate caretaker object.
