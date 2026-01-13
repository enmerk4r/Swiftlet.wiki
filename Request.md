# Request Components

Components for building HTTP request URLs, headers, query parameters, and body content.

## Create URL

Constructs a URL from its individual components.

**Component Name:** `Create URL`

**Abbreviation:** `CURL`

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

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Content | C | Generic | Text, JObject, or JArray content (optional) |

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

### Example: JSON Body

```
[Create JSON Object] ── Content ── [Create Text Body] ── Body ── [POST Request]
                                          │
                                    (right-click: JSON)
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

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Content | C | Generic | Text, JObject, or JArray content (optional) |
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

---

## Create Byte Array Body

Creates a request body from binary data.

**Component Name:** `Create Byte Array Body`

**Abbreviation:** `CBAB`

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Byte Array | A | Byte Array | Binary content |
| ContentType | T | Text | MIME type for the content |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Body | B | Request Body | The request body |

### Example: Upload Binary File

```
[File Path] ── [File To Byte Array] ── Byte Array ──┐
                                                    │
[Panel: "image/png"] ──────────────── ContentType ──┼── [Create Byte Array Body] ── Body
```

---

## Create Byte Array Body from File

Creates a request body by reading binary content directly from a file.

**Component Name:** `Create Byte Array Body from File`

**Abbreviation:** `BABFF`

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
