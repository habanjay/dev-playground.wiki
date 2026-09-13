# 🔀 State Pattern

![State Pattern Diagram](assets/state-pattern.svg)

## 📌 Intent

The State pattern is a behavioral design pattern that turns workflow decisions into explicit state objects. Instead of keeping a long chain of conditional branches inside one class, the context delegates actions such as enter, submit, cancel, or expire to the object that represents its current state.

This separation is useful when an object has a small set of meaningful lifecycle phases and each phase should apply a different rule set. In practice, the state object becomes a policy for the workflow. The class under control only knows how to request the next transition and pass the relevant data to the active state.

## 🏗️ Pattern Structure

The pattern is typically organized around three cooperating parts:

- **Context**: an object that holds the current state and exposes public actions to clients.
- **State**: an abstract base class or interface that defines the operations the context can delegate.
- **Concrete State**: one class per lifecycle step, such as New, Pending, Booked, or Closed.

When the context receives a request, it forwards the instruction to the current state object. The state then decides whether to accept the operation, produce a workflow message, and change the context into another state.

## 🍽️ Real-World Scenario: E-Commerce Checkout

A modern e-commerce checkout flow is a useful example of the State pattern. An order begins as a draft, is submitted for payment, can enter a pending payment state, and then becomes confirmed or closed when the workflow is complete.

A customer can move through phases such as:

- **Draft**: the customer enters address and item information.
- **Payment Pending**: the order is submitted to a gateway.
- **Confirmed**: the payment succeeds and inventory is reserved.
- **Closed**: the order is shipped, canceled, or expired by policy.

If the code used a single order class with many Boolean flags and `if` / `else if` branches, the order workflow would quickly grow difficult to follow. The State pattern separates those transitions into discrete, readable state implementations.

## 💻 Example Code

```csharp
public abstract class OrderState
{
    public abstract void Submit(OrderContext context, string customer, int quantity);
    public abstract void Cancel(OrderContext context);
    public abstract void Complete(OrderContext context);
}

public class DraftState : OrderState
{
    public override void Submit(OrderContext context, string customer, int quantity)
    {
        context.Customer = customer;
        context.Quantity = quantity;
        context.TransitionTo(new PaymentPendingState());
    }

    public override void Cancel(OrderContext context)
    {
        context.TransitionTo(new ClosedState("Order canceled"));
    }

    public override void Complete(OrderContext context)
    {
        context.TransitionTo(new ClosedState("Order cannot complete from draft"));
    }
}

public class OrderContext
{
    private OrderState _currentState;

    public string Customer { get; set; }
    public int Quantity { get; set; }

    public OrderContext()
    {
        _currentState = new DraftState();
    }

    public void TransitionTo(OrderState nextState)
    {
        _currentState = nextState;
    }

    public void Submit(string customer, int quantity)
    {
        _currentState.Submit(this, customer, quantity);
    }

    public void Cancel()
    {
        _currentState.Cancel(this);
    }

    public void Complete()
    {
        _currentState.Complete(this);
    }
}
```

This shape is a small example of the pattern. The context changes its current state object and each object owns the rules for the lifecycle step it represents.

## 🧠 Practical Explanation

The real value of the State pattern is that it reduces the constant need to ask: "What conditions are true right now?" The context no longer needs to carry a large nest of conditional statements such as `if` and `else if` that each check a Boolean field or an enum value.

Instead, the order or workflow object only exposes the operations that matter to the client and delegates those operations to the current state. Every concrete state object can enforce its own transition rules:

- A draft order may submit for payment.
- A pending payment may be canceled or fail validation.
- A confirmed order can be closed.
- A closed order should reject most further changes.

This focus creates better separation of concerns. A new lifecycle state can be introduced by adding a new concrete class instead of editing the same large branching method. Existing states stay independent and the transition logic stays closer to the behavior that belongs to that state.

## 🔗 Related Pages

Related behavioral pages: [Strategy](Strategy), [Command](Command), [Observer](Observer), [Mediator](Mediator), [Null Object](Null-Object), [Specification](Specification), and [Visitor](Visitor).

Related creational pages: [Singleton](Singleton), [Factory](Factory), [Abstract-Factory](Abstract-Factory), [Builder](Builder), and [Prototype](Prototype).
