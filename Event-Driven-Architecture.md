# ⚡ Event-Driven Architecture

![Event-driven architecture flow](assets/event-driven-architecture.svg)

![Azure](https://img.shields.io/badge/Azure-Event--Driven%20Architecture-0078D4?logo=microsoftazure&logoColor=white)
![Category](https://img.shields.io/badge/Category-Cloud%20Architecture-0B7285)

## 📌 Intent

Event-driven architecture (EDA) lets independently deployable components communicate through events rather than calling one another directly. An **event** records a fact that has already occurred, such as `OrderPlaced`, `FileUploaded`, or `ShipmentDelivered`.

The producer publishes the event without knowing which consumers will use it. A broker routes or stores the event, and consumers process it asynchronously. This separation supports independent scaling, incremental feature development, and resilience when a downstream service is temporarily unavailable.

EDA is an architectural style, not a guarantee of real-time behavior or exactly-once processing. A production design must still define event contracts, delivery semantics, retries, duplicate handling, ordering, observability, and ownership.

## 🛒 Real-World Scenario: E-Commerce Order Fulfillment

An online retailer accepts an order through its checkout API. The checkout service records the order and publishes an `OrderPlaced` event. It does not synchronously call every team that needs to react to the order.

Independent consumers can then:

- Reserve inventory and publish `InventoryReserved` or `InventoryUnavailable`.
- Charge the customer's payment method.
- Start fulfillment and send the warehouse a picking request.
- Send a confirmation email or push notification.
- Update a sales analytics stream.
- Notify a customer-facing tracking view through a real-time API.

If the notification provider is unavailable, the order service can still accept orders. The notification consumer retries or moves the event to a dead-letter destination without blocking inventory or payment processing. Each consumer can scale according to its own workload and can be deployed without changing the producer's implementation.

## 🧱 Core Components

| Component | Responsibility |
| --- | --- |
| **Producer** | Creates a durable, versioned event after a business fact occurs. |
| **Event broker** | Routes, buffers, or retains events and applies delivery, retry, and access rules. |
| **Consumer** | Handles an event and performs an isolated side effect or projection update. |
| **Event contract** | Defines the event name, payload, version, identifiers, and timestamps. |
| **Dead-letter destination** | Preserves events that cannot be processed after the configured retry policy. |
| **Observability** | Connects producer, broker, and consumer activity with correlation IDs and metrics. |

## ☁️ Azure Services and Workload Fit

| Azure service | Best fit | Key design concern |
| --- | --- | --- |
| **Azure Event Grid** | Discrete notifications and reactive integrations, such as a blob-created event or a domain event with multiple subscribers. | Use explicit event schemas, retry policies, dead-lettering, and idempotent handlers. |
| **Azure Event Hubs** | High-throughput telemetry and streaming workloads that need partitions and replay within the retention period. | Choose a partition key carefully and checkpoint consumer progress. |
| **Azure Service Bus** | Commands and business workflows that require queues, sessions, transactions, or richer delivery controls. | Distinguish a command addressed to a handler from an event broadcast to interested subscribers. |
| **Azure Functions** | Serverless event consumers and lightweight transformations. | Keep handlers short, observable, and safe to retry. |
| **Azure Data Factory** | Data movement and pipeline orchestration triggered by schedules or Event Grid notifications. | Keep analytical transformation and event-driven business behavior in their appropriate services. |

Event Grid is generally a push-oriented notification service. Event Hubs is a partitioned event stream with consumer groups and offset management. Service Bus is often a better choice when the message represents work that must be completed by one logical processor or when workflow features are central to the design.

## 💻 Event Contract and Consumer Example

Use a stable envelope and include enough metadata to trace, validate, and deduplicate processing. The payload should describe a business fact rather than expose a database entity as an accidental API.

```csharp
public sealed record OrderPlaced(
	Guid EventId,
	string EventType,
	int SchemaVersion,
	Guid OrderId,
	string CustomerId,
	decimal Total,
	DateTimeOffset OccurredAt,
	string CorrelationId);

public sealed class OrderPlacedHandler(IOrderProjection projection)
{
	public async Task HandleAsync(
		OrderPlaced message,
		CancellationToken cancellationToken)
	{
		if (await projection.HasProcessedAsync(message.EventId, cancellationToken))
		{
			return;
		}

		await projection.RecordOrderAsync(
			message.OrderId,
			message.CustomerId,
			message.Total,
			cancellationToken);

		await projection.MarkProcessedAsync(message.EventId, cancellationToken);
	}
}
```

The processed-event check makes the handler idempotent when the broker redelivers a message. In a real implementation, record the event ID and the projection update in one local transaction where possible. Validate the schema before invoking business logic and preserve the correlation ID in logs and downstream messages.

## 🔁 Delivery and Reliability

Most event brokers provide **at-least-once delivery**: a consumer may receive the same event more than once. Design every side effect accordingly.

- Use an event ID or business idempotency key to detect duplicates.
- Configure bounded retries with exponential backoff for transient failures.
- Dead-letter poison messages and alert on sustained consumer failure.
- Keep events immutable; publish a new event when a new fact occurs.
- Version contracts additively where possible and retain compatibility during rollout.
- Define ordering only where the business requires it. Partition or group related events using a stable key such as `OrderId`.
- Store consumer checkpoints or offsets after successful processing, not before.
- Propagate correlation and causation IDs to make distributed workflows diagnosable.

An event is not a distributed transaction. If placing an order requires payment, inventory, and fulfillment to converge, use a saga or process manager with compensating actions. Durable Functions can coordinate long-running steps, but each step must still be independently retryable and observable.

## 🧭 Event Sourcing and the Outbox Pattern

EDA does not require event sourcing. In a conventional design, the service stores its current state and publishes integration events. **Event sourcing** stores state changes as the primary record and rebuilds projections by replaying those events; it is useful when a complete business history and temporal reconstruction are requirements, but it adds operational and modeling complexity.

The **transactional outbox** pattern addresses a common failure between saving state and publishing an event. The producer writes the business change and an outbox record in the same database transaction. A background publisher forwards unsent outbox records to the broker and marks them published. Consumers still need idempotency because publishing or delivery can be retried.

## ✅ Practical Design Checklist

Before introducing an event-driven boundary, verify:

1. The event represents a meaningful business fact and has a clear owner.
2. Consumers can tolerate duplicate delivery and temporary broker or dependency failures.
3. The contract has a version, event ID, occurrence time, and correlation information.
4. Retry, dead-letter, replay, retention, and ordering behavior are explicit.
5. Monitoring can identify lag, failed deliveries, duplicate rates, and processing duration.
6. A synchronous request is not being hidden behind an event when the caller needs an immediate business decision.

## 📝 Summary

Event-driven architecture separates producers from consumers through durable, explicit events. Azure Event Grid suits reactive notifications, Event Hubs suits partitioned streams, and Service Bus suits command-oriented workflows. The strongest designs combine stable contracts with idempotent consumers, deliberate delivery policies, observability, and a clear choice between eventual and immediate consistency.

## 🔗 Related Pages

- [Cloud and Deployment](Cloud-Deployment)
- [Azure Fundamentals](Azure-Fundamentals)
- [Azure Event Grid](Azure-Event-Grid)
- [Azure Data Factory](Azure-Data-Factory)
- [Azure API Management](Azure-API-Management)
- [Behavioral Patterns](Behavioral-Patterns)
- [Observer](Observer)
- [Mediator](Mediator)
- [Command](Command)
- [Data Persistence](Data-Persistence)
- [Data Access Patterns](Data-Access)
- [Patterns and Architecture](Patterns-Architecture)