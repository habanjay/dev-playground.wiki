![Singleton Pattern Diagram](assets/singleton-pattern.svg)

![C#](https://img.shields.io/badge/C%23-12%2B-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![Pattern](https://img.shields.io/badge/Pattern-Singleton-0B7285)

Ensures a class has only one instance and provides a global point of access.

---

## ✅ When to Use

- Shared resources (logging, configuration, caching)
- Expensive objects that should not be recreated
- Global state (use sparingly)

## ⚠️ When Not to Use

- When dependency injection is available
- When global state harms testability

---

## 💻 C# Example

```csharp
public sealed class AppConfig
{
    private static readonly Lazy<AppConfig> _instance =
        new(() => new AppConfig());

    public static AppConfig Instance => _instance.Value;

    private AppConfig() { }

    public string Environment => "Production";
}
```

## 🧱 Class Structure

```text
+------------------+
|   AppConfig      |
|------------------|
| - private ctor   |
| + Instance       |
+------------------+
```

## 🗺️ Class Diagram

```mermaid
classDiagram
class AppConfig {
    -AppConfig()
    +Instance : AppConfig
}
```

## 🌍 Real-World Usage

- **ASP.NET Core:** Global configuration loader
- **Microservices:** Shared static metadata
- **EF Core:** Global value converters
