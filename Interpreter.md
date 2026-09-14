# 🧠 Interpreter Pattern

![Interpreter Pattern Diagram](assets/interpreter-pattern.svg)

![C#](https://img.shields.io/badge/C%23-12%2B-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![Category](https://img.shields.io/badge/Category-Behavioral%20Patterns-0B7285)

## 📌 Intent

The Interpreter pattern defines a grammar for a small language and represents that grammar as an object structure. Each expression interprets part of an input sentence, while a shared context carries the input and result.

It is a good fit when a language has a small, stable grammar and expressions can be represented as an abstract syntax tree. It is usually not the right choice for a large language, where a parser generator or a dedicated parsing library will be easier to maintain.

## 🚚 Real-World Scenario: Shipment Routing Rules

A logistics platform lets operations teams create simple routing rules such as:

```text
destination == "CA" AND weight <= 20
```

The platform can parse the rule into terminal expressions for `destination` and `weight`, then combine them with a non-terminal `AndExpression`. Each shipment is evaluated against the same grammar without putting every customer-specific combination into a growing conditional statement.

## 🏗️ Pattern Structure

The pattern typically has four collaborators:

- **Abstract Expression:** declares `Interpret` for every expression in the grammar.
- **Terminal Expression:** interprets a basic symbol, such as a field comparison or literal value.
- **Non-terminal Expression:** combines other expressions, often recursively, such as `AND` or `OR`.
- **Context:** contains the input values and any state shared during interpretation.

The client builds the expression tree and invokes the root expression. The tree is an instance of the [Composite](Structural-Patterns) idea: leaf nodes interpret values, while composite nodes interpret their children.

## 💻 Code Example

```csharp
public sealed record ShipmentContext(string Destination, decimal WeightKg);

public interface IShipmentExpression
{
    bool Interpret(ShipmentContext context);
}

public sealed class DestinationExpression(string expected) : IShipmentExpression
{
    public bool Interpret(ShipmentContext context)
        => context.Destination.Equals(expected, StringComparison.OrdinalIgnoreCase);
}

public sealed class MaximumWeightExpression(decimal maximumKg) : IShipmentExpression
{
    public bool Interpret(ShipmentContext context)
        => context.WeightKg <= maximumKg;
}

public sealed class AndExpression(
    IShipmentExpression left,
    IShipmentExpression right) : IShipmentExpression
{
    public bool Interpret(ShipmentContext context)
        => left.Interpret(context) && right.Interpret(context);
}
```

The client composes a rule and evaluates it against a shipment:

```csharp
IShipmentExpression eligibleForCanada = new AndExpression(
    new DestinationExpression("CA"),
    new MaximumWeightExpression(20m));

var shipment = new ShipmentContext("CA", 12.5m);
var canUseRoute = eligibleForCanada.Interpret(shipment);
```

`DestinationExpression` and `MaximumWeightExpression` are terminal expressions. `AndExpression` is a non-terminal expression because it contains and evaluates other expressions.

## 🧭 Practical Explanation

The client does not need to know how each grammar rule is evaluated. It only needs to construct a valid expression tree. A parser can build that tree from text, or application code can build it directly when the rule set is known at compile time.

The pattern is related to [Specification](Specification), which also represents business predicates as composable objects. Use Specification when the main goal is reusable business rules or query predicates. Use Interpreter when the system must model and evaluate a language with explicit grammar and syntax-tree nodes. [Rules Engine](Rules-Engine-Pattern) is a useful alternative when independent rules are evaluated as a collection rather than as a recursive expression tree.

## ✅ Use Cases

- Small query and filter languages.
- Mathematical expression evaluators and calculators.
- Command-line or configuration expression parsing.
- Policy languages for routing, eligibility, and feature flags.
- Translating a structured expression into another representation.

Regular expressions, LINQ providers, and compilers use related ideas, although production implementations generally add tokenization, parsing, validation, and an optimized intermediate representation.

## ⚠️ Consequences

Benefits:

- Grammar rules are explicit and easy to extend for a small language.
- Each expression can be tested independently.
- Recursive composition supports nested conditions without a large conditional method.

Trade-offs:

- A class hierarchy can grow quickly as the grammar becomes more complex.
- Parsing, validation, and error reporting still need dedicated design.
- Direct interpretation is often slower than compiling the syntax tree to an optimized form.

## 🔗 Related Pages

- [Behavioral Patterns](Behavioral-Patterns)
- [Specification](Specification)
- [Rules Engine](Rules-Engine-Pattern)
- [Strategy](Strategy)
- [Command](Command)
- [Iterator](Iterator)
- [Visitor](Visitor)
- [Structural Patterns](Structural-Patterns)
- [Design Patterns](Design-Patterns)

## 📝 Summary

The Interpreter pattern represents a small language as an expression tree. Terminal expressions interpret basic symbols, non-terminal expressions combine them, and a context supplies the values being evaluated. It keeps simple grammars extensible, but larger grammars are usually better served by parser libraries or generated syntax trees.
