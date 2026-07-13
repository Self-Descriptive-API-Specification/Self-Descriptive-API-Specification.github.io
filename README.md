# Self-Describing API Specification

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/Self-Descriptive-API-Specification/Self-Descriptive-API-Specification.github.io)
[![Status](https://img.shields.io/badge/status-Draft-orange.svg)]()
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

**Languages:** English | [中文](README.zh-CN.md)

---

## What is Self-Describing API?

A specification for RESTful APIs to provide **machine-readable metadata** via the HTTP `OPTIONS` method with the `X-API-Help: true` header. Enables AI agents and automation tools to dynamically discover API capabilities without external documentation.

In an era where AI agents increasingly interact with APIs autonomously, this specification provides a lightweight, standards-based mechanism for APIs to describe themselves — directly, explicitly, and in a format that LLMs can immediately understand.

## Key Features

- **Signal-Driven** — Explicit `X-API-Help: true` header triggers self-description mode; no ambiguity
- **CORS Compatible** — Perfectly coexists with browser CORS preflight flow through strict priority rules
- **AI-Native Friendly** — Free-form JSON with AI-friendly guidelines for maximum LLM comprehension
- **Progressive Discovery** — Two-level discovery from base URL manifest to endpoint-level details
- **Zero External Dependencies** — Built into the HTTP protocol; no OpenAPI/Swagger required
- **Framework Agnostic** — Implementable in any language or framework that handles HTTP

## Quick Start

### For API Providers

Add self-description to your API in 3 steps:

**1. Handle OPTIONS requests** with `X-API-Help: true` header at highest priority:

```http
OPTIONS / HTTP/1.1
Host: api.example.com
X-API-Help: true
```

**2. Return JSON metadata** describing your API:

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

**3. Follow strict priority rules:** Self-description > CORS preflight > Default fallback

### For AI Agents and Clients

Discover any Self-Describing API in 2 steps:

```text
1. Discover the API manifest:
   OPTIONS / HTTP/1.1
   Host: api.example.com
   X-API-Help: true    ← triggers manifest return

2. Get specific endpoint details:
   OPTIONS /api/users/123 HTTP/1.1
   Host: api.example.com
   X-API-Help: true    ← triggers detail return

3. Construct the correct API request based on the metadata
```

## How It Works

```
┌──────────────────────────────────────────────────────────┐
│                   OPTIONS Request                         │
│               with X-API-Help: true                       │
└─────────────────────────┬────────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────────┐
│          Priority 1: Self-Description (HIGHEST)           │
│           Return JSON metadata (200 OK)                   │
│     X-API-Help present → always this branch               │
└──────────────────────────────────────────────────────────┘
                          │
              (if X-API-Help absent)
                          ▼
┌──────────────────────────────────────────────────────────┐
│          Priority 2: CORS Preflight                       │
│       Return Access-Control-Allow-* headers               │
│     Origin + Access-Control-Request-Method present        │
└──────────────────────────────────────────────────────────┘
                          │
              (if not CORS preflight)
                          ▼
┌──────────────────────────────────────────────────────────┐
│          Priority 3: Default Fallback                     │
│       Return Allow header or 204 No Content               │
└──────────────────────────────────────────────────────────┘
```

The strict priority order ensures that:
- **AI agents** get rich metadata when they explicitly ask for it
- **Browsers** get standard CORS preflight responses (completely unaffected)
- **Other clients** get a sensible default

## Specification

Read the full specification document:

- [**English Specification**](index.md) — Complete technical specification (v1.0.0)
- [**中文规范 / Chinese Specification**](cn/index.md) — 完整技术规范 (v1.0.0)

### Core Concepts

| Concept | Description |
|---------|-------------|
| **Signal** | `X-API-Help: true` header on OPTIONS requests |
| **Base URL Manifest** | OPTIONS `/` returns API-level overview |
| **Endpoint Metadata** | OPTIONS `/path` returns endpoint-level details |
| **Free Format** | Response must be valid JSON, internal structure is flexible |
| **AI-Friendly** | Use descriptive keys, natural language, concrete examples |

## Skills for AI Coding Assistants

This project includes skills for Claude Code, Codex, and Cursor that automate both sides of the Self-Describing API workflow.

### `writing-api-help` — For API Developers

Helps you implement self-describing endpoints in your API project:
1. Analyzes your project to confirm it's an HTTP API
2. Checks for OPTIONS method conflicts (reports and asks permission if found)
3. Generates OPTIONS response handlers following the spec's priority rules
4. Produces base URL manifests and endpoint-level metadata
5. Includes test cases to verify correct behavior

### `using-api-help` — For API Consumers

Helps your project discover and integrate with Self-Describing APIs:
1. Sends OPTIONS + `X-API-Help: true` to discover the API manifest
2. Fetches detailed metadata for each relevant endpoint
3. Analyzes your project and generates an integration plan
4. After confirmation, implements the integration code with error handling

### Installation

Install the plugin for your AI coding assistant:

| Assistant | Installation |
|-----------|-------------|
| **Claude Code** | `/plugin install self-descriptive-api` or copy `.claude-plugin/` to your project |
| **Codex** | Copy `.codex-plugin/` to your project |
| **Cursor** | Copy `.cursor-plugin/` to your project |

## Compatibility

| Environment | Status | Notes |
|-------------|--------|-------|
| **HTTP/1.1** | ✅ Supported | Full compatibility |
| **HTTP/2** | ✅ Supported | Full compatibility |
| **Browser CORS** | ✅ Compatible | Preflight flow completely unaffected |
| **Existing APIs** | ✅ Additive | Can be added incrementally without breaking changes |
| **Authentication** | ✅ Supported | Metadata can be gated behind auth tokens |
| **Caching** | ✅ Supported | `Cache-Control` headers work normally |

## Design Philosophy

1. **Explicit over implicit** — The `X-API-Help: true` header makes the intent to "query API help" unambiguous
2. **AI-native friendly** — Natural-language-oriented key names and descriptions are encouraged for direct LLM comprehension
3. **Progressive discovery** — Two-level model from "Base URL manifest" to "specific endpoint details" reduces unnecessary data transfer
4. **Compatibility first** — When self-description mode is not triggered, the server fully complies with browser CORS preflight

## Contributing

Contributions are welcome! Areas for improvement:

- **Translations** — Additional language translations of the specification
- **Implementation Examples** — Complete example projects in various frameworks (Express, FastAPI, Spring Boot, Gin, Actix, etc.)
- **Client Libraries** — Reusable client libraries for API discovery in multiple languages
- **Test Suites** — Validation tools for verifying spec compliance
- **Documentation** — Tutorials, guides, and case studies

Please open an issue or submit a pull request on [GitHub](https://github.com/Self-Descriptive-API-Specification/Self-Descriptive-API-Specification.github.io).

## Reference Specifications

- [RFC 7231 — HTTP/1.1 Semantics (Section 4.3.7: OPTIONS)](https://tools.ietf.org/html/rfc7231#section-4.3.7)
- [Fetch Standard — CORS Preflight](https://fetch.spec.whatwg.org/#cors-preflight-fetch)

## License

This specification is available under the [MIT License](LICENSE).
