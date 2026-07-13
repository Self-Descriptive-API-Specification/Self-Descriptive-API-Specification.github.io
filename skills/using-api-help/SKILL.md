---
name: using-api-help
description: Discover and integrate with Self-Describing APIs. Use when consuming APIs, building AI agents, implementing dynamic API clients, or when the user mentions "self-describing API", "API discovery", "X-API-Help", "OPTIONS metadata", or wants to automatically understand an API's capabilities without reading documentation. Also use when integrating with APIs that support dynamic discovery or building clients that adapt to API changes.
---

# Using API Help

Guide for discovering and integrating with APIs that implement the Self-Describing API specification via HTTP OPTIONS method with `X-API-Help: true` header.

**Announce at start:** "I'm using the using-api-help skill to discover and integrate with a Self-Describing API."

## Overview

You are helping a project consume a Self-Describing API. This enables dynamic discovery of API capabilities without external documentation, allowing AI agents and automation tools to understand and use APIs autonomously.

The Self-Describing API specification uses a two-level discovery model:
1. **Base URL manifest**: Get an overview of all available endpoints
2. **Endpoint details**: Get detailed metadata for specific endpoints

---

## Step 1: Get the API Base URL

Ask the user for the API base URL. Common formats:
- `https://api.example.com`
- `https://example.com/api/v1`
- `http://localhost:3000` (local development)

If the user hasn't provided it, ask: "What's the base URL of the Self-Describing API you want to integrate with?"

Also ask:
- Does the API require authentication? If yes, what type (Bearer token, API key, Basic auth)?
- What's your project's tech stack? (JavaScript/TypeScript, Python, Java, etc.)

---

## Step 2: Discover the API Manifest

Send an OPTIONS request to the base URL with `X-API-Help: true`:

```bash
curl -X OPTIONS {BASE_URL}/ \
  -H "X-API-Help: true" \
  -H "Host: {hostname}" \
  -H "Authorization: Bearer {token}"  # If required
```

**Expected successful response (200 OK):**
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
    },
    {
      "name": "Update User",
      "path": "/api/users/{id}",
      "method": "PUT",
      "brief": "Update user profile"
    }
  ]
}
```

**If the request fails:**

| Response | Meaning | Action |
|----------|---------|--------|
| 404 Not Found | API doesn't implement Self-Describing spec | Inform user, suggest checking API docs |
| 405 Method Not Allowed | OPTIONS not supported | API likely doesn't support the spec |
| Empty body | Server doesn't recognize X-API-Help | Verify header name and value |
| Non-JSON response | Server misconfigured | Check if this is the correct base URL |
| 401/403 | Authentication required | Ask user for valid credentials |

Inform the user of the issue and suggest next steps.

---

## Step 3: Analyze Available Endpoints

Review the manifest and create a summary for the user:

```
API: Example User Center API (v2.3.1)
Description: Provides user registration, login, and profile management

Available endpoints:
1. POST /api/register - Create a new account
2. GET /api/users/{id} - Retrieve user details by ID
3. PUT /api/users/{id} - Update user profile

Which endpoints would you like to integrate with?
(You can select specific endpoints or all of them)
```

Wait for the user to confirm which endpoints they need.

---

## Step 4: Get Detailed Endpoint Metadata

For each endpoint the user wants to use, send OPTIONS with X-API-Help:

```bash
curl -X OPTIONS {BASE_URL}/api/users/123 \
  -H "X-API-Help: true" \
  -H "Authorization: Bearer {token}"  # If required
