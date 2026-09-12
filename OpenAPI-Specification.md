![OpenAPI](https://img.shields.io/badge/OpenAPI-3.1-6BA539?logo=openapiinitiative&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-9%2B-512BD4?logo=dotnet&logoColor=white)
![Scalar](https://img.shields.io/badge/Scalar-API%20Docs-0B7285)
![Contract](https://img.shields.io/badge/API-Contract--first%20ready-244C5A)

Related: [.NET Project Setup](.NET-Project-Setup) · [ASP.NET Core](ASP.NET-Core) · [HttpClient in .NET](HttpClient)

# OpenAPI Specification

OpenAPI is a machine-readable description of an HTTP API. It is commonly written as JSON or YAML and describes the API's paths, operations, parameters, request bodies, responses, security requirements, and data schemas.

An OpenAPI document can be consumed by tools to:

- Generate interactive documentation.
- Generate strongly typed client libraries.
- Import an API into an API gateway or management platform.
- Validate API contracts and detect breaking changes.
- Keep API design and implementation aligned.

OpenAPI and Swagger specification are often used interchangeably. Swagger is also the name of a collection of tools built around the OpenAPI standard.

```mermaid
flowchart LR
    A[ASP.NET Core endpoints] --> B[API Explorer and endpoint metadata]
    B --> C[OpenAPI document]
    C --> D[Scalar or Swagger UI]
    C --> E[Client SDK generation]
    C --> F[Validation and breaking-change checks]
    C --> G[API gateway or management platform]
```

## 🧰 Related Tools

| Tool or library | Purpose |
| --- | --- |
| `Microsoft.AspNetCore.OpenApi` | Generates OpenAPI documents from ASP.NET Core metadata. |
| Scalar | Interactive documentation UI for an OpenAPI document. |
| Swagger UI | Interactive documentation UI. |
| Swashbuckle.AspNetCore | Older, widely used OpenAPI generation and Swagger UI integration. |
| NSwag | OpenAPI generation, documentation, and client code generation. |
| Redoc | Documentation UI generated from an OpenAPI document. |
| Swagger Editor | Editing and validating OpenAPI documents. |
| Swagger Codegen | Generating client libraries and server stubs. |
| Spectral | Rules-based quality and style validation. |

These tools can be combined because they consume the same standard. For example, Microsoft can generate the document, Scalar can render it, and NSwag can generate a C# client.

## 🔁 Code-first and Contract-first

### ⚡ Code-first

The API implementation is written first and the OpenAPI document is generated from it. This is a good fit for:

- Internal APIs.
- Rapid iteration.
- Evolving requirements.
- Teams with strong API design experience.

### 📜 Contract-first

The OpenAPI document is designed first and the implementation is built to satisfy it. This is useful when:

- An API is public or consumed by external teams.
- API design needs formal review.
- Multiple teams need to work in parallel.
- Client generation should begin before the server is complete.

A hybrid approach is common: start code-first for speed, then review and treat the generated document as a formal contract before production.

## 🧩 ASP.NET Core OpenAPI Support

In ASP.NET Core, add Microsoft's OpenAPI package when it is not already included by the project template:

```xml
<PackageReference Include="Microsoft.AspNetCore.OpenApi" Version="<version>" />
```

Register document generation and map the document endpoint:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddOpenApi();

var app = builder.Build();

app.MapControllers();
app.MapOpenApi();

app.Run();
```

The default document is available at:

```text
/openapi/v1.json
```

The document name can be changed, but the same name must be used when mapping the endpoint:

```csharp
builder.Services.AddOpenApi("library-api");

app.MapOpenApi("/openapi/{documentName}.json");
```

Use a literal document name when XML comment support is needed. The source generator that processes XML documentation may not detect names supplied through variables or loops.

## 🖥️ Scalar Documentation UI

Microsoft's OpenAPI support generates the specification but does not provide a UI. Add the `Scalar.AspNetCore` package and map its UI after mapping OpenAPI:

```csharp
app.MapOpenApi();
app.MapScalarApiReference(options => options
    .WithTitle("Library API")
    .WithDefaultHttpClient(ScalarTarget.CSharp, ScalarClient.HttpClient));
```

Scalar uses the generated document. With the default document name, the UI is typically available at:

```text
/scalar/v1
```

For multiple documents, map the document route and select the corresponding document in the Scalar configuration or URL.

## 🔎 How the Document Is Generated

ASP.NET Core builds the document from endpoint metadata.

- Controller metadata is exposed through API Explorer. Attributes such as `HttpGet`, `Route`, `ProducesResponseType`, and `ApiExplorerSettings` contribute to this metadata.
- Minimal API metadata is created when endpoints are mapped with methods such as `MapGet` and `MapPost`. Methods such as `WithSummary`, `WithDescription`, `WithTags`, and `Produces` add more metadata.
- `Microsoft.AspNetCore.OpenApi` consumes both metadata systems and converts them into an OpenAPI document.

If information is not visible to API Explorer or the minimal API metadata system, the generator cannot infer it automatically. Add explicit metadata or use a transformer.

## ✍️ Describing Endpoints

### 🎛️ Controller actions

XML documentation comments can describe controller operations, parameters, return values, and response codes:

```csharp
/// <summary>Gets an author by ID.</summary>
/// <param name="authorId">The ID of the author to retrieve.</param>
/// <response code="200">The author was found.</response>
/// <response code="404">No author exists with the specified ID.</response>
/// <response code="400">The request was invalid.</response>
[HttpGet("{authorId}")]
public ActionResult<AuthorDto> GetAuthor(Guid authorId)
{
    // ...
}
```

Enable XML documentation generation in the project file:

```xml
<PropertyGroup>
  <GenerateDocumentationFile>true</GenerateDocumentationFile>
</PropertyGroup>
```

The generated XML comments are picked up by Microsoft's OpenAPI source generation.

### 🪶 Minimal API endpoints

Minimal APIs use endpoint metadata methods instead of XML comments:

```csharp
group.MapGet("/{bookId:guid}", GetBook)
    .WithName("GetBook")
    .WithSummary("Gets a book by ID.")
    .WithDescription("Returns a book belonging to the specified author.")
    .WithTags("Books")
    .Produces<Book>(StatusCodes.Status200OK)
    .Produces(StatusCodes.Status404NotFound)
    .ProducesProblem(StatusCodes.Status400BadRequest);
```

Parameter descriptions can be attached to handler parameters:

```csharp
static IResult GetBook(
    [Description("The ID of the author.")] Guid authorId,
    [Description("The ID of the book.")] Guid bookId)
{
    // ...
}
```

`WithTags` groups related operations in documentation. A tag applied directly to an endpoint takes precedence over a tag applied to its route group.

## ✅ Models and Validation

The generator describes request and response models as schemas. XML comments on DTOs provide schema and property descriptions. Data annotations contribute both validation behavior and OpenAPI constraints:

```csharp
public sealed class AuthorForUpdate
{
    /// <summary>The author's first name.</summary>
    [Required(ErrorMessage = "The author's first name is required.")]
    [MaxLength(150)]
    public string FirstName { get; set; } = string.Empty;

    /// <summary>The author's last name.</summary>
    [Required(ErrorMessage = "The author's last name is required.")]
    [MaxLength(150)]
    public string LastName { get; set; } = string.Empty;
}
```

Use validation attributes on externally facing DTOs rather than persistence entities. This keeps the API contract independent from the database model.

Request body types are usually inferred from action and handler parameters. Use `[FromBody]` for controller parameters when binding would otherwise be ambiguous. Minimal APIs use `Accepts<T>` when explicit request metadata is required.

For controllers, `[Consumes]` limits accepted media types and also causes ASP.NET Core to reject unsupported content types with `415 Unsupported Media Type`:

```csharp
[Consumes("application/json")]
public ActionResult UpdateAuthor(Guid authorId, AuthorForUpdate model)
{
    // ...
}
```

## ↩️ Response Types and Status Codes

Document every response an endpoint can produce. For controller actions, use `ProducesResponseType`:

```csharp
[ProducesResponseType(typeof(AuthorDto), StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status404NotFound)]
[ProducesResponseType(StatusCodes.Status400BadRequest)]
[ProducesDefaultResponseType(typeof(ProblemDetails))]
public ActionResult<AuthorDto> GetAuthor(Guid authorId)
{
    // ...
}
```

The generic form describes a response body. The non-generic form describes a status code without a body. A controller decorated with `[ApiController]` generally returns validation errors as `ProblemDetails`; this is inferred in many cases, but documenting the status code makes the contract explicit.

For minimal APIs, use `Produces<T>`, `Produces`, `ProducesProblem`, and `ProducesValidationProblem`:

```csharp
app.MapPost("/authors/{authorId:guid}/books", CreateBook)
    .Produces<Book>(StatusCodes.Status201Created)
    .ProducesValidationProblem(StatusCodes.Status400BadRequest)
    .Produces(StatusCodes.Status404NotFound);
```

There is no built-in minimal API equivalent to `ProducesDefaultResponseType`. Add a transformer when a default response must be applied consistently to minimal API operations.

## 🚫 Excluding Endpoints

Controller endpoints can be excluded from API Explorer without disabling the endpoint itself:

```csharp
[ApiExplorerSettings(IgnoreApi = true)]
public IActionResult InternalOperation()
{
    // ...
}
```

Minimal APIs use `ExcludeFromDescription()`:

```csharp
app.MapGet("/internal/books", GetInternalBooks)
    .ExcludeFromDescription();
```

These options remove an endpoint from the generated document only. The route remains callable. For environment-specific exclusion, use a document transformer instead.

## 🔧 Transformers

Transformers provide programmatic customization when attributes and endpoint metadata are insufficient. They run in this order:

1. Schema transformers while schemas are generated.
2. Operation transformers for each operation.
3. Document transformers after the complete document has been assembled.

### 📄 Document transformers

Implement `IOpenApiDocumentTransformer` and register the transformer with `AddDocumentTransformer`. Suitable uses include:

- Setting title, description, contact, license, or server information.
- Adding security schemes and global security requirements.
- Adding default responses to every operation.
- Removing internal operations in production.
- Applying document-wide extensions.

```csharp
builder.Services.AddOpenApi(options =>
{
    options.AddDocumentTransformer((document, _, _) =>
    {
        document.Info = new OpenApiInfo
        {
            Title = "Library API",
            Version = "v1",
            Description = "An API for authors and books."
        };

        return Task.CompletedTask;
    });
});
```

For reusable or complex logic, create a class instead of an inline lambda:

```csharp
public sealed class AddDefaultResponseTransformer
    : IOpenApiDocumentTransformer
{
    public Task TransformAsync(
        OpenApiDocument document,
        OpenApiDocumentTransformerContext context,
        CancellationToken cancellationToken)
    {
        foreach (var path in document.Paths.Values)
        {
            foreach (var operation in path.Operations.Values)
            {
                operation.Responses ??= new OpenApiResponses();
                operation.Responses.TryAdd("default", new OpenApiResponse
                {
                    Description = "An unexpected error occurred."
                });
            }
        }

        return Task.CompletedTask;
    }
}
```

Register it with:

```csharp
builder.Services.AddOpenApi(options =>
    options.AddDocumentTransformer<AddDefaultResponseTransformer>());
```

When adding a default response, preserve an existing `default` response so endpoint-specific metadata is not overwritten.

### ⚙️ Operation transformers

Implement `IOpenApiOperationTransformer` to apply a convention to each operation. Common uses include adding standard response descriptions, headers, security requirements, or operation IDs.

```csharp
public sealed class ResponseDescriptionTransformer
    : IOpenApiOperationTransformer
{
    public Task TransformAsync(
        OpenApiOperation operation,
        OpenApiOperationTransformerContext context,
        CancellationToken cancellationToken)
    {
        if (operation.Responses is null)
            return Task.CompletedTask;

        foreach (var response in operation.Responses)
        {
            if (string.IsNullOrWhiteSpace(response.Value.Description))
                response.Value.Description = $"Response for HTTP {response.Key}.";
        }

        return Task.CompletedTask;
    }
}
```

Only replace empty or generated default descriptions. Preserve descriptions explicitly provided by endpoint metadata or XML comments.

### 🧱 Schema transformers

Implement `IOpenApiSchemaTransformer` to customize schemas. Use the `JsonTypeInfo` available from the context to apply examples or formats to particular CLR types.

```csharp
public sealed class SchemaExamplesTransformer : IOpenApiSchemaTransformer
{
    public Task TransformAsync(
        OpenApiSchema schema,
        OpenApiSchemaTransformerContext context,
        CancellationToken cancellationToken)
    {
        if (context.JsonTypeInfo.Type == typeof(BookDto))
        {
            schema.Example = JsonNode.Parse("""
                { "title": "The Old Man and the Sea" }
                """);
        }

        return Task.CompletedTask;
    }
}
```

Register it with `AddSchemaTransformer<T>()`. Examples should match the actual model exactly because consumers often use them as request templates.

## 🗂️ Versioned OpenAPI Documents

Versioning an API and versioning its OpenAPI documents are separate concerns. Use API versioning metadata so API Explorer can group operations and substitute version parameters in routes.

With `Asp.Versioning.Mvc.ApiExplorer`, the configuration commonly includes:

```csharp
builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(1);
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.ReportApiVersions = true;
    options.ApiVersionReader = new UrlSegmentApiVersionReader();
})
.AddMvc()
.AddApiExplorer(options =>
{
    options.GroupNameFormat = "'v'VVV";
    options.SubstituteApiVersionInUrl = true;
});
```

Register one OpenAPI document per version:

```csharp
builder.Services.AddOpenApi("v1");
builder.Services.AddOpenApi("v2");

app.MapOpenApi("/openapi/{documentName}.json");
```

Use literal document names when XML comment source generation is enabled. This produces `/openapi/v1.json` and `/openapi/v2.json`, with each document containing only the operations supported by that version.

## 🔐 Authentication and Authorization

OpenAPI represents authentication with:

- `securitySchemes`: the authentication mechanisms supported by the API.
- `security`: the schemes required globally or by an individual operation.

Supported scheme types include `http`, `apiKey`, `oauth2`, and `openIdConnect`. A JWT bearer scheme is an HTTP scheme:

```csharp
builder.Services.AddOpenApi(options =>
{
    options.AddDocumentTransformer((document, _, _) =>
    {
        document.Components ??= new OpenApiComponents();
        document.Components.SecuritySchemes ??= new Dictionary<string, IOpenApiSecurityScheme>();
        document.Components.SecuritySchemes["Bearer"] = new OpenApiSecurityScheme
        {
            Type = SecuritySchemeType.Http,
            Scheme = "bearer",
            BearerFormat = "JWT",
            Description = "Enter a JWT bearer token."
        };

        document.Security =
        [new OpenApiSecurityRequirement
        {
            [new OpenApiSecuritySchemeReference("Bearer")] = []
        }];

        return Task.CompletedTask;
    });
});
```

The scheme name, HTTP scheme value, and casing must match the OpenAPI requirements. Apply security globally only when all operations require it; otherwise apply requirements at operation level.

The OpenAPI document describes authentication, but it does not enforce it. Configure ASP.NET Core authentication and authorization separately and ensure middleware order is correct:

```csharp
builder.Services.AddAuthentication().AddJwtBearer();
builder.Services.AddAuthorization();

app.UseAuthentication();
app.UseAuthorization();
```

Protect controller actions with `[Authorize]` and minimal API route groups with `RequireAuthorization()`.

## 🏗️ Runtime and Build-time Generation

### ▶️ Runtime generation

Runtime generation is convenient during development because the document updates as the application changes. It is suitable when:

- Scalar or another UI is needed during local development.
- The document does not need to be distributed as a separate artifact.
- The API is internal and the runtime endpoint can be protected appropriately.

Do not expose the OpenAPI endpoint in production unless it is intentionally part of the API's public contract.

### 💾 Manual generation

The `dotnet openapi` tool can retrieve a document from a running application and save it to a file:

```powershell
dotnet tool install -g Microsoft.dotnet-openapi
dotnet openapi add url https://localhost:7000/openapi/v1.json --output-file openapi-v1.json
```

### 📦 Build-time generation

`Microsoft.Extensions.ApiDescription.Server` integrates document generation with MSBuild. It does not require the application to be running:

```xml
<ItemGroup>
  <PackageReference Include="Microsoft.Extensions.ApiDescription.Server" Version="<version>" />
</ItemGroup>

<PropertyGroup>
  <OpenApiGenerateDocuments>true</OpenApiGenerateDocuments>
  <OpenApiDocumentsDirectory>openapispecifications</OpenApiDocumentsDirectory>
</PropertyGroup>
```

Build-time documents are useful as CI/CD artifacts. They can be validated, compared with previous versions, imported into API management, published as documentation, or used to generate clients.

## 🧪 Validation and Client Generation

Basic structural validation can be performed with `Microsoft.OpenApi.Readers`. This catches parsing errors, invalid references, and structural problems. Rules such as required descriptions, response conventions, and naming standards require a rules-based tool such as Spectral.

An OpenAPI document can also be used to generate a strongly typed client. For example, an NSwag reference in a client project can generate C# code during the build:

```xml
<ItemGroup>
  <OpenApiReference Include="..\openapispecifications\v1.json">
    <CodeGenerator>NSwagCSharp</CodeGenerator>
  </OpenApiReference>
</ItemGroup>
```

Keep generated client code in the client project, not in the API project. This avoids mixing server and client dependencies and keeps the ownership boundary clear.

## 💡 Recommended Practices

- Treat the OpenAPI document as a contract, not merely a documentation page.
- Document every realistic success, validation, not-found, conflict, and error response.
- Prefer explicit response metadata when the return type or status code cannot be inferred.
- Keep request and response DTOs separate from persistence entities.
- Use XML comments for controller actions and `WithSummary` or `WithDescription` for minimal APIs.
- See [Minimal APIs in ASP.NET Core](Minimal-Api) for endpoint organization, metadata, validation, versioning, and streaming patterns.
- Add realistic, valid examples to request and response schemas.
- Use tags consistently to organize operations.
- Use transformers for cross-cutting behavior, not for ordinary endpoint descriptions.
- Preserve endpoint-specific metadata when applying global transformers.
- Generate version-specific documents when the API supports multiple versions.
- Validate generated documents in CI and compare them for breaking changes.
- Protect or disable runtime document endpoints according to the API's exposure requirements.
