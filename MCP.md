# MCP Components

Components for implementing Model Context Protocol (MCP) servers, allowing MCP-compatible AI agents to call Grasshopper-defined tools.

## Components

- [Define Tool Parameter](#define-tool-parameter)
- [Define Tool](#define-tool)
- [MCP Server](#mcp-server)
- [Deconstruct Tool Call](#deconstruct-tool-call)
- [MCP Tool Response](#mcp-tool-response)

---

## Overview

The Model Context Protocol (MCP) is an open standard for connecting AI models to external tools and data sources. Swiftlet implements an MCP server that exposes Grasshopper definitions as callable tools for AI clients.

**Use Cases:**
- Let AI agents analyze geometry and perform calculations in Rhino
- Expose parametric models for AI-driven optimization
- Create AI-accessible computational design tools
- Build conversational interfaces to Grasshopper workflows

**How It Works:**
1. Define tools with parameters using Swiftlet components
2. Run the MCP Server component
3. Connect an MCP host (AI agent) to the server
4. The AI can discover and call your tools, receiving results

---

## Define Tool Parameter

Creates a parameter definition for an MCP tool.

**Component Name:** `Define Tool Parameter`

**Abbreviation:** `Param`

![Define Tool Parameter](component-images/9_define_tool_parameter.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Name | N | Text | Parameter name (e.g., "width", "radius") |
| Type | T | Text | JSON Schema type (see below) |
| Description | D | Text | Human-readable description |
| Required | R | Boolean | Whether parameter is required (default: true) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Parameter | P | MCP Tool Parameter | The parameter definition |

### Supported Types

| Type | Description | Example Values |
|------|-------------|----------------|
| `string` | Text value | "hello", "design_v2" |
| `number` | Floating-point number | 3.14, -10.5 |
| `integer` | Whole number | 42, -7 |
| `boolean` | True/false | true, false |
| `object` | Nested JSON object | {"x": 1, "y": 2} |
| `array` | List of values | [1, 2, 3] |

### Example

```
[Panel: "radius"] ────────── Name ──────┐
[Panel: "number"] ────────── Type ──────┤
[Panel: "Circle radius"] ── Description ┼── [Define Tool Parameter]
[Boolean: True] ─────────── Required ───┘
```

---

## Define Tool

Creates a tool definition from a name, description, and parameters.

**Component Name:** `Define Tool`

**Abbreviation:** `Tool`

![Define Tool](component-images/9_define_tool.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Name | N | Text | Tool name (e.g., "compute_area") |
| Description | D | Text | What the tool does (shown to AI) |
| Parameters | P | MCP Tool Parameter (List) | Tool parameters (optional) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Tool | T | MCP Tool Definition | The complete tool definition |

### Tool Naming Guidelines

- Use lowercase with underscores: `calculate_volume`, `create_grid`
- Be descriptive: `compute_structural_load` not `calc`
- Start with a verb: `generate_`, `compute_`, `analyze_`, `create_`

### Example: Define a Circle Area Tool

```
[Panel: "compute_circle_area"] ────────────────────────────────── Name
[Panel: "Computes the area of a circle given its radius"] ─────── Description

[Define Tool Parameter: "radius", "number", "Circle radius"] ───→ Parameters

[Define Tool] ── Tool ──→ [MCP Server]
```

---

## MCP Server

The main component that runs the MCP server and routes tool calls to outputs.

**Component Name:** `MCP Server`

**Abbreviation:** `MCP`

![MCP Server](component-images/9_mcp_server.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Port | P | Integer | Port to listen on (default: 3001) |
| Tools | T | MCP Tool Definition (List) | Tools to expose |
| Server Name | N | Text | Server name (default: "Swiftlet") |

### Outputs

Outputs are created dynamically based on tool definitions:

| Output | Type | Description |
|--------|------|-------------|
| {tool_name} | MCP Tool Call Request | Call context for each tool |

When the AI calls a tool, the corresponding output emits an `MCP Tool Call Request` containing the call arguments.

### Example

```
[Define Tool: "compute_area"] ──┐
[Define Tool: "create_grid"] ───┼── Tools ── [MCP Server: Port 3001]
                                               │
                                               ├── compute_area ─→ Handle area calls
                                               └── create_grid ──→ Handle grid calls
```

### Server URL

The MCP server listens at: `http://localhost:{port}/mcp/`

---

## Deconstruct Tool Call

Extracts information from an MCP tool call request.

**Component Name:** `Deconstruct Tool Call`

**Abbreviation:** `DTC`

![Deconstruct Tool Call](component-images/9_deconstruct_tool_call.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Request | R | MCP Tool Call Request | The tool call request |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Request | R | MCP Tool Call Request | Pass-through for response |
| Tool | T | Text | Tool name that was called |
| Arguments | A | JObject | Call arguments as JSON object |

### Accessing Arguments

Use JSON components to extract argument values:

```
[Deconstruct Tool Call] ── Arguments ── [Get JSON Object Key: "radius"]
                                                   │
                                           [Read JSON Value] ── AsNumber ── radius value
```

---

## MCP Tool Response

Sends a response back to the AI client.

**Component Name:** `MCP Tool Response`

**Abbreviation:** `MCPResp`

![MCP Tool Response](component-images/9_mcp_tool_response.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Request | R | MCP Tool Call Request | The original request (from Deconstruct) |
| Content | C | JToken | Response content (any JSON type) |
| IsError | E | Boolean | True if this is an error response (default: false) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Success | OK | Boolean | True if response was sent |

### Response Types

**Success Response:**
```
[Create JSON Object with result] ── Content ──┐
[Boolean: False] ───────────────── IsError ───┼── [MCP Tool Response]
```

**Error Response:**
```
[Panel: "Invalid radius value"] ─ [Create JSON Value] ── Content ──┐
[Boolean: True] ──────────────────────────────────────── IsError ──┼── [MCP Tool Response]
```

---

## Complete Example: Circle Area Calculator

### 1. Define the Tool

```
Parameters:
[Panel: "radius"] ─ Name ──────┐
[Panel: "number"] ─ Type ──────┼── [Define Tool Parameter]
[Panel: "Circle radius in drawing units"] ─ Description

Tool:
[Panel: "compute_circle_area"] ─────────────────────────── Name
[Panel: "Computes the area of a circle given its radius"] ─ Description
[Define Tool Parameter] ──────────────────────────────────→ Parameters

[Define Tool] ── Tool
```

### 2. Setup Server

```
[Define Tool] ── Tools ── [MCP Server: Port 3001]
                               │
                               └── compute_circle_area ── [Deconstruct Tool Call]
```

### 3. Extract Arguments

```
[Deconstruct Tool Call]
    │
    ├── Request ───────────────────────────────────→ (to response)
    │
    └── Arguments ── [Get JSON Object Key: "radius"]
                            │
                     [Read JSON Value] ── AsNumber ── radius
```

### 4. Compute Result

```
radius ── [Multiplication: π × radius²] ── area
```

### 5. Send Response

```
[Panel: "area"] ───────────────── Key ───┐
area ── [Create JSON Value] ─────── Value ┼── [Create JSON Object]
                                                       │
                                                    Content ──┐
[Deconstruct Tool Call] ── Request ───────────────────────────┼── [MCP Tool Response]
```

---

## Connecting MCP Hosts

Swiftlet's MCP server uses HTTP transport, making it compatible with any MCP host that supports HTTP connections. For MCP hosts that use stdio transport (like many desktop AI applications), Swiftlet includes a bridge executable.

### Direct HTTP Connection

MCP hosts that support HTTP can connect directly to:
```
http://localhost:3001/mcp/
```

### Using the SwiftletBridge (stdio-to-HTTP)

For MCP hosts that use stdio transport, use the SwiftletBridge executable to bridge between stdio and HTTP.

**Bridge executables included:**
- `SwiftletBridge.exe` - Windows
- `SwiftletBridge-macos-arm64` - macOS Apple Silicon
- `SwiftletBridge-macos-x64` - macOS Intel

**Usage:**
```bash
SwiftletBridge.exe http://localhost:3001/mcp/
```

The bridge reads JSON-RPC messages from stdin and forwards them to the HTTP server, then writes responses to stdout.

### Example: Stdio-Based MCP Host Configuration

Most stdio-based MCP hosts use a JSON configuration file. Here's a typical configuration pattern:

**Windows:**
```json
{
  "mcpServers": {
    "Swiftlet": {
      "command": "C:\\path\\to\\Swiftlet\\mcp\\SwiftletBridge.exe",
      "args": ["http://localhost:3001/mcp/"]
    }
  }
}
```

**macOS (Apple Silicon):**
```json
{
  "mcpServers": {
    "Swiftlet": {
      "command": "/path/to/Swiftlet/mcp/SwiftletBridge-macos-arm64",
      "args": ["http://localhost:3001/mcp/"]
    }
  }
}
```

**macOS (Intel):**
```json
{
  "mcpServers": {
    "Swiftlet": {
      "command": "/path/to/Swiftlet/mcp/SwiftletBridge-macos-x64",
      "args": ["http://localhost:3001/mcp/"]
    }
  }
}
```

Consult your MCP host's documentation for the specific configuration file location and format.

### Testing the Connection

1. Start your MCP Server in Grasshopper
2. Restart your MCP host application
3. Ask the AI to list available tools
4. Test a tool call: "Use the compute_circle_area tool with radius 5"

---

## Protocol Details

**Endpoint:** `http://localhost:{port}/mcp/`

**Protocol:** JSON-RPC 2.0 over HTTP

**Version:** 2024-11-05

**Supported Methods:**
- `initialize` - Client handshake
- `initialized` - Completion notification
- `tools/list` - Enumerate available tools
- `tools/call` - Execute a tool

**Session Management:**
- Sessions are identified via `Mcp-Session-Id` header
- Sessions persist for the duration of the MCP Server component's lifetime

---

## Best Practices

### Tool Design

1. **Clear Names:** Use descriptive, action-oriented names
2. **Good Descriptions:** Explain what the tool does and when to use it
3. **Typed Parameters:** Use appropriate JSON Schema types
4. **Required Fields:** Mark essential parameters as required
5. **Error Handling:** Return meaningful error messages

### Response Format

1. **Structured Data:** Return JSON objects with clear field names
2. **Units:** Include units in descriptions (e.g., "Area in square meters")
3. **Status Information:** Include success/failure indicators when appropriate

### Performance

1. **Async Processing:** Long computations block the response; consider chunking
2. **Timeout Awareness:** AI clients may timeout on very long operations
3. **Resource Limits:** Be mindful of memory when processing large datasets

### Security

1. **Port Selection:** Use non-standard ports to avoid conflicts
2. **Local Only:** The server binds to localhost by default
3. **Input Validation:** Validate arguments before processing
