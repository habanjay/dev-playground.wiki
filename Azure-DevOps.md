# ☁️ Azure DevOps Foundations

![Azure](https://img.shields.io/badge/Azure-DevOps-0078D4?logo=microsoftazure&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Cloud%20Infrastructure-0B7285)

![Azure DevOps pipeline overview with network boundaries and scoped access](assets/azure-devops-foundations-overview.png)

*The overview combines the delivery lifecycle with network segmentation and Azure RBAC; detailed source diagrams appear in the sections below.*

## 📌 Overview

Azure DevOps can automate builds, tests, and releases, but reliable delivery also depends on the Azure environment around the pipeline. Networks must provide the required connectivity, pipeline identities need scoped permissions, agents need maintained build tools, artifacts need an appropriate destination, and deployed applications need operational telemetry.

Treat these resources as part of the delivery system. Provision and govern them with repeatable infrastructure practices, and make the pipeline's access to each resource explicit.

## 🛒 Real-World Scenario: Delivering a Retail API

An online retailer is preparing a containerized checkout API for development, test, and production environments. Azure Repos stores the source, and an Azure Pipelines workflow builds the API, runs tests, publishes a versioned image to Azure Container Registry (ACR), and deploys approved releases to Azure Kubernetes Service (AKS).

The platform team provides private network connectivity, a deployment identity with environment-scoped permissions, and monitoring for the service. Developers can promote the same tested image through environments without embedding credentials in pipeline files or rebuilding a different artifact for production.

## 🔄 Delivery Pipeline and Azure Foundations

| Pipeline stage | Azure foundation | Readiness check |
| --- | --- | --- |
| Source and review | Azure Repos or GitHub; Microsoft Entra ID | Repository access, branch policies, and approvals match team responsibilities. |
| Build and test | Microsoft-hosted or self-hosted agents | Agent tools, network access, capacity, and maintenance are defined. |
| Package | Azure Artifacts, Azure Storage, or ACR | The chosen destination supports the artifact type and retention needs. |
| Release | Azure DevOps service connection and Azure RBAC | The deployment identity has only the permissions required at the intended scope. |
| Deploy | Azure VMs, AKS, or Azure Container Instances (ACI) | The target is reachable and can securely retrieve its artifact. |
| Operate | Azure Monitor, Log Analytics, and Application Insights | Diagnostics, dashboards, and actionable alerts are configured. |

## 🧱 Provisioning and Infrastructure

Prepare the landing zone before application releases depend on it: subscriptions and resource groups, network paths, identities, role assignments, artifact destinations, and diagnostic settings. This avoids pipeline failures caused by missing permissions, unreachable targets, or unavailable tools.

Pipelines can also provision infrastructure by deploying reviewed infrastructure-as-code (IaC). Keep that responsibility explicit: establish the pipeline identity and its permissions through a controlled process, scope them to the environments it manages, and review IaC changes like application changes. Avoid granting broad subscription-level access just to make a deployment succeed.

## 🌐 Network Connectivity

![Virtual network, subnets, and network security groups](assets/azure-vnet-subnets.png)

Virtual networks (VNets) provide private address spaces. Subnets divide those spaces for workload organization, while network security groups (NSGs) control permitted inbound and outbound traffic. Plan non-overlapping address ranges before connecting VNets or on-premises networks.

Choose an agent model based on the resources the pipeline must reach:

- **Microsoft-hosted agents** provide managed, short-lived build environments. Confirm that their network path can reach required services; they do not automatically have access to private endpoints inside your VNet.
- **Self-hosted agents** can run in a VNet and reach private targets. Restrict their inbound and outbound access, keep the host and tools patched, and isolate untrusted workloads from sensitive deployment jobs.
- **VNet peering or private connectivity** can link networks when required, but should be paired with narrowly defined routes and security rules.

Allow only the connections required for source access, package retrieval, Azure APIs, artifact publication, and deployment. A successful build does not prove that a deployment agent can reach a private target.

## 🔐 Identity and Azure RBAC

![Azure role-based access control: principals, roles, scope, and assignments](assets/azure-rbac-overview.png)

Azure role-based access control (RBAC) answers three questions: **who** receives access, **what** actions a role allows, and **where** those actions apply. Assign roles at the narrowest practical scope—management group, subscription, resource group, or individual resource—and remember that permissions assigned at a parent scope are inherited by child resources.

| Identity option | Typical use | Guidance |
| --- | --- | --- |
| Azure DevOps service connection using workload identity federation | Pipeline authentication to Azure | Prefer federation where supported to avoid storing a long-lived client secret. Limit access to the intended project, pipeline, and Azure scope. |
| Service principal with a certificate or secret | Automation that cannot use federation | Store credentials in an approved secret store, rotate them, and restrict permissions and access to the service connection. |
| Managed identity | Azure-hosted agent or workload accessing supported services | Grant the identity only the required roles; use it when the agent hosting model supports managed identity authentication. |

Do not use an interactive user account for unattended deployment. Separate production access from lower-environment access, and require review or approval for sensitive production changes.

## 🖥️ Build Agents and Artifacts

Agents execute the steps in a pipeline; they are not deployment targets by default. Select hosted agents for standard, isolated build workloads. Use self-hosted agents when private network access, custom tooling, or specialized capacity requires them, and maintain them as production infrastructure.

Choose artifact storage based on what the pipeline produces:

| Destination | Suitable output |
| --- | --- |
| Azure Artifacts | Packages and feeds integrated with Azure DevOps |
| Azure Storage | General-purpose files such as exports, scripts, or static assets |
| Azure Container Registry (ACR) | Versioned container images for deployment |

Keep build output separate from source, define retention and access policies, and promote the same immutable artifact between environments whenever possible.

## 🐳 Container Registry and Deployment Targets

ACR stores private container images. Grant the build identity permission to push images and the deployment target permission to pull them; these are separate responsibilities. Prefer managed identity or another supported identity-based method over registry passwords embedded in pipeline variables or manifests.

| Target | Suitable workload | Operational consideration |
| --- | --- | --- |
| Azure Kubernetes Service (AKS) | Containerized services requiring orchestration, scaling, or rolling deployments | Control cluster access and grant its identity the required ACR pull access. |
| Azure Container Instances (ACI) | Short-lived jobs or straightforward container execution | Configure image access, networking, and required environment settings. |
| Azure Virtual Machines | Workloads that require operating-system control or existing VM-based deployment | Patch and harden the operating system, secure administration, and monitor the host. |

Build and validate an image once, tag it with a traceable version, and deploy that same image through the release stages. The target should retrieve the image using its own least-privilege identity.

## 📈 Monitoring and Diagnostics

| Service | Role in operations |
| --- | --- |
| Azure Monitor | Collects resource metrics and supports dashboards and alerts. |
| Log Analytics workspace | Stores and queries supported log data using Kusto Query Language (KQL). |
| Application Insights | Captures application telemetry such as requests, dependencies, failures, and performance. |
| Azure activity logs | Records control-plane operations and changes to Azure resources. |

Use Azure DevOps run and deployment results to investigate pipeline execution; use Azure Monitor and application telemetry to understand the deployed environment. Correlate releases with application health, configure alerts for actionable conditions, and verify that diagnostic settings send the required logs to their intended destinations.

## ✅ Readiness Checklist

- Network ranges, routes, private endpoints, and agent connectivity are understood.
- Agent pools have defined ownership, required tools, patching, and workload isolation.
- Service connections use an appropriate identity and narrowly scoped permissions.
- Build outputs and container images have access, versioning, and retention policies.
- Deployment targets can retrieve artifacts without embedded credentials.
- Production releases use appropriate review or approval controls.
- Resource diagnostics, application telemetry, and useful alerts are in place.
- Infrastructure changes are repeatable, reviewed, and applied through a controlled process.

## 🔗 Related Pages

- [Cloud and Deployment](Cloud-Deployment)
- [Azure Fundamentals](Azure-Fundamentals)
- [DevOps and CI/CD](DevOps-CICD)
- [Security](Security)
- [Azure Data Factory](Azure-Data-Factory) — for managed data movement and transformation workflows, rather than application build and release pipelines.
