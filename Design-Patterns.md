![C#](https://img.shields.io/badge/C%23-12%2B-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Design%20Patterns-0B7285)

Design patterns are reusable, proven approaches to solving common software‑design and architecture problems. They are not libraries, frameworks, or fixed code templates. Instead, they provide guidelines for organizing classes, objects, and responsibilities so that applications become maintainable, scalable, flexible, testable, and easier to extend.

Design patterns are especially useful in enterprise applications built using:

- C#
- .NET / ASP.NET Core
- Web API
- Entity Framework Core
- Angular
- Microservices

---

## 💡 Why Use Design Patterns?

Design patterns help developers:

- Reduce code duplication  
- Improve maintainability  
- Follow SOLID principles  
- Reduce tight coupling  
- Improve reusability  
- Make applications easier to test  
- Make new features easier to add  
- Provide a common vocabulary  
- Improve separation of concerns  
- Make complex applications easier to understand  
- Support scalable and extensible architectures  
- Reduce the risk of breaking changes  

**Example:**  
Instead of creating a large class that handles database operations, business logic, validation, logging, and notifications, design patterns help separate these responsibilities into appropriate components.

---

## 🧩 Categories of Design Patterns

Design patterns are commonly divided into three major categories:

1. **Creational Patterns** — object creation  
2. **Structural Patterns** — object composition  
3. **Behavioral Patterns** — communication between objects  

```mermaid
flowchart TD
	Patterns[Design Patterns]
	Patterns --> Creational[Creational\nObject creation]
	Patterns --> Structural[Structural\nObject composition]
	Patterns --> Behavioral[Behavioral\nObject communication]
```

See the dedicated pages for each category:

- 🏗️ [Creational Patterns](Creational-Patterns)  
	- [🔒 Singleton](Singleton)
	- [🏭 Factory](Factory)
	- [🏭 Abstract Factory](Abstract-Factory)
	- [🧱 Builder](Builder)
- 🧱 [Structural Patterns](Structural-Patterns)  
	- [🌳 Composite](Composite)
	- [🪶 Flyweight](Flyweight)
- 🔄 [Behavioral Patterns](Behavioral-Patterns)
	- [🧭 Strategy](Strategy)
	- [🎯 Command](Command)
	- [👀 Observer](Observer)
	- [🔀 State](State)
	- [📋 Template Method](Template-Method)
	- [🚶 Iterator](Iterator)
	- [⛓️ Chain of Responsibility](Chain-of-Responsibility)
	- [🤝 Mediator](Mediator)
- 🗄️ [Data Access Patterns](Data-Access)
	- [Repository and Unit of Work](Data-Access)
	- [Lazy Loading](Data-Access)
	- [Entity Framework Core](EF-Core-Overview)