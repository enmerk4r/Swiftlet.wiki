# Request Components

Components for building HTTP request URLs, headers, query parameters, and body content.

## Create URL

Constructs a URL from its individual components.

**Component Name:** `Create URL`

**Abbreviation:** `CURL`

![Create URL](component-images/2_create_url.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Scheme | S | Text | URL scheme (`http` or `https`) |
| Host | H | Text | Host/domain name (e.g., `api.example.com`) |
| Port | P | Integer | TCP port number (optional) |
| Route | R | Text | Path to resource (e.g., `/api/users`) (optional) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| URL | U | Text | Constructed URL string |

### Example

```
[Panel: "https"] ──→ Scheme ──┐
[Panel: "api.example.com"] ──→ Host ────┤
[Number: 443] ───────────────→ Port ────┼── [Create URL] ── "https://api.example.com:443/v1/users"
[Panel: "/v1/users"] ────────→ Route ───┘
```

---

## Create Query Param

Creates a URL query parameter (key-value pair).

**Component Name:** `Create Query Param`

**Abbreviation:** `CQP`

![Create Query Param](component-images/2_create_query_param.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Key | K | Text | Parameter name |
| Value | V | Text | Parameter value |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Param | P | Query Param | HTTP query parameter |

### Example

```
[Panel: "page"] ────→ Key ──┐
[Panel: "1"] ───────→ Value ┼── [Create Query Param] ──┐
                                                       │
[Panel: "limit"] ───→ Key ──┐                          │
[Panel: "10"] ──────→ Value ┼── [Create Query Param] ──┼── Params ── [GET Request]
                                                       │
URL: "https://api.example.com/items" ─────────────────────→ URL
```

Results in: `https://api.example.com/items?page=1&limit=10`

---

## Create HTTP Header

Creates a custom HTTP header.

**Component Name:** `Create Http Header`

**Abbreviation:** `CH`

![Create HTTP Header](component-images/2_create_http_header.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Key | K | Text | Header name (e.g., `Content-Type`, `X-Custom-Header`) |
| Value | V | Text | Header value |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Header | H | HTTP Header | The HTTP header |

### Example

```
[Panel: "Accept"] ────────────→ Key ──┐
[Panel: "application/json"] ──→ Value ┼── [Create HTTP Header] ── Headers ── [GET Request]
```

---

## Create Text Body

Creates a request body from text content with support for common MIME types.

**Component Name:** `Create Text Body`

**Abbreviation:** `CTB`

![Create Text Body](component-images/2_create_text_body.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Content | C | Generic | Text, JObject, JArray, JToken, XML Node, or HTML Node (optional) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Body | B | Request Body | The request body |

### Content Type Selection

Right-click the component to select the MIME type:
- **Text** - `text/plain`
- **JavaScript** - `application/javascript`
- **JSON** (default) - `application/json`
- **HTML** - `text/html`
- **XML** - `application/xml`

The component displays the current content type in its message bubble.

### Auto-Detection

When you connect a typed input, the content type is automatically detected:

| Input Type | Auto-Detected Content Type |
|------------|---------------------------|
| JObject, JArray, JToken | `application/json` |
| XML Node | `application/xml` |
| HTML Node | `text/html` |
| Text (string) | Keeps current selection |

This works in both interactive and headless (Rhino Compute) environments.

### Example: JSON Body

```
[Create JSON Object] ── Content ── [Create Text Body] ── Body ── [POST Request]
                                          │
                                    (auto-detects JSON)
```

### Example: XML Body

```
[Create XML Element] ── Content ── [Create Text Body] ── Body ── [POST Request]
                                          │
                                    (auto-detects XML)
```

### Example: Plain Text Body

```
[Panel: "Hello World"] ── Content ── [Create Text Body] ── Body ── [POST Request]
                                             │
                                       (right-click: Text)
```

---

## Create Text Body Custom

Creates a request body with a custom Content-Type header (for non-standard MIME types).

**Component Name:** `Create Text Body Custom`

**Abbreviation:** `CTBC`

![Create Text Body Custom](component-images/2_create_text_body_custom.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Content | C | Generic | Text, JObject, JArray, JToken, XML Node, or HTML Node (optional) |
| ContentType | T | Text | Custom MIME type (default: `application/json`) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Body | B | Request Body | The request body |

### Example: GraphQL Request

```
[Panel: "application/graphql"] ── ContentType ──┐
                                                │
[Panel: "{ users { name } }"] ─── Content ──────┼── [Create Text Body Custom] ── Body
```

### Example: Custom XML Content Type

```
[Panel: "application/soap+xml"] ── ContentType ──┐
                                                 │
[Create XML Element] ──────────── Content ───────┼── [Create Text Body Custom] ── Body
```

---

## Create Byte Array Body

Creates a request body from binary data or text content encoded as bytes.

**Component Name:** `Create Byte Array Body`

**Abbreviation:** `CBAB`

![Create Byte Array Body](component-images/2_create_byte_array_body.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Content | A | Generic | Binary or text content (see supported types below) |
| ContentType | T | Text | MIME type for the content |

### Supported Input Types

| Input Type | Behavior |
|------------|----------|
| Byte Array | Used directly |
| Text (string) | Encoded to UTF-8 bytes |
| JObject, JArray, JToken | Serialized to JSON, then UTF-8 encoded |
| XML Node | Serialized to XML, then UTF-8 encoded |
| HTML Node | Serialized to HTML, then UTF-8 encoded |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Body | B | Request Body | The request body |

### Example: Upload Binary File

```
[File Path] ── [File To Byte Array] ── Content ─────┐
                                                    │
[Panel: "image/png"] ──────────────── ContentType ──┼── [Create Byte Array Body] ── Body
```

### Example: JSON as Bytes

```
[Create JSON Object] ──────────────── Content ──────┐
                                                    │
[Panel: "application/json"] ───────── ContentType ──┼── [Create Byte Array Body] ── Body
```

---

## Create Byte Array Body from File

Creates a request body by reading binary content directly from a file.

**Component Name:** `Create Byte Array Body from File`

**Abbreviation:** `BABFF`

![Create Byte Array Body from File](component-images/2_create_byte_array_body_from_file.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Path | P | Text | Path to the file |
| ContentType | T | Text | MIME type for the content |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Body | B | Request Body | The request body |

### Example

```
[Panel: "C:\images\photo.jpg"] ─── Path ────────┐
[Panel: "image/jpeg"] ─────────── ContentType ──┼── [Create Byte Array Body from File] ── Body
```

---

## Create Multipart Form Body

Creates a multipart/form-data request body for file uploads and form submissions.

**Component Name:** `Create Multipart Form Body`

**Abbreviation:** `CMFB`

![Create Multipart Form Body](component-images/2_create_multipart_form_body.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Fields | F | Multipart Field (List) | List of form fields (optional) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Body | B | Request Body | The multipart form body |

### Example: File Upload with Metadata

```
[Create Multipart Field Text] ─── "title" field ──┐
[Create Multipart Field Bytes] ── file data ──────┼── Fields ── [Create Multipart Form Body] ── Body
```

---

## Create Multipart Field Text

Creates a text field for multipart forms.

**Component Name:** `Create Multipart Field Text`

**Abbreviation:** `CMFT`

![Create Multipart Field Text](component-images/2_create_multipart_field_text.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Name | N | Text | Field name (optional) |
| Text | T | Text | Field text value (optional) |
| ContentType | C | Text | Content type (default: `text/plain`) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Field | F | Multipart Field | The form field |

---

## Create Multipart Field Bytes

Creates a binary field for multipart forms (for file uploads).

**Component Name:** `Create Multipart Field Bytes`

**Abbreviation:** `CMFBy`

![Create Multipart Field Bytes](component-images/2_create_multipart_field_bytes.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Name | N | Text | Field name (optional) |
| Bytes | B | Byte Array | Binary content (optional) |
| FileName | F | Text | Filename for the upload (optional) |
| ContentType | C | Text | Content type (default: `application/octet-stream`) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Field | F | Multipart Field | The form field |

### Example: Complete File Upload

```
[Panel: "document"] ────────────── Name ──────┐
[File To Byte Array] ─────────────── Bytes ────┼── [Create Multipart Field Bytes]
[Panel: "report.pdf"] ─────────── FileName ───┤              │
[Panel: "application/pdf"] ──── ContentType ──┘              │
                                                             │
[Panel: "description"] ────────── Name ──┐                   │
[Panel: "Q4 Report"] ────────────── Text ┼─ [Create Multipart Field Text]
                                                             │
                                                             ├── Fields ── [Create Multipart Form Body]
```

---

## JSON Payloads

Swiftlet provides components to construct JSON payloads programmatically.

### Create JSON Value

Converts a Grasshopper value into a JSON value.

**Component Name:** `Create JSON Value`

**Abbreviation:** `CJV`

![Create JSON Value](component-images/2_create_json_value.png)

**Inputs:**
| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Value | V | Generic | String, number, boolean, or DateTime. Leave empty for null. |

**Outputs:**
| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| JValue | JV | JValue | JSON Value |

**Supported Types:**
- String → JSON string
- Number (integer or float) → JSON number
- Boolean → JSON boolean
- DateTime → JSON date string
- Empty/null → JSON null

### Create JSON Object

Creates a JSON object from key-value pairs.

**Component Name:** `Create JSON Object`

**Abbreviation:** `CJO`

![Create JSON Object](component-images/2_create_json_object.png)

**Inputs:**
| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Keys | K | Text (List) | Property names |
| Values | V | JToken (List) | Property values |

**Outputs:**
| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| JObject | O | JObject | The JSON object |

### Create JSON Array

Creates a JSON array from a list of tokens.

**Component Name:** `Create JSON Array`

**Abbreviation:** `CJA`

![Create JSON Array](component-images/2_create_json_array.png)

**Inputs:**
| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| JTokens | JT | JToken (List) | Items to include in the array |

**Outputs:**
| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| JArray | JA | JArray | The JSON array |

### Set JSON Key

Adds or updates a key in a JSON object.

**Component Name:** `Set JSON Key`

**Abbreviation:** `SJK`

![Set JSON Key](component-images/2_set_json_key.png)

**Inputs:**
| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| JObject | JO | JObject | Object to modify |
| Key | K | Text | Key name |
| JToken | JT | JToken | Value to set |

**Outputs:**
| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| JObject | JO | JObject | Updated object |

### Remove JSON Key

Removes a key from a JSON object.

**Component Name:** `Remove JSON Key`

**Abbreviation:** `RJK`

![Remove JSON Key](component-images/2_remove_json_key.png)

**Inputs:**
| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| JObject | JO | JObject | Object to modify |
| Key | K | Text | Key to remove |

**Outputs:**
| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| JObject | JO | JObject | Updated object |

### Example: Building a Complex JSON Payload

```
Goal: {"user": {"name": "John", "age": 30}, "items": [1, 2, 3]}

[Panel: "John"] ── [Create JSON Value] ────────────────────────────────────────┐
                                                                               │
[Panel: "name"] ─┐                                                             │
[Panel: "age"] ──┼─ Keys ──────┐                                               │
                               ├─ [Create JSON Object] ─── user object ────────┤
[Create JSON Value: "John"] ───┤                                               │
[Create JSON Value: 30] ───────┼─ Values                                       │
                                                                               │
[Number: 1] ─ [Create JSON Value] ─┐                                           │
[Number: 2] ─ [Create JSON Value] ─┼─ [Create JSON Array] ─── items array ─────┤
[Number: 3] ─ [Create JSON Value] ─┘                                           │
                                                                               │
[Panel: "user"] ──┐                                                            │
[Panel: "items"] ─┼─ Keys ──────┐                                              │
                                ├─ [Create JSON Object] ─── Final JSON ────────→
user object ──────┤
items array ──────┼─ Values
```

---

## XML Payloads

Swiftlet provides components to construct XML payloads programmatically.

### Create XML Element

Creates an XML element with optional attributes and child elements.

**Component Name:** `Create XML Element`

**Abbreviation:** `CXE`

![Create XML Element](component-images/2_reate_xml_element.png)

**Inputs:**
| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Name | N | Text | Element tag name |
| Text | T | Text | Inner text content (optional) |
| Namespace | NS | Text | XML namespace URI (optional) |
| Attr Names | AN | Text (List) | Attribute names (optional) |
| Attr Values | AV | Text (List) | Attribute values (optional) |
| Children | C | XML Node (List) | Child XML elements (optional) |

**Outputs:**
| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Element | E | XML Node | Created XML element |

### Example: Simple Element

```
[Panel: "title"] ────────────── Name ──┐
[Panel: "Hello World"] ─────── Text ───┼── [Create XML Element]
                                                  │
                                           Element: <title>Hello World</title>
```

### Example: Element with Attributes

```
[Panel: "book"] ──────────────────────── Name ───────┐
[Panel: "id"] ──────────────────── Attr Names ───────┼── [Create XML Element]
[Panel: "123"] ─────────────────── Attr Values ──────┤
                                                     │
                                              Element: <book id="123"/>
```

### Example: Nested Elements

```
[Panel: "title"] ─ Name ─┐
[Panel: "Book 1"] ─ Text ┼── [Create XML Element] ── Child ──┐
                                                              │
[Panel: "book"] ──────────────────────── Name ───────────────┼── [Create XML Element]
                                                              │
                                           Element: <book>
                                                     <title>Book 1</title>
                                                   </book>
```

### Example: Complete XML Document

```
Goal: <catalog xmlns="http://example.com">
        <book id="1"><title>Book One</title></book>
        <book id="2"><title>Book Two</title></book>
      </catalog>

1. Create title elements:
   [Panel: "title"] ─ Name ──┐
   [Panel: "Book One"] ─ Text ┼── [Create XML Element] ── title1

   [Panel: "title"] ─ Name ──┐
   [Panel: "Book Two"] ─ Text ┼── [Create XML Element] ── title2

2. Create book elements with children:
   [Panel: "book"] ─────────────── Name ──────┐
   [Panel: "id"] ────────────── Attr Names ───┼── [Create XML Element] ── book1
   [Panel: "1"] ─────────────── Attr Values ──┤
   title1 ──────────────────────── Children ──┘

3. Create catalog with namespace:
   [Panel: "catalog"] ──────────────────────── Name ──────┐
   [Panel: "http://example.com"] ────────── Namespace ────┼── [Create XML Element]
   [book1, book2] ─────────────────────────── Children ───┘
```

---

## Form URL Encoded Body

### Create Form URL Encoded Body

Creates a request body with `application/x-www-form-urlencoded` content type. Commonly used for HTML form submissions and OAuth token endpoints.

**Component Name:** `Create Form URL Encoded Body`

**Abbreviation:** `CFUEB`

![Create Form URL Encoded Body](component-images/2_create_form_url_encoded_body.png)

**Inputs:**
| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Keys | K | Text (List) | Form field names |
| Values | V | Text (List) | Form field values |

**Outputs:**
| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Body | B | Request Body | Form URL encoded request body |

### Example: Login Form

```
[Panel: "username"] ──┐         [Panel: "admin"] ────┐
[Panel: "password"] ──┼─ Keys   [Panel: "secret123"] ┼─ Values
                      │                              │
                      └──────────────────────────────┼── [Create Form URL Encoded Body]
                                                     │
                                                  Body: username=admin&password=secret123
```

### Example: OAuth Token Request

```
[Panel: "grant_type"] ─────┐         [Panel: "authorization_code"] ─┐
[Panel: "code"] ───────────┼─ Keys   [Panel: "abc123"] ─────────────┼─ Values
[Panel: "redirect_uri"] ───┤         [Panel: "http://localhost"] ───┤
                           │                                        │
                           └────────────────────────────────────────┼── [Create Form URL Encoded Body]
                                                                    │
                                                                 [POST Request] ── Token endpoint
```

### Notes

- Keys and Values lists must have the same count
- Values are automatically URL-encoded
- The Content-Type header is automatically set to `application/x-www-form-urlencoded`
