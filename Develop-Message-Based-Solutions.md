# 📨 Message-Based Solutions in Azure

![Message-based architecture](assets/event-driven-architecture.svg)

![Azure](https://img.shields.io/badge/Azure-Messaging-0078D4?logo=microsoftazure&logoColor=white)
![Category](https://img.shields.io/badge/Category-Integration-0B7285)

## 📌 Intent

Message-based solutions let applications communicate without requiring every component to be available at the same time. A producer publishes data or work to a managed service, and one or more consumers process it according to an explicit delivery, ordering, retry, and retention policy.

The most important design decision is whether the payload is a **notification about something that happened**, a **stream of event data**, or **work that a consumer is expected to complete**:

- Use [Azure Event Grid](Azure-Event-Grid) for discrete event distribution and reactive integrations.
- Use [Azure Event Hubs](Azure-Event-Hubs) for high-throughput event streams, telemetry, and parallel consumers.
- Use Azure Service Bus for commands and enterprise workflows that need queues, sessions, transactions, or richer delivery controls.
- Use Azure Storage Queues for simple, durable, high-volume asynchronous work.

## 🛒 Real-World Scenario: E-Commerce Order Fulfillment

An online retailer accepts an order through its checkout API. The checkout service should respond quickly, while inventory, payment, fulfillment, notifications, and analytics continue independently.

| Requirement | Appropriate service | Why |
| --- | --- | --- |
| Notify several systems that an order was placed | Azure Event Grid | Independent subscriptions can react to a discrete business event. |
| Process a large stream of click and telemetry data | Azure Event Hubs | Partitions and consumer groups support high-throughput parallel processing. |
| Reserve inventory exactly once per order command | Azure Service Bus | Queues, duplicate detection, sessions, transactions, and dead-lettering support business workflows. |
| Generate a large batch of exports overnight | Azure Storage Queues | Simple, durable storage supports asynchronous workers and long-lived backlogs. |

The order service should not assume that every consumer completes immediately. Consumers need idempotency, retries, dead-letter handling, and observable correlation IDs. A message broker improves independence, but it does not remove the need to define failure behavior.

## ⚖️ Messages and Events

Messages and events are both data exchanged between systems, but their intent differs:

| Data type | Meaning | Typical Azure service | Example |
| --- | --- | --- | --- |
| **Event** | A fact that has already occurred. The publisher does not require a particular consumer to act. | Azure Event Grid | `OrderPlaced` notifies inventory, analytics, and notifications. |
| **Event data** | A continuous stream of telemetry or operational records. Consumers read the stream independently. | Azure Event Hubs | Checkout latency and web activity are processed by several analytics applications. |
| **Command message** | Work addressed to a logical consumer or capability. The sender expects processing according to a contract. | Azure Service Bus | `ReserveInventory` must be handled by the inventory workflow. |
| **Queue message** | Work buffered for asynchronous processing, with simple service semantics. | Azure Storage Queues | A worker generates an order export from a durable backlog. |

## 🧱 Service Comparison

| Service | Primary purpose | Strengths | Important boundary |
| --- | --- | --- | --- |
| **Azure Event Grid** | Discrete event routing | Subscription filters, push delivery, retries, and dead-letter destinations | Not a general-purpose work queue or high-volume stream. |
| **Azure Event Hubs** | Distributed event streaming | Partitions, consumer groups, batching, retention, and replay within retention | Ordering is limited to a partition; it does not provide a business transaction. |
| **Azure Service Bus** | Enterprise messaging and commands | Queues, topics, subscriptions, sessions, transactions, duplicate detection, and dead-letter queues | Better for valuable workflow messages than for massive retained collections. |
| **Azure Storage Queues** | Simple asynchronous work storage | Large durable backlogs, visibility timeouts, and a simple operational model | Does not provide the richer ordering and transaction features of Service Bus. |

### Event Grid

Event Grid routes events from Azure resources or application-owned topics to handlers such as Azure Functions, Logic Apps, Event Hubs, Service Bus, Storage Queues, or HTTPS webhooks. Subscription filters allow each consumer to receive only the event types or subjects it owns.

Delivery is at least once. Handlers must tolerate duplicates, return success only after durable work is recorded, and use dead-letter storage for events that cannot be delivered after retries.

### Event Hubs

Event Hubs stores an append-only stream inside a namespace. Producers write events to partitions, and consumers read them through consumer groups. A partition preserves order only within that partition; a partition key such as `orderId` keeps related events together.

Consumer groups provide independent views of the stream. Each processing application should normally have its own group, while multiple instances in one group share partitions. Checkpoints stored in Blob Storage allow a processor to resume after a restart.

Event Hubs retention is intended for stream processing and short-term replay, not as the system of record. Use [Azure Data Factory](Azure-Data-Factory) or another data platform to move data to long-term storage when required.

### Azure Service Bus

Service Bus is suited to valuable commands and workflow messages. Queues distribute work among competing consumers, while topics and subscriptions distribute a message to multiple filtered subscribers.

Use Service Bus when the workflow needs features such as:

- FIFO processing through sessions and an appropriate session key.
- Duplicate detection and dead-letter queues.
- Transactions across supported Service Bus operations.
- Deferred messages, scheduled delivery, or request/reply workflows.
- Larger message bodies and enterprise-oriented delivery controls.

Service Bus still provides at-least-once behavior in common failure cases. Consumers must remain idempotent even when duplicate detection is enabled.

### Azure Storage Queues

Storage Queues provide a simple REST-based queue backed by Azure Storage. A consumer retrieves a message, which becomes temporarily invisible for the visibility timeout. The consumer deletes the message after successful processing. If it fails to delete the message, it becomes visible again for another attempt.

This model works well for large backlogs, batch processing, and workflows where simple progress tracking is more important than sessions or transactions. `peek` can inspect messages without changing their dequeue state; a `get` operation changes visibility and increments the dequeue count.

Storage Queue processing is not a strict global FIFO guarantee. Design consumers for reordering, retries, and duplicate delivery unless the business workflow supplies its own coordination.

## 💻 .NET Service Bus Example

The following worker sends an inventory command and processes messages with an explicit completion boundary. In deployed applications, prefer Microsoft Entra ID and managed identity over connection strings.

Install `Azure.Messaging.ServiceBus`:

```csharp
using Azure.Identity;
using Azure.Messaging.ServiceBus;

var fullyQualifiedNamespace = "retail-messaging.servicebus.windows.net";
var queueName = "inventory-commands";

await using var client = new ServiceBusClient(
    fullyQualifiedNamespace,
    new DefaultAzureCredential());

await using var sender = client.CreateSender(queueName);
var command = new ServiceBusMessage("{\"orderId\":\"ORD-10482\",\"sku\":\"SKU-483\",\"quantity\":2}")
{
    Subject = "ReserveInventory",
    MessageId = "ORD-10482-inventory",
    ContentType = "application/json"
};

await sender.SendMessageAsync(command);

await using var processor = client.CreateProcessor(queueName);
processor.ProcessMessageAsync += async args =>
{
    var orderId = args.Message.MessageId.Split('-')[0];

    if (!await InventoryAlreadyReservedAsync(orderId))
    {
        await ReserveInventoryAsync(args.Message.Body.ToString());
    }

    await args.CompleteMessageAsync(args.Message);
};

processor.ProcessErrorAsync += args =>
{
    Console.Error.WriteLine(args.Exception.Message);
    return Task.CompletedTask;
};

await processor.StartProcessingAsync();
await Task.Delay(Timeout.InfiniteTimeSpan);

static Task<bool> InventoryAlreadyReservedAsync(string orderId) => Task.FromResult(false);
static Task ReserveInventoryAsync(string command) => Task.CompletedTask;
```

The idempotency check represents a durable store or reservation record in a real application. Complete the message only after the business side effect succeeds. A transient failure should leave the message available for retry; a poison message should eventually be moved to the dead-letter queue for diagnosis.

## 🔐 Reliability and Security

- Prefer Microsoft Entra ID, managed identities, and least-privilege data-plane roles.
- Keep connection strings and access keys in Key Vault or another secret manager; never commit them to the repository.
- Define event and message contracts with stable IDs, type names, schema versions, timestamps, and correlation IDs.
- Make consumers idempotent because retries and redelivery can repeat side effects.
- Configure retry limits, visibility timeouts, dead-letter handling, and replay procedures deliberately.
- Monitor throughput, throttling, consumer lag, queue depth, delivery failures, processing duration, and dead-letter volume.
- Use the transactional outbox pattern when a database change and message publication must not silently diverge. See [Event-Driven Architecture](Event-Driven-Architecture).
- Keep sensitive data out of message bodies and logs; messages can be retained and replayed by more systems than the original request.

## ✅ Practical Selection Checklist

Before choosing a messaging service, answer:

1. Is the payload a notification, a stream record, or work addressed to a consumer?
2. Does the consumer need push delivery, polling, or independent replay?
3. What ordering boundary matters: none, a business entity, a session, or a whole stream?
4. What are the retention, throughput, message size, and backlog requirements?
5. How will retries, duplicates, poison messages, and dead letters be handled?
6. Does the workflow require transactions, duplicate detection, sessions, or scheduled delivery?
7. Which identity publishes, receives, manages, and monitors the resource?
8. What metrics and correlation data will prove that the message was processed correctly?

## 📝 Summary

Azure messaging services solve different integration problems. Event Grid distributes discrete facts, Event Hubs ingests partitioned streams, Service Bus coordinates valuable commands and enterprise workflows, and Storage Queues provide simple durable asynchronous work storage. The correct choice follows from the message's intent, delivery guarantees, ordering needs, scale, retention, and operational controls rather than from the service name alone.

## 🔗 Related Pages

- [Cloud and Deployment](Cloud-Deployment)
- [Azure Fundamentals](Azure-Fundamentals)
- [Event-Driven Architecture](Event-Driven-Architecture)
- [Azure Event Grid](Azure-Event-Grid)
- [Azure Event Hubs](Azure-Event-Hubs)
- [Azure Data Factory](Azure-Data-Factory)
- [Data Persistence](Data-Persistence)
- [Data Access Patterns](Data-Access)
- [Security](Security)
- [DevOps and CI/CD](DevOps-CICD)
