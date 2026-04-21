# Swiftlet

![Swiftlet Logo](https://github.com/enmerk4r/Swiftlet/blob/main/Assets/Logo/Logo_Readme.png)

**Swiftlet** is a Grasshopper plugin that lets you interact with web APIs directly from Grasshopper. It is essentially cURL for Grasshopper: a general-purpose HTTP client that also provides server-side capabilities for receiving HTTP requests, WebSocket communication, and implementing MCP (Model Context Protocol) servers.

The active codebase targets the modern Rhino 8+ line across Windows, Mac, and Linux.

### Example of calling ChatGPT API:

![](examples/00_chatgpt.png)

## Features

- **HTTP Client**: Send GET, POST, PUT, DELETE, PATCH, HEAD, CONNECT, OPTIONS, and TRACE requests
- **Authentication**: Support for Basic Auth, Bearer Token, API Key, and OAuth 2.0 (with PKCE)
- **JSON Handling**: Parse, create, query, and manipulate JSON data
- **XML Handling**: Parse, create, query, and manipulate XML data
- **HTML Parsing**: Parse and query HTML documents using XPath, class names, IDs, and more
- **WebSocket Support**: Connect to WebSocket servers and create WebSocket servers
- **HTTP Server**: Build HTTP APIs within Grasshopper
- **MCP Server**: Expose Grasshopper tools to MCP-compatible AI agents, with generated host configs and richer response content
- **Utilities**: Base64 encoding, compression, QR codes, CSV handling, viewport capture, and more

## Installation

### Option 1: Yak Package Manager (Recommended)

1. Open Rhino
2. Type `PackageManager` in the command line
3. Search for "Swiftlet"
4. Click Install

### Option 2: Food4Rhino

Download directly from [Food4Rhino](https://www.food4rhino.com/en/app/swiftlet)

## Quick Start

### Making a Simple GET Request

1. Add a **GET Request** component to your canvas
2. Connect a URL (e.g., `https://api.github.com/zen`) to the URL input
3. The **Status** output shows the HTTP status code (200 = success)
4. The **Content** output contains the response body

### Making a POST Request with JSON

1. Create your JSON payload:
   - Use **Create JSON Value** to create primitive values
   - Use **Create JSON Object** with keys and values
2. Use **Create Text Body** (set to JSON mode via the right-click menu)
3. Connect the body to a **POST Request** component

### Parsing JSON Responses

1. Connect the response content to **Parse JSON String**
2. Use **Read JSON Object** to get keys and values
3. Use **Read JSON Array** to iterate over arrays
4. Use **Get JSON Object Key** to extract specific values

## Component Categories

| Category | Description |
|----------|-------------|
| [Auth](Auth) | Authentication headers (Basic, Bearer, API Key, OAuth 2.0) |
| [Request](Request) | Build request bodies, headers, query params, URLs, JSON, and XML |
| [Send](Send) | HTTP methods and response handling |
| [Read JSON](Read-JSON) | Parse and query JSON data |
| [Read HTML](Read-HTML) | Parse and query HTML documents |
| [Read XML](Read-XML) | Parse and query XML documents |
| [Utilities](Utilities) | Base64, compression, QR codes, CSV, files, viewport capture |
| [Server](Server) | HTTP server, HTTP listener, WebSocket client/server, UDP listener |
| [MCP](MCP) | Model Context Protocol server for AI integration |

## Examples

### Fetching Data from a REST API

![](examples/00_api_call.png)

### Uploading a File

![](examples/00_file_upload.png)

### Building an HTTP Server

![](examples/08_server_example.png)

## Support

- Report issues: [GitHub Issues](https://github.com/enmerk4r/Swiftlet/issues)
- Source code: [GitHub Repository](https://github.com/enmerk4r/Swiftlet)

## License

Swiftlet is open source. See the repository for license details.
