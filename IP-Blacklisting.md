# IP Blacklisting

Swiftlet can reject HTTP requests to IP ranges you choose through the `BLOCKED_SUBNETS` environment variable. This page describes Swiftlet 0.4.0; the behavior is the same in Grasshopper 1 and Grasshopper 2.

**Local and private addresses are allowed by default.** This supports local development, including requests to localhost, 10.x, 172.16.x through 172.31.x, 192.168.x and link-local addresses. Blocking is an option you turn on with `BLOCKED_SUBNETS`. If the variable is unset or empty, the IP blacklist is empty; cloud metadata addresses are not automatically blocked either.

## Configure the ranges to block

Set `BLOCKED_SUBNETS` to a semicolon-separated list of IPv4 or IPv6 CIDR ranges. For example:

```text
BLOCKED_SUBNETS=192.168.0.0/24;10.100.0.0/16
```

This blocks those two ranges only. It does not block every private or local address.

Some ranges you may choose to include are listed below. These are examples, not a built-in policy:

| Range | Addresses covered |
|---|---|
| `127.0.0.0/8` | IPv4 loopback, including 127.0.0.1 |
| `10.0.0.0/8` | Private IPv4 10.x addresses |
| `172.16.0.0/12` | Private IPv4 172.16.x through 172.31.x addresses |
| `192.168.0.0/16` | Private IPv4 192.168.x addresses |
| `169.254.0.0/16` | IPv4 link-local addresses |
| `::1/128` | IPv6 loopback |
| `fc00::/7` | IPv6 unique local addresses |
| `fe80::/10` | IPv6 link-local addresses |

On Windows, you can set a value for future processes from Command Prompt:

```cmd
setx BLOCKED_SUBNETS "192.168.0.0/24;10.100.0.0/16"
```

Restart Rhino after changing the variable. For a service, set the variable in the environment that starts that service and restart it. Existing request components keep the configuration they read when created.

Use valid CIDR notation. In 0.4.0, a malformed setting blocks all addresses, both IPv4 and IPv6; check the variable if otherwise valid requests are unexpectedly rejected.

From 0.4.0, compressed IPv6 forms such as `::1/128`, `fe80::/10` and `::/0` are accepted. `::/0` blocks all IPv6 addresses.

## What the filter checks

The filter applies to the URL input of **GET Request, POST Request, PUT Request, PATCH Request, DELETE Request and HTTP Request**.

- An IP-address URL is checked against the configured ranges.
- A hostname is resolved, and the request is rejected if any resolved address matches a configured range.
- There is no separate built-in list of blocked hostnames. For example, `localhost` is rejected only when its resolved address matches a range you configured.

A blocked URL produces a component error instead of sending the request. Other URL errors, such as a missing `http://` or `https://` scheme, are checked separately.

## Scope

This setting filters the initial URL of those HTTP request components. It is not an incoming-client filter for HTTP, WebSocket or MCP servers, and it does not apply to the WebSocket Client or file-transfer components. It is not a complete security boundary for definitions or URLs supplied by untrusted users.

Blocking loopback or a private network can prevent a definition from reaching a local API, including services used by the examples. Choose ranges for the environment in which the definition will run.
