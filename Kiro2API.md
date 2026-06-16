# Kiro2API 网关

Kiro Account Manager 内置本地 API 网关，把 Kiro 账号的模型能力开放为标准 OpenAI / Anthropic 接口，供 Cursor、Cline、Continue、Claude Code、Codex 等客户端接入。

## 启用网关

1. 进入「Kiro2API」页面。
2. 选择监听地址与端口，默认是 `http://127.0.0.1:3000`。
3. 开启服务开关。

## 支持的端点

- `POST /v1/chat/completions`（OpenAI Chat Completions）
- `POST /v1/responses`（OpenAI Responses）
- `POST /v1/messages`（Anthropic Messages）

## 鉴权方式

- 在「API Key 管理」里创建 Key。
- 客户端请求时在 `Authorization: Bearer <your-key>` 中填入。

## 账号路由

- **账号池模式**：所有可用账号参与负载均衡。
- **分组模式**：按分组过滤可用账号。
- **指定账号模式**：固定使用某个账号。

> 封禁、失效、额度用完的账号会自动被排除。

## 模型映射

在「模型映射」里可以把客户端请求的模型名映射到 Kiro 实际模型，方便兼容不同客户端默认模型。

## 请求日志

网关会记录每次请求的关键信息：账号、模型、Region、状态码、耗时、流式状态。可在页面内查看和搜索。
