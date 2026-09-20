# 🚪 Azure API Management

![Azure API Management gateway](assets/azure-api-management-gateway.svg)

![Azure](https://img.shields.io/badge/Azure-API%20Management-0078D4?logo=microsoftazure&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-API%20Integration-0B7285)

## 📌 Intent

Azure API Management (APIM) is a managed platform for publishing, securing, governing, and observing APIs. It places a controlled gateway between API consumers and backend services so that cross-cutting concerns do not need to be repeated in every service.

APIM combines three primary experiences:

- **Gateway:** receives requests, applies policies, routes traffic, and returns responses.
- **Publisher portal:** manages APIs, products, versions, revisions, subscriptions, and policies.
- **Developer portal:** gives consumers discoverable documentation, onboarding, subscriptions, and interactive testing.

## 🛒 Real-World Scenario: Partner Order Integration

A retailer wants logistics partners to submit shipment updates and query delivery status. The backend services are owned by different teams and cannot expose their internal endpoints directly to every partner.

An APIM instance can provide one public integration boundary:

1. Import the shipment API from its OpenAPI document.
2. Publish it through a partner product with a subscription requirement.
3. Validate Microsoft Entra ID bearer tokens for partner applications.
4. Apply rate limits per subscription so one partner cannot exhaust backend capacity.
5. Rewrite public routes when backend services evolve without breaking existing consumers.
6. Publish documentation and examples through the developer portal.

The retailer can rotate credentials, measure usage, version contracts, and block abusive traffic at the gateway while the backend teams continue to evolve their services independently.

## 🧱 Architecture and Lifecycle

| Component | Responsibility |
| --- | --- |
| **API** | Defines operations, backend URLs, schemas, and versions or revisions. APIs can be imported from OpenAPI and other supported descriptions. |
| **Product** | Groups one or more APIs into an offer with visibility, approval, subscription, and usage rules. |
| **Subscription** | Represents a consumer's access to a product. Subscription keys support identification, quotas, and rotation. |
| **Policy** | Applies XML-based request and response processing such as authentication, throttling, transformation, caching, and routing. |
| **Developer portal** | Publishes API documentation and self-service onboarding for internal teams, partners, or public developers. |

A typical lifecycle is **design, import, secure, test, publish, observe, revise, and retire**. Keep the OpenAPI document under source control and manage APIM configuration through Bicep, ARM templates, or another deployment pipeline where repeatability matters.

## 🔐 Authentication and Authorization

Subscription keys are lightweight credentials for identifying a consumer and enforcing product-level usage controls. They are useful for partner access and metering, but they do not prove a user's identity or express fine-grained permissions.

For identity-aware access, validate OAuth 2.0 or OpenID Connect access tokens issued by Microsoft Entra ID. A JWT validation policy should check at least:

- **Issuer:** the trusted tenant or identity provider.
- **Audience:** the API the token is intended to call.
- **Signature and lifetime:** the token is authentic and has not expired.
- **Scopes or roles:** the caller has the permission required for the operation.

Subscription keys and bearer tokens can be combined. The token establishes identity and authorization, while the subscription identifies the consuming application and connects it to product quotas and analytics. Use Microsoft Entra ID and Azure role-based access control to govern who can administer APIs; do not confuse management-plane permissions with API consumer permissions.

## 🧩 Policies and Scope

Policies run at defined points in the gateway pipeline:

- **Inbound:** validate tokens, check IP restrictions, set headers, rewrite URLs, or limit calls before the backend is reached.
- **Backend:** select or transform the backend request and control forwarding behavior.
- **Outbound:** transform responses, add headers, redact data, or apply caching after the backend responds.
- **On error:** provide consistent error handling and diagnostics without leaking sensitive implementation details.

Policy scope is hierarchical. A policy can apply to all APIs, a product, an API, or an operation. Put organization-wide requirements at the broadest appropriate scope and keep endpoint-specific behavior close to the operation it governs. Review inherited policies when diagnosing behavior because a product or all-API policy may affect an operation that appears unconfigured.

### Example Policy

This simplified policy limits requests per subscription and rejects callers without a valid Entra ID token. Values such as tenant identifiers and allowed audiences should be managed as environment-specific configuration.

```xml
<policies>
  <inbound>
    <base />
    <validate-jwt header-name="Authorization"
                  failed-validation-httpcode="401"
                  failed-validation-error-message="A valid access token is required.">
      <openid-config url="https://login.microsoftonline.com/{tenant-id}/v2.0/.well-known/openid-configuration" />
      <audiences>
        <audience>api://logistics-api</audience>
      </audiences>
      <required-claims>
        <claim name="scp">
          <value>shipment.write</value>
        </claim>
      </required-claims>
    </validate-jwt>
    <rate-limit-by-key calls="100" renewal-period="60"
                       counter-key="@(context.Subscription.Key)" />
  </inbound>
  <backend>
    <base />
  </backend>
  <outbound>
    <base />
  </outbound>
  <on-error>
    <base />
  </on-error>
</policies>
```

Policy XML should be reviewed and deployed like application code. Avoid logging access tokens, subscription keys, or sensitive request bodies.

## 🔁 Versioning, Revisions, and OpenAPI

- **Version:** represents a contract that consumers may need to select explicitly, such as `/v1` and `/v2`. Keep incompatible changes in a new version.
- **Revision:** represents an iteration of one API contract. Test a revision and make it current only after validation; revisions are useful for non-breaking configuration changes.
- **OpenAPI import:** creates operations, parameters, schemas, and documentation from a contract. Treat the source specification as the API contract of record.

Use a stable public contract and hide internal service movement behind backend configuration, rewrite policies, or controlled revisions. Never silently change the meaning or type of an existing field for consumers that still use the old version.

## 📊 Products, Portals, and Observability

Products are the commercial or organizational boundary around APIs. A product can be published or restricted, require approval, and enforce subscription usage. The developer portal exposes only the products and APIs that a consumer is allowed to discover.

APIM analytics and Azure Monitor can help track request volume, latency, response codes, backend failures, and consumption by product or subscription. Correlate gateway logs with backend telemetry using a request identifier. A trace is useful during diagnosis, but verbose tracing should be short-lived and must not expose secrets or personal data.

## 💰 Tier and Network Considerations

Choose a tier based on availability, scale, networking, and operational requirements rather than feature count alone:

| Tier direction | Appropriate use |
| --- | --- |
| **Consumption** | Variable or event-driven workloads where serverless operation and pay-per-use economics matter. Confirm feature and networking constraints first. |
| **Developer** | Development, experimentation, and CI validation. It has no production SLA and should not front business-critical traffic. |
| **Standard or higher** | Production APIs that need predictable capacity and service features. |
| **Premium** | Enterprise workloads requiring advanced networking, scale units, hybrid connectivity, or multi-region deployment. |

Use private endpoints, virtual network integration, and suitable integration runtimes when backends must remain private. Multi-region designs still require explicit decisions about DNS, routing, data residency, failover, and policy consistency.

## ✅ Practical Guidance

Before publishing an API, verify:

1. The OpenAPI contract, public base URL, backend URL, and versioning strategy are explicit.
2. Authentication, authorization, subscription requirements, and product visibility match the consumer model.
3. Rate limits, quotas, timeouts, retries, and caching protect both consumers and backend capacity.
4. CORS allows only the required browser origins, methods, and headers.
5. Policies are stored in source control and tested at their effective scope.
6. Logs and alerts cover latency, 4xx and 5xx responses, backend failures, quota breaches, and certificate or secret rotation.
7. Deprecation and retirement dates are communicated through the developer portal.

## 📝 Summary

Azure API Management turns a collection of backend services into a governed API product. Its gateway centralizes security and traffic behavior, products and subscriptions organize consumer access, policies shape requests and responses, and the developer portal makes contracts easier to adopt. Durable APIM solutions treat policies and API definitions as versioned code, use identity and least privilege, and select tiers according to availability and network requirements.

## 🔗 Related Pages

- [Cloud and Deployment](Cloud-Deployment)
- [Azure Fundamentals](Azure-Fundamentals)
- [Azure Data Factory](Azure-Data-Factory)
- [OpenAPI Specification](OpenAPI-Specification)
- [ASP.NET Core](ASP.NET-Core)
- [Minimal APIs](Minimal-Api)
- [HttpClient in .NET](HttpClient)
- [Security](Security)
- [DevOps and CI/CD](DevOps-CICD)
