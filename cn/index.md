# 基于 HTTP OPTIONS 方法的自描述 API 规范（修订版 v1.0）

**版本**：1.0.0  
**状态**：草案（Draft）  
**发布日期**：2026-07-12  

---

## 1. 引言

### 1.1 目的

本规范定义了一种利用 HTTP `OPTIONS` 方法增强 RESTful API 自描述能力的标准方式。通过该机制，API 能够向客户端（特别是 AI 智能体、自动化工具）提供机器可读的元数据，使其在不查阅外部文档的情况下，动态理解 API 的能力、用法和约束，同时**通过明确的信令机制完美兼容**现有的浏览器跨域预检（CORS preflight）流程。

### 1.2 设计哲学

- **显式优于隐式**：通过强制要求 `X-API-Help: true` 头部，将“查询 API 帮助”的意图显式化，避免任何歧义。
- **AI 原生友好**：元数据格式不设强制结构，但鼓励使用自然语言化的键名和描述，以便大语言模型（LLM）直接理解。
- **渐进式发现**：支持从“Base URL 清单”到“具体端点详情”的两级发现模式。

---

## 2. 规范范围

本规范适用于所有使用 HTTP/1.1 或 HTTP/2 的 RESTful API 服务端实现。

---

## 3. 核心设计原则

1. **信令驱动**：以 `X-API-Help: true` 为唯一、强制的“自描述查询”触发条件。
2. **兼容性优先**：在不触发自描述模式时，必须完美兼容浏览器 CORS 预检流程。
3. **格式自由，语义丰富**：响应体**必须**为 JSON 对象，但**内部结构不做强制规范**。开发者可根据业务场景自由组织，但应遵循“AI 友好”原则。

---

## 4. 请求处理流程（严格优先级）

服务端收到 `OPTIONS` 请求时，**必须严格按照以下优先级顺序**进行判断和处理：

### 4.1 第一优先级：自描述查询（AI / 开发者主动）

> **判定条件**：请求头中包含 `X-API-Help: true`（值不区分大小写，但建议为 `true`）。

**处理行为**：
- **无论是否携带 `Origin` 或其它 CORS 相关头部**，均视为客户端主动请求 API 元数据。
- 响应状态码应为 `200 OK`。
- 响应体应包含符合本规范定义的 JSON 元数据对象（针对当前请求路径）。
- 响应头应包含 `Content-Type: application/json`。
- **此优先级最高，服务端不得将此请求误判为 CORS 预检。**

### 4.2 第二优先级：CORS 预检（浏览器兼容）

> **判定条件**：请求头中**不包含** `X-API-Help: true`，但包含 **`Origin`** 且包含 **`Access-Control-Request-Method`**（或 `Access-Control-Request-Headers`）。

