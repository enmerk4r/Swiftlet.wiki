# Read XML Components

Components for parsing and querying XML documents. Useful for working with SOAP APIs, configuration files, and other XML-based data formats.

The input and output tables apply to both versions. Component images compare GH1 and GH2; worked Grasshopper example images on this page show GH1. See [Examples](Examples) for GH2 downloads, prerequisites and verification notes.

## Components

- [Parse XML](#parse-xml)
- [Get XML Elements By Tag](#get-xml-elements-by-tag)
- [Get XML Elements By XPath](#get-xml-elements-by-xpath)
- [Get XML Inner Text](#get-xml-inner-text)
- [Get XML Child Nodes](#get-xml-child-nodes)
- [Get XML Attribute Value](#get-xml-attribute-value)
- [Get XML Attributes](#get-xml-attributes)
- [Stringify XML Node](#stringify-xml-node)

---

## Overview

Swiftlet uses .NET's System.Xml internally to parse XML. The main data type is `XML Node`, which represents any element in the XML document tree.

---

## Parse XML

Parses an XML string into a queryable document.

**Component Name:** `Parse XML`

**Abbreviation:** `XML`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Parse XML in Grasshopper 1](component-images/gh1/6_parse_xml.png) | ![Parse XML in Grasshopper 2](component-images/gh2/6_parse_xml.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| XML | X | Text | XML markup string |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Document | D | XML Node | Root document element |

### Example

![](examples/06_parse_xml.png)

### Notes

- The output is the document's root element, containing the entire XML tree
- Use query components to find specific elements within the document
- Invalid XML will produce an error message

---

## Get XML Elements By Tag

Finds all elements with a specific XML tag name.

**Component Name:** `Get XML Elements By Tag`

**Abbreviation:** `BYTAG`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Get XML Elements By Tag in Grasshopper 1](component-images/gh1/6_get_xml_elements_by_tag.png) | ![Get XML Elements By Tag in Grasshopper 2](component-images/gh2/6_get_xml_elements_by_tag.png) |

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
<?xml version="1.0" encoding="UTF-8"?>
  <catalog>
    <book id="1" category="fiction">
      <title>Neuromancer</title>
      <author>William Gibson</author>
      <price>14.99</price>
    </book>
    <book id="2" category="fiction">
      <title>Blindsight</title>
      <author>Peter Watts</author>
      <price>15.50</price>
    </book>
    <book id="3" category="fiction">
      <title>Steppenwolf</title>
      <author>Hermann Hesse</author>
      <price>10.99</price>
    </book>
  </catalog>
```

![](examples/06_get_elements_by_tag_name.png)

---

## Get XML Elements By XPath

Finds elements using an XPath expression (most powerful query method).

**Component Name:** `Get XML Elements By XPath`

**Abbreviation:** `BYXPATH`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Get XML Elements By XPath in Grasshopper 1](component-images/gh1/6_get_xml_elements_by_xpath.png) | ![Get XML Elements By XPath in Grasshopper 2](component-images/gh2/6_get_xml_elements_by_xpath.png) |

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

![](examples/06_get_elements_by_xpath.png)

---

## Get XML Inner Text

Gets the text content inside an XML element.

**Component Name:** `Get XML Inner Text`

**Abbreviation:** `XMLTEXT`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Get XML Inner Text in Grasshopper 1](component-images/gh1/6_get_xml_inner_text.png) | ![Get XML Inner Text in Grasshopper 2](component-images/gh2/6_get_xml_inner_text.png) |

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

![](examples/06_get_inner_xml.png)

---

## Get XML Child Nodes

Gets all direct child nodes of an XML element.

**Component Name:** `Get XML Child Nodes`

**Abbreviation:** `XMLCHILDREN`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Get XML Child Nodes in Grasshopper 1](component-images/gh1/6_get_xml_child_nodes.png) | ![Get XML Child Nodes in Grasshopper 2](component-images/gh2/6_get_xml_child_nodes.png) |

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

### Examples:

![](examples/06_child_nodes.png)

---

## Get XML Attribute Value

Gets the value of a specific attribute from an XML element.

**Component Name:** `Get XML Attribute Value`

**Abbreviation:** `XMLATTR`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Get XML Attribute Value in Grasshopper 1](component-images/gh1/6_get_xml_attribute_value.png) | ![Get XML Attribute Value in Grasshopper 2](component-images/gh2/6_get_xml_attribute_value.png) |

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

![](examples/06_get_attribute_value.png)

---

## Get XML Attributes

Gets all attributes from an XML element as key-value pairs.

**Component Name:** `Get XML Attributes`

**Abbreviation:** `XMLATTRS`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Get XML Attributes in Grasshopper 1](component-images/gh1/6_get_xml_attributes.png) | ![Get XML Attributes in Grasshopper 2](component-images/gh2/6_get_xml_attributes.png) |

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

![](examples/06_get_attributes.png)

---

## Stringify XML Node

Converts an XML node back to a formatted XML string.

**Component Name:** `Stringify XML Node`

**Abbreviation:** `XML2STR`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Stringify XML Node in Grasshopper 1](component-images/gh1/6_stringify_xml_node.png) | ![Stringify XML Node in Grasshopper 2](component-images/gh2/6_stringify_xml_node.png) |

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

![](examples/06_stringify_xml_node.png)

Use this to:
- Display XML in a panel for debugging
- Save XML to a file
- Send XML to another application

---

## Common Patterns

### Parsing a SOAP Response

![](examples/06_parsing_soap_response.png)

### Extracting Data from RSS/Atom Feeds

![](examples/06_rss.png)

### Processing Configuration Files

![](examples/06_processing_config_files.png)

### Building and Parsing XML Round-Trip

![](examples/06_round_trip.png)