# ⚡ Azure Event Hubs

![Azure Event Hubs streaming architecture](assets/event-driven-architecture.svg)

![Azure](https://img.shields.io/badge/Azure-Event%20Hubs-0078D4?logo=microsoftazure&logoColor=white)
![Category](https://img.shields.io/badge/Category-Event%20Streaming-0B7285)

## 📌 Intent

Azure Event Hubs is a managed, high-throughput service for collecting and processing event streams. It is designed for telemetry, application logs, clickstreams, and other workloads that produce a continuous flow of events from many sources.

Event Hubs separates ingestion from processing. Producers append events to a namespace, partitions provide parallel lanes for scale, and independent consumer groups allow multiple applications to read the same stream at their own pace. Events remain available for the configured retention period so consumers can catch up or replay data.

Use [Azure Event Grid](Azure-Event-Grid) for routing discrete notifications and [Event-Driven Architecture](Event-Driven-Architecture) for broader event design guidance. Event Hubs is the better fit when throughput, ordered partition reads, retention, and stream replay matter.

## 🚚 Real-World Scenario: Logistics Tracking

A logistics platform receives status updates from scanners, warehouse systems, mobile applications, and carrier integrations. During peak periods, thousands of updates can arrive every second.

The platform publishes events such as `ShipmentScanned`, `ShipmentLoaded`, and `ShipmentDelayed` to an Event Hub. Separate consumer groups provide independent processing views:

- **Tracking projection:** updates the customer-facing shipment timeline.
- **Operations analytics:** aggregates throughput, delays, and warehouse performance.
- **Fraud detection:** evaluates unusual routes or repeated status changes.
- **Data lake ingestion:** stores the stream for historical analysis through [Azure Data Factory](Azure-Data-Factory) and other analytics services.

Each consumer group maintains its own position in the stream. A temporary outage in the analytics processor does not prevent the tracking projection from continuing, and the analytics processor can resume from its last checkpoint when it returns.

## 🧱 Core Concepts

| Concept | Responsibility |
| --- | --- |
| **Namespace** | A secure resource boundary that contains one or more Event Hubs and defines shared configuration and access policies. |
| **Event Hub** | The named stream to which producers publish events. |
| **Partition** | An ordered append-only sequence within an Event Hub. Partitions enable parallel processing and determine the scope of ordering. |
| **Producer** | An application or service that publishes events. Producers can use an explicit partition key to keep related events together. |
| **Consumer group** | An independent view of an Event Hub. Each application should normally use its own consumer group. |
| **Checkpoint** | A persisted position that allows a consumer to resume after a restart or failure. |
| **Retention** | The period during which events remain available for consumers to read. Retention is not a substitute for a long-term data store. |

### Partitions and Ordering

Event Hubs provides ordering within a partition, not across the entire Event Hub. A partition key such as `shipmentId` keeps all events for one shipment in the same partition, preserving their relative order for that shipment. Avoid hot keys that send a disproportionate amount of traffic to one partition.

Partitions are also the unit of parallelism. A consumer processor can distribute partitions across several instances, but increasing application instances beyond the available partitions does not increase useful read parallelism for that hub.

### Consumer Groups and Checkpoints

A consumer group gives one processing application its own cursor through the event stream. Two applications using different consumer groups each receive the full set of retained events. Multiple instances using the same consumer group share partitions so that work is distributed rather than duplicated.

The .NET `EventProcessorClient` stores checkpoints in Azure Blob Storage. Checkpoint after the event has been processed successfully and the required side effects are durable. Checkpointing too early can lose work; checkpointing too rarely increases replay after a failure.

## 💻 .NET Producer Example

Install the Azure SDK package `Azure.Messaging.EventHubs`. Prefer Microsoft Entra ID with managed identity in deployed applications. Connection strings are shown here only to keep the example focused and must be stored in a secret manager rather than source control.

```csharp
using Azure.Messaging.EventHubs;

var connectionString = Environment.GetEnvironmentVariable("EVENT_HUBS_CONNECTION_STRING")
    ?? throw new InvalidOperationException("Event Hubs credentials are missing.");
var eventHubName = "shipment-events";

await using var producer = new EventHubProducerClient(connectionString, eventHubName);
using EventDataBatch batch = await producer.CreateBatchAsync();

foreach (var shipmentId in new[] { "SHP-1001", "SHP-1002", "SHP-1003" })
{
    var eventData = new EventData($"{{\"shipmentId\":\"{shipmentId}\",\"status\":\"Loaded\"}}");
    eventData.Properties["eventType"] = "ShipmentLoaded";
    eventData.Properties["schemaVersion"] = "1.0";
    eventData.MessageId = Guid.NewGuid().ToString("N");

    if (!batch.TryAdd(eventData))
    {
        throw new InvalidOperationException("The event does not fit in the batch.");
    }
}

await producer.SendAsync(batch);
```

Use `CreateBatchAsync` so the SDK respects the service size limit. For large or continuous workloads, send bounded batches and handle transient failures with an appropriate retry policy. Set a partition key when all events for a business entity must remain ordered.

## 🧑‍💻 .NET Consumer Example

Install `Azure.Messaging.EventHubs.Processor` and `Azure.Storage.Blobs`. The storage container must be writable by the processor identity and should be dedicated to checkpoint data for the application.

```csharp
using Azure.Identity;
using Azure.Messaging.EventHubs.Processor;
using Azure.Storage.Blobs;

var fullyQualifiedNamespace = "logistics-events.servicebus.windows.net";
var eventHubName = "shipment-events";
var consumerGroup = EventHubConsumerClient.DefaultConsumerGroupName;
var storage = new BlobContainerClient(
    new Uri("https://logisticscheckpoint.blob.core.windows.net/checkpoints"),
    new DefaultAzureCredential());

await using var processor = new EventProcessorClient(
    storage,
    consumerGroup,
    fullyQualifiedNamespace,
    eventHubName,
    new DefaultAzureCredential());

processor.ProcessEventAsync += async args =>
{
    var eventType = args.Data.Properties.TryGetValue("eventType", out var value)
        ? value
        : "Unknown";

    Console.WriteLine($"Processing {eventType}: {args.Data.EventBody}");
    await args.UpdateCheckpointAsync(args.CancellationToken);
};

processor.ProcessErrorAsync += args =>
{
    Console.Error.WriteLine($"Event processing failed: {args.Exception.Message}");
    return Task.CompletedTask;
};

await processor.StartProcessingAsync();
await Task.Delay(Timeout.InfiniteTimeSpan);
```

Production consumers should validate event schemas, make handlers idempotent, record correlation identifiers, and stop gracefully. A checkpoint confirms the processor has accepted responsibility for the event; it does not make an external database write transactional with Event Hubs.

## 🔁 Event Hubs and Event Grid

The services solve different integration problems:

| Requirement | Prefer |
| --- | --- |
| Continuous high-volume ingestion and stream replay | **Event Hubs** |
| Partitioned parallel processing | **Event Hubs** |
| Discrete resource or domain notifications | **Event Grid** |
| Subscription filters and webhook-style delivery | **Event Grid** |

They can be combined. Event Grid can react to resource changes or publish selected domain notifications, while Event Hubs can absorb the larger telemetry stream used by real-time processing and historical analytics.

## 🛡️ Security, Reliability, and Operations

- Prefer Microsoft Entra ID, managed identities, and least-privilege data-plane roles over shared access keys.
- Keep producer and consumer credentials outside source control and rotate any unavoidable secrets.
- Choose partition counts and throughput capacity from measured traffic, event size, consumer latency, and growth forecasts.
- Monitor incoming and outgoing messages, throttling, server errors, consumer lag, processing failures, and checkpoint storage.
- Treat event contracts as versioned APIs. Include a stable event ID, event type, schema version, timestamp, and correlation ID.
- Make consumers idempotent because failures can cause an event to be processed again after the last checkpoint.
- Forward retained events to durable storage when the business requires long-term audit or historical replay.

## ✅ Practical Design Checklist

Before deploying an Event Hubs integration, verify:

1. The namespace, hub, partition count, retention, and capacity match the expected workload.
2. Partition keys preserve the ordering boundary the business actually needs.
3. Each independent application has its own consumer group.
4. Checkpoints are stored in a durable, secured Blob Storage container.
5. Consumers validate contracts, handle duplicates, and expose processing lag.
6. Failed events can be diagnosed and replayed without creating unsafe duplicate side effects.
7. Long-term retention requirements are handled by storage or an analytics platform rather than by Event Hubs alone.

## 📝 Summary

Azure Event Hubs provides scalable event ingestion through partitioned streams, independent consumer groups, configurable retention, and checkpoint-based processing. It is a strong foundation for telemetry, logs, and operational streams when applications need high throughput and controlled replay. Reliable designs combine explicit partitioning and event contracts with secure identities, idempotent consumers, durable checkpoints, and observable operations.

## 🔗 Related Pages

- [Cloud and Deployment](Cloud-Deployment)
- [Azure Fundamentals](Azure-Fundamentals)
- [Event-Driven Architecture](Event-Driven-Architecture)
- [Azure Event Grid](Azure-Event-Grid)
- [Azure Data Factory](Azure-Data-Factory)
- [Azure API Management](Azure-API-Management)
- [Data Persistence](Data-Persistence)
- [Data Access Patterns](Data-Access)
- [Security](Security)
- [DevOps and CI/CD](DevOps-CICD)
