# JSON in .NET

Related: [BCL](BCL) · [XML in .NET](XML-in-.NET) · [Data & Persistence](Data-Persistence) · [Fundamentals](Fundamentals)

![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![JSON](https://img.shields.io/badge/JSON-Data%20Format-4EAF47?logo=json&logoColor=white)
![System.Text.Json](https://img.shields.io/badge/System.Text.Json-Serializer-5C2D91)
![Json.NET](https://img.shields.io/badge/Json.NET-Newtonsoft.Json-00A4EF)

![JSON serialization workflow](assets/json-in-dotnet.svg)

JSON, or JavaScript Object Notation, is a lightweight, text-based data format commonly used in APIs, web applications, and service-to-service communication. In .NET, the main built-in serializer is `System.Text.Json`. The older `Newtonsoft.Json` library, often referenced as `Json.NET`, is still widely used in existing systems, but `System.Text.Json` is the recommended option for new applications.

## Why JSON matters

JSON is popular because it is:

- Easy to read and write.
- Language independent.
- Lightweight compared with XML.
- Well supported by .NET and modern web platforms.

A typical JSON workflow in .NET is:

1. Take a .NET object or collection.
2. Convert it into a JSON string payload.
3. Send it to an API, file, or storage system.
4. Read JSON in the destination and convert it back into a .NET object.

## Serialization and deserialization

The two core operations are:

- Serialization: converting an object into JSON text.
- Deserialization: converting JSON text into an object.

The central type in `System.Text.Json` is `JsonSerializer`.

```csharp
using System.Text.Json;

var forecast = new WeatherForecast
{
    Date = DateTimeOffset.Parse("2026-09-08"),
    TemperatureCelsius = 21,
    Summary = "Warm and sunny"
};

string json = JsonSerializer.Serialize(forecast);
Console.WriteLine(json);

var restored = JsonSerializer.Deserialize<WeatherForecast>(json);
```

## A realistic scenario

A retail platform needs to return weather-based product recommendations. The web front end sends a request with a location and date range. A backend service reads a weather payload and selects products such as coats, hats, sunglasses, or water bottles. JSON is used to move the weather data between services and the UI.

Example payload:

```json
{
  "date": "2026-09-08T08:00:00+00:00",
  "temperatureCelsius": 21,
  "summary": "Warm and sunny",
  "location": "Seattle",
  "recommendedProducts": [
    "Sunglasses",
    "Day Pack",
    "Water Bottle"
  ]
}
```

The corresponding C# model can be:

```csharp
public class WeatherForecast
{
    public DateTimeOffset Date { get; set; }
    public double TemperatureCelsius { get; set; }
    public string? Summary { get; set; }
    public string? Location { get; set; }
    public List<string>? RecommendedProducts { get; set; }
}
```

## System.Text.Json vs Json.NET

`System.Text.Json` is the default library in .NET and is optimized for modern workloads. `Newtonsoft.Json` continues to be useful for older applications and for features that still require a migration decision.

When moving from `Json.NET` to `System.Text.Json`, review a few important differences:

- Property naming and casing policies.
- Enum serialization behavior.
- Null handling.
- Dictionary and naming policy behavior.
- Support for custom converters.
- Handling of comments, trailing commas, and invalid JSON.

A migration is safe when the existing code behavior is understood and the replacement API can preserve the required contract.

## Configuring serialization behavior

Most applications need more than a simple object-to-string conversion. `JsonSerializerOptions` lets the developer control output and parsing behavior.

Common options include:

- `PropertyNameCaseInsensitive`
- `PropertyNamingPolicy`
- `WriteIndented`
- `DefaultIgnoreCondition`
- `DictionaryKeyPolicy`
- `Converters`

Example:

```csharp
var options = new JsonSerializerOptions
{
    WriteIndented = true,
    PropertyNameCaseInsensitive = true,
    PropertyNamingPolicy = JsonNamingPolicy.CamelCase
};

string json = JsonSerializer.Serialize(forecast, options);
```

## Controlling property behavior

You can control how properties map to JSON fields and how values are written.

Useful techniques include:

- `JsonPropertyName` for custom property mapping.
- `JsonIgnore` for hiding fields from serialization.
- `JsonStringEnumConverter` for string-based enum values.
- `JsonPropertyOrder` for ordering output properties.

Example:

```csharp
public class WeatherForecast
{
    [JsonPropertyName("description")]
    public string? Summary { get; set; }

    [JsonIgnore]
    public string? InternalNote { get; set; }
}
```

## Working with large or unknown payloads

When the JSON structure is not known ahead of time, or when you need random access without creating a full model, use the DOM APIs:

- `JsonDocument` for an immutable tree representation.
- `JsonNode` for a mutable JSON tree.

When performance matters and you need low-allocation forward-only parsing or writing, use:

- `Utf8JsonReader` for fast token-by-token reading.
- `Utf8JsonWriter` for fast UTF-8 output generation.

## Useful best practices

- Prefer `System.Text.Json` for new code.
- Reuse `JsonSerializerOptions` instances where possible.
- Use `JsonPropertyName` when external APIs do not match your model names.
- Use asynchronous APIs when reading or sending large payloads.
- Validate the shape of JSON before committing to a model.
- Use the DOM and low-level readers only when the serializer is too rigid.

## Summary

JSON is a core format for .NET services and APIs. `System.Text.Json` provides the default serializer and deserializer for the platform. `JsonSerializer`, `JsonSerializerOptions`, `JsonDocument`, `JsonNode`, `Utf8JsonReader`, and `Utf8JsonWriter` cover most real-world JSON tasks. When migrating from `Json.NET`, compare behavior carefully and adopt the most appropriate serializer for the object model and API contract.
