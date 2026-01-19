# Read HTML Components

Components for parsing and querying HTML documents. Useful for web scraping and processing HTML responses.

## Overview

Swiftlet uses HtmlAgilityPack internally to parse HTML. The main data type is `HtmlNode`, which represents any element in the HTML document tree.

---

## Read HTML

Parses an HTML string into a queryable document.

**Component Name:** `Read HTML`

**Abbreviation:** `HTML`

![Read HTML](component-images/5_read_html.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| HTML | H | Text | HTML markup to parse |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Node | N | HTML Node | Root document node |

### Example

```
[GET Request: "https://example.com"] ── Content ── [Read HTML]
                                                        │
                                                     Node ── (root of document)
```

### Notes

- The output is the document root, containing the entire HTML tree
- Use query components to find specific elements within the document

---

## Get Element By ID

Finds a single element by its `id` attribute.

**Component Name:** `Get Element By ID`

**Abbreviation:** `BYID`

![Get Element By ID](component-images/5_get_element_by_id.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Parent | P | HTML Node | Parent node to search within |
| ID | I | Text | Element ID to find |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Element | E | HTML Node | Found element (null if not found) |

### Example

```html
<div id="main-content">
  <h1>Hello World</h1>
</div>
```

```
[Read HTML] ── Node ── [Get Element By ID: "main-content"]
                               │
                               └── Element: <div id="main-content">...
```

---

## Get Elements By Class Name

Finds all elements with a specific CSS class.

**Component Name:** `Get Elements By Class Name`

**Abbreviation:** `BYCLASS`

![Get Elements By Class Name](component-images/5_get_elements_by_class_name.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Parent | P | HTML Node | Parent node to search within |
| Class | C | Text | CSS class name to match |
| Recursive | R | Boolean | Search all descendants (true) or direct children only (false). Default: true |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Children | C | HTML Node (List) | All matching elements |

### Example

```html
<div class="card">Card 1</div>
<div class="card highlighted">Card 2</div>
<div class="card">Card 3</div>
```

```
[Read HTML] ── Node ── [Get Elements By Class Name: "card"]
                               │
                               └── Children: [<div class="card">Card 1</div>, ...]
```

### Notes

- Matches elements that have the class among their classes (elements can have multiple classes)
- Set Recursive to false to only search immediate children

---

## Get Elements By Tag Name

Finds all elements with a specific HTML tag.

**Component Name:** `Get Elements By Tag Name`

**Abbreviation:** `BYTAG`

![Get Elements By Tag Name](component-images/5_get_elements_by_tag_name.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Parent | P | HTML Node | Parent node to search within |
| Tag | T | Text | HTML tag name (e.g., "div", "a", "img") |
| Recursive | R | Boolean | Search all descendants (true) or direct children only (false). Default: true |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Children | C | HTML Node (List) | All matching elements |

### Example: Find All Links

```
[Read HTML] ── Node ── [Get Elements By Tag Name: "a"]
                               │
                               └── Children: [all <a> elements]
```

### Example: Find All Images

```
[Read HTML] ── Node ── [Get Elements By Tag Name: "img"]
                               │
                               └── Children: [all <img> elements]
```

---

## Get Elements By XPath

Finds elements using an XPath expression (most powerful query method).

**Component Name:** `Get Elements By XPath`

**Abbreviation:** `BYXPATH`

![Get Elements By XPath](component-images/5_get_elements_by_xpath.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Parent | P | HTML Node | Parent node to search within |
| XPATH | X | Text | XPath expression |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Children | C | HTML Node (List) | All matching elements |

### Common XPath Examples

| XPath | Description |
|-------|-------------|
| `//div` | All div elements anywhere |
| `//div[@class='card']` | Divs with class="card" |
| `//a[@href]` | All links with href attribute |
| `//table//tr` | All rows in any table |
| `//div[@id='main']//p` | Paragraphs inside div with id="main" |
| `//input[@type='text']` | Text input fields |
| `//h1 \| //h2` | All h1 and h2 elements |
| `//div[contains(@class, 'item')]` | Divs with "item" in class attribute |

### Example: Complex Selection

```
[Read HTML] ── Node ── [Get Elements By XPath: "//table[@class='data']//tr/td[1]"]
                               │
                               └── Children: [first cell of each row in table.data]
```

---

## Get Elements By Attribute Value

Finds elements with a specific attribute value.

**Component Name:** `Get Elements By Attribute Value`

**Abbreviation:** `BYATTR`

![Get Elements By Attribute Value](component-images/5_get_elements_by_attribute_value.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Parent | P | HTML Node | Parent node to search within |
| Name | N | Text | Attribute name |
| Value | V | Text | Attribute value to match |
| Recursive | R | Boolean | Search all descendants (true) or direct children only (false). Default: true |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Children | C | HTML Node (List) | All matching elements |

### Example: Find All External Links

```
[Read HTML] ── Node ── [Get Elements By Attribute Value]
                               │     Name: "target"
                               │     Value: "_blank"
                               │
                               └── Children: [all links that open in new tab]
```

---

## Get Attribute Value

Gets the value of a specific attribute from an element.

**Component Name:** `Get Attribute Value`

**Abbreviation:** `GATTR`

![Get Attribute Value](component-images/5_get_attribute_value.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Node | N | HTML Node | Element to read attribute from |
| Attribute | A | Text | Attribute name |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Value | V | Text | Attribute value |

### Example: Get All Image URLs

```
[Get Elements By Tag Name: "img"]
           │
           └── Children ── [Get Attribute Value: "src"]
                                    │
                                    └── Value: ["image1.jpg", "image2.png", ...]
```

### Example: Get Link Destinations

```
[Get Elements By Tag Name: "a"]
           │
           └── Children ── [Get Attribute Value: "href"]
                                    │
                                    └── Value: ["https://...", "/page2", ...]
```

---

## Get Inner HTML

Gets the HTML content inside an element (not including the element's own tag).

**Component Name:** `Get Inner HTML`

**Abbreviation:** `INNER`

![Get Inner HTML](component-images/5_get_inner_html.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Node | N | HTML Node | Element to read |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| HTML | H | Text | Inner HTML content |

### Example

```html
<div id="content"><p>Hello</p><p>World</p></div>
```

```
[Get Element By ID: "content"] ── Element ── [Get Inner HTML]
                                                    │
                                                    └── HTML: "<p>Hello</p><p>World</p>"
```

---

## Get Node Children

Gets all direct child nodes of an element.

**Component Name:** `Get Node Children`

**Abbreviation:** `CHILDREN`

![Get Node Children](component-images/5_get_child_nodes.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Node | N | HTML Node | Parent element |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Children | C | HTML Node (List) | Direct child nodes |

---

## Get Attributes

Gets all attributes of an element as key-value pairs.

**Component Name:** `Get Attributes`

**Abbreviation:** `ATTRS`

![Get Attributes](component-images/5_get_html_attributes.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Node | N | HTML Node | Element to read |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Keys | K | Text (List) | Attribute names |
| Values | V | Text (List) | Attribute values |

### Example

```html
<a href="/page" class="link" data-id="123">Click</a>
```

```
[Get Element...] ── Element ── [Get Attributes]
                                      │
                                      ├── Keys: ["href", "class", "data-id"]
                                      └── Values: ["/page", "link", "123"]
```

---

## Stringify HTML Node

Converts an HTML node back to an HTML string (outer HTML).

**Component Name:** `Stringify HTML Node`

**Abbreviation:** `SHTML`

![Stringify HTML Node](component-images/5_stringify_html_node.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Node | N | HTML Node | Node to stringify |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| HTML | H | Text | Outer HTML string |

### Example

```
[Get Element By ID: "header"] ── Element ── [Stringify HTML Node]
                                                   │
                                                   └── HTML: "<div id=\"header\">...</div>"
```

---

## Common Web Scraping Patterns

### Extracting Table Data

```html
<table>
  <tr><td>Name</td><td>Score</td></tr>
  <tr><td>Alice</td><td>95</td></tr>
  <tr><td>Bob</td><td>87</td></tr>
</table>
```

```
[Read HTML] ── [Get Elements By Tag Name: "tr"]
                        │
                        └── [Get Elements By Tag Name: "td"]
                                     │
                                     └── [Get Inner HTML] ── cell contents
```

### Extracting Links from a Page

```
[GET Request: URL] ── Content ── [Read HTML]
                                      │
                                 [Get Elements By Tag Name: "a"]
                                      │
                                 [Get Attribute Value: "href"]
                                      │
                                 List of all link URLs
```

### Finding Specific Content

```
[Read HTML] ── [Get Element By ID: "main"]
                        │
               [Get Elements By Class Name: "article"]
                        │
               [Get Inner HTML]
                        │
               Article content text
```

### Scraping Images

```
[Read HTML] ── [Get Elements By Tag Name: "img"]
                        │
                        ├── [Get Attribute Value: "src"] ── Image URLs
                        └── [Get Attribute Value: "alt"] ── Alt text
```
