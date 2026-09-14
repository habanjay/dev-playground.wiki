# 🛡️ Proxy Pattern

![Proxy Pattern Diagram](assets/proxy-pattern.svg)

![C#](https://img.shields.io/badge/C%23-12%2B-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![Category](https://img.shields.io/badge/Category-Structural%20Patterns-0B7285)

## 📌 Intent

The Proxy pattern provides a surrogate or placeholder for another object to control access to it. The proxy implements the same contract as the real subject, so clients can work with either object without knowing which one is in use.

The controlled access can support authorization, lazy creation, caching, remote communication, rate limiting, logging, or other resource-management policies.

## 🏥 Real-World Scenario: Healthcare Appointment Service

A patient portal needs to retrieve appointment details from a scheduling system. The scheduling system is remote and should only be queried for an authenticated patient. Repeated requests for the same appointment should also be served from a short-lived cache when possible.

The portal can depend on `IAppointmentService` while the application composes proxies around the remote service:

```text
CachedAppointmentProxy(
    AuthorizedAppointmentProxy(
        RemoteAppointmentService))
```

The client does not need to know whether it is calling a local implementation, a remote endpoint, or a cached response. Each proxy preserves the same interface and owns one access concern.

## 🏗️ Pattern Structure

- **Subject**: Defines the contract shared by the real subject and proxy.
- **Real Subject**: Performs the underlying operation, such as calling a scheduling API.
- **Proxy**: Implements the subject contract, holds a reference to the real subject, and controls access to it.
- **Client**: Depends on the subject contract and remains unaware of the concrete implementation.

The proxy usually forwards the operation after applying its policy. It may also avoid calling the real subject entirely, for example when the caller is unauthorized or a valid cached response exists.

## 💻 C# Example

```csharp
public sealed record Appointment(
    string Id,
    string PatientId,
    DateTimeOffset StartsAt,
    string Clinician);

public interface IAppointmentService
{
    Task<Appointment?> GetAsync(
        string appointmentId,
        string patientId,
        CancellationToken cancellationToken = default);
}

public sealed class RemoteAppointmentService(
    HttpClient httpClient) : IAppointmentService
{
    public Task<Appointment?> GetAsync(
        string appointmentId,
        string patientId,
        CancellationToken cancellationToken = default)
    {
        return httpClient.GetFromJsonAsync<Appointment>(
            $"appointments/{appointmentId}?patientId={patientId}",
            cancellationToken);
    }
}

public sealed class AuthorizedAppointmentProxy(
    IAppointmentService inner,
    IAppointmentAuthorization authorization) : IAppointmentService
{
    public Task<Appointment?> GetAsync(
        string appointmentId,
        string patientId,
        CancellationToken cancellationToken = default)
    {
        if (!authorization.CanView(patientId, appointmentId))
        {
            throw new UnauthorizedAccessException(
                "The patient cannot view this appointment.");
        }

        return inner.GetAsync(appointmentId, patientId, cancellationToken);
    }
}

public sealed class CachedAppointmentProxy(
    IAppointmentService inner,
    IMemoryCache cache) : IAppointmentService
{
    public Task<Appointment?> GetAsync(
        string appointmentId,
        string patientId,
        CancellationToken cancellationToken = default)
    {
        var key = $"appointment:{patientId}:{appointmentId}";

        return cache.GetOrCreateAsync(
            key,
            entry =>
            {
                entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(2);
                return inner.GetAsync(
                    appointmentId,
                    patientId,
                    cancellationToken);
            })!;
    }
}
```

The composition root can create the chain while the portal receives only the subject interface:

```csharp
IAppointmentService appointments = new RemoteAppointmentService(httpClient);
appointments = new AuthorizedAppointmentProxy(appointments, authorization);
appointments = new CachedAppointmentProxy(appointments, memoryCache);

var appointment = await appointments.GetAsync(
    appointmentId,
    patientId,
    cancellationToken);
```

The outer proxy is called first. If the cache misses, the authorization proxy checks access before the remote service is contacted. This ordering is part of the design and should be covered by tests.

## 🧭 Common Proxy Variants

### Virtual Proxy

A virtual proxy delays construction of an expensive object until the client actually needs it. In .NET, `Lazy<T>` is often the simplest implementation:

```csharp
public sealed class ReportProxy(Func<Report> factory) : IReport
{
    private readonly Lazy<Report> report = new(factory);

    public string Render() => report.Value.Render();
}
```

This is useful for large documents, database-backed entities, image resources, and other objects that may never be used during a request.

### Remote Proxy

A remote proxy represents an object in another process or network address space. Generated gRPC clients, REST clients, and service references commonly serve this role by hiding protocol, serialization, endpoint, and transport details behind a local contract.

### Protective Proxy

A protective proxy checks permissions before forwarding an operation. It keeps authorization rules out of clients and can prevent unauthorized calls from reaching a sensitive resource.

### Smart Proxy

A smart proxy performs additional resource management when an object is accessed. Typical responsibilities include caching, locking, reference counting, retries, metrics, auditing, and rate limiting.

## ⚙️ Practical Explanation

Use a proxy when the main concern is controlling access to an object while preserving its contract. Keep each proxy focused, especially when several policies need to be combined. Chaining an authorization proxy, cache proxy, and remote proxy is usually easier to test and replace than putting all policies into one service class.

Proxy is especially useful when:

- A resource is expensive to create or retrieve.
- A remote service should look like a local dependency.
- Access must be authorized consistently across multiple clients.
- Calls need caching, throttling, locking, retries, metrics, or auditing.
- The client should remain independent of infrastructure and transport details.

Prefer an interface or shared abstraction over inheriting directly from the real subject. Inheritance can be appropriate when an existing class cannot be changed, but it requires virtual members and creates tighter coupling to the concrete implementation.

## ✅ Benefits and Trade-Offs

Benefits:

- Controls access without changing the client or real subject.
- Keeps cross-cutting access concerns in focused classes.
- Supports lazy loading, caching, security, and remote communication.
- Allows proxy chains to be composed at the application boundary.
- Makes infrastructure behavior easier to replace and test.

Trade-offs:

- Adds another layer to the object graph and can make debugging less direct.
- Proxy ordering can change behavior, especially for caching and authorization.
- A proxy should preserve the subject's contract, error behavior, and cancellation semantics.
- Remote proxies still have network failure, latency, and availability concerns.
- A proxy that changes the interface is usually an adapter or facade instead.

## 🔍 Proxy Compared with Related Patterns

- **Adapter** changes an incompatible interface so a client can use it; [Adapter](Adapter) focuses on translation rather than access control.
- **Decorator** preserves an interface and adds responsibilities; [Decorator](Decorator) focuses on composable behavior, while Proxy focuses on controlling access.
- **Facade** provides a simpler entry point over a subsystem; [Facade](Facade) usually coordinates multiple services rather than wrapping one subject.
- **Bridge** separates an abstraction from its implementation; [Bridge](Bridge) is about independent variation rather than representing a controlled resource.
- **Flyweight** shares intrinsic state across many references; Proxy generally represents one specific subject.

## 📝 Summary

The Proxy pattern introduces a same-contract stand-in that controls access to a real subject. Virtual, remote, protective, and smart proxies address different access concerns, while proxy chaining keeps those concerns focused. In a .NET application, interfaces, `Lazy<T>`, generated service clients, and dependency injection make the pattern practical for local and distributed systems.

## 🔗 Related Pages

- [Structural Patterns](Structural-Patterns)
- [Adapter](Adapter)
- [Decorator](Decorator)
- [Facade](Facade)
- [Bridge](Bridge)
- [Strategy](Strategy)
- [Command](Command)
- [Mediator](Mediator)
- [Singleton](Singleton)
- [Factory](Factory)
- [Abstract Factory](Abstract-Factory)
- [Builder](Builder)
- [Prototype](Prototype)
- [Patterns and Architecture](Patterns-Architecture)
