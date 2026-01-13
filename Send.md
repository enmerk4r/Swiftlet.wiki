# Send Components

Components for sending HTTP requests and handling responses.

## GET Request

Sends an HTTP GET request to retrieve data from a URL.

**Component Name:** `GET Request`

**Abbreviation:** `GET`

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| URL | U | Text | URL for the web resource |
| Params | P | Query Param (List) | Query parameters (optional) |
| Headers | H | HTTP Header (List) | HTTP headers (optional) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Status | S | Integer | HTTP status code (e.g., 200, 404, 500) |
| Content | C | Text | Response body as text |
| Response | R | HTTP Response | Full response object with metadata |

### Example

```
[Panel: "https://api.github.com/repos/enmerk4r/Swiftlet"] ── URL ──┐
                                                                   │
[Create HTTP Header: "Accept", "application/json"] ─── Headers ────┼── [GET Request]
                                                                   │
                                                                   ├── Status: 200
                                                                   ├── Content: {"id": 123, ...}
                                                                   └── Response
```

---

## POST Request

Sends an HTTP POST request to create or submit data.

**Component Name:** `POST Request`

**Abbreviation:** `POST`

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| URL | U | Text | URL for the web resource |
| Body | B | Request Body | POST body content |
| Params | P | Query Param (List) | Query parameters (optional) |
| Headers | H | HTTP Header (List) | HTTP headers (optional) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Status | S | Integer | HTTP status code |
| Content | C | Text | Response body as text |
| Response | R | HTTP Response | Full response object |

### Example: Creating a Resource

```
[Create JSON Object] ── [Create Text Body] ── Body ──┐
                                                     │
[Panel: "https://api.example.com/users"] ─── URL ────┼── [POST Request]
                                                     │
[Bearer Token Auth] ─────────────────── Headers ─────┘
```

---

## PUT Request

Sends an HTTP PUT request to update/replace a resource.

**Component Name:** `PUT Request`

**Abbreviation:** `PUT`

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| URL | U | Text | URL for the web resource |
| Body | B | Request Body | PUT body content |
| Params | P | Query Param (List) | Query parameters (optional) |
| Headers | H | HTTP Header (List) | HTTP headers (optional) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Status | S | Integer | HTTP status code |
| Content | C | Text | Response body as text |
| Response | R | HTTP Response | Full response object |

---

## DELETE Request

Sends an HTTP DELETE request to remove a resource.

**Component Name:** `DELETE Request`

**Abbreviation:** `DEL`

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| URL | U | Text | URL for the web resource |
| Params | P | Query Param (List) | Query parameters (optional) |
| Headers | H | HTTP Header (List) | HTTP headers (optional) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Status | S | Integer | HTTP status code |
| Content | C | Text | Response body as text |
| Response | R | HTTP Response | Full response object |

### Example: Deleting a Resource

```
[Panel: "https://api.example.com/users/123"] ── URL ──┐
                                                      │
[API Key] ─────────────────────────────── Headers ────┼── [DELETE Request]
                                                      │
                                                      └── Status: 204
```

---

## PATCH Request

Sends an HTTP PATCH request to partially update a resource.

**Component Name:** `PATCH Request`

**Abbreviation:** `PATCH`

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| URL | U | Text | URL for the web resource |
| Body | B | Request Body | PATCH body content |
| Params | P | Query Param (List) | Query parameters (optional) |
| Headers | H | HTTP Header (List) | HTTP headers (optional) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Status | S | Integer | HTTP status code |
| Content | C | Text | Response body as text |
| Response | R | HTTP Response | Full response object |

---

## HTTP Request

A flexible component that supports all HTTP methods including HEAD, TRACE, CONNECT, and OPTIONS.

**Component Name:** `HTTP Request`

**Abbreviation:** `REQ`

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| URL | U | Text | URL for the web resource |
| Method | M | Text | HTTP method (GET, POST, PUT, DELETE, PATCH, HEAD, CONNECT, OPTIONS, TRACE) |
| Body | B | Request Body | Request body (optional) |
| Params | P | Query Param (List) | Query parameters (optional) |
| Headers | H | HTTP Header (List) | HTTP headers (optional) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Status | S | Integer | HTTP status code |
| Content | C | Text | Response body as text |
| Response | R | HTTP Response | Full response object |

### Supported Methods

