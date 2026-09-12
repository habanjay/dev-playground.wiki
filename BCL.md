# Base Class Library (BCL)

![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![BCL](https://img.shields.io/badge/BCL-Base%20Class%20Library-0B7285)

![.NET platform overview](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1200&q=80)

The .NET Base Class Library (BCL) is the foundational set of classes, interfaces, and utility APIs available to .NET applications. It provides the core functionality most apps need, including primitive data types, collections, file and stream operations, networking, security, JSON handling, and exception support.

The BCL is one of the main reasons .NET is productive across many application types. It gives developers a consistent base for building libraries, console apps, APIs, desktop apps, mobile apps, and more.

> A shared foundation for modern application development.

## Why the BCL matters

The BCL is important because it gives every .NET application a common foundation. Developers do not need to rebuild basic capabilities for every project. Instead, they can rely on well-tested and widely used APIs that are shared across the .NET ecosystem.

Some of the most common BCL capabilities include:

- Primitive types such as `int`, `string`, `bool`, `decimal`, and `DateTime`
- Collections such as `List<T>`, `Dictionary<TKey, TValue>`, `Queue<T>`, and `HashSet<T>`
- Delegates and events for subscriptions and notifications
- Exception types for structured error handling
- File, stream, and network access
- Serialization and JSON processing
- Security and cryptography utilities
- Parsing, formatting, and URI handling

## Where the BCL fits in the .NET ecosystem

.NET is made up of several layers working together:

1. Programming languages such as C#, F#, and VB.NET
2. The .NET runtime and Common Language Runtime (CLR)
3. The Base Class Library
4. Application-specific frameworks such as ASP.NET Core, WPF, and MAUI
5. Application code built on top of that platform

The BCL sits below application frameworks. It provides the general-purpose building blocks that higher-level frameworks rely on.

## Related topics

- [HttpClient in .NET](HttpClient)
- [JSON in .NET](JSON.NET)
- [XML in .NET](XML-in-.NET)
- [OpenAPI Specification](OpenAPI-Specification)
- [ASP.NET Core](ASP.NET-Core)

In the early days, the BCL had different names and versions depending on the .NET implementation. Over time, .NET evolved into a unified platform where multiple application types share the same core library surface.

## A brief history of .NET and the BCL

The .NET story began with the .NET Framework, which introduced the original BCL for Windows-oriented development. Later, .NET Core expanded the platform to be cross-platform and more flexible. Eventually, .NET became a unified platform that could run across operating systems and workloads.

The important idea is that the BCL has always been the reusable foundation of .NET. It is the common layer that gives developers shared capabilities across languages and application models.

## Core BCL concepts

### 1. Primitive and system types

The BCL includes fundamental types for values, text, dates, and general object behavior. These types form the basis of most business logic.

Examples include:

- `int`, `double`, `decimal`, `bool`, `char`
- `string`
- `DateTime`, `TimeSpan`
- `Guid`
- `object`

These are not just language conveniences; they are part of the common .NET type system.

### 2. Collections and data structures

The BCL provides flexible data structures for common scenarios such as ordering items, indexing values, and managing collections efficiently.

Common examples:

- `List<T>` for ordered collections
- `Dictionary<TKey, TValue>` for key-value lookups
- `Queue<T>` and `Stack<T>` for processing order
- `HashSet<T>` for unique values

These structures are used heavily in business applications, APIs, and internal processing pipelines.

### 3. Events and delegates

The BCL includes event-driven programming patterns for decoupling components and reacting to actions.

Examples include:

- `Action<T>`
- `Func<T, TResult>`
- `Predicate<T>`
- `EventHandler` and `EventArgs`

This is valuable for UI apps, workflow processing, and service integrations where components need to respond to triggers without direct coupling.

### 4. Exceptions and error handling

Applications fail in predictable and unpredictable ways. The BCL includes a robust exception model that allows developers to catch and respond to specific failures.

Examples include:

- `ArgumentException`
- `NullReferenceException`
- `InvalidOperationException`
- `IOException`
- `HttpRequestException`

Structured exception handling helps keep software stable and easier to debug.

### 5. Files, streams, and I/O

The BCL includes rich APIs for reading and writing data. This covers file access, streams, memory buffers, and network-based I/O.

Typical use cases:

- Reading configuration files
- Writing logs
- Processing uploaded files
- Streaming data between services

For structured document exchange and XML examples in .NET, see [XML in .NET](XML-in-.NET).

### 6. JSON, HTTP, and networking

Modern applications often need to communicate over HTTP, parse JSON payloads, and integrate with third-party services. The BCL includes widely used APIs for these tasks.

For a practical walkthrough of JSON serialization and data contracts in .NET, see [JSON in .NET](JSON.NET).

Examples include:

- `HttpClient`
- `Uri`
- `JsonSerializer`
- `Stream`

These features let developers build connected systems without depending on additional frameworks for basic interoperability.

## Common BCL namespaces

### System
This namespace contains the fundamental types used throughout .NET, including `string`, `int`, `bool`, `DateTime`, `decimal`, and `Guid`.

### System.Collections.Generic
This is the recommended collection namespace for most code.

- `List<T>` for ordered data
- `Dictionary<TKey, TValue>` for key-value lookup
- `HashSet<T>` for unique values
- `Queue<T>` and `Stack<T>` for work queues and stack-based workflows

### System.IO
Use this namespace for files, directories, streams, and paths.

- `File` for reading and writing files
- `Directory` for folder operations
- `Path` for safe path construction
- `Stream` and `FileStream` for streaming data

### System.Text.Json
Use this namespace for JSON serialization and deserialization in modern .NET applications.

### System.Net.Http
Use `HttpClient` for communication with APIs and web services.

### System.Security.Cryptography
Use this namespace for hashing, encryption, and protecting sensitive values.

### System.Threading
Use these APIs for asynchronous execution, parallelism, and synchronization.

### System.Diagnostics
Use diagnostics for logging, tracing, and runtime monitoring.

### System.Linq
Use LINQ to filter, sort, group, and transform in-memory data. See the focused guide: [LINQ in C#](LINQ).

## Real-world example: e-commerce order processing

A common business scenario is handling orders in an online store. The application may receive a list of products, validate them, calculate totals, save order data to disk or a database, and send a notification or API request to another system.

This is where the BCL helps directly.

![Order workflow illustration](https://images.unsplash.com/photo-1556740749-887f6717d7e4?auto=format&fit=crop&w=1200&q=80)

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Net.Http;
using System.Text.Json;

var orderItems = new List<OrderItem>
{
    new("Laptop", 1200m, 1),
    new("Mouse", 25m, 2),
    new("Monitor", 350m, 1)
};

var order = new Order
{
    OrderId = Guid.NewGuid(),
    CreatedAt = DateTime.UtcNow,
    Items = orderItems,
    CustomerEmail = "customer@example.com"
};

var total = order.Items.Sum(item => item.Price * item.Quantity);
order.Total = total;

var json = JsonSerializer.Serialize(order, new JsonSerializerOptions
{
    WriteIndented = true
});

var filePath = Path.Combine("data", "orders", $"{order.OrderId}.json");
Directory.CreateDirectory(Path.GetDirectoryName(filePath)!);
File.WriteAllText(filePath, json);

using var client = new HttpClient();
var response = await client.PostAsync(
    "https://api.example.com/orders",
    new StringContent(json, System.Text.Encoding.UTF8, "application/json"));

if (response.IsSuccessStatusCode)
{
    Console.WriteLine($"Order {order.OrderId} submitted successfully.");
}
else
{
    Console.WriteLine($"Order submission failed: {response.StatusCode}");
}

public record OrderItem(string Name, decimal Price, int Quantity);

public class Order
{
    public Guid OrderId { get; set; }
    public DateTime CreatedAt { get; set; }
    public string CustomerEmail { get; set; } = string.Empty;
    public List<OrderItem> Items { get; set; } = new();
    public decimal Total { get; set; }
}
```

### Why this uses the BCL

This example relies on several BCL building blocks:

- `List<T>` to store the order items
- `Guid` to create a unique order number
- `DateTime` to capture when the order was created
- `Path` and `File` to persist the data locally
- `JsonSerializer` to convert the order into JSON
- `HttpClient` to send the order to another service
- `Exception` handling and general runtime features to keep the process reliable

This is a typical pattern in enterprise and cloud systems: collect data, validate it, format it, save it, and send it onward.

## BCL versus framework-specific libraries

The BCL is not the same as higher-level frameworks.

- The BCL provides general-purpose capabilities
- Frameworks such as ASP.NET Core provide application-specific abstractions and patterns
- Application code sits on top of both

For example:

- `System.Collections.Generic` is a BCL area
- `Microsoft.AspNetCore.Mvc` is an ASP.NET Core framework feature
- A web API controller uses both together

This separation keeps the core platform stable while allowing frameworks to add specialized features.

## Common BCL patterns

### Prefer generic collections
Use `List<T>` and `Dictionary<TKey, TValue>` over older non-generic collection types when possible. They are type-safe and easier to reason about.

### Build paths safely
Use `Path.Combine` instead of manually concatenating directory paths. This reduces errors across operating systems.

### Serialize with the standard JSON APIs
For most modern workloads, `System.Text.Json` is the default choice for JSON serialization and deserialization.

### Use async I/O for network and file work
Use `async` and `await` with `HttpClient`, `Stream`, and similar APIs for scalable I/O operations.

### Log and trace runtime behavior
Use `System.Diagnostics` for logging, trace output, and runtime monitoring.

## Example: order processing service

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Net.Http;
using System.Text;
using System.Text.Json;
using System.Threading.Tasks;

public record Product(string Sku, string Name, decimal Price, int Stock);
public record OrderItem(string Sku, int Quantity);

public class OrderService
{
    private readonly HttpClient _httpClient = new();

    public async Task PlaceOrderAsync(string customerId, IEnumerable<OrderItem> items)
    {
        var catalog = LoadCatalog();

        var orderItems = items
            .Select(item =>
            {
                var product = catalog.FirstOrDefault(p => p.Sku == item.Sku)
                    ?? throw new InvalidOperationException($"Product not found: {item.Sku}");

                if (product.Stock < item.Quantity)
                    throw new InvalidOperationException($"Not enough stock for {product.Name}");

                return new
                {
                    product.Sku,
                    product.Name,
                    Quantity = item.Quantity,
                    UnitPrice = product.Price,
                    LineTotal = product.Price * item.Quantity
                };
            })
            .ToList();

        decimal total = orderItems.Sum(x => (decimal)x.LineTotal);

        var order = new
        {
            CustomerId = customerId,
            OrderDate = DateTime.UtcNow,
            Total = total,
            Items = orderItems
        };

        var json = JsonSerializer.Serialize(order, new JsonSerializerOptions
        {
            WriteIndented = true
        });

        File.WriteAllText("order.json", json);

        using var response = await _httpClient.PostAsync(
            "https://api.example.com/orders",
            new StringContent(json, Encoding.UTF8, "application/json"));

        response.EnsureSuccessStatusCode();
    }

    private static List<Product> LoadCatalog()
    {
        return new List<Product>
        {
            new("SKU-1001", "Laptop", 999.99m, 12),
            new("SKU-1002", "Mouse", 24.50m, 40),
            new("SKU-1003", "Keyboard", 59.99m, 25)
        };
    }
}
```

### Why this example matters

This sample uses several BCL building blocks together:

- `List<T>` and `LINQ` to validate inventory and calculate totals
- `DateTime` and `decimal` for realistic business data
- `JsonSerializer` to convert the order into JSON
- `File.WriteAllText` to save a backup copy locally
- `HttpClient` to send the payload to a backend API

This is a typical real-world use of the BCL in a modern .NET application.

## Key namespaces to remember

- `System`
- `System.Collections.Generic`
- `System.IO`
- `System.Linq`
- `System.Text.Json`
- `System.Net.Http`
- `System.Threading`
- `System.Security.Cryptography`
- `System.Diagnostics`

## Further learning

To go deeper, focus on these namespaces and APIs:

- `System`
- `System.Collections.Generic`
- `System.IO`
- `System.Net.Http`
- `System.Text.Json`
- `System.Threading.Tasks`
- `System.Security.Cryptography`

These areas form the practical foundation of most .NET development work.

## Summary

The .NET Base Class Library is the common foundation of the platform. It provides the core services that almost every application needs, from value types and collections to file operations, networking, JSON, exceptions, and security utilities.

Because it is shared across .NET workloads, developers can build consistent solutions across console apps, web apps, desktop apps, and more without rewriting the basics.

The BCL is not just a collection of helper classes. It is the underlying capability layer that makes .NET productive, consistent, and reusable.
