# Send Components

Components for sending HTTP requests and handling responses.

## GET Request

Sends an HTTP GET request to retrieve data from a URL.

**Component Name:** `GET Request`

**Abbreviation:** `GET`

![GET Request](component-images/3_get_request.png)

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

![POST Request](component-images/3_post_request.png)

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

![PUT Request](component-images/3_put_request.png)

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

![DELETE Request](component-images/3_delete_request.png)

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

![PATCH Request](component-images/3_patch_request.png)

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

![HTTP Request](component-images/3_http_request.png)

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

![UDP Stream](component-images/3_udp_stream.png)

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

![Throttle](component-images/3_throttle.png)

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

![Deconstruct Response](component-images/3_deconstruct_response.png)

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

![Deconstruct URL](component-images/3_deconstruct_url.png)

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

![Deconstruct Http Header](component-images/3_deconstruct_http_header.png)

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

![Deconstruct Query Param](component-images/3_deconstruct_query_param.png)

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

![Deconstruct Body](component-images/3_deconstruct_body.png)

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

## Large File Operations

These components use streaming to handle large files without loading them entirely into memory. They are ideal for uploading/downloading files that would otherwise cause memory issues.

### Download File

Downloads a file from a URL directly to disk using streaming.

**Component Name:** `Download File`

**Abbreviation:** `DL`

![Download File](component-images/3_download_file.png)

**Inputs:**
| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| URL | U | Text | URL to download from |
| Path | P | Text | Destination file path |
| Params | Q | Query Param (List) | Query parameters (optional) |
| Headers | H | HTTP Header (List) | HTTP headers (optional) |
| Run | R | Boolean | Set to true to start download |
| Overwrite | O | Boolean | Overwrite existing file (default: true) |

**Outputs:**
| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Done | D | Boolean | True when download is complete |
| Progress | P | Integer | Download progress (0-100%) |
| Path | F | Text | Path to downloaded file |
| Status | S | Integer | HTTP status code |
| Size | Sz | Integer | File size in bytes |
| Error | E | Text | Error message if failed |

**Features:**
- Streams directly to disk without buffering in memory
- Shows progress in component message: "Downloading... 45% (45.2 MB / 100.0 MB)"
- Creates destination directory if it doesn't exist
- Cleans up partial files on error or cancellation

**Example:**
```
[Panel: "https://example.com/large-file.zip"] ── URL ──┐
[Panel: "C:\Downloads\file.zip"] ─────────────── Path ──┼── [Download File]
[Button] ──────────────────────────────────────── Run ──┘
                                                            │
                                                     ├── Done: true
                                                     ├── Progress: 100
                                                     └── Size: 104857600
```

---

### Upload File

Uploads a file to a URL using streaming.

**Component Name:** `Upload File`

**Abbreviation:** `UL`

![Upload File](component-images/3_upload_file.png)

**Inputs:**
| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| URL | U | Text | Upload endpoint URL |
| Path | P | Text | Source file path |
| Method | M | Text | HTTP method: POST or PUT (default: POST) |
| Content Type | T | Text | MIME type (auto-detected if empty) |
| Params | Q | Query Param (List) | Query parameters (optional) |
| Headers | H | HTTP Header (List) | HTTP headers (optional) |
| Run | R | Boolean | Set to true to start upload |

**Outputs:**
| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Done | D | Boolean | True when upload is complete |
| Progress | P | Integer | Upload progress (0-100%) |
| Status | S | Integer | HTTP status code |
| Content | C | Text | Response body |
| Error | E | Text | Error message if failed |

**Features:**
- Streams from disk without loading file into memory
- Auto-detects MIME type from file extension
- Shows progress: "Uploading... 45% (45.2 MB / 100.0 MB)"

**Example:**
```
[Panel: "https://api.example.com/upload"] ──── URL ──┐
[Panel: "C:\Files\large-video.mp4"] ────────── Path ──┼── [Upload File]
[Button] ──────────────────────────────────── Run ────┘
                                                          │
                                                   ├── Done: true
                                                   ├── Status: 201
                                                   └── Content: {"id": "abc123"}
```

---

### Upload File Multipart

Uploads a file as multipart/form-data with optional additional form fields.

**Component Name:** `Upload File Multipart`

**Abbreviation:** `ULMP`

![Upload File Multipart](component-images/3_upload_file_multipart.png)

**Inputs:**
| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| URL | U | Text | Upload endpoint URL |
| Path | P | Text | Source file path |
| Field Name | N | Text | Form field name for the file (default: "file") |
| File Name | F | Text | Filename to send (defaults to actual filename) |
| Content Type | T | Text | MIME type (auto-detected if empty) |
| Fields | Fd | Multipart Field (List) | Additional form fields (optional) |
| Headers | H | HTTP Header (List) | HTTP headers (optional) |
| Run | R | Boolean | Set to true to start upload |

**Outputs:**
| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Done | D | Boolean | True when upload is complete |
| Progress | P | Integer | Upload progress (0-100%) |
| Status | S | Integer | HTTP status code |
| Content | C | Text | Response body |
| Error | E | Text | Error message if failed |

**Example: Upload with Metadata**
```
[Panel: "https://api.example.com/files"] ────── URL ──────┐
[Panel: "C:\Files\document.pdf"] ──────────── Path ───────┤
[Panel: "document"] ───────────────────── Field Name ─────┤
[Create Multipart Field Text: "title", "My Document"] ────┼── [Upload File Multipart]
[Create Multipart Field Text: "category", "reports"] ─────┤
[Button] ──────────────────────────────────────── Run ────┘
```

---

### Memory Comparison

| Operation | Standard Components | Streaming Components |
|-----------|--------------------|--------------------|
| Download 1GB file | ~4GB RAM | ~80KB RAM |
| Upload 500MB file | 500MB RAM | ~80KB RAM |
| 10 concurrent downloads | 10 × file size | ~800KB total |

---

## HTTP Status Codes Reference

| Range | Category | Common Codes |
|-------|----------|--------------|
| 1xx | Informational | 100 Continue |
| 2xx | Success | 200 OK, 201 Created, 204 No Content |
| 3xx | Redirection | 301 Moved, 302 Found, 304 Not Modified |
| 4xx | Client Error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found |
| 5xx | Server Error | 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable |
