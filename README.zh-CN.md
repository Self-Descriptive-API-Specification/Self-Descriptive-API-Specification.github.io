# 自描述 API 规范

[![版本](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/Self-Descriptive-API-Specification/Self-Descriptive-API-Specification.github.io)
[![状态](https://img.shields.io/badge/status-草案-orange.svg)]()
[![许可证](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

**语言：** [English](README.md) | 中文

---

## 什么是自描述 API？

一种 RESTful API 规范，通过 HTTP `OPTIONS` 方法和 `X-API-Help: true` 头部提供**机器可读的元数据**。使 AI 智能体和自动化工具能够动态发现 API 能力，无需查阅外部文档。

在 AI 智能体日益自主地与 API 交互的时代，本规范提供了一种轻量级、标准化的机制，使 API 能够直接、显式地描述自身——并以 LLM 可即时理解的格式呈现。

## 核心特性

- **信令驱动** — 显式的 `X-API-Help: true` 头部触发自描述模式，无歧义
- **CORS 兼容** — 通过严格优先级规则，与浏览器 CORS 预检流程完美共存
- **AI 原生友好** — 自由 JSON 格式，鼓励 AI 友好的键名和描述，最大化 LLM 理解效率
- **渐进式发现** — 从 Base URL 清单到端点详情的两级发现模式
- **零外部依赖** — 基于 HTTP 协议原生实现，无需 OpenAPI/Swagger
- **框架无关** — 可在任何支持 HTTP 的语言或框架中实现

## 快速开始

### 对于 API 提供方

三步为您的 API 添加自描述能力：

**1. 处理 OPTIONS 请求**，以 `X-API-Help: true` 头部为最高优先级：

```http
OPTIONS / HTTP/1.1
Host: api.example.com
X-API-Help: true
```

**2. 返回 JSON 元数据**描述您的 API：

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

**3. 遵循严格优先级规则：** 自描述 > CORS 预检 > 默认回退

### 对于 AI 智能体和客户端

两步发现任何自描述 API：

```text
1. 发现 API 清单：
   OPTIONS / HTTP/1.1
   Host: api.example.com
   X-API-Help: true    ← 触发清单返回

2. 获取具体端点详情：
   OPTIONS /api/users/123 HTTP/1.1
   Host: api.example.com
   X-API-Help: true    ← 触发详情返回

3. 依据元数据构建正确的 API 请求
```

## 工作原理

```
┌──────────────────────────────────────────────────────────┐
│                    OPTIONS 请求                            │
│              附带 X-API-Help: true                         │
└─────────────────────────┬────────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────────┐
│        第一优先级：自描述查询（最高）                        │
│          返回 JSON 元数据（200 OK）                         │
│     X-API-Help 存在 → 始终走此分支                          │
└──────────────────────────────────────────────────────────┘
                          │
              （若 X-API-Help 不存在）
                          ▼
┌──────────────────────────────────────────────────────────┐
│        第二优先级：CORS 预检                                │
│       返回 Access-Control-Allow-* 头部                     │
│     Origin + Access-Control-Request-Method 存在             │
└──────────────────────────────────────────────────────────┘
                          │
              （若非 CORS 预检）
                          ▼
┌──────────────────────────────────────────────────────────┐
│        第三优先级：默认回退                                  │
│       返回 Allow 头部或 204 No Content                      │
└──────────────────────────────────────────────────────────┘
```

严格的优先级顺序确保：
- **AI 智能体**在显式请求时获得丰富的元数据
- **浏览器**获得标准 CORS 预检响应（完全不受影响）
- **其他客户端**获得合理的默认行为

## 规范文档

阅读完整规范文档：

- [**英文规范**](index.md) — Complete technical specification (v1.0.0)
- [**中文规范**](cn/index.md) — 完整技术规范 (v1.0.0)

### 核心概念

| 概念 | 描述 |
|------|------|
| **信令** | OPTIONS 请求上的 `X-API-Help: true` 头部 |
| **Base URL 清单** | OPTIONS `/` 返回 API 级别概览 |
| **端点元数据** | OPTIONS `/path` 返回端点级别详情 |
| **自由格式** | 响应必须为有效 JSON，内部结构灵活 |
| **AI 友好** | 使用描述性键名、自然语言、具体示例 |

## AI 编程助手技能

本项目包含适用于 Claude Code、Codex 和 Cursor 的技能，可自动化自描述 API 工作流的两个方向。

### `writing-api-help` — 面向 API 开发者

帮助您在 API 项目中实现自描述端点：
1. 分析项目以确认其为 HTTP API
2. 检查 OPTIONS 方法冲突（若发现冲突则报告并征求许可）
3. 生成符合规范优先级规则的 OPTIONS 响应处理器
4. 生成 Base URL 清单和端点级元数据
5. 包含测试用例以验证正确行为

### `using-api-help` — 面向 API 消费者

帮助您的项目发现并集成自描述 API：
1. 发送 OPTIONS + `X-API-Help: true` 以发现 API 清单
2. 获取每个相关端点的详细元数据
3. 分析当前项目并生成集成方案
4. 确认后实现带有错误处理的集成代码

### 安装

为您的 AI 编程助手安装插件：

| 助手 | 安装方式 |
|------|----------|
| **Claude Code** | `/plugin install self-descriptive-api` 或将 `.claude-plugin/` 复制到项目中 |
| **Codex** | 将 `.codex-plugin/` 复制到项目中 |
| **Cursor** | 将 `.cursor-plugin/` 复制到项目中 |

## 兼容性

| 环境 | 状态 | 说明 |
|------|------|------|
| **HTTP/1.1** | ✅ 支持 | 完全兼容 |
| **HTTP/2** | ✅ 支持 | 完全兼容 |
| **浏览器 CORS** | ✅ 兼容 | 预检流程完全不受影响 |
| **现有 API** | ✅ 增量添加 | 可在不破坏现有功能的前提下逐步添加 |
| **认证** | ✅ 支持 | 元数据可要求认证后才暴露 |
| **缓存** | ✅ 支持 | `Cache-Control` 头部正常工作 |

## 设计哲学

1. **显式优于隐式** — `X-API-Help: true` 头部使"查询 API 帮助"的意图明确无误
2. **AI 原生友好** — 鼓励使用自然语言化的键名和描述，以便 LLM 直接理解
3. **渐进式发现** — "Base URL 清单"到"具体端点详情"的两级模式，减少不必要的数据传输
4. **兼容性优先** — 未触发自描述模式时，服务端完全遵循浏览器 CORS 预检流程

## 贡献

欢迎贡献！改进方向：

- **翻译** — 规范的更多语言翻译
- **实现示例** — 各种框架的完整示例项目（Express、FastAPI、Spring Boot、Gin、Actix 等）
- **客户端库** — 多种语言的可复用 API 发现客户端库
- **测试套件** — 验证规范合规性的工具和测试集
- **文档** — 教程、指南和案例研究

请在 [GitHub](https://github.com/Self-Descriptive-API-Specification/Self-Descriptive-API-Specification.github.io) 上提交 Issue 或 Pull Request。

## 参考规范

- [RFC 7231 — HTTP/1.1 Semantics（第 4.3.7 节：OPTIONS）](https://tools.ietf.org/html/rfc7231#section-4.3.7)
- [Fetch 规范 — CORS 预检](https://fetch.spec.whatwg.org/#cors-preflight-fetch)

## 许可证

本规范基于 [MIT 许可证](LICENSE) 发布。
