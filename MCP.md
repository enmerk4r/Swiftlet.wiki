# MCP Components

Components for implementing Model Context Protocol (MCP) servers, allowing MCP-compatible AI agents to call Grasshopper-defined tools.

![](examples/09_claude_screenshot.png)

The input and output tables apply to both versions. Component images compare GH1 and GH2; worked Grasshopper example images on this page show GH1. See [Examples](Examples) for GH2 downloads, prerequisites and verification notes.

## Components

- [Define Tool Parameter](#define-tool-parameter)
- [Define Tool](#define-tool)
- [MCP Server](#mcp-server)
- [Deconstruct Tool Call](#deconstruct-tool-call)
- [Create MCP Text Content](#create-mcp-text-content)
- [Create MCP Image Content](#create-mcp-image-content)
- [Create MCP Resource Link](#create-mcp-resource-link)
- [Create MCP Embedded Text Resource](#create-mcp-embedded-text-resource)
- [Create MCP Embedded Binary Resource](#create-mcp-embedded-binary-resource)
- [MCP Tool Response](#mcp-tool-response)

## Additional Examples:
- [2D Metaball Calculator](#complete-example-2d-metaball-calculator)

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
4. The AI can discover and call your tools, receiving structured content and/or content blocks

---

## Define Tool Parameter

Creates a parameter definition for an MCP tool.

**Component Name:** `Define Tool Parameter`

**Abbreviation:** `Param`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Define Tool Parameter in Grasshopper 1](component-images/gh1/9_define_tool_parameter.png) | ![Define Tool Parameter in Grasshopper 2](component-images/gh2/9_define_tool_parameter.png) |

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

![](examples/09_mcp_param_definition.png)

---

## Define Tool

Creates a tool definition from a name, description, and parameters.

**Component Name:** `Define Tool`

**Abbreviation:** `Tool`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Define Tool in Grasshopper 1](component-images/gh1/9_define_tool.png) | ![Define Tool in Grasshopper 2](component-images/gh2/9_define_tool.png) |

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

![](examples/09_mcp_tool_definition.png)

---

## MCP Server

The main component that runs the MCP server and routes tool calls to outputs.

**Component Name:** `MCP Server`

**Abbreviation:** `MCP`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![MCP Server in Grasshopper 1](component-images/gh1/9_mcp_server.png) | ![MCP Server in Grasshopper 2](component-images/gh2/9_mcp_server.png) |

**In Grasshopper 2:** Copy client configurations with the buttons in the input panel. GH1 has the same exports in its MCP Config submenu.

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Port | P | Integer | Port to listen on, 1-65535 (default: 3001) |
| Tools | T | MCP Tool Definition (List) | Tools to expose |
| Server Name | N | Text | Server name (default: "Swiftlet") |

### Outputs

Outputs are created dynamically based on tool definitions:

| Output | Type | Description |
|--------|------|-------------|
| {tool_name} | MCP Tool Call Request | Call context for each tool |

When the AI calls a tool, the corresponding output emits an `MCP Tool Call Request` containing the call arguments.

In 0.4.0, undoing a tool removal restores its output and downstream wires, provided the connected components still exist. Redo removes the output again. This applies to both GH1 and GH2.

### MCP Host Config

In GH1, right-click the component and open the `MCP Config` submenu to copy a ready-to-use config for one of the supported hosts:

- Claude Desktop
- LM Studio
- VS Code
- Claude Code
- Codex

Swiftlet generates a different config format depending on the selected host.

**Claude Desktop example (stdio via bridge):**

```json
{
  "mcpServers": {
    "Swiftlet": {
      "type": "stdio",
      "command": "path\\to\\bridge\\win-x64\\SwiftletBridge.exe",
      "args": [
        "http://localhost:5555/mcp/"
      ]
    }
  }
}
```

**LM Studio example (direct HTTP):**

```json
{
  "mcpServers": {
    "Swiftlet": {
      "url": "http://localhost:5555/mcp/"
    }
  }
}
```

**VS Code example (direct HTTP):**

```json
{
  "servers": {
    "Swiftlet": {
      "type": "http",
      "url": "http://localhost:5555/mcp/"
    }
  }
}
```

**Claude Code example (direct HTTP):**

```json
{
  "mcpServers": {
    "Swiftlet": {
      "type": "http",
      "url": "http://localhost:5555/mcp/"
    }
  }
}
```

**Codex example (TOML):**

```toml
[mcp_servers."Swiftlet"]
url = "http://localhost:5555/mcp/"
```

### Example

![](examples/09_mcp_server.png)

### Server URL

The MCP server listens at: `http://localhost:{port}/mcp/`

---

## Deconstruct Tool Call

Extracts information from an MCP tool call request.

**Component Name:** `Deconstruct Tool Call`

**Abbreviation:** `DeCall`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Deconstruct Tool Call in Grasshopper 1](component-images/gh1/9_deconstruct_tool_call.png) | ![Deconstruct Tool Call in Grasshopper 2](component-images/gh2/9_deconstruct_tool_call.png) |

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

![](examples/09_mcp_deconstruct_tool_call.png)

---

## Create MCP Text Content

Creates a text content block for `MCP Tool Response`.

**Component Name:** `Create MCP Text Content`

**Abbreviation:** `MCP TXT`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Create MCP Text Content in Grasshopper 1](component-images/gh1/9_create_mcp_text_content.png) | ![Create MCP Text Content in Grasshopper 2](component-images/gh2/9_create_mcp_text_content.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Text | T | Text | Text to show to the MCP client |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Content Block | C | MCP Content Block | Text content block |

---

## Create MCP Image Content

Creates an image content block for `MCP Tool Response` by encoding a Swiftlet bitmap.

**Component Name:** `Create MCP Image Content`

**Abbreviation:** `MCP IMG`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Create MCP Image Content in Grasshopper 1](component-images/gh1/9_create_mcp_image_content.png) | ![Create MCP Image Content in Grasshopper 2](component-images/gh2/9_create_mcp_image_content.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Bitmap | B | Bitmap | Bitmap to embed in the tool result |
| Format | F | Text | Image format: `png`, `jpeg`, `bmp`, `gif`, or `tiff` |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Content Block | C | MCP Content Block | Image content block |

---

## Create MCP Resource Link

Creates a resource-link content block for `MCP Tool Response`. Use this when the client should fetch or open a resource by URI instead of receiving it inline.

**Component Name:** `Create MCP Resource Link`

**Abbreviation:** `MCP LINK`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Create MCP Resource Link in Grasshopper 1](component-images/gh1/9_create_mcp_resource_link.png) | ![Create MCP Resource Link in Grasshopper 2](component-images/gh2/9_create_mcp_resource_link.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| URI | U | Text | URI of the linked resource |
| Name | N | Text | Short name for the resource |
| Title | T | Text | Optional display title |
| Description | D | Text | Optional description |
| Mime Type | M | Text | Optional MIME type |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Content Block | C | MCP Content Block | Resource-link content block |

---

## Create MCP Embedded Text Resource

Creates an embedded text-resource content block for `MCP Tool Response`. Use this for file-like text artifacts such as scripts, reports, or generated config text.

**Component Name:** `Create MCP Embedded Text Resource`

**Abbreviation:** `MCP ETXT`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Create MCP Embedded Text Resource in Grasshopper 1](component-images/gh1/9_create_mcp_embedded_text_resource.png) | ![Create MCP Embedded Text Resource in Grasshopper 2](component-images/gh2/9_create_mcp_embedded_text_resource.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| URI | U | Text | URI that identifies the embedded resource |
| Text | T | Text | Text payload |
| Mime Type | M | Text | MIME type (default: `text/plain`) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Content Block | C | MCP Content Block | Embedded text-resource content block |

---

## Create MCP Embedded Binary Resource

Creates an embedded binary-resource content block for `MCP Tool Response`. Use this for file-like binary payloads that should be returned directly in the tool result.

**Component Name:** `Create MCP Embedded Binary Resource`

**Abbreviation:** `MCP EBIN`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Create MCP Embedded Binary Resource in Grasshopper 1](component-images/gh1/9_create_mcp_embedded_binary_resource.png) | ![Create MCP Embedded Binary Resource in Grasshopper 2](component-images/gh2/9_create_mcp_embedded_binary_resource.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| URI | U | Text | URI that identifies the embedded resource |
| Bytes | B | Byte Array | Binary payload |
| Mime Type | M | Text | MIME type (default: `application/octet-stream`) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Content Block | C | MCP Content Block | Embedded binary-resource content block |

---

## MCP Tool Response

Sends the result of an MCP tool call back to the AI client.

**Component Name:** `MCP Tool Response`

**Abbreviation:** `Respond`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![MCP Tool Response in Grasshopper 1](component-images/gh1/9_mcp_tool_response.png) | ![MCP Tool Response in Grasshopper 2](component-images/gh2/9_mcp_tool_response.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Request | R | MCP Tool Call Request | The original request (from Deconstruct Tool Call) |
| Content Blocks | C | MCP Content Block (List) | Text, images, resource links, or embedded resources to return |
| Structured Content | S | JObject | Optional machine-readable JSON result |
| Is Error | E | Boolean | True if this tool result should be marked as an error |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Success | OK | Boolean | True if the response was sent |

### Notes

- Provide at least one content block or structured content
- A request can only be answered once
- Use the `Create MCP ...` components on this page to build content blocks

### Returning Different Payload Types

`MCP Tool Response` can return one or more content blocks, optional structured JSON, or both together. Choose the payload type based on what the MCP client should display, parse, or fetch.

- Use `Create MCP Text Content` for plain-language results, summaries, warnings, and status messages. Text can be any arbitrary text payload, including plain text, CSV, HTML, Markdown, or JSON represented as text.
- If you want to send a JSON object through `Create MCP Text Content`, stringify it first with `Stringify JSON Token`. `Create MCP Text Content` expects text, not a JSON object directly.
- Use `Create MCP Image Content` when the useful result is visual, such as a viewport capture, diagram, preview render, or analysis image.
- `Create MCP Image Content` can return any arbitrary bitmap. It also works well with `Screen Capture Active Viewport` and `Screen Capture Viewport` when you want the model to see your Rhino document.
- Use `Create MCP Resource Link` when the result already exists at a URI and the client should open or fetch it instead of receiving the bytes inline.
- Use `Create MCP Embedded Text Resource` for file-like text outputs such as scripts, reports, config files, CSV, or generated code.
- Use `Create MCP Embedded Binary Resource` for file-like binary outputs that should be returned directly with the tool result.
- Use `Structured Content` when the response should also be machine-readable JSON. This is useful for values the client may want to inspect programmatically.

You can combine several content blocks in one response. For example, a tool can return a short text explanation together with an image preview, or a human-readable summary together with structured JSON.

If a tool call fails, return a text content block explaining the problem and set `Is Error` to `True`.

### Example: Return Text Content

This pattern is useful when your tool computes values that should be displayed as text. In this example, the definition builds a JSON object, converts it to a string with `Stringify JSON Token`, and then returns that text through `Create MCP Text Content`.

![](examples/09_mcp_return_text_content.png)

### Example: Return Image Content

This pattern is useful when the result is primarily visual. In this example, the definition captures the active Rhino viewport and returns it through `Create MCP Image Content`. You can use either `Screen Capture Active Viewport` or `Screen Capture Viewport`, and you can also return any other bitmap produced elsewhere in the definition.

![](examples/09_mcp_return_image_content.png)

---

## Complete Example: 2D Metaball Calculator

### 1. Define the Tool

![](examples/09_mcp_complete_example_1.png)

### 2. Setup Server

![](examples/09_mcp_complete_example_2.png)

### 3. Extract Arguments

![](examples/09_mcp_complete_example_3.png)

### 4. Compute Result

![](examples/09_mcp_complete_example_4.png)

### 5. Send Response

![](examples/09_mcp_complete_example_5.png)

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

**Usage:**
```bash
SwiftletBridge.exe http://localhost:3001/mcp/
```

The bridge reads JSON-RPC messages from stdin and forwards them to the HTTP server, then writes responses to stdout.

Packaged builds place the bridge under OS-specific folders such as:

- `bridge/win-x64/SwiftletBridge.exe`
- `bridge/linux-x64/SwiftletBridge`
- `bridge/osx-arm64/SwiftletBridge`
- `bridge/osx-x64/SwiftletBridge`

### Example: Stdio-Based MCP Host Configuration

Most stdio-based MCP hosts use a JSON configuration file. Here is a Claude Desktop style example:

```json
{
  "mcpServers": {
    "Swiftlet": {
      "type": "stdio",
      "command": "C:\\path\\to\\bridge\\win-x64\\SwiftletBridge.exe",
      "args": ["http://localhost:3001/mcp/"]
    }
  }
}
```

**Example config file locations:**
- Claude Desktop: `%APPDATA%\Claude\claude_desktop_config.json`

Consult your MCP host's documentation for the specific configuration file location and format.

### Testing the Connection

1. Start your MCP Server in Grasshopper
2. Restart your MCP host application
3. Ask the AI to list available tools
4. Test a tool call: "Use the compute_circle_area tool with radius 5"

> Some screenshots in the example section were captured before `MCP Tool Response` was split into content-block builders plus the response component. In the current version, finish the graph with one or more `Create MCP ...` components feeding `MCP Tool Response`.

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


