# 🧩 Null Object Pattern

![Null Object Pattern Diagram](assets/prototype-pattern.svg)

![C#](https://img.shields.io/badge/C%23-12%2B-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![Category](https://img.shields.io/badge/Category-Behavioral%20Patterns-0B7285)

The Null Object pattern replaces the `null` sentinel with a stable, behavior-safe object that satisfies the same contract as a real collaborator. It allows code to skip repeated null checks and keep the flow of the application readable, predictable, and safer.

## 📌 Intent

The Null Object pattern is a behavioral pattern that introduces a default implementation to represent the absence of a real object. Instead of treating a missing object as a special case that must be checked everywhere, the system returns a real object that implements the same interface or base type and provides harmless default values.

This pattern is useful when:

- A collaborator may be legitimately missing without being an exceptional situation.
- Clients need to continue rendering, storing, or evaluating a workflow without a `NullReferenceException`.
- The application should keep business code simpler and remove repeated defensive branching.

## 🍽️ Real-World Scenario: Restaurant Ordering Workflow

Consider a restaurant ordering workflow that supports both registered diners and anonymous guests. The order service needs a customer profile to determine loyalty status, preferred dining preferences, and discounts. When the customer is not logged in, the profile service may return `null`.

Without a Null Object, the order summary, checkout, and notification services must constantly defend themselves with `if (profile == null)` checks. That introduces branching and makes the code harder to reason about.

A better model is to return a `NullCustomerProfile` object that implements the same `ICustomerProfile` contract. It provides defaults such as:

- `DisplayName = "Guest"`
- `LoyaltyPoints = 0`
- `IsVIP = false`
- `DietaryPreferences = []`

The rest of the ordering system can keep working by asking for the same profile interface and rendering the same customer summary safely.

## 🧱 Pattern Structure

The Null Object pattern commonly has three pieces:

- A contract such as `ICustomerProfile` or `ILearner`.
- A real implementation such as `CustomerProfile`.
- A default implementation such as `NullCustomerProfile` that implements the same contract and returns neutral values.

This shape lets calling code depend on a stable abstraction instead of checking for `null` at every boundary.

## 💻 Example Model

```csharp
public interface ICustomerProfile
{
    string DisplayName { get; }
    int LoyaltyPoints { get; }
    bool IsVip { get; }
    IReadOnlyList<string> DietaryPreferences { get; }
}

public class CustomerProfile : ICustomerProfile
{
    public string DisplayName { get; }
    public int LoyaltyPoints { get; }
    public bool IsVip { get; }
    public IReadOnlyList<string> DietaryPreferences { get; }

    public CustomerProfile(
        string displayName,
        int loyaltyPoints,
        bool isVip,
        IReadOnlyList<string> dietaryPreferences)
    {
        DisplayName = displayName;
        LoyaltyPoints = loyaltyPoints;
        IsVip = isVip;
        DietaryPreferences = dietaryPreferences;
    }
}

public class NullCustomerProfile : ICustomerProfile
{
    public string DisplayName => "Guest";
    public int LoyaltyPoints => 0;
    public bool IsVip => false;
    public IReadOnlyList<string> DietaryPreferences => Array.Empty<string>();
}
```

A service can then return the silent default object instead of returning `null`:

```csharp
public class CustomerProfileRepository
{
    public ICustomerProfile GetProfile(int profileId)
    {
        var profile = FindProfile(profileId);
        return profile ?? new NullCustomerProfile();
    }
}
```

## ⚙️ Practical Explanation

The Null Object pattern removes the burden of writing defensive `null` checks at the edges of a system. It encourages the design to express a stable contract and a well-defined fallback. That makes the code easier to read because the absence of a real object is represented by a value that already understands the behavior being requested.

This pattern is strongest when the missing object is a normal workflow condition rather than a true exceptional error. In a restaurant ordering app, a guest without an account is not a system failure. The order service should still be able to render a guest-friendly checkout experience. A `NullCustomerProfile` fulfills that need cleanly.

A balanced use of the pattern avoids hiding true bugs. When an object should never be missing, or when a missing object represents a serious failure, the code should still throw an exception. The Null Object pattern is best applied where the fallback object is meaningful and where callers can safely treat the object as present.

## 🧭 Related Patterns

The Null Object pattern is often discussed with the behavioral family because it teaches code to rely on a stable abstraction instead of branching on missing values. It complements pages such as [Strategy](Strategy), [Command](Command), [Observer](Observer), and [Mediator](Mediator) by keeping the object interaction model consistent and easy to reason about.

