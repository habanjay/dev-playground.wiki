# Circuit Breaker Pattern in .NET

![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![Polly](https://img.shields.io/badge/Polly-Resilience-0B7285)

Prevent cascading failures in microservices by stopping repeated calls to a failing service, allowing it time to recover, and restoring normal operation once healthy.

## 📌 Why Use a Circuit Breaker?

Service failures are inevitable: network issues, downstream outages, latency spikes, or dependency failures. Without protection, repeated calls to a failing service can:

- Exhaust resources
- Increase latency
- Cause cascading failures
- Slow down or crash upstream services

A circuit breaker fails fast, protects the system, and improves resilience.

## 🧩 Circuit Breaker Flow

```mermaid
stateDiagram-v2
    [*] --> Closed

    Closed --> Open: Failure threshold exceeded
    Open --> HalfOpen: Wait duration elapsed
    HalfOpen --> Closed: Test request succeeds
    HalfOpen --> Open: Test request fails
```

## ⚠️ The Problem Without a Circuit Breaker

**Scenario:** Client -> Order Service -> Payment Service (down)

Repeated calls result in:

- Timeouts
- Errors
- Increased latency
- System slowdown
- Potential full-system failure

## 🔌 How a Circuit Breaker Works

### Closed: Normal Operation

- Requests pass through normally.
- Failures are counted.
- If failures exceed the threshold, the circuit opens.

### Open: Fail Fast

- Requests fail immediately.
- No calls are made to the failing service.
- After a configured break duration, the circuit becomes half-open.

### Half-Open: Testing Mode

- A limited number of test requests are allowed.
- If a test succeeds, the circuit closes.
- If a test fails, the circuit opens again.

## 🔄 State Transitions

```text
CLOSED -> (failures exceed threshold) -> OPEN
OPEN -> (after wait duration) -> HALF-OPEN
HALF-OPEN -> (success) -> CLOSED
HALF-OPEN -> (failure) -> OPEN
```

## 🔁 Circuit Breaker and Retry

Use retry for transient failures and a circuit breaker for persistent failures.

```text
Request -> Retry -> Circuit Breaker -> External Service
```

Blind retries can worsen outages, so combine these patterns thoughtfully.

```mermaid
flowchart LR
    Client[Client] --> Retry[Retry]
    Retry --> Breaker{Circuit Breaker}
    Breaker -->|Closed| Service[External Service]
    Breaker -->|Open| Fallback[Fallback Response]
    Service -->|Failure| Breaker
```

## 🛠️ Implementation in .NET with Polly

### Circuit Breaker Policy

```csharp
var breakerPolicy = Policy
    .Handle<HttpRequestException>()
    .OrResult(r => !r.IsSuccessStatusCode)
    .CircuitBreakerAsync(
        exceptionsAllowedBeforeBreaking: 5,
        durationOfBreak: TimeSpan.FromSeconds(30),
        onBreak: (outcome, timespan) =>
            Console.WriteLine("Circuit Opened for " + timespan),
        onReset: () =>
            Console.WriteLine("Circuit Closed"),
        onHalfOpen: () =>
            Console.WriteLine("Circuit Half-Open")
    );
```

### Retry Policy

```csharp
var retryPolicy = Policy
    .Handle<HttpRequestException>()
    .WaitAndRetryAsync(3, attempt => TimeSpan.FromSeconds(2));
```

### Registering with HttpClient

```csharp
builder.Services.AddHttpClient("PaymentClient")
    .AddPolicyHandler(breakerPolicy);
```

### Usage Example

```csharp
public class PaymentService
{
    private readonly HttpClient _client;

    public PaymentService(IHttpClientFactory factory)
    {
        _client = factory.CreateClient("PaymentClient");
    }

    public async Task PayAsync(PaymentRequest req)
    {
        var response = await _client.PostAsJsonAsync("api/pay", req);
        response.EnsureSuccessStatusCode();
        var responseContent = await response.Content.ReadAsStringAsync();
    }
}
```

## 📍 When to Use a Circuit Breaker

Use it when calling:

- External APIs
- Third-party services
- Databases or caches
- High-latency or unstable services
- Any dependency with unpredictable availability

## ⭐ Best Practices

- Set appropriate failure thresholds.
- Choose a suitable break duration.
- Log and monitor circuit events.
- Provide meaningful fallback responses.
- Combine the circuit breaker with retry, timeout, and bulkhead patterns.
- Test failure scenarios thoroughly.

## 📘 Example Scenario

**Order Service -> Payment Service (down)**

If the Payment Service is down, the circuit breaker opens and the Order Service fails fast instead of waiting for timeouts.

## 🎯 Key Takeaway

A circuit breaker is a safety mechanism that:

- Prevents cascading failures
- Reduces latency
- Protects system resources
- Improves user experience
- Allows downstream services to recover
- Increases overall system resilience

## 🔗 Related Patterns

- Retry
- Timeout
- Bulkhead
- Rate limiting
- Fallback

## 📡 Monitoring and Observability

Track:

- Failure counts
- Circuit state changes
- Recovery times
- Downstream service health

Visibility helps you tune thresholds and improve resilience.

## 🛡️ Full Resilience Patterns Reference

### 1. Retry Pattern

Retry transient failures with exponential backoff.

**When to use:**

- Temporary network issues
- Rate-limited APIs
- Intermittent downstream failures

### 2. Timeout Pattern

Prevent long-running operations from blocking resources.

**When to use:**

- External API calls
- Database queries
- Any unpredictable latency

### 3. Bulkhead Pattern

Isolate resources so one failure does not sink the whole system.

**When to use:**

- High-traffic services
- Multi-tenant systems
- Thread pool isolation

### 4. Fallback Pattern

Provide an alternative response when the primary operation fails.

**When to use:**

- Non-critical operations
- Graceful degradation
- Cached or default responses

### 5. Rate Limiting

Control request volume to protect downstream services.

**When to use:**

- Public APIs
- High-traffic endpoints
- Preventing abuse

### 6. Circuit Breaker Pattern

See the main section above for the complete circuit breaker explanation.

## 📘 Polly Cheat Sheet

### Retry

```csharp
Policy.Handle<Exception>()
    .WaitAndRetryAsync(3, retry => TimeSpan.FromSeconds(2));
```

### Timeout

```csharp
Policy.TimeoutAsync(5);
```

### Circuit Breaker

```csharp
Policy.CircuitBreakerAsync(5, TimeSpan.FromSeconds(30));
```

### Fallback

```csharp
Policy.Handle<Exception>()
    .FallbackAsync(() => Task.FromResult("fallback"));
```

### Bulkhead

```csharp
Policy.BulkheadAsync(maxParallelization: 10, maxQueuingActions: 20);
```

### Wrap Policies

```csharp
var policyWrap = Policy.WrapAsync(retry, timeout, breaker);
```

## 🚀 Microservices Resilience Playbook

### 1. Protect Every External Call

Wrap all outbound calls with:

- Retry
- Timeout
- Circuit breaker

### 2. Use Bulkheads for Isolation

Separate:

- CPU-heavy tasks
- I/O-heavy tasks
- Tenant workloads

### 3. Cache Aggressively

Use:

- Redis
- MemoryCache
- Cache-aside pattern

### 4. Fail Fast and Recover Quickly

Avoid waiting for timeouts. Use fallback responses where appropriate.

### 5. Monitor Everything

Track:

- Latency
- Error rates
- Circuit states
- Retry counts

### 6. Design for Degradation

Examples:

- Show cached data
- Disable non-critical features
- Queue requests instead of failing

### 7. Test Chaos

Use:

- Fault injection
- Chaos engineering
- Simulated downstream failures
