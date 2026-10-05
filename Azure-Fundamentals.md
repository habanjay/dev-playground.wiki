# ☁️ Azure Fundamentals

![Azure](https://img.shields.io/badge/Azure-AZ--900-0078D4?logo=microsoftazure&logoColor=white)
![Cloud](https://img.shields.io/badge/Topic-Cloud%20Fundamentals-0B7285)

![Azure cloud models and service types](assets/azure-cloud-models.svg)

## 📌 Overview

Azure Fundamentals introduces the concepts needed to reason about cloud solutions before choosing a specific Azure service. Cloud computing is the on-demand delivery of compute, storage, networking, databases, software, analytics, and security capabilities over the internet.

The central design question is **how much control should the team keep, and how much operational responsibility should it delegate to the cloud provider?** The answer affects cost, flexibility, security, and the skills required to operate the solution.

## 🛒 Real-World Scenario: E-Commerce Checkout

An online retailer is preparing for a seasonal promotion. Its checkout system needs to remain available during traffic spikes, protect customer data, and avoid paying for idle capacity after the promotion ends.

An Azure-based design might use:

- **Azure App Service** to host the checkout API without managing virtual machines.
- **Azure SQL Database** as a managed relational data store.
- **Azure Functions** for event-driven tasks such as sending receipts.
- **Azure Storage** for product images and order exports.
- **Microsoft Entra ID** and managed identities for controlled access.
- **Azure Monitor** and Application Insights for health and performance signals.

This solution illustrates the cloud trade-off: managed services reduce infrastructure work, while the retailer remains responsible for its data, identities, application behavior, and configuration.

## 🧭 Cloud Deployment Models

| Model | Description | Typical trade-off |
| --- | --- | --- |
| **Public cloud** | A provider owns and operates shared infrastructure for many customers. | Low upfront cost and broad service choice, with less physical control. |
| **Private cloud** | Cloud capabilities are dedicated to one organization. | More control and isolation, with greater cost and management overhead. |
| **Hybrid cloud** | Private or on-premises resources connect to a public cloud. | Flexible workload placement, with more integration and operational complexity. |

## 🧱 Cloud Service Types

The service model determines where the boundary between the provider and customer sits.

| Service type | Customer typically manages | Azure-oriented example |
| --- | --- | --- |
| **Infrastructure as a Service (IaaS)** | Operating system, patches, applications, network configuration, and data. | Azure Virtual Machines |
| **Platform as a Service (PaaS)** | Application code, data, identities, and service configuration. | App Service, Azure SQL Database |
| **Software as a Service (SaaS)** | Users, devices, access, and data governance. | Microsoft 365 |
| **Serverless** | Code, triggers, and data; infrastructure capacity is abstracted away. | Azure Functions |

IaaS provides the most control and the most management responsibility. PaaS provides a managed platform for building and deploying applications. SaaS provides a complete application with the least infrastructure management. Serverless is a PaaS-style model where billing and execution are commonly tied to invocation or execution rather than an always-running server.

## 🔐 Shared Responsibility Model

The provider is always responsible for the physical datacenter, physical hosts, power, and core physical networking. The customer is always responsible for its data, identities, accounts, and the devices used to access the service.

Responsibilities in the middle vary by service:

- **IaaS:** the customer manages the guest operating system, updates, firewall rules, applications, and data.
- **PaaS:** the provider manages the platform and operating system; the customer manages application code, configuration, identities, and data.
- **SaaS:** the provider operates the application stack; the customer still governs users, access, devices, and information stored in the service.

Shared responsibility is not a transfer of accountability. A managed service removes tasks, but it does not remove the need to configure access correctly, protect data, monitor usage, or meet regulatory requirements.

## 💰 CapEx, OpEx, and Consumption

- **Capital expenditure (CapEx):** a large upfront investment in assets such as servers, storage, and datacenter equipment.
- **Operational expenditure (OpEx):** ongoing spending for services consumed over time.
- **Consumption-based pricing:** resources can be increased or reduced as demand changes, so cost follows usage more closely.

Cloud economics do not guarantee lower cost. Unused resources, excessive data transfer, oversized databases, and unreviewed subscriptions can still create waste. Budgets, tags, policies, and regular cost reviews turn flexibility into a useful operating model.

## 📈 Core Cloud Benefits

- **High availability:** redundancy helps a service continue operating when components fail.
- **Scalability:** capacity can increase or decrease to match demand.
- **Elasticity:** resources can be added and removed automatically as demand changes.
- **Reliability:** resilient services and recovery options reduce the effect of failures.
- **Predictability:** monitoring, autoscaling, and service-level agreements make behavior and availability easier to plan for.
- **Security:** provider controls, customer configuration, identity protection, and layered defenses work together.
- **Governance and manageability:** policies, role-based access control, infrastructure automation, monitoring, and centralized management keep environments consistent.

### Horizontal vs. Vertical Scaling

- **Horizontal scaling (scale out/in):** add or remove instances and distribute traffic across them. This is usually the preferred cloud pattern for web workloads.
- **Vertical scaling (scale up/down):** increase or decrease the CPU, memory, or storage of one instance. It is simple, but can require a restart or maintenance window.

## 🛡️ Defense in Depth

Defense in depth protects data through overlapping controls. The seven common layers are:

1. **Physical:** protect datacenters and hardware.
2. **Identity and access:** authenticate users and grant only required permissions.
3. **Perimeter:** block or absorb threats arriving from outside the environment.
4. **Network:** restrict communication between resources and networks.
5. **Compute:** harden hosts, virtual machines, containers, and operating systems.
6. **Application:** validate inputs, protect secrets, and address software vulnerabilities.
7. **Data:** classify, encrypt, back up, and control access to information.

## ✅ Practical Selection Checklist

When evaluating an Azure workload, ask:

1. Does the workload require a custom operating system or kernel-level control? Start with IaaS.
2. Can the team use a supported runtime and managed platform? Prefer PaaS to reduce maintenance.
3. Is a complete business application enough? Evaluate SaaS.
4. Does the workload react to events and run intermittently? Consider serverless.
5. Which party owns each security control, and how will that ownership be verified?
6. What availability, recovery, data residency, and cost targets must the design meet?

## 📝 Summary

Azure Fundamentals is less about memorizing product names and more about understanding trade-offs. Deployment models describe where workloads run, service types describe who manages each layer, and cloud benefits explain why teams use on-demand infrastructure. A sound Azure design combines the right service boundary with explicit ownership of identity, data, security, availability, and cost.

## 🔗 Related Pages

- [Cloud and Deployment](Cloud-Deployment)
- [Security](Security)
- [DevOps and CI/CD](DevOps-CICD)
- [Performance](Performance)
- [ASP.NET Core](ASP.NET-Core)
- [Minimal APIs](Minimal-Api)
- [Data Persistence](Data-Persistence)
- [Azure Data Factory](Azure-Data-Factory)
- [Azure API Management](Azure-API-Management)
- [Azure DevOps Foundations](Azure-DevOps)
- [Azure Event Grid](Azure-Event-Grid)
- [Azure Event Hubs](Azure-Event-Hubs)
- [Message-Based Solutions](Develop-Message-Based-Solutions)
- [Event-Driven Architecture](Event-Driven-Architecture)
