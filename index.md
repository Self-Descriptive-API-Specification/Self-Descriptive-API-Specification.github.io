# Self-Describing API Specification via HTTP OPTIONS Method (Revised v1.0)

**Version**: 1.0.0  
**Status**: Draft  
**Release Date**: 2026-07-12  

---

## 1. Introduction

### 1.1 Purpose

This specification defines a standard way to enhance the self-describing capability of RESTful APIs using the HTTP `OPTIONS` method. Through this mechanism, the API can provide machine-readable metadata to clients (especially AI agents and automation tools), enabling them to dynamically understand the API's capabilities, usage, and constraints without consulting external documentation, while **perfectly coexisting with the existing browser CORS preflight flow** through explicit signaling.

### 1.2 Design Philosophy

- **Explicit over implicit**: By mandating the `X-API-Help: true` header, the intention to "query API help" is made explicit, eliminating any ambiguity.
- **AI‑native friendly**: The metadata format is not constrained, but the use of natural-language‑oriented key names and descriptions is encouraged for direct comprehension by large language models (LLMs).
- **Progressive discovery**: Supports a two‑level discovery model from "Base URL manifest" to "specific endpoint details".

---

## 2. Scope

This specification applies to all RESTful API server implementations using HTTP/1.1 or HTTP/2.

---

## 3. Core Design Principles

1. **Signal‑driven**: `X-API-Help: true` is the sole and mandatory trigger for "self‑description query".
2. **Compatibility first**: When the self‑description mode is not triggered, the server MUST fully comply with the browser CORS preflight flow.
3. **Free format, rich semantics**: The response body MUST be a JSON object, but **the internal structure is not mandated**. Developers are free to organise it according to their business context, but should follow the "AI‑friendly" principle.

---

## 4. Request Processing Flow (Strict Priority)

Upon receiving an `OPTIONS` request, the server **MUST** evaluate and process the request in the following strict priority order:

### 4.1 First Priority: Self‑Description Query (AI / Developer Initiated)

> **Condition**: The request header contains `X-API-Help: true` (value is case‑insensitive, but `true` is recommended).

**Processing behaviour**:
- **Regardless of the presence of `Origin` or any other CORS‑related headers**, the request is treated as an explicit client request for API metadata.
- The response status code MUST be `200 OK`.
- The response body MUST contain a JSON metadata object that complies with this specification (for the requested path).
- The response headers MUST include `Content-Type: application/json`.
- **This priority is the highest; the server MUST NOT misinterpret this request as a CORS preflight.**

### 4.2 Second Priority: CORS Preflight (Browser Compatibility)

> **Condition**: The request header **does not** contain `X-API-Help: true`, but contains **`Origin`** and **`Access-Control-Request-Method`** (or `Access-Control-Request-Headers`).

