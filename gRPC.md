# gRPC in ASP.NET Core

![gRPC](https://img.shields.io/badge/gRPC-HTTP%2F2-244C5A?logo=grpc&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-8%2B-512BD4?logo=dotnet&logoColor=white)
![Protobuf](https://img.shields.io/badge/Protocol%20Buffers-Protobuf-4285F4?logo=google&logoColor=white)

## ⚡ When Performance Matters

Modern distributed systems often need more than traditional REST APIs can offer. REST is simple, widely supported, and ideal for public-facing applications. When services demand high throughput, low latency, and real-time communication, gRPC becomes a powerful alternative.

## 📘 Architecture Diagrams

The following diagrams use plain text so they render consistently in GitHub, Azure DevOps, Confluence, and internal wikis.

### 🧩 REST vs. gRPC

```text
+-------------------+        +-------------------+
|       REST        |        |       gRPC        |
+-------------------+        +-------------------+
| JSON (text)       |        | Protobuf (binary) |
| HTTP/1.1          |        | HTTP/2            |
| Request/response  |        | Streaming         |
+-------------------+        +-------------------+
```

### 🔄 Streaming vs. Polling

**REST polling**

```text
Client ----> Request ----> Server
Client ----> Request ----> Server
Client ----> Request ----> Server
```

**gRPC streaming**

```text
Client <==== Continuous Stream ====> Server
```

### 🏗️ Package Tracking Architecture Sample

```text
+---------------------------+
|        Web Browser        |
+---------------------------+
             |
             | REST / gRPC-Web
             v
+---------------------------+
|            BFF            |
| (ASP.NET Core Gateway)    |
+---------------------------+
             |
             | gRPC (HTTP/2)
             v
+---------------------------+
| Package Tracking Services |
|  - Tracking Service       |
|  - Delivery Estimate      |
|  - Notification Service   |
|  - Alerts & Events        |
+---------------------------+
             |
             | gRPC Streaming
             v
+---------------------------+
|   Telemetry Ingestion     |
+---------------------------+
```

This hybrid model works well for package tracking:

```text
REST/gRPC-Web for browser -> gRPC for backend -> streaming for tracking events
```

## 📜 .proto Starter Template

This production-oriented starter template is tailored for a package tracking service.

```proto
syntax = "proto3";

package tracking.v1;

option csharp_namespace = "Tracking.Grpc";

message PackageLocation {
  string package_id = 1;
  double latitude = 2;
  double longitude = 3;
  int64 timestamp = 4;
}

message PackageRequest {
  repeated string package_ids = 1;
}

message TrackingStreamRequest {
  repeated string package_ids = 1;
}

message DeliveryEstimate {
  string package_id = 1;
  string destination = 2;
  int32 remaining_minutes = 3;
}

message DeliveryEstimateRequest {
  string package_id = 1;
}

service PackageTrackingService {
  // Server-streaming
  rpc GetPackageLocations(PackageRequest)
      returns (stream PackageLocation);

  // Server-streaming
  rpc StreamPackageUpdates(TrackingStreamRequest)
      returns (stream PackageLocation);

  // Unary
  rpc GetDeliveryEstimate(DeliveryEstimateRequest)
      returns (DeliveryEstimate);
}
```

This gives your team:

- Package location updates
- Shipment status streaming
- Delivery estimates
- Strong typing
- Versionable contracts

## 📊 Package Tracking API Comparison

| Feature / Need | REST | gRPC | GraphQL |
| --- | --- | --- | --- |
| Browser compatibility | ⭐⭐⭐⭐ | ⭐ (needs gRPC-Web) | ⭐⭐⭐⭐ |
| Microservice communication | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ |
| Low latency | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| High throughput | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| Streaming (real-time feeds) | ⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ |
| Strong typing | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| Public APIs | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐ |
| Client-driven queries | ⭐ | ⭐ | ⭐⭐⭐⭐⭐ |
| Operational complexity | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |

## 🧭 Package Tracking API Sample

- **Frontend:** REST or gRPC-Web
- **Backend:** gRPC
- **Tracking updates:** gRPC streaming
- **Analytics:** REST or GraphQL, optionally

This aligns well with package tracking workloads without coupling the example to a specific organization or product.

## 🧠 Key Takeaway

Choose an API style based on:

- Who consumes the API
- Communication patterns
- Payload size
- Latency requirements
- Browser compatibility
- Operational complexity

For a package tracking platform, gRPC can serve as the internal backbone, REST/gRPC-Web can serve browser clients, and streaming can deliver real-time tracking updates.
