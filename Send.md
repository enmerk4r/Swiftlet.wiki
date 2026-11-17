# Send Components

Components for sending HTTP requests and handling responses. The request timeout defaults to 100 seconds; set it in the GH1 context menu or GH2 input panel. A timeout or transport failure reports Status -1 and an error message, rather than an HTTP response code.

The input and output tables apply to both versions. Component images compare GH1 and GH2; worked Grasshopper example images on this page show GH1. See [Examples](Examples) for GH2 downloads, prerequisites and verification notes.

## Components

- [GET Request](#get-request)
- [POST Request](#post-request)
- [PUT Request](#put-request)
- [DELETE Request](#delete-request)
- [PATCH Request](#patch-request)
- [HTTP Request](#http-request)
- [UDP Stream](#udp-stream)
- [Throttle](#throttle)
- [Deconstruct Components](#deconstruct-components)
- [Large File Operations](#large-file-operations)

---

## GET Request

Sends an HTTP GET request to retrieve data from a URL.

**Component Name:** `GET Request`

**Abbreviation:** `GET`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![GET Request in Grasshopper 1](component-images/gh1/3_get_request.png) | ![GET Request in Grasshopper 2](component-images/gh2/3_get_request.png) |

**In Grasshopper 2:** Set the request timeout in the component's input panel. The choice is saved with the definition and supports Undo and Redo.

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

![](examples/3_get_request.png)

---

## POST Request

Sends an HTTP POST request to create or submit data.

**Component Name:** `POST Request`

**Abbreviation:** `POST`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![POST Request in Grasshopper 1](component-images/gh1/3_post_request.png) | ![POST Request in Grasshopper 2](component-images/gh2/3_post_request.png) |

**In Grasshopper 2:** Set the request timeout in the component's input panel. The choice is saved with the definition and supports Undo and Redo.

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

![](examples/3_post_request.png)

---

## PUT Request

Sends an HTTP PUT request to update/replace a resource.

**Component Name:** `PUT Request`

**Abbreviation:** `PUT`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![PUT Request in Grasshopper 1](component-images/gh1/3_put_request.png) | ![PUT Request in Grasshopper 2](component-images/gh2/3_put_request.png) |

**In Grasshopper 2:** Set the request timeout in the component's input panel. The choice is saved with the definition and supports Undo and Redo.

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

### Example

![](examples/3_put_request.png)

---

## DELETE Request

Sends an HTTP DELETE request to remove a resource.

**Component Name:** `DELETE Request`

**Abbreviation:** `DELETE`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![DELETE Request in Grasshopper 1](component-images/gh1/3_delete_request.png) | ![DELETE Request in Grasshopper 2](component-images/gh2/3_delete_request.png) |

**In Grasshopper 2:** Set the request timeout in the component's input panel. The choice is saved with the definition and supports Undo and Redo.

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

![](examples/3_delete_request.png)

---

## PATCH Request

Sends an HTTP PATCH request to partially update a resource.

**Component Name:** `PATCH Request`

**Abbreviation:** `PATCH`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![PATCH Request in Grasshopper 1](component-images/gh1/3_patch_request.png) | ![PATCH Request in Grasshopper 2](component-images/gh2/3_patch_request.png) |

**In Grasshopper 2:** Set the request timeout in the component's input panel. The choice is saved with the definition and supports Undo and Redo.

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

### Example:

![](examples/3_patch_request_sm.png)

---

## HTTP Request

A flexible component that supports all HTTP methods including HEAD, TRACE, CONNECT, and OPTIONS.

**Component Name:** `HTTP Request`

**Abbreviation:** `REQ`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![HTTP Request in Grasshopper 1](component-images/gh1/3_http_request.png) | ![HTTP Request in Grasshopper 2](component-images/gh2/3_http_request.png) |

**In Grasshopper 2:** Set the request timeout in the component's input panel. The choice is saved with the definition and supports Undo and Redo.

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

![](examples/3_head_request.png)

---

## UDP Stream

Sends data as a UDP datagram (for real-time, connectionless communication).

**Component Name:** `UDP Stream`

**Abbreviation:** `UDP`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![UDP Stream in Grasshopper 1](component-images/gh1/3_udp_stream.png) | ![UDP Stream in Grasshopper 2](component-images/gh2/3_udp_stream.png) |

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

### Example:
![](examples/3_udp_stream.png)

---

## Throttle

Adds a delay between requests to respect API rate limits.

**Component Name:** `Throttle`

**Abbreviation:** `THRTL`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Throttle in Grasshopper 1](component-images/gh1/3_throttle.png) | ![Throttle in Grasshopper 2](component-images/gh2/3_throttle.png) |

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

![](examples/3_throttle.png)

This adds a 1-second delay after each request, useful when an API limits you to X requests per minute.

---

## Deconstruct Components

Components for extracting data from responses and request primitives.

### Deconstruct Response

Extracts all data from an HTTP response.

**Component Name:** `Deconstruct Response`

**Abbreviation:** `DR`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Deconstruct Response in Grasshopper 1](component-images/gh1/3_deconstruct_response.png) | ![Deconstruct Response in Grasshopper 2](component-images/gh2/3_deconstruct_response.png) |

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

**Example:**

![](examples/3_deconstruct_response.png)

### Deconstruct URL

Breaks a URL into its components.

**Component Name:** `Deconstruct URL`

**Abbreviation:** `DURL`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Deconstruct URL in Grasshopper 1](component-images/gh1/3_deconstruct_url.png) | ![Deconstruct URL in Grasshopper 2](component-images/gh2/3_deconstruct_url.png) |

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

**Example:**
![](examples/3_deconstruct_url.png)

### Deconstruct Http Header

Extracts key and value from an HTTP header.

**Component Name:** `Deconstruct Http Header`

**Abbreviation:** `DHH`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Deconstruct Http Header in Grasshopper 1](component-images/gh1/3_deconstruct_http_header.png) | ![Deconstruct Http Header in Grasshopper 2](component-images/gh2/3_deconstruct_http_header.png) |

**Inputs:**
| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Header | H | HTTP Header | Header to deconstruct |

**Outputs:**
| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Key | K | Text | Header name |
| Value | V | Text | Header value |

**Example:**
![](examples/3_deconstruct_header.png)

### Deconstruct Query Param

Extracts key and value from a query parameter.

**Component Name:** `Deconstruct Query Param`

**Abbreviation:** `DQP`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Deconstruct Query Param in Grasshopper 1](component-images/gh1/3_deconstruct_query_param.png) | ![Deconstruct Query Param in Grasshopper 2](component-images/gh2/3_deconstruct_query_param.png) |

**Inputs:**
| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Param | P | Query Param | Parameter to deconstruct |

**Outputs:**
| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Key | K | Text | Parameter name |
| Value | V | Text | Parameter value |

**Example:**

![](examples/3_deconstruct_query_param.png)

### Deconstruct Body

Extracts content from a request body.

**Component Name:** `Deconstruct Body`

**Abbreviation:** `DB`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Deconstruct Body in Grasshopper 1](component-images/gh1/3_deconstruct_body.png) | ![Deconstruct Body in Grasshopper 2](component-images/gh2/3_deconstruct_body.png) |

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

**Example:**
![](examples/3_deconstruct_request_body.png)

---

### Deconstruct Multipart Body

Breaks a multipart/form-data request body into individual multipart fields.

**Component Name:** `Deconstruct Multipart Body`

**Abbreviation:** `DMB`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Deconstruct Multipart Body in Grasshopper 1](component-images/gh1/3_deconstruct_multipart_body.png) | ![Deconstruct Multipart Body in Grasshopper 2](component-images/gh2/3_deconstruct_multipart_body.png) |

**Inputs:**
| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Body | B | Request Body | Multipart/form-data request body |

**Outputs:**
| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Fields | F | Multipart Field (List) | Individual multipart fields |

### Deconstruct Multipart Field

Extracts the name, content, filename, and MIME type of a multipart field.

**Component Name:** `Deconstruct Multipart Field`

**Abbreviation:** `DMF`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Deconstruct Multipart Field in Grasshopper 1](component-images/gh1/3_deconstruct_multipart_field.png) | ![Deconstruct Multipart Field in Grasshopper 2](component-images/gh2/3_deconstruct_multipart_field.png) |

**Inputs:**
| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Field | F | Multipart Field | Multipart field to deconstruct |

**Outputs:**
| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Name | N | Text | Field name |
| Text | Tx | Text | Text content when the field is textual |
| Bytes | By | Byte Array | Raw field bytes |
| File Name | Fn | Text | Attached filename, if present |
| Content Type | T | Text | Field MIME type |

---

## Large File Operations

These components use streaming to handle large files without loading them entirely into memory. They are ideal for uploading/downloading files that would otherwise cause memory issues.

### Download File

Downloads a file from a URL directly to disk using streaming.

**Component Name:** `Download File`

**Abbreviation:** `DL`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Download File in Grasshopper 1](component-images/gh1/3_download_file.png) | ![Download File in Grasshopper 2](component-images/gh2/3_download_file.png) |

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
| Progress | P | Integer | Download progress (0-100%), or -1 if unknown |
| Path | F | Text | Path to downloaded file |
| Status | S | Integer | HTTP status code |
| Size | Sz | Integer | File size in bytes |
| Error | E | Text | Error message if failed |

**Features:**
- Streams directly to disk without buffering in memory
- Shows progress in component message: "Downloading... 45% (45.2 MB / 100.0 MB)"
- Creates destination directory if it doesn't exist
- Cleans up partial files on error or cancellation
- Non-blocking: UI stays responsive during download

**Note on Progress:** The Progress output shows -1 when the server doesn't provide a `Content-Length` header, meaning the total file size is unknown. In this case, the Size output still shows bytes downloaded so far, but percentage cannot be calculated.

**Example:**
![](examples/3_download_file.png)

---

### Upload File

Uploads a file to a URL using streaming.

**Component Name:** `Upload File`

**Abbreviation:** `UL`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Upload File in Grasshopper 1](component-images/gh1/3_upload_file.png) | ![Upload File in Grasshopper 2](component-images/gh2/3_upload_file.png) |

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
- Non-blocking: UI stays responsive during upload

**Example:**

![](examples/3_upload_file.png)

---

### Upload File Multipart

Uploads a file as multipart/form-data with optional additional form fields.

**Component Name:** `Upload File Multipart`

**Abbreviation:** `ULMP`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Upload File Multipart in Grasshopper 1](component-images/gh1/3_upload_file_multipart_sm.png) | ![Upload File Multipart in Grasshopper 2](component-images/gh2/3_upload_file_multipart_sm.png) |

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

**Features:**
- Streams from disk without loading file into memory
- Auto-detects MIME type from file extension
- Shows progress: "Uploading... 45% (45.2 MB / 100.0 MB)"
- Non-blocking: UI stays responsive during upload
- Supports additional form fields alongside the file

**Example: Upload with Metadata**
![](examples/3_upload_file_multipart.png)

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
