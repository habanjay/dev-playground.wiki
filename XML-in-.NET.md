# XML in .NET

Related: [BCL](BCL) · [JSON in .NET](JSON.NET) · [Data & Persistence](Data-Persistence) · [Fundamentals](Fundamentals) · [ASP.NET Core](ASP.NET-Core) · [.NET Project Setup](.NET-Project-Setup)

![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet&logoColor=white)
![XML](https://img.shields.io/badge/XML-Data%20Exchange-8B5CF6)
![XSD](https://img.shields.io/badge/XSD-Validation-16A34A)
![LINQ-to-XML](https://img.shields.io/badge/LINQ%20to%20XML-XDocument%20XElement-6C63FF)

![XML workflow](assets/xml-in-dotnet.svg)

XML is a text-based markup language used to represent structured data. It is commonly used for configuration files, file exchange, document storage, service payloads, and cached data feeds. In .NET, the `System.Xml.Linq` namespace provides the main APIs for building, reading, querying, and transforming XML documents through `XDocument`, `XElement`, `XAttribute`, and related types.

## Why XML remains useful

XML is still valuable when a system needs a self-describing, portable, and strongly typed exchange format. Typical use cases include:

- Order and product feeds from a supplier
- Financial or inventory documents exchanged between business systems
- Configuration and metadata files
- Cached reference data that changes infrequently
- XML payloads used with SOAP or document-based integrations

XML is often paired with an XSD schema when the structure must be controlled and validated.

## Core XML concepts

An XML document usually has:

- A declaration, such as `<?xml version="1.0" encoding="utf-8"?>`
- A single root element
- Nested child elements
- Attributes where a value describes an element
- Optional comments and namespaces

A sample XML document:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Products>
  <Product>
    <ProductID>1001</ProductID>
    <Name>Trail Running Backpack</Name>
    <Color>Blue</Color>
    <ListPrice>109.99</ListPrice>
  </Product>
</Products>
```

## The .NET XML model

The most common LINQ to XML types are:

- `XDocument` represents the full XML document.
- `XElement` represents one element and its children.
- `XAttribute` represents an attribute value.
- `XDeclaration` stores the XML declaration metadata.

### Example: creating an XML document

```csharp
using System;
using System.Xml.Linq;

var doc = new XDocument(
    new XDeclaration("1.0", "utf-8", "yes"),
    new XComment("Product catalog feed"),
    new XElement("Products",
        new XElement("Product",
            new XElement("ProductID", 1001),
            new XElement("Name", "Trail Running Backpack"),
            new XElement("Color", "Blue"),
            new XElement("ListPrice", 109.99m)
        )
    )
);

Console.WriteLine(doc);
```

## Reading XML from a file

The `XDocument.Load` and `XElement.Load` methods load an XML file from disk. `XDocument.Parse` and `XElement.Parse` can create objects from a string.

```csharp
using System.Xml.Linq;

var doc = XDocument.Load("products.xml");
var firstProduct = doc.Root?.Element("Product");

Console.WriteLine(firstProduct?.Element("Name")?.Value);
```

## Updating XML

After loading an XML document, use LINQ queries and element traversal to find nodes and update values.

```csharp
using System.Xml.Linq;

var doc = XDocument.Load("products.xml");
var product = doc.Descendants("Product")
    .FirstOrDefault(p => p.Element("ProductID")?.Value == "1001");

if (product != null)
{
    product.Element("Name")!.Value = "Trail Running Pack";
    product.Element("ListPrice")!.Value = "129.99";
}

doc.Save("products.xml");
```

## Validation with XSD

An XML schema document, or XSD, acts as a contract for the XML structure. Schemas describe allowable elements, child order, and required data types.

```csharp
using System.Xml;
using System.Xml.Linq;
using System.Xml.Schema;

var doc = XDocument.Load("products.xml");
var schemaSet = new XmlSchemaSet();
schemaSet.Add(null, "products.xsd");

var errors = false;

doc.Validate(schemaSet, (sender, args) =>
{
    errors = true;
    Console.WriteLine($"Validation error: {args.Message}");
});

if (!errors)
    Console.WriteLine("The XML document is valid.");
```

## XPath and LINQ to XML

XPath is useful in older XML pipelines and can still be used with the `System.Xml.XPath` extensions. LINQ to XML is usually the preferred API for new .NET work.

```csharp
using System.Xml.Linq;
using System.Xml.XPath;

var doc = XDocument.Load("products.xml");
var redProducts = doc.XPathSelectElements("/Products/Product[Color='Red']");

foreach (var product in redProducts)
{
    Console.WriteLine(product.Element("Name")?.Value);
}
```

## Real-world scenario: supplier product catalog sync

A retail company collects product information from an external supplier and stores it temporarily in a local XML feed. The feed is validated against an XSD file and then imported into a product index. The service uses the XML file because the exchange format is stable and readable, and the data is changed infrequently enough to make the local cache useful.

The XML payload can look like this:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Products>
  <Product>
    <ProductID>1001</ProductID>
    <Name>Trail Running Backpack</Name>
    <Color>Blue</Color>
    <Category>Outdoor</Category>
    <ListPrice>109.99</ListPrice>
  </Product>
  <Product>
    <ProductID>1002</ProductID>
    <Name>Compact Rain Jacket</Name>
    <Color>Black</Color>
    <Category>Outdoor</Category>
    <ListPrice>79.50</ListPrice>
  </Product>
</Products>
```

A practical workflow:

1. Download a supplier product feed as XML.
2. Validate it using an XSD schema.
3. Load the document with `XDocument.Load`.
4. Read product fields such as `ProductID`, `Name`, `Color`, `Category`, and `ListPrice`.
5. Map the fields to internal product records.
6. Store the normalized result in a database or cache.

## Example workflow in C#

```csharp
using System;
using System.Linq;
using System.Xml.Linq;

var doc = XDocument.Load("products.xml");

var products = doc.Root!
    .Elements("Product")
    .Select(p => new
    {
        ProductId = int.Parse(p.Element("ProductID")!.Value),
        Name = p.Element("Name")!.Value,
        Color = p.Element("Color")!.Value,
        Category = p.Element("Category")!.Value,
        ListPrice = decimal.Parse(p.Element("ListPrice")!.Value)
    })
    .ToList();

foreach (var product in products)
{
    Console.WriteLine($"{product.ProductId} | {product.Name} | {product.Color} | {product.Category} | {product.ListPrice:C}");
}
```

## Best practices

- Prefer `XDocument` when a full document is needed.
- Prefer `XElement` when you are working with a single element or subtree.
- Validate XML with an XSD before processing external files.
- Use safe null checks when reading optional fields.
- Keep the XML schema and C# model in sync when exchanging enterprise data.
- Prefer `XmlWriterSettings` and formatting options when writing XML for readability or file exchange.

## Summary

XML in .NET is most commonly handled through `System.Xml.Linq`. Use `XDocument` and `XElement` to create, load, transform, and save XML. Pair XML with XSD when the structure must be enforced. In real systems, a common example is a supplier product or order feed that must be validated, parsed, and transferred into an internal record model.
