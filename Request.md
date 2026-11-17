# Request Components

Components for building HTTP request URLs, headers, query parameters, and body content.

Older Create Multipart Form Body Named/Unnamed components remain GH1-only. For new GH2 definitions, use Multipart Field Text or Bytes with Create Multipart Form Body; see [opening older definitions](Grasshopper-2#older-swiftlet-components).

The input and output tables apply to both versions. Component images compare GH1 and GH2; worked Grasshopper example images on this page show GH1. See [Examples](Examples) for GH2 downloads, prerequisites and verification notes.

## Components

- [Create URL](#create-url)
- [Create Query Param](#create-query-param)
- [Create HTTP Header](#create-http-header)
- [Create Text Body](#create-text-body)
- [Create Text Body Custom](#create-text-body-custom)
- [Create Byte Array Body](#create-byte-array-body)
- [Create Byte Array Body from File](#create-byte-array-body-from-file)
- [Create Multipart Form Body](#create-multipart-form-body)
- [Create Multipart Field Text](#create-multipart-field-text)
- [Create Multipart Field Bytes](#create-multipart-field-bytes)
- [Create JSON Value](#create-json-value)
- [Create JSON Object](#create-json-object)
- [Create JSON Array](#create-json-array)
- [Set JSON Key](#set-json-key)
- [Remove JSON Key](#remove-json-key)
- [Merge JSON Objects](#merge-json-objects)
- [Create XML Element](#create-xml-element)
- [Create Form URL Encoded Body](#create-form-url-encoded-body)

---

## Create URL

Constructs a URL from its individual components.

**Component Name:** `Create URL`

**Abbreviation:** `CURL`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Create URL in Grasshopper 1](component-images/gh1/2_create_url.png) | ![Create URL in Grasshopper 2](component-images/gh2/2_create_url.png) |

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

![](examples/2_create_url.png)

---

## Create Query Param

Creates a URL query parameter (key-value pair).

**Component Name:** `Create Query Param`

**Abbreviation:** `CQP`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Create Query Param in Grasshopper 1](component-images/gh1/2_create_query_param.png) | ![Create Query Param in Grasshopper 2](component-images/gh2/2_create_query_param.png) |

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

![](examples/2_query_param.png)

## Create HTTP Header

Creates a custom HTTP header.

**Component Name:** `Create Http Header`

**Abbreviation:** `CH`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Create HTTP Header in Grasshopper 1](component-images/gh1/2_create_http_header.png) | ![Create HTTP Header in Grasshopper 2](component-images/gh2/2_create_http_header.png) |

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

![](examples/2_header.png)

---

## Create Text Body

Creates a request body from text content with support for common MIME types.

**Component Name:** `Create Text Body`

**Abbreviation:** `CTB`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Create Text Body in Grasshopper 1](component-images/gh1/2_create_text_body.png) | ![Create Text Body in Grasshopper 2](component-images/gh2/2_create_text_body.png) |

**In Grasshopper 2:** Choose the plain-text content type in the input panel. This replaces the GH1 right-click choice.

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Content | C | Generic | Text, JSON Object, JSON Array, JSON Token, JSON Value, XML Node, or HTML Node (optional) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Body | B | Request Body | The request body |

### Content Type Selection

In GH1, right-click the component to choose the MIME type. In GH2, use its input panel:

- **Text** - `text/plain`
- **JavaScript** - `application/javascript`
- **JSON** (default) - `application/json`
- **HTML** - `text/html`
- **XML** - `application/xml`

The label beneath the component shows the content type used for its output.

### Auto-Detection

When you connect a typed input, the content type is automatically detected:

| Input Type | Auto-Detected Content Type |
|------------|---------------------------|
| JSON Object, JSON Array, JSON Token, JSON Value | `application/json` |
| XML Node | `application/xml` |
| HTML Node | `text/html` |
| Text (string) | Keeps current selection |

In 0.4.0, the detected type applies only to the current typed input; it does not change your saved choice. Switching back to plain text uses that choice again, in both GH1 and GH2.

### Example: JSON Body

![](examples/2_text_body_json.png)

---

## Create Text Body Custom

Creates a request body with a custom Content-Type header (for non-standard MIME types).

**Component Name:** `Create Text Body Custom`

**Abbreviation:** `CTBC`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Create Text Body Custom in Grasshopper 1](component-images/gh1/2_create_text_body_custom.png) | ![Create Text Body Custom in Grasshopper 2](component-images/gh2/2_create_text_body_custom.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Content | C | Generic | Text, JSON Object, JSON Array, JSON Token, JSON Value, XML Node, or HTML Node (optional) |
| ContentType | T | Text | Custom MIME type (default: `application/json`) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Body | B | Request Body | The request body |

### Example: Custom XML Content Type

![](examples/2_custom_body_xml.png)

---

## Create Byte Array Body

Creates a request body from binary data or text content encoded as bytes.

**Component Name:** `Create Byte Array Body`

**Abbreviation:** `CBAB`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Create Byte Array Body in Grasshopper 1](component-images/gh1/2_create_byte_array_body.png) | ![Create Byte Array Body in Grasshopper 2](component-images/gh2/2_create_byte_array_body.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Content | C | Generic | Binary or text content (see supported types below) |
| ContentType | T | Text | MIME type for the content |

### Supported Input Types

| Input Type | Behavior |
|------------|----------|
| Byte Array | Used directly |
| Text (string) | Encoded to UTF-8 bytes |
| JSON Object, JSON Array, JSON Token, JSON Value | Serialized to JSON, then UTF-8 encoded |
| XML Node | Serialized to XML, then UTF-8 encoded |
| HTML Node | Serialized to HTML, then UTF-8 encoded |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Body | B | Request Body | The request body |

### Example: Upload Text as a Byte Array

![](examples/2_binary_body.png)

---

## Create Byte Array Body from File

Creates a request body by reading binary content directly from a file.

**Component Name:** `Create Byte Array Body from File`

**Abbreviation:** `BABFF`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Create Byte Array Body from File in Grasshopper 1](component-images/gh1/2_create_byte_array_body_from_file.png) | ![Create Byte Array Body from File in Grasshopper 2](component-images/gh2/2_create_byte_array_body_from_file.png) |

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

![](examples/2_binary_body_from_file.png)

---

## Create Multipart Form Body

Creates a multipart/form-data request body for file uploads and form submissions.

**Component Name:** `Create Multipart Form Body`

**Abbreviation:** `CMFB`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Create Multipart Form Body in Grasshopper 1](component-images/gh1/2_create_multipart_form_body.png) | ![Create Multipart Form Body in Grasshopper 2](component-images/gh2/2_create_multipart_form_body.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Fields | F | Multipart Field (List) | List of form fields (optional) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Body | B | Request Body | The multipart form body |

### Example: File Upload

![](examples/2_create_multipart_form_body.png)

---

## Create Multipart Field Text

Creates a text field for multipart forms.

**Component Name:** `Create Multipart Field Text`

**Abbreviation:** `CMFT`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Create Multipart Field Text in Grasshopper 1](component-images/gh1/2_create_multipart_field_text.png) | ![Create Multipart Field Text in Grasshopper 2](component-images/gh2/2_create_multipart_field_text.png) |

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

### Example
![](examples/2_create_multipart_form_text_body.png)

---

## Create Multipart Field Bytes

Creates a binary field for multipart forms (for file uploads).

**Component Name:** `Create Multipart Field Bytes`

**Abbreviation:** `CMFBy`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Create Multipart Field Bytes in Grasshopper 1](component-images/gh1/2_create_multipart_field_bytes.png) | ![Create Multipart Field Bytes in Grasshopper 2](component-images/gh2/2_create_multipart_field_bytes.png) |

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

![](examples/2_create_multipart_form_body.png)

---

## Create JSON Value

Converts a Grasshopper value into a JSON value.

**Component Name:** `Create JSON Value`

**Abbreviation:** `CJV`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Create JSON Value in Grasshopper 1](component-images/gh1/2_create_json_value.png) | ![Create JSON Value in Grasshopper 2](component-images/gh2/2_create_json_value.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Value | V | Generic | String, number, boolean, or DateTime. Leave empty for null. |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| JValue | JV | JValue | JSON Value |

### Supported Types

- String -> JSON string
- Number (integer or float) -> JSON number
- Boolean -> JSON boolean
- DateTime -> JSON date string
- Empty/null -> JSON null

### Example

![](examples/2_create_json_value.png)

---

## Create JSON Object

Creates a JSON object from key-value pairs.

**Component Name:** `Create JSON Object`

**Abbreviation:** `CJO`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Create JSON Object in Grasshopper 1](component-images/gh1/2_create_json_object.png) | ![Create JSON Object in Grasshopper 2](component-images/gh2/2_create_json_object.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Keys | K | Text (List) | Property names |
| Values | V | JToken (List) | Property values |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| JObject | O | JObject | The JSON object |

### Example

![](examples/2_create_json_object.png)

---

## Create JSON Array

Creates a JSON array from a list of tokens.

**Component Name:** `Create JSON Array`

**Abbreviation:** `CJA`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Create JSON Array in Grasshopper 1](component-images/gh1/2_create_json_array.png) | ![Create JSON Array in Grasshopper 2](component-images/gh2/2_create_json_array.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| JTokens | JT | JToken (List) | Items to include in the array |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| JArray | JA | JArray | The JSON array |

### Example

![](examples/2_create_json_array.png)

---

## Set JSON Key

Adds or updates a key in a JSON object.

**Component Name:** `Set JSON Key`

**Abbreviation:** `SJK`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Set JSON Key in Grasshopper 1](component-images/gh1/2_set_json_key.png) | ![Set JSON Key in Grasshopper 2](component-images/gh2/2_set_json_key.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| JObject | JO | JObject | Object to modify |
| Key | K | Text | Key name |
| JToken | JT | JToken | Value to set |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| JObject | JO | JObject | Updated object |

### Example

![](examples/2_set_json_key.png)

---

## Remove JSON Key

Removes a key from a JSON object.

**Component Name:** `Remove JSON Key`

**Abbreviation:** `RJK`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Remove JSON Key in Grasshopper 1](component-images/gh1/2_remove_json_key.png) | ![Remove JSON Key in Grasshopper 2](component-images/gh2/2_remove_json_key.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| JObject | JO | JObject | Object to modify |
| Key | K | Text | Key to remove |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| JObject | JO | JObject | Updated object |

### Example

![](examples/2_remove_json_key.png)

---

## Merge JSON Objects

Merges two JSON objects into one object. Nested objects are merged recursively.

**Component Name:** `Merge JSON Objects`

**Abbreviation:** `MJO`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Merge JSON Objects in Grasshopper 1](component-images/gh1/2_merge_json_objects.png) | ![Merge JSON Objects in Grasshopper 2](component-images/gh2/2_merge_json_objects.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| JSON Object A | A | JObject | Base object |
| JSON Object B | B | JObject | Incoming object to merge into A |
| Mode | M | Integer | Conflict mode: `0 = A wins`, `1 = B wins`, `2 = A wins unless null`, `3 = B wins unless null` |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| JObject | JO | JObject | Merged JSON object |

### Notes

- Nested JSON objects are merged recursively
- Default mode is `1` (`B wins`)
- Useful for layering defaults with overrides before sending a request

---

## Create XML Element

Creates an XML element with optional attributes and child elements.

**Component Name:** `Create XML Element`

**Abbreviation:** `CXE`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Create XML Element in Grasshopper 1](component-images/gh1/2_create_xml_element.png) | ![Create XML Element in Grasshopper 2](component-images/gh2/2_create_xml_element.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Name | N | Text | Element tag name |
| Text | T | Text | Inner text content (optional) |
| Namespace | NS | Text | XML namespace URI (optional) |
| Attr Names | AN | Text (List) | Attribute names (optional) |
| Attr Values | AV | Text (List) | Attribute values (optional) |
| Children | C | XML Node (List) | Child XML elements (optional) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Element | E | XML Node | Created XML element |

### Example

![](examples/2_create_xml_element.png)

---

## Create Form URL Encoded Body

Creates a request body with `application/x-www-form-urlencoded` content type. Commonly used for HTML form submissions and OAuth token endpoints.

**Component Name:** `Create Form URL Encoded Body`

**Abbreviation:** `CFUEB`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Create Form URL Encoded Body in Grasshopper 1](component-images/gh1/2_create_form_url_encoded_body.png) | ![Create Form URL Encoded Body in Grasshopper 2](component-images/gh2/2_create_form_url_encoded_body.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Keys | K | Text (List) | Form field names |
| Values | V | Text (List) | Form field values |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Body | B | Request Body | Form URL encoded request body |

### Notes

- Keys and Values lists must have the same count
- Values are automatically URL-encoded
- The Content-Type header is automatically set to `application/x-www-form-urlencoded`

### Example

![](examples/2_create_form_url_encoded_body.png)