**处理行为**：
- 视为浏览器发起的标准 CORS 预检请求。
- 返回标准的 CORS 响应头（`Access-Control-Allow-*` 系列）。
- **响应体必须为空**，不得包含任何 API 元数据。
- 此行为完全遵循 [Fetch 规范](https://fetch.spec.whatwg.org/#cors-preflight-fetch)。

### 4.3 第三优先级：默认回退

> **判定条件**：既不包含 `X-API-Help: true`，也不满足 CORS 预检条件。

**处理行为**：
- 服务端可返回标准的 `Allow` 头部（列出该资源支持的方法），响应体可为空。
- 或直接返回 `204 No Content`。

---

## 5. 元数据响应格式（自由结构）

> **核心不变**：本规范对 `OPTIONS` 响应体的 JSON 内部结构**不做任何强制性要求**。

### 5.1 基本约束

- **MUST** 是一个有效的 JSON 对象（`{ ... }`）。
- **SHOULD** 使用 UTF-8 编码。

### 5.2 “AI 友好”设计指引（非强制）

虽然结构自由，但为了最大化 AI 智能体的理解效率，强烈建议开发者遵循以下“友好”实践：

1. **使用自解释的键名**：优先采用自然语言或常见的语义词汇，如 `description`、`usage`、`parameters`、`examples`。
2. **包含自然语言描述**：不要仅暴露数据类型，应附带人/AI 可读的说明。
3. **提供具体示例**：嵌入真实的请求/响应示例，对少样本学习的 AI 模型尤为有效。

---

## 6. Base URL 服务发现（接口清单）

### 6.1 目的

通过对 Base URL（根路径）发起带 `X-API-Help: true` 的 `OPTIONS` 请求，获取 API 整体目录。

### 6.2 规范要求

- **适用对象**：Base URL（即路径为 `/` 或服务根路径）。
- **触发方式**：同样必须携带 `X-API-Help: true` 头部，遵循第 4.1 节的最高优先级逻辑。
- **响应格式**：自由 JSON 对象。

### 6.3 推荐的“AI 友好”清单结构（非强制）

虽然没有强制结构，但为了最大程度方便 AI 理解和后续的端点级查询，建议返回的清单包含以下语义信息：

- API 的整体名称、版本、描述。
- 一组可用端点（endpoints）列表，每个端点至少提供 **名称（name）** 和 **路径（path）**。

### 6.4 示例（Base URL 的 OPTIONS 响应）

```http
OPTIONS / HTTP/1.1
Host: api.example.com
X-API-Help: true
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "service_name": "示例用户中心 API",
  "version": "v2.3.1",
  "description": "提供用户注册、登录、资料管理功能",
  "endpoints": [
    {
      "name": "用户注册",
      "path": "/api/register",
      "method": "POST",
      "brief": "创建新账号"
    },
    {
      "name": "获取用户信息",
      "path": "/api/users/{id}",
      "method": "GET",
      "brief": "根据 ID 查询用户详情"
    }
  ]
}
```

---

## 7. 兼容性细节

### 7.1 与 CORS 的完美共存

由于采用了 **“先检查 `X-API-Help`，再检查 CORS”** 的绝对优先级策略：
- 浏览器发起的预检请求（不带自定义头部）会走 CORS 分支，获得标准空响应，**完全不受影响**。
- AI 智能体发起的帮助查询（带自定义头部）会走自描述分支，即使浏览器环境下的 AJAX 请求意外添加了 `Origin`，也会因为 `X-API-Help` 的存在而正确进入帮助模式（**主动意图优先于被动兼容**）。

### 7.2 对 `Allow` 头部的处理

无论哪个分支，根据 RFC 7231，服务端都**应**在 `OPTIONS` 响应中包含 `Allow` 头部，列出该资源支持的方法。对于 CORS 分支，这是标准要求；对于自描述分支，这作为额外的机器可读信息也非常有用。

---

## 8. 缓存策略

- 自描述查询响应（带 `X-API-Help`）可设置缓存（如 `Cache-Control: max-age=600`）。
- Base URL 的清单数据若变化不频繁，可设置较长的缓存时间（如 `max-age=3600`）。
- CORS 预检缓存（`Access-Control-Max-Age`）与此独立，互不干扰。

---

## 9. 安全与隐私考虑

- 元数据可能暴露内部实现细节，服务端应根据安全策略对输出内容进行脱敏。
- 对于需要认证的 API，**可要求 `OPTIONS` 请求附带有效的 Token**，并结合 `X-API-Help` 头部，仅向授权客户端暴露详细的元数据。

---

## 10. 示例全流程（AI 视角）

```text
1. AI 询问 Base URL（带强制信令）:
   OPTIONS / HTTP/1.1
   Host: api.example.com
   X-API-Help: true    <-- 最高优先级，触发清单返回

2. 服务端返回清单（含 /api/users/{id}）

3. AI 询问具体端点（带强制信令）:
   OPTIONS /api/users/123 HTTP/1.1
   Host: api.example.com
   X-API-Help: true    <-- 最高优先级，触发详情返回

4. 服务端返回该端点的自由格式元数据

5. AI 依据元数据，构建正确的 GET /api/users/123 请求
```

---

## 11. 参考规范

- [RFC 7231 - HTTP/1.1 Semantics](https://tools.ietf.org/html/rfc7231#section-4.3.7)
- [Fetch Standard - CORS Preflight](https://fetch.spec.whatwg.org/#cors-preflight-fetch)
