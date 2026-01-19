# Read XML Components

Components for parsing and querying XML documents. Useful for working with SOAP APIs, configuration files, and other XML-based data formats.

## Overview

Swiftlet uses .NET's System.Xml internally to parse XML. The main data type is `XML Node`, which represents any element in the XML document tree.

---

## Parse XML

Parses an XML string into a queryable document.

**Component Name:** `Parse XML`

**Abbreviation:** `XML`

![Parse XML](component-images/6_parse_xml.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| XML | X | Text | XML markup string |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Document | D | XML Node | Root document element |

### Example

```
[GET Request: "https://api.example.com/data.xml"] ── Content ── [Parse XML]
                                                                     │
                                                                  Document ── (root element)
```

### Notes

- The output is the document's root element, containing the entire XML tree
- Use query components to find specific elements within the document
- Invalid XML will produce an error message

---

## Get XML Elements By Tag

Finds all elements with a specific XML tag name.

**Component Name:** `Get XML Elements By Tag`

**Abbreviation:** `BYTAG`

![Get XML Elements By Tag](component-images/6_get_xml_elements_by_tag.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Parent | P | XML Node | Parent node to search within |
| Tag | T | Text | Tag name to search for |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Elements | E | XML Node (List) | All matching elements |

### Example

```xml
<catalog>
  <book><title>Book 1</title></book>
  <book><title>Book 2</title></book>
</catalog>
```

```
[Parse XML] ── Document ── [Get XML Elements By Tag: "book"]
                                   │
                                   └── Elements: [<book>...</book>, <book>...</book>]
```

---

## Get XML Elements By XPath

Finds elements using an XPath expression (most powerful query method).

**Component Name:** `Get XML Elements By XPath`

**Abbreviation:** `BYXPATH`

![Get XML Elements By XPath](component-images/6_get_xml_elements_by_xpath.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Parent | P | XML Node | Parent node to search within |
| XPath | X | Text | XPath expression |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Elements | E | XML Node (List) | All matching elements |

### Common XPath Examples

| XPath | Description |
|-------|-------------|
| `//book` | All book elements anywhere |
| `//book[@id]` | All books with an id attribute |
| `//book[@category='fiction']` | Books with category="fiction" |
| `//catalog/book` | Direct children named book |
| `//book/title` | All title elements inside book elements |
| `//book[1]` | First book element |
| `//book[last()]` | Last book element |
| `//book[position()<=3]` | First three book elements |

### Example: Complex Selection

```
[Parse XML] ── Document ── [Get XML Elements By XPath: "//book[@category='fiction']/title"]
                                   │
                                   └── Elements: [titles of fiction books]
```

---

## Get XML Inner Text

Gets the text content inside an XML element.

**Component Name:** `Get XML Inner Text`

**Abbreviation:** `XMLTEXT`

![Get XML Inner Text](component-images/6_get_xml_inner_text.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Element | E | XML Node | XML element to read |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| InnerText | T | Text | Plain text content (tags stripped) |
| InnerXml | X | Text | Inner XML markup (tags preserved) |

### Example

```xml
<title>The <em>Great</em> Gatsby</title>
```

```
[Get XML Elements By Tag: "title"] ── Elements ── [Get XML Inner Text]
                                                          │
                                                          ├── InnerText: "The Great Gatsby"
                                                          └── InnerXml: "The <em>Great</em> Gatsby"
```

---

## Get XML Child Nodes

Gets all direct child nodes of an XML element.

**Component Name:** `Get XML Child Nodes`

**Abbreviation:** `XMLCHILDREN`

![Get XML Child Nodes](component-images/6_get_xml_child_nodes.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Parent | P | XML Node | Parent element |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Children | C | XML Node (List) | Direct child nodes |

### Notes

- Returns only element nodes and non-whitespace text nodes
- Whitespace-only text nodes are filtered out

---

## Get XML Attribute Value

Gets the value of a specific attribute from an XML element.

**Component Name:** `Get XML Attribute Value`

**Abbreviation:** `XMLATTR`

![Get XML Attribute Value](component-images/6_get_xml_attribute_value.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Element | E | XML Node | Element to read attribute from |
| Attribute | A | Text | Attribute name |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Value | V | Text | Attribute value |

### Example

```xml
<book id="123" category="fiction">...</book>
```

```
[Get XML Elements By Tag: "book"] ── Elements ── [Get XML Attribute Value: "id"]
                                                          │
                                                          └── Value: "123"
```

---

## Get XML Attributes

Gets all attributes from an XML element as key-value pairs.

**Component Name:** `Get XML Attributes`

**Abbreviation:** `XMLATTRS`

![Get XML Attributes](component-images/6_get_xml_attributes.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Element | E | XML Node | Element to read |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Names | N | Text (List) | Attribute names |
| Values | V | Text (List) | Attribute values |

### Example

```xml
<book id="123" category="fiction" lang="en">...</book>
```

```
[Get XML Elements By Tag: "book"] ── Elements ── [Get XML Attributes]
                                                        │
                                                        ├── Names: ["id", "category", "lang"]
                                                        └── Values: ["123", "fiction", "en"]
```

---

## Stringify XML Node

Converts an XML node back to a formatted XML string.

**Component Name:** `Stringify XML Node`

**Abbreviation:** `XML2STR`

![Stringify XML Node](component-images/6_stringify_xml_node.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Node | N | XML Node | Node to stringify |
| Indent | I | Boolean | Pretty-print with indentation (default: true) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| XML | X | Text | XML string |

### Example

```
[Create XML Element] ── Element ── [Stringify XML Node]
                                          │
                                          └── XML: "<book id=\"123\">\n  <title>...</title>\n</book>"
```

Use this to:
- Display XML in a panel for debugging
- Save XML to a file
- Send XML to another application

---

## Common Patterns

### Parsing a SOAP Response

```
[POST Request] ── Content ── [Parse XML]
                                  │
                             [Get XML Elements By XPath: "//soap:Body/*"]
                                  │
                             Response data
```

### Extracting Data from RSS/Atom Feeds

```
[GET Request: RSS URL] ── Content ── [Parse XML]
                                          │
                                    [Get XML Elements By Tag: "item"]
                                          │
                                    [Get XML Elements By Tag: "title"]
                                          │
                                    [Get XML Inner Text] ── Article titles
```

### Processing Configuration Files

```xml
<config>
  <setting name="timeout" value="30"/>
  <setting name="retries" value="3"/>
</config>
```

```
[Parse XML] ── [Get XML Elements By Tag: "setting"]
                        │
                        ├── [Get XML Attribute Value: "name"] ── Setting names
                        └── [Get XML Attribute Value: "value"] ── Setting values
```

### Building and Parsing XML Round-Trip

```
[Create XML Element] ── Element ── [Stringify XML Node] ── XML string
                                                               │
                                                         [Parse XML]
                                                               │
                                                         Back to queryable document
```
