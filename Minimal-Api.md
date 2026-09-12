![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-10%2B-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-13%2B-239120?logo=csharp&logoColor=white)
![API Style](https://img.shields.io/badge/API%20Style-Minimal%20API-0B7285)
![OpenAPI](https://img.shields.io/badge/OpenAPI-Ready-6BA539?logo=openapiinitiative&logoColor=white)

Related: [.NET Project Setup](.NET-Project-Setup) · [ASP.NET Core](ASP.NET-Core) · [OpenAPI Specification](OpenAPI-Specification)

# Minimal APIs in ASP.NET Core

Minimal APIs provide a lightweight way to define HTTP endpoints in ASP.NET Core. They use the same routing, dependency injection, authentication, authorization, configuration, and hosting infrastructure as controller-based APIs, but remove controller and action ceremony.

This page covers the architecture and production patterns for a realistic order API. The examples use .NET 10 syntax where relevant, but the core concepts apply to earlier ASP.NET Core versions.

## 🎯 When to Use Minimal APIs

Minimal APIs are a good fit when:

- The API has straightforward request and response flows.
- Endpoint behavior is easier to understand close to the route definition.
- The team prefers explicit composition over framework conventions.
- Startup time and per-request overhead matter.
- The application is composed of small services or feature modules.

Controllers may be a better fit when the application relies heavily on MVC-specific features such as custom model binders, input formatters, result filters, or a large existing controller convention. Both models can coexist in the same application, so adopting Minimal APIs does not have to be an all-or-nothing decision.

## 🔄 Request Pipeline and Endpoint Execution

Minimal APIs run inside the standard ASP.NET Core middleware pipeline. A typical production pipeline has this shape:

1. Exception handling.
2. HTTPS redirection.
3. Routing and endpoint selection.
4. Authentication.
5. Authorization.
6. Endpoint execution.

```mermaid
flowchart LR
    A[HTTP request] --> B[Exception handling]
    B --> C[HTTPS and routing]
    C --> D[Authentication]
    D --> E[Authorization]
    E --> F[Endpoint group]
    F --> G[Endpoint filters]
    G --> H[Order handler]
    H --> I[Problem Details or JSON response]
```

The exact pipeline can include additional middleware for rate limiting, CORS, compression, response caching, logging, or health checks. Ordering remains important. Authentication must establish the user before authorization evaluates policies, and exception handling should wrap middleware that may throw.

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddProblemDetails();
builder.Services.AddAuthentication().AddJwtBearer();
builder.Services.AddAuthorization();

var app = builder.Build();

app.UseExceptionHandler();
app.UseHttpsRedirection();
app.UseAuthentication();
app.UseAuthorization();

app.MapOrderEndpoints();

app.Run();
```

Routing is normally inserted automatically when endpoints are mapped. Explicit `UseRouting` and `UseEndpoints` calls are generally unnecessary for Minimal APIs unless a specific hosting arrangement requires them.

When `MapGet`, `MapPost`, or another mapping method is called, ASP.NET Core creates an endpoint containing:

- A route pattern, such as `/api/orders/{orderId:guid}`.
- Endpoint metadata, such as authorization policies, tags, names, and filters.
- A `RequestDelegate` that binds parameters, invokes the handler, and writes the response.

The request delegate is prepared at startup. Handler parameters can therefore be bound directly from dependency injection, route values, query strings, headers, or the request body without the controller action-invoker pipeline.

## 🧩 Route Groups and Metadata

`MapGroup` is the main composition tool for organizing endpoints. Parent groups pass their route prefix, metadata, authorization requirements, and filters to child endpoints.

```csharp
var api = app.MapGroup("/api")
    .WithTags("Orders")
    .RequireAuthorization();

var orders = api.MapGroup("/orders");

orders.MapGet("/{orderId:guid}", GetOrderAsync)
    .WithName("GetOrder")
    .Produces<OrderResponse>(StatusCodes.Status200OK)
    .ProducesProblem(StatusCodes.Status404NotFound);
```

Use groups to apply behavior at the narrowest useful scope:

- The API group can apply authentication and common conventions.
- The orders group can apply order-specific tags, filters, or policies.
- A mutation group can apply write permissions without affecting read endpoints.

Metadata is additive. A child group can add another authorization policy or tag, but should not be assumed to replace the parent's metadata.

Custom metadata can mark endpoints for internal processing, feature flags, tenant rules, or documentation:

```csharp
public sealed class InternalOnlyAttribute : Attribute;

orders.MapPost("/recalculate", RecalculateOrderAsync)
    .WithMetadata(new InternalOnlyAttribute());
```

Conventions are useful when the same metadata must be applied to many endpoints. A regular convention runs in registration order. A final convention runs after the regular conventions and is appropriate when it must inspect the final metadata set, for example when generating response descriptions.

## 🗂️ Organizing Endpoints at Scale

For a small API, extension methods are usually the clearest option:

```csharp
public static class OrderEndpointExtensions
{
    public static IEndpointRouteBuilder MapOrderEndpoints(
        this IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/orders")
            .WithTags("Orders")
            .RequireAuthorization();

        group.MapGet("/{orderId:guid}", OrderHandlers.GetAsync);
        group.MapPost("/", OrderHandlers.CreateAsync);

        return app;
    }
}
```

As the application grows, feature modules can implement a shared definition contract:

```csharp
public interface IEndpointDefinition
{
    void MapEndpoints(IEndpointRouteBuilder endpoints);
}

public sealed class OrderEndpoints : IEndpointDefinition
{
    public void MapEndpoints(IEndpointRouteBuilder endpoints)
    {
        var group = endpoints.MapGroup("/api/orders")
            .WithTags("Orders");

        group.MapGet("/{orderId:guid}", OrderHandlers.GetAsync);
        group.MapPost("/", OrderHandlers.CreateAsync);
    }
}
```

Definitions can be registered explicitly, which is easy to debug, or discovered by reflection and registered in dependency injection. Automatic discovery reduces registration work but adds startup magic. Prefer explicit registration until the number of feature areas makes discovery worthwhile.

## 🔗 Handlers, DTOs, and Mapping

Keep persistence entities separate from public contracts. This prevents database changes from becoming accidental API changes and allows each version of an API to have its own response model.

```csharp
public sealed record CreateOrderRequest(
    Guid CustomerId,
    IReadOnlyList<CreateOrderLineRequest> Lines);

public sealed record CreateOrderLineRequest(
    Guid ProductId,
    int Quantity);

public sealed record OrderResponse(
    Guid Id,
    Guid CustomerId,
    string Status,
    decimal Total,
    DateTimeOffset CreatedAt);
```

Handlers should coordinate the request rather than contain all business logic:

```csharp
public static class OrderHandlers
{
    public static async Task<Results<Ok<OrderResponse>, NotFound, ValidationProblem>>
        GetAsync(Guid orderId, OrderDbContext db, CancellationToken cancellationToken)
    {
        var order = await db.Orders
            .AsNoTracking()
            .SingleOrDefaultAsync(order => order.Id == orderId, cancellationToken);

        return order is null
            ? TypedResults.NotFound()
            : TypedResults.Ok(order.ToResponse());
    }
}
```

Manual mapping is appropriate for small models and simple transformations. For larger systems, a source generator such as Mapperly can generate mapping code at compile time. This avoids runtime reflection and makes unmapped members visible during the build.

Use a mapper when:

- Many entity and contract pairs exist.
- Models contain several properties.
- Mappings include nested or flattened values.
- Compile-time diagnostics are more valuable than runtime configuration.

Do not introduce a mapper solely to avoid a few clear assignments. Simple code is often the most maintainable mapping strategy.

## 🛡️ Middleware and Endpoint Filters

Middleware runs outside endpoint execution and can apply to every request, including requests that do not match an endpoint. Endpoint filters run inside the selected endpoint and can inspect bound arguments and the handler result.

Use middleware for global concerns:

- Exception handling.
- Request logging and correlation IDs.
- Authentication and authorization.
- Compression and CORS.
- Global rate limiting.

Use endpoint filters for endpoint or group concerns:

- Business rule checks.
- Per-feature validation.
- Timing a particular set of operations.
- Inspecting or transforming a handler result.

A filter can short-circuit execution:

```csharp
public sealed class OrderWritePolicyFilter : IEndpointFilter
{
    public async ValueTask<object?> InvokeAsync(
        EndpointFilterInvocationContext context,
        EndpointFilterDelegate next)
    {
        var orderId = context.HttpContext.Request.RouteValues["orderId"];

        if (orderId is null)
        {
            return TypedResults.BadRequest();
        }

        var order = context.HttpContext.RequestServices
            .GetRequiredService<IOrderPolicy>()
            .GetCachedPolicy(orderId.ToString()!);

        if (!order.CanBeModified)
        {
            return TypedResults.Problem(
                statusCode: StatusCodes.Status409Conflict,
                title: "Order cannot be modified");
        }

        return await next(context);
    }
}
```

Filters execute as nested calls. The first filter added is the outermost filter: it runs first before the handler and last after the handler. Group filters run before filters added to an individual endpoint.

A response-aware filter can inspect the result after `await next(context)`. Typed union results may be nested, so unwrap `INestedHttpResult` before checking `IStatusCodeHttpResult` when the status code matters.

```csharp
public sealed class NotFoundMetricsFilter(IMeterFactory meterFactory)
    : IEndpointFilter
{
    public async ValueTask<object?> InvokeAsync(
        EndpointFilterInvocationContext context,
        EndpointFilterDelegate next)
    {
        var result = await next(context);

        while (result is INestedHttpResult nested)
        {
            result = nested.Result;
        }

        if (result is IStatusCodeHttpResult { StatusCode: StatusCodes.Status404NotFound })
        {
            meterFactory.Create("Orders").CreateCounter<long>("orders.not_found").Add(1);
        }

        return result;
    }
}
```

## ✅ Validation

Use data annotations for simple property rules and `IValidatableObject` for rules involving multiple properties:

```csharp
public sealed class CreateShipmentRequest : IValidatableObject
{
    [Required]
    public string Address { get; init; } = string.Empty;

    public DateOnly? RequestedDate { get; init; }

    public IEnumerable<ValidationResult> Validate(ValidationContext context)
    {
        if (RequestedDate < DateOnly.FromDateTime(DateTime.UtcNow))
        {
            yield return new ValidationResult(
                "RequestedDate cannot be in the past.",
                [nameof(RequestedDate)]);
        }
    }
}
```

Register built-in validation with `AddValidation`. A reusable endpoint filter can be appropriate when validation must be applied only to selected groups or when integrating FluentValidation or another validation library. Avoid running two complete validation pipelines unless the duplication is intentional; the first pipeline to reject the request determines the response.

For external-state validation, such as checking inventory or customer credit, keep the rule in an application service. DTO validation should not make database calls merely to validate shape.

## ⚠️ Consistent Error Responses

Use Problem Details as the common error format:

```csharp
builder.Services.AddProblemDetails();

var app = builder.Build();
app.UseExceptionHandler();
```

Handlers and filters should return typed results rather than raw status codes:

```csharp
return TypedResults.ValidationProblem(errors);
return TypedResults.NotFound();
return TypedResults.Problem(
    statusCode: StatusCodes.Status409Conflict,
    title: "Order is already submitted");
```

This gives clients a predictable response shape for validation failures, missing resources, authorization failures, conflicts, and unhandled exceptions. Do not expose stack traces, database details, or internal exception messages in production responses.

## 🔢 API Versioning

Version an API when a contract change would require existing clients to change. Common strategies are:

- URL segment: `/api/v1/orders`.
- Query string: `/api/orders?api-version=1.0`.
- Header: `api-version: 1.0`.

URL segments are visible and cache-friendly. Query string and header versioning keep the resource path stable, but are less obvious when testing and troubleshooting.

With `Asp.Versioning.Http`, define a version set and associate route groups with it:

```csharp
var versionSet = app.NewApiVersionSet()
    .HasApiVersion(new ApiVersion(1, 0))
    .HasApiVersion(new ApiVersion(2, 0))
    .ReportApiVersions()
    .Build();

var v1 = app.MapGroup("/api/v{version:apiVersion}/orders")
    .WithApiVersionSet(versionSet)
    .MapToApiVersion(new ApiVersion(1, 0));

var v2 = app.MapGroup("/api/v{version:apiVersion}/orders")
    .WithApiVersionSet(versionSet)
    .MapToApiVersion(new ApiVersion(2, 0));
```

Version-specific handlers can return different contracts, such as adding `FulfillmentStatus` in version 2. Avoid versioning for additive, backward-compatible changes unless clients require a stable schema or documentation boundary.

With URL segment versioning, the route constraint participates in routing. A missing or unsupported version can therefore result in a router-level `404` before API versioning middleware can produce an unsupported-version response.

## 📑 Version-Aware OpenAPI

Register one OpenAPI document per public API version and use group names to associate endpoints with documents:

```csharp
builder.Services.AddOpenApi("v1");
builder.Services.AddOpenApi("v2");
```

Keep schemas and examples version-specific. If route templates contain `{version:apiVersion}`, use an OpenAPI document or operation transformer to replace the template with the concrete version in generated paths. Mark endpoints or groups as deprecated before removing them so clients have a migration path.

## 📡 Streaming Responses

Return `IAsyncEnumerable<T>` when a large finite result should be consumed incrementally:

```csharp
public static async IAsyncEnumerable<OrderSummary> StreamAsync(
    OrderDbContext db,
    [EnumeratorCancellation] CancellationToken cancellationToken)
{
    await foreach (var order in db.Orders
        .AsNoTracking()
        .OrderBy(order => order.CreatedAt)
        .AsAsyncEnumerable()
        .WithCancellation(cancellationToken))
    {
        yield return order.ToSummary();
    }
}
```

Do not call `ToListAsync` before yielding if the goal is to reduce memory usage and start sending data early. The database connection remains open while the stream is active, so set sensible limits and pass `RequestAborted` through to the query.

For long-lived server-to-client updates, use Server-Sent Events instead of holding a normal JSON response open:

```csharp
public static IResult TrackOrder(
    Guid orderId,
    IAsyncEnumerable<SseItem<string>> events,
    CancellationToken cancellationToken)
{
    return TypedResults.ServerSentEvents(events);
}
```

SSE is unidirectional and uses ordinary HTTP, which makes it suitable for order status updates, progress notifications, and live dashboards. WebSockets are more appropriate when the client and server both need to send messages.

## 🧪 Testing

Minimal API handlers are easy to unit test because dependencies are explicit parameters:

```csharp
var result = await OrderHandlers.GetAsync(orderId, db, CancellationToken.None);
```

Use integration tests with `WebApplicationFactory` to verify routing, binding, authorization, filters, serialization, and Problem Details responses. The integration testing approach is the same for Minimal APIs and controllers because both use the ASP.NET Core test host.

Test at least:

- Successful reads and writes.
- Invalid request bodies and cross-field validation.
- Missing orders and conflicting state transitions.
- Authentication and authorization failures.
- Version-specific routes and response contracts.
- Client cancellation for streaming endpoints.
- OpenAPI documents containing only the intended endpoints.

## ⚖️ Performance and Design Trade-offs

Minimal APIs avoid controller activation and the MVC action-invoker pipeline, which can reduce per-request overhead. The difference is usually insignificant compared with database, network, and external-service latency. Measure before choosing an architecture for performance reasons.

The most important trade-off is extensibility versus ceremony:

- Minimal APIs favor direct handlers, groups, metadata, and one endpoint-filter abstraction.
- Controllers provide a deeper MVC extension model with multiple filter stages, binders, formatters, and conventions.

Keep the endpoint layer thin, place business rules in application services, keep persistence models private, and prefer explicit module registration until automation provides a clear benefit. Minimal APIs and controllers can remain side by side while a system evolves.