| Method | Description |
|--------|-------------|
| GET | Retrieve a resource |
| POST | Create a resource |
| PUT | Replace a resource |
| DELETE | Remove a resource |
| PATCH | Partially update a resource |
| HEAD | Get headers only (no body) |
| OPTIONS | Get supported methods |
| TRACE | Diagnostic trace |
| CONNECT | Establish tunnel |

### Example: HEAD Request

```
[Panel: "https://api.example.com/file.pdf"] ── URL ──┐
[Panel: "HEAD"] ────────────────────────── Method ───┼── [HTTP Request]
                                                     │
                                                     └── Response ── [Deconstruct Response] ── Headers
```

---

## UDP Stream

Sends data as a UDP datagram (for real-time, connectionless communication).

**Component Name:** `UDP Stream`

**Abbreviation:** `UDP`

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Host | H | Text | Target host (IP or hostname) |
| Port | P | Integer | Target port (0-65535) |
| Data | D | Byte Array | Data to send (optional) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Success | S | Boolean | True if datagram was sent |
| Bytes Sent | B | Integer | Number of bytes sent |

### Notes

- UDP is connectionless; there's no guarantee of delivery
- Do not include URL schemes (use `192.168.1.1` not `udp://192.168.1.1`)
- Useful for real-time applications where occasional data loss is acceptable

---

## Throttle

Adds a delay between requests to respect API rate limits.

**Component Name:** `Throttle`

**Abbreviation:** `THRTL`

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Input Data | I | Generic | Data to pass through (optional) |
| Delay | D | Integer | Delay in milliseconds (default: 0) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Output Data | O | Generic | Unchanged input data |

### Example: Rate-Limited API Calls

```
[List of URLs] ── [GET Request] ── Content ── [Throttle: 1000ms] ── [Next Step]
```

This adds a 1-second delay after each request, useful when an API limits you to X requests per minute.

---

## Deconstruct Components

Components for extracting data from responses and request primitives.

### Deconstruct Response

Extracts all data from an HTTP response.

**Component Name:** `Deconstruct Response`

**Abbreviation:** `DR`

**Inputs:**
| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Response | R | HTTP Response | HTTP response to deconstruct |

**Outputs:**
| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Version | V | Text | HTTP version (e.g., "1.1") |
| Status | S | Integer | Status code |
| Reason | R | Text | Status reason phrase |
| Headers | H | HTTP Header (List) | Response headers |
| IsSuccess | iS | Boolean | True if status is 2xx |
| Content | C | Text | Response body as text |
| Byte Array | A | Byte Array | Response body as bytes |

### Deconstruct URL

Breaks a URL into its components.

**Component Name:** `Deconstruct URL`

**Abbreviation:** `DURL`

**Inputs:**
| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| URL | U | Text | URL string to deconstruct |

**Outputs:**
| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Base | B | Text | Base URL (without query string) |
| Scheme | S | Text | URL scheme (http/https) |
| Host | H | Text | Host component |
| Route | R | Text | Path/route |
| Params | P | Query Param (List) | Query parameters |

### Deconstruct Http Header

Extracts key and value from an HTTP header.

**Component Name:** `Deconstruct Http Header`

**Abbreviation:** `DHH`

**Inputs:**
| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Header | H | HTTP Header | Header to deconstruct |

**Outputs:**
| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Key | K | Text | Header name |
| Value | V | Text | Header value |

### Deconstruct Query Param

Extracts key and value from a query parameter.

**Component Name:** `Deconstruct Query Param`

**Abbreviation:** `DQP`

**Inputs:**
| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Param | P | Query Param | Parameter to deconstruct |

**Outputs:**
| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Key | K | Text | Parameter name |
| Value | V | Text | Parameter value |

### Deconstruct Body

Extracts content from a request body.

**Component Name:** `Deconstruct Body`

**Abbreviation:** `DB`

**Inputs:**
| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Body | B | Request Body | Request body to deconstruct |

**Outputs:**
| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Content Type | T | Text | MIME content type |
| Text | Tx | Text | Body as UTF-8 text |
| Bytes | By | Byte Array | Body as bytes |

---

## HTTP Status Codes Reference

| Range | Category | Common Codes |
|-------|----------|--------------|
| 1xx | Informational | 100 Continue |
| 2xx | Success | 200 OK, 201 Created, 204 No Content |
| 3xx | Redirection | 301 Moved, 302 Found, 304 Not Modified |
| 4xx | Client Error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found |
| 5xx | Server Error | 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable |
