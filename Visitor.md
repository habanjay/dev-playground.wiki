# 🧭 Visitor Pattern

![Visitor Pattern Diagram](assets/visitor-pattern.svg)

## 📌 Intent

The Visitor pattern separates an operation from the object structure it evaluates. It lets you add behavior over a collection of unrelated element types without forcing those element classes to carry the new algorithm directly.

The pattern is useful when:

- A stable object structure needs new operations added over time.
- Different element types expose different interfaces, but they must share one traversal workflow.
- A team wants to keep the domain model focused while collecting related algorithms in separate visitors.
- You need to gather accumulated state while walking a heterogeneous object graph.

## 🏥 Real-World Scenario: Healthcare Appointment Service

Consider a healthcare operations team that runs an appointment and billing service. The service manages several kinds of scheduling and patient-facing objects: appointment records, provider schedules, care-plan allocations, and insurance coverage records.

The team needs to build several cross-cutting reports without modifying the domain objects for every new requirement:

- A billing visitor calculates patient charges and provider compensation.
- A care-coverage visitor checks appointment eligibility against insurance rules.
- A scheduling visitor compiles appointment utilization by provider and location.

The domain model already exists and should stay stable. The visitor design gives the reporting layer a clean place to collect behavior while the appointment, provider, and care objects continue to expose only their own responsibilities.

## 🧩 Pattern Structure

The Visitor pattern usually has four moving parts:

- **Visitor**: declares a visit operation for each concrete element type.
- **Concrete Visitor**: implements the algorithm that should run for the elements.
- **Element**: declares an accept method that receives a visitor.
- **Object Structure**: traverses the elements and routes each one to the appropriate visitor method.

The important idea is double dispatch: the element accepts the visitor, and the visitor then executes the appropriate class-specific algorithm.

## 💻 Example Model

```csharp
public interface IElement
{
    void Accept(IVisitor visitor);
}

public interface IVisitor
{
    void VisitAppointment(AppointmentRecord record);
    void VisitProviderSchedule(ProviderSchedule schedule);
}

public class AppointmentRecord : IElement
{
    public string PatientId { get; set; }
    public decimal Charge { get; set; }

    public void Accept(IVisitor visitor)
    {
        visitor.VisitAppointment(this);
    }
}

public class ProviderSchedule : IElement
{
    public string ProviderId { get; set; }
    public int VisitCapacity { get; set; }

    public void Accept(IVisitor visitor)
    {
        visitor.VisitProviderSchedule(this);
    }
}

public class BillingVisitor : IVisitor
{
    public decimal TotalCharges { get; private set; }

    public void VisitAppointment(AppointmentRecord record)
    {
        TotalCharges += record.Charge;
    }

    public void VisitProviderSchedule(ProviderSchedule schedule)
    {
        // Provider schedule logic can also be evaluated here.
    }
}
```

The object structure can be a list, collection, or composite that calls `Accept` for each record and then runs the selected visitor over the concrete elements.

## 🛠️ Practical Explanation

The Visitor pattern is most useful when the algorithm must vary by concrete object type, and the object hierarchy itself must remain stable. In a healthcare scheduling service, one visitor can produce billing totals, another can generate patient eligibility reports, and a third can assemble operational capacity reports.

That separation of concerns keeps the model from growing crowded with unrelated responsibilities. A patient appointment can remain a record about the schedule, patient identity, provider, and billing amount. The behavior for pricing, coverage, or utilization is moved into a visitor where it can be grouped with related algorithms.

This style also creates a very clear extension point. A new requirement such as a patient experience report can be added as a new visitor rather than by editing every appointment-related class.

The main drawback is that adding a new element type means updating the visitor interface and the visitor implementations that depend on it. This coupling is the trade-off for the pattern’s strong separation of operations from the elements they visit.

## 🔗 Related Pages

- [Strategy](Strategy)
- [Command](Command)
- [Observer](Observer)
- [Mediator](Mediator)
- [Chain-of-Responsibility](Chain-of-Responsibility)
- [Null Object](Null-Object)
- [Specification](Specification)
- [State](State)
- [Template Method](Template-Method)

## 🧾 Summary

The Visitor pattern expresses a reusable operation across a defined object structure. The behavior stays outside the domain elements, and the element classes participate by accepting the visitor. In a mature system, that structure is useful when the model is stable but the operations need to evolve independently and remain easy to test.
