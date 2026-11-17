# Read JSON Components

Components for parsing and querying JSON data from API responses.

The input and output tables apply to both versions. Component images compare GH1 and GH2; worked Grasshopper example images on this page show GH1. See [Examples](Examples) for GH2 downloads, prerequisites and verification notes.

## Components

- [Parse JSON String](#parse-json-string)
- [Read JSON Object](#read-json-object)
- [Read JSON Array](#read-json-array)
- [Read JSON Value](#read-json-value)
- [Get JSON Object Key](#get-json-object-key)
- [Stringify JSON Token](#stringify-json-token)
- [Format JSON String](#format-json-string)
- [Separate JSON Tokens](#separate-json-tokens)

---

## Overview

The `JToken`, `JObject`, `JArray` and `JValue` names below are the same in GH1 and GH2.

| Type | Description | Example |
|------|-------------|---------|
| JToken | Base type for any JSON element | Any JSON value |
| JObject | JSON object (key-value pairs) | `{"name": "John"}` |
| JArray | JSON array (ordered list) | `[1, 2, 3]` |
| JValue | JSON primitive value | `"hello"`, `42`, `true`, `null` |

---

## Parse JSON String

Parses a JSON-formatted string into a queryable JToken.

**Component Name:** `Parse JSON String`

**Abbreviation:** `PJS`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Parse JSON String in Grasshopper 1](component-images/gh1/4_parse_json_string.png) | ![Parse JSON String in Grasshopper 2](component-images/gh2/4_parse_json_string.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Text | T | Text | JSON-formatted string to parse |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| JToken | JT | JToken | Parsed JSON token |

### Example

![](examples/04_parse_json_string.png)

### Error Handling

If the input string is not valid JSON, the component displays an error message.

---

## Read JSON Object

Extracts all keys and values from a JSON object.

**Component Name:** `Read JSON Object`

**Abbreviation:** `RJO`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Read JSON Object in Grasshopper 1](component-images/gh1/4_read_json_object.png) | ![Read JSON Object in Grasshopper 2](component-images/gh2/4_read_json_object.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| JObject | JO | JToken | JSON object to read (must be an object) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Keys | K | Text (List) | All property names |
| JTokens | JT | JToken (List) | Corresponding values |

### Example

![](examples/04_parse_json_object.png)

### Notes

- Throws an error if input is not a JObject (use Separate JSON Tokens to filter)
- Keys and values are parallel lists (same index corresponds to same item)
- JSON `null` property values remain valid JSON-null tokens; they are not removed from the values list

---

## Read JSON Array

Expands a JSON array into a list of individual tokens.

**Component Name:** `Read JSON Array`

**Abbreviation:** `RJA`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Read JSON Array in Grasshopper 1](component-images/gh1/4_read_json_array.png) | ![Read JSON Array in Grasshopper 2](component-images/gh2/4_read_json_array.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Array | JA | JToken | JSON array to read (must be an array) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| JTokens | JT | JToken (List) | Array elements as individual tokens |

### Example

![](examples/04_parse_json_array.png)

You can then process each array element individually using Grasshopper's data tree operations. JSON `null` elements remain valid JSON-null tokens, preserving their positions in the array.

---

## Read JSON Value

Converts a JSON primitive value to Grasshopper types.

**Component Name:** `Read JSON Value`

**Abbreviation:** `RJV`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Read JSON Value in Grasshopper 1](component-images/gh1/4_read_json_value.png) | ![Read JSON Value in Grasshopper 2](component-images/gh2/4_read_json_value.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| JValue | JV | JToken | JSON value to read |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| AsString | S | Text | Value as string |
| AsNumber | N | Number | Value as number |
| AsBool | B | Boolean | Value as boolean |

### How It Works

The component attempts to convert the value to each type:
- **AsString**: Works for all types (null returns null)
- **AsNumber**: Works for numeric values
- **AsBool**: Works for boolean values

Outputs that can't be converted are left empty.

### Example

![](examples/04_parse_json_value.png)

---

## Get JSON Object Key

Retrieves a specific value from a JSON object by key name.

**Component Name:** `Get JSON Object Key`

**Abbreviation:** `GJOK`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Get JSON Object Key in Grasshopper 1](component-images/gh1/4_get_json_object_key.png) | ![Get JSON Object Key in Grasshopper 2](component-images/gh2/4_get_json_object_key.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| JObject | JO | JObject | JSON object to query |
| Key | K | Text | Property name to retrieve |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| JToken | JT | JToken | Value at the specified key |

### Example

![](examples/04_get_json_object_key.png)

### Nested Access

Chain multiple Get JSON Object Key components to access nested properties:

```
[Parse JSON String] ── [Get JSON Object Key: "data"] ── [Get JSON Object Key: "user"] ── [Get JSON Object Key: "name"]
```

---

## Stringify JSON Token

Converts any JSON token back to a formatted string.

**Component Name:** `Stringify JSON Token`

**Abbreviation:** `SJT`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Stringify JSON Token in Grasshopper 1](component-images/gh1/4_stringify_json_token.png) | ![Stringify JSON Token in Grasshopper 2](component-images/gh2/4_stringify_json_token.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| JToken | JT | JToken | JSON token to convert |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Text | T | Text | Indented JSON string |

### Example

![](examples/04_stringify_json.png)

Use this to:
- Display JSON in a panel for debugging
- Save JSON to a file
- Send JSON to another application

---

## Format JSON String

Prettifies a JSON string with proper indentation (without parsing to JToken first).

**Component Name:** `Format JSON String`

**Abbreviation:** `FJS`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Format JSON String in Grasshopper 1](component-images/gh1/4_format_json_string.png) | ![Format JSON String in Grasshopper 2](component-images/gh2/4_format_json_string.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| JSON String | J | Text | Unformatted JSON string |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Pretty JSON | P | Text | Formatted JSON string |

### Example

![](examples/04_format_json_string.png)
---

## Separate JSON Tokens

Sorts a list of mixed JSON tokens into separate lists by type.

**Component Name:** `Separate JSON Tokens`

**Abbreviation:** `SJT`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Separate JSON Tokens in Grasshopper 1](component-images/gh1/4_separate_json_tokens.png) | ![Separate JSON Tokens in Grasshopper 2](component-images/gh2/4_separate_json_tokens.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| JTokens | JT | JToken (List) | Mixed list of JSON tokens |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| JObjects | JO | JObject (List) | All objects from the list |
| JArrays | JA | JArray (List) | All arrays from the list |
| JValues | JV | JValue (List) | All primitive values from the list |

### Example

![](examples/04_separate_json_tokens.png)

Use this when an API returns mixed-type arrays that you need to process differently.

---

## Common Patterns

### Accessing Nested Data

![](examples/04_read_indented_json.png)

### Processing Arrays of Objects

![](examples/04_processing_arrays.png)
