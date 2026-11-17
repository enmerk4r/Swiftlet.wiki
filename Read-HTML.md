# Read HTML Components

Components for parsing and querying HTML documents. Useful for web scraping and processing HTML responses.

The input and output tables apply to both versions. Component images compare GH1 and GH2; worked Grasshopper example images on this page show GH1. See [Examples](Examples) for GH2 downloads, prerequisites and verification notes.

## Components

- [Read HTML](#read-html)
- [Get Element By ID](#get-element-by-id)
- [Get Elements By Class Name](#get-elements-by-class-name)
- [Get Elements By Tag Name](#get-elements-by-tag-name)
- [Get Elements By XPath](#get-elements-by-xpath)
- [Get Elements By Attribute Value](#get-elements-by-attribute-value)
- [Get Attribute Value](#get-attribute-value)
- [Get Inner HTML](#get-inner-html)
- [Get Node Children](#get-node-children)
- [Get Attributes](#get-attributes)
- [Stringify HTML Node](#stringify-html-node)

---

## Overview

Swiftlet uses HtmlAgilityPack internally to parse HTML. The main data type is `HtmlNode`, which represents any element in the HTML document tree.

---

## Read HTML

Parses an HTML string into a queryable document.

**Component Name:** `Read HTML`

**Abbreviation:** `HTML`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Read HTML in Grasshopper 1](component-images/gh1/5_read_html.png) | ![Read HTML in Grasshopper 2](component-images/gh2/5_read_html.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| HTML | H | Text | HTML markup to parse |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Node | N | HTML Node | Root document node |

### Example

![](examples/05_read_html.png)

### Notes

- The output is the document root, containing the entire HTML tree
- Use query components to find specific elements within the document

---

## Get Element By ID

Finds a single element by its `id` attribute.

**Component Name:** `Get Element By ID`

**Abbreviation:** `BYID`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Get Element By ID in Grasshopper 1](component-images/gh1/5_get_element_by_id.png) | ![Get Element By ID in Grasshopper 2](component-images/gh2/5_get_element_by_id.png) |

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

![](examples/05_get_element_by_id.png)

---

## Get Elements By Class Name

Finds all elements with a specific CSS class.

**Component Name:** `Get Elements By Class Name`

**Abbreviation:** `BYCLASS`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Get Elements By Class Name in Grasshopper 1](component-images/gh1/5_get_elements_by_class_name.png) | ![Get Elements By Class Name in Grasshopper 2](component-images/gh2/5_get_elements_by_class_name.png) |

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

![](examples/05_get_element_by_class.png)

### Notes

- Matches elements that have the class among their classes (elements can have multiple classes)
- Set Recursive to false to only search immediate children

---

## Get Elements By Tag Name

Finds all elements with a specific HTML tag.

**Component Name:** `Get Elements By Tag Name`

**Abbreviation:** `BYTAG`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Get Elements By Tag Name in Grasshopper 1](component-images/gh1/5_get_elements_by_tag_name.png) | ![Get Elements By Tag Name in Grasshopper 2](component-images/gh2/5_get_elements_by_tag_name.png) |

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

### Example:

![](examples/05_get_element_by_tag.png)

---

## Get Elements By XPath

Finds elements using an XPath expression (most powerful query method).

**Component Name:** `Get Elements By XPath`

**Abbreviation:** `BYXPATH`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Get Elements By XPath in Grasshopper 1](component-images/gh1/5_get_elements_by_xpath.png) | ![Get Elements By XPath in Grasshopper 2](component-images/gh2/5_get_elements_by_xpath.png) |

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

### Example

![](examples/05_get_element_by_xpath.png)

---

## Get Elements By Attribute Value

Finds elements with a specific attribute value.

**Component Name:** `Get Elements By Attribute Value`

**Abbreviation:** `BYATTR`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Get Elements By Attribute Value in Grasshopper 1](component-images/gh1/5_get_elements_by_attribute_value.png) | ![Get Elements By Attribute Value in Grasshopper 2](component-images/gh2/5_get_elements_by_attribute_value.png) |

### Inputs

| Input | Abbr | Type | Description |
|---|---|---|---|
| Parent | P | HTML Node | Parent node |
| Attribute | A | Text | Name of the HTML attribute |
| Value | V | Text | Attribute value to search for |
| Recursive | R | Boolean | Determines whether to search for specified attribute in all of the descendants, or only one level down (optional) (default: True) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Children | C | HTML Node (List) | All matching elements |

### Example

![](examples/05_get_element_by_attribute_value.png)

---

## Get Attribute Value

Gets the value of a specific attribute from an element.

**Component Name:** `Get Attribute Value`

**Abbreviation:** `GATTR`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Get Attribute Value in Grasshopper 1](component-images/gh1/5_get_attribute_value.png) | ![Get Attribute Value in Grasshopper 2](component-images/gh2/5_get_attribute_value.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Node | N | HTML Node | Element to read attribute from |
| Attribute | A | Text | Attribute name |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Value | V | Text | Attribute value |

### Example

![](examples/05_get_attribute_value.png)

---

## Get Inner HTML

Gets the HTML content inside an element (not including the element's own tag).

**Component Name:** `Get Inner HTML`

**Abbreviation:** `INNER`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Get Inner HTML in Grasshopper 1](component-images/gh1/5_get_inner_html.png) | ![Get Inner HTML in Grasshopper 2](component-images/gh2/5_get_inner_html.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Node | N | HTML Node | Element to read |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| HTML | H | Text | Inner HTML content |

### Example

![](examples/05_get_inner_html.png)

---

## Get Node Children

Gets all direct child nodes of an element.

**Component Name:** `Get Node Children`

**Abbreviation:** `CHILDREN`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Get Node Children in Grasshopper 1](component-images/gh1/5_get_child_nodes.png) | ![Get Node Children in Grasshopper 2](component-images/gh2/5_get_child_nodes.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Node | N | HTML Node | Parent element |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Children | C | HTML Node (List) | Direct child nodes |

### Example

![](examples/05_get_node_children.png)

---

## Get Attributes

Gets all attributes of an element as key-value pairs.

**Component Name:** `Get Attributes`

**Abbreviation:** `ATTRS`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Get Attributes in Grasshopper 1](component-images/gh1/5_get_html_attributes.png) | ![Get Attributes in Grasshopper 2](component-images/gh2/5_get_html_attributes.png) |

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

![](examples/05_get_attributes.png)

---

## Stringify HTML Node

Converts an HTML node back to an HTML string (outer HTML).

**Component Name:** `Stringify HTML Node`

**Abbreviation:** `SHTML`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Stringify HTML Node in Grasshopper 1](component-images/gh1/5_stringify_html_node.png) | ![Stringify HTML Node in Grasshopper 2](component-images/gh2/5_stringify_html_node.png) |

### Inputs

| Input | Abbr | Type | Description |
|---|---|---|---|
| HTML Node | N | HTML Node | HTML Node object |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| HTML | H | Text | Outer HTML string |

### Example

![](examples/05_stringify_html_node.png)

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

![](examples/05_extracting_table_data.png)

### Extracting Links from a Page

```html
<!DOCTYPE html>
  <html>
  <body>
    <nav>
      <a href="https://example.com">Home</a>
      <a href="https://example.com/products">Products</a>
      <a href="https://example.com/about">About</a>
    </nav>
    <article>
      <p>Check out <a href="https://github.com">GitHub</a> and <a href="https://stackoverflow.com">Stack Overflow</a>.</p>
      <p>Download the <a href="/files/manual.pdf">manual</a>.</p>
    </article>
  </body>
</html>
```

![](examples/05_extracting_links_from_a_page.png)

### Finding Specific Content

```html
<!DOCTYPE html>
  <html>
  <body>
    <aside>
      <div class="article">Sidebar content (not matched)</div>
    </aside>
    <main id="main">
      <div class="article">Breaking: Local cat wins award</div>
      <div class="article">Weather forecast: Sunny all week</div>
      <div class="article">Sports: Team wins championship</div>
    </main>
  </body>
</html>
```

![](examples/05_finding_specific_content.png)

### Scraping Images

```html
<!DOCTYPE html>
  <html>
  <body>
    <header>
      <img src="https://example.com/logo.png" alt="Company Logo">
    </header>
    <gallery>
      <img src="https://example.com/photo1.jpg" alt="Mountain landscape">
      <img src="https://example.com/photo2.jpg" alt="Ocean sunset">
      <img src="https://example.com/photo3.jpg" alt="Forest trail">
    </gallery>
    <footer>
      <img src="https://example.com/icon.svg" alt="Social icon">
    </footer>
  </body>
</html>
```

![](examples/05_scrape_images.png)
