# 🌐 HttpClient in .NET

Related: [ASP.NET Core](ASP.NET-Core) · [.NET Project Setup](.NET-Project-Setup) · [OpenAPI Specification](OpenAPI-Specification)

![HttpClient request flow](assets/httpclient-flow.svg)

HttpClient is the default .NET type for communicating with HTTP APIs. In a real application, a service may need to read product information from a catalog API, send orders to an integration endpoint, or authenticate against an identity provider. A dependable client must build requests clearly, inspect response status codes, handle media types, reuse HttpClient safely, and apply retries when the network is noisy.

## 🏪 Real-World Scenario

A retail ordering service integrates with a separate Product Catalog API. The service calls GET /api/products/{id} to read product details, sends POST /api/orders for checkout, and needs to show friendly messages when the catalog returns validation or availability errors.

A typical request flow looks like this:

1. Request a client from the HttpClientFactory.
2. Create an HttpRequestMessage with the correct method and URI.
3. Add request headers such as Accept and Accept-Encoding.
4. Send the message with SendAsync.
5. Read the HttpResponseMessage status code and content.
6. Deserialize the content into DTOs or process it as a stream.

## 📡 Request and Response Model

HTTP is a request-response protocol. A request contains a method, a URI, headers, and optional content. A response contains a status code, headers, and an optional message body.

Important methods include:

- GET: read a resource.
- POST: create a resource.
- PUT: replace a resource.
- PATCH: apply a partial update.
- DELETE: remove a resource.

Status codes help the client understand the result:

- 200 OK
- 201 Created
- 204 No Content
- 400 Bad Request
- 401 Unauthorized
- 403 Forbidden
- 404 Not Found
- 422 Unprocessable Entity
- 500 Internal Server Error

## 🧾 Headers and Content Negotiation

Headers carry useful information for each exchange. The Accept header tells the server which media type the client can accept, while Content-Type tells the server the request payload type. Accept-Encoding can request compressed responses, and Content-Encoding can describe compressed request payloads.

Content negotiation allows a client to ask for a resource representation that fits its needs. For example, an application can prefer JSON but support XML as a fallback:

```csharp
var request = new HttpRequestMessage(HttpMethod.Get, "api/products");
request.Headers.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
request.Headers.Accept.Add(new MediaTypeWithQualityHeaderValue("application/xml", 0.9));
```

This allows the server to return a format that best matches the client’s preferences.

## ⚙️ HttpClient Configuration

Do not create and dispose a new HttpClient object for every request. Instead, obtain clients from IHttpClientFactory. The factory manages handler lifetimes and reduces socket exhaustion problems caused by repeatedly creating and closing HttpClient instances.

A named client is a common configuration model:

```csharp
services.AddHttpClient("ProductsApi", client =>
{
    client.BaseAddress = new Uri("https://api.example.com/");
    client.Timeout = TimeSpan.FromSeconds(30);
});
```

A product service can then create a configured client:

```csharp
using var client = factory.CreateClient("ProductsApi");

var request = new HttpRequestMessage(HttpMethod.Get, "api/products");
request.Headers.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));

using var response = await client.SendAsync(request, HttpCompletionOption.ResponseHeadersRead);
response.EnsureSuccessStatusCode();

await using var stream = await response.Content.ReadAsStreamAsync();
var products = await JsonSerializer.DeserializeAsync<List<Product>>(stream, options);
```

## 🧩 DTO Models and JSON Handling

Client code should usually work with DTO models instead of raw JSON strings. DTO classes can be generated from an OpenAPI description, shared from a contract assembly, or written manually when the API is outside your control.

Two serializers are common in .NET:

- System.Text.Json is the default and fast choice.
- Newtonsoft.Json is useful for advanced scenarios such as JSON Patch.

A serializer configuration can be shared across clients:

```csharp
var options = new JsonSerializerOptions
{
    PropertyNameCaseInsensitive = true,
    PropertyNamingPolicy = JsonNamingPolicy.CamelCase
};
```

## ✉️ Working with Requests

When headers depend on one request and not the whole client, use HttpRequestMessage. This allows the application to express request-specific metadata cleanly and avoids mutating shared client state.

Example:

