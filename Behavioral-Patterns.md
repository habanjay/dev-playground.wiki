![C#](https://img.shields.io/badge/C%23-12%2B-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![Category](https://img.shields.io/badge/Category-Behavioral%20Patterns-0B7285)

Behavioral patterns deal with **communication and responsibility between objects**. They help define how objects interact and distribute responsibilities.

---

## 1. 🧭 [Strategy](Strategy)
Defines a family of algorithms, encapsulates each one, and makes them interchangeable.

---

## 2. 👀 Observer
Defines a one‑to‑many dependency so when one object changes state, all dependents are notified automatically.

---

## 3. 🎯 [Command](Command)
Encapsulates a request as an object, allowing parameterization of clients with different requests.

Related behavioral pages: [Strategy](Strategy), [Observer](Observer), [Mediator](Mediator). For independent implementation choices, see the structural [Bridge](Bridge) pattern and [Flyweight](Flyweight), which can share stateless strategies and other reusable behavior objects.

---

## 4. 🧩 [Null Object](Null-Object)
Provides a stable default object that satisfies the same contract as a real collaborator and removes the need for repeated null checks.

Related behavioral pages: [Strategy](Strategy), [Command](Command), [Observer](Observer), [Mediator](Mediator), [Null Object](Null-Object).

---

## 5. 🤝 [Mediator](Mediator)
Encapsulates how a set of objects interact, reducing direct dependencies between them.

Related behavioral pages: [Strategy](Strategy), [Command](Command), [Observer](Observer), [Mediator](Mediator), [Null Object](Null-Object), [Specification](Specification), and [State](State).

---

## 6. ⛓️ [Chain of Responsibility](Chain-of-Responsibility)
Passes a request along a chain of handlers until one handles it.

Related behavioral pages: [Strategy](Strategy), [Command](Command), [Observer](Observer), [Mediator](Mediator), [Null Object](Null-Object), [Specification](Specification), and [State](State).

---

## 7. [🔀 State](State)
Allows an object to alter its behavior when its internal state changes.
Related behavioral pages: [Strategy](Strategy), [Command](Command), [Observer](Observer), [Mediator](Mediator), [Null Object](Null-Object), [Specification](Specification), [State](State).

---

## 8. 📋 [Template Method](Template-Method)
Defines the skeleton of an algorithm in a base class but lets subclasses override specific steps.

Related behavioral pages: [Strategy](Strategy), [Command](Command), [Observer](Observer), [Mediator](Mediator), [Null Object](Null-Object), [Specification](Specification), and [State](State).

---

## 9. 🧾 [Specification](Specification)
Encapsulates a business rule or query predicate as a reusable object that can be evaluated in memory or translated into a repository query.

Related behavioral pages: [Strategy](Strategy), [Command](Command), [Observer](Observer), [Mediator](Mediator), [Null Object](Null-Object), [Specification](Specification).

---

## 10. 🧠 [Rules Engine](Rules-Engine-Pattern)
Evaluates a collection of focused business rules against a context and combines their results using an explicit policy.

Related behavioral pages: [Specification](Specification), [Strategy](Strategy), [Command](Command), [Mediator](Mediator), and [Chain of Responsibility](Chain-of-Responsibility).

---

## 11. 🧭 [Visitor](Visitor)
Separates an operation from the elements it visits so new behaviors can be added without modifying the object model directly.

Related behavioral pages: [Strategy](Strategy), [Command](Command), [Observer](Observer), [Mediator](Mediator), [Null Object](Null-Object), [Specification](Specification), [State](State), [Template Method](Template-Method), and [Visitor](Visitor).

---

## 11. 🧭 [Iterator](Iterator)
Provides sequential access to aggregate elements without exposing the aggregate's internal representation.

Related behavioral pages: [Strategy](Strategy), [Command](Command), [Mediator](Mediator), [Visitor](Visitor), and [Memento](Memento).

---

## 12. 🧠 [Memento](Memento)
Captures and externalizes an object's internal state so it can be restored later without violating encapsulation.

Related behavioral pages: [Strategy](Strategy), [Command](Command), [Observer](Observer), [Mediator](Mediator), [Null Object](Null-Object), [Specification](Specification), [State](State), [Memento](Memento).

---

## 13. �️ [Data Access Patterns](Data-Access)
Coordinates repository, unit of work, and lazy-loading strategies to keep persistence concerns behind a stable abstraction.

Related data access and behavioral pages: [Strategy](Strategy), [Command](Command), [Observer](Observer), [Mediator](Mediator), [Specification](Specification), [State](State), [Memento](Memento), [Data Access Patterns](Data-Access).

---

## 14. 🧠 [Interpreter](Interpreter)
Defines a grammar for a small language and represents its rules as an expression tree that can interpret a sentence.

Related behavioral pages: [Specification](Specification), [Rules Engine](Rules-Engine-Pattern), [Strategy](Strategy), [Command](Command), [Iterator](Iterator), and [Visitor](Visitor).

Cross-category reference: [EF Core Best Practices](EF-Core-Best-Practices) applies query, command, testing, and dependency-boundary practices to a data-centric application.

---

## 🗺️ Behavioral Patterns at a Glance

```mermaid
flowchart LR
	Client[Client] --> Strategy[Strategy]
	Client --> Command[Command]
	Command --> Mediator[Mediator]
	Mediator --> Colleagues[Collaborating objects]
	Subject[Subject] --> Observer[Observer]
	Observer --> Subscribers[Subscribers]
	Request[Request] --> Chain[Chain of Responsibility]
	Chain --> Handler[Handler sequence]
	Context[Context] --> State[State]
	State --> Behavior[Current behavior]
	Collection[Collection] --> Iterator[Iterator]
	Iterator --> Elements[Elements]
```