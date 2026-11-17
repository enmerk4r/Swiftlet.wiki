# Server Components

Components for building HTTP servers and WebSocket communication within Grasshopper.

The archived Socket Listener has no native GH2 version. Build new definitions with WebSocket Client and WebSocket Send; see [opening older definitions](Grasshopper-2#older-swiftlet-components).

The input and output tables apply to both versions. Component images compare GH1 and GH2; worked Grasshopper example images on this page show GH1. See [Examples](Examples) for GH2 downloads, prerequisites and verification notes.

## Components

- [HTTP Listener](#http-listener)
- [Server Input](#server-input)
- [Server Response](#server-response)
- [Deconstruct Request](#deconstruct-request)
- [WebSocket Client](#websocket-client)
- [WebSocket Server](#websocket-server)
- [WebSocket Send](#websocket-send)
- [UDP Listener](#udp-listener)

## Additional Examples:
- [Complete HTTP Server Example](#complete-http-server-example)
- [Cross-Instance WebSocket Communication](#cross-instance-websocket-communication)

---

## Overview

Swiftlet provides server-side capabilities that let you:
- Build HTTP APIs that respond to external requests
- Create WebSocket clients and servers for real-time bidirectional communication
- Listen for UDP datagrams

---

## HTTP Listener

A simple HTTP listener that receives a request and immediately answers it with a pre-canned response body.

**Component Name:** `HTTP Listener`

**Abbreviation:** `L`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![HTTP Listener in Grasshopper 1](component-images/gh1/8_http_listener.png) | ![HTTP Listener in Grasshopper 2](component-images/gh2/8_http_listener.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Port | P | Integer | Port number to listen on (1-65535) |
| Route | R | Text | Optional route prefix |
| Response Body | B | Request Body | Pre-canned response body returned to the sender |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Method | M | Text | HTTP method |
| Headers | H | HTTP Header (List) | Request headers |
| Query Params | Q | Query Param (List) | URL query parameters |
| Content | C | Text | Request body content |

### Notes

- This is a simpler alternative to `Server Input` / `Server Response`
- The connection is answered immediately using the `Response Body` input
- Useful for webhooks and notifications where a fixed response is sufficient

### Example

![](examples/08_http_listener.png)

---

## Server Input

Listens for HTTP requests and outputs contexts that can be responded to.

**Component Name:** `Server Input`

**Abbreviation:** `SI`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Server Input in Grasshopper 1](component-images/gh1/8_server_input.png) | ![Server Input in Grasshopper 2](component-images/gh2/8_server_input.png) |

**In Grasshopper 2:** Add and remove route outputs with GH2's variable-parameter controls. A route uses the output's short name, such as /api/users. Keep / for the root output. Undoing a removal restores the route and its connections.

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Port | P | Integer | Port number, 1-65535 (default: 8080) |

### Outputs

Each configured route has its own output:
- Default output: `/` (root route)
- Add more outputs for additional routes (e.g., `/api/compute`, `/health`)

Each output provides a **Listener Request** that must be passed to Server Response.

| Output | Type | Description |
|--------|------|-------------|
| Route | Listener Request | Context for requests matching this route |

### Adding Routes

In GH1:

1. Zoom in on the component to access the ZUI
2. Click `+` to add a new output
3. Rename the output to your route path (e.g., `/api/users`)

### Route Matching

- Routes are matched from most specific to least specific
- `/api/users` matches before `/api` which matches before `/`
- If no specific match, falls back to the closest prefix match
- Unmatched routes return 404

### Example: Multi-Route Server

![](examples/08_server_input_sm.png)

---

## Server Response

Sends an HTTP response and closes the connection.

**Component Name:** `Server Response`

**Abbreviation:** `SR`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Server Response in Grasshopper 1](component-images/gh1/8_server_response.png) | ![Server Response in Grasshopper 2](component-images/gh2/8_server_response.png) |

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

See [Complete HTTP Server Example](#complete-http-server-example)

---

## Deconstruct Request

Extracts data from a Listener Request context.

**Component Name:** `Deconstruct Request`

**Abbreviation:** `DReq`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Deconstruct Request in Grasshopper 1](component-images/gh1/8_deconstruct_request.png) | ![Deconstruct Request in Grasshopper 2](component-images/gh2/8_deconstruct_request.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Request | R | Listener Request | Request context |

### Outputs

| Output | Abbr | Type | Description |
|---|---|---|---|
| Request | R | Listener Request | Pass-through request for Server Response |
| Method | M | Text | HTTP method (GET, POST, etc.) |
| Route | Rt | Text | Request path |
| Headers | H | Http Header (List) | Request headers |
| Query | Q | Query Param (List) | Query string parameters |
| Body | B | Request Body | Request body |

### Server Example

![](examples/08_server_example.png)

---

## WebSocket Client

Connects to a WebSocket server and enables bidirectional messaging.

**Component Name:** `WebSocket Client`

**Abbreviation:** `WS Client`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![WebSocket Client in Grasshopper 1](component-images/gh1/8_websocket_client.png) | ![WebSocket Client in Grasshopper 2](component-images/gh2/8_websocket_client.png) |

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
Here is an example of connecting to a remote WebSocket. After the initial connection, run the [WebSocket Send](#websocket-send) component once to subscribe to a specific feed.

![](examples/08_websocket_client_remote.png)

---

## WebSocket Server

Accepts WebSocket connections from clients.

**Component Name:** `WebSocket Server`

**Abbreviation:** `WS Server`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![WebSocket Server in Grasshopper 1](component-images/gh1/8_websocket_server.png) | ![WebSocket Server in Grasshopper 2](component-images/gh2/8_websocket_server.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Port | P | Integer | Port to listen on (1-65535) |
| Run | R | Boolean | True to start server |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Connection | C | WebSocket Connection | Connection that sent the most recent message |
| Message | M | Text | Most recent message received |
| Messages | Ms | Text (List) | All messages since last solve |
| Clients | N | Integer | Number of connected clients |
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

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![WebSocket Send in Grasshopper 1](component-images/gh1/8_websocket_send.png) | ![WebSocket Send in Grasshopper 2](component-images/gh2/8_websocket_send.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Connection | C | WebSocket Connection | Open connection from Client or Server |
| Message | M | Text | Message to send |
| Send | S | Boolean | True to send the message |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Success | S | Boolean | True if message was sent |
| Status | St | Text | Send status |

### Example
See [WebSocket Client](#websocket-client) and [Cross-Instance WebSocket Communication](#cross-instance-websocket-communication)


---

## UDP Listener

Listens for UDP datagrams on a specified port.

**Component Name:** `UDP Listener`

**Abbreviation:** `UDP-L`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![UDP Listener in Grasshopper 1](component-images/gh1/8_udp_listener.png) | ![UDP Listener in Grasshopper 2](component-images/gh2/8_udp_listener.png) |

**In Grasshopper 2:** The listener starts from its Port input; there is no Run input. Disable the component or close its file to stop listening.

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Port | P | Integer | Port to listen on (1-65535) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Data | D | Byte Array | Received data |
| Remote | R | Text | Sender endpoint (IP:Port) |

### Notes

- UDP is connectionless; each datagram is independent
- No guaranteed delivery or ordering
- Useful for real-time data where occasional loss is acceptable

## Example
![](examples/08_udp_lstener.png)

---

## Complete HTTP Server Example

Here's a complete example of an HTTP API that computes the area of a rectangle:

1. Setup Server:
![](examples/08_complete_server_1.png)

2. Parse Request:
![](examples/08_complete_server_2.png)

3. Compute:
![](examples/08_complete_server_3.png)


4. Build Response:
![](examples/08_complete_server_4.png)

5. Send Response:
![](examples/08_complete_server_5.png)

**Request:**

[POST] http://localhost:9000/api/area

**Body:**
```json
[
  [
    3.9,
    17.6,
    0.0
  ],
  [
    7.2,
    5.5,
    0.0
  ],
  [
    21.5,
    2.6,
    0.0
  ],
  [
    21.5,
    14.3,
    0.0
  ],
  [
    11.0,
    12.5,
    0.0
  ],
  [
    3.9,
    17.6,
    0.0
  ]
]
```

**Response:**
```
{
    "area": 151.525
}
```

---

## Cross-Instance WebSocket Communication

WebSocket components enable communication between different Grasshopper instances:

**Instance A (Server):**

![](examples/08_websocket_server_local_sm.png)

**Instance B (Client):**

![](examples/08_websocket_client_local.png)

This enables distributed processing, remote control, and multi-machine workflows.