```csharp
var request = new HttpRequestMessage(HttpMethod.Post, "api/products");
request.Headers.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));

var payload = JsonSerializer.Serialize(product);
request.Content = new StringContent(payload, Encoding.UTF8, "application/json");

using var response = await client.SendAsync(request);
```

The content type is a property of the payload body and belongs on the HttpContent or its derived type.

## 🌊 Streams and Large Responses

Streams are useful when reading or sending large payloads. Instead of building a large string in memory, the application can read bytes from the response stream directly and deserialize them with a stream-based serializer.

```csharp
await using var stream = await response.Content.ReadAsStreamAsync();
var product = await JsonSerializer.DeserializeAsync<Product>(stream);
```

When the response is large, request ResponseHeadersRead so the application can begin reading the stream before the complete payload has arrived:

```csharp
using var response = await client.SendAsync(request, HttpCompletionOption.ResponseHeadersRead);
```

This pattern is useful for large product images, reports, and exports.

## 🗜️ Compression

Compression lowers bandwidth and can improve response time. The client can request gzip or deflate using Accept-Encoding:

```csharp
request.Headers.AcceptEncoding.Add(new StringWithQualityHeaderValue("gzip"));
```

If the API supports the requested format, the response body will be compressed and the client can transparently decompress it through the handler configuration.

## ⏱️ Cancellation and Timeouts

Cancellation is important when the user navigates away, a UI request is dropped, or a long-running download is no longer useful. In .NET, cancellation uses CancellationTokenSource and CancellationToken.

```csharp
using var source = new CancellationTokenSource();
source.CancelAfter(200);

try
{
    using var response = await client.SendAsync(request, source.Token);
}
catch (OperationCanceledException)
{
    // Stop showing progress or clean up work that is no longer needed.
}
```

A timeout can also trigger OperationCanceledException. The application should treat cancellation as a normal domain event and handle it gracefully.

## ⚠️ Error Handling

A robust integration layer should inspect response status codes instead of assuming that every HTTP interaction is successful. The EnsureSuccessStatusCode method throws an exception for status codes outside the 2xx range, but production code often needs a more deliberate branch.

```csharp
using var response = await client.SendAsync(request);

if ((int)response.StatusCode == 404)
{
    // Show a friendly not-found message.
}
else if ((int)response.StatusCode == 400)
{
    await using var errorStream = await response.Content.ReadAsStreamAsync();
    var problemDetails = await JsonSerializer.DeserializeAsync<ProblemDetails>(errorStream);
}
else
{
    response.EnsureSuccessStatusCode();
}
```

For APIs that return RFC ProblemDetails, the response body can become a source of useful validation feedback for the UI.

## 🛡️ Reliability with Polly

Transient errors are common in distributed systems. A retry policy can help a client recover from brief network loss or a dependency that responds slowly. Polly is a common choice for this in .NET.

```csharp
services.AddHttpClient("ProductsApi")
    .AddPolicyHandler(Policy<HttpResponseMessage>
        .Handle<HttpRequestException>()
        .OrResult(message => !message.IsSuccessStatusCode)
        .WaitAndRetryAsync(3, retryAttempt => TimeSpan.FromSeconds(Math.Pow(2, retryAttempt))));
```

This keeps the client from failing immediately when only a temporary condition is involved.

## ✅ Best Practices

- Prefer IHttpClientFactory instead of creating new HttpClient instances.
- Configure a client once and reuse it by name or by a typed client.
- Use HttpRequestMessage for per-request headers and request-specific setup.
- Use ResponseHeadersRead for large responses.
- Use streams for large request and response payloads.
- Handle cancellation and timeouts as part of the error strategy.
- Inspect response codes and read problem payloads when an API returns errors.
- Add retry and timeout policies for resilience.

## � Related Pages

- [Base Class Library (BCL)](BCL)
- [JSON in .NET](JSON.NET)
- [XML in .NET](XML-in-.NET)
- [OpenAPI Specification](OpenAPI-Specification)
- [ASP.NET Core](ASP.NET-Core)

## �📌 Summary

HttpClient is the foundation of API integration in .NET. A production-ready client should be built around IHttpClientFactory, use HttpRequestMessage for per-request behavior, negotiate media types through headers, inspect status codes, support streams for large payloads, and use retry policies for resilience. These patterns support real-world scenarios such as product catalogs, order APIs, payments, and identity services without depending on a demo transcript or speaker-driven narrative.
