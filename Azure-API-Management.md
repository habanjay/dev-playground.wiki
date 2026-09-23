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

## 🔌 Connecting with Third-Party Services

APIM is useful when an organization needs to expose an API to partners or external applications without exposing the backend service directly. The gateway becomes the controlled integration boundary: it accepts the consumer request, applies the configured policies, routes the request to the backend, and returns the response. This allows the public contract and consumer experience to evolve independently from internal implementation details.

### The Three APIM Experiences

- **Developer portal:** Consumers discover APIs, read documentation, request product subscriptions, try operations, and review the access available to them.
- **Publisher portal:** API owners import or define API contracts, configure products, manage subscriptions, apply policies, and inspect usage analytics.
- **API gateway:** The runtime facade validates credentials, enforces quotas and rate limits, transforms requests or responses, routes traffic, and can cache backend responses.

APIM also supports a self-hosted gateway for scenarios where gateway execution must be closer to private or distributed backends. Confirm the gateway and networking features supported by the selected APIM tier before committing to that topology.

### A Practical Publishing Workflow

For a partner-facing API, the workflow is typically:

1. Create an APIM instance with an organization name and administrator contact for the publisher and developer portal experiences.
2. Import an OpenAPI document so APIM can create the operations, parameters, schemas, and documentation from the contract of record.
3. Set the public URL suffix, backend URL, protocol, versioning strategy, and any required tags.
4. Add the API to a product. A product can contain one or more related APIs and defines their consumer-facing description, terms, visibility, approval process, and subscription requirements.
5. Configure authentication and gateway policies, then test operations through the portal before publishing the product.
6. Publish documentation through the developer portal and monitor requests, failures, latency, and consumption by product or subscription.

Products can be **open** or **protected**. An open product does not require a subscription key, while a protected product requires consumers to subscribe before calling its APIs. An open product is not automatically an unsecured API: OAuth 2.0, certificates, IP restrictions, and other gateway policies can still protect it. The same API can belong to multiple products when different consumer groups need different access rules or usage limits.

### Example: Import and Test a Conference API

To publish an existing API, open **APIs** in the Azure portal, choose **OpenAPI**, and import the API from its specification URL or an uploaded document. APIM populates the display name, API name, description, and operations from the specification. Choose a unique public suffix such as `msconference`, associate the API with an appropriate product, and create it.

After the import completes, select an operation such as `GET /speakers` in the **Test** view. Supply any required query parameters or headers and send the request through the gateway. A successful response confirms that the operation contract, gateway route, backend configuration, and required policies work together. This portal test is useful for validating the integration before sharing the developer portal with external consumers.

### Policies as an Integration Layer

Policies are XML statements executed sequentially in the inbound, backend, outbound, and error stages of the gateway pipeline. They can add controls or adapt the public contract without requiring a change to the backend application. Common examples include:

- limiting calls by subscription, IP address, or token claim;
- validating OAuth 2.0 or Microsoft Entra ID tokens;
- rewriting a public URI or selecting a backend service;
- converting JSON and XML representations;
- adding, changing, or removing headers and query parameters; and
- caching responses or returning a controlled error.

For example, a publisher might remove an internal header from every response and add a rate limit for each protected product subscription:

```xml
<policies>
  <inbound>
    <base />
    <rate-limit-by-key calls="60"
                       renewal-period="60"
                       counter-key="@(context.Subscription.Key)" />
  </inbound>
  <backend>
    <base />
  </backend>
  <outbound>
    <base />
    <set-header name="X-Powered-By" exists-action="delete" />
  </outbound>
  <on-error>
    <base />
  </on-error>
</policies>
```

Apply policies at the narrowest scope that matches the requirement, and review inherited policies from the all-API, product, API, and operation scopes. Store API definitions and policy XML in source control so changes can be reviewed, tested, and deployed consistently.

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

### Securing an API with a Subscription Key

To protect an API with a subscription key, create or import the API, add it to a product, and require a subscription for that product. APIM then validates the key at the gateway before forwarding the request. Consumers can send the key in the recommended `Ocp-Apim-Subscription-Key` header or in the `subscription-key` query parameter. Prefer the header because query strings are more likely to appear in browser history, proxy logs, and analytics.

Use subscription keys when the main requirement is to identify and meter an application, enforce product-level quotas, or provide simple access for trusted partners and internal consumers. They work well for low-complexity integrations and can be regenerated or rotated without changing the backend API. A subscription key is not proof of a user's identity, does not express user permissions, and should not be the only control for sensitive or public-facing APIs. Combine it with Microsoft Entra ID, mTLS, IP restrictions, or other controls when stronger authentication and authorization are required.

#### Real-World Sample: Logistics Partner Shipment API

Suppose a logistics partner subscribes to a `Partner Shipments` product. The product contains `POST /shipments/status`, requires approval, and allows 1,000 calls per day. The partner receives a primary and secondary key so one key can be rotated without service interruption.

The partner calls the public API with the key in a header:

```http
POST https://api.contoso.com/partner/shipments/status
Ocp-Apim-Subscription-Key: <partner-subscription-key>
Content-Type: application/json

{
  "trackingNumber": "TRK-10482",
  "status": "InTransit",
  "occurredAt": "2026-09-21T10:30:00Z"
}
```

The product's subscription requirement rejects missing or invalid keys at the gateway. An API-level policy can add a per-subscription rate limit and avoid forwarding the consumer credential to the backend:

```xml
<inbound>
  <base />
  <rate-limit-by-key calls="60"
                     renewal-period="60"
                     counter-key="@(context.Subscription.Key)" />
  <set-header name="Ocp-Apim-Subscription-Key" exists-action="delete" />
</inbound>
```

The backend receives only the business request and can trust that APIM performed the subscription check, while APIM retains the subscription context for quotas, analytics, and key rotation. Store keys in a secret manager, never commit them to source control, avoid logging them, and regenerate a compromised key immediately. For a sensitive shipment operation, require a bearer token as well and authorize the partner application with an appropriate scope such as `shipment.write`.

### Securing an API with OAuth 2.0

OAuth 2.0 lets a client obtain a short-lived access token from an authorization server and present that token to APIM as a bearer credential. APIM validates the token before routing the request to the backend. With Microsoft Entra ID, expose an API application registration, define scopes or app roles, and configure the client application with only the permissions it needs. OAuth 2.0 provides delegated authorization; use OpenID Connect when the client also needs to authenticate an end user.

Use OAuth 2.0 when an API needs identity-aware authorization, per-application permissions, delegated user access, or centralized token lifetime and revocation controls. Use the **client credentials** grant for trusted service-to-service integrations such as a logistics partner's shipment system. Use **authorization code with PKCE** when a user signs in through a browser or mobile application. Do not use a subscription key or an OAuth token as a replacement for the other: a bearer token authorizes the caller, while a subscription identifies the consuming application and supports product-level quotas. For public clients, never embed a client secret.

#### Real-World Sample: Partner Shipment Updates

The logistics partner registers an application in Microsoft Entra ID and receives the `shipment.write` application permission for the API. Its confidential backend uses the client credentials grant to request a token. The client authenticates with a certificate or a secret stored in a managed secret store; the example uses a placeholder secret only to show the protocol:

```http
POST https://login.microsoftonline.com/<tenant-id>/oauth2/v2.0/token
Content-Type: application/x-www-form-urlencoded

client_id=<partner-client-id>&
client_secret=<partner-client-secret>&
scope=api%3A%2F%2Flogistics-api%2F.default&
grant_type=client_credentials
```

The partner sends the returned access token to APIM, optionally alongside its subscription key:

```http
POST https://api.contoso.com/partner/shipments/status
Authorization: Bearer <access-token>
Ocp-Apim-Subscription-Key: <partner-subscription-key>
Content-Type: application/json

{
  "trackingNumber": "TRK-10482",
  "status": "InTransit"
}
```

At the API or operation scope, APIM validates the token's issuer, audience, signature, lifetime, and required permission. For a delegated token, the permission is commonly in the `scp` claim; for a client-credentials token, validate the `roles` claim instead:

```xml
<validate-jwt header-name="Authorization"
              failed-validation-httpcode="401"
              failed-validation-error-message="A valid access token is required."
              require-scheme="Bearer">
  <openid-config url="https://login.microsoftonline.com/<tenant-id>/v2.0/.well-known/openid-configuration" />
  <audiences>
    <audience>api://logistics-api</audience>
  </audiences>
  <required-claims>
    <claim name="roles">
      <value>shipment.write</value>
    </claim>
  </required-claims>
</validate-jwt>
```

Return `401 Unauthorized` when the token is missing, expired, malformed, or issued for another audience. Return `403 Forbidden` when the token is valid but lacks the required scope or role. Validate tokens at the gateway and enforce business authorization again in the backend when the decision depends on domain data. Keep issuer, audience, tenant, and permission values environment-specific; never log access tokens or client credentials.

## 🧩 Policies and Scope

Policies run at defined points in the gateway pipeline:

- **Inbound:** validate tokens, check IP restrictions, set headers, rewrite URLs, or limit calls before the backend is reached.
- **Backend:** select or transform the backend request and control forwarding behavior.
- **Outbound:** transform responses, add headers, redact data, or apply caching after the backend responds.
- **On error:** provide consistent error handling and diagnostics without leaking sensitive implementation details.

Policy scope is hierarchical. A policy can apply to all APIs, a product, an API, or an operation. Put organization-wide requirements at the broadest appropriate scope and keep endpoint-specific behavior close to the operation it governs. Review inherited policies when diagnosing behavior because a product or all-API policy may affect an operation that appears unconfigured.

### Policy Catalog

APIM provides built-in policies for common gateway concerns. The following list groups the most frequently used policies by purpose; availability can vary by API Management tier and gateway type.

