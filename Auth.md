# Auth Components

Swiftlet provides components for creating authentication headers that work with most web APIs. These components generate `HTTP Header` objects that can be connected directly to the Headers input of any request component.

The input and output tables apply to both versions. Component images compare GH1 and GH2; worked Grasshopper example images on this page show GH1. See [Examples](Examples) for GH2 downloads, prerequisites and verification notes.

## Components

- [Basic Auth](#basic-auth)
- [Bearer Token Auth](#bearer-token-auth)
- [API Key](#api-key)
- [OAuth Authorize](#oauth-authorize)
- [OAuth Token](#oauth-token)

---

## Basic Auth

Creates an `Authorization` header for HTTP Basic Authentication.

**Component Name:** `Basic Auth`

**Abbreviation:** `BASIC`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Basic Auth in Grasshopper 1](component-images/gh1/1_basic_auth_xs.png) | ![Basic Auth in Grasshopper 2](component-images/gh2/1_basic_auth_xs.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Username | U | Text | Your Basic Auth username |
| Password | P | Text | Your password |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Header | H | HTTP Header | Authorization header with Base64-encoded credentials |

### How It Works

Basic Auth encodes your username and password as `Base64(username:password)` and creates an `Authorization: Basic {encoded}` header. This is sent with each request to authenticate.

### Example Usage

![](examples/1_basic_auth.png)

### Security Note

Basic Auth transmits credentials in an easily reversible format. Always use HTTPS to encrypt the connection. Consider more secure alternatives like OAuth 2.0 for production applications.

---

## Bearer Token Auth

Creates an `Authorization` header for Bearer Token authentication (commonly used with OAuth 2.0 and JWT tokens).

**Component Name:** `Bearer Token Auth`

**Abbreviation:** `BEARER`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![Bearer Token Auth in Grasshopper 1](component-images/gh1/1_bearer_token_auth_xs.png) | ![Bearer Token Auth in Grasshopper 2](component-images/gh2/1_bearer_token_auth_xs.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Token | T | Text | The bearer token (e.g., JWT, OAuth access token) |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Header | H | HTTP Header | Authorization header with bearer token |

### How It Works

Creates an `Authorization: Bearer {token}` header. This is the standard format for passing access tokens obtained through OAuth 2.0 or similar authentication flows.

### Example Usage

![](examples/1_bearer_token.png)

---

## API Key

Creates both an HTTP Header and a Query Parameter for API key authentication. Most APIs require one or the other (not both).

**Component Name:** `API Key`

**Abbreviation:** `API`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![API Key in Grasshopper 1](component-images/gh1/1_auth_api_key_xs.png) | ![API Key in Grasshopper 2](component-images/gh2/1_auth_api_key_xs.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Key | K | Text | The header/parameter name (e.g., "X-API-Key", "api_key") |
| Value | V | Text | Your API key value |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Header | H | HTTP Header | Key-value pair as an HTTP header |
| Query Param | P | Query Param | Key-value pair as a URL query parameter |

### How It Works

This component outputs both formats because different APIs expect API keys in different places:
- **Header-based**: APIs that expect headers like `X-API-Key: abc123`
- **Query-based**: APIs that expect URL parameters like `?api_key=abc123`

Use whichever output matches your API's requirements.

### Example Usage

**Header-based API Key:**
![](examples/1_api_key_header.png)

**Query-based API Key:**
![](examples/1_api_key_param.png)

---

## OAuth Authorize

Initiates an OAuth 2.0 Authorization Code flow with PKCE (Proof Key for Code Exchange). Opens the user's browser for authentication and receives the callback.

**Component Name:** `OAuth Authorize`

**Abbreviation:** `OAuth`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![OAuth Authorize in Grasshopper 1](component-images/gh1/1_oauth_authorize_xs.png) | ![OAuth Authorize in Grasshopper 2](component-images/gh2/1_oauth_authorize_xs.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Auth URL | U | Text | Authorization endpoint URL (e.g., `https://accounts.google.com/o/oauth2/v2/auth`) |
| Client ID | ID | Text | OAuth Client ID from your app registration |
| Scopes | S | Text (List) | OAuth scopes to request (space-separated or list) |
| Port | P | Integer | Localhost port for callback (default: 8888) |
| Authorize | A | Boolean | Set to true to start authorization flow |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Code | C | Text | Authorization code (use with OAuth Token) |
| Code Verifier | V | Text | PKCE code verifier (use with OAuth Token) |
| Redirect URI | R | Text | Redirect URI used (use with OAuth Token) |
| Status | St | Text | Current status or error message |

### How It Works

1. When **Authorize** is set to true:
   - Generates a PKCE code verifier and challenge
   - Starts a local HTTP server on the specified port
   - Opens your default browser to the authorization URL
   - User logs in and grants permissions
   - Receives the authorization code via localhost callback

2. Connect the outputs to **OAuth Token** to exchange the code for access tokens.

### Example: Google OAuth

![](examples/1_oauth_authorize.png)

### Notes

- PKCE is automatically used for enhanced security (recommended for desktop/native apps)
- The component handles state verification to prevent CSRF attacks
- Port 8888 is the default; change it if that port is in use

---

## OAuth Token

Exchanges an OAuth 2.0 authorization code for access and refresh tokens. Also supports refreshing tokens when they expire.

**Component Name:** `OAuth Token`

**Abbreviation:** `Token`

| Grasshopper 1 | Grasshopper 2 |
|:---:|:---:|
| ![OAuth Token in Grasshopper 1](component-images/gh1/1_oauth_token_xs.png) | ![OAuth Token in Grasshopper 2](component-images/gh2/1_oauth_token_xs.png) |

### Inputs

| Input | Abbr | Type | Description |
|-------|------|------|-------------|
| Token URL | U | Text | Token endpoint URL (e.g., `https://oauth2.googleapis.com/token`) |
| Client ID | ID | Text | OAuth Client ID |
| Code | C | Text | Authorization code from OAuth Authorize |
| Code Verifier | V | Text | PKCE code verifier from OAuth Authorize (optional) |
| Redirect URI | R | Text | Redirect URI (must match authorization) |
| Client Secret | S | Text | Client secret (optional for PKCE public clients) |
| Refresh | Rf | Boolean | Set to true to refresh using the Refresh Token |

### Outputs

| Output | Abbr | Type | Description |
|--------|------|------|-------------|
| Access Token | AT | Text | Access token for API requests |
| Refresh Token | RT | Text | Refresh token for obtaining new access tokens |
| Expires In | E | Integer | Token expiration time in seconds |
| Token Type | T | Text | Token type (usually "Bearer") |
| Auth Header | H | HTTP Header | Ready-to-use Authorization header |
| Error | Err | Text | Error message if exchange failed |

### How It Works

**Initial Token Exchange:**
1. Connect outputs from OAuth Authorize
2. The component exchanges the authorization code for tokens
3. Use the **Auth Header** output directly in your requests

**Refreshing Tokens:**
1. Set **Refresh** to true (momentarily, like with a Button)
2. The component uses the cached refresh token to get new tokens
3. Set **Refresh** back to false

### Example: Complete OAuth Flow

![](examples/1_oauth_token.png)

### Refreshing Tokens

When your access token expires, use the Refresh input. It is better to use a button param in Grasshopper, so that you don't accidentally keep refreshing the same token.

### Notes

- Tokens are cached while the component is active; the auth header continues to work after initial exchange
- Live authorization and token state are not restored from the saved definition; start a new authorization when reopening it
- Some OAuth providers rotate refresh tokens; the component handles this automatically
- Client Secret is optional for public clients using PKCE
