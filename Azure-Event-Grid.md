# ⚡ Azure Event Grid

![Azure Event Grid event routing](assets/azure-event-grid-routing.svg)

![Azure](https://img.shields.io/badge/Azure-Event%20Grid-0078D4?logo=microsoftazure&logoColor=white)
![Category](https://img.shields.io/badge/Category-Event%20Integration-0B7285)

## 📌 Intent

Azure Event Grid is a managed publish-subscribe service for routing discrete events from Azure resources and applications to interested handlers. An event describes a fact that has occurred, such as a blob being created, a resource changing state, or a shipment status being updated.

Event Grid separates the event producer from its consumers. The producer publishes to a topic, while event subscriptions decide which events are delivered to which handlers. This supports reactive automation, serverless processing, operational integration, and cross-service workflows without creating direct dependencies between every participating system.

Event Grid is designed for event notification and routing. Use [Azure Event Hubs](Azure-Event-Hubs) for high-throughput partitioned streams, or Azure Service Bus when a command-oriented workflow requires queues, sessions, transactions, or competing consumers.

## 🚚 Real-World Scenario: Logistics Shipment Tracking

A logistics platform receives shipment updates from warehouse and carrier systems. Several teams need to react when a shipment status changes, but the carrier integration should not need to know about each downstream consumer.

A custom Event Grid topic can publish a `ShipmentStatusChanged` event to subscriptions for:

- An Azure Function that updates the tracking projection.
- A Logic App that sends a customer notification when a shipment is delayed.
- An operations webhook that forwards selected events to a partner system.
- An Azure Data Factory trigger that starts a data movement pipeline for reporting.

Each subscription can filter on the event type or subject. A delay notification subscription can receive only `ShipmentDelayed` events, while the tracking projection receives every shipment status change. A failure in the notification workflow does not prevent the tracking projection from processing the same event.

## 🧱 Event Grid Building Blocks

| Component | Responsibility |
| --- | --- |
| **Event** | A structured payload describing a state change or business fact. |
| **Topic** | An endpoint where events are published. Topics can be system topics or custom topics. |
| **Event subscription** | A durable routing rule that selects events and delivers them to a handler. |
| **Event handler** | A destination such as Azure Functions, Logic Apps, Event Hubs, Service Bus, or an HTTPS webhook. |
| **Subject filter** | A filter that selects events by their subject path, such as a warehouse or shipment identifier. |
| **Dead-letter destination** | Storage used for events that cannot be delivered after retry attempts. |

### System Topics and Custom Topics

**System topics** are associated with Azure resources and expose events from services such as Storage accounts, resource groups, and subscriptions. They are useful when an application needs to react to infrastructure or resource changes without creating a separate application publisher.

**Custom topics** are application-owned endpoints for domain events. They are appropriate when a service publishes events such as `ShipmentStatusChanged`, `InvoiceApproved`, or `CustomerRegistered`. The publishing service controls the event contract, authentication, and lifecycle of the topic.

The subscription and handler model is the same for both topic types. The main difference is who owns and produces the source events.

## 🔁 Event Delivery with Azure Event Grid

Azure Event Grid acts as a communications back plane between event sources and event handlers:

- **Event source or publisher:** The origin of an event, such as IoT Hub, Azure Storage, Service Bus, Event Hubs, or a custom application. An event describes something that happened, such as a device connection, blob creation, blob deletion, or document update. It may contain the related data or only notify consumers that a change occurred.
- **Topic:** The endpoint where a publisher sends events. Azure services expose **system topics**, while application-owned publishers typically use **custom topics**.
- **Event subscription:** A configured endpoint and routing rule that selects events from a topic and delivers them to a handler. One topic can have many subscriptions.
- **Event handler or subscriber:** A service that receives and reacts to matching events, such as Azure Functions, Storage queues or blobs, Logic Apps, Event Hubs, Service Bus, or an HTTPS webhook.

In one sentence: event handlers subscribe to topics of interest, event sources publish events to those topics, and Event Grid brokers the delivery between them.

### Event Delivery Flow

1. Create a system topic for an Azure service or a custom topic for an application event source.
2. Create one or more event subscriptions for the topic and select the event types or subjects each handler needs.
3. The publisher sends an event to the topic endpoint.
4. Event Grid evaluates the subscription filters and delivers each matching event to its configured handler.
5. A successful handler response acknowledges delivery. Failed deliveries are retried according to the delivery policy and can eventually be dead-lettered.

### Example: Blob Events to a Storage Queue

Suppose a storage account contains a blob container that publishes events and a storage queue that handles them. A system topic can be configured with a subscription that delivers `BlobCreated`, `BlobDeleted`, and `BlobTierChanged` events to that queue.

Uploading a blob produces a creation event. Changing its access tier from hot to cool produces a separate tier-change event. The queue receives both events independently, allowing a worker, Azure Function, or other consumer to process each event without the storage account having a direct dependency on that consumer. Additional subscriptions can be added to the same system topic for other handlers, such as a Logic App or an HTTPS webhook.

Event Grid delivery is at least once. A handler must be idempotent because the same event can be delivered more than once. Use the event `id`, a domain identifier, or a dedicated processing record to prevent duplicate side effects.

## 💻 Event Contract and Publishing Example

Event Grid supports the Event Grid event schema and CloudEvents. Choose one schema deliberately and keep the contract versioned. The Event Grid schema includes fields such as `id`, `eventType`, `subject`, `eventTime`, `dataVersion`, and `data`.

```json
[
  {
    "id": "evt-8d2c4c1e",
    "eventType": "ShipmentStatusChanged",
    "subject": "/shipments/TRK-10482",
    "eventTime": "2026-09-21T10:30:00Z",
    "dataVersion": "1.0",
    "data": {
      "trackingNumber": "TRK-10482",
      "status": "Delayed",
      "location": "Rotterdam",
      "reasonCode": "WEATHER"
    }
  }
]
```

A custom topic can be published through its HTTPS endpoint. Prefer Microsoft Entra ID and managed identity where supported. Topic access keys are credentials, so store them in Key Vault, rotate them regularly, and never commit them to source control.

```powershell
$resourceGroup = "logistics-prod"
$topicName = "shipment-events"
$topic = Get-AzEventGridTopic -ResourceGroupName $resourceGroup -Name $topicName
$key = Get-AzEventGridTopicKey -ResourceGroupName $resourceGroup -Name $topicName

$headers = @{
    "aeg-sas-key" = $key.Key1
    "Content-Type" = "application/json"
}

Invoke-RestMethod -Method Post -Uri $topic.Endpoint `
    -Headers $headers -Body $eventJson
```

For production automation, manage the topic, subscriptions, filters, identities, and dead-letter storage with Bicep or another infrastructure-as-code workflow rather than relying only on portal configuration.

## 🧩 Azure Functions as an Event Handler

Azure Functions is a common handler for Event Grid because it provides a managed trigger, automatic scaling, and straightforward integration with application code.

```csharp
using Microsoft.Azure.Functions.Worker;
using Microsoft.Extensions.Logging;

public sealed class ShipmentEventsFunction(ILogger<ShipmentEventsFunction> logger)
{
    [Function("ProcessShipmentStatus")]
    public void Run(
        [EventGridTrigger] Azure.Messaging.EventGrid.EventGridEvent eventGridEvent)
    {
        logger.LogInformation(
            "Processing {EventType} with ID {EventId} for {Subject}",
            eventGridEvent.EventType,
            eventGridEvent.Id,
            eventGridEvent.Subject);

        // Validate the event and apply an idempotent state transition here.
    }
}
```

Keep the handler fast and return a success response only after the required work has been durably recorded. For long-running workflows, enqueue work for a separate processor or coordinate the process with Durable Functions. Do not pause on a debugger or rely on an ephemeral local tunnel for production delivery.

## 🎯 Filtering and Subscription Design

Filtering prevents consumers from receiving events they cannot use and reduces unnecessary processing. Use the narrowest stable filter that expresses the consumer's responsibility.

- **Event type filtering:** select events such as `ShipmentDelayed` or `ShipmentDelivered`.
- **Subject filtering:** select a resource path or business entity prefix.
- **Advanced filtering:** compare values inside event data when the schema and service support it.
- **Destination filtering:** give each consumer its own subscription so retry and failure behavior remain isolated.

Avoid filters based on unstable display text or fields that are likely to change without a contract update. Treat filters as part of the consumer's integration contract and test them with representative events.

## 🛡️ Reliability, Security, and Operations

- Use managed identity and Microsoft Entra ID wherever the publishing and delivery path supports them.
- Restrict topic and subscription management with least-privilege Azure role assignments.
- Configure retries, delivery expiration, and dead-letter storage for every important subscription.
- Make handlers idempotent and record the event ID after successful processing.
- Monitor published events, delivered events, delivery failures, latency, and dead-letter volume.
- Include correlation and causation identifiers in the event data for distributed tracing.
- Validate event schemas and reject malformed or unsupported versions without exposing sensitive payloads in logs.
- Use private endpoints or network controls when the topic and handler requirements call for restricted connectivity.

Event Grid does not provide a distributed transaction across the producer and all consumers. If publishing must be consistent with a database update, consider the transactional outbox pattern described in [Event-Driven Architecture](Event-Driven-Architecture).

## ✅ Practical Design Checklist

Before deploying an Event Grid integration, verify:

1. The topic type matches the ownership of the event source: system topic for Azure resource events, custom topic for application events.
2. Every event has a stable ID, event type, subject, timestamp, and schema version.
3. Each subscription has an explicit filter, handler ownership, retry policy, and dead-letter strategy.
4. Handlers tolerate duplicate delivery and do not perform non-idempotent work without protection.
5. Secrets are stored outside source control and can be rotated without downtime.
6. Metrics and alerts reveal delivery failures, dead letters, handler latency, and event backlog.
7. The workload's throughput, ordering, replay, and command-processing requirements have been compared with Event Hubs and Service Bus.

## 📝 Summary

Azure Event Grid provides managed event routing between Azure resources, applications, and HTTP-compatible handlers. Topics receive events, subscriptions apply filters and delivery rules, and handlers perform independent reactions. Reliable Event Grid solutions use explicit contracts, idempotent consumers, secure authentication, dead-letter handling, and operational monitoring.

## 🔗 Related Pages

- [Event-Driven Architecture](Event-Driven-Architecture)
- [Cloud and Deployment](Cloud-Deployment)
- [Azure Fundamentals](Azure-Fundamentals)
- [Azure Event Hubs](Azure-Event-Hubs)
- [Azure Data Factory](Azure-Data-Factory)
- [Azure API Management](Azure-API-Management)
- [Azure Functions](Cloud-Deployment#azure-functions)
- [Data Persistence](Data-Persistence)
- [Security](Security)
- [DevOps and CI/CD](DevOps-CICD)
