# Read JSON Components

Components for parsing and querying JSON data from API responses.

## Overview

Swiftlet uses Newtonsoft.Json internally and exposes JSON as three main types:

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

![Parse JSON String](component-images/4_parse_json_string.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Text | T | Text | JSON-formatted string to parse |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| JToken | JT | JToken | Parsed JSON token |

### Example

```
[GET Request] ── Content: '{"users": [{"name": "John"}, {"name": "Jane"}]}'
                    │
              [Parse JSON String]
                    │
                 JToken ── (now queryable)
```

### Error Handling

If the input string is not valid JSON, the component displays an error message.

---

## Read JSON Object

Extracts all keys and values from a JSON object.

**Component Name:** `Read JSON Object`

**Abbreviation:** `RJO`

![Read JSON Object](component-images/4_read_json_object.png)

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

```json
Input: {"name": "John", "age": 30, "active": true}
```

```
[Parse JSON String] ── JToken ── [Read JSON Object]
                                        │
                                        ├── Keys: ["name", "age", "active"]
                                        └── JTokens: ["John", 30, true]
```

### Notes

- Throws an error if input is not a JObject (use Separate JSON Tokens to filter)
- Keys and values are parallel lists (same index corresponds to same item)

---

## Read JSON Array

Expands a JSON array into a list of individual tokens.

**Component Name:** `Read JSON Array`

**Abbreviation:** `RJA`

![Read JSON Array](component-images/4_read_json_array.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Array | JA | JToken | JSON array to read (must be an array) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| JTokens | JT | JToken (List) | Array elements as individual tokens |

### Example

```json
Input: [{"id": 1}, {"id": 2}, {"id": 3}]
```

```
[Parse JSON String] ── JToken ── [Read JSON Array]
                                        │
                                        └── JTokens: [{"id": 1}, {"id": 2}, {"id": 3}]
```

You can then process each array element individually using Grasshopper's data tree operations.

---

## Read JSON Value

Converts a JSON primitive value to Grasshopper types.

**Component Name:** `Read JSON Value`

**Abbreviation:** `RJV`

![Read JSON Value](component-images/4_read_json_value.png)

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

```json
Input: 42
```

```
[Get JSON Object Key] ── JToken ── [Read JSON Value]
                                          │
                                          ├── AsString: "42"
                                          ├── AsNumber: 42.0
                                          └── AsBool: (empty)
```

---

## Get JSON Object Key

Retrieves a specific value from a JSON object by key name.

**Component Name:** `Get JSON Object Key`

**Abbreviation:** `GJOK`

![Get JSON Object Key](component-images/4_get_json_object_key.png)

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

```json
Input: {"user": {"name": "John", "email": "john@example.com"}}
```

```
[Parse JSON String] ── JToken ── [Get JSON Object Key: "user"]
                                        │
                                        └── JToken: {"name": "John", "email": "john@example.com"}

                                        [Get JSON Object Key: "name"]
                                                    │
                                                    └── JToken: "John"
```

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

![Stringify JSON Token](component-images/4_stringify_json_token.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| JToken | JT | JToken | JSON token to convert |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Text | T | Text | Indented JSON string |

### Example

```
[Create JSON Object] ── JObject ── [Stringify JSON Token]
                                          │
                                          └── Text: {
                                                "name": "John",
                                                "age": 30
                                              }
```

Use this to:
- Display JSON in a panel for debugging
- Save JSON to a file
- Send JSON to another application

---

## Format JSON String

Prettifies a JSON string with proper indentation (without parsing to JToken first).

**Component Name:** `Format JSON String`

**Abbreviation:** `FJS`

![Format JSON String](component-images/4_format_json_string.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| JSON String | J | Text | Unformatted JSON string |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Pretty JSON | P | Text | Formatted JSON string |

### Example

```
Input: '{"name":"John","age":30}'

[Panel] ── JSON String ── [Format JSON String]
                                 │
                                 └── Pretty JSON: {
                                       "name": "John",
                                       "age": 30
                                     }
```

---

## Separate JSON Tokens

Sorts a list of mixed JSON tokens into separate lists by type.

**Component Name:** `Separate JSON Tokens`

**Abbreviation:** `SJT`

![Separate JSON Tokens](component-images/4_separate_json_tokens.png)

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

```json
Input: [{"a": 1}, [1, 2], "hello", 42, {"b": 2}]
```

```
[Read JSON Array] ── JTokens ── [Separate JSON Tokens]
                                        │
                                        ├── JObjects: [{"a": 1}, {"b": 2}]
                                        ├── JArrays: [[1, 2]]
                                        └── JValues: ["hello", 42]
```

Use this when an API returns mixed-type arrays that you need to process differently.

---

## Common Patterns

### Accessing Nested Data

```json
{"response": {"data": {"items": [{"id": 1}, {"id": 2}]}}}
```

```
[Parse JSON String]
    │
    └── [Get JSON Object Key: "response"]
            │
            └── [Get JSON Object Key: "data"]
                    │
                    └── [Get JSON Object Key: "items"]
                            │
                            └── [Read JSON Array]
                                    │
                                    └── List of item objects
```

### Processing Arrays of Objects

```json
[{"name": "Alice", "score": 95}, {"name": "Bob", "score": 87}]
```

```
[Parse JSON String] ── [Read JSON Array] ── JTokens (list of objects)
                                                │
                        [Get JSON Object Key: "name"] ── ["Alice", "Bob"]
                        [Get JSON Object Key: "score"] ── [95, 87]
```

### Handling Null Values

```json
{"name": "John", "nickname": null}
```

When accessing a null value with Read JSON Value:
- AsString returns null (empty)
- AsNumber is not set
- AsBool is not set

Check for null by testing if AsString is empty.