**Processing behaviour**:
- Treated as a standard CORS preflight request initiated by a browser.
- Return standard CORS response headers (`Access-Control-Allow-*` series).
- **The response body MUST be empty** and MUST NOT contain any API metadata.
- This behaviour fully follows the [Fetch Specification](https://fetch.spec.whatwg.org/#cors-preflight-fetch).

### 4.3 Third Priority: Default Fallback

> **Condition**: Contains neither `X-API-Help: true` nor meets the CORS preflight criteria.

**Processing behaviour**:
- The server MAY return a standard `Allow` header (listing the methods supported by the resource), with an empty response body.
- Or MAY directly return `204 No Content`.

---

## 5. Metadata Response Format (Free Structure)

> **Core unchanged**: This specification **does not impose any mandatory requirements** on the internal JSON structure of the `OPTIONS` response body.

### 5.1 Basic Constraints

- **MUST** be a valid JSON object (`{ ... }`).
- **SHOULD** use UTF‑8 encoding.

### 5.2 "AI‑Friendly" Design Guidelines (Non‑mandatory)

Although the structure is free, to maximise comprehension efficiency for AI agents, developers are strongly encouraged to follow these "friendly" practices:

1. **Use self‑explanatory key names**: Prefer natural language or common semantic terms such as `description`, `usage`, `parameters`, `examples`.
2. **Include natural language descriptions**: Do not merely expose data types; include human‑/AI‑readable explanations.
3. **Provide concrete examples**: Embed real request/response examples, which are especially effective for few‑shot learning AI models.

---

## 6. Base URL Service Discovery (API Manifest)

### 6.1 Purpose

To obtain the overall API catalogue by issuing an `OPTIONS` request with `X-API-Help: true` to the Base URL (root path).

### 6.2 Specification Requirements

- **Target**: Base URL (i.e., path `/` or the service root).
- **Trigger**: The same mandatory `X-API-Help: true` header, following the highest‑priority logic in Section 4.1.
- **Response format**: Free‑form JSON object.

### 6.3 Recommended "AI‑Friendly" Manifest Structure (Non‑mandatory)

Although the structure is not mandated, to maximise AI comprehension and subsequent endpoint‑level queries, it is recommended that the returned manifest contain the following semantic information:

- Overall API name, version, and description.
- A list of available endpoints, each providing at least a **name** and a **path**.

### 6.4 Example (OPTIONS Response for Base URL)

```http
OPTIONS / HTTP/1.1
Host: api.example.com
X-API-Help: true
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "service_name": "Example User Center API",
  "version": "v2.3.1",
  "description": "Provides user registration, login, and profile management",
  "endpoints": [
    {
      "name": "User Registration",
      "path": "/api/register",
      "method": "POST",
      "brief": "Create a new account"
    },
    {
      "name": "Get User Info",
      "path": "/api/users/{id}",
      "method": "GET",
      "brief": "Retrieve user details by ID"
    }
  ]
}
```

---

## 7. Compatibility Details

### 7.1 Perfect Coexistence with CORS

Due to the strict priority strategy of **"check `X-API-Help` first, then CORS"**:
- Preflight requests from browsers (without the custom header) follow the CORS branch and receive the standard empty response – **completely unaffected**.
- Help queries from AI agents (with the custom header) follow the self‑description branch – even if a browser‑based AJAX request unexpectedly includes `Origin`, the presence of `X-API-Help` will correctly route it to the help mode (**explicit intent takes precedence over passive compatibility**).

### 7.2 Handling of the `Allow` Header

Regardless of the branch, per RFC 7231, the server **SHOULD** include an `Allow` header in the `OPTIONS` response listing the methods supported by the resource. For the CORS branch this is a standard requirement; for the self‑description branch it serves as additional machine‑readable information.

---

## 8. Caching Strategy

- Self‑description query responses (with `X-API-Help`) MAY be cached (e.g., `Cache-Control: max-age=600`).
- Base URL manifest data, if infrequently changed, MAY be cached for a longer duration (e.g., `max-age=3600`).
- CORS preflight caching (`Access-Control-Max-Age`) is independent and does not interfere.

---

## 9. Security and Privacy Considerations

- Metadata may expose internal implementation details; servers SHOULD sanitise the output according to security policies.
- For APIs requiring authentication, the `OPTIONS` request **MAY** be required to carry a valid token, and in combination with the `X-API-Help` header, detailed metadata SHOULD only be exposed to authorised clients.

---

## 10. Example Full Flow (AI Perspective)

```text
1. AI asks the Base URL (with mandatory signal):
   OPTIONS / HTTP/1.1
   Host: api.example.com
   X-API-Help: true    <-- highest priority, triggers manifest return

2. Server returns manifest (including /api/users/{id})

3. AI asks a specific endpoint (with mandatory signal):
   OPTIONS /api/users/123 HTTP/1.1
   Host: api.example.com
   X-API-Help: true    <-- highest priority, triggers detail return

4. Server returns free‑format metadata for that endpoint

5. AI constructs the correct GET /api/users/123 request based on the metadata
```

---

## 11. Reference Specifications

- [RFC 7231 - HTTP/1.1 Semantics](https://tools.ietf.org/html/rfc7231#section-4.3.7)
- [Fetch Standard - CORS Preflight](https://fetch.spec.whatwg.org/#cors-preflight-fetch)
