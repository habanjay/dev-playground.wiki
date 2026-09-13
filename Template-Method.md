![C#](https://img.shields.io/badge/C%23-12%2B-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![Category](https://img.shields.io/badge/Category-Behavioral%20Patterns-0B7285)

# 📋 Template Method Pattern

![Template Method Pattern Diagram](assets/template-method-pattern.svg)

## 📌 Intent

The Template Method pattern defines the structure of an algorithm in one place while allowing individual steps to vary in subclasses. The base class owns the process sequence, and each subclass supplies the step-specific behavior.

This pattern is useful when:

- A stable workflow should be enforced across multiple implementations.
- Only a few algorithm steps differ between related classes.
- A framework must expose extension points while preserving the overall order of operations.
- You want to remove duplication without giving every subclass control over the entire workflow.

## 🍽️ Real-World Scenario: Healthcare Appointment Service

A healthcare scheduling service manages appointment creation for specialists, primary care clinics, and telehealth teams. Every appointment follows a common lifecycle:

1. Validate the requested time slot.
2. Verify the patient and provider eligibility rules.
3. Reserve the appointment.
4. Send a confirmation message.
5. Record the appointment in the patient history.

The high-level flow is identical across appointment types, but the detailed implementation changes. A specialist appointment may require a provider-specific referral check. A telehealth visit may verify that a video consultation room is available. A clinic visit may need a front-desk reminder call.

The appointment service can place the lifecycle sequence into a `AppointmentWorkflow` base class and allow the concrete appointment classes to override only the step-specific hooks, such as `ValidateClinicalRequirements()` or `CreateSchedulingMessage()`.

## 🏗️ Pattern Structure

Template Method usually has two pieces:

- Abstract base class: defines the template method and the order of the algorithm.
- Concrete subclass: overrides the steps that may vary.

The skeleton method remains fixed. The implementation details are delegated to subclass hooks and abstract methods. This preserves the algorithm structure while keeping the extension points local to the subclass.

## 💻 Example Model

```csharp
public abstract class AppointmentWorkflow
{
    public void Schedule(Appointment appointment)
    {
        ValidateAvailability(appointment);
        VerifyEligibility(appointment);
        ReserveSlot(appointment);
        SendConfirmation(appointment);
        RecordHistory(appointment);
    }

    protected abstract void ValidateAvailability(Appointment appointment);
    protected abstract void VerifyEligibility(Appointment appointment);

    protected virtual void ReserveSlot(Appointment appointment)
    {
        appointment.Status = "Reserved";
    }

    protected virtual void SendConfirmation(Appointment appointment)
    {
        // default confirmation path
    }

    protected virtual void RecordHistory(Appointment appointment)
    {
        // default audit path
    }
}
```

Concrete classes such as `ClinicAppointmentWorkflow`, `SpecialistAppointmentWorkflow`, and `TelehealthAppointmentWorkflow` override the required methods while sharing the same lifecycle order.

## 🧭 Practical Explanation

Template Method encourages reuse through an explicit workflow. The parent class handles the sequencing. The child classes decide how to perform the variable steps.

That brings several design benefits:

- The process order stays consistent across all implementations.
- Duplicate workflow logic is pulled into one central method.
- Subclasses can adapt only the parts of the algorithm that truly differ.
- The application is more open to extension and less likely to drift into inconsistent step ordering.

The tradeoff is that the process shape becomes relatively fixed. If a new workflow must change the order of steps, it may need a new subclass or a different pattern altogether. This is why the template method is best used when the algorithm skeleton is already known and stable.

## 🔗 Related Pages

Related behavioral pages: [Strategy](Strategy), [Command](Command), [Observer](Observer), [Mediator](Mediator), [Null Object](Null-Object), [Specification](Specification), [State](State), and [Visitor](Visitor).

Related creational pages: [Singleton](Singleton), [Factory](Factory), [Abstract-Factory](Abstract-Factory), [Builder](Builder), and [Prototype](Prototype).
