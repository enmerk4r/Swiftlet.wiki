# Listen Components

Components for building HTTP servers and WebSocket communication within Grasshopper.

## Components

- [HTTP Listener](#http-listener)
- [Server Input](#server-input)
- [Server Response](#server-response)
- [Deconstruct Request](#deconstruct-request)
- [WebSocket Client](#websocket-client)
- [WebSocket Server](#websocket-server)
- [WebSocket Send](#websocket-send)
- [UDP Listener](#udp-listener)

---

## Overview

Swiftlet provides server-side capabilities that let you:
- Build HTTP APIs that respond to external requests
- Create WebSocket clients and servers for real-time bidirectional communication
- Listen for UDP datagrams

---

## HTTP Listener

A simple HTTP listener that outputs request information without holding the connection open.

**Component Name:** `HTTP Listener`

**Abbreviation:** `HL`

![HTTP Listener](component-images/8_http_listener.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Port | P | Integer | Port number to listen on |
| Run | R | Boolean | Set to true to start listening |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| URL | U | Text | Request URL |
| Method | M | Text | HTTP method |
| Body | B | Text | Request body |
| Headers | H | HTTP Header (List) | Request headers |
| Query Params | P | Query Param (List) | URL query parameters |

### Notes

- This is a simpler alternative to Server Input/Response for one-way communication
- The connection is automatically closed after receiving the request
- Useful for webhooks and notifications where you don't need to send a custom response

---

## Server Input

Listens for HTTP requests and outputs contexts that can be responded to.

**Component Name:** `Server Input`

**Abbreviation:** `SI`

![Server Input](component-images/8_server_input.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Port | P | Integer | Port number (default: 8080) |

### Outputs

Outputs are created dynamically via the ZUI (Zoomable UI):
- Default output: `/` (root route)
- Add more outputs for additional routes (e.g., `/api/compute`, `/health`)

Each output provides a **Listener Request** that must be passed to Server Response.

| Output | Type | Description |
|--------|------|-------------|
| Route | Listener Request | Context for requests matching this route |

### Adding Routes

1. Zoom in on the component to access the ZUI
2. Click `+` to add a new output
3. Rename the output to your route path (e.g., `/api/users`)

### Route Matching

- Routes are matched from most specific to least specific
- `/api/users` matches before `/api` which matches before `/`
- If no specific match, falls back to the closest prefix match
- Unmatched routes return 404

### Example: Multi-Route Server

```
[Server Input: Port 8080]
    │
    ├── / ──────────────→ Homepage logic ──→ [Server Response]
    ├── /api/compute ───→ Compute logic ───→ [Server Response]
    └── /health ────────→ Health check ────→ [Server Response]
```

---

## Server Response

Sends an HTTP response and closes the connection.

**Component Name:** `Server Response`

**Abbreviation:** `SR`

![Server Response](component-images/8_server_response.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Request | R | Listener Request | The request context from Server Input |
| Body | B | Request Body | Response body content (optional) |
| Status | S | Integer | HTTP status code (default: 200) |
| Headers | H | HTTP Header (List) | Response headers (optional) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Success | OK | Boolean | True if response was sent successfully |

### Example: JSON API Endpoint

```
[Server Input] ── /api/data ── Request ──────────────────────────┐
                                                                 │
[Create JSON Object] ── [Create Text Body] ── Body ──────────────┤
[Number: 200] ───────────────────────────── Status ──────────────┼── [Server Response]
[Create HTTP Header: "Content-Type", "application/json"] ─ Headers ┘
```

---

## Deconstruct Request

Extracts data from a Listener Request context.

**Component Name:** `Deconstruct Request`

**Abbreviation:** `DReq`

![Deconstruct Request](component-images/8_deconstruct_request.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Request | R | Listener Request | Request context |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Request | R | Listener Request | Pass-through for response |
| Method | M | Text | HTTP method (GET, POST, etc.) |
| Route | Rt | Text | Request path |
| Headers | H | HTTP Header (List) | Request headers |
| Query Params | Q | Query Param (List) | URL query parameters |
| Body | B | Request Body | Request body |

### Complete Server Example

```
[Server Input: 8080] ── /api/echo ── [Deconstruct Request]
                                            │
                                            ├── Request ──────────────┐
                                            ├── Body ─ [Deconstruct Body] ─ Text ─ [Process] ─ [Create Text Body]
                                            │                                                          │
                                            └──────────────────────────────────────────────────────────┼── [Server Response]
```

---

## WebSocket Client

Connects to a WebSocket server and enables bidirectional messaging.

**Component Name:** `WebSocket Client`

**Abbreviation:** `WS Client`

![WebSocket Client](component-images/8_websocket_client.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| URL | U | Text | WebSocket server URL (ws:// or wss://) |
| Params | P | Query Param (List) | Query parameters (optional) |
| Run | R | Boolean | True to connect, false to disconnect |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Connection | C | WebSocket Connection | Connection for sending messages |
| Message | M | Text | Most recent message received |
| Messages | Ms | Text (List) | All messages since last solve |
| Status | S | Text | Connection status |

### Example: Connecting to a WebSocket

```
[Panel: "wss://echo.websocket.org"] ── URL ──┐
[Boolean Toggle: True] ───────────────── Run ┼── [WebSocket Client]
                                             │
                                             ├── Connection ─→ [WebSocket Send]
                                             ├── Message ───→ [Panel: latest message]
                                             └── Status ────→ [Panel: "Connected"]
```

---

## WebSocket Server

Accepts WebSocket connections from clients.

**Component Name:** `WebSocket Server`

**Abbreviation:** `WS Server`

![WebSocket Server](component-images/8_websocket_server.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Port | P | Integer | Port to listen on |
| Run | R | Boolean | True to start server |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Connection | C | WebSocket Connection | Connection that sent the most recent message |
| Message | M | Text | Most recent message received |
| Messages | Ms | Text (List) | All messages since last solve |
| Clients | Cl | Integer | Number of connected clients |
| Status | S | Text | Server status |

### Notes

- Each received message includes the Connection from the client that sent it
- Use WebSocket Send with that Connection to reply to specific clients
- Supports multiple simultaneous clients

---

## WebSocket Send

Sends a message through an open WebSocket connection.

**Component Name:** `WebSocket Send`

**Abbreviation:** `WS Send`

![WebSocket Send](component-images/8_websocket_send.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Connection | C | WebSocket Connection | Open connection from Client or Server |
| Message | M | Text | Message to send |
| Send | S | Boolean | True to send the message |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Success | OK | Boolean | True if message was sent |
| Status | S | Text | Send status |

### Example: Echo Server

```
[WebSocket Server: Port 3000]
        │
        ├── Connection ──────────────────┐
        │                                │
        └── Message ─ [Some Processing] ─┼── [WebSocket Send]
                                         │
                   [Button] ──── Send ───┘
```

### Example: Client Sending Messages

```
[WebSocket Client: "ws://localhost:3000"]
        │
        └── Connection ──────────────────┐
                                         │
[Panel: "Hello Server"] ─── Message ─────┼── [WebSocket Send]
                                         │
              [Button] ────── Send ──────┘
```

---

## UDP Listener

Listens for UDP datagrams on a specified port.

**Component Name:** `UDP Listener`

**Abbreviation:** `UDP-L`

![UDP Listener](component-images/8_udp_listener.png)

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Port | P | Integer | Port to listen on |
| Run | R | Boolean | True to start listening |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Data | D | Byte Array | Received data |
| Sender | S | Text | Sender's address |
| Status | St | Text | Listener status |

### Notes

- UDP is connectionless; each datagram is independent
- No guaranteed delivery or ordering
- Useful for real-time data where occasional loss is acceptable

---

## Complete Server Example

Here's a complete example of an HTTP API that computes the area of a rectangle:

```
1. Setup Server:
   [Server Input: Port 8080] ── /api/area ── [Deconstruct Request]

2. Parse Request:
   [Deconstruct Request]
       │
       └── Body ── [Deconstruct Body] ── Text ── [Parse JSON String]
                                                        │
                                                [Read JSON Object]
                                                        │
                                          [Get JSON Object Key: "width"]
                                          [Get JSON Object Key: "height"]
                                                        │
                                                [Read JSON Value] ── AsNumber

3. Compute:
   Width × Height ── Area

4. Build Response:
   [Panel: "result"] ─ Key ───┐
   Area ─ [Create JSON Value] ┼─ [Create JSON Object] ── [Create Text Body]
                                                                │
                                                           Response Body

5. Send Response:
   [Deconstruct Request] ── Request ──┐
   Response Body ───────── Body ──────┤
   [Number: 200] ────────── Status ───┼── [Server Response]

Request:
POST http://localhost:8080/api/area
Body: {"width": 10, "height": 5}

Response:
{"result": 50}
```

---

## Cross-Instance Communication

WebSocket components enable communication between different Grasshopper instances:

**Instance A (Server):**
```
[WebSocket Server: Port 3000]
    │
    ├── Connection ── Store for replies
    └── Message ─── Process request ─── Reply via [WebSocket Send]
```

**Instance B (Client):**
```
[WebSocket Client: "ws://localhost:3000"]
    │
    ├── Connection ── For sending requests
    └── Message ─── Receive responses
```

This enables distributed processing, remote control, and multi-machine workflows.
