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

### 🏗️ Recommended RTIS Architecture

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
|   RTIS Microservices      |
|  - Vehicle Tracking       |
|  - Predictions Engine     |
|  - Schedule Service       |
|  - Alerts & Events        |
+---------------------------+
             |
             | gRPC Streaming
             v
+---------------------------+
|   Telemetry Ingestion     |
+---------------------------+
```

This hybrid model is ideal for TransLink RTIS:

```text
REST/gRPC-Web for browser -> gRPC for backend -> streaming for telemetry
```

## 📜 .proto Starter Template

This production-oriented starter template is tailored for transit systems.

```proto
syntax = "proto3";

package rtis.v1;

option csharp_namespace = "RTIS.Grpc";

message VehiclePosition {
  string vehicle_id = 1;
  double latitude = 2;
  double longitude = 3;
  int64 timestamp = 4;
}

message PositionRequest {
  repeated string vehicle_ids = 1;
}

message PositionStreamRequest {
  string route_id = 1;
}

message Prediction {
  string trip_id = 1;
  string stop_id = 2;
  int32 arrival_seconds = 3;
}

message PredictionRequest {
  string route_id = 1;
}

service RtisService {
  // Unary
  rpc GetVehiclePositions(PositionRequest)
      returns (stream VehiclePosition);

  // Server-streaming
  rpc StreamVehiclePositions(PositionStreamRequest)
      returns (stream VehiclePosition);

  // Unary
  rpc GetPredictions(PredictionRequest)
      returns (stream Prediction);
}
```

This gives your team:

- Vehicle telemetry
- Route-based streaming
- Prediction feeds
- Strong typing
- Versionable contracts

## 📊 RTIS-Specific Comparison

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

## 🧭 RTIS Recommendation

- **Frontend:** REST or gRPC-Web
- **Backend:** gRPC
- **Telemetry:** gRPC streaming
- **Analytics:** REST or GraphQL, optionally

This aligns well with real-time transit workloads.

## 🧠 Key Takeaway

Choose an API style based on:

- Who consumes the API
- Communication patterns
- Payload size
- Latency requirements
- Browser compatibility
- Operational complexity

For RTIS, gRPC is the backbone, REST/gRPC-Web is the edge, and streaming is the real-time advantage.
