![C#](https://img.shields.io/badge/C%23-12%2B-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![Category](https://img.shields.io/badge/Category-Structural%20Patterns-0B7285)

Structural patterns deal with **how classes and objects are composed**. They help ensure that when one part of a system changes, the entire system does not need to change.

---

## 1. 🔌 [Adapter](Adapter)
Allows incompatible interfaces to work together.

---

## 2. 🎁 [Decorator](Decorator)
Adds new behavior to an object dynamically without modifying its structure.

---

## 3. 🏛️ [Facade](Facade)
Provides a simplified interface to a complex subsystem and coordinates a focused workflow across its services.

---

## 4. 🛡️ [Proxy](Proxy)
Provides a surrogate or placeholder for another object to control access to it.

---

## 5. 🌳 [Composite](Composite)
Composes objects into tree structures to represent part‑whole hierarchies.

---

## 6. 🌉 Bridge
 Decouples an abstraction from its implementation so the two can vary independently. See [Bridge](Bridge).

---

## 7. 🪶 [Flyweight](Flyweight)
Shares intrinsic state between many fine-grained objects while supplying contextual state at the point of use.

---

## 🗺️ Structural Composition at a Glance

```mermaid
flowchart TD
	Client[Client]
	Client --> Adapter[Adapter]
	Adapter --> Target[Expected interface]
	Client --> Decorator[Decorator]
	Decorator --> Wrapped[Wrapped object]
	Client --> Facade[Facade]
	Facade --> Subsystem[Complex subsystem]
	Client --> Proxy[Proxy]
	Proxy --> RealSubject[Real subject]
	Composite[Composite] --> Leaf[Leaf objects]
	Composite --> CompositeChild[Child composites]
	Abstraction[Abstraction] -. Bridge .-> Implementation[Implementation]
	Client --> Flyweight[Flyweight]
	Flyweight --> Shared[Shared intrinsic state]
```
