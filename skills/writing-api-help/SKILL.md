---
name: writing-api-help
description: Generate self-describing API metadata for HTTP APIs. Use when building REST APIs, adding OPTIONS handlers, implementing API documentation, or when the user mentions "self-describing API", "API help", "X-API-Help", "OPTIONS metadata", or wants to make their API discoverable by AI agents. Also use when adding self-description to existing Express, FastAPI, Django, Spring Boot, or any HTTP API project.
---

# Writing API Help

Guide for implementing Self-Describing API endpoints that respond to `OPTIONS` requests with `X-API-Help: true` per the Self-Describing API Specification.

**Announce at start:** "I'm using the writing-api-help skill to implement self-describing API endpoints."

## Overview

You are helping a developer implement the [Self-Describing API specification](https://self-descriptive-api-specification.github.io). This enables their API to provide machine-readable metadata to AI agents and automation tools via the HTTP OPTIONS method, triggered by the `X-API-Help: true` header.

The spec is built on three principles:
1. **Signal-driven**: `X-API-Help: true` is the sole trigger for self-description mode.
2. **Compatibility first**: Must perfectly coexist with browser CORS preflight flow.
3. **Free format, rich semantics**: Response body must be valid JSON, internal structure is free-form but should follow AI-friendly guidelines.

---

## Step 1: Analyze the Target Project

Before writing any code, thoroughly understand the target project.

### 1a. Confirm it is an HTTP API project

- Look for route definitions, HTTP handlers, or web framework usage
- Identify the framework: Express, FastAPI, Django REST Framework, Spring Boot, Gin, Actix, etc.
- Identify the language and version
- **If not an HTTP API project**: inform the user this skill is for HTTP API projects and stop

### 1b. Check for OPTIONS method conflicts

Search the codebase for:
- Existing OPTIONS handlers or routes
- CORS middleware that handles OPTIONS automatically
- Any business logic tied to the OPTIONS method (rare but possible)
- Web framework configurations that auto-handle OPTIONS (e.g., Express `app.use(cors())`)

**If conflicts found:**
- Report the specific files, lines, and nature of each conflict
- Explain that the Self-Describing API requires OPTIONS + X-API-Help header to return JSON metadata
- Explain how the conflict can be resolved (e.g., inserting the self-description check before the CORS middleware)
- Ask the user for permission before proceeding
- Wait for explicit user confirmation

**If no conflicts:**
- Note any existing CORS configuration that must be preserved
- Proceed confidently

### 1c. Inventory existing endpoints

- List all API routes and their HTTP methods
- Identify which endpoints should be self-describing (typically all public API routes)
- Note authentication requirements per endpoint
- Note any rate limiting or middleware that applies to OPTIONS requests

---

## Step 2: Understand the Specification (Priority Rules)

The Self-Describing API specification mandates strict priority handling of OPTIONS requests.

### Priority 1: Self-Description Query (HIGHEST)

**Trigger condition:** Request header contains `X-API-Help: true` (value is case-insensitive, but `true` is recommended).

**Required behavior:**
- **Regardless of whether `Origin` or any CORS-related headers are present**, treat this as a metadata query.
- Response status: `200 OK`
- Response header: `Content-Type: application/json`
- Response body: valid JSON metadata object for the requested path
- Include `Allow` header listing supported methods (per RFC 7231)
- MUST NOT be misinterpreted as a CORS preflight

### Priority 2: CORS Preflight

**Trigger condition:** No `X-API-Help: true`, but request contains `Origin` AND (`Access-Control-Request-Method` OR `Access-Control-Request-Headers`).

**Required behavior:**
- Standard CORS preflight response
- Return `Access-Control-Allow-*` headers as configured
- Response body MUST be empty — no API metadata
- Follow the [Fetch Specification](https://fetch.spec.whatwg.org/#cors-preflight-fetch)

### Priority 3: Default Fallback

**Trigger condition:** Neither of the above conditions met.

**Required behavior:**
- Return `Allow` header listing supported methods
- Empty response body, or `204 No Content`

---

## Step 3: Generate Base URL Manifest

Create the OPTIONS handler for the base URL (path `/` or service root).

### Recommended Manifest Structure

The spec does not mandate internal structure, but strongly recommends AI-friendly semantics:

```json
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

### Framework-Specific Implementation Patterns

**Express.js (Node.js):**
```javascript
app.options('/', (req, res) => {
  // Priority 1: Self-description
  const apiHelp = req.get('X-API-Help');
  if (apiHelp && apiHelp.toLowerCase() === 'true') {
    res.set('Content-Type', 'application/json');
    res.set('Allow', 'GET, POST, OPTIONS');
    res.status(200).json({
      service_name: 'My API',
      version: '1.0.0',
      description: 'API description here',
      endpoints: [
        { name: 'Get Users', path: '/api/users', method: 'GET', brief: 'List all users' }
      ]
    });
    return;
  }

  // Priority 2: CORS preflight
  if (req.get('Origin') && (req.get('Access-Control-Request-Method') || req.get('Access-Control-Request-Headers'))) {
    res.header('Access-Control-Allow-Origin', '*');
    res.header('Access-Control-Allow-Methods', 'GET,POST,PUT,DELETE,OPTIONS');
    res.header('Access-Control-Allow-Headers', 'Content-Type,Authorization,X-API-Help');
    res.status(204).send();
    return;
  }

  // Priority 3: Default fallback
  res.set('Allow', 'GET, POST, OPTIONS');
  res.status(204).send();
});
```

**FastAPI (Python):**
```python
from fastapi import Request
from fastapi.responses import JSONResponse, Response

@app.options("/")
async def api_manifest(request: Request):
    # Priority 1: Self-description
    api_help = request.headers.get("x-api-help", "")
    if api_help.lower() == "true":
        return JSONResponse(
            content={
                "service_name": "My API",
                "version": "1.0.0",
                "description": "API description here",
                "endpoints": [
                    {"name": "Get Users", "path": "/api/users", "method": "GET", "brief": "List all users"}
                ]
            },
            status_code=200,
            headers={"Allow": "GET, POST, OPTIONS"}
        )

    # Priority 2: CORS preflight
    origin = request.headers.get("origin")
    acr_method = request.headers.get("access-control-request-method")
    if origin and acr_method:
        return Response(
            status_code=204,
            headers={
                "Access-Control-Allow-Origin": "*",
                "Access-Control-Allow-Methods": "GET,POST,PUT,DELETE,OPTIONS",
                "Access-Control-Allow-Headers": "Content-Type,Authorization,X-API-Help"
            }
        )

    # Priority 3: Default fallback
    return Response(status_code=204, headers={"Allow": "GET, POST, OPTIONS"})
```

**Django REST Framework (Python):**
```python
from rest_framework.views import APIView
from rest_framework.response import Response
from django.http import JsonResponse

class APIMethodView(APIView):
    def options(self, request, *args, **kwargs):
        # Priority 1: Self-description
        api_help = request.META.get('HTTP_X_API_HELP', '')
        if api_help.lower() == 'true':
            data = {
                "service_name": "My API",
                "version": "1.0.0",
                "description": "API description here",
                "endpoints": [...]
            }
            return JsonResponse(data, status=200)

        # Priority 2 & 3: Let DRF handle CORS / default
        return super().options(request, *args, **kwargs)
```

**Spring Boot (Java/Kotlin):**
```java
@RequestMapping(value = "/", method = RequestMethod.OPTIONS)
public ResponseEntity<?> apiManifest(HttpServletRequest request) {
    String apiHelp = request.getHeader("X-API-Help");
    
    // Priority 1: Self-description
    if ("true".equalsIgnoreCase(apiHelp)) {
        Map<String, Object> manifest = Map.of(
            "service_name", "My API",
            "version", "1.0.0",
            "description", "API description here",
            "endpoints", List.of(...)
        );
        HttpHeaders headers = new HttpHeaders();
        headers.set("Allow", "GET, POST, OPTIONS");
        return ResponseEntity.ok().headers(headers).body(manifest);
    }

    // Priority 2 & 3: Let CORS filter / default handle it
    HttpHeaders headers = new HttpHeaders();
    headers.set("Allow", "GET, POST, OPTIONS");
    return ResponseEntity.noContent().headers(headers).build();
}
```

---

## Step 4: Generate Endpoint-Level Handlers

For each API endpoint, create an OPTIONS handler returning detailed metadata.

### Recommended Endpoint Metadata

```json
{
  "name": "Get User",
  "path": "/users/{id}",
  "method": "GET",
  "description": "Retrieve user details by unique ID. Returns the full user profile including name, email, and registration date.",
  "parameters": [
    {
      "name": "id",
      "in": "path",
      "type": "integer",
      "required": true,
      "description": "User's unique identifier"
    },
    {
      "name": "Authorization",
      "in": "header",
      "type": "string",
      "required": true,
      "description": "Bearer token for authentication"
    }
  ],
  "response": {
    "status": 200,
    "description": "User object with profile information",
    "fields": {
      "id": "integer - User ID",
      "name": "string - Full name",
      "email": "string - Email address",
      "created_at": "ISO 8601 datetime"
    }
  },
  "examples": {
    "request": "GET /users/123\nAuthorization: Bearer eyJhbGciOiJIUzI1NiJ9...",
    "response": {
      "id": 123,
      "name": "John Doe",
      "email": "john@example.com",
      "created_at": "2026-01-15T10:30:00Z"
    }
  },
  "errors": [
    { "code": 401, "description": "Authentication required" },
    { "code": 404, "description": "User not found" }
  ]
}
```

### AI-Friendly Guidelines

When generating metadata, encourage these practices:

1. **Use self-explanatory key names**: Prefer `description`, `usage`, `parameters`, `examples` over cryptic abbreviations
2. **Include natural language descriptions**: Not just data types — add human/AI-readable explanations
3. **Provide concrete examples**: Real request/response pairs are especially effective for few-shot learning by AI models
4. **Describe error cases**: Document expected error codes and their meanings
5. **Note authentication requirements**: Clearly state when tokens/credentials are needed

---

## Step 5: Test the Implementation

Verify the implementation with these test cases:

```bash
# Test 1: Base URL manifest (self-description)
curl -v -X OPTIONS http://localhost:3000/ \
  -H "X-API-Help: true"
# Expect: 200, Content-Type: application/json, JSON body with manifest

# Test 2: Endpoint metadata (self-description)
curl -v -X OPTIONS http://localhost:3000/api/users/123 \
  -H "X-API-Help: true"
# Expect: 200, Content-Type: application/json, JSON body with endpoint details

# Test 3: CORS preflight still works
curl -v -X OPTIONS http://localhost:3000/api/users/123 \
  -H "Origin: http://example.com" \
  -H "Access-Control-Request-Method: GET"
# Expect: 204, Access-Control-Allow-* headers, empty body

# Test 4: Default fallback
curl -v -X OPTIONS http://localhost:3000/api/users/123
# Expect: 204, Allow header, empty body

# Test 5: Self-description takes priority over CORS
curl -v -X OPTIONS http://localhost:3000/ \
  -H "X-API-Help: true" \
  -H "Origin: http://example.com" \
  -H "Access-Control-Request-Method: GET"
# Expect: 200, JSON body (NOT CORS response)
```

---

## Step 6: Document the Feature

Suggest adding a section to the project's README or API docs:

```markdown
## Self-Describing API

This API implements the [Self-Describing API specification](https://self-descriptive-api-specification.github.io).
AI agents and automation tools can discover API capabilities dynamically.

**Discover the API manifest:**
\`\`\`bash
curl -X OPTIONS https://api.example.com/ -H "X-API-Help: true"
\`\`\`

**Get endpoint details:**
\`\`\`bash
curl -X OPTIONS https://api.example.com/users/123 -H "X-API-Help: true"
\`\`\`
```

---

## Caching Recommendations

From the specification:
- Self-description responses MAY include `Cache-Control: max-age=600`
- Base URL manifest data, if infrequently changed, MAY use `Cache-Control: max-age=3600`
- CORS preflight caching (`Access-Control-Max-Age`) is independent

## Security Considerations

From the specification:
- Metadata may expose internal implementation details; servers SHOULD sanitise output according to security policies
- For APIs requiring authentication, OPTIONS requests MAY require a valid token
- Combined with `X-API-Help`, detailed metadata SHOULD only be exposed to authorised clients

## Common Pitfalls

1. **CORS middleware intercepting OPTIONS first**: Ensure the self-description check runs BEFORE any CORS middleware
2. **Case sensitivity**: The `X-API-Help` header value check should be case-insensitive
3. **Missing Content-Type**: Must set `Content-Type: application/json` for metadata responses
4. **Empty or unhelpful manifest**: Always provide at minimum: service name, version, description, and endpoint list
5. **Forgetting the Allow header**: Per RFC 7231, include `Allow` in all OPTIONS responses
6. **Authentication gating**: If the API requires auth, ensure OPTIONS + X-API-Help requests can carry valid tokens

## Reference

- Full specification: https://self-descriptive-api-specification.github.io/index.md
- Chinese specification: https://self-descriptive-api-specification.github.io/cn/index.md
- RFC 7231 (HTTP Semantics): https://tools.ietf.org/html/rfc7231#section-4.3.7
- Fetch Standard (CORS Preflight): https://fetch.spec.whatwg.org/#cors-preflight-fetch
