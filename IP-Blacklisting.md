# IP Blacklisting

Swiftlet includes built-in security features to prevent requests to potentially dangerous network addresses.

## Overview

All HTTP request components in Swiftlet validate URLs against an internal blacklist before sending requests. This helps prevent:

- **SSRF attacks** (Server-Side Request Forgery)
- **Internal network scanning**
- **Accessing localhost services unintentionally**
- **Cloud metadata endpoint access**

## Default Blacklisted Addresses

The following address ranges are blocked by default:

| Range | Description |
|-------|-------------|
| `127.0.0.0/8` | Localhost / loopback |
| `10.0.0.0/8` | Private network (Class A) |
| `172.16.0.0/12` | Private network (Class B) |
| `192.168.0.0/16` | Private network (Class C) |
| `169.254.0.0/16` | Link-local addresses |
| `0.0.0.0` | All interfaces |
| `::1` | IPv6 loopback |
| `fc00::/7` | IPv6 private addresses |
| `fe80::/10` | IPv6 link-local |

## Blocked Hostnames

Additionally, these hostnames are blocked:

- `localhost`
- `metadata.google.internal` (GCP metadata)
- `169.254.169.254` (Cloud metadata endpoint)

## Custom Blocklist Configuration

You can add additional blocked subnets using an environment variable. This is useful when running Swiftlet in a cloud compute environment where you want to prevent access to specific internal network ranges.

### Setting Up Custom Blocks

Create an environment variable named `BLOCKED_SUBNETS` with a semicolon-separated list of [CIDR blocks](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing#CIDR_blocks).

**Example:**
```
BLOCKED_SUBNETS=192.168.0.0/24;192.168.128.0/17;10.100.0.0/16
```

This would block:
- `192.168.0.0` to `192.168.0.255`
- `192.168.128.0` to `192.168.255.255`
- `10.100.0.0` to `10.100.255.255`

### Setting Environment Variables

**Windows (permanent):**
```
setx BLOCKED_SUBNETS "192.168.0.0/24;10.0.0.0/8"
```

**Windows (session only):**
```
set BLOCKED_SUBNETS=192.168.0.0/24;10.0.0.0/8
```

**macOS/Linux:**
```bash
export BLOCKED_SUBNETS="192.168.0.0/24;10.0.0.0/8"
```

Restart Rhino after setting the environment variable.

## Error Behavior

When a request is blocked, the component throws an error with a message indicating the URL was rejected due to security policies.

## Server Components

Note that **Server Input** and **WebSocket Server** components bind to localhost for incoming connections. This is intentional and secure - they only accept incoming connections, not make outgoing requests.

## Why This Matters

If you're building a service that accepts URLs from untrusted sources (e.g., a webhook processor), these protections prevent malicious users from:

1. Probing your internal network
2. Accessing services on your local machine
3. Retrieving cloud provider credentials via metadata endpoints
4. Accessing other services running on the same host

## Use Cases

### Cloud Deployment

When running Grasshopper in a cloud environment (e.g., Rhino.Compute), block access to internal services:

```
BLOCKED_SUBNETS=10.0.0.0/8;172.16.0.0/12
```

### Multi-Tenant Environments

When multiple users share a Rhino installation, prevent access to each other's local services:

```
BLOCKED_SUBNETS=127.0.0.0/8
```

### Enterprise Networks

Block specific internal network ranges while allowing public internet access:

```
BLOCKED_SUBNETS=10.10.0.0/16;192.168.100.0/24
```
