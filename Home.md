# Swiftlet

![Swiftlet Logo](https://github.com/enmerk4r/Swiftlet/blob/main/Assets/Logo/Logo_Readme.png)

**Swiftlet** is a Grasshopper plugin that lets you interact with web APIs directly from Grasshopper. It is essentially cURL for Grasshopper: a general-purpose HTTP client that also provides server-side capabilities for receiving HTTP requests, WebSocket communication, and implementing MCP (Model Context Protocol) servers.

Swiftlet 0.4.0 works in **Grasshopper 1** (Rhino 8 and Rhino 9) and in **Grasshopper 2** (Rhino 9). On Rhino 9, one install gives you both. New to Grasshopper 2? The [Grasshopper 2](Grasshopper-2) page covers installing, opening your Grasshopper 1 files, and what is different between the two.

The component reference is shared between GH1 and GH2. Windows is verified; Swiftlet inside Rhino for Mac is still awaiting verification.

### Example of calling ChatGPT API:

![](examples/00_chatgpt.png)

Shown in GH1. See [Examples](Examples) for GH2 files and API requirements.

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
3. Search for **Swiftlet** and install it
4. Restart Rhino
5. Open `Grasshopper` for GH1, or `GH2` in Rhino 9 for GH2

GH2 needs Swiftlet **0.4.0 or later** and the Rhino 9 package. If that version is not yet listed, see [Yak Deployment](Yak-Deployment) for installing a supplied package. Earlier releases provide GH1 only.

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
2. Use **Create Text Body**. Choose JSON in its GH1 right-click menu or GH2 input panel. Typed JSON objects select JSON automatically without changing the saved choice.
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

Browse the [Examples index](Examples) for GH1 and GH2 downloads, required services and verification notes. The images below show GH1.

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