```

Note: The path in the OPTIONS request can be a real path or a template. For `/api/users/{id}`, you can use:
- `OPTIONS /api/users/123` (concrete example)
- `OPTIONS /api/users/{id}` (if the server supports template paths)

**Expected detailed metadata:**
```json
{
  "name": "Get User Info",
  "path": "/api/users/{id}",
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
    "request": "GET /api/users/123\nAuthorization: Bearer eyJhbGciOiJIUzI1NiJ9...",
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

Collect metadata for all selected endpoints.

---

## Step 5: Generate Integration Plan

Based on the discovered metadata, create a comprehensive integration plan:

```markdown
## Integration Plan for {API Name}

### Summary
Integrating with {API Name} ({version})
{description}

### Endpoints to implement:
1. GET /api/users/{id} - Retrieve user details
2. POST /api/register - Create new user
3. PUT /api/users/{id} - Update user profile

### Required setup:
- HTTP client library: {recommend based on tech stack}
- Authentication: Bearer token required
- Base URL: {BASE_URL}
- Environment variables needed:
  - `API_BASE_URL`
  - `API_AUTH_TOKEN`

### Implementation tasks:
1. Create API client class/module
2. Set up HTTP client with base URL and auth headers
3. Implement GET /api/users/{id} method
4. Implement POST /api/register method
5. Implement PUT /api/users/{id} method
6. Add error handling for 401, 404, 500
7. Add request/response validation
8. Write integration tests
9. Add usage examples and documentation

### Code structure:
```
src/
├── api/
│   ├── client.js          # Base HTTP client
│   ├── users.js           # User-related endpoints
│   └── auth.js            # Registration endpoint
└── config/
    └── api.js             # API configuration
```

Estimated time: 3-4 hours
```

Present the plan to the user and ask for confirmation:
"Here's the integration plan. Would you like me to proceed with implementation? You can also request modifications."

Wait for explicit user approval before proceeding.

---

## Step 6: Implement the Integration

After user approval, generate the integration code based on the user's tech stack.

### JavaScript/TypeScript (with axios)

```javascript
// src/api/client.js
import axios from 'axios';

class APIClient {
  constructor(baseURL, authToken) {
    this.client = axios.create({
      baseURL: baseURL,
      headers: {
        'Authorization': `Bearer ${authToken}`,
        'Content-Type': 'application/json',
        'Accept': 'application/json'
      },
      timeout: 30000
    });

    // Add response interceptor for error handling
    this.client.interceptors.response.use(
      response => response,
      error => {
        if (error.response?.status === 401) {
          throw new Error('Authentication failed. Check your API token.');
        }
        throw error;
      }
    );
  }
}

export default APIClient;
```

```javascript
// src/api/users.js
import APIClient from './client';

class UsersAPI extends APIClient {
  /**
   * Get user by ID
   * GET /api/users/{id}
   * 
   * @param {number} id - User's unique identifier
   * @returns {Promise<Object>} User object with id, name, email, created_at
   * @throws {Error} 404 if user not found, 401 if auth failed
   */
  async getUser(id) {
    try {
      const response = await this.client.get(`/api/users/${id}`);
      return response.data;
    } catch (error) {
      if (error.response?.status === 404) {
        throw new Error(`User ${id} not found`);
      }
      throw error;
    }
  }

  /**
   * Update user profile
   * PUT /api/users/{id}
   * 
   * @param {number} id - User ID
   * @param {Object} updates - Fields to update (name, email)
   * @returns {Promise<Object>} Updated user object
   */
  async updateUser(id, updates) {
    const response = await this.client.put(`/api/users/${id}`, updates);
    return response.data;
  }
}

export default UsersAPI;
```

```javascript
// src/api/auth.js
import APIClient from './client';

class AuthAPI extends APIClient {
  /**
   * Register new user
   * POST /api/register
   * 
   * @param {string} name - User's full name
   * @param {string} email - User's email address
   * @param {string} password - User's password
   * @returns {Promise<Object>} Created user object with auth token
   */
  async register(name, email, password) {
    const response = await this.client.post('/api/register', {
      name,
      email,
      password
    });
    return response.data;
  }
}

export default AuthAPI;
```

### Python (with requests)

```python
# src/api/client.py
import requests
from typing import Optional

class APIClient:
    def __init__(self, base_url: str, auth_token: str):
        self.base_url = base_url.rstrip('/')
        self.session = requests.Session()
        self.session.headers.update({
            'Authorization': f'Bearer {auth_token}',
            'Content-Type': 'application/json',
            'Accept': 'application/json'
        })
        self.session.timeout = 30

    def _handle_response(self, response: requests.Response) -> dict:
        """Handle common response patterns and errors."""
        if response.status_code == 401:
            raise Exception('Authentication failed. Check your API token.')
        response.raise_for_status()
        return response.json()
```

```python
# src/api/users.py
from typing import Dict, Any
from .client import APIClient

class UsersAPI(APIClient):
    def get_user(self, user_id: int) -> Dict[str, Any]:
        """
        Get user by ID
        GET /api/users/{id}
        
        Args:
            user_id: User's unique identifier
            
        Returns:
            User object with id, name, email, created_at
            
        Raises:
            Exception: 404 if user not found, 401 if auth failed
        """
        response = self.session.get(f'{self.base_url}/api/users/{user_id}')
        
        if response.status_code == 404:
            raise Exception(f'User {user_id} not found')
        
        return self._handle_response(response)

    def update_user(self, user_id: int, updates: Dict[str, Any]) -> Dict[str, Any]:
        """
        Update user profile
        PUT /api/users/{id}
        
        Args:
            user_id: User ID
            updates: Fields to update (name, email)
            
        Returns:
            Updated user object
        """
        response = self.session.put(
            f'{self.base_url}/api/users/{user_id}',
            json=updates
        )
        return self._handle_response(response)
```

```python
# src/api/auth.py
from typing import Dict, Any
from .client import APIClient

class AuthAPI(APIClient):
    def register(self, name: str, email: str, password: str) -> Dict[str, Any]:
        """
        Register new user
        POST /api/register
        
        Args:
            name: User's full name
            email: User's email address
            password: User's password
            
        Returns:
            Created user object with auth token
        """
        response = self.session.post(
            f'{self.base_url}/api/register',
            json={
                'name': name,
                'email': email,
                'password': password
            }
        )
        return self._handle_response(response)
```

### Java (with Spring WebClient)

```java
// src/main/java/com/example/api/APIClient.java
package com.example.api;

import org.springframework.web.reactive.function.client.WebClient;
import org.springframework.web.reactive.function.client.WebClientResponseException;
import reactor.core.publisher.Mono;

public abstract class APIClient {
    protected final WebClient webClient;

    public APIClient(String baseURL, String authToken) {
        this.webClient = WebClient.builder()
            .baseUrl(baseURL)
            .defaultHeader("Authorization", "Bearer " + authToken)
            .defaultHeader("Content-Type", "application/json")
            .defaultHeader("Accept", "application/json")
            .build();
    }

    protected <T> Mono<T> handleErrors(Mono<T> mono) {
        return mono.onErrorResume(WebClientResponseException.class, ex -> {
            if (ex.getStatusCode().value() == 401) {
                return Mono.error(new RuntimeException("Authentication failed"));
            }
            return Mono.error(ex);
        });
    }
}
```

---

## Step 7: Add Error Handling

Implement robust error handling based on discovered error cases:

### JavaScript Example

```javascript
class APIError extends Error {
  constructor(message, statusCode, details) {
    super(message);
    this.name = 'APIError';
    this.statusCode = statusCode;
    this.details = details;
  }
}

async getUser(id) {
  try {
    const response = await this.client.get(`/api/users/${id}`);
    return response.data;
  } catch (error) {
    if (error.response) {
      const { status, data } = error.response;
      switch (status) {
        case 401:
          throw new APIError('Authentication failed', 401, data);
        case 404:
          throw new APIError(`User ${id} not found`, 404, data);
        case 500:
          throw new APIError('Internal server error', 500, data);
        default:
          throw new APIError(`API error: ${status}`, status, data);
      }
    } else if (error.request) {
      throw new APIError('Network error - no response received', 0);
    } else {
      throw new APIError(`Request failed: ${error.message}`, 0);
    }
  }
}
```

### Python Example

```python
class APIError(Exception):
    def __init__(self, message: str, status_code: int, details: Optional[dict] = None):
        super().__init__(message)
        self.status_code = status_code
        self.details = details

def get_user(self, user_id: int) -> Dict[str, Any]:
    response = self.session.get(f'{self.base_url}/api/users/{user_id}')
    
    if response.status_code == 401:
        raise APIError('Authentication failed', 401)
    elif response.status_code == 404:
        raise APIError(f'User {user_id} not found', 404)
    elif response.status_code >= 500:
        raise APIError('Internal server error', response.status_code, response.json())
    
    response.raise_for_status()
    return response.json()
```

---

## Step 8: Test the Integration

Create test files to verify the integration:

### JavaScript (Jest)

```javascript
// tests/users.test.js
import UsersAPI from '../src/api/users';

describe('UsersAPI', () => {
  let api;
  
  beforeEach(() => {
    api = new UsersAPI('https://api.example.com', 'test-token');
  });

  test('getUser returns user object', async () => {
    const user = await api.getUser(123);
    expect(user).toHaveProperty('id', 123);
    expect(user).toHaveProperty('name');
    expect(user).toHaveProperty('email');
  });

  test('getUser throws 404 for non-existent user', async () => {
    await expect(api.getUser(999999)).rejects.toThrow('not found');
  });
});
```

### Python (pytest)

```python
# tests/test_users.py
import pytest
from src.api.users import UsersAPI
from src.api.client import APIError

def test_get_user():
    api = UsersAPI('https://api.example.com', 'test-token')
    user = api.get_user(123)
    assert user['id'] == 123
    assert 'name' in user
    assert 'email' in user

def test_get_user_not_found():
    api = UsersAPI('https://api.example.com', 'test-token')
    with pytest.raises(APIError) as exc_info:
        api.get_user(999999)
    assert exc_info.value.status_code == 404
```

Run the tests:
```bash
npm test  # JavaScript
pytest    # Python
```

---

## Step 9: Document the Integration

Add to the project's README:

```markdown
## API Integration

This project integrates with [{API Name}]({BASE_URL}), which implements the [Self-Describing API specification](https://self-descriptive-api-specification.github.io).

### Setup

1. Install dependencies:
   \`\`\`bash
   npm install axios  # or pip install requests
   \`\`\`

2. Configure environment variables:
   \`\`\`bash
   export API_BASE_URL=https://api.example.com
   export API_AUTH_TOKEN=your-token-here
   \`\`\`

3. Run the application:
   \`\`\`bash
   npm start  # or python main.py
   \`\`\`

### Available Operations

#### Users
- \`getUser(id)\` - Retrieve user by ID
- \`updateUser(id, updates)\` - Update user profile

#### Authentication
- \`register(name, email, password)\` - Create new account

### Examples

\`\`\`javascript
import UsersAPI from './api/users';

const api = new UsersAPI(process.env.API_BASE_URL, process.env.API_AUTH_TOKEN);
const user = await api.getUser(123);
console.log(user);
\`\`\`

### Error Handling

The API client includes comprehensive error handling:
- 401: Authentication failed
- 404: Resource not found
- 500: Internal server error

See the [API documentation]({BASE_URL}) for more details.
```

---

## Advanced: Dynamic Discovery Client

For projects that need runtime API discovery, implement a generic discovery client:

### JavaScript

```javascript
class SelfDescribingAPIClient {
  constructor(baseURL, authToken) {
    this.baseURL = baseURL;
    this.authToken = authToken;
    this.manifest = null;
    this.endpointCache = new Map();
  }

  async discover() {
    const response = await fetch(this.baseURL, {
      method: 'OPTIONS',
      headers: {
        'X-API-Help': 'true',
        'Authorization': `Bearer ${this.authToken}`
      }
    });
    
    if (!response.ok) {
      throw new Error(`Discovery failed: ${response.status}`);
    }
    
    this.manifest = await response.json();
    return this.manifest;
  }

  async getEndpointDetails(path) {
    if (this.endpointCache.has(path)) {
      return this.endpointCache.get(path);
    }

    const response = await fetch(`${this.baseURL}${path}`, {
      method: 'OPTIONS',
      headers: {
        'X-API-Help': 'true',
        'Authorization': `Bearer ${this.authToken}`
      }
    });

    const details = await response.json();
    this.endpointCache.set(path, details);
    return details;
  }

  async call(endpointName, params = {}) {
    if (!this.manifest) {
      await this.discover();
    }

    const endpoint = this.manifest.endpoints.find(e => e.name === endpointName);
    if (!endpoint) {
      throw new Error(`Endpoint ${endpointName} not found in manifest`);
    }

    const details = await this.getEndpointDetails(endpoint.path);
    
    // Build URL with path parameters
    let url = `${this.baseURL}${endpoint.path}`;
    for (const [key, value] of Object.entries(params.path || {})) {
      url = url.replace(`{${key}}`, value);
    }

    // Build query string
    if (params.query) {
      const queryString = new URLSearchParams(params.query).toString();
      url += `?${queryString}`;
    }

    // Execute request
    const fetchOptions = {
      method: endpoint.method,
      headers: {
        'Authorization': `Bearer ${this.authToken}`,
        'Content-Type': 'application/json'
      }
    };

    if (params.body && ['POST', 'PUT', 'PATCH'].includes(endpoint.method)) {
      fetchOptions.body = JSON.stringify(params.body);
    }

    const response = await fetch(url, fetchOptions);
    
    if (!response.ok) {
      throw new Error(`API call failed: ${response.status}`);
    }

    return response.json();
  }
}

// Usage
const api = new SelfDescribingAPIClient('https://api.example.com', 'token');
const user = await api.call('Get User Info', {
  path: { id: 123 }
});
```

### Python

```python
import requests
from typing import Dict, Any, Optional

class SelfDescribingAPIClient:
    def __init__(self, base_url: str, auth_token: str):
        self.base_url = base_url.rstrip('/')
        self.auth_token = auth_token
        self.manifest = None
        self.endpoint_cache = {}
        self.session = requests.Session()
        self.session.headers.update({
            'Authorization': f'Bearer {auth_token}',
            'Content-Type': 'application/json'
        })

    def discover(self) -> Dict[str, Any]:
        """Discover API manifest."""
        response = self.session.options(
            self.base_url,
            headers={'X-API-Help': 'true'}
        )
        response.raise_for_status()
        self.manifest = response.json()
        return self.manifest

    def get_endpoint_details(self, path: str) -> Dict[str, Any]:
        """Get detailed metadata for an endpoint."""
        if path in self.endpoint_cache:
            return self.endpoint_cache[path]

        response = self.session.options(
            f'{self.base_url}{path}',
            headers={'X-API-Help': 'true'}
        )
        response.raise_for_status()
        details = response.json()
        self.endpoint_cache[path] = details
        return details

    def call(self, endpoint_name: str, **params) -> Dict[str, Any]:
        """
        Dynamically call an endpoint by name.
        
        Args:
            endpoint_name: Name from manifest
            **params: path={}, query={}, body={}
        """
        if not self.manifest:
            self.discover()

        endpoint = next(
            (e for e in self.manifest['endpoints'] if e['name'] == endpoint_name),
            None
        )
        if not endpoint:
            raise ValueError(f'Endpoint {endpoint_name} not found')

        # Build URL
        url = f"{self.base_url}{endpoint['path']}"
        for key, value in params.get('path', {}).items():
            url = url.replace(f'{{{key}}}', str(value))

        # Execute request
        method = endpoint['method'].upper()
        response = self.session.request(
            method,
            url,
            params=params.get('query'),
            json=params.get('body')
        )
        response.raise_for_status()
        return response.json()

# Usage
api = SelfDescribingAPIClient('https://api.example.com', 'token')
user = api.call('Get User Info', path={'id': 123})
```

---

## Troubleshooting

### API doesn't respond to X-API-Help
- **Check**: API implements Self-Describing spec
- **Check**: Authentication is required and valid token provided
- **Try**: Different header case: `x-api-help` (should be case-insensitive)
- **Verify**: Correct base URL

### Metadata is incomplete or unhelpful
- API provider may not have implemented full metadata
- Use what's available, supplement with external documentation
- Contact API provider to request complete metadata
- Fall back to traditional API documentation

### CORS errors in browser
- Self-Describing API should be CORS-compatible
- **Note**: Don't send `X-API-Help` from browser JavaScript (custom headers trigger CORS preflight)
- Use server-side client for API discovery
- For browser apps, discover API at build time or via server-side proxy

### Authentication issues
- Check if OPTIONS requests require authentication
- Ensure token is included in OPTIONS requests
- Verify token hasn't expired
- Check API documentation for auth requirements

---

## Reference

- Full specification: https://self-descriptive-api-specification.github.io/index.md
- Chinese specification: https://self-descriptive-api-specification.github.io/cn/index.md
- RFC 7231 (HTTP Semantics): https://tools.ietf.org/html/rfc7231#section-4.3.7
- Fetch Standard (CORS Preflight): https://fetch.spec.whatwg.org/#cors-preflight-fetch