| Area | Policies | Typical use |
| --- | --- | --- |
| **Access restriction** | `ip-filter`, `check-header`, `check-query-parameter`, `quota`, `quota-by-key`, `rate-limit`, `rate-limit-by-key` | Restrict callers and enforce quotas or request rates globally or per key. |
| **Authentication and authorization** | `validate-jwt`, `validate-azure-ad-token`, `authentication-basic`, `authentication-certificate`, `authentication-managed-identity`, `authentication-oauth` | Validate caller credentials or authenticate the gateway to a downstream service. |
| **Caching** | `cache-lookup`, `cache-store`, `cache-lookup-value`, `cache-store-value`, `cache-remove-value` | Cache responses or manage named values for lower latency and reduced backend load. |
| **Cross-domain and browser access** | `cors`, `jsonp` | Control browser origins and support JSONP where a legacy integration requires it. |
| **Backend and integration** | `set-backend-service`, `forward-request`, `send-request`, `send-one-way-request`, `mock-response`, `retry`, `limit-concurrency` | Route requests, call auxiliary services, return a mock response, retry transient failures, or cap concurrent work. |
| **Transformation** | `rewrite-uri`, `set-header`, `set-query-parameter`, `set-variable`, `set-body`, `find-and-replace`, `xml-to-json`, `json-to-xml`, `validate-content` | Adapt URLs, headers, parameters, bodies, and content formats between public and backend contracts. |
| **Control flow and responses** | `choose`, `return-response`, `wait`, `set-status`, `base` | Branch on request context, short-circuit with a response, coordinate policy branches, set status details, or inherit policies from a broader scope. |
| **GraphQL** | `validate-graphql-request`, `graphql-rate-limit`, `set-graphql-resolver` | Validate GraphQL requests, limit query cost or rate, and configure resolver behavior. |
| **Observability** | `trace`, `log-to-eventhub` | Emit diagnostic information or send selected gateway data to Azure Event Hubs. Do not record tokens, subscription keys, or sensitive payloads. |

### Applying Rate Limiting and CORS

Rate limiting protects backend capacity by restricting how many requests a caller can make during a rolling renewal period. Use `rate-limit-by-key` when the limit should apply independently to each subscription, client IP, or token claim. Use `rate-limit` when one shared limit should apply to all callers at the policy scope. Use `quota-by-key` for a larger business allowance, such as a daily or monthly number of calls; a rate limit controls bursts, while a quota controls total consumption over a longer period.

CORS (Cross-Origin Resource Sharing) is needed when browser JavaScript hosted at one origin calls an API hosted at another origin. Allow only the production dashboard origins, methods, and headers that the application needs. CORS is a browser-enforced control, not authentication, and it does not protect requests made by scripts or tools that ignore browser CORS rules. Keep OAuth 2.0 or another authentication mechanism in place for API access.

#### Real-World Sample: Retailer Shipment Dashboard

The retailer hosts its operations dashboard at `https://dashboard.contoso.com`. The dashboard calls the shipment API from a browser, while logistics partners also call the same API server to server. APIM can allow the dashboard origin, permit the required preflight headers, and limit each partner subscription to 60 requests per minute. A separate product quota can cap a partner at 100,000 calls per month.

Apply the policies at the API or product scope. Put CORS in the inbound section before other policies so APIM can handle browser preflight requests consistently, and keep the rate-limit counter keyed to the subscription so one partner does not consume another partner's allowance:

```xml
<policies>
  <inbound>
    <base />
    <cors allow-credentials="true">
      <allowed-origins>
        <origin>https://dashboard.contoso.com</origin>
      </allowed-origins>
      <allowed-methods preflight-result-max-age="600">
        <method>GET</method>
        <method>POST</method>
        <method>OPTIONS</method>
      </allowed-methods>
      <allowed-headers>
        <header>Authorization</header>
        <header>Content-Type</header>
        <header>Ocp-Apim-Subscription-Key</header>
      </allowed-headers>
    </cors>
    <rate-limit-by-key calls="60"
                       renewal-period="60"
                       counter-key="@(context.Subscription.Key)" />
    <quota-by-key calls="100000"
                  renewal-period="2592000"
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

When a subscription exceeds the rate limit, APIM rejects the request with `429 Too Many Requests`; clients should honor the retry information and use backoff rather than immediately retrying. Test preflight requests with the exact production origin and headers, do not use `*` with credentials, and do not list development origins in a production policy. If callers do not have subscriptions, use a stable client identifier such as a validated token claim or a carefully chosen IP-based key, recognizing that IP addresses can be shared by many users.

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
- [Event-Driven Architecture](Event-Driven-Architecture)
- [Azure Event Grid](Azure-Event-Grid)
- [OpenAPI Specification](OpenAPI-Specification)
- [ASP.NET Core](ASP.NET-Core)
- [Minimal APIs](Minimal-Api)
- [HttpClient in .NET](HttpClient)
- [Security](Security)
- [DevOps and CI/CD](DevOps-CICD)
