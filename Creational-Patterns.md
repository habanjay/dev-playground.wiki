![C#](https://img.shields.io/badge/C%23-12%2B-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![Category](https://img.shields.io/badge/Category-Creational%20Patterns-0B7285)

Creational patterns deal with **how objects are created**. They help make systems independent of how their objects are constructed, composed, and represented.

---

## 1. 🔒 [Singleton](Singleton)
Ensures a class has only one instance and provides a global point of access to it.

---

## 2. 🏭 [Factory Method](Factory)
Defines an interface for creating an object, letting subclasses decide which class to instantiate.

---

## 3. 🧰 [Abstract Factory](Abstract-Factory)
Provides an interface for creating families of related or dependent objects without specifying their concrete classes.

---

## 4. 🧱 [Builder](Builder)
Separates the construction of a complex object from its representation so the same process can create different representations.

---

## 5. [🧬 Prototype](Prototype)
Creates new objects by copying an existing object (cloning).

Related creational pages: [Singleton](Singleton), [Builder](Builder), [Factory](Factory), and [Prototype](Prototype).

Cross-category reference: [EF Core Best Practices](EF-Core-Best-Practices) shows how object construction, dependency injection, and persistence configuration meet in a production .NET application.

Cross-category reference: [Flyweight](Flyweight) is a structural pattern that often uses a factory to cache reusable object state.

Cross-category reference: [Command](Command) shows how a request can be represented as an object in the behavioral pattern family, and [Null Object](Null-Object) demonstrates an alternate behavioral fallback that removes repeated null checks from the application flow. The [Bridge](Bridge) page shows how independent dimensions can be composed instead of multiplying concrete types. The [Mediator](Mediator) page explains how a central coordinator can route messages between colleagues while keeping them loosely coupled. The [Chain of Responsibility](Chain-of-Responsibility) page explains how a request can travel through a sequence of handlers until a rule accepts or rejects it. The [Specification](Specification) page shows how reusable rules can be expressed as business objects that serve both querying and validation scenarios. The [State](State) page shows how an object can delegate behavior to a current state object and transition between workflow responsibilities without carrying complex condition chains. The [Visitor](Visitor) page shows how an operation can be separated from the object structure it visits so new algorithms can be added without disturbing the element model. The [Memento](Memento) page introduces a snapshot container that can preserve private object state safely for restoration and undo workflows. The [Data Access Patterns](Data-Access) page explains how repository, unit of work, and lazy loading coordinate around the same persistence boundary.

---

## 🗺️ Pattern Selection Guide

```mermaid
flowchart TD
	Need[Need to create objects]
	Need --> One[One shared instance?]
	One -->|Yes| Singleton[Singleton]
	One -->|No| Family[Family of related objects?]
	Family -->|Yes| AbstractFactory[Abstract Factory]
	Family -->|No| Complex[Complex construction?]
	Complex -->|Yes| Builder[Builder]
	Complex -->|No| Existing[Existing object to copy?]
	Existing -->|Yes| Prototype[Prototype]
	Existing -->|No| Factory[Factory Method]
